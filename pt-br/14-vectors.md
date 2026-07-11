<!-- desc: Referência da API de Vector<T> — array crescente com posse: construção, mutação, combinadores funcionais, iteradores e redutores por tipo de elemento para i32/f64/string/bool. -->

# Vector\<T>

`Vector<T>` é um array crescente com posse sobre `T`. Ele mantém um buffer no heap que
dobra de tamanho sempre que fica cheio: o acesso a elementos é O(1) e `push` é
amortizado O(1). Um vector local é **de posse da sua vinculação e sofre auto-drop
ao final do seu escopo** — você nunca chama `free()` manualmente, e não há
vazamento contra o qual se precaver.

## Importação

Nenhuma importação necessária — `Vector<T>` é embutido.

> [!note]
> Um vector é sempre usado por meio de um ponteiro: `let v: *Vector<i32> = Vector::new();`.
> A vinculação tem posse do vector, então ele se libera — buffer e tudo — quando
> o escopo termina: sem `defer`, sem `free()`. Escrever *através* do ponteiro
> (`v.push(…)`, `v.set(…)`) funciona com um `let` simples; apenas **reatribuir** a
> própria vinculação (`v = Vector::new()`) exige `let mut`.

## A struct

```glide
pub struct Vector<T> {
    data: *T,        // buffer no heap; null enquanto cap == 0
    len: i32,        // número de elementos inicializados (<= cap)
    cap: i32,        // tamanho da alocação em elementos (potência de dois quando não-zero)
    is_arena: bool,  // true quando o buffer foi alocado em arena (caminho do LSP)
}
```

Todos os quatro campos são privados; interaja com o vector apenas por meio de seus métodos.

## Construção

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `new` | `fn new() -> *Vector<T>` | Vector vazio sem alocação. O primeiro `push` aloca. |
| `with_cap` | `fn with_cap(cap: i32) -> *Vector<T>` | Vector vazio pré-dimensionado para comportar pelo menos `cap` elementos sem realocar. |

> [!tip]
> Quando o tamanho final é conhecido, use `Vector::with_cap(n)` para pular a cadeia
> de crescimento geométrico (4 → 8 → 16 → …).

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push(10);
    v.push(20);

    let w: *Vector<i32> = Vector::with_cap(64);
    for let i: i32 = 0; i < 64; i++ { w.push(i); }
    println!(w.len());   // 64
    return 0;
}
```

> [!note]
> `new()` não aloca nada — `data` é `null` e `cap` é `0` até o primeiro
> `push`, que faz a capacidade saltar para 4 e depois dobrar (4 → 8 → 16 → …).
> `with_cap(n)` aloca o buffer antecipadamente para que a cadeia de crescimento seja pulada.

## Acesso a elementos e mutação

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `push` | `fn push(self: *Vector<T>, x: T)` | Adiciona `x` ao final. Realoca (capacidade dobra) quando cheio; amortizado O(1). |
| `pop` | `fn pop(self: *Vector<T>) -> T` | Remove e retorna o último elemento. **Comportamento indefinido se vazio** — verifique com `is_empty()` antes. |
| `get` | `fn get(self: *Vector<T>, i: i32) -> T` | Lê o elemento `i`. **Sem verificação de limites.** |
| `set` | `fn set(self: *Vector<T>, i: i32, x: T)` | Substitui o elemento `i`. **Sem verificação de limites.** |
| `first` | `fn first(self: *Vector<T>) -> T` | Primeiro elemento. **Comportamento indefinido se vazio.** |
| `last` | `fn last(self: *Vector<T>) -> T` | Último elemento. **Comportamento indefinido se vazio.** |
| `swap` | `fn swap(self: *Vector<T>, i: i32, j: i32)` | Troca os elementos nas posições `i` e `j` no lugar. |
| `swap_remove` | `fn swap_remove(self: *Vector<T>, i: i32) -> T` | Remove e retorna o elemento `i` em O(1) trocando-o com o último; **reordena** os elementos restantes. |
| `remove` | `fn remove(self: *Vector<T>, i: i32) -> T` | Remove e retorna o elemento `i`, deslocando os elementos posteriores para baixo para **preservar a ordem**. O(n). |
| `insert` | `fn insert(self: *Vector<T>, i: i32, x: T)` | Insere `x` na posição `i`, deslocando os elementos posteriores para cima. `i == len()` adiciona ao final. |
| `reverse` | `fn reverse(self: *Vector<T>)` | Inverte os elementos no lugar. O(n). |

> [!mistake]
> `get`, `set`, `pop`, `first` e `last` **não realizam verificação de limites**.
> Ler ou remover além de `len()` é comportamento indefinido. Proteja-se com
> `is_empty()` / `len()` você mesmo.

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push(10);
    v.push(20);
    v.push(30);

    println!(v.get(0));       // 10
    v.set(1, 99);
    println!(v.get(1));       // 99
    println!(v.first());      // 10
    println!(v.last());       // 30

    let last: i32 = v.pop();  // 30
    println!(last);           // 30
    println!(v.len());        // 2
    return 0;
}
```

`swap`, `swap_remove` e `reverse` reorganizam no lugar:

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(10, 20, 30, 40);

    v.swap(0, 3);                         // [40, 20, 30, 10]
    let removed: i32 = v.swap_remove(1);  // remove 20 -> [40, 10, 30]
    println!(removed);                    // 20
    v.reverse();                          // [30, 10, 40]
    println!(v.first(), v.last());        // 30 40
    return 0;
}
```

> [!note]
> `swap_remove(i)` é O(1) mas **reordena**: move o último elemento para a posição
> `i`. Quando a ordem importa, use `remove(i)`, que desloca a cauda para baixo em O(n)
> para manter os elementos restantes no lugar. `insert(i, x)` é o seu espelho — desloca
> a cauda para cima para abrir uma posição em `i` (e adiciona ao final quando `i == len()`).

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(10, 20, 30, 40);

    let r: i32 = v.remove(1);   // remove 20 -> [10, 30, 40], ordem mantida
    println!(r);                // 20
    v.insert(1, 99);            // [10, 99, 30, 40]
    v.insert(v.len(), 50);      // adiciona ao final -> [10, 99, 30, 40, 50]
    println!(v.get(1));         // 99
    return 0;
}
```

## Tamanho e tempo de vida

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `len` | `fn len(self: *Vector<T>) -> i32` | Número de elementos inicializados. |
| `is_empty` | `fn is_empty(self: *Vector<T>) -> bool` | `true` quando `len() == 0`. |
| `truncate` | `fn truncate(self: *Vector<T>, n: i32)` | Encurta para no máximo `n` elementos. Sem efeito se já for mais curto; a capacidade **não** é reduzida. |
| `clear` | `fn clear(self: *Vector<T>)` | Remove todos os elementos (`len` → 0). A capacidade é preservada. |
| `extend` | `fn extend(self: *Vector<T>, other: *Vector<T>)` | Adiciona todos os elementos de `other`; `other` é deixado intacto. |

> [!note]
> Nem `truncate` nem `clear` reduzem a alocação — eles apenas reiniciam `len`,
> de modo que pushes subsequentes reutilizam o buffer existente. A memória é
> devolvida quando o vector sofre drop ao final do escopo; para recuperá-la antes,
> encerre um escopo mais estreito ou construa um novo vector.

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(10, 20, 30, 40);

    v.truncate(2);            // [10, 20] — capacidade inalterada
    println!(v.len());        // 2

    let other: *Vector<i32> = Vector::new();
    other.push_all!(7, 8);
    v.extend(other);          // v agora é [10, 20, 7, 8]; other inalterado
    println!(v.len());        // 4
    println!(other.len());    // 2

    v.clear();
    println!(v.is_empty());   // true
    return 0;
}
```

> [!tip]
> `truncate(0)` e `clear()` são equivalentes — ambos reiniciam `len` para 0 e mantêm
> o buffer. `truncate(n)` com `n >= len()` (ou `n < 0`) não tem efeito.

## A macro `push_all!`

```glide
macro push_all!($($x:expr),*) {
    $( self.push($x); )*
}
```

Adiciona cada elemento passado. As três formas de chamada são equivalentes:

```glide
v.push_all!(1, 2, 3);
Vector::push_all!(v, 4, 5);
Vector::new().push_all!(7, 8, 9);
```

> [!mistake]
> `push_all!` não conduz a inferência do tipo do elemento, então um
> `let v = Vector::new();` cujo único uso é `v.push_all!(…)` não compila — o tipo
> do elemento `T` nunca é fixado. Anote a vinculação
> (`let v: *Vector<i32> = Vector::new();`), semeie-a com um `v.push(x)` direto, ou
> construa-a com `vec_of!` — qualquer um resolve o tipo.

## O builtin `vec_of!`

`vec_of!(a, b, c)` constrói e retorna um `*Vector<T>` em uma única expressão — o
tipo do elemento `T` é inferido a partir do primeiro argumento. É um builtin do
compilador, então está disponível em qualquer lugar sem `import`:

```glide
let v: *Vector<i32> = vec_of!(10, 20, 30);

let names = vec_of!("alice", "bob");   // *Vector<string> inferido
```

Por ser uma expressão, funciona em qualquer lugar que um valor funciona — um
inicializador de `let`, um argumento de função ou um `return`:

```glide
fn soma(v: *Vector<i32>) -> i32 { /* … */ }

let total = soma(vec_of!(1, 2, 3, 4, 5));   // 15
```

Todos os elementos devem ser do mesmo tipo; uma chamada mista
(`vec_of!(1, "dois")`) ou vazia (`vec_of!()`, que não tem como inferir `T` — use
`Vector::new()`) é rejeitada em tempo de compilação com um erro claro.

## Iteração

### `iter` / `VecIter<T>`

```glide
fn iter(self: *Vector<T>) -> *VecIter<T>

pub struct VecIter<T> {
    vec: *Vector<T>,
    idx: i32,
}

impl<T> VecIter<T> {
    pub fn next(self: *VecIter<T>) -> ?T
}
```

`iter()` constrói um iterador que produz cada elemento por valor; `next()` retorna
`some(x)` até o fim, depois `none()`. O iterador toma empréstimo do buffer do vector
durante a travessia — mutar o vector no meio da iteração é comportamento indefinido.

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(10, 20, 30);

    let it: *VecIter<i32> = v.iter();
    let mut total: i32 = 0;
    while true {
        let nxt: ?i32 = it.next();
        if nxt.is_none() { break; }
        total = total + nxt.unwrap();
    }
    println!("${total}");   // 60
    return 0;
}
```

> [!note]
> Para uma travessia simples, um laço com índice dispensa o iterador por completo:
> `for let i: i32 = 0; i < v.len(); i++ { println!("${v.get(i)}"); }`. Recorra a
> `iter()` quando quiser especificamente o formato de passo `some`/`none`.

> [!mistake]
> O iterador toma empréstimo do buffer do vector. Não execute `push` (que pode realocar),
> `pop`, `swap_remove`, `clear` ou `free` no vector enquanto um iterador estiver ativo —
> a visão do iterador fica desatualizada e as leituras são comportamento indefinido.

## Emprestando como slice

`v.as_slice()` entrega um `[]T` — um ponteiro gordo `{ ptr, len }` que toma
emprestado o buffer do vector sem copiá-lo. Indexar um slice tem **verificação de
limites** (causa panic fora do intervalo, ao contrário de `get`), e `.len` lê seu
comprimento:

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(10, 20, 30);

    let s: []i32 = v.as_slice();
    println!("${s.len}");          // 3
    println!("${s[0]} ${s[2]}");   // 10 30
    return 0;
}
```

O slice **toma o vector emprestado exclusivamente** enquanto está vivo, então não
faça `push` (que pode realocar) nem mute o vector até terminar de usar o slice.
Veja [Slices](/book/15-slices) para fatiamento por intervalo (`v.as_slice()[1..]`),
`as_bytes()` em strings e a API `[]T` completa.

## Combinadores funcionais

Esses métodos são genéricos sobre qualquer `Vector<T>`. Os que transformam
(`map`/`filter`/`take`/`skip`/`take_while`/`skip_while`) retornam um **novo**
`*Vector` que você possui — como qualquer local, ele sofre auto-drop ao final do
seu escopo.

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `map` | `fn map<U>(self: *Vector<T>, f: fn(T) -> U) -> *Vector<U>` | Aplica `f` a cada elemento; retorna um novo vector. |
| `filter` | `fn filter(self: *Vector<T>, p: fn(T) -> bool) -> *Vector<T>` | Mantém apenas os elementos onde `p` é verdadeiro. |
| `fold` | `fn fold<U>(self: *Vector<T>, init: U, f: fn(U, T) -> U) -> U` | Reduz com acumulador; `f(acc, item)` retorna o novo acumulador. |
| `take` | `fn take(self: *Vector<T>, n: i32) -> *Vector<T>` | Os primeiros `n` elementos (limitado ao comprimento). |
| `skip` | `fn skip(self: *Vector<T>, n: i32) -> *Vector<T>` | Todos exceto os primeiros `n` elementos. |
| `take_while` | `fn take_while(self: *Vector<T>, p: fn(T) -> bool) -> *Vector<T>` | Elementos até `p` retornar falso (então para). |
| `skip_while` | `fn skip_while(self: *Vector<T>, p: fn(T) -> bool) -> *Vector<T>` | Descarta os elementos iniciais enquanto `p` é verdadeiro; mantém o restante a partir do primeiro falso. |
| `any` | `fn any(self: *Vector<T>, p: fn(T) -> bool) -> bool` | `true` se algum elemento satisfaz a condição. Curto-circuita. |
| `all` | `fn all(self: *Vector<T>, p: fn(T) -> bool) -> bool` | `true` se todos satisfazem. Vector vazio → `true` (verdade vacuosa). |
| `find` | `fn find(self: *Vector<T>, p: fn(T) -> bool) -> ?T` | Primeiro elemento que satisfaz a condição, ou `none()`. |

> [!tip]
> Passe uma função nomeada de nível superior como argumento `fn(...) -> ...` — por exemplo,
> `fn is_even(x: i32) -> bool { return x % 2 == 0; }` e depois `v.filter(is_even)`.
> Glide ainda não tem closures, portanto o predicado/mapeador deve ser uma `fn` de nível superior.

> [!note]
> `map`, `filter`, `take`, `skip`, `take_while` e `skip_while` retornam, cada um,
> um **novo `*Vector` com posse**. O auto-drop os recupera para você — tanto os que
> você vincula a um `let` quanto o intermediário sem nome em uma cadeia como
> `v.map(f).filter(p)`. Sem `free()`, sem vazamento.

### map / filter / fold

```glide
fn double(x: i32) -> i32  { return x * 2; }
fn is_even(x: i32) -> bool { return x % 2 == 0; }
fn add(acc: i32, x: i32) -> i32 { return acc + x; }

fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(1, 2, 3, 4, 5);

    let doubled: *Vector<i32> = v.map(double);          // [2, 4, 6, 8, 10]
    let evens: *Vector<i32> = doubled.filter(is_even);  // [2, 4, 6, 8, 10]
    println!(evens.fold(0, add));                        // 30

    println!(v.any(is_even));             // true
    println!(v.all(is_even));             // false

    match v.find(is_even) {
        some(x) => println!(x),           // 2
        none()  => println!("none"),
    }
    return 0;
}
```

`fold` é o redutor geral — `init` semente o acumulador e o tipo de resultado
`U` pode diferir do tipo do elemento. `map<U>` também muda o tipo do elemento
(por exemplo, `Vector<i32>` → `Vector<string>`).

### take / skip / take_while / skip_while

`take`/`skip` fatiam por contagem; `take_while`/`skip_while` fatiam por predicado. Todos
os quatro retornam um novo vector com posse.

```glide
fn lt5(x: i32) -> bool { return x < 5; }

fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(1, 3, 7, 2, 9);

    let head: *Vector<i32> = v.take(3);                 // [1, 3, 7]
    println!(head.len());                 // 3

    let clamped: *Vector<i32> = v.take(99);
    println!(clamped.len());              // 5 (limitado ao comprimento)

    let tail: *Vector<i32> = v.skip(2);                 // [7, 2, 9]
    println!(tail.first());               // 7

    let tw: *Vector<i32> = v.take_while(lt5);           // [1, 3]   (para no primeiro >= 5)

    let sw: *Vector<i32> = v.skip_while(lt5);           // [7, 2, 9] (mantém tudo a partir do primeiro >= 5)
    println!(tw.len(), sw.len());         // 2 3
    return 0;
}
```

> [!note]
> `take_while`/`skip_while` dividem no **primeiro** elemento que falha no
> predicado, não em toda ocorrência. Depois que `skip_while` para de pular, ele mantém
> tudo o que vem a seguir — incluindo elementos posteriores que satisfariam `p`.

## Busca e ordenação

Ordenação e busca vêm em duas variantes. As **genéricas** funcionam para qualquer
`Vector<T>` porque você fornece a comparação: `sort_by` recebe um comparador e
`enumerate` apenas emparelha cada elemento com seu índice. As **baseadas em valor**
(`contains`, `index_of`, `sort`) comparam os elementos por você, então só existem para
tipos de elemento concretos onde igualdade/ordenação está definida.

### Genéricas — qualquer tipo de elemento

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `sort_by` | `fn sort_by(self: *Vector<T>, cmp: fn(T, T) -> i32)` | Ordena no lugar usando `cmp`. `cmp(a, b)` retorna negativo se `a` vem antes de `b`, `0` se iguais, positivo caso contrário. |
| `enumerate` | `fn enumerate(self: *Vector<T>) -> *Vector<*Pair<i32, T>>` | Um **novo** vector emparelhando cada elemento com seu índice: `.first` é o índice, `.second` é o valor. Você o possui; ele sofre auto-drop ao final do escopo. |

```glide
fn by_desc(a: i32, b: i32) -> i32 { return b - a; }   // maior primeiro

fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(3, 1, 2);

    v.sort_by(by_desc);          // [3, 2, 1]

    let e: *Vector<*Pair<i32, i32>> = v.enumerate();   // [Pair(0, 3), Pair(1, 2), Pair(2, 1)]
    println!(e.get(0).first);    // 0  (índice)
    println!(e.get(0).second);   // 3  (valor)
    return 0;
}
```

> [!tip]
> O comparador de `sort_by` segue a mesma convenção do `cmp` de string: negativo /
> zero / positivo para menor / igual / maior. Para `i32` ascendente, `fn asc(a:
> i32, b: i32) -> i32 { return a - b; }`.

### Baseadas em valor — tipos de elemento concretos

| Método | Assinatura | Disponível para | Descrição |
| --- | --- | --- | --- |
| `contains` | `fn contains(self: *Vector<T>, x: T) -> bool` | `i32` / `f64` / `string` / `bool` | `true` se algum elemento é igual a `x`. |
| `index_of` | `fn index_of(self: *Vector<T>, x: T) -> i32` | `i32` / `f64` / `string` / `bool` | Índice do primeiro elemento igual a `x`, ou `-1`. |
| `sort` | `fn sort(self: *Vector<T>)` | `i32` / `f64` / `string` | Ordena de forma ascendente no lugar. |

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(3, 1, 2);
    v.sort();                      // [1, 2, 3]
    v.insert(0, 0);                // [0, 1, 2, 3]

    println!(v.contains(2));       // true
    let i: i32 = v.index_of(2);    // 2
    println!(i);                   // 2
    println!(v.index_of(99));      // -1 (não encontrado)
    return 0;
}
```

> [!note]
> `contains`, `index_of` e `sort` são fornecidos por tipo de elemento concreto
> porque igualdade e ordenação diferem por tipo — existem para `Vector<i32>`,
> `Vector<f64>` e `Vector<string>` (mais `contains`/`index_of` para
> `Vector<bool>`). Para qualquer outro `T`, use o genérico `sort_by` (com seu próprio
> comparador) ou `find` (com seu próprio predicado).

## Métodos por tipo de elemento

Glide ainda não tem um trait genérico para números/ordenação, portanto redutores que
precisam somar ou comparar elementos residem em blocos concretos de `impl Vector<T>` por
tipo de elemento. Eles só estão disponíveis quando `T` é exatamente o tipo listado.

### `Vector<i32>`

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `sum` | `pub fn sum(self: *Vector<i32>) -> i32` | Soma de todos os elementos. Vazio → `0`. |
| `max` | `pub fn max(self: *Vector<i32>) -> ?i32` | Maior elemento, ou `none()` se vazio. |
| `min` | `pub fn min(self: *Vector<i32>) -> ?i32` | Menor elemento, ou `none()` se vazio. |

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(3, 7, 2, 9, 4);
    println!(v.sum());                          // 25
    match v.max() { some(x) => println!(x), none() => {}, }  // 9
    match v.min() { some(x) => println!(x), none() => {}, }  // 2
    return 0;
}
```

### `Vector<f64>`

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `sum` | `pub fn sum(self: *Vector<f64>) -> f64` | Soma de todos os elementos. Vazio → `0.0`. |
| `max` | `pub fn max(self: *Vector<f64>) -> ?f64` | Maior elemento, ou `none()` se vazio. |
| `min` | `pub fn min(self: *Vector<f64>) -> ?f64` | Menor elemento, ou `none()` se vazio. |
| `avg` | `pub fn avg(self: *Vector<f64>) -> ?f64` | Média aritmética, ou `none()` se vazio. |

```glide
fn main() -> i32 {
    let v: *Vector<f64> = Vector::new();
    v.push_all!(2.0, 4.0, 6.0);
    println!(v.sum());                          // 12.0
    match v.avg() { some(x) => println!(x), none() => {}, }  // 4.0
    match v.max() { some(x) => println!(x), none() => {}, }  // 6.0
    match v.min() { some(x) => println!(x), none() => {}, }  // 2.0
    return 0;
}
```

### `Vector<string>`

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `join` | `pub fn join(self: *Vector<string>, sep: string) -> string` | Concatena os elementos com `sep` entre eles. Vazio → `""`. |
| `concat` | `pub fn concat(self: *Vector<string>) -> string` | Concatena os elementos sem separador. Vazio → `""`. |
| `max` | `pub fn max(self: *Vector<string>) -> ?string` | Elemento lexicograficamente maior, ou `none()`. |
| `min` | `pub fn min(self: *Vector<string>) -> ?string` | Elemento lexicograficamente menor, ou `none()`. |

```glide
fn main() -> i32 {
    let v: *Vector<string> = Vector::new();
    v.push_all!("apple", "banana", "cherry");
    println!(v.join(", "));   // apple, banana, cherry
    println!(v.concat());     // applebananacherry
    match v.max() { some(s) => println!(s), none() => {}, }  // cherry
    match v.min() { some(s) => println!(s), none() => {}, }  // apple
    return 0;
}
```

> [!note]
> `max`/`min` em `Vector<string>` compara lexicograficamente pela ordenação `cmp`
> da string (ordem de bytes), portanto é sensível a maiúsculas e minúsculas: letras maiúsculas
> ordenam antes das minúsculas. `join` em um vector de um único elemento retorna esse elemento
> sem nenhum separador adicionado.

### `Vector<bool>`

| Método | Assinatura | Descrição |
| --- | --- | --- |
| `count_true` | `pub fn count_true(self: *Vector<bool>) -> i32` | Número de elementos `true`. |
| `count_false` | `pub fn count_false(self: *Vector<bool>) -> i32` | Número de elementos `false`. |
| `all_true` | `pub fn all_true(self: *Vector<bool>) -> bool` | `true` se todo elemento é `true`. Vazio → `true` (verdade vacuosa). |
| `any_true` | `pub fn any_true(self: *Vector<bool>) -> bool` | `true` se pelo menos um elemento é `true`. Vazio → `false`. |

```glide
fn main() -> i32 {
    let v: *Vector<bool> = Vector::new();
    v.push_all!(true, false, true, true);
    println!(v.count_true());    // 3
    println!(v.count_false());   // 1
    println!(v.all_true());      // false
    println!(v.any_true());      // true
    return 0;
}
```

## Convenções para vector vazio

Redutores que não conseguem produzir um valor sensato em um vector vazio retornam `?T`;
os aditivos/booleanos usam identidades fixas. Memorize estas para evitar surpresas:

| Chamada | Resultado com vazio |
| --- | --- |
| `sum` (i32/f64) | `0` / `0.0` |
| `max` / `min` / `avg` | `none()` |
| `all` (combinador) / `all_true` | `true` (verdade vacuosa) |
| `any` (combinador) / `any_true` | `false` |
| `count_true` / `count_false` | `0` |
| `join` / `concat` | `""` |

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    println!(v.sum());        // 0
    match v.max() {
        some(x) => println!(x),
        none()  => println!("empty max"),   // executado
    }

    let b: *Vector<bool> = Vector::new();
    println!(b.all_true());   // true  (verdade vacuosa)
    println!(b.any_true());   // false
    return 0;
}
```

## Veja também

- [Strings](/book/13-strings) — `concat`/`cmp`/`split` usados por `Vector<string>`.
- [Slices](/book/15-slices) — a visão `[]T` de `as_slice()`, fatiamento por
  intervalo e `as_bytes()`.
- [Prelude](/book/12-prelude) — `some`/`none` e o tipo Option `?T` que
  `find`/`max`/`min`/`avg` retornam.
