<!-- desc: Slices — as visões de ponteiro gordo do Glide: []T como { *T ptr; usize len }, v.as_slice(), s.as_bytes(), fatiamento por intervalo base[lo..hi] / [lo..=hi], indexação com verificação de limites e por que uma visão nunca pode sobreviver à sua origem. -->

# Slices

Um **slice** é uma janela emprestada sobre uma sequência de elementos que
pertence a outra pessoa. Ele é um *ponteiro gordo* (fat pointer) — literalmente a
struct

```glide
struct []T {
    ptr: *T,       // onde os elementos começam
    len: usize,    // quantos são
}
```

— um ponteiro emparelhado com um comprimento, escrito `[]T`. Um slice não possui
nada: ele não aloca, não copia e nunca é liberado. Ele apenas dá nome a "estes
`len` elementos, começando aqui". Isso torna o fatiamento **sem cópia
(zero-copy)** — obter uma visão é copiar uma struct de duas palavras, não importa
quantos elementos ela abranja.

> [!learn]
> O que é um slice (um ponteiro gordo `{ ptr, len }`) e como ele difere de um
> `Vector` com posse. As quatro maneiras de criar um — `v.as_slice()`,
> `s.as_bytes()` e o fatiamento por intervalo `base[lo..hi]` / `[lo..=hi]`. Por
> que indexar um slice tem verificação de limites e gera panic fora do intervalo.
> E a única regra que mantém os slices seguros sem uma única anotação de tempo de
> vida: **uma visão jamais pode sobreviver à sua origem**.

## Importação

Nenhuma importação necessária — `[]T` é um tipo embutido, como `*T` e `?T`.

## Os dois campos

Um slice é uma struct simples de dois campos, e ambos podem ser lidos: `.ptr` é o
ponteiro para o primeiro elemento, `.len` é a contagem.

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    defer v.free();
    v.push_all!(10, 20, 30, 40);

    let sl: []i32 = v.as_slice();   // ponteiro gordo sobre o buffer de v
    println!(sl.len);               // 4
    println!(sl[0]);                // 10
    println!(sl[3]);                // 40
    return 0;
}
```

> [!mistake]
> O comprimento é um **campo**, não um método: escreva `sl.len`, não `sl.len()`.
> Um slice é uma struct, então `sl.len` lê a segunda palavra diretamente.
> Acrescentar os parênteses tenta *chamar* um inteiro e falha na compilação.
> (Compare com `Vector`, onde `v.len()` **é** um método.)

## Criando um slice

Existem quatro maneiras de obter um slice, e nenhuma delas copia os elementos.

| Forma | Resultado | Tipo de visão |
| --- | --- | --- |
| `v.as_slice()` | `[]T` sobre o buffer de um `Vector<T>` | **exclusiva** |
| `s.as_bytes()` | `[]u8` sobre os bytes UTF-8 de uma string | **compartilhada** |
| `base[lo..hi]` | subvisão `[]T`, semiaberta `[lo, hi)` | herda a da base |
| `base[lo..=hi]` | subvisão `[]T`, inclusiva `[lo, hi]` | herda a da base |

### `v.as_slice()` — uma visão sobre um Vector

`as_slice()` te entrega um `[]T` que aponta diretamente para o buffer no heap do
vector. Sem alocação, sem cópia — `ptr` é o `data` do vector, `len` é o seu
comprimento. Veja [Vectors](/book/14-vectors) para o lado com posse dessa
relação.

Como a visão faz alias do buffer vivo, `as_slice()` toma um empréstimo
**exclusivo**: enquanto o slice estiver vivo você pode ler *através* dele, mas não
pode mexer no vector diretamente (mais sobre isso abaixo).

### `s.as_bytes()` — uma visão sobre os bytes de uma string

`as_bytes()` te dá um `[]u8` sobre o armazenamento UTF-8 da string — novamente sem
cópia, compartilhando exatamente os bytes que a string contém. Como uma `string`
é imutável, esta é uma visão **compartilhada**: obtê-la não te impede de *ler* a
string.

```glide
fn main() -> i32 {
    let s: string = "hello";
    let b: []u8 = s.as_bytes();      // visão sem cópia dos bytes UTF-8
    println!(b.len);                 // 5
    println!(b[0]);                  // 104  ('h')

    let word: []u8 = s[1..4];        // s[lo..hi] em uma string -> []u8
    println!(word.len);              // 3    ('e', 'l', 'l')
    println!(word[0]);               // 101  ('e')
    return 0;
}
```

> [!note]
> Indexar um `[]u8` produz um byte bruto (`u8`), então `println!(b[0])` imprime o
> valor do código `104`, não o caractere `h`. Os bytes são UTF-8 exatamente como
> a string os armazena; caracteres de múltiplos bytes ocupam mais de um slot,
> assim como na indexação de strings em [Strings](/book/13-strings).

### Fatiamento por intervalo — `base[lo..hi]` e `base[lo..=hi]`

Um **índice de intervalo** fatia uma subvisão. `lo..hi` é **semiaberto** — inclui
`lo` e exclui `hi`, então seu comprimento é `hi - lo`. `lo..=hi` é **inclusivo** —
inclui `hi`, então seu comprimento é `hi - lo + 1`. Qualquer das formas é sem
cópia: o resultado é um `[]T` cujo `ptr` está deslocado dentro da base e cujo
`len` é a extensão.

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    defer v.free();
    v.push_all!(10, 20, 30, 40, 50);

    let sl: []i32 = v.as_slice();
    let mid: []i32 = sl[1..3];       // semiaberto [1, 3): índices 1, 2
    println!(mid.len);               // 2
    println!(mid[0]);                // 20
    println!(mid[1]);                // 30

    let inc: []i32 = sl[1..=3];      // inclusivo: índices 1, 2, 3
    println!(inc.len);               // 3
    println!(inc[2]);                // 40
    return 0;
}
```

Você pode fatiar por intervalo um `Vector`, outro slice ou — o caso de destaque —
uma **string**. Em uma string, `s[lo..hi]` produz uma visão de bytes `[]u8`
**sem alocação**: esta é a resposta do Glide ao `&str` do Rust, e ela **não
carrega nenhuma anotação de tempo de vida**. Onde `substring(a, b)` copia os
bytes para uma `string` nova, `s[a..b]` apenas aponta para eles.

> [!tip]
> Recorra a `s[lo..hi]` quando quiser *inspecionar* uma sequência de bytes —
> varrer, casar, comparar — sem pagar por uma cópia. Recorra a
> `s.substring(lo, hi)` quando precisar de uma `string` com posse que você possa
> guardar, retornar ou armazenar. O slice é o caminho rápido; a substring é o
> caminho durável.

## A indexação tem verificação de limites

Diferente de um `*T` bruto (ou de `Vector::get`, que confia em você), indexar um
slice tem **verificação de limites em tempo de execução**. Um slice carrega o seu
`len`, então a verificação custa uma comparação — e um índice inválido **gera
panic** em vez de ler memória arbitrária.

```glide title="índice de elemento fora do intervalo"
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    defer v.free();
    v.push_all!(1, 2, 3);
    let sl: []i32 = v.as_slice();
    println!(sl[5]);      // panic: slice index out of bounds
    return 0;
}
```

O fatiamento por intervalo também é verificado, com sua própria mensagem:

```glide title="intervalo fora do intervalo"
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    defer v.free();
    v.push_all!(1, 2, 3);
    let sl: []i32 = v.as_slice();
    let bad: []i32 = sl[0..99];   // panic: slice range out of bounds
    return 0;
}
```

Um intervalo vazio é válido e produz um slice de comprimento zero: `sl[2..2]` tem
`len == 0`.

## Slices como parâmetros

Slices existem para serem *passados*. Um parâmetro `[]T` é a maneira idiomática de
escrever uma função que lê uma sequência sem se importar se o chamador possui um
`Vector`, um subintervalo ou um slice de um slice — todos chegam como o mesmo
valor de duas palavras.

```glide
fn sum(s: []i32) -> i32 {
    let mut total: i32 = 0;
    for let i: i32 = 0; i < s.len; i++ { total = total + s[i]; }
    return total;
}

fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    defer v.free();
    v.push_all!(1, 2, 3, 4, 5);
    println!(sum(v.as_slice()));         // 15
    println!(sum(v.as_slice()[1..4]));   // 9  (2 + 3 + 4)
    return 0;
}
```

Note que `sum` nunca aloca nem libera: ela empresta os elementos pela duração da
chamada e não devolve nada. Esse é o propósito inteiro de um parâmetro slice.

## Uma visão jamais pode sobreviver à sua origem

Um slice é um **empréstimo de segunda classe** (veja o
[modelo de memória](/book/05-memory-model) para a regra geral). Ele flui *para
dentro* de chamadas livremente, mas jamais pode fluir *para fora*: você não pode
retornar um slice, e não pode armazenar um em um campo de struct. Essa única
restrição é por que os slices não precisam de **nenhuma
anotação de tempo de vida** — o compilador não precisa rastrear por quanto tempo
a visão vive, porque a visão não tem permissão para escapar do escopo que a criou.

Retornar um é rejeitado:

```glide title="borrow-return-type"
fn first_three(v: *Vector<i32>) -> []i32 {
    return v.as_slice();
    // error: cannot return a borrow `[]i32` — borrows and slices flow into
    //        calls, never out; return `*T` or a value
}
```

Armazenar um em um campo é rejeitado:

```glide title="borrow-in-field"
struct Window {
    data: []i32,
    // error: borrow/slice `[]i32` not allowed in struct field `data`
    //        (use `*T` instead)
}
```

E a origem fica congelada enquanto uma visão dela estiver viva. Como
`as_slice()` é um empréstimo **exclusivo**, o compilador proíbe mexer no vector —
até mesmo lê-lo — até que a visão termine:

```glide title="use-while-mut-borrowed"
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    defer v.free();
    v.push_all!(1, 2);
    let sl: []i32 = v.as_slice();
    v.push(3);            // error: cannot use `v` while `sl` mutably borrows it
    println!(sl[0]);
    return 0;
}
```

Esta é exatamente a regra que torna o fatiamento seguro: se `v.push(3)` crescesse
e realocasse o buffer, `sl.ptr` ficaria pendurado (dangling). Proibir a mutação
enquanto a visão está viva fecha esse buraco em tempo de compilação.

> [!note]
> O congelamento dura apenas enquanto a visão é de fato **usada** — um empréstimo
> morre no seu último uso, não no fim do bloco. Então reordenar o programa para
> terminar com o slice *antes* de mutar o vector compila sem problemas:
>
> ```glide
> let sl: []i32 = v.as_slice();
> println!(sl[0]);    // último uso de sl
> v.push(4);          // OK agora — a visão morreu, v está livre para crescer de novo
> ```

> [!tip]
> Como um slice não pode escapar, você nunca dá `free()` em um e nunca se
> preocupa com uma visão pendurada sobrevivendo ao seu buffer. Para *guardar* uma
> sequência de elementos, copie-a para algo com posse: construa um novo `Vector`
> ou use `s.substring(lo, hi)` para uma string. O slice é uma lente pela duração
> de uma chamada — nada mais.

## Fatiando ponteiros brutos (válvula de escape)

O fatiamento por intervalo também funciona sobre um `*T` puro, que é como a
camada de baixo nível constrói um slice sobre memória que ela gerencia à mão (uma
arena, um bloco de `malloc`, um buffer de FFI). Não há dono para verificar o
empréstimo aqui, então a segurança é sua — o ponteiro precisa realmente cobrir o
intervalo.

```glide
fn main() -> i32 {
    let p: *i32 = malloc(16) as *i32;
    p[0] = 10; p[1] = 20; p[2] = 30; p[3] = 40;

    let sl: []i32 = p[1..3];   // { p + 1, 2 } — não rastreado, camada manual
    println!(sl.len);          // 2
    println!(sl[0]);           // 20

    free(p as *u8);
    return 0;
}
```

O `[]T` que você obtém ainda verifica os limites dos *seus próprios* índices
contra `len`, mas nada verifica que `len` cabe na alocação subjacente — essa
garantia só vem com `as_slice()` / `as_bytes()`, que leem o comprimento de um
dono de verdade.

> [!recap]
> Um slice `[]T` é um ponteiro gordo `{ ptr, len }` — uma janela sem cópia e sem
> posse sobre elementos que outra pessoa segura. Crie um com `v.as_slice()`
> (visão exclusiva de um Vector), `s.as_bytes()` (visão `[]u8` compartilhada dos
> bytes UTF-8 de uma string) ou um índice de intervalo `base[lo..hi]`
> (semiaberto) / `base[lo..=hi]` (inclusivo). Em uma string, `s[lo..hi]` é o
> `&str` do Glide — uma visão de bytes sem tempo de vida e sem cópia. Leia `.len`
> como um **campo** e indexe com `sl[i]`, que tem verificação de limites e **gera
> panic** fora do intervalo. Um slice é um empréstimo de segunda classe: ele flui
> para dentro de chamadas mas nunca para fora, não pode ser retornado nem
> armazenado em um campo, e congela sua origem enquanto está vivo — que é por que
> o Glide não precisa de nenhuma anotação de tempo de vida para manter as visões
> seguras.

## Veja também

- [Vectors](/book/14-vectors) — o `Vector<T>` com posse que `as_slice()`
  visualiza.
- [Strings](/book/13-strings) — as visões de bytes `as_bytes` / `s[lo..hi]` e
  `substring` para a cópia com posse.
- [Modelo de memória](/book/05-memory-model) — empréstimos, empréstimos de
  segunda classe e por que o Glide não tem anotações de tempo de vida.
