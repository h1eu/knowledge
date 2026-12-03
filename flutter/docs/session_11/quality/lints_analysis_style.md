---
id: flutter.quality.lints_analysis_style
title: Lints, Analysis and Code Style
summary: "Static analysis phát hiện bug và sự lệch chuẩn phong cách ngay lúc gõ code (0 ms runtime) thông qua `analysis_options.yaml` (`flutter_lints` / `very_good_analysis`), strict type checks (`strict-casts`, `strict-inference`, `strict-raw-types`), rule chống rò rỉ (`unawaited_futures`, `cancel_subscriptions`) cùng cặp lệnh CI `dart format --output=none --set-exit-if-changed` và `dart analyze --fatal-infos`."
status: reviewing
difficulty: intermediate
depth: standard
estimated_reading_time: 18 phút
tags: [flutter, quality, lints, analyzer, dart-format]
prerequisites: [flutter.setup.flutter_cli_fvm, flutter.tooling.pub_package_management, flutter.performance.build_optimization_const]
related: [flutter.testing.unit_testing_mocking, flutter.testing.widget_golden_testing]
learning_outcomes:
  - Giải thích được vai trò của Dart Analyzer, bộ lint mặc định (flutter_lints) và bộ quy tắc mở rộng (very_good_analysis) trong analysis_options.yaml.
  - Thiết kế được file analysis_options.yaml với strict type checks, danh sách exclude codegen và các rule ngăn ngừa lỗi bất đồng bộ/rò rỉ tài nguyên.
  - Áp dụng được bộ lệnh dart format, dart analyze --fatal-infos và dart fix --apply để kiểm soát chất lượng code nhất quán cho cả team.
  - Nhận diện được những nhầm lẫn phổ biến như bỏ qua cảnh báo info làm tích tụ nợ kỹ thuật hoặc tắt rule toàn cục thay vì xử lý đúng kiểu dữ liệu.
knowledge_gap: >
  Để `dart analyze` báo hàng trăm dòng `info` rồi mặc kệ không sửa khiến các lỗi nghiêm trọng thật (`unawaited_futures`, `cancel_subscriptions`, `use_build_context_synchronously`) bị chìm nghỉm; hoặc không cấu hình `exclude` cho `*.g.dart`/`*.freezed.dart` làm trình phân tích tốn thời gian kiểm tra file sinh tự động.
---

# Lints, Analysis and Code Style

## Vấn đề cần giải quyết

Unit Test và Widget Test chỉ kiểm tra được những gì bạn đã viết test. Còn hàng loạt vấn đề âm thầm ngay trong lúc viết code mỗi ngày:

1. Một hàm `Future` quan trọng được gọi mà quên `await` (`unawaited_futures`), khiến lỗi không bao giờ lọt vào `try/catch`!
2. Một `StreamSubscription` hoặc `AnimationController` tạo ra mà quên hủy ở `dispose()` (`cancel_subscriptions`, `close_sinks`).
3. Mỗi thành viên trong team format dấu phẩy cuối dòng và sắp xếp import khác nhau, làm git diff trong Pull Request đầy thay đổi thừa.

**Dart Analyzer**, **Linter (`analysis_options.yaml`)** và **`dart format`** bắt toàn bộ các lỗi này ngay tại IDE trong `0 ms` runtime và chặn cứng trên CI trước khi ghép code.

## Sau khi học xong

- Giải thích được vai trò của Dart Analyzer, bộ lint mặc định (flutter_lints) và bộ quy tắc mở rộng (very_good_analysis) trong analysis_options.yaml.
- Thiết kế được file analysis_options.yaml với strict type checks, danh sách exclude codegen và các rule ngăn ngừa lỗi bất đồng bộ/rò rỉ tài nguyên.
- Áp dụng được bộ lệnh dart format, dart analyze --fatal-infos và dart fix --apply để kiểm soát chất lượng code nhất quán cho cả team.
- Nhận diện được những nhầm lẫn phổ biến như bỏ qua cảnh báo info làm tích tụ nợ kỹ thuật hoặc tắt rule toàn cục thay vì xử lý đúng kiểu dữ liệu.

## Lints, Analysis and Code Style là gì?

Hệ thống chất lượng tĩnh của Dart/Flutter gồm ba công cụ chuẩn tích hợp sẵn trong SDK ([2.1.1 Flutter CLI and FVM](../../session_02/setup/flutter_cli_fvm.md)):
- **Dart Analyzer:** Trình kiểm tra kiểu tĩnh và luồng điều khiển (null safety, kiểu trả về, unreachable code) chạy liên tục trong IDE qua Analysis Server.
- **Linter (`analysis_options.yaml`):** Bộ quy tắc kiểm tra phong cách và bẫy logic (`flutter_lints`, `very_good_analysis`, hoặc custom lint như `riverpod_lint`) chạy trên chính engine Analyzer.
- **Formatter (`dart format`):** Trình chuẩn hóa định dạng mã nguồn duy nhất theo chuẩn chính thức của Dart (từ Dart 3.7 áp dụng *tall-style* tự động ngắt dòng thông minh mà không cần lạm dụng dấu phẩy thừa).

```mermaid
flowchart LR
    Code["Mã nguồn Dart + analysis_options.yaml"] --> Fmt["(1) dart format<br/>--output=none --set-exit-if-changed ."]
    Fmt -->|"Chuẩn định dạng"| An["(2) dart analyze --fatal-infos<br/>Strict Types + Lints + Ignore codegen"]
    An -->|"0 errors / 0 warnings / 0 infos"| Test["(3) flutter test<br/>Chạy Unit & Widget Test"]
```

## Cách hoạt động

### 1. Cấu trúc chuẩn của `analysis_options.yaml`

Một file `analysis_options.yaml` cấp sản phẩm thường gồm 3 khối:

1. **Bộ nền (`include:`):**
   - `package:flutter_lints/flutter.yaml`: bộ mặc định nhẹ nhàng của Flutter team. Lưu ý từ **`flutter_lints` 5.0+**, 3 rule `prefer_const_*` đã được gỡ khỏi bộ mặc định để giảm nhiễu cảnh báo (như đã nhắc ở [3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md)), nhưng bạn hoàn toàn có thể bật lại thủ công nếu muốn siết theo [10.2.2 Build Cost Optimization and Const](../../session_10/performance/build_optimization_const.md).
   - `package:very_good_analysis/analysis_options.yaml`: chặt hơn nhiều (kích hoạt hầu hết strict rules + yêu cầu `public_member_api_docs` nếu muốn).
2. **Chế độ kiểm tra kiểu chặt (`analyzer.language`):**
   - `strict-casts: true`: cấm ép ngầm `dynamic` sang kiểu cụ thể (hay gặp khi đọc `jsonDecode` chưa ép kiểu an toàn!).
   - `strict-inference: true`: cấm Dart tự suy `List<dynamic>` hay `Map<dynamic, dynamic>` khi thiếu generic.
   - `strict-raw-types: true`: bắt buộc ghi rõ generic cho kiểu tổng quát (vd `List<String>` thay vì `List` trần).
   - Kèm `exclude:` cho các file sinh tự động (`**/*.g.dart`, `**/*.freezed.dart`) để tránh báo lint trên code do `build_runner` tạo ra.
3. **Rule phòng ngừa bug thực chiến (`linter.rules`):**
   - `unawaited_futures` (bắt buộc `await` hoặc ghi rõ `unawaited(...)`).
   - `cancel_subscriptions` & `close_sinks` (phát hiện rò rỉ ngay lúc viết `State`!).
   - `use_build_context_synchronously` (cảnh báo dùng `context` sau `await` mà chưa kiểm tra `mounted`).

### 2. Custom Lint và Bộ lệnh kiểm soát chất lượng

- **Custom Lint (`custom_lint` + `riverpod_lint` / `bloc_lint`):** Bổ sung các rule hiểu đặc thù từng framework (ví dụ `riverpod_lint` nhắc không tạo Provider bên trong widget hoặc cảnh báo thiếu `ref.watch` đúng chỗ).
- **`dart fix --apply`:** Tự động áp dụng hàng loạt bản vá an toàn cho các quy tắc nâng cấp cú pháp khi bạn nâng version Flutter SDK mới.

#### Ví dụ: cấu hình `analysis_options.yaml` chuẩn production và cổng kiểm tra 3 bước

**Bài toán:** Một dự án Flutter mới khởi tạo đang dùng `flutter_lints` mặc định nhưng vẫn để lọt ép kiểu `dynamic` từ JSON và quên `await` vài lời gọi lưu cache. Cần nâng cấp `analysis_options.yaml` siết chặt kiểu dữ liệu, loại trừ file codegen, và chốt chuỗi lệnh kiểm tra trước khi tạo Pull Request.

**Luồng chạy:**

1. Kiểm tra định dạng mã nguồn toàn repo bằng `dart format --output=none --set-exit-if-changed .` để đảm bảo mọi file đã format đúng chuẩn.
2. Cấu hình `analysis_options.yaml` bật `strict-casts`, `strict-inference`, `strict-raw-types`, `exclude` file codegen và nâng `unawaited_futures`/`cancel_subscriptions` thành `error`/`warning`, rồi chạy `dart analyze --fatal-infos` để không cho phép bất kỳ cảnh báo `info` nào lọt qua.
3. Chỉ khi cả bước tĩnh (1) và (2) đều xanh mới chạy tiếp `flutter test` trước khi mở PR.

```mermaid
sequenceDiagram
    participant Dev as Lập trình viên / PR Check
    participant Fmt as dart format
    participant Analyzer as dart analyze (analysis_options.yaml)
    participant Test as flutter test

    Dev->>Fmt: (1) Kiểm tra format (--set-exit-if-changed)
    Fmt-->>Dev: Exit 0 (100% file đúng chuẩn)
    Dev->>Analyzer: (2) dart analyze --fatal-infos (strict types + lints)
    Analyzer-->>Dev: Exit 0 (0 errors, 0 warnings, 0 infos)
    Dev->>Test: (3) flutter test (Unit & Widget Test)
    Test-->>Dev: Sẵn sàng mở Pull Request!
```

**Code:**

```yaml
# analysis_options.yaml
include: package:flutter_lints/flutter.yaml

analyzer:
  exclude:
    - "**/*.g.dart"                                                # (2) Bỏ qua file sinh tự động từ build_runner
    - "**/*.freezed.dart"
  language:
    strict-casts: true                                             # (2) Cấm ép ngầm dynamic → T
    strict-inference: true                                         # (2) Cấm tự suy ra dynamic khi thiếu type
    strict-raw-types: true                                         # (2) Bắt buộc khai báo kiểu generic đầy đủ
  errors:
    unawaited_futures: error                                       # (2) Nâng lên lỗi biên dịch logic ngay ở analyze
    cancel_subscriptions: error
    use_build_context_synchronously: error

linter:
  rules:
    - unawaited_futures
    - cancel_subscriptions
    - close_sinks
    - prefer_final_locals
    - prefer_const_constructors                                    # Bật lại nếu team muốn ép const nhất quán
```

```bash
# Chuỗi kiểm tra local trước khi push (hoặc đặt trong CI step)
dart format --output=none --set-exit-if-changed .                  # (1) Dừng ngay nếu có file chưa format
dart analyze --fatal-infos                                         # (2) Coi mọi info như lỗi để không tích nợ kỹ thuật
flutter test                                                       # (3) Chạy toàn bộ Unit & Widget Test
```

**Kết quả:** Bất kỳ dòng code nào quên `await`, quên `cancel()` subscription hoặc để lọt kiểu `dynamic` ngầm định đều bị IDE gạch đỏ ngay khi gõ và bị lệnh `dart analyze --fatal-infos` chặn đứng với exit code khác `0`.

## Ví dụ thực tế

1. **Khi thực sự cố ý không `await` một Future (vd gửi log analytics nền):** Thay vì tắt rule `unawaited_futures`, hãy import `dart:async` và bọc bằng `unawaited(analytics.logView(tripId));` để thể hiện rõ chủ đích với đồng đội và Analyzer.
2. **Dọn tự động mã nguồn cũ khi nâng Flutter SDK:** Chạy `dart fix --dry-run` để xem trước danh sách thay đổi (vd chuyển API deprecated sang bản mới), rồi `dart fix --apply` để sửa đồng loạt an toàn.

## Khi nào nên và không nên dùng

- **Luôn thiết lập `analysis_options.yaml` chặt từ ngày đầu** (tối thiểu `strict-casts` + `unawaited_futures` + `cancel_subscriptions`) và chạy `dart format` + `dart analyze --fatal-infos` tự động trên CI.
- **Không nên bật máy móc tất cả 200+ lint trên dự án cũ một lượt** (gây hàng nghìn lỗi làm team chỉ muốn dùng `// ignore_for_file:` khắp nơi); với repo legacy, hãy bật dần từng rule theo module hoặc ưu tiên nhóm rule chống bug (`errors:` trước, style sau).

## Sai lầm thường gặp

1. **Dùng `// ignore_for_file: ...` tràn lan đầu file để "qua mặt" Analyzer:** Thay vì xử lý nguyên nhân gốc (kiểu `dynamic` hoặc quên `await`), lạm dụng `ignore_for_file` tắt luôn bảo vệ cho mọi dòng code viết thêm sau này trong cùng file. Nếu thật sự có ngoại lệ hẹp, chỉ dùng `// ignore: rule_name` trên **đúng 1 dòng** kèm comment giải thích vì sao.
2. **Quên thêm `--fatal-infos` trên CI:** Mặc định `dart analyze` chỉ trả về mã lỗi khác `0` khi có `error` (hoặc `warning` nếu thêm `--fatal-warnings`), còn hàng loạt cảnh báo `info` (bao gồm phần lớn các lint rule!) vẫn cho pipeline đi qua xanh rờn.
3. **Không cấu hình `page_width` hoặc thống nhất phiên bản Dart SDK khi chạy `dart format`:** Từ Dart 3.7 (Formatter tall-style), cách ngắt dòng thay đổi theo độ dài dòng mặc định `80` ký tự và phiên bản `sdk:` trong `pubspec.yaml` — cả team phải dùng chung dải Dart SDK (qua FVM ở [2.1.1 Flutter CLI and FVM](../../session_02/setup/flutter_cli_fvm.md)) để `dart format` ra kết quả giống hệt nhau.

## Trade-offs

- **`flutter_lints` + chọn lọc rule vs `very_good_analysis`:**
  - *`flutter_lints` + vài rule cốt lõi:* Cân bằng tốt, ít xung đột phong cách, dễ onboard thành viên mới.
  - *`very_good_analysis`:* Cực kỳ kỷ luật và đồng nhất cho team lớn / thư viện công khai, nhưng có thể gây ngợp vì nhiều rule khắt khe (như `lines_longer_than_80_chars`, `public_member_api_docs`).

## Lịch sử phát triển

Trước Dart 2.14, hệ sinh thái dùng `pedantic` của Google hoặc `effective_dart`. Năm **2021**, Google chính thức thống nhất sang **`lints`** và **`flutter_lints`** làm chuẩn mặc định cho `flutter create`. Tới **2025–2026** (`flutter_lints` 5.0+ và Dart 3.7+), bộ mặc định tinh giản bớt các rule phong cách quá ồn ào như `prefer_const_constructors`, đồng thời **`dart format`** chuyển sang bộ định dạng **tall-style** dựa trên ràng buộc `sdk:` trong `pubspec.yaml`.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [Session 11 Overview](../index.md), [2.1.1 Flutter CLI and FVM](../../session_02/setup/flutter_cli_fvm.md) (`dart analyze`, `dart format`, `dart fix`), [10.2.2 Build Cost Optimization and Const](../../session_10/performance/build_optimization_const.md) (`prefer_const_constructors`).
- **Liên quan trực tiếp:**
  - [11.1.1 Unit Testing and Mocking](../testing/unit_testing_mocking.md) & [11.1.2 Widget Testing and Golden Tests](../testing/widget_golden_testing.md): áp dụng cùng `analysis_options.yaml` cho cả thư mục `test/`.
- **Học tiếp theo lộ trình:** Session 12 — [12.1.3 CI/CD: Codemagic, GitHub Actions, Fastlane](../../session_12/release/cicd_codemagic_github_fastlane.md) để đưa bước format → analyze → test thành cổng gác tự động trên GitHub Actions / Codemagic.

## Tham khảo

- [Customizing static analysis](https://dart.dev/tools/analysis) & [Linter rules catalog](https://dart.dev/tools/linter-rules), dart.dev.
- Packages: [`flutter_lints`](https://pub.dev/packages/flutter_lints) & [`very_good_analysis`](https://pub.dev/packages/very_good_analysis), pub.dev.
- [Dart 3.7 tall-style formatting](https://dart.dev/tools/dart-format), dart.dev.
