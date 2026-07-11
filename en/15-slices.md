<!-- desc: Slices — Glide's fat-pointer views: []T as { *T ptr; usize len }, v.as_slice(), s.as_bytes(), range slicing base[lo..hi] / [lo..=hi], bounds-checked indexing, and why a view can never outlive its source. -->

# Slices

A **slice** is a borrowed window onto a run of elements someone else owns. It is
a *fat pointer* — literally the struct

```glide
struct []T {
    ptr: *T,       // where the elements start
    len: usize,    // how many there are
}
```

— a pointer paired with a length, written `[]T`. A slice owns nothing: it does
not allocate, does not copy, and is never freed. It simply names "these `len`
elements, starting here". That makes slicing **zero-copy** — taking a view is a
two-word struct copy, no matter how many elements it spans.

> [!learn]
> What a slice is (a `{ ptr, len }` fat pointer) and how it differs from an
> owning `Vector`. The four ways to make one — `v.as_slice()`, `s.as_bytes()`,
> and range slicing `base[lo..hi]` / `[lo..=hi]`. Why indexing a slice is
> bounds-checked and panics out of range. And the one rule that keeps slices
> safe without a single lifetime annotation: **a view can never outlive its
> source**.

## Import

No import needed — `[]T` is a built-in type, like `*T` and `?T`.

## The two fields

A slice is a plain two-field struct, and both fields are readable: `.ptr` is the
pointer to the first element, `.len` is the count.

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    defer v.free();
    v.push_all!(10, 20, 30, 40);

    let sl: []i32 = v.as_slice();   // fat pointer over v's buffer
    println!(sl.len);               // 4
    println!(sl[0]);                // 10
    println!(sl[3]);                // 40
    return 0;
}
```

> [!mistake]
> The length is a **field**, not a method: write `sl.len`, not `sl.len()`. A
> slice is a struct, so `sl.len` reads the second word directly. Adding the
> parentheses tries to *call* an integer and fails to compile. (Contrast with
> `Vector`, where `v.len()` **is** a method.)

## Making a slice

There are four ways to obtain a slice, and none of them copies the elements.

| Form | Result | View kind |
| --- | --- | --- |
| `v.as_slice()` | `[]T` over a `Vector<T>`'s buffer | **exclusive** |
| `s.as_bytes()` | `[]u8` over a string's UTF-8 bytes | **shared** |
| `base[lo..hi]` | `[]T` subview, half-open `[lo, hi)` | inherits the base |
| `base[lo..=hi]` | `[]T` subview, inclusive `[lo, hi]` | inherits the base |

### `v.as_slice()` — a view over a Vector

`as_slice()` hands you a `[]T` that points straight at the vector's heap buffer.
No allocation, no copy — `ptr` is the vector's `data`, `len` is its length. See
[Vectors](/book/14-vectors) for the owning side of this relationship.

Because the view aliases the live buffer, `as_slice()` takes an **exclusive**
borrow: while the slice is alive you may read *through* it, but you may not touch
the vector directly (more on that below).

### `s.as_bytes()` — a view over a string's bytes

`as_bytes()` gives a `[]u8` over the string's UTF-8 storage — again zero-copy,
sharing the exact bytes the string holds. Since a `string` is immutable, this is
a **shared** view: taking it does not stop you from *reading* the string.

```glide
fn main() -> i32 {
    let s: string = "hello";
    let b: []u8 = s.as_bytes();      // zero-copy view of the UTF-8 bytes
    println!(b.len);                 // 5
    println!(b[0]);                  // 104  ('h')

    let word: []u8 = s[1..4];        // s[lo..hi] on a string -> []u8
    println!(word.len);              // 3    ('e', 'l', 'l')
    println!(word[0]);               // 101  ('e')
    return 0;
}
```

> [!note]
> Indexing a `[]u8` yields a raw byte (`u8`), so `println!(b[0])` prints the
> code value `104`, not the character `h`. The bytes are UTF-8 exactly as the
> string stores them; multi-byte characters occupy more than one slot, just as
> with string indexing in [Strings](/book/13-strings).

### Range slicing — `base[lo..hi]` and `base[lo..=hi]`

A **range index** slices out a subview. `lo..hi` is **half-open** — it includes
`lo` and excludes `hi`, so its length is `hi - lo`. `lo..=hi` is **inclusive** —
it includes `hi`, so its length is `hi - lo + 1`. Either form is zero-copy: the
result is a `[]T` whose `ptr` is offset into the base and whose `len` is the
span.

```glide
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    defer v.free();
    v.push_all!(10, 20, 30, 40, 50);

    let sl: []i32 = v.as_slice();
    let mid: []i32 = sl[1..3];       // half-open [1, 3): indices 1, 2
    println!(mid.len);               // 2
    println!(mid[0]);                // 20
    println!(mid[1]);                // 30

    let inc: []i32 = sl[1..=3];      // inclusive: indices 1, 2, 3
    println!(inc.len);               // 3
    println!(inc[2]);                // 40
    return 0;
}
```

You can range a `Vector`, another slice, or — the standout case — a **string**.
On a string, `s[lo..hi]` produces a `[]u8` byte view with **no allocation**:
this is Glide's answer to Rust's `&str`, and it carries **no lifetime
annotation**. Where `substring(a, b)` copies the bytes into a fresh `string`,
`s[a..b]` just points at them.

> [!tip]
> Reach for `s[lo..hi]` when you want to *inspect* a run of bytes — scan, match,
> compare — without paying for a copy. Reach for `s.substring(lo, hi)` when you
> need an owned `string` you can keep, return, or store. The slice is the fast
> path; the substring is the durable one.

## Indexing is bounds-checked

Unlike a raw `*T` (or `Vector::get`, which trusts you), indexing a slice is
**bounds-checked at runtime**. A slice carries its `len`, so the check costs one
comparison — and a bad index **panics** instead of reading wild memory.

```glide title="element index out of range"
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    defer v.free();
    v.push_all!(1, 2, 3);
    let sl: []i32 = v.as_slice();
    println!(sl[5]);      // panic: slice index out of bounds
    return 0;
}
```

Range slicing is checked too, with its own message:

```glide title="range out of range"
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    defer v.free();
    v.push_all!(1, 2, 3);
    let sl: []i32 = v.as_slice();
    let bad: []i32 = sl[0..99];   // panic: slice range out of bounds
    return 0;
}
```

An empty range is fine and yields a zero-length slice: `sl[2..2]` has `len == 0`.

## Slices as parameters

Slices exist to be *passed*. A `[]T` parameter is the idiomatic way to write a
function that reads a sequence without caring whether the caller owns a
`Vector`, a sub-range, or a slice of a slice — they all flow in as the same
two-word value.

```glide
fn sum(s: []i32) -> i32 {
    let mut total: i32 = 0;
    for let i: i32 = 0; i < s.len; i++ { total = total + s[i]; }
    return total;
}

fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    defer v.free();
    v.push_all!(1, 2, 3, 4, 5);
    println!(sum(v.as_slice()));         // 15
    println!(sum(v.as_slice()[1..4]));   // 9  (2 + 3 + 4)
    return 0;
}
```

Note `sum` never allocates or frees: it borrows the elements for the length of
the call and hands nothing back. That is the whole point of a slice parameter.

## A view can never outlive its source

A slice is a **second-class borrow** (see the [memory model](/book/05-memory-model)
for the general rule). It flows *into* calls freely, but it can never flow
*out*: you cannot return a slice, and you cannot store one in a struct field.
That single restriction is why slices need **no lifetime
annotations** — the compiler doesn't have to track how long the view lives,
because the view is not allowed to escape the scope that made it.

Returning one is rejected:

```glide title="borrow-return-type"
fn first_three(v: *Vector<i32>) -> []i32 {
    return v.as_slice();
    // error: cannot return a borrow `[]i32` — borrows and slices flow into
    //        calls, never out; return `*T` or a value
}
```

Storing one in a field is rejected:

```glide title="borrow-in-field"
struct Window {
    data: []i32,
    // error: borrow/slice `[]i32` not allowed in struct field `data`
    //        (use `*T` instead)
}
```

And the source is frozen while a view of it is alive. Because `as_slice()` is an
**exclusive** borrow, the compiler forbids touching the vector — even reading
it — until the view is done:

```glide title="use-while-mut-borrowed"
fn main() -> i32 {
    let v: *Vector<i32> = Vector::new();
    defer v.free();
    v.push_all!(1, 2);
    let sl: []i32 = v.as_slice();
    v.push(3);            // error: cannot use `v` while `sl` mutably borrows it
    println!(sl[0]);
    return 0;
}
```

This is exactly the rule that makes slicing safe: if `v.push(3)` grew and
reallocated the buffer, `sl.ptr` would dangle. Forbidding the mutation while the
view is live closes that hole at compile time.

> [!note]
> The freeze lasts only as long as the view is actually **used** — a borrow dies
> at its last use, not at the end of the block. So reordering the program to
> finish with the slice *before* mutating the vector compiles cleanly:
>
> ```glide
> let sl: []i32 = v.as_slice();
> println!(sl[0]);    // last use of sl
> v.push(4);          // OK now — the view is dead, v is free to grow again
> ```

> [!tip]
> Because a slice can't escape, you never `free()` one and never worry about a
> dangling view surviving its buffer. To *keep* a run of elements, copy it into
> something owning: build a new `Vector`, or use `s.substring(lo, hi)` for a
> string. The slice is a lens for the duration of a call — nothing more.

## Slicing raw pointers (escape hatch)

Range slicing also works on a bare `*T`, which is how the low-level layer builds
a slice over memory it manages by hand (an arena, a `malloc` block, an FFI
buffer). There is no owner to borrow-check here, so the safety is on you — the
pointer must really cover the range.

```glide
fn main() -> i32 {
    let p: *i32 = malloc(16) as *i32;
    p[0] = 10; p[1] = 20; p[2] = 30; p[3] = 40;

    let sl: []i32 = p[1..3];   // { p + 1, 2 } — untracked, manual layer
    println!(sl.len);          // 2
    println!(sl[0]);           // 20

    free(p as *u8);
    return 0;
}
```

The `[]T` you get still bounds-checks *its own* indices against `len`, but
nothing verifies that `len` fits the underlying allocation — that guarantee only
comes with `as_slice()` / `as_bytes()`, which read the length from a real owner.

> [!recap]
> A slice `[]T` is a fat pointer `{ ptr, len }` — a zero-copy, non-owning window
> onto elements someone else holds. Make one with `v.as_slice()` (exclusive view
> of a Vector), `s.as_bytes()` (shared `[]u8` view of a string's UTF-8), or a
> range index `base[lo..hi]` (half-open) / `base[lo..=hi]` (inclusive). On a
> string, `s[lo..hi]` is Glide's `&str` — a byte view with no lifetime and no
> copy. Read `.len` as a **field** and index with `sl[i]`, which is
> bounds-checked and **panics** out of range. A slice is a second-class borrow:
> it flows into calls but never out, can't be returned or stored in a field, and
> freezes its source while it's live — which is why Glide needs zero lifetime
> annotations to keep views safe.

## See also

- [Vectors](/book/14-vectors) — the owning `Vector<T>` that `as_slice()` views.
- [Strings](/book/13-strings) — `as_bytes` / `s[lo..hi]` byte views and
  `substring` for the owning copy.
- [Memory model](/book/05-memory-model) — borrows, second-class borrows, and why
  Glide has no lifetime annotations.
