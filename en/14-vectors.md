<!-- desc: Vector<T> API reference — growable owning array: construction, mutation, functional combinators, iterators, and element-typed reducers for i32/f64/string/bool. -->

# Vector\<T>

`Vector<T>` is a growable, owning array of `T`. It holds a heap buffer that
doubles whenever it fills up: element access is O(1) and `push` is amortised
O(1). A local vector is **owned by its binding and auto-drops at the end of its
scope** — you never call `free()` yourself, and there is no leak to guard
against.

## Import

No import needed — `Vector<T>` is built in.

> [!note]
> A vector is always used through a pointer: `let v: *Vector<i32> = Vector::new();`.
> The binding owns the vector, so it frees itself — buffer and all — when the
> scope ends: no `defer`, no `free()`. Writing *through* the pointer (`v.push(…)`,
> `v.set(…)`) is fine on a plain `let`; only **reassigning** the binding itself
> (`v = Vector::new()`) needs `let mut`.

## The struct

```glide
pub struct Vector<T> {
    data: *T,        // heap buffer; null while cap == 0
    len: i32,        // number of initialised elements (<= cap)
    cap: i32,        // allocation size in elements (power of two once non-zero)
    is_arena: bool,  // true when the buffer was arena-allocated (LSP path)
}
```

All four fields are private; interact with the vector only through its methods.

## Construction

| Function | Signature | Description |
| --- | --- | --- |
| `new` | `fn new() -> *Vector<T>` | Empty vector with no allocation. The first `push` allocates. |
| `with_cap` | `fn with_cap(cap: i32) -> *Vector<T>` | Empty vector pre-sized to hold at least `cap` elements without reallocating. |

> [!tip]
> When the final size is known, use `Vector::with_cap(n)` to skip the geometric
> growth chain (4 → 8 → 16 → …).

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push(10);
    v.push(20);

    let w: *Vector<i32> = Vector::with_cap(64);
    for let i: i32 = 0; i < 64; i++ { w.push(i); }
    println!(w.len());   // 64
    return 0;
}
```

> [!note]
> `new()` allocates nothing — `data` is `null` and `cap` is `0` until the first
> `push`, which jumps capacity to 4 and then doubles (4 → 8 → 16 → …).
> `with_cap(n)` allocates the buffer up front so the growth chain is skipped.

## Element access & mutation

| Method | Signature | Description |
| --- | --- | --- |
| `push` | `fn push(self: *Vector<T>, x: T)` | Append `x`. Reallocates (capacity doubles) when full; amortised O(1). |
| `pop` | `fn pop(self: *Vector<T>) -> T` | Remove and return the last element. **UB if empty** — check `is_empty()` first. |
| `get` | `fn get(self: *Vector<T>, i: i32) -> T` | Read element `i`. **No bounds check.** |
| `set` | `fn set(self: *Vector<T>, i: i32, x: T)` | Overwrite element `i`. **No bounds check.** |
| `first` | `fn first(self: *Vector<T>) -> T` | First element. **UB if empty.** |
| `last` | `fn last(self: *Vector<T>) -> T` | Last element. **UB if empty.** |
| `swap` | `fn swap(self: *Vector<T>, i: i32, j: i32)` | Swap elements at `i` and `j` in place. |
| `swap_remove` | `fn swap_remove(self: *Vector<T>, i: i32) -> T` | Remove and return element `i` in O(1) by swapping with the last; **reorders** remaining elements. |
| `remove` | `fn remove(self: *Vector<T>, i: i32) -> T` | Remove and return element `i`, shifting later elements down to **preserve order**. O(n). |
| `insert` | `fn insert(self: *Vector<T>, i: i32, x: T)` | Insert `x` at index `i`, shifting later elements up. `i == len()` appends. |
| `reverse` | `fn reverse(self: *Vector<T>)` | Reverse elements in place. O(n). |

> [!mistake]
> `get`, `set`, `pop`, `first`, and `last` perform **no bounds checking**.
> Reading or popping past `len()` is undefined behaviour. Guard with
> `is_empty()` / `len()` yourself.

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push(10);
    v.push(20);
    v.push(30);

    println!(v.get(0));       // 10
    v.set(1, 99);
    println!(v.get(1));       // 99
    println!(v.first());      // 10
    println!(v.last());       // 30

    let last: i32 = v.pop();  // 30
    println!(last);           // 30
    println!(v.len());        // 2
    return 0;
}
```

`swap`, `swap_remove`, and `reverse` rearrange in place:

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(10, 20, 30, 40);

    v.swap(0, 3);                         // [40, 20, 30, 10]
    let removed: i32 = v.swap_remove(1);  // removes 20 -> [40, 10, 30]
    println!(removed);                    // 20
    v.reverse();                          // [30, 10, 40]
    println!(v.first(), v.last());        // 30 40
    return 0;
}
```

> [!note]
> `swap_remove(i)` is O(1) but **reorders**: it moves the last element into slot
> `i`. When order matters, use `remove(i)`, which shifts the tail down in O(n) to
> keep the remaining elements in place. `insert(i, x)` is its mirror — it shifts
> the tail up to open a slot at `i` (and appends when `i == len()`).

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(10, 20, 30, 40);

    let r: i32 = v.remove(1);   // removes 20 -> [10, 30, 40], order kept
    println!(r);                // 20
    v.insert(1, 99);            // [10, 99, 30, 40]
    v.insert(v.len(), 50);      // append -> [10, 99, 30, 40, 50]
    println!(v.get(1));         // 99
    return 0;
}
```

## Size & lifetime

| Method | Signature | Description |
| --- | --- | --- |
| `len` | `fn len(self: *Vector<T>) -> i32` | Number of initialised elements. |
| `is_empty` | `fn is_empty(self: *Vector<T>) -> bool` | `true` when `len() == 0`. |
| `truncate` | `fn truncate(self: *Vector<T>, n: i32)` | Shorten to at most `n` elements. No-op if already shorter; capacity is **not** reduced. |
| `clear` | `fn clear(self: *Vector<T>)` | Drop every element (`len` → 0). Capacity is preserved. |
| `extend` | `fn extend(self: *Vector<T>, other: *Vector<T>)` | Append every element of `other`; `other` is left intact. |

> [!note]
> Neither `truncate` nor `clear` shrinks the allocation — they only reset `len`,
> so subsequent pushes reuse the existing buffer. The memory is returned when the
> vector drops at scope end; to reclaim it sooner, end a narrower scope or build a
> fresh vector.

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(10, 20, 30, 40);

    v.truncate(2);            // [10, 20] — capacity unchanged
    println!(v.len());        // 2

    let other: *Vector<i32> = Vector::new();
    other.push_all!(7, 8);
    v.extend(other);          // v is now [10, 20, 7, 8]; other unchanged
    println!(v.len());        // 4
    println!(other.len());    // 2

    v.clear();
    println!(v.is_empty());   // true
    return 0;
}
```

> [!tip]
> `truncate(0)` and `clear()` are equivalent — both reset `len` to 0 and keep
> the buffer. `truncate(n)` with `n >= len()` (or `n < 0`) is a no-op.

## The `push_all!` macro

```glide
macro push_all!($($x:expr),*) {
    $( self.push($x); )*
}
```

Pushes every passed element. Three call shapes are equivalent:

```glide
v.push_all!(1, 2, 3);
Vector::push_all!(v, 4, 5);
Vector::new().push_all!(7, 8, 9);
```

> [!mistake]
> `push_all!` doesn't drive element-type inference, so a bare
> `let v = Vector::new();` whose only use is `v.push_all!(…)` won't compile — the
> element type `T` is never pinned down. Annotate the binding
> (`let v: *Vector<i32> = Vector::new();`), seed it with a direct `v.push(x)`, or
> build it with `vec_of!` — any one fixes the type.

## The `vec_of!` builtin

`vec_of!(a, b, c)` builds and returns a `*Vector<T>` in one expression — the
element type `T` is inferred from the first argument. It is a compiler builtin,
so it is available everywhere with no import:

```glide
let v: *Vector<i32> = vec_of!(10, 20, 30);

let names = vec_of!("alice", "bob");   // inferred *Vector<string>
```

Because it is an expression, it works anywhere a value does — a `let`
initializer, a function argument, or a `return`:

```glide
fn sum(v: *Vector<i32>) -> i32 { /* … */ }

let total = sum(vec_of!(1, 2, 3, 4, 5));   // 15
```

All elements must share one type; a mixed call (`vec_of!(1, "two")`) or an empty
call (`vec_of!()`, which has nothing to infer `T` from — use `Vector::new()`) is
rejected at compile time with a clear error.

## Iteration

### `iter` / `VecIter<T>`

```glide
fn iter(self: *Vector<T>) -> *VecIter<T>

pub struct VecIter<T> {
    vec: *Vector<T>,
    idx: i32,
}

impl<T> VecIter<T> {
    pub fn next(self: *VecIter<T>) -> ?T
}
```

`iter()` builds an iterator that yields each element by value; `next()` returns
`some(x)` until the end, then `none()`. The iterator borrows the vector's
buffer for the walk — mutating the vector mid-iteration is undefined behaviour.

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(10, 20, 30);

    let it: *VecIter<i32> = v.iter();
    let mut total: i32 = 0;
    while true {
        let nxt: ?i32 = it.next();
        if nxt.is_none() { break; }
        total = total + nxt.unwrap();
    }
    println!("${total}");   // 60
    return 0;
}
```

> [!note]
> For a simple walk, an index loop skips the iterator entirely:
> `for let i: i32 = 0; i < v.len(); i++ { println!("${v.get(i)}"); }`. Reach for
> `iter()` when you specifically want the `some`/`none` stepping shape.

> [!mistake]
> The iterator borrows the vector's buffer. Do not `push` (which may reallocate),
> `pop`, `swap_remove`, `clear`, or `free` the vector while an iterator is live —
> the iterator's view becomes stale and reads are undefined behaviour.

## Borrowing as a slice

`v.as_slice()` hands out a `[]T` — a fat pointer `{ ptr, len }` that borrows the
vector's buffer without copying it. Indexing a slice is **bounds-checked** (it
panics out of range, unlike `get`), and `.len` reads its length:

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(10, 20, 30);

    let s: []i32 = v.as_slice();
    println!("${s.len}");          // 3
    println!("${s[0]} ${s[2]}");   // 10 30
    return 0;
}
```

The slice **exclusively borrows** the vector while it is live, so don't `push`
(which may reallocate) or otherwise mutate the vector until you're done with the
slice. See [Slices](/book/15-slices) for range slicing (`v.as_slice()[1..]`),
`as_bytes()` on strings, and the full `[]T` API.

## Functional combinators

These methods are generic over any `Vector<T>`. The transforming ones
(`map`/`filter`/`take`/`skip`/`take_while`/`skip_while`) return a **new**
`*Vector` that you own — like any local, it auto-drops at the end of its scope.

| Method | Signature | Description |
| --- | --- | --- |
| `map` | `fn map<U>(self: *Vector<T>, f: fn(T) -> U) -> *Vector<U>` | Apply `f` to each element; return a new vector. |
| `filter` | `fn filter(self: *Vector<T>, p: fn(T) -> bool) -> *Vector<T>` | Keep only elements where `p` is true. |
| `fold` | `fn fold<U>(self: *Vector<T>, init: U, f: fn(U, T) -> U) -> U` | Reduce with accumulator; `f(acc, item)` returns the new accumulator. |
| `take` | `fn take(self: *Vector<T>, n: i32) -> *Vector<T>` | First `n` elements (clamped to length). |
| `skip` | `fn skip(self: *Vector<T>, n: i32) -> *Vector<T>` | All but the first `n` elements. |
| `take_while` | `fn take_while(self: *Vector<T>, p: fn(T) -> bool) -> *Vector<T>` | Elements until `p` returns false (then stop). |
| `skip_while` | `fn skip_while(self: *Vector<T>, p: fn(T) -> bool) -> *Vector<T>` | Drop leading elements while `p` is true; keep the rest from first false. |
| `any` | `fn any(self: *Vector<T>, p: fn(T) -> bool) -> bool` | `true` if any element matches. Short-circuits. |
| `all` | `fn all(self: *Vector<T>, p: fn(T) -> bool) -> bool` | `true` if all match. Empty vector → `true` (vacuous truth). |
| `find` | `fn find(self: *Vector<T>, p: fn(T) -> bool) -> ?T` | First matching element, or `none()`. |

> [!tip]
> Pass a named top-level function as the `fn(...) -> ...` argument — e.g.
> `fn is_even(x: i32) -> bool { return x % 2 == 0; }` then `v.filter(is_even)`.
> Glide has no closures yet, so the predicate/mapper must be a top-level `fn`.

> [!note]
> `map`, `filter`, `take`, `skip`, `take_while`, and `skip_while` each return a
> **new owned `*Vector`**. Auto-drop reclaims them for you — both the ones you
> bind to a `let` and the unnamed intermediate in a chain like
> `v.map(f).filter(p)`. No `free()`, no leak.

### map / filter / fold

```glide
fn double(x: i32) -> i32  { return x * 2; }
fn is_even(x: i32) -> bool { return x % 2 == 0; }
fn add(acc: i32, x: i32) -> i32 { return acc + x; }

fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(1, 2, 3, 4, 5);

    let doubled: *Vector<i32> = v.map(double);          // [2, 4, 6, 8, 10]
    let evens: *Vector<i32> = doubled.filter(is_even);  // [2, 4, 6, 8, 10]
    println!(evens.fold(0, add));                        // 30

    println!(v.any(is_even));             // true
    println!(v.all(is_even));             // false

    match v.find(is_even) {
        some(x) => println!(x),           // 2
        none()  => println!("none"),
    }
    return 0;
}
```

`fold` is the general reducer — `init` seeds the accumulator and the result type
`U` may differ from the element type. `map<U>` likewise changes element type
(e.g. `Vector<i32>` → `Vector<string>`).

### take / skip / take_while / skip_while

`take`/`skip` slice by count; `take_while`/`skip_while` slice by predicate. All
four return a fresh owned vector.

```glide
fn lt5(x: i32) -> bool { return x < 5; }

fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(1, 3, 7, 2, 9);

    let head: *Vector<i32> = v.take(3);                 // [1, 3, 7]
    println!(head.len());                 // 3

    let clamped: *Vector<i32> = v.take(99);
    println!(clamped.len());              // 5 (clamped to len)

    let tail: *Vector<i32> = v.skip(2);                 // [7, 2, 9]
    println!(tail.first());               // 7

    let tw: *Vector<i32> = v.take_while(lt5);           // [1, 3]   (stops at first >= 5)

    let sw: *Vector<i32> = v.skip_while(lt5);           // [7, 2, 9] (keeps all from first >= 5)
    println!(tw.len(), sw.len());         // 2 3
    return 0;
}
```

> [!note]
> `take_while`/`skip_while` split at the **first** element failing the
> predicate, not at every match. After `skip_while` stops skipping it keeps
> everything that follows — including later elements that would match `p`.

## Searching & ordering

Sorting and searching come in two flavours. The **generic** ones work for any
`Vector<T>` because you supply the comparison: `sort_by` takes a comparator and
`enumerate` just pairs each element with its index. The **value-based** ones
(`contains`, `index_of`, `sort`) compare elements for you, so they only exist for
concrete element types where equality/ordering is defined.

### Generic — any element type

| Method | Signature | Description |
| --- | --- | --- |
| `sort_by` | `fn sort_by(self: *Vector<T>, cmp: fn(T, T) -> i32)` | In-place sort using `cmp`. `cmp(a, b)` returns negative if `a` comes before `b`, `0` if equal, positive otherwise. |
| `enumerate` | `fn enumerate(self: *Vector<T>) -> *Vector<*Pair<i32, T>>` | A **new** vector pairing each element with its index: `.first` is the index, `.second` is the value. You own it; it auto-drops at scope end. |

```glide
fn by_desc(a: i32, b: i32) -> i32 { return b - a; }   // larger first

fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(3, 1, 2);

    v.sort_by(by_desc);          // [3, 2, 1]

    let e: *Vector<*Pair<i32, i32>> = v.enumerate();   // [Pair(0, 3), Pair(1, 2), Pair(2, 1)]
    println!(e.get(0).first);    // 0  (index)
    println!(e.get(0).second);   // 3  (value)
    return 0;
}
```

> [!tip]
> `sort_by`'s comparator follows the same convention as string `cmp`: negative /
> zero / positive for less / equal / greater. For ascending `i32`, `fn asc(a:
> i32, b: i32) -> i32 { return a - b; }`.

### Value-based — concrete element types

| Method | Signature | Available for | Description |
| --- | --- | --- | --- |
| `contains` | `fn contains(self: *Vector<T>, x: T) -> bool` | `i32` / `f64` / `string` / `bool` | `true` if some element equals `x`. |
| `index_of` | `fn index_of(self: *Vector<T>, x: T) -> i32` | `i32` / `f64` / `string` / `bool` | Index of the first element equal to `x`, or `-1`. |
| `sort` | `fn sort(self: *Vector<T>)` | `i32` / `f64` / `string` | Sort ascending in place. |

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(3, 1, 2);
    v.sort();                      // [1, 2, 3]
    v.insert(0, 0);                // [0, 1, 2, 3]

    println!(v.contains(2));       // true
    let i: i32 = v.index_of(2);    // 2
    println!(i);                   // 2
    println!(v.index_of(99));      // -1 (not found)
    return 0;
}
```

> [!note]
> `contains`, `index_of`, and `sort` are provided per concrete element type
> because equality and ordering differ by type — they exist for `Vector<i32>`,
> `Vector<f64>`, and `Vector<string>` (plus `contains`/`index_of` for
> `Vector<bool>`). For any other `T`, use the generic `sort_by` (with your own
> comparator) or `find` (with your own predicate) instead.

## Element-typed methods

Glide has no generic numeric/ordering trait yet, so reducers that need to add
or compare elements live in concrete `impl Vector<T>` blocks per element type.
They are only available when `T` is exactly the listed type.

### `Vector<i32>`

| Method | Signature | Description |
| --- | --- | --- |
| `sum` | `pub fn sum(self: *Vector<i32>) -> i32` | Sum of all elements. Empty → `0`. |
| `max` | `pub fn max(self: *Vector<i32>) -> ?i32` | Largest element, or `none()` if empty. |
| `min` | `pub fn min(self: *Vector<i32>) -> ?i32` | Smallest element, or `none()` if empty. |

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    v.push_all!(3, 7, 2, 9, 4);
    println!(v.sum());                          // 25
    match v.max() { some(x) => println!(x), none() => {}, }  // 9
    match v.min() { some(x) => println!(x), none() => {}, }  // 2
    return 0;
}
```

### `Vector<f64>`

| Method | Signature | Description |
| --- | --- | --- |
| `sum` | `pub fn sum(self: *Vector<f64>) -> f64` | Sum of all elements. Empty → `0.0`. |
| `max` | `pub fn max(self: *Vector<f64>) -> ?f64` | Largest element, or `none()` if empty. |
| `min` | `pub fn min(self: *Vector<f64>) -> ?f64` | Smallest element, or `none()` if empty. |
| `avg` | `pub fn avg(self: *Vector<f64>) -> ?f64` | Arithmetic mean, or `none()` if empty. |

```glide
fn main() -> i32 {
    let v: *Vector<f64> = Vector::new();
    v.push_all!(2.0, 4.0, 6.0);
    println!(v.sum());                          // 12.0
    match v.avg() { some(x) => println!(x), none() => {}, }  // 4.0
    match v.max() { some(x) => println!(x), none() => {}, }  // 6.0
    match v.min() { some(x) => println!(x), none() => {}, }  // 2.0
    return 0;
}
```

### `Vector<string>`

| Method | Signature | Description |
| --- | --- | --- |
| `join` | `pub fn join(self: *Vector<string>, sep: string) -> string` | Concatenate elements with `sep` between them. Empty → `""`. |
| `concat` | `pub fn concat(self: *Vector<string>) -> string` | Concatenate elements with no separator. Empty → `""`. |
| `max` | `pub fn max(self: *Vector<string>) -> ?string` | Lexicographically largest element, or `none()`. |
| `min` | `pub fn min(self: *Vector<string>) -> ?string` | Lexicographically smallest element, or `none()`. |

```glide
fn main() -> i32 {
    let v: *Vector<string> = Vector::new();
    v.push_all!("apple", "banana", "cherry");
    println!(v.join(", "));   // apple, banana, cherry
    println!(v.concat());     // applebananacherry
    match v.max() { some(s) => println!(s), none() => {}, }  // cherry
    match v.min() { some(s) => println!(s), none() => {}, }  // apple
    return 0;
}
```

> [!note]
> `max`/`min` on `Vector<string>` compare lexicographically via the string
> `cmp` ordering (byte order), so they are case-sensitive: uppercase letters
> sort before lowercase. `join` on a single-element vector returns that element
> with no separator added.

### `Vector<bool>`

| Method | Signature | Description |
| --- | --- | --- |
| `count_true` | `pub fn count_true(self: *Vector<bool>) -> i32` | Number of `true` elements. |
| `count_false` | `pub fn count_false(self: *Vector<bool>) -> i32` | Number of `false` elements. |
| `all_true` | `pub fn all_true(self: *Vector<bool>) -> bool` | `true` if every element is `true`. Empty → `true` (vacuous truth). |
| `any_true` | `pub fn any_true(self: *Vector<bool>) -> bool` | `true` if at least one element is `true`. Empty → `false`. |

```glide
fn main() -> i32 {
    let v: *Vector<bool> = Vector::new();
    v.push_all!(true, false, true, true);
    println!(v.count_true());    // 3
    println!(v.count_false());   // 1
    println!(v.all_true());      // false
    println!(v.any_true());      // true
    return 0;
}
```

## Empty-vector conventions

Reducers that can't produce a sensible value on an empty vector return `?T`;
the additive/boolean ones use fixed identities. Memorise these to avoid
surprises:

| Call | Empty result |
| --- | --- |
| `sum` (i32/f64) | `0` / `0.0` |
| `max` / `min` / `avg` | `none()` |
| `all` (combinator) / `all_true` | `true` (vacuous truth) |
| `any` (combinator) / `any_true` | `false` |
| `count_true` / `count_false` | `0` |
| `join` / `concat` | `""` |

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    println!(v.sum());        // 0
    match v.max() {
        some(x) => println!(x),
        none()  => println!("empty max"),   // taken
    }

    let b: *Vector<bool> = Vector::new();
    println!(b.all_true());   // true  (vacuous truth)
    println!(b.any_true());   // false
    return 0;
}
```

## See also

- [Strings](/book/13-strings) — `concat`/`cmp`/`split` used by `Vector<string>`.
- [Slices](/book/15-slices) — the `[]T` view from `as_slice()`, range slicing,
  and `as_bytes()`.
- [Prelude](/book/12-prelude) — `some`/`none` and the `?T` Option type that
  `find`/`max`/`min`/`avg` return.
