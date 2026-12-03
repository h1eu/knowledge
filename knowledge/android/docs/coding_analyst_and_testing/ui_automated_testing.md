---
id: android.testing.ui_automated_testing
title: UI & Automated Testing
summary: UI & Automated Testing là tập hợp các lớp kiểm thử tự động xác minh hành vi hiển thị, tương tác người dùng, bố cục pixel và luồng đầu-cuối (end-to-end) của ứng dụng Android trên JVM hoặc thiết bị thật. Bài trình bày từ kiểm thử thành phần UI bằng Compose Test và Espresso, chạy nhanh trên JVM với Robolectric, tổ chức code bằng Robot Pattern và Hilt, kiểm tra sai lệch giao diện bằng Roborazzi, đến tự động hóa xuyên ứng dụng với UI Automator, Maestro và vận hành ổn định trên CI.
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 28 phút
tags: [android, session-10, testing, ui-test, compose-ui-test, espresso, robolectric, screenshot-testing, uiautomator, maestro]
prerequisites: [android.testing.unit_testing, android.jetpack_compose.compose_overview, android.design_pattern.di.hilt]
related: [android.coding_analyst.overview, android.testing.debugging, android.testing.lint, android.testing.fit_bug_optimization, android.jetpack_compose.side_effects.launched_effect, android.jetpack_compose.state.remember_saveable, android.jetpack_compose.modifier.order, android.cicd.github_ci]
learning_outcomes:
  - Phân biệt được bốn lớp kiểm thử giao diện và tự động hóa (UI Component, Screenshot, E2E Black-box, Performance) để chọn đúng tầng test.
  - Triển khai được Compose UI test (API v2, semantics tree, mainClock) và Espresso test cho View, chạy linh hoạt trên thiết bị hoặc JVM với Robolectric.
  - Thiết kế được bộ UI test dễ bảo trì bằng Robot Pattern kết hợp thay thế dependency qua Hilt trong môi trường test.
  - Triển khai được Screenshot Testing với Roborazzi và E2E Automation với UI Automator và Maestro cho các luồng hệ thống và nghiệp vụ trọng yếu.
  - Áp dụng được Android Test Orchestrator, Gradle Managed Devices và nguyên tắc chống flaky test để chạy kiểm thử tự động ổn định trên CI.
knowledge_gap: >
  Khi thiếu chiến lược UI & Automated Testing bài bản, nhóm phát triển thường gặp ba hệ quả: lỗi nối dây UI (nút bị che, callback không gắn, vỡ layout ở Dark Mode hoặc chữ cỡ lớn) lọt ra production dù unit test xanh 100%; bộ UI test dùng Thread.sleep chạy chậm và đỏ ngẫu nhiên trên CI khiến mọi người tắt hoặc bỏ qua; hoặc code test sao chép selector khắp nơi nên chỉ cần đổi một chữ trên màn hình là hàng chục file test gãy theo.
---

# UI & Automated Testing

## Vấn đề cần giải quyết

Trong [10.2.1 Unit Testing](unit_testing.md), chúng ta đã khóa chặt logic của ViewModel, Repository và tầng mạng trên JVM. Tuy nhiên, một ứng dụng có mọi unit test đều xanh vẫn có thể hỏng ngay trước mắt người dùng ở **lớp giao diện và tích hợp hệ thống**:

- Nút xác nhận bị thanh điều hướng che khuất trên màn hình nhỏ, hoặc đổi thứ tự `Modifier` làm vùng bấm mất tác dụng.
- Người dùng bật **Dark Mode** hoặc tăng cỡ chữ hệ thống lên 150%, làm chữ bị cắt xén hoặc tràn khỏi thẻ.
- `ViewModel` phát đúng state `RequiresLocationPermission`, nhưng `Activity` quên gọi launcher xin quyền, hoặc không xử lý được hộp thoại hệ thống của Android.
- Chạy hết unit test xong, QA vẫn phải bấm tay lại 20 bước đăng nhập → cấp quyền → tạo dữ liệu trước mỗi đợt phát hành vì không có luồng tự động đầu-cuối (end-to-end).

Nếu giải quyết tất cả bằng cách đẩy hết lên emulator với các lệnh `Thread.sleep(2000)` rải rác và gõ `onNodeWithTag(...)` trực tiếp trong từng hàm `@Test`, đội ngũ sẽ rơi vào bẫy **bộ test chậm, mong manh (flaky) và khó sửa**. Bài toán cần giải quyết là: **kiểm chứng tự động toàn bộ bề mặt giao diện và tương tác đầu-cuối với tốc độ nhanh nhất có thể, độ ổn định cao trên CI và cấu trúc code dễ bảo trì khi UI thay đổi**.

## Sau khi học xong

- Phân biệt được bốn lớp kiểm thử giao diện và tự động hóa (UI Component, Screenshot, E2E Black-box, Performance) để chọn đúng tầng test.
- Triển khai được Compose UI test (API v2, semantics tree, mainClock) và Espresso test cho View, chạy linh hoạt trên thiết bị hoặc JVM với Robolectric.
- Thiết kế được bộ UI test dễ bảo trì bằng Robot Pattern kết hợp thay thế dependency qua Hilt trong môi trường test.
- Triển khai được Screenshot Testing với Roborazzi và E2E Automation với UI Automator và Maestro cho các luồng hệ thống và nghiệp vụ trọng yếu.
- Áp dụng được Android Test Orchestrator, Gradle Managed Devices và nguyên tắc chống flaky test để chạy kiểm thử tự động ổn định trên CI.

## UI & Automated Testing là gì?

**UI & Automated Testing** là tập hợp các kỹ thuật và công cụ kiểm thử tự động ở tầng giao diện người dùng và tích hợp hệ thống, dùng mã nguồn hoặc kịch bản mô phỏng thao tác thật (chạm, vuốt, nhập liệu, cấp quyền) để xác minh cây giao diện, trạng thái hiển thị, bố cục điểm ảnh (pixel) và luồng nghiệp vụ đầu-cuối của ứng dụng.

Mental model: hãy hình dung bộ kiểm thử tự động như **chuỗi chốt kiểm tra ở mặt ngoài ngôi nhà**, đi từ kiểm tra từng cánh cửa rời (UI Component Test trên JVM), chụp ảnh đối chiếu nước sơn và khe hở (Screenshot Test), đến đi thử từ cổng vào tới phòng khách có bật công tắc hệ thống (E2E Automation trên thiết bị). Chốt càng gần ngoài cửa thật thì càng bắt được lỗi tích hợp thật, nhưng càng tốn thời gian; vì vậy luôn đặt phần lớn kiểm chứng ở chốt nhẹ trên JVM và chỉ đẩy các luồng sống còn lên thiết bị thật.

## Cách hoạt động

### Bản đồ 4 lớp Automated Testing trên Android

Không có một công cụ duy nhất làm tốt mọi việc. Kiểm thử tự động phía trên tầng Unit Test chia thành 4 lớp rõ rệt:

| Lớp kiểm thử | Phạm vi kiểm tra | Nơi chạy | Tốc độ | Công cụ tiêu biểu |
|---|---|---|---|---|
| **1. UI Component / Screen Test** (White-box) | Hành vi nút bấm, nhập liệu, state UI, điều hướng một màn hình | JVM (Robolectric) hoặc Thiết bị (`src/androidTest`) | Nhanh (ms–vài giây) | Compose UI Test, Espresso |
| **2. Screenshot / Visual Test** | Sai lệch bố cục, màu Dark Mode, cắt chữ khi phóng to font, RTL | JVM (nên ưu tiên) | Rất nhanh (~100 ms/ảnh) | Roborazzi, Paparazzi, Compose Preview Screenshot |
| **3. E2E / Black-box Automation** | Luồng nhiều màn hình, hộp thoại xin quyền OS, notification, app ngoài | Thiết bị / Emulator | Chậm (chục giây–phút) | UI Automator, Maestro (hoặc Appium) |
| **4. Performance & Startup Test** | Thời gian khởi động lạnh, tỷ lệ giật khung hình (jank) | Thiết bị thật (Release/Benchmark) | Chậm | Macrobenchmark (học ở [10.4 Fit / Bug Optimization](fit_bug_optimization.md)) |

Quy tắc chọn tầng test tuân theo nguyên tắc **chọn lớp nhẹ nhất trả lời được câu hỏi của bạn**:

```mermaid
flowchart TD
    Q["Cần kiểm chứng tự động ở tầng UI"] --> A{"Lỗi nằm ở bố cục hay điểm ảnh?<br/>Dark mode, font lớn, tràn chữ"}
    A -->|"Có"| S["Lớp 2: Screenshot Test (Roborazzi trên JVM)"]
    A -->|"Không"| B{"Cần tương tác ngoài app?<br/>Hộp thoại quyền, thông báo, app khác"}
    B -->|"Có"| E["Lớp 3: E2E (UI Automator hoặc Maestro)"]
    B -->|"Không"| C{"Cần đo tốc độ mở app hay giật frame?"}
    C -->|"Có"| P["Lớp 4: Macrobenchmark (10.4)"]
    C -->|"Không"| D{"Cần tính năng thiết bị thật?<br/>WebView, Camera, Biometric"}
    D -->|"Không"| R["Lớp 1 trên JVM: Compose Test / Espresso + Robolectric"]
    D -->|"Có"| I["Lớp 1 trên thiết bị: Instrumented Test + Orchestrator / GMD"]
```

### Cấu hình Gradle và bộ thư viện

Để triển khai đầy đủ từ Compose/Espresso trên JVM đến Screenshot, UI Automator và Gradle Managed Devices, ta khai báo dependency đúng source set (`testImplementation` chạy trên JVM, `androidTestImplementation` chạy trên thiết bị) và cấu hình `testOptions`:

```kotlin
// app/build.gradle.kts
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    // Plugin sinh task recordRoborazziDebug / verifyRoborazziDebug cho Screenshot Testing
    id("io.github.takahirom.roborazzi") version "1.59.0"
}

android {
    defaultConfig {
        // Runner mặc định; nếu dùng Hilt cho androidTest thì thay bằng custom HiltTestRunner
        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
        // Bật Android Test Orchestrator để cô lập dữ liệu giữa từng @Test trên thiết bị
        testInstrumentationRunnerArguments["clearPackageData"] = "true"
    }

    testOptions {
        // Cho phép Robolectric đọc XML, string, drawable và manifest thật của app trong src/test
        unitTests.isIncludeAndroidResources = true
        // Tắt animation hệ thống trên emulator/thiết bị khi chạy androidTest để chống flaky
        animationsDisabled = true
        // Dùng Orchestrator tách mỗi hàm @Test thành một lần chạy Instrumentation riêng
        execution = "ANDROIDX_TEST_ORCHESTRATOR"

        // Khai báo thiết bị ảo chuẩn hóa cho Gradle Managed Devices (chạy thống nhất trên dev & CI)
        managedDevices {
            localDevices {
                create("pixel6Api34") {
                    device = "Pixel 6"
                    apiLevel = 34
                    // aosp-atd (Automated Test Device): image nhẹ, không app thừa, khởi động nhanh trên CI
                    systemImageSource = "aosp-atd"
                }
            }
        }
    }
}

dependencies {
    val composeBom = platform("androidx.compose:compose-bom:2026.09.00")

    // --- 1. Chạy UI Component Test & Screenshot Test trên JVM (src/test) ---
    testImplementation("junit:junit:4.13.2")
    testImplementation("com.google.truth:truth:1.4.5")
    testImplementation("androidx.test.ext:junit:1.3.0")
    testImplementation("org.robolectric:robolectric:4.17")
    testImplementation(composeBom)
    testImplementation("androidx.compose.ui:ui-test-junit4")
    testImplementation("androidx.test.espresso:espresso-core:3.7.0")
    // Roborazzi: chụp ảnh Compose/View qua Robolectric Native Graphics (RNG) trên JVM
    testImplementation("io.github.takahirom.roborazzi:roborazzi:1.59.0")
    testImplementation("io.github.takahirom.roborazzi:roborazzi-compose:1.59.0")
    testImplementation("io.github.takahirom.roborazzi:roborazzi-junit-rule:1.59.0")

    // --- 2. Chạy Instrumented Test & UI Automator trên thiết bị/GMD (src/androidTest) ---
    androidTestImplementation("androidx.test.ext:junit:1.3.0")
    androidTestImplementation("androidx.test:runner:1.7.0")
    androidTestImplementation("androidx.test:rules:1.7.0")
    androidTestImplementation("androidx.test.espresso:espresso-core:3.7.0")
    androidTestImplementation("androidx.test.espresso:espresso-intents:3.7.0")
    androidTestImplementation(composeBom)
    androidTestImplementation("androidx.compose.ui:ui-test-junit4")
    androidTestImplementation("androidx.test.uiautomator:uiautomator:2.3.0")
    androidTestUtil("androidx.test:orchestrator:1.6.1")

    // Activity rỗng để createComposeRule() gắn Composable khi test cô lập
    debugImplementation("androidx.compose.ui:ui-test-manifest")
}
```

> [!NOTE]
> Nếu dự án dùng **Hilt**, thêm `hilt-android-testing` cho cả `testImplementation` và `androidTestImplementation`, đồng thời khai báo custom `AndroidJUnitRunner` tạo `HiltTestApplication` (chi tiết ở mục Robot Pattern và Hilt DI bên dưới). Khi `execution = "ANDROIDX_TEST_ORCHESTRATOR"` được bật, câu lệnh chạy local vẫn là `./gradlew testDebugUnitTest`, còn chạy trên thiết bị là `./gradlew connectedDebugAndroidTest` hoặc GMD `./gradlew pixel6Api34DebugAndroidTest`.

### Compose UI Test: Semantics Tree, API v2 và `mainClock`

Jetpack Compose không vẽ cây `View` truyền thống nên Espresso (`onView`) không nhìn thấy nút hay chữ bên trong một `@Composable`. Thay vào đó, Compose duy trì song song với cây bố cục một cấu trúc gọi là **Semantics Tree (Cây ngữ nghĩa)**. Mỗi phần tử UI có tương tác hoặc ý nghĩa ngữ nghĩa (`Text`, `Button`, `Modifier.clickable`, `Modifier.testTag`) sẽ gắn một `SemanticsNode` chứa vai trò (`Role.Button`), chuỗi hiển thị, trạng thái `enabled`, `focused`, và các hành động (`onClick`). Cả trình đọc màn hình TalkBack lẫn bộ Compose UI Test đều làm việc trực tiếp trên cây này.

**Merged Tree và Unmerged Tree.** Theo mặc định, một thành phần tương tác như `Button` hoặc `Row(Modifier.clickable { ... })` sẽ **gộp (merge)** các node ngữ nghĩa con vào node cha để TalkBack đọc cả nút thành một câu thay vì đọc rời từng mảnh. Khi finder của test tìm trên cây đã gộp, `testTag` gắn lên `Text` con có thể bị ẩn bên trong node cha:

```kotlin
// Trong UI: Row clickable gộp semantics của các Text con
Row(modifier = Modifier.clickable { onSelectFlight(flight) }) {
    Text(flight.route)
    Text(flight.priceText, modifier = Modifier.testTag("flight_price"))
}

// Trong Test: tìm trên cây đã gộp sẽ báo lỗi không thấy node "flight_price"
composeTestRule.onNodeWithTag("flight_price", useUnmergedTree = true)
    .assertTextEquals("1.450.000 đ")
```

Khi viết test không tìm thấy node dù chắc chắn đã gắn tag, hãy in toàn bộ cây ra Logcat bằng `composeTestRule.onRoot(useUnmergedTree = true).printToLog("UI_TREE")` để soi cấu trúc thực tế.

**Rule API v2 và bộ ba Finder – Action – Assertion.**

- **Rule:** Dùng `createComposeRule()` (tạo Activity rỗng và gọi `setContent { ... }` cho test cô lập một màn hình) hoặc `createAndroidComposeRule<MainActivity>()` (khi cần khởi chạy Activity thật, đọc string resource `composeTestRule.activity.getString(...)`). Từ Compose UI 1.11, dùng package **`androidx.compose.ui.test.junit4.v2`**: bản v2 chạy coroutine của composition trên `StandardTestDispatcher` (tất định giống `runTest`) thay cho `UnconfinedTestDispatcher` của bản v1 đã deprecated.
- **Finder:** `onNodeWithText("...")`, `onNodeWithContentDescription("...")`, `onNodeWithTag("...")`, `onNode(hasTestTag("...") and hasClickAction())`, `onAllNodesWithTag("...")`. Ưu tiên tìm theo text hoặc content description (giống cách người dùng nhìn và nghe app), chỉ dùng `Modifier.testTag` khi phần tử không có text ổn định (ô nhập liệu, item danh sách, icon trang trí có trạng thái).
- **Action:** `performClick()`, `performTextInput("...")`, `performTextReplacement("...")`, `performImeAction()`, `performScrollTo()`, `performScrollToNode(matcher)` (cho `LazyColumn`/`LazyRow`), `performTouchInput { swipeLeft() }`.
- **Assertion:** `assertIsDisplayed()`, `assertExists()`, `assertDoesNotExist()`, `assertTextEquals(...)`, `assertTextContains(...)`, `assertIsEnabled()`, `assertIsNotEnabled()`, `assertCountEquals(n)`.

**Đồng bộ tự động và `mainClock`.** Trước mọi action và assertion, Compose Test tự động gọi `waitForIdle()` để đợi hết recomposition, layout và animation đang chạy. Tuy nhiên, nếu trong `LaunchedEffect` có `delay(...)`, `mainClock.autoAdvance = true` (mặc định) **không tự nhảy qua `delay`** như `runTest`. Bạn phải điều khiển đồng hồ ảo bằng `mainClock`:

- `mainClock.advanceTimeBy(milliseconds)`: tiến đồng hồ ảo, kích hoạt lần lượt các `delay` và các frame recomposition trong khoảng thời gian đó.
- `mainClock.advanceTimeByFrame()`: tiến đúng 1 frame (hữu ích khi đặt `mainClock.autoAdvance = false` để kiểm tra trạng thái ở giữa một animation).
- `waitUntil(timeoutMillis = 3_000) { ... }` hoặc `waitUntilExactlyOneExists(matcher)`: dùng khi phải đợi công việc nằm ngoài sự kiểm soát của `mainClock` (như thread nền ở instrumented test). Tuyệt đối không dùng `Thread.sleep`.

#### Ví dụ: đếm ngược "Gửi lại mã" bằng `mainClock`

**Bài toán:** `ResendCodeButton` ở [LaunchedEffect](../jetpack_compose_ui/side_effects/launched_effect.md) dùng `LaunchedEffect(attempt)` với vòng lặp `delay(1_000)` để khóa nút 60 giây; khi người dùng bấm "Gửi lại mã", `attempt` tăng và bộ đếm chạy lại từ 60. Test cần chứng minh luồng này hoàn toàn tất định mà không phải chờ 60 giây thật.

**Luồng chạy:**

1. `composeTestRule.setContent` render `ResendCodeButton`; `LaunchedEffect` khởi động vòng đếm ngược từ 60.
2. Kiểm tra trạng thái ban đầu: nút hiển thị `"Gửi lại mã sau 60 giây"` và ở trạng thái vô hiệu (`assertIsNotEnabled()`).
3. Gọi `mainClock.advanceTimeBy(30_000)`: 30 lần `delay(1_000)` trôi qua trong vài mili giây, nút vẫn bị khóa.
4. Gọi `mainClock.advanceTimeBy(30_100)` (dư 100 ms để vượt qua frame khởi đầu và kích hoạt frame recompose cuối): nút đổi thành `"Gửi lại mã"`, được bật (`assertIsEnabled()`) và nhận sự kiện `performClick()`.
5. Callback `onResend` tăng `resendCount = 1`, `attempt` đổi giá trị làm `LaunchedEffect` chạy lại từ đầu và khóa nút về `"Gửi lại mã sau 60 giây"`.

```mermaid
sequenceDiagram
    participant T as ResendCodeButtonTest
    participant C as mainClock
    participant UI as ResendCodeButton
    T->>UI: (1) setContent, đếm từ 60
    T->>UI: (2) assertIsNotEnabled
    T->>C: (3) advanceTimeBy(30_000)
    C->>UI: 30 lần delay xong, vẫn tắt
    T->>C: (4) advanceTimeBy(30_100)
    T->>UI: assertIsEnabled, performClick
    UI->>UI: (5) attempt tăng, effect chạy lại
    T->>UI: assertIsNotEnabled
```

**Code:**

```kotlin
// ResendCodeButtonTest.kt (src/androidTest hoặc src/test khi chạy với Robolectric)
import androidx.compose.ui.test.assertIsEnabled
import androidx.compose.ui.test.assertIsNotEnabled
import androidx.compose.ui.test.junit4.v2.createComposeRule   // API v2: dùng StandardTestDispatcher
import androidx.compose.ui.test.onNodeWithText
import androidx.compose.ui.test.performClick
import com.google.common.truth.Truth.assertThat
import org.junit.Rule
import org.junit.Test

class ResendCodeButtonTest {

    @get:Rule
    val composeTestRule = createComposeRule()

    @Test
    fun button_unlocksAfterSixtySeconds_andRestartsAfterResend() {
        var resendCount = 0
        composeTestRule.setContent {
            ResendCodeButton(onResend = { resendCount++ })                                 // (1)
        }

        composeTestRule.onNodeWithText("Gửi lại mã sau 60 giây").assertIsNotEnabled()       // (2)

        composeTestRule.mainClock.advanceTimeBy(30_000)                                     // (3)
        composeTestRule.onNodeWithText("Gửi lại mã sau", substring = true).assertIsNotEnabled()

        composeTestRule.mainClock.advanceTimeBy(30_100)                                     // (4)
        composeTestRule.onNodeWithText("Gửi lại mã").assertIsEnabled().performClick()
        assertThat(resendCount).isEqualTo(1)

        composeTestRule.onNodeWithText("Gửi lại mã sau 60 giây").assertIsNotEnabled()       // (5)
    }
}
```

**Kết quả:** toàn bộ chu kỳ 60 giây chạy xong trong khoảng 1 giây. Lưu ý `onNodeWithText` mặc định khớp chính xác toàn chuỗi (`substring = false`), nên bước (4) tìm `"Gửi lại mã"` sẽ không bị nhầm với `"Gửi lại mã sau 1 giây"`. Nếu trong production code ai đó sửa key của `LaunchedEffect` thành `Unit`, bước (5) sẽ đỏ ngay vì đồng hồ không đếm lại.

### Espresso cho View / XML và cơ chế đồng bộ

Với màn hình xây dựng bằng View/XML (hoặc màn hình kết hợp `AndroidView`), **Espresso** thao tác trực tiếp trên cây `View` theo công thức cố định: **`onView(ViewMatcher).perform(ViewAction).check(ViewAssertion)`**.

- **Khởi chạy màn hình:** `ActivityScenarioRule(MyActivity::class.java)` tự mở Activity trước mỗi `@Test` và đóng sạch sau khi test xong, hoặc dùng `ActivityScenario.launch(...)` khi cần truyền `Intent` đặc biệt.
- **ViewMatcher:** `withId(R.id.x)`, `withText("...")`, `isDisplayed()`, `allOf(withId(R.id.title), isDisplayed())`.
- **ViewAction:** `click()`, `typeText("...")` (gõ từng phím qua bàn phím ảo), `replaceText("...")` (gán thẳng text — nhanh hơn và hỗ trợ tiếng Việt có dấu tốt hơn `typeText`), `closeSoftKeyboard()`, `scrollTo()`.
- **ViewAssertion:** `matches(withText("..."))`, `matches(hasErrorText("..."))`, `matches(isDisplayed())`, `doesNotExist()`.

**Cơ chế đồng bộ của Espresso và `IdlingResource`.** Trước mỗi `perform` và `check`, Espresso kiểm tra hàng đợi `MessageQueue` của **Main Looper** và các `AsyncTask` cũ; nó chỉ chạy bước tiếp theo khi main thread đã rảnh và không có UI event đang chờ. Tuy nhiên, Espresso **không biết** đến coroutine chạy trên `Dispatchers.IO` hay thread pool của OkHttp. Để tránh việc test chạy trước khi dữ liệu về:

1. **Cách tốt nhất:** trong môi trường UI test, thay Repository/DataSource bằng **Fake** trả dữ liệu ngay qua DI (xem mục Hilt DI bên dưới), khi đó mọi thứ nằm trong luồng đồng bộ và bạn không cần chờ.
2. **Khi buộc phải chạy network/background thật (E2E trắng hộp):** đăng ký một `IdlingResource` (ví dụ `CountingIdlingResource` tăng biến đếm trước khi gọi mạng và giảm khi xong) để Espresso biết đang bận và tự chờ đến khi bộ đếm về 0. Nhược điểm của `IdlingResource` là làm code production phải gánh thêm code phục vụ test, nên hạn chế tối đa.

#### Ví dụ: form đổi mật khẩu báo lỗi khi hai ô không khớp

**Bài toán:** màn hình đổi mật khẩu dùng XML/View phải gán thông báo lỗi `"Mật khẩu không khớp"` lên `EditText` xác nhận khi người dùng nhập hai mật khẩu khác nhau và bấm nút `"Lưu"`.

**Luồng chạy:**

1. `ActivityScenarioRule` khởi chạy `ChangePasswordActivity` ở trạng thái `RESUMED`.
2. Espresso gõ mật khẩu mới vào `new_password`, gõ mật khẩu khác vào `confirm_password` rồi đóng bàn phím ảo để nút `"Lưu"` không bị che.
3. Espresso bấm `save_button`; listener trong Activity so sánh hai chuỗi và gọi `confirmField.error = "Mật khẩu không khớp"`.
4. Espresso đợi Main Looper xử lý xong thao tác vẽ lỗi rồi kiểm tra `hasErrorText("Mật khẩu không khớp")`.

```mermaid
sequenceDiagram
    participant T as ChangePasswordActivityTest
    participant E as Espresso (Main Looper Sync)
    participant A as ChangePasswordActivity
    T->>A: (1) ActivityScenarioRule mở Activity
    T->>E: (2) replaceText hai ô + closeSoftKeyboard
    E->>A: Chờ main thread rảnh, điền text
    T->>E: (3) onView(save_button).perform(click)
    E->>A: Thực hiện click, Activity gán EditText.error
    T->>E: (4) check(matches(hasErrorText))
    E->>T: Khẳng định lỗi hiển thị đúng
```

**Code:**

```kotlin
// ChangePasswordActivityTest.kt (src/androidTest, hoặc src/test khi chạy với Robolectric)
import androidx.test.espresso.Espresso.onView
import androidx.test.espresso.action.ViewActions.click
import androidx.test.espresso.action.ViewActions.closeSoftKeyboard
import androidx.test.espresso.action.ViewActions.replaceText
import androidx.test.espresso.assertion.ViewAssertions.matches
import androidx.test.espresso.matcher.ViewMatchers.hasErrorText
import androidx.test.espresso.matcher.ViewMatchers.withId
import androidx.test.ext.junit.rules.ActivityScenarioRule
import androidx.test.ext.junit.runners.AndroidJUnit4
import org.junit.Rule
import org.junit.Test
import org.junit.runner.RunWith

@RunWith(AndroidJUnit4::class)
class ChangePasswordActivityTest {

    @get:Rule
    val activityRule = ActivityScenarioRule(ChangePasswordActivity::class.java)                 // (1)

    @Test
    fun mismatchedPasswords_showErrorOnConfirmField() {
        onView(withId(R.id.new_password)).perform(replaceText("Matkhau@2026"))                   // (2)
        onView(withId(R.id.confirm_password))
            .perform(replaceText("Matkhau@2025"), closeSoftKeyboard())

        onView(withId(R.id.save_button)).perform(click())                                        // (3)

        onView(withId(R.id.confirm_password))
            .check(matches(hasErrorText("Mật khẩu không khớp")))                                 // (4)
    }
}
```

**Kết quả:** đặt file trong `src/androidTest` và chạy `./gradlew connectedDebugAndroidTest` để kiểm chứng trên thiết bị/emulator, hoặc đặt trong `src/test` (có `isIncludeAndroidResources = true`) để Robolectric chạy thẳng trên JVM trong vài giây.

### Chạy UI Test trên JVM với Robolectric

Nếu bạn đặt mọi test Compose và Espresso vào `src/androidTest`, mỗi lần chạy phải đóng gói APK, đẩy sang emulator và khởi động process Android — mất hàng phút cho vài chục test. **Robolectric** giải quyết nút thắt này bằng cách cung cấp một bản mô phỏng Android framework viết bằng Java/Kotlin (gọi là **Shadow**) chạy ngay trong JVM, kèm bộ **Robolectric Native Graphics (RNG)** render thật bằng Skia (cùng engine đồ họa với Android).

Điểm mạnh nhất là **tính di động của API AndroidX Test**: cùng một test viết bằng `@RunWith(AndroidJUnit4::class)`, `createComposeRule()`, `onView(...)`, `ActivityScenario` có thể đặt trong `src/test` để chạy trên JVM qua Robolectric, hoặc đặt trong `src/androidTest` để chạy trên máy thật mà gần như không phải đổi code. Bạn có thể cấu hình giả lập cấu hình thiết bị ngay trên đầu class hoặc hàm test:

```kotlin
@RunWith(AndroidJUnit4::class)
@Config(sdk = [34], qualifiers = "w360dp-h640dp-xxhdpi-night")
class SmallScreenDarkModeTest { /* ... */ }
```

Tuy vậy, Robolectric chỉ là bản mô phỏng. Bảng dưới đây phân định rạch ròi khi nào Robolectric là đủ và khi nào bắt buộc phải lên thiết bị thật:

| Tình huống kiểm thử | Robolectric (JVM) | Thiết bị thật / Emulator |
|---|---|---|
| Logic tương tác màn hình (bấm nút, nhập form, hiện dialog, lỗi validation) | **Ưu tiên dùng** (nhanh gấp 10–20 lần) | Chỉ chạy ở luồng E2E đại diện |
| Navigation trong cùng app, back stack, `rememberSaveable` qua recreation | **Đủ dùng** (`activityRule.scenario.recreate()`) | Dùng khi có native transition phức tạp |
| `WebView`, phát video ExoPlayer/Media3, CameraX, cảm biến vân tay/Bluetooth | Không (shadow không chạy engine thật) | **Bắt buộc** |
| Edge-to-edge, bàn phím IME thật, Picture-in-Picture, hộp thoại hệ thống OS | Không (thiếu WindowManager / SystemUI thật) | **Bắt buộc** |

### Tổ chức code UI Test với Robot Pattern và Hilt DI

Khi số lượng UI test tăng lên vài chục bài, hai vấn đề lập tức xuất hiện:

1. **Code test bị dính chặt vào chi tiết giao diện:** mọi bài test đều lặp đi lặp lại `onNodeWithTag("doctor_card_1").performScrollTo().performClick()`. Ngày mai thiết kế đổi `LazyColumn` thành `HorizontalPager` hoặc đổi nhãn nút `"Xác nhận"` thành `"Đặt lịch ngay"`, bạn phải sửa hàng loạt file test.
2. **Màn hình gắn Activity/ViewModel thật gọi xuống mạng thật:** nếu không thay Repository bằng Fake trong lúc test UI, chỉ cần server staging chập chờn là toàn bộ UI test đỏ hàng loạt.

#### Robot Pattern: tách "Cái gì" (What) khỏi "Như thế nào" (How)

**Robot Pattern** (do Jake Wharton phổ biến trên Android) tách file test thành hai tầng trách nhiệm rõ ràng:

- **Test class (`What`):** mô tả kịch bản nghiệp vụ bằng ngôn ngữ tự nhiên (chọn bác sĩ → chọn giờ → xác nhận → thấy mã lịch hẹn). Không chứa bất kỳ `onNodeWith...` hay `performClick()` nào.
- **Robot class (`How`):** đóng gói toàn bộ finder, action và assertion của một màn hình. Mỗi phương thức thực hiện một bước thao tác hoặc kiểm tra, rồi trả về `this` (hoặc Robot của màn hình tiếp theo) để nối chuỗi mượt mà. Khi UI đổi cấu trúc, bạn chỉ sửa đúng 1 file Robot.

#### Thay dependency bằng Fake qua Hilt DI trong UI Test

Khi dùng `createAndroidComposeRule<MainActivity>()` hoặc `ActivityScenarioRule` để test toàn bộ màn hình kết nối `ViewModel` thật, đồ thị phụ thuộc do [Hilt](../session_07/design_pattern/di/hilt.md) quản lý cần tráo `Repository` thật (gọi Retrofit/Room) bằng `FakeRepository` trong bộ nhớ. Cách triển khai chuẩn trên Android gồm 3 bước:

1. Tạo một `Application` test cho Hilt (`HiltTestApplication`) thông qua custom `AndroidJUnitRunner`, rồi khai báo runner này vào `app/build.gradle.kts` (`testInstrumentationRunner = "com.example.app.CustomTestRunner"`):
   ```kotlin
   // CustomTestRunner.kt (src/androidTest)
   class CustomTestRunner : AndroidJUnitRunner() {
       override fun newApplication(cl: ClassLoader?, name: String?, context: Context?): Application {
           return super.newApplication(cl, HiltTestApplication::class.java.name, context)
       }
   }
   ```
   *(Với Robolectric ở `src/test`, khai báo `@Config(application = HiltTestApplication::class)` hoặc đặt file `robolectric.properties` có dòng `application=dagger.hilt.android.testing.HiltTestApplication`.)*
2. Đánh dấu class test bằng `@HiltAndroidTest`, thêm `@get:Rule(order = 0) val hiltRule = HiltAndroidRule(this)` (đặt `order = 0` để Hilt tiêm dependency xong trước khi `order = 1` là `composeTestRule` mở Activity) và gọi `hiltRule.inject()` trong `@Before`.
3. Tạo module test dùng `@TestInstallIn(components = [SingletonComponent::class], replaces = [ProductionNetworkModule::class])` để thay thế module thật bằng bản `Fake` trên toàn bộ test suite (hoặc dùng `@BindValue` khi chỉ muốn tráo trong một class test duy nhất).

#### Ví dụ: kiểm thử màn hình đặt lịch khám bằng Robot Pattern

**Bài toán:** kiểm thử màn hình đặt lịch khám bệnh cho luồng người dùng chọn bác sĩ chuyên khoa, chọn khung giờ còn trống, bấm xác nhận và thấy mã đặt lịch trả về từ `FakeBookingRepository`.

**Luồng chạy:**

1. Hilt (`order = 0`) khởi tạo đồ thị test đã thay `BookingRepository` thật bằng `FakeBookingRepository` (chứa sẵn lịch trống của BS. Minh lúc `09:30`), sau đó `createAndroidComposeRule` (`order = 1`) mở `BookingActivity`.
2. Hàm test khởi tạo `BookingRobot(composeTestRule)` và gọi chuỗi hành động `selectDoctor("BS. Nguyễn Minh")` → `selectTimeSlot("09:30")`.
3. `BookingRobot` tìm node theo text/tag bên trong Compose Semantics Tree và thực hiện `performScrollTo().performClick()`, đồng thời gọi `confirmBooking()` bấm nút xác nhận.
4. `BookingViewModel` ghi lịch vào `FakeBookingRepository`, phát state thành công; `BookingRobot.verifyBookingConfirmed("LK-2026-01")` khẳng định thẻ mã lịch hẹn hiển thị trên màn hình.

```mermaid
sequenceDiagram
    participant T as BookingScreenTest (What)
    participant R as BookingRobot (How)
    participant UI as BookingScreen + ViewModel
    participant F as FakeBookingRepository (Hilt)
    T->>F: (1) hiltRule.inject() nạp FakeRepository
    T->>R: (2) selectDoctor + selectTimeSlot
    R->>UI: (3) performScrollTo, performClick
    T->>R: confirmBooking()
    R->>UI: Bấm nút Xác nhận đặt lịch
    UI->>F: Lưu lịch hẹn tức thì trên RAM
    F-->>UI: Trả về BookingCode("LK-2026-01")
    T->>R: (4) verifyBookingConfirmed("LK-2026-01")
    R->>UI: assertIsDisplayed()
```

**Code:**

```kotlin
// BookingRobot.kt (src/androidTest hoặc thư mục test dùng chung)
import androidx.compose.ui.test.assertIsDisplayed
import androidx.compose.ui.test.junit4.ComposeTestRule
import androidx.compose.ui.test.onNodeWithTag
import androidx.compose.ui.test.onNodeWithText
import androidx.compose.ui.test.performClick
import androidx.compose.ui.test.performScrollTo

class BookingRobot(private val rule: ComposeTestRule) {

    fun selectDoctor(doctorName: String): BookingRobot = apply {
        rule.onNodeWithText(doctorName)
            .performScrollTo()                                                                   // (3)
            .performClick()
    }

    fun selectTimeSlot(time: String): BookingRobot = apply {
        rule.onNodeWithText(time).performClick()                                                 // (3)
    }

    fun confirmBooking(): BookingRobot = apply {
        rule.onNodeWithTag("btn_confirm_booking").performClick()                                 // (3)
    }

    fun verifyBookingConfirmed(expectedCode: String): BookingRobot = apply {
        rule.onNodeWithText("Đặt lịch thành công").assertIsDisplayed()                           // (4)
        rule.onNodeWithText(expectedCode, substring = true).assertIsDisplayed()
    }
}
```

```kotlin
// BookingScreenTest.kt (src/androidTest)
import androidx.compose.ui.test.junit4.v2.createAndroidComposeRule
import dagger.hilt.android.testing.HiltAndroidRule
import dagger.hilt.android.testing.HiltAndroidTest
import javax.inject.Inject
import org.junit.Before
import org.junit.Rule
import org.junit.Test

@HiltAndroidTest
class BookingScreenTest {

    @get:Rule(order = 0)
    val hiltRule = HiltAndroidRule(this)                                                         // (1)

    @get:Rule(order = 1)
    val composeRule = createAndroidComposeRule<BookingActivity>()

    @Inject lateinit var fakeBookingRepo: FakeBookingRepository

    @Before
    fun setUp() {
        hiltRule.inject()                                                                        // (1)
        fakeBookingRepo.seedAvailableSlot(doctor = "BS. Nguyễn Minh", time = "09:30", code = "LK-2026-01")
    }

    @Test
    fun validSelection_displaysConfirmedBookingCode() {
        BookingRobot(composeRule)
            .selectDoctor("BS. Nguyễn Minh")                                                     // (2)
            .selectTimeSlot("09:30")
            .confirmBooking()
            .verifyBookingConfirmed("LK-2026-01")                                                // (4)
    }
}
```

**Kết quả:** đọc hàm `validSelection_displaysConfirmedBookingCode()` người mới vào dự án cũng hiểu ngay luồng nghiệp vụ mà không cần biết tag hay layout bên dưới viết thế nào. Khi nâng cấp giao diện chọn giờ từ chip sang dropdown, ta chỉ sửa duy nhất hàm `selectTimeSlot` trong `BookingRobot`, mọi file test giữ nguyên.

### Screenshot / Visual Regression Testing với Roborazzi

Compose UI Test chỉ khẳng định được *node có tồn tại và có text đúng*, không biết được chữ có bị đè lên icon, đường viền có bị cắt ở góc bo tròn, hay tương phản màu trong Dark Mode có đọc được không. **Screenshot Testing (Visual Regression Testing)** giải quyết lỗ hổng này bằng cách biến hình ảnh render của UI thành một assertion tự động.

**Cơ chế 2 pha (Record → Verify):**

1. **Pha Record (Ghi ảnh chuẩn — Golden Image):** lập trình viên chạy lệnh `./gradlew recordRoborazziDebug`. Roborazzi dùng Robolectric Native Graphics vẽ từng Composable/View thành ảnh `.png` ngay trên JVM (không cần emulator) và lưu vào thư mục test (thường commit vào Git hoặc Git LFS).
2. **Pha Verify (Kiểm tra sai lệch):** trên mỗi Pull Request, CI chạy `./gradlew verifyRoborazziDebug`. Công cụ render lại màn hình hiện tại rồi so sánh từng điểm ảnh với ảnh chuẩn. Nếu sai lệch vượt ngưỡng cho phép, test báo đỏ và sinh ra một ảnh diff (gồm ảnh cũ — vùng sai khác tô đỏ — ảnh mới) để lập trình viên soi trực tiếp lỗi nằm ở đâu.

```mermaid
flowchart LR
    C["Code UI (@Composable / XML)"] --> M{"Chế độ chạy?"}
    M -->|"recordRoborazziDebug"| G["Chụp & lưu Golden Image (.png)"]
    M -->|"verifyRoborazziDebug (CI)"| R["Render ảnh mới từ code PR"]
    R --> CMP{"So sánh pixel với Golden?"}
    CMP -->|"Khớp"| PASS["Test xanh"]
    CMP -->|"Lệch"| FAIL["Test đỏ + Xuất ảnh Diff"]
```

**Roborazzi** tận dụng chính API `createComposeRule()` và `Robolectric` bạn đã viết: chỉ cần thêm `@GraphicsMode(GraphicsMode.Mode.NATIVE)` và gọi `.captureRoboImage()`. Nhờ vậy, bạn có thể nhân bản một bài test qua nhiều cấu hình cực dễ: Light/Dark mode (`uiMode`), kích thước màn hình (`@Config(qualifiers = ...)`), cỡ chữ người già (`fontScale = 1.5f`), hay ngôn ngữ RTL.

#### Ví dụ: chụp và kiểm tra regression thẻ vé máy bay ở Dark Mode và chữ cỡ lớn

**Bài toán:** thẻ hiển thị thông tin chuyến bay (`FlightTicketCard`) gồm mã chuyến, giờ cất/hạ cánh và giá vé cần đảm bảo không bị mất chữ hay vỡ khung khi người dùng bật **Dark Mode** và phóng to cỡ chữ hệ thống lên `1.5f`.

**Luồng chạy:**

1. Test gắn `@RunWith(AndroidJUnit4::class)` và `@GraphicsMode(GraphicsMode.Mode.NATIVE)` để Robolectric dùng bộ render đồ họa Skia gốc của Android trên JVM.
2. `@Config(sdk = [34], qualifiers = "w360dp-h640dp-xxhdpi-night")` giả lập màn hình nhỏ ở chế độ tối; trong `setContent`, ta bọc `FlightTicketCard` bằng `CompositionLocalProvider(LocalDensity provides Density(currentDensity.density, fontScale = 1.5f))` để ép hệ số phóng chữ 1.5x mà vẫn giữ nguyên `density` của thiết bị.
3. Gọi `onRoot().captureRoboImage(...)`: Roborazzi kết xuất cây Compose thành bitmap và chuyển vào bước record hoặc verify tùy task Gradle đang chạy.
4. Khi chạy `verifyRoborazziDebug`, nếu chữ giá vé xuống dòng làm mất phần mã chuyến bay so với ảnh chuẩn, test lập tức báo lỗi và xuất ảnh diff.

**Code:**

```kotlin
// FlightTicketScreenshotTest.kt (src/test)
import androidx.compose.runtime.CompositionLocalProvider
import androidx.compose.ui.platform.LocalDensity
import androidx.compose.ui.test.junit4.v2.createComposeRule
import androidx.compose.ui.test.onRoot
import androidx.compose.ui.unit.Density
import androidx.test.ext.junit.runners.AndroidJUnit4
import com.github.takahirom.roborazzi.captureRoboImage
import org.junit.Rule
import org.junit.Test
import org.junit.runner.RunWith
import org.robolectric.annotation.Config
import org.robolectric.annotation.GraphicsMode

@RunWith(AndroidJUnit4::class)
@GraphicsMode(GraphicsMode.Mode.NATIVE)                                                          // (1)
class FlightTicketScreenshotTest {

    @get:Rule
    val composeRule = createComposeRule()

    @Test
    @Config(sdk = [34], qualifiers = "w360dp-h640dp-xxhdpi-night")                               // (2) Dark mode, máy nhỏ
    fun flightTicketCard_darkModeAndLargeFont_matchesGolden() {
        composeRule.setContent {
            val currentDensity = LocalDensity.current
            CompositionLocalProvider(
                LocalDensity provides Density(currentDensity.density, fontScale = 1.5f)          // (2) Phóng chữ 150%
            ) {
                AppTheme(darkTheme = true) {
                    FlightTicketCard(
                        code = "VN 214",
                        route = "HAN → SGN",
                        departureTime = "08:15",
                        price = "1.890.000 đ"
                    )
                }
            }
        }

        composeRule.onRoot().captureRoboImage(                                                   // (3)
            filePath = "src/test/snapshots/flight_ticket_dark_font150.png"                       // (4)
        )
    }
}
```

**Kết quả:** chạy `./gradlew recordRoborazziDebug` lần đầu để tạo file `flight_ticket_dark_font150.png` và kiểm tra bằng mắt. Từ đó về sau, mỗi lần sửa layout hoặc theme, chạy `./gradlew verifyRoborazziDebug` trên JVM mất chưa tới 1 giây để phát hiện mọi thay đổi thị giác ngoài ý muốn.

#### So sánh nhanh các công cụ Screenshot Testing trên Android

| Tiêu chí | **Roborazzi** | **Paparazzi** (Cash App) | **Compose Preview Screenshot Testing** (Google) |
|---|---|---|---|
| **Nền tảng render** | Robolectric + Native Graphics (RNG) | LayoutLib của Android Studio (không cần Robolectric) | LayoutLib trên Compose `@Preview` |
| **Tương tác trước khi chụp** | **Có** (bấm nút, cuộn, gõ chữ bằng Compose/Espresso rồi mới chụp) | Hạn chế (chủ yếu render tĩnh) | Không (chỉ chụp các `@Preview` có sẵn) |
| **Khả năng test View + Compose** | Cả hai (kể cả Activity/Dialog/Fragment) | Cả hai | Chỉ Compose `@Preview` |
| **Khi nào nên chọn** | Muốn vừa test hành vi tương tác vừa chụp ảnh ở từng bước | Muốn chụp nhanh danh sách component tĩnh không kéo theo Robolectric | Đã viết sẵn nhiều `@Preview` và muốn biến chúng thành test ngay |

### End-to-End (E2E) & Black-box Automation: UI Automator và Maestro

Compose UI Test và Espresso chỉ nhìn được **bên trong process của chính ứng dụng bạn**. Ngay khi app mở hộp thoại xin quyền hệ thống (`"Allow app to access this device's location?"`), bật khay thông báo (Notification Shade), mở trình duyệt/Cài đặt hệ thống hoặc bấm nút quay về Home, Compose/Espresso mất quyền điều khiển. Đó là lúc cần đến tầng **E2E / System Automation**.

#### UI Automator (`androidx.test.uiautomator`): vượt ranh giới ứng dụng

**UI Automator** tương tác thông qua dịch vụ **Accessibility (Trợ năng)** của hệ điều hành Android, vì vậy nó đọc được cây giao diện của **mọi cửa sổ đang hiện trên màn hình** (SystemUI, hộp thoại cấp quyền, app khác, màn hình chính). Nó nằm trong `src/androidTest` và hoàn toàn có thể kết hợp trong cùng một bài test với Espresso hoặc Compose Test!

Ba khái niệm cốt lõi của UI Automator:
- `UiDevice.getInstance(InstrumentationRegistry.getInstrumentation())`: đại diện cho cả thiết bị (bấm Home/Back, xoay màn hình, mở Notification, tìm phần tử trên toàn màn hình).
- `By` selector: `By.res(packageName, "id")`, `By.text("...")`, `By.textContains("...")`, `By.pkg("com.android.permissioncontroller")`.
- Chờ phần tử xuất hiện an toàn: `device.wait(Until.hasObject(selector), timeoutMs)` và `device.findObject(selector)` (tránh gọi `findObject` ngay lập tức vì hộp thoại hệ thống có độ trễ vài trăm mili giây khi hiện lên).

##### Ví dụ: tự động cấp quyền vị trí bằng UI Automator

**Bài toán:** người dùng mở màn hình tìm trạm sạc xe điện, bấm `"Tìm trạm gần tôi"`, app gọi `rememberLauncherForActivityResult` bật hộp thoại xin quyền vị trí của Android (`PermissionController`), sau khi người dùng chọn `"While using the app"`, màn hình app phải ẩn banner yêu cầu quyền và bắt đầu tìm kiếm.

**Luồng chạy:**

1. Khởi tạo `UiDevice` gắn với `Instrumentation` hiện tại và mở `ChargingStationActivity` bằng `createAndroidComposeRule`.
2. Dùng Compose UI Test bấm nút `"Tìm trạm gần tôi"`, kích hoạt Activity bật hộp thoại hệ thống của gói `com.android.permissioncontroller`.
3. `UiDevice.wait(Until.hasObject(...), 5_000)` đợi nút cấp quyền của hệ điều hành xuất hiện (hỗ trợ cả tiếng Anh/Việt hoặc ID chuẩn của `PermissionController`: `permission_allow_foreground_only_button`), rồi thực hiện `.click()`.
4. Quyền được cấp, quyền điều khiển quay lại app; Compose Test khẳng định banner xin quyền biến mất (`assertDoesNotExist()`) và danh sách trạm sạc xuất hiện.

```mermaid
sequenceDiagram
    participant T as LocationPermissionE2ETest
    participant C as ComposeRule (App Process)
    participant U as UiDevice (System Accessibility)
    participant OS as Android PermissionController
    T->>C: (1) Mở ChargingStationActivity
    T->>C: (2) Bấm nút "Tìm trạm gần tôi"
    C->>OS: Yêu cầu ACCESS_FINE_LOCATION
    OS-->>U: Hiện hộp thoại quyền hệ thống
    T->>U: (3) wait(Until.hasObject(allow_foreground)) + click()
    U->>OS: Nhấn nút "While using the app"
    OS-->>C: Trả kết quả Grant về ActivityResultLauncher
    T->>C: (4) assertDoesNotExist("Cần cấp quyền vị trí")
```

**Code:**

```kotlin
// LocationPermissionE2ETest.kt (src/androidTest)
import androidx.compose.ui.test.junit4.v2.createAndroidComposeRule
import androidx.compose.ui.test.onNodeWithText
import androidx.compose.ui.test.performClick
import androidx.test.ext.junit.runners.AndroidJUnit4
import androidx.test.platform.app.InstrumentationRegistry
import androidx.test.uiautomator.By
import androidx.test.uiautomator.UiDevice
import androidx.test.uiautomator.Until
import org.junit.Before
import org.junit.Rule
import org.junit.Test
import org.junit.runner.RunWith

@RunWith(AndroidJUnit4::class)
class LocationPermissionE2ETest {

    @get:Rule
    val composeRule = createAndroidComposeRule<ChargingStationActivity>()

    private lateinit var device: UiDevice

    @Before
    fun setUp() {
        device = UiDevice.getInstance(InstrumentationRegistry.getInstrumentation())                // (1)
    }

    @Test
    fun grantingLocationPermission_hidesPermissionPrompt_andLoadsStations() {
        composeRule.onNodeWithText("Tìm trạm gần tôi").performClick()                            // (2)

        // ID nút "While using the app" chuẩn của Android PermissionController (API 30+)
        val allowButtonSelector = By.res(
            "com.android.permissioncontroller:id/permission_allow_foreground_only_button"
        )
        val appeared = device.wait(Until.hasObject(allowButtonSelector), 5_000)                  // (3)
        check(appeared) { "Hộp thoại xin quyền vị trí không xuất hiện trong 5 giây" }
        device.findObject(allowButtonSelector).click()                                           // (3)

        composeRule.onNodeWithText("Cần cấp quyền vị trí").assertDoesNotExist()                  // (4)
        composeRule.onNodeWithText("Trạm sạc gần nhất").assertExists()
    }
}
```

**Kết quả:** test chạy qua ranh giới giữa process ứng dụng và hệ điều hành mà không phải cấp quyền sẵn bằng cờ ADB; nhờ đó phát hiện được lỗi app không phản hồi khi người dùng bấm đồng ý ở dialog hệ thống.

> [!NOTE]
> Trên thiết bị có Google Mobile Services (như Pixel), tên package của hộp thoại quyền thường là `com.google.android.permissioncontroller` thay vì `com.android.permissioncontroller`. Để test chạy ổn định trên nhiều dòng máy/emulator, hãy dùng regex khớp hậu tố ID: `By.res(Pattern.compile(".*:id/permission_allow_foreground_only_button"))`.

#### Maestro: viết kịch bản Smoke Test E2E bằng YAML (Black-box)

Nếu bạn cần một công cụ E2E **độc lập hoàn toàn với source code** (QA có thể viết trực tiếp dựa trên APK/IPA, chạy được cả Android lẫn iOS, không phải biên dịch lại app test sau mỗi thay đổi kịch bản), **Maestro** là lựa chọn nhẹ và ít flaky nhất hiện nay.

Khác với kiến trúc nặng nề của Appium (phải dựng WebDriver server, cài nhiều driver trung gian, dễ timeout khi UI chuyển cảnh), Maestro chạy một daemon nhẹ trực tiếp qua ADB, **tự động chờ màn hình ổn định giữa các bước** mà bạn không cần viết lệnh sleep. Dưới đây là một kịch bản smoke test hoàn chỉnh kiểm tra luồng mở app, đăng nhập và cấp quyền:

```yaml
# .maestro/login_smoke_flow.yaml
appId: com.example.evcharging
---
# (1) Xoá state cũ để mỗi lần chạy smoke test bắt đầu sạch như mới cài
- launchApp:
    clearState: true
# (2) Tự động chấp nhận hộp thoại quyền nếu xuất hiện lúc mở app
- tapOn:
    text: "While using the app"
    optional: true
# (3) Nhập tài khoản kiểm thử và bấm Đăng nhập
- tapOn: "Số điện thoại"
- inputText: "0901234567"
- tapOn: "Mật khẩu"
- inputText: "Matkhau@2026"
- hideKeyboard
- tapOn: "Đăng nhập"
# (4) Chờ tối đa 10 giây cho màn hình chính sau đăng nhập xuất hiện
- extendedWaitUntil:
    visible: "Bản đồ trạm sạc"
    timeout: 10000
- assertVisible: "Tìm trạm gần tôi"
```

Chạy kịch bản từ terminal hoặc bước cuối trong pipeline CI:

```bash
maestro test .maestro/login_smoke_flow.yaml
```

> [!TIP]
> Maestro còn hỗ trợ tái sử dụng luồng con bằng `- runFlow: subflows/login.yaml` và lấy ảnh/video quay màn hình tự động khi bước test thất bại trên CI.

#### So sánh các công cụ UI & E2E Automation

| Công cụ | Cách tiếp cận | Tốc độ & Độ ổn định | Phạm vi ngoài app | Phù hợp nhất khi |
|---|---|---|---|---|
| **Compose Test / Espresso** | White-box (trong APK, dùng Semantics/View) | Rất nhanh & ổn định nhất (đồng bộ Looper/clock) | Không | Test màn hình, thành phần UI, chạy qua Robolectric trên JVM |
| **UI Automator** | Black-box/Grey-box (Accessibility toàn máy) | Trung bình | **Có** (Permissions, Settings, SystemUI) | Kết hợp cùng Compose/Espresso để xử lý dialog hệ thống |
| **Maestro** | Black-box (YAML ngoài APK) | Tốt (tự chờ UI đứng yên) | **Có** | Smoke test E2E đa nền tảng Android/iOS cho cả Dev & QA |
| **Appium** | Black-box (WebDriver client-server) | Chậm, dễ flaky nhất | **Có** | Chỉ cân nhắc khi tổ chức đã có bộ Selenium/WebDriver QA lớn |

### Chạy tự động trên CI và chống Flaky Test

Một bộ test chỉ có giá trị khi nó chạy **tự động, đồng nhất và không báo động giả** trên môi trường CI ([11.4 Github CI](../cicd_and_publish_store/github_ci.md)). Để đưa UI & Automated Testing lên CI ổn định, cần giải quyết ba bài toán hạ tầng: cô lập trạng thái giữa các test, chuẩn hóa thiết bị chạy, và kỷ luật chống flaky.

#### 1. Android Test Orchestrator: cô lập dữ liệu từng hàm `@Test`

Mặc định, `AndroidJUnitRunner` chạy **tất cả** các hàm `@Test` trong cùng **một process** của ứng dụng. Hậu quả là nếu Test A làm sập app (crash), toàn bộ các test sau không chạy nữa; hoặc Test A lưu cờ `isLoggedIn = true` vào SharedPreferences/DataStore khiến Test B chạy sau bị sai trạng thái đầu vào.

Khi bật **Android Test Orchestrator** (`execution = "ANDROIDX_TEST_ORCHESTRATOR"` và `clearPackageData = "true"`), mỗi hàm `@Test` được tách thành **một lần chạy Instrumentation riêng biệt**:

```mermaid
flowchart TD
    O["Android Test Orchestrator"] --> T1["Khởi chạy Test 1 trong process riêng"]
    T1 --> C1["Xoá sạch SharedPreferences / DB / Cache"]
    C1 --> T2["Khởi chạy Test 2 trong process mới"]
    T2 --> C2["Xoá sạch dữ liệu"]
    C2 --> TN["Nếu Test 2 crash, Test 3 vẫn chạy bình thường"]
```

Đánh đổi: tổng thời gian chạy sẽ chậm hơn một chút vì phải khởi động lại process cho mỗi test, nên chỉ bật cho tầng `src/androidTest` (nơi số lượng bài test ít nhưng cần độ tin cậy cao).

#### 2. Gradle Managed Devices (GMD) và Firebase Test Lab

Trước đây, chạy instrumented test trên CI thường gặp cảnh phải tự viết script `avdmanager` tạo emulator, chờ emulator boot, rồi xử lý lỗi emulator treo ngẫu nhiên. **Gradle Managed Devices** đưa toàn bộ vòng đời emulator vào `build.gradle.kts` (như đã cấu hình `pixel6Api34` ở phần Gradle phía trên):

- Khi bạn chạy `./gradlew pixel6Api34DebugAndroidTest`, Gradle tự tải system image (`aosp-atd` — ảnh Android tối giản không có Google Play Services nặng nề), tạo AVD, lưu snapshot, chạy test song song (sharding) và tắt máy ảo sau khi xong.
- Chạy kết hợp với Orchestrator và cache thư mục `.android/avd` giúp thời gian chạy ổn định giữa máy dev và runner Linux/macOS trên CI.
- **Firebase Test Lab (FTL):** khi dự án cần kiểm thử độ tương thích trên **máy thật của các hãng OEM** (Samsung OneUI, Xiaomi MIUI, Oppo ColorOS — nơi hay xảy ra lỗi permission nền, kill service, hoặc biến dạng font/layout riêng của hãng), đẩy file `app-debug.apk` và `app-debug-androidTest.apk` lên FTL qua CLI `gcloud firebase test android run` hoặc Fastlane/GitHub Action.

#### 3. Checklist chống Flaky Test trên CI

1. **Tắt animation hệ thống:** luôn bật `animationsDisabled = true` trong `testOptions` (đã làm ở mục Gradle) để vòng xoay loading hay hiệu ứng chuyển trang không làm Espresso/UI Automator chờ mãi hoặc bấm trượt.
2. **Cấm `Thread.sleep` tuyệt đối:** dùng `mainClock.advanceTimeBy(...)` cho Compose, `FakeRepository` + Hilt cho dữ liệu bất đồng bộ, `waitUntil` hoặc `Until.hasObject(..., timeout)` cho sự kiện hệ thống.
3. **Không gọi server thật trong PR test:** chặn mọi URL thật trong bộ test bằng MockWebServer hoặc Fake; lỗi mạng thật của môi trường staging không được làm gãy PR code.
4. **Chia tầng chạy theo tần suất:**
   - **Trên mỗi Pull Request (bắt buộc nhanh < 5–10 phút):** Unit Test + Compose/Espresso qua Robolectric + Roborazzi `verifyRoborazziDebug`.
   - **Nightly / Trước khi Release (chạy sâu hơn):** Gradle Managed Devices (`androidTest` với UI Automator + Orchestrator) và Maestro smoke flow với môi trường staging chuyên biệt.

## Ví dụ thực tế

Áp dụng đủ 4 lớp vào một tính năng thực tế: **tính năng nhắc lịch uống thuốc** (người dùng tạo lịch nhắc, xem thẻ lịch ở Dark Mode, app xin quyền thông báo trên Android 13+, và luồng smoke E2E tạo nhắc nhở đầu-cuối).

| Phần của tính năng | Công cụ & Lớp test chọn | Vì sao đặt ở lớp này |
|---|---|---|
| Tính giờ uống thuốc tiếp theo, lặp theo ngày | **Unit Test** (`10.2.1`) | Logic thuần Kotlin, chạy trên JVM trong vài mili giây |
| Màn hình tạo lịch nhắc (chọn thuốc → chọn giờ → lưu) | **Compose UI Test + Robot Pattern + Robolectric** | Kiểm tra wiring state UI và thao tác người dùng nhanh trên JVM |
| Thẻ lịch nhắc trên màn hình chính ở Dark Mode và font 1.5x | **Roborazzi Screenshot Test** | Phát hiện tự động lỗi tràn chữ hoặc mất tương phản màu |
| Hộp thoại hệ thống xin quyền `POST_NOTIFICATIONS` (Android 13+) | **UI Automator** (`src/androidTest` trên GMD) | Tương tác vượt ra ngoài process app tới `PermissionController` |
| Luồng mở app → tạo 1 lịch nhắc → thấy hiện trên danh sách | **Maestro YAML** | Smoke test đầu-cuối độc lập sau khi đóng gói APK |

```mermaid
flowchart LR
    PR["Mỗi Pull Request (Nhanh & Rẻ)"] --> JVM["Unit Test (10.2.1)<br/>+ Compose Robolectric<br/>+ Roborazzi verify"]
    JVM -->|"Pass"| MERGE["Merge vào nhánh chính"]
    MERGE --> NIGHTLY["Nightly / Trước Release"]
    NIGHTLY --> GMD["GMD + Orchestrator<br/>(UI Automator xin quyền)"]
    NIGHTLY --> MAESTRO["Maestro YAML<br/>(Smoke flow trên Staging)"]
```

Phần minh họa chi tiết cho tầng Component (`BookingRobot`), Screenshot (`FlightTicketScreenshotTest`) và System E2E (`LocationPermissionE2ETest` + Maestro `.yaml`) đã được trình bày kèm luồng chạy ở mục "Cách hoạt động" phía trên.

## Khi nào nên và không nên dùng

- **Nên dùng Compose UI Test / Espresso trên Robolectric (`src/test`)** cho phần lớn kiểm thử hành vi giao diện (validation form, ẩn/hiện phần tử theo state, điều hướng trong app): nhanh, chạy được trên mọi máy CI không cần KVM.
- **Nên dùng Roborazzi Screenshot Test** cho Design System, thẻ hiển thị phức tạp, các trạng thái Dark Mode / cỡ chữ lớn / đa ngôn ngữ (tiếng Đức, tiếng Ả Rập RTL).
- **Nên dùng UI Automator / Maestro** cho số ít luồng E2E trọng yếu (đăng nhập, thanh toán, xin quyền hệ thống, mở từ thông báo) — giữ ở mức 5–15 kịch bản tinh gọn.
- **Không nên dùng UI Test / Maestro để kiểm thử hàng chục nhánh logic nghiệp vụ** (ví dụ 15 trường hợp tính thuế hoặc mã giảm giá): những nhánh đó thuộc về `10.2.1 Unit Testing`.
- **Không nên viết test cho giao diện thuần tĩnh chưa có hành vi** nếu chỉ kiểm tra xem chữ có đúng chuỗi cứng không: rất dễ gãy khi đổi copywriting mà không bắt được bug thật.

## Sai lầm thường gặp

### 1. Dùng `Thread.sleep` chờ mạng hoặc animation trong UI test

**Lỗi lộ ra thế nào:** test đặt `Thread.sleep(2000)` sau khi bấm nút; trên máy dev xanh nhưng lên CI tải cao API trả về sau 2.3 giây khiến test đỏ ngẫu nhiên (flaky), hoặc làm cả suite test 50 bài kéo dài hàng phút vô ích.

**Cách sửa:** dùng `Fake` qua Hilt để dữ liệu trả về ngay; với thời gian đếm ngược trong Compose dùng `composeRule.mainClock.advanceTimeBy(...)`; với hộp thoại hệ thống dùng `device.wait(Until.hasObject(...), timeout)`.

### 2. Tìm node trên cây đã gộp (Merged Tree) mà quên `useUnmergedTree`

**Lỗi lộ ra thế nào:** `onNodeWithTag("price_text")` báo `Expected exactly '1' node but could not find any` dù trong `@Composable` có gắn `Modifier.testTag("price_text")` rõ ràng.

**Cách sửa:** kiểm tra xem cha có `Modifier.clickable` hoặc là `Button` không; nếu có, truyền `useUnmergedTree = true` hoặc in cây bằng `onRoot(useUnmergedTree = true).printToLog("TAG")`.

### 3. Viết selector lặp đi lặp lại trong hàng chục file `@Test`

**Lỗi lộ ra thế nào:** đổi icon nút đóng thành chữ `"Đóng"` hoặc thay `LazyColumn` bằng `Pager`, 30 file test đỏ đồng loạt vì cùng gọi trực tiếp `onNodeWithContentDescription("Close")`.

**Cách sửa:** bọc toàn bộ thao tác và finder của từng màn hình vào một class **Robot Pattern**, file test chỉ gọi các hành động nghiệp vụ như `bookingRobot.confirmBooking()`.

### 4. Không cô lập dữ liệu giữa các bài `androidTest`

**Lỗi lộ ra thế nào:** chạy lẻ `ProfileScreenTest` thì xanh, chạy cả suite thì đỏ vì `LoginFlowTest` chạy trước đã lưu token vào `SharedPreferences` khiến app tự nhảy qua màn hình đăng nhập.

**Cách sửa:** bật **Android Test Orchestrator** kèm `clearPackageData = "true"` để xóa sạch dữ liệu ứng dụng giữa mỗi `@Test`.

### 5. Sinh Golden Image của Roborazzi trên máy Mac/Windows rồi verify trên CI Linux

**Lỗi lộ ra thế nào:** thuật toán khử răng cưa font chữ giữa các hệ điều hành hoặc phiên bản thư viện đồ họa hơi khác nhau, làm `verifyRoborazziDebug` trên CI báo sai lệch vài phần trăm pixel dù code UI không đổi.

**Cách sửa:** dùng Roborazzi bản RNG chuẩn hóa (hoặc chạy `recordRoborazziDebug` thông qua Docker/CI workflow tự mở PR cập nhật golden image) để ảnh chuẩn và ảnh kiểm tra sinh trên cùng một môi trường OS.

## Lịch sử phát triển

- **2011–2013, UI Automator & Espresso:** Google phát hành UI Automator (API 16+, ban đầu chạy độc lập) và Espresso (2013) giải quyết bài toán đồng bộ Main Looper cho View.
- **2018, AndroidX Test:** chuẩn hóa `ActivityScenario`, `AndroidJUnit4` và Android Test Orchestrator; từ Robolectric 4.0, cùng một test chạy được cả trên JVM lẫn thiết bị.
- **07/2021, Compose 1.0 UI Test:** ra mắt `ui-test-junit4` làm việc qua Semantics Tree và `mainClock`, tách biệt hoàn toàn khỏi cây `View`.
- **2022–2024, Screenshot & GMD bùng nổ:** Robolectric Native Graphics (RNG), Paparazzi, Roborazzi và Gradle Managed Devices (`aosp-atd`) giúp chạy visual test và emulator test nhanh, không cần dựng farm emulator thủ công.
- **2023–2026, Maestro & Compose Test API v2:** Maestro trở thành lựa chọn phổ biến cho black-box smoke test bằng YAML; đầu 2026, Compose UI 1.11 giới thiệu package test `junit4.v2` chạy trên `StandardTestDispatcher` thống nhất mô hình đồng hồ ảo với `kotlinx-coroutines-test`.

## Kết nối hệ thống

- **Tiên quyết:**
  - [10.2.1 Unit Testing](unit_testing.md): nền tảng kim tự tháp test, JUnit 4, test double (Fake/Mock), `StandardTestDispatcher`.
  - [9.0 Jetpack Compose Overview](../jetpack_compose_ui/overview.md): cơ chế Recomposition và cấu trúc UI Compose.
  - [7.1.5.3 Hilt](../session_07/design_pattern/di/hilt.md): cơ chế `@TestInstallIn` và `HiltTestApplication` để tráo Fake Repository trong UI test.
- **Trong Session 10:**
  - [Session 10 Overview](index.md): vị trí của lớp UI & Automated Testing trong vòng chất lượng code.
  - [10.1 Debugging](debugging.md): dùng Layout Inspector và Logcat khi cần soi lỗi khiến UI test đỏ.
  - [10.3 Lint](lint.md): kiểm tra tĩnh trước khi chạy test.
  - [10.4 Fit / Bug Optimization](fit_bug_optimization.md): lớp 4 (Macrobenchmark, JankStats) đo hiệu năng trên máy thật.
- **Liên quan:** [9.3.1 LaunchedEffect](../jetpack_compose_ui/side_effects/launched_effect.md), [9.2.2 Remember and rememberSaveable](../jetpack_compose_ui/state/remember_saveable.md), [9.5.1 Modifier Order](../jetpack_compose_ui/modifier/modifier_order.md).
- **Học tiếp:** [11.4 Github CI](../cicd_and_publish_store/github_ci.md): tích hợp Robolectric, Roborazzi và Gradle Managed Devices vào pipeline kiểm tra tự động cho mỗi Pull Request.

## Tham khảo

- [Test your Compose layout - Android Developers](https://developer.android.com/develop/ui/compose/testing)
- [Compose testing synchronization & Migrate to v2 APIs - Android Developers](https://developer.android.com/develop/ui/compose/testing/migrate-v2)
- [Espresso - Android Developers](https://developer.android.com/training/testing/espresso)
- [Robolectric strategies & Native Graphics - Android Developers](https://developer.android.com/training/testing/local-tests/robolectric)
- [Automate user interface tests with UI Automator - Android Developers](https://developer.android.com/training/testing/other-components/ui-automator)
- [Android Test Orchestrator - Android Developers](https://developer.android.com/training/testing/instrumented-tests/androidx-test-tools/runner#use-android-test-orchestrator)
- [Scale your tests with Gradle Managed Devices - Android Developers](https://developer.android.com/studio/test/gradle-managed-devices)
- [Roborazzi - GitHub](https://github.com/takahirom/roborazzi)
- [Maestro Mobile UI Testing - Official Docs](https://docs.maestro.dev/)
- [Compose Preview Screenshot Testing - Android Developers](https://developer.android.com/studio/preview/compose-screenshot-testing)
