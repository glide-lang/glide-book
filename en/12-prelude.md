<!-- desc: The always-in-scope prelude — printing, formatting, raw heap allocation, channels, CLI args, scheduler helpers, diagnostic macros, memory introspection, and the Pair<K,V> type. -->

# Prelude & built-ins

Every Glide program starts with a handful of names already in scope. These are the *prelude*: the `println!` family of macros (including `dbg!`), the result/option constructors (`ok`/`err`/`some`/`none`), the [`Vector`](/book/14-vectors) type with its `vec_of!` builder, the raw heap primitives (`malloc`/`calloc`/`free`/`sizeof`), channel construction, CLI-argument accessors, the cooperative scheduler hooks, the panic/assert macros, process memory introspection, the operator marker traits (`Display`/`Eq`/`Ord`/`Add`/…), and the generic [`Pair<K, V>`](#pair-k-v) type. None of it needs an `import`.

Two flavours of built-in live here, and the distinction matters:

- **Codegen built-ins** — declared as `extern fn` / `macro` stubs whose bodies the compiler lowers directly to C at each call site (no Glide-level implementation). `malloc`, `make_chan`, `args_at`, `printf`, `sleep_ms`, etc. The stub exists only so hover/goto/completion resolve and so the typer doesn't flag the implicit runtime call.
- **Macros** — `println!`, `print!`, `format!`, `dbg!`, `vec_of!`, `panic!`, `assert!`, `todo!`, `unimplemented!`, `unreachable!`. These expand at compile time; the diagnostic macros lower to a single `__glide_panic(msg, file, line)` call carrying the source location.
- **Constructor builtins** — `ok(v)` / `err(msg)` build a result `!T`; `some(v)` / `none()` build an option `?T`. They lower directly to the result/option value at each call site — note that all four take parentheses, `none()` included.

A couple of items (`mem_rss_mb`, `mem_rss_bytes`, `Pair::new`) are ordinary `pub fn`s with real Glide bodies — thin wrappers over the codegen-emitted runtime symbols.

The higher-level prelude names each have a dedicated chapter — [errors as values](/book/04-errors-as-values) for `?T`/`!T`, [vectors](/book/14-vectors) for `Vector`/`vec_of!`, and [structs, enums, traits, generics](/book/07-structs-enums-traits-generics) for the marker traits. This chapter documents the always-in-scope surface itself; the sections below give the essentials.

## Import

No import needed — these are always in scope.

## Public surface at a glance

| Item | Kind | Signature |
| --- | --- | --- |
| `println!` | macro | `macro println!($($arg:expr),*)` |
| `print!` | macro | `macro print!($($arg:expr),*)` |
| `format!` | macro | `macro format!($($arg:expr),*)` |
| `dbg!` | macro | `macro dbg!($e:expr)` |
| `vec_of!` | macro | `macro vec_of!($($arg:expr),*)` |
| `ok` / `err` | constructor builtin | `ok(v) -> !T` / `err(msg) -> !T` |
| `some` / `none` | constructor builtin | `some(v) -> ?T` / `none() -> ?T` |
| `Vector<T>` | builtin type | `struct Vector<T>` (see [ch 14](/book/14-vectors)) |
| `Display`/`Eq`/`Ord`/`Add`/… | marker traits | operator/format overloading traits |
| `printf` | codegen `extern fn` | `extern fn printf(fmt: string, ...) -> i32` |
| `make_chan` | codegen `extern fn` | `extern fn make_chan(cap: i32)` |
| `malloc` | codegen `extern fn` | `extern fn malloc(n: usize) -> *void` |
| `calloc` | codegen `extern fn` | `extern fn calloc(count: usize, size: usize) -> *void` |
| `free` | codegen `extern fn` | `extern fn free(p: *void)` |
| `sizeof` | built-in operator | `sizeof(T) -> usize` |
| `args_count` | codegen `extern fn` | `extern fn args_count() -> i32` |
| `args_at` | codegen `extern fn` | `extern fn args_at(i: i32) -> string` |
| `yield_now` | codegen `extern fn` | `extern fn yield_now()` |
| `sleep_ms` | codegen `extern fn` | `extern fn sleep_ms(ms: i32)` |
| `panic!` | macro | `panic!(msg)` |
| `assert!` | macro | `assert!(cond)` |
| `todo!` | macro | `todo!(...)` |
| `unimplemented!` | macro | `unimplemented!()` |
| `unreachable!` | macro | `unreachable!()` |
| `mem_rss_mb` | `pub fn` | `pub fn mem_rss_mb() -> i32` |
| `mem_rss_bytes` | `pub fn` | `pub fn mem_rss_bytes() -> i64` |
| `Pair<K, V>` | `pub struct` | `struct Pair<K, V> { pub first: K, pub second: V }` |
| `Pair::new` | `pub fn` | `pub fn new(first: K, second: V) -> *Pair<K, V>` |
| `__glide_panic` | `pub extern fn` | `extern fn __glide_panic(msg: string, file: string, line: i32)` |

The `__glide_palloc*` / `__glide_proc_rss_*` symbols are also `pub extern fn` but are internal runtime plumbing — see [Internal runtime symbols](#internal-runtime-symbols).

## Printing & formatting

All four are variadic. `println!`/`print!`/`format!` are **macros**; `printf` is a codegen `extern fn` that forwards to libc.

| Item | Signature | Description |
| --- | --- | --- |
| `println!` | `macro println!($($arg:expr),*)` | Print every argument space-separated, then a newline. Format spec inferred per arg. |
| `print!` | `macro print!($($arg:expr),*)` | Same as `println!` but no trailing newline. |
| `format!` | `macro format!($($arg:expr),*)` | Interpolate `{}` placeholders in the literal first arg with the rest; returns a heap `string`. |
| `printf` | `extern fn printf(fmt: string, ...) -> i32` | Raw libc `printf` — C format specifiers, no Glide-side validation. Returns the byte count written. |

### `println!` / `print!`

Arguments are space-separated and the format spec is inferred from each argument's type, so most values print without manual formatting. They accept zero or more args of mixed types (strings, `i32`/`i64`, floats, bools, and anything with a printable representation).

```glide
fn main() -> i32 {
    let name: string = "ada";
    let age: i32 = 36;
    println!("name:", name, "age:", age);   // name: ada age: 36

    // print! composes one logical line out of several calls
    print!("loading");
    for let i: i32 = 0; i < 3; i++ {
        print!(".");
    }
    println!(" done");                        // loading... done

    // mixed bool + float args
    println!("flag:", age > 30, "ratio:", 3.5);  // flag: true ratio: 3.5
    return 0;
}
```

> [!note]
> `println!()` with no arguments prints just a newline. Arguments are joined by exactly one space — there is no separator control, so build the exact string with `format!` if you need something else.

### `format!`

Builds a `string` by interpolating `{}` placeholders in the **literal first argument** with the remaining arguments. Each `{}` consumes one extra argument; the result is heap-allocated and owned by the caller. The format spec for each `{}` is inferred from its argument's type, exactly like `println!`.

```glide
fn main() -> i32 {
    let n: i32 = 7;
    let s: string = format!("count: {}, double: {}", n, n * 2);
    println!(s);                              // count: 7, double: 14

    // the result is a normal string — store it, pass it, nest it
    let inner: string = format!("[{}]", n);
    let outer: string = format!("wrapped {}", inner);
    println!(outer);                          // wrapped [7]
    return 0;
}
```

Any string literal containing `${expr}` is lowered to a `format!` call automatically, so these two are equivalent:

```glide
let a: string = format!("count: {}, double: {}", n, n * 2);
let b: string = "count: ${n}, double: ${n * 2}";
```

> [!note]
> The `string` returned by `format!` is a normal owned `string` — it drops itself when its binding leaves scope, and ephemeral results (a `format!` passed straight into another call) are reclaimed by the compiler at zero cost. You never `free` it by hand. See the [memory model](/book/05-memory-model) for how auto-drop tracks strings.

> [!tip]
> Prefer `${expr}` interpolation for readability and `format!("{}", …)` when you want the placeholders and the values visually separated (e.g. building a template once and filling it).

### `printf`

The escape hatch for genuine C `printf` behaviour — width, precision, hex, scientific notation. It returns the number of bytes written (the libc return value). Most code should prefer `print!`/`println!`, which pick the format spec for you.

```glide
fn main() -> i32 {
    printf("hex: %08x\n", 255);              // hex: 000000ff
    printf("pi ~= %.4f\n", 3.14159);         // pi ~= 3.1416
    printf("%-10s | %5d\n", "items", 42);    // items      |    42
    printf("%d + %d = %d\n", 2, 3, 5);       // 2 + 3 = 5

    let written: i32 = printf("%s\n", "hi"); // hi
    println!("wrote", written, "bytes");     // wrote 3 bytes
    return 0;
}
```

> [!mistake]
> Mismatched specifiers vs argument types are **undefined behaviour** at the C level — Glide does not validate the format string. `printf("%d\n", "oops")` compiles but is UB. Use `println!`/`format!` unless you specifically need C format flags.

### `dbg!`

The debugging counterpart of `println!`. `dbg!(expr)` evaluates `expr`, prints `[dbg file:line] = value` to **stderr**, and **returns the value unchanged** — so you can wrap any sub-expression without restructuring the code. Unlike `println!` (which stays compact), `dbg!` **pretty-prints** structs across multiple lines.

```glide
struct Config {
    host: string,
    port: i32,
    tls: bool,
}

fn main() -> i32 {
    let n: i32 = 7;

    // dbg! returns its argument, so it drops into an expression
    let doubled: i32 = dbg!(n) * 2;          // [dbg …:… ] = 7
    println!("doubled:", doubled);            // doubled: 14

    let c: *Config = Config { host: "localhost", port: 8080, tls: true };
    println!(c);                              // Config { host: "localhost", port: 8080, tls: true }
    dbg!(c);                                  // pretty, one field per line:
    // [dbg …:… ] = Config {
    //   host: "localhost",
    //   port: 8080,
    //   tls: true
    // }
    return 0;
}
```

> [!tip]
> Because `dbg!` writes to stderr and returns its input, it leaves the program's stdout and control flow untouched — drop it in, read the trace, delete it. `println!`/`print!`/`format!` write to stdout.

## Result & Option constructors

`!T` is a **result** (a value or an error message) and `?T` is an **option** (a value or nothing). Four prelude builtins construct them — all take parentheses:

| Constructor | Builds | Meaning |
| --- | --- | --- |
| `ok(v)` | `!T` | success carrying `v` |
| `err(msg)` | `!T` | failure carrying the `string` `msg` |
| `some(v)` | `?T` | present value `v` |
| `none()` | `?T` | absent value |

Inspect and unwrap them with **methods** — `.is_ok()`/`.is_err()`, `.is_some()`/`.is_none()`, `.unwrap()`, `.unwrap_err()`, `.unwrap_or(x)`, `.expect(msg)`, `.map(f)`, `.and_then(f)`, `.ok_or(msg)`, `.filter(pred)`. Propagate a failure with the `?` postfix and supply a default with `??`.

```glide
fn find(k: i32) -> ?i32 {
    if k > 0 {
        return some(k * 2);
    }
    return none();
}

fn parse(s: string) -> !i32 {
    if s.eq("") {
        return err("empty");
    }
    return ok(42);
}

fn main() -> i32 {
    let o: ?i32 = find(3);
    println!("is_some:", o.is_some());                 // is_some: true
    println!("unwrap:", o.unwrap());                   // unwrap: 6
    println!("unwrap_or:", find(-1).unwrap_or(99));    // unwrap_or: 99

    // map / and_then / filter take an anonymous fn
    let m: ?i32 = find(3).map(fn(x: i32) -> i32 { return x + 1; });
    println!("map:", m.unwrap());                      // map: 7

    let r: !i32 = parse("data");
    println!("is_ok:", r.is_ok(), "value:", r.unwrap());  // is_ok: true value: 42
    let e: !i32 = parse("");
    println!("error:", e.unwrap_err());                // error: empty
    return 0;
}
```

> [!mistake]
> The old `.ok` / `.err` / `.val` **fields are deprecated** — go through the methods above. And `.unwrap()` now **panics** (prints the failure and aborts) when the value isn't there, so reach for it only after an `.is_ok()`/`.is_some()` check, or use `.unwrap_or(x)` / `??` for a fallback.

The full method family, `?`/`??` propagation, and the `?!T` option-result shape live in [errors as values](/book/04-errors-as-values).

## Building a `Vector`: `vec_of!`

`Vector<T>` is the growable array, always in scope. `vec_of!(a, b, c)` is a prelude builtin that allocates a `*Vector<T>` and fills it — the element type `T` is inferred from the first argument, and every element must share it.

```glide
fn main() -> i32 {
    let nums: *Vector<i32> = vec_of!(10, 20, 30);
    println!("len:", nums.len(), "first:", nums.get(0));   // len: 3 first: 10

    let names = vec_of!("alice", "bob");                   // *Vector<string>
    println!("name0:", names.get(0));                      // name0: alice
    return 0;
}
```

> [!note]
> `vec_of!` is only for building a `Vector` from known values. The full API — `push`/`get`/`len`/iteration/sorting — and the memory model for owned vectors are covered in [vectors](/book/14-vectors).

## Channels

### `make_chan`

```glide
extern fn make_chan(cap: i32);
```

Constructs a typed channel. The element type is inferred from the `let` annotation; `cap` is the number of pending sends the channel can buffer before `send` blocks. Channels are bounded MPMC queues built on a Vyukov ring with cache-padded cells, a 256-iter pause-spin slow path, and conditional cv signalling — lock-free in the fast path, no syscall when there are no waiters. Operate with `c.send(x)`, `c.recv()`, `c.close()`, or drain with `while let v = c.recv() { … }`.

```glide
fn main() -> i32 {
    let c: chan<i32> = make_chan(8);
    c.send(1);
    c.send(2);
    c.send(3);
    c.close();
    while let v = c.recv() {
        println!("got", v);                  // got 1 / got 2 / got 3
    }
    return 0;
}
```

A producer running on another task feeds the channel; the consumer drains until `close()`:

```glide
struct Job {
    n: i32,
}

fn produce(c: chan<*Job>) {
    for let i: i32 = 0; i < 3; i++ {
        let j: *Job = malloc(sizeof(Job)) as *Job;
        j.n = i;
        c.send(j);
    }
    c.close();
}

fn main() -> i32 {
    let c: chan<*Job> = make_chan(4);
    spawn produce(c);
    while let j = c.recv() {
        println!("job", j.n);                // job 0 / job 1 / job 2
        free(j as *void);
    }
    return 0;
}
```

> [!tip]
> For large or owning structures shared across threads, use a pointer element type (`chan<*Vector<i32>>`, `chan<*Job>`) so the payload isn't copied on every send/recv — and the consumer can `free` it after use.

> [!note]
> `recv()` returns the element type `T` (not `?T`). The `while let v = c.recv() {}` loop terminates when the channel is **closed and drained** — call `c.close()` from the producer or the loop never ends.

## Raw heap allocation

These are libc escape hatches lowered directly by codegen. Pair every allocation with a matching `free` (or wrap it in `defer free(p as *void);`).

| Item | Signature | Description |
| --- | --- | --- |
| `malloc` | `extern fn malloc(n: usize) -> *void` | Allocate `n` uninitialised bytes. `null` on OOM. |
| `calloc` | `extern fn calloc(count: usize, size: usize) -> *void` | Allocate `count * size` bytes, zero-initialised. |
| `free` | `extern fn free(p: *void)` | Release a `malloc`/`calloc` pointer. `null` is a no-op; double-free is UB. |
| `sizeof` | built-in operator | Byte size of a type, e.g. `sizeof(Item)`, `sizeof(Pair<i32, i32>)`. |

### The cast/free idiom

`malloc`/`calloc` return `*void`. The canonical pattern is: size the allocation with `sizeof(T)`, cast the result to `*T`, work with it, then cast back to `*void` for `free`.

```glide
struct Item {
    id: i32,
    score: i32,
}

fn main() -> i32 {
    // single object: malloc(sizeof(T)) as *T
    let one: *Item = malloc(sizeof(Item)) as *Item;
    one.id = 5;
    one.score = 99;
    println!("item", one.id, one.score);     // item 5 99
    free(one as *void);

    // zeroed array: calloc(count, size) — fields start at 0
    let arr: *Item = calloc(10, sizeof(Item)) as *Item;
    arr.id = 1;
    println!("zeroed score:", arr.id, arr.score);  // zeroed score: 1 0
    free(arr as *void);

    // raw byte buffer + defer-free so it can't leak on early return
    let buf: *u8 = malloc(64) as *u8;
    defer free(buf as *void);

    // sizeof works on generic instantiations too
    let pr: *Pair<i32, i32> = malloc(sizeof(Pair<i32, i32>)) as *Pair<i32, i32>;
    println!("sizeof Item =", sizeof(Item));                 // sizeof Item = 0x8
    println!("sizeof Pair<i32,i32> =", sizeof(Pair<i32, i32>));  // ... = 0x8
    free(pr as *void);
    return 0;
}
```

> [!note]
> `malloc`/`calloc` return `*void`; cast to the concrete pointer type with `as *T`, and cast back to `*void` when calling `free`.

> [!tip]
> Use `defer free(p as *void);` immediately after the allocation so the pointer is released on every exit path, including early `return` and `?` propagation.

> [!mistake]
> `malloc` does **not** zero memory — reading a field before writing it yields garbage. Use `calloc` when you need a zeroed block (e.g. an array you'll fill incrementally). Calling `free` twice on the same pointer is undefined behaviour.

## CLI arguments

| Item | Signature | Description |
| --- | --- | --- |
| `args_count` | `extern fn args_count() -> i32` | Number of CLI arguments (mirrors C's `argc`). |
| `args_at` | `extern fn args_at(i: i32) -> string` | Argument at index `i` (mirrors `argv[i]`). |

Index `0` is the program path; indices `1..args_count()` are user arguments. A missing index returns `""`.

```glide
fn main() -> i32 {
    let prog: string = args_at(0);           // path to the binary
    println!("program:", prog);
    for let i: i32 = 1; i < args_count(); i++ {
        println!("arg", i, "=", args_at(i));
    }
    return 0;
}
```

> [!tip]
> Combine with `string`'s `.try_parse_int() -> !i32` to read numeric arguments: `let n: i32 = args_at(1).try_parse_int()??;` defaults gracefully when the arg is missing or non-numeric.

## Scheduler helpers

These cooperate with Glide's M:N scheduler.

| Item | Signature | Description |
| --- | --- | --- |
| `sleep_ms` | `extern fn sleep_ms(ms: i32)` | Sleep at least `ms` ms. Async inside a coroutine (parks on the timer thread); blocking libc sleep outside one. |
| `yield_now` | `extern fn yield_now()` | Cooperative yield — re-queue the current task and run another. No-op outside a coroutine. |

```glide
fn main() -> i32 {
    for let i: i32 = 0; i < 3; i++ {
        println!("tick", i);
        yield_now();                         // give other tasks a turn
        sleep_ms(1);                          // park ~1ms
    }
    return 0;
}
```

`sleep_ms` inside a coroutine parks the coro on the runtime's timer thread, freeing the worker to run another ready task immediately. Outside a coroutine (e.g. in `main` before any `spawn`) it falls back to the blocking libc `nanosleep` / WinAPI `Sleep`.

> [!tip]
> Normal blocking ops (`chan.recv`, future `await`, async I/O) yield automatically. Reach for `yield_now()` only for hand-tuned fairness in tight CPU loops that don't otherwise touch the scheduler — e.g. `if i % 64 == 0 { yield_now(); }`.

## Diagnostic macros

These macros abort the program with a message and source location. They all lower to a single `__glide_panic(msg, file, line)` call that the expander fills in with the call-site path and line.

| Macro | Use |
| --- | --- |
| `panic!(msg)` | Abort immediately with `msg` and the call site location. |
| `assert!(cond)` | Abort if `cond` is false. |
| `todo!(...)` | Mark an unfinished branch; aborts if reached. |
| `unimplemented!()` | Mark a deliberately unimplemented path; aborts if reached. |
| `unreachable!()` | Assert a branch can never run; aborts if it does. |

```glide
fn classify(n: i32) -> string {
    if n < 0 {
        panic!("negative input");
    }
    if n == 0 {
        return "zero";
    }
    return "positive";
}

fn main() -> i32 {
    assert!(1 + 1 == 2);
    println!(classify(5));                    // positive
    if false {
        todo!("handle the other case");
    }
    if false {
        unimplemented!();
    }
    if false {
        unreachable!();
    }
    return 0;
}
```

`assert!` pairs well with functions that have invariants. It aborts (it does not return a `!T`), so use it for programmer errors, not recoverable conditions:

```glide
fn checked_div(a: i32, b: i32) -> i32 {
    assert!(b != 0);                          // aborts on misuse
    return a / b;
}

fn main() -> !i32 {
    println!("div:", checked_div(10, 2));     // div: 5
    return ok(0);
}
```

> [!note]
> `__glide_panic(msg: string, file: string, line: i32)` is the public runtime hook these macros target. You normally call the macros, not `__glide_panic` directly.

> [!mistake]
> These macros **abort the process** — they are not a substitute for `!T` error handling. For recoverable failures (bad input, missing file), return `err("…")` and propagate with `?`/default with `??`. Reserve `panic!`/`assert!` for bugs that should never happen.

## Memory introspection

Resident-set-size of the current process. Both return `-1` on platforms that don't expose RSS. These are real `pub fn` wrappers over the platform-specific runtime probes.

| Item | Signature | Description |
| --- | --- | --- |
| `mem_rss_mb` | `pub fn mem_rss_mb() -> i32` | Process RSS in megabytes (1 MiB = 1024×1024). |
| `mem_rss_bytes` | `pub fn mem_rss_bytes() -> i64` | Process RSS in bytes. Handy for per-task math. |

```glide
fn main() -> i32 {
    let before: i64 = mem_rss_bytes();
    println!("rss MB:", mem_rss_mb());
    println!("rss bytes:", before);

    // do some work, then measure the delta
    let after: i64 = mem_rss_bytes();
    println!("delta bytes:", after - before);
    return 0;
}
```

`mem_rss_bytes` returns `i64`, so cast task counts to `i64` for per-task math: `rss / (n as i64)`.

These are thin Glide wrappers over the platform-specific runtime probes (`GetProcessMemoryInfo` on Windows, `/proc/self/statm` on Linux, Mach `task_info` on macOS). On an unsupported platform both return `-1` — check for it before dividing.

## `Pair<K, V>`

A named two-field struct for APIs that pair a key with a value. Glide also has first-class anonymous tuples (`(A, B)`), but `Pair<K, V>` remains the prelude type used where a named, heap-allocated pair is wanted. Notably, `HashMap::entries` surfaces key/value pairs as a `*Vector<Pair<string, V>>` so callers can iterate without separate `keys()`/`values()` snapshots.

```glide
pub struct Pair<K, V> {
    pub first: K,
    pub second: V,
}
```

| Field | Type | Description |
| --- | --- | --- |
| `first` | `K` | First element. |
| `second` | `V` | Second element. |

### `Pair::new`

```glide
pub fn new(first: K, second: V) -> *Pair<K, V>
```

Builds a heap-allocated `Pair`. The caller owns the result and is responsible for freeing it. The two type parameters are independent, so a `Pair` can hold values of different types (`Pair<i32, string>`), and may even nest (`Pair<string, *Pair<i32, i32>>`).

```glide
fn divmod(a: i32, b: i32) -> *Pair<i32, i32> {
    let p: *Pair<i32, i32> = malloc(sizeof(Pair<i32, i32>)) as *Pair<i32, i32>;
    p.first = a / b;
    p.second = a % b;
    return p;
}

fn main() -> i32 {
    // Pair::new builds heap-allocated; K and V may differ
    let p: *Pair<i32, string> = Pair::new(42, "answer");
    println!(p.first, p.second);              // 42 answer
    free(p as *void);

    // fields are mutable in place
    let q: *Pair<i32, i32> = divmod(17, 5);
    println!("17 / 5 =", q.first, "rem", q.second);  // 17 / 5 = 3 rem 2
    q.first = q.first + 1;
    println!("bumped:", q.first);             // bumped: 4
    free(q as *void);

    // pairs nest
    let inner: *Pair<i32, i32> = Pair::new(1, 2);
    let outer: *Pair<string, *Pair<i32, i32>> = Pair::new("pt", inner);
    println!(outer.first, outer.second.first, outer.second.second);  // pt 1 2
    free(outer.second as *void);
    free(outer as *void);
    return 0;
}
```

> [!note]
> `Pair::new` is implemented in Glide as `malloc(sizeof(Pair<K, V>)) as *Pair<K, V>` plus two field stores — the manual `divmod` above is exactly what `Pair::new` does under the hood. Free a `Pair` with `free(p as *void)`; if a field is itself a heap pointer, free it first.

## Marker traits

The operator and formatting traits are auto-injected, so you `impl` them without importing anything. Implementing one teaches the compiler how the corresponding operator (or `println!`) behaves on your type.

| Trait | Method | Enables |
| --- | --- | --- |
| `Display` | `fn to_string(self) -> string` | custom rendering in `println!`/`print!`/`format!`/`dbg!` |
| `Eq` | `fn eq(self, other: *Self) -> bool` | `==` / `!=` |
| `Ord` | `fn cmp(self, other: *Self) -> i32` | `<` `<=` `>` `>=` |
| `Add` | `fn add(self, other: *Self) -> *Self` | `+` |
| `Sub` | `fn sub(self, other: *Self) -> *Self` | `-` |
| `Mul` | `fn mul(self, other: *Self) -> *Self` | `*` |
| `Div` | `fn div(self, other: *Self) -> *Self` | `/` |
| `Rem` | `fn rem(self, other: *Self) -> *Self` | `%` |

Structs and tuples already compare **by value** field-by-field, so you only implement `Eq`/`Ord` to override that or to satisfy a generic bound. A struct without a `Display` impl falls back to an automatic `Name { field: value, … }` rendering, so printing always works.

```glide
struct V2 {
    x: i32,
    y: i32,
}

impl Add for V2 {
    fn add(self, other: *V2) -> *V2 {
        let r: *V2 = V2 { x: self.x + other.x, y: self.y + other.y };
        return r;
    }
}

impl Display for V2 {
    fn to_string(self) -> string {
        return "(${self.x}, ${self.y})";
    }
}

fn main() -> i32 {
    let a: *V2 = V2 { x: 1, y: 2 };
    let b: *V2 = V2 { x: 3, y: 4 };
    let sum: *V2 = a + b;                     // uses the Add impl
    println!(sum.to_string());               // (4, 6)
    println!("strings equal:", "ab" == "ab");  // strings equal: true
    return 0;
}
```

> [!note]
> These traits double as generic bounds — `fn max<T: Ord>(a: T, b: T) -> T` accepts any type that `impl Ord`. Built-in operators on primitives (`3 < 5`, `"a" == "b"`) work directly, but the *bound* `T: Ord` is satisfied only by types with an explicit `impl`. Trait declarations, default methods, and bounds are covered in [structs, enums, traits, generics](/book/07-structs-enums-traits-generics).

## Internal runtime symbols

The builtins module also exports a set of `__glide_*` `extern fn`s backing the per-keystroke arena allocator used by the LSP/compiler pipeline:

```glide
pub extern fn __glide_palloc(size: i32) -> *void;
pub extern fn __glide_palloc_make() -> *void;
pub extern fn __glide_palloc_free(handle: *void);
pub extern fn __glide_palloc_active() -> i32;
pub extern fn __glide_palloc_get() -> *void;
pub extern fn __glide_palloc_set(a: *void);
pub extern fn __glide_palloc_owns(p: *void) -> i32;
pub extern fn __glide_pfree(p: *void);
pub extern fn __glide_palloc_total_bytes() -> i32;
pub extern fn __glide_palloc_chunks() -> i32;
pub extern fn __glide_proc_rss_mb() -> i32;
pub extern fn __glide_proc_rss_bytes() -> i64;
pub extern fn __glide_panic(msg: string, file: string, line: i32);
```

`__glide_palloc*` implement a bump (arena) allocator: every `Stmt`/`Expr`/`Type`/`Vector`/`HashMap` allocated while an arena is active comes from chained chunks owned by that arena, and the whole arena is dropped in bulk when the keystroke finishes. Outside the LSP path the active arena is null and `__glide_palloc` falls back to plain `calloc`, so build/run/fmt/check keep ordinary heap behaviour.

> [!note]
> These are runtime plumbing. Application code should use the public wrappers — `mem_rss_mb`/`mem_rss_bytes` instead of `__glide_proc_rss_*`, and the panic macros instead of `__glide_panic` directly.
