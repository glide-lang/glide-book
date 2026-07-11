<!-- desc: Rede segura em Glide puro — cliente e servidor TLS 1.2/1.3 sem OpenSSL, HTTPS através do cliente HTTP, verificação de cadeia X.509 à prova de falha contra o trust store do SO, casamento de hostname RFC 6125, decodificação PEM, geração de certificado P-256 autoassinado, upgrades STARTTLS para correio, um modo inseguro de teste e uma nota sobre a fundação de QUIC em Glide puro. -->
<!-- keywords: TLS, TLS 1.2, TLS 1.3, SSL, HTTPS, X.509, certificado, verificação de cadeia, trust store, bundle de CA, certificado raiz, RFC 6125, verificação de hostname, SNI, ALPN, PEM, DER, ECDSA, P-256, secp256r1, RSA, X25519, AEAD, AES-GCM, ChaCha20-Poly1305, autoassinado, STARTTLS, inseguro, TlsConfig, TlsStream, TlsListener, https_listen, verify_chain, load_system_roots, cert_parse, generate_self_signed, QUIC, sem OpenSSL, Glide puro -->
# TLS e rede segura

> [!learn]
> Como o Glide fala TLS sem OpenSSL por baixo: conectar um cliente TLS verificado, fazer requisições HTTPS, checar uma cadeia de certificados contra o trust store do sistema operacional, casar um hostname do jeito que a RFC 6125 manda, decodificar PEM, cunhar um certificado autoassinado, rodar um servidor TLS e promover uma conexão em texto puro para TLS com STARTTLS. Onde fica a escapatória insegura e por que você nunca deve enviá-la para produção.

O [capítulo anterior](/book/32-net) construiu o piso de transporte: endereçamento IP, DNS, TCP, UDP, a fundação de sockets. Este é sobre fazer tudo aquilo de forma *segura* — embrulhar um stream de bytes em TLS para que ninguém na rede possa lê-lo ou adulterá-lo, e provar que o servidor do outro lado é quem diz ser.

O destaque é que **não há OpenSSL**. O `stdlib::net::tls` é escrito em Glide, de cima a baixo: a camada de registro, a máquina de estados do handshake e a verificação X.509 rodam todos sobre a criptografia em Glide puro de [`stdlib::crypto`](/book/28-cryptography). Todo build permanece totalmente estático — sem `libssl`, sem `libcrypto`, sem linha de link `-lssl -lcrypto`, nada para instalar no alvo. A antiga chave `GLIDE_TLS_BACKEND=openssl` **foi removida**: agora há um único backend, e ele é Glide.

Isso tem três consequências que vale enunciar de cara:

- Um binário que fala HTTPS roda numa máquina crua sem nenhuma biblioteca TLS presente.
- Cross-compilar um programa de rede nunca arrasta um OpenSSL de plataforma.
- As decisões de confiança — quais raízes você confia, como um hostname é casado, quando uma cadeia é rejeitada — são código Glide que você pode ler, nos módulos deste capítulo.

## O que a stack cobre

A implementação é deliberadamente escopada para o subconjunto moderno e seguro do TLS. Conhecer as bordas evita que você tente usar algo que foi deixado de fora de propósito.

**Suportado:**

- **Cliente e servidor**, tanto TLS 1.3 quanto TLS 1.2. O cliente tenta 1.3 primeiro e faz fallback para 1.2 em servidores que só falam 1.2; o servidor despacha por versão a partir do ClientHello.
- **Chaves de certificado**: ECDSA (P-256 / P-384) e RSA (PKCS#1 v1.5 + PSS) para verificação; ECDSA P-256 e RSA no lado servidor.
- **Troca de chaves**: X25519 e secp256r1, só ECDHE (forward secrecy sempre).
- **Cifras AEAD**: AES-128-GCM, AES-256-GCM, ChaCha20-Poly1305.
- **X.509**: parsing DER, construção e verificação de cadeia contra o trust store do SO, casamento de hostname RFC 6125, geração P-256 autoassinada.

**Deixado de fora de propósito** (legado ou inseguro): TLS 1.0/1.1 e SSLv3, cifras CBC, RC4, 3DES, troca de chaves RSA estática e DH de corpo finito, DSA, e renegociação.

**Ainda não implementado**: certificados de cliente (mTLS), retomada de sessão / tickets / 0-RTT, checagem de revogação OCSP/CRL, e HTTP/3. O caminho STARTTLS `attach()` fala só TLS 1.3 (veja [STARTTLS](#starttls-promovendo-uma-conexão-em-texto-puro) abaixo) — todo host de correio moderno funciona, um hipotético servidor STARTTLS só-1.2 não.

## Import

```glide
// Transporte TLS
import stdlib::net::tls::*;          // TlsConfig, TlsStream, TlsListener

// As peças de cripto de que a verificação TLS é feita (também usáveis direto)
import stdlib::crypto::pem::*;       // pem_decode, pem_certificates, PemBlock
import stdlib::crypto::x509::*;      // Cert, cert_parse, verify_chain, load_system_roots
import stdlib::crypto::x509_gen::*;  // generate_self_signed, SelfSigned

// HTTPS pega carona no cliente HTTP comum
import stdlib::http::client::*;      // http_get, HttpClient
import stdlib::http::{HttpResponse}; // o tipo de resposta que ele retorna
import stdlib::http::*;              // https_listen (lado servidor)
```

## Mapa dos módulos

| módulo | o que ele te dá |
| --- | --- |
| `stdlib::net::tls` | O transporte TLS: `TlsConfig` (opções de cliente), `TlsStream` (um socket TLS conectado, também um `Stream`), `TlsListener` (loop de accept do servidor) e `tls_attach_server` (upgrade STARTTLS inline). Glide puro, sem OpenSSL. |
| `stdlib::crypto::pem` | PEM ↔ DER: `pem_decode` fatia um documento `-----BEGIN … -----` em `PemBlock`s; `pem_certificates` extrai só os corpos de certificado. |
| `stdlib::crypto::x509` | Parsing de certificado e confiança: `cert_parse`, `cert_matches_hostname`, `cert_is_time_valid`, `cert_verify_signature`, `verify_chain` (à prova de falha) e `load_system_roots` (o trust store do SO). |
| `stdlib::crypto::x509_gen` | `generate_self_signed` — cunha um certificado-folha P-256 autoassinado para dev local e testes. |
| `stdlib::http::client` | O cliente HTTP, que fala `https://` sobre esta stack TLS de forma transparente. |
| `stdlib::http` | `https_listen` — um servidor HTTPS que termina TLS e roteia como `http_listen`. |
| `stdlib::net::quic` | **Fundação** de transporte QUIC em Glide puro (RFC 9000 / 9001). Não é uma API estável e ainda não está ligada ao HTTP/3 — veja a [nota no fim](#fundação-quic-ainda-não-http3). |

## O cliente TLS — `TlsConfig` e `TlsStream`

Uma conexão de cliente são dois tipos: um `TlsConfig` descrevendo *como* conectar, e um `TlsStream` — o socket conectado e criptografado que você lê e escreve.

### `TlsConfig`

```glide
pub struct TlsConfig {
    pub verify: bool,     // valida o cert + hostname do peer (sempre true em prod)
    pub min_proto: i32,   // 0=TLS1.0 1=TLS1.1 2=TLS1.2 3=TLS1.3 mínimo (padrão 2)
    pub alpn: string,     // lista ALPN separada por vírgula, ex. "h2,http/1.1"; "" desabilita
}
```

- `TlsConfig::client() -> *TlsConfig` — o padrão: `verify = true`, mínimo TLS 1.2, sem ALPN.
- `TlsConfig::client_insecure() -> *TlsConfig` — verificação **desligada**. Só dev local — veja [o aviso abaixo](#a-escapatória-insegura).
- `cfg.free()` — libera a config.

`alpn` e `min_proto` são campos comuns, então ajuste-os depois da construção:

```glide
let cfg: *TlsConfig = TlsConfig::client();
defer cfg.free();
cfg.alpn = "h2,http/1.1";   // anuncia HTTP/2, depois HTTP/1.1
cfg.min_proto = 3;          // exige TLS 1.3, recusa qualquer coisa mais antiga
```

### `TlsStream`

`TlsStream::connect(host, port, cfg)` resolve o host via DNS, abre uma conexão TCP e roda o handshake. O hostname que você passa dirige tanto o SNI (qual certificado o servidor apresenta) quanto a verificação do certificado (para qual nome o certificado deve ser válido) — você nunca passa os dois separadamente, então eles não podem divergir.

```glide title="tls-client.glide (requer rede — mostrado pela forma)"
import stdlib::net::tls::*;
import stdlib::io::*;

fn main() -> i32 {
    let cfg: *TlsConfig = TlsConfig::client();
    cfg.alpn = "h2,http/1.1";
    let r: !*TlsStream = TlsStream::connect("example.com", 443, cfg);
    cfg.free();
    if !r.is_ok() {
        eprintln(r.unwrap_err());
        return 1;
    }
    let s: *TlsStream = r.unwrap();
    defer s.close();

    println!("versão:", s.version());     // => versão: 3
    println!("cifra:", s.cipher());       // => cifra: TLS_AES_128_GCM_SHA256
    println!("alpn:", s.alpn());          // => alpn: h2

    let w: !i32 = s.write_all("GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n");
    if !w.is_ok() { return 1; }
    let body: !string = s.read_to_end();
    if body.is_ok() { println!(body.unwrap().len(), "bytes"); }
    return 0;
}
```

A superfície dos métodos de conexão:

- `TlsStream::connect(host: string, port: i32, cfg: *TlsConfig) -> !*TlsStream` — DNS + TCP + handshake numa chamada só.
- `TlsStream::attach(tcp: *TcpStream, hostname: string, cfg: *TlsConfig) -> !*TlsStream` — faz upgrade de um `TcpStream` em texto puro já existente (STARTTLS; veja [abaixo](#starttls-promovendo-uma-conexão-em-texto-puro)).

I/O — as formas em `string` truncam num byte NUL, as formas de `Stream` são binário-seguras:

- `stream.write(data: string) -> !i32` — escreve uma vez, pode ser parcial.
- `stream.write_all(data: string) -> !i32` — repete até que cada byte seja enviado.
- `stream.read(max: i32) -> !string` — lê até `max` bytes; `ok("")` é um fechamento limpo do peer (EOF).
- `stream.read_to_end() -> !string` — lê até o EOF (para respostas `Connection: close`).
- `stream.read_bytes(buf: *u8, max: i32) -> !i32` / `stream.write_bytes(buf: *u8, n: i32) -> !i32` — os métodos binário-seguros do trait `Stream`.

Informações da conexão e teardown:

- `stream.version() -> i32` — `3` para TLS 1.3, `2` para TLS 1.2.
- `stream.cipher() -> string` — a suíte negociada, ex. `TLS_AES_128_GCM_SHA256`.
- `stream.alpn() -> string` — o protocolo ALPN negociado, ou `""`.
- `stream.close()` — desliga o TLS, fecha o socket, libera o stream.

Como `TlsStream` implementa o mesmo trait `Stream` que `TcpStream`, camadas superiores (WebSocket, o cliente HTTP, HTTP/2) seguram um `*dyn Stream` e nunca ramificam por "isto é TLS?" — a criptografia é invisível acima do transporte.

> [!note] `set_timeout_ms` é um no-op aqui
> O `TcpStream` em texto puro tem um `set_timeout_ms` de verdade, mas num `TlsStream` o método existe só por paridade de interface — o backend em Glide puro gerencia seus próprios deadlines de socket. Não conte com ele para limitar uma leitura TLS lenta.

## HTTPS através do cliente HTTP

Você raramente escreve HTTP à mão sobre um `TlsStream`. O [cliente HTTP](/book/32-net) fala `https://` de forma transparente: o mesmo `http_get` / `HttpClient` que você usa para `http://` abre uma conexão TLS verificada quando o esquema é `https`, negocia ALPN e até faz upgrade para HTTP/2 se o servidor concordar.

```glide title="https-get.glide (requer rede — mostrado pela forma)"
import stdlib::http::client::*;
import stdlib::http::{HttpResponse};

fn main() -> i32 {
    let r: !*HttpResponse = http_get("https://example.com/");
    if !r.is_ok() { println!(r.unwrap_err()); return 1; }
    let resp: *HttpResponse = r.unwrap();
    println!("status:", resp.status);     // => status: 200
    println!("bytes:", resp.body.len());
    return 0;
}
```

Não há OpenSSL por trás dessa chamada e nada especial para configurar — a verificação contra o trust store do SO já vem ligada. O gerenciador de pacotes pega carona na mesma stack: `glide add` e `glide fetch` baixam sobre este TLS in-process, sem `curl` e sem biblioteca TLS de sistema.

## Verificação: à prova de falha, contra o trust store do SO

Quando `verify` é true (o padrão e a única configuração sã em produção), um handshake só é aceito se a cadeia de certificados do servidor **verifica até uma raiz confiável** e o certificado é **válido para o hostname ao qual você conectou**. Qualquer falha — uma cadeia quebrada, um certificado expirado, um nome que não casa, um emissor não confiável — aborta a conexão com um erro. A política é **falha-fechada (fail-closed)**: a verificação só retorna sucesso quando cada checagem passa, nunca na dúvida.

As âncoras de confiança vêm do sistema operacional. `load_system_roots` lê o bundle de CA da plataforma:

```glide title="trust-store.glide"
import stdlib::crypto::x509::*;

fn main() -> i32 {
    let roots: !*Vector<*Cert> = load_system_roots();
    if !roots.is_ok() { println!(roots.unwrap_err()); return 1; }
    println!("raízes confiáveis:", roots.unwrap().len());   // => raízes confiáveis: 121
    return 0;
}
```

Ele busca nos locais usuais de bundle (`/etc/ssl/certs/ca-certificates.crt` em Debian/Ubuntu/Alpine, `/etc/pki/tls/certs/ca-bundle.crt` em Fedora/RHEL, `/etc/ssl/cert.pem` em macOS/BSD) e faz parsing de cada certificado, pulando qualquer um que falhe para que uma entrada malformada nunca envenene o store. Defina `GLIDE_CA_BUNDLE` apontando para um bundle específico e sobreponha a busca por completo — útil para fixar numa raiz corporativa ou numa CA de teste.

> [!note] A contagem depende do sistema
> `121` acima é o bundle de uma máquina. O número depende do SO e de quão recentemente seu pacote `ca-certificates` foi atualizado — espere de dezenas a algumas centenas.

### As primitivas de verificação

`verify_chain` é o que o handshake chama internamente, e você pode chamá-la você mesmo para auditar um certificado fora de uma conexão viva:

```glide
pub fn verify_chain(leaf: *Cert, intermediates: *Vector<*Cert>,
                    roots: *Vector<*Cert>, hostname: string, now: i64) -> !bool
```

Ela caminha de `leaf` para cima através dos `intermediates` fornecidos até uma `root` confiável, checando em cada passo que o certificado está dentro da sua janela de validade em `now` (segundos de época), que certificados não-folha carregam o flag de CA, que cada assinatura verifica contra a chave pública do seu emissor, e que `leaf` é autorizado para `hostname`. Ela retorna `ok(true)` só no sucesso completo, ou um `err` nomeando a **primeira** falha ("hostname does not match certificate", "certificate is expired or not yet valid", "unable to build chain to a trusted root", …). As checagens mais granulares também estão expostas:

- `cert_parse(der: string) -> !*Cert` — faz parsing de um certificado DER.
- `cert_matches_hostname(cert: *Cert, hostname: string) -> bool` — casamento de nome RFC 6125 (abaixo).
- `cert_is_time_valid(cert: *Cert, now_epoch: i64) -> bool` — checagem de janela de validade.
- `cert_verify_signature(cert: *Cert, issuer_pubkey: string) -> !bool` — uma assinatura, dada a chave pública do emissor.

### Casamento de hostname RFC 6125

`cert_matches_hostname` implementa a regra moderna: **se o certificado tem qualquer subjectAltName dNSName, o Common Name é ignorado** e o nome precisa casar com um SAN; o CN é apenas um fallback legado para certificados sem SAN. Um wildcard `*` mais à esquerda casa exatamente um rótulo — `*.example.com` casa `api.example.com` mas não `example.com` e não `a.b.example.com`. Essa é a checagem que impede que um certificado para `good.com` seja aceito para `evil.com`, e é o motivo de você passar o hostname para `connect` em vez de confiar em qualquer nome que o servidor ofereça.

## Decodificando PEM

Certificados e chaves viajam como PEM — DER embrulhado em base64 entre marcadores `-----BEGIN … -----` / `-----END … -----`. O `stdlib::crypto::pem` transforma esse texto de volta em bytes DER.

```glide title="pem-decode.glide"
import stdlib::crypto::pem::*;

fn main() {
    let text: string = "-----BEGIN CERTIFICATE-----\nMIIB\n-----END CERTIFICATE-----\n";
    let blocks: *Vector<*PemBlock> = pem_decode(text);
    println!("blocos:", blocks.len());                 // => blocos: 1
    for let i: i32 = 0; i < blocks.len(); i++ {
        let b: *PemBlock = blocks.get(i);
        println!(b.label, "->", b.der.len(), "bytes DER");  // => CERTIFICATE -> 3 bytes DER
    }
    let certs: *Vector<string> = pem_certificates(text);
    println!("certificados:", certs.len());            // => certificados: 1
}
```

- `pem_decode(text: string) -> *Vector<*PemBlock>` — todos os blocos, em ordem. Cada `PemBlock` carrega seu `label` (`"CERTIFICATE"`, `"EC PRIVATE KEY"`, …) e os bytes `der` decodificados. Blocos malformados ou não-base64 são pulados em vez de abortar o parse — bundles de CA às vezes carregam comentários entre certificados.
- `pem_certificates(text: string) -> *Vector<string>` — só os corpos DER dos blocos `CERTIFICATE`, prontos para entregar ao `cert_parse`.

## Gerando um certificado autoassinado

Para desenvolvimento local e testes você precisa de um certificado sem uma CA. `generate_self_signed` cunha uma folha P-256 para um Common Name e um conjunto de SANs DNS, válida por um número de dias a partir de um instante inicial:

```glide
pub fn generate_self_signed(cn: string, dns_names: *Vector<string>,
                            days: i32, now_epoch: i64) -> !*SelfSigned
```

O resultado agrupa o certificado DER com sua chave privada:

```glide
pub struct SelfSigned {
    pub cert_der: string,   // o certificado codificado em DER
    pub key: string,        // escalar privado P-256 de 32 bytes
    pub pubkey: string,     // chave pública não comprimida de 65 bytes
}
```

Cunhe um, depois passe-o de volta pelo parser e confirme a lógica de hostname — uma boa sanidade de que o SAN foi escrito corretamente:

```glide title="self-signed.glide"
import stdlib::crypto::x509_gen::*;
import stdlib::crypto::x509::*;
import stdlib::time::*;

fn main() -> i32 {
    let names: *Vector<string> = Vector::new();
    names.push("localhost");
    names.push("dev.local");
    let now: i64 = Time::now_utc().unix();

    let r: !*SelfSigned = generate_self_signed("localhost", names, 365, now);
    if !r.is_ok() { println!(r.unwrap_err()); return 1; }
    let ss: *SelfSigned = r.unwrap();
    println!("bytes DER do cert:", ss.cert_der.len());   // => bytes DER do cert: 336
    println!("bytes do escalar privado:", ss.key.len()); // => bytes do escalar privado: 32
    println!("bytes da chave pública:", ss.pubkey.len());// => bytes da chave pública: 65

    // Round-trip: faz parsing do DER que acabamos de produzir e checa o hostname.
    let cr: !*Cert = cert_parse(ss.cert_der);
    if !cr.is_ok() { println!(cr.unwrap_err()); return 1; }
    let cert: *Cert = cr.unwrap();
    println!("CN do subject:", cert.subject_cn);         // => CN do subject: localhost
    println!("entradas SAN:", cert.san_dns.len());       // => entradas SAN: 2
    println!("casa localhost:", cert_matches_hostname(cert, "localhost")); // => true
    println!("casa evil.com:", cert_matches_hostname(cert, "evil.com"));   // => false
    return 0;
}
```

`cert_der` é DER; o comprimento do certificado DER varia um pouco com o número de série aleatório, mas a chave (32 bytes) e a chave pública (65 bytes) são tamanhos fixos de P-256.

Para servir o certificado você precisa dele em disco como PEM, que é apenas o DER embrulhado em base64 nos marcadores certos (ainda não há um codificador PEM embutido, mas são poucas linhas sobre `b64_encode`):

```glide title="pem-wrap.glide"
import stdlib::base64::*;

fn pem_wrap(label: string, der: string) -> string {
    let b64: string = b64_encode(der);
    let mut out: string = "-----BEGIN ".concat(label).concat("-----\n");
    let mut i: i32 = 0;
    while i < b64.len() {
        let end: i32 = if i + 64 < b64.len() { i + 64 } else { b64.len() };
        out = out.concat(b64.substring(i, end)).concat("\n");
        i = i + 64;
    }
    return out.concat("-----END ").concat(label).concat("-----\n");
}

fn main() {
    print!(pem_wrap("CERTIFICATE", "hello"));
    // => -----BEGIN CERTIFICATE-----
    //    aGVsbG8=
    //    -----END CERTIFICATE-----
}
```

## O servidor TLS — `TlsListener`

No lado servidor, um `TlsListener` mantém a identidade do servidor (cadeia de certificados + chave privada, carregadas de arquivos PEM) e o socket TCP de escuta. `accept` bloqueia até o próximo cliente, roda o handshake e devolve um `TlsStream` pronto.

```glide title="tls-server.glide (faz bind numa porta — mostrado pela forma)"
import stdlib::net::tls::*;
import stdlib::io::*;

fn handle(s: *TlsStream) {
    defer s.close();
    s.write_all("HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\nhi");
}

fn main() -> i32 {
    let r: !*TlsListener = TlsListener::bind(8443, "fullchain.pem", "privkey.pem");
    if !r.is_ok() { eprintln(r.unwrap_err()); return 1; }
    let l: *TlsListener = r.unwrap();
    defer l.close();
    println!("servidor TLS na :8443");
    while true {
        let a: !*TlsStream = l.accept();
        if !a.is_ok() { continue; }   // pula clientes cujo handshake falha
        spawn handle(a.unwrap());      // uma coroutine por conexão
    }
    return 0;
}
```

A superfície do listener:

- `TlsListener::bind(port, cert_path, key_path) -> !*TlsListener` — faz bind em `0.0.0.0:port`, carrega a cadeia de cert PEM e a chave privada, começa a escutar. Erros descrevem o passo que falhou (bind, parse do PEM, incompatibilidade chave/cert). As chaves de certificado podem ser ECDSA P-256 ou RSA.
- `TlsListener::bind_alpn(port, cert_path, key_path, alpn_csv) -> !*TlsListener` — o mesmo, mas anuncia protocolos ALPN (ordem de preferência do servidor, primeiro match do cliente vence). `https_listen` usa isso para oferecer `h2,http/1.1`.
- `listener.accept() -> !*TlsStream` — bloqueia, faz handshake, retorna um stream.
- `listener.accept_raw() -> !i64` / `listener.attach(fd) -> !*TlsStream` — accept dividido: `accept_raw` retorna o fd bruto para que um handshake lento possa ser finalizado numa thread worker via `attach`, evitando que um cliente silencioso estacione o loop de accept.
- `listener.close()` — libera a identidade e o socket de escuta.

### Um servidor HTTPS sem a boilerplate

Para um servidor web de verdade você não dirige o `TlsListener` à mão — `https_listen` termina o TLS e roteia exatamente como o `http_listen` do [capítulo de rede](/book/32-net), então seu handler nunca vê a criptografia:

```glide title="https-server.glide (faz bind numa porta — mostrado pela forma)"
import stdlib::http::*;

fn root(req: *HttpRequest) -> HttpResponse {
    return HttpResponse::ok().body("hello over TLS");
}

fn main() -> i32 {
    let r: !i32 = https_listen(8443, "cert.pem", "key.pem", root);
    if !r.is_ok() { println!(r.unwrap_err()); return 1; }
    return 0;
}
```

`https_listen(port, cert_path, key_path, handler)` faz bind com ALPN `h2,http/1.1`, então navegadores capazes de HTTP/2 negociam o protocolo binário e todo mundo mais cai de volta para HTTP/1.1 — tudo transparente ao handler. O `HttpRequest` carrega um `tls: bool` que é `true` para conexões que chegaram por esta via.

## STARTTLS: promovendo uma conexão em texto puro

Alguns protocolos — SMTP, IMAP, POP3, FTP — abrem em texto puro e negociam o upgrade para TLS inline, só *depois* de um comando estilo `STARTTLS`. `TlsStream::attach` roda o handshake sobre um `TcpStream` que você já conectou e sobre o qual já falou um pouco de texto puro:

```glide title="starttls.glide (requer rede — mostrado pela forma)"
import stdlib::net::tcp::*;
import stdlib::net::tls::*;
import stdlib::io::*;

fn main() -> i32 {
    let tr: !*TcpStream = TcpStream::connect_host("smtp.example.com", 587);
    if !tr.is_ok() { eprintln(tr.unwrap_err()); return 1; }
    let tcp: *TcpStream = tr.unwrap();
    tcp.write_all("EHLO client\r\nSTARTTLS\r\n");
    // ... lê a resposta "220 Ready to start TLS" no tcp ...

    let cfg: *TlsConfig = TlsConfig::client();
    let r: !*TlsStream = TlsStream::attach(tcp, "smtp.example.com", cfg);
    cfg.free();
    if !r.is_ok() { eprintln(r.unwrap_err()); return 1; }
    let s: *TlsStream = r.unwrap();
    defer s.close();
    s.write_all("EHLO client\r\n");   // o resto da sessão está criptografado
    return 0;
}
```

No sucesso o `TlsStream` retornado é **dono** do fd subjacente — **não** chame `tcp.close()`, ou o socket é fechado duas vezes; o wrapper `TcpStream` é liberado para você. O hostname que você passa para `attach` ainda dirige a verificação, então um upgrade STARTTLS é exatamente tão seguro quanto um connect direto. O [capítulo de correio](/book/34-mail) usa isso para proteger sessões SMTP/IMAP/POP3.

`attach()` fala só TLS 1.3 — não consegue reconectar num socket em uso para tentar uma versão menor. Todo provedor de correio atual negocia 1.3, então isso não é uma limitação prática, mas um servidor STARTTLS legado só-1.2 falharia aqui.

Para o lado servidor da mesma dança, `tls_attach_server(conn_fd, cert_path, key_path) -> !*TlsStream` embrulha em TLS uma conexão em texto puro já aceita depois que o cliente pede o upgrade.

## A escapatória insegura

`TlsConfig::client_insecure()` (e o campo `verify` que ela seta para `false`) desliga a validação de certificado e hostname. O handshake ainda roda e o tráfego ainda é criptografado, mas o servidor não é mais autenticado — qualquer um que consiga interceptar a conexão pode se passar por ele. Existe por uma razão: falar com um servidor de dev autoassinado na sua própria máquina.

```glide title="insecure.glide (só dev em localhost — mostrado pela forma)"
import stdlib::net::tls::*;
import stdlib::io::*;

fn main() -> i32 {
    let cfg: *TlsConfig = TlsConfig::client_insecure();   // NÃO envie isto
    let r: !*TlsStream = TlsStream::connect("localhost", 8443, cfg);
    cfg.free();
    if !r.is_ok() { eprintln(r.unwrap_err()); return 1; }
    let s: *TlsStream = r.unwrap();
    defer s.close();
    s.write_all("GET / HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n");
    return 0;
}
```

> [!warn] Nunca envie `client_insecure` para produção
> Desabilitar a verificação anula o propósito inteiro do TLS — um canal criptografado para um peer não autenticado é um canal para um atacante que entrou no meio. Use-o só contra `localhost` com um certificado que você mesmo gerou, e nunca deixe que chegue à produção. Se você precisa confiar numa raiz *específica* não pública, aponte `GLIDE_CA_BUNDLE` para um bundle que a inclua e mantenha `verify = true`.

## Fundação QUIC (ainda não HTTP/3)

`stdlib::net::quic` contém uma implementação em Glide puro da criptografia de transporte do QUIC (RFC 9000 / 9001): derivação de chaves Initial, proteção AEAD de pacotes e proteção de cabeçalho, reutilizando o mesmo key schedule de TLS 1.3 e os mesmos AEADs do resto da stack. É **fundação, não uma API estável** — não há um objeto de conexão QUIC sobre o qual você deva construir, e ele não está ligado a um cliente ou servidor HTTP/3. O HTTP/3 foi removido na 0.9.0 (a implementação antiga puxava ngtcp2, nghttp3 e o QUIC do OpenSSL) e voltará mais tarde sobre este transporte em Glide puro. Por ora, trate `net::quic` como um bloco de construção interno, não algo para importar em código de aplicação.

## Para onde ir a seguir

- [Rede, HTTP & URL](/book/32-net) — a camada de transporte que o TLS embrulha: TCP, DNS, o cliente e servidor HTTP, WebSocket.
- [Criptografia](/book/28-cryptography) — as primitivas por baixo: assinaturas ECDSA e RSA, X25519, os AEADs, hashing, e o CSPRNG de onde o gerador de certificados tira aleatoriedade.
- [Correio](/book/34-mail) — SMTP/IMAP/POP3, que se apoiam no upgrade STARTTLS deste capítulo.

> [!recap]
> O TLS do Glide é Glide puro — sem OpenSSL, sem C em tempo de link, totalmente estático — e `GLIDE_TLS_BACKEND=openssl` foi removido. Um cliente verificado é `TlsConfig::client()` mais `TlsStream::connect`; HTTPS "simplesmente funciona" através do cliente HTTP. A verificação é falha-fechada contra o trust store do SO (`load_system_roots`, sobreponível com `GLIDE_CA_BUNDLE`) com casamento de hostname RFC 6125. `pem_decode` lê certificados, `generate_self_signed` cunha uma folha P-256 para dev, `TlsListener` / `https_listen` servem TLS, e `TlsStream::attach` promove uma conexão em texto puro para STARTTLS. `client_insecure()` desabilita a verificação só para testes em localhost — nunca a envie para produção. QUIC existe como fundação em Glide puro mas ainda não é uma API HTTP/3.
