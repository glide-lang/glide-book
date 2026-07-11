<!-- desc: Do zero ao seu primeiro programa em Glide. Instale o toolchain, entenda o que `glide run` faz por baixo dos panos, e conheça os quatro comandos que você usará todos os dias. -->
# Primeiros passos

> [!learn]
> O que é o `glide`, como instalá-lo e como rodar seu primeiro programa. Os quatro comandos de CLI que você vai digitar o tempo todo. O que significa "compilar" quando um programa não tem um interpretador supervisionando a execução como o Python faz.

Glide é uma **linguagem de sistemas** compacta: ela compila para um binário real que você pode enviar a um servidor sem precisar ter o Glide instalado. Se você já usou Python ou JavaScript, vai notar uma diferença importante: não há nenhum interpretador acompanhando o seu código enquanto ele roda. O programa é traduzido para instruções de máquina uma única vez (chamamos isso de *compilar*), e são essas instruções que de fato executam. É por isso que programas em Glide podem ser pequenos, rápidos, e não precisam de nada extra instalado para rodar.

O toolchain é **um único binário** (`glide`) e os projetos são descritos por uma **única struct** em um arquivo chamado `glide.glide`. É basicamente isso em termos de infraestrutura — em dois minutos estaremos escrevendo código.

## Instalação

No macOS e no Linux, cole isso no seu terminal:

```sh
curl -fsSL https://glide-lang.org/install.sh | bash
```

No Windows, abra o PowerShell e cole isso:

```powershell
irm https://glide-lang.org/install.ps1 | iex
```

Os dois instaladores buscam a **última release automaticamente** — não há versão para escolher. No Linux e no macOS o instalador coloca um wrapper em `~/.local/bin/glide` (o compilador em si fica em `~/.local/share/glide`); no Windows ele instala sob `%LOCALAPPDATA%` e atualiza o seu `PATH`. Reinicie o terminal e então verifique:

```sh
glide version
```

Você deve ver `glide 0.9.2` ou mais recente. Este livro documenta o Glide 0.9.2.

> [!tip] Qual build eu recebo?
> O padrão é um binário pequeno (~3 MB) que compila o seu código com o `gcc` ou `clang` que já existe na sua máquina. Se você prefere um toolchain que não precisa de *nada* mais instalado, adicione `--bundle` (bash) ou `-Bundle` (PowerShell): o build self-contained traz o seu próprio backend C e até compila cruzado sem nenhum compilador do sistema. Tudo neste livro funciona igual nos dois.

> [!note] Os mesmos comandos em todos os sistemas
> O Glide é de primeira classe nas três plataformas: Linux, macOS e Windows cada um compila e roda o toolchain completo e a suíte de testes. Os comandos `run`, `build` e `check` funcionam de forma idêntica em cada um, então nada neste livro é específico de um sistema operacional, a menos que isso seja dito.

> [!mistake] Se aparecer `glide: command not found`
> O seu shell não consegue encontrar o binário no `PATH`. O instalador imprimiu a linha de export — cole-a no `~/.bashrc` (ou `~/.zshrc`, ou o equivalente para o seu shell) e reinicie o terminal. No Windows, saia da sessão e entre novamente para que o `PATH` seja recarregado.

## Seu primeiro programa

Crie um arquivo chamado `hello.glide` com este conteúdo:

```glide title="hello.glide"
fn main() -> i32 {
    println!("hello, glide");
    return 0;
}
```

Agora rode-o:

```sh
glide run hello.glide
```

Você deve ver `hello, glide` impresso. É isso — você escreveu, compilou e executou um programa em Glide.

Vamos olhar para as quatro partes desse trecho, porque todas elas carregam significado que você verá em todo arquivo Glide:

- **`fn main()`** — `fn` declara uma função. `main` é o nome que o toolchain procura quando você roda um programa: é o **ponto de entrada**, o lugar onde a execução começa.
- **`-> i32`** — a função retorna um valor do tipo `i32` (um inteiro de 32 bits). No caso de `main`, o valor de retorno se torna o **código de saída** do programa: `0` significa sucesso, qualquer outro valor significa falha. (Experimente `return 1;` e rode o arquivo novamente — o `glide run` vai sair com um status diferente de zero.)
- **`println!(...)`** — `println!` escreve uma linha no stdout. O `!` no final faz parte do nome; ele indica que isso é uma **macro** (um recurso que faz manipulação de texto em tempo de compilação). Por enquanto, trate-o como "a função de imprimir."
- **`return 0;`** — toda instrução termina com `;`. O `return` é obrigatório — Glide não infere um valor de retorno a partir da última expressão como algumas linguagens fazem.

> [!try]
> Edite a string para dizer outra coisa (`"hello, world!"` ou o seu nome). Rode `glide run hello.glide` novamente. A mudança deve aparecer imediatamente — esse é o ciclo completo de editar-compilar-executar.

## Um projeto de verdade

Um único arquivo é suficiente para um script, mas quando você passar de cem linhas vai querer um projeto. O `glide new` cria um pra você:

```sh
glide new hello
cd hello
```

Isso cria a seguinte estrutura:

```text
hello/
  glide.glide        o manifesto — nome, versão, deps, alvo de build
  src/
    main.glide       fn main() fica aqui
  .gitignore
```

Agora abra o `glide.glide`. Não é um arquivo de configuração YAML ou JSON — é **código-fonte Glide**, declarando uma variável chamada `manifest` do tipo `Package`:

```glide title="glide.glide"
let manifest: Package = Package {
    name:        "hello",
    version:     "0.1.0",
    description: "",
    author:      "",
    license:     "",
    repository:  "",
    bin:         "src/main.glide",
    deps: vec_of(
    ),
};
```

A CLI nunca *compila* esse arquivo — ela lê os campos literais que estão nele. O motivo de ele ainda usar sintaxe Glide (em vez de YAML) é que você pode editá-lo com todas as suas ferramentas normais (completação via LSP, destaque de sintaxe, etc.) e a estrutura é a mesma de todo o resto da linguagem.

> [!tip] Por que o manifesto é escrito em Glide?
> A maioria das linguagens tem uma linguagem de configuração separada (Python tem `pyproject.toml`, Node tem `package.json`, Rust tem `Cargo.toml`). Glide reutiliza sua própria sintaxe: uma linguagem a menos para aprender, e o mesmo suporte de editor que você já tem para arquivos `.glide` funciona no manifesto também.

De dentro do diretório do projeto, os comandos não precisam de um argumento de arquivo — eles buscam `bin: "src/main.glide"` no manifesto:

```sh
glide run       # compila + roda src/main.glide
glide build     # compila para ./build/hello.exe (ou ./build/hello no Linux/macOS)
glide check     # faz verificação de tipos sem compilar — retorno rápido para o seu editor
```

## Os quatro comandos que você usará todo dia

Toda CLI tem dezenas de opções. Esses quatro cobrem a maior parte de um dia real escrevendo Glide:

- **`glide run`** — compila e executa. O padrão enquanto você escreve código. Passe um caminho de arquivo (`glide run foo.glide`) para casos avulsos, ou apenas `glide run` dentro de um projeto.
- **`glide build`** — compila e para. Por padrão o binário é **totalmente estático** (musl no Linux), então roda em qualquer máquina daquele SO/arquitetura sem nenhuma biblioteca compartilhada para levar junto; `--dynamic` desativa isso. Use `--release` para o build de produção otimizado (faz strip do binário e deixa o linker descartar código não utilizado). Use `--target=x86_64-linux-musl` (ou `aarch64-apple-darwin`, ou `x86_64-windows-gnu`) para compilar cruzado para outro sistema operacional sem sair da sua máquina — a biblioteca C do alvo é baixada uma vez, no primeiro uso. Há ainda outros modos de build — `--tiny` para um binário hospedado mínimo, `--no-std` para builds freestanding/de kernel — e você pode encaminhar flags diretamente para o compilador C (por exemplo, `--opt=3`, `--cflag=-march=native`).
- **`glide check`** — somente verificação de tipos, sem geração de código de máquina. Usado por editores e CI. Rápido: consegue apontar uma incompatibilidade de tipos em milissegundos.
- **`glide new <name>`** — cria um projeto novo. Use `glide new <name> --lib` se você estiver começando uma biblioteca da qual outros vão depender.

Mais dois que você vai conhecer em [Gerenciamento de pacotes](/book/10-package-management):

- **`glide add <user/repo>`** — adiciona uma dependência externa ao `glide.glide` (há também a forma mais longa `glide add <name> <git-url> <rev>`).
- **`glide fetch`** — baixa as dependências declaradas no manifesto para `build/deps/`.

## O que aconteceu por baixo dos panos

Quando você rodou `glide run hello.glide`, o toolchain passou por cinco etapas:

1. **Parse** — lê o texto e constrói uma árvore (uma AST) que representa a estrutura do programa.
2. **Verificação de tipos** — verifica se toda variável é usada no tipo em que foi declarada, se toda função recebe os tipos de argumento corretos e se todo valor vive tempo suficiente. É aqui que a maioria dos erros de iniciante é capturada — em tempo de compilação, antes de o programa executar.
3. **Emissão de C** — traduz a AST para código-fonte C.
4. **Compilação do C** — invoca um compilador C: o `cc` / `clang` da sua máquina por padrão, ou o backend embutido numa instalação `--bundle`.
5. **Execução** — executa o binário resultante.

Você pode parar em qualquer etapa. `glide check` para após a etapa 2. `glide emit hello.glide` imprime o C gerado no stdout caso você queira dar uma olhada. O binário final é apenas um executável nativo comum — empacote-o, envie-o, rode-o em um servidor sem o Glide instalado.

> [!note] Vindo do Python ou do JavaScript?
> Python e JavaScript pulam as etapas 3 e 4: o interpretador lê o seu código-fonte e o executa diretamente a cada vez. É por isso que um erro de digitação em uma função do Python que nunca é chamada não falha até que a função seja de fato chamada. Em Glide, a etapa 2 (verificação de tipos) captura muito mais bugs **antes de o programa rodar**, em troca de um ciclo de edição um pouco mais lento. A meta é manter esse ciclo em poucos segundos.

## Para onde ir agora

Você tem um toolchain funcionando e um primeiro programa. O restante do livro constrói a linguagem a partir deste ponto:

- O próximo capítulo ([Tipos e bindings](/book/02-types-and-bindings)) fala sobre os valores que você pode armazenar: inteiros e floats por largura, strings, structs, vetores, hashmaps. É onde você vai ver o sistema de tipos estático do Glide entrar em ação de verdade.
- Depois disso, [Funções e fluxo de controle](/book/03-functions-and-control-flow) cobre `if` / `match` / `for` e como blocos retornam valores.

> [!recap]
> `glide` é um único binário. `glide run file.glide` compila e executa. Projetos de verdade vivem em um diretório com um manifesto `glide.glide`. Os quatro comandos do dia a dia são `run`, `build`, `check`, `new`. A verificação de tipos acontece em tempo de compilação, o que captura mais bugs antecipadamente do que o Python faz.
