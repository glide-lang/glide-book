<!-- desc: Ambiente por processo em programas Glide: acesso a argumentos de linha de comando, consulta/mutação/enumeração de variáveis de ambiente, expansão de variáveis e encerramento do processo. -->

# Ambiente & argumentos de linha de comando

O módulo `stdlib::env` é a janela do Glide para o ambiente por processo: os
argumentos de linha de comando com que o programa foi iniciado, as variáveis de
ambiente que ele herdou, e a capacidade de lê-las, mutá-las, enumerá-las e
expandi-las — além de um `exit` imediato do processo. Informações estáticas do
host (nome do SO, arquitetura, caminho do executável, separadores de caminho)
residem em `stdlib::os`.

## Importação

```glide
import stdlib::env::*;
```

## Superfície pública resumida

| Item | Tipo | Assinatura |
| --- | --- | --- |
| `env_args_count` | fn | `fn env_args_count() -> i32` |
| `env_args_at` | fn | `fn env_args_at(i: i32) -> string` |
| `env_args` | fn | `fn env_args() -> *Vector<string>` |
| `env_get` | fn | `fn env_get(name: string) -> string` |
| `env_has` | fn | `fn env_has(name: string) -> bool` |
| `env_set` | fn | `fn env_set(name: string, value: string) -> !` |
| `env_unset` | fn | `fn env_unset(name: string) -> !` |
| `env_all` | fn | `fn env_all() -> *Vector<EnvKV>` |
| `env_expand` | fn | `fn env_expand(s: string) -> string` |
| `env_exit` | fn | `fn env_exit(code: i32)` |
| `EnvKV` | struct | `pub struct EnvKV { pub key: string, pub value: string }` |

Toda função pública e o único tipo público estão documentados a seguir.

## Argumentos de linha de comando

A indexação de argumentos espelha a convenção de `argc`/`argv` do C: o índice
`0` é o caminho do programa e os argumentos fornecidos pelo usuário começam em
`1`.

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `env_args_count` | `fn env_args_count() -> i32` | Número total de argumentos de linha de comando, incluindo o caminho do programa no índice `0`. |
| `env_args_at` | `fn env_args_at(i: i32) -> string` | Argumento no índice `i`. Retorna `""` para índices fora do intervalo. |
| `env_args` | `fn env_args() -> *Vector<string>` | Todos os argumentos do *usuário* como um vector, pulando o caminho do programa no índice `0`. |

### env_args_count / env_args_at

`env_args_at` é totalmente segura: qualquer índice fora do intervalo (negativo,
ou `>=` `env_args_count()`) produz `""` em vez de causar uma falha.

```glide
import stdlib::env::*;

fn main() -> i32 {
    let n: i32 = env_args_count();
    println!("argc =", n);

    let prog: string = env_args_at(0);   // caminho do programa
    let first: string = env_args_at(1);  // primeiro argumento do usuário, "" se ausente
    println!("prog =", prog);
    println!("first =", first);
    return 0;
}
```

Invocado como `./app build --release`:

```text
argc = 3
prog = ./app
first = build
```

### env_args

`env_args` retorna um `*Vector<string>` recém-alocado contendo apenas os
argumentos do usuário (a partir do índice `1`), que é geralmente o que um
parser de argumentos precisa.

```glide
import stdlib::env::*;

fn main() -> i32 {
    let args: *Vector<string> = env_args();
    for let i: i32 = 0; i < args.len(); i++ {
        println!("arg", i, args.get(i));
    }
    return 0;
}
```

> [!note]
> `env_args()` pula o índice `0`, portanto `env_args().len()` é um a menos do
> que `env_args_count()`.

### Fundamentos de parsing de argumentos

`env` deliberadamente não inclui um parser de flags — ele entrega o vector de
argumentos bruto e você decide a convenção. O padrão abaixo lida com flags
simples (`-v` / `--verbose`) e pares `--chave=valor` dividindo em `=`:

```glide
import stdlib::env::*;

fn main() -> i32 {
    let args: *Vector<string> = env_args();
    let mut verbose: bool = false;
    let mut out: string = "a.out";

    for let i: i32 = 0; i < args.len(); i++ {
        let a: string = args.get(i);
        if a.eq("-v") || a.eq("--verbose") {
            verbose = true;
        } else if a.contains("=") {
            let parts: *Vector<string> = a.split("=");
            if parts.len() == 2 && parts.get(0).eq("--out") {
                out = parts.get(1);
            }
        }
    }

    println!("verbose =", verbose);
    println!("out =", out);
    return 0;
}
```

> [!tip]
> Para um tratamento mais completo de despacho de subcomandos, argumentos
> `--flag valor` (separados por espaço) e terminadores `--`, consulte a página
> de referência CLI (`cli`), que é construída sobre essas mesmas primitivas
> `env_args*`.

## Lendo variáveis de ambiente

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `env_get` | `fn env_get(name: string) -> string` | Valor de `name`, ou `""` quando não definida. |
| `env_has` | `fn env_has(name: string) -> bool` | `true` somente se `name` está definida com um valor não vazio. |

### env_get

Retorna `""` para uma variável não definida. Como um valor vazio e uma variável
não definida são ambos lidos como `""`, use `env_has` quando precisar
distingui-los.

```glide
import stdlib::env::*;

fn main() -> i32 {
    let path: string = env_get("PATH");
    println!("PATH len =", path.len());
    return 0;
}
```

### env_has

```glide
import stdlib::env::*;

fn main() -> i32 {
    if env_has("DEBUG") {
        println!("debug on");
    } else {
        println!("debug off");
    }
    return 0;
}
```

> [!mistake]
> `env_has` trata uma variável definida como string vazia como **não** presente
> (`env_has` equivale a `!env_get(name).eq("")`). Se você precisar distinguir
> `FOO=` de um `FOO` completamente não definido, percorra `env_all()` em busca
> da chave (veja [Enumerando o ambiente](#enumerating-the-environment)).

### Lendo configurações com valores padrão

Um idioma comum é "ler uma variável, analisá-la e recorrer a um padrão." Como
`string.try_parse_int()` retorna `!i32`, é possível definir um padrão para
toda a expressão com `??`. Encapsule a consulta de modo que *não definida* e
*não analisável* ambas se apresentem como um `err`, então reduza-as ao valor
padrão em um único lugar:

```glide
import stdlib::env::*;

fn port_from_env() -> !i32 {
    let raw: string = env_get("PORT");
    if raw.eq("") { return err("PORT unset"); }
    return raw.try_parse_int();   // err em texto não numérico
}

fn main() -> i32 {
    // Padrão quando não definida OU não analisável, em uma única expressão.
    let port: i32 = port_from_env() ?? 8080;

    let mut host: string = env_get("HOST");
    if host.eq("") { host = "127.0.0.1"; }   // padrão para string

    println!("listening on", host, port);
    return 0;
}
```

> [!note]
> `??` só funciona em valores `!T` / `?T`. `env_get` retorna uma `string`
> simples, portanto não há nada sobre o que definir um padrão — use a
> verificação `.eq("")` mostrada acima para fallbacks de string, e reserve `??`
> para valores analisados/`Result`.

## Mutando variáveis de ambiente

Ambos os mutadores retornam o tipo resultado sem payload `!`. Erros são raros e
têm origem no SO — tipicamente um nome inválido (p. ex., um que contenha `=`)
ou um limite do sistema. Propague com `?` em uma função `!T`, ou inspecione
com `.is_ok()` / `.is_err()` e leia a mensagem via `.unwrap_err()`.

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `env_set` | `fn env_set(name: string, value: string) -> !` | Define `name` como `value`, sobrescrevendo qualquer valor existente. `Err` se o SO rejeitar a chamada. |
| `env_unset` | `fn env_unset(name: string) -> !` | Remove `name`. Idempotente — remover uma variável inexistente não é um erro. |

`env_set` é multiplataforma: no Windows usa `_putenv_s`, que atualiza tanto o
bloco de ambiente Win32 *quanto* a tabela CRT, para que um `env_get` posterior
enxergue o novo valor; no POSIX usa `setenv(name, value, 1)`. `env_unset` remove
a variável de ambos os repositórios.

### env_set / env_unset

```glide
import stdlib::env::*;

fn main() -> !i32 {
    env_set("LANG", "en_US.UTF-8")?;
    let v: string = env_get("LANG");
    println!("LANG =", v);

    env_unset("LANG")?;
    if env_has("LANG") {
        println!("still set");
    } else {
        println!("unset ok");
    }
    return ok(0);
}
```

Para tratar o erro sem propagá-lo, vincule o resultado e leia seus campos.
`eprintln` (de `stdlib::io`) escreve na stderr:

```glide
import stdlib::env::*;
import stdlib::io::*;   // eprintln

fn main() -> i32 {
    let r: ! = env_set("GLIDE_DOC_DEMO", "1");
    if r.is_err() {
        eprintln(r.unwrap_err());
        return 1;
    }
    println!("set:", env_get("GLIDE_DOC_DEMO"));   // "1"
    println!("has:", env_has("GLIDE_DOC_DEMO"));   // true

    let u: ! = env_unset("GLIDE_DOC_DEMO");
    if u.is_err() { eprintln(u.unwrap_err()); return 1; }
    println!("has after unset:", env_has("GLIDE_DOC_DEMO"));  // false
    return 0;
}
```

> [!note]
> As mutações afetam apenas *este* processo e quaisquer filhos iniciados depois.
> Elas nunca se propagam de volta ao shell pai — exportar uma variável para o
> terminal que invocou o programa não é algo que um processo pode fazer.

## Enumerando o ambiente

### struct EnvKV

Uma entrada de ambiente decomposta, conforme retornada por `env_all()`.

```glide
pub struct EnvKV {
    pub key: string,
    pub value: string,
}
```

| Campo | Tipo | Descrição |
| --- | --- | --- |
| `key` | `string` | Nome da variável (texto à esquerda do primeiro `=`). |
| `value` | `string` | Valor da variável (texto à direita do primeiro `=`). |

### env_all

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `env_all` | `fn env_all() -> *Vector<EnvKV>` | Instantâneo de todo o ambiente do processo, dividido em pares `EnvKV`. |

O vector retornado é uma **cópia** tirada no momento da chamada. Entradas brutas
malformadas (aquelas sem `=`, ou com chave vazia) são ignoradas. Chamar
`env_set` / `env_unset` depois não atualiza um vector já retornado — chame
`env_all()` novamente para um instantâneo atualizado.

```glide
import stdlib::env::*;

fn main() -> i32 {
    let all: *Vector<EnvKV> = env_all();
    println!("env count =", all.len());
    for let i: i32 = 0; i < all.len(); i++ {
        let kv: EnvKV = all.get(i);
        println!(kv.key, "=", kv.value);
    }
    return 0;
}
```

Como `env_has`/`env_get` não conseguem distinguir `FOO=` (vazio) de um `FOO`
não definido, `env_all` é a ferramenta para uma verificação exata de presença.
Retornar `?string` permite ao chamador ramificar em `some`/`none`:

```glide
import stdlib::env::*;

fn lookup(key: string) -> ?string {
    let all: *Vector<EnvKV> = env_all();
    for let i: i32 = 0; i < all.len(); i++ {
        let kv: EnvKV = all.get(i);
        if kv.key.eq(key) { return some(kv.value); }
    }
    return none();
}

fn main() -> i32 {
    let r: ?string = lookup("PATH");
    match r {
        some(v) => println!("PATH value length", v.len()),
        none() => println!("PATH absent"),
    }
    return 0;
}
```

> [!note]
> Uma entrada cujo valor é a string vazia (`FOO=`) ainda aparece em `env_all()`
> com `value == ""` — é exatamente assim que você a distingue de uma variável
> não definida, que está completamente ausente do instantâneo.

## Expansão de variáveis

### env_expand

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `env_expand` | `fn env_expand(s: string) -> string` | Expande referências `$VAR`, `${VAR}` e `%VAR%` em `s` para seus valores atuais no ambiente. |

Regras de expansão:

- `$VAR` — forma POSIX simples. O nome começa no primeiro caractere de início de
  nome (`A-Z`, `a-z`, `_`) e se estende pelos caracteres de continuação de nome
  seguintes (esses mais `0-9`).
- `${VAR}` — chaves POSIX, encerradas pelo `}` correspondente.
- `%VAR%` — forma Windows, encerrada pelo próximo `%`.
- Variáveis desconhecidas são expandidas para a string vazia.
- Um `$` seguido de um caractere que não seja de nome, ou um `%` sem `%`
  fechador, é mantido intacto (preservado literalmente).

```glide
import stdlib::env::*;

fn main() -> !i32 {
    env_set("DEMO_DIR", "/srv")?;

    // $VAR e %VAR% podem ser escritos inline.
    println!(env_expand("posix: $DEMO_DIR/logs"));
    println!(env_expand("win: %DEMO_DIR%\\logs"));

    // ${VAR} colidiria com a interpolação de strings do próprio Glide, então
    // construa o literal por concatenação em vez de escrever as chaves inline.
    let tmpl: string = "braced: ".concat("$").concat("{").concat("DEMO_DIR").concat("}/x");
    println!(env_expand(tmpl));

    // Variável desconhecida -> vazio; $ isolado antes de caractere não-nome é preservado.
    println!(env_expand("missing=[$NOPE_VAR] price=$5"));
    return ok(0);
}
```

```text
posix: /srv/logs
win: /srv\logs
braced: /srv/x
missing=[] price=$5
```

> [!mistake]
> Literais de string em Glide executam sua própria interpolação `${...}` em
> tempo de compilação, então escrever `env_expand("${HOME}")` diretamente faz o
> **compilador** tentar resolver `HOME` e falha com `unknown name` (e um literal
> `"${"` solto sequer analisa corretamente: *unterminated `${...}`*). Para
> passar um `${VAR}` literal para `env_expand`, construa a string sem um
> `${`/`"${"` inline (p. ex., concatene `"$"`, `"{"`, o nome e `"}"`, ou leia
> de outra fonte). As formas `$VAR` e `%VAR%` não têm essa colisão e podem ser
> escritas inline.

## Encerramento do processo

### env_exit

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `env_exit` | `fn env_exit(code: i32)` | Encerra o processo imediatamente com `code`. |

`env_exit` chama diretamente o `exit` do C: ignora a limpeza do lado Glide,
portanto blocos `defer` e auto-drops (`let v* = ...`) nos stack frames
envolventes **não** serão executados. Use-a para encerramento forçado de alto
nível após reportar um erro; prefira retornar um `i32` não nulo de `main` quando
quiser o desempilhamento normal.

```glide
import stdlib::env::*;
import stdlib::io::*;   // eprintln

fn main() -> i32 {
    let mode: string = env_get("MODE");
    if mode.eq("") {
        eprintln("MODE is required");
        env_exit(2);   // ignora limpeza por defer/auto-drop
    }
    println!("mode =", mode);
    return 0;
}
```

> [!tip]
> Retornar de `main` com um `i32` não nulo produz o mesmo status de saída que
> `env_exit(n)`, mas executa a limpeza por `defer`/auto-drop primeiro. Reserve
> `env_exit` para os casos em que você realmente quer contornar a limpeza ou
> sair de dentro da pilha de chamadas.

## Veja também

- `os` — informações estáticas do host: nome do SO, arquitetura, caminho do
  executável e os separadores de caminho/lista que você combina com
  `env_get("PATH")`.
- `io` — `eprintln` e o restante da I/O de stdin/stdout/stderr usada nos
  caminhos de erro acima.
- `cli` — parsing de argumentos de nível mais alto construído sobre `env_args*`.
