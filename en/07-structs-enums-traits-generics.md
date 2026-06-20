<!-- desc: Model your own data and behaviour. Structs for records, enums for one-of-several, traits for shared interface, generics for code that works on many types. -->
# Structs, enums, traits, generics

> [!learn]
> The four building blocks for modelling your own types: **structs** (records of fields), **enums** (one-of-several variants), **traits** (shared behaviour), and **generics** (code that works on many types). By the end you'll be able to write a `User` struct, give it a method, define a `Greetable` trait it implements, and write a function that works on any `Greetable`.

The primitives from chapter 2 (`i32`, `string`, `bool`...) get you started. To model your own data — a user, an HTTP request, a tree node — you reach for **structs** and **enums**. To share behaviour across types you reach for **traits**. To write code once that works on many types, **generics**. This chapter is the whole modelling toolkit.

## Structs: bundles of fields

A `struct` is a fixed record of named fields, each with its own type.

```glide
struct User {
    id:    i64,
    name:  string,
    admin: bool,
}
```

Build a value with the struct literal syntax — every field has to be set:

```glide
let u: User = User {
    id:    42,
    name:  "alice",
    admin: false,
};
```

Read fields with `.field`:

```glide
println!(u.name);
if u.admin { println!("is admin"); }
```

> [!note] Coming from Python's classes or dataclasses
> Structs are closer to a Python `@dataclass` than a regular class — they're plain data with explicit fields. No `__init__`. No inheritance. To attach behaviour, you'll use `impl` (next).

### Methods with `impl`

Want a function that takes a `User`? You could write a free function — but it's nicer to attach it directly to the type:

```glide
impl User {
    fn display_name(self: User) -> string {
        if self.admin {
            return "@".concat(self.name).concat(" (admin)");
        }
        return "@".concat(self.name);
    }
}

fn main() -> i32 {
    let u: User = User { id: 1, name: "alice", admin: true };
    println!(u.display_name());   // @alice (admin)
    return 0;
}
```

A few things:
- `impl User { ... }` opens a block of methods on `User`.
- The first parameter is `self` — the receiver. Its type tells the compiler whether the method takes ownership (`self: User`), borrows shared (`self: &User`), or borrows mutably (`self: &mut User`).
- At the call site, `u.display_name()` looks like an attribute access but actually invokes the method, passing `u` as `self`.

### Static / associated functions

Functions that *belong to* a type but don't take a receiver (no `self`) — useful for constructors:

```glide
impl User {
    fn new(id: i64, name: string) -> User {
        return User { id: id, name: name, admin: false };
    }
}

let u: User = User::new(1, "alice");
```

Call them with `Type::function(...)`. By convention, every struct that allocates on the heap has a `Type::new(...)` constructor.

### `Self` inside `impl`

Inside an `impl` block you can write `Self` instead of repeating the type's name. It stands for "the type this `impl` is for," so the two refer to the same thing:

```glide
struct Client { token: string, }

impl Client {
    fn new(token: string) -> Self {        // Self == Client
        return Self { token: token };      // Self in a struct literal
    }

    fn dummy() -> Self {
        return Self::new("");              // Self::method() call
    }
}
```

`Self` works in the return type, in struct literals (`Self { .. }`), in `Self::assoc` paths, in casts (`x as *Self`), and in receiver params (`self: *Self`). It's purely a convenience — `Client` and `Self` are interchangeable inside the block — but it keeps methods readable and survives a rename of the type.

## Field privacy

By default a struct's fields are **private**: visible only inside the file that declares the struct. Mark a field exported with either the `pub` keyword or the short `!` sigil — both mean the same thing, "readable from any file."

```glide
pub struct Account {
    pub name:  string,   // exported (long form)
    !email:    string,   // exported (short sigil — same as `pub email`)
    balance:   i64,      // private to this file
}
```

`pub name` and `!email` are interchangeable spellings; pick whichever reads better. A bare `field: T` stays private.

Methods are public regardless — `pub`/`!` on a field controls *field* access, not method access. A method declared in `Account`'s file is callable from anywhere, even if it touches private fields.

> [!mistake] A struct with any private field can't be built with a literal from another file
> The struct literal `Account { name: ..., balance: ... }` has to name every field — including the private ones — so it only compiles inside the declaring file. From another file you'd get a compile error on the private field. The fix is the same pattern you already use for heap types: expose a constructor.
>
> ```glide
> impl Account {
>     pub fn new(name: string) -> Self {
>         return Self { name: name, balance: 0 };   // OK: same file
>     }
> }
>
> // another file:
> let a: Account = Account::new("alice");   // works
> println!(a.name);                         // OK, name is pub
> // a.balance                              // compile error: private field
> ```

## Enums: one-of-several

A `struct` packs *all* of its fields. An `enum` says "the value is **exactly one** of these named variants":

```glide
enum Shape {
    Circle,
    Square,
    Triangle,
}

let s: Shape = Shape::Square;
```

Use `match` to do something different for each variant — and the compiler will yell if you forget one:

```glide
fn sides(s: Shape) -> i32 {
    return match s {
        Shape::Circle    => { return 0; },
        Shape::Square    => { return 4; },
        Shape::Triangle  => { return 3; },
    };
}
```

### Variants with data

The real power of enums is that each variant can carry **different** data:

```glide
enum Event {
    Login(string),                    // a username
    Logout,
    Message(string, string),          // from, body
}

fn describe(e: Event) -> string {
    return match e {
        Event::Login(u)        => { return "login: ".concat(u); },
        Event::Logout          => { return "logout"; },
        Event::Message(f, b)   => { return f.concat(": ").concat(b); },
    };
}
```

Each arm of the `match` destructures the variant's payload into local bindings. `Login(u)` binds `u` to the username when that arm fires.

> [!tip] This is the killer feature
> If you've used Python's `if isinstance(x, ...)` chains or TypeScript's discriminated unions, enums with data are the same idea but the compiler enforces exhaustiveness. You can't "forget" a case — the program won't compile. Big bug class eliminated.

### `?T` and `!T` are enums

The types from chapter 4 (`?T` and `!T`) are basically enums under the hood. `?T` has two variants: "has value" and "none." `!T` has two: "ok" and "err." They get special syntax because they're so common, but the mental model is the same as a normal enum.

## Traits: shared behaviour

A **trait** is a contract: "any type that has these methods can be used here." You declare it like a class with no implementation, then say which types satisfy it.

```glide
trait Greetable {
    fn greet(self: &Self) -> string;
}
```

`Self` is the placeholder for "whatever type implements this trait." When `User` implements `Greetable`, `Self` becomes `User` everywhere in the trait.

```glide
impl Greetable for User {
    fn greet(self: &User) -> string {
        return "hello, ".concat(self.name);
    }
}
```

You can now call `.greet()` on any `User`:

```glide
let u: User = User::new(1, "alice");
println!(u.greet());     // hello, alice
```

The same trait can be implemented for **multiple types** independently:

```glide
struct Dog { name: string, }

impl Greetable for Dog {
    fn greet(self: &Dog) -> string {
        return "woof, ".concat(self.name);
    }
}
```

Now both `User` and `Dog` are `Greetable`.

### Default methods

A trait can provide a default implementation that types inherit unless they override:

```glide
trait Greetable {
    fn name(self: &Self) -> string;

    fn greet(self: &Self) -> string {
        return "hello, ".concat(self.name());
    }
}
```

Now any type that implements `name()` automatically gets `greet()` for free.

### Trait bounds on functions

Once `Greetable` exists, you can write a function that works on *any* type that implements it:

```glide
fn say_hi<T: Greetable>(thing: &T) {
    println!(thing.greet());
}

fn main() -> i32 {
    let u: User = User::new(1, "alice");
    let d: Dog  = Dog  { name: "rex" };
    say_hi(&u);    // hello, alice
    say_hi(&d);    // woof, rex
    return 0;
}
```

Read `<T: Greetable>` as "T is any type, with the constraint that it implements Greetable." The compiler generates a specialized version for each concrete type at compile time — same machinery as Rust's monomorphization, or C++ templates.

> [!tip] Coming from Python's duck-typing
> Python lets you call `thing.greet()` on anything that happens to have a `greet` method. Glide makes the contract explicit (`<T: Greetable>`), so the compiler can verify *before the program runs* that every type passed in really does have a working `greet`. Slightly more typing for you, way less runtime surprises.

### Dynamic dispatch with `*dyn Trait`

Sometimes you want a runtime collection of mixed types — say, a `Vector` of "any Greetable, doesn't matter which." For that, use `*dyn Trait`. You cast a **heap pointer** (`*User`, `*Dog`) — not a borrow — to the trait type:

```glide
let things: *Vector<*dyn Greetable> = Vector::new();
let u: *User = new User { id: 1, name: "alice", admin: false };
let d: *Dog  = new Dog  { name: "rex" };
things.push(u as *dyn Greetable);
things.push(d as *dyn Greetable);

for t in things {
    println!(t.greet());
}
```

`*dyn Greetable` is a pair of pointers under the hood (one to the data, one to the type's method table). The cost: a method call goes through a lookup at runtime. The win: a single collection can hold heterogeneous types. (`new T { ... }` allocates a raw heap pointer — see [the memory model](/book/05-memory-model) — which is what you store in a long-lived collection.)

> [!mistake] Default to `<T: Trait>`, reach for `*dyn Trait` only when needed
> Generic functions are faster (no runtime lookup) and the compiler optimizes harder. Use `*dyn Trait` when you genuinely need a heterogeneous collection — not as a habit.

## Generics: code that works on many types

You already saw generics on `Vector<T>` and `HashMap<V>` — those are pre-built. You can write your own:

```glide
struct Pair<A, B> {
    first:  A,
    second: B,
}

impl<A, B> Pair<A, B> {
    fn new(a: A, b: B) -> Pair<A, B> {
        return Pair { first: a, second: b };
    }
}

fn main() -> i32 {
    let p: Pair<i32, string> = Pair::new(42, "answer");
    println!(p.second);
    return 0;
}
```

`<A, B>` are **type parameters** — placeholders that get filled in when someone uses the struct. The compiler generates a specialized version for each concrete pairing (`Pair<i32, string>`, `Pair<bool, f64>`, etc.).

### Bounds on generics

You'll often want to constrain the type parameter — "any T, **as long as** it implements some trait." The bound is what lets you *call that trait's methods* inside the generic function:

```glide
trait Measured {
    fn size(self: &Self) -> i32;
}

fn largest<T: Measured>(items: &*Vector<*T>) -> *T {
    let mut best: *T = items.get(0);
    for x in items {
        if x.size() > best.size() { best = x; }   // .size() is allowed by the bound
    }
    return best;
}
```

`<T: Measured>` says "T is anything, as long as it implements `Measured`." Without that bound the compiler wouldn't let us call `x.size()` — it has no way to know the method exists. Bounds are what make generic code both flexible and type-safe.

You can require multiple traits with `+`:

```glide
trait Named { fn label(self: &Self) -> string; }

fn announce<T: Measured + Named>(item: *T) {
    println!(item.label(), "has size", item.size());   // both bounds in play
}
```

> [!note] The built-in numeric types don't need a bound
> `i32`, `f64`, etc. support `<`, `>`, `==` directly, so you compare them with operators — no trait involved. Bounds come into play when you write generic code over *your own* types and need to guarantee they provide some behaviour.

## Putting it all together

A worked example — a tiny "shape" library tying every concept together:

```glide title="shapes.glide"
trait Area {
    fn area(self: &Self) -> f64;
}

struct Circle { radius: f64, }
struct Square { side: f64, }

impl Area for Circle {
    fn area(self: &Circle) -> f64 {
        return 3.14159 * self.radius * self.radius;
    }
}

impl Area for Square {
    fn area(self: &Square) -> f64 {
        return self.side * self.side;
    }
}

fn total_area<T: Area>(shapes: &*Vector<*T>) -> f64 {
    let mut sum: f64 = 0.0;
    for s in shapes { sum = sum + s.area(); }
    return sum;
}

fn main() -> i32 {
    let circles: *Vector<*Circle> = Vector::new();
    circles.push(&Circle { radius: 1.0 });
    circles.push(&Circle { radius: 2.0 });
    println!("circles total:", total_area(&circles));
    return 0;
}
```

Six concepts: `trait`, `struct`, `impl`, `for`, generic function with a trait bound, generic over a heap pointer. Under ~30 lines.

## Where to next

You can model data with structs and enums, share behaviour with traits, and write reusable functions with generics. The next chapter — [Concurrency](/book/07-concurrency) — covers how to make multiple things happen at once.

> [!recap]
> **Structs** are records of named fields. **`impl`** attaches methods. **Enums** are "exactly one of these variants," each variant can carry its own data, and `match` enforces handling every variant. **Traits** define shared behaviour; types `impl Trait for MyType` to opt in. **Generics** (`<T: Trait>`) let you write code that works on any type satisfying a contract — checked at compile time, zero runtime cost.
