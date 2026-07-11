<!-- desc: API reference for Glide's encoding and compression modules — base64, hex, URL percent-encoding, a growable ByteBuffer, pure-Glide gzip/DEFLATE compress and inflate, and in-memory tar extraction. -->

# Encoding & compression

Glide's standard library ships the byte-level primitives most wire protocols
need: Base64, hex and URL percent-encoding text codecs, a growable
`ByteBuffer`, pure-Glide gzip/zlib/DEFLATE compression **and** inflation, and
an in-memory tar extractor. All of these treat a Glide `string` as an opaque
byte sequence (the same convention across the whole module group).

Cryptographic hashing, HMAC, AEAD, key exchange and signatures live in their
own module, `stdlib::crypto` — see [Cryptography](/book/28-cryptography).

## Import

```glide
import stdlib::base64::*;
import stdlib::hex::*;
import stdlib::url::*;
import stdlib::bytes::*;
import stdlib::compress::*;
import stdlib::tar::*;
```

Each `## ` section below corresponds to one module; import only the ones you
use.

## Public surface at a glance

| Module | Items |
| --- | --- |
| `base64` | `b64_encode`, `b64_decode` |
| `hex` | `hex_encode`, `hex_decode` |
| `url` | `url_encode`, `url_decode` |
| `bytes` | struct `ByteBuffer` + `new`/`with_capacity`/`from_string`/`free`/`len`/`cap`/`push`/`push_str`/`push_int`/`push_bytes`/`push_buf`/`push_codepoint`/`at`/`clear`/`as_string`/`to_string` |
| `compress` | `gzip_encode`, `gzip_decode` |
| `tar` | `tar_extract` |

> [!note]
> `compress` both compresses and inflates (gzip/zlib/raw DEFLATE); `tar` only
> *extracts* (there is no tar *creator*). Hashing, HMAC and every other
> cryptographic primitive moved to `stdlib::crypto`
> ([Cryptography](/book/28-cryptography)) — this chapter is data encoding, not
> crypto.

## base64

Standard Base64 (RFC 4648, with `=` padding). Encoding always returns a
`string`; decoding returns a `!string` because it can reject malformed input.

| Function | Signature | Description |
| --- | --- | --- |
| `b64_encode` | `pub fn b64_encode(s: string) -> string` | Encode bytes to Base64. Output length is always a multiple of four. |
| `b64_decode` | `pub fn b64_decode(s: string) -> !string` | Decode Base64. `err` on a bad alphabet char, bad padding, or invalid length. |

`b64_encode` maps each group of three input bytes to four output characters,
padding the final group with `=` so the output is always a multiple of four.
`b64_decode` is its exact inverse; it validates the padding and alphabet and
rejects any stray character — whitespace included. The alphabet is the
standard one (`A-Z a-z 0-9 + /`); there is no URL-safe (`-` / `_`) variant.

Decode errors surface through the `!string` result:

| Condition | `err` message |
| --- | --- |
| Char outside the Base64 alphabet | `"invalid base64 character"` |
| Non-`=` byte after padding started | `"invalid base64 padding"` |
| Non-pad length `% 4 == 1` | `"invalid base64 length"` |

```glide
import stdlib::base64::*;

fn main() -> i32 {
    let enc: string = b64_encode("Hello");   // "SGVsbG8="
    println!(enc);
    println!(b64_encode("foobar"));          // "Zm9vYmFy"
    println!(b64_encode(""));                // "" (empty in, empty out)

    let r: !string = b64_decode(enc);
    if r.is_ok() {
        println!(r.unwrap());                // "Hello"
    }

    // Errors: one per failure mode.
    let e1: !string = b64_decode("***");     // out-of-alphabet byte
    if e1.is_err() { println!(e1.unwrap_err()); } // "invalid base64 character"

    let e2: !string = b64_decode("AB=C");    // data after a pad byte
    if e2.is_err() { println!(e2.unwrap_err()); } // "invalid base64 padding"

    let e3: !string = b64_decode("A");       // length % 4 == 1
    if e3.is_err() { println!(e3.unwrap_err()); } // "invalid base64 length"

    // Default-on-error with `??`.
    let dec: string = b64_decode("not!valid") ?? "fallback";
    println!(dec);                           // "fallback"

    return 0;
}
```

> [!note]
> `b64_encode("")` returns `""`, and `b64_decode("")` returns `ok("")`. The
> codec is byte-oriented, so any binary content carried in a `string` round
> trips correctly — `b64_decode(b64_encode(x))` reproduces `x`.

> [!tip]
> `b64_decode` returns a `!string`, so propagate with `?` inside a `-> !i32`
> entry point, default with `?? "..."`, or branch on `.is_ok()` /
> `.unwrap()` / `.unwrap_err()`.

## hex

Lowercase hexadecimal codec — two hex digits per input byte. Like base64,
encoding is infallible and decoding returns `!string`.

| Function | Signature | Description |
| --- | --- | --- |
| `hex_encode` | `pub fn hex_encode(s: string) -> string` | Lowercase hex of every byte (two digits each). |
| `hex_decode` | `pub fn hex_decode(s: string) -> !string` | Decode hex. Accepts upper- and lower-case digits. |

`hex_encode` always emits **lowercase** (`a-f`). `hex_decode` accepts both
cases (`"414243"` and `"414243".to_upper()` decode to the same bytes) and
`err`s on:

| Condition | `err` message |
| --- | --- |
| Odd-length input | `"odd length"` |
| Any non-hex byte | `"non-hex char"` |

```glide
import stdlib::hex::*;

fn main() -> !i32 {
    let enc: string = hex_encode("ABC");     // "414243"
    println!(enc);
    println!(hex_encode(""));                // "" (empty)

    let dec: string = hex_decode(enc)?;      // propagate on error
    println!(dec);                           // "ABC"

    // Case-insensitive decode.
    let up: string = hex_decode("414243")?;
    let lo: string = hex_decode("414243".to_lower())?;
    if up.eq(lo) { println!("case-insensitive ok"); }

    let e1: !string = hex_decode("abc");     // odd number of digits
    if e1.is_err() { println!(e1.unwrap_err()); } // "odd length"

    let e2: !string = hex_decode("xy");      // not hex digits
    if e2.is_err() { println!(e2.unwrap_err()); } // "non-hex char"

    return ok(0);
}
```

> [!tip]
> `hex_encode` pairs naturally with the raw-digest hash functions in
> `stdlib::crypto` ([Cryptography](/book/28-cryptography)) when you want hex
> output but already hold the raw bytes: `hex_encode(sha256(x))` equals
> `sha256_hex(x)`.

## url

Percent-encoding for URL components (RFC 3986). Encoding is infallible and
always returns a `string`; decoding returns `!string` because a malformed
`%XX` escape is rejected.

| Function | Signature | Description |
| --- | --- | --- |
| `url_encode` | `pub fn url_encode(s: string) -> string` | Percent-encode `s`. Unreserved characters pass through; every other byte becomes `%XX`. |
| `url_decode` | `pub fn url_decode(s: string) -> !string` | Inverse of `url_encode`. `err` on a malformed escape. |

`url_encode` leaves the **unreserved** set (RFC 3986 §2.3 — `A-Z a-z 0-9` and
`- _ . ~`) untouched and rewrites every other byte as `%XX` with **upper-case**
hex. It is byte-oriented, so a multi-byte UTF-8 character like `é` becomes
several escapes (`%C3%A9`). `url_decode` replaces each `%XX` with the
corresponding byte and `err`s on a stray `%` at end-of-string or one followed
by non-hex digits:

| Condition | `err` message |
| --- | --- |
| `%` at end, or `%` + non-hex digit(s) | `"url_decode: malformed percent escape"` |

```glide
import stdlib::url::*;

fn main() -> i32 {
    println!(url_encode("hello world"));     // "hello%20world"
    println!(url_encode("a&b=c"));           // "a%26b%3Dc"
    println!(url_encode("café"));            // "caf%C3%A9" (upper-case hex)

    let r: !string = url_decode("hello%20world");
    if r.is_ok() { println!(r.unwrap()); }   // "hello world"

    let bad: !string = url_decode("%ZZ");    // %  followed by non-hex
    if bad.is_err() { println!(bad.unwrap_err()); }
    // "url_decode: malformed percent escape"

    // Round-trips any component.
    let round: string = url_decode(url_encode("a b&c")) ?? "?";
    println!(round);                         // "a b&c"

    return 0;
}
```

> [!note]
> This is component encoding: `url_encode` escapes `&`, `=`, `/` and `?` too,
> so it is meant for a single query value or path segment, not a whole URL. It
> emits upper-case hex (`%C3`), while `hex_encode` emits lower-case — the two
> codecs are not interchangeable.

## bytes — `ByteBuffer`

A mutable, growable byte buffer backed by `malloc`'d memory. Use it to build
binary payloads (wire formats, outgoing HTTP bodies) without the
per-`concat` allocation that string operators trigger. Capacity doubles on
growth, so appends are amortised O(1).

### Struct

```glide
pub struct ByteBuffer {
    pub data: *u8,   // raw byte storage (hand to C-side write syscalls)
    pub len: i32,    // number of valid bytes; always <= cap
    pub cap: i32,    // allocated capacity; always >= len
}
```

`data` is public on purpose: binary protocols (HTTP/2, TLS, custom wire
formats) can pass the pointer plus `len` straight to a C `write`.

### Methods

Methods take an idiomatic `self` receiver (the explicit `self: *ByteBuffer`
form still compiles).

| Method | Signature | Description |
| --- | --- | --- |
| `new` | `pub fn new() -> *ByteBuffer` | Allocate an empty buffer with 16-byte initial capacity. |
| `with_capacity` | `pub fn with_capacity(n: i32) -> *ByteBuffer` | Empty buffer pre-sized to hold at least `n` bytes without a regrow. |
| `from_string` | `pub fn from_string(s: string) -> *ByteBuffer` | Fresh buffer holding the bytes of `s`. Inverse of `as_string`. |
| `free` | `pub fn free(self)` | Release the data buffer and the struct. Pointer dangles afterwards. |
| `len` | `pub fn len(self) -> i32` | Bytes currently in the buffer. |
| `cap` | `pub fn cap(self) -> i32` | Allocated capacity (`>= len()`). |
| `push` | `pub fn push(self, b: u8)` | Append one byte; reallocates when full. |
| `push_str` | `pub fn push_str(self, s: string)` | Append every byte of `s` (no NUL appended). |
| `push_int` | `pub fn push_int(self, n: i64)` | Append the decimal text of an integer. |
| `push_bytes` | `pub fn push_bytes(self, src: *u8, n: i32)` | Append `n` raw bytes read from `src`. |
| `push_buf` | `pub fn push_buf(self, other: *ByteBuffer)` | Append every byte of another buffer. |
| `push_codepoint` | `pub fn push_codepoint(self, cp: i32)` | Append the UTF-8 encoding (1–4 bytes) of a Unicode codepoint. |
| `at` | `pub fn at(self, i: i32) -> u8` | Read the byte at index `i`. No bounds check. |
| `clear` | `pub fn clear(self)` | Reset `len` to 0; capacity preserved for reuse. |
| `as_string` | `pub fn as_string(self) -> string` | Materialize the bytes as a fresh, independent string (one copy). |
| `to_string` | `pub fn to_string(self) -> string` | Same as `as_string`; the idiomatic way to finish building a string. |

### Building and inspecting a buffer

```glide
import stdlib::bytes::*;

fn main() -> i32 {
    let b: *ByteBuffer = ByteBuffer::new();
    defer b.free();

    println!(b.cap());            // 16 (initial capacity)

    b.push_str("hello, ");
    b.push_str("world");
    b.push(33 as u8);             // '!'

    println!(b.len());            // 13

    let first: u8 = b.at(0);
    println!(first as i32);       // 104 = 'h'

    println!(b.as_string());      // "hello, world!"

    // Push past the initial capacity to force a reallocation.
    let mut i: i32 = 0;
    while i < 50 { b.push(65 as u8); i = i + 1; }
    println!(b.len());            // 63
    println!(b.cap() >= b.len()); // true

    b.clear();
    println!(b.len());            // 0 (capacity is preserved)

    return 0;
}
```

### Handing the raw pointer to a syscall

`data` + `len` are exactly what a C `write` wants — build the payload once,
then pass the pointer.

```glide
import stdlib::bytes::*;

fn main() -> i32 {
    let req: *ByteBuffer = ByteBuffer::new();
    defer req.free();

    req.push_str("GET / HTTP/1.1\r\n");
    req.push_str("Host: example.com\r\n");
    req.push_str("\r\n");

    let p: *u8 = req.data;        // hand `p` + `req.len` to a write()
    let n: i32 = req.len;
    println!(n);

    return 0;
}
```

> [!mistake]
> `at` does **no bounds checking** — reading at or past `len()` is undefined
> behaviour. `as_string` (and its alias `to_string`) now returns a fresh,
> independent copy of the bytes, so the result stays valid after a later
> `push` / `clear` / `free`. (Glide strings carry a length header, so a raw
> buffer pointer can't be handed back as a string — it must be copied.)

> [!note]
> Always pair `ByteBuffer::new()` with `defer b.free();`. The buffer is a raw
> pointer, not an auto-drop `let v*`, so the compiler will not free it for you.

## compress — gzip / zlib / DEFLATE

Compression and decompression, both implemented **natively in Glide** — a
direct port of the canonical reference inflater (`puff.c`) plus an LZ77 +
fixed-Huffman encoder. There is **no `-lz`** and no zlib linkage anywhere; the
module exists so the package manager can fetch and unpack GitHub's gzipped
codeload tarballs with zero C dependencies.

| Function | Signature | Description |
| --- | --- | --- |
| `gzip_encode` | `pub fn gzip_encode(input: string, in_len: i32, out_len: *i32) -> *void` | Compress `in_len` bytes with a gzip wrapper. Returns a fresh `malloc`'d buffer; the compressed byte count is written through `out_len`. |
| `gzip_decode` | `pub fn gzip_decode(input: string, in_len: i32, out_len: *i32) -> *void` | Inflate a gzip/zlib/raw-DEFLATE buffer. Auto-detects the wrapper. Returns a fresh `malloc`'d buffer; the decoded byte count is written through `out_len`. |

Both take the input length explicitly and return a `malloc`'d buffer plus the
output byte count through `out_len`. The returned pointer is `null` on any
error (and `out_len` is set to `0`). On success the caller owns the buffer:
either `free` it, or wrap it with the internal
`__glide_string_from_buf(buf, out_len)` (which copies into arena-tracked
memory) and free the original. `gzip_encode` writes standard gzip, decodable
by any inflater; `gzip_decode` accepts gzip, zlib **and** raw-DEFLATE streams.

```glide
import stdlib::compress::*;

extern fn __glide_string_from_buf(buf: *void, n: i32) -> string;

fn main() -> i32 {
    let msg: string = "hello hello hello hello hello world";

    // Compress.
    let mut clen: i32 = 0;
    let cbuf: *void = gzip_encode(msg, msg.len(), &clen);
    if cbuf == null { return 1; }
    let gz: string = __glide_string_from_buf(cbuf, clen);
    free(cbuf);
    println!(clen);                          // compressed byte count

    // Inflate the gzip we just produced.
    let mut dlen: i32 = 0;
    let dbuf: *void = gzip_decode(gz, clen, &dlen);
    if dbuf == null { return 1; }            // null on any decode error
    let round: string = __glide_string_from_buf(dbuf, dlen);
    free(dbuf);

    if round.eq(msg) { println!("round-trip ok"); }

    return 0;
}
```

> [!note]
> Both functions take the input length explicitly (`in_len`) rather than
> calling `strlen`, so they are binary-safe — pass the byte count you obtained
> from `fs_read_bytes`/the network, not `input.len()` if the buffer may
> contain NULs. `__glide_string_from_buf` is an internal extern; declare it
> yourself (as shown) when you need the bytes back as a `string`.

> [!tip]
> `gzip_decode`'s output buffer starts at `4 * in_len + 64` bytes and doubles
> on demand, so very high compression ratios still succeed rather than failing
> on a too-small guess.

## tar — in-memory extraction

A USTAR / GNU tar reader. It takes an archive held in memory as a Glide
`string` (binary-safe when produced by `__glide_string_from_buf`) and writes
each entry to `out_dir`.

| Function | Signature | Description |
| --- | --- | --- |
| `tar_extract` | `pub fn tar_extract(data: string, n: i32, out_dir: string, strip_components: i32) -> i32` | Extract `n` bytes of tar `data` into `out_dir`. Returns the count of regular files written, or `-1` if a write fails. |

`strip_components` matches GNU tar's `--strip-components`: it discards that
many leading `/`-separated (or `\`-separated) path segments from each entry
name before writing. GitHub codeload tarballs wrap everything under a
top-level `<repo>-<sha>/` directory, so callers fetching from there pass
`strip_components = 1`. An entry that has fewer segments than `strip_components`
is silently skipped.

Recognised entry types:

| Type byte | Meaning | Action |
| --- | --- | --- |
| `'0'` / `0x00` | Regular file | Written to disk (parent dirs created) |
| `'5'` | Directory | `mkdir -p` |
| `'L'` | GNU long name | Buffered for the next header |
| `'x'` / `'g'` | pax extended header | Skipped |

The typical pipeline is fetch -> `gzip_decode` -> `tar_extract`:

```glide
import stdlib::compress::*;
import stdlib::tar::*;
import stdlib::fs::*;

extern fn __glide_string_from_buf(buf: *void, n: i32) -> string;

fn main() -> i32 {
    let mut raw_len: i32 = 0;
    let payload: string = fs_read_bytes("repo.tar.gz", &raw_len);
    if raw_len <= 0 { return 1; }

    // Inflate the gzip wrapper.
    let mut out_len: i32 = 0;
    let buf: *void = gzip_decode(payload, raw_len, &out_len);
    if buf == null { return 1; }
    let decoded: string = __glide_string_from_buf(buf, out_len);
    free(buf);

    // Extract, stripping the leading <repo>-<sha>/ directory.
    let n: i32 = tar_extract(decoded, out_len, "/tmp/extract", 1);
    if n < 0 { return 1; }                   // -1 = a file write failed
    println!(n);                             // regular files written

    // Or keep full paths with strip_components = 0.
    let m: i32 = tar_extract(decoded, out_len, "/tmp/full", 0);
    println!(m);

    return 0;
}
```

> [!note]
> Pass the byte length from `gzip_decode`'s `out_len` (not `decoded.len()`) as
> the `n` argument: a tar archive's NUL padding sits well before the real file
> entries, so `strlen`-based lengths would truncate the archive.
> `tar_extract` creates `out_dir` and every entry's parent directories as
> needed.

> [!tip]
> Reading stops at the first all-zero 512-byte block (the tar end-of-archive
> marker), so trailing padding never produces spurious files.
