---
name: use_freebsd_style
description: Apply FreeBSD Project (and derivatives) documentation, man-page, and C/kernel style guidance (FDP-Primer, mdoc(7), style(9)) when writing or editing FreeBSD documentation, issues, or code. Triggers include use_freebsd_style, FreeBSD documentation, FreeBSD style, FDP-Primer, mdoc(7), style(9). Does not alter normal chat dialogue.
metadata:
  type: discipline
  version: "1.0"
  package: green-zkillz
  project: green-agentz
  flags:
    - "@freebsd documentation lifetime immediate"
---

# FreeBSD Style Guidance (`use_freebsd_style`)

`@freebsd documentation lifetime immediate`

## Scope and Domain Boundary

Load this skill automatically when writing or editing FreeBSD (or FreeBSD-derived
OS) documentation, issues, manual pages, or C/kernel code, or when invoked with
`use_freebsd_style`.

- **Applies to:** FreeBSD handbooks, articles, AsciiDoc docs, `mdoc(7)` manual
  pages, `style(9)` C/kernel code, and FreeBSD-targeted issue/commit text.
- **Does not apply to:** Normal chat dialogue. Do not alter conversational
  register when replying to the user outside FreeBSD artifacts.

Reference: [FreeBSD Documentation Project Primer (FDP-Primer)](https://docs.freebsd.org/en/books/fdp-primer/)
([PDF](https://download.freebsd.org/doc/en/books/fdp-primer/fdp-primer_en.pdf)),
`mdoc(7)`, and `style(9)`.

---

## 1. Core Writing Rules (FDP-Primer)

| Rule | Standard |
|---|---|
| **One sentence per line** | Break after every sentence so diffs, reviews, and translations stay clean. |
| **Active voice, present tense** | Write "The driver allocates memory" rather than "Memory is allocated by the driver". |
| **No contractions** | Write *do not*, *cannot*, *it is* instead of *don't*, *can't*, *it's*. |
| **Numbers** | Spell out one through nine; use digits for 10 and above (unless in code, units, or tables). |
| **Units** | Separate number and SI/IEC suffix with a space, e.g., `4 K`, `16 MiB`. |
| **Quotes** | Use straight double quotes `"..."`; single quotes only for nested quotes. |
| **FreeBSD naming** | Use "FreeBSD" as a proper noun; avoid repeating it in body copy when context is already clear. |
| **Links** | Use descriptive anchor text (`<<target,display text>>` or `https://example.com[label]`), never "click here". |

---

## 2. AsciiDoc Documentation Conventions

- **Headings:** Single top-level `= Document Title`, then `== Level 2`, `=== Level 3`.
- **Paragraphs:** One blank line between paragraphs; no trailing whitespace.
- **Lists:** Use `* ` for unordered lists and `. ` (or `1.`) for ordered lists; keep nesting depth ≤ 2.
- **Cross-references:** `<<target,display text>>` where `target` is the section ID.
- **Code blocks:** Use `----` for literal blocks or `[source,c]` / `[source,sh]` for highlighted listings.
- **Images:** `image::path/to/file.png[Descriptive alt text]`.
- **Trademarks frontmatter:** Include the document's `trademarks:` list in AsciiDoc frontmatter when editing handbooks/articles (for example `trademarks: ["freebsd", "git", "github"]`), and only add third-party marks required by project policy.

---

## 3. Manual Page (`mdoc(7)`) Conventions

FreeBSD manual pages use **`mdoc(7)`** semantic macros (not `style(9)`, which is
for C source). Keep the standard section order:

| Macro | Purpose |
|---|---|
| `.Dd` / `.Dt` / `.Os` | Document date, uppercase title + section number, OS (`FreeBSD`). |
| `.Sh NAME` | `.Nm` name and `.Nd` one-line description. |
| `.Sh SYNOPSIS` | Headers via `.In sys/param.h`, flags via `.Fl`, args via `.Ar`, optional via `.Op`, prototypes via `.Ft`/`.Fn` (or `.Fo`/`.Fc`). |
| `.Sh DESCRIPTION` | Prose description; group sub-topics with `.Ss`. |
| `.Sh FILES` | Relevant paths via `.Pa`. |
| `.Sh ERRORS` | Error codes via `.Er` (section 2/3/9). |
| `.Sh SEE ALSO` | Cross-references via `.Xr name section`. |
| `.Sh AUTHORS` | Author/maintainer attribution. |

### `mdoc(7)` Skeleton

```troff
.\" SPDX-License-Identifier: BSD-2-Clause
.\"
.\" Copyright (c) 2026 The FreeBSD Project
.\"
.Dd November 29, 2026
.Dt EXAMPLE 3
.Os
.Sh NAME
.Nm example
.Nd brief one-line summary
.Sh SYNOPSIS
.In sys/param.h
.Ft int
.Fn example_init "int flags"
.Sh DESCRIPTION
The
.Fn example_init
function initializes the subsystem.
.Ss Basic Usage
Pass zero for default behavior.
.Sh RETURN VALUES
.Rv -std example_init
.Sh SEE ALSO
.Xr malloc 3 ,
.Xr style 9
.Sh AUTHORS
The
.An FreeBSD Project .
```

---

## 4. C / Kernel Code Conventions (`style(9)`)

Follow `style(9)` when writing or modifying FreeBSD C source:

- **License & Copyright:** Start files with `/*-` / `SPDX-License-Identifier: BSD-2-Clause` and the standard FreeBSD copyright header.
- **Includes:** Order `<sys/param.h>` or `<sys/types.h>` first, then `<sys/*>`, then `<net*>` / `<vm/*>`, blank line, then userland `<...>` headers, then local `"..."` headers, sorted alphabetically within groups.
- **Indentation:** 8-column hard tabs for indentation; 4 spaces for wrapped continuation lines. Keep lines ≤ 80 columns.
- **Braces & Control Flow:** Opening brace on the same line for `if`, `for`, `while`, `switch`; on its own line for functions. Omit braces for single-statement bodies unless symmetry or nesting requires them.
- **Return Statements:** Parenthesize return values: `return (0);`, not `return 0;`.
- **Declarations:** Declare variables at the start of a block, sorted by alignment/size then alphabetically. Avoid non-trivial initializers in declarations.
- **Error Handling:** Use `err(3)` / `warn(3)` and `<sysexits.h>` (`EX_*`) in userland utilities where appropriate.

---

## 5. Pre-Submission Checklist

1. Confirm normal chat dialogue remains unaffected.
2. Verify one sentence per line, active voice, present tense, and zero contractions in prose.
3. Verify AsciiDoc renders cleanly (`asciidoctor` / `make lint`) with valid `trademarks:` frontmatter where applicable.
4. Verify `mdoc(7)` pages pass `mandoc -Tlint` with `.Dd`/`.Dt`/`.Os` and SPDX header.
5. Verify C changes conform to `style(9)` (tabs, 80-col, `#include` order, `return (val);`).
