<!-- desc: When you need to reach below Glide: declare C functions with extern, drop verbatim C with c_raw!, branch per-platform with @cfg, and go all the way down with inline asm! and naked functions. -->
# FFI and escape hatches

> [!learn]
> How to call C from Glide (`extern fn`), how to embed raw C — headers, helpers, whole functions — with `c_raw!`, how to write per-platform code with `@cfg`, and the deepest hatches: inline `asm!` and `naked` functions. Plus the one rule that governs all of them: past this door, the checker can't protect you.

Glide compiles to C and links against libc, which means the entire C world is one declaration away. Most programs never need this chapter. But when you have to call a system API the stdlib doesn't wrap yet, pull in a C library, or hand-write a hot instruction sequence, Glide gives you a graded set of escape hatches — from "borrow a libc function" all the way down to raw assembly.

## Calling a C function: `extern fn`

`extern fn` declares a function that the C runtime or libc provides. No body — just the signature, so the typer knows how to call it and the linker resolves the symbol:

```glide
extern fn printf(fmt: string, ...) -> i32;     // C-style variadic with `...`
extern fn malloc(n: usize) -> *void;
extern fn free(p: *void);

fn main() -> i32 {
    printf("hex: %08x\n", 255);      // hex: 000000ff
    return 0;
}
```

(`malloc`, `free`, `calloc`, `printf` are already provided by the prelude — you don't need to re-declare them. They're shown here because they're the canonical example of an `extern` signature.)

> [!mistake] `extern` signatures aren't checked against C
> The compiler trusts your declaration. If you say `printf` returns `i32` but pass format specifiers that don't match the arguments, that's undefined behaviour at the C level — Glide can't see inside the C function to validate it. Match the real C prototype exactly.

### Opaque C handles: `extern type`

Many C APIs hand you a pointer to a struct whose layout you never touch — a `FILE*`, a library context, an OS handle. Declare the type as opaque with `extern type` and pass it around behind a pointer:

```glide
extern type FILE;                                  // opaque — Glide never sees its fields
extern fn fopen(path: *u8, mode: *u8) -> *FILE;
extern fn fclose(f: *FILE) -> i32;
```

Glide registers the name but never learns its size, so an opaque `extern type` can only be used **behind a pointer** (`*FILE`). Ask for one by value and you get an `opaque-extern-type` error, because the compiler can't lay out something it can't measure.

## Embedding C: `c_raw!`

When you need more than a single function — a header, a static helper, platform glue — `c_raw!` drops **verbatim C** straight into the generated output. At the top level it's where you `#include` and define helpers:

```glide
c_raw! {
    #include <math.h>
    static double glide_hypot(double a, double b) {
        return sqrt(a * a + b * b);
    }
}

extern fn glide_hypot(a: f64, b: f64) -> f64;   // expose the helper to Glide

fn main() -> i32 {
    println!(glide_hypot(3.0, 4.0));     // 5
    return 0;
}
```

The pattern is two halves: `c_raw!` defines the C, and an `extern fn` gives it a Glide-visible signature. Any header you `#include` before its first use is available to later emitted code.

`c_raw!` also works **inside a function body** for a quick one-off — values from the surrounding scope are in scope in the C:

```glide
fn flush_stdout() {
    c_raw! {
        fflush(stdout);
    }
}
```

## Per-platform code: `@cfg`

Systems code often needs to branch on the OS. `@cfg("windows")` / `@cfg("posix")` gates a declaration so only the matching target compiles it. Define the same function twice, once per platform:

```glide
@cfg("windows") fn os_name() -> string { return "windows"; }
@cfg("posix")   fn os_name() -> string { return "posix"; }

fn main() -> i32 {
    println!(os_name());
    return 0;
}
```

`@cfg` also gates a single statement or a `{ ... }` block *inside* a function, so a function can keep one body and branch only the target-specific parts:

```glide
fn describe_os() -> string {
    let mut name: string = "unknown";
    @cfg("windows") { name = "windows"; }
    @cfg("posix")   { name = "posix"; }
    return name;
}
```

Each gated piece emits its own `#ifdef` in the generated C, so the non-matching branch never reaches the C compiler.

## Inline assembly: `asm!`

For the rare hot path where you want exact instructions, `asm!` maps to GCC's inline-assembly syntax: instruction strings, then optional output, input, and clobber lists separated by `:`.

```glide
fn read_tsc() -> u64 {
    let mut lo: u32 = 0;
    let mut hi: u32 = 0;
    asm! volatile { "rdtsc" : "=a"(lo), "=d"(hi) }
    return ((hi as u64) << 32) | (lo as u64);
}
```

The `volatile` marker tells the compiler not to reorder or eliminate the block even though it looks like its outputs aren't otherwise used. Any binding an output operand writes into (`lo`, `hi` here) must be declared `let mut` — the checker treats an asm write like any other mutation. The simplest form is just an instruction: `asm! { "nop" }`.

## The deepest hatch: `naked fn`

A `naked` function is emitted with no prologue or epilogue — no automatic stack frame, no register save/restore. Its body must be **only** `asm!` blocks, because you're assembling the entire calling convention by hand:

```glide
@cfg("posix")
naked fn add_raw(a: i32, b: i32) -> i32 {
    asm! { "lea (%rdi,%rsi,1), %eax" }
    asm! { "ret" }
}
```

This is as low as the language goes. You'll almost never need it — it exists for the handful of cases (custom trampolines, syscall stubs, instrumentation) where even a normal `asm!` block's generated frame is one instruction too many.

## Forwarding flags to the C compiler: `--cflag` / `--ldflag`

Because Glide transpiles to C and links with a real C compiler — the host `gcc`/`clang` by default, or the bundled zig backend in a `--bundle` install — every flag those tools understand is an escape hatch too. (`GLIDE_DEBUG_CC=1` prints which backend a build actually invokes.) `glide build` forwards arbitrary flags through three channels:

```bash
# CLI — repeatable; lands last so it wins
glide build app.glide --cflag=-O3 --cflag=-march=native --ldflag=-lfoo

# environment
GLIDE_CFLAGS="-O3 -march=native" GLIDE_LDFLAGS="-lfoo" glide build app.glide
```

In the manifest (`glide.glide`):

```glide
cflags:  vec_of("-O3", "-march=native"),
ldflags: vec_of("-lfoo"),
```

The precedence is **manifest < env < CLI** — the CLI wins because its flags land last, and `cc` is last-flag-wins. `cflags` are emitted right after Glide's default compile flags (so a `--cflag=-O3` overrides the default `-O2`), and `ldflags` go at the very end, after every auto-detected `-L`/`-l`. For the common knobs there are shortcuts that expand into `cflags`:

| Shortcut | Expands to |
| --- | --- |
| `--opt=N` | `-O<N>` |
| `--lto` | `-flto` |
| `--static` | `-static` |
| `--march=X` | `-march=X` |

> [!mistake] Don't `-D` a name that collides with generated C
> A too-generic define like `--cflag=-DX=1` can clash with an identifier in the C that Glide emits and break the build in a confusing way. Use a unique, prefixed name — `--cflag=-DGLIDE_X=1` — so it can't collide.

## Bare metal: freestanding / `--no-std`

The deepest *build* hatch drops libc, the runtime, and the `main` wrapper entirely. `glide build --no-std` (alias `--freestanding`) produces a freestanding x86_64 ELF — no `main`, no scheduler, no hosted builtins — for kernels and bare-metal targets. A "hello kernel" lands around 6 KB.

A freestanding build needs two things you supply yourself: a **linker script** and an entry function named **`kmain`**. The linker script goes in the manifest under `linker:`, and you can declare the freestanding mode there too instead of passing `--no-std`:

```glide
// glide.glide
let manifest: Package = Package {
    name:   "mykernel",
    kind:   "kernel",        // or: freestanding: true
    linker: "linker.ld",     // required — owns the layout and entry point
};
```

```glide
// the entry point: no `main`, the linker enters at `kmain`
fn kmain() {
    // your kernel here — talk to hardware via c_raw!/asm!
}
```

Under the hood the link is `-ffreestanding -nostdlib -static` against your linker script, with the entry set to `kmain`. Everything in this chapter — `c_raw!`, `@cfg`, `asm!`, `naked fn`, and `--cflag`/`--ldflag` — works in a freestanding build; in fact you'll lean on them heavily, because the stdlib's hosted half (anything touching libc or the runtime) isn't compiled in. One ergonomic difference: a top-level `let` is a mutable global in freestanding mode, since a kernel needs global state with no heap to lean on.

> [!note] `--release` and `--tiny` for hosted builds
> Two related size knobs apply to ordinary (hosted) builds. `--release` strips symbols and turns on linker dead-code GC (`--gc-sections`); a hello world drops from ~515 KB to ~87 KB. `--tiny` implies `--release` and, when your program never touches `spawn`/`chan`, skips scheduler init so the whole M:N coroutine runtime and reactor get dead-stripped (a Linux hello world goes 42 KB → 21 KB); if the program *does* use concurrency the scheduler is kept automatically. The dead-code GC is fully effective on Linux/macOS; on Windows (PE/COFF) only the symbol strip applies.

## The rule for all of these

> [!mistake] Past the escape hatch, you own the safety
> The borrow checker, the ownership analysis, the `!T` discipline — none of it follows you into `extern`, `c_raw!`, or `asm!`. A C function can return a dangling pointer; raw C can double-free; assembly can clobber a register Glide assumed was preserved, and the compiler won't warn you. Keep the unsafe surface **small**: wrap each escape hatch in a normal Glide function with a checked signature, and let the rest of your program talk to that wrapper. The goal is one audited boundary, not unsafe code sprinkled everywhere.

## Recap

> [!recap]
> `extern fn name(args) -> T;` declares a C function for Glide to call (variadic with `...`). `c_raw! { ... }` drops verbatim C — `#include`s and helpers at the top level, quick snippets inside a function. `@cfg("windows")` / `@cfg("posix")` gate a declaration, statement, or block per platform. `asm! [volatile] { "instr" : outs : ins : clobbers }` is inline assembly; a `naked fn` (body all `asm!`) removes the prologue entirely. At build level: `--cflag=X` / `--ldflag=X` (or `cflags`/`ldflags` in the manifest, or `GLIDE_CFLAGS`/`GLIDE_LDFLAGS`) forward flags to the C compiler/linker, with shortcuts `--opt=N` / `--lto` / `--static` / `--march=X`; `--no-std` (alias `--freestanding`, or `kind: "kernel"` in the manifest) drops libc, the runtime, and `main` for a bare-metal ELF entered at `kmain` via a `linker:` script. None of these are checked — keep the unsafe surface small and wrap it behind a safe Glide signature.

## Where to next

That's the book — from `glide run hello.glide` to calling assembly. You've seen the whole language and its library: types, control flow, errors, memory, traits, generics, concurrency, packaging, the stdlib, HTTP services, testing, and FFI.

From here:

- **The [Standard library chapters](/book/12-prelude)** — every public function, module by module, with examples.
- **The [examples](/examples)** — larger programs that put the pieces together.

Go build something real with it.
