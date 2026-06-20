<!-- desc: Split your code across files, organize it into a project, pull in libraries from GitHub, and ship a real binary. The whole story of how a Glide codebase grows. -->
# Modules and packages

> [!learn]
> How to split a project across files (modules). How `import` finds them. How the `glide.glide` manifest declares your package. How to depend on a library from GitHub. How `glide_modules/` works. And finally — how to build a release binary and ship it.

Up until now every example has been one file. Real codebases grow past that fast. This chapter is everything you need to organize Glide code in any size from "small CLI" to "service with five libraries."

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

## Different ways to import

```glide
// Import everything pub from a module:
import storage::sqlite::*;

// Import the module under its short name, call things qualified:
import storage::sqlite;        // then: sqlite::open("data.db")

// Import just one thing by name:
import storage::sqlite::{open};
```

The `*` form is the most common. The qualified-name form is nice for resolving collisions when two modules define the same name.

> [!note] Qualified type names
> A module-qualified name like `http::HttpResponse`, `foo::Bar`, or `storage::sqlite::Db` works in *every* type position, not just for values and function calls: return types, value/pointer/borrow parameters, struct fields, `Vector<...>` element types, `?T`/`!T` wrappers, casts, and `match` arms. It resolves to the same bare global type as the unqualified name — `http::HttpResponse` is just the global type `HttpResponse` reached through a module path.
>
> ```glide
> struct Page {
>     resp: http::HttpResponse,            // qualified type as a field
> }
>
> fn paint(c: foo::Color) -> i32 {         // qualified type as a param
>     match c {
>         foo::Color::Red => return 1,     // qualified type in a match arm
>         _ => return 0,
>     }
> }
> // result: compiles — foo::Color is the same type as Color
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

A few optional fields control the build (covered in detail under [Building for production](#building-for-production)):

- **`target`** — a default cross-compile triple for `glide build`, e.g. `"x86_64-linux-gnu"`.
- **`cflags`** / **`ldflags`** — `vec_of(...)` lists of flags forwarded to the C compiler / linker.
- **`freestanding`** (or `kind: "kernel"`) — build in bare-metal / kernel mode (no libc, no runtime).
- **`linker`** — a linker script (e.g. `"linker.ld"`), required for a freestanding build.

> [!mistake] Dependency names must be valid identifiers
> You import a dependency *by its name* (`import discord_lib::*;`), and `import` paths follow identifier rules — letters, digits, and underscores, **no hyphens**. So name a dep `discord_lib`, not `discord-lib`, even if the GitHub repo URL uses a hyphen. `import discord-lib::*;` is a parse error.

## Adding a dependency

You can edit `glide.glide` by hand, or use the CLI:

```sh
glide add discord_lib github.com/you/discord-lib v0.1.0
```

That appends the dep to your manifest. Then download it:

```sh
glide fetch
```

`glide fetch` pulls each dep into a content-addressed cache (`~/.glide/cache/<sha256>`) and creates a symlink at `glide_modules/<dep-name>` pointing to it. You commit your `glide.glide` and `glide.lock` to git; you do **not** commit `glide_modules/` (the install script regenerates it).

Use the dependency by importing its package name:

```glide
import discord_lib::*;
// or, if its symbols live in submodules:
import discord_lib::gateway::*;
import discord_lib::rest::*;
```

> [!tip] Use a path dep while developing your own library
> If you're writing a library used by another local project, replace the `Dep::git(...)` with `Dep::path("my_lib", "../my-lib")` during development. You skip the commit-tag-fetch cycle and edits to the lib show up immediately.

## Publishing a library

Want others to depend on your code? Three steps:

1. **Structure**: create the directory with this layout (use `glide new mylib --lib`):

```text
mylib/
  glide.glide        # name: "mylib", bin: ""
  src/
    mylib.glide      # entry point — same name as the package
    # ... more files here, importable as mylib::other_file
```

The entry-file's name **has to match the package name**. That's how `import mylib;` finds the right file.

2. **Publish**: push to GitHub and **tag** a version:

```sh
git tag v0.1.0
git push origin v0.1.0
```

3. **Consume**: anyone can now add your library:

```sh
glide add mylib github.com/you/mylib v0.1.0
glide fetch
```

> [!note] No central registry (yet)
> Unlike `npm` or `pip` or `crates.io`, Glide doesn't have a package registry. Dependencies are pulled directly from git URLs. That's intentional for now (no central point of failure, no naming squabble) — a registry may show up later as the ecosystem grows.

## Building for production

When you're ready to ship, `glide build --release` makes the optimized binary:

```sh
glide build --release
# → ./build/myapp (or myapp.exe on Windows)
```

`--release` strips symbols and runs **linker dead-code GC** — the compiler emits each function and data item in its own section (`-ffunction-sections -fdata-sections`) and the linker drops everything unreachable (`--gc-sections`, or `-dead_strip` on macOS). Frame pointers are kept so profilers and backtraces still work. The effect is large: a hello-world drops from ~515&nbsp;KB to ~87&nbsp;KB.

> [!note] Windows is symbol-strip only
> Full dead-code GC works on Linux and macOS. On Windows (PE/COFF) the toolchain only does the symbol-strip half, so the size win there is smaller.

That binary is **self-contained**: it doesn't need Glide installed on the target machine. Copy it to your server, run it, done.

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

Glide transpiles to C and links through the bundled `zig cc` (clang under the hood), falling back to a system `gcc`/`clang`. You can forward arbitrary flags to that step through three channels — **manifest < env < CLI**, where the CLI wins because it lands last and `cc` is last-flag-wins:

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

The bundled `zig cc` handles the cross-build — no separate toolchain to install. You can also set a default `target` in the manifest (used for `glide build`; `glide run` always targets the host, since it has to execute the result locally).

## Reading the dep tree

`glide.lock` tracks the exact revision (commit SHA + content hash) of each dependency you've fetched, so a fresh clone resolves to the same code. Commit it to git just like `package-lock.json` or `Cargo.lock`.

Inspect what's actually pulled in:

```sh
ls glide_modules/         # top-level deps
ls glide_modules/<dep>    # source of one dep
```

`glide_modules/` is a flat list of symlinks into the content-addressed cache. Two projects depending on the same revision of the same library share one underlying copy on disk.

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
  glide_modules/                     # not committed; populated by glide fetch
    sqlite/
    redis/
    auth_jwt/
  build/                             # not committed; output of glide build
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
> One file = one module. `import path::to::module::*` brings in its `pub` items. The `glide.glide` manifest declares the package and its deps. `glide add` + `glide fetch` install dependencies into `glide_modules/`. Publish a library by pushing to GitHub and tagging a version — no registry. `glide build --release` produces a self-contained binary (strip + dead-code GC); `--tiny` drops the coroutine runtime when unused, `--no-std` builds bare-metal. Forward C flags with `--cflag=`/`--ldflag=` (or the manifest's `cflags`/`ldflags`), and pass `--target=...` to cross-compile.

## Where to next

That's the core language and its tooling. The remaining chapters put it to work: the next one — [A tour of the standard library](/book/09-standard-library) — surveys the batteries Glide ships with, the APIs you'll actually call day to day.

After that: [building an HTTP server](/book/31-http-server), [testing and benchmarks](/book/32-testing-and-benchmarks), and [FFI and escape hatches](/book/33-ffi-and-escape-hatches).
