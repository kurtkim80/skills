---
name: tauri
description: Build and debug cross-platform Tauri desktop and mobile applications, including frontend-to-Rust IPC commands, capabilities/permissions, path handling, and filesystem APIs. Use when working with Tauri v2 plugins, path resolution, Rust commands, or window/OS integrations; verify installed Tauri version before writing API calls.
---

# Tauri Desktop & Cross-Platform Apps

Implement secure, cross-platform Tauri applications with explicit capability permissions, safe path handling, and clean TypeScript-to-Rust IPC boundaries.

## Inspect First

Before writing Tauri frontend or Rust code, inspect:

- `src-tauri/Cargo.toml` and `package.json` (`tauri` v1 vs v2 APIs differ significantly—v2 moves `fs`, `dialog`, `shell`, `path` into `@tauri-apps/plugin-*` packages and replaces allowlists with `src-tauri/capabilities/*.json`)
- `src-tauri/tauri.conf.json`, `src-tauri/capabilities/`, and `src-tauri/src/lib.rs` / `main.rs`
- Target platforms (macOS, Windows, Linux, iOS/Android) for path separator, sandbox, and bundle identifier differences

## Core Principles & Workflow

1. **Cross-Platform Path Handling:** Never concatenate paths with hardcoded `/` or `\` strings. Use `@tauri-apps/api/path` (`join`, `appDataDir`, `appConfigDir`, `resourceDir`) in the frontend and `std::path::PathBuf` + Tauri `path()` resolver (`app.path().app_data_dir()`) in Rust.
2. **Least-Privilege Capabilities (Tauri v2):** Grant only the minimal filesystem/URL scopes needed inside `src-tauri/capabilities/*.json` (e.g., `$APPDATA/**` rather than broad `$HOME/**`). Never bypass scope checks by exposing arbitrary raw filesystem Rust commands without path canonicalization and boundary checks.
3. **Clean IPC Contracts (`invoke` & Channels):** Define typed `#[tauri::command]` handlers returning `Result<T, SerializableError>`, register them in `tauri::generate_handler![]`, and keep heavy/blocking work off the UI/async runtime via `tokio::task::spawn_blocking` or async commands.
4. **Safe File Operations:** Validate user-supplied paths, create parent directories explicitly (`create_dir_all`), and handle OS-specific behaviors (macOS app translocation/sandboxing, Windows path length/locking, Linux XDG directories).

## Verification Checklist

- [ ] `cargo check` / `cargo test` inside `src-tauri/` and frontend typecheck pass
- [ ] Capability scopes in `src-tauri/capabilities/` are minimal and match all invoked plugin APIs
- [ ] Path operations tested with spaces, Unicode filenames, and platform base directories
- [ ] `tauri build` / dev run verified without permission denied IPC errors

## Reference

Adapted for this repository's standards with reference to official Tauri documentation and `EpicenterHQ/tauri`.
