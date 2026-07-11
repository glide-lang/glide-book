<!-- desc: Defina funções com parâmetros tipados, ramifique com if e match, itere com for e while, e aprenda o superpoder silencioso: a maioria das coisas em Glide são expressões, incluindo blocos. -->
# Funções e controle de fluxo

> [!learn]
> Como escrever funções com parâmetros tipados e valores de retorno. As três formas de ramificação — `if`, `match` e blocos simples — e as duas formas de laço. O truque silencioso que torna o Glide fluente: a maioria das coisas são **expressões** (elas têm um valor), então você pode usá-las no lado direito de um `let`.

Um programa é funções chamando funções. Este capítulo trata dessa superfície: como defini-las, como ramificar e iterar, e um recurso que surpreende quem vem do Python — a maioria das coisas em Glide são expressões, incluindo blocos.

## Funções

A forma geral:

```glide
fn add(a: i32, b: i32) -> i32 {
    return a + b;
}
```

Leia da esquerda para a direita:
- `fn` — declara uma função.
- `add` — seu nome.
- `(a: i32, b: i32)` — seus parâmetros. Todo parâmetro tem um tipo explícito. Não há `*args` nem `**kwargs` — o que você declara é o que os chamadores devem passar.
- `-> i32` — o tipo de retorno. Uma função que não retorna nada omite a seta:

```glide
fn shout(msg: string) {
    println!(msg.to_upper());
}
```

- `{ ... }` — o corpo, um bloco. Instruções terminam com `;`.
- `return a + b;` — retorno explícito. Isso não é negociável em Glide; não inferimos valores de retorno a partir de expressões finais como o Rust faz.

> [!mistake] Vindo do Python, você vai querer escrever `def`
> Glide usa `fn`. Vindo do JavaScript, você vai querer `function`. A ideia é a mesma, a palavra-chave é diferente. O restante da sintaxe está mais próximo do TypeScript — tipos após `:`, tipo de retorno com `->`.

### Chamando uma função

Exatamente como você esperaria:

```glide
fn main() {
    let s: i32 = add(3, 4);
    println!("s = ${s}");    // s = 7
}
```

Duas pequenas coisas aqui. `${s}` é **interpolação de string** — dentro de um literal de string, `${expr}` é substituído pelo valor de `expr` (é `${}`, não o `{}` posicional que você talvez conheça de outras linguagens). E este `main` **não tem tipo de retorno**: um `fn main()` que não retorna nada é válido. Você só escreve `fn main() -> i32` quando se importa com o **código de saída** do processo (`return 0;` para sucesso) — como fizemos em [Primeiros passos](/book/01-getting-started).

### Passando valores grandes

Escalares (`i32`, `bool`, `f64`...) são passados **por valor** — o receptor recebe uma cópia. Objetos na heap (`*Vector<T>`, `*HashMap<V>`, ...) são passados **por ponteiro** — tanto o chamador quanto o receptor enxergam o mesmo valor. Passar um ponteiro é barato (é apenas um endereço).

Se você quiser que o receptor *leia* um valor da heap sem assumir a posse dele, você passa um **empréstimo**:

```glide
fn print_first(v: &Vector<i32>) {
    println!(v.get(0));
}

fn main() {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(1, 2, 3);
    print_first(v);      // passe direto — o dono empresta acesso de leitura
    println!(v.len());   // ainda é nosso — empréstimos não consomem
}
```

O `&` em `&Vector<i32>` significa "empréstimo" — como emprestar um livro. Um dono na heap passado **diretamente** (sem `&` no ponto de chamada) onde se espera um `&T` empresta um acesso compartilhado automaticamente. As regras de empréstimo têm um capítulo inteiro ([Modelo de memória](/book/05-memory-model)); por ora, observe apenas que `&` é "dar acesso de leitura" e `&mut` é "dar acesso de escrita".

## `if` é uma expressão

A forma familiar funciona:

```glide
if x > 0 {
    println!("positive");
} else if x < 0 {
    println!("negative");
} else {
    println!("zero");
}
```

Mas — e este é o truque principal — todo `if` é **também um valor**. Você pode colocá-lo no lado direito de um `=`:

```glide
let kind: string = if x > 0 { "positive" }
                   else if x < 0 { "negative" }
                   else { "zero" };
```

Toda a cadeia `if/else` é avaliada como uma das três strings, que fica associada a `kind`. Na **posição de expressão**, cada ramo é um valor único **sem `return` e sem `;` no final** — o valor simples *é* o resultado do ramo. (`else` é obrigatório aqui: uma expressão deve sempre produzir algo.)

> [!mistake] `return` dentro de uma expressão `if` é um erro de parsing
> `let k = if c { return "a"; } else { ... };` **não** compila — `return` é uma instrução, não um valor. Dentro de um `if`/`match` usado como expressão, escreva o valor simples: `if c { "a" } else { "b" }`. (A exceção é um bloco simples `{ ... }` usado como valor — veja "Blocos como valores" abaixo — que *sim* usa `return`.)

> [!tip] Por que expressões importam
> Em Python você escreveria `kind = "positive" if x > 0 else ("negative" if x < 0 else "zero")` — a forma ternária, que fica feia rapidamente. Em Glide, a mesma forma `if`/`else if`/`else` funciona tanto na posição de instrução quanto na de expressão. Uma construção, dois usos.

## `match`

`match` compara um valor com um conjunto de padrões e escolhe o primeiro que casa — a **forma** de um valor (uma variante de enum, ou o `some`/`none` de um `?T`) ou um **valor** literal (um inteiro, string ou char). Cada braço tem a forma `padrão => resultado` e, como o `if`, um `match` é uma expressão: `=> v` **produz** `v` como o valor do braço. `match` é onde os enums brilham:

```glide
enum HttpMethod {
    Get,
    Post,
    Put,
    Delete,
}

fn allow_body(m: HttpMethod) -> bool {
    return match m {
        HttpMethod::Get    => false,
        HttpMethod::Post   => true,
        HttpMethod::Put    => true,
        HttpMethod::Delete => false,
    };
}
```

- Cada braço tem a forma `Padrão => valor,` (separados por vírgula, valor simples — mesma regra de expressão que o `if`). Se um braço precisar de várias instruções, use um bloco que termina em `return`, que produz aquele valor: `HttpMethod::Get => { log("body?"); return false; }`.
- `_` é o curinga — captura qualquer coisa que os braços anteriores não tenham tratado.
- O compilador verifica se você cobriu **todas as variantes** do enum. Se você adicionar um `HttpMethod::Patch`, receberá um erro `match-not-exhaustive` até tratá-lo — o que captura uma classe real de bugs.

Você também pode fazer `match` em **valores literais** — inteiros (incluindo negativos), strings e chars. Esses comparam por valor (strings byte a byte) e, como o compilador não consegue provar que você listou todos os números ou strings possíveis, um `match` literal **exige um braço `_`** para capturar o resto:

```glide
fn sign(n: i32) -> string {
    return match n {
        0  => "zero",
        1  => "um",
        -1 => "menos um",
        _  => "algum outro número",
    };
}
```

> [!mistake] Um `match` literal precisa de um `_`, e não há padrões de alternativas
> Omitir o curinga em um `match` literal é um erro `match-not-exhaustive` (`adicione um braço _ =>`) — o compilador não tem como saber que você cobriu todos os inteiros. Também ainda não há padrões de alternativas: `2 | 3 => ...` não faz parsing; dê a cada valor seu próprio braço, ou recorra a uma cadeia `if`/`else if` quando os casos forem intervalos ou comparações.

> [!tip] `=> v` produz um valor, `return` sai da função
> Dentro de um `match` usado como expressão, um `=> v` simples (ou um bloco que termina em `return v`) produz o valor **do braço** — ele flui para o que quer que o `match` esteja atribuído. Um `return` simples num braço é diferente: ele sai da **função inteira**. Então `let x = match n { 0 => 10, _ => { return 99; } };` associa `x = 10` quando `n` é `0`, mas quando `n` é qualquer outra coisa a função retorna `99` imediatamente e nunca alcança a linha seguinte.

## `if let`

Quando você só se importa com **um** caso de um `?T` ou `!T`, um `match` completo é exagero. `if let` casa com um único construtor e associa sua carga no ramo verdadeiro:

```glide
fn first_even(v: *Vector<i32>) -> ?i32 { /* ... */ }

if let some(n) = first_even(nums) {
    println!("found: ${n}");
} else {
    println!("none");
}
```

Funciona sobre option (`?T`) e result (`!T`) com os quatro construtores. `some(x)` e `ok(x)` executam o corpo quando há um valor e o associam como `x`; `none()` executa quando está vazio (sem associação), e `err(e)` executa em caso de falha e associa a mensagem como `e`.

É puro açúcar sintático para um testa-e-desempacota: `if let some(x) = e { use(x); }` é exatamente `if e.is_some() { let x = e.unwrap(); use(x); }`. Você pode encadeá-lo com `else` e `else if let`, e aninhar um dentro do outro.

## Laços

Três formas de laço.

**`while`** executa enquanto a condição for verdadeira:

```glide
let mut i: i32 = 0;
while i < 10 {
    println!(i);
    i = i + 1;
}
```

**`for`** é o clássico laço de três partes no estilo C (init; condição; passo):

```glide
for let j: i32 = 0; j < 10; j = j + 1 {
    println!(j);
}
```

**`for ... in`** percorre qualquer iterável (Vector, intervalo, HashMap, qualquer coisa que implemente o trait `Iterator`):

```glide
let v: *Vector<i32> = Vector::new();
v.push_all!(10, 20, 30);
for x in v {
    println!(x);
}
```

`break` sai do laço mais próximo; `continue` pula para a próxima iteração.

> [!note] Há uma quarta forma de laço para canais: `while let`
> `while let v = c.recv() { ... }` drena um canal até ele fechar, associando cada valor recebido como `v` e saindo de forma limpa quando o canal termina. É específico para concorrência, então tratamos disso em [Concorrência](/book/08-concurrency) — mencionado aqui só para que a palavra-chave não seja uma surpresa.

> [!tip] Atribuição composta
> O passo nesses laços é frequentemente uma atualização no lugar. Glide tem o conjunto completo de operadores de atribuição composta, então `i = i + 1` pode ser escrito como `i += 1`. Além de `+= -= *= /=`, você também tem `%= &= |= ^= <<= >>=` para os operadores de resto, bit a bit e deslocamento.

> [!note] Duas formas de `for`?
> Sim. `for ... in` é o que você usa 90% das vezes — igual ao `for x in list:` do Python. O `for let i = 0; ...` no estilo C existe para quando você precisa de controle explícito do índice (raro, mas real).

## Intervalos

Uma expressão de intervalo é `inicio..fim` (meio-aberto, `fim` excluído) ou `inicio..=fim` (fechado, `fim` incluído):

```glide
for i in 0..5      { println!(i); }   // 0, 1, 2, 3, 4
for i in 0..=5     { println!(i); }   // 0, 1, 2, 3, 4, 5
for i in 1..=10    { println!(i * i); }
```

Intervalos são apenas valores do tipo `Range<i32>` (ou `Range<i64>`). Você pode coletá-los, filtrá-los — tudo que existe em `stdlib::iter` funciona com eles.

## Blocos como valores

Um bloco simples `{ ... }` executa suas instruções e produz um valor via `return`:

```glide
let result: i32 = {
    let a: i32 = expensive();
    let b: i32 = also_expensive();
    return a + b;
};
```

É a mesma mecânica que `if` e `match` usam. O ponto de um bloco simples é **delimitar bindings temporários**: `a` e `b` são descartados na chave de fechamento, mesmo que sua soma continue viva em `result`. Você recorreria a isso quando um cálculo precisa de variáveis intermediárias que nenhuma outra parte da função deve ver.

## Um primeiro olhar em `?` para propagação de erros

Quando uma função retorna `!T` (lembre: "um T ou um erro"), você geralmente quer encerrar no caso de erros. O operador `?` faz isso em um único caractere:

```glide
fn parse_int(s: string) -> !i32 {
    if s.eq("") { return err("empty"); }
    return ok(42);   // fingindo que parseamos
}

fn double(s: string) -> !i32 {
    let n: i32 = parse_int(s)?;   // se err → retorna err; se ok → desempacota para n
    return ok(n * 2);
}
```

`?` é a abreviação de "se isso retornou um erro, retorne-o desta função também; caso contrário, extraia o valor". Funciona apenas dentro de uma função que ela própria retorna `!T` ou `?T`. Dedicaremos um capítulo inteiro a isso — veja [Erros como valores](/book/04-errors-as-values).

## Um exemplo completo

Vamos combinar alguns desses conceitos. Aqui está uma função que retorna a primeira vogal de uma string, ou `none` se não houver nenhuma:

```glide title="first_vowel.glide"
fn is_vowel(c: i32) -> bool {
    return c == 97 || c == 101 || c == 105 || c == 111 || c == 117
        || c == 65 || c == 69  || c == 73  || c == 79  || c == 85;
}

fn first_vowel(s: string) -> ?string {
    for let i: i32 = 0; i < s.len(); i = i + 1 {
        if is_vowel(s.at(i).to_int()) {
            return some(s.substring(i, i + 1));
        }
    }
    return none();
}

fn main() {
    let r: ?string = first_vowel("rhythm and blues");
    if r.is_some() {
        println!("got: ${r.unwrap()}");
    } else {
        println!("no vowel");
    }
}
```

Três coisas a observar:
- `s.at(i)` retorna um caractere; `.to_int()` o amplia para um `i32` para que possamos compará-lo a códigos ASCII.
- `is_vowel` retorna um `bool` e é chamada como qualquer outra função.
- `first_vowel` retorna `?string` — às vezes tem um valor, às vezes é `none`. `.is_some()` testa e `.unwrap()` extrai o valor (ele entraria em pânico se não houvesse nenhum, mas só o chamamos dentro do ramo `is_some`).

> [!try]
> Modifique `first_vowel` para retornar o **índice** da primeira vogal em vez da substring (de modo que o tipo de retorno se torne `?i32`). Execute com algumas strings para confirmar.

## Para onde ir agora

Você já tem funções, ramificações, laços e uma prévia de `?`. O próximo capítulo — [Erros como valores](/book/04-errors-as-values) — é o grande: como Glide lida com falhas sem exceções.

> [!recap]
> `fn nome(p: T) -> R { ... }`. Parâmetros e tipo de retorno são explícitos; `return` também. `if` e `match` são expressões — eles têm um valor (`=> v` o produz), você pode colocá-los no lado direito de um `=`. `match` funciona em variantes de enum (verificadas exaustivamente) e em literais de int/string/char (que precisam de um braço `_`). Três formas de laço: `while`, `for` no estilo C e `for ... in`. O operador `?` retorna erros antecipadamente em funções que retornam `!T`.
