<!-- desc: Split your code across files and folders with modules and packages, master Glide's qualified-only imports and `pub` visibility, and build a self-contained release binary. -->
# Modules and packages

> [!learn]
> How to split a project across files (**modules**), and how `import` finds them. Glide's qualified-only import rules and `pub` visibility. How folders form **packages**. How the `glide.glide` manifest declares your package. And how to build a self-contained release binary. Installing dependencies from GitHub — `glide add`, `glide fetch`, the lockfile — is the very next chapter, [Package management](/book/10-package-management).

Up until now every example has been one file. Real codebases grow past that fast. This chapter is how you organize Glide code in any size from "small CLI" to "service with five libraries."

## Modules: one file, one namespace

In Glide, **a file is a module**. The module's name comes from the path under `src/` with the `.glide` stripped:

```text
hello/
  glide.glide
  src/
    main.glide          ← module: main
    storage/
      sqlite.glide      ← module: storage::sqlite
      memory.glide      ← module: storage::memory
```

To use something defined in another module, **import it**:

```glide
import storage::sqlite::*;     // bring in everything pub from that file
import storage::memory::*;
```

Read the path with `::` as the separator. The `::*` at the end means "bring all public items into scope so I can use them by their short name."

## Public vs private

By default, anything defined in a module is **private** — only visible inside that file. To export, prefix with `pub`:

```glide title="storage/sqlite.glide"
pub struct Db {
    handle: *void,
}

pub fn open(path: string) -> !Db {
    // ...
}

fn _internal_helper() -> i32 {
    // no pub: this stays private to this file
    return 0;
}
```

From `main.glide`:

```glide
import storage::sqlite::*;

fn main() -> i32 {
    let r: !Db = open("data.db");      // works — open is pub
    return 0;
}
```

> [!mistake] Forgot `pub`?
> If you call a function from another module and the compiler says `unknown function`, the function is probably defined but not exported. Add `pub` to its definition.

## One name per module

Within a file, `fn`, `struct`, `enum`, and `trait` all share **one** namespace. You can't have a struct and a function both named `Config` in the same module — the second one is a `duplicate-definition` error:

```glide
struct Config {
    port: i32,
}

fn Config() -> i32 {     // error: `Config` is already defined in this file as a struct
    return 0;
}
```

That's why you construct a value with a struct literal (`Config { port: 8080 }`) or an associated function (`Config::new()`) rather than a bare `Config(...)` call — the type already owns the name.

## Qualified-only imports

Glide's imports are **qualified-only**, Rust-style. `import a::b::c;` brings the module `c` into scope but grants only the *qualified* form — you reach its public items as `c::Thing`. To use a name **bare** (unqualified), import it by name or with a wildcard:

```glide
// Qualified: import the module, reach items as `module::Item`
import storage::sqlite;                 // then: sqlite::open("data.db"), sqlite::Db

// Wildcard: bring every pub item into bare scope
import storage::sqlite::*;              // then: open("data.db"), Db

// Selective: bring just these names bare
import storage::sqlite::{open, Db};     // then: open(...), Db

// Nested group: several modules at once
import storage::{sqlite, memory};       // then: sqlite::open(...), memory::Cache
```

The wildcard `::*` is the most common in application code. The qualified form shines when two modules define the same name — `sqlite::Db` and `memory::Db` stay distinct.

> [!mistake] You must import a type before you use it
> There's no ambient global scope for stdlib types. Writing `let m: *HashMap<i32> = HashMap::new();` with no import fails: **`module `HashMap` not in scope; add `import HashMap;` or use the full path`**. Bring it in first — `import stdlib::hashmap::*;` (for `HashMap` bare) or `import stdlib::hashmap;` (then `hashmap::HashMap`).

## Packages: files and folders

A **package** is a folder of related modules. A subdirectory under `src/` groups files together, and each file is still its own module addressed by its path (`http/client.glide` → `http::client`). A package usually has a *top file* — a `.glide` sitting next to the folder with the same name — that defines the package's headline items.

Importing the package name grants qualified access to the items in that **top file**. To reach a *submodule's* items, import that submodule directly:

```glide
import stdlib::http;               // → http::HttpRequest, http::HttpResponse  (from http.glide)
import stdlib::http::client;       // → client::HttpClient                     (from http/client.glide)
import stdlib::http::client::*;    // → HttpClient, bare
```

A nested group can pull from several submodules at once — the modules before a `::{…}` are qualified, the names inside are brought bare:

```glide
import stdlib::http::{client, cookies::{CookieJar}};
// → client::HttpClient (qualified) and CookieJar (bare)
```

> [!note] Qualified type names
> A module-qualified name like `http::HttpResponse`, `time::Weekday`, or `storage::sqlite::Db` works in *every* type position, not just for values and function calls: return types, value/pointer/borrow parameters, struct fields, `Vector<...>` element types, `?T`/`!T` wrappers, casts, and `match` arms. It resolves to the same bare global type as the unqualified name — `http::HttpResponse` is just the global type `HttpResponse` reached through a module path.
>
> ```glide
> import stdlib::time;
>
> struct Plan {
>     day: time::Weekday,                     // qualified type as a field
> }
>
> fn is_weekend(d: time::Weekday) -> bool {   // qualified type as a param
>     return match d {
>         time::Weekday::Saturday => true,    // qualified type in a match arm
>         time::Weekday::Sunday => true,
>         _ => false,
>     };
> }
> // result: compiles — time::Weekday is the same type as Weekday
> ```
>
> A qualified name that doesn't resolve to a real type (e.g. `mod::Nope`) is correctly rejected.

## The `glide.glide` manifest

Every project has a manifest at its root. It's not a config file — it's a Glide value:

```glide title="glide.glide"
let manifest: Package = Package {
    name:        "myapp",
    version:     "0.1.0",
    description: "Example application",
    author:      "Your Name",
    license:     "MIT",
    repository:  "https://github.com/you/myapp",
    bin:         "src/main.glide",   // entry point
    deps: vec_of(
        Dep::git("discord_lib", "https://github.com/you/discord-lib", "v0.1.0"),
        Dep::path("local_lib", "../local-lib"),
    ),
};
```

The CLI reads the literal fields. The interesting ones:

- **`name`** — the package name. Has to match the directory name and the lib entry filename (more on that below).
- **`version`** — bumped manually on release; consumers pin to a specific revision rather than this version.
- **`bin`** — the source file with `fn main()`. For a library package, set this to `""`.
- **`deps`** — a `vec_of(...)` list of `Dep` values. Two kinds: `Dep::git(name, url, rev)` and `Dep::path(name, local_path)`.

A few optional fields control the build (covered under [Building for production](#building-for-production)):

- **`target`** — a default cross-compile triple for `glide build`, e.g. `"x86_64-linux-gnu"`.
- **`cflags`** / **`ldflags`** — `vec_of(...)` lists of flags forwarded to the C compiler / linker.
- **`freestanding`** (or `kind: "kernel"`) — build in bare-metal / kernel mode (no libc, no runtime).
- **`linker`** — a linker script (e.g. `"linker.ld"`), required for a freestanding build.

> [!mistake] Dependency names must be valid identifiers
> You import a dependency *by its name* (`import discord_lib::*;`), and `import` paths follow identifier rules — letters, digits, and underscores, **no hyphens**. So name a dep `discord_lib`, not `discord-lib`, even if the GitHub repo URL uses a hyphen. `import discord-lib::*;` is a parse error.

> [!note] Installing and managing the `deps`
> The `deps` field is where libraries are *declared*, but you rarely edit it by hand. The next chapter — [Package management](/book/10-package-management) — is the CLI that drives it: `glide add` / `glide fetch` to install, where deps live on disk (`build/deps/` plus a content-addressed cache under `~/.glide/`), the `glide.lock` lockfile, and `glide tree` / `glide info` to inspect.

## Structuring a library

A library package is the same as any project, minus a `main`. Scaffold one with `glide new mylib --lib`:

```text
mylib/
  glide.glide        # name: "mylib", bin: ""
  src/
    mylib.glide      # entry point — same name as the package
    # ... more files here, importable as mylib::other_file
```

The entry file's name **has to match the package name** — it's the top module a consumer reaches with `import mylib;`. Files beside it are submodules (`import mylib::other_file;`).

Publishing is just pushing to GitHub and tagging a version; consuming is `glide add` + `glide fetch`. Both live in [Package management](/book/10-package-management).

## Building for production

When you're ready to ship, `glide build --release` makes the optimized binary:

```sh
glide build --release
# → ./build/myapp (or myapp.exe on Windows)
```

`--release` strips symbols and runs **linker dead-code GC** — the compiler emits each function and data item in its own section (`-ffunction-sections -fdata-sections`) and the linker drops everything unreachable (`--gc-sections`, or `-dead_strip` on macOS). Frame pointers are kept so profilers and backtraces still work. The effect is large: a hello-world drops from ~515&nbsp;KB to ~87&nbsp;KB.

> [!note] Windows is symbol-strip only
> Full dead-code GC works on Linux and macOS. On Windows (PE/COFF) the toolchain only does the symbol-strip half, so the size win there is smaller.

That binary is **self-contained**: it doesn't need Glide installed on the target machine. Copy it to your server, run it, done. (On Linux the default build is a static musl binary, so it runs on any distro with no shared-library dependencies.)

### Build modes

| Flag | What it does |
| --- | --- |
| `--release` | Strip symbols + linker dead-code GC. The normal "ship it" mode. |
| `--tiny` | Minimal hosted build (implies `--release`). When the program never uses `spawn`/`chan`, the `main` wrapper skips scheduler init, so the whole M:N coroutine runtime + reactor get dead-stripped. A Linux hello-world goes from 42&nbsp;KB to 21&nbsp;KB. If the program *does* use concurrency, the scheduler stays in automatically — `--tiny` never breaks a working program. |
| `--no-std` (alias `--freestanding`) | Freestanding / bare-metal build: no libc, no runtime, no `main` wrapper, hosted builtins skipped. Produces a tiny (~6&nbsp;KB) x86_64 ELF for kernels and embedded targets. |

```sh
glide build --tiny           # smallest hosted binary
glide build --no-std         # freestanding kernel/embedded object
```

> [!note] `--no-std` needs a linker script and a `kmain`
> A freestanding build has no `main` wrapper, so the entry point is a function named `kmain`, and you must supply a linker script — set `linker: "linker.ld"` in `glide.glide` (path relative to the manifest root). You can also declare freestanding mode in the manifest instead of on the command line, with `kind: "kernel"` or `freestanding: true`.

### Forwarding flags to the C compiler and linker

Glide transpiles to C and links through a C compiler — your system `gcc`/`clang` by default, or the bundled `zig cc` if you installed the self-contained `--bundle` build (`GLIDE_DEBUG_CC=1` prints which backend ran). You can forward arbitrary flags to that step through three channels — **manifest < env < CLI**, where the CLI wins because it lands last and `cc` is last-flag-wins:

```sh
# CLI, repeatable:
glide build --release --cflag=-O3 --cflag=-march=native --ldflag=-lfoo
```

```sh
# environment:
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

`cflags` land **after** the default compile flags, so `-O3` overrides the built-in `-O2`; `ldflags` land at the very end, after the auto-detected libraries. This works for both hosted and freestanding builds.

A handful of shortcuts expand into `cflags` for you:

| Shortcut | Expands to |
| --- | --- |
| `--opt=N` | `-O<N>` |
| `--lto` | `-flto` |
| `--static` | `-static` |
| `--march=X` | `-march=X` |

> [!mistake] Don't pick a generic `-D` name
> A too-generic define like `--cflag=-DX=1` can collide with an identifier in the generated C and break the build. Use a unique, prefixed name — e.g. `--cflag=-DGLIDE_X=1`.

### Cross-compiling

For cross-compiling to another OS without leaving your machine:

```sh
glide build --release --target=x86_64-linux-gnu       # Linux
glide build --release --target=aarch64-apple-darwin   # macOS ARM
glide build --release --target=x86_64-windows-gnu     # Windows
```

Glide handles the cross-build — it fetches just the target's libc sysroot on first use, no separate toolchain to install. You can also set a default `target` in the manifest (used for `glide build`; `glide run` always targets the host, since it has to execute the result locally). Cross-*to*-macOS isn't supported — build those natively on a Mac.

## A realistic project layout

What an HTTP service looks like by the time it's a few thousand lines:

```text
myservice/
  glide.glide                        # name, version, deps
  glide.lock
  src/
    main.glide                       # fn main() — wires everything together
    config.glide                     # env parsing, validation
    handlers/
      health.glide
      users.glide
      posts.glide
    storage/
      pool.glide                     # connection pool
      queries.glide                  # SQL
    middleware/
      auth.glide
      logging.glide
  book/                              # this site, perhaps
  static/
  tests/
  build/                             # not committed; glide build output + deps/
    deps/                            # populated by glide fetch
      sqlite/
      redis/
      auth_jwt/
```

Inside `main.glide` you'd see:

```glide
import handlers::health::*;
import handlers::users::*;
import handlers::posts::*;
import middleware::auth::*;
import middleware::logging::*;
import sqlite::*;

fn main() -> i32 {
    // ... wire up routes, start server
    return 0;
}
```

## Recap

> [!recap]
> One file = one module, and `fn`/`struct`/`enum`/`trait` share one namespace per file. Imports are qualified-only: `import a::b::c;` grants `c::X`, and a bare name needs `::{X}` (selective) or `::*` (wildcard) — you must import a type before using it. Folders form packages; import a submodule directly to reach its items. The `glide.glide` manifest declares the package (`name`, `version`, `bin`, `deps`). `glide build --release` produces a self-contained binary (strip + dead-code GC); `--tiny` drops the coroutine runtime when unused, `--no-std` builds bare-metal; forward C flags with `--cflag=`/`--ldflag=` (or the manifest's `cflags`/`ldflags`) and cross-compile with `--target=`.

## Where to next

The manifest's `deps` are declared but not yet installed — the next chapter, [Package management](/book/10-package-management), is the CLI that pulls them from GitHub and locks them down for reproducible builds. After that, [A tour of the standard library](/book/11-standard-library) surveys the batteries Glide ships with, the APIs you'll actually call day to day.

Further on: [building an HTTP server](/book/36-http-server), [testing and benchmarks](/book/37-testing-and-benchmarks), and [FFI and escape hatches](/book/38-ffi-and-escape-hatches).
