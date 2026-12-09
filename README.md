# Jetpack Shop: Android training assignment 7

A Jetpack Compose (Material 3) app that covers:

1. **The default Compose program and its terminology.** `Greeting` + `@Preview` from the template, plus 14 terms explained in the app.
2. **Multi-level navigation.** 4 bottom tabs with nested graphs. Shop goes 4 levels deep: Categories → Items → Item → Edit.
3. **Common components and custom views.** A Material 3 gallery, a custom `RatingBar` composable, and a classic `PieChartView` hosted with `AndroidView`.
4. **Passing data and keeping it updated.** Navigation arguments, a result returned to the previous screen, and one shared `ViewModel`/`StateFlow`.

See **[REPORT.md](REPORT.md)** for the explanation, diagrams, screenshots and test results.

| Home | Item (level 3) | Cart | Custom views |
|---|---|---|---|
| ![](docs/screenshots/01_home_default_template.png) | ![](docs/screenshots/05_shop_L3_item.png) | ![](docs/screenshots/13_cart_with_pie.png) | ![](docs/screenshots/21_custom_views.png) |

**Run:** open the folder in Android Studio and run `app`. Tests: `./gradlew testDebugUnitTest connectedDebugAndroidTest`. CI runs both on an emulator and publishes the APK under *Releases › latest*.
