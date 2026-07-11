<!-- desc: Make multiple things happen at once with M:N coroutines, channels, and select. No async/await — Glide takes the Go-shaped path. -->
# Concurrency

> [!learn]
> How to run many things at once in Glide. The difference between `spawn` (coroutines) and `spawn_thread` (OS threads). Channels for passing values safely between them. The `select!` macro for waiting on whichever channel fires first. Why Glide picked the Go shape over Python's async/await.

If a program waits on a network read, then a disk write, then another network read — it spends most of its time *blocked on something else's clock*. The fix is to do other useful work during those waits. There are several ways to do this; Glide picks one specific shape inspired by Go.

## The two ways Glide schedules work

You'll meet two keywords. They look nearly identical but do very different things underneath.

- **`spawn`** — start a **coroutine** (a.k.a. "go-routine" in Go). Cheap: a coroutine costs ~192 bytes of memory in Glide. The runtime can schedule millions of them across just a few OS threads (this is what "M:N" means — M coroutines on N threads). Use this for most things.
- **`spawn_thread`** — start a real **OS thread**. Expensive (~1MB stack each), but each one is truly independent. Use this when you need to call something that *blocks an OS thread* (a synchronous C library, a blocking syscall the runtime can't hook).

In day-to-day Glide code, **you'll use `spawn` almost exclusively.**

```glide
fn worker(id: i32) {
    println!("worker", id, "starting");
    // ... do something
    println!("worker", id, "done");
}

fn main() -> i32 {
    spawn worker(1);
    spawn worker(2);
    spawn worker(3);
    // wait for them somehow — see channels and WaitGroup below
    return 0;
}
```

> [!note] Why not async/await like Python?
> Python and JavaScript force the *function colour* problem: an `async def` can only be awaited from another `async def`. That splits the language in two. Glide's coroutines are invisible at the call site — any function can be `spawn`ed, and inside a coroutine you call normal functions normally. The runtime parks the coroutine on blocking I/O without changing the syntax.

## Channels: how coroutines talk

Coroutines don't share variables by default — they communicate through **channels**. A channel is a typed pipe: one end you `.send(value)` into, the other end you `.recv()` from.

```glide
fn producer(c: chan<i32>) {
    for i in 0..5 {
        c.send(i * i);
    }
    c.close();
}

fn main() -> i32 {
    let c: chan<i32> = make_chan(2);     // buffered: holds up to 2 pending values
    spawn producer(c);

    while let v = c.recv() {              // drains the channel until it's closed
        println!("got:", v);
    }
    return 0;
}
```

What's happening:
- `make_chan(2)` creates a buffered channel that can hold 2 values before `send` blocks.
- `c.send(i * i)` blocks if the buffer is full.
- `c.recv()` blocks if the buffer is empty, then returns the value directly — a `T`, not a wrapper. On a *closed, drained* channel it returns a zero-valued `T`.
- `while let v = c.recv() { ... }` is the idiom for "drain until close": it pulls values and stops cleanly once the channel is closed and empty. (There's no `loop` keyword in Glide — use `while let` here, or `while true { ... }` for an unconditional loop.)
- `c.close()` signals "no more values coming."

> [!tip] Channels replace locks
> In Python or Java you'd protect shared state with a `Lock`. In Glide you usually don't share — you pass values through channels instead. *"Don't communicate by sharing memory; share memory by communicating."* (The Go phrase fits perfectly.)

### Unbuffered channels

Pass `0` to `make_chan` for a **synchronous** channel — sender and receiver have to meet at the same point in time. Useful for handshakes:

```glide
let ready: chan<i32> = make_chan(0);
spawn function_that_signals_when_ready(ready);
ready.recv();          // blocks until the spawnee sends something
println!("the worker said it's ready");
```

## `select!`: waiting on multiple channels

When a coroutine wants to wait for *whichever* of several events fires first, use `select!`. Same shape as Go's `select` or Erlang's `receive`.

```glide
import stdlib::time::*;

fn main() -> i32 {
    let a: chan<string> = make_chan(0);
    let b: chan<string> = make_chan(0);
    let timeout: chan<i64> = after(Duration::from_millis(2000));   // fires after 2s

    spawn slow_query(a);
    spawn slow_query(b);

    select! {
        msg = a.recv() => { println!("a said:", msg); }
        msg = b.recv() => { println!("b said:", msg); }
        _   = timeout.recv() => { println!("timed out"); }
    }
    return 0;
}
```

Each arm is `binding = chan.recv() => { ... }`. The `recv()` hands you the value directly, so you use `msg` (not `msg.val`) inside the arm; use `_` when you only care that the channel fired. The first arm whose channel is ready wins; the rest are abandoned. If several are ready at once, `select!` picks one (currently in arm order; future versions may randomize).

> [!tip] `select!` + a timeout channel is the idiomatic deadline
> `after(d: Duration)` (from `stdlib::time`) returns a `chan<i64>` that fires once after the delay. Combining it with `select!` is how you give a query a budget without writing a timer by hand.

## A worker pool

Putting it together: spawn N worker coroutines, feed them jobs through a channel, collect results from another channel. Classic pattern, ~25 lines:

```glide title="workers.glide"
fn worker(id: i32, jobs: chan<i32>, results: chan<i32>) {
    while let j = jobs.recv() {            // drains until jobs is closed
        results.send(j * 2);               // pretend the work is `value * 2`
    }
    println!("worker", id, "exiting");
}

fn main() -> i32 {
    let jobs:    chan<i32> = make_chan(10);
    let results: chan<i32> = make_chan(10);

    for w in 1..=3 { spawn worker(w, jobs, results); }

    // queue 8 jobs
    for j in 1..=8 { jobs.send(j); }
    jobs.close();

    // collect 8 results
    for _ in 0..8 {
        let r: i32 = results.recv();
        println!("result:", r);
    }
    return 0;
}
```

Three workers share the queue. The first to be free picks up the next job. Channel-based, no shared memory, no locks.

## Waiting for spawned work: `WaitGroup`

Channels let you *collect* results, but sometimes you just need to wait until a batch of coroutines has finished — no values to gather. `stdlib::sync::WaitGroup` is a counter for exactly that: `add(n)` before you spawn, each worker calls `done()` when it finishes, and the parent `wait()`s until the counter hits zero.

```glide title="waitgroup.glide"
import stdlib::sync::*;

fn worker(id: i32, wg: *WaitGroup) {
    defer wg.done();               // decrement on every exit path
    println!("worker", id, "done");
}

fn main() -> i32 {
    let wg: *WaitGroup = WaitGroup::new();
    defer wg.free();

    wg.add(3);                     // expect three done() calls
    for w in 1..=3 { spawn worker(w, wg); }
    wg.wait();                     // blocks until all three finish

    println!("all workers finished");
    return 0;
}
```

Add the full count *before* spawning — calling `add` from a worker while the parent is already in `wait()` is a race. `defer wg.done()` guarantees the decrement fires on every return path.

## When you do need shared state

Sometimes one piece of data really has to be touched by many coroutines — a counter, a cache, a registry. Use `stdlib::sync::Mutex<T>`:

```glide
import stdlib::sync::*;

fn increment(m: *Mutex<i32>) {
    m.lock();
    m.set(m.get() + 1);   // read + write the guarded value
    m.unlock();
}

fn main() -> i32 {
    let m: *Mutex<i32> = Mutex::new(0);
    increment(m);
    increment(m);
    println!(m.get());    // 2
    return 0;
}
```

`m.lock()` blocks until the mutex is free; `m.get()` / `m.set(v)` read and write the guarded value; `m.unlock()` releases it. Lock and unlock come in pairs — every `lock()` needs a matching `unlock()` on every path out. If you'd rather not track that by hand, `m.with(fn)` runs a function while holding the lock and unlocks for you.

For a plain shared integer — a counter, a flag — `stdlib::sync::Atomic` is lighter than a mutex: `Atomic::new(0)`, then lock-free `.load()`, `.store(v)`, `.add(delta)` (returns the *prior* value), and `.cas(expected, desired)` for compare-and-swap.

> [!mistake] Don't reach for `Mutex` reflexively
> Locks are the right tool sometimes, but they're a frequent source of deadlocks and contention. Default to passing values through channels; reach for `Mutex` only when the data genuinely has to be shared by reference.

## When to use `spawn_thread`

If you're calling something that **blocks the OS thread** — a synchronous C library that doesn't cooperate with the runtime — you need a real OS thread so it doesn't freeze the coroutine scheduler:

```glide
spawn_thread call_into_blocking_c_library();
```

In normal Glide code (stdlib I/O, HTTP, channels, sleep), the runtime hooks blocking calls and parks the coroutine instead of the thread. So you rarely need `spawn_thread`.

## A real example: a tiny HTTP echo server

Putting `spawn` + channels + I/O together. This is a fully-working server:

```glide title="echo_server.glide"
import stdlib::net::listener::*;
import stdlib::net::tcp::*;
import stdlib::bytes::*;

fn handle(c: *TcpStream) {
    defer c.close();
    let r: !*ByteBuffer = c.read(4096);
    if !r.is_ok() { return; }
    let buf: *ByteBuffer = r.unwrap();
    let _ = c.write_buf(buf);   // echo the bytes straight back
    buf.free();                 // ByteBuffer is malloc-backed — free it explicitly
}

fn main() -> i32 {
    let r: !*TcpListener = TcpListener::bind(8080);
    if !r.is_ok() { return 1; }
    let l: *TcpListener = r.unwrap();
    defer l.close();
    println!("echo server on :8080");
    while true {
        let ac: !*TcpStream = l.accept();
        if !ac.is_ok() { continue; }
        spawn handle(ac.unwrap());     // each connection gets its own coroutine
    }
    return 0;
}
```

Each incoming connection becomes its own coroutine — the runtime can handle hundreds of thousands of them concurrently on a couple of OS threads.

> [!try]
> Run the snippet above with `glide run`, then `curl -X POST -d "hello" http://127.0.0.1:8080` in another terminal. You should see `hello` echoed back.

## Where to next

You can spawn coroutines, wire them with channels, and time out cleanly with `select!`. The last chapter — [Modules and packages](/book/09-modules-and-packages) — covers how to organize multiple files into a project and pull in external code.

> [!recap]
> `spawn` creates a cheap coroutine; `spawn_thread` creates an OS thread. Coroutines communicate through **channels** (`make_chan(cap)`, `.send`, `.recv`, `.close`). `select!` waits on whichever channel fires first. `after(ms)` gives you a timeout channel. `stdlib::sync::WaitGroup` waits for a batch of coroutines to finish; for genuine shared state, `stdlib::sync::Mutex<T>` (or `Atomic` for a single integer). The model is Go-shaped: cheap concurrency, no function-colour problem, no async/await.
