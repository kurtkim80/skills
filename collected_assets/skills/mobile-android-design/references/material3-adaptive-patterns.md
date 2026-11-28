# Material Design 3 & Adaptive Compose Reference

## 1. Dynamic Color Theme Setup

```kotlin
@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        }
        darkTheme -> DarkColorScheme
        else -> LightColorScheme
    }

    MaterialTheme(
        colorScheme = colorScheme,
        typography = AppTypography,
        shapes = AppShapes,
        content = content
    )
}
```

## 2. Adaptive Navigation Suite

Use `NavigationSuiteScaffold` (from `material3-adaptive-navigation-suite`) or `WindowWidthSizeClass` so navigation adapts automatically across phones, foldables, and tablets:

- **Compact (`< 600dp`):** `NavigationBar` (3–5 top-level destinations with short labels).
- **Medium (`600dp–840dp`):** `NavigationRail` on the start edge.
- **Expanded (`> 840dp`):** `NavigationRail` or `PermanentNavigationDrawer` + two-pane `ListDetailPaneScaffold`.

## 3. Surface Hierarchy & Component Guidelines

- Prefer `surfaceContainerLowest` → `surfaceContainerHighest` over manual alpha overlays to express elevation in Material 3.
- Use `TopAppBarDefaults.exitUntilCollapsedScrollBehavior()` with `Modifier.nestedScroll(scrollBehavior.nestedScrollConnection)` for scrollable content screens.
- Use `Filled` buttons for the single primary screen CTA, `Outlined` or `FilledTonal` for secondary actions, and `TextButton` for low-emphasis actions.
- Respect `HorizontalDivider` and `16.dp` horizontal screen margins (`24.dp` on Medium/Expanded).
