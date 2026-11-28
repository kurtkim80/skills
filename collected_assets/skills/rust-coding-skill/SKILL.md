---
name: rust-coding-skill
description: Write, refactor, and review idiomatic, efficient Rust code using strong domain data modeling, trait and impl organization, error propagation, macros, and build-speed best practices. Use when implementing or reviewing Rust crates, ownership/lifetimes, or async/concurrency boundaries; use polyglot-rust-c only for dual-compiling Rust+C/C++ polyglot tasks.
---

# Rust Coding Skill

Design idiomatic, memory-safe, maintainable Rust code that encodes domain invariants in the type system and keeps compile times and runtime overhead predictable.

## Inspect First

Before writing or refactoring Rust code, inspect:

- `Cargo.toml` (edition, MSRV, workspace crates, feature flags) and `Cargo.lock`
- Error handling crates in use (`thiserror`, `anyhow`, or standard `std::error::Error`) and async runtime (`tokio`, `async-std`, or sync)
- Existing module boundaries, `clippy` lint configuration (`clippy.toml`, `#![warn(...)]`), and test layout

## Core Principles & Workflow

1. **Model Invariants in Types:** Choose between `struct`, `enum`, and newtypes (`struct UserId(u64);`) intentionally. Replace loosely coupled boolean flags with `enum` state machines, and use `&str`/`&[T]`, `Cow<'a, T>`, or `Arc<T>` deliberately to avoid unnecessary cloning.
2. **Organize `impl` Blocks Clearly:** Place inherent `impl` blocks immediately below the struct/enum they define, grouped logically (constructors, accessors, domain operations), followed by trait `impl`s. Prefer small, cohesive traits and generic bounds only where polymorphism is actually needed.
3. **Propagate Errors Cleanly:** Avoid `.unwrap()` / `.expect()` in production paths (reserve `.expect("invariant reason")` for provably unreachable states or tests). Use `thiserror` for structured library errors and `anyhow` (or contextual wrappers) at application boundaries.
4. **Concurrency & Safety Boundaries:** Favor message passing or scoped threads/channels over shared mutable locks where practical; keep `unsafe` isolated behind tiny, well-documented safe wrappers with explicit `# Safety` invariants.
5. **Control Compile Times & Bloat:** Keep monomorphized generic code lean by factoring non-generic inner functions (`fn inner(val: &dyn ...)` or concrete helpers), limit proc-macro overuse, and gate heavy optional dependencies behind Cargo features.

## Verification Checklist

- [ ] `cargo fmt --check` passes
- [ ] `cargo clippy --all-targets --all-features -- -D warnings` passes cleanly (or matches project lint policy)
- [ ] `cargo test` passes including edge cases and error paths
- [ ] No unjustified `.unwrap()` or undocumented `unsafe` blocks in production paths

## Reference

Adapted for this repository's standards with reference to `UtakataKyosui/UtakataClaudeCodePluginMarketPlace` (`rust-coder`).
