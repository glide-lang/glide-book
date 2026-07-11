<!-- desc: O compilador de Glide é um colaborador, não um porteiro. Ele pega erros de digitação, tipos incompatíveis, violações de privacidade e bugs de memória antes de você rodar — e a maioria dos diagnósticos vem com um conserto de um clique. -->
<!-- keywords: erros, diagnósticos, did you mean, você quis dizer, quick fix, conserto, glide fix, lints, borrow checker, campo privado, sugestões -->
# Como o compilador acha seus bugs

> [!learn]
> O compilador como par de programação. Como um diagnóstico é organizado, e como lê-lo. As sugestões "você quis dizer?" para erros de digitação. Consertos de um clique — no editor via LSP e via `glide fix`. Os erros que protegem suas invariantes: privacidade, imutabilidade, borrows e código não usado — e por que o compilador te dá um erro limpo em vez de um crash. Como silenciar um lint quando você realmente quer. E como manter o layout arrumado com `glide fmt`.

Você já viu como falhas que acontecem *em tempo de execução* viram valores que você trata (`!T`, `?T`). Este capítulo é sobre a outra metade: os erros que Glide pega **antes do seu programa rodar**. O compilador lê seu código como um revisor cuidadoso — e quando acha algo, não diz só "não", ele tenta dizer exatamente o que fazer no lugar.

## Anatomia de um diagnóstico

Toda mensagem que o compilador imprime tem o mesmo formato. Aqui está um real:

```text
✗ unknown-type
  unknown type `Strng`; did you mean `string`?

  in src/main.glide:2:12
2 ┊     let x: Strng = "hi";
  ┊            ━━━━━
  ↪ check the spelling, or `import` the module that declares it
```

Lendo de cima para baixo:

- **`✗ unknown-type`** — o glifo de severidade (`✗` erro, `⚠` aviso) e o **código**. O código é um identificador estável que você pode pesquisar, suprimir ou consultar.
- **A mensagem** — o que deu errado, em linguagem clara. Muitas vezes termina com uma sugestão concreta.
- **A localização** — `arquivo:linha:coluna`, clicável na maioria dos terminais.
- **O sublinhado (`━━━━━`)** — aponta para o **token exato** que ofende, não para o começo do statement. Uma varredura por todo o repositório em 0.9.2 fez *todo* erro de tipo carregar esse trecho preciso, então você nunca precisa caçar o caractere.
- **`↪` ajuda** — uma dica de uma linha sobre como resolver essa *classe* de erro.

A mesma informação chega ao seu editor pelo **LSP inteligente**, onde o sublinhado vira um rabisco e a ajuda vira um tooltip. O language server também alimenta autocompletações, ir-para-definição, realce semântico e code actions — os consertos rápidos abaixo são os mesmos que o editor oferece no menu da lâmpada.

Os códigos vêm de todas as etapas do compilador, incluindo o parser: um token perdido ou um `;` esquecido é reportado como `expected-token` com um trecho preciso (e um conserto de inserção de `;`), então até erros de sintaxe apontam para o caractere a mudar.

## "Você quis dizer?" — sugestões para erros de digitação

Digite um nome errado e o compilador mede o quão perto ele está dos nomes que realmente existem no escopo, e sugere o mais próximo. Isso funciona para quatro tipos de nome:

```glide
let x: Strng = "hi";        // unknown type `Strng`; did you mean `string`?
let y: i32 = cont;          // unknown name `cont`; did you mean `count`?
let z = greting();          // unknown function `greting`; did you mean `greeting`?
return client.tokn;         // no field `tokn` on struct `Client`; did you mean `token`?
```

A correspondência é deliberadamente conservadora — nomes curtos exigem um acerto quase exato, então você não recebe palpites ruidosos como `ok` → `no`. Se nada estiver realmente próximo, você recebe só o erro simples, sem sugestão.

> [!tip]
> Uma sugestão é mais que texto. Cada um desses diagnósticos carrega um **conserto**, então o editor oferece uma ação de um clique **"Change to `string`"**, e o `glide fix` aplica pela linha de comando. Veja [consertos rápidos](#consertos-rpidos) abaixo.

## Consertos rápidos

Muitos diagnósticos sabem como se consertar. No editor eles aparecem no menu da lâmpada / `Ctrl+.` como **quick fixes**; na linha de comando, o `glide fix` aplica todos os consertos seguros de uma vez.

```sh
glide fix src/main.glide
```

O que é consertável automaticamente hoje:

| Você escreveu | O conserto |
| --- | --- |
| `let x: Strng = …` | Troca `Strng` → `string` (a sugestão) |
| `let n: int = …` | Troca o `int` aposentado → `i32` |
| `let x = 5` *(sem `;`)* | Insere o `;` faltante |
| `x = 6` *(onde `x` é um `let` simples)* | Adiciona o `mut` faltante na declaração |
| `let mut x = 5;` *(nunca reatribuído)* | Remove o `mut` desnecessário |
| `let tmp = …` *(não usado)* | Prefixa com `_` |
| um `c.recv()` solto | Envolve em `some(...)` / propaga com `?` |

> [!try]
> Escreva `let count: i32 = 5` e na linha seguinte `let total = conut + 1;`. O compilador sinaliza `conut` e oferece **Change to `count`**. Aceite, e o erro de digitação some — sem redigitar nada.

## Erros que protegem suas invariantes

Alguns diagnósticos não são sobre digitação — eles impedem você de quebrar uma regra que a linguagem garante.

### Privacidade de campo

Um campo de struct sem `pub` é privado **ao arquivo que o declara**. Lê-lo de outro arquivo é um erro, não um aviso:

```glide
// core.glide
pub struct Client {
    token: string,        // privado — sem `pub`
}

// main.glide
import core;
fn main() -> i32 {
    let c = core::Client::new("…");
    let t = c.token;      // x private-field: `token` é privado ao seu próprio arquivo
    return 0;
}
```

A mesma regra rege a construção: um struct com qualquer campo privado não pode ser construído com um literal de outro arquivo (`private-construction`) — ele controla sua construção através de uma função pública como `Client::new(...)`. É isso que permite a um tipo manter uma invariante: quem está de fora só toca no que você escolheu expor.

> [!note]
> Privacidade de método funciona diferente da de campo: métodos são alcançáveis entre arquivos independente de `pub`, e é por isso que `v.push(...)` funciona num `Vector` mesmo `push` não sendo `pub`. A autocompletação do editor espelha isso — esconde *campos* privados entre arquivos mas ainda oferece os métodos.

### Imutabilidade

Um binding `let` é imutável. Escrever nele — com `=`, um assign composto, `x++`, um `&mut x`, ou um método `&mut self` como `.insert(...)` num binding *de valor* — é um erro de compilação, e ele sempre chega com o mesmo conserto mecânico: adicionar `mut`.

```glide
fn main() {
    let x = 5;
    x = 6;              // x assign-immutable: declare como `let mut x`
}
```

```text
✗ assign-immutable
  cannot assign to `x` — it was declared immutable on line 2; declare it `let mut x`

  in src/main.glide:3:5
3 ┊     x = 6;
  ┊     ━
```

Parâmetros seguem a mesma regra (são imutáveis a menos que você escreva `mut name: T`). Como o conserto é puramente mecânico, ele é oferecido como um quick fix de um clique no seu editor e aplicado em massa pelo `glide fix`. Escritas *através* de um binding de ponteiro (`p.x = …` onde `p: *T`, ou `v.push(…)` num `let v = Vector::new()`) mutam o pointee, não o binding, então continuam legais num `let` simples.

### Borrow checking

O modelo de memória de Glide (capítulo anterior) é verificado em tempo de compilação. A posse (ownership) **se move** na transferência, borrows são **de segunda classe** (fluem para dentro de uma chamada mas nunca de volta), e o checador recusa qualquer código que leria memória já movida, faria aliasing mutável, ou deixaria um borrow pendurado. Ler um valor depois que sua posse foi movida é o mais comum:

```glide
struct Point { x: i32, y: i32 }
fn take(p: *Point) -> i32 { return p.x; }

fn main() -> i32 {
    let p: *Point = Point { x: 1, y: 2 };
    let q = take(p);    // a posse de `p` se move para dentro de `take`
    let r = take(p);    // x use-after-move: `p` foi movido na linha acima
    return q + r;
}
```

```text
✗ use-after-move
  value `p` was moved earlier in this function; its ownership now belongs to the target

  in src/main.glide:7:18
7 ┊     let r = take(p);
  ┊                  ━
```

O conjunto completo que o borrow checker impõe:

| Código | O que ele pega |
| --- | --- |
| `use-after-move` | ler um valor depois que sua posse foi movida (um `return`, `let b = a`, ou passar um `*T` possuído a uma função livre) |
| `assign-while-borrowed` | escrever num lugar enquanto um borrow vivo ainda o observa — *"o borrow observaria (ou perderia) a escrita"* |
| `use-while-mut-borrowed` | ler uma fonte enquanto uma view `&mut` dela está viva — passe pelo borrow em vez disso |
| `free-while-borrowed` | liberar um dono enquanto um borrow dele está vivo — *"o borrow ficaria pendurado"* |
| `borrow-return-type` | uma assinatura que tenta retornar `&T` / `&mut T`; borrows e slices fluem para dentro, nunca para fora |
| `borrow-alias-in-call` | passar `&mut x` enquanto `x` também está emprestado na mesma chamada (exclusividade) |

Por exemplo, um slice mantém uma view viva através de statements, então mutar a fonte por baixo dele é pego:

```text
✗ use-while-mut-borrowed
  cannot use `v` while `s` mutably borrows it — go through the borrow, or stop using the borrow first

  in src/main.glide:9:5
9 ┊     v.push(4);
  ┊     ━
```

Borrows morrem no seu último uso (NLL), então quando a view termina, a fonte fica livre de novo. Essa exclusividade — um `&mut` vivo ou muitos `&`, nunca os dois — é exatamente o que permite a Glide não precisar de **nenhuma anotação de lifetime**. Todos esses são em tempo de compilação, então toda uma classe de bugs de ponteiro pendurado e de corrida de dados é simplesmente impossível de representar. (A camada de escape com `malloc`/`free` cru e arenas tem suas próprias guardas, como `arena-escape` para um ponteiro que sobreviveria à arena para onde aponta.)

### Erros limpos, não crashes

Um compilador nunca deveria crashar no seu código — ele deveria dizer o que há de errado com ele. Glide 0.9.2 trouxe uma varredura que transformou dúzias de construções que antes emitiam C inválido ou crashavam o compilador em diagnósticos precisos: literais de heap `new T { }`, `as *dyn Trait` sem um impl, um `null` literal passado onde se espera um `&T`, um fallback `??` cujo tipo não bate, tipos de campo de struct desconhecidos, e definições duplicadas no mesmo arquivo.

```glide
struct Point { x: i32, y: i32 }
fn main() {
    let p = new Point { x: 1, y: 2 };   // x new-unsupported
}
```

```text
✗ new-unsupported
  `new Point { ... }` heap literals are not supported yet; write `let p: *Point = Point { ... };` instead

  ↪ bind the literal to a pointer instead: `let p: *T = T { ... };` heap-allocates and is auto-dropped
```

O mesmo espírito chega ao runtime: `unwrap()` num `!T` / `?T` que falhou agora **entra em pânico de forma uniforme** — ele aborta com uma mensagem apontando para o local da chamada, em vez de silenciosamente devolver um zero. Um pânico te diz exatamente onde a suposição quebrou:

```text
panic: called `unwrap()` on an err value
  at src/main.glide:7
```

A lição é a mesma que atravessa este capítulo: quando algo está errado, você recebe uma mensagem precisa e acionável — nunca um crash misterioso, e nunca uma resposta errada silenciosa.

## Lints: as sugestões menores do compilador

Além dos erros duros, o compilador aponta código que provavelmente não é o que você quis — como avisos que não bloqueiam o build:

- **`unused-var` / `unused-param` / `unused-fn`** — declarado mas nunca usado. Conserto: prefixe com `_`, ou apague.
- **`unnecessary-mut`** — um binding `mut` que nunca é reatribuído. Conserto: remova o `mut`.
- **`unused-result`** — um `!T` / `?T` que você não checou. Conserto: trate (`.is_ok()` / `.unwrap()`), propague com `?`, ou use `??` para padrão.
- **`unfreed-alloc`** — um handle de `malloc` sem `free` / `defer free` correspondente.

Cada um tem um quick fix ou uma dica de ajuda de uma linha, então o caminho à frente está sempre visível.

## Silenciando um lint de propósito

Às vezes você *quer* a coisa que um lint sinaliza. Anexe `@allow` à declaração para suprimir um código específico:

```glide
@allow("unused-fn")
fn scaffolding() -> i32 { return 0; }    // mantido de propósito, sem aviso
```

`@allow("unused")` silencia toda a família unused-*; `@allow("all")` silencia tudo naquela declaração. Use com moderação — um lint silenciado é um recado ao próximo leitor de que você considerou aquilo.

## Formatação: `glide fmt`

Um layout consistente é uma coisa a menos para discutir. O `glide fmt` reparseia um arquivo e o imprime de volta na forma canônica:

```sh
glide fmt src/main.glide            # escreve o resultado formatado no stdout
glide fmt src/main.glide --write    # reescreve o arquivo no lugar
```

É um round-trip *fiel* — a formatação nunca muda o significado do seu código, e preserva as grafias só-de-fonte que versões anteriores costumavam descartar: o sigilo de export `!field`, o `Self` dentro de corpos de `impl`, as declarações `trait` e a cláusula `impl Trait for Type` sobrevivem todos sem alteração.

> [!note]
> Este é o mesmo formatador que dá suporte ao **format-on-save** no seu editor via LSP, então um `glide fmt --write` manual e um salvamento no editor produzem saída idêntica. Rode-o num hook de pre-commit e seus diffs ficam sobre lógica, não espaço em branco.

## Juntando tudo

O fluxo de trabalho para o qual o compilador foi feito:

1. **Escreva** um pouco de código.
2. **Salve** — seu editor mostra rabiscos em tempo real (os mesmos diagnósticos que o `glide check` imprime), e o format-on-save arruma o layout.
3. **Olhe** a mensagem e a dica `>`; se houver um quick fix, aceite.
4. **Rode `glide fix`** antes de um commit para varrer o mecânico (erros de digitação, ponto e vírgula faltante, `mut` perdido, bindings não usados), e `glide fmt --write` para normalizar a formatação.

> [!recap]
> Diagnósticos têm um código (de todas as etapas, parser incluído), um trecho preciso sublinhando o token exato que ofende, e uma linha de ajuda. Erros de digitação ganham sugestões "você quis dizer?" que também são consertos de um clique no LSP inteligente e via `glide fix`. Privacidade, imutabilidade (`assign-immutable`, conserto mecânico de `mut`) e as regras de borrow (`use-after-move`, `assign-while-borrowed`, `free-while-borrowed`, …) são impostas como erros, não convenções. O compilador prefere um erro limpo a um crash, e `unwrap()` entra em pânico alto em vez de mentir. Lints pegam as coisas menores e quase sempre se consertam sozinhos. O `glide fix` aplica todos os consertos seguros de uma vez, e o `glide fmt` mantém o layout canônico sem nunca tocar no significado.
