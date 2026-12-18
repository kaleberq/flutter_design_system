## 0.0.56 (2026-12-18)

* Kan 244 trabalhar melhor o write mode (#58)

## 0.0.55 (2026-11-18)

* fix: update Flutter and Dart SDK versions, replace material package… (#57)

* … references with material_ui
* Updated the Dart SDK version to ^3.13.0 and Flutter version to >=3.47.0 in pubspec.yaml. Replaced all instances of 'package:flutter/material.dart' with 'package:material_ui/material_ui.dart' across multiple files to align with the new design system. Added material_ui dependency to enhance UI components.

## 0.0.54 (2026-10-29)

* feat: add DSDualViewSlideSwitcher widget with direction and position … (#56)

* …enums
* Introduced the DSDualViewSlideSwitcher widget, allowing for animated transitions between two child widgets based on specified direction (horizontal or vertical) and position (first or second). Added enums for direction and switcher position to enhance usability and flexibility.

## 0.0.53 (2026-10-01)

* feat: update DsButton tap target size for improved usability (#55)

* Added tapTargetSize property set to shrinkWrap in multiple instances of the DsButton widget to enhance touch responsiveness and user experience.

## 0.0.52 (2026-09-29)

* feat: enhance DsButton with rounded corners and text overflow handling (#54)

* Updated the DsButton widget to include a rounded shape using DSRadius and improved text handling by allowing text overflow with ellipsis. Adjusted tests to reflect changes in DSColors for better consistency in dark mode.

## 0.0.51 (2026-09-29)

* feat: enhance DSTheme and DSColors with new color properties and themes (#53)

* Added new color properties to DSTheme for primary text, primary button, and secondary surface colors. Updated DSColors with refined primary colors and introduced new secondary surface colors for both light and dark themes. Adjusted existing color definitions for better contrast and visual consistency across the theme.

## 0.0.50 (2026-09-20)

* feat: add DsTableCalendar widget and update dependencies (#52)

* Introduced a new DsTableCalendar widget for enhanced calendar functionality. Updated pubspec.yaml to include the intl and table_calendar packages. Updated the flutter_design_system.dart to export the new widget. Added unit tests for the DsTableCalendar to ensure proper rendering and interaction.

## 0.0.49 (2026-09-19)

* chore: bump version to 0.0.49 and enhance DSTheme with new color and … (#51)

* …style properties
* Updated the DSTheme to include new system overlay styles, outline variants, and input decoration themes for both light and dark modes. Adjusted the DSColors to reflect these changes and improved the DsScaffold widget to utilize the new theme properties. Additionally, updated tests to cover new features and ensure consistency.

## 0.0.48 (2026-08-31)

* refactor: improve body layout in DsScaffold with gradient decoration … (#50)

* …and padding adjustments
* Updated the DsScaffold widget to utilize a gradient decoration for the body and introduced a method for dynamic content padding based on the app bar's presence. This enhances layout flexibility and visual consistency.

## 0.0.47 (2026-08-31)

* fix: enable extendBodyBehindAppBar in DsScaffold for improved layout (#49)

## 0.0.46 (2026-08-31)

* feat: enhance DsScaffold with theme-aware background and gradient dec… (#48)

* …oration
* Updated the DsScaffold widget to use a theme-aware background color and added a radial gradient decoration to the body. This improves visual consistency with the overall design system.

## 0.0.45 (2026-08-29)

* chore: update CHANGELOG and remove mutedOnSurface getter (#47)

* Removed the mutedOnSurface getter from DSTheme and updated the CHANGELOG to reflect this breaking change. Refactored the DsContext extension into a separate file for better organization.

## 0.0.44 (2026-08-29)

* Change theme (#46)

## 0.0.44 (2026-08-29)

* feat: add `DSTheme.of(context)` and `context.ds` for theme-aware color access
* feat: add `outline`, `errorContainer`, and `onErrorContainer` tokens to `DSColors` and `ColorScheme`
* breaking: remove `mutedOnSurface` getter
* refactor: extract `DsContext` extension to `lib/extensions/ds_context_extension.dart`

## 0.0.43 (2026-08-28)

* fix: update DSShimmer widget to include maxHeight constraint in BoxCo… (#45)

* …nstraints

## 0.0.42 (2026-08-27)

* fix: correct class name to DSShimmer and update container color variable name (#43)

## 0.0.41 (2026-08-25)

* feat: add DsShimmer widget and update exports in flutter_design_system (#42)

## 0.0.1

* TODO: Describe initial release.
