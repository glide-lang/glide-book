<!-- desc: Referência da biblioteca padrão para stdlib::fs — a API falível de arquivos/diretórios (File, OpenOptions, Metadata, read_dir, seek) construída sobre stdlib::errors, mais os auxiliares legados fs_* — e stdlib::io (leitura de stdin/stdout/stderr por linha e por byte). -->

# Sistema de Arquivos & I/O

O módulo `stdlib::fs` é a porta do Glide para o sistema de arquivos. Ele vem em duas camadas:

- **Funções livres falíveis** — `fs::read_to_string`, `fs::write`, `fs::read_dir`, `fs::metadata`, `fs::rename`, … — cada uma retorna um [`!T`](/book/04-errors-as-values) cujo erro flui pelo modelo central de [`stdlib::errors`](/book/04-errors-as-values), então um handler enxerga o *tipo* da falha (`NotFound`, `PermissionDenied`, …) e a sua *origem* (operação + caminho + código do SO).
- **Tipos com métodos** para trabalho incremental: `File` (open/read/write/seek/close), `OpenOptions` (um builder de abertura), `Metadata`/`Permissions`, e `DirEntry`/`ReadDir`.

Tudo é **seguro para binário**: leituras e gravações usam comprimentos de byte reais, então um `0x00` embutido nunca trunca seus dados. `File::read_to_end` acumula em um [`ByteBuffer`](/book/13-strings) que dobra de capacidade.

O módulo `stdlib::io` cobre as partes que as macros `print!` / `println!` não alcançam: leituras de stdin, gravações brutas em stdout, flush e logging em stderr.

## Importação

```glide
import stdlib::fs;            // qualificado: fs::read_to_string, fs::File, …
import stdlib::errors::*;     // ErrorKind, kind_of, Error — para inspecionar falhas
import stdlib::io::*;         // stdin / stdout / stderr; também eprintln
```

Importe `stdlib::fs` **qualificado** para que a nova API se leia como `fs::write`, `fs::metadata`, `fs::File::create`. Os tipos enum que ele exporta (`SeekFrom`, `FileType`) ficam utilizáveis sem prefixo assim que `stdlib::fs` é importado. Traga `stdlib::errors::*` apenas quando for inspecionar o tipo de um erro.

> [!note]
> Uma chamada que falha retorna `err(...)` carregando uma **string de erro canônica**, não um ponteiro bruto. Inspecione um resultado com `.is_ok()` / `.is_err()`, extraia o valor com `.unwrap()` (que **entra em pânico** em caso de falha), leia a mensagem com `.unwrap_err()`, ou propague com `?`. Os antigos campos `.ok` / `.val` / `.err` foram removidos. Veja [Erros como valores](/book/04-errors-as-values).

### Superfície pública de relance

| Grupo | Itens |
| --- | --- |
| Arquivo inteiro | `read` · `read_to_string` · `write` · `write_bytes` · `append` · `copy` |
| Existência / metadados | `exists` · `try_exists` · `metadata` · `symlink_metadata` · `set_permissions` |
| Arquivos | `File` (`open`/`create`/`create_new`/`options`) · `OpenOptions` · traits `Read` / `Write` |
| Diretórios | `read_dir` · `create_dir` · `create_dir_all` · `remove_dir` · `remove_dir_all` · `DirEntry` · `ReadDir` |
| Links / mover | `rename` · `remove_file` · `hard_link` · `symlink` · `read_link` · `canonicalize` |
| Caminhos (puros) | `file_name` · `parent` · `extension` · `file_stem` · `is_absolute` · `join` · `path!` |
| Enums / structs | `FileType` · `SeekFrom` · `Metadata` · `Permissions` |
| `stdlib::io` | `read_line` · `read_int` · `read_bytes` · `prompt` · `read_yes_no` · `io_write` · `io_write_bytes` · `flush` · `eprintln` |

Os auxiliares legados `fs_*` (com prefixo) das versões anteriores do Glide ainda existem e são cobertos [no final](#auxiliares-legados-fs_); código novo deve preferir a API falível acima.

---

## Lendo & escrevendo arquivos inteiros

As funções de uma tacada cobrem 90% dos casos: sugar um arquivo para uma string ou bytes, ou gravar um buffer inteiro de uma vez.

```glide
pub fn read(path: string) -> !*ByteBuffer          // bytes brutos
pub fn read_to_string(path: string) -> !string     // texto
pub fn write(path: string, content: string) -> !   // cria/substitui
pub fn write_bytes(path: string, buf: *ByteBuffer) -> !
pub fn append(path: string, content: string) -> !  // cria se ausente, grava no fim
pub fn copy(src: string, dst: string) -> !i64      // -> bytes copiados
```

`write` e `append` retornam `!` — um resultado sem valor que é `ok()` ou um erro. Encadeie-os com `?` dentro de uma função que também retorna `!`:

```glide
import stdlib::fs;

fn build_report() -> ! {
    fs::write("report.txt", "line 1\n")?;
    fs::append("report.txt", "line 2\n")?;

    let body: string = fs::read_to_string("report.txt")?;
    println!("report is ${body.len()} bytes");

    let n: i64 = fs::copy("report.txt", "report.bak")?;
    println!("backed up ${n} bytes");

    fs::remove_file("report.txt")?;
    fs::remove_file("report.bak")?;
    return ok();
}

fn main() -> ! {
    return build_report();
}
```

Um `fn main() -> !` é permitido: se o programa terminar com um erro não tratado, o runtime o reporta e sai com código diferente de zero. Note que `read_to_string` retorna uma `string` simples, que é [auto-liberada](/book/05-memory-model) no fim do escopo — você nunca chama `.free()` nela.

> [!tip]
> `read_to_string` lê até o fim do arquivo com um buffer que dobra, então um log crescendo ou um pipe de tamanho desconhecido funcionam bem. Para payloads binários (imagens, arquivos compactados) use `fs::read`, que devolve um `*ByteBuffer` que você mesmo libera.

---

## Tratando erros

O erro dentro de um `!T` é uma string canônica como `fs: open: NotFound: no such file or directory [cfg.toml] (os:2)`. Você raramente a analisa à mão — `stdlib::errors` oferece dois decodificadores.

`kind_of` extrai apenas o `ErrorKind` (`NotFound`, `PermissionDenied`, `AlreadyExists`, `IsADirectory`, `UnexpectedEof`, …), ideal para um `match` rápido. `Error::of` decodifica tudo em campos (`.kind()`, `.op()`, `.path()`, `.message()`, `.os_code()`).

```glide
import stdlib::fs;
import stdlib::errors::*;
import stdlib::io::*;

fn main() -> i32 {
    let r: !string = fs::read_to_string("cfg.toml");
    if r.is_ok() {
        println!(r.unwrap());
        return 0;
    }

    // Ramifica pelo tipo da falha.
    let msg: string = r.unwrap_err();
    match kind_of(msg) {
        NotFound => { eprintln("no config; run `myapp init` first"); }
        PermissionDenied => { eprintln("cannot read config: permission denied"); }
        _ => {
            // Decodificação estruturada completa quando você precisa dos detalhes.
            let e: *Error = Error::of(msg);
            eprintln(format!("config error during ${e.op()}: ${e.message()}"));
            e.free();
        }
    }
    return 1;
}
```

> [!mistake]
> `.unwrap()` em um erro **aborta o programa** — é para casos que você já provou que não podem falhar (ou onde travar é a resposta certa). Para se recuperar, teste `.is_ok()` antes, forneça um padrão com `.unwrap_or(x)`, ou propague com `?`. O antigo fallback silencioso para zero do Glide sumiu.

> [!note]
> Um `*Error` decodificado por `Error::of` é alocado no heap — libere-o com `.free()` quando terminar. A *string* de erro que você obteve de `.unwrap_err()` é auto-liberada como qualquer string.

---

## Arquivos & opções de abertura

Para trabalho incremental — ler um cabeçalho, dar seek, anexar em um loop — abra um `File`. `File::open` lê, `File::create` trunca-ou-cria para escrita, e `File::create_new` falha se o arquivo já existir (atômico, sem corrida verifica-depois-cria). Feche-o com `.close()`; o idioma é `defer f.close();` logo após abrir.

`OpenOptions` é o builder para todo o resto — leitura+escrita, modo append, criar-sem-truncar:

```glide
pub fn read(self, v: bool) -> *OpenOptions       // e write / append /
pub fn truncate(self, v: bool) -> *OpenOptions   //     create / create_new
pub fn open(self, path: string) -> !*File
```

`File` implementa as traits `Read` e `Write`, mais `write_all` (repete até cada byte cair), `read_to_end` / `read_to_string` / `read_exact`, e `seek`:

```glide
import stdlib::fs;
import stdlib::io::*;

fn demo() -> ! {
    // Grava, depois lê de volta por um handle explícito.
    let f = fs::File::create("data.bin")?;
    f.write_all("abcdefghij")?;
    f.sync_all()?;                 // força para o disco
    f.close();

    let g = fs::OpenOptions::new().read(true).open("data.bin")?;
    defer g.close();

    g.seek(SeekFrom::End(-3))?;    // 3 bytes antes do fim
    let tail: string = g.read_to_string()?;
    println!("tail=${tail}");      // "hij"

    g.seek(SeekFrom::Start(0))?;   // rebobina
    let all: string = g.read_to_string()?;
    println!("all=${all}");        // "abcdefghij"

    fs::remove_file("data.bin")?;
    return ok();
}

fn main() -> ! {
    return demo();
}
```

`seek` recebe um `SeekFrom`: `SeekFrom::Start(n)` (absoluto), `SeekFrom::Current(n)` (relativo), ou `SeekFrom::End(n)` (a partir do fim, negativo para voltar). `stream_position()` é `seek(SeekFrom::Current(0))`. `set_len(n)` trunca ou estende com zeros o arquivo.

> [!tip]
> Para anexar a um log sem truncá-lo, abra com o builder: `fs::OpenOptions::new().write(true).append(true).create(true).open("log.txt")`. O `fs::append` de uma tacada faz exatamente isso para uma única gravação.

---

## Existência & metadados

`fs::exists(path)` é um booleano rápido (seguindo links). Quando você precisa distinguir "não existe" de "não deu para verificar" (ex.: sem permissão em um pai), use `try_exists`, que retorna `!bool`.

`fs::metadata` segue symlinks e descreve o alvo; `fs::symlink_metadata` descreve o próprio link. Um `Metadata` reporta o tamanho, o tipo, as permissões e os timestamps:

| Método | Retorna | Notas |
| --- | --- | --- |
| `len()` / `size()` | `i64` | tamanho do conteúdo em bytes |
| `file_type()` | `FileType` | `is_file()` / `is_dir()` / `is_symlink()` nele |
| `is_file()` / `is_dir()` / `is_symlink()` | `bool` | atalhos |
| `permissions()` | `*Permissions` | `.mode()`, `.readonly()`, `.set_readonly(b)` — libere-o |
| `readonly()` | `bool` | nenhum bit de escrita ligado |
| `modified()` / `accessed()` / `created()` | [`Time`](/book/19-time) | timestamps do sistema de arquivos |

```glide
import stdlib::fs;
import stdlib::io::*;

fn inspect() -> ! {
    fs::write("note.txt", "0123456789")?;

    let m = fs::metadata("note.txt")?;
    println!("size=${m.len()} file=${m.is_file()} dir=${m.is_dir()} ro=${m.readonly()}");

    let p = m.permissions();
    println!("mode=${p.mode()}");   // 420 == 0o644
    p.free();
    m.free();

    fs::remove_file("note.txt")?;
    return ok();
}

fn main() -> ! {
    return inspect();
}
```

> [!note]
> `Metadata` e `Permissions` são alocados no heap — chame `.free()` em cada um quando terminar. Apenas `symlink_metadata` chega a reportar `FileType::Symlink`; `metadata` segue o link e descreve o alvo. Para mudar as permissões no disco, ajuste um `*Permissions` e passe-o para `fs::set_permissions(path, p)`.

---

## Diretórios

`fs::read_dir` lista as entradas de um diretório (menos `.` e `..`). O `ReadDir` retornado é **iterável com `for … in`** e indexável com `.len()` / `.get(i)`. Cada `DirEntry` oferece `.file_name()`, `.path()` (dir + nome juntos), `.file_type()` e `.metadata()`.

```glide
pub fn create_dir(path: string) -> !          // o pai deve existir
pub fn create_dir_all(path: string) -> !      // cria a cadeia inteira
pub fn remove_dir(path: string) -> !          // deve estar vazio
pub fn remove_dir_all(path: string) -> !      // recursivo
pub fn read_dir(path: string) -> !*ReadDir
```

```glide
import stdlib::fs;
import stdlib::io::*;

fn walk() -> ! {
    fs::create_dir_all("workspace/sub")?;
    fs::write("workspace/a.txt", "a")?;
    fs::write("workspace/b.txt", "b")?;

    for e in fs::read_dir("workspace")? {
        let ft = e.file_type()?;
        println!("${e.file_name()}  (${ft.to_string()})");
    }

    fs::remove_dir_all("workspace")?;      // limpeza recursiva
    return ok();
}

fn main() -> ! {
    return walk();
}
```

A ordem de iteração é a que o sistema de arquivos retorna — ordene os nomes você mesmo se precisar de algo determinístico. Quando você liga a listagem a uma variável em vez de iterar um temporário, libere-a com `.free()` ao terminar:

```glide
import stdlib::fs;

fn count_entries(dir: string) -> !i32 {
    let listing = fs::read_dir(dir)?;
    defer listing.free();
    return ok(listing.len());
}
```

> [!tip]
> `create_dir_all` é idempotente — tem sucesso se o diretório já existir — então código de setup não precisa de pré-verificação. `remove_dir_all` apaga uma árvore inteira; proteja-o bem.

Ao lado dos diretórios, as funções de mover/linkar completam o conjunto: `fs::rename(from, to)` (mover dentro de um mount), `fs::hard_link(orig, link)`, `fs::symlink(orig, link)`, `fs::read_link(path)` (alvo de um link) e `fs::canonicalize(path)` (caminho real absoluto, todo componente deve existir).

---

## Auxiliares de caminho

Estas são funções de string puras — nunca tocam o sistema de arquivos.

| Função | Exemplo | Resultado |
| --- | --- | --- |
| `file_name` | `fs::file_name("/a/b/c.txt")` | `"c.txt"` |
| `parent` | `fs::parent("/a/b/c.txt")` | `"/a/b"` |
| `extension` | `fs::extension("/a/Foo.PNG")` | `"png"` (minúsculas) |
| `file_stem` | `fs::file_stem("/a/foo.tar.gz")` | `"foo.tar"` |
| `is_absolute` | `fs::is_absolute("/etc")` | `true` |
| `join` | `fs::join("/a/b", "c.txt")` | `"/a/b/c.txt"` |

`join` evita barras duplas e deixa uma segunda peça absoluta substituir a primeira. Para montar vários segmentos de uma vez, a macro `path!` os dobra através de `join` — ela **retorna o caminho montado a partir da função envolvente**, então use-a em posição de retorno:

```glide
import stdlib::fs;

fn config_path(user: string) -> string {
    path!("home", user, "config.toml");   // "home/<user>/config.toml"
}

fn main() -> i32 {
    println!(fs::file_name("/usr/local/bin/glide"));   // glide
    println!(fs::extension("archive.tar.gz"));         // gz
    println!(config_path("murillo"));                  // home/murillo/config.toml
    return 0;
}
```

---

## Buffers binários

Bytes brutos fluem por [`ByteBuffer`](/book/13-strings) (de `stdlib::bytes`) — um vetor de bytes crescível, apoiado por `malloc`. Como ele possui memória de heap diretamente, um `ByteBuffer` **não** é auto-liberado: combine-o com `defer .free()`.

```glide
import stdlib::fs;
import stdlib::bytes::*;
import stdlib::io::*;

fn roundtrip() -> ! {
    let b: *ByteBuffer = ByteBuffer::new();
    defer b.free();
    b.push_str("PNG");
    b.push(0 as u8);            // um NUL embutido é preservado
    b.push_str("data");
    fs::write_bytes("blob.bin", b)?;

    let data: *ByteBuffer = fs::read("blob.bin")?;
    defer data.free();
    println!("read ${data.len()} bytes");   // 8 — o NUL conta

    fs::remove_file("blob.bin")?;
    return ok();
}

fn main() -> ! {
    return roundtrip();
}
```

> [!note]
> `ByteBuffer` é o único tipo de sistema de arquivos que você sempre libera à mão. Os valores retornados pela API falível que são handles de heap — `*ByteBuffer`, `*ReadDir`, `*Metadata`, `*Permissions`, `*Error` e um `*File` aberto — cada um precisa do seu `.free()` / `.close()`. Tudo que tem forma de string ou de valor é auto-liberado.

---

## Auxiliares legados `fs_*`

Versões anteriores do Glide traziam uma API mais plana, com prefixo, que reportava falha por sentinelas (`""`, `false`, `-1`) em vez de `!T`. Ela ainda é exportada por compatibilidade. Recorra à API falível acima em código novo; estes seguem úteis para scripts rápidos onde você não se importa com o *tipo* da falha.

```glide
import stdlib::fs::*;      // traz os auxiliares fs_* sem prefixo

fn main() -> i32 {
    fs_write("scratch.txt", "one\ntwo\n");
    let n: i32 = fs_lines_count("scratch.txt");
    println!("lines=${n}");                 // 2

    let lines: *Vector<string> = fs_read_lines("scratch.txt");
    for i in 0..lines.len() {
        println!("- ${lines.get(i)}");
    }

    fs_remove_file("scratch.txt");
    return 0;
}
```

O conjunto legado completo: `fs_read` · `fs_read_or_default` · `fs_read_lines` · `fs_lines_count` · `fs_write` · `fs_exists` · `fs_is_dir` · `fs_size` · `fs_list` · `fs_list_rec` · `fs_basename` · `fs_extension` · `fs_mkdir_p` · `fs_remove_file` · `fs_remove_dir_rec` · `fs_copy_file` · `fs_copy_dir_rec` · `fs_symlink` · `fs_read_bytes` · `fs_write_bytes` · `fs_write_slice`. Eles retornam sentinelas, então verifique `""` / `false` / `-1` você mesmo — não há tipo de erro para inspecionar.

> [!mistake]
> O `fs_read` / `fs_write` em modo texto truncam no primeiro byte `0x00`. O `fs::read` / `fs::write_bytes` falíveis (ou os legados `fs_read_bytes` / `fs_write_bytes`) são seguros para binário. Prefira a nova API e você nunca terá que lembrar qual é qual.

---

## Entrada padrão

### `read_line`

```glide
pub fn read_line() -> string
```

Lê uma linha do stdin **incluindo** o newline final se presente; `""` em EOF. Apoiado por um buffer fixo de 8 KiB (`fgets`), então uma única chamada retorna no máximo ~8191 bytes de uma linha muito longa. Use isso para piping bruto linha a linha; use [`prompt`](#prompt--read_yes_no) quando quiser o newline removido.

### `read_int`

```glide
pub fn read_int() -> !i32
```

Lê uma linha, remove espaços em branco e faz o parse — um `!i32`. Inspecione com os métodos de Result, ou propague com `?`.

### `read_bytes`

```glide
pub fn read_bytes(n: i32) -> string
```

Lê até `n` bytes brutos; a string retornada pode ser mais curta que `n` próximo ao EOF, e é `""` para `n <= 0`.

### `prompt` / `read_yes_no`

```glide
pub fn prompt(msg: string) -> string
pub fn read_yes_no(prompt_msg: string) -> bool
```

`prompt` grava `msg`, faz flush, então lê uma linha e a retorna **sem** o newline final (trata tanto `\n` quanto `\r\n`). `read_yes_no` exibe o prompt e retorna `true` quando a resposta aparada começa com `y` ou `Y`.

Um programa interativo completo tocando todos os auxiliares de stdin:

```glide
import stdlib::io::*;

fn main() -> i32 {
    let name: string = prompt("name? ");
    println!("hello, ${name}");

    let raw: string = read_line();        // mantém o newline final
    println!("raw line len: ${raw.len()}");

    let age: !i32 = read_int();
    if age.is_ok() { println!("age: ${age.unwrap()}"); }
    else { println!("not an i32: ${age.unwrap_err()}"); }

    if read_yes_no("continue? ") {
        println!("continuing");
    }

    let chunk: string = read_bytes(4096);
    println!("read ${chunk.len()} bytes");
    return 0;
}
```

> [!note]
> `read_line` mantém o newline final; `prompt` o remove. `read_int` já faz trim, então se comporta igual após qualquer um dos dois. EOF e uma linha vazia ambos surgem como `""` de `read_line` — desambigue com `read_bytes` ou estado externo de FD se necessário.

---

## Saída padrão e stderr

| Função | Assinatura | Descrição |
| --- | --- | --- |
| `io_write` | `fn io_write(s: string)` | Grava `s` em stdout, sem newline. Chamado `io_write` (não `write`) para evitar colisão com `write(2)` da libc. |
| `io_write_bytes` | `fn io_write_bytes(s: string, n: i32)` | Grava exatamente `n` bytes de `s` — seguro para NULs embutidos. |
| `flush` | `fn flush()` | Força o flush do stdout. Importa para prompts/progresso quando stdout é um pipe (buffer de bloco). |
| `eprintln` | `fn eprintln(s: string)` | Grava `s` em stderr com um newline final. Stderr não tem buffer, então não é necessário flush. |

```glide
import stdlib::io::*;

fn main() -> i32 {
    io_write("> ");        // sem newline; precisa de flush para aparecer antes de uma leitura
    flush();

    let header: string = "ABCDEFGHIJKLMNOP";
    io_write_bytes(header, 16);   // gravação em stdout segura para binário
    io_write("\n");
    flush();

    eprintln("warning: missing config file, using defaults");
    return 0;
}
```

> [!tip]
> Stdout tem buffer de linha em um TTY, mas buffer de bloco quando é um pipe. Sempre chame `flush()` após gravar um prompt sem newline final, ou ele não aparecerá antes de você bloquear em `read_line`. ([`prompt`](#prompt--read_yes_no) já faz o flush por você.)

> [!note]
> `eprintln` recebe uma única `string` pré-formatada — ao contrário de `println!`, é uma função, não uma macro variádica. Construa a linha com `format!("...${x}...")` primeiro se precisar de interpolação.

> [!recap]
> `stdlib::fs` te dá duas camadas: funções livres falíveis (`fs::read_to_string`, `fs::write`, `fs::read_dir`, `fs::metadata`) que retornam `!T` sobre [`stdlib::errors`](/book/04-errors-as-values), e tipos handle (`File`, `OpenOptions`, `Metadata`) para trabalho incremental. Verifique resultados com `.is_ok()` / `.unwrap()` / `.unwrap_err()`, propague com `?`, e ramifique por `kind_of(...)`. É tudo seguro para binário. Handles de heap (`ByteBuffer`, `ReadDir`, `Metadata`, `File`, `Error`) você libera/fecha por conta própria; strings e valores são auto-liberados. `stdlib::io` preenche as lacunas de stdin/stdout/stderr que as macros `print!` deixam. Os auxiliares legados `fs_*` permanecem para scripts rápidos.
