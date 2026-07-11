<!-- desc: Reference for Glide's string-keyed HashMap<V> and string StringSet collections: insert, get, remove, iteration snapshots (keys/values/entries), map_values, and lifetime management. -->

# HashMap & Set

Glide's standard library ships two associative containers, both keyed by `string`: a generic
`HashMap<V>` (open addressing, linear probing, automatic 75%-load resize) and a `StringSet`
built on top of it. Both own their slot buffers, and a local one is **owned by its binding and
auto-drops at the end of its scope** — you never call `free()` yourself, and there is no leak to
guard against.

## Import

```glide
import stdlib::hashmap::*;   // HashMap<V>, Pair<K, V>
import stdlib::set::*;       // StringSet (also re-exports hashmap)
```

> [!note]
> `Pair<K, V>` is a built-in (`pub struct Pair { pub first: K, pub second: V }`) and is what
> `HashMap::entries` returns. `StringSet` lives in `stdlib::set` and pulls in `stdlib::hashmap`
> for you.

> [!tip]
> `Vector<T>` (used by `keys`/`values`/`entries` and as bucket values for grouping) and the
> `string` methods (`split`, `substring`, `eq`, …) used throughout these examples are documented on
> their own reference pages. Both keys and `StringSet` members are `string`, so anything you can
> hash by must be expressible as a string.

---

## HashMap&lt;V&gt;

A hash map from `string` keys to `V` values. Keys are stored by value, so the caller's strings
can be freed independently. All operations except `resize` are amortised O(1); `resize` is O(n).

```glide
pub struct HashMap<V> {
    keys: *string,      // slot keys (valid where occupied[i])
    values: *V,         // slot values (valid where occupied[i])
    occupied: *bool,    // per-slot occupancy flag for probing
    len: i32,           // number of live entries
    cap: i32,           // allocation size in slots (power of two once non-zero)
    is_arena: bool,     // true when bump-allocated by the active arena
}
```

The struct fields are internal; interact with the map through its methods.

### Construction & lifetime

| Method | Signature | Description |
| --- | --- | --- |
| `new` | `fn new() -> *HashMap<V>` | Empty map with **no allocation**. The first `insert` allocates the table. |
| `free` | `fn free(self: *HashMap<V>)` | Releases the three slot buffers and the struct. **You rarely call this** — a local map auto-drops at scope end. No-op for arena-backed maps. |

```glide
import stdlib::hashmap::*;

fn main() -> i32 {
    let m: *HashMap<i32> = HashMap::new();
    m.insert("one", 1);
    println!("one ->", m.get("one"));   // 1
    return 0;
}
```

> [!note]
> The binding owns the map, so it frees itself — slot buffers and all — when the scope ends: no
> `defer`, no `free()`. Writing *through* the pointer (`m.insert(…)`) is fine on a plain `let`;
> only **reassigning** the binding itself (`m = HashMap::new()`) needs `let mut`.
> Arena-allocated maps ignore `free()` because the arena reclaims them in bulk.

### Inserting & reading

| Method | Signature | Description |
| --- | --- | --- |
| `insert` | `fn insert(self: *HashMap<V>, k: string, v: V)` | Bind `k` to `v`, replacing any existing value. Triggers a resize at 75% load. |
| `insert_if_absent` | `fn insert_if_absent(self: *HashMap<V>, k: string, v: V) -> bool` | Insert `v` only when `k` is absent; returns `true` if it inserted, `false` if `k` already had a value (left unchanged). |
| `get` | `fn get(self: *HashMap<V>, k: string) -> V` | Read the value bound to `k`. **Undefined behaviour if `k` is absent** — guard with `contains` first. |
| `get_or` | `fn get_or(self: *HashMap<V>, k: string, default: V) -> V` | Read the value bound to `k`, or return `default` when `k` is absent. Avoids the `contains` + `get` two-step. |
| `contains` | `fn contains(self: *HashMap<V>, k: string) -> bool` | `true` when `k` is bound to a value. |
| `remove` | `fn remove(self: *HashMap<V>, k: string) -> bool` | Remove the entry for `k`; returns `true` if anything was removed. |

```glide
m.insert("count", 1);
m.insert("count", 2);          // overwrite — keys are unique
println!(m.get("count"));      // 2

if m.contains("count") {
    let n: i32 = m.get("count");
}

let was_present: bool = m.remove("count");   // true
let again: bool      = m.remove("count");    // false
```

> [!mistake]
> `get` does **not** check membership — calling `m.get("missing")` reads from an undefined slot.
> Always `if m.contains(k) { ... m.get(k) ... }`, or track presence via `insert`/`remove`'s
> return values.

For the common "read or fall back" case, `get_or` collapses the `contains`/`get` guard into one
call, returning `default` when `k` is absent:

```glide
import stdlib::hashmap::*;

fn main() -> i32 {
    let m: *HashMap<i32> = HashMap::new();
    m.insert("hits", 5);

    println!("hits:", m.get_or("hits", 0));     // 5
    println!("misses:", m.get_or("misses", 0)); // 0  (default)
    return 0;
}
```

`insert_if_absent` is the write-side companion: it binds `k` only when the key is missing and
reports whether it actually inserted, leaving any existing value untouched:

```glide
import stdlib::hashmap::*;

fn main() -> i32 {
    let m: *HashMap<i32> = HashMap::new();
    m.insert("a", 1);

    let n = m.get_or("a", 0);          // 1
    let z = m.get_or("missing", -1);   // -1

    let kept: bool  = m.insert_if_absent("a", 99);   // false; "a" stays 1
    let added: bool = m.insert_if_absent("b", 2);    // true
    println!(m.get("a"), m.get("b"));  // 1 2
    return 0;
}
```

> [!note]
> `remove` keeps the probe chain intact by re-inserting every entry that followed the deleted slot,
> so lookups after a removal still resolve correctly. It returns `false` (without touching the map)
> when `k` is absent or the table was never allocated.

A common pattern — accumulating counts — combines `contains`, `get`, and `insert`:

```glide
import stdlib::hashmap::*;

fn main() -> i32 {
    let counts: *HashMap<i32> = HashMap::new();

    let text: string = "the cat the dog the cat";
    let words: *Vector<string> = text.split(" ");
    for let i: i32 = 0; i < words.len(); i++ {
        let w: string = words.get(i);
        if counts.contains(w) {
            counts.insert(w, counts.get(w) + 1);
        } else {
            counts.insert(w, 1);
        }
    }
    println!("the:", counts.get("the"));   // 3
    println!("cat:", counts.get("cat"));   // 2
    return 0;
}
```

### Size & state

| Method | Signature | Description |
| --- | --- | --- |
| `len` | `fn len(self: *HashMap<V>) -> i32` | Number of live entries. |
| `is_empty` | `fn is_empty(self: *HashMap<V>) -> bool` | `true` when the map holds zero entries. |
| `cap` | `fn cap(self: *HashMap<V>) -> i32` | Allocated slot count (power of two once non-zero). `0` before the first insert, `8` after. For diagnostics — most callers want `len()`. |
| `clear` | `fn clear(self: *HashMap<V>)` | Drop every entry. Capacity is preserved, so subsequent inserts don't re-allocate. |

```glide
let m: *HashMap<i32> = HashMap::new();
m.cap();                 // 0  (no allocation yet)
m.insert("a", 1);
m.cap();                 // 8  (initial table size)
m.insert("b", 2);
m.len();                 // 2
m.is_empty();            // false
m.clear();
m.len();                 // 0
m.is_empty();            // true
```

The table doubles whenever an insert would push the load past 75% (`len * 4 >= cap * 3`). The
first insert allocates 8 slots; the 7th distinct key trips the threshold (`7*4 >= 8*3`) and grows
the table to 16:

```glide
import stdlib::hashmap::*;

fn main() -> i32 {
    let m: *HashMap<i32> = HashMap::new();

    println!("cap before insert:", m.cap());   // 0
    m.insert("a", 1);
    println!("cap after 1:", m.cap());          // 8
    m.insert("b", 2);
    m.insert("c", 3);
    m.insert("d", 4);
    m.insert("e", 5);
    m.insert("f", 6);
    m.insert("g", 7);   // 7th of 8 slots trips the resize -> 16
    println!("cap after 7:", m.cap());          // 16
    println!("len:", m.len());                  // 7
    return 0;
}
```

> [!tip]
> There is no public `resize` / `reserve` — the table sizes itself. If you must reuse a map across
> phases, prefer `clear()` (keeps the slot buffers) over `free()` + `new()` (re-allocates from
> scratch).

### Iteration snapshots

These methods each return a freshly allocated `Vector`. Order is **slot order**, which is
unspecified relative to insertion order. `keys()`, `values()`, and `entries()` share the same
slot order, so index-paired iteration is meaningful within a single moment in time.

| Method | Signature | Description |
| --- | --- | --- |
| `keys` | `fn keys(self: *HashMap<V>) -> *Vector<string>` | Snapshot every live key. |
| `values` | `fn values(self: *HashMap<V>) -> *Vector<V>` | Snapshot every live value (same order as `keys`). |
| `entries` | `fn entries(self: *HashMap<V>) -> *Vector<*Pair<string, V>>` | Snapshot every `(key, value)` as a `Pair`. |

```glide
import stdlib::hashmap::*;

fn main() -> i32 {
    let m: *HashMap<i32> = HashMap::new();
    m.insert("a", 1);
    m.insert("b", 2);

    let ks: *Vector<string> = m.keys();
    for let i: i32 = 0; i < ks.len(); i++ { println!(ks.get(i)); }

    let vs: *Vector<i32> = m.values();
    println!("sum:", vs.sum());          // 3

    let es: *Vector<*Pair<string, i32>> = m.entries();
    for let i: i32 = 0; i < es.len(); i++ {
        let p: *Pair<string, i32> = es.get(i);
        println!(p.first, "->", p.second);
    }
    return 0;
}
```

> [!note]
> The `Vector` that `keys()`/`values()`/`entries()` returns is yours and auto-drops at scope end —
> no `free()`. The catch is `entries()`: each `Pair` inside is separately heap-allocated, and
> auto-drop reclaims the Vector's slots but **not** those `Pair` structs — free them explicitly if
> the map is large enough that it matters.

`keys()` and `values()` are emitted in the same slot order, so a single index loop walks both as
matched pairs (as long as you don't mutate the map between snapshots):

```glide
import stdlib::hashmap::*;

fn main() -> i32 {
    let m: *HashMap<i32> = HashMap::new();
    m.insert("a", 1);
    m.insert("b", 2);
    m.insert("c", 3);

    let ks: *Vector<string> = m.keys();
    let vs: *Vector<i32> = m.values();
    for let i: i32 = 0; i < ks.len(); i++ {
        println!(ks.get(i), "=", vs.get(i));
    }
    return 0;
}
```

`entries()` rolls both into one `Pair` per slot — handy when you want to pass `(key, value)`
around as a unit or reduce over them:

```glide
import stdlib::hashmap::*;

fn main() -> i32 {
    let m: *HashMap<i32> = HashMap::new();
    m.insert("a", 1);
    m.insert("b", 2);
    m.insert("c", 3);

    let es: *Vector<*Pair<string, i32>> = m.entries();
    let mut total: i32 = 0;
    for let i: i32 = 0; i < es.len(); i++ {
        let p: *Pair<string, i32> = es.get(i);
        total = total + p.second;
    }
    println!("sum of values:", total);   // 6
    return 0;
}
```

> [!mistake]
> The slot order is **not** insertion order and is not stable across mutations. Never persist or
> compare a `keys()`/`entries()` ordering — re-snapshot after any `insert`/`remove`, and never pair
> a `keys()` from one moment with a `values()` from another.

### Transforming values

| Method | Signature | Description |
| --- | --- | --- |
| `map_values` | `fn map_values<U>(self: *HashMap<V>, f: fn(V) -> U) -> *HashMap<U>` | Apply `f` to every value, producing a **new** map with the same keys and transformed values. The original is unchanged. |

```glide
import stdlib::hashmap::*;

fn square(x: i32) -> i32 { return x * x; }

fn main() -> i32 {
    let m: *HashMap<i32> = HashMap::new();
    m.insert("a", 2);
    m.insert("b", 3);

    let m2: *HashMap<i32> = m.map_values(square);
    println!("b squared:", m2.get("b"));   // 9
    return 0;
}
```

`map_values` is generic over the output type `U`, so the result map can hold a different value
type than the source. Here `fn(i32) -> string` turns a count map into a label map while leaving
the original untouched:

```glide
import stdlib::hashmap::*;

fn label(x: i32) -> string { return format!("v=${x}"); }

fn main() -> i32 {
    let m: *HashMap<i32> = HashMap::new();
    m.insert("a", 10);
    m.insert("b", 20);

    let labels: *HashMap<string> = m.map_values(label);

    println!(labels.get("a"));   // v=10
    println!(labels.get("b"));   // v=20
    println!(m.get("a"));        // 10  (source unchanged)
    return 0;
}
```

### Worked example: grouping

A `HashMap` whose value type is itself a `*Vector<V>` is the canonical "group-by" structure.
Initialise an empty bucket the first time a key appears, then push into it:

```glide
import stdlib::hashmap::*;

fn main() -> i32 {
    let groups: *HashMap<*Vector<string>> = HashMap::new();

    let words: *Vector<string> = "apple ant bee bird cat".split(" ");
    for let i: i32 = 0; i < words.len(); i++ {
        let w: string = words.get(i);
        let key: string = w.substring(0, 1);   // group by first letter
        if !groups.contains(key) {
            let empty: *Vector<string> = Vector::new();
            groups.insert(key, empty);
        }
        let bucket: *Vector<string> = groups.get(key);
        bucket.push(w);
    }

    let ks: *Vector<string> = groups.keys();
    for let i: i32 = 0; i < ks.len(); i++ {
        let k: string = ks.get(i);
        let b: *Vector<string> = groups.get(k);
        println!(k, "->", b.len());   // a -> 2, b -> 2, c -> 1
    }
    return 0;
}
```

> [!note]
> `groups.get(key)` returns the **same** Vector pointer stored in the slot, not a copy — pushing
> into it mutates the bucket in place. Note the bucket is built through an annotated local
> (`let empty: *Vector<string> = Vector::new();`) rather than an inline `groups.insert(key,
> Vector::new())`: a bare `Vector::new()` in argument position has no element type to infer from.
> Auto-drop reclaims `groups` (the table) at scope end, but it does **not** reach into the map's
> values — the bucket Vectors are yours, so free each one by hand if a long-lived map makes it
> worth it.

---

## StringSet

A set of strings, backed by `HashMap<bool>`. Insertion and removal report whether the set
actually changed, which makes deduplication a one-liner.

```glide
pub struct StringSet {
    m: *HashMap<bool>,   // internal backing map
}
```

| Method | Signature | Description |
| --- | --- | --- |
| `new` | `fn new() -> *StringSet` | Create an empty string set. |
| `insert` | `fn insert(self: *StringSet, k: string) -> bool` | Insert `k`; returns `true` when it was **not** already present. |
| `contains` | `fn contains(self: *StringSet, k: string) -> bool` | `true` when `k` is present. |
| `remove` | `fn remove(self: *StringSet, k: string) -> bool` | Remove `k`; returns `true` when it was present. |
| `len` | `fn len(self: *StringSet) -> i32` | Number of keys currently held. |
| `clear` | `fn clear(self: *StringSet)` | Remove every key while preserving the internal map allocation. |
| `free` | `fn free(self: *StringSet)` | Release the internal map and the set struct. **Rarely needed** — a local set auto-drops at scope end. |

```glide
import stdlib::set::*;

fn main() -> i32 {
    let s: *StringSet = StringSet::new();

    let added: bool = s.insert("apple");   // true
    let again: bool = s.insert("apple");   // false (already there)
    println!(added, again);

    s.insert("banana");
    println!("has apple:", s.contains("apple"));   // true
    println!("has grape:", s.contains("grape"));   // false
    println!("len:", s.len());                     // 2

    let removed: bool = s.remove("banana");        // true
    let removed2: bool = s.remove("banana");       // false
    println!(removed, removed2);

    s.clear();
    println!("len:", s.len());                     // 0
    return 0;
}
```

The boolean return from `insert` makes set-based deduplication concise — increment a counter only
when the value is genuinely new:

```glide
import stdlib::set::*;

fn main() -> i32 {
    let seen: *StringSet = StringSet::new();

    let words: *Vector<string> = "the cat the dog the cat".split(" ");
    let mut unique: i32 = 0;
    for let i: i32 = 0; i < words.len(); i++ {
        if seen.insert(words.get(i)) { unique = unique + 1; }
    }
    println!("unique words:", unique);   // 3
    return 0;
}
```

Set membership shines for intersection / difference. Because `StringSet` has no iterator, drive
the comparison from a known list of candidates and test each with `contains`:

```glide
import stdlib::set::*;

fn main() -> i32 {
    let a: *StringSet = StringSet::new();
    let b: *StringSet = StringSet::new();

    a.insert("x"); a.insert("y"); a.insert("z");
    b.insert("y"); b.insert("z"); b.insert("w");

    let common: *StringSet = StringSet::new();

    let items: *Vector<string> = "x y z".split(" ");
    for let i: i32 = 0; i < items.len(); i++ {
        let it: string = items.get(i);
        if a.contains(it) && b.contains(it) {
            common.insert(it);
        }
    }
    println!("intersection size:", common.len());   // 2 (y, z)
    return 0;
}
```

> [!note]
> `StringSet` deliberately exposes no iteration methods (no `keys()`/`len()`-paired walk). If you
> need to enumerate the members, either keep a parallel `*Vector<string>` of inserted keys, or use
> a `HashMap<bool>` directly and call its `keys()`. The intersection example above sidesteps this
> by iterating a separate candidate list rather than the set itself.

---

## Pair&lt;K, V&gt;

Returned by `HashMap::entries`. A minimal two-field tuple (Glide has no anonymous tuples yet).

```glide
pub struct Pair<K, V> {
    pub first: K,
    pub second: V,
}

pub fn new(first: K, second: V) -> *Pair<K, V>   // Pair::new(...)
```

Both fields are public; read them directly:

```glide
let p: *Pair<i32, string> = Pair::new(42, "answer");
p.first;     // 42
p.second;    // "answer"
```

---

## Lifetime & allocation notes

> [!tip]
> A local `HashMap`/`StringSet` auto-drops at the end of its scope — the compiler inserts the
> `free()` for you on every exit path, so you never write `defer x.free()`. The one thing
> auto-drop can't see is heap you own *through* a map: the bucket Vectors of a
> `HashMap<*Vector<T>>` and the `Pair` structs from `entries()` are yours to free by hand. Both
> containers may also be **arena-allocated** when the active palloc arena is set (the LSP path);
> in that mode `free()` is a no-op and the arena reclaims everything in bulk.

> [!mistake]
> `clear()` preserves capacity; `free()` releases it and invalidates the pointer. Reach for
> `clear()` to reuse a map within its scope — you don't need `free()` for cleanup, auto-drop
> handles that. Calling `free()` explicitly isn't a double-free (the compiler suppresses its own
> auto-free once it sees yours), but after any `free()` the pointer is dangling — never touch it
> again.
