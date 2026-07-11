# Contributing to the Glide Book

Thanks for helping improve the Glide documentation. This repository holds only the book's source Markdown; the website that renders it lives elsewhere.

## What you can contribute

- **Fixes**: typos, broken links, wrong output, code that no longer compiles.
- **Clarity**: better explanations, examples, or callouts.
- **Translations**: keeping the Portuguese (`pt-br/`) chapters at parity with English (`en/`).

## Repository layout

- `en/` — English chapters.
- `pt-br/` — Portuguese (Brazil) chapters.

Each language has the same set of chapters, one file per chapter, named `NN-slug.md` and numbered in reading order. A change to a chapter in one language should be mirrored in the other; if you can only do one, say so in the pull request and it will be tracked.

## Versioning

The book tracks a specific Glide release (currently **0.9.2**). Every code example must compile and behave as shown on that version. When a language or stdlib change lands in the compiler, the matching chapter is updated here. If you document a feature, verify it against the installed `glide` first — don't guess.

## Style conventions

Keep edits in the existing voice and formatting:

- One chapter per file; keep the chapter number and slug.
- Code blocks are fenced as ` ```glide `. Other fences (`sh`, `text`) render as plain text.
- Show sample output as a trailing `// result` comment on the relevant line, not as a separate block.
- Use the existing callout style for notes/warnings.
- Prose is plain and direct. Avoid filler.

## Pull requests

1. Fork and branch from `main`.
2. Make focused changes — one topic per pull request.
3. Proofread both the prose and the code samples.
4. Note in the description whether EN/PT parity is maintained.

By contributing you agree that your work is licensed under the repository's [MIT License](LICENSE).
