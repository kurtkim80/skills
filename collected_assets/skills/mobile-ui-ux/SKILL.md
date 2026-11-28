---
name: mobile-ui-ux
description: >
  iOS-first mobile UI/UX design and implementation guide covering visual styles,
  semantic colour tokens, typography, iOS Human Interface Guidelines, touch
  psychology, accessibility, and Flutter UI implementation. Use when designing
  mobile screens, UI components, design tokens, dark mode, or touch-friendly
  layouts; verify the project's Flutter SDK version and existing theme before
  generating code.
---

# Mobile UI/UX — iOS-First Design System

Design touch-first, accessible mobile interfaces aligned with iOS Human Interface Guidelines and Material 3 conventions.

## Clarify Before Designing

Ask only for missing details that materially change the design:

| Question                          | Why It Matters                                                    |
| --------------------------------- | ----------------------------------------------------------------- |
| Platform: iOS, Android, or both?  | Drives navigation, gestures, and typography                       |
| Existing design system or tokens? | Ensures new UI matches current colours, fonts, and spacing        |
| Dark mode requirement?            | Determines semantic surface and label token setup                 |
| Accessibility constraints?        | Sets contrast targets, dynamic type, and VoiceOver/TalkBack rules |

## Design Style Selection

1. **Modern iOS Native (Default):** Platform typography, semantic system colours, native materials, and safe-area conventions matching the app's deployment target.
2. **Minimal / Editorial:** Generous whitespace, strong typographic hierarchy, restrained palette.
3. **Dark Native (OLED):** Pure black (`#000000`) base with elevated dark surfaces (`#1C1C1E`, `#2C2C2E`).
4. **Material You (Android-first / cross-platform):** Dynamic colour via `ColorScheme.fromSeed()` and M3 motion.
5. **Glassmorphism / Frosted Glass:** Translucent blurred layers (`BackdropFilter + ClipRRect`); verify text contrast over dynamic backgrounds.
6. **Neumorphism (Soft UI):** Use cautiously — validate WCAG contrast ratios, as soft shadows often fail accessibility.

## Core Interaction & Layout Rules

- **Touch Targets (Fitts' Law):** iOS HIG minimum is **44 × 44 pt**; recommended **48 × 48 pt**. Place primary CTAs in the lower thumb zone.
- **Spacing & Radius:** Use an 8 pt grid (`4, 8, 12, 16, 20, 24, 32...`) with `16 pt` default screen padding and `12–16 pt` card radius.
- **Safe Areas & Keyboard:** Respect top/bottom `MediaQuery.padding` (Dynamic Island, home indicator) and handle `resizeToAvoidBottomInset`.
- **Accessibility:**
  - Retrieve colours from `Theme.of(context).colorScheme` instead of hardcoding `Colors.white` / `Colors.black`.
  - Maintain **4.5:1** minimum contrast for body text (WCAG AA).
  - Provide meaningful `semanticLabel` values describing action/meaning, not visual appearance.
  - Never rely on colour alone to convey state (pair with icon, text, or shape).

## Flutter Tokens & Component Templates

For reusable Dart templates (`AppColors`, Material 3 `ColorScheme` light/dark `AppTheme`, `AppTypography`, `AppSpacing`/`AppRadius`, `AppTouchTarget`, `AppScaffold`, `GlassCard`, bottom sheets, and `DesignTokens`), read [references/flutter-tokens-and-components.md](references/flutter-tokens-and-components.md).

Inspect `pubspec.yaml` and existing theme files before adopting new token classes, and use modern Material 3 `ColorScheme` fields (`surface`/`onSurface`) and `Color.withValues(alpha: ...)` on Flutter 3.27+.

## Pre-Delivery Checklist

- [ ] No emojis used in place of icons (use vector/platform icons)
- [ ] All colours sourced from semantic `ColorScheme` or design tokens
- [ ] Minimum 44 × 44 pt touch targets with clear press feedback
- [ ] Body text contrast >= 4.5:1 in both light and dark modes
- [ ] Safe areas, keyboard insets, and Dynamic Island / notch tested
- [ ] Screen reader labels (`semanticLabel`) describe user meaning
