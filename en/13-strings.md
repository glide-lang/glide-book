<!-- desc: Reference for Glide's built-in string type: inspection, search, slicing, splitting, transformation, and parsing methods. -->

# Strings

`string` is a built-in primitive in Glide. A `string` is an immutable, UTF-8
encoded byte sequence. All methods listed here are declared with
`impl string { ... }` and operate on raw bytes — index offsets, `len`, and
`cmp` are byte-based, so ASCII behaves intuitively while multi-byte UTF-8
sequences sort and index by their raw bytes.

> [!note]
> A `string` carries a length header just before its bytes (an SDS-style
> layout), so `.len()` is an **O(1)** read rather than a byte scan, and
> equality/concatenation use that stored length. This is a performance property
> only — behaviour is unchanged, and a `string` still passes to C as a
> NUL-terminated `const char*`.

> [!note]
> Strings are immutable. Every transforming method (`trim`, `replace`,
> `to_upper`, `repeat`, `concat`, …) returns a **new** `string` rather than
> mutating in place.

## Import

No import needed — `string` is a built-in primitive type. Methods are always in
scope.

```glide
fn main() -> i32 {
    let s: string = "hello";
    println!(s.len());   // 5
    return 0;
}
```

## Method catalog

The full public surface of `impl string`, plus the runtime helpers
(`len`/`at`/`eq`/`concat`/`substring`) that the methods build on:

| Method | Signature | Returns |
| --- | --- | --- |
| `is_empty` | `pub fn is_empty(self: string) -> bool` | `bool` |
| `len` | runtime — `self.len()` | `i32` (bytes) |
| `eq` | runtime — `self.eq(other)` | `bool` |
| `at` | runtime — `self.at(i)` | `char` |
| `cmp` | `pub fn cmp(self: string, other: string) -> i32` | `i32` (sign) |
| `contains` | `pub fn contains(self: string, sub: string) -> bool` | `bool` |
| `index_of` | `pub fn index_of(self: string, sub: string) -> i32` | `i32` (`-1` if absent) |
| `starts_with` | `pub fn starts_with(self: string, pre: string) -> bool` | `bool` |
| `ends_with` | `pub fn ends_with(self: string, suf: string) -> bool` | `bool` |
| `substring` | runtime — `self.substring(a, b)` | `string` |
| `split` | `pub fn split(self: string, sep: string) -> *Vector<string>` | `*Vector<string>` |
| `replace` | `pub fn replace(self: string, find: string, repl: string) -> string` | `string` |
| `trim` | `pub fn trim(self: string) -> string` | `string` |
| `trim_left` | `pub fn trim_left(self: string) -> string` | `string` |
| `trim_right` | `pub fn trim_right(self: string) -> string` | `string` |
| `to_upper` | `pub fn to_upper(self: string) -> string` | `string` |
| `to_lower` | `pub fn to_lower(self: string) -> string` | `string` |
| `repeat` | `pub fn repeat(self: string, n: i32) -> string` | `string` |
| `reverse` | `pub fn reverse(self: string) -> string` | `string` |
| `concat` | runtime — `self.concat(other)` (also `a + b`) | `string` |
| `as_bytes` | `pub fn as_bytes(self: string) -> []u8` | `[]u8` (zero-copy view) |
| `parse_int` | `pub fn parse_int(self: string) -> i32` | `i32` (`0` on failure) |
| `try_parse_int` | `pub fn try_parse_int(self: string) -> !i32` | `!i32` |
| `try_parse_float` | `pub fn try_parse_float(self: string) -> !f64` | `!f64` |
| `try_parse_bool` | `pub fn try_parse_bool(self: string) -> !bool` | `!bool` |

## Inspection & comparison

| Method | Signature | Description |
| --- | --- | --- |
| `is_empty` | `pub fn is_empty(self: string) -> bool` | `true` when the string has zero bytes. |
| `len` | runtime helper — `self.len()` | Length of the string in **bytes** (not code points). Stored in the string's header, so this is O(1). |
| `eq` | runtime helper — `self.eq(other)` | Byte-exact equality; returns `bool`. |
| `at` | runtime helper — `self.at(i)` | Byte at offset `i` as a `char`; use `.to_int()` for its code value. |
| `cmp` | `pub fn cmp(self: string, other: string) -> i32` | Lexicographic byte comparison: negative if `self` sorts first, `0` if equal, positive if after. |

`is_empty` is just `self.len() == 0`:

```glide
"".is_empty();        // true
" ".is_empty();       // false  (a space is a byte)
"abc".is_empty();     // false
```

`cmp` compares byte-by-byte. For ASCII this matches code-point order; on a
prefix match, the longer string sorts after the shorter. The source returns
exactly `-1`, `0`, or `1`:

```glide
"apple".cmp("banana");   // -1
"banana".cmp("apple");   //  1
"apple".cmp("apple");    //  0
"apple".cmp("app");      //  1   (longer wins on prefix match)
```

> [!note]
> `==` and `!=` compare strings **by bytes** — `"a" == "b"` is a real value
> comparison, and the ordering operators `< <= > >=` are wired to the built-in
> `cmp`. (The old pointer-equality footgun and the `string-eq-op` lint are gone.)
> `.eq(other)` and `.cmp(other)` are still available as explicit method calls;
> reach for `.cmp` directly when you want the three-way sign in one shot.

The operators are the everyday idiom:

```glide
fn main() -> i32 {
    println!("abc" == "abc");        // true
    println!("abc" != "xyz");        // true
    println!("apple" < "banana");    // true  (byte order)
    return 0;
}
```

`cmp` still earns its keep when you want all three outcomes from a single call —
branch on its sign with `if/else`:

```glide
fn order(a: string, b: string) -> string {
    if a < b { return "${a} < ${b}"; }
    if a > b { return "${a} > ${b}"; }
    return "${a} == ${b}";
}

fn main() -> i32 {
    println!(order("apple", "banana"));   // apple < banana
    println!(order("pear", "pear"));      // pear == pear
    return 0;
}
```

A combined inspection program — note `at(i)` yields a `char`, so call
`.to_int()` for its byte value:

```glide
fn main() -> i32 {
    let s: string = "hello";
    println!(s.len());            // 5
    println!(s.is_empty());       // false
    println!("".is_empty());      // true
    println!(s.eq("hello"));      // true
    println!("apple".cmp("banana"));  // -1
    let c: char = s.at(0);
    println!(c.to_int());         // 104 ('h')
    return 0;
}
```

## Searching

| Method | Signature | Description |
| --- | --- | --- |
| `contains` | `pub fn contains(self: string, sub: string) -> bool` | `true` when `sub` appears anywhere in `self`. |
| `index_of` | `pub fn index_of(self: string, sub: string) -> i32` | Byte offset of the first occurrence of `sub`, or `-1` if absent. Empty needle returns `0`. |
| `starts_with` | `pub fn starts_with(self: string, pre: string) -> bool` | `true` when `self` begins with `pre` byte-for-byte. |
| `ends_with` | `pub fn ends_with(self: string, suf: string) -> bool` | `true` when `self` ends with `suf` byte-for-byte. |

All four are case-sensitive. `contains` is defined as `self.index_of(sub) >= 0`.
`index_of` does a naive left-to-right byte scan and returns the offset of the
**first** match.

```glide
fn main() -> i32 {
    let url: string = "https://example.com/report.pdf";
    println!(url.contains("example"));        // true
    println!(url.index_of("example"));        // 8
    println!(url.index_of("missing"));        // -1
    println!(url.starts_with("https://"));    // true
    println!(url.ends_with(".pdf"));          // true
    println!(url.ends_with(".PDF"));          // false (case-sensitive)
    return 0;
}
```

> [!tip]
> To do a case-insensitive search, lower-case both sides first:
> `haystack.to_lower().contains(needle.to_lower())`.

```glide
fn icontains(hay: string, needle: string) -> bool {
    return hay.to_lower().contains(needle.to_lower());
}

fn main() -> i32 {
    println!(icontains("Report.PDF", "pdf"));   // true
    println!(icontains("Report.PDF", "xml"));   // false
    return 0;
}
```

> [!note]
> `index_of` returns `0` for an **empty** needle and `-1` when the needle is
> longer than the haystack. Because a hit can legitimately be at offset `0`,
> test with `>= 0` (which is what `contains` does), never with truthiness.

## Slicing & splitting

| Method | Signature | Description |
| --- | --- | --- |
| `substring` | runtime helper — `self.substring(a, b)` | Bytes in the half-open range `[a, b)`. |
| `split` | `pub fn split(self: string, sep: string) -> *Vector<string>` | Split on every occurrence of `sep`. Empty `sep` yields one slice per byte. |

`substring(a, b)` returns the bytes from offset `a` up to (but not including)
`b`.

`split` returns a `*Vector<string>` (see the
[Vector](./vector) reference for `.len()`, `.get(i)`, iteration, etc.). Two
adjacent separators produce an empty piece between them; an empty separator
splits into one slice per byte, which is handy for walking characters.

```glide
fn main() -> i32 {
    let s: string = "a,b,c";
    println!(s.substring(0, 1));   // "a"
    println!(s.substring(2, 3));   // "b"

    let parts: *Vector<string> = s.split(",");
    println!(parts.len());         // 3
    println!(parts.get(1));        // "b"

    let chars: *Vector<string> = "abc".split("");
    println!(chars.len());         // 3   ["a", "b", "c"]
    return 0;
}
```

```text
"a,,b".split(",").len();   // 3   (the middle piece is "")
```

### `split` → loop

The common idiom is `split` then iterate the resulting vector, trimming or
parsing each field:

```glide
fn main() -> i32 {
    let csv: string = "  alice , bob ,carol  ";
    let parts: *Vector<string> = csv.split(",");
    for let i: i32 = 0; i < parts.len(); i++ {
        let field: string = parts.get(i).trim();
        println!(i, field);
    }
    return 0;
}
```

```text
0 alice
1 bob
2 carol
```

### Walking bytes with `at`

For a single pass over bytes you don't need `split("")` — index with `at(i)`
and inspect the code value. This counts ASCII digits:

```glide
fn main() -> i32 {
    let s: string = "ab12c3";
    let mut digits: i32 = 0;
    for let i: i32 = 0; i < s.len(); i++ {
        let c: i32 = s.at(i).to_int();
        if c >= 48 && c <= 57 { digits = digits + 1; }
    }
    println!(digits);   // 3
    return 0;
}
```

## Transformation

Every method here returns a brand-new `string`.

| Method | Signature | Description |
| --- | --- | --- |
| `replace` | `pub fn replace(self: string, find: string, repl: string) -> string` | Replace every non-overlapping occurrence of `find` with `repl`. Empty `find` returns `self` unchanged. |
| `trim` | `pub fn trim(self: string) -> string` | Strip whitespace (space, tab, CR, LF, FF, VT) from both ends. |
| `trim_left` | `pub fn trim_left(self: string) -> string` | Strip leading whitespace only. |
| `trim_right` | `pub fn trim_right(self: string) -> string` | Strip trailing whitespace only. |
| `to_upper` | `pub fn to_upper(self: string) -> string` | Upper-case ASCII letters; non-ASCII bytes pass through unchanged. |
| `to_lower` | `pub fn to_lower(self: string) -> string` | Lower-case ASCII letters; non-ASCII bytes pass through unchanged. |
| `repeat` | `pub fn repeat(self: string, n: i32) -> string` | Concatenate `self` to itself `n` times. Returns `""` when `n <= 0`. |
| `reverse` | `pub fn reverse(self: string) -> string` | Return a new string with the characters in reverse order. Codepoint-aware: multi-byte UTF-8 characters are kept intact. |
| `concat` | runtime helper — `self.concat(other)` | Join two strings into a new string. The `+` operator lowers to this. |

`replace` matches left-to-right and is non-overlapping, so `"aaaa".replace("aa", "b")`
yields `"bb"`. The whitespace set recognised by `trim*` is space (0x20), tab
(0x09), LF (0x0A), CR (0x0D), FF (0x0C), and VT (0x0B).

`reverse` reverses by Unicode codepoint, not by byte, so multi-byte UTF-8
characters survive intact — `"áé".reverse()` is `"éá"`, never mojibake:

```glide
"abc".reverse();      // "cba"
"héllo".reverse();    // "olléh"
```

```glide
fn main() -> i32 {
    println!("hello world".replace("world", "there"));  // "hello there"
    println!("aaaa".replace("aa", "b"));                // "bb"

    println!("  hello  ".trim());        // "hello"
    println!("   hello".trim_left());    // "hello"
    println!("hello   ".trim_right());   // "hello"

    println!("Hello, World!".to_upper());  // "HELLO, WORLD!"
    println!("Hello, World!".to_lower());  // "hello, world!"

    println!("ab".repeat(3));   // "ababab"
    println!("-".repeat(10));   // "----------"

    println!("foo".concat("bar"));  // "foobar"
    return 0;
}
```

### Building strings

The idiomatic way to assemble text is **`${}` interpolation**: any `${expr}`
inside a string literal is spliced in, and it works in `println!`, `print!`, and
`format!` alike (they all lower to the same interpolation — `format!` just
returns the `string` instead of printing it). Interpolation accepts any
printable type, so you rarely need to convert or concatenate by hand:

```glide
fn main() -> i32 {
    let name: string = "world";
    let count: i32 = 42;
    println!("hello ${name}!");             // hello world!
    let line: string = format!("x = ${count}");
    println!(line);                         // x = 42
    return 0;
}
```

For gluing two strings the `+` operator (or the `concat` helper it calls)
returns a new string. A join with a separator guards the separator on the first
element:

```glide
fn join(parts: *Vector<string>, sep: string) -> string {
    let mut out: string = "";
    for let i: i32 = 0; i < parts.len(); i++ {
        if i > 0 { out = out + sep; }
        out = out + parts.get(i);
    }
    return out;
}

fn main() -> i32 {
    let words: *Vector<string> = "a,b,c".split(",");
    println!(join(words, "-"));   // "a-b-c"
    return 0;
}
```

> [!tip]
> Reach for `${}` interpolation before a chain of `+`/`concat` — it reads better
> and mixes in non-string values for free. `println!(a, b)` also space-separates
> its arguments for quick output.

> [!note]
> Each `+`/`concat` allocates a new string, so building a long string by repeated
> `out = out + ...` in a loop is O(n²) in the total length. It is fine for
> modest sizes; for hot paths, minimise the number of pieces. (Ephemeral
> intermediates are reclaimed automatically at zero cost — you never call
> `.free()` on a string.)

## Parsing

| Method | Signature | Description |
| --- | --- | --- |
| `parse_int` | `pub fn parse_int(self: string) -> i32` | Decimal integer parse with optional `+`/`-` sign. Returns `0` on **any** failure. |
| `try_parse_int` | `pub fn try_parse_int(self: string) -> !i32` | Like `parse_int` but reports failure as `err(...)`. |
| `try_parse_float` | `pub fn try_parse_float(self: string) -> !f64` | Parse a decimal float (sign, integer/fraction parts, optional `e` exponent). |
| `try_parse_bool` | `pub fn try_parse_bool(self: string) -> !bool` | Parse exactly `"true"` or `"false"` (case-sensitive). |

### `parse_int` vs `try_parse_int`

`parse_int` returns `0` for empty input, a lone sign, or any non-digit byte —
which is ambiguous with a legitimate `"0"`. Use `try_parse_int` when you must
distinguish "invalid input" from "the value really was 0".

```glide
"42".parse_int();      // 42
"-7".parse_int();      // -7
"abc".parse_int();     // 0   (and so does "0" — be careful)
```

`try_parse_int` surfaces the failure reason — `"empty string"`, `"no digits"`
(a lone sign), or `"non-digit byte"` — through the `!i32` result. Inspect it with
`.is_ok()` / `.is_err()`, pull the value with `.unwrap()` / the error with
`.unwrap_err()`, propagate with postfix `?`, or supply a fallback with `??`:

```glide
fn main() -> i32 {
    let r: !i32 = "42".try_parse_int();
    if r.is_ok() { println!(r.unwrap()); }   // 42

    let bad: !i32 = "abc".try_parse_int();
    if bad.is_err() { println!(bad.unwrap_err()); }   // "non-digit byte"
    return 0;
}
```

You can also `match` the result to handle both arms at once:

```glide
fn classify(s: string) -> string {
    let r: !i32 = s.try_parse_int();
    return match r {
        ok(v) => format!("ok: ${v}"),
        err(e) => format!("bad: ${e}"),
    };
}

fn main() -> i32 {
    println!(classify("42"));    // ok: 42
    println!(classify(""));      // bad: empty string
    println!(classify("-"));     // bad: no digits
    println!(classify("4x"));    // bad: non-digit byte
    return 0;
}
```

In a function (or `main`) returning `!T`, postfix `?` propagates the error and
`??` provides a default:

```glide
fn main() -> !i32 {
    let n: i32 = "100".try_parse_int()?;
    let m: i32 = "23".try_parse_int()?;
    println!(n + m);   // 123

    let port: i32 = "8080".try_parse_int() ?? 80;
    println!(port);    // 8080
    return ok(0);
}
```

### `try_parse_float`

Accepts an optional sign, an integer part, an optional fractional part
(`.NNN`), and an optional exponent (`e[+-]NNN` / `E[+-]NNN`). Either the integer
or the fractional part may be empty, but at least one digit must be present
overall. Failure modes: `"empty string"`, `"no digits"`, `"malformed exponent"`,
and `"non-digit byte"`.

```glide
"3.14".try_parse_float();    // ok(3.14)
".5".try_parse_float();      // ok(0.5)
"1e3".try_parse_float();     // ok(1000.0)
"1e".try_parse_float();      // err("malformed exponent")
"abc".try_parse_float();     // err("non-digit byte")
```

### `try_parse_bool`

Strictly `"true"` or `"false"`. Anything else — including `"True"`, `"1"`, or
`"yes"` — is rejected with `err("not a bool")`.

```glide
"true".try_parse_bool();    // ok(true)
"false".try_parse_bool();   // ok(false)
"yes".try_parse_bool();     // err("not a bool")
```

A program exercising `try_parse_float` and `try_parse_bool` with the result
methods:

```glide
fn main() -> i32 {
    let f: !f64 = "3.14".try_parse_float();
    if f.is_ok() { println!(f.unwrap()); }     // 3.14

    let g: !f64 = "1e3".try_parse_float();
    if g.is_ok() { println!(g.unwrap()); }     // 1000

    let bad: !f64 = "1e".try_parse_float();
    if bad.is_err() { println!(bad.unwrap_err()); } // malformed exponent

    let b: !bool = "true".try_parse_bool();
    if b.is_ok() { println!(b.unwrap()); }     // true

    let nb: !bool = "yes".try_parse_bool();
    if nb.is_err() { println!(nb.unwrap_err()); }  // not a bool
    return 0;
}
```

> [!mistake]
> Don't reach for `parse_int` on untrusted input — a malformed string and the
> string `"0"` both come back as `0`. Use `try_parse_int` and check `.is_ok()`
> (or propagate with `?`) so a bad value can't masquerade as zero.

## Byte (UTF-8) semantics

`len`, `at`, `substring`, `index_of`, and `cmp` all work on **raw bytes**, not
Unicode code points. ASCII text behaves intuitively, but multi-byte UTF-8
sequences count as more than one byte, and slicing/indexing in the middle of a
sequence splits it.

```glide
fn main() -> i32 {
    let s: string = "café";          // 'é' is 2 bytes in UTF-8
    println!(s.len());                // 5 bytes, not 4 code points
    println!(s.substring(0, 3));      // "caf"
    println!("naive".to_upper());     // "NAIVE" (ASCII only)
    return 0;
}
```

> [!note]
> `to_upper` / `to_lower` only fold ASCII `A–Z` / `a–z`; every other byte
> (accented letters, punctuation, multi-byte sequences) passes through
> unchanged. `cmp` therefore sorts by byte value, which matches code-point
> order for ASCII but not for arbitrary Unicode.

Strings are **binary-safe**: an embedded NUL is a legitimate byte, not a
terminator, so `substring` keeps it and `.len()` counts it. Write raw bytes with
the `\xNN` escape, which is **exactly two hex digits**:

```glide
fn main() -> i32 {
    let s: string = "a\x00b";        // three bytes, middle one is NUL
    println!(s.len());                // 3
    println!(s.substring(0, 3).len());// 3 (the NUL survives the slice)
    return 0;
}
```

### Byte slices

`s.as_bytes()` hands back a **shared, zero-copy** `[]u8` view over the string's
UTF-8 — no allocation, no copy. Range slicing a string, `s[lo..hi]`, likewise
produces a `[]u8` view of the bytes in the half-open range: this is Glide's
`&str`, without lifetimes. Both carry a `.len` field and are bounds-checked on
index (an out-of-range read panics).

```glide
fn main() -> i32 {
    let s: string = "hello";
    let bytes: []u8 = s.as_bytes();
    println!(bytes.len);      // 5
    println!(bytes[0]);       // 104  ('h')

    let mid: []u8 = s[1..3];  // zero-copy view of "el"
    println!(mid.len);        // 2
    println!(mid[0]);         // 101  ('e')
    return 0;
}
```

See [Slices](./15-slices) for the full `[]T` fat-pointer story, `as_slice`, and
inclusive `..=` ranges.

## UTF-8 & Unicode

`string` provides methods to count or extract proper Unicode codepoints instead of raw bytes:

| Method | Signature | Description |
| --- | --- | --- |
| `char_count` | `pub fn char_count(self: string) -> i32` | Returns the number of Unicode codepoints in the string. |
| `chars` | `pub fn chars(self: string) -> *Vector<i32>` | Decodes the string into a vector of integer codepoints. |

```glide
fn main() -> i32 {
    let s: string = "héllo😀";
    println!(s.len());           // 10 bytes
    println!(s.char_count());    // 6 codepoints

    let cps: *Vector<i32> = s.chars();
    println!(cps.len());         // 6
    println!(cps.get(5));        // 128512 (the face emoji)
    return 0;
}
```

When building strings dynamically from raw data, `stdlib::utf8` and `stdlib::bytes` provide static helpers on the `String` namespace to validate and decode a `ByteBuffer` into a Glide `string`:

| Method | Signature | Description |
| --- | --- | --- |
| `String::from_utf8` | `pub fn from_utf8(b: *ByteBuffer) -> !string` | Validates and returns a string. Returns `err` if `b` contains invalid UTF-8. |
| `String::from_utf8_lossy` | `pub fn from_utf8_lossy(b: *ByteBuffer) -> string` | Replaces invalid byte sequences with the Unicode replacement character (U+FFFD). |
| `String::is_valid_utf8` | `pub fn is_valid_utf8(b: *ByteBuffer) -> bool` | Checks if the buffer contains only valid UTF-8. |

```glide
import stdlib::bytes::*;
import stdlib::utf8::*;

fn main() -> i32 {
    let b: *ByteBuffer = ByteBuffer::new();
    b.push_codepoint(104);    // 'h'
    b.push_codepoint(128512); // 😀

    let r: !string = String::from_utf8(b);
    if r.is_ok() {
        println!(r.unwrap());      // "h😀"
    }
    return 0;
}
```

## Edge cases at a glance

```glide
fn main() -> i32 {
    println!("a,,b".split(",").len());   // 3 (middle piece is "")
    println!("x".repeat(0));             // "" (n <= 0)
    println!("abc".replace("z", "?"));   // "abc" (no match)
    println!("abc".replace("", "?"));    // "abc" (empty find is a no-op)
    println!("abc".index_of(""));        // 0 (empty needle)
    println!("aaaa".replace("aa", "b")); // "bb" (non-overlapping)
    return 0;
}
```

## See also

- [Vector](./vector) — the `*Vector<string>` returned by `split`.
- [Formatting](./fmt) — `format!`/`println!` for assembling output from mixed
  values.
