<!-- desc: The other half of the story: the glide CLI that drives your dependencies. add, remove, fetch, update, tree, info, search, clean, install — where deps live on disk, the content-addressed cache, and the lockfile that makes a fresh clone reproducible. -->
# Package management

> [!learn]
> The `glide` commands that manage dependencies end to end: `add` / `remove` to edit the manifest, `fetch` / `update` to download, `tree` / `info` / `search` to inspect, `clean` to reset, and `install` to turn a project into a tool on your `PATH`. Plus where deps actually live — `build/deps/`, the content-addressed cache under `~/.glide/`, and the `glide.lock` file that pins everything down.

The previous chapter — [Modules and packages](/book/09-modules-and-packages) — showed you the `glide.glide` manifest and the `deps` field it carries. This chapter is the tooling around it: the CLI that reads that manifest, pulls code down from git, and keeps a lockfile so a fresh clone builds the exact same bytes. You almost never edit `glide.glide`'s dep list by hand — you drive it with `glide add` and `glide remove`, and let `glide fetch` do the rest.

## The `deps` field, one more time

A dependency is a `Dep` value inside the manifest's `deps` list. There are exactly two kinds:

```glide title="glide.glide"
let manifest: Package = Package {
    name:    "myapp",
    version: "0.1.0",
    bin:     "src/main.glide",
    deps: vec_of(
        Dep::git("logger", "github.com/x/logger", "v1.0.0"),
        Dep::path("auth", "../auth"),
    ),
};
```

- **`Dep::git(name, url, rev)`** — a package pulled from a git host. `name` is the alias you `import` it by; `url` is the repository; `rev` is a tag, branch, or commit SHA.
- **`Dep::path(name, local_path)`** — a package that already lives on your disk, relative to the manifest (or an absolute path). No download, no lock entry — handy while co-developing two projects.

> [!note] The manifest is data, not a program
> The CLI never *compiles* `glide.glide`. It parses the file with the ordinary Glide parser and walks the syntax tree for the literal fields it recognizes — `Package`, `Dep::git`, `Dep::path`, `vec_of`. That's why you never `import` anything to define `Package`, and why an unknown field is silently ignored rather than a type error. The same trick powers `glide.lock` (below).

## Adding a dependency

`glide add` appends a `Dep` line to your manifest — three input shapes, one result.

**Shorthand** — the form you'll reach for most. Give it `user/repo`, optionally pinned with `@rev`:

```sh
glide add x/logger@v1.0.0
# added git dep: logger github.com/x/logger v1.0.0
```

The host defaults to `github.com`, and the rev defaults to `main` when you omit `@rev`. You can also spell the host out (`gitlab.com/group/sub/repo@v2`) or paste a full `https://…` URL — Glide strips the scheme and figures out host, owner, and repo.

**Long form** — three explicit arguments, `name`, `url`, `rev`. Use this when you want to *choose the alias*:

```sh
glide add logger github.com/x/logger v1.0.0
# added git dep: logger github.com/x/logger v1.0.0
```

**Local** — a path dependency for a library you're editing alongside this project:

```sh
glide add --local auth ../auth
# added path dep: auth -> ../auth
```

After a **git** add, Glide immediately fetches the dependency and refreshes the lockfile, so the next `glide build` won't surprise you with a download. A **local** add just edits the manifest — the code is already on disk.

> [!mistake] Hyphenated repos and the shorthand
> The shorthand takes the dep's alias straight from the repo name, so `glide add you/discord-lib` gives you a dep named `discord-lib` — with a hyphen. But you `import` a dep by its alias, and import paths follow identifier rules (letters, digits, underscores — **no hyphens**), so `import discord-lib::*;` won't parse. When a repo name has a hyphen, use the long form to pick a clean alias: `glide add discord_lib github.com/you/discord-lib v0.1.0`.

## Where dependencies live

Two locations, with different jobs:

- **`~/.glide/cache/`** — the real bytes. Each git dep is stored **content-addressed**: the directory name is `sha256(url + "@" + rev)`, so a given URL-at-a-rev has exactly one slot on disk. Two projects that both depend on `github.com/x/logger@v1.0.0` share the *same* cached copy — fetch it once, reuse it everywhere.
- **`build/deps/<alias>`** — a per-project symlink into that cache slot, named by the dep's alias. This is what the compiler's import resolver reads, and what you browse when you want to read a dependency's source.

```text
myapp/
  glide.glide
  glide.lock
  build/
    deps/
      logger  ->  ~/.glide/cache/9f3c…   (symlink into the shared cache)
      auth    ->  ../auth                 (path dep — points straight at the source)
```

`build/deps/` sits under `build/`, which the `glide new` scaffold already lists in `.gitignore`. You commit `glide.glide` and `glide.lock`; you do **not** commit `build/`. A fresh clone runs `glide fetch` (or just builds — see below) to repopulate it.

> [!note] Path deps resolve differently
> A `Dep::path` isn't content-addressed — its `build/deps/<alias>` link points straight at the source directory you named, relative to the manifest root (an absolute path is used as-is). Edits to a path dep show up immediately, with no fetch cycle.

## The lockfile

`glide.lock` records the exact revision — and a content hash — that `glide fetch` resolved each **git** dep to. It's written in the same Glide-native, parsed-not-compiled shape as the manifest:

```glide title="glide.lock"
// glide.lock - generated by `glide fetch`. Do not edit.
let lock: Lockfile = Lockfile {
    entries: vec_of(
        LockEntry::git("logger", "github.com/x/logger", "v1.0.0", "sha256:9f3c…"),
    ),
};
```

Each entry is `LockEntry::git(name, url, rev, hash)`. The `hash` is a SHA-256 of the downloaded tarball (or the git tree, for clone-based fetches), so a later fetch can prove it pulled the same bytes. Path deps get **no** entry — they have no immutable identity to pin.

Commit `glide.lock` to git, exactly like `package-lock.json` or `Cargo.lock`. Entries are written sorted by name so the file diffs cleanly whenever it regenerates.

> [!note] Minimal version selection
> When the dep graph mentions the *same* URL at *different* revs — say your project wants `logger@v1.0.0` but a dependency wants `logger@v1.5.0` — Glide resolves it with Go-style **minimal version selection**: it picks the highest minimum that satisfies everyone (here, `v1.5.0`), unifies the cache on that rev, and links every reference to the same slot. Incompatible majors are a hard error, not a silent guess.

## Fetching and updating

`glide fetch` downloads every git dep declared in the manifest (transitively — a dep's own deps are pulled too), populates the cache, links `build/deps/`, resolves versions, and writes `glide.lock`:

```sh
glide fetch
# fetching logger (github.com/x/logger@v1.0.0)
# fetch: everything up to date        # ← when nothing needed a download
```

Give it a path to run from a subdirectory: `glide fetch path/to/project`. You rarely need to call `fetch` explicitly, though — `glide build`, `glide run`, and `glide test` **auto-fetch** any missing git deps before they compile, so cloning a project and running it "just works."

`glide update` is the deliberate, force-refresh cousin. It clears each git dep's cache slot, deletes the lockfile, and re-fetches from scratch — the way you pull in a moved branch tag or a new commit on `main`:

```sh
glide update
# update: logger - cache cleared
# fetching logger (github.com/x/logger@v1.0.0)
```

The difference in one line: `fetch` respects the lock and only grabs what's missing; `update` throws the lock away and re-resolves everything.

## Inspecting what you depend on

`glide tree` prints the dependency graph, transitively, with the effective revs (after version selection). Unfetched git deps are tagged so you know what a `fetch` would pull:

```sh
glide tree
# myapp v0.1.0
# ├─ logger (github.com/x/logger@v1.0.0)
# │  └─ ansi (github.com/x/ansi@v0.3.0)
# └─ auth (path: ../auth)
```

A project with no deps prints `(no deps declared)`.

`glide info <name>` zooms in on a single dep: where it resolves on disk, whether it's been fetched, its content hash, and any metadata from its own manifest:

```sh
glide info logger
# name:      logger
# kind:      git
# url:       github.com/x/logger
# rev:       v1.0.0
# cache:     /home/you/.glide/cache/9f3c…
# fetched:   yes
# hash:      sha256:9f3c…
# desc:      structured logging for Glide
# license:   MIT
# transitive deps: 1
```

If the name isn't a declared dep, `info` lists the ones that are — a quick way to recover from a typo.

## Finding packages

Glide has **no central registry** — dependencies are plain git URLs (that's deliberate: no single point of failure, no name squatting). To discover packages, `glide search` queries GitHub for repositories that contain a `glide.glide` at their root and prints a copy-pasteable `add` line:

```sh
glide search http router
# someone/glide-router
#   glide add someone/glide-router
# ...
```

GitHub rate-limits unauthenticated API calls, so if a search fails, wait a minute or set a `GITHUB_TOKEN` in your environment.

## Removing and cleaning

`glide remove <name>` drops a dep from the manifest and deletes its stale `build/deps/` link so a later re-add can't be shadowed by a leftover:

```sh
glide remove auth
# removed: auth
```

`glide clean` resets the build state entirely — it deletes the whole `build/` directory (including `build/deps/`) and the lockfile:

```sh
glide clean
# clean: removed build/ and glide.lock
```

Nothing is lost: the source you own stays, the shared `~/.glide/cache/` stays (so a re-fetch is instant), and the next build regenerates `build/deps/` and a fresh `glide.lock`.

## Installing a project as a tool

`glide install` builds a project's `bin` and drops the resulting binary into `~/.glide/bin`, adding that directory to your `PATH` if it isn't already there. It's how a Glide CLI tool gets onto your machine as a command you can type anywhere.

Install from a local checkout:

```sh
glide install .
# installed myapp -> /home/you/.glide/bin/myapp
```

…or straight from git, by URL and rev (it fetches, then builds):

```sh
glide install github.com/you/mytool v1.2.0
# installed mytool -> /home/you/.glide/bin/mytool
```

The installed binary is **self-contained** — it doesn't need Glide present to run. (For the compiler itself, `glide install .` from the Glide checkout is exactly how the toolchain bootstraps.)

## Command reference

| Command | What it does |
| --- | --- |
| `glide add <user/repo>[@rev]` | Add a git dep (host defaults to `github.com`, rev to `main`), then fetch it. |
| `glide add <name> <url> <rev>` | Add a git dep with an explicit alias. |
| `glide add --local <name> <path>` | Add a path dep pointing at local source. |
| `glide remove <name>` | Drop a dep from the manifest and its `build/deps/` link. |
| `glide fetch [path]` | Download missing git deps, link them, write `glide.lock`. |
| `glide update` | Force-refresh every git dep and rewrite the lock. |
| `glide tree` | Print the transitive dependency graph. |
| `glide info <name>` | Show manifest + cache metadata for one dep. |
| `glide search <query>` | Search GitHub for Glide packages. |
| `glide clean` | Delete `build/` (incl. `build/deps/`) and `glide.lock`. |
| `glide install <path> \| <url> <rev>` | Build a project's binary and install it to `~/.glide/bin`. |

## Recap

> [!recap]
> `glide add` edits the manifest (shorthand `user/repo@rev`, long form, or `--local`) and — for git deps — fetches immediately. Git deps live content-addressed in `~/.glide/cache/` and are symlinked per-project into `build/deps/` (gitignored); path deps link straight at their source. `glide.lock` pins each git dep's rev + content hash and is committed to git; `glide fetch` respects it while `glide update` throws it away and re-resolves. `build`/`run`/`test` auto-fetch, so cloning and building just works. Inspect with `glide tree` / `glide info`, discover with `glide search` (no central registry — deps are git URLs), reset with `glide remove` / `glide clean`, and ship a tool with `glide install`.

## Where to next

Dependencies handled, the rest of the book is the code you'll write with them. Next up: [A tour of the standard library](/book/11-standard-library) — the batteries Glide ships with, from strings and collections to crypto and HTTP. If you skipped ahead, [Getting started](/book/01-getting-started) covers installing Glide and scaffolding your first project.
