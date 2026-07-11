<!-- desc: O sistema de tipos estático do Glide: inteiros por largura, floats, bool, strings, o trio let/mut/const, e um primeiro contato com structs, vectors e hashmaps. -->
# Tipos e bindings

> [!learn]
> Por que o Glide exige que você declare o tipo de cada variável. Os tipos inteiros e qual deles usar. A diferença entre `let`, `mut` e `const`. Strings, structs, vectors, hashmaps — os valores que seu programa vai passar a vida toda movimentando.

Em Python ou JavaScript, `x = 7` simplesmente funciona: a linguagem descobre em tempo de execução que `x` é um número. O Glide é diferente. Todo valor tem um **tipo** que o compilador conhece *antes* do programa rodar, e você geralmente escreve o tipo ao lado do nome. A recompensa por ser explícito é que o compilador consegue pegar uma enorme classe de bugs — passar uma string onde você queria um número, ler um campo que não existe — antes de você colocar o código em produção.

## Bindings: `let`, `mut`, `const`

A coisa mais simples que você pode fazer é vincular um valor a um nome:

```glide
let x: i32 = 42;
```

Leia isso como "que exista uma variável chamada `x` do tipo `i32` com o valor `42`." `i32` é abreviação de "inteiro de 32 bits com sinal" — mais sobre larguras em um momento.

Por padrão, bindings com `let` são **imutáveis**: uma vez que você atribuiu o valor, ele não pode mudar.

```glide
let x: i32 = 42;
x = 7;        // ✗ erro: `x` não é mutável
```

Se você precisar mesmo mudar o valor depois, adicione `mut`:

```glide
let mut count: i32 = 0;
count = count + 1;   // ✓ count é mutável
count = count + 1;
```

O `mut` é **por binding**. Quando um `let` desempacota uma **tupla** (um grupo fixo de valores retornados juntos), cada nome recebe o seu próprio `mut`, então você pode tornar uma parte reatribuível enquanto o resto permanece fixo:

```glide
let (mut lo, hi) = bounds();   // lo é mutável, hi não
lo = lo + 1;
```

### Atribuição composta

Escrever `count = count + 1` repetidamente fica verboso. O Glide tem os **operadores de atribuição composta** de sempre — eles leem e escrevem o binding em um único passo, então só funcionam sobre um valor `mut`. `x += 3;` é exatamente uma abreviação de `x = x + 3;`.

```glide
let mut x: i32 = 12;
x += 3;     // 15
x %= 4;     // 3
x <<= 2;    // 12
```

O conjunto completo é `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=` e `>>=`. Há também `x++` e `x--` (pós-incremento e pós-decremento), que você verá com mais frequência controlando o contador de um laço `for`.

> [!tip] Use `let` por padrão, opte por `mut` quando necessário
> Um erro comum para quem vem do Python (onde toda variável é mutável) é colocar `mut` em tudo. Resista: quanto mais bindings são imutáveis, mais fácil é raciocinar sobre o programa. Recorra ao `mut` somente quando você tiver decidido "sim, este valor realmente muda ao longo do tempo."

`const` é para valores fixos em tempo de compilação — conhecidos antes mesmo de o programa começar a rodar:

```glide
const MAX_RETRIES: i32 = 5;
const GREETING: string = "hello";
```

O compilador embute esses valores no binário. Eles não podem depender de entrada do usuário, conteúdo de arquivos ou qualquer outra coisa que só é conhecida em tempo de execução.

### Inferência de tipos

Você pode omitir o tipo quando o lado direito deixa isso óbvio:

```glide
let n = 42;          // inferido como i32
let pi = 3.14;       // inferido como f64
let name = "glide";  // inferido como string
let port = parse("80")?; // inferido como i32 (desempacota !i32)
```

Mas nas assinaturas de funções (parâmetros e tipo de retorno), os tipos são **obrigatórios**. O raciocínio é: assinaturas são documentação; surpresas não ajudam. Você verá isso no próximo capítulo.

## Inteiros, especificados pela largura

O Glide não oferece um `int` genérico. Você escolhe uma largura que corresponda ao que o valor vai armazenar:

```glide
let a: i8   = -100;             // -128 .. 127
let b: i16  = 30_000;           // ±32K
let c: i32  = 2_000_000_000;    // ±2 bilhões — o padrão habitual
let d: i64  = 9_000_000_000;    // ±9 quintilhões
let e: i128 = 170_141_183_460_469_231_731_687_303_715_884_105_727;

let p: u8   = 255;              // sem sinal: 0 .. 255 (sem negativos)
let q: u16  = 65535;
let r: u32  = 4_000_000_000;
let s: u64  = 18_000_000_000_000_000_000;
let t: u128 = 340_282_366_920_938_463_463_374_607_431_768_211_455;
```

O `i` significa **com sinal** (pode ser negativo), o `u` significa **sem sinal** (apenas zero e acima). O número é a largura em bits — um número maior = intervalo maior = mais memória usada por valor. `i8`/`i16`/`i32`/`i64` e suas contrapartes `u` são o conjunto do dia a dia; `i128` e `u128` são inteiros de 128 bits nativos para quando você precisar deles.

> [!note] `int` acabou — diga a largura
> Se você já viu código Glide mais antigo (ou vem do C), pode tentar usar `int`, `uint`, `long`, `ulong` ou `float`. Essas grafias estão **aposentadas** — o compilador as rejeita como tipos desconhecidos e sugere o nome canônico (`int` → `i32`, `uint` → `u32`, `long` → `i64`, `ulong` → `u64`, `float` → `f64`). Os editores expõem isso como uma correção de um clique, e o `glide fix` aplica a correção para você. Não existe inteiro de largura genérica no Glide: todo inteiro diz exatamente o tamanho que tem.

### Inteiros de 256 bits

Para o caso raro em que nem 128 bits são suficientes — criptografia de inteiros grandes, hashes, esse tipo de coisa — `i256` e `u256` são **tipos de software de primeira classe**. Eles não são uma largura de hardware, então você não escreve um literal puro; você constrói um a partir de um inteiro menor com `::from`, e a aritmética e as comparações usuais funcionam no resultado:

```glide
let base: u256 = u256::from(1_000_000_000);
let max:  u256 = u256::MAX;
```

> [!note] Por que expor a largura?
> O Python esconde isso e usa inteiros arbitrariamente grandes de forma transparente. É conveniente, mas tem custo de desempenho (toda soma aloca memória) e oculta informações importantes: em um protocolo de rede, a especificação diz "este campo tem 4 bytes sem sinal" e você precisa que a linguagem corresponda exatamente. Linguagens de sistemas te dão esse controle.

Sublinhados em literais numéricos são apenas um recurso visual — `1_000_000` é o mesmo que `1000000`. Literais podem ser **decimais**, **hexadecimais** ou **binários**:

```glide
let mask: u32  = 0xFFFF_0000;      // hex
let bits: u8   = 0b1010_1100;      // binário
let count: i32 = 1_000_000;        // decimal simples
```

Um literal decimal também pode carregar um **sufixo de tipo** que fixa seu tipo ali mesmo, dispensando por completo a anotação `: T`:

```glide
let byte = 200u8;    // um u8
let big  = 5i64;     // um i64
let word = 65000u16; // um u16
```

Isso é útil quando um valor seria inferido como `i32`, mas você precisa de uma largura específica — por exemplo, um argumento que você vai passar para uma função que espera um `u8`. (O sufixo só se aplica a literais decimais; um literal hexadecimal ou binário recebe sua largura da anotação.)

**Não há conversões implícitas de redução de largura**. Para ir de `i64` para `i32`, você escreve a conversão explicitamente com `as`:

```glide
let big: i64 = 100;
let small: i32 = big as i32;
```

> [!mistake] Não use `i64` "por precaução"
> Um reflexo comum de quem vem do Python é usar o maior inteiro em todo lugar. Não faça isso — `i32` é o padrão certo. Use `i64` quando o valor puder razoavelmente ultrapassar 2 bilhões (tamanhos de arquivo, timestamps, contagens grandes), ou `i8`/`u8` quando estiver trabalhando com bytes. Escolher a largura certa faz parte do design.

## Floats

Duas larguras: `f32` (cerca de 7 dígitos decimais de precisão) e `f64` (cerca de 15). `f64` é o padrão para literais decimais sem anotação — é o que você vai querer quase sempre. (Escreva `f64`, não `float` — a antiga grafia `float` está aposentada, veja a nota acima.)

```glide
let g: f32 = 1.5;
let h: f64 = 2.718281828;
```

O Glide **não** converte inteiros para floats automaticamente. `let x: f64 = 1;` é um erro — escreva `1.0` ou `1 as f64`.

## Booleanos

`bool` armazena `true` ou `false`. É um tipo de verdade, distinto de inteiros — `if 1 { ... }` é rejeitado pelo compilador.

```glide
let ready: bool = true;
let done:  bool = false;

if ready && !done {
    println!("go");
}
```

Os operadores são `&&` (e), `||` (ou), `!` (não).

## Strings

`string` é uma sequência de bytes UTF-8 — o tipo de texto. Literais entre aspas duplas com as sequências de escape usuais (`\n`, `\t`, `\"`, `\\`):

```glide
let s: string = "hello, glide";
println!(s);
println!("length:",  s.len());
println!("upper:",   s.to_upper());
println!("first 5:", s.substring(0, 5));
```

Dentro de um literal, `${expr}` interpola uma expressão — o mesmo padrão dos template literals do JavaScript:

```glide
let n: i32 = 7;
let msg: string = "got ${n} results";
```

Alguns métodos de string que você vai usar bastante: `.len()`, `.eq(other)`, `.contains(sub)`, `.starts_with(p)`, `.ends_with(s)`, `.trim()`, `.to_upper()`, `.to_lower()`, `.split(sep)`, `.replace(find, repl)`, `.substring(start, end)`, `.index_of(sub)`, `.concat(other)`.

> [!tip] `.eq(...)` vs `==`
> Os dois funcionam para comparar strings. `s.eq("foo")` lê-se como "s é igual a 'foo'", o que fica mais próximo da intenção do que `==`. O código da base mistura os dois — escolha um estilo e seja consistente.

## Ponteiros

É aqui que o Glide começa a se diferenciar do Python de forma visível. Um **ponteiro** é um valor que armazena o endereço de outro valor. O tipo `*T` significa "ponteiro para um T."

```glide
let x: i32 = 42;
let p: *i32 = &x;     // & significa "obtenha o endereço de"
println!(*p);          // * significa "siga o ponteiro"  → 42
```

Você não vai escrever `&x` e `*p` com frequência para escalares. Onde ponteiros aparecem em todo lugar é em **objetos alocados no heap** — valores que vivem no heap porque crescem em tempo de execução:

```glide
let v: *Vector<i32> = Vector::new();
v.push(1);
v.push(2);
```

Aqui, `Vector::new()` aloca um novo vector no heap e devolve um ponteiro para ele. Você pode chamar métodos diretamente pelo ponteiro (`v.push(...)`); o Glide descobre sozinho quando desreferenciar.

[Modelo de memória](/book/05-memory-model) é o capítulo inteiro dedicado a explicar como isso funciona sem precisar de um coletor de lixo. Por ora: qualquer valor criado com `Type::new()` vive no heap, e o Glide rastreia quem tem a posse dele e insere a limpeza correta automaticamente.

## Structs

Um struct é um conjunto fixo de campos nomeados empacotados juntos. Você define o tipo uma vez e constrói valores com a sintaxe de literal de struct:

```glide
struct Point {
    x: f64,
    y: f64,
}

fn main() -> i32 {
    let origin: Point = Point { x: 0.0, y: 0.0 };
    let p:      Point = Point { x: 3.0, y: 4.0 };
    let dist:   f64   = (p.x * p.x + p.y * p.y);
    println!("distance² from origin:", dist);
    return 0;
}
```

Acesse campos com `.campo`. Se você já usou dataclasses do Python, structs parecem algo familiar — exceto que cada campo tem um tipo, e você não pode adicionar um campo que não estava na declaração.

## Vectors

`Vector<T>` é uma lista expansível de valores, todos do tipo `T`. Como uma lista do Python, mas com todos os elementos do mesmo tipo. Ele vive no heap e tem a posse do seu conteúdo:

```glide
let v: *Vector<i32> = Vector::new();
v.push(1);
v.push(2);
v.push(3);
println!("len:", v.len());
println!("first:", v.get(0));

for x in v {
    println!(x);
}
```

A macro `push_all!` insere vários valores em uma linha — útil para popular um vector rapidamente:

```glide
let primes: *Vector<i32> = Vector::new();
primes.push_all!(2, 3, 5, 7, 11);
```

> [!try]
> Crie um `Vector<string>` com `Vector::new()` e adicione três das suas palavras favoritas. Percorra-o com `for x in v { println!(x); }`. Em seguida, chame `.len()` nele e imprima a contagem.

## Slices: visões emprestadas

Um **slice**, escrito `[]T`, é uma *visão* leve sobre uma sequência de valores `T` cuja posse pertence a outra coisa. Por baixo dos panos é apenas um ponteiro e um comprimento, então passá-lo adiante não copia dado nenhum. Você obtém um slice sobre o conteúdo de um vector com `.as_slice()`:

```glide
fn sum(xs: []i32) -> i32 {
    let mut total: i32 = 0;
    for i in 0..xs.len {
        total += xs[i];
    }
    return total;
}

fn main() {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(1, 2, 3, 4);
    println!("sum:", sum(v.as_slice()));   // empresta v, sem cópia
}
```

O comprimento de um slice é o campo `xs.len` (sem parênteses), e você indexa com `xs[i]` — a indexação é verificada contra os limites, então um índice fora do intervalo causa um panic em vez de ler lixo. Escrever uma função sobre `[]T` em vez de `*Vector<T>` a mantém genérica: ela funciona com qualquer fonte contígua de `T`. O fatiamento por intervalo (`xs[1..3]`) e a visão `[]u8` sem cópia dos bytes de uma string (`s.as_bytes()`) são abordados em detalhe em [Slices](/book/15-slices).

## HashMaps

`HashMap<V>` é uma tabela hash com chaves do tipo string. Os valores podem ser de qualquer tipo `V`. Diferente de `Vector`, ele não está no prelúdio, então importe-o antes:

```glide
import stdlib::hashmap::*;

fn main() {
    let h: *HashMap<i32> = HashMap::new();
    h.insert("alice", 30);
    h.insert("bob",   25);

    if h.contains("alice") {
        println!("alice is", h.get("alice"));
    }
}
```

Para chaves que não são strings, você recorre às variantes tipadas em `stdlib::hashmap` — voltaremos a isso quando precisarmos.

## Um primeiro olhar em `?T` e `!T`

Mais dois tipos que você vai ver *em todo lugar* no código Glide, abordados em profundidade em [Erros como valores](/book/04-errors-as-values):

- **`?T`** — "*talvez um T*". Ou `some(value)` ou `none()`. Use quando uma função pode não ter nada para retornar.
- **`!T`** — "*um T ou uma mensagem de erro*". Ou `ok(value)` ou `err("message")`. Use quando uma operação pode falhar.

```glide
fn first_byte(s: string) -> ?i32 {
    if s.len() == 0 { return none(); }
    return some(s.at(0).to_int());
}

fn parse(s: string) -> !i32 {
    if s.eq("") { return err("empty input"); }
    return ok(42);
}
```

> [!note] Sem exceções no Glide
> Se você está acostumado com `try`/`except` do Python ou `try`/`catch` do JavaScript, esta é a grande mudança: o Glide não tem exceções. Quando uma função pode falhar, esse fato aparece no seu **tipo de retorno** (`!T`), então o compilador obriga cada chamador a tratar isso. Dedicaremos um capítulo inteiro a esse assunto — por enquanto, apenas observe o `!` e o `?` nos tipos e saiba que eles significam "pode falhar" e "pode estar vazio."

## Para onde ir agora

Os valores estão catalogados. A seguir você vai movimentá-los com [Funções e fluxo de controle](/book/03-functions-and-control-flow).

> [!recap]
> Todo binding tem um tipo explícito, escrito ao lado do nome. `let` é imutável por padrão; `mut` o torna reatribuível; `const` é em tempo de compilação. Inteiros vêm em larguras fixas (`i8`–`i128`, `u8`–`u128`, mais os de software `i256`/`u256`); escolha o menor que caiba — não existe `int` genérico. Floats: `f32` / `f64`. Um literal decimal pode fixar sua própria largura com um sufixo (`200u8`, `5i64`). Sem redução implícita de largura — use `as` para converter. Atribuição composta (de `+=` a `>>=`) atualiza um binding `mut` no lugar; quando um `let` desempacota uma tupla, cada nome recebe o seu próprio `mut`. Strings são UTF-8. Valores no heap como `Vector<T>` e `HashMap<V>` usam tipos ponteiro (`*Vector<i32>`), e um slice `[]T` é uma visão emprestada, sem cópia, sobre um deles. `?T` e `!T` são como o Glide expressa "pode estar vazio" e "pode falhar" — sem exceções.
