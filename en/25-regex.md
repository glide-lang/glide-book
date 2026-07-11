<!-- desc: stdlib::regex — a pure-Glide PCRE-like regular-expression engine: compile patterns, match/search/find/replace/split, captures (numbered and named), and the supported syntax (classes, quantifiers, anchors, backreferences, lookaround, flags). -->

# Regex

`stdlib::regex` is a pure-Glide, PCRE-like regular-expression engine built on a backtracking bytecode VM. You compile a pattern into a `*Regex`, then test, search, capture, replace, or split strings with it. Patterns operate on raw bytes.

## Import

```glide
import stdlib::regex::*;
```

> [!note]
> Compilation can fail (a pattern may be malformed), so `Regex::compile` returns `!*Regex`. Searching can find nothing, so `find` returns `?*Match`. Handle both with `.is_ok()`/`.unwrap_err()` and `.is_some()`/`.unwrap()` or `match`.

## At a glance

| Item | Kind | Summary |
| --- | --- | --- |
| `Regex` | struct | A compiled pattern (`pattern`, `flags`, `n_groups` are `pub`). |
| `Match` | struct | One match + its capture spans (`input`, `start`, `end` are `pub`). |
| `CharClass` | struct | A set of inclusive byte ranges, optionally negated. |
| `Regex::compile` / `compile_with` | fn | Build a `*Regex` (returns `!*Regex`). |
| `matches` / `matches_full` | method | Boolean test (substring / whole-string). |
| `find` / `find_at` / `find_all` | method | Locate matches. |
| `replace` / `replace_all` / `replace_with` | method | Substitute matches. |
| `split` | method | Split on matches. |
| `full` / `group` / `group_opt` / `named` / `named_opt` / `n_groups` | method | Read a `*Match`. |
| `regex_matches` / `regex_find` / `regex_replace_all` | fn | One-shot helpers (compile every call). |
| `RxNode` / `RxParser` / `RxCompiler` | struct | Internal AST/parser/compiler (exported, no stable API). |
| `RX_*` | const | Opcode / flag / AST / assertion-kind / limit constants. |

## Compiling patterns

A pattern is compiled once into a `*Regex` and reused for every operation. Compilation parses the pattern, reports syntax errors as the `err` of the `!*Regex`, and produces bytecode for the VM. The whole match is wrapped in an implicit group 0, so `start`/`end`/`full()` are always available.

### `Regex::compile` / `Regex::compile_with`

| Function | Signature | Description |
| --- | --- | --- |
| `compile` | `fn compile(pattern: string) -> !*Regex` | Compile with no flags. |
| `compile_with` | `fn compile_with(pattern: string, flag_str: string) -> !*Regex` | Compile with a flag string (any subset of `imsxU`). |

```glide
import stdlib::regex::*;

fn main() -> i32 {
    let r: !*Regex = Regex::compile("(\\d+)-(\\d+)");
    if !r.is_ok() {
        println!("bad pattern:", r.unwrap_err());
        return 1;
    }
    let re: *Regex = r.unwrap();

    if re.matches("phone: 555-1234") {
        println!("hit");
    }
    return 0;
}
```

`compile_with` turns each flag character into a flag bit; an unknown character returns `err("unknown flag in flag string")`. Compilation also rejects malformed patterns (`err("expected ')'")`, `"unterminated character class"`, `"trailing characters in pattern"`, and so on).

```glide
// Case-insensitive (i) + multiline (m).
let r: !*Regex = Regex::compile_with("^err", "im");
```

```glide
import stdlib::regex::*;

fn main() -> i32 {
    // A malformed pattern surfaces as the error.
    let bad: !*Regex = Regex::compile("(unclosed");
    if !bad.is_ok() { println!("err:", bad.unwrap_err()); }  // expected ')'

    // Unknown flag.
    let bf: !*Regex = Regex::compile_with("x", "q");
    if !bf.is_ok() { println!("flagerr:", bf.unwrap_err()); } // unknown flag in flag string
    return 0;
}
```

> [!mistake]
> Backslashes are escaped twice: in Glide source `"\\d+"` is the two characters `\d+` that the regex engine sees. Writing `"\d+"` would be a Glide string escape, not a regex escape.

> [!tip]
> When you trust a literal pattern, `Regex::compile(pat).unwrap()` reads the success value directly. This **panics on a compile error** — only do it for constant patterns you control; for anything dynamic, check `.is_ok()` first.

### The `Regex` struct

```glide
pub struct Regex {
    pub pattern: string,   // the original source pattern
    pub flags: i32,        // resolved flag bits (see RX_FLAG_*)
    pub n_groups: i32,     // number of capturing groups (excludes group 0)
    // ... internal bytecode/classes/name table
}
```

The three `pub` fields are read-only metadata you can inspect after compiling. `flags` reflects any flags resolved during parsing, including inline `(?i)`-style settings at top level.

```glide
import stdlib::regex::*;

fn main() -> i32 {
    let re: *Regex = Regex::compile("(?<a>\\d)(?<b>\\d)").unwrap();
    println!("pattern", re.pattern);    // (?<a>\d)(?<b>\d)
    println!("flags", re.flags);        // 0
    println!("n_groups", re.n_groups);  // 2
    return 0;
}
```

## Testing for a match

| Method | Signature | Description |
| --- | --- | --- |
| `matches` | `fn matches(self: *Regex, s: string) -> bool` | `true` if any substring matches. |
| `matches_full` | `fn matches_full(self: *Regex, s: string) -> bool` | `true` only if the pattern matches the **entire** string. |

```glide
import stdlib::regex::*;

fn main() -> i32 {
    let re: *Regex = Regex::compile("\\d+").unwrap();
    if re.matches("hi 42 there") { println!("matches substring"); } // true
    if !re.matches("nothing")    { println!("no digits"); }         // true

    let rf: *Regex = Regex::compile("[a-z]+").unwrap();
    if rf.matches_full("hello")        { println!("full ok"); }  // true
    if !rf.matches_full("hello world") { println!("full no"); }  // space/'world' unmatched
    return 0;
}
```

`matches` is `find(s).is_some()`. `matches_full` succeeds only when the first match starts at offset 0 and ends at `s.len()` — it does **not** anchor the pattern, so a leftmost-shorter match can make it return `false` even when a full-length match exists. Anchor explicitly with `^...$` (or `\A...\z`) if you need that.

## Searching and finding

| Method | Signature | Description |
| --- | --- | --- |
| `find` | `fn find(self: *Regex, s: string) -> ?*Match` | First match, or `none()`. |
| `find_at` | `fn find_at(self: *Regex, s: string, from: i32) -> ?*Match` | First match starting at byte offset `from`. |
| `find_all` | `fn find_all(self: *Regex, s: string) -> *Vector<*Match>` | All non-overlapping matches (empty matches advance by one byte). |

```glide
import stdlib::regex::*;

fn main() -> i32 {
    let re: *Regex = Regex::compile("\\d+").unwrap();

    // find_all: every non-overlapping match, with spans.
    let all: *Vector<*Match> = re.find_all("a12 b3 c456");
    for let i: i32 = 0; i < all.len(); i++ {
        let m: *Match = all.get(i);
        println!("match", i, m.full(), m.start, m.end);
    }

    // find_at: start searching at an offset.
    match re.find_at("a12 b3", 3) {
        some(m) => println!("from 3:", m.full(), m.start),  // 3 at offset 5
        none()  => println!("none"),
    }

    // find: no match -> none().
    match re.find("no digits here") {
        some(m) => println!("found", m.full()),
        none()  => println!("no match"),
    }
    return 0;
}
```

`find` is `find_at(s, 0)`. Both scan forward from the start offset, trying the VM at each byte position (leftmost match wins). `find_all` repeatedly calls `find_at`, advancing past each match; a zero-width match advances by one byte so the loop terminates.

> [!note]
> The engine is a **backtracking** VM, so pathological patterns (nested unbounded quantifiers over long input, e.g. `(a+)+$` against many `a`s) can blow up exponentially. Prefer specific classes and bounded quantifiers on untrusted input.

## The `Match` result and captures

A `*Match` describes one match and its capture groups. **Group 0 is the whole match**; groups `1..n` are the parenthesized captures in order.

```glide
pub struct Match {
    pub input: string,   // the string that was searched
    pub start: i32,      // byte offset of the match start
    pub end: i32,        // byte offset just past the match
    // ... capture spans + name table
}
```

| Method | Signature | Description |
| --- | --- | --- |
| `full` | `fn full(self: *Match) -> string` | The full matched substring (same as `group(0)`). |
| `group` | `fn group(self: *Match, i: i32) -> string` | Capture `i` (`0` = full match); `""` for missing/uncaptured. |
| `group_opt` | `fn group_opt(self: *Match, i: i32) -> ?string` | `some` if group `i` participated, else `none()`. |
| `named` | `fn named(self: *Match, name: string) -> string` | Named-capture lookup; `""` if absent. |
| `named_opt` | `fn named_opt(self: *Match, name: string) -> ?string` | `some` if the named group participated, else `none()`. |
| `n_groups` | `fn n_groups(self: *Match) -> i32` | Number of capturing groups (excluding group 0). |

```glide
import stdlib::regex::*;

fn main() -> i32 {
    let re: *Regex = Regex::compile("(?<year>\\d{4})-(?<month>\\d{2})").unwrap();

    match re.find("date 2026-05 end") {
        some(m) => {
            println!("full:", m.group(0), m.full());          // 2026-05  2026-05
            println!("g1:", m.group(1), "g2:", m.group(2));   // 2026  05
            println!("year:", m.named("year"), m.named("month"));
            println!("groups:", m.n_groups());                // 2
            println!("span:", m.start, m.end);
            println!("input:", m.input);
        }
        none() => println!("no match"),
    }
    return 0;
}
```

> [!tip]
> Use `group_opt` / `named_opt` to tell an **empty** capture (`some("")`) from one that did **not participate** (`none()`). `group`/`named` collapse both to `""`.

```glide
import stdlib::regex::*;

fn main() -> i32 {
    // (b)? did not participate when matching just "a".
    let re: *Regex = Regex::compile("(a)(b)?").unwrap();
    match re.find("a") {
        some(m) => {
            let g2: ?string = m.group_opt(2);
            if g2.is_some() { println!("g2 present"); } else { println!("g2 missing"); }
            println!("g1", m.group(1));   // a
        }
        none() => println!("no match"),
    }

    // (x*) DID participate but captured the empty string.
    let re2: *Regex = Regex::compile("(a)(x*)").unwrap();
    match re2.find("a") {
        some(m) => {
            let g2: ?string = m.group_opt(2);
            if g2.is_some() { println!("g2 empty-but-present:", g2.unwrap().len()); }  // 0
        }
        none() => {}
    }
    return 0;
}
```

## Replacing

| Method | Signature | Description |
| --- | --- | --- |
| `replace` | `fn replace(self: *Regex, s: string, repl: string) -> string` | Replace the **first** match. |
| `replace_all` | `fn replace_all(self: *Regex, s: string, repl: string) -> string` | Replace **every** non-overlapping match. |
| `replace_with` | `fn replace_with(self: *Regex, s: string, f: fn(*Match) -> string) -> string` | Replace each match with the result of `f(match)`. |

The replacement string (`replace` / `replace_all`) supports backreferences and a literal-`$` escape:

| Token | Expands to |
| --- | --- |
| `$0` .. `$9` | The corresponding capture group (`$0` = full match). |
| `${name}` | The named capture group `name`. |
| `$$` | A literal `$`. |

Numbered and `$$` tokens are easy to write as Glide string literals:

```glide
import stdlib::regex::*;

fn main() -> i32 {
    // $$ escapes a literal '$'; $1 is the first group.
    let price: *Regex = Regex::compile("(\\d+)").unwrap();
    println!(price.replace_all("a5 b6", "$$$1"));     // a$5 b$6

    // Reorder groups.
    let pair: *Regex = Regex::compile("(\\w+)=(\\w+)").unwrap();
    println!(pair.replace("k=v rest", "$2:$1"));      // v:k rest

    // $0 = whole match. replace touches only the first hit.
    let w: *Regex = Regex::compile("\\w+").unwrap();
    println!(w.replace("hi there", "[$0]"));          // [hi] there
    return 0;
}
```

> [!mistake] `${...}` in a string literal is Glide interpolation
> Glide treats `${...}` inside a **string literal** as its own interpolation syntax, so writing `"${name}"` makes the Glide compiler look for a variable `name` and fail to compile. To pass a literal `${name}` replacement token, build the string so `${` is never a literal token in source — e.g. concatenate a `"$"` with `"{name}"` (shown below).

```glide
import stdlib::regex::*;

fn main() -> i32 {
    let date: *Regex =
        Regex::compile("(?<y>\\d{4})-(?<m>\\d{2})-(?<d>\\d{2})").unwrap();
    let d: string = "$";
    let repl: string =
        d.concat("{d}/").concat(d).concat("{m}/").concat(d).concat("{y}");
    println!(date.replace("on 2026-05-30 ok", repl));   // on 30/05/2026 ok
    return 0;
}
```

Numbered groups (`$1`) and `$$` have no such conflict. If named substitution is awkward, prefer `replace_with` and read `m.named(...)` in the callback.

`replace_with` calls your function for each match and substitutes the returned string verbatim (no `$`-expansion):

```glide
import stdlib::regex::*;

fn mask(m: *Match) -> string {
    let n: i32 = m.full().len();
    let mut s: string = "";
    for let i: i32 = 0; i < n; i++ { s = s.concat("*"); }
    return s;
}

fn main() -> i32 {
    let digits: *Regex = Regex::compile("\\d+").unwrap();
    println!(digits.replace_with("card 4242 9999", mask));  // card **** ****
    return 0;
}
```

If there is no match, `replace`/`replace_all`/`replace_with` all return the input string unchanged.

## Splitting

### `split`

```glide
fn split(self: *Regex, s: string) -> *Vector<string>
```

Splits `s` on every non-overlapping match of the regex, returning the pieces between matches. The result always has at least one element (the whole string when nothing matches).

```glide
import stdlib::regex::*;

fn main() -> i32 {
    let sep: *Regex = Regex::compile(",|;").unwrap();
    let parts: *Vector<string> = sep.split("alpha,beta;gamma");
    for let i: i32 = 0; i < parts.len(); i++ {
        println!("part", i, parts.get(i));     // alpha / beta / gamma
    }

    // \s+ collapses runs of whitespace into single separators.
    let ws: *Regex = Regex::compile("\\s+").unwrap();
    let words: *Vector<string> = ws.split("the   quick  fox");
    println!("nwords", words.len());           // 3

    // No match -> single-element vector (the whole string).
    let z: *Regex = Regex::compile("z").unwrap();
    let one: *Vector<string> = z.split("abc");
    println!("one", one.len(), one.get(0));    // 1  abc
    return 0;
}
```

> [!note]
> `split` does not drop empty leading/trailing pieces. Splitting `",a,"` on `,` yields `["", "a", ""]`. A separator that can match empty (e.g. `x*`) will produce empty pieces between every byte.

## Free-function convenience API

One-shot helpers that compile the pattern on every call. Prefer keeping a `*Regex` around for hot loops.

| Function | Signature | Description |
| --- | --- | --- |
| `regex_matches` | `fn regex_matches(pat: string, s: string) -> bool` | `Regex::compile(pat).unwrap().matches(s)`; `false` on bad pattern. |
| `regex_find` | `fn regex_find(pat: string, s: string) -> ?*Match` | `Regex::compile(pat).unwrap().find(s)`; `none()` on bad pattern. |
| `regex_replace_all` | `fn regex_replace_all(pat: string, s: string, repl: string) -> string` | `Regex::compile(pat).unwrap().replace_all(s, repl)`; returns `s` on bad pattern. |

```glide
import stdlib::regex::*;

fn main() -> i32 {
    if regex_matches("\\d+", "abc 42") { println!("matched"); }

    match regex_find("(\\w+)@(\\w+)", "x@y") {
        some(m) => println!(m.group(1), m.group(2)),   // x  y
        none()  => {},
    }

    println!(regex_replace_all("\\d", "a1b2c3", "#"));  // a#b#c#

    // Bad pattern: silently returns false / none() / the input.
    if !regex_matches("(unclosed", "x") { println!("bad pattern swallowed"); }
    return 0;
}
```

> [!mistake]
> These helpers silently swallow a compile error (returning `false`/`none()`/the input). If a pattern may be malformed — e.g. it came from user input — compile it with `Regex::compile` and check `.is_ok()` instead.

## Supported syntax

### Literals and escapes

Most characters match themselves. Backslash escapes:

| Escape | Matches |
| --- | --- |
| `\n` `\t` `\r` `\f` `\v` | newline, tab, return, form-feed, vertical-tab |
| `\a` `\e` `\0` | bell (0x07), escape (0x1B), NUL (0x00) |
| `\xHH` | the byte with hex value `HH` (e.g. `\x41` = `A`) |
| `\.` `\\` `\(` ... | a literal metacharacter |

### Character classes

| Syntax | Matches |
| --- | --- |
| `[abc]` | any of `a`, `b`, `c` |
| `[a-z]` | a byte range |
| `[^a-z]` | negation (any byte not in the set) |
| `[a-zA-Z0-9_]` | union of ranges |
| `[\d\s]` | predefined classes are allowed inside `[...]` |
| `[]a]` | a `]` placed first is a literal `]` |

Predefined classes (usable bare or inside `[...]`):

| Class | Matches | Negated |
| --- | --- | --- |
| `\d` | digits `0-9` | `\D` |
| `\w` | word bytes `[A-Za-z0-9_]` | `\W` |
| `\s` | whitespace `\t\n\v\f\r` and space | `\S` |
| `.` | any byte except `\n` (any byte with the `s` flag) | — |

```glide
import stdlib::regex::*;

fn main() -> i32 {
    let hex: *Regex = Regex::compile("[0-9a-fA-F]+").unwrap();
    println!(hex.find("DEADbeef!").unwrap().full());    // DEADbeef

    let neg: *Regex = Regex::compile("[^aeiou ]+").unwrap();
    println!(neg.find("the fox").unwrap().full());      // th

    let mix: *Regex = Regex::compile("[\\d.]+").unwrap();       // digits or dot
    println!(mix.find("v3.14!").unwrap().full());               // 3.14
    return 0;
}
```

> [!note]
> The engine is **byte-oriented**, not Unicode-aware. `.`, classes, and `\w`/`\d`/`\s` match single bytes, and ranges like `[a-z]` are byte ranges. A multi-byte UTF-8 character is several bytes; `.` matches one of them, not the whole codepoint. Case folding (`i` flag) covers ASCII `A-Z`/`a-z` only.

### Quantifiers

| Quantifier | Repetitions | Lazy form |
| --- | --- | --- |
| `*` | 0 or more | `*?` |
| `+` | 1 or more | `+?` |
| `?` | 0 or 1 | `??` |
| `{n}` | exactly `n` | `{n}?` |
| `{n,}` | `n` or more | `{n,}?` |
| `{n,m}` | between `n` and `m` | `{n,m}?` |

Quantifiers are greedy by default; appending `?` makes them lazy. The `U` flag (or inline `(?U)`) flips greediness globally.

```glide
import stdlib::regex::*;

fn main() -> i32 {
    let greedy: *Regex = Regex::compile("<.+>").unwrap();
    println!(greedy.find("<a><b>").unwrap().full());     // <a><b>

    let lazy: *Regex = Regex::compile("<.+?>").unwrap();
    println!(lazy.find("<a><b>").unwrap().full());        // <a>

    let bounded: *Regex = Regex::compile("a{2,3}").unwrap();
    println!(bounded.find("aaaa").unwrap().full());       // aaa

    let exact: *Regex = Regex::compile("\\d{3}").unwrap();
    println!(exact.find("12345").unwrap().full());        // 123

    // The U flag flips default greediness: <.+> behaves like <.+?>.
    let ung: *Regex = Regex::compile_with("<.+>", "U").unwrap();
    println!(ung.find("<a><b>").unwrap().full());         // <a>
    return 0;
}
```

### Groups, alternation, anchors

| Syntax | Meaning |
| --- | --- |
| `(...)` | capturing group |
| `(?:...)` | non-capturing group |
| `(?<name>...)` / `(?P<name>...)` | named capturing group |
| `a\|b\|c` | alternation |
| `^` `$` | start / end of string (or line with the `m` flag) |
| `\A` `\z` `\Z` | absolute start / end of string (`\Z` is treated as `\z`) |
| `\b` `\B` | word boundary / non-boundary |

```glide
import stdlib::regex::*;

fn main() -> i32 {
    let alt: *Regex = Regex::compile("cat|dog|bird").unwrap();
    println!(alt.find("I have a dog").unwrap().full());   // dog

    let anch: *Regex = Regex::compile("^\\d+$").unwrap();
    if anch.matches("12345")  { println!("all digits"); }
    if !anch.matches("12a45") { println!("not all"); }

    // \b: whole word, not a substring.
    let word: *Regex = Regex::compile("\\bcat\\b").unwrap();
    if word.matches("a cat sat")  { println!("whole word"); }
    if !word.matches("category")  { println!("no substring"); }

    // m flag: ^ matches after each newline.
    let ml: *Regex = Regex::compile_with("^x", "m").unwrap();
    let hits: *Vector<*Match> = ml.find_all("ax\nx\nx");
    println!("ml hits", hits.len());                 // 2
    return 0;
}
```

> [!note]
> `RX_MAX_GROUPS` is **64** — a pattern may declare at most 64 capturing groups. Group 0 (the full match) is implicit and does not count against the limit.

### Backreferences

| Syntax | Meaning |
| --- | --- |
| `\1` .. `\9` | match the same text a numbered group captured |
| `\k<name>` | match the same text a named group captured |

### Lookaround

| Syntax | Meaning |
| --- | --- |
| `(?=...)` | positive lookahead |
| `(?!...)` | negative lookahead |
| `(?<=...)` | positive lookbehind |
| `(?<!...)` | negative lookbehind |

```glide
import stdlib::regex::*;

fn main() -> i32 {
    // Positive lookahead: foo only when followed by bar (bar not consumed).
    let la: *Regex = Regex::compile("foo(?=bar)").unwrap();
    println!(la.find("foobar").unwrap().full());        // foo

    // Negative lookahead.
    let nla: *Regex = Regex::compile("\\d+(?!px)").unwrap();
    if nla.matches("10em") { println!("nla ok"); }

    // Lookbehind: digits preceded by '$'.
    let lb: *Regex = Regex::compile("(?<=\\$)\\d+").unwrap();
    println!(lb.find("price $42 yen").unwrap().full());  // 42

    // Backreference: a doubled word.
    let dup: *Regex = Regex::compile("\\b(\\w+)\\s+\\1\\b").unwrap();
    if dup.matches("the the cat") { println!("dup"); }

    // Named backreference: matching open/close tags.
    let tag: *Regex = Regex::compile("<(?<t>\\w+)>.*?</\\k<t>>").unwrap();
    if tag.matches("<b>hi</b>") { println!("tag ok"); }
    return 0;
}
```

> [!note]
> Lookbehind accepts **variable-width** subpatterns: the engine scans candidate start positions back to offset 0 (longest first), unlike engines that require a fixed-width lookbehind. This is convenient but can be slow on long inputs.

### Flags

Pass as a flag string to `compile_with`, or inline in the pattern via `(?flags)` (sets flags from that point) or `(?flags:subpattern)` (scoped); `(?flags-flags:...)` turns flags off within the scope.

| Flag | Constant | Effect |
| --- | --- | --- |
| `i` | `RX_FLAG_I` | case-insensitive (ASCII only) |
| `m` | `RX_FLAG_M` | `^`/`$` match at line breaks |
| `s` | `RX_FLAG_S` | `.` matches `\n` (dot-all) |
| `x` | `RX_FLAG_X` | extended: unescaped whitespace and `#` comments ignored |
| `U` | `RX_FLAG_U` | ungreedy: flip default greediness |

```glide
import stdlib::regex::*;

fn main() -> i32 {
    // (?i:...) — case-insensitive only inside the group.
    let scoped: *Regex = Regex::compile("(?i:hello) world").unwrap();
    if scoped.matches("HELLO world")   { println!("scoped i"); }
    if !scoped.matches("HELLO WORLD")  { println!("outside still sensitive"); }

    // (?x) — extended: whitespace and # comments ignored.
    let ext: *Regex = Regex::compile("(?x) \\d+  # the number \n -  \\d+").unwrap();
    if ext.matches("12-34") { println!("extended ok"); }
    return 0;
}
```

```glide
import stdlib::regex::*;

fn main() -> i32 {
    // Inline flags at top level + lookahead.
    let re: *Regex = Regex::compile("(?i)foo(?=bar)").unwrap();
    if re.matches("FOObar") { println!("lookahead ok"); }
    return 0;
}
```

> [!tip]
> Inline `(?x)` lets you write a readable multi-line pattern. Inside `[...]` classes, whitespace is **not** ignored even under `x` — put spaces in the class explicitly (`[ \t]`).

## Lower-level building blocks

These public items back the engine. Most programs never touch them directly, but they are exported and documented here for completeness.

### `CharClass`

A set of inclusive byte ranges, optionally negated. Used internally for classes; you can build one by hand.

```glide
pub struct CharClass {
    ranges: *Vector<i32>,   // [lo1, hi1, lo2, hi2, ...] inclusive
    negated: bool,
}
```

| Method | Signature | Description |
| --- | --- | --- |
| `new` | `fn new() -> *CharClass` | Empty, non-negated class. |
| `add` | `fn add(self: *CharClass, lo: i32, hi: i32)` | Add an inclusive byte range. |
| `contains` | `fn contains(self: *CharClass, b: i32) -> bool` | Test byte `b` (respects `negated`). |

```glide
import stdlib::regex::*;

fn main() -> i32 {
    let cc: *CharClass = CharClass::new();
    cc.add(48, 57);   // '0'..'9'
    cc.add(65, 70);   // 'A'..'F'
    if cc.contains(53)  { println!("'5' in class"); }   // true
    if !cc.contains(103) { println!("'g' not in class"); } // true
    return 0;
}
```

### Exported constants

These name the internal opcodes, AST node kinds, flag bits, assertion kinds, and limits. They are mainly of interest when inspecting `re.flags` or extending the engine.

| Group | Constants |
| --- | --- |
| Flag bits | `RX_FLAG_I` (1), `RX_FLAG_M` (2), `RX_FLAG_S` (4), `RX_FLAG_X` (8), `RX_FLAG_U` (16) |
| Assertion kinds | `RX_AHEAD_POS` (0), `RX_AHEAD_NEG` (1), `RX_BEHIND_POS` (2), `RX_BEHIND_NEG` (3) |
| Limits | `RX_MAX_GROUPS` (64) |
| VM opcodes | `RX_OP_CHAR`, `RX_OP_ANY`, `RX_OP_ANY_NL`, `RX_OP_CLASS`, `RX_OP_BOL`, `RX_OP_EOL`, `RX_OP_STR_BEG`, `RX_OP_STR_END`, `RX_OP_WORDB`, `RX_OP_NWORDB`, `RX_OP_JMP`, `RX_OP_SPLIT`, `RX_OP_SAVE`, `RX_OP_BACKREF`, `RX_OP_ASSERT`, `RX_OP_ASRT_END`, `RX_OP_MATCH` |
| AST node kinds | `RX_AST_LIT`, `RX_AST_ANY`, `RX_AST_CLASS`, `RX_AST_CONCAT`, `RX_AST_ALT`, `RX_AST_QUANT`, `RX_AST_GROUP`, `RX_AST_ANCHOR`, `RX_AST_BACK`, `RX_AST_LOOK` |

The flag bits are `OR`-able, so you can test `re.flags`:

```glide
import stdlib::regex::*;

fn main() -> i32 {
    let re: *Regex = Regex::compile_with("abc", "is").unwrap();
    if (re.flags & RX_FLAG_I) != 0 { println!("case-insensitive"); }
    if (re.flags & RX_FLAG_S) != 0 { println!("dot-all"); }
    return 0;
}
```

### Internal types

`RxNode` (AST node), `RxParser` (pattern parser), and `RxCompiler` (AST-to-bytecode compiler) are exported structs used internally by `compile`. They have no stable public method surface and should be treated as implementation detail — do not depend on their fields.

## Unsupported / known limitations

Documented honestly so you do not reach for features that silently behave differently:

| Feature | Status |
| --- | --- |
| Unicode property classes (`\p{...}`), Unicode-aware `\w`/`.`/case-fold | Not supported — engine is byte-oriented, `i` folds ASCII only. |
| POSIX bracket classes (`[[:alpha:]]`) | Not supported — use explicit ranges or `\d`/`\w`/`\s`. |
| Atomic groups `(?>...)`, possessive quantifiers (`a++`, `a*+`) | Not supported. |
| Conditionals `(?(1)...)`, recursion `(?R)`, subroutine calls `(?1)` | Not supported. |
| Comments via `(?#...)` | Not supported (use the `x` flag with `#`). |
| `\Z` semantics (before a trailing newline) | Treated identically to `\z` (absolute end). |
| Octal escapes beyond `\0`, `\cX` control escapes, `\Q...\E` | Not supported. |
| `${name}` replacement token as a bare Glide string literal | Collides with Glide string interpolation — see the callout under [Replacing](#replacing). |

> [!note]
> Compilation rejects truly malformed patterns (unbalanced `(`/`[`, dangling quantifiers, bad `\x`, trailing `\`). Constructs that merely aren't supported (e.g. `(?>...)`) generally fail to parse with a generic error rather than being silently accepted — always check `.is_ok()` when accepting patterns from outside your program.

## See also

- [strings](/book/13-strings) — `split`, `contains`, `substring`, `to_lower` for non-regex text work (cheaper when you don't need a pattern).
- [vectors](/book/14-vectors) — the `*Vector<*Match>` / `*Vector<string>` returned by `find_all` / `split`.
- [collections](/book/16-collections) — the `HashMap` that backs the named-group name→index table.
- [prelude](/book/12-prelude) — the `?*Match` / `!*Regex` (`some`/`none`/`ok`/`err`) conventions used throughout.
