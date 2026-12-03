---
id: flutter.session11.overview
title: "Session 11 Overview: Testing & Quality"
summary: Tổng quan Session 11 — xây dựng lưới an toàn chất lượng cho ứng dụng Flutter theo kim tự tháp kiểm thử (Unit Test tốc độ mili-giây với Fake/Mocktail, Widget & Golden Test headless với WidgetTester, Integration Test + đo frame timeline và Patrol) kết hợp lớp kiểm soát tĩnh ở thời điểm gõ code (`analysis_options.yaml`, `dart format`, `dart analyze --fatal-infos`).
status: reviewing
difficulty: intermediate
depth: overview
estimated_reading_time: 8 phút
tags: [flutter, testing, quality, overview]
prerequisites: [flutter.architecture.app_architecture_layers, flutter.architecture.dependency_injection, flutter.internals.render_pipeline]
related: [flutter.tooling.devtools_debugging, flutter.performance.build_optimization_const, flutter.architecture.design_patterns_flutter]
downstream: [flutter.testing.unit_testing_mocking]
learning_outcomes:
  - Giải thích được vai trò từng tầng trong Kim tự tháp kiểm thử Flutter (Unit, Widget/Golden, Integration) kết hợp Static Analysis.
  - Phân biệt được tốc độ, phạm vi và chi phí bảo trì giữa Unit Test, Widget Test và Integration Test để phân bổ tỷ lệ hợp lý.
  - Biết khi nào sử dụng Fake tự viết, Mocktail trong Unit/Widget Test và IntegrationTestWidgetsFlutterBinding hoặc Patrol trên thiết bị thật.
  - Thiết kế được quy trình kiểm tra chất lượng tự động trước khi ghép code làm nền cho pipeline CI/CD ở Session 12.
knowledge_gap: >
  Chỉ test thủ công bằng tay hoặc viết ngược kim tự tháp (dựng hàng chục Integration Test chậm chạp trên emulator trong khi bỏ trống Unit Test cho ViewModel/Repository) khiến mỗi lần sửa code không dám refactor; còn bỏ qua cấu hình `analysis_options.yaml` nghiêm ngặt khiến các lỗi `unawaited_futures` hay `cancel_subscriptions` lọt thẳng vào sản phẩm.
---

# Session 11: Testing & Quality

## Giới thiệu

Từ Session 08 và Session 10, chúng ta đã tách ranh giới `Repository`/`ViewModel`, tiêm phụ thuộc qua constructor ([8.2.2 Dependency Injection](../session_08/architecture/dependency_injection.md)) và hiểu từng khung hình của Flutter ([10.1.2 Build, Layout and Paint Pipeline](../session_10/internals/render_pipeline.md)). Session 11 biến toàn bộ sự chuẩn bị kiến trúc đó thành **lưới an toàn tự động**: mọi thay đổi logic, giao diện, hiệu năng hay quy ước mã nguồn đều được kiểm chứng trước khi lên CI/CD (Session 12).

```mermaid
flowchart TB
    subgraph Pyramid["Kim tự tháp Kiểm thử Flutter"]
        direction TB
        E2E["11.1.3 Integration Test & Patrol (Ít — Chạy trên máy/emulator)<br/>Kiểm luồng đầu-cuối, đo frame timeline & quyền OS"]
        WID["11.1.2 Widget Test & Golden Test (Trung bình — Headless Dart VM)<br/>Kiểm tương tác Widget, pump/pumpAndSettle & pixel diff"]
        UNIT["11.1.1 Unit Test & Fake/Mocktail (Nhiều nhất — Vài ms)<br/>Kiểm Domain, Repository, ViewModel/BLoC/Riverpod"]
    end
    LINT["11.2.1 Static Analysis & Lints (0 ms lúc gõ code)<br/>analysis_options.yaml, dart analyze --fatal-infos, dart format"] --> UNIT
    UNIT --> WID --> E2E
```

## Nội dung Session

- **11.1 Testing Pyramid**:
  - [11.1.1 Unit Testing and Mocking](testing/unit_testing_mocking.md): cấu trúc `test` / `group` / `setUp`, chiến lược chọn **Fake** thuần Dart vs **Mock** (`mocktail` / `mockito`), test `Future` / `Stream`, và kiểm thử ViewModel / `Command` / Riverpod `ProviderContainer` / `bloc_test`.
  - [11.1.2 Widget Testing and Golden Tests](testing/widget_golden_testing.md): dựng UI headless với `testWidgets` và `WidgetTester`, phân biệt chính xác `pump()`, `pump(Duration)` và `pumpAndSettle()`, giả lập `DefaultAssetBundle` / locale / kích thước màn hình, cùng `matchesGoldenFile` kiểm soát khác biệt font giữa các hệ điều hành.
  - [11.1.3 Integration Testing and TDD Workflow](testing/integration_tdd.md): chạy luồng thật với `integration_test`, đo đạc jank tự động qua `binding.traceAction`, xử lý giới hạn hộp thoại hệ điều hành bằng Patrol, và quy trình TDD Red → Green → Refactor thực dụng.
- **11.2 Quality**:
  - [11.2.1 Lints, Analysis and Code Style](quality/lints_analysis_style.md): cấu hình `analysis_options.yaml` (`flutter_lints` vs `very_good_analysis`, strict types, exclude file codegen), bộ rule chống bug bất đồng bộ/rò rỉ, `dart format`, `dart analyze --fatal-infos` và custom lint.

## Bản đồ khái niệm từ Android sang Flutter

| Android | Flutter | Học ở |
|---|---|---|
| JUnit 5 + MockK / Fake Repository | `flutter_test` / `test` + `Fake` / `mocktail` / `http.MockClient` | 11.1.1 |
| Compose UI Test (`createComposeRule`) + Paparazzi/Roborazzi | `testWidgets` (`WidgetTester`, `pump`) + `matchesGoldenFile` | 11.1.2 |
| Espresso / UI Automator + Macrobenchmark | `integration_test` (`traceAction`) + Patrol | 11.1.3 |
| ktlint / detekt / Android Lint | `analysis_options.yaml` (`flutter_lints`) + `dart format` + `dart analyze` | 11.2.1 |

## Thứ tự học đề xuất

- **Đi tuần tự 11.1.1 → 11.1.2 → 11.1.3 → 11.2.1.** Bạn cũng có thể đọc **11.2.1** song song ngay khi khởi tạo dự án mới để bật lưới kiểm tra tĩnh cho toàn bộ test và code nghiệp vụ.

## Tiêu chí hoàn thành

Bạn sẵn sàng bước sang Session 12 (CI/CD & Store Operations) khi làm được các việc sau:

- Viết được bộ Unit Test cho ViewModel và Repository bằng Fake hoặc `mocktail` chạy hoàn toàn offline trong vài trăm mili-giây (11.1.1).
- Viết được Widget Test bơm màn hình hoàn chỉnh với Fake Dependency, bấm nút, xử lý spinner vô hạn bằng `pump()` thay vì bị treo `pumpAndSettle()`, và chạy được Golden Test (11.1.2).
- Dựng được ít nhất một Integration Test cho luồng người dùng cốt lõi kèm đo timeline tự động (11.1.3).
- Cấu hình được `analysis_options.yaml` với strict type checks và chạy sạch `dart format` + `dart analyze --fatal-infos` (11.2.1).

## Học tiếp

- [12.1.3 CI/CD: Codemagic, GitHub Actions, Fastlane](../session_12/release/cicd_codemagic_github_fastlane.md): đưa toàn bộ lệnh `dart format --output=none --set-exit-if-changed`, `dart analyze --fatal-infos` và `flutter test` lên pipeline chạy tự động ở mỗi Pull Request.

## Tham khảo

- [Testing Flutter apps](https://docs.flutter.dev/testing/overview), docs.flutter.dev.
- [Customizing static analysis](https://dart.dev/tools/analysis), dart.dev.
- [compass_app tests](https://github.com/flutter/samples/tree/main/compass_app/app/test), flutter/samples.
