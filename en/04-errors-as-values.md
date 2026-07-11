<!-- desc: Glide has no exceptions. Failures live in return types: !T for "T or an error", ?T for "T or nothing". The ? operator turns five lines of error handling into one. -->
# Errors as values

> [!learn]
> Why Glide doesn't have exceptions. The two types that replace them: `!T` (a value or an error) and `?T` (a value or nothing). The `?` operator that bails out automatically. The `??` operator for defaulting. And `defer_err` for cleanup that only fires when something goes wrong.

In Python, a failing function *throws an exception* — a hidden second return path that interrupts normal flow until something catches it. In Glide, **a failing function returns a special value** that the caller has to look at. Failure modes live in the type signature. Nothing is hidden.

This sounds like more work, and at first it is — but the payoff is that you can't accidentally ignore an error, and every place where things can go wrong is **visible right in the source**.

## The two failure-shaped types

There are two types that encode "the thing might not be there":

- **`!T`** — pronounce "bang T," meaning "*a T, or an error message*". Built with `ok(value)` or `err("message")`.
- **`?T`** — pronounce "maybe T," meaning "*a T, or nothing*". Built with `some(value)` or `none()`.

Use `!T` when something **failed for a reason worth explaining**. Use `?T` when there's just **no value to return**, and you don't need a reason.

```glide
fn parse_int(s: string) -> !i32 {
    if s.eq("") { return err("empty input"); }
    if !all_digits(s) { return err("not a number"); }
    return ok(/* the parsed value */ 42);
}

fn first_vowel(s: string) -> ?string {
    for let i: i32 = 0; i < s.len(); i = i + 1 {
        if is_vowel(s.at(i).to_int()) {
            return some(s.substring(i, i + 1));
        }
    }
    return none();
}
```

> [!note] Why two types instead of one?
> A lot of languages collapse both into one `Option` or `Result`. Glide keeps them separate because they answer different questions: `?T` is "is it here?" and `!T` is "did it succeed?". Mixing them muddles intent — you'd write `Option<Result<T, E>>` in Rust and need a sentence to explain what it means. The two-type system makes intent obvious at a glance.

## Reading the value out

You inspect both types through **methods**, not fields. Two ask a yes/no question; one hands you the payload.

For `!T`:
- `.is_ok()` is `true` when the operation succeeded, `.is_err()` when it failed
- `.unwrap()` returns the value (**panics** if it's the error case)
- `.unwrap_err()` returns the message (panics if it actually succeeded)

```glide
let r: !i32 = parse_int("42");
if r.is_ok() {
    println!("parsed: ${r.unwrap()}");
} else {
    println!("error: ${r.unwrap_err()}");
}
```

For `?T`:
- `.is_some()` is `true` when there's a value, `.is_none()` when there isn't
- `.unwrap()` returns it (panics if there's nothing)

```glide
let v: ?string = first_vowel("hello");
if v.is_some() {
    println!("got: ${v.unwrap()}");
} else {
    println!("no vowel");
}
```

> [!mistake] `.unwrap()` panics — guard it or default it
> `unwrap()` is **not** a silent peek at the payload. If you call it on the failure case, it prints `panic: called unwrap() on an err value` and **aborts the process**. That's deliberate: an unchecked failure should crash loudly, not hand you a zeroed-out garbage value. Only call `.unwrap()` after `.is_ok()` / `.is_some()` has confirmed there's something there — or reach for `?`, `??`, or `.unwrap_or(...)` (below), which never panic.

## The `?` operator

Manually checking `.is_err()` after every fallible call gets tedious fast:

```glide
fn pipeline(s: string) -> !i32 {
    let a: !i32 = parse_int(s);
    if a.is_err() { return err(a.unwrap_err()); }   // bail
    let b: !i32 = parse_int(/* something else */ s);
    if b.is_err() { return err(b.unwrap_err()); }   // bail again
    return ok(a.unwrap() + b.unwrap());
}
```

The `?` operator collapses that pattern to one character. Place it right after a `!T` value:

```glide
fn pipeline(s: string) -> !i32 {
    let a = parse_int(s)?;    // err → return err; ok → unwrap to a, inferred as i32
    let b = parse_int(s)?;
    return ok(a + b);
}
```

What `?` does, mechanically:
1. If the value is the error case (`.is_err()`), return that error from the enclosing function.
2. Otherwise, evaluate to the unwrapped value.

It only works inside a function that itself returns `!T` (or `?T`, which has analogous semantics for `none`).

> [!tip] `?` is the most Glide-y operator
> If you take one thing from this chapter, take this: `?` is how idiomatic Glide handles errors. Long chains of `if x.is_err() { return err(...); }` are usually a sign that you should be using `?` instead. The signature still announces "this can fail"; the body just gets out of the way.

## The `??` operator: defaults

Sometimes you don't care about the error — you just want a fallback value. `??` is the operator for that:

```glide
let port: i32 = parse_int(env_get("PORT")) ?? 8080;
```

If `parse_int` succeeds, `port` gets its value. If it fails, `port` gets `8080`. No `if`, no `match`, no early-return.

`??` also works on `?T`:

```glide
let first: string = first_vowel(input) ?? "no vowels";
```

The right-hand side can itself be an *error*. `?? err(msg)` converts a "nothing" into a real failure, so a following `?` can carry it upward — a clean way to turn an `?T` lookup into an `!T`:

```glide
fn require(k: string) -> !i32 {
    let v: i32 = (lookup(k) ?? err("missing key"))?;   // none → err → propagates
    return ok(v);
}
```

## More ways to unpack: the method family

`?` and `??` cover most code, but `!T` and `?T` carry a fuller set of methods for when you want a value out without an `if`. None of these except `.unwrap()`/`.expect()` can panic:

```glide
// Give up the error, take a fallback — never panics:
let port: i32 = parse_int("").unwrap_or(8080);

// Insist it worked; panic with YOUR message if it didn't:
let n: i32 = parse_int("42").expect("config value must parse");

// Turn a `?T` "nothing" into an `!T` error so `?` can carry it:
let asres: !i32 = lookup("x").ok_or("key not found");
```

The full family:

- **`.unwrap_or(x)`** / **`.unwrap_or_else(f)`** — the value, or a fallback (a constant, or one computed by `f`).
- **`.expect(msg)`** — like `unwrap()`, but the panic message is yours.
- **`.map(f)`** — transform the success/present value, leaving the failure untouched (`!T` → `!U`, `?T` → `?U`).
- **`.and_then(f)`** — chain another fallible step; `f` itself returns an `!U` (or `?U`), and the errors flow through.
- **`.ok_or(msg)`** — `?T` → `!T`, supplying the error message for the `none` case.
- **`.filter(pred)`** — `?T` → `?T`, dropping to `none` when `pred` is false.

> [!note] There's also a combined `?!T`
> When a lookup can *miss*, *hit but be corrupt*, or *hit cleanly*, Glide composes the two types: `?!T` — "a value, an error, or nothing" — layers a result inside an option. You reach its value the same way (`.is_some()` then `.unwrap()`, or `??` for a default). It's a niche shape; reach for it only when all three outcomes are genuinely distinct.

## Constructing the values

The constructors are lowercase functions:

```glide
return ok(42);
return err("bad input");
return some("hi");
return none();
```

All four are lowercase calls. `none()` takes no argument because there's nothing to wrap; the other three take the thing they wrap.

## `defer` and `defer_err`

When a function opens a resource (a file, a connection, an allocation) it usually needs to close it before returning — *whether the function succeeded or not*. Glide has two keywords for that.

**`defer`** schedules code to run when the enclosing function exits, no matter how (normal return, `?` propagation, early `return`). It's how you guarantee cleanup:

```glide
fn process(path: string) -> !i32 {
    let f: *File = open(path)?;
    defer f.close();      // runs when this function returns, period

    let line: string = f.read_line()?;   // if this fails, f still gets closed
    return ok(line.len());
}
```

**`defer_err`** is the same idea but only fires on the **error path** — useful for compensating actions:

```glide
fn create_user(name: string) -> !User {
    let id: i64 = db_insert(name)?;
    defer_err db_delete(id);            // roll back ONLY if something below fails

    send_welcome_email(name)?;          // if this fails, the rollback runs
    return ok(User { id: id, name: name });
}
```

If `send_welcome_email` fails, `defer_err` runs and the partial insert gets rolled back. If everything succeeds, `defer_err` is skipped — the user stays.

> [!tip] When to use `defer` vs `defer_err`
> `defer` for things that need to happen regardless (close a file, free memory). `defer_err` for compensation that only makes sense if something else failed (roll back a half-committed change).

## Compared to Python's try/except

Take this Python:

```python
def get_config(path):
    try:
        with open(path) as f:
            data = json.load(f)
        return data["port"]
    except FileNotFoundError:
        return 8080
    except json.JSONDecodeError as e:
        raise ValueError(f"bad JSON: {e}")
```

In Glide, the same logic looks like this:

```glide
import stdlib::fs::*;
import stdlib::json::*;

fn get_config(path: string) -> !i32 {
    let raw: string = fs_read_or_default(path, "");    // missing file → ""
    if raw.eq("") { return ok(8080); }                 // default port
    let cfg: *JsonValue = JsonValue::parse(raw);
    let port: i32 = cfg.get_int("port")?;              // missing/non-int key → bubble up
    return ok(port);
}
```

Notice:
- `fs_read_or_default` collapses the "missing file" case to a fallback inline — no `try`/`except`.
- `cfg.get_int("port")` returns `!i32`, so the `?` propagates a "no such key" / "not an integer" error — the caller sees it as `!i32` with that message.
- The return type `!i32` *announces* that this function can fail. Anyone calling it knows immediately.

> [!mistake] Don't try to fake exceptions
> Resist building your own panic mechanism on top of `!T`. The whole point of errors-as-values is that the type announces the failure. If you find yourself wanting to "throw and forget," it usually means you haven't decided who's responsible for handling the failure yet — and that decision is what makes a program correct.

## When errors are truly unrecoverable

For genuinely impossible states ("the array is empty here, which my invariants forbid"), use `panic!` or `assert!` — they print a message + source location and abort the process:

```glide
let v: *Vector<i32> = Vector::new();
v.push_all!(1, 2, 3);
if v.len() == 0 {
    panic!("this can't happen — I just pushed three elements");
}
```

But save this for genuine "impossible" cases. Anything a user or the network can trigger should be `!T` and propagate normally.

## Recap

> [!recap]
> Glide has **no exceptions**. Failures live in return types. Use `!T` for failures with a reason and `?T` for "might be nothing." Check `.is_ok()` / `.is_some()` before `.unwrap()` (which panics on failure), or use `?` to bail automatically. `??` provides a default value — and `?? err(msg)` upgrades a "nothing" into a real error. `.unwrap_or`, `.map`, `.and_then`, and `.ok_or` round out the toolkit. `defer` runs cleanup on any exit; `defer_err` only on the error path. `panic!` is for impossible states, not for user errors.

## Where to next

You can now write functions that fail safely. The next chapter — [Memory model](/book/05-memory-model) — explains the other half of Glide's safety story: how the language tracks who owns each piece of memory without a garbage collector, and without lifetime annotations like Rust.
