<!-- desc: Divida seu código em arquivos e pastas com módulos e pacotes, domine os imports qualificados-apenas do Glide e a visibilidade `pub`, e gere um binário de release autossuficiente. -->
# Módulos e pacotes

> [!learn]
> Como dividir um projeto em arquivos (**módulos**) e como o `import` os localiza. As regras de import qualificado-apenas do Glide e a visibilidade `pub`. Como pastas formam **pacotes**. Como o manifesto `glide.glide` declara seu pacote. E como gerar um binário de release autossuficiente. Instalar dependências do GitHub — `glide add`, `glide fetch`, o lockfile — é o próximo capítulo, [Gerenciamento de pacotes](/book/10-package-management).

Até agora, todos os exemplos cabiam em um único arquivo. Bases de código reais crescem rapidamente além disso. Este capítulo é como você organiza código Glide em qualquer escala — de um "CLI pequeno" a um "serviço com cinco bibliotecas".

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

## Um nome por módulo

Dentro de um arquivo, `fn`, `struct`, `enum` e `trait` compartilham **um único** namespace. Você não pode ter uma struct e uma função ambas chamadas `Config` no mesmo módulo — a segunda é um erro `duplicate-definition`:

```glide
struct Config {
    port: i32,
}

fn Config() -> i32 {     // erro: `Config` já está definido neste arquivo como uma struct
    return 0;
}
```

É por isso que você constrói um valor com um literal de struct (`Config { port: 8080 }`) ou uma função associada (`Config::new()`), em vez de uma chamada `Config(...)` — o tipo já é dono do nome.

## Imports qualificados-apenas

Os imports do Glide são **qualificados-apenas**, no estilo Rust. `import a::b::c;` traz o módulo `c` para o escopo, mas concede apenas a forma *qualificada* — você acessa seus itens públicos como `c::Coisa`. Para usar um nome **puro** (sem qualificação), importe-o pelo nome ou com um curinga:

```glide
// Qualificado: importe o módulo, acesse itens como `module::Item`
import storage::sqlite;                 // depois: sqlite::open("data.db"), sqlite::Db

// Curinga: traz todos os itens pub para o escopo puro
import storage::sqlite::*;              // depois: open("data.db"), Db

// Seletivo: traz apenas estes nomes de forma pura
import storage::sqlite::{open, Db};     // depois: open(...), Db

// Grupo aninhado: vários módulos de uma vez
import storage::{sqlite, memory};       // depois: sqlite::open(...), memory::Cache
```

A forma curinga `::*` é a mais comum em código de aplicação. A forma qualificada brilha quando dois módulos definem o mesmo nome — `sqlite::Db` e `memory::Db` permanecem distintos.

> [!mistake] Você precisa importar um tipo antes de usá-lo
> Não existe um escopo global ambiente para os tipos da stdlib. Escrever `let m: *HashMap<i32> = HashMap::new();` sem import falha: **`module `HashMap` not in scope; add `import HashMap;` or use the full path`**. Traga-o primeiro — `import stdlib::hashmap::*;` (para `HashMap` puro) ou `import stdlib::hashmap;` (depois `hashmap::HashMap`).

## Pacotes: arquivos e pastas

Um **pacote** é uma pasta de módulos relacionados. Um subdiretório dentro de `src/` agrupa arquivos, e cada arquivo continua sendo seu próprio módulo endereçado pelo caminho (`http/client.glide` → `http::client`). Um pacote normalmente tem um *arquivo de topo* — um `.glide` ao lado da pasta e com o mesmo nome — que define os itens principais do pacote.

Importar o nome do pacote concede acesso qualificado aos itens desse **arquivo de topo**. Para alcançar os itens de um *submódulo*, importe esse submódulo diretamente:

```glide
import stdlib::http;               // → http::HttpRequest, http::HttpResponse  (de http.glide)
import stdlib::http::client;       // → client::HttpClient                     (de http/client.glide)
import stdlib::http::client::*;    // → HttpClient, puro
```

Um grupo aninhado pode puxar de vários submódulos de uma vez — os módulos antes de um `::{…}` ficam qualificados, os nomes dentro são trazidos de forma pura:

```glide
import stdlib::http::{client, cookies::{CookieJar}};
// → client::HttpClient (qualificado) e CookieJar (puro)
```

> [!note] Nomes de tipo qualificados
> Um nome qualificado por módulo como `http::HttpResponse`, `time::Weekday` ou `storage::sqlite::Db` funciona em *todas* as posições de tipo, não apenas para valores e chamadas de função: tipos de retorno, parâmetros por valor/ponteiro/empréstimo, campos de struct, tipos de elemento em `Vector<...>`, wrappers `?T`/`!T`, casts e braços de `match`. Ele resolve para o mesmo tipo global puro que o nome sem qualificação — `http::HttpResponse` é apenas o tipo global `HttpResponse` alcançado através de um caminho de módulo.
>
> ```glide
> import stdlib::time;
>
> struct Plan {
>     day: time::Weekday,                     // tipo qualificado como campo
> }
>
> fn is_weekend(d: time::Weekday) -> bool {   // tipo qualificado como parâmetro
>     return match d {
>         time::Weekday::Saturday => true,    // tipo qualificado em um braço de match
>         time::Weekday::Sunday => true,
>         _ => false,
>     };
> }
> // result: compila — time::Weekday é o mesmo tipo que Weekday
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

> [!note] Instalando e gerenciando as `deps`
> O campo `deps` é onde as bibliotecas são *declaradas*, mas você raramente o edita à mão. O próximo capítulo — [Gerenciamento de pacotes](/book/10-package-management) — é o CLI que o dirige: `glide add` / `glide fetch` para instalar, onde as dependências vivem no disco (`build/deps/` mais um cache endereçado por conteúdo em `~/.glide/`), o lockfile `glide.lock`, e `glide tree` / `glide info` para inspecionar.

## Estruturando uma biblioteca

Um pacote de biblioteca é igual a qualquer projeto, menos um `main`. Crie o esqueleto com `glide new mylib --lib`:

```text
mylib/
  glide.glide        # name: "mylib", bin: ""
  src/
    mylib.glide      # ponto de entrada — mesmo nome do pacote
    # ... mais arquivos aqui, importáveis como mylib::other_file
```

O nome do arquivo de entrada **deve coincidir com o nome do pacote** — é o módulo de topo que um consumidor alcança com `import mylib;`. Arquivos ao lado dele são submódulos (`import mylib::other_file;`).

Publicar é apenas enviar para o GitHub e criar uma tag de versão; consumir é `glide add` + `glide fetch`. Ambos estão em [Gerenciamento de pacotes](/book/10-package-management).

## Compilando para produção

Quando estiver pronto para distribuir, `glide build --release` gera o binário otimizado:

```sh
glide build --release
# → ./build/myapp (ou myapp.exe no Windows)
```

`--release` remove os símbolos e executa o **dead-code GC do linker** — o compilador emite cada função e item de dados em sua própria seção (`-ffunction-sections -fdata-sections`) e o linker descarta tudo que é inalcançável (`--gc-sections`, ou `-dead_strip` no macOS). Os frame pointers são mantidos para que profilers e backtraces continuem funcionando. O efeito é grande: um hello-world cai de ~515&nbsp;KB para ~87&nbsp;KB.

> [!note] No Windows é apenas remoção de símbolos
> O dead-code GC completo funciona no Linux e no macOS. No Windows (PE/COFF) o toolchain faz apenas a metade de remoção de símbolos, então o ganho de tamanho ali é menor.

Esse binário é **autossuficiente**: não precisa do Glide instalado na máquina de destino. Copie-o para o seu servidor, execute-o, pronto. (No Linux a compilação padrão é um binário musl estático, então ele roda em qualquer distribuição sem dependências de bibliotecas compartilhadas.)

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

Glide transpila para C e linka através de um compilador C — o `gcc`/`clang` do seu sistema por padrão, ou o `zig cc` embutido se você instalou a build autossuficiente `--bundle` (`GLIDE_DEBUG_CC=1` mostra qual backend rodou). Você pode repassar flags arbitrárias para essa etapa por três canais — **manifesto < env < CLI**, onde o CLI vence porque entra por último e o `cc` usa a regra "última flag vence":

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

Glide cuida da compilação cruzada — ele baixa apenas o sysroot da libc do alvo no primeiro uso, sem nenhum toolchain adicional para instalar. Você também pode definir um `target` padrão no manifesto (usado por `glide build`; `glide run` sempre tem como alvo o host, já que precisa executar o resultado localmente). Compilação cruzada *para* macOS não é suportada — compile essas nativamente em um Mac.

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
  build/                             # não commitado; saída de glide build + deps/
    deps/                            # populado por glide fetch
      sqlite/
      redis/
      auth_jwt/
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
> Um arquivo = um módulo, e `fn`/`struct`/`enum`/`trait` compartilham um único namespace por arquivo. Os imports são qualificados-apenas: `import a::b::c;` concede `c::X`, e um nome puro precisa de `::{X}` (seletivo) ou `::*` (curinga) — você precisa importar um tipo antes de usá-lo. Pastas formam pacotes; importe um submódulo diretamente para alcançar seus itens. O manifesto `glide.glide` declara o pacote (`name`, `version`, `bin`, `deps`). `glide build --release` produz um binário autossuficiente (remoção de símbolos + dead-code GC); `--tiny` descarta o runtime de corrotinas quando não usado, `--no-std` compila bare-metal; repasse flags de C com `--cflag=`/`--ldflag=` (ou os campos `cflags`/`ldflags` do manifesto) e faça compilação cruzada com `--target=`.

## O que vem a seguir

As `deps` do manifesto estão declaradas mas ainda não instaladas — o próximo capítulo, [Gerenciamento de pacotes](/book/10-package-management), é o CLI que as puxa do GitHub e as fixa para builds reproduzíveis. Depois disso, [Um tour pela biblioteca padrão](/book/11-standard-library) percorre as baterias que o Glide oferece, as APIs que você vai usar no dia a dia.

Mais adiante: [construindo um servidor HTTP](/book/36-http-server), [testes e benchmarks](/book/37-testing-and-benchmarks), e [FFI e escotilhas de escape](/book/38-ffi-and-escape-hatches).
