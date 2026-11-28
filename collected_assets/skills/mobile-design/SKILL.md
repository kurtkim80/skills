---
name: mobile-design
description: Mobile-first engineering and interaction constraints doctrine for iOS and Android apps (React Native, Flutter, or native). Covers MFRI feasibility scoring, touch psychology, offline behavior, list/rendering performance, secure storage, and platform divergence rules. Use for mobile architecture/engineering constraints; use mobile-ui-ux for iOS-first visual tokens and Flutter UI components.
---

# Mobile Design Doctrine

**(Mobile-First · Touch-First · Platform-Respectful · Offline-Capable)**

Mobile is not a small desktop. Think constraints, battery, network reliability, and one-handed ergonomics before visual polish.

## 1. Mobile Feasibility & Risk Index (MFRI)

Assess feasibility before designing or building a non-trivial mobile feature. Score each dimension 1–5:

- **Platform Clarity:** Is iOS, Android, or both explicitly defined?
- **Accessibility Readiness:** Are motor, contrast, and screen-reader needs accounted for?
- **Interaction Complexity:** Complexity of gestures, transitions, and navigation flows.
- **Performance Risk:** Heavy lists, animations, media, or large client state.
- **Offline Dependence:** Impact when network connectivity drops or fluctuates.

```text
MFRI = (Platform Clarity + Accessibility Readiness)
     - (Interaction Complexity + Performance Risk + Offline Dependence)
```

- **6 to 10 (Safe):** Proceed normally.
- **3 to 5 (Moderate):** Add explicit performance and UX validation.
- **0 to 2 (Risky):** Simplify interactions or architecture before coding.
- **< 0 (Dangerous):** Redesign before implementation.

## 2. Clarify Before Assuming

If unresolved constraints materially change navigation, offline sync, or performance, confirm first:

- Target platform(s): iOS, Android, or both?
- Framework: React Native, Flutter, or native (SwiftUI / Compose)?
- Offline behavior, device classes (phone vs. tablet), and accessibility requirements?

## 3. Non-Negotiable Mobile Anti-Patterns

### Performance

- **Never** use `ScrollView` for unbounded/long lists — use `FlatList` / `FlashList` / `ListView.builder` with stable keys.
- **Never** create inline `renderItem` closures or omit memoization (`React.memo`, `useCallback`, `const` constructors in Flutter).
- **Never** run animations on the JS thread or leave `console.log` calls in production bundles.

### Touch & UX

- **Never** ship targets smaller than **44 pt (iOS) / 48 dp (Android)** or gesture-only actions without accessible button alternatives.
- **Never** assume hover states; place primary CTAs in the thumb zone and destructive actions away from accidental taps.
- **Always** model loading, empty, offline, and error-recovery states explicitly.

### Security

- **Never** store tokens/secrets in `AsyncStorage` or `SharedPreferences` plaintext — use Keychain / Keystore / `SecureStore` / `FlutterSecureStorage`.
- **Never** hardcode secrets or log PII/credentials. Use certificate pinning where threat models require it.

## 4. Platform Unification vs. Divergence

| Unify Across Platforms        | Diverge by Platform                                                      |
| ----------------------------- | ------------------------------------------------------------------------ |
| Business logic & domain rules | Navigation & back behavior (edge swipe vs. system back)                  |
| Data models & API contracts   | Typography (`SF Pro` vs. `Roboto`) & icons (`SF Symbols` vs. `Material`) |
| Validation & error semantics  | Modals, sheets, pickers, and minimum touch targets (`44 pt` vs. `48 dp`) |

## 5. Framework Selection & Checkpoint

- **OTA updates + React/web team:** React Native (+ Expo)
- **High-control custom cross-platform UI:** Flutter
- **iOS-only:** SwiftUI (`ios-developer`) | **Android-only:** Jetpack Compose

Verify current framework/package versions (`package.json`, `pubspec.yaml`, Podfile/Gradle) before choosing APIs.

## 6. Release Readiness Checklist

- [ ] Touch targets >= 44 pt (iOS) / 48 dp (Android) with accessible labels
- [ ] Offline, slow-network, loading, and error states handled
- [ ] Sensitive tokens stored in Keychain / Keystore / SecureStore
- [ ] Lists virtualized with stable IDs and memoized items; production logs stripped
- [ ] Tested on constrained/older devices and `MFRI >= 3`

## Related Skills

- `mobile-ui-ux` — iOS-first visual systems, typography/color tokens, and Flutter UI templates
- `mobile-flutter-dev` — Flutter/Dart feature implementation and state management
- `ios-developer` — Native Swift / SwiftUI implementation
- `api-design-skill` — Mobile-safe API contracts, pagination, and error semantics
- `system-monitoring-expert` — Crash, latency, and client telemetry dashboards
