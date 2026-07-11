<!-- desc: Referência de API dos módulos de codificação e compressão do Glide — base64, hex, percent-encoding de URL, um ByteBuffer expansível, compressão e inflate gzip/DEFLATE em Glide puro, e extração de tar em memória. -->

# Codificação e compressão

A biblioteca padrão do Glide fornece as primitivas de nível de byte que a maioria
dos protocolos de rede precisa: codecs de texto Base64, hex e percent-encoding de
URL, um `ByteBuffer` expansível, compressão **e** inflate gzip/zlib/DEFLATE em
Glide puro, e um extrator de tar em memória. Todos eles tratam uma `string` do
Glide como uma sequência opaca de bytes (a mesma convenção em todo o grupo de
módulos).

Hashing criptográfico, HMAC, AEAD, troca de chaves e assinaturas ficam em seu
próprio módulo, `stdlib::crypto` — veja [Criptografia](/book/28-cryptography).

## Import

```glide
import stdlib::base64::*;
import stdlib::hex::*;
import stdlib::url::*;
import stdlib::bytes::*;
import stdlib::compress::*;
import stdlib::tar::*;
```

Cada seção `## ` abaixo corresponde a um módulo; importe apenas os que você
utilizar.

## Visão geral da superfície pública

| Módulo | Itens |
| --- | --- |
| `base64` | `b64_encode`, `b64_decode` |
| `hex` | `hex_encode`, `hex_decode` |
| `url` | `url_encode`, `url_decode` |
| `bytes` | struct `ByteBuffer` + `new`/`with_capacity`/`from_string`/`free`/`len`/`cap`/`push`/`push_str`/`push_int`/`push_bytes`/`push_buf`/`push_codepoint`/`at`/`clear`/`as_string`/`to_string` |
| `compress` | `gzip_encode`, `gzip_decode` |
| `tar` | `tar_extract` |

> [!note]
> `compress` comprime e descomprime (gzip/zlib/DEFLATE cru); `tar` apenas
> *extrai* (não há criador de tar). Hashing, HMAC e todas as demais primitivas
> criptográficas foram para `stdlib::crypto`
> ([Criptografia](/book/28-cryptography)) — este capítulo é sobre codificação
> de dados, não criptografia.

## base64

Base64 padrão (RFC 4648, com padding `=`). A codificação sempre retorna uma
`string`; a decodificação retorna `!string` porque pode rejeitar entradas
malformadas.

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `b64_encode` | `pub fn b64_encode(s: string) -> string` | Codifica bytes em Base64. O comprimento da saída é sempre múltiplo de quatro. |
| `b64_decode` | `pub fn b64_decode(s: string) -> !string` | Decodifica Base64. Retorna `err` para caractere inválido no alfabeto, padding incorreto ou comprimento inválido. |

`b64_encode` mapeia cada grupo de três bytes de entrada para quatro caracteres
de saída, completando o grupo final com `=` para que a saída seja sempre múltiplo
de quatro. `b64_decode` é sua inversa exata; valida o padding e o alfabeto e
rejeita qualquer caractere estranho — incluindo espaços em branco. O alfabeto é
o padrão (`A-Z a-z 0-9 + /`); não há variante URL-safe (`-` / `_`).

Erros de decodificação aparecem pelo resultado `!string`:

| Condição | Mensagem de `err` |
| --- | --- |
| Caractere fora do alfabeto Base64 | `"invalid base64 character"` |
| Byte não-`=` após início do padding | `"invalid base64 padding"` |
| Comprimento não-pad `% 4 == 1` | `"invalid base64 length"` |

```glide
import stdlib::base64::*;

fn main() -> i32 {
    let enc: string = b64_encode("Hello");   // "SGVsbG8="
    println!(enc);
    println!(b64_encode("foobar"));          // "Zm9vYmFy"
    println!(b64_encode(""));                // "" (entrada vazia, saída vazia)

    let r: !string = b64_decode(enc);
    if r.is_ok() {
        println!(r.unwrap());                // "Hello"
    }

    // Erros: um por modo de falha.
    let e1: !string = b64_decode("***");     // byte fora do alfabeto
    if e1.is_err() { println!(e1.unwrap_err()); } // "invalid base64 character"

    let e2: !string = b64_decode("AB=C");    // dado após byte de padding
    if e2.is_err() { println!(e2.unwrap_err()); } // "invalid base64 padding"

    let e3: !string = b64_decode("A");       // comprimento % 4 == 1
    if e3.is_err() { println!(e3.unwrap_err()); } // "invalid base64 length"

    // Valor padrão em caso de erro com `??`.
    let dec: string = b64_decode("not!valid") ?? "fallback";
    println!(dec);                           // "fallback"

    return 0;
}
```

> [!note]
> `b64_encode("")` retorna `""`, e `b64_decode("")` retorna `ok("")`. O codec
> é orientado a bytes, então qualquer conteúdo binário carregado em uma `string`
> sobrevive à ida e volta — `b64_decode(b64_encode(x))` reproduz `x`.

> [!tip]
> `b64_decode` retorna `!string`, então propague com `?` dentro de um ponto de
> entrada `-> !i32`, use o padrão `?? "..."`, ou faça o branch em `.is_ok()` /
> `.unwrap()` / `.unwrap_err()`.

## hex

Codec hexadecimal em minúsculas — dois dígitos hex por byte de entrada. Assim
como base64, a codificação é infalível e a decodificação retorna `!string`.

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `hex_encode` | `pub fn hex_encode(s: string) -> string` | Hex em minúsculas de cada byte (dois dígitos cada). |
| `hex_decode` | `pub fn hex_decode(s: string) -> !string` | Decodifica hex. Aceita dígitos maiúsculos e minúsculos. |

`hex_encode` sempre emite **minúsculas** (`a-f`). `hex_decode` aceita ambos os
casos (`"414243"` e `"414243".to_upper()` decodificam para os mesmos bytes) e
retorna `err` em:

| Condição | Mensagem de `err` |
| --- | --- |
| Entrada com comprimento ímpar | `"odd length"` |
| Qualquer byte não-hex | `"non-hex char"` |

```glide
import stdlib::hex::*;

fn main() -> !i32 {
    let enc: string = hex_encode("ABC");     // "414243"
    println!(enc);
    println!(hex_encode(""));                // "" (vazio)

    let dec: string = hex_decode(enc)?;      // propaga em caso de erro
    println!(dec);                           // "ABC"

    // Decodificação sem distinção de maiúsculas/minúsculas.
    let up: string = hex_decode("414243")?;
    let lo: string = hex_decode("414243".to_lower())?;
    if up.eq(lo) { println!("case-insensitive ok"); }

    let e1: !string = hex_decode("abc");     // número ímpar de dígitos
    if e1.is_err() { println!(e1.unwrap_err()); } // "odd length"

    let e2: !string = hex_decode("xy");      // não são dígitos hex
    if e2.is_err() { println!(e2.unwrap_err()); } // "non-hex char"

    return ok(0);
}
```

> [!tip]
> `hex_encode` combina naturalmente com as funções de digest bruto em
> `stdlib::crypto` ([Criptografia](/book/28-cryptography)) quando você quer saída
> hex mas já possui os bytes brutos: `hex_encode(sha256(x))` equivale a
> `sha256_hex(x)`.

## url

Percent-encoding para componentes de URL (RFC 3986). A codificação é infalível e
sempre retorna uma `string`; a decodificação retorna `!string` porque um escape
`%XX` malformado é rejeitado.

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `url_encode` | `pub fn url_encode(s: string) -> string` | Codifica `s` em percent-encoding. Caracteres não reservados passam direto; todo outro byte vira `%XX`. |
| `url_decode` | `pub fn url_decode(s: string) -> !string` | Inversa de `url_encode`. Retorna `err` em escape malformado. |

`url_encode` deixa o conjunto **não reservado** (RFC 3986 §2.3 — `A-Z a-z 0-9` e
`- _ . ~`) intacto e reescreve todo outro byte como `%XX` com hex em
**maiúsculas**. É orientado a bytes, então um caractere UTF-8 multibyte como `é`
vira vários escapes (`%C3%A9`). `url_decode` substitui cada `%XX` pelo byte
correspondente e retorna `err` em um `%` solto no fim da string ou seguido de
dígitos não-hex:

| Condição | Mensagem de `err` |
| --- | --- |
| `%` no fim, ou `%` + dígito(s) não-hex | `"url_decode: malformed percent escape"` |

```glide
import stdlib::url::*;

fn main() -> i32 {
    println!(url_encode("hello world"));     // "hello%20world"
    println!(url_encode("a&b=c"));           // "a%26b%3Dc"
    println!(url_encode("café"));            // "caf%C3%A9" (hex em maiúsculas)

    let r: !string = url_decode("hello%20world");
    if r.is_ok() { println!(r.unwrap()); }   // "hello world"

    let bad: !string = url_decode("%ZZ");    // %  seguido de não-hex
    if bad.is_err() { println!(bad.unwrap_err()); }
    // "url_decode: malformed percent escape"

    // Faz round-trip de qualquer componente.
    let round: string = url_decode(url_encode("a b&c")) ?? "?";
    println!(round);                         // "a b&c"

    return 0;
}
```

> [!note]
> Isto é codificação de componente: `url_encode` também escapa `&`, `=`, `/` e
> `?`, então serve para um único valor de query ou segmento de caminho, não uma
> URL inteira. Emite hex em maiúsculas (`%C3`), enquanto `hex_encode` emite em
> minúsculas — os dois codecs não são intercambiáveis.

## bytes — `ByteBuffer`

Um buffer de bytes mutável e expansível, respaldado por memória alocada com
`malloc`. Use-o para construir payloads binários (formatos de rede, corpos HTTP
de saída) sem a alocação por-`concat` que os operadores de string disparam. A
capacidade dobra no crescimento, portanto as inserções têm custo amortizado O(1).

### Struct

```glide
pub struct ByteBuffer {
    pub data: *u8,   // armazenamento bruto de bytes (passe a syscall de escrita do lado C)
    pub len: i32,    // número de bytes válidos; sempre <= cap
    pub cap: i32,    // capacidade alocada; sempre >= len
}
```

`data` é público de propósito: protocolos binários (HTTP/2, TLS, formatos de
rede personalizados) podem passar o ponteiro mais `len` diretamente para um `write`
em C.

### Métodos

Os métodos recebem um receptor idiomático `self` (a forma explícita
`self: *ByteBuffer` ainda compila).

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `new` | `pub fn new() -> *ByteBuffer` | Aloca um buffer vazio com capacidade inicial de 16 bytes. |
| `with_capacity` | `pub fn with_capacity(n: i32) -> *ByteBuffer` | Buffer vazio pré-dimensionado para pelo menos `n` bytes sem realocar. |
| `from_string` | `pub fn from_string(s: string) -> *ByteBuffer` | Buffer novo com os bytes de `s`. Inversa de `as_string`. |
| `free` | `pub fn free(self)` | Libera o buffer de dados e a struct. O ponteiro fica inválido após isso. |
| `len` | `pub fn len(self) -> i32` | Bytes atualmente no buffer. |
| `cap` | `pub fn cap(self) -> i32` | Capacidade alocada (`>= len()`). |
| `push` | `pub fn push(self, b: u8)` | Acrescenta um byte; realoca quando cheio. |
| `push_str` | `pub fn push_str(self, s: string)` | Acrescenta cada byte de `s` (sem NUL ao final). |
| `push_int` | `pub fn push_int(self, n: i64)` | Acrescenta o texto decimal de um inteiro. |
| `push_bytes` | `pub fn push_bytes(self, src: *u8, n: i32)` | Acrescenta `n` bytes brutos lidos de `src`. |
| `push_buf` | `pub fn push_buf(self, other: *ByteBuffer)` | Acrescenta cada byte de outro buffer. |
| `push_codepoint` | `pub fn push_codepoint(self, cp: i32)` | Acrescenta a codificação UTF-8 (1–4 bytes) de um codepoint Unicode. |
| `at` | `pub fn at(self, i: i32) -> u8` | Lê o byte no índice `i`. Sem verificação de limites. |
| `clear` | `pub fn clear(self)` | Redefine `len` para 0; capacidade preservada para reutilização. |
| `as_string` | `pub fn as_string(self) -> string` | Materializa os bytes como uma string nova e independente (uma cópia). |
| `to_string` | `pub fn to_string(self) -> string` | Igual a `as_string`; a forma idiomática de finalizar a construção de uma string. |

### Construindo e inspecionando um buffer

```glide
import stdlib::bytes::*;

fn main() -> i32 {
    let b: *ByteBuffer = ByteBuffer::new();
    defer b.free();

    println!(b.cap());            // 16 (capacidade inicial)

    b.push_str("hello, ");
    b.push_str("world");
    b.push(33 as u8);             // '!'

    println!(b.len());            // 13

    let first: u8 = b.at(0);
    println!(first as i32);       // 104 = 'h'

    println!(b.as_string());      // "hello, world!"

    // Inserindo além da capacidade inicial para forçar realocação.
    let mut i: i32 = 0;
    while i < 50 { b.push(65 as u8); i = i + 1; }
    println!(b.len());            // 63
    println!(b.cap() >= b.len()); // true

    b.clear();
    println!(b.len());            // 0 (capacidade é preservada)

    return 0;
}
```

### Passando o ponteiro bruto para uma syscall

`data` + `len` são exatamente o que um `write` em C espera — construa o payload
uma vez, depois passe o ponteiro.

```glide
import stdlib::bytes::*;

fn main() -> i32 {
    let req: *ByteBuffer = ByteBuffer::new();
    defer req.free();

    req.push_str("GET / HTTP/1.1\r\n");
    req.push_str("Host: example.com\r\n");
    req.push_str("\r\n");

    let p: *u8 = req.data;        // passe `p` + `req.len` para um write()
    let n: i32 = req.len;
    println!(n);

    return 0;
}
```

> [!mistake]
> `at` **não faz verificação de limites** — ler no índice igual ou maior que
> `len()` é comportamento indefinido. `as_string` (e seu apelido `to_string`)
> agora retorna uma cópia nova e independente dos bytes, então o resultado
> permanece válido após um `push` / `clear` / `free` posterior. (As strings do
> Glide carregam um cabeçalho de comprimento, então um ponteiro bruto de buffer
> não pode ser devolvido como string — ele precisa ser copiado.)

> [!note]
> Sempre emparelhe `ByteBuffer::new()` com `defer b.free();`. O buffer é um
> ponteiro bruto, não um `let v*` com descarte automático, portanto o compilador
> não o liberará para você.

## compress — gzip / zlib / DEFLATE

Compressão e descompressão, ambas implementadas **nativamente em Glide** — uma
porta direta do inflater de referência canônico (`puff.c`) mais um codificador
LZ77 + Huffman fixo. **Não há `-lz`** nem qualquer linkagem com zlib; o módulo
existe para que o gerenciador de pacotes possa baixar e desempacotar os tarballs
gzip do codeload do GitHub sem nenhuma dependência de C.

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `gzip_encode` | `pub fn gzip_encode(input: string, in_len: i32, out_len: *i32) -> *void` | Comprime `in_len` bytes com um wrapper gzip. Retorna um buffer alocado com `malloc`; a contagem de bytes comprimidos é escrita através de `out_len`. |
| `gzip_decode` | `pub fn gzip_decode(input: string, in_len: i32, out_len: *i32) -> *void` | Descomprime um buffer gzip/zlib/DEFLATE cru. Detecta o wrapper automaticamente. Retorna um buffer alocado com `malloc`; a contagem de bytes decodificados é escrita através de `out_len`. |

Ambas recebem o comprimento da entrada explicitamente e retornam um buffer
alocado com `malloc` mais a contagem de bytes de saída através de `out_len`. O
ponteiro retornado é `null` em qualquer erro (e `out_len` é definido como `0`).
Em caso de sucesso, o chamador é dono do buffer: libere-o com `free`, ou
envolva-o com o interno `__glide_string_from_buf(buf, out_len)` (que copia para
memória rastreada pela arena) e libere o original. `gzip_encode` escreve gzip
padrão, decodificável por qualquer inflater; `gzip_decode` aceita streams gzip,
zlib **e** DEFLATE cru.

```glide
import stdlib::compress::*;

extern fn __glide_string_from_buf(buf: *void, n: i32) -> string;

fn main() -> i32 {
    let msg: string = "hello hello hello hello hello world";

    // Comprime.
    let mut clen: i32 = 0;
    let cbuf: *void = gzip_encode(msg, msg.len(), &clen);
    if cbuf == null { return 1; }
    let gz: string = __glide_string_from_buf(cbuf, clen);
    free(cbuf);
    println!(clen);                          // contagem de bytes comprimidos

    // Descomprime o gzip que acabamos de produzir.
    let mut dlen: i32 = 0;
    let dbuf: *void = gzip_decode(gz, clen, &dlen);
    if dbuf == null { return 1; }            // null em qualquer erro de decodificação
    let round: string = __glide_string_from_buf(dbuf, dlen);
    free(dbuf);

    if round.eq(msg) { println!("round-trip ok"); }

    return 0;
}
```

> [!note]
> Ambas as funções recebem o comprimento da entrada explicitamente (`in_len`) em
> vez de chamar `strlen`, portanto são seguras para dados binários — passe a
> contagem de bytes que você obteve de `fs_read_bytes`/da rede, não `input.len()`
> se o buffer puder conter NULs. `__glide_string_from_buf` é um extern interno;
> declare-o você mesmo (como mostrado) quando precisar dos bytes de volta como
> `string`.

> [!tip]
> O buffer de saída de `gzip_decode` começa com `4 * in_len + 64` bytes e dobra
> sob demanda, então taxas de compressão muito altas ainda têm sucesso em vez de
> falhar por um chute pequeno demais.

## tar — extração em memória

Um leitor USTAR / GNU tar. Ele recebe um arquivo compactado mantido em memória
como uma `string` do Glide (seguro para binários quando produzido por
`__glide_string_from_buf`) e escreve cada entrada em `out_dir`.

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `tar_extract` | `pub fn tar_extract(data: string, n: i32, out_dir: string, strip_components: i32) -> i32` | Extrai `n` bytes de `data` tar para `out_dir`. Retorna a contagem de arquivos regulares escritos, ou `-1` se uma escrita falhar. |

`strip_components` corresponde ao `--strip-components` do GNU tar: descarta esse
número de segmentos de caminho separados por `/` (ou `\`) iniciais de cada nome
de entrada antes de escrever. Os tarballs do GitHub codeload envolvem tudo sob
um diretório de nível superior `<repo>-<sha>/`, então chamadores que baixam de
lá passam `strip_components = 1`. Uma entrada com menos segmentos do que
`strip_components` é silenciosamente ignorada.

Tipos de entrada reconhecidos:

| Byte de tipo | Significado | Ação |
| --- | --- | --- |
| `'0'` / `0x00` | Arquivo regular | Escrito no disco (diretórios pai criados) |
| `'5'` | Diretório | `mkdir -p` |
| `'L'` | Nome longo GNU | Armazenado em buffer para o próximo cabeçalho |
| `'x'` / `'g'` | Cabeçalho pax estendido | Ignorado |

O pipeline típico é fetch -> `gzip_decode` -> `tar_extract`:

```glide
import stdlib::compress::*;
import stdlib::tar::*;
import stdlib::fs::*;

extern fn __glide_string_from_buf(buf: *void, n: i32) -> string;

fn main() -> i32 {
    let mut raw_len: i32 = 0;
    let payload: string = fs_read_bytes("repo.tar.gz", &raw_len);
    if raw_len <= 0 { return 1; }

    // Descomprime o wrapper gzip.
    let mut out_len: i32 = 0;
    let buf: *void = gzip_decode(payload, raw_len, &out_len);
    if buf == null { return 1; }
    let decoded: string = __glide_string_from_buf(buf, out_len);
    free(buf);

    // Extrai, removendo o diretório inicial <repo>-<sha>/.
    let n: i32 = tar_extract(decoded, out_len, "/tmp/extract", 1);
    if n < 0 { return 1; }                   // -1 = falha na escrita de um arquivo
    println!(n);                             // arquivos regulares escritos

    // Ou mantém os caminhos completos com strip_components = 0.
    let m: i32 = tar_extract(decoded, out_len, "/tmp/full", 0);
    println!(m);

    return 0;
}
```

> [!note]
> Passe o comprimento em bytes de `out_len` do `gzip_decode` (não
> `decoded.len()`) como argumento `n`: o padding NUL de um arquivo tar fica bem
> antes das entradas reais de arquivos, então comprimentos baseados em `strlen`
> truncariam o arquivo. `tar_extract` cria `out_dir` e todos os diretórios pai
> de cada entrada conforme necessário.

> [!tip]
> A leitura para no primeiro bloco de 512 bytes composto inteiramente por zeros
> (o marcador de fim de arquivo do tar), então o padding final nunca produz
> arquivos espúrios.
