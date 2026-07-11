<!-- desc: Spawn and run subprocesses with argv-level control — capture stdout/stderr, set env and cwd, feed stdin, stream live pipes, and inspect exit codes and signals. -->

# Process

`stdlib::process` is a builder-style API for spawning external commands with
argv-level control: captured output, env overrides, working directory, piped
stdin, exit codes, and live read/write pipes. It uses `fork`+`execvp` on POSIX
and `CreateProcess` on Windows — there is **no shell intermediary**, so there is
no quoting hazard and no shell-injection surface.

## Import

```glide
import stdlib::process::*;
```

> [!note]
> The examples on this page print errors with `println!`. The doc comments in
> the source use `eprintln`, which lives in `stdlib::io` — add
> `import stdlib::io::*;` if you want stderr logging.

## Overview

The typical flow is: build a `Command`, configure it with chained methods, then
call `run()` (synchronous, blocks until exit) or `spawn()` (non-blocking, returns
a `Child`).

```glide
let cmd: *Command = Command::new("git");
cmd.arg("rev-parse").arg("HEAD").capture_out();
let r: !ProcessResult = cmd.run();
if r.is_ok() {
    println!("HEAD = ${r.unwrap().stdout.trim()}");
}
cmd.free();
```

> [!note]
> `run()` and `spawn()` return `Err` **only when the spawn itself fails**
> (program not found, `fork`/`CreateProcess` error). A program that runs but
> exits non-zero is a successful `ok(...)` — check `ProcessResult.exit_code`.

### Public surface at a glance

| Item | Kind | Summary |
| --- | --- | --- |
| `ProcessResult` | struct | Outcome of a finished run (exit code, captured output, signal info). |
| `Command` | struct + builder | Configure and launch a subprocess. |
| `Child` | struct | Handle to a spawned, still-running process. |
| `ChildStdin` / `ChildStdout` / `ChildStderr` | struct | Live pipe handles exposed after `spawn()`. |
| `Command::new` / `arg` / `args` / `env` / `env_clear` / `cwd` / `stdin_str` | builder fn | Configure program, args, env, dir, stdin. |
| `Command::capture_out` / `capture_err` / `capture` | builder fn | Request output capture (consumed by `run()`). |
| `Command::pipe_stdin` / `pipe_stdout` / `pipe_stderr` | builder fn | Request live pipes (consumed by `spawn()`). |
| `Command::run` | fn | Run synchronously; returns `!ProcessResult`. |
| `Command::spawn` | fn | Start without waiting; returns `!Child`. |
| `Command::free` | fn | Release the builder. |
| `Child::wait` / `kill` | fn | Block for exit / signal the child. |
| `ChildStdin::write` / `close` | fn | Feed and close the child's stdin. |
| `ChildStdout::read` / `read_all` / `close` | fn | Read the child's stdout. |
| `ChildStderr::read` / `read_all` / `close` | fn | Read the child's stderr. |
| `process_kill` | fn | Signal an arbitrary PID. |
| `process_exists` | fn | Liveness check for a PID. |

## Result and configuration types

### `ProcessResult`

The outcome of a finished run. Returned by `Command::run()` and `Child::wait()`.

```glide
pub struct ProcessResult {
    pub exit_code: i32,   // 0 = success
    pub stdout: string,   // empty if not captured
    pub stderr: string,   // empty if not captured
    pub signaled: bool,   // true if child died from a signal (POSIX)
    pub signal: i32,      // signal number; 0 if !signaled
}
```

| Field | Type | Meaning |
| --- | --- | --- |
| `exit_code` | `i32` | Process exit status; `0` is success. On POSIX a signal death is reported as `128 + signal`. |
| `stdout` | `string` | Captured stdout, or `""` if no capture flag was set. |
| `stderr` | `string` | Captured stderr, or `""` if no capture flag was set. |
| `signaled` | `bool` | `true` if the child was killed by a signal (POSIX only). |
| `signal` | `i32` | The terminating signal number; `0` when `signaled` is `false`. |

> [!tip]
> On POSIX, a child killed by signal `N` reports both `signaled == true`,
> `signal == N`, **and** `exit_code == 128 + N` (the shell convention). Branch
> on `signaled` first if you care about the distinction; fall back to
> `exit_code` for portable "did it succeed?" checks (`exit_code == 0`).

### `Command`

The builder. Construct with `Command::new`, configure with the chained methods
below, then run. The fields are public but you normally only touch them through
methods.

```glide
pub struct Command {
    pub program: string,
    pub args: *Vector<string>,
    pub env_kv: *Vector<string>,   // entries are "KEY=VAL" strings
    pub cwd_path: string,
    pub stdin_payload: string,
    pub flags: i32,                // bit 0 capture stdout, bit 1 capture stderr,
                                   // bit 2 env_clear, bit 3 pipe stdin,
                                   // bit 4 pipe stdout, bit 5 pipe stderr
}
```

### `Child`

A handle to a spawned, still-running process. The pipe handles are non-null only
when the matching `pipe_*` builder was used.

```glide
pub struct Child {
    pub pid: i32,
    pub stdin:  *ChildStdin,    // null unless pipe_stdin()
    pub stdout: *ChildStdout,   // null unless pipe_stdout()
    pub stderr: *ChildStderr,   // null unless pipe_stderr()
}
```

### Pipe handle structs

Each wraps a single OS handle (`HANDLE` on Windows, fd on POSIX).

```glide
pub struct ChildStdin  { pub handle: i64 }
pub struct ChildStdout { pub handle: i64 }
pub struct ChildStderr { pub handle: i64 }
```

## Building a command

All builder methods return `*Command`, so they chain. `Command::new` allocates;
release it with `free()` (ideally via `defer`).

### `new` / `free`

| Function | Signature | Description |
| --- | --- | --- |
| `new` | `fn new(program: string) -> *Command` | Create a builder for `program`. Args/env/cwd/stdin default to inherit; output is forwarded to the parent unless a `capture_*` method is called. |
| `free` | `fn free(self: *Command)` | Release the builder (its `args` + `env_kv` vectors and the struct). Pair with `defer`. |

```glide
let cmd: *Command = Command::new("echo");
defer cmd.free();
cmd.arg("hi").run();
```

> [!note]
> `Command::new` uses `malloc`, so the returned `*Command` is a **raw** pointer
> that does not auto-drop — you must `free()` it yourself. `free()` releases the
> internal `args` and `env_kv` vectors too; do not also free those separately.

### Arguments, environment, and directory

| Method | Signature | Description |
| --- | --- | --- |
| `arg` | `fn arg(self: *Command, a: string) -> *Command` | Append one positional argument. |
| `args` | `fn args(self: *Command, vs: *Vector<string>) -> *Command` | Append every string in `vs` as an argument (copies the entries; you still own `vs`). |
| `env` | `fn env(self: *Command, key: string, value: string) -> *Command` | Set an env var for the child (override on top of the inherited env). Stored internally as `"KEY=VAL"`. |
| `env_clear` | `fn env_clear(self: *Command) -> *Command` | Discard the parent's environment; only vars set via `env(k,v)` reach the child. |
| `cwd` | `fn cwd(self: *Command, path: string) -> *Command` | Set the child's working directory. |
| `stdin_str` | `fn stdin_str(self: *Command, s: string) -> *Command` | Feed `s` to the child's stdin (`run()` only); the pipe is closed after writing, signaling EOF. |

```glide
let extras: *Vector<string> = Vector::new();
extras.push_all!("--verbose", "input.txt");

let cmd: *Command = Command::new("tool");
cmd.arg("build")
   .args(extras)
   .env_clear()
   .env("PATH", "/usr/bin:/bin")   // only PATH reaches the child now
   .cwd("/tmp/repo")
   .stdin_str("data\n")
   .capture();

let r: !ProcessResult = cmd.run();
if r.is_ok() { println!("exit: ${r.unwrap().exit_code}"); }
cmd.free();
```

> [!tip]
> `env_clear()` is order-independent — it sets a flag. The merge logic always
> applies your `env(...)` overrides on top of (or instead of, after a clear) the
> inherited environment, so `.env_clear().env("PATH", ...)` yields exactly one
> variable.

> [!note]
> `args(vs)` copies each string into the command's own `args` vector — it does
> not take ownership of `vs`. You still own the vector you passed in; it
> auto-drops at the end of its scope, so you don't free it yourself.

### Output capture

These set capture flags consumed by `run()`. Without any of them, the child's
stdout/stderr inherit the parent's and `ProcessResult.stdout`/`.stderr` are `""`.

| Method | Signature | Description |
| --- | --- | --- |
| `capture_out` | `fn capture_out(self: *Command) -> *Command` | Capture stdout into `ProcessResult.stdout` (sets flag bit 0). |
| `capture_err` | `fn capture_err(self: *Command) -> *Command` | Capture stderr into `ProcessResult.stderr` (sets flag bit 1). |
| `capture` | `fn capture(self: *Command) -> *Command` | Capture both (equivalent to `capture_out().capture_err()`; sets bits 0+1). |

```glide
let cmd: *Command = Command::new("wc");
cmd.arg("-l").stdin_str("a\nb\nc\n").capture_out().capture_err();
let r: !ProcessResult = cmd.run();
if r.is_ok() {
    let pr: ProcessResult = r.unwrap();
    if pr.exit_code == 0 {
        println!("lines: ${pr.stdout.trim()}");   // "3"
    } else {
        println!("failed: ${pr.stderr}");
    }
}
cmd.free();
```

Capturing only stderr is the idiom for "run a compiler/linter and show its
diagnostics on failure":

```glide
let cmd: *Command = Command::new("gcc");
cmd.arg("missing.c").capture_err();
let r: !ProcessResult = cmd.run();
if r.is_ok() {
    let pr: ProcessResult = r.unwrap();
    if pr.exit_code != 0 {
        println!("compile failed: ${pr.stderr.trim()}");
    } else {
        println!("ok");
    }
} else {
    println!("could not launch gcc: ${r.unwrap_err()}");
}
cmd.free();
```

> [!note]
> When both stdout and stderr are captured, they are drained concurrently (a
> helper thread reads stderr while the main thread reads stdout). This avoids
> the classic deadlock where one ~64 KB pipe buffer fills and the child blocks
> writing the other stream.

### Live pipe requests

These set flags honored only by `spawn()`. After `spawn()` the matching
`Child.stdin` / `.stdout` / `.stderr` handle is non-null.

| Method | Signature | Description |
| --- | --- | --- |
| `pipe_stdin` | `fn pipe_stdin(self: *Command) -> *Command` | Open a live stdin pipe (flag bit 3); use `child.stdin.write(s)` / `.close()`. |
| `pipe_stdout` | `fn pipe_stdout(self: *Command) -> *Command` | Open a live stdout pipe (flag bit 4); read with `child.stdout.read(n)` / `.read_all()`. |
| `pipe_stderr` | `fn pipe_stderr(self: *Command) -> *Command` | Open a live stderr pipe (flag bit 5); read with `child.stderr.read(n)` / `.read_all()`. |

## Running

### `run`

```glide
pub fn run(self: *Command) -> !ProcessResult
```

Runs synchronously and blocks until the child exits. Honors `capture_*`,
`stdin_str`, `env`, `env_clear`, `cwd`. Returns `Err` only on spawn failure;
a non-zero exit is still `ok(...)`.

```glide
let r: !ProcessResult = Command::new("echo").arg("hi").capture_out().run();
if r.is_ok() {
    let pr: ProcessResult = r.unwrap();
    println!("exit: ${pr.exit_code}");
    println!("out:  ${pr.stdout.trim()}");   // "hi"
}
```

Because `run()` returns `!ProcessResult`, you can propagate spawn failures with
`?` and reserve `Err` for genuine launch problems, mapping a non-zero exit to
your own error:

```glide
fn capture_uname() -> !string {
    let cmd: *Command = Command::new("uname");
    defer cmd.free();
    let r: ProcessResult = cmd.arg("-s").capture_out().run()?;
    if r.exit_code != 0 { return err("uname failed"); }
    return ok(r.stdout.trim());
}
```

### `spawn`

```glide
pub fn spawn(self: *Command) -> !Child
```

Starts the process without waiting and returns a `Child`. stdin/stdout/stderr
inherit the parent's **unless** a `pipe_*` method was called. The `capture_*`
flags and `stdin_str` are ignored on this path — use the live pipes instead.

```glide
let r: !Child = Command::new("sleep").arg("60").spawn();
if r.is_ok() {
    let ch: Child = r.unwrap();
    println!("pid: ${ch.pid}");
    let k: ! = ch.kill(9);          // SIGKILL on POSIX, TerminateProcess on Windows
    if k.is_err() { println!(k.unwrap_err()); }
    let res: !ProcessResult = ch.wait();
    if res.is_ok() {
        let pr: ProcessResult = res.unwrap();
        if pr.signaled {
            println!("killed by signal ${pr.signal}");
        } else {
            println!("exited ${pr.exit_code}");
        }
    }
}
```

> [!note]
> Internally `spawn()` picks the right path automatically: if no `pipe_*` flag
> is set it uses the plain spawn (inherited stdio); otherwise it opens only the
> requested pipes and fills the corresponding `Child` fields.

## Controlling a `Child`

### `wait` / `kill`

| Method | Signature | Description |
| --- | --- | --- |
| `wait` | `fn wait(self: *Child) -> !ProcessResult` | Block until the child exits and collect its result. `stdout`/`stderr` are always empty (spawn doesn't capture). |
| `kill` | `fn kill(self: *Child, sig: i32) -> !` | Send signal `sig`. POSIX: `kill(pid, sig)`. Windows: ignores `sig` and calls `TerminateProcess`. Returns `Err` on failure. |

```glide
let r: !Child = Command::new("true").spawn();
if r.is_ok() {
    let res: !ProcessResult = r.unwrap().wait();
    if res.is_ok() { println!("exited ${res.unwrap().exit_code}"); }
}
```

> [!note]
> `kill` returns `!` (a bare `Result` with no value). Check it with `if k.is_err()`
> and read `k.unwrap_err()` for the message — a kill can fail if the PID no longer
> exists or you lack permission.

> [!mistake]
> Always `wait()` (or `kill()` then `wait()`) on a spawned child. On POSIX a
> child that has exited but not been waited on becomes a zombie holding a slot
> in the process table.

## Streaming pipes

When `spawn()` is called after `pipe_stdin` / `pipe_stdout` / `pipe_stderr`, the
`Child` exposes live read/write handles. Every read/write/close method returns a
`Result` and surfaces OS errors as `err("...")`.

### `ChildStdin`

| Method | Signature | Description |
| --- | --- | --- |
| `write` | `fn write(self: *ChildStdin, s: string) -> !i32` | Write `s` to the child's stdin; returns bytes written. |
| `close` | `fn close(self: *ChildStdin) -> !` | Close the pipe (sends EOF). Idempotent — sets the handle to `-1`. |

### `ChildStdout`

| Method | Signature | Description |
| --- | --- | --- |
| `read` | `fn read(self: *ChildStdout, n: i32) -> !string` | Read up to `n` bytes; returns `""` on EOF. |
| `read_all` | `fn read_all(self: *ChildStdout) -> !string` | Read everything until EOF. |
| `close` | `fn close(self: *ChildStdout) -> !` | Close the stdout pipe. |

### `ChildStderr`

| Method | Signature | Description |
| --- | --- | --- |
| `read` | `fn read(self: *ChildStderr, n: i32) -> !string` | Read up to `n` bytes; returns `""` on EOF. |
| `read_all` | `fn read_all(self: *ChildStderr) -> !string` | Read everything written to stderr until EOF. |
| `close` | `fn close(self: *ChildStderr) -> !` | Close the stderr pipe. |

A full round-trip through `cat` — write input, close stdin for EOF, drain
stdout, then `wait()`:

```glide
let cmd: *Command = Command::new("cat");
cmd.pipe_stdin().pipe_stdout();
let r: !Child = cmd.spawn();
if r.is_ok() {
    let ch: Child = r.unwrap();
    if ch.stdin != null {
        let w: !i32 = ch.stdin.write("hello\n");
        if w.is_ok() { println!("wrote ${w.unwrap()}"); }
        let c: ! = ch.stdin.close();        // EOF
        if c.is_err() { println!(c.unwrap_err()); }
    }
    if ch.stdout != null {
        let all: !string = ch.stdout.read_all();
        if all.is_ok() { print!(all.unwrap()); }
        let oc: ! = ch.stdout.close();
        if oc.is_err() { println!(oc.unwrap_err()); }
    }
    let done: !ProcessResult = ch.wait();
    if done.is_ok() { println!("exit ${done.unwrap().exit_code}"); }
}
cmd.free();
```

To stream live output without buffering everything, loop on bounded `read(n)`
and stop when it returns an empty string (EOF):

```glide
let r: !Child = Command::new("ls").arg("-la").pipe_stdout().spawn();
if r.is_ok() {
    let ch: Child = r.unwrap();
    if ch.stdout != null {
        while true {
            let chunk: !string = ch.stdout.read(4096);
            if chunk.is_err() { println!(chunk.unwrap_err()); break; }
            if chunk.unwrap().len() == 0 { break; }   // EOF
            print!(chunk.unwrap());
        }
        let c: ! = ch.stdout.close();
        if c.is_err() { println!(c.unwrap_err()); }
    }
    let done: !ProcessResult = ch.wait();
    if done.is_ok() { println!("exit ${done.unwrap().exit_code}"); }
}
```

> [!note]
> Always null-check `ch.stdin` / `ch.stdout` / `ch.stderr` before using them.
> A handle is non-null only if the matching `pipe_*` builder ran; reading from a
> pipe you never requested would dereference `null`.

> [!mistake]
> When you pipe both stdin and stdout, write **all** input and `close()` stdin
> *before* a blocking `read_all()` if the child echoes its full input (like
> `cat`) — otherwise the child waits for more input while you wait for output.
> For interleaved I/O, use bounded `read(n)` calls instead of `read_all()`.

## Module-level helpers

These act on a raw PID, with no `Command`/`Child` involved.

| Function | Signature | Description |
| --- | --- | --- |
| `process_kill` | `fn process_kill(pid: i32, sig: i32) -> !` | Send signal `sig` to `pid`. POSIX: `kill(pid, sig)`. Windows: `TerminateProcess` (`sig` ignored). Returns `Err` on failure. |
| `process_exists` | `fn process_exists(pid: i32) -> bool` | `true` if a live process has this PID. POSIX: `kill(pid, 0)`. Windows: `OpenProcess` + `GetExitCodeProcess(STILL_ACTIVE)`. |

```glide
if process_exists(1234) {
    let r: ! = process_kill(1234, 15);   // SIGTERM
    if r.is_err() { println!(r.unwrap_err()); }
} else {
    println!("pid 1234 not running");
}
```

> [!tip]
> `process_exists` returns a plain `bool`, not a `Result` — it can't fail, it
> just answers "is this PID alive right now?". `process_kill` is the one that
> returns `!`, so guard it with `if r.is_err()`.

## Caveats and platform notes

- **No shell.** `Command::new("ls -la")` looks for a program literally named
  `ls -la`. Pass the program and each argument separately:
  `Command::new("ls").arg("-la")`. To use shell features, invoke the shell
  explicitly:

  ```glide
  let cmd: *Command = Command::new("sh");
  cmd.arg("-c").arg("ls -la | wc -l").capture_out();
  let r: !ProcessResult = cmd.run();
  if r.is_ok() && r.unwrap().exit_code == 0 {
      println!("entries: ${r.unwrap().stdout.trim()}");
  }
  cmd.free();
  ```

- **Streaming + `run()` don't mix.** `run()` ignores `pipe_*`; `spawn()` ignores
  `capture_*` and `stdin_str`. Pick one model per command.
- **Signals are POSIX-shaped.** `signaled` / `signal` are only meaningful on
  POSIX; on Windows `kill` always force-terminates regardless of `sig`.
- **Exit code `127`** from a `run()` that returned `ok` usually means the program
  was not found or `chdir` to the `cwd` failed in the child (`execvp` / `chdir`
  failure inside the forked child calls `_exit(127)`).
- **Free the builder.** `Command::new` allocates with `malloc`; always `free()`
  it (use `defer cmd.free();` right after construction) to release the struct and
  its internal vectors.

## See also

- [`stdlib::os`](/book/21-os) — lower-level OS primitives (`os_shell` and friends).
- [`stdlib::env`](/book/22-env) — read/inspect the parent's environment variables.
- [`fs-io`](/book/20-fs-io) — `eprintln` and stream helpers for logging captured
  output.
