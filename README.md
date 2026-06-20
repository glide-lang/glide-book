# Glide Book

The official documentation for the [Glide programming language](https://github.com/glide-lang/Glide) — a general-purpose, self-hosted systems language with memory safety without lifetimes, M:N coroutine concurrency, and native binaries through a portable C backend.

This repository holds the source Markdown for the book. The rendered site lives at **[glide-lang.org/book](https://glide-lang.org/book)**.

> This documentation tracks **Glide 0.4.x**. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for how it stays in sync with the compiler.

## Languages

The book is maintained in two languages, kept at parity:

- **English** — [`en/`](en/)
- **Português (Brasil)** — [`pt-br/`](pt-br/)

Each language has the same 34 chapters, one Markdown file per chapter, numbered in reading order.

## Chapters

| # | Chapter |
|---|---------|
| 01 | Getting started |
| 02 | Types and bindings |
| 03 | Functions and control flow |
| 04 | Errors as values |
| 05 | Memory model |
| 06 | How the compiler helps |
| 07 | Structs, enums, traits, generics |
| 08 | Concurrency |
| 09 | Modules and packages |
| 10 | Standard library |
| 11 | Prelude |
| 12 | Strings |
| 13 | Vectors |
| 14 | Collections |
| 15 | Iterators |
| 16 | Math |
| 17 | Time |
| 18 | Filesystem and I/O |
| 19 | OS |
| 20 | Env |
| 21 | Process |
| 22 | JSON |
| 23 | Regex |
| 24 | Random |
| 25 | Encoding |
| 26 | Log |
| 27 | Sync |
| 28 | CLI |
| 29 | Net |
| 30 | Mail |
| 31 | System |
| 32 | HTTP server |
| 33 | Testing and benchmarks |
| 34 | FFI and escape hatches |

## Reading locally

The files are plain CommonMark with a few conventions (see [`CONTRIBUTING.md`](CONTRIBUTING.md)) and read fine in any Markdown viewer. Code blocks are fenced as ` ```glide ` and stay runnable on the documented Glide version.

## Contributing

Documentation fixes and translations are welcome — see [`CONTRIBUTING.md`](CONTRIBUTING.md). Please report security issues per [`SECURITY.md`](SECURITY.md).

## License

[MIT](LICENSE) © Murillo Deolino.
