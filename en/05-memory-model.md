<!-- desc: How Glide frees memory without a garbage collector and without lifetime annotations. Ownership, moves, auto-drop, borrows, and boxes — explained from scratch. -->
# Memory model

> [!learn]
> What "owning" a value means in Glide, and why owned values free themselves. How ownership **moves** when you pass a value around, and what the `use-after-move` error is telling you. How `&` and `&mut` borrow without taking ownership. Why you'll **never** write lifetime annotations like `'a` (the Rust thing).

In Python and JavaScript, you never think about who frees memory. You allocate something, and at some point later a *garbage collector* notices nothing references it anymore and reclaims it. It works, but it has costs: unpredictable pauses, extra memory overhead, and you genuinely don't know when destructors fire.

In C, the opposite extreme: you call `malloc` and you call `free`. Forget the `free` and you leak. Call it twice and you crash.

Glide finds a middle path. A heap value is **owned by default** — the binding that creates it owns it, ownership **moves** when you hand it off, and it **frees itself** at the end of its scope. You write no `free` for the common case, and the compiler catches use-after-free and double-free before your program ever runs. No garbage collector. No lifetime annotations like Rust's `'a`. This chapter is how it all fits together.

## What lives where

Two places a value can live:

- **The stack**: scalar values (`i32`, `bool`, `f64`...) and pure-data structs (`let p: Point = Point { x: 1, y: 2 };`). Cheap, automatic, scoped to the function call. Copied on assignment and return.
- **The heap**: anything that grows at runtime — `Vector<T>`, `HashMap<V>`, a user-defined type from `MyThing::new()`, or a struct literal you bind through a pointer. Heap values are reached through a pointer (`*T`), and the compiler manages their lifetime for you.

```glide
let n: i32 = 42;                       // stack
let p: *Point = Point { x: 1, y: 2 };  // heap — owned, freed for you
```

## Owned by default: cleanup you don't write

When you bind a heap value to a name, that binding **owns** it. When the binding's scope ends, the compiler frees the value — you write no `free`. This is called **auto-drop**, and it's the single most important thing to internalise: for the everyday case, memory management is *automatic*.

```glide
fn process() -> i32 {
    let v = Vector::new();   // v owns a fresh heap vector
    v.push(10);
    v.push(20);
    return v.len();
}                            // compiler frees v here — you wrote no `free`
```

No `*` marker, no `.free()`, no ceremony. A local `Vector`, `HashMap`, `string`, or `Box` frees itself at the closing brace of its scope. This holds across every exit path — early `return`, an `if` branch, `?` error propagation — the compiler drops exactly the values that are live on each path, at exactly the right point.

```glide
fn main() -> i32 {
    let v = Vector::new();
    v.push(1);
    if v.len() > 0 {
        let w = Vector::new();   // owned inside this branch
        w.push(10);
    }                            // w is freed here, at the end of the branch
    return 0;
}                                // v is freed here, at the end of main
```

`w` is only reachable inside the `if`-block, so its drop lands at the block's closing `}`. `v` is reachable throughout `main`, so its drop lands just before `return 0;`. You see no `free` calls; the compiler emits them at exactly the right places.

## Ownership moves

An owned value has exactly one owner at a time. The moment you transfer it somewhere, ownership **moves** — the old binding is emptied, and the new owner becomes responsible for freeing it. Transfers that move:

- `return v` — hands ownership to the caller (which then auto-drops it).
- `let b = a` and `a = b` — moves the value into the new binding.
- a struct literal `T { field: v }` — moves `v` into the field.
- passing an owned value to a **free function**'s `*T` parameter — the callee takes ownership.

```glide
struct Buf { n: i32 }

fn consume(b: *Buf) -> i32 {    // free-fn *T param: takes ownership
    return b.n;
}

fn main() -> i32 {
    let b: *Buf = Buf { n: 5 };
    let x = consume(b);         // ownership of b moves into consume
    let y = consume(b);         // ✗ use-after-move: b was already given away
    println!("${x} ${y}");
    return 0;
}
```

The compiler stops you at the second call:

```
✗ use-after-move
  value `b` was moved earlier in this function; its ownership now belongs to the target
```

That error is the whole safety story in one line: `b`'s ownership left this function on the first call, so reading it again would touch memory that another owner may have already freed. Reassigning the binding (`b = Buf { n: 9 };`) revives it — after that you can use it again.

> [!note] Returning an owned value is fine
> Unlike some earlier ownership models, `return v` is **not** an error. Returning is just a move: ownership flows out to the caller, which becomes responsible for the drop. So a builder that constructs something and hands it back is the normal, encouraged pattern — no special "raw pointer" dance required.

```glide
fn make_list() -> *Vector<i32> {
    let v = Vector::new();
    v.push(1);
    v.push(2);
    return v;                 // ownership moves to the caller
}

fn main() -> i32 {
    let list = make_list();   // we now own it
    println!("${list.len()}");
    return 0;                 // freed here
}
```

## Reassigning frees the old value first

When you assign a new value to a binding that already owns one, the compiler frees the old value *before* the new one takes its place. A loop that rebuilds a value each iteration doesn't leak:

```glide
fn main() -> i32 {
    let mut v = Vector::new();
    let mut i = 0;
    while i < 3 {
        v = Vector::new();    // the previous vector is freed here, then replaced
        v.push(i);
        i = i + 1;
    }
    println!("${v.len()}");
    return 0;
}
```

## Borrows: lending, not giving

Moving ownership every time you wanted a function to *look at* a value would be exhausting. So most of the time you don't move it — you **lend** it. A **borrow** is temporary access to a value the borrower doesn't own. Two flavours:

- `&T` — **shared borrow**. Read-only. Many at once.
- `&mut T` — **exclusive borrow**. Read/write. Only one at a time, no others.

A borrow flows *into* a call and ends when the call returns; ownership never leaves the caller.

```glide
struct Counter { n: i32 }

fn read(c: &Counter) -> i32 {   // shared borrow: read-only
    return c.n;
}

fn bump(c: &mut Counter) {      // exclusive borrow: read/write
    c.n = c.n + 1;
}

fn main() -> i32 {
    let mut c: Counter = Counter { n: 0 };
    bump(&mut c);               // lend it out, writable
    bump(&mut c);
    println!("${read(&c)}");    // still ours — the borrows ended when the calls returned
    return 0;
}
```

Read the pattern:
- The parameter type says what access the function needs.
- The caller marks the site with `&` or `&mut` to match.
- Ownership stays with the caller throughout.

A heap owner coerces into a shared borrow automatically — pass it **bare** (no `&`) where a `&T` is expected:

```glide
fn total(v: &Vector<i32>) -> i32 {
    let mut sum = 0;
    let mut i = 0;
    while i < v.len() {
        sum = sum + v.get(i);
        i = i + 1;
    }
    return sum;
}

fn main() -> i32 {
    let v = Vector::new();
    v.push(1);
    v.push(2);
    v.push(3);
    println!("total = ${total(v)}");   // v is borrowed for the call
    println!("still ours: ${v.len()}"); // and still ours afterward
    return 0;
}
```

> [!tip] Default to `&` (shared borrows)
> If a function only reads, take `&T`. If it has to mutate, take `&mut T`. Take an owning `*T` parameter only when the function genuinely needs to *keep* the value — store it in a struct or free it — and accept that the caller gives it up.

## Why Glide needs no lifetime annotations

Rust makes you annotate **how long borrows live** when it can't figure it out (`fn foo<'a>(...)`). Glide sidesteps the whole problem with one rule: borrows are **second-class**. A borrow can flow *into* a call, but it can never flow *out* — you can't return a `&T`, store it in a struct field, put it inside a `Vector`/tuple/`?`/`!`, or send it to another task.

Because a borrow can never escape the call it was passed into, it can never outlive the value it points at — *by construction*. There's nothing left for a lifetime annotation to describe.

```glide
fn leak(p: &Point) -> &Point {   // ✗ borrow-return-type: a borrow can't be returned
    return p;
}
```

The trade-off: in the rare case where you genuinely need a value to outlive the call, you don't paper over it with an annotation — you hand back an **owned** value instead (return `T`, not `&T`), or restructure so the parent holds the value and passes a fresh borrow at each call site. For the 95% case, this is a huge ergonomics win: you write borrows freely and never think about lifetimes.

## Boxes: safe heap for recursive data

Some shapes can't be plain stack structs. A linked-list node that contains *another node* would be infinitely large if stored inline. The fix is a **`Box<T>`**: a safe, owning handle to a single heap-allocated `T`. The handle is a small value that lives inline; only the boxed `T` sits on the heap. That's exactly enough indirection to make recursive types finite:

```glide
struct Node<T> { data: T, next: ?Box<Node<T>> }

impl<T> Node<T> {
    fn new(data: T) -> Node<T> {
        return Node { data: data, next: none() };
    }
    fn push(&mut self, data: T) {
        match self.next {
            some(b) => b.get_mut().push(data),               // recurse into the real node
            none() => self.next = some(Box::new(Node::new(data))),
        }
    }
    fn len(&self) -> i32 {
        match self.next {
            some(b) => { return 1 + b.get_mut().len(); }
            none() => { return 1; }
        }
    }
}

fn main() -> i32 {
    let mut head: Node<i32> = Node::new(10);
    head.push(20);
    head.push(30);
    println!("length = ${head.len()}");   // 3
    return 0;
}
```

A `Box<T>` allocates on `Box::new(v)` and frees itself under auto-drop, just like any other owned value. Three methods do the work: `.get()` reads the boxed value by copy, `.set(v)` overwrites it in place, and `.get_mut()` hands back a pointer into the heap slot so you can walk and mutate the structure. The `?Box<Node<T>>` field is an *optional* box — `some(...)` for "there's a next node", `none()` for the end.

## `own` fields and recursive drop

When a struct field holds a heap value that the struct is responsible for, mark it `own`. On drop, the compiler frees that field — recursively, following the whole chain:

```glide
struct Node { value: i32, next: own *Node }
struct List { head: own *Node }

fn main() -> i32 {
    let n2: *Node = Node { value: 2, next: null };
    let n1: *Node = Node { value: 1, next: n2 };
    let list: *List = List { head: n1 };   // owns the whole chain
    println!("first = ${list.head.value}");
    return 0;                               // list, n1, n2 all freed on drop
}
```

A bare `*T` field is a **non-owning** reference — the struct points at it but doesn't free it. `own T` is shorthand for `own *T`. A struct with owned heap fields is heap-managed; a pure-data struct stays a copied stack value.

## Ephemeral strings for free

String operations that produce a throwaway result — `a + b`, `.substring(...)`, `.to_string()`, a `${...}` interpolation used once — don't need any bookkeeping from you. The compiler's flow analysis spots that the intermediate string never escapes and reclaims it at **zero cost**: no reference counting, no GC, no `free`. An accumulator loop that keeps concatenating just works:

```glide
fn main() -> i32 {
    let mut acc = "";
    let mut i = 0;
    while i < 3 {
        acc = acc + "x-${i} ";   // each throwaway right-hand side is reclaimed
        i = i + 1;
    }
    println!("${acc}");          // x-0 x-1 x-2
    return 0;
}
```

## Escape hatches: arenas and raw memory

The automatic model covers the vast majority of code. Two escape hatches remain for when you want manual control.

**Arenas** — a bag of allocations that share one lifetime, freed in a single shot. Great for a hot path that allocates hundreds of small things per operation (parsing a request, processing a frame) and throws them all away at the end:

```glide
struct Point { x: i32, y: i32 }

fn main() -> i32 {
    let arena: *Arena = Arena::new(4096);
    defer arena.free();                    // free everything at once

    let p: *Point = arena.alloc(sizeof(Point)) as *Point;
    p.x = 3;
    p.y = 4;
    println!("${p.x + p.y}");
    return 0;
}
```

`arena.free()` reclaims everything in one operation; `arena.reset()` rewinds it for reuse without giving the memory back.

**Raw `malloc`/`free`** — for memory the compiler must *not* track (FFI handles, intentionally program-lifetime state). Allocate raw and free it yourself:

```glide
struct Point { x: i32, y: i32 }

fn main() -> i32 {
    let p: *Point = malloc(sizeof(Point)) as *Point;   // untracked
    p.x = 1;
    p.y = 2;
    println!("${p.x + p.y}");
    free(p as *void);                                  // you free it yourself
    return 0;
}
```

> [!mistake] `new T { }` doesn't exist
> There's no `new` keyword. To heap-allocate a struct, bind a struct literal through a pointer — `let p: *Point = Point { x: 1, y: 2 };`. That value is owned and auto-dropped like any other. Writing `new Point { ... }` is a compile error (`new-unsupported`) that tells you exactly this.

> [!tip] Don't reach for arenas early
> The default auto-drop model handles the overwhelming majority of programs just fine. Arenas and raw memory are tools for *hot paths* — code that runs millions of times per second. If you're not sure your code is a hot path, it probably isn't.

## Why no garbage collector

Three reasons Glide skips the GC:

1. **Predictable performance.** A GC introduces pauses you can't time. For a server handling thousands of requests per second, a 50ms GC pause is a 50ms latency spike for any user unlucky enough to land in the middle of it.
2. **Lower memory overhead.** GCs typically keep 1.5–3× the working set alive at any time. Compile-time ownership uses just what you need.
3. **Honesty.** A GC hides allocation. With ownership, you can read a function and know what allocates and what doesn't.

The cost is what this chapter just covered: you think a bit about who owns what, and occasionally the compiler makes you restructure instead of aliasing freely. The payoff is fast, predictable, lean programs.

## Comparison cheat sheet

What Python does | What Glide does
--- | ---
Reference-count + GC | No GC — owned values free themselves at scope end
Freed when last reference drops | Freed at the end of the owning binding's scope
Everything is a reference | Stack values copy; heap is owned via `*T`; lend with `&` / `&mut`
No annotation on memory | Ownership moves on transfer; borrows flow into calls only
Use-after-free crashes at runtime | Use-after-move / use-after-free is a **compile** error
No way to express manual control | Arenas and raw `malloc`/`free` as escape hatches

## Where to next

You can now read Glide code and understand who owns what, when things get freed, and why there are no lifetime annotations to write. The next chapter — [How the compiler helps](/book/06-how-the-compiler-helps) — is about the diagnostics that catch these mistakes, and the tooling that turns the compiler into a pair programmer.

> [!recap]
> A heap value is **owned** by the binding that creates it and **frees itself** at the end of its scope — no `free`, no `.free()`, no GC. Ownership **moves** on `return`, `let b = a`, struct-field stores, and free-function `*T` params; reading a moved value is a `use-after-move` compile error, and reassigning frees the old value first. To let a function touch a value without taking it, lend a **borrow**: `&T` read-only, `&mut T` read/write — borrows flow *into* calls and never out, which is why Glide needs **zero lifetime annotations**. `Box<T>` gives you safe owning heap indirection for recursive data; `own` fields free their chain on drop; throwaway strings are reclaimed by analysis at zero cost. Arenas and raw `malloc`/`free` stay as escape hatches for hot paths.
</content>
</invoke>
