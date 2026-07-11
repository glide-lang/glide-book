<!-- desc: A guided tour of the batteries Glide ships with: strings and vectors (built in), then hashmaps, iterators, math, time, files, environment, and JSON from `stdlib::*`. The functions you'll actually call. -->
# A tour of the standard library

> [!learn]
> What's available without importing anything (strings, `Vector`), and what lives behind `import stdlib::...`. The day-to-day APIs: `HashMap`, the functional vector methods (`map` / `filter` / `fold`), `math`, `time`, file and environment access, and reading/writing JSON.

You've met the language. Now meet the library. Most real programs spend their time calling standard-library functions — parsing input, transforming collections, reading files, talking JSON. This chapter is a guided walk through the pieces you'll reach for most.

One rule up front: **`string` and `Vector<T>` are built in** (always available), and **everything else needs an `import`**. The import path mirrors the file: `stdlib::hashmap` is one module, `stdlib::math` another.

## Strings

`string` methods need no import. The ones you'll use constantly:

```glide
let s: string = "  Hello, Glide  ";
println!(s.trim());                  // "Hello, Glide"
println!(s.trim().to_lower());       // "hello, glide"
println!(s.contains("Glide"));       // true
println!(s.replace("Glide", "World")); // "  Hello, World  "

let csv: string = "a,b,c";
let parts: *Vector<string> = csv.split(",");   // ["a", "b", "c"]
println!(parts.len());               // 3
```

Parsing numbers out of text comes in two flavours: a hard `parse_int` (returns `0` on garbage) and a safe `try_parse_int` (returns `!i32` so you can handle the failure):

```glide
let n: i32 = "42".parse_int();           // 42
let r: !i32 = "oops".try_parse_int();    // err(...)
if r.is_ok() { println!(r.unwrap()); } else { println!("not a number"); }
```

> [!note] `!T` uses methods, not fields
> A `!T` result is inspected with `.is_ok()` / `.is_err()` and unwrapped with `.unwrap()` / `.unwrap_err()` / `.unwrap_or(x)` — the old `.ok` / `.val` / `.err` fields are gone. `unwrap()` **panics** on a failed result, so guard it with `.is_ok()` (or propagate with `?`). Options behave the same way with `.is_some()` / `.is_none()`.

## Vectors

`Vector<T>` is the workhorse collection — built in, growable, owns its contents. Beyond `push` / `get` / `len`, it carries a full functional toolkit:

```glide
let v: *Vector<i32> = Vector::new();
v.push_all!(1, 2, 3, 4, 5);

let doubled: *Vector<i32> = v.map(double);        // [2,4,6,8,10]
let evens:   *Vector<i32> = v.filter(is_even);    // [2,4]
let total:   i32          = v.fold(0, add);        // 15
println!(v.sum());                                 // 15 (Vector<i32> only)

fn double(x: i32) -> i32 { return x * 2; }
fn is_even(x: i32) -> bool { return x % 2 == 0; }
fn add(acc: i32, x: i32) -> i32 { return acc + x; }
```

`map`, `filter`, `fold`, `take`, `skip`, `any`, `all`, `find`, `reverse`, `extend` — they take plain function pointers (no closures yet). For a `Vector<string>`, `.join(sep)` glues it back into one string:

```glide
let words: *Vector<string> = Vector::new();
words.push_all!("rock", "the", "casbah");
println!(words.join(" "));     // "rock the casbah"
```

> [!note] `sum` / `max` / `min` are typed
> These exist on the element types where they make sense: `Vector<i32>` and `Vector<f64>` get `sum`, `Vector<string>` gets `max` / `min` lexicographically. `max` / `min` return `?T` — `none()` for an empty vector.

## HashMaps

`HashMap<V>` is a **string-keyed** hash table; the value is any type `V`. Import it:

```glide
import stdlib::hashmap::*;

fn main() -> i32 {
    let scores: *HashMap<i32> = HashMap::new();
    scores.insert("alice", 30);
    scores.insert("bob", 25);

    if scores.contains("alice") {
        println!("alice:", scores.get("alice"));   // 30
    }

    for k in scores.keys() {
        println!(k, "=>", scores.get(k));
    }
    return 0;
}
```

`insert`, `get`, `contains`, `remove`, `len`, `keys()`, `values()`, and `entries()` (a `*Vector<*Pair<string, V>>`) cover almost everything. Keys are always `string`.

## Math

`stdlib::math` has the numeric helpers that aren't operators:

```glide
import stdlib::math::*;

fn main() -> i32 {
    println!(ipow(2, 10));        // 1024  (integer power)
    println!(gcd(48, 36));        // 12
    println!(abs_int(-7));        // 7
    println!(max_int(3, 9));      // 9
    println!(min_f64(1.5, 2.5));  // 1.5
    return 0;
}
```

## Time

`stdlib::time` gives you a `Duration` type and clock access:

```glide
import stdlib::time::*;

fn main() -> i32 {
    let d: Duration = Duration::from_secs(90);
    println!(d.to_string());      // "1m 30s"

    let sw: Stopwatch = Stopwatch::start();
    // ... do work ...
    let elapsed: Duration = sw.elapsed();
    println!("took", elapsed.to_string());
    return 0;
}
```

`Duration::from_millis` / `from_secs` / `from_minutes` / `from_hours` build durations; `.add` / `.sub` combine two durations. A `Stopwatch` is the clean way to measure elapsed time — `Stopwatch::start()` then `sw.elapsed()`. (Recall from the concurrency chapter that `after(d)` turns a `Duration` into a timeout channel.)

## Files and the environment

`stdlib::fs` reads and writes files; `stdlib::env` reaches the process environment.

The modern `fs` API is **fallible**: functions return `!T` and route their failures through [`stdlib::errors`](/book/04-errors-as-values), the centralized error model shared by the whole stdlib. The error channel is a formatted string (`"fs: open: NotFound: … (os:2)"`) that `stdlib::errors` reads back into a typed `ErrorKind`.

```glide
import stdlib::fs;
import stdlib::errors::{kind_of};

fn main() -> i32 {
    let r: !string = fs::read_to_string("config.txt");
    if r.is_ok() {
        println!("config:", r.unwrap());
    } else {
        match kind_of(r.unwrap_err()) {   // ErrorKind
            NotFound => println!("no config file"),
            _        => println!("read failed"),
        }
    }

    if fs::write("out.txt", "generated by glide\n").is_err() {
        println!("write failed");
    }
    return 0;
}
```

The rewritten `fs` gives you `File` / `OpenOptions` for streamed reads and writes (`File::open`, `OpenOptions::new().write(true).create(true).open(path)`, `.read_to_string()`, `.seek(...)`), `metadata(path)` returning a `Metadata`, and `read_dir(path)` for iterating a directory — all as `!T` over `stdlib::errors`. A **flat, boolean-returning** helper layer (`fs_read`, `fs_write`, `fs_exists`, `fs_read_lines`, `fs_list(dir, suffix)`, `fs_mkdir_p`, `fs_read_or_default(path, fallback)`) also remains for quick scripts where you don't need the error kind.

```glide
import stdlib::env::*;

fn main() -> i32 {
    let home: string = env_get("HOME");       // "" if unset
    if env_has("DEBUG") { println!("debug mode"); }
    return 0;
}
```

## JSON

`stdlib::json` parses and builds JSON through one type, `*JsonValue`. Reading is the common case:

```glide
import stdlib::json::*;

fn main() -> i32 {
    let doc: *JsonValue = JsonValue::parse("{\"name\":\"alice\",\"age\":30}");

    // typed getters return !T — handle the missing/wrong-type case:
    let name: !string = doc.get_string("name");
    if name.is_ok() { println!("name:", name.unwrap()); }   // alice

    let age: !i32 = doc.get_int("age");
    if age.is_ok() { println!("age:", age.unwrap()); }       // 30
    return 0;
}
```

Building JSON goes the other way — construct values and `emit()` them to text:

```glide
import stdlib::json::*;

fn main() -> i32 {
    let obj: *JsonValue = JsonValue::object();
    obj.obj_set("id", JsonValue::int(7));
    obj.obj_set("ok", JsonValue::bool(true));
    println!(obj.emit());          // {"id":7,"ok":true}
    return 0;
}
```

> [!tip] `get_*` vs `opt_*` vs `as_*`
> `doc.get_int("age")` returns `!i32` (error if the key is missing or not an int). `doc.opt_int("age")` returns `?i32` (just `none()` if absent — no error message). `doc.get("age").as_int()` digs out the raw value when you already know it's there. Reach for the `!`/`?` forms when the input is untrusted.

## The rest of the library, chapter by chapter

This tour skimmed the surface. The chapters that follow are the **deep reference** — every public function, with worked examples — one chapter per module:

- [Package management](/book/10-package-management) — the `glide` CLI, `glide.glide` manifest, and `build/deps/`
- [Prelude](/book/12-prelude) — what's in scope with no import (`println!`, `format!`, the `!T`/`?T` machinery)
- [Strings](/book/13-strings) · [Vectors](/book/14-vectors) · [Slices](/book/15-slices) (`[]T` / `[]u8` fat pointers) · [Collections](/book/16-collections) (`HashMap`, `HashSet`, `Pair`) · [Iterators](/book/17-iter)
- [Math](/book/18-math) · [Time](/book/19-time)
- [Filesystem & I/O](/book/20-fs-io) · [OS](/book/21-os) · [Environment](/book/22-env) · [Process](/book/23-process)
- [JSON](/book/24-json) · [Regex](/book/25-regex) · [Random](/book/26-random) · [Encoding & hashing](/book/27-encoding) (base64, hex, compress) · [Cryptography](/book/28-cryptography) (pure-Glide hashes, AEADs, key exchange, signatures)
- [Logging](/book/29-log) · [Sync primitives](/book/30-sync) · [CLI / argparse](/book/31-cli) · [Networking](/book/32-net) · [TLS & secure networking](/book/33-tls-and-secure-networking) · [Mail](/book/34-mail) · [System](/book/35-system)

Networking culminates in [Building an HTTP server](/book/36-http-server); testing lives in [Testing and benchmarks](/book/37-testing-and-benchmarks).

> [!note] Self-sufficient by 0.9.2
> The whole networking and security stack is **pure Glide** — no OpenSSL, no curl, no linked C crypto. `stdlib::crypto` (SHA-2/HMAC, HKDF, ChaCha20-Poly1305, AES-GCM, X25519, P-256/P-384, RSA, X.509) and the [TLS 1.2/1.3 client and server](/book/33-tls-and-secure-networking) under `stdlib::net::tls` are written in Glide and ride the same runtime as your code.

## Recap

> [!recap]
> `string` and `Vector<T>` are built in; everything else is `import stdlib::<module>::*`. `Vector` carries a functional toolkit (`map` / `filter` / `fold` / `find`, taking function pointers). `HashMap<V>` is string-keyed. `math`, `time`, `fs`, `env`, and `json` cover the everyday needs — a fallible `fs` layered over `stdlib::errors`, a `Duration` type, and a single `*JsonValue` for both parsing and building. Untrusted input → reach for the `!T` / `?T` getters. The whole networking + crypto stack (`stdlib::crypto`, `stdlib::net::tls`) is pure Glide.

## Where to next

You've seen the shape of the library. The next chapter — [Prelude](/book/12-prelude) — starts the module-by-module reference with what's always in scope, and the chapters after it work through each `stdlib::` module in turn.
