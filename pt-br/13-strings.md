<!-- desc: Referência para o tipo string embutido do Glide: inspeção, busca, fatiamento, divisão, transformação e métodos de parsing. -->

# Strings

`string` é um primitivo embutido do Glide. Uma `string` é uma sequência de bytes
imutável, codificada em UTF-8. Todos os métodos listados aqui são declarados com
`impl string { ... }` e operam sobre bytes brutos — deslocamentos de índice, `len`
e `cmp` são baseados em bytes, portanto o ASCII se comporta de forma intuitiva,
enquanto sequências UTF-8 de múltiplos bytes são ordenadas e indexadas pelos seus
bytes brutos.

> [!note]
> Uma `string` carrega um cabeçalho de comprimento logo antes dos seus bytes (um
> layout no estilo SDS), portanto `.len()` é uma leitura **O(1)** em vez de uma
> varredura de bytes, e igualdade/concatenação usam esse comprimento armazenado.
> Esta é apenas uma propriedade de desempenho — o comportamento permanece o mesmo,
> e uma `string` ainda é passada para o C como um `const char*` terminado em NUL.

> [!note]
> Strings são imutáveis. Cada método de transformação (`trim`, `replace`,
> `to_upper`, `repeat`, `concat`, …) retorna uma **nova** `string` em vez de
> modificar a original.

## Importação

Nenhuma importação necessária — `string` é um tipo primitivo embutido. Os métodos
estão sempre no escopo.

```glide
fn main() -> i32 {
    let s: string = "hello";
    println!(s.len());   // 5
    return 0;
}
```

## Catálogo de métodos

Toda a superfície pública de `impl string`, incluindo os auxiliares de runtime
(`len`/`at`/`eq`/`concat`/`substring`) sobre os quais os métodos são construídos:

| Método | Assinatura | Retorna |
| --- | --- | --- |
| `is_empty` | `pub fn is_empty(self: string) -> bool` | `bool` |
| `len` | runtime — `self.len()` | `i32` (bytes) |
| `eq` | runtime — `self.eq(other)` | `bool` |
| `at` | runtime — `self.at(i)` | `char` |
| `cmp` | `pub fn cmp(self: string, other: string) -> i32` | `i32` (sinal) |
| `contains` | `pub fn contains(self: string, sub: string) -> bool` | `bool` |
| `index_of` | `pub fn index_of(self: string, sub: string) -> i32` | `i32` (`-1` se ausente) |
| `starts_with` | `pub fn starts_with(self: string, pre: string) -> bool` | `bool` |
| `ends_with` | `pub fn ends_with(self: string, suf: string) -> bool` | `bool` |
| `substring` | runtime — `self.substring(a, b)` | `string` |
| `split` | `pub fn split(self: string, sep: string) -> *Vector<string>` | `*Vector<string>` |
| `replace` | `pub fn replace(self: string, find: string, repl: string) -> string` | `string` |
| `trim` | `pub fn trim(self: string) -> string` | `string` |
| `trim_left` | `pub fn trim_left(self: string) -> string` | `string` |
| `trim_right` | `pub fn trim_right(self: string) -> string` | `string` |
| `to_upper` | `pub fn to_upper(self: string) -> string` | `string` |
| `to_lower` | `pub fn to_lower(self: string) -> string` | `string` |
| `repeat` | `pub fn repeat(self: string, n: i32) -> string` | `string` |
| `reverse` | `pub fn reverse(self: string) -> string` | `string` |
| `concat` | runtime — `self.concat(other)` (também `a + b`) | `string` |
| `as_bytes` | `pub fn as_bytes(self: string) -> []u8` | `[]u8` (visão sem cópia) |
| `parse_int` | `pub fn parse_int(self: string) -> i32` | `i32` (`0` em falha) |
| `try_parse_int` | `pub fn try_parse_int(self: string) -> !i32` | `!i32` |
| `try_parse_float` | `pub fn try_parse_float(self: string) -> !f64` | `!f64` |
| `try_parse_bool` | `pub fn try_parse_bool(self: string) -> !bool` | `!bool` |

## Inspeção e comparação

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `is_empty` | `pub fn is_empty(self: string) -> bool` | `true` quando a string tem zero bytes. |
| `len` | auxiliar de runtime — `self.len()` | Comprimento da string em **bytes** (não em code points). Armazenado no cabeçalho da string, portanto isto é O(1). |
| `eq` | auxiliar de runtime — `self.eq(other)` | Igualdade byte a byte; retorna `bool`. |
| `at` | auxiliar de runtime — `self.at(i)` | Byte no deslocamento `i` como um `char`; use `.to_int()` para obter seu valor numérico. |
| `cmp` | `pub fn cmp(self: string, other: string) -> i32` | Comparação lexicográfica byte a byte: negativo se `self` vem primeiro, `0` se igual, positivo se vem depois. |

`is_empty` é apenas `self.len() == 0`:

```glide
"".is_empty();        // true
" ".is_empty();       // false  (um espaço é um byte)
"abc".is_empty();     // false
```

`cmp` compara byte a byte. Para ASCII, isso equivale à ordem por code point; em
caso de prefixo comum, a string mais longa vem depois da mais curta. A implementação
retorna exatamente `-1`, `0` ou `1`:

```glide
"apple".cmp("banana");   // -1
"banana".cmp("apple");   //  1
"apple".cmp("apple");    //  0
"apple".cmp("app");      //  1   (mais longa vence no prefixo)
```

> [!note]
> `==` e `!=` comparam strings **por bytes** — `"a" == "b"` é uma comparação de
> valor real, e os operadores de ordenação `< <= > >=` estão ligados ao `cmp`
> embutido. (O antigo problema de igualdade por ponteiro e o lint `string-eq-op`
> foram removidos.) `.eq(other)` e `.cmp(other)` continuam disponíveis como
> chamadas de método explícitas; use `.cmp` diretamente quando quiser o sinal de
> três vias de uma só vez.

Os operadores são o idioma do dia a dia:

```glide
fn main() -> i32 {
    println!("abc" == "abc");        // true
    println!("abc" != "xyz");        // true
    println!("apple" < "banana");    // true  (ordem de bytes)
    return 0;
}
```

`cmp` ainda é útil quando você quer os três resultados de uma única chamada —
ramifique pelo seu sinal com `if/else`:

```glide
fn order(a: string, b: string) -> string {
    if a < b { return "${a} < ${b}"; }
    if a > b { return "${a} > ${b}"; }
    return "${a} == ${b}";
}

fn main() -> i32 {
    println!(order("apple", "banana"));   // apple < banana
    println!(order("pear", "pear"));      // pear == pear
    return 0;
}
```

Um programa de inspeção completo — note que `at(i)` retorna um `char`, portanto
chame `.to_int()` para obter seu valor em bytes:

```glide
fn main() -> i32 {
    let s: string = "hello";
    println!(s.len());            // 5
    println!(s.is_empty());       // false
    println!("".is_empty());      // true
    println!(s.eq("hello"));      // true
    println!("apple".cmp("banana"));  // -1
    let c: char = s.at(0);
    println!(c.to_int());         // 104 ('h')
    return 0;
}
```

## Busca

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `contains` | `pub fn contains(self: string, sub: string) -> bool` | `true` quando `sub` aparece em qualquer posição de `self`. |
| `index_of` | `pub fn index_of(self: string, sub: string) -> i32` | Deslocamento em bytes da primeira ocorrência de `sub`, ou `-1` se ausente. Uma needle vazia retorna `0`. |
| `starts_with` | `pub fn starts_with(self: string, pre: string) -> bool` | `true` quando `self` começa com `pre` byte a byte. |
| `ends_with` | `pub fn ends_with(self: string, suf: string) -> bool` | `true` quando `self` termina com `suf` byte a byte. |

Os quatro métodos diferenciam maiúsculas de minúsculas. `contains` é definido como
`self.index_of(sub) >= 0`. `index_of` faz uma varredura ingênua da esquerda para a
direita e retorna o deslocamento da **primeira** ocorrência.

```glide
fn main() -> i32 {
    let url: string = "https://example.com/report.pdf";
    println!(url.contains("example"));        // true
    println!(url.index_of("example"));        // 8
    println!(url.index_of("missing"));        // -1
    println!(url.starts_with("https://"));    // true
    println!(url.ends_with(".pdf"));          // true
    println!(url.ends_with(".PDF"));          // false (diferencia maiúsculas)
    return 0;
}
```

> [!tip]
> Para fazer uma busca sem diferenciar maiúsculas de minúsculas, converta os dois
> lados para minúsculas primeiro:
> `haystack.to_lower().contains(needle.to_lower())`.

```glide
fn icontains(hay: string, needle: string) -> bool {
    return hay.to_lower().contains(needle.to_lower());
}

fn main() -> i32 {
    println!(icontains("Report.PDF", "pdf"));   // true
    println!(icontains("Report.PDF", "xml"));   // false
    return 0;
}
```

> [!note]
> `index_of` retorna `0` para uma needle **vazia** e `-1` quando a needle é mais
> longa que a haystack. Como uma ocorrência pode legitimamente estar no deslocamento
> `0`, teste com `>= 0` (que é o que `contains` faz) — nunca como valor booleano.

## Fatiamento e divisão

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `substring` | auxiliar de runtime — `self.substring(a, b)` | Bytes no intervalo semi-aberto `[a, b)`. |
| `split` | `pub fn split(self: string, sep: string) -> *Vector<string>` | Divide a cada ocorrência de `sep`. Um `sep` vazio produz um fragmento por byte. |

`substring(a, b)` retorna os bytes do deslocamento `a` até (não incluindo) `b`.

`split` retorna um `*Vector<string>` (consulte a referência de
[Vector](./vector) para `.len()`, `.get(i)`, iteração etc.). Dois separadores
adjacentes produzem um fragmento vazio entre eles; um separador vazio divide em
um fragmento por byte, o que é útil para percorrer caracteres.

```glide
fn main() -> i32 {
    let s: string = "a,b,c";
    println!(s.substring(0, 1));   // "a"
    println!(s.substring(2, 3));   // "b"

    let parts: *Vector<string> = s.split(",");
    println!(parts.len());         // 3
    println!(parts.get(1));        // "b"

    let chars: *Vector<string> = "abc".split("");
    println!(chars.len());         // 3   ["a", "b", "c"]
    return 0;
}
```

```text
"a,,b".split(",").len();   // 3   (o fragmento do meio é "")
```

### `split` → loop

O padrão mais comum é usar `split` e depois iterar o vetor resultante, aplicando
trim ou parsing em cada campo:

```glide
fn main() -> i32 {
    let csv: string = "  alice , bob ,carol  ";
    let parts: *Vector<string> = csv.split(",");
    for let i: i32 = 0; i < parts.len(); i++ {
        let field: string = parts.get(i).trim();
        println!(i, field);
    }
    return 0;
}
```

```text
0 alice
1 bob
2 carol
```

### Percorrendo bytes com `at`

Para uma única passagem sobre os bytes, não é necessário usar `split("")` — indexe
com `at(i)` e inspecione o valor numérico. O exemplo abaixo conta dígitos ASCII:

```glide
fn main() -> i32 {
    let s: string = "ab12c3";
    let mut digits: i32 = 0;
    for let i: i32 = 0; i < s.len(); i++ {
        let c: i32 = s.at(i).to_int();
        if c >= 48 && c <= 57 { digits = digits + 1; }
    }
    println!(digits);   // 3
    return 0;
}
```

## Transformação

Todos os métodos desta seção retornam uma `string` completamente nova.

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `replace` | `pub fn replace(self: string, find: string, repl: string) -> string` | Substitui cada ocorrência não sobreposta de `find` por `repl`. Um `find` vazio retorna `self` sem alteração. |
| `trim` | `pub fn trim(self: string) -> string` | Remove espaços em branco (espaço, tab, CR, LF, FF, VT) de ambas as extremidades. |
| `trim_left` | `pub fn trim_left(self: string) -> string` | Remove apenas os espaços em branco do início. |
| `trim_right` | `pub fn trim_right(self: string) -> string` | Remove apenas os espaços em branco do final. |
| `to_upper` | `pub fn to_upper(self: string) -> string` | Converte letras ASCII para maiúsculas; bytes não-ASCII passam sem alteração. |
| `to_lower` | `pub fn to_lower(self: string) -> string` | Converte letras ASCII para minúsculas; bytes não-ASCII passam sem alteração. |
| `repeat` | `pub fn repeat(self: string, n: i32) -> string` | Concatena `self` consigo mesmo `n` vezes. Retorna `""` quando `n <= 0`. |
| `reverse` | `pub fn reverse(self: string) -> string` | Retorna uma nova string com os caracteres em ordem invertida. Consciente de codepoints: caracteres UTF-8 de múltiplos bytes são mantidos intactos. |
| `concat` | auxiliar de runtime — `self.concat(other)` | Une duas strings em uma nova string. O operador `+` é lowered para isto. |

`replace` casa da esquerda para a direita e não sobrepõe ocorrências, portanto
`"aaaa".replace("aa", "b")` produz `"bb"`. O conjunto de espaços em branco
reconhecido por `trim*` é: espaço (0x20), tab (0x09), LF (0x0A), CR (0x0D),
FF (0x0C) e VT (0x0B).

`reverse` inverte por codepoint Unicode, não por byte, portanto caracteres UTF-8
de múltiplos bytes permanecem intactos — `"áé".reverse()` é `"éá"`, nunca mojibake:

```glide
"abc".reverse();      // "cba"
"héllo".reverse();    // "olléh"
```

```glide
fn main() -> i32 {
    println!("hello world".replace("world", "there"));  // "hello there"
    println!("aaaa".replace("aa", "b"));                // "bb"

    println!("  hello  ".trim());        // "hello"
    println!("   hello".trim_left());    // "hello"
    println!("hello   ".trim_right());   // "hello"

    println!("Hello, World!".to_upper());  // "HELLO, WORLD!"
    println!("Hello, World!".to_lower());  // "hello, world!"

    println!("ab".repeat(3));   // "ababab"
    println!("-".repeat(10));   // "----------"

    println!("foo".concat("bar"));  // "foobar"
    return 0;
}
```

### Construindo strings

A forma idiomática de montar texto é a **interpolação `${}`**: qualquer `${expr}`
dentro de um literal de string é inserido no lugar, e funciona igualmente em
`println!`, `print!` e `format!` (todos são lowered para a mesma interpolação —
`format!` apenas retorna a `string` em vez de imprimi-la). A interpolação aceita
qualquer tipo imprimível, então raramente é preciso converter ou concatenar à mão:

```glide
fn main() -> i32 {
    let name: string = "world";
    let count: i32 = 42;
    println!("hello ${name}!");             // hello world!
    let line: string = format!("x = ${count}");
    println!(line);                         // x = 42
    return 0;
}
```

Para colar duas strings, o operador `+` (ou o auxiliar `concat` que ele chama)
retorna uma nova string. Para unir elementos com um separador, pule o separador
no primeiro elemento:

```glide
fn join(parts: *Vector<string>, sep: string) -> string {
    let mut out: string = "";
    for let i: i32 = 0; i < parts.len(); i++ {
        if i > 0 { out = out + sep; }
        out = out + parts.get(i);
    }
    return out;
}

fn main() -> i32 {
    let words: *Vector<string> = "a,b,c".split(",");
    println!(join(words, "-"));   // "a-b-c"
    return 0;
}
```

> [!tip]
> Prefira a interpolação `${}` a uma cadeia de `+`/`concat` — ela lê melhor e
> mistura valores não-string de graça. `println!(a, b)` também separa seus
> argumentos por espaço para saídas rápidas.

> [!note]
> Cada `+`/`concat` aloca uma nova string, portanto construir uma string longa com
> `out = out + ...` repetido em um loop é O(n²) em relação ao comprimento
> total. Isso é aceitável para tamanhos modestos; em caminhos críticos, minimize
> o número de partes. (Os intermediários efêmeros são recuperados automaticamente
> a custo zero — você nunca chama `.free()` em uma string.)

## Parsing

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `parse_int` | `pub fn parse_int(self: string) -> i32` | Parsing de inteiro decimal com sinal `+`/`-` opcional. Retorna `0` em **qualquer** falha. |
| `try_parse_int` | `pub fn try_parse_int(self: string) -> !i32` | Como `parse_int`, mas reporta falha como `err(...)`. |
| `try_parse_float` | `pub fn try_parse_float(self: string) -> !f64` | Faz parsing de um float decimal (sinal, partes inteira/fracionária, expoente `e` opcional). |
| `try_parse_bool` | `pub fn try_parse_bool(self: string) -> !bool` | Faz parsing exato de `"true"` ou `"false"` (diferencia maiúsculas de minúsculas). |

### `parse_int` vs `try_parse_int`

`parse_int` retorna `0` para entrada vazia, um sinal isolado ou qualquer byte
não-dígito — o que é ambíguo com um legítimo `"0"`. Use `try_parse_int` quando
for preciso distinguir "entrada inválida" de "o valor realmente era 0".

```glide
"42".parse_int();      // 42
"-7".parse_int();      // -7
"abc".parse_int();     // 0   (assim como "0" — cuidado)
```

`try_parse_int` expõe o motivo da falha — `"empty string"`, `"no digits"`
(um sinal isolado) ou `"non-digit byte"` — por meio do resultado `!i32`. Inspecione-o
com `.is_ok()` / `.is_err()`, obtenha o valor com `.unwrap()` / o erro com
`.unwrap_err()`, propague com `?` pós-fixo, ou forneça um valor padrão com `??`:

```glide
fn main() -> i32 {
    let r: !i32 = "42".try_parse_int();
    if r.is_ok() { println!(r.unwrap()); }   // 42

    let bad: !i32 = "abc".try_parse_int();
    if bad.is_err() { println!(bad.unwrap_err()); }   // "non-digit byte"
    return 0;
}
```

Você também pode usar `match` no resultado para tratar os dois casos de uma vez:

```glide
fn classify(s: string) -> string {
    let r: !i32 = s.try_parse_int();
    return match r {
        ok(v) => format!("ok: ${v}"),
        err(e) => format!("bad: ${e}"),
    };
}

fn main() -> i32 {
    println!(classify("42"));    // ok: 42
    println!(classify(""));      // bad: empty string
    println!(classify("-"));     // bad: no digits
    println!(classify("4x"));    // bad: non-digit byte
    return 0;
}
```

Em uma função (ou `main`) que retorna `!T`, o `?` pós-fixo propaga o erro e
`??` fornece um valor padrão:

```glide
fn main() -> !i32 {
    let n: i32 = "100".try_parse_int()?;
    let m: i32 = "23".try_parse_int()?;
    println!(n + m);   // 123

    let port: i32 = "8080".try_parse_int() ?? 80;
    println!(port);    // 8080
    return ok(0);
}
```

### `try_parse_float`

Aceita um sinal opcional, uma parte inteira, uma parte fracionária opcional
(`.NNN`) e um expoente opcional (`e[+-]NNN` / `E[+-]NNN`). A parte inteira ou a
fracionária podem estar vazias, mas ao menos um dígito deve estar presente no
total. Modos de falha: `"empty string"`, `"no digits"`, `"malformed exponent"` e
`"non-digit byte"`.

```glide
"3.14".try_parse_float();    // ok(3.14)
".5".try_parse_float();      // ok(0.5)
"1e3".try_parse_float();     // ok(1000.0)
"1e".try_parse_float();      // err("malformed exponent")
"abc".try_parse_float();     // err("non-digit byte")
```

### `try_parse_bool`

Aceita estritamente `"true"` ou `"false"`. Qualquer outra coisa — incluindo
`"True"`, `"1"` ou `"yes"` — é rejeitada com `err("not a bool")`.

```glide
"true".try_parse_bool();    // ok(true)
"false".try_parse_bool();   // ok(false)
"yes".try_parse_bool();     // err("not a bool")
```

Um programa que exercita `try_parse_float` e `try_parse_bool` com os métodos do
resultado:

```glide
fn main() -> i32 {
    let f: !f64 = "3.14".try_parse_float();
    if f.is_ok() { println!(f.unwrap()); }     // 3.14

    let g: !f64 = "1e3".try_parse_float();
    if g.is_ok() { println!(g.unwrap()); }     // 1000

    let bad: !f64 = "1e".try_parse_float();
    if bad.is_err() { println!(bad.unwrap_err()); } // malformed exponent

    let b: !bool = "true".try_parse_bool();
    if b.is_ok() { println!(b.unwrap()); }     // true

    let nb: !bool = "yes".try_parse_bool();
    if nb.is_err() { println!(nb.unwrap_err()); }  // not a bool
    return 0;
}
```

> [!mistake]
> Não use `parse_int` com entradas não confiáveis — uma string malformada e a
> string `"0"` resultam ambas em `0`. Use `try_parse_int` e verifique `.is_ok()`
> (ou propague com `?`) para que um valor inválido não se passe por zero.

## Semântica de bytes (UTF-8)

`len`, `at`, `substring`, `index_of` e `cmp` operam sobre **bytes brutos**, não
sobre code points Unicode. Texto ASCII se comporta de forma intuitiva, mas
sequências UTF-8 de múltiplos bytes contam como mais de um byte, e fatiar ou
indexar no meio de uma sequência a divide.

```glide
fn main() -> i32 {
    let s: string = "café";          // 'é' tem 2 bytes em UTF-8
    println!(s.len());                // 5 bytes, não 4 code points
    println!(s.substring(0, 3));      // "caf"
    println!("naive".to_upper());     // "NAIVE" (somente ASCII)
    return 0;
}
```

> [!note]
> `to_upper` / `to_lower` convertem apenas `A–Z` / `a–z` ASCII; todos os outros
> bytes (letras acentuadas, pontuação, sequências multibyte) passam sem alteração.
> `cmp` portanto ordena pelo valor do byte, o que coincide com a ordem por
> code point para ASCII, mas não para Unicode arbitrário.

Strings são **seguras para dados binários**: um NUL embutido é um byte legítimo,
não um terminador, então `substring` o preserva e `.len()` o conta. Escreva bytes
brutos com o escape `\xNN`, que tem **exatamente dois dígitos hexadecimais**:

```glide
fn main() -> i32 {
    let s: string = "a\x00b";        // três bytes, o do meio é NUL
    println!(s.len());                // 3
    println!(s.substring(0, 3).len());// 3 (o NUL sobrevive ao fatiamento)
    return 0;
}
```

### Fatias de bytes

`s.as_bytes()` devolve uma visão `[]u8` **compartilhada e sem cópia** sobre o
UTF-8 da string — sem alocação, sem cópia. Fatiar uma string por intervalo,
`s[lo..hi]`, também produz uma visão `[]u8` dos bytes no intervalo semi-aberto:
este é o `&str` do Glide, sem lifetimes. Ambos carregam um campo `.len` e são
verificados por limites na indexação (uma leitura fora do intervalo causa panic).

```glide
fn main() -> i32 {
    let s: string = "hello";
    let bytes: []u8 = s.as_bytes();
    println!(bytes.len);      // 5
    println!(bytes[0]);       // 104  ('h')

    let mid: []u8 = s[1..3];  // visão sem cópia de "el"
    println!(mid.len);        // 2
    println!(mid[0]);         // 101  ('e')
    return 0;
}
```

Consulte [Slices](./15-slices) para a história completa do fat-pointer `[]T`,
`as_slice` e intervalos inclusivos `..=`.

## UTF-8 & Unicode

`string` provê métodos para contar ou extrair codepoints Unicode apropriados em vez de bytes brutos:

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `char_count` | `pub fn char_count(self: string) -> i32` | Retorna o número de codepoints Unicode na string. |
| `chars` | `pub fn chars(self: string) -> *Vector<i32>` | Decodifica a string num vetor de codepoints inteiros. |

```glide
fn main() -> i32 {
    let s: string = "héllo😀";
    println!(s.len());           // 10 bytes
    println!(s.char_count());    // 6 codepoints

    let cps: *Vector<i32> = s.chars();
    println!(cps.len());         // 6
    println!(cps.get(5));        // 128512 (o emoji de rosto)
    return 0;
}
```

Ao construir strings dinamicamente de dados brutos, `stdlib::utf8` e `stdlib::bytes` provêm helpers estáticos no namespace `String` para validar e decodificar um `ByteBuffer` numa `string` do Glide:

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `String::from_utf8` | `pub fn from_utf8(b: *ByteBuffer) -> !string` | Valida e retorna uma string. Retorna `err` se `b` contiver UTF-8 inválido. |
| `String::from_utf8_lossy` | `pub fn from_utf8_lossy(b: *ByteBuffer) -> string` | Substitui sequências de bytes inválidas pelo caractere de substituição Unicode (U+FFFD). |
| `String::is_valid_utf8` | `pub fn is_valid_utf8(b: *ByteBuffer) -> bool` | Checa se o buffer contém apenas UTF-8 válido. |

```glide
import stdlib::bytes::*;
import stdlib::utf8::*;

fn main() -> i32 {
    let b: *ByteBuffer = ByteBuffer::new();
    b.push_codepoint(104);    // 'h'
    b.push_codepoint(128512); // 😀

    let r: !string = String::from_utf8(b);
    if r.is_ok() {
        println!(r.unwrap());      // "h😀"
    }
    return 0;
}
```

## Casos extremos em resumo

```glide
fn main() -> i32 {
    println!("a,,b".split(",").len());   // 3 (o fragmento do meio é "")
    println!("x".repeat(0));             // "" (n <= 0)
    println!("abc".replace("z", "?"));   // "abc" (sem correspondência)
    println!("abc".replace("", "?"));    // "abc" (find vazio é no-op)
    println!("abc".index_of(""));        // 0 (needle vazia)
    println!("aaaa".replace("aa", "b")); // "bb" (não sobreposto)
    return 0;
}
```

## Veja também

- [Vector](./vector) — o `*Vector<string>` retornado por `split`.
- [Formatting](./fmt) — `format!`/`println!` para montar saída a partir de valores
  mistos.
