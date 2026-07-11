<!-- desc: Glide's static type system: integers by width, floats, bool, strings, the let/mut/const trio, and a first look at structs, vectors, and hashmaps. -->
# Types and bindings

> [!learn]
> Why Glide makes you spell out the type of every variable. The integer types and which one to use. The difference between `let`, `mut`, and `const`. Strings, structs, vectors, hashmaps — the values your program will spend its life moving around.

In Python or JavaScript, `x = 7` just works: the language figures out at runtime that `x` is a number. Glide is different. Every value has a **type** the compiler knows about *before* the program runs, and you usually write the type next to the name. The reward for being explicit is that the compiler can catch a huge class of bugs — passing a string where you wanted a number, reading a field that doesn't exist — before you ship.

## Bindings: `let`, `mut`, `const`

The simplest thing you can do is bind a value to a name:

```glide
let x: i32 = 42;
```

Read that as "let there be a variable named `x` of type `i32` with the value `42`." `i32` is short for "32-bit signed integer" — more on widths in a moment.

By default `let` bindings are **immutable**: once you've written the value, it can't change.

```glide
let x: i32 = 42;
x = 7;        // ✗ error: `x` is not mutable
```

If you actually need to change the value later, add `mut`:

```glide
let mut count: i32 = 0;
count = count + 1;   // ✓ count is mutable
count = count + 1;
```

`mut` is **per binding**. When a `let` unpacks a **tuple** (a fixed group of values returned together), each name gets its own `mut`, so you can make one part reassignable while the rest stay fixed:

```glide
let (mut lo, hi) = bounds();   // lo is mutable, hi is not
lo = lo + 1;
```

### Compound assignment

Writing `count = count + 1` over and over gets noisy. Glide has the usual **compound assignment operators** — they read and write the binding in one step, so they only work on a `mut` value. `x += 3;` is exactly shorthand for `x = x + 3;`.

```glide
let mut x: i32 = 12;
x += 3;     // 15
x %= 4;     // 3
x <<= 2;    // 12
```

The full set is `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, and `>>=`. There's also `x++` and `x--` (post-increment and post-decrement), which you'll most often see driving a `for` loop counter.

> [!tip] Default to `let`, opt in to `mut`
> A common mistake when coming from Python (where every variable is mutable) is to slap `mut` on everything. Resist it: the more bindings are immutable, the easier the program is to reason about. Only reach for `mut` when you've decided "yes, this value really does change over time."

`const` is for values fixed at compile time — known before the program even starts running:

```glide
const MAX_RETRIES: i32 = 5;
const GREETING: string = "hello";
```

The compiler bakes these into the binary. They can't depend on user input, file contents, or anything else that's only known at runtime.

### Type inference

You can leave the type off when the right-hand side makes it obvious:

```glide
let n = 42;          // inferred as i32
let pi = 3.14;       // inferred as f64
let name = "glide";  // inferred as string
let port = parse("80")?; // inferred as i32 (unwraps !i32)
```

But on function signatures (parameters and return type) the types are **mandatory**. The reasoning: signatures are documentation; surprises don't help. You'll see this in the next chapter.

## Integers, spelled by width

Glide doesn't ship a generic `int`. You pick a width that matches what the value will hold:

```glide
let a: i8   = -100;             // -128 .. 127
let b: i16  = 30_000;           // ±32K
let c: i32  = 2_000_000_000;    // ±2 billion — the usual default
let d: i64  = 9_000_000_000;    // ±9 quintillion
let e: i128 = 170_141_183_460_469_231_731_687_303_715_884_105_727;

let p: u8   = 255;              // unsigned: 0 .. 255 (no negatives)
let q: u16  = 65535;
let r: u32  = 4_000_000_000;
let s: u64  = 18_000_000_000_000_000_000;
let t: u128 = 340_282_366_920_938_463_463_374_607_431_768_211_455;
```

The `i` means **signed** (can be negative), the `u` means **unsigned** (only zero and up). The number is the bit-width — a higher number = bigger range = more memory used per value. `i8`/`i16`/`i32`/`i64` and their `u` counterparts are the everyday set; `i128` and `u128` are native 128-bit integers when you need them.

> [!note] `int` is gone — name the width
> If you've seen older Glide code (or come from C), you might reach for `int`, `uint`, `long`, `ulong`, or `float`. Those spellings are **retired** — the compiler rejects them as unknown types and hints at the canonical name (`int` → `i32`, `uint` → `u32`, `long` → `i64`, `ulong` → `u64`, `float` → `f64`). Editors surface this as a one-click fix, and `glide fix` applies it for you. There's no generic-width integer in Glide: every integer says exactly how big it is.

### 256-bit integers

For the rare case where even 128 bits isn't enough — big-integer cryptography, hashes, that kind of thing — `i256` and `u256` are **first-class software types**. They aren't a hardware width, so you don't write a plain literal; you build one from a smaller integer with `::from`, and the usual arithmetic and comparisons work on the result:

```glide
let base: u256 = u256::from(1_000_000_000);
let max:  u256 = u256::MAX;
```

> [!note] Why expose the width?
> Python hides this and uses arbitrarily large integers transparently. That's convenient, but it costs performance (every add allocates) and it hides important info: in a network protocol, the spec says "this field is 4 bytes unsigned" and you need the language to match that exactly. Systems languages give you the dial.

Underscores in numeric literals are pure visual help — `1_000_000` is the same as `1000000`. Literals can be **decimal**, **hex**, or **binary**:

```glide
let mask: u32  = 0xFFFF_0000;      // hex
let bits: u8   = 0b1010_1100;      // binary
let count: i32 = 1_000_000;        // plain decimal
```

A decimal literal can also carry a **type suffix** that pins its type on the spot, so you don't need a `: T` annotation at all:

```glide
let byte = 200u8;    // a u8
let big  = 5i64;     // an i64
let word = 65000u16; // a u16
```

This is handy when a value would otherwise be inferred as `i32` but you need a specific width — for example an argument you're passing to a function that expects a `u8`. (The suffix only attaches to decimal literals; a hex or binary literal takes its width from the annotation.)

There are **no implicit narrowing conversions**. To go from `i64` to `i32` you write the cast yourself with `as`:

```glide
let big: i64 = 100;
let small: i32 = big as i32;
```

> [!mistake] Don't reach for `i64` "just in case"
> A common reflex from Python is to use the biggest integer everywhere. Don't — `i32` is the right default. Use `i64` when the value can plausibly exceed 2 billion (file sizes, timestamps, large counts), or `i8`/`u8` when you're working with bytes. Picking the right width is part of the design.

## Floats

Two widths: `f32` (about 7 decimal digits of precision) and `f64` (about 15). `f64` is the default for unannotated decimal literals — it's what you almost always want. (Write `f64`, not `float` — the old `float` spelling is retired, see the note above.)

```glide
let g: f32 = 1.5;
let h: f64 = 2.718281828;
```

Glide does **not** auto-convert integers to floats. `let x: f64 = 1;` is an error — write `1.0` or `1 as f64`.

## Booleans

`bool` holds `true` or `false`. It's a real type, distinct from integers — `if 1 { ... }` is rejected by the compiler.

```glide
let ready: bool = true;
let done:  bool = false;

if ready && !done {
    println!("go");
}
```

The operators are `&&` (and), `||` (or), `!` (not).

## Strings

`string` is a UTF-8 byte sequence — the text type. Double-quoted literals with the usual escapes (`\n`, `\t`, `\"`, `\\`):

```glide
let s: string = "hello, glide";
println!(s);
println!("length:",  s.len());
println!("upper:",   s.to_upper());
println!("first 5:", s.substring(0, 5));
```

Inside a literal, `${expr}` interpolates an expression — same pattern as JavaScript template literals:

```glide
let n: i32 = 7;
let msg: string = "got ${n} results";
```

A few string methods you'll use a lot: `.len()`, `.eq(other)`, `.contains(sub)`, `.starts_with(p)`, `.ends_with(s)`, `.trim()`, `.to_upper()`, `.to_lower()`, `.split(sep)`, `.replace(find, repl)`, `.substring(start, end)`, `.index_of(sub)`, `.concat(other)`.

> [!tip] `.eq(...)` vs `==`
> Both work for comparing strings. `s.eq("foo")` reads as "s equals 'foo'", which is closer to the intent than `==`. The codebase mixes both — pick a style and stay consistent.

## Pointers

This is where Glide starts to diverge from Python visibly. A **pointer** is a value that holds the address of another value. The type `*T` means "pointer to a T."

```glide
let x: i32 = 42;
let p: *i32 = &x;     // & means "take the address of"
println!(*p);          // * means "follow the pointer"  → 42
```

You won't write `&x` and `*p` a lot for scalars. Where pointers show up everywhere is for **heap-allocated objects** — values that live on the heap because they grow at runtime:

```glide
let v: *Vector<i32> = Vector::new();
v.push(1);
v.push(2);
```

Here `Vector::new()` allocates a fresh vector on the heap and gives you back a pointer to it. You can call methods on the pointer directly (`v.push(...)`); Glide figures out whether to dereference automatically.

[Memory model](/book/05-memory-model) is the whole chapter dedicated to how this works without needing a garbage collector. For now: any value created with `Type::new()` lives on the heap, and Glide tracks who owns it and inserts the right cleanup automatically.

## Structs

A struct is a fixed set of named fields packaged together. You define the type once and build values with the struct-literal syntax:

```glide
struct Point {
    x: f64,
    y: f64,
}

fn main() -> i32 {
    let origin: Point = Point { x: 0.0, y: 0.0 };
    let p:      Point = Point { x: 3.0, y: 4.0 };
    let dist:   f64   = (p.x * p.x + p.y * p.y);
    println!("distance² from origin:", dist);
    return 0;
}
```

Read fields with `.field`. If you've used Python dataclasses, structs feel similar — except every field has a type, and you can't add a field that wasn't in the declaration.

## Vectors

`Vector<T>` is a growable list of values, all of type `T`. Like a Python list, but every element has the same type. It lives on the heap and owns its contents:

```glide
let v: *Vector<i32> = Vector::new();
v.push(1);
v.push(2);
v.push(3);
println!("len:", v.len());
println!("first:", v.get(0));

for x in v {
    println!(x);
}
```

The `push_all!` macro pushes several values in one line — handy for seeding a vector:

```glide
let primes: *Vector<i32> = Vector::new();
primes.push_all!(2, 3, 5, 7, 11);
```

> [!try]
> Make a `Vector<string>` with `Vector::new()` and push three of your favourite words. Loop over it with `for x in v { println!(x); }`. Then call `.len()` on it and print the count.

## Slices: borrowed views

A **slice**, written `[]T`, is a lightweight *view* into a run of `T` values that something else owns. Under the hood it's just a pointer and a length, so passing one around copies no data. You get a slice over a vector's contents with `.as_slice()`:

```glide
fn sum(xs: []i32) -> i32 {
    let mut total: i32 = 0;
    for i in 0..xs.len {
        total += xs[i];
    }
    return total;
}

fn main() {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(1, 2, 3, 4);
    println!("sum:", sum(v.as_slice()));   // borrows v, no copy
}
```

A slice's length is the field `xs.len` (no parentheses), and you index it with `xs[i]` — indexing is bounds-checked, so an out-of-range index panics rather than reading garbage. Writing a function against `[]T` instead of `*Vector<T>` keeps it general: it works with any contiguous source of `T`. Range-slicing (`xs[1..3]`) and the zero-copy `[]u8` view of a string's bytes (`s.as_bytes()`) are covered in full in [Slices](/book/15-slices).

## HashMaps

`HashMap<V>` is a string-keyed hash table. The values can be any type `V`. Unlike `Vector`, it isn't in the prelude, so import it first:

```glide
import stdlib::hashmap::*;

fn main() {
    let h: *HashMap<i32> = HashMap::new();
    h.insert("alice", 30);
    h.insert("bob",   25);

    if h.contains("alice") {
        println!("alice is", h.get("alice"));
    }
}
```

For non-string keys you reach for the typed variants in `stdlib::hashmap` — we'll come back to that when we need it.

## A first look at `?T` and `!T`

Two more types you'll see *everywhere* in Glide code, covered in depth in [Errors as values](/book/04-errors-as-values):

- **`?T`** — "*maybe a T*". Either `some(value)` or `none()`. Use it when a function might not have anything to return.
- **`!T`** — "*a T or an error message*". Either `ok(value)` or `err("message")`. Use it when an operation can fail.

```glide
fn first_byte(s: string) -> ?i32 {
    if s.len() == 0 { return none(); }
    return some(s.at(0).to_int());
}

fn parse(s: string) -> !i32 {
    if s.eq("") { return err("empty input"); }
    return ok(42);
}
```

> [!note] No exceptions in Glide
> If you're used to Python's `try`/`except` or JavaScript's `try`/`catch`, this is the big shift: Glide doesn't have exceptions. When a function can fail, that fact appears in its **return type** (`!T`), so the compiler forces every caller to handle it. We'll spend a whole chapter on this — for now, just notice the `!` and `?` in the types and know they mean "can fail" and "might be empty."

## Where to next

Values are catalogued. Next you'll move them around with [Functions and control flow](/book/03-functions-and-control-flow).

> [!recap]
> Every binding has an explicit type, written next to the name. `let` is immutable by default; `mut` makes it reassignable; `const` is compile-time. Integers come in fixed widths (`i8`–`i128`, `u8`–`u128`, plus software `i256`/`u256`); pick the smallest one that fits — there is no generic `int`. Floats: `f32` / `f64`. A decimal literal can pin its own width with a suffix (`200u8`, `5i64`). No implicit narrowing — use `as` to cast. Compound assignment (`+=` through `>>=`) updates a `mut` binding in place; when a `let` unpacks a tuple, each name takes its own `mut`. Strings are UTF-8. Heap values like `Vector<T>` and `HashMap<V>` use pointer types (`*Vector<i32>`), and a `[]T` slice is a copy-free borrowed view into one. `?T` and `!T` are how Glide expresses "might be empty" and "might fail" — no exceptions.
