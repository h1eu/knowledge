---
id: flutter.testing.widget_golden_testing
title: Widget Testing and Golden Tests
summary: "`testWidgets` chạy toàn bộ chu kỳ Build → Layout → Paint của cây Widget ngay trên Dart VM (headless, không cần emulator) qua `WidgetTester` và các `Finder`; hiểu đúng sự khác biệt giữa `pump()`, `pump(Duration)` và `pumpAndSettle()` giúp tránh treo test với animation lặp, còn Golden Test (`matchesGoldenFile`) bảo vệ giao diện khỏi sai lệch từng pixel."
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 26 phút
tags: [flutter, testing, widget-test, golden-test, pump]
prerequisites: [flutter.testing.unit_testing_mocking, flutter.internals.three_trees_rendering, flutter.internals.render_pipeline]
related: [flutter.testing.integration_tdd, flutter.styling.material_cupertino, flutter.styling.localization_i18n]
learning_outcomes:
  - Giải thích được cơ chế chạy headless của testWidgets, vai trò của WidgetTester, Finder và Matcher trong flutter_test.
  - Phân biệt được khi nào dùng pump(), pump(Duration) và pumpAndSettle() để không bị timeout khi test animation hoặc Timer.
  - Triển khai được Widget Test kiểm chứng tương tác người dùng và Golden Test (matchesGoldenFile) cho Light/Dark mode hoặc cỡ chữ lớn.
  - Nhận diện được các lỗi thường gặp như thiếu MaterialApp bọc ngoài, dùng pumpAndSettle trên CircularProgressIndicator hoặc lệch Golden giữa macOS và Linux CI.
knowledge_gap: >
  Gọi `tester.pumpAndSettle()` trên một màn hình đang hiện `CircularProgressIndicator` khiến bài test lặp vô hạn rồi văng `pumpAndSettle timed out` mà không hiểu vì sao; hoặc sinh file Golden ngay trên macOS rồi đẩy lên GitHub Actions (Linux) làm test fail hàng loạt do khác biệt font rasterization giữa hai hệ điều hành.
---

# Widget Testing and Golden Tests

## Vấn đề cần giải quyết

Unit Test chỉ chứng minh `ViewModel` giữ đúng biến `isLoading = false` hay `nights = 2`. Nó **không chứng minh được**:

1. Khi `_nights` tăng lên `2`, nút `+` trên màn hình có thực sự nhận chạm (`onTap`), gọi lại `build()`, và hiện đúng chuỗi `'2 đêm'` hay bị che khuất bởi một widget khác?
2. Sau khi bạn sửa padding một component dùng chung, thẻ sản phẩm ở chế độ Dark Mode hoặc cỡ chữ `textScaler: 1.5` có bị tràn dòng (*overflow*) hay lệch màu không?

**Widget Testing** và **Golden Testing** trong `flutter_test` cho phép kiểm chứng toàn bộ giao diện đó ngay trên CPU máy dev (không cần mở Android Emulator hay iOS Simulator) trong vài trăm mili-giây.

## Sau khi học xong

- Giải thích được cơ chế chạy headless của testWidgets, vai trò của WidgetTester, Finder và Matcher trong flutter_test.
- Phân biệt được khi nào dùng pump(), pump(Duration) và pumpAndSettle() để không bị timeout khi test animation hoặc Timer.
- Triển khai được Widget Test kiểm chứng tương tác người dùng và Golden Test (matchesGoldenFile) cho Light/Dark mode hoặc cỡ chữ lớn.
- Nhận diện được các lỗi thường gặp như thiếu MaterialApp bọc ngoài, dùng pumpAndSettle trên CircularProgressIndicator hoặc lệch Golden giữa macOS và Linux CI.

## Widget Testing and Golden Tests là gì?

- **Widget Test** (`testWidgets`) sử dụng `AutomatedTestWidgetsFlutterBinding` chạy toàn bộ Ba Cây (`Widget` → `Element` → `RenderObject`) trong một môi trường đồng hồ giả (*FakeAsync*) không xuất hình ra màn hình thật, cung cấp **`WidgetTester`** để bơm cây widget (`pumpWidget`), mô phỏng thao tác người dùng (`tap`, `enterText`, `drag`) và xác minh kết quả qua **`Finder`** (`find.text`, `find.byKey`, `find.byType`).
- **Golden Test** là một dạng Widget Test đặc biệt dùng **`expectLater(..., matchesGoldenFile('...png'))`** để render `RenderRepaintBoundary` thành ảnh bitmap PNG rồi so sánh từng điểm ảnh với ảnh chuẩn đã lưu sẵn.

```mermaid
flowchart LR
    Test["testWidgets(...)"] -->|"pumpWidget(MaterialApp(...))"| Fake["TestWidgetsBinding<br/>(Headless + FakeAsync Clock)"]
    Fake -->|"tap / enterText"| Action["Đánh dấu Element dirty"]
    Action --> Pump{"Chọn lệnh dựng frame"}
    Pump -- "Chỉ chạy đúng 1 frame<br/>(Hoặc spinner vô hạn)" --> P1["tester.pump()"]
    Pump -- "Tua đồng hồ giả Δt<br/>(Timer, giữa animation)" --> PD["tester.pump(Duration)"]
    Pump -- "Chạy tới khi hết frame mới<br/>(Route transition / Implicit)" --> PS["tester.pumpAndSettle()"]
    P1 & PS --> Check["expect(find..., findsOneWidget)<br/>hoặc matchesGoldenFile()"]
```

## Cách hoạt động

### 1. Bơm widget, tìm kiếm (`Finder`) và thao tác (`WidgetTester`)

- **Luôn bọc Material/Cupertino host nếu widget cần `Directionality`, `MediaQuery` hoặc `Theme`:** Nếu bơm trực tiếp `await tester.pumpWidget(const MyButton())`, test sẽ ném lỗi *"No Directionality widget found"* hoặc *"No Material widget found"* (vì thiếu `MaterialApp` + `Scaffold`).
- **Các `Finder` tin cậy:**
  - `find.byKey(const ValueKey('btn_add'))`: ổn định nhất, không bị vỡ khi thay đổi văn bản hiển thị hay ngôn ngữ.
  - `find.text('Đặt ngay')` / `find.byIcon(Icons.add)` / `find.bySemanticsLabel(...)`: dùng khi muốn kiểm tra cả phần nội dung và khả năng truy cập (*Accessibility*).
- **Các `Matcher` chuẩn:** `findsOneWidget`, `findsNothing`, `findsNWidgets(3)`, `isOnstage`.

### 2. Sự khác biệt sống còn giữa `pump()`, `pump(Duration)` và `pumpAndSettle()`

Trong môi trường `testWidgets`, thời gian **đứng yên hoàn toàn** trừ khi bạn ra lệnh đẩy khung hình:

1. **`await tester.pump()`:** Kích hoạt đúng **1 khung hình** tại thời điểm hiện tại. Đây là lệnh bắt buộc sau `tester.tap(...)` nếu màn hình đang chạy một animation lặp vô tận (như `CircularProgressIndicator`).
2. **`await tester.pump(const Duration(milliseconds: 300))`:** Tua đồng hồ giả tiến thêm `300 ms` rồi dựng 1 khung hình — dùng khi kiểm thử `Timer`, `Future.delayed`, hoặc muốn chụp trạng thái **nửa chừng** của một animation.
3. **`await tester.pumpAndSettle()`:** Liên tục gọi `pump(100ms)` cho đến khi `SchedulerBinding.hasScheduledFrame` trả về `false` (không còn animation hay frame nào đang chờ). Dùng rất sướng sau khi bấm nút chuyển trang hoặc mở `AnimatedContainer`, nhưng **sẽ chạm ngưỡng timeout mặc định 10 phút thời gian giả lập `FakeAsync` (thực tế chỉ tốn vài giây ngoài đời thật) rồi báo `pumpAndSettle timed out` nếu màn hình còn widget lặp vô hạn (`CircularProgressIndicator`, hiệu ứng `.repeat()`)**!

### 3. Golden Tests: khóa chặt từng pixel UI

Chạy **`flutter test --update-goldens`** để sinh ảnh PNG chuẩn vào thư mục `test/goldens/`. Lần chạy `flutter test` bình thường sau đó sẽ so sánh ảnh render mới với file mẫu và báo lỗi kèm ảnh *diff* nếu lệch bất kỳ pixel nào.

> [!WARNING]
> **Bẫy lệch font giữa các hệ điều hành:** Skia/Impeller rasterize font mặc định trên macOS, Windows và Linux hơi khác nhau ở khử răng cưa (*anti-aliasing*), và mặc định môi trường `flutter test` dùng font hình hộp *Ahem* trừ khi bạn nạp font `.ttf` thật qua `FontLoader`. Hãy chạy `--update-goldens` và kiểm tra CI trên **cùng một OS** (thường là Docker/GitHub Actions Linux) hoặc dùng package như `alchemist` có sẵn cấu hình tolerance và CI/platform golden riêng.

#### Ví dụ: Widget Test tương tác kết hợp Golden Test cho thẻ đếm số đêm

**Bài toán:** Kiểm chứng `NightCounterCard` (bọc trong `MaterialApp`): lúc khởi tạo phải hiện `'1 đêm'`, khi người dùng bấm nút `+` có `ValueKey('btn_increment')` thì giao diện lập tức đổi thành `'2 đêm'`, và khớp ảnh chuẩn Golden cho kích thước màn hình `360×140`.

**Luồng chạy:**

1. Trong `testWidgets`, đặt kích thước bề mặt giả (`tester.view.physicalSize = const Size(360, 140)` kèm `addTearDown(tester.view.resetPhysicalSize)`), rồi gọi `tester.pumpWidget(...)` bọc `MaterialApp` + `Scaffold` để cung cấp `Theme` và `Directionality`.
2. Dùng `tester.tap(find.byKey(const ValueKey('btn_increment')))`, sau đó gọi `await tester.pump()` (hoặc `pumpAndSettle()` nếu có hiệu ứng `AnimatedSwitcher`) để framework chạy xong pha Build/Layout/Paint.
3. Xác minh `find.text('2 đêm')` trả về `findsOneWidget` và đối chiếu `expectLater(find.byType(NightCounterCard), matchesGoldenFile('goldens/night_counter_2.png'))`.

```mermaid
sequenceDiagram
    participant Test as testWidgets
    participant Tester as WidgetTester (FakeAsync)
    participant Tree as MaterialApp → NightCounterCard

    Test->>Tester: (1) Đặt viewport + pumpWidget(MaterialApp(home: NightCounterCard()))
    Tester->>Tree: Build & Paint frame đầu ('1 đêm')
    Test->>Tester: (2) tap(find.byKey('btn_increment')) → await tester.pump()
    Tester->>Tree: setState() → rebuild thành '2 đêm'
    Test->>Tester: (3) expect(find.text('2 đêm'), findsOneWidget)
    Test->>Tester: (3) expectLater(..., matchesGoldenFile(...))
```

**Code:**

```dart
// test/ui/booking/night_counter_card_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

class NightCounterCard extends StatefulWidget {
  const NightCounterCard({super.key});

  @override
  State<NightCounterCard> createState() => _NightCounterCardState();
}

class _NightCounterCardState extends State<NightCounterCard> {
  int _nights = 1;

  @override
  Widget build(BuildContext context) {
    return Card(
      child: Row(
        mainAxisSize: MainAxisSize.min,
        children: [
          Padding(
            padding: const EdgeInsets.symmetric(horizontal: 16),
            child: Text('$_nights đêm'),
          ),
          IconButton(
            key: const ValueKey('btn_increment'),
            onPressed: () => setState(() => _nights++),
            icon: const Icon(Icons.add),
          ),
        ],
      ),
    );
  }
}

void main() {
  testWidgets('tăng số đêm khi bấm nút + và khớp Golden', (tester) async {
    tester.view.physicalSize = const Size(360, 140);               // (1) Khóa kích thước bề mặt test
    tester.view.devicePixelRatio = 1.0;
    addTearDown(tester.view.reset);

    await tester.pumpWidget(                                       // (1) Bơm cây Widget bọc MaterialApp
      const MaterialApp(
        home: Scaffold(body: Center(child: NightCounterCard())),
      ),
    );
    expect(find.text('1 đêm'), findsOneWidget);

    await tester.tap(find.byKey(const ValueKey('btn_increment'))); // (2) Mô phỏng thao tác chạm người dùng
    await tester.pump();                                           // (2) Đẩy 1 khung hình sau setState()

    expect(find.text('2 đêm'), findsOneWidget);                    // (3) Kiểm chứng UI cập nhật
    await expectLater(
      find.byType(NightCounterCard),
      matchesGoldenFile('goldens/night_counter_2.png'),            // (3) So sánh pixel với ảnh chuẩn
    );
  });
}
```

**Kết quả:** Chạy `flutter test --update-goldens` lần đầu tạo `test/goldens/night_counter_2.png`; từ đó trở đi `flutter test` kiểm tra cả hành vi bấm nút lẫn hình ảnh kết xuất trong dưới `1 giây` không cần emulator.

## Ví dụ thực tế

1. **Test ảnh, bundle và đa ngôn ngữ trong Widget Test:** Dùng `DefaultAssetBundle(bundle: FakeAssetBundle(), child: ...)` cho test asset ([3.2.2 Assets, Fonts and Images](../../session_03/styling/assets_fonts_images.md)), và bọc `MediaQuery(data: const MediaQueryData(textScaler: TextScaler.linear(1.5)), child: ...)` cùng `MaterialApp(locale: const Locale('vi'), localizationsDelegates: ..., ...)` để kiểm tra lỗi cắt chữ ở cỡ chữ `1.5x` theo API hiện đại thay cho `textScaleFactorTestValue` đã deprecated ([3.2.3 Localization and Internationalization](../../session_03/styling/localization_i18n.md)).
2. **Test BLoC UI với `MockBloc` + `whenListen` (`bloc_test`):** Ở tầng Widget Test, bạn không cần chạy logic Bloc thật — dùng `MockBookingBloc` + `whenListen(...)` để bơm thẳng chuỗi `[Loading, Loaded, Error]` vào `BlocProvider.value` và kiểm chứng từng giao diện phản ứng tương ứng.

## Khi nào nên và không nên dùng

- **Nên dùng Widget Test** cho mọi màn hình chính (các trạng thái Loading / Empty / Error / Data, form validation, tương tác nút bấm) và **Golden Test** cho các Design System components (`Button`, `TagChip`, `Card`) ở cả Light/Dark Theme ([3.2.1 Material & Cupertino Styling](../../session_03/styling/material_cupertino_styling.md)).
- **Không nên dùng Golden Test cho toàn bộ mọi màn hình lớn chứa dữ liệu động phức tạp** vì chỉ cần đổi một khoảng cách nhỏ hay phiên bản Flutter SDK mới cũng phải cập nhật hàng loạt ảnh PNG; ưu tiên `find.*` assertion cho luồng màn hình đầy đủ.

## Sai lầm thường gặp

1. **Quên `tester.view.reset` sau khi đổi `physicalSize` hoặc `devicePixelRatio`:** `tester.view` là singleton dùng chung cho mọi bài test chạy kế tiếp trong cùng tệp! Luôn đặt `addTearDown(tester.view.reset)` ngay sau khi chỉnh kích thước.
2. **Dùng `pumpAndSettle()` khi màn hình đang hiển thị `CircularProgressIndicator` hoặc animation `.repeat()`:** Test treo tới lúc vượt timeout và báo `"pumpAndSettle timed out"`. Thay bằng `await tester.pump()` (hoặc `pump(Duration(...))`).
3. **Ném exception từ `Image.network` trong Widget Test:** Mặc định trong `flutter test`, mọi HTTP client thật đều trả về status `400` để chặn test chạm mạng thật — nếu widget chứa `Image.network` không có mock/fake `HttpOverrides` hay `FakeImageProvider`, test sẽ báo lỗi tải ảnh.

## Trade-offs

- **Widget Test (`flutter_test`) vs Integration Test trên thiết bị thật:**
  - *Widget Test:* Nhanh gấp **50–100 lần**, chạy song song gọn trên CI mà không cần máy ảo Android/macOS runner; nhưng không kiểm tra được plugin native thật (Camera, Firebase, SharedPreferences thật) nếu chưa fake ở ranh giới DI.
  - *Integration Test:* Chạy app thật hoàn toàn từ đầu tới cuối, bù lại chậm và tốn tài nguyên CI — giải pháp ở [11.1.3 Integration Testing and TDD Workflow](integration_tdd.md).

## Lịch sử phát triển

`flutter_test` ra đời cùng Flutter 1.0 với mô hình đồng hồ giả `FakeAsync` kế thừa từ AngularDart, biến Widget Test trở thành lợi thế cạnh tranh lớn so với Android Espresso thời kỳ đầu. Từ **Flutter 3.10+**, `tester.binding.window` bị deprecate để nhường chỗ cho API đa cửa sổ `tester.view` (`physicalSize`, `devicePixelRatio`, `reset()`). Các phiên bản gần đây còn tăng cường công cụ so sánh Golden cùng các gói cộng đồng như `alchemist` và `golden_toolkit`.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [11.1.1 Unit Testing and Mocking](unit_testing_mocking.md), [10.1.1 Three Trees: Widget, Element, RenderObject](../../session_10/internals/three_trees_rendering.md), [10.1.2 Build, Layout and Paint Pipeline](../../session_10/internals/render_pipeline.md).
- **Liên quan trực tiếp:**
  - [3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md): kiểm chứng `Key` và `setState` qua `pump()`.
  - [3.1.3 Responsive and Adaptive Layout](../../session_03/widgets/responsive_adaptive_layout.md): kiểm tra responsive breakpoint bằng `tester.view.physicalSize`.
  - [3.2.1 Material & Cupertino Styling](../../session_03/styling/material_cupertino_styling.md): Golden test cho Light & Dark theme.
- **Học tiếp theo lộ trình:** [11.1.3 Integration Testing and TDD Workflow](integration_tdd.md) mở rộng kiểm thử lên thiết bị thật và đo frame timeline.

## Tham khảo

- [An introduction to widget testing](https://docs.flutter.dev/cookbook/testing/widget/introduction), [Find widgets](https://docs.flutter.dev/cookbook/testing/widget/finders) & [Tap, drag, and enter text](https://docs.flutter.dev/cookbook/testing/widget/tap-drag), docs.flutter.dev.
- [`WidgetTester` API](https://api.flutter.dev/flutter/flutter_test/WidgetTester-class.html) & [`matchesGoldenFile`](https://api.flutter.dev/flutter/flutter_test/matchesGoldenFile.html), api.flutter.dev.
