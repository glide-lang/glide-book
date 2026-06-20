<!-- desc: Glide's compiler is a collaborator, not a gatekeeper. It catches typos, type mismatches, privacy violations, and memory bugs before you run — and most diagnostics come with a one-click fix. -->
<!-- keywords: errors, diagnostics, did you mean, quick fix, glide fix, lints, borrow checker, private field, suggestions -->
# How the compiler finds your bugs

> [!learn]
> The compiler as a pair-programmer. How a diagnostic is laid out, and how to read it. The "did you mean?" suggestions for typos. One-click quick fixes — in your editor over the LSP and from `glide fix`. The errors that protect your invariants: privacy, borrows, and unused code. How to silence a lint when you really mean it. And keeping the layout tidy with `glide fmt`.

You've seen how failures that happen *at runtime* become values you handle (`!T`, `?T`). This chapter is about the other half: the mistakes Glide catches **before your program ever runs**. The compiler reads your code the way a careful reviewer would — and when it finds something, it doesn't just say "no," it tries to tell you exactly what to do instead.

## Anatomy of a diagnostic

Every message the compiler prints has the same shape. Here's a real one:

```text
x unknown-type
  unknown type `Strng`; did you mean `string`?

  in src/main.glide:2:12
2 |     let x: Strng = "hi";
  |            -----
  > check the spelling, or `import` the module that declares it
```

Reading top to bottom:

- **`x unknown-type`** — the severity glyph (`x` error, `!` warning, `i` info) and the **code**. The code is a stable handle you can search for, suppress, or look up.
- **The message** — what went wrong, in plain language. Often it ends with a concrete suggestion.
- **The location** — `file:line:col`, clickable in most terminals.
- **The underline** — points at the exact span, so you don't hunt for the character.
- **`>` help** — a one-line hint on how to resolve this *class* of error.

The same information flows to your editor over the **intelligent LSP**, where the underline becomes a squiggle and the help becomes a hover. The language server also drives completions, go-to-definition, semantic highlighting, and code actions — the quick fixes below are the same fixes the editor offers on its lightbulb menu.

Codes come from every stage of the compiler, including the parser: a stray token or a forgotten `;` is reported as `expected-token` with a precise span (and an offered `;`-insert fix), so even syntax mistakes point you at the character to change.

## "Did you mean?" — typo suggestions

Mistype a name and the compiler measures how close it is to the names actually in scope, then suggests the nearest one. This works for four kinds of names:

```glide
let x: Strng = "hi";        // unknown type `Strng`; did you mean `string`?
let y: i32 = cont;          // unknown name `cont`; did you mean `count`?
let z = greting();          // unknown function `greting`; did you mean `greeting`?
return client.tokn;         // no field `tokn` on struct `Client`; did you mean `token`?
```

The match is deliberately conservative — short names need an almost-exact hit, so you won't get noisy guesses like `ok` → `no`. If nothing is genuinely close, you just get the plain error with no suggestion.

> [!tip]
> A suggestion is more than text. Each of these diagnostics carries a **fix**, so your editor offers a one-click **"Change to `string`"** action, and `glide fix` can apply it from the command line. See [quick fixes](#quick-fixes) below.

## Quick fixes

Many diagnostics know how to repair themselves. In your editor they show up on the lightbulb / `Ctrl+.` menu as **quick fixes**; on the command line, `glide fix` applies every safe fix in one pass.

```sh
glide fix src/main.glide
```

What's auto-fixable today:

| You wrote | The fix |
| --- | --- |
| `let x: Strng = …` | Change `Strng` → `string` (the suggestion) |
| `let n: int = …` | Change the retired `int` → `i32` |
| `let x = 5` *(no `;`)* | Insert the missing `;` |
| `let mut x = 5;` *(never reassigned)* | Remove the unnecessary `mut` |
| `let tmp = …` *(unused)* | Prefix with `_` |
| a bare `c.recv()` result | Wrap in `some(...)` / propagate with `?` |

> [!try]
> Write `let count: i32 = 5` then on the next line `let total = conut + 1;`. The compiler flags `conut` and offers **Change to `count`**. Accept it, and the typo is gone — no manual retyping.

## Errors that protect your invariants

Some diagnostics aren't about typos at all — they stop you from breaking a rule the language guarantees.

### Field privacy

A struct field without `pub` is private **to the file that declares it**. Reading it from another file is an error, not a warning:

```glide
// core.glide
pub struct Client {
    token: string,        // private — no `pub`
}

// main.glide
import core;
fn main() -> i32 {
    let c = core::Client::new("…");
    let t = c.token;      // x private-field: `token` is private to its own file
    return 0;
}
```

The same rule governs construction: a struct with any private field can't be built with a literal from another file (`private-construction`) — it owns its construction through a public function like `Client::new(...)`. This is what lets a type keep an invariant: outsiders can only touch what you chose to expose.

> [!note]
> Method privacy works differently from field privacy: methods are reachable across files regardless of `pub`, which is why `v.push(...)` works on a `Vector` even though `push` isn't marked `pub`. Editor completion mirrors this — it hides private *fields* cross-file but still offers methods.

### Borrow checking

Glide's memory model (previous chapter) is enforced at compile time. The compiler refuses code that would alias or use freed memory:

- **`overlap-borrow`** — taking `&x` and `&mut x` in the same call. Split it into separate statements.
- **`use-after-free`** — touching a value after `.free()` consumed it.
- **`arena-escape`** — returning a pointer into an arena that's about to be reset.

These never reach runtime, so a whole class of dangling-pointer bugs is simply unrepresentable.

## Lints: the compiler's smaller suggestions

Beyond hard errors, the compiler points out code that's probably not what you meant — as warnings that don't block the build:

- **`unused-var` / `unused-param` / `unused-fn`** — declared but never used. Fix: prefix with `_`, or delete it.
- **`unnecessary-mut`** — a `mut` binding that's never reassigned. Fix: remove `mut`.
- **`unused-result`** — a `!T` / `?T` you didn't check. Fix: handle `.ok`, propagate with `?`, or default with `??`.
- **`unfreed-alloc`** — a `malloc`'d handle with no matching `free` / `defer free`.

Each of these has a quick fix or a one-line help hint, so the path forward is always visible.

## Silencing a lint on purpose

Sometimes you *mean* the thing a lint flags. Attach `@allow` to the declaration to suppress a specific code:

```glide
@allow("unused-fn")
fn scaffolding() -> i32 { return 0; }    // kept on purpose, no warning
```

`@allow("unused")` silences the whole unused-* family; `@allow("all")` silences everything on that declaration. Use it sparingly — a silenced lint is a note to the next reader that you considered it.

## Formatting: `glide fmt`

A consistent layout is one less thing to argue about. `glide fmt` reparses a file and prints it back in canonical form:

```sh
glide fmt src/main.glide            # write the formatted result to stdout
glide fmt src/main.glide --write    # rewrite the file in place
```

It's a *faithful* round-trip — formatting never changes the meaning of your code, and it preserves the source-only spellings that earlier versions used to drop: the `!field` export sigil, `Self` inside `impl` bodies, `trait` declarations, and the `impl Trait for Type` clause all survive unchanged.

> [!note]
> This is the same formatter that backs **format-on-save** in your editor over the LSP, so a manual `glide fmt --write` and an editor save produce identical output. Run it from a pre-commit hook and your diffs stay about logic, not whitespace.

## Putting it together

The workflow the compiler is built for:

1. **Write** a little code.
2. **Save** — your editor shows squiggles in real time (the same diagnostics `glide check` prints), and format-on-save tidies the layout.
3. **Glance** at the message and the `>` hint; if there's a quick fix, take it.
4. **Run `glide fix`** before a commit to sweep up the mechanical stuff (typos, missing semicolons, stray `mut`, unused bindings), and `glide fmt --write` to normalize formatting.

> [!recap]
> Diagnostics have a code (from every stage, parser included), a precise span, and a help line. Typos get "did you mean?" suggestions that double as one-click fixes in the intelligent LSP and from `glide fix`. Privacy and borrow rules are enforced as errors, not conventions. Lints catch the smaller stuff and mostly fix themselves. `glide fix` applies every safe fix at once, and `glide fmt` keeps the layout canonical without ever touching meaning.
