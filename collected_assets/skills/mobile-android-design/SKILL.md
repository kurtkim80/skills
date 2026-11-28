---
name: mobile-android-design
description: Design and implement Material Design 3 (Material You) interfaces, theming, navigation, and adaptive Jetpack Compose layouts for native Android phones, tablets, and foldables. Use for Android UI design, dynamic color, WindowSizeClass responsive layouts, and Material 3 components; use android-kotlin-development for ViewModel/networking/persistence, mobile-ui-ux for iOS-first or Flutter UI, and mobile-design for cross-platform engineering constraints.
---

# Mobile Android Design

Craft accessible, adaptive native Android user interfaces grounded in Material Design 3 (Material You) and Jetpack Compose layout conventions.

## Inspect First

Before designing or modifying Android UI, inspect:

- Compose Material 3 (`androidx.compose.material3`) and Adaptive (`material3-adaptive`) versions in `gradle/libs.versions.toml`
- Existing `Theme.kt`, `Color.kt`, `Type.kt`, `Shape.kt`, and `strings.xml` / localization setup
- Supported form factors (phone portrait/landscape, tablet, foldable) and edge-to-edge configuration (`enableEdgeToEdge()`)
- Verify current Material 3 Compose component APIs and adaptive navigation libraries for the project's BOM version.

## Core Principles & Design Workflow

1. **Semantic Material 3 Tokens:** Never hardcode hex colors or raw font sizes inside screens. Use `MaterialTheme.colorScheme` (`primary`, `surface`, `surfaceContainer*`, `onSurfaceVariant`, `error`) and `MaterialTheme.typography`. Support Dynamic Color on Android 12+ with a branded fallback palette.
2. **Adaptive Form-Factor Layouts:** Use `WindowSizeClass` (Compact, Medium, Expanded) to switch cleanly between `NavigationBar` (Compact), `NavigationRail` (Medium), and `PermanentNavigationDrawer` or two-pane list-detail layouts (Expanded).
3. **Edge-to-Edge & Window Insets:** Draw behind system bars with `enableEdgeToEdge()`, apply `Scaffold` `innerPadding` or `windowInsetsPadding` (`safeDrawing` / `ime`), and avoid clipped bottom bars or overlapping status bars.
4. **Touch Ergonomics & Accessibility:** Enforce minimum `48.dp x 48.dp` touch targets, provide `contentDescription` on meaningful icons (`null` only for decorative icons), support system font scaling without text clipping, and test both Light and Dark themes.
5. **Type-Safe Navigation & Motion:** Prefer type-safe Navigation Compose routes (`@Serializable` route objects) and predictable Material motion transitions without blocking user input.

See [material3-adaptive-patterns.md](references/material3-adaptive-patterns.md) for Dynamic Color theming, adaptive navigation, and Material 3 component examples.

## Verification Checklist

- [ ] Light mode, Dark mode, and Dynamic Color checked for contrast and readable surface hierarchy
- [ ] Tested across Compact, Medium, and Expanded widths (and font scale >= 1.3x) without overlapping or truncated labels
- [ ] `Scaffold` `innerPadding` and `imePadding()` respected on scrollable and form screens
- [ ] All interactive controls meet `48.dp` target size and include TalkBack semantics

## Reference

Adapted for this repository's standards with reference to Material Design 3 Jetpack Compose guidance (`wshobson/mobile-android-design`).
