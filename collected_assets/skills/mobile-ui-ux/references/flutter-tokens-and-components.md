# Flutter Design Tokens & Component Templates

> **SDK Note:** These templates target modern Material 3 (`ColorScheme.light` / `ColorScheme.dark` using `surface` and `onSurface` instead of deprecated `background` / `onBackground`). On Flutter 3.27+, use `.withValues(alpha: ...)` instead of `.withOpacity(...)`. Verify the project's Flutter SDK version in `pubspec.yaml` before pasting.

## 1. Semantic Colour System & Material 3 Theme

```dart
import 'package:flutter/material.dart';

abstract class AppColors {
  // === PRIMARY PALETTE ===
  static const primary      = Color(0xFF007AFF); // iOS System Blue
  static const primaryLight = Color(0xFF409CFF);
  static const primaryDark  = Color(0xFF0055D4);

  // === LIGHT MODE ===
  static const lightBackground      = Color(0xFFF2F2F7); // iOS Gray 6
  static const lightSurface         = Color(0xFFFFFFFF);
  static const lightSurfaceElevated = Color(0xFFFFFFFF);
  static const lightLabel           = Color(0xFF000000);
  static const lightLabelSecondary  = Color(0x993C3C43); // 60% opacity
  static const lightLabelTertiary   = Color(0x4C3C3C43); // 30% opacity
  static const lightSeparator       = Color(0x493C3C43);

  // === DARK MODE ===
  static const darkBackground      = Color(0xFF000000);
  static const darkSurface         = Color(0xFF1C1C1E);
  static const darkSurfaceElevated = Color(0xFF2C2C2E);
  static const darkLabel           = Color(0xFFFFFFFF);
  static const darkLabelSecondary  = Color(0x99EBEBF5);
  static const darkLabelTertiary   = Color(0x4CEBEBF5);
  static const darkSeparator       = Color(0x59545458);

  // === FUNCTIONAL ===
  static const success = Color(0xFF34C759);
  static const error   = Color(0xFFFF3B30);
  static const warning = Color(0xFFFF9500);
  static const info    = primary;
}

class AppTheme {
  static ThemeData light() => ThemeData(
        useMaterial3: true,
        colorScheme: const ColorScheme.light(
          primary: AppColors.primary,
          surface: AppColors.lightSurface,
          error: AppColors.error,
          onPrimary: Colors.white,
          onSurface: AppColors.lightLabel,
        ),
        scaffoldBackgroundColor: AppColors.lightBackground,
      );

  static ThemeData dark() => ThemeData(
        useMaterial3: true,
        colorScheme: const ColorScheme.dark(
          primary: AppColors.primary,
          surface: AppColors.darkSurface,
          error: AppColors.error,
          onPrimary: Colors.white,
          onSurface: AppColors.darkLabel,
        ),
        scaffoldBackgroundColor: AppColors.darkBackground,
      );
}
```

## 2. Typography, Spacing & Radius Tokens

```dart
abstract class AppTypography {
  static const largeTitle  = TextStyle(fontSize: 34, fontWeight: FontWeight.w700, letterSpacing: 0.37, height: 1.21);
  static const title1      = TextStyle(fontSize: 28, fontWeight: FontWeight.w700, letterSpacing: 0.36);
  static const title2      = TextStyle(fontSize: 22, fontWeight: FontWeight.w700, letterSpacing: 0.35);
  static const title3      = TextStyle(fontSize: 20, fontWeight: FontWeight.w600, letterSpacing: 0.38);
  static const headline    = TextStyle(fontSize: 17, fontWeight: FontWeight.w600, letterSpacing: -0.43);
  static const body        = TextStyle(fontSize: 17, fontWeight: FontWeight.w400, letterSpacing: -0.43, height: 1.47);
  static const callout     = TextStyle(fontSize: 16, fontWeight: FontWeight.w400, letterSpacing: -0.32);
  static const subheadline = TextStyle(fontSize: 15, fontWeight: FontWeight.w400, letterSpacing: -0.23);
  static const footnote    = TextStyle(fontSize: 13, fontWeight: FontWeight.w400, letterSpacing: -0.08);
  static const caption1    = TextStyle(fontSize: 12, fontWeight: FontWeight.w400, letterSpacing: 0);
  static const caption2    = TextStyle(fontSize: 11, fontWeight: FontWeight.w400, letterSpacing: 0.06);
}

abstract class AppSpacing {
  static const double xs  = 4.0;
  static const double sm  = 8.0;
  static const double md  = 12.0;
  static const double lg  = 16.0;
  static const double xl  = 20.0;
  static const double xl2 = 24.0;
  static const double xl3 = 32.0;
  static const double xl4 = 40.0;
  static const double xl5 = 48.0;
  static const double xl6 = 64.0;

  static const double screenPadding = lg;
  static const double sectionGap    = xl3;
  static const double cardPadding   = lg;
}

abstract class AppRadius {
  static const double xs   = 6.0;
  static const double sm   = 10.0;
  static const double md   = 12.0;
  static const double lg   = 16.0;
  static const double xl   = 20.0;
  static const double full = 100.0;
}
```

## 3. Touch Target, Safe-Area Scaffold, Glass Card & Bottom Sheet

```dart
import 'dart:ui';
import 'package:flutter/material.dart';

class AppTouchTarget extends StatelessWidget {
  const AppTouchTarget({
    super.key,
    required this.child,
    required this.onTap,
    this.minSize = 44.0,
  });

  final Widget child;
  final VoidCallback onTap;
  final double minSize;

  @override
  Widget build(BuildContext context) => GestureDetector(
        onTap: onTap,
        behavior: HitTestBehavior.opaque,
        child: ConstrainedBox(
          constraints: BoxConstraints(minWidth: minSize, minHeight: minSize),
          child: Center(child: child),
        ),
      );
}

class AppScaffold extends StatelessWidget {
  const AppScaffold({
    super.key,
    required this.body,
    this.appBar,
    this.bottomNav,
    this.backgroundColor,
  });

  final Widget body;
  final PreferredSizeWidget? appBar;
  final Widget? bottomNav;
  final Color? backgroundColor;

  @override
  Widget build(BuildContext context) {
    final bottomPadding = MediaQuery.of(context).padding.bottom;
    return Scaffold(
      backgroundColor: backgroundColor,
      appBar: appBar,
      body: body,
      bottomNavigationBar: bottomNav != null
          ? Padding(
              padding: EdgeInsets.only(bottom: bottomPadding),
              child: bottomNav,
            )
          : null,
    );
  }
}

class GlassCard extends StatelessWidget {
  const GlassCard({
    super.key,
    required this.child,
    this.blur = 10.0,
    this.opacity = 0.15,
    this.borderRadius,
  });

  final Widget child;
  final double blur;
  final double opacity;
  final BorderRadius? borderRadius;

  @override
  Widget build(BuildContext context) {
    final isDark = Theme.of(context).brightness == Brightness.dark;
    final radius = borderRadius ?? BorderRadius.circular(AppRadius.md);

    return ClipRRect(
      borderRadius: radius,
      child: BackdropFilter(
        filter: ImageFilter.blur(sigmaX: blur, sigmaY: blur),
        child: Container(
          decoration: BoxDecoration(
            borderRadius: radius,
            color: Colors.white.withValues(alpha: isDark ? opacity : opacity + 0.1),
            border: Border.all(
              color: Colors.white.withValues(alpha: isDark ? 0.2 : 0.6),
              width: 0.5,
            ),
            boxShadow: [
              BoxShadow(
                color: Colors.black.withValues(alpha: isDark ? 0.3 : 0.1),
                blurRadius: 20,
                offset: const Offset(0, 4),
              ),
            ],
          ),
          child: child,
        ),
      ),
    );
  }
}

void showAppBottomSheet({
  required BuildContext context,
  required Widget child,
  bool isDismissible = true,
}) {
  showModalBottomSheet(
    context: context,
    isDismissible: isDismissible,
    isScrollControlled: true,
    backgroundColor: Colors.transparent,
    builder: (context) => Container(
      decoration: BoxDecoration(
        color: Theme.of(context).colorScheme.surface,
        borderRadius: const BorderRadius.vertical(top: Radius.circular(20)),
      ),
      child: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          Padding(
            padding: const EdgeInsets.only(top: 12, bottom: 8),
            child: Container(
              width: 36,
              height: 5,
              decoration: BoxDecoration(
                color: Theme.of(context).colorScheme.onSurface.withValues(alpha: 0.25),
                borderRadius: BorderRadius.circular(2.5),
              ),
            ),
          ),
          child,
          SizedBox(height: MediaQuery.of(context).padding.bottom),
        ],
      ),
    ),
  );
}
```
