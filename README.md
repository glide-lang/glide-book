# Glide Book

The official documentation for the [Glide programming language](https://github.com/glide-lang/Glide) — a general-purpose, self-hosted systems language with memory safety without lifetimes, M:N coroutine concurrency, and native binaries through a portable C backend.

This repository holds the source Markdown for the book. The rendered site lives at **[glide-lang.org/book](https://glide-lang.org/book)**.

> This documentation tracks **Glide 0.9.2**. See [`CONTRIBUTING.md`](CONTRIBUTING.md) for how it stays in sync with the compiler.

## Languages

The book is maintained in two languages, kept at parity:

- **English** — [`en/`](en/)
- **Português (Brasil)** — [`pt-br/`](pt-br/)

Each language has the same 38 chapters, one Markdown file per chapter, numbered in reading order.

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
| 10 | Package management |
| 11 | Standard library |
| 12 | Prelude |
| 13 | Strings |
| 14 | Vectors |
| 15 | Slices |
| 16 | Collections |
| 17 | Iterators |
| 18 | Math |
| 19 | Time |
| 20 | Filesystem and I/O |
| 21 | OS |
| 22 | Env |
| 23 | Process |
| 24 | JSON |
| 25 | Regex |
| 26 | Random |
| 27 | Encoding |
| 28 | Cryptography |
| 29 | Log |
| 30 | Sync |
| 31 | CLI |
| 32 | Net |
| 33 | TLS and secure networking |
| 34 | Mail |
| 35 | System |
| 36 | HTTP server |
| 37 | Testing and benchmarks |
| 38 | FFI and escape hatches |

## Reading locally

The files are plain CommonMark with a few conventions (see [`CONTRIBUTING.md`](CONTRIBUTING.md)) and read fine in any Markdown viewer. Code blocks are fenced as ` ```glide ` and stay runnable on the documented Glide version.

## Contributing

Documentation fixes and translations are welcome — see [`CONTRIBUTING.md`](CONTRIBUTING.md). Please report security issues per [`SECURITY.md`](SECURITY.md).

## License

[MIT](LICENSE) © Murillo Deolino.
