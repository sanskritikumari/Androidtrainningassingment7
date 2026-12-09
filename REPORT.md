# Assignment 7 report: Jetpack Compose UI

**App:** Jetpack Shop, a small grocery shop built only with Jetpack Compose (Material 3).
**Repository:** `Androidtrainningassingment7`.

| Part | What was asked | Where it is in the app |
|---|---|---|
| i | A default Jetpack UI program, and the terminology | Home tab (`Greeting` + `@Preview`, exactly as the template generates it), Learn › Terminology (14 terms) |
| ii | Multi-level navigation screens | 4 bottom tabs, each with its own nested graph. Shop goes **4 levels deep**: Categories → Items → Item → Edit |
| iii | Common components and a custom view in the layout | Learn › Components (Material 3 gallery). `RatingBar` (custom composable) and `PieChartView` (classic `View` inside Compose) appear in Shop, Cart and Learn |
| iv | Pass data between views and keep it updated | Navigation arguments, a result returned from level 4 to level 3, and one shared `ViewModel` whose `StateFlow` updates every screen |

**Results:** 6/6 JVM unit tests and 6/6 Compose UI tests pass on an Android 10 emulator in GitHub Actions. 21 screenshots were taken during the UI tests (see section 6).

---

## 1. Part i: the default program and its terminology

### 1.1 The default template

Android Studio's *New Project › Empty Activity* generates three pieces. All three are kept in the app.

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {                       // replaces setContentView(R.layout.…): no XML
            JetpackShopTheme {             // MaterialTheme: colors, typography, shapes
                Surface { ShopApp() }      // the template calls Greeting("Android") here
            }
        }
    }
}

@Composable
fun Greeting(name: String, modifier: Modifier = Modifier) {
    Text(text = "Hello $name!", modifier = modifier)
}

@Preview(showBackground = true)
@Composable
fun GreetingPreview() { JetpackShopTheme { Greeting("Android") } }
```

The Home tab shows `Greeting(userName)`. When you type a name, `Greeting` recomposes and shows "Hello Priya!". The Cart tab reads the same name ("Hi Priya, your cart"). A `rememberSaveable` counter shows local state and recomposition.

| Template default | Name changed |
|---|---|
| ![](docs/screenshots/01_home_default_template.png) | ![](docs/screenshots/02_home_name_changed.png) |

### 1.2 Terminology

These terms are also built into the app under Learn › Terminology. Each one opens a level-3 detail screen with a code sample.

| Term | Meaning | Where this app uses it |
|---|---|---|
| **Composable** | A `@Composable` function that describes UI from its inputs. It returns nothing and has no side effects. | Every screen, e.g. `Greeting`, `CartScreen` |
| **Composition / Recomposition** | The first run builds the UI tree. Afterwards Compose re-runs only the composables that read state which changed. | Counter button; name field → `Greeting` |
| **State** | A value Compose observes (`mutableStateOf`, `StateFlow`). Writing a new value schedules recomposition. | `ShopState` in `ShopViewModel` |
| **remember / rememberSaveable** | Keep a value across recompositions. `rememberSaveable` also survives rotation and process death. | Counter, gallery controls, edit field |
| **State hoisting** | Keep the state in the caller and pass *value down, events up*. The composable itself is stateless. | `RatingBar(rating, onRatingChange)`, `HomeScreen(userName, onNameChange)` |
| **Unidirectional data flow** | State flows down from the ViewModel and events flow up to it. Screens never change data directly. | All `vm::addToCart`, `vm::setRating`, … |
| **Modifier** | An ordered chain that adds size, padding, clicks, semantics and test tags. Order matters. | `Modifier.fillMaxWidth().clickable{}.testTag()` |
| **Layouts** | `Column`, `Row`, `Box`, `FlowRow`. Lazy lists (`LazyColumn`) compose only the visible items. | Categories, items, terminology lists |
| **Scaffold** | Material screen skeleton (top bar, bottom bar, snackbar) that supplies `innerPadding`. | `ShopApp` |
| **MaterialTheme** | Central colors, typography and shapes, light and dark. | `JetpackShopTheme` |
| **NavHost / NavController / route** | Navigation Compose. Routes are strings with `{arguments}`. `navigation()` creates nested graphs. | `AppNavigation.kt` |
| **ViewModel** | Holds state that survives configuration changes and is shared by screens. | `ShopViewModel` (one per activity) |
| **Side effect** | Work outside composition, e.g. `LaunchedEffect(key)`. | Consuming the edit result + snackbar |
| **AndroidView (interop)** | Hosts a classic `android.view.View` inside Compose (`factory` + `update`). | `PieChart` → `PieChartView` |
| **@Preview** | Renders a composable in Android Studio without running the app. | `GreetingPreview`, `HomeScreenPreview` |
| **Semantics / testTag** | The accessibility tree, which is also what UI tests find and click. | All UI tests |

---

## 2. Part ii: multi-level navigation

```
NavHost (start = home_graph)            bottom NavigationBar switches graphs
├── home_graph
│   └── home ............................................. L1
├── shop_graph
│   ├── shop  (categories) ............................... L1
│   ├── shop/{categoryId}  (items) ....................... L2
│   ├── item/{itemId}  (detail, rating, add to cart) ..... L3
│   └── edit/{itemId}?name={name}  → returns result ...... L4
├── cart_graph
│   ├── cart  (+/−, total, pie chart, checkout dialog) ... L1
│   └── order/{orderId} .................................. L2
└── learn_graph
    ├── learn ............................................ L1
    ├── terms → term/{name} .............................. L2 → L3
    ├── components ....................................... L2
    └── custom_views?level={level} ....................... L2 or L3
```

* **Breadcrumb:** every screen shows a `LevelHeader` such as "Level 3 · Shop › Bakery › Sourdough", so you can always see how deep you are. The top bar shows a back arrow (`navigateUp()`) everywhere except the tab roots.
* **One back stack per tab:** tabs switch with `popUpTo(start){ saveState = true }`, `launchSingleTop`, `restoreState = true`. The UI test leaves the Shop tab at level 4, opens Learn, comes back, and finds level 4 again.
* **Back-stack control:** after checkout, `navigate(order/1001) { popUpTo("cart") }` means Back returns to the (now empty) cart rather than to a stale state.

| L1 Categories | L2 Items | L3 Item | L4 Edit |
|---|---|---|---|
| ![](docs/screenshots/03_shop_L1_categories.png) | ![](docs/screenshots/04_shop_L2_bakery.png) | ![](docs/screenshots/05_shop_L3_item.png) | ![](docs/screenshots/06_shop_L4_edit.png) |

| Learn › Terminology (L2) | Term detail (L3) |
|---|---|
| ![](docs/screenshots/07_learn_L2_terminology.png) | ![](docs/screenshots/08_learn_L3_term.png) |

---

## 3. Part iii: common components and custom views

### 3.1 Components used

| Group | Components |
|---|---|
| Structure | `Scaffold`, `TopAppBar`, `NavigationBar` + `NavigationBarItem`, `BadgedBox`/`Badge`, `Surface`, `Card`, `ElevatedCard`, `ListItem`, `HorizontalDivider`, `LazyColumn`, `FlowRow` |
| Input | `Button`, `OutlinedButton`, `TextButton`, `FilledTonalIconButton`, `IconButton`, `FloatingActionButton`, `OutlinedTextField` (label, error, supporting text), `Checkbox`, `Switch`, `RadioButton` (+ `selectable` row), `FilterChip`, `Slider` |
| Feedback | `LinearProgressIndicator`, `CircularProgressIndicator` (determinate and indeterminate), `AlertDialog`, `Snackbar` (`SnackbarHost`), `DropdownMenu` |

The gallery shows a live summary line, so every interaction is visible. The UI test changes each control and checks the line:
`checkbox=true switch=true size=Large slider=75 chips=[Organic] menu=Favourite fab=2 text="Hi"`.

| Gallery after interactions | Dropdown menu | AlertDialog |
|---|---|---|
| ![](docs/screenshots/19_components_after.png) | ![](docs/screenshots/18_dropdown_open.png) | ![](docs/screenshots/20_alert_dialog.png) |

### 3.2 Custom views

| | `RatingBar` (custom **composable**) | `PieChartView` (custom **classic View**) |
|---|---|---|
| Built with | `Canvas { drawPath(star) }` for each star | `class PieChartView : View` with `onDraw` → `canvas.drawArc` |
| In the layout | Placed directly like any composable | Wrapped by `AndroidView(factory = { PieChartView(it) }, update = { it.setSlices(…) })` |
| State | Hoisted: `rating` in, `onRatingChange` out. Read-only when the callback is `null` | `update` runs on recomposition → `setSlices` → `invalidate()` |
| Used on | Item detail (editable), item list (small, read-only), Custom views demo | Cart (share of the bill per item), Custom views demo (3 sliders) |
| Accessibility / tests | Each star has `contentDescription "Star i of 5"` and `testTag star_i` | `testTag pie_chart` |

| Rating set on detail | Pie chart in cart | Custom views demo |
|---|---|---|
| ![](docs/screenshots/16_rating_set.png) | ![](docs/screenshots/13_cart_with_pie.png) | ![](docs/screenshots/21_custom_views.png) |

---

## 4. Part iv: passing data between views and keeping it updated

The app uses four techniques, each for the job it suits best:

| # | Technique | Direction | Example in the app |
|---|---|---|---|
| 1 | **Navigation arguments** (typed `navArgument`, `IntType`/`StringType`) | forward | `shop/bakery` → `categoryId`; `item/8` → `itemId`; `order/1001` → `orderId`; `edit/8?name=Sourdough` (optional, URL-encoded) |
| 2 | **Result back to the previous screen** via `previousBackStackEntry.savedStateHandle` | backward | Edit (L4) sets `edited_name` and pops. Detail (L3) collects it with `getStateFlow`, applies `vm.renameItem`, clears the key and shows a snackbar |
| 3 | **Shared ViewModel + StateFlow** (single source of truth) | everywhere | Cart count updates the bottom-bar badge, Home card, item list "in cart: n" and detail at the same moment. Rating and renamed items show on every screen. `placeOrder()` clears the cart everywhere |
| 4 | **State hoisting with parameters and callbacks** | parent ↔ child | `HomeScreen(userName, onNameChange)`, `RatingBar(rating, onRatingChange)`, `CartScreen(state, onPlus, onMinus, onCheckout)` |

Why the data stays correct:

* `ShopState` is **immutable**. Every change uses `_state.update { it.copy(…) }`, so Compose receives a new object and recomposes. A unit test checks that an old snapshot is never mutated.
* Screens never hold their own copy of shared data. They read `state` (`collectAsStateWithLifecycle`) and send events up.
* Derived values (`cartLines`, `cartCount`, `cartTotal`) are computed from the state, so they cannot drift out of sync.
* The ViewModel is scoped to the Activity, so it survives rotation.

| Typing a new name (L4) | Detail after the result (L3) | List after the rename (L2) |
|---|---|---|
| ![](docs/screenshots/09_edit_typing.png) | ![](docs/screenshots/10_detail_after_result.png) | ![](docs/screenshots/11_list_after_rename.png) |

| Item list shows cart counts | Checkout dialog | Order (id passed as argument) |
|---|---|---|
| ![](docs/screenshots/12_list_shows_cart_counts.png) | ![](docs/screenshots/14_checkout_dialog.png) | ![](docs/screenshots/15_order_confirmation.png) |

---

## 5. Project structure

```
app/src/main/java/com/example/jetpackshop/
├── MainActivity.kt                  setContent { Theme { ShopApp() } }
├── ShopViewModel.kt                 shared state + events
├── data/ShopData.kt                 immutable models, catalog, ₹ formatting
└── ui/
    ├── theme/Theme.kt               Material 3 light/dark color schemes
    ├── navigation/AppNavigation.kt  Scaffold, bottom bar, NavHost, nested graphs, args, result
    ├── components/CustomViews.kt    RatingBar, PieChartView + PieChart, LevelHeader
    └── screens/                     Home, Shop (4 levels), Cart, Learn (terms, gallery, custom views)
app/src/test/…/ShopViewModelTest.kt  JVM tests
app/src/androidTest/…/ShopUiTest.kt  Compose UI tests on the emulator
```

Stack: Kotlin 1.9.24, Compose BOM 2024.06.00 (Material 3), Navigation Compose 2.7.7, Lifecycle 2.7.0, AGP 8.5.2, minSdk 24, targetSdk 34.

---

## 6. Tests and results

GitHub Actions (`.github/workflows/ci.yml`) runs the unit tests, builds the APK, starts an Android 10 (API 29) Pixel 6 emulator and runs the UI tests. Screenshots and logs are pushed to the `results` branch, and the APK goes to the `latest` release.

**JVM unit tests: `ShopViewModelTest`, 6/6 passed**

| Test | Checks |
|---|---|
| startsWithCatalogAndEmptyCart | 3 categories, 9 items, empty cart |
| addAndRemoveUpdateCountAndTotal | counts, totals (`₹320.00`), line removed at 0 |
| ratingIsClampedAndVisibleEverywhere | rating 0..5 visible in lists |
| renameFlowsIntoCartLines | trimmed name also in cart lines |
| placeOrderClearsCartAndKeepsOrder | ids 1001, 1002; cart cleared; order total |
| stateIsImmutableSnapshots | old snapshot unchanged after an update |

**Compose UI tests on the emulator: `ShopUiTest`, 6/6 passed (29 s)**

| Test | Measured outcome |
|---|---|
| t1 default template | "Hello Android!", "Clicked 3 times", typed "Priya" → "Hello Priya!" and "Hi Priya, your cart" |
| t2 four-level navigation | Breadcrumbs L1→L4, tab switch restores L4, Up walks back 4→1, Learn L2→L3 |
| t3 result passing | L4 returned "Butter croissant", shown on L3 and in the L2 list |
| t4 shared cart | Badge 2→3→4, Home "Items in your cart: 3", total ₹176.00 → ₹272.00 → ₹192.00, order #1001, Back → empty cart |
| t5 custom rating | Star 4 → "Rating: 4/5", kept after leaving and reopening |
| t6 components + custom views | Summary line matches every control; RatingBar 5/5; pie shares 50 % / 0 % / 50 % |

## 7. How to run

* **Android Studio:** open the repository folder and run the `app` configuration. Previews are in `HomeScreen.kt`.
* **Command line:** `./gradlew testDebugUnitTest` (JVM) and `./gradlew connectedDebugAndroidTest` (with an emulator or device).
* **Install without building:** download `JetpackShop.apk` from the repository's *Releases › latest*.
