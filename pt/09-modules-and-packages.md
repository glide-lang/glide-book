<!-- desc: Divida seu código em arquivos, organize tudo em um projeto, importe bibliotecas do GitHub e gere um binário real. A história completa de como uma base de código Glide cresce. -->
# Módulos e pacotes

> [!learn]
> Como dividir um projeto em arquivos (módulos). Como o `import` os localiza. Como o manifesto `glide.glide` declara seu pacote. Como depender de uma biblioteca do GitHub. Como `glide_modules/` funciona. E, por fim — como gerar um binário de release e distribuí-lo.

Até agora, todos os exemplos cabiam em um único arquivo. Bases de código reais crescem rapidamente além disso. Este capítulo contém tudo o que você precisa para organizar código Glide em qualquer escala — de um "CLI pequeno" a um "serviço com cinco bibliotecas".

## Módulos: um arquivo, um namespace

Em Glide, **um arquivo é um módulo**. O nome do módulo vem do caminho dentro de `src/` com o `.glide` removido:

```text
hello/
  glide.glide
  src/
    main.glide          ← módulo: main
    storage/
      sqlite.glide      ← módulo: storage::sqlite
      memory.glide      ← módulo: storage::memory
```

Para usar algo definido em outro módulo, **importe-o**:

```glide
import storage::sqlite::*;     // traz tudo que é pub desse arquivo
import storage::memory::*;
```

Leia o caminho usando `::` como separador. O `::*` no final significa "traga todos os itens públicos para o escopo, para que eu possa usá-los pelo nome curto".

## Público vs privado

Por padrão, tudo que é definido em um módulo é **privado** — visível apenas dentro daquele arquivo. Para exportar, use o prefixo `pub`:

```glide title="storage/sqlite.glide"
pub struct Db {
    handle: *void,
}

pub fn open(path: string) -> !Db {
    // ...
}

fn _internal_helper() -> i32 {
    // sem pub: permanece privado a este arquivo
    return 0;
}
```

A partir de `main.glide`:

```glide
import storage::sqlite::*;

fn main() -> i32 {
    let r: !Db = open("data.db");      // funciona — open é pub
    return 0;
}
```

> [!mistake] Esqueceu o `pub`?
> Se você chamar uma função de outro módulo e o compilador disser `unknown function`, provavelmente a função está definida mas não exportada. Adicione `pub` à sua definição.

## Formas diferentes de importar

```glide
// Importa tudo que é pub de um módulo:
import storage::sqlite::*;

// Importa o módulo pelo nome curto, acessa as coisas de forma qualificada:
import storage::sqlite;        // depois: sqlite::open("data.db")

// Importa apenas um item pelo nome:
import storage::sqlite::{open};
```

A forma com `*` é a mais comum. A forma com nome qualificado é útil para resolver colisões quando dois módulos definem o mesmo nome.

> [!note] Nomes de tipo qualificados
> Um nome qualificado por módulo como `http::HttpResponse`, `foo::Bar` ou `storage::sqlite::Db` funciona em *todas* as posições de tipo, não apenas para valores e chamadas de função: tipos de retorno, parâmetros por valor/ponteiro/empréstimo, campos de struct, tipos de elemento em `Vector<...>`, wrappers `?T`/`!T`, casts e braços de `match`. Ele resolve para o mesmo tipo global puro que o nome sem qualificação — `http::HttpResponse` é apenas o tipo global `HttpResponse` alcançado através de um caminho de módulo.
>
> ```glide
> struct Page {
>     resp: http::HttpResponse,            // tipo qualificado como campo
> }
>
> fn paint(c: foo::Color) -> i32 {         // tipo qualificado como parâmetro
>     match c {
>         foo::Color::Red => return 1,     // tipo qualificado em um braço de match
>         _ => return 0,
>     }
> }
> // result: compila — foo::Color é o mesmo tipo que Color
> ```
>
> Um nome qualificado que não resolve para um tipo real (por exemplo, `mod::Nope`) é corretamente rejeitado.

## O manifesto `glide.glide`

Todo projeto tem um manifesto na raiz. Não é um arquivo de configuração — é um valor Glide:

```glide title="glide.glide"
let manifest: Package = Package {
    name:        "myapp",
    version:     "0.1.0",
    description: "Example application",
    author:      "Your Name",
    license:     "MIT",
    repository:  "https://github.com/you/myapp",
    bin:         "src/main.glide",   // ponto de entrada
    deps: vec_of(
        Dep::git("discord_lib", "https://github.com/you/discord-lib", "v0.1.0"),
        Dep::path("local_lib", "../local-lib"),
    ),
};
```

O CLI lê os campos literalmente. Os mais importantes:

- **`name`** — o nome do pacote. Deve coincidir com o nome do diretório e com o nome do arquivo de entrada da biblioteca (mais sobre isso abaixo).
- **`version`** — incrementado manualmente a cada release; consumidores fixam uma revisão específica em vez dessa versão.
- **`bin`** — o arquivo-fonte que contém `fn main()`. Para um pacote de biblioteca, defina como `""`.
- **`deps`** — uma lista `vec_of(...)` de valores `Dep`. Dois tipos: `Dep::git(name, url, rev)` e `Dep::path(name, local_path)`.

Alguns campos opcionais controlam a compilação (detalhados em [Compilando para produção](#building-for-production)):

- **`target`** — um triple de compilação cruzada padrão para `glide build`, por exemplo `"x86_64-linux-gnu"`.
- **`cflags`** / **`ldflags`** — listas `vec_of(...)` de flags repassadas ao compilador C / ao linker.
- **`freestanding`** (ou `kind: "kernel"`) — compila em modo bare-metal / kernel (sem libc, sem runtime).
- **`linker`** — um script de linker (por exemplo, `"linker.ld"`), obrigatório para uma compilação freestanding.

> [!mistake] Nomes de dependência devem ser identificadores válidos
> Você importa uma dependência *pelo nome* (`import discord_lib::*;`), e os caminhos de `import` seguem as regras de identificadores — letras, dígitos e underscores, **sem hifens**. Por isso, nomeie a dependência como `discord_lib`, não `discord-lib`, mesmo que a URL do repositório no GitHub use hífen. `import discord-lib::*;` é um erro de sintaxe.

## Adicionando uma dependência

Você pode editar `glide.glide` manualmente ou usar o CLI:

```sh
glide add discord_lib github.com/you/discord-lib v0.1.0
```

Isso acrescenta a dependência ao seu manifesto. Em seguida, baixe-a:

```sh
glide fetch
```

`glide fetch` puxa cada dependência para um cache endereçado por conteúdo (`~/.glide/cache/<sha256>`) e cria um link simbólico em `glide_modules/<dep-name>` apontando para ela. Você commita seu `glide.glide` e `glide.lock` no git; você **não** commita `glide_modules/` (o script de instalação o regenera).

Use a dependência importando o nome do pacote:

```glide
import discord_lib::*;
// ou, se os símbolos estão em submódulos:
import discord_lib::gateway::*;
import discord_lib::rest::*;
```

> [!tip] Use uma dependência de caminho enquanto desenvolve sua própria biblioteca
> Se você está escrevendo uma biblioteca usada por outro projeto local, substitua `Dep::git(...)` por `Dep::path("my_lib", "../my-lib")` durante o desenvolvimento. Você pula o ciclo de commit-tag-fetch e as alterações na biblioteca aparecem imediatamente.

## Publicando uma biblioteca

Quer que outros dependam do seu código? Três passos:

1. **Estrutura**: crie o diretório com este layout (use `glide new mylib --lib`):

```text
mylib/
  glide.glide        # name: "mylib", bin: ""
  src/
    mylib.glide      # ponto de entrada — mesmo nome do pacote
    # ... mais arquivos aqui, importáveis como mylib::other_file
```

O nome do arquivo de entrada **deve coincidir com o nome do pacote**. É assim que `import mylib;` encontra o arquivo correto.

2. **Publicar**: envie para o GitHub e **crie uma tag** de versão:

```sh
git tag v0.1.0
git push origin v0.1.0
```

3. **Consumir**: qualquer pessoa pode agora adicionar sua biblioteca:

```sh
glide add mylib github.com/you/mylib v0.1.0
glide fetch
```

> [!note] Sem registro central (por enquanto)
> Ao contrário de `npm`, `pip` ou `crates.io`, Glide não tem um registro de pacotes. As dependências são baixadas diretamente de URLs git. Isso é intencional por ora (sem ponto central de falha, sem disputa por nomes) — um registro pode surgir mais tarde, conforme o ecossistema cresça.

## Compilando para produção

Quando estiver pronto para distribuir, `glide build --release` gera o binário otimizado:

```sh
glide build --release
# → ./build/myapp (ou myapp.exe no Windows)
```

`--release` remove os símbolos e executa o **dead-code GC do linker** — o compilador emite cada função e item de dados em sua própria seção (`-ffunction-sections -fdata-sections`) e o linker descarta tudo que é inalcançável (`--gc-sections`, ou `-dead_strip` no macOS). Os frame pointers são mantidos para que profilers e backtraces continuem funcionando. O efeito é grande: um hello-world cai de ~515&nbsp;KB para ~87&nbsp;KB.

> [!note] No Windows é apenas remoção de símbolos
> O dead-code GC completo funciona no Linux e no macOS. No Windows (PE/COFF) o toolchain faz apenas a metade de remoção de símbolos, então o ganho de tamanho ali é menor.

Esse binário é **autossuficiente**: não precisa do Glide instalado na máquina de destino. Copie-o para o seu servidor, execute-o, pronto.

### Modos de compilação

| Flag | O que faz |
| --- | --- |
| `--release` | Remove símbolos + dead-code GC do linker. O modo normal de "distribuir". |
| `--tiny` | Compilação hospedada mínima (implica `--release`). Quando o programa nunca usa `spawn`/`chan`, o wrapper de `main` pula a inicialização do scheduler, então todo o runtime de corrotinas M:N + o reactor são removidos pelo dead-strip. Um hello-world no Linux cai de 42&nbsp;KB para 21&nbsp;KB. Se o programa *de fato* usa concorrência, o scheduler permanece automaticamente — `--tiny` nunca quebra um programa que funciona. |
| `--no-std` (alias `--freestanding`) | Compilação freestanding / bare-metal: sem libc, sem runtime, sem wrapper de `main`, builtins hospedados pulados. Produz um ELF x86_64 minúsculo (~6&nbsp;KB) para kernels e alvos embarcados. |

```sh
glide build --tiny           # menor binário hospedado
glide build --no-std         # objeto freestanding para kernel/embarcado
```

> [!note] `--no-std` precisa de um script de linker e de um `kmain`
> Uma compilação freestanding não tem wrapper de `main`, então o ponto de entrada é uma função chamada `kmain`, e você precisa fornecer um script de linker — defina `linker: "linker.ld"` em `glide.glide` (caminho relativo à raiz do manifesto). Você também pode declarar o modo freestanding no manifesto em vez de na linha de comando, com `kind: "kernel"` ou `freestanding: true`.

### Repassando flags ao compilador C e ao linker

Glide transpila para C e linka através do `zig cc` embutido (clang por baixo), recorrendo a um `gcc`/`clang` do sistema. Você pode repassar flags arbitrárias para essa etapa por três canais — **manifesto < env < CLI**, onde o CLI vence porque entra por último e o `cc` usa a regra "última flag vence":

```sh
# CLI, repetível:
glide build --release --cflag=-O3 --cflag=-march=native --ldflag=-lfoo
```

```sh
# ambiente:
GLIDE_CFLAGS="-O3 -march=native" GLIDE_LDFLAGS="-lfoo" glide build --release
```

```glide title="glide.glide"
let manifest: Package = Package {
    name:    "myapp",
    bin:     "src/main.glide",
    cflags:  vec_of("-O3", "-march=native"),
    ldflags: vec_of("-lfoo"),
};
```

`cflags` entram **depois** das flags de compilação padrão, então `-O3` sobrescreve o `-O2` embutido; `ldflags` entram bem no final, depois das bibliotecas detectadas automaticamente. Isso funciona tanto para compilações hospedadas quanto freestanding.

Alguns atalhos se expandem em `cflags` para você:

| Atalho | Expande para |
| --- | --- |
| `--opt=N` | `-O<N>` |
| `--lto` | `-flto` |
| `--static` | `-static` |
| `--march=X` | `-march=X` |

> [!mistake] Não escolha um nome genérico de `-D`
> Um define genérico demais como `--cflag=-DX=1` pode colidir com um identificador no C gerado e quebrar a compilação. Use um nome único e prefixado — por exemplo, `--cflag=-DGLIDE_X=1`.

### Compilação cruzada

Para compilar para outro sistema operacional sem sair da sua máquina:

```sh
glide build --release --target=x86_64-linux-gnu       # Linux
glide build --release --target=aarch64-apple-darwin   # macOS ARM
glide build --release --target=x86_64-windows-gnu     # Windows
```

O `zig cc` embutido cuida da compilação cruzada — nenhum toolchain adicional precisa ser instalado. Você também pode definir um `target` padrão no manifesto (usado por `glide build`; `glide run` sempre tem como alvo o host, já que precisa executar o resultado localmente).

## Lendo a árvore de dependências

`glide.lock` registra a revisão exata (SHA do commit + hash do conteúdo) de cada dependência que você baixou, de modo que um clone novo resolva para o mesmo código. Commite-o no git assim como `package-lock.json` ou `Cargo.lock`.

Inspecione o que realmente foi baixado:

```sh
ls glide_modules/         # dependências de nível superior
ls glide_modules/<dep>    # código-fonte de uma dependência
```

`glide_modules/` é uma lista plana de links simbólicos para o cache endereçado por conteúdo. Dois projetos que dependem da mesma revisão da mesma biblioteca compartilham uma única cópia no disco.

## Um layout realista de projeto

Como um serviço HTTP fica depois de alguns milhares de linhas:

```text
myservice/
  glide.glide                        # name, version, deps
  glide.lock
  src/
    main.glide                       # fn main() — conecta tudo
    config.glide                     # parsing de env, validação
    handlers/
      health.glide
      users.glide
      posts.glide
    storage/
      pool.glide                     # pool de conexões
      queries.glide                  # SQL
    middleware/
      auth.glide
      logging.glide
  book/                              # este site, talvez
  static/
  tests/
  glide_modules/                     # não commitado; populado por glide fetch
    sqlite/
    redis/
    auth_jwt/
  build/                             # não commitado; saída de glide build
```

Dentro de `main.glide` você veria:

```glide
import handlers::health::*;
import handlers::users::*;
import handlers::posts::*;
import middleware::auth::*;
import middleware::logging::*;
import sqlite::*;

fn main() -> i32 {
    // ... configura rotas, inicia servidor
    return 0;
}
```

## Recap

> [!recap]
> Um arquivo = um módulo. `import path::to::module::*` traz seus itens `pub` para o escopo. O manifesto `glide.glide` declara o pacote e suas dependências. `glide add` + `glide fetch` instalam as dependências em `glide_modules/`. Publique uma biblioteca enviando para o GitHub e criando uma tag de versão — sem registro. `glide build --release` produz um binário autossuficiente (remoção de símbolos + dead-code GC); `--tiny` descarta o runtime de corrotinas quando não usado, `--no-std` compila bare-metal. Repasse flags de C com `--cflag=`/`--ldflag=` (ou os campos `cflags`/`ldflags` do manifesto), e passe `--target=...` para compilação cruzada.

## O que vem a seguir

Esse é o núcleo da linguagem e suas ferramentas. Os capítulos seguintes colocam tudo em prática: o próximo — [Um tour pela biblioteca padrão](/book/09-standard-library) — percorre as baterias que o Glide oferece, as APIs que você vai usar no dia a dia.

Depois disso: [construindo um servidor HTTP](/book/31-http-server), [testes e benchmarks](/book/32-testing-and-benchmarks), e [FFI e escotilhas de escape](/book/33-ffi-and-escape-hatches).
