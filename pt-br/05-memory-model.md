<!-- desc: Como Glide libera memória sem um coletor de lixo e sem anotações de tempo de vida. Posse, movimentos, auto-drop, empréstimos e boxes — explicados do zero. -->
# Modelo de memória

> [!learn]
> O que significa "possuir" um valor em Glide, e por que valores com posse se liberam sozinhos. Como a posse **se move** quando você passa um valor adiante, e o que o erro `use-after-move` está te dizendo. Como `&` e `&mut` fazem empréstimo sem transferir a posse. Por que você **jamais** escreverá anotações de tempo de vida como `'a` (a coisa do Rust).

Em Python e JavaScript, você nunca pensa em quem libera memória. Você aloca algo, e em algum momento depois um *coletor de lixo* percebe que nada mais referencia aquele valor e o recupera. Funciona, mas tem custos: pausas imprevisíveis, overhead de memória extra, e você genuinamente não sabe quando os destrutores são disparados.

Em C, o extremo oposto: você chama `malloc` e chama `free`. Esqueça o `free` e você vaza. Chame duas vezes e você trava.

Glide encontra um caminho do meio. Um valor no heap tem **posse por padrão** — o binding que o cria o possui, a posse **se move** quando você o entrega adiante, e ele **se libera sozinho** ao fim do seu escopo. Você não escreve nenhum `free` no caso comum, e o compilador detecta uso-após-liberação e dupla-liberação antes mesmo do seu programa rodar. Sem coletor de lixo. Sem anotações de tempo de vida como o `'a` do Rust. Este capítulo explica como tudo se encaixa.

## Onde cada coisa vive

Dois lugares onde um valor pode residir:

- **A pilha**: valores escalares (`i32`, `bool`, `f64`...) e structs de dados puros (`let p: Point = Point { x: 1, y: 2 };`). Barato, automático, com escopo restrito à chamada de função. Copiado na atribuição e no retorno.
- **O heap**: qualquer coisa que cresce em tempo de execução — `Vector<T>`, `HashMap<V>`, um tipo definido pelo usuário via `MinhaCoisa::new()`, ou um literal de struct que você liga por meio de um ponteiro. Valores no heap são acessados por meio de um ponteiro (`*T`), e o compilador gerencia o tempo de vida deles por você.

```glide
let n: i32 = 42;                       // pilha
let p: *Point = Point { x: 1, y: 2 };  // heap — com posse, liberado por você
```

## Posse por padrão: limpeza que você não escreve

Quando você liga um valor no heap a um nome, esse binding **possui** o valor. Quando o escopo do binding termina, o compilador libera o valor — você não escreve nenhum `free`. Isso se chama **auto-drop**, e é a coisa mais importante para internalizar: para o caso do dia a dia, o gerenciamento de memória é *automático*.

```glide
fn process() -> i32 {
    let v = Vector::new();   // v possui um novo vetor no heap
    v.push(10);
    v.push(20);
    return v.len();
}                            // compilador libera v aqui — você não escreveu nenhum `free`
```

Sem marcador `*`, sem `.free()`, sem cerimônia. Um `Vector`, `HashMap`, `string` ou `Box` local se libera na chave de fechamento do seu escopo. Isso vale em todo caminho de saída — `return` antecipado, um ramo `if`, propagação de erro com `?` — o compilador libera exatamente os valores que estão ativos em cada caminho, no ponto exato.

```glide
fn main() -> i32 {
    let v = Vector::new();
    v.push(1);
    if v.len() > 0 {
        let w = Vector::new();   // com posse dentro deste ramo
        w.push(10);
    }                            // w é liberado aqui, ao fim do ramo
    return 0;
}                                // v é liberado aqui, ao fim de main
```

`w` só é alcançável dentro do bloco `if`, então sua liberação vai na `}` de fechamento do bloco. `v` é alcançável ao longo de todo `main`, então sua liberação vai logo antes do `return 0;`. Você não vê nenhuma chamada a `free`; o compilador as emite nos pontos exatamente certos.

## A posse se move

Um valor com posse tem exatamente um dono por vez. No instante em que você o transfere para algum lugar, a posse **se move** — o binding antigo é esvaziado, e o novo dono se torna responsável por liberá-lo. Transferências que movem:

- `return v` — entrega a posse ao chamador (que então faz o auto-drop).
- `let b = a` e `a = b` — move o valor para o novo binding.
- um literal de struct `T { campo: v }` — move `v` para o campo.
- passar um valor com posse ao parâmetro `*T` de uma **função livre** — o chamado assume a posse.

```glide
struct Buf { n: i32 }

fn consume(b: *Buf) -> i32 {    // param *T de fn livre: assume a posse
    return b.n;
}

fn main() -> i32 {
    let b: *Buf = Buf { n: 5 };
    let x = consume(b);         // a posse de b se move para consume
    let y = consume(b);         // ✗ use-after-move: b já foi entregue
    println!("${x} ${y}");
    return 0;
}
```

O compilador te impede na segunda chamada:

```
✗ use-after-move
  value `b` was moved earlier in this function; its ownership now belongs to the target
```

Esse erro resume toda a história de segurança em uma linha: a posse de `b` deixou esta função na primeira chamada, então lê-lo de novo tocaria memória que outro dono pode já ter liberado. Reatribuir o binding (`b = Buf { n: 9 };`) o revive — depois disso você pode usá-lo novamente.

> [!note] Retornar um valor com posse é permitido
> Diferentemente de alguns modelos de posse anteriores, `return v` **não** é um erro. Retornar é apenas um movimento: a posse flui para o chamador, que se torna responsável pela liberação. Então um construtor que monta algo e o devolve é o padrão normal e encorajado — nenhuma dança especial de "ponteiro bruto" é necessária.

```glide
fn make_list() -> *Vector<i32> {
    let v = Vector::new();
    v.push(1);
    v.push(2);
    return v;                 // a posse se move para o chamador
}

fn main() -> i32 {
    let list = make_list();   // agora nós o possuímos
    println!("${list.len()}");
    return 0;                 // liberado aqui
}
```

## Reatribuir libera o valor antigo primeiro

Quando você atribui um novo valor a um binding que já possui um, o compilador libera o valor antigo *antes* de o novo tomar seu lugar. Um laço que reconstrói um valor a cada iteração não vaza:

```glide
fn main() -> i32 {
    let mut v = Vector::new();
    let mut i = 0;
    while i < 3 {
        v = Vector::new();    // o vetor anterior é liberado aqui, e então substituído
        v.push(i);
        i = i + 1;
    }
    println!("${v.len()}");
    return 0;
}
```

## Empréstimos: emprestar, não dar

Mover a posse toda vez que você quisesse que uma função *olhasse* um valor seria exaustivo. Então na maior parte do tempo você não o move — você o **empresta**. Um **empréstimo** é acesso temporário a um valor que o tomador não possui. Dois sabores:

- `&T` — **empréstimo compartilhado**. Somente leitura. Vários ao mesmo tempo.
- `&mut T` — **empréstimo exclusivo**. Leitura/escrita. Apenas um por vez, sem outros.

Um empréstimo flui *para dentro* de uma chamada e termina quando a chamada retorna; a posse nunca deixa o chamador.

```glide
struct Counter { n: i32 }

fn read(c: &Counter) -> i32 {   // empréstimo compartilhado: somente leitura
    return c.n;
}

fn bump(c: &mut Counter) {      // empréstimo exclusivo: leitura/escrita
    c.n = c.n + 1;
}

fn main() -> i32 {
    let mut c: Counter = Counter { n: 0 };
    bump(&mut c);               // empresta, com escrita
    bump(&mut c);
    println!("${read(&c)}");    // ainda nosso — os empréstimos terminaram quando as chamadas retornaram
    return 0;
}
```

Leia o padrão:
- O tipo do parâmetro diz que acesso a função precisa.
- O chamador marca o ponto com `&` ou `&mut` para combinar.
- A posse permanece com o chamador o tempo todo.

Um dono de heap coage automaticamente para um empréstimo compartilhado — passe-o **puro** (sem `&`) onde um `&T` é esperado:

```glide
fn total(v: &Vector<i32>) -> i32 {
    let mut sum = 0;
    let mut i = 0;
    while i < v.len() {
        sum = sum + v.get(i);
        i = i + 1;
    }
    return sum;
}

fn main() -> i32 {
    let v = Vector::new();
    v.push(1);
    v.push(2);
    v.push(3);
    println!("total = ${total(v)}");    // v é emprestado para a chamada
    println!("ainda nosso: ${v.len()}"); // e continua nosso depois
    return 0;
}
```

> [!tip] Prefira `&` (empréstimos compartilhados) como padrão
> Se uma função só lê, receba `&T`. Se ela precisa mutar, receba `&mut T`. Receba um parâmetro `*T` com posse apenas quando a função genuinamente precisa *guardar* o valor — armazená-lo em uma struct ou liberá-lo — e aceite que o chamador abre mão dele.

## Por que Glide não precisa de anotações de tempo de vida

Rust força você a anotar **por quanto tempo os empréstimos vivem** quando não consegue descobrir sozinho (`fn foo<'a>(...)`). Glide contorna o problema inteiro com uma regra: empréstimos são **de segunda classe**. Um empréstimo pode fluir *para dentro* de uma chamada, mas nunca pode fluir *para fora* — você não pode retornar um `&T`, guardá-lo em um campo de struct, colocá-lo dentro de um `Vector`/tupla/`?`/`!`, ou enviá-lo a outra tarefa.

Como um empréstimo nunca pode escapar da chamada para a qual foi passado, ele nunca pode sobreviver ao valor que aponta — *por construção*. Não sobra nada para uma anotação de tempo de vida descrever.

```glide
fn leak(p: &Point) -> &Point {   // ✗ borrow-return-type: um empréstimo não pode ser retornado
    return p;
}
```

A troca: no caso raro em que você genuinamente precisa que um valor sobreviva à chamada, você não contorna com uma anotação — você devolve um valor **com posse** (retorne `T`, não `&T`), ou reestrutura para que o pai segure o valor e passe um empréstimo novo a cada ponto de chamada. Para 95% dos casos, isso é um grande ganho de ergonomia: você escreve empréstimos livremente e nunca pensa em tempos de vida.

## Boxes: heap seguro para dados recursivos

Algumas formas não podem ser structs de pilha simples. Um nó de lista encadeada que contém *outro nó* seria infinitamente grande se armazenado inline. A solução é um **`Box<T>`**: um handle seguro e com posse para um único `T` alocado no heap. O handle é um valor pequeno que vive inline; só o `T` "boxado" fica no heap. É exatamente a indireção necessária para tornar tipos recursivos finitos:

```glide
struct Node<T> { data: T, next: ?Box<Node<T>> }

impl<T> Node<T> {
    fn new(data: T) -> Node<T> {
        return Node { data: data, next: none() };
    }
    fn push(&mut self, data: T) {
        match self.next {
            some(b) => b.get_mut().push(data),               // recorre no nó de verdade
            none() => self.next = some(Box::new(Node::new(data))),
        }
    }
    fn len(&self) -> i32 {
        match self.next {
            some(b) => { return 1 + b.get_mut().len(); }
            none() => { return 1; }
        }
    }
}

fn main() -> i32 {
    let mut head: Node<i32> = Node::new(10);
    head.push(20);
    head.push(30);
    println!("length = ${head.len()}");   // 3
    return 0;
}
```

Um `Box<T>` aloca em `Box::new(v)` e se libera sozinho sob auto-drop, como qualquer outro valor com posse. Três métodos fazem o trabalho: `.get()` lê o valor boxado por cópia, `.set(v)` o sobrescreve no lugar, e `.get_mut()` devolve um ponteiro para o slot no heap para você percorrer e mutar a estrutura. O campo `?Box<Node<T>>` é um box *opcional* — `some(...)` para "há um próximo nó", `none()` para o fim.

## Campos `own` e liberação recursiva

Quando um campo de struct segura um valor no heap pelo qual a struct é responsável, marque-o com `own`. Na liberação, o compilador libera esse campo — recursivamente, seguindo toda a cadeia:

```glide
struct Node { value: i32, next: own *Node }
struct List { head: own *Node }

fn main() -> i32 {
    let n2: *Node = Node { value: 2, next: null };
    let n1: *Node = Node { value: 1, next: n2 };
    let list: *List = List { head: n1 };   // possui a cadeia inteira
    println!("first = ${list.head.value}");
    return 0;                               // list, n1, n2 todos liberados na drop
}
```

Um campo `*T` simples é uma referência **sem posse** — a struct aponta para ele mas não o libera. `own T` é abreviação de `own *T`. Uma struct com campos de heap com posse é gerenciada no heap; uma struct de dados puros permanece um valor de pilha copiado.

## Strings efêmeras de graça

Operações com strings que produzem um resultado descartável — `a + b`, `.substring(...)`, `.to_string()`, uma interpolação `${...}` usada uma vez — não precisam de nenhuma contabilidade sua. A análise de fluxo do compilador percebe que a string intermediária nunca escapa e a recupera a **custo zero**: sem contagem de referências, sem GC, sem `free`. Um laço acumulador que segue concatenando simplesmente funciona:

```glide
fn main() -> i32 {
    let mut acc = "";
    let mut i = 0;
    while i < 3 {
        acc = acc + "x-${i} ";   // cada lado direito descartável é recuperado
        i = i + 1;
    }
    println!("${acc}");          // x-0 x-1 x-2
    return 0;
}
```

## Válvulas de escape: arenas e memória bruta

O modelo automático cobre a esmagadora maioria do código. Duas válvulas de escape permanecem para quando você quer controle manual.

**Arenas** — um saco de alocações que compartilham um único tempo de vida, liberado de uma só vez. Ótimo para um caminho crítico que aloca centenas de pequenos objetos por operação (analisar uma requisição, processar um quadro) e joga todos fora ao fim:

```glide
struct Point { x: i32, y: i32 }

fn main() -> i32 {
    let arena: *Arena = Arena::new(4096);
    defer arena.free();                    // libera tudo de uma vez

    let p: *Point = arena.alloc(sizeof(Point)) as *Point;
    p.x = 3;
    p.y = 4;
    println!("${p.x + p.y}");
    return 0;
}
```

`arena.free()` recupera tudo em uma operação; `arena.reset()` a rebobina para reuso sem devolver a memória.

**`malloc`/`free` bruto** — para memória que o compilador *não* deve rastrear (handles de FFI, estado intencionalmente com o tempo de vida do programa). Aloque bruto e libere você mesmo:

```glide
struct Point { x: i32, y: i32 }

fn main() -> i32 {
    let p: *Point = malloc(sizeof(Point)) as *Point;   // não rastreado
    p.x = 1;
    p.y = 2;
    println!("${p.x + p.y}");
    free(p as *void);                                  // você o libera
    return 0;
}
```

> [!mistake] `new T { }` não existe
> Não há palavra-chave `new`. Para alocar uma struct no heap, ligue um literal de struct por meio de um ponteiro — `let p: *Point = Point { x: 1, y: 2 };`. Esse valor tem posse e é auto-dropado como qualquer outro. Escrever `new Point { ... }` é um erro de compilação (`new-unsupported`) que te diz exatamente isso.

> [!tip] Não recorra a arenas cedo demais
> O modelo auto-drop padrão lida muito bem com a esmagadora maioria dos programas. Arenas e memória bruta são ferramentas para *caminhos críticos* — código que executa milhões de vezes por segundo. Se você não tem certeza de que seu código é um caminho crítico, provavelmente não é.

## Por que não há coletor de lixo

Três razões pelas quais Glide prescinde do GC:

1. **Desempenho previsível.** Um GC introduz pausas que você não consegue cronometrar. Para um servidor que trata milhares de requisições por segundo, uma pausa de 50ms do GC é um pico de latência de 50ms para qualquer usuário que tenha o azar de cair no meio dela.
2. **Menor overhead de memória.** GCs tipicamente mantêm 1,5–3× o conjunto de trabalho ativo a qualquer momento. A posse em tempo de compilação usa exatamente o que você precisa.
3. **Honestidade.** Um GC esconde a alocação. Com a posse, você consegue ler uma função e saber o que aloca e o que não aloca.

O custo é o que este capítulo acabou de cobrir: você pensa um pouco sobre quem possui o quê, e ocasionalmente o compilador te faz reestruturar em vez de criar aliases livremente. O retorno são programas rápidos, previsíveis e enxutos.

## Tabela comparativa rápida

O que Python faz | O que Glide faz
--- | ---
Contagem de referências + GC | Sem GC — valores com posse se liberam ao fim do escopo
Liberado quando a última referência cai | Liberado ao fim do escopo do binding dono
Tudo é uma referência | Valores na pilha são copiados; heap com posse via `*T`; emprestado com `&` / `&mut`
Sem anotação de memória | A posse se move na transferência; empréstimos só fluem para dentro de chamadas
Uso-após-liberação trava em tempo de execução | Use-after-move / uso-após-liberação é um erro de **compilação**
Sem jeito de expressar controle manual | Arenas e `malloc`/`free` bruto como válvulas de escape

## Para onde ir agora

Você já consegue ler código Glide e entender quem possui o quê, quando as coisas são liberadas e por que não há anotações de tempo de vida a escrever. O próximo capítulo — [Como o compilador ajuda](/book/06-how-the-compiler-helps) — é sobre os diagnósticos que pegam esses erros, e as ferramentas que transformam o compilador em um par de programação.

> [!recap]
> Um valor no heap tem **posse** do binding que o cria e **se libera sozinho** ao fim do seu escopo — sem `free`, sem `.free()`, sem GC. A posse **se move** em `return`, `let b = a`, armazenamentos em campos de struct e parâmetros `*T` de funções livres; ler um valor movido é um erro de compilação `use-after-move`, e reatribuir libera o valor antigo primeiro. Para deixar uma função tocar um valor sem tomá-lo, empreste com um **empréstimo**: `&T` somente leitura, `&mut T` leitura/escrita — empréstimos fluem *para dentro* de chamadas e nunca para fora, e é por isso que Glide precisa de **zero anotações de tempo de vida**. `Box<T>` te dá indireção segura e com posse no heap para dados recursivos; campos `own` liberam sua cadeia na drop; strings descartáveis são recuperadas por análise a custo zero. Arenas e `malloc`/`free` bruto permanecem como válvulas de escape para caminhos críticos.
</content>
