<!-- desc: Modele seus próprios dados e comportamentos. Structs para registros, enums para um-entre-vários, traits para interface compartilhada, generics para código que funciona em muitos tipos. -->
# Structs, enums, traits, generics

> [!learn]
> Os quatro blocos fundamentais para modelar seus próprios tipos: **structs** (registros de campos), **enums** (um-entre-vários variantes), **traits** (comportamento compartilhado), e **generics** (código que funciona em muitos tipos). Ao final, você será capaz de escrever uma struct `User`, adicionar um método a ela, definir uma trait `Greetable` que ela implementa, e escrever uma função que funciona com qualquer `Greetable`.

Os primitivos do capítulo 2 (`i32`, `string`, `bool`...) são um bom começo. Para modelar seus próprios dados — um usuário, uma requisição HTTP, um nó de árvore — você vai precisar de **structs** e **enums**. Para compartilhar comportamento entre tipos, use **traits**. Para escrever código uma vez que funcione em muitos tipos, **generics**. Este capítulo é o kit de ferramentas completo de modelagem.

## Structs: pacotes de campos

Uma `struct` é um registro fixo de campos nomeados, cada um com seu próprio tipo.

```glide
struct User {
    id:    i64,
    name:  string,
    admin: bool,
}
```

Construa um valor com a sintaxe de literal de struct — todos os campos precisam ser definidos:

```glide
let u: User = User {
    id:    42,
    name:  "alice",
    admin: false,
};
```

Leia os campos com `.campo`:

```glide
println!(u.name);
if u.admin { println!("is admin"); }
```

> [!note] Vindo das classes ou dataclasses do Python
> Structs são mais próximas de um `@dataclass` do Python do que de uma classe comum — são dados simples com campos explícitos. Sem `__init__`. Sem herança. Para adicionar comportamento, você vai usar `impl` (a seguir).

### Métodos com `impl`

Quer uma função que receba um `User`? Você poderia escrever uma função avulsa — mas é mais elegante anexá-la diretamente ao tipo:

```glide
impl User {
    fn display_name(&self) -> string {
        if self.admin {
            return "@".concat(self.name).concat(" (admin)");
        }
        return "@".concat(self.name);
    }
}

fn main() -> i32 {
    let u: User = User { id: 1, name: "alice", admin: true };
    println!(u.display_name());   // @alice (admin)
    return 0;
}
```

Alguns detalhes:
- `impl User { ... }` abre um bloco de métodos em `User`.
- O primeiro parâmetro é o **receptor**, escrito no estilo Rust: `&self` faz um empréstimo para *ler* o valor (o que `display_name` precisa), `&mut self` faz um empréstimo para *mutar*, e um `self` puro *assume a posse* (o valor é movido para dentro e liberado quando o método termina). A grafia explícita mais antiga — `self: &User`, `self: &mut User`, `self: *User` — ainda compila, mas as formas curtas são o idioma.
- No ponto de chamada, `u.display_name()` parece um acesso a atributo, mas na verdade invoca o método, passando `u` como `self`.

### Mutando com `&mut self`

Ler um campo só precisa de `&self`. Para *alterar* um, use `&mut self` — e o compilador exige que você declare o binding `mut` no ponto de chamada, então a mutação nunca é uma surpresa:

```glide
struct Counter { n: i32, }

impl Counter {
    fn get(&self) -> i32 { return self.n; }
    fn bump(&mut self) { self.n = self.n + 1; }
}

fn main() -> i32 {
    let mut c: Counter = Counter { n: 0 };   // `mut`: bump() usa &mut self
    c.bump();
    c.bump();
    println!("count = ${c.get()}");          // count = 2
    return 0;
}
```

Remova o `mut` e chamar `c.bump()` vira um erro de compilação (`assign-immutable`) — a correção é exatamente o `let mut` que a mensagem manda adicionar.

### Funções estáticas / associadas

Funções que *pertencem a* um tipo mas não recebem um receptor (sem `self`) — úteis para construtores:

```glide
impl User {
    fn new(id: i64, name: string) -> User {
        return User { id: id, name: name, admin: false };
    }
}

let u: User = User::new(1, "alice");
```

Chame-as com `Tipo::função(...)`. Por convenção, toda struct que aloca na heap tem um construtor `Tipo::new(...)`.

### `Self` dentro de `impl`

Dentro de um bloco `impl` você pode escrever `Self` em vez de repetir o nome do tipo. Ele representa "o tipo deste `impl`", então os dois se referem à mesma coisa:

```glide
struct Client { token: string, }

impl Client {
    fn new(token: string) -> Self {        // Self == Client
        return Self { token: token };      // Self em um literal de struct
    }

    fn dummy() -> Self {
        return Self::new("");              // chamada Self::método()
    }
}
```

`Self` funciona no tipo de retorno, em literais de struct (`Self { .. }`), em caminhos `Self::assoc`, em casts (`x as *Self`), e em parâmetros de receptor (`self: *Self`). É puramente uma conveniência — `Client` e `Self` são intercambiáveis dentro do bloco — mas mantém os métodos legíveis e sobrevive a uma renomeação do tipo.

### Abreviação de campo

Quando um campo é definido a partir de uma variável de **mesmo nome**, dispense a repetição `campo: campo` — `Self { x, y }` é exatamente `Self { x: x, y: y }`:

```glide
struct Point { x: i32, y: i32 }

impl Point {
    fn new(x: i32, y: i32) -> Self {
        return Self { x, y };            // igual a Self { x: x, y: y }
    }
}
```

A abreviação funciona em qualquer literal de struct, não só em `Self`.

## Privacidade de campos

Por padrão, os campos de uma struct são **privados**: visíveis apenas dentro do arquivo que declara a struct. Marque um campo como exportado com a palavra-chave `pub` ou com o sigilo curto `!` — os dois significam a mesma coisa, "legível a partir de qualquer arquivo."

```glide
pub struct Account {
    pub name:  string,   // exportado (forma longa)
    !email:    string,   // exportado (sigilo curto — igual a `pub email`)
    balance:   i64,      // privado a este arquivo
}
```

`pub name` e `!email` são grafias intercambiáveis; escolha a que ler melhor. Um simples `campo: T` continua privado.

Métodos são públicos independentemente — `pub`/`!` em um campo controla o acesso ao *campo*, não ao método. Um método declarado no arquivo de `Account` pode ser chamado de qualquer lugar, mesmo que toque em campos privados.

> [!mistake] Uma struct com qualquer campo privado não pode ser construída com um literal a partir de outro arquivo
> O literal de struct `Account { name: ..., balance: ... }` precisa nomear todos os campos — incluindo os privados — então ele só compila dentro do arquivo que a declara. A partir de outro arquivo você teria um erro de compilação no campo privado. A correção é o mesmo padrão que você já usa para tipos de heap: expor um construtor.
>
> ```glide
> impl Account {
>     pub fn new(name: string) -> Self {
>         return Self { name: name, balance: 0 };   // OK: mesmo arquivo
>     }
> }
>
> // outro arquivo:
> let a: Account = Account::new("alice");   // funciona
> println!(a.name);                         // OK, name é pub
> // a.balance                              // erro de compilação: campo privado
> ```

## Enums: um-entre-vários

Uma `struct` empacota *todos* os seus campos. Um `enum` diz "o valor é **exatamente um** destes variantes nomeados":

```glide
enum Shape {
    Circle,
    Square,
    Triangle,
}

let s: Shape = Shape::Square;
```

Use `match` para fazer algo diferente para cada variante — e o compilador vai reclamar se você esquecer alguma:

```glide
fn sides(s: Shape) -> i32 {
    return match s {
        Shape::Circle    => { return 0; },
        Shape::Square    => { return 4; },
        Shape::Triangle  => { return 3; },
    };
}
```

### Variantes com dados

O verdadeiro poder dos enums está em cada variante poder carregar dados **diferentes**:

```glide
enum Event {
    Login(string),                    // um nome de usuário
    Logout,
    Message(string, string),          // remetente, corpo
}

fn describe(e: Event) -> string {
    return match e {
        Event::Login(u)        => { return "login: ".concat(u); },
        Event::Logout          => { return "logout"; },
        Event::Message(f, b)   => { return f.concat(": ").concat(b); },
    };
}
```

Cada braço do `match` desestrutura o conteúdo do variante em bindings locais. `Login(u)` faz o binding de `u` ao nome de usuário quando esse braço é executado.

> [!tip] Esse é o recurso matador
> Se você já usou cadeias de `if isinstance(x, ...)` em Python ou unions discriminadas em TypeScript, enums com dados são a mesma ideia — mas o compilador impõe a exaustividade. Você não pode "esquecer" um caso — o programa não compila. Uma grande classe de bugs eliminada.

### `?T` e `!T` são enums

Os tipos do capítulo 4 (`?T` e `!T`) são basicamente enums por baixo dos panos. `?T` tem dois variantes: "tem valor" e "nenhum." `!T` tem dois: "ok" e "erro." Eles recebem sintaxe especial por serem tão comuns, mas o modelo mental é o mesmo de um enum normal.

## Traits: comportamento compartilhado

Uma **trait** é um contrato: "qualquer tipo que tenha estes métodos pode ser usado aqui." Você a declara como uma classe sem implementação, e então diz quais tipos a satisfazem.

```glide
trait Greetable {
    fn greet(&self) -> string;
}
```

`Self` é o marcador de posição para "seja lá qual for o tipo que implementa esta trait." Quando `User` implementa `Greetable`, `Self` passa a ser `User` em todo lugar na trait.

```glide
impl Greetable for User {
    fn greet(&self) -> string {
        return "hello, ".concat(self.name);
    }
}
```

Agora você pode chamar `.greet()` em qualquer `User`:

```glide
let u: User = User::new(1, "alice");
println!(u.greet());     // hello, alice
```

A mesma trait pode ser implementada para **múltiplos tipos** de forma independente:

```glide
struct Dog { name: string, }

impl Greetable for Dog {
    fn greet(&self) -> string {
        return "woof, ".concat(self.name);
    }
}
```

Agora tanto `User` quanto `Dog` são `Greetable`.

### Métodos padrão

Uma trait pode fornecer uma implementação padrão que os tipos herdam a menos que a sobrescrevam:

```glide
trait Greetable {
    fn name(&self) -> string;

    fn greet(&self) -> string {
        return "hello, ".concat(self.name());
    }
}
```

Agora qualquer tipo que implemente `name()` ganha `greet()` automaticamente, de graça.

### Restrições de trait em funções

Uma vez que `Greetable` existe, você pode escrever uma função que funciona com *qualquer* tipo que a implemente:

```glide
fn say_hi<T: Greetable>(thing: T) {
    println!(thing.greet());
}

fn main() -> i32 {
    say_hi(User::new(1, "alice"));   // hello, alice
    say_hi(Dog { name: "rex" });     // woof, rex
    return 0;
}
```

Leia `<T: Greetable>` como "T é qualquer tipo, com a restrição de que ele implementa Greetable." O compilador gera uma versão especializada para cada tipo concreto em tempo de compilação — o mesmo mecanismo da monomorphization do Rust, ou dos templates do C++.

Para uma única restrição, você pode dispensar o parâmetro de tipo nomeado e escrever **`impl Trait`** na lista de argumentos — é açúcar sintático exato para `<T: Greetable>`:

```glide
fn say_hi(thing: impl Greetable) {   // idêntico a <T: Greetable>(thing: T)
    println!(thing.greet());
}
```

Volte à grafia `<T: ...>` quando precisar *nomear* o tipo — digamos, dois parâmetros que devem ser o *mesmo* `T`, ou um `T` no tipo de retorno.

> [!tip] Vindo do duck-typing do Python
> Python permite chamar `thing.greet()` em qualquer coisa que por acaso tenha um método `greet`. Glide torna o contrato explícito (`<T: Greetable>`), então o compilador pode verificar *antes do programa rodar* que todo tipo passado realmente tem um `greet` funcional. Um pouco mais de digitação para você, muito menos surpresas em runtime.

### Despacho dinâmico com `*dyn Trait`

Às vezes você quer uma coleção em runtime com tipos mistos — digamos, um `Vector` de "qualquer Greetable, não importa qual." Para isso, use `*dyn Trait`. Você guarda um **ponteiro de heap** (`*User`, `*Dog`) — não um empréstimo — e ele é convertido para o tipo da trait:

```glide
let things: *Vector<*dyn Greetable> = Vector::new();
let u: *User = User { id: 1, name: "alice", admin: false };
let d: *Dog  = Dog  { name: "rex" };
things.push(u);   // *User é convertido para *dyn Greetable automaticamente
things.push(d);   // (um cast explícito `u as *dyn Greetable` também funciona)

for t in things {
    println!(t.greet());
}
```

`*dyn Greetable` é um par de ponteiros por baixo dos panos (um para os dados, outro para a tabela de métodos do tipo). O custo: uma chamada de método passa por uma consulta em runtime. O ganho: uma única coleção pode conter tipos heterogêneos. (Vincular um literal de struct a um `*T` — `let u: *User = User { ... }` — aloca na heap e te dá um ponteiro com posse; veja [o modelo de memória](/book/05-memory-model). Esse ponteiro é o que você armazena em uma coleção de longa duração.)

> [!mistake] Prefira `<T: Trait>` por padrão; recorra a `*dyn Trait` apenas quando necessário
> Funções genéricas são mais rápidas (sem consulta em runtime) e o compilador otimiza com mais agressividade. Use `*dyn Trait` quando você genuinamente precisar de uma coleção heterogênea — não como hábito.

## Generics: código que funciona em muitos tipos

Você já viu generics em `Vector<T>` e `HashMap<V>` — esses são pré-construídos. Você pode escrever os seus próprios:

```glide
struct Pair<A, B> {
    first:  A,
    second: B,
}

impl<A, B> Pair<A, B> {
    fn new(a: A, b: B) -> Pair<A, B> {
        return Pair { first: a, second: b };
    }
}

fn main() -> i32 {
    let p: Pair<i32, string> = Pair::new(42, "answer");
    println!(p.second);
    return 0;
}
```

`<A, B>` são **parâmetros de tipo** — marcadores de posição que são preenchidos quando alguém usa a struct. O compilador gera uma versão especializada para cada combinação concreta (`Pair<i32, string>`, `Pair<bool, f64>`, etc.).

### Restrições em generics

Frequentemente você vai querer restringir o parâmetro de tipo — "qualquer T, **desde que** implemente alguma trait." A restrição é o que permite *chamar os métodos dessa trait* dentro da função genérica:

```glide
trait Measured {
    fn size(&self) -> i32;
}

fn largest<T: Measured>(items: *Vector<*T>) -> *T {
    let mut best: *T = items.get(0);
    for x in items {
        if x.size() > best.size() { best = x; }   // .size() é permitido pela restrição
    }
    return best;
}
```

`<T: Measured>` diz "T é qualquer coisa, desde que implemente `Measured`." Sem essa restrição o compilador não permitiria chamar `x.size()` — ele não tem como saber que o método existe. As restrições são o que torna o código genérico ao mesmo tempo flexível e type-safe.

Você pode exigir múltiplas traits com `+`:

```glide
trait Named { fn label(&self) -> string; }

fn announce<T: Measured + Named>(item: *T) {
    println!(item.label(), "has size", item.size());   // as duas restrições em jogo
}
```

Restrições não são só para funções. Uma `struct Sorted<T: Ord>` ou um bloco `impl<T: Ord> Sorted<T>` carrega a mesma restrição, e ela é **imposta**: tente construir um `Sorted<Plain>` onde `Plain` não tem ordenação e o compilador rejeita (`unsatisfied-bound`) no ponto em que você nomeia o tipo.

> [!note] Os tipos numéricos embutidos não precisam de restrição
> `i32`, `f64`, etc. suportam `<`, `>`, `==` diretamente, então você os compara com operadores — sem trait envolvida. As restrições entram em cena quando você escreve código genérico sobre *seus próprios* tipos e precisa garantir que eles forneçam algum comportamento.

## Sobrecarga de operadores

Os operadores `<`, `+`, `==` acima não eram mágica reservada a números — você pode fazer seus *próprios* tipos responderem a eles. Um operador apenas despacha para um método pelo nome.

### `==` e `!=` comparam valores

A igualdade funciona de imediato, comparando **valores** campo a campo — sem método a escrever:

```glide
struct Point { x: i32, y: i32 }

fn main() -> i32 {
    let a: Point = Point { x: 1, y: 2 };
    let b: Point = Point { x: 1, y: 2 };
    if a == b { println!("points equal"); }   // true — mesmos campos
    return 0;
}
```

Strings comparam pelos seus bytes (`"ab".concat("c") == "abc"` é `true`), tuplas e structs aninhadas recursam automaticamente. Para *sobrescrever* o padrão — digamos, ignorar um campo de cache — dê ao tipo um método `eq`:

```glide
struct Cached { id: i32, hits: i32 }

impl Cached {
    fn eq(self: Cached, o: Cached) -> bool {
        return self.id == o.id;   // dois Cached são "iguais" se os ids batem, ignora hits
    }
}
```

`!=` é sempre a negação de `==`, então você nunca o escreve separadamente.

### Ordenação com `cmp`

`<`, `<=`, `>`, `>=` no seu tipo despacham para um método `cmp(self, other) -> i32` que retorna um número negativo / zero / positivo quando `self` é menor que / igual a / maior que `other` — o mesmo formato do `strcmp` do C:

```glide
struct Money { cents: i64 }

impl Money {
    fn cmp(self: Money, o: Money) -> i32 { return (self.cents - o.cents) as i32; }
}

fn main() -> i32 {
    let a: Money = Money { cents: 150 };
    let b: Money = Money { cents: 99 };
    if a > b { println!("a is more"); }   // a.cmp(b) > 0
    return 0;
}
```

### Aritmética com `add`, `sub`, `mul`, `div`, `rem`

`+ - * / %` mapeiam para métodos desses nomes, cada um retornando o valor do resultado:

```glide
impl Money {
    fn add(self: Money, o: Money) -> Money { return Money { cents: self.cents + o.cents }; }
}

// let total: Money = a + b;   // a.add(b)
```

Um tipo sem o método necessário recebe um erro de compilação claro dizendo qual implementar — você nunca obtém silenciosamente uma resposta errada.

### Traits marcadoras para restrições genéricas

Definir `eq`/`cmp`/`add` já basta para *usar* os operadores em um tipo concreto. Para restringir código **genérico** à capacidade — "qualquer `T` que eu consiga ordenar" — implemente a trait marcadora correspondente: `Eq`, `Ord`, `Add`, `Sub`, `Mul`, `Div`, `Rem`. Elas usam um formato de receptor fixo (`self`, e `other: *Self`):

```glide
struct Version { major: i32, minor: i32 }

impl Ord for Version {
    fn cmp(self, other: *Self) -> i32 {
        if self.major != other.major { return self.major - other.major; }
        return self.minor - other.minor;
    }
}

fn max<T: Ord>(a: T, b: T) -> T {
    if a > b { return a; }
    return b;
}

fn main() -> i32 {
    let m: Version = max(Version { major: 1, minor: 4 }, Version { major: 1, minor: 9 });
    println!("newest = ${m.major}.${m.minor}");   // newest = 1.9
    return 0;
}
```

Agora `max` funciona com `Version` — e com qualquer outro tipo que implemente `Ord`.

## Juntando tudo

Um exemplo prático — uma pequena biblioteca de "formas" que une todos os conceitos:

```glide title="shapes.glide"
trait Area {
    fn area(&self) -> f64;
}

struct Circle { radius: f64, }
struct Square { side: f64, }

impl Area for Circle {
    fn area(&self) -> f64 {
        return 3.14159 * self.radius * self.radius;
    }
}

impl Area for Square {
    fn area(&self) -> f64 {
        return self.side * self.side;
    }
}

fn total_area<T: Area>(shapes: *Vector<*T>) -> f64 {
    let mut sum: f64 = 0.0;
    for s in shapes { sum = sum + s.area(); }
    return sum;
}

fn main() -> i32 {
    let circles: *Vector<*Circle> = Vector::new();
    circles.push(&Circle { radius: 1.0 });
    circles.push(&Circle { radius: 2.0 });
    println!("circles total: ${total_area(circles)}");   // circles total: 15.708
    return 0;
}
```

Seis conceitos: `trait`, `struct`, `impl`, `for`, função genérica com restrição de trait, genérica sobre um ponteiro de heap. Em menos de 30 linhas.

## Para onde ir agora

Você já sabe modelar dados com structs e enums, compartilhar comportamento com traits e escrever funções reutilizáveis com generics. O próximo capítulo — [Concorrência](/book/08-concurrency) — mostra como fazer várias coisas acontecerem ao mesmo tempo.

> [!recap]
> **Structs** são registros de campos nomeados. **`impl`** anexa métodos, cujo receptor é `&self` (leitura), `&mut self` (mutação, precisa de um binding `mut`), ou `self` (assume a posse). **Enums** são "exatamente um destes variantes", cada variante pode carregar seus próprios dados, e `match` impõe o tratamento de todos os variantes. **Traits** definem comportamento compartilhado; tipos usam `impl Trait for MeuTipo` para aderir. **Operadores** sobrecarregam por nome de método — `eq` para `==`, `cmp` para ordenação, `add`/`sub`/… para aritmética — com as traits marcadoras `Eq`/`Ord`/`Add` para restringir generics. **Generics** (`<T: Trait>`, ou a abreviação `impl Trait`) permitem que você escreva código que funciona em qualquer tipo que satisfaça um contrato — verificado em tempo de compilação, custo zero em runtime.
