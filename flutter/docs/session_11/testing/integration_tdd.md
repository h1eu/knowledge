---
id: flutter.testing.integration_tdd
title: Integration Testing and TDD Workflow
summary: "`integration_test` chạy toàn bộ ứng dụng Flutter thật trên thiết bị vật lý hoặc emulator để kiểm chứng luồng người dùng đầu-cuối (điều hướng, lưu trữ, UI thật) và đo hiệu năng khung hình bằng `binding.traceAction`; kết hợp cùng **Patrol** khi cần bấm hộp thoại quyền hệ điều hành, và vận hành theo vòng lặp TDD Red → Green → Refactor từ tầng Unit lên UI."
status: reviewing
difficulty: intermediate
depth: standard
estimated_reading_time: 20 phút
tags: [flutter, testing, integration-test, tdd, patrol]
prerequisites: [flutter.testing.unit_testing_mocking, flutter.testing.widget_golden_testing]
related: [flutter.performance.memory_profiling, flutter.navigation.go_router_navigator2]
learning_outcomes:
  - Giải thích được cơ chế IntegrationTestWidgetsFlutterBinding và điểm khác biệt giữa integration_test với Widget Test thuần.
  - Triển khai được Integration Test đầu-cuối bằng integration_test kèm đo đạc frame timeline bằng binding.traceAction.
  - Biết khi nào bổ sung Patrol hoặc Maestro để tương tác với hộp thoại hệ điều hành native ngoài cây Widget Flutter.
  - Áp dụng được quy trình TDD (Red → Green → Refactor) ở đúng tầng phù hợp trong kim tự tháp kiểm thử.
knowledge_gap: >
  Dùng `integration_test` để kiểm tra từng trường hợp biên nhỏ lẻ (sai định dạng email, mật khẩu ngắn) làm bộ test mất 15–20 phút mới chạy xong; hoặc viết `integration_test` bấm tới bước xin quyền Location/Notification của iOS/Android rồi đứng hình vĩnh viễn vì `WidgetTester` không thể chạm vào popup native bên ngoài Flutter.
---

# Integration Testing and TDD Workflow

## Vấn đề cần giải quyết

Sau khi đã có Unit Test (11.1.1) và Widget Test (11.1.2), vẫn còn hai khoảng trống mà môi trường headless chưa chạm tới được:

1. **Tích hợp thật giữa các màn hình & plugin:** Khi người dùng mở app thật từ `main()`, đi qua `GoRouter`, lưu token xuống `SharedPreferences` / SQLite thật và mở màn chi tiết, toàn bộ các mảnh ghép có chạy ăn khớp với nhau không? Có bị **jank (rớt khung hình)** khi cuộn danh sách thật trên phần cứng điện thoại không?
2. **Thứ tự viết test nào cho hiệu quả?** Nếu áp dụng TDD (*Test-Driven Development*), ta nên bắt đầu viết test ở tầng nào để giữ tốc độ phát triển nhanh mà vẫn chắc tay?

Bài này giải đáp bằng **`integration_test`**, giới thiệu **Patrol** cho tương tác cấp hệ điều hành, và **quy trình TDD thực dụng** cho Flutter.

## Sau khi học xong

- Giải thích được cơ chế IntegrationTestWidgetsFlutterBinding và điểm khác biệt giữa integration_test với Widget Test thuần.
- Triển khai được Integration Test đầu-cuối bằng integration_test kèm đo đạc frame timeline bằng binding.traceAction.
- Biết khi nào bổ sung Patrol hoặc Maestro để tương tác với hộp thoại hệ điều hành native ngoài cây Widget Flutter.
- Áp dụng được quy trình TDD (Red → Green → Refactor) ở đúng tầng phù hợp trong kim tự tháp kiểm thử.

## Integration Testing and TDD Workflow là gì?

- **Integration Testing (`package:integration_test`):** Bộ công cụ chính thức đi kèm Flutter SDK giúp chạy kịch bản giống hệt `testWidgets`, nhưng gắn trên **`IntegrationTestWidgetsFlutterBinding`** — chạy ứng dụng đầy đủ trên **thiết bị thật hoặc emulator/simulator** với GPU rasterizer và plugin native thật, thay vì môi trường giả lập headless.
- **TDD Workflow (Test-Driven Development):** Quy trình lặp **Red** (viết bài test thất bại mô tả hành vi mong muốn trước) → **Green** (viết lượng code tối thiểu cho test xanh) → **Refactor** (dọn dẹp cấu trúc code mà test vẫn xanh).

```mermaid
flowchart LR
    subgraph TDD["Chu trình TDD Thực dụng (Tầng Unit & Widget)"]
        R["Red: Viết Unit / Widget Test<br/>đặc tả hành vi (đang fail)"] --> G["Green: Viết code đủ để pass"]
        G --> RF["Refactor: Tách hàm / const / clean code<br/>(Test vẫn xanh)"]
        RF -. "Tính năng kế tiếp" .-> R
    end
    TDD -->|"Hoàn tất từng phần"| E2E["Integration Test (integration_test)<br/>Kiểm luồng cốt lõi trên máy thật + traceAction"]
```

## Cách hoạt động

### 1. Cấu trúc `integration_test/` và đo hiệu năng bằng `traceAction`

1. Thêm `integration_test: sdk: flutter` vào `dev_dependencies` trong `pubspec.yaml` ([2.2.1 pub.dev and Package Management](../../session_02/tooling/pub_package_management.md)).
2. Tạo file kiểm thử trong thư mục **`integration_test/app_test.dart`** (khác thư mục `test/`).
3. Gọi **`IntegrationTestWidgetsFlutterBinding.ensureInitialized()`** ở dòng đầu `main()`.
4. Chạy bằng `flutter test integration_test/app_test.dart -d <device_id>` (hoặc `--profile` khi chạy cùng `flutter drive` để lấy số liệu timeline chuẩn xác cho [10.2.1 Memory Management and Profiling](../../session_10/performance/memory_profiling.md)).

Nhờ **`binding.traceAction(() async { ... }, reportKey: 'scrolling_timeline')`**, Flutter tự động thu thập số liệu xây dựng/raster khung hình (`frame_build_time`, `frame_rasterizer_time`) trong suốt thao tác cuộn hoặc chuyển màn hình và xuất kết quả JSON qua `binding.reportData` để CI kiểm soát tụt FPS!

### 2. Giới hạn với hộp thoại hệ điều hành & vai trò của Patrol / Maestro

`integration_test` thuần **chỉ tương tác được bên trong cây Widget của Flutter**. Ngay khi ứng dụng bật hộp thoại hệ thống (*"Allow App to access Location?"*, WebView đăng nhập OAuth, hoặc thông báo đẩy), `tester.tap(...)` bất lực.
- **Patrol** (package `patrol` của LeanCode): mở rộng `integration_test` bằng một kênh native nhỏ cho phép code Dart bấm thẳng nút *"While using the app"* trên Android/iOS, kéo thanh thông báo hệ thống hay bật/tắt Wi-Fi.
- **Maestro:** Công cụ E2E độc lập dùng file YAML mô tả luồng chạm qua accessibility tree (không đụng code Dart), rất gọn cho đội QA viết luồng smoke test đa nền tảng.

#### Ví dụ: Integration Test luồng đặt chuyến đi kèm đo khung hình `traceAction`

**Bài toán:** Kiểm tra luồng cốt lõi từ đầu đến cuối trên emulator/máy thật: khởi chạy `main()` (hoặc app đã tiêm sẵn Fake/Local data ở entrypoint dev để không phụ thuộc server thật), chạm vào `"Vịnh Hạ Long"` để `GoRouter` điều hướng sang màn chi tiết, đồng thời đo timeline thao tác chuyển màn bằng `binding.traceAction`.

**Luồng chạy:**

1. Gọi `IntegrationTestWidgetsFlutterBinding.ensureInitialized()` để gắn harness kiểm thử với engine thật trên thiết bị.
2. Khởi chạy `MyApp(repository: FakeTripRepository())` qua `pumpWidget` + `pumpAndSettle()` đợi giao diện ổn định.
3. Thực thi thao tác chạm và chuyển trang bên trong `binding.traceAction(..., reportKey: 'open_trip_detail')` để vừa kiểm chứng UI đích hiển thị đúng vừa ghi lại thông số khung hình vào `reportData`.

```mermaid
sequenceDiagram
    participant Host as Máy chạy test (flutter test)
    participant Binding as IntegrationTestBinding (Device)
    participant App as MyApp + GoRouter (Device)

    Host->>Binding: (1) ensureInitialized() gắn harness vào thiết bị thật
    Host->>App: (2) pumpWidget(MyApp) → pumpAndSettle()
    Host->>Binding: (3) binding.traceAction('open_trip_detail')
    Binding->>App: (3) tap('Vịnh Hạ Long') → chuyển màn hình + thu Frame Timeline
    App-->>Host: Báo pass + xuất metrics vào binding.reportData
```

**Code:**

```dart
// integration_test/booking_flow_test.dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';

void main() {
  final binding =
      IntegrationTestWidgetsFlutterBinding.ensureInitialized();    // (1) Khởi tạo binding chạy trên thiết bị thật

  testWidgets('mở chi tiết chuyến đi và ghi nhận frame timeline', (tester) async {
    await tester.pumpWidget(                                       // (2) Khởi chạy app hoàn chỉnh với fake data
      const MaterialApp(
        home: _DemoTripsApp(),
      ),
    );
    await tester.pumpAndSettle();

    await binding.traceAction(() async {                           // (3) Ghi lại thời gian build & raster khi thao tác
      await tester.tap(find.text('Vịnh Hạ Long'));
      await tester.pumpAndSettle();
    }, reportKey: 'open_trip_detail');

    expect(find.text('Chi tiết hành trình Vịnh Hạ Long'), findsOneWidget);
  });
}

class _DemoTripsApp extends StatelessWidget {
  const _DemoTripsApp();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Điểm đến')),
      body: ListTile(
        title: const Text('Vịnh Hạ Long'),
        onTap: () => Navigator.of(context).push(
          MaterialPageRoute<void>(
            builder: (context) => Scaffold(
              appBar: AppBar(title: const Text('Chi tiết')),
              body: const Center(child: Text('Chi tiết hành trình Vịnh Hạ Long')),
            ),
          ),
        ),
      ),
    );
  }
}
```

**Kết quả:** `flutter test integration_test/booking_flow_test.dart` cài đặt ứng dụng lên thiết bị/emulator đang kết nối, tự động chạm mở trang chi tiết và xác minh tiêu đề màn hình đích; còn để **xuất dữ liệu JSON timeline của `binding.reportData` (`open_trip_detail`)** đo hiệu năng AOT chuẩn xác trên thiết bị thật, cần chạy kèm driver ở Profile mode: `flutter drive --driver=test_driver/integration_test.dart --target=integration_test/booking_flow_test.dart --profile`.

## Ví dụ thực tế

1. **Chu trình TDD 15 phút cho một tính năng mới (ví dụ *Tính giảm giá đặt phòng*):**
   - **Bước 1 (Red — Unit):** Tạo `pricing_calculator_test.dart` kiểm tra `calculateTotal(nights: 5)` phải giảm 10%. Chạy `flutter test` → đỏ (chưa có class).
   - **Bước 2 (Green — Unit):** Viết `PricingCalculator` đủ pass test vừa tạo.
   - **Bước 3 (Red — Widget):** Viết `booking_summary_test.dart` kiểm tra hiển thị dòng `"Ưu đãi 10%"` khi chọn 5 đêm.
   - **Bước 4 (Green + Refactor — UI):** Dựng widget `BookingSummaryCard`, rồi tách `const` / dọn tên biến mà toàn bộ Unit & Widget Test vẫn xanh.

## Khi nào nên và không nên dùng

- **Nên dùng `integration_test`** cho **3–8 kịch bản xương sống (*critical user journeys*)**: đăng nhập → trang chủ → tạo đơn/lưu dữ liệu → tắt mở app vẫn còn dữ liệu, và chạy trên thiết bị thật định kỳ hoặc trước khi cắt nhánh phát hành.
- **Không nên dùng TDD bằng `integration_test`** để kéo vòng lặp Red-Green-Refactor: mỗi vòng cài APK/IPA lên emulator mất hàng chục giây đến vài phút, làm gãy mạch suy nghĩ — hãy chạy TDD ở tầng **Unit Test** và **Widget Test**.

## Sai lầm thường gặp

1. **Phụ thuộc dữ liệu từ backend production trong Integration Test:** Server staging khởi động lại hoặc mạng CI chập chờn sẽ khiến pipeline đỏ giả (*flaky test*) dù code app đúng. Hãy chạy app qua entrypoint `main_development.dart` dùng `providersLocal` / `FakeRepository` ([8.2.2 Dependency Injection](../../session_08/architecture/dependency_injection.md)) hoặc dùng một *local mock server* ổn định cho các test E2E.
2. **Không reset SharedPreferences / SQLite giữa hai `testWidgets` trong cùng một tệp Integration Test:** Khác với Widget Test headless, plugin trên thiết bị thật lưu tệp thật lên đĩa! Nếu test #1 đã đăng nhập và lưu token, test #2 mở lại sẽ đi thẳng vào Home thay vì màn Login — hãy xóa sạch dữ liệu cục bộ trong `setUp()` / `tearDown()`.

## Trade-offs

- **`integration_test` thuần SDK vs Patrol / Maestro:**
  - *`integration_test` thuần:* Có sẵn trong Flutter SDK, không thêm dependency nặng, hỗ trợ `traceAction` đo frame timeline gốc của Flutter; nhưng bất lực trước hộp thoại quyền OS hoặc WebView bên ngoài.
  - *Patrol / Maestro:* Xử lý trọn vẹn quyền OS, thông báo đẩy và WebView, bù lại cần thiết lập thêm CLI/native runner (đặc biệt trên iOS/CI).

## Lịch sử phát triển

Trước Flutter 1.22 (2020), lập trình viên phải tách kịch bản làm hai tiến trình dùng `flutter_driver` cũ khá bất tiện và không chia sẻ được API `WidgetTester`. Google sau đó hợp nhất thành **`package:integration_test`** sử dụng chung API `testWidgets` quen thuộc. Từ 2023–2026, bên cạnh `integration_test` tích hợp đo hiệu năng qua `traceAction`, cộng đồng Flutter ứng dụng rộng rãi **Patrol** và **Maestro** cho bài toán E2E đa tương tác OS.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [11.1.1 Unit Testing and Mocking](unit_testing_mocking.md), [11.1.2 Widget Testing and Golden Tests](widget_golden_testing.md), [10.2.1 Memory Management and Profiling](../../session_10/performance/memory_profiling.md).
- **Liên quan trực tiếp:**
  - [8.1.1 GoRouter and Navigator 2.0](../../session_08/navigation/go_router_navigator2.md): kiểm chứng luồng điều hướng đa màn hình trong `integration_test`.
  - [8.2.2 Dependency Injection](../../session_08/architecture/dependency_injection.md): dùng `providersLocal` cô lập backend khỏi Integration Test.
- **Học tiếp theo lộ trình:** [11.2.1 Lints, Analysis and Code Style](../quality/lints_analysis_style.md) thiết lập lớp kiểm tra tĩnh, và Session 12 — [12.1.3 CI/CD: Codemagic, GitHub Actions, Fastlane](../../session_12/release/cicd_codemagic_github_fastlane.md) để tự động hóa toàn bộ bộ test.

## Tham khảo

- [Integration testing concepts](https://docs.flutter.dev/testing/integration-tests) & [Performance profiling in integration tests](https://docs.flutter.dev/cookbook/testing/integration/profiling), docs.flutter.dev.
- [Patrol documentation](https://patrol.leancode.co/), LeanCode.
