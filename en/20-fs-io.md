<!-- desc: Standard-library reference for stdlib::fs — the fallible file/directory API (File, OpenOptions, Metadata, read_dir, seek) built on stdlib::errors, plus the legacy fs_* helpers — and stdlib::io (stdin/stdout/stderr line and byte I/O). -->

# Filesystem & I/O

The `stdlib::fs` module is Glide's door to the filesystem. It comes in two layers:

- **Fallible free functions** — `fs::read_to_string`, `fs::write`, `fs::read_dir`, `fs::metadata`, `fs::rename`, … — every one returns a [`!T`](/book/04-errors-as-values) whose error flows through the central [`stdlib::errors`](/book/04-errors-as-values) model, so a handler can see the *kind* of failure (`NotFound`, `PermissionDenied`, …) and its *origin* (operation + path + OS code).
- **Types with methods** for incremental work: `File` (open/read/write/seek/close), `OpenOptions` (an open builder), `Metadata`/`Permissions`, and `DirEntry`/`ReadDir`.

Everything is **binary-safe**: reads and writes use real byte lengths, so an embedded `0x00` never truncates your data. `File::read_to_end` accumulates into a doubling [`ByteBuffer`](/book/13-strings).

The `stdlib::io` module covers the pieces the `print!` / `println!` macros don't reach: stdin reads, raw stdout writes, flushing, and stderr logging.

## Import

```glide
import stdlib::fs;            // qualified: fs::read_to_string, fs::File, …
import stdlib::errors::*;     // ErrorKind, kind_of, Error — for inspecting failures
import stdlib::io::*;         // stdin / stdout / stderr; also eprintln
```

Import `stdlib::fs` **qualified** so the new API reads as `fs::write`, `fs::metadata`, `fs::File::create`. The enum types it exports (`SeekFrom`, `FileType`) are usable bare once `stdlib::fs` is imported. Bring in `stdlib::errors::*` only when you inspect an error's kind.

> [!note]
> A failed call returns `err(...)` carrying a **canonical error string**, not a raw pointer. Inspect a result with `.is_ok()` / `.is_err()`, pull the value out with `.unwrap()` (which **panics** on failure), read the message with `.unwrap_err()`, or propagate up with `?`. The old `.ok` / `.val` / `.err` fields are gone. See [Errors as values](/book/04-errors-as-values).

### Public surface at a glance

| Group | Items |
| --- | --- |
| Whole-file | `read` · `read_to_string` · `write` · `write_bytes` · `append` · `copy` |
| Existence / metadata | `exists` · `try_exists` · `metadata` · `symlink_metadata` · `set_permissions` |
| Files | `File` (`open`/`create`/`create_new`/`options`) · `OpenOptions` · traits `Read` / `Write` |
| Directories | `read_dir` · `create_dir` · `create_dir_all` · `remove_dir` · `remove_dir_all` · `DirEntry` · `ReadDir` |
| Links / move | `rename` · `remove_file` · `hard_link` · `symlink` · `read_link` · `canonicalize` |
| Paths (pure) | `file_name` · `parent` · `extension` · `file_stem` · `is_absolute` · `join` · `path!` |
| Enums / structs | `FileType` · `SeekFrom` · `Metadata` · `Permissions` |
| `stdlib::io` | `read_line` · `read_int` · `read_bytes` · `prompt` · `read_yes_no` · `io_write` · `io_write_bytes` · `flush` · `eprintln` |

The legacy `fs_*` (prefixed) helpers from earlier Glide releases still exist and are covered [at the end](#legacy-fs_-helpers); new code should prefer the fallible API above.

---

## Reading & writing whole files

The one-shot functions cover the 90% case: slurp a file into a string or bytes, or write a whole buffer at once.

```glide
pub fn read(path: string) -> !*ByteBuffer          // raw bytes
pub fn read_to_string(path: string) -> !string     // text
pub fn write(path: string, content: string) -> !   // create/replace
pub fn write_bytes(path: string, buf: *ByteBuffer) -> !
pub fn append(path: string, content: string) -> !  // create if missing, write at end
pub fn copy(src: string, dst: string) -> !i64      // -> bytes copied
```

`write` and `append` return `!` — an empty-value result that is either `ok()` or an error. Chain them with `?` inside a function that itself returns `!`:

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

A `fn main() -> !` is allowed: if the program ends with an unhandled error, the runtime reports it and exits non-zero. Note that `read_to_string` returns a plain `string`, which is [auto-dropped](/book/05-memory-model) at scope end — you never call `.free()` on it.

> [!tip]
> `read_to_string` reads until end of file with a doubling buffer, so a growing log or a pipe of unknown size is fine. For binary payloads (images, archives) use `fs::read`, which hands back a `*ByteBuffer` you free yourself.

---

## Handling errors

The error inside a `!T` is a canonical string like `fs: open: NotFound: no such file or directory [cfg.toml] (os:2)`. You rarely parse it by hand — `stdlib::errors` gives you two decoders.

`kind_of` pulls out just the `ErrorKind` (`NotFound`, `PermissionDenied`, `AlreadyExists`, `IsADirectory`, `UnexpectedEof`, …), ideal for a quick `match`. `Error::of` decodes the whole thing into fields (`.kind()`, `.op()`, `.path()`, `.message()`, `.os_code()`).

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

    // Branch on the kind of failure.
    let msg: string = r.unwrap_err();
    match kind_of(msg) {
        NotFound => { eprintln("no config; run `myapp init` first"); }
        PermissionDenied => { eprintln("cannot read config: permission denied"); }
        _ => {
            // Full structured decode when you need the details.
            let e: *Error = Error::of(msg);
            eprintln(format!("config error during ${e.op()}: ${e.message()}"));
            e.free();
        }
    }
    return 1;
}
```

> [!mistake]
> `.unwrap()` on an error **aborts the program** — it is for cases you have already proven cannot fail (or where crashing is the right response). To recover, test `.is_ok()` first, supply a default with `.unwrap_or(x)`, or propagate with `?`. The silent zero-fallback of old Glide is gone.

> [!note]
> A decoded `*Error` from `Error::of` is heap-allocated — free it with `.free()` when done. The error *string* you got from `.unwrap_err()` is auto-dropped like any string.

---

## Files & open options

For incremental work — reading a header, seeking, appending in a loop — open a `File`. `File::open` reads, `File::create` truncates-or-creates for writing, and `File::create_new` fails if the file already exists (atomic, no check-then-create race). Close it with `.close()`; the idiom is `defer f.close();` right after opening.

`OpenOptions` is the builder for everything else — read+write, append mode, create-without-truncate:

```glide
pub fn read(self, v: bool) -> *OpenOptions       // and write / append /
pub fn truncate(self, v: bool) -> *OpenOptions   //     create / create_new
pub fn open(self, path: string) -> !*File
```

`File` implements the `Read` and `Write` traits, plus `write_all` (loops until every byte lands), `read_to_end` / `read_to_string` / `read_exact`, and `seek`:

```glide
import stdlib::fs;
import stdlib::io::*;

fn demo() -> ! {
    // Write, then read back through an explicit handle.
    let f = fs::File::create("data.bin")?;
    f.write_all("abcdefghij")?;
    f.sync_all()?;                 // force it to disk
    f.close();

    let g = fs::OpenOptions::new().read(true).open("data.bin")?;
    defer g.close();

    g.seek(SeekFrom::End(-3))?;    // 3 bytes before the end
    let tail: string = g.read_to_string()?;
    println!("tail=${tail}");      // "hij"

    g.seek(SeekFrom::Start(0))?;   // rewind
    let all: string = g.read_to_string()?;
    println!("all=${all}");        // "abcdefghij"

    fs::remove_file("data.bin")?;
    return ok();
}

fn main() -> ! {
    return demo();
}
```

`seek` takes a `SeekFrom`: `SeekFrom::Start(n)` (absolute), `SeekFrom::Current(n)` (relative), or `SeekFrom::End(n)` (from the end, negative to go backwards). `stream_position()` is `seek(SeekFrom::Current(0))`. `set_len(n)` truncates or zero-extends the file.

> [!tip]
> To append to a log without truncating it, open with the builder: `fs::OpenOptions::new().write(true).append(true).create(true).open("log.txt")`. The one-shot `fs::append` does exactly this for a single write.

---

## Existence & metadata

`fs::exists(path)` is a quick boolean (following links). When you must tell "does not exist" apart from "couldn't check" (e.g. no permission on a parent), use `try_exists`, which returns `!bool`.

`fs::metadata` follows symlinks and describes the target; `fs::symlink_metadata` describes the link itself. A `Metadata` reports the size, type, permissions, and timestamps:

| Method | Returns | Notes |
| --- | --- | --- |
| `len()` / `size()` | `i64` | content size in bytes |
| `file_type()` | `FileType` | `is_file()` / `is_dir()` / `is_symlink()` on it |
| `is_file()` / `is_dir()` / `is_symlink()` | `bool` | shortcuts |
| `permissions()` | `*Permissions` | `.mode()`, `.readonly()`, `.set_readonly(b)` — free it |
| `readonly()` | `bool` | no write bits set |
| `modified()` / `accessed()` / `created()` | [`Time`](/book/19-time) | filesystem timestamps |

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
> `Metadata` and `Permissions` are heap-allocated — call `.free()` on each when you're done. Only `symlink_metadata` ever reports `FileType::Symlink`; `metadata` follows the link and describes its target. To change permissions on disk, adjust a `*Permissions` and pass it to `fs::set_permissions(path, p)`.

---

## Directories

`fs::read_dir` lists a directory's entries (minus `.` and `..`). The returned `ReadDir` is **iterable with `for … in`** and indexable with `.len()` / `.get(i)`. Each `DirEntry` gives you `.file_name()`, `.path()` (dir + name joined), `.file_type()`, and `.metadata()`.

```glide
pub fn create_dir(path: string) -> !          // parent must exist
pub fn create_dir_all(path: string) -> !      // makes the whole chain
pub fn remove_dir(path: string) -> !          // must be empty
pub fn remove_dir_all(path: string) -> !      // recursive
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

    fs::remove_dir_all("workspace")?;      // recursive cleanup
    return ok();
}

fn main() -> ! {
    return walk();
}
```

The iteration order is whatever the filesystem returns — sort the names yourself if you need it deterministic. When you bind the listing to a variable instead of iterating a temporary, free it with `.free()` when done:

```glide
import stdlib::fs;

fn count_entries(dir: string) -> !i32 {
    let listing = fs::read_dir(dir)?;
    defer listing.free();
    return ok(listing.len());
}
```

> [!tip]
> `create_dir_all` is idempotent — it succeeds if the directory already exists — so setup code needs no pre-check. `remove_dir_all` deletes a whole tree; guard it well.

Alongside directories, the move/link functions round out the set: `fs::rename(from, to)` (move within a mount), `fs::hard_link(orig, link)`, `fs::symlink(orig, link)`, `fs::read_link(path)` (target of a link), and `fs::canonicalize(path)` (absolute real path, every component must exist).

---

## Path helpers

These are pure string functions — they never touch the filesystem.

| Function | Example | Result |
| --- | --- | --- |
| `file_name` | `fs::file_name("/a/b/c.txt")` | `"c.txt"` |
| `parent` | `fs::parent("/a/b/c.txt")` | `"/a/b"` |
| `extension` | `fs::extension("/a/Foo.PNG")` | `"png"` (lower-cased) |
| `file_stem` | `fs::file_stem("/a/foo.tar.gz")` | `"foo.tar"` |
| `is_absolute` | `fs::is_absolute("/etc")` | `true` |
| `join` | `fs::join("/a/b", "c.txt")` | `"/a/b/c.txt"` |

`join` avoids double slashes and lets an absolute second piece replace the first. To assemble several segments at once, the `path!` macro folds them through `join` — it **returns the joined path from the enclosing function**, so use it in return position:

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

## Binary buffers

Raw bytes flow through [`ByteBuffer`](/book/13-strings) (from `stdlib::bytes`) — a growable, `malloc`-backed byte vector. Because it owns heap memory directly, a `ByteBuffer` is **not** auto-dropped: pair it with `defer .free()`.

```glide
import stdlib::fs;
import stdlib::bytes::*;
import stdlib::io::*;

fn roundtrip() -> ! {
    let b: *ByteBuffer = ByteBuffer::new();
    defer b.free();
    b.push_str("PNG");
    b.push(0 as u8);            // an embedded NUL is preserved
    b.push_str("data");
    fs::write_bytes("blob.bin", b)?;

    let data: *ByteBuffer = fs::read("blob.bin")?;
    defer data.free();
    println!("read ${data.len()} bytes");   // 8 — the NUL counts

    fs::remove_file("blob.bin")?;
    return ok();
}

fn main() -> ! {
    return roundtrip();
}
```

> [!note]
> `ByteBuffer` is the one filesystem type you always free by hand. The values returned from the fallible API that are heap handles — `*ByteBuffer`, `*ReadDir`, `*Metadata`, `*Permissions`, `*Error`, and an open `*File` — each need their `.free()` / `.close()`. Everything string- or value-shaped is auto-dropped.

---

## Legacy `fs_*` helpers

Earlier Glide releases shipped a flatter, prefixed API that reported failure through sentinels (`""`, `false`, `-1`) rather than `!T`. It is still exported for compatibility. Reach for the fallible API above in new code; these remain handy for quick scripts where you don't care about the *kind* of failure.

```glide
import stdlib::fs::*;      // brings the fs_* helpers in bare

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

The full legacy set: `fs_read` · `fs_read_or_default` · `fs_read_lines` · `fs_lines_count` · `fs_write` · `fs_exists` · `fs_is_dir` · `fs_size` · `fs_list` · `fs_list_rec` · `fs_basename` · `fs_extension` · `fs_mkdir_p` · `fs_remove_file` · `fs_remove_dir_rec` · `fs_copy_file` · `fs_copy_dir_rec` · `fs_symlink` · `fs_read_bytes` · `fs_write_bytes` · `fs_write_slice`. They return sentinels, so check `""` / `false` / `-1` yourself — there is no error kind to inspect.

> [!mistake]
> The text-mode `fs_read` / `fs_write` truncate at the first `0x00` byte. The fallible `fs::read` / `fs::write_bytes` (or the legacy `fs_read_bytes` / `fs_write_bytes`) are binary-safe. Prefer the new API and you never have to remember which is which.

---

## Standard input

### `read_line`

```glide
pub fn read_line() -> string
```

Reads one line from stdin **including** the trailing newline if present; `""` on EOF. Backed by a fixed 8 KiB buffer (`fgets`), so a single call returns at most ~8191 bytes of a very long line. Use this for raw line-by-line piping; use [`prompt`](#prompt--read_yes_no) when you want the newline stripped.

### `read_int`

```glide
pub fn read_int() -> !i32
```

Reads a line, trims whitespace, and parses it — a `!i32`. Inspect it with the Result methods, or propagate with `?`.

### `read_bytes`

```glide
pub fn read_bytes(n: i32) -> string
```

Reads up to `n` raw bytes; the returned string may be shorter than `n` near EOF, and is `""` for `n <= 0`.

### `prompt` / `read_yes_no`

```glide
pub fn prompt(msg: string) -> string
pub fn read_yes_no(prompt_msg: string) -> bool
```

`prompt` writes `msg`, flushes, then reads a line and returns it **without** the trailing newline (handles both `\n` and `\r\n`). `read_yes_no` prompts and returns `true` when the trimmed reply starts with `y` or `Y`.

A complete interactive program touching every stdin helper:

```glide
import stdlib::io::*;

fn main() -> i32 {
    let name: string = prompt("name? ");
    println!("hello, ${name}");

    let raw: string = read_line();        // keeps the trailing newline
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
> `read_line` keeps the trailing newline; `prompt` strips it. `read_int` already trims, so it behaves the same after either. EOF and an empty line both surface as `""` from `read_line` — disambiguate with `read_bytes` or external FD state if you must.

---

## Standard output & stderr

| Function | Signature | Description |
| --- | --- | --- |
| `io_write` | `fn io_write(s: string)` | Write `s` to stdout, no newline. Named `io_write` (not `write`) to avoid colliding with libc `write(2)`. |
| `io_write_bytes` | `fn io_write_bytes(s: string, n: i32)` | Write exactly `n` bytes from `s` — safe for embedded NULs. |
| `flush` | `fn flush()` | Force-flush stdout. Matters for prompts/progress when stdout is piped (block-buffered). |
| `eprintln` | `fn eprintln(s: string)` | Write `s` to stderr with a trailing newline. Stderr is unbuffered, so no flush needed. |

```glide
import stdlib::io::*;

fn main() -> i32 {
    io_write("> ");        // no newline; needs flush to appear before a read
    flush();

    let header: string = "ABCDEFGHIJKLMNOP";
    io_write_bytes(header, 16);   // binary-safe stdout write
    io_write("\n");
    flush();

    eprintln("warning: missing config file, using defaults");
    return 0;
}
```

> [!tip]
> Stdout is line-buffered on a TTY but block-buffered when piped. Always `flush()` after writing a prompt that has no trailing newline, or it won't appear before you block on `read_line`. ([`prompt`](#prompt--read_yes_no) flushes for you.)

> [!note]
> `eprintln` takes a single pre-formatted `string` — unlike `println!`, it is a function, not a variadic macro. Build the line with `format!("...${x}...")` first if you need interpolation.

> [!recap]
> `stdlib::fs` gives you two layers: fallible free functions (`fs::read_to_string`, `fs::write`, `fs::read_dir`, `fs::metadata`) that return `!T` over [`stdlib::errors`](/book/04-errors-as-values), and handle types (`File`, `OpenOptions`, `Metadata`) for incremental work. Check results with `.is_ok()` / `.unwrap()` / `.unwrap_err()`, propagate with `?`, and branch on `kind_of(...)`. It's all binary-safe. Heap handles (`ByteBuffer`, `ReadDir`, `Metadata`, `File`, `Error`) you free/close yourself; strings and values are auto-dropped. `stdlib::io` fills in the stdin/stdout/stderr gaps the `print!` macros leave. The legacy `fs_*` helpers remain for quick scripts.
