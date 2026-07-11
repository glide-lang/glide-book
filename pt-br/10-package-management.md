<!-- desc: A outra metade da história: a CLI glide que gerencia suas dependências. add, remove, fetch, update, tree, info, search, clean, install — onde as deps ficam no disco, o cache endereçado por conteúdo e o lockfile que torna um clone novo reproduzível. -->
# Gerenciamento de pacotes

> [!learn]
> Os comandos `glide` que gerenciam dependências de ponta a ponta: `add` / `remove` para editar o manifesto, `fetch` / `update` para baixar, `tree` / `info` / `search` para inspecionar, `clean` para reiniciar e `install` para transformar um projeto em uma ferramenta no seu `PATH`. Além de onde as deps realmente ficam — `build/deps/`, o cache endereçado por conteúdo em `~/.glide/` e o arquivo `glide.lock` que fixa tudo.

O capítulo anterior — [Módulos e pacotes](/book/09-modules-and-packages) — mostrou o manifesto `glide.glide` e o campo `deps` que ele carrega. Este capítulo é o ferramental em torno dele: a CLI que lê esse manifesto, baixa código do git e mantém um lockfile para que um clone novo compile exatamente os mesmos bytes. Você quase nunca edita a lista de deps do `glide.glide` à mão — você a controla com `glide add` e `glide remove`, e deixa o `glide fetch` cuidar do resto.

## O campo `deps`, mais uma vez

Uma dependência é um valor `Dep` dentro da lista `deps` do manifesto. Existem exatamente dois tipos:

```glide title="glide.glide"
let manifest: Package = Package {
    name:    "myapp",
    version: "0.1.0",
    bin:     "src/main.glide",
    deps: vec_of(
        Dep::git("logger", "github.com/x/logger", "v1.0.0"),
        Dep::path("auth", "../auth"),
    ),
};
```

- **`Dep::git(name, url, rev)`** — um pacote baixado de um host git. `name` é o alias pelo qual você o `import`a; `url` é o repositório; `rev` é uma tag, branch ou SHA de commit.
- **`Dep::path(name, local_path)`** — um pacote que já está no seu disco, relativo ao manifesto (ou um caminho absoluto). Sem download, sem entrada no lock — útil ao desenvolver dois projetos em paralelo.

> [!note] O manifesto é dado, não um programa
> A CLI nunca *compila* o `glide.glide`. Ela faz o parse do arquivo com o parser normal de Glide e percorre a árvore sintática atrás dos campos literais que reconhece — `Package`, `Dep::git`, `Dep::path`, `vec_of`. É por isso que você nunca `import`a nada para definir `Package`, e por isso um campo desconhecido é silenciosamente ignorado em vez de virar um erro de tipo. O mesmo truque move o `glide.lock` (abaixo).

## Adicionando uma dependência

`glide add` acrescenta uma linha `Dep` ao seu manifesto — três formatos de entrada, um resultado.

**Forma abreviada** — a que você mais vai usar. Passe `user/repo`, opcionalmente fixado com `@rev`:

```sh
glide add x/logger@v1.0.0
# added git dep: logger github.com/x/logger v1.0.0
```

O host assume `github.com` por padrão, e a rev assume `main` quando você omite `@rev`. Você também pode escrever o host por extenso (`gitlab.com/group/sub/repo@v2`) ou colar uma URL `https://…` completa — o Glide remove o esquema e descobre host, dono e repositório.

**Forma longa** — três argumentos explícitos, `name`, `url`, `rev`. Use esta quando quiser *escolher o alias*:

```sh
glide add logger github.com/x/logger v1.0.0
# added git dep: logger github.com/x/logger v1.0.0
```

**Local** — uma dependência de caminho para uma biblioteca que você está editando junto com este projeto:

```sh
glide add --local auth ../auth
# added path dep: auth -> ../auth
```

Depois de um add **git**, o Glide baixa a dependência imediatamente e atualiza o lockfile, para que o próximo `glide build` não te surpreenda com um download. Um add **local** apenas edita o manifesto — o código já está no disco.

> [!mistake] Repositórios com hífen e a forma abreviada
> A forma abreviada tira o alias da dep diretamente do nome do repositório, então `glide add you/discord-lib` te dá uma dep chamada `discord-lib` — com hífen. Mas você `import`a uma dep pelo alias, e caminhos de import seguem as regras de identificador (letras, dígitos, sublinhados — **sem hífens**), então `import discord-lib::*;` não vai fazer parse. Quando um repositório tem hífen no nome, use a forma longa para escolher um alias limpo: `glide add discord_lib github.com/you/discord-lib v0.1.0`.

## Onde as dependências ficam

Dois lugares, com funções diferentes:

- **`~/.glide/cache/`** — os bytes de verdade. Cada dep git é armazenada de forma **endereçada por conteúdo**: o nome do diretório é `sha256(url + "@" + rev)`, então uma dada URL em uma dada rev tem exatamente um espaço no disco. Dois projetos que dependem de `github.com/x/logger@v1.0.0` compartilham a *mesma* cópia em cache — baixe uma vez, reutilize em todo lugar.
- **`build/deps/<alias>`** — um symlink por projeto para aquele espaço do cache, nomeado pelo alias da dep. É isso que o resolvedor de imports do compilador lê, e o que você navega quando quer ler o código de uma dependência.

```text
myapp/
  glide.glide
  glide.lock
  build/
    deps/
      logger  ->  ~/.glide/cache/9f3c…   (symlink para o cache compartilhado)
      auth    ->  ../auth                 (dep de caminho — aponta direto para o fonte)
```

`build/deps/` fica dentro de `build/`, que o scaffold do `glide new` já lista no `.gitignore`. Você versiona `glide.glide` e `glide.lock`; você **não** versiona `build/`. Um clone novo roda `glide fetch` (ou apenas compila — veja abaixo) para repopulá-lo.

> [!note] Deps de caminho resolvem de outro jeito
> Uma `Dep::path` não é endereçada por conteúdo — seu link `build/deps/<alias>` aponta direto para o diretório de fonte que você nomeou, relativo à raiz do manifesto (um caminho absoluto é usado como está). Edições numa dep de caminho aparecem imediatamente, sem ciclo de fetch.

## O lockfile

`glide.lock` registra a revisão exata — e um hash de conteúdo — que o `glide fetch` resolveu para cada dep **git**. Ele é escrito no mesmo formato Glide-nativo, parseado-mas-não-compilado, do manifesto:

```glide title="glide.lock"
// glide.lock - generated by `glide fetch`. Do not edit.
let lock: Lockfile = Lockfile {
    entries: vec_of(
        LockEntry::git("logger", "github.com/x/logger", "v1.0.0", "sha256:9f3c…"),
    ),
};
```

Cada entrada é `LockEntry::git(name, url, rev, hash)`. O `hash` é um SHA-256 do tarball baixado (ou da árvore git, para fetches por clone), de modo que um fetch posterior pode provar que baixou os mesmos bytes. Deps de caminho **não** têm entrada — não têm identidade imutável para fixar.

Versione o `glide.lock` no git, exatamente como o `package-lock.json` ou o `Cargo.lock`. As entradas são escritas ordenadas por nome, então o arquivo tem diffs limpos sempre que é regenerado.

> [!note] Seleção de versão mínima
> Quando o grafo de deps menciona a *mesma* URL em *revs* diferentes — digamos que seu projeto quer `logger@v1.0.0` mas uma dependência quer `logger@v1.5.0` — o Glide resolve isso com **seleção de versão mínima** ao estilo Go: escolhe o maior mínimo que satisfaz todos (aqui, `v1.5.0`), unifica o cache nessa rev e liga toda referência ao mesmo espaço. Majors incompatíveis são um erro fatal, não um palpite silencioso.

## Baixando e atualizando

`glide fetch` baixa cada dep git declarada no manifesto (transitivamente — as deps de uma dep também são puxadas), popula o cache, liga `build/deps/`, resolve versões e escreve `glide.lock`:

```sh
glide fetch
# fetching logger (github.com/x/logger@v1.0.0)
# fetch: everything up to date        # ← quando nada precisou de download
```

Passe um caminho para rodar a partir de um subdiretório: `glide fetch caminho/do/projeto`. Você raramente precisa chamar `fetch` explicitamente, porém — `glide build`, `glide run` e `glide test` fazem **auto-fetch** de qualquer dep git faltante antes de compilar, então clonar um projeto e rodá-lo "simplesmente funciona".

`glide update` é o primo deliberado, de atualização forçada. Ele limpa o espaço de cache de cada dep git, apaga o lockfile e refaz o fetch do zero — o jeito de puxar uma tag de branch que se moveu ou um novo commit em `main`:

```sh
glide update
# update: logger - cache cleared
# fetching logger (github.com/x/logger@v1.0.0)
```

A diferença em uma linha: `fetch` respeita o lock e pega só o que falta; `update` joga o lock fora e reresolve tudo.

## Inspecionando de quem você depende

`glide tree` imprime o grafo de dependências, transitivamente, com as revs efetivas (após a seleção de versão). Deps git não baixadas são marcadas para você saber o que um `fetch` puxaria:

```sh
glide tree
# myapp v0.1.0
# ├─ logger (github.com/x/logger@v1.0.0)
# │  └─ ansi (github.com/x/ansi@v0.3.0)
# └─ auth (path: ../auth)
```

Um projeto sem deps imprime `(no deps declared)`.

`glide info <name>` foca numa única dep: onde ela resolve no disco, se já foi baixada, seu hash de conteúdo e qualquer metadado do próprio manifesto dela:

```sh
glide info logger
# name:      logger
# kind:      git
# url:       github.com/x/logger
# rev:       v1.0.0
# cache:     /home/you/.glide/cache/9f3c…
# fetched:   yes
# hash:      sha256:9f3c…
# desc:      structured logging for Glide
# license:   MIT
# transitive deps: 1
```

Se o nome não for uma dep declarada, o `info` lista as que são — um jeito rápido de se recuperar de um erro de digitação.

## Encontrando pacotes

O Glide **não tem registro central** — dependências são simplesmente URLs git (isso é proposital: sem ponto único de falha, sem disputa por nomes). Para descobrir pacotes, `glide search` consulta o GitHub por repositórios que contêm um `glide.glide` na raiz e imprime uma linha `add` pronta para copiar e colar:

```sh
glide search http router
# someone/glide-router
#   glide add someone/glide-router
# ...
```

O GitHub limita a taxa de chamadas de API não autenticadas, então se uma busca falhar, espere um minuto ou defina um `GITHUB_TOKEN` no seu ambiente.

## Removendo e limpando

`glide remove <name>` remove uma dep do manifesto e apaga o link obsoleto em `build/deps/`, para que um re-add posterior não seja ofuscado por um resíduo:

```sh
glide remove auth
# removed: auth
```

`glide clean` reinicia o estado de build por completo — apaga todo o diretório `build/` (incluindo `build/deps/`) e o lockfile:

```sh
glide clean
# clean: removed build/ and glide.lock
```

Nada se perde: o fonte que é seu permanece, o `~/.glide/cache/` compartilhado permanece (então um re-fetch é instantâneo), e o próximo build regenera `build/deps/` e um `glide.lock` novo.

## Instalando um projeto como ferramenta

`glide install` compila o `bin` de um projeto e coloca o binário resultante em `~/.glide/bin`, adicionando esse diretório ao seu `PATH` caso ainda não esteja. É como uma ferramenta CLI em Glide chega à sua máquina como um comando que você pode digitar em qualquer lugar.

Instale a partir de um checkout local:

```sh
glide install .
# installed myapp -> /home/you/.glide/bin/myapp
```

…ou direto do git, por URL e rev (ele baixa e então compila):

```sh
glide install github.com/you/mytool v1.2.0
# installed mytool -> /home/you/.glide/bin/mytool
```

O binário instalado é **autocontido** — não precisa do Glide presente para rodar. (Para o próprio compilador, `glide install .` a partir do checkout do Glide é exatamente como a toolchain faz seu bootstrap.)

## Referência de comandos

| Comando | O que faz |
| --- | --- |
| `glide add <user/repo>[@rev]` | Adiciona uma dep git (host padrão `github.com`, rev padrão `main`) e a baixa. |
| `glide add <name> <url> <rev>` | Adiciona uma dep git com um alias explícito. |
| `glide add --local <name> <path>` | Adiciona uma dep de caminho apontando para o fonte local. |
| `glide remove <name>` | Remove uma dep do manifesto e seu link em `build/deps/`. |
| `glide fetch [path]` | Baixa deps git faltantes, liga-as, escreve o `glide.lock`. |
| `glide update` | Atualiza à força cada dep git e reescreve o lock. |
| `glide tree` | Imprime o grafo transitivo de dependências. |
| `glide info <name>` | Mostra metadados de manifesto + cache de uma dep. |
| `glide search <query>` | Busca no GitHub por pacotes Glide. |
| `glide clean` | Apaga `build/` (incl. `build/deps/`) e `glide.lock`. |
| `glide install <path> \| <url> <rev>` | Compila o binário de um projeto e o instala em `~/.glide/bin`. |

## Recap

> [!recap]
> `glide add` edita o manifesto (forma abreviada `user/repo@rev`, forma longa ou `--local`) e — para deps git — baixa imediatamente. Deps git ficam endereçadas por conteúdo em `~/.glide/cache/` e são ligadas por projeto em `build/deps/` (no gitignore); deps de caminho apontam direto para o fonte. `glide.lock` fixa a rev + o hash de conteúdo de cada dep git e é versionado no git; `glide fetch` respeita o lock enquanto `glide update` o descarta e reresolve. `build`/`run`/`test` fazem auto-fetch, então clonar e compilar simplesmente funciona. Inspecione com `glide tree` / `glide info`, descubra com `glide search` (sem registro central — deps são URLs git), reinicie com `glide remove` / `glide clean` e distribua uma ferramenta com `glide install`.

## O que vem a seguir

Dependências resolvidas, o resto do livro é o código que você vai escrever com elas. A seguir: [Um passeio pela biblioteca padrão](/book/11-standard-library) — as baterias que o Glide já traz, de strings e coleções a criptografia e HTTP. Se você pulou para cá, [Primeiros passos](/book/01-getting-started) cobre a instalação do Glide e o scaffold do seu primeiro projeto.
