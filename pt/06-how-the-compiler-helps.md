<!-- desc: O compilador de Glide é um colaborador, não um porteiro. Ele pega erros de digitação, tipos incompatíveis, violações de privacidade e bugs de memória antes de você rodar — e a maioria dos diagnósticos vem com um conserto de um clique. -->
<!-- keywords: erros, diagnósticos, did you mean, você quis dizer, quick fix, conserto, glide fix, lints, borrow checker, campo privado, sugestões -->
# Como o compilador acha seus bugs

> [!learn]
> O compilador como par de programação. Como um diagnóstico é organizado, e como lê-lo. As sugestões "você quis dizer?" para erros de digitação. Consertos de um clique — no editor via LSP e via `glide fix`. Os erros que protegem suas invariantes: privacidade, borrows e código não usado. Como silenciar um lint quando você realmente quer. E como manter o layout arrumado com `glide fmt`.

Você já viu como falhas que acontecem *em tempo de execução* viram valores que você trata (`!T`, `?T`). Este capítulo é sobre a outra metade: os erros que Glide pega **antes do seu programa rodar**. O compilador lê seu código como um revisor cuidadoso — e quando acha algo, não diz só "não", ele tenta dizer exatamente o que fazer no lugar.

## Anatomia de um diagnóstico

Toda mensagem que o compilador imprime tem o mesmo formato. Aqui está um real:

```text
x unknown-type
  unknown type `Strng`; did you mean `string`?

  in src/main.glide:2:12
2 |     let x: Strng = "hi";
  |            -----
  > check the spelling, or `import` the module that declares it
```

Lendo de cima para baixo:

- **`x unknown-type`** — o glifo de severidade (`x` erro, `!` aviso, `i` info) e o **código**. O código é um identificador estável que você pode pesquisar, suprimir ou consultar.
- **A mensagem** — o que deu errado, em linguagem clara. Muitas vezes termina com uma sugestão concreta.
- **A localização** — `arquivo:linha:coluna`, clicável na maioria dos terminais.
- **O sublinhado** — aponta para o trecho exato, então você não precisa caçar o caractere.
- **`>` ajuda** — uma dica de uma linha sobre como resolver essa *classe* de erro.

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

### Borrow checking

O modelo de memória de Glide (capítulo anterior) é verificado em tempo de compilação. O compilador recusa código que faria aliasing ou usaria memória já liberada:

- **`overlap-borrow`** — pegar `&x` e `&mut x` na mesma chamada. Separe em statements distintos.
- **`use-after-free`** — tocar num valor depois de `.free()` consumi-lo.
- **`arena-escape`** — retornar um ponteiro para uma arena que está prestes a ser resetada.

Esses nunca chegam ao runtime, então toda uma classe de bugs de ponteiro pendente é simplesmente impossível de representar.

## Lints: as sugestões menores do compilador

Além dos erros duros, o compilador aponta código que provavelmente não é o que você quis — como avisos que não bloqueiam o build:

- **`unused-var` / `unused-param` / `unused-fn`** — declarado mas nunca usado. Conserto: prefixe com `_`, ou apague.
- **`unnecessary-mut`** — um binding `mut` que nunca é reatribuído. Conserto: remova o `mut`.
- **`unused-result`** — um `!T` / `?T` que você não checou. Conserto: trate `.ok`, propague com `?`, ou use `??` para padrão.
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
> Diagnósticos têm um código (de todas as etapas, parser incluído), um trecho preciso e uma linha de ajuda. Erros de digitação ganham sugestões "você quis dizer?" que também são consertos de um clique no LSP inteligente e via `glide fix`. Regras de privacidade e borrow são impostas como erros, não convenções. Lints pegam as coisas menores e quase sempre se consertam sozinhos. O `glide fix` aplica todos os consertos seguros de uma vez, e o `glide fmt` mantém o layout canônico sem nunca tocar no significado.
