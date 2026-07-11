<!-- desc: From zero to running your first Glide program. Install the toolchain, learn what `glide run` does under the hood, and meet the four commands you'll use every day. -->
# Getting started

> [!learn]
> What `glide` is, how to install it, and how to run your first program. The four CLI commands you'll keep typing. What "compile" means when a program doesn't have an interpreter watching it like Python does.

Glide is a small **systems language**: it compiles to a real binary you can ship to a server that doesn't have Glide installed. If you've used Python or JavaScript, Glide will feel different in one big way: there's no interpreter watching your code as it runs. Your program is translated into machine instructions once (we call that *compiling*), and then the machine instructions are what runs. That's why Glide programs can be small, fast, and don't need anything else installed to run.

The toolchain is **one binary** (`glide`) and projects are described by a **single struct** in a file called `glide.glide`. That's about it for the infrastructure — we'll get to writing code in two minutes.

## Install

On macOS and Linux, paste this into your terminal:

```sh
curl -fsSL https://glide-lang.org/install.sh | bash
```

On Windows, open PowerShell and paste this:

```powershell
irm https://glide-lang.org/install.ps1 | iex
```

Both installers fetch the **latest release automatically** — there's no version to pick. On Linux and macOS the installer drops a wrapper at `~/.local/bin/glide` (the compiler itself lives under `~/.local/share/glide`); on Windows it installs under `%LOCALAPPDATA%` and updates your `PATH`. Restart your terminal, then check:

```sh
glide version
```

You should see `glide 0.9.2` or newer. This book documents Glide 0.9.2.

> [!tip] Which build do I get?
> The default is a small (~3 MB) binary that compiles your code with the `gcc` or `clang` already on your machine. If you'd rather have a toolchain that needs *nothing* else installed, add `--bundle` (bash) or `-Bundle` (PowerShell): the self-contained build ships its own C backend and can even cross-compile with no system compiler at all. Everything in this book works the same on either.

> [!note] Same commands on every OS
> Glide is first-class on all three platforms: Linux, macOS, and Windows each build and run the full toolchain and test suite. The `run`, `build`, and `check` commands work identically on each, so nothing in this book is OS-specific unless it says so.

> [!mistake] If `glide: command not found`
> Your shell can't find the binary on `PATH`. The installer printed the export line — paste it into `~/.bashrc` (or `~/.zshrc`, or the equivalent for your shell) and restart the terminal. On Windows, log out and back in so `PATH` reloads.

## Your first program

Create a file called `hello.glide` with this content:

```glide title="hello.glide"
fn main() -> i32 {
    println!("hello, glide");
    return 0;
}
```

Now run it:

```sh
glide run hello.glide
```

You should see `hello, glide` printed. That's it — you wrote, compiled, and ran a Glide program.

Let's look at the four pieces of that snippet, because they all carry meaning you'll see in every Glide file:

- **`fn main()`** — `fn` declares a function. `main` is the name the toolchain looks for when you run a program: it's the **entry point**, the place execution starts.
- **`-> i32`** — the function returns a value of type `i32` (a 32-bit integer). For `main`, the return value becomes the program's **exit code**: `0` means success, anything else means failure. (Try `return 1;` and run the file again — `glide run` will exit with a non-zero status.)
- **`println!(...)`** — `println!` writes a line to stdout. The `!` at the end is part of the name; it tells you this is a **macro** (a feature that does compile-time text manipulation). For now just treat it as "the print function."
- **`return 0;`** — every statement ends with `;`. The `return` is mandatory — Glide doesn't infer a return value from the last expression like some languages do.

> [!try]
> Edit the string to say something else (`"hello, world!"` or your name). Run `glide run hello.glide` again. The change should appear immediately — that's the full edit-compile-run cycle.

## A real project

A single file is fine for a script, but once you're past a hundred lines you'll want a project. `glide new` scaffolds one for you:

```sh
glide new hello
cd hello
```

That creates this layout:

```text
hello/
  glide.glide        the manifest — name, version, deps, build target
  src/
    main.glide       fn main() lives here
  .gitignore
```

Now look at `glide.glide`. It's not a YAML or JSON config file — it's **Glide source code**, declaring one variable named `manifest` of type `Package`:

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

The CLI never *compiles* this file — it reads the literal fields out of it. The reason it's still Glide syntax (rather than YAML) is that you can edit it with all your normal tools (LSP completion, syntax highlight, etc.) and the structure is the same as everything else in the language.

> [!tip] Why is the manifest written in Glide?
> Most languages have a separate config language (Python has `pyproject.toml`, Node has `package.json`, Rust has `Cargo.toml`). Glide reuses its own syntax: one fewer language to learn, and the same editor support you already have for `.glide` files works on the manifest too.

From inside the project directory, the commands don't need a file argument — they pick up `bin: "src/main.glide"` from the manifest:

```sh
glide run       # compiles + runs src/main.glide
glide build     # compiles to ./build/hello.exe (or ./build/hello on Linux/macOS)
glide check     # type-checks without compiling — fast feedback for your editor
```

## The four commands you'll use every day

Every CLI has dozens of options. These four cover most of an actual day of writing Glide:

- **`glide run`** — compile and execute. The default while writing code. Pass a file path (`glide run foo.glide`) for one-offs, or just `glide run` inside a project.
- **`glide build`** — compile and stop. By default the binary is **fully static** (musl on Linux), so it runs on any machine of that OS/arch with no shared libraries to ship; `--dynamic` opts back out. Pass `--release` for the optimized production build (it strips the binary and lets the linker drop unused code). Pass `--target=x86_64-linux-musl` (or `aarch64-apple-darwin`, or `x86_64-windows-gnu`) to cross-compile for another OS without leaving your machine — the target's C library is fetched once on first use. There are further build modes too — `--tiny` for a minimal hosted binary, `--no-std` for freestanding/kernel builds — and you can forward flags straight to the C compiler (e.g. `--opt=3`, `--cflag=-march=native`).
- **`glide check`** — type-check only, no machine code generated. Used by editors and CI. Fast: it can tell you about a type mismatch in milliseconds.
- **`glide new <name>`** — scaffold a fresh project. Use `glide new <name> --lib` if you're starting a library others will depend on.

Two more you'll meet in [Package management](/book/10-package-management):

- **`glide add <user/repo>`** — add an external dependency to `glide.glide` (there's a longer `glide add <name> <git-url> <rev>` form too).
- **`glide fetch`** — download the dependencies declared in the manifest into `build/deps/`.

## What just happened under the hood

When you ran `glide run hello.glide`, the toolchain went through five stages:

1. **Parse** — read the text into a tree (an AST) that represents the program's structure.
2. **Type-check** — verify every variable is used at the type it was declared, every function gets the right argument types, and every value lives long enough. This is where most beginner mistakes are caught — at compile time, before the program ever runs.
3. **Emit C** — translate the AST into C source code.
4. **Compile C** — invoke a C compiler: the `cc` / `clang` on your machine by default, or the backend baked into a `--bundle` install.
5. **Run** — execute the resulting binary.

You can stop at any step. `glide check` halts after step 2. `glide emit hello.glide` prints the generated C to stdout if you want to peek. The end-product binary is just a regular native executable — strip it, ship it, run it on a server without Glide installed.

> [!note] Coming from Python or JavaScript?
> Python and JavaScript skip steps 3-4: the interpreter reads your source and runs it directly each time. That's why a Python typo in a function you never call doesn't fail until the function is called. In Glide, step 2 (type-check) catches a lot more bugs **before the program runs**, in exchange for a slower edit cycle. We try to keep that cycle in single-digit seconds.

## Where to next

You've got a working toolchain and a first program. The rest of the book builds the language up from this point:

- The next chapter ([Types and bindings](/book/02-types-and-bindings)) is about the values you can store: integers and floats by width, strings, structs, vectors, hashmaps. It's where you'll see Glide's static type system show up for real.
- After that, [Functions and control flow](/book/03-functions-and-control-flow) covers `if` / `match` / `for` and how blocks return values.

> [!recap]
> `glide` is a single binary. `glide run file.glide` compiles and runs. Real projects live in a directory with a `glide.glide` manifest. The four daily commands are `run`, `build`, `check`, `new`. Type-checking happens at compile time, which catches more bugs upfront than Python does.
