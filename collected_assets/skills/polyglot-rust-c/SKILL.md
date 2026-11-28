---
name: polyglot-rust-c
description: Create and verify polyglot source files that compile and execute cleanly as both Rust and C or C++. Use only for polyglot programming challenges, CTF tasks, or dual-compiler compatibility exercises; use rust-coding-skill for standard Rust development.
---

# Polyglot Rust + C/C++

Author single source files valid simultaneously under both `rustc` and `gcc`/`clang` (`-std=c11` or `-std=c++17`) by exploiting deterministic lexical and preprocessor divergence.

## Inspect First

Before writing a polyglot file, verify:

- Exact compiler versions and flags (`rustc --version`, `gcc --version`, `clang --version`, C vs C++ mode, `-Wall -Wextra -Werror`)
- Whether external headers (`#include <stdio.h>`) or standard library symbols are allowed or restricted
- Expected CLI arguments, exit codes, and stdout/stderr contract for both compiled binaries

## Core Techniques

1. **Preprocessor vs. Comment Divergence:** C/C++ evaluates `#if 0 ... #endif` (or `#ifdef __cplusplus`) while Rust rejects bare `#` unless placed inside a block comment or macro/attribute context. A classic entry boundary pairs C preprocessor directives inside a comment-safe wrapper:
   - Use `/*` ... `*/` and `//` carefully (`//\n` line continuations in C `\` splice the next line into the comment, whereas Rust does NOT treat trailing `\` in `//` as a line continuation!).
2. **Line-Spliced Comment Gate (`//\`):**
   - In C/C++, `// comment \` eats the _following line_ as part of the single-line comment.
   - In Rust, `// comment \` ends at the newline, so the following line is compiled by `rustc`!
   - Conversely, `#if 0` / `#endif` or macro tricks combined with Rust block comments `/* ... */` let you isolate pure-C/C++ and pure-Rust sections cleanly.
3. **Avoid Undefined Behavior & Warnings:** Keep both language branches strictly standards-compliant (explicit `int main(void)` return in C, valid Rust types/lifetimes, no compiler warnings on either toolchain).
4. **Shared Data / Logic Minimized:** Only share code lines where syntax genuinely overlaps (e.g., string literals or simple arithmetic); keep diverging control flow separated behind the polyglot gate so maintenance stays tractable.

## Verification Checklist

- [ ] Compiles cleanly as C/C++ (`cc -Wall -Wextra -Werror polyglot.c -o out_c` or `c++`)
- [ ] Compiles cleanly as Rust (`rustc -D warnings polyglot.c -o out_rs`)
- [ ] Both binaries produce identical expected stdout, stderr, and exit codes across test inputs

## Reference

Adapted for this repository's standards with reference to `benchflow-ai/skillsbench` (`polyglot-rust-c`).
