<!-- desc: Referência da API do stdlib::crypto — hashing SHA-2/SHA-1 e HMAC, HKDF, o CSPRNG do sistema operacional, AEAD ChaCha20-Poly1305 / AES-GCM, troca de chaves X25519, assinaturas ECDSA P-256 e X.509/ASN.1/PEM. Cada primitiva é um kernel de tempo constante, em Glide puro, sem OpenSSL. -->

# Criptografia

`stdlib::crypto` é a suíte criptográfica do Glide: hashes, autenticação de mensagens,
derivação de chaves, um CSPRNG do sistema operacional, criptografia autenticada, troca
de chaves e assinaturas de curva elíptica, e X.509 / ASN.1 suficiente para analisar e
emitir certificados. É **Glide puro** — não há OpenSSL, nem libsodium, nem BoringSSL em
lugar nenhum da toolchain. Cada primitiva é um pequeno **kernel de C de tempo
constante** escrito à mão e compilado no seu programa, e cada uma é validada na CI
contra seus vetores de teste publicados (exemplos das RFCs, a suíte NIST CAVP e o corpus
Wycheproof do Google). O que é entregue é o que esses vetores aceitam.

> [!learn]
> O formato do `stdlib::crypto`: qual algoritmo vive em qual submódulo, e a única
> convenção que os une — **toda entrada e saída é uma string de bytes** (uma `string`
> Glide tratada como bytes opacos, exatamente como em [Codificação](/book/27-encoding)).
> Você vai fazer hash e HMAC, esticar um segredo com HKDF, obter entropia real do
> CSPRNG do sistema, selar uma mensagem com um AEAD, acordar um segredo compartilhado
> com X25519, assinar e verificar com ECDSA P-256, e emitir um certificado
> autoassinado — e então ver por que "não invente sua própria criptografia" ainda vale
> mesmo quando a primitiva está bem ali.

## O mapa dos módulos

A suíte é um módulo de nível superior mais uma família de submódulos. Importe só o que
você usa; cada seção `## ` abaixo nomeia sua linha de import.

| Import | Fornece |
| --- | --- |
| `stdlib::crypto` | `sha256`, `sha256_hex`, `sha1`, `sha1_hex`, `hmac_sha256`, `hmac_sha256_hex` |
| `stdlib::crypto::sha512` | `sha512`/`sha384` (+`_hex`), `hmac_sha512`, `hmac_sha384` |
| `stdlib::crypto::hkdf` | `hkdf`, `hkdf_extract`, `hkdf_expand` (HKDF-SHA-256) |
| `stdlib::crypto::csprng` | `random_bytes`, `random_u64` (entropia do SO) |
| `stdlib::crypto::chacha20poly1305` | `aead_encrypt`, `aead_decrypt` (RFC 8439) |
| `stdlib::crypto::aes_gcm` | `aes_gcm_encrypt`, `aes_gcm_decrypt`, `aes_ecb_block` |
| `stdlib::crypto::x25519` | `x25519`, `x25519_base`, `x25519_generate` |
| `stdlib::crypto::p256` | `p256_generate`/`p256_pubkey`/`p256_ecdh`, `ecdsa_sign`/`ecdsa_verify` |
| `stdlib::crypto::p384` | `p384_pubkey`, `p384_ecdh`, `ecdsa_p384_verify` |
| `stdlib::crypto::rsa` | `rsa_pkcs1_sign`/`_verify`, `rsa_pss_sign`/`_verify` |
| `stdlib::crypto::asn1` | leitor/escritor DER (`der_read`, `der_seq`, `der_oid_encode`, …) |
| `stdlib::crypto::pem` | `pem_decode`, `pem_certificates` |
| `stdlib::crypto::x509` | `cert_parse`, `cert_verify_signature`, `verify_chain`, `load_system_roots` |
| `stdlib::crypto::x509_gen` | `generate_self_signed` (certificados P-256 autoassinados) |

> [!note]
> Tudo aqui opera sobre **bytes carregados em uma `string`**. Chaves, nonces, digests,
> texto cifrado e assinaturas são todos valores `string` contendo bytes brutos — não
> texto. São seguros para binário (NULs embutidos e bytes não-UTF-8 são aceitos), e você
> converte entre bytes brutos e texto imprimível com `hex_encode` / `b64_encode` de
> [Codificação](/book/27-encoding).

## Hashing & HMAC

A família de hash cobre SHA-256 e SHA-1 (em `stdlib::crypto`) e SHA-512 / SHA-384 (em
`stdlib::crypto::sha512`), cada um com um companheiro **HMAC** com chave (RFC 2104).
Cada algoritmo vem em dois sabores: uma variante **bruta** que retorna o digest como
bytes compactados, e uma variante **`_hex`** que retorna hex em minúsculas. Eles fazem
hash dos mesmos bytes, então `hex_encode(sha256(x))` sempre equivale a `sha256_hex(x)`.

| Função | Assinatura | Saída |
| --- | --- | --- |
| `sha256` / `sha256_hex` | `pub fn sha256(data: string) -> string` | 32 bytes / 64 caracteres hex |
| `sha1` / `sha1_hex` | `pub fn sha1(data: string) -> string` | 20 bytes / 40 caracteres hex |
| `sha512` / `sha512_hex` | `pub fn sha512(data: string) -> string` | 64 bytes / 128 caracteres hex |
| `sha384` / `sha384_hex` | `pub fn sha384(data: string) -> string` | 48 bytes / 96 caracteres hex |
| `hmac_sha256` / `hmac_sha256_hex` | `pub fn hmac_sha256(key: string, msg: string) -> string` | 32 bytes / 64 caracteres hex |
| `hmac_sha512` | `pub fn hmac_sha512(key: string, msg: string) -> string` | 64 bytes |
| `hmac_sha384` | `pub fn hmac_sha384(key: string, msg: string) -> string` | 48 bytes |

Todos são **seguros para binário**: o comprimento total em bytes é hasheado (NULs
embutidos inclusos), e o digest bruto volta intacto.

```glide
import stdlib::crypto::*;
import stdlib::crypto::sha512::*;
import stdlib::hex::*;

fn main() -> i32 {
    // SHA-256, hex e bruto (bruto -> hex equivale à variante _hex).
    println!(sha256_hex("abc"));
    // ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
    println!(hex_encode(sha256("abc")));   // mesmos 64 caracteres hex

    // SHA-512 / SHA-384.
    println!(sha512_hex("abc"));
    // ddaf35a193617abacc417349ae20413112e6fa4e89a97ea20a9eeee64b55d39a...
    println!(sha384_hex("abc"));
    // cb00753f45a35e8bb5a03d699ac65007272c32ab0eded1631a8b605a43ff5bed...

    // Autenticação com chave: HMAC-SHA-256.
    println!(hmac_sha256_hex(
        "key", "The quick brown fox jumps over the lazy dog"));
    // f7bc83f430538424b13298e6aa6fb143ef4d59a14946175997479dbc2d1a3cd8
    return 0;
}
```

Digests de referência conhecidos (estes são os vetores validados na CI):

| Chamada | Resultado |
| --- | --- |
| `sha256_hex("abc")` | `ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad` |
| `sha1_hex("abc")` | `a9993e364706816aba3e25717850c26c9cd0d89d` |
| `sha512_hex("abc")` | `ddaf35a1…54ca49f` (128 caracteres hex) |
| `sha384_hex("abc")` | `cb00753f…34c825a7` (96 caracteres hex) |
| `hmac_sha256_hex("key", "The quick brown fox jumps over the lazy dog")` | `f7bc83f4…2d1a3cd8` |

> [!mistake]
> **SHA-1 está criptograficamente comprometido** (colisões práticas desde 2017). Use-o
> *somente* onde um protocolo legado o exigir — notadamente o hash de accept do
> WebSocket da RFC 6455 (veja [Codificação](/book/27-encoding)). Para qualquer coisa
> sensível à segurança, prefira SHA-256 ou SHA-512.

> [!tip]
> Para verificar um MAC, **compare em tempo constante** — nunca com `==` ou `.eq()` nas
> strings hex, que curto-circuitam no primeiro byte diferente e vazam timing. As
> primitivas de verificação aqui (checagem de tag do AEAD, verify do ECDSA/RSA) já
> fazem a comparação em tempo constante internamente; esse é justamente o motivo de
> usá-las em vez de montar à mão uma checagem "hash e compara".

## HKDF — derivação de chaves

`stdlib::crypto::hkdf` é HKDF sobre SHA-256 (RFC 5869): a forma padrão de transformar um
segredo de alta entropia — um segredo compartilhado Diffie-Hellman, uma chave-mestra —
em uma ou várias chaves independentes de comprimento fixo. É a espinha dorsal do
key-schedule sobre o qual o TLS 1.3 é construído (veja
[TLS & rede segura](/book/33-tls-and-secure-networking)).

| Função | Assinatura | Papel |
| --- | --- | --- |
| `hkdf_extract` | `pub fn hkdf_extract(salt: string, ikm: string) -> string` | Extrai uma chave pseudoaleatória (PRK) de 32 bytes do material de chaveamento. |
| `hkdf_expand` | `pub fn hkdf_expand(prk: string, info: string, length: i32) -> !string` | Expande uma PRK em `length` bytes ligados a um rótulo de contexto `info`. |
| `hkdf` | `pub fn hkdf(salt: string, ikm: string, info: string, length: i32) -> !string` | Extract-then-expand de uma vez. |

`length` pode ir até `255 * 32 = 8160` bytes; pedir mais é um `err`. O rótulo `info`
separa domínios de saídas: a mesma PRK com rótulos diferentes gera chaves não
relacionadas.

```glide
import stdlib::crypto::hkdf::*;
import stdlib::crypto::csprng::*;

fn main() -> !i32 {
    let ikm: string = random_bytes(32)?;   // ex.: um segredo compartilhado X25519
    let salt: string = "protocol v1 salt";

    // De uma vez: deriva uma única chave de 32 bytes.
    let key: string = hkdf(salt, ikm, "app v1 encryption", 32)?;
    println!(key.len());                    // 32

    // Ou separe os passos: uma PRK, várias sub-chaves rotuladas.
    let prk: string = hkdf_extract(salt, ikm);
    let enc_key: string = hkdf_expand(prk, "encrypt", 32)?;
    let mac_key: string = hkdf_expand(prk, "authenticate", 32)?;
    println!(enc_key.eq(mac_key));          // false — os rótulos separam as chaves
    return ok(0);
}
```

> [!note]
> HKDF é uma função *determinística* de `(salt, ikm, info, length)` — as mesmas
> entradas sempre dão a mesma saída. É isso que faz as duas pontas de um handshake
> derivarem uma chave idêntica. **Não** é um hash de senha: para armazenar senhas de
> usuários use um KDF lento e memory-hard (Argon2/scrypt/bcrypt), que a stdlib
> atualmente não entrega. O HKDF pressupõe que sua entrada já é de alta entropia.

## CSPRNG — aleatoriedade real

`stdlib::crypto::csprng` é a única primitiva que *não pode* ser Glide puro: ela precisa
pedir ao kernel. `random_bytes` e `random_u64` obtêm bytes do CSPRNG do sistema
operacional — `getrandom(2)` no Linux (com fallback para `/dev/urandom`),
`getentropy(3)` no macOS/BSD, `BCryptGenRandom` no Windows. Toda chave, nonce e valor de
blinding no resto da suíte vem, em última instância, daqui.

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `random_bytes` | `pub fn random_bytes(n: i32) -> !string` | `n` bytes criptograficamente seguros, seguros para binário. |
| `random_u64` | `pub fn random_u64() -> !u64` | Um único `u64` seguro. |

Ambas retornam um resultado `!` e **erram na falha de entropia** em vez de algum dia
devolver bytes previsíveis — aleatoriedade fraca é uma catástrofe silenciosa, então a
falha é feita para ser barulhenta.

```glide
import stdlib::crypto::csprng::*;
import stdlib::hex::*;

fn main() -> !i32 {
    let key: string = random_bytes(32)?;    // uma chave de 256 bits
    let nonce: string = random_bytes(12)?;  // um nonce AEAD de 96 bits
    println!(key.len());                    // 32
    println!(hex_encode(nonce).len());      // 24 caracteres hex

    let token: u64 = random_u64()?;
    println!(token != token - 1);           // true (só prova que retornou)
    return ok(0);
}
```

> [!mistake]
> Este é o **único** RNG que você pode usar para qualquer coisa sensível à segurança —
> chaves, nonces, tokens, sais, IVs. Os geradores de propósito geral em
> [Aleatoriedade](/book/26-random) são rápidos e semeáveis e perfeitos para simulações
> e embaralhamentos, mas **não** são criptograficamente seguros. Nunca derive uma chave
> ou um nonce a partir deles.

## Criptografia autenticada (AEAD)

Para *criptografar* uma mensagem você quer um **AEAD**: ele criptografa e autentica em
um único passo, de modo que um texto cifrado adulterado falha ao decriptar em vez de
produzir lixo. O Glide entrega dois, com formatos equivalentes:

- **`stdlib::crypto::chacha20poly1305`** — ChaCha20-Poly1305 (RFC 8439). Chave de 32
  bytes, nonce de 12 bytes. A escolha padrão; rápido em software puro.
- **`stdlib::crypto::aes_gcm`** — AES-128/256-GCM. Chave de 16 ou 32 bytes, nonce de 12
  bytes. Use quando um par ou padrão exigir AES.

| Função | Assinatura |
| --- | --- |
| `aead_encrypt` | `pub fn aead_encrypt(key: string, nonce: string, plaintext: string, aad: string) -> !string` |
| `aead_decrypt` | `pub fn aead_decrypt(key: string, nonce: string, ciphertext: string, aad: string) -> !string` |
| `aes_gcm_encrypt` | `pub fn aes_gcm_encrypt(key: string, nonce: string, plaintext: string, aad: string) -> !string` |
| `aes_gcm_decrypt` | `pub fn aes_gcm_decrypt(key: string, nonce: string, ciphertext: string, aad: string) -> !string` |

A criptografia retorna `texto cifrado || tag de 16 bytes` (então a saída é 16 bytes
maior que o texto claro). A decriptação verifica a tag em tempo constante e, se ela não
bater, retorna um `err` **sem revelar nenhum texto claro**. O `aad` (dados adicionais
autenticados) é autenticado mas não criptografado — use-o para cabeçalhos que precisam
viajar em claro mas permanecer à prova de adulteração. Passe `""` se não tiver nenhum.

```glide
import stdlib::crypto::chacha20poly1305::*;
import stdlib::crypto::csprng::*;

fn main() -> !i32 {
    let key: string = random_bytes(32)?;
    let nonce: string = random_bytes(12)?;

    let sealed: string = aead_encrypt(key, nonce, "attack at dawn", "v1")?;
    println!(sealed.len());          // 30  = 14 do texto claro + 16 da tag

    let opened: string = aead_decrypt(key, nonce, sealed, "v1")?;
    println!(opened);                // attack at dawn

    // Qualquer adulteração — aqui, um aad diferente — falha na checagem da tag.
    let bad: !string = aead_decrypt(key, nonce, sealed, "v2");
    println!(bad.is_ok());           // false
    if !bad.is_ok() { println!(bad.unwrap_err()); }
    // chacha20poly1305: authentication failed
    return ok(0);
}
```

> [!warn]
> **Nunca reutilize um par (chave, nonce).** Com ChaCha20-Poly1305 e AES-GCM,
> criptografar duas mensagens diferentes sob a mesma chave *e* nonce é catastrófico —
> vaza o XOR dos textos claros e pode expor a chave de autenticação. Gere um nonce novo
> com `random_bytes(12)` para cada mensagem, ou use um contador estritamente crescente,
> e transmita-o junto do texto cifrado (o nonce não é secreto).

## Troca de chaves — X25519

`stdlib::crypto::x25519` é o Diffie-Hellman X25519 (RFC 7748): duas partes que nunca se
encontraram derivam um segredo compartilhado sobre um canal público. É a metade de
acordo de chaves de um handshake moderno.

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `x25519_generate` | `pub fn x25519_generate() -> !string` | Um segredo novo de 32 bytes do CSPRNG. |
| `x25519_base` | `pub fn x25519_base(scalar: string) -> string` | A chave pública de 32 bytes para um segredo. |
| `x25519` | `pub fn x25519(scalar: string, point: string) -> !string` | O segredo compartilhado de 32 bytes do seu segredo + a chave pública de um par. |

```glide
import stdlib::crypto::x25519::*;
import stdlib::crypto::hkdf::*;

fn main() -> !i32 {
    // Alice e Bob cada um cria um segredo e publica a chave pública correspondente.
    let a_sec: string = x25519_generate()?;
    let a_pub: string = x25519_base(a_sec);
    let b_sec: string = x25519_generate()?;
    let b_pub: string = x25519_base(b_sec);

    // Cada lado combina o próprio segredo com a chave pública do par.
    let a_shared: string = x25519(a_sec, b_pub)?;
    let b_shared: string = x25519(b_sec, a_pub)?;
    println!(a_shared.eq(b_shared));     // true — segredo compartilhado idêntico

    // Nunca use a saída bruta do DH como chave: passe-a por HKDF primeiro.
    let session_key: string = hkdf("", a_shared, "session key v1", 32)?;
    println!(session_key.len());         // 32
    return ok(0);
}
```

`x25519` **rejeita um resultado de ordem pequena (todo zero)** com um `err` — a RFC 7748
exige que os chamadores rejeitem um segredo compartilhado degenerado, e a primitiva faz
isso por você.

> [!note]
> Para as curvas NIST, `stdlib::crypto::p256` oferece o ECDH equivalente:
> `p256_ecdh(secret, peer_pubkey)` retorna a coordenada X compartilhada, com
> `p256_generate` / `p256_pubkey` para as chaves. `stdlib::crypto::p384` fornece
> `p384_ecdh` para a curva de 384 bits. X25519 é o padrão preferido; use as curvas P
> quando um par ou certificado as exigir.

> [!mistake]
> A saída bruta de qualquer Diffie-Hellman **não** é uma chave — é um ponto de curva com
> estrutura, não bytes uniformes. Sempre passe-a por HKDF (ou ao menos um hash) com um
> rótulo de contexto antes de usá-la para criptografar, exatamente como o exemplo acima
> faz.

## Assinaturas — ECDSA P-256

`stdlib::crypto::p256` fornece ECDSA sobre a curva NIST P-256 (secp256r1): uma chave
privada assina um digest de mensagem, e qualquer um que tenha a chave pública pode
verificá-lo — a base das assinaturas de certificados e tokens assinados.

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `p256_generate` | `pub fn p256_generate() -> !string` | Um escalar privado novo de 32 bytes. |
| `p256_pubkey` | `pub fn p256_pubkey(secret: string) -> !string` | A chave pública não comprimida de 65 bytes (`0x04‖X‖Y`). |
| `ecdsa_sign` | `pub fn ecdsa_sign(secret: string, hash32: string) -> !string` | Assina um digest de **32 bytes**; retorna um `r‖s` de 64 bytes. |
| `ecdsa_verify` | `pub fn ecdsa_verify(pubkey: string, hash32: string, signature: string) -> !i32` | `ok(1)` válido, `ok(0)` inválido. |

Você assina um **hash**, não a mensagem: faça o hash com `sha256` primeiro, depois
assine o digest de 32 bytes.

```glide
import stdlib::crypto::*;
import stdlib::crypto::p256::*;

fn main() -> !i32 {
    let secret: string = p256_generate()?;
    let pubkey: string = p256_pubkey(secret)?;   // 65 bytes

    let digest: string = sha256("transfer $100");
    let sig: string = ecdsa_sign(secret, digest)?;   // 64 bytes (r‖s)

    println!(ecdsa_verify(pubkey, digest, sig)?);            // 1  — válida
    // Uma mensagem diferente tem hash diferente, então a assinatura antiga falha.
    println!(ecdsa_verify(pubkey, sha256("transfer $900"), sig)?);  // 0
    return ok(0);
}
```

> [!note]
> `ecdsa_verify` retorna `!i32` (`1`/`0`), não `!bool` — cheque `== 1`. Cada assinatura
> sorteia um nonce aleatório novo internamente e tenta de novo em um valor degenerado,
> então assinar a mesma mensagem duas vezes gera duas assinaturas diferentes (ambas
> válidas).

> [!tip]
> Para os outros algoritmos da mesma família: `stdlib::crypto::p384` verifica ECDSA
> P-384 (`ecdsa_p384_verify`), e `stdlib::crypto::rsa` trata RSA tanto com PKCS#1 v1.5
> quanto com PSS (`rsa_pkcs1_verify`, `rsa_pss_verify`, e os assinadores
> correspondentes). Estes existem principalmente para que as camadas de TLS e X.509
> possam validar certificados assinados com qualquer algoritmo que uma CA tenha
> escolhido.

## Certificados — X.509, ASN.1 & PEM

A camada de certificados é o que torna o TLS possível, e ela também é Glide puro. É
construída em três níveis:

- **`stdlib::crypto::asn1`** — um leitor e escritor DER. DER é a codificação binária TLV
  que todo certificado usa; `der_read`/`der_expect`/`der_content` percorrem uma
  estrutura e `der_seq`/`der_integer`/`der_oid_encode` constroem uma.
- **`stdlib::crypto::pem`** — `pem_decode` / `pem_certificates` desembrulham a armadura
  Base64 `-----BEGIN …-----` em DER bruto.
- **`stdlib::crypto::x509`** — `cert_parse` transforma DER em um `*Cert`, e
  `cert_verify_signature`, `cert_matches_hostname` (RFC 6125), `cert_is_time_valid`, e
  `verify_chain` (contra `load_system_roots`, o repositório de confiança do SO) fazem a
  validação.

Para testes e servidores locais, `stdlib::crypto::x509_gen` pode **emitir um certificado
P-256 autoassinado** de ponta a ponta:

```glide
pub struct SelfSigned {
    pub cert_der: string,   // o certificado codificado em DER
    pub key: string,        // escalar privado P-256 de 32 bytes
    pub pubkey: string,     // chave pública não comprimida de 65 bytes
}

pub fn generate_self_signed(
    cn: string, dns_names: *Vector<string>, days: i32, now_epoch: i64
) -> !*SelfSigned
```

```glide
import stdlib::crypto::x509_gen::*;
import stdlib::crypto::x509::*;

fn main() -> !i32 {
    let names: *Vector<string> = Vector::new();
    names.push("localhost");
    names.push("example.test");

    // Um leaf autoassinado para `localhost`, válido por 365 dias a partir de um epoch.
    let ss: *SelfSigned = generate_self_signed("localhost", names, 365, 1700000000)?;
    println!(ss.key.len());        // 32  — a chave privada P-256
    println!(ss.pubkey.len());     // 65  — a chave pública não comprimida

    // Analisa o DER de volta e valida.
    let cert: *Cert = cert_parse(ss.cert_der)?;
    println!(cert_matches_hostname(cert, "example.test"));   // true (match do SAN)
    println!(cert_is_time_valid(cert, 1700000001));          // true
    // Autoassinado: a própria chave pública do cert verifica sua assinatura.
    println!(cert_verify_signature(cert, ss.pubkey)?);       // true
    return ok(0);
}
```

A chave privada e o DER saem diretamente das primitivas que você já conheceu:
`p256_generate` para a chave, `sha256` + `ecdsa_sign` para a assinatura, e o escritor
`asn1` para a codificação. Um certificado gerado se conecta direto ao servidor TLS em
[TLS & rede segura](/book/33-tls-and-secure-networking).

> [!warn]
> Um certificado autoassinado é **apenas para desenvolvimento e testes** — um cliente
> que confia nele está confiando em uma chave sem atestação de terceiros. Servidores de
> produção precisam de um certificado assinado por uma CA que o repositório de confiança
> do par já contenha. Use `verify_chain` / `load_system_roots` para validar certificados
> reais contra o repositório de confiança do SO; nunca desabilite a verificação em
> produção.

## Por que "não invente a sua" ainda vale

Cada primitiva aqui é pequena e sua API está bem na sua frente — o que é exatamente a
armadilha. Compô-las errado é como sistemas reais vazam chaves: reutilizar um nonce,
usar uma saída bruta de DH como chave, comparar MACs com `==`, assinar uma mensagem em
vez do seu hash, confiar em um cert autoassinado em produção. As primitivas são de tempo
constante e validadas por vetores para que *elas* estejam corretas; o fardo que resta é
compô-las corretamente. Quando um protocolo de nível mais alto já existe — TLS para um
canal seguro, HKDF para derivação de chaves, um AEAD para criptografia de mensagens —
use-o em vez de montar um a partir das peças.

> [!recap]
> `stdlib::crypto` é uma suíte em Glide puro, sem OpenSSL, de primitivas de tempo
> constante, cada uma validada na CI contra seus vetores RFC / NIST CAVP / Wycheproof.
> Tudo é bytes-entra, bytes-sai sobre `string`. Faça hash e autentique com
> `sha256`/`sha512`/`hmac_*`; estique um segredo em chaves com HKDF-SHA-256; obtenha
> entropia real de `random_bytes` / `random_u64` (o *único* RNG para chaves e nonces);
> criptografe com um AEAD (`aead_encrypt` / `aes_gcm_encrypt`, retornando
> `texto cifrado‖tag`, sem nunca reutilizar um nonce); acorde um segredo com `x25519`
> (depois passe por HKDF); assine e verifique com `ecdsa_sign` / `ecdsa_verify` P-256
> sobre um digest `sha256`; e analise ou emita certificados com o nível
> `asn1` / `pem` / `x509` / `x509_gen`. As primitivas estão corretas — seu trabalho é
> compô-las corretamente, ou melhor, deixar o TLS fazer isso por você.

## Veja também

- [Codificação](/book/27-encoding) — `hex_encode` / `b64_encode` para transformar
  digests e chaves brutos em texto imprimível, e a visão geral de
  `sha256`/`sha1`/`hmac_sha256`.
- [TLS & rede segura](/book/33-tls-and-secure-networking) — a pilha TLS 1.2/1.3 em Glide
  puro na qual estas primitivas, o HKDF e o X.509 são construídos.
- [Aleatoriedade](/book/26-random) — os geradores rápidos, semeáveis e *não
  criptográficos*; contraste com o `csprng` acima.
