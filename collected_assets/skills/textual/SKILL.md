---
name: textual
description: Build responsive Python terminal user interface (TUI) applications with the Textual framework, including widgets, screens, Textual CSS (TCSS), reactive attributes, workers, and async Pilot tests. Use when developing or debugging Textual TUI apps; do not trigger for non-Textual CLI scripts or web frontends.
---

# Textual (Python TUI Framework)

Build responsive, keyboard-friendly Python terminal applications with clean widget composition, TCSS styling, non-blocking workers, and automated Pilot tests.

## Inspect First

Before writing or refactoring Textual code, inspect:

- `pyproject.toml` / `requirements.txt` and installed `textual` version
- Existing `App` subclass, `Screen` modules, `.tcss` stylesheets, and `pytest` + `app.run_test()` Pilot tests
- Verify current Textual widget/worker/CSS APIs for the installed version.

## Core Principles & Workflow

1. **Compose Declaratively (`compose()`):** Build layouts inside `compose() -> ComposeResult` using `yield` and standard containers (`Horizontal`, `Vertical`, `Grid`, `TabbedContent`, `Header`, `Footer`).
2. **Separate Styling With TCSS:** Keep layout, colors, and borders in `.tcss` files (`CSS_PATH = "app.tcss"`) using Textual's theme variables (`$surface`, `$primary`, `$accent`, `$error`) rather than scattering inline `.styles` mutations.
3. **Never Block the Event Loop:** Run network requests, subprocesses, or heavy file/data work inside `@work(thread=True)` (for sync I/O) or `@work` async workers, posting UI updates safely via `app.call_from_thread(...)` or reactive properties.
4. **Use Reactive Attributes & Messages:** Use `reactive(...)` with `watch_<attr>()` for localized state reactions and custom `Message` subclasses (`self.post_message(...)`) for decoupled child-to-parent communication.
5. **Keyboard-First & Testable:** Define `BINDINGS` cleanly, support command palette / focus navigation, and test interactions deterministically using `async with app.run_test() as pilot:`.

See [widgets-css-testing.md](references/widgets-css-testing.md) for app structure, worker patterns, TCSS rules, and `Pilot` testing examples.

## Verification Checklist

- [ ] App runs cleanly in terminal and handles small/resized terminal dimensions without layout overflow
- [ ] Blocking I/O offloaded to `@work` workers (UI stays responsive while loading)
- [ ] `pytest` with `app.run_test()` Pilot verifies key bindings, widget updates, and error states
- [ ] Styles use TCSS theme variables so light/dark theme switching works cleanly

## Reference

Adapted for this repository's standards with reference to official Textual documentation and `KyleKing/vcr-tui`.
