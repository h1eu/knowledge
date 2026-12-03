---
id: flutter.tooling.pub_package_management
title: pub.dev and Package Management
summary: Hệ thống quản lý gói của Dart/Flutter xoay quanh kho trung tâm pub.dev, tệp kê khai `pubspec.yaml`, bộ giải ràng buộc phiên bản Pubgrub và tệp khóa `pubspec.lock`. Nắm vững Semantic Versioning (đặc biệt quy tắc caret `^` với bản `0.x.y`), sự khác biệt giữa Dart package và Flutter plugin, Pub Workspaces cho monorepo và tiêu chí đánh giá độ tin cậy package giúp giữ cây dependency ổn định khi dự án mở rộng.
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 24 phút
tags: [flutter, session-02, pub, pubspec, package-management, semver, pubgrub, workspaces]
prerequisites: [flutter.setup.flutter_cli_fvm, flutter.setup.ides_setup]
related: [flutter.session02.overview, flutter.tooling.devtools_debugging, flutter.networking.http_rest_dio, flutter.networking.json_serialization_codegen]
learning_outcomes:
  - Giải thích được cấu trúc của `pubspec.yaml`, cơ chế Semantic Versioning (`^`) và cách bộ giải phiên bản Pubgrub tìm ra bộ package tương thích.
  - Phân biệt được vai trò của `dependencies`, `dev_dependencies`, `dependency_overrides`, cũng như khi nào bắt buộc phải commit `pubspec.lock` lên Git.
  - Phân biệt được Dart package thuần túy với Flutter plugin (bao gồm kiến trúc federated plugin) và biết cách đánh giá chất lượng một package trên pub.dev.
  - Áp dụng được các lệnh `flutter pub` hằng ngày (add, outdated, deps, upgrade) và thiết lập được Pub Workspaces cho dự án monorepo nhiều package.
knowledge_gap: >
  Quản lý package theo cảm tính dẫn đến việc thêm dependency rác làm phình kích thước app hoặc kéo theo native plugin không hỗ trợ đủ nền tảng; hiểu sai ký hiệu `^0.x.y` khiến chỉ một lần `pub upgrade` làm gãy API hàng loạt; không commit `pubspec.lock` trong app làm các máy và CI build ra hai bộ phiên bản khác nhau; hoặc lạm dụng `dependency_overrides` lâu dài rồi gặp lỗi runtime khó hiểu.
---

# pub.dev and Package Management

## Vấn đề cần giải quyết

Không một ứng dụng Flutter thực tế nào chỉ dùng thuần SDK gốc: bạn cần package để gọi mạng (`dio`, `http`), sinh code JSON (`freezed`, `build_runner`), lưu trữ bảo mật hay hiển thị SVG. Khi số lượng package tăng từ vài thư viện lên vài chục thư viện, bốn vấn đề điển hình xuất hiện:

1. **Xung đột phiên bản bắc cầu (Transitive dependency conflict):** Bạn muốn nâng cấp package `A`, nhưng package `B` lại đang khóa chặt phiên bản cũ của thư viện `C` dùng chung → `flutter pub get` báo lỗi giải phiên bản không thành công (*version solving failed*).
2. **Mỗi máy cài ra một phiên bản thư viện khác nhau:** Trên máy dev mọi thứ chạy êm, lên CI tự động kéo bản vá mới hơn của một package phụ thuộc và làm gãy build.
3. **Chọn nhầm thư viện kém chất lượng hoặc thiếu nền tảng:** Kéo một plugin trên `pub.dev` về viết xong tính năng trên Android, tới lúc build iOS hoặc Web mới phát hiện plugin đó chỉ hỗ trợ Android hoặc đã bị tác giả bỏ rơi 3 năm.
4. **Sao chép `pubspec.yaml` ở dự án có nhiều module nội bộ:** Monorepo gồm `app`, `core_network`, `design_system` dùng lệch phiên bản `intl` hoặc `riverpod` giữa các gói.

Để kiểm soát chặt chẽ tầng thư viện như Gradle Version Catalog bên Android, cần hiểu rõ cách `pub` giải quyết ràng buộc phiên bản và cấu trúc `pubspec.yaml`.

## Sau khi học xong

- Giải thích được cấu trúc của `pubspec.yaml`, cơ chế Semantic Versioning (`^`) và cách bộ giải phiên bản Pubgrub tìm ra bộ package tương thích.
- Phân biệt được vai trò của `dependencies`, `dev_dependencies`, `dependency_overrides`, cũng như khi nào bắt buộc phải commit `pubspec.lock` lên Git.
- Phân biệt được Dart package thuần túy với Flutter plugin (bao gồm kiến trúc federated plugin) và biết cách đánh giá chất lượng một package trên pub.dev.
- Áp dụng được các lệnh `flutter pub` hằng ngày (add, outdated, deps, upgrade) và thiết lập được Pub Workspaces cho dự án monorepo nhiều package.

## pub.dev and Package Management là gì?

**`pub.dev`** là kho lưu trữ package chính thức của hệ sinh thái Dart và Flutter, còn **`pub`** (gọi qua `flutter pub` hoặc `dart pub`) là trình quản lý gói sử dụng tệp kê khai **`pubspec.yaml`** và thuật toán **Pubgrub** để giải quyết các ràng buộc phiên bản tương thích rồi đóng băng kết quả vào **`pubspec.lock`**.

**Mental model: hợp đồng nguyên vật liệu và biên bản chốt lô.** Hãy xem **`pubspec.yaml`** là **bản yêu cầu khoảng tiêu chuẩn** (tôi cần linh kiện `dio` bản từ `5.0.0` trở lên miễn chưa tới `6.0.0`); **`Pubgrub`** là **nhân viên kiểm tra kho** tìm bộ linh kiện thỏa mãn toàn bộ yêu cầu chéo nhau của mọi bộ phận; còn **`pubspec.lock`** là **biên bản chốt đúng số lô thực tế** (chính xác tới từng bản vá `5.11.1`) để cả xưởng sản xuất và máy đóng gói CI xuất ra sản phẩm giống hệt nhau.

```mermaid
flowchart LR
    YAML["pubspec.yaml<br/>Ràng buộc phiên bản (^5.0.0, git, path)"] --> PUB["Pubgrub Solver<br/>(flutter pub get)"]
    PUB <-->|"Tra cứu metadata & version"| REG[("pub.dev Registry")]
    PUB -->|"Ghi bản chốt chính xác"| LOCK["pubspec.lock<br/>(Commit cho App, bỏ qua cho Library)"]
    PUB -->|"Tải & cache vào ~/.pub-cache"| CFG[".dart_tool/package_config.json<br/>(Để Dart Compiler & IDE đọc)"]
```

## Cách hoạt động

### 1. Cấu trúc tệp `pubspec.yaml` và các loại nguồn package

Một tệp `pubspec.yaml` chuẩn của ứng dụng Flutter chia làm năm khối chính:

```yaml
name: travel_planner
description: Ứng dụng mẫu minh họa cấu trúc pubspec.yaml.
publish_to: 'none' # Khóa không cho vô tình publish app nội bộ lên pub.dev
version: 1.2.0+15  # 1.2.0 là version name; +15 là build number (versionCode)

environment:
  sdk: ^3.6.0      # Ràng buộc phiên bản Dart SDK tối thiểu

dependencies:
  flutter:
    sdk: flutter   # Gói đi kèm trực tiếp từ Flutter SDK hiện tại
  dio: ^5.0.0      # Từ pub.dev (caret syntax)
  core_ui:
    path: ../packages/core_ui # Package cục bộ trong cùng repo
  custom_logger:
    git:
      url: https://github.com/example/custom_logger.git
      ref: v1.0.4  # Nên ghim tag hoặc commit hash, tránh ghim tên nhánh main

dev_dependencies:
  flutter_test:
    sdk: flutter
  build_runner: ^2.4.0 # Chỉ dùng lúc codegen / test, KHÔNG đóng gói vào binary app

flutter:
  uses-material-design: true
  assets:
    - assets/images/ # Học chi tiết ở 3.2.2 Assets, Fonts and Images
```

Điểm cần phân biệt dứt khoát:

- **`dependencies`:** Các gói chạy cùng người dùng cuối trong bản phát hành (HTTP client, state management, database).
- **`dev_dependencies`:** Các công cụ chỉ phục vụ lúc lập trình, sinh code hoặc chạy test (`flutter_lints`, `build_runner`, `mockito`). Chúng **không** làm tăng dung lượng app phát hành.
- **`dependency_overrides`:** Mệnh lệnh cưỡng bức ghi đè phiên bản của một gói phụ thuộc (bỏ qua cảnh báo xung đột của Pubgrub). Chỉ dùng **tạm thời** khi chờ tác giả thư viện cập nhật bản vá, vì nó có thể tạo lỗi runtime nếu API thật không tương thích.

### 2. Semantic Versioning (`^`) và bộ giải phiên bản Pubgrub

Dart tuân theo chuẩn **Semantic Versioning (`MAJOR.MINOR.PATCH`)**:
- Tăng `MAJOR` (`1.x` → `2.0.0`): Có thay đổi phá vỡ tương thích ngược (breaking changes).
- Tăng `MINOR` (`1.2.x` → `1.3.0`): Thêm tính năng mới, vẫn tương thích ngược.
- Tăng `PATCH` (`1.2.3` → `1.2.4`): Sửa lỗi nhỏ, tương thích ngược.

Cú pháp caret **`^`** (ví dụ `^5.4.0`) có nghĩa là `>=5.4.0 <6.0.0`. **Tuy nhiên, có một ngoại lệ cực kỳ quan trọng với các package bản `0.x.y`:**

| Khai báo trong `pubspec.yaml` | Khoảng phiên bản tương đương | Ý nghĩa thực tế |
|---|---|---|
| `^1.2.3` | `>=1.2.3 <2.0.0` | Chấp nhận các bản `1.x` mới hơn |
| `^0.5.1` | `>=0.5.1 <0.6.0` | **Khóa ở `0.5.x`!** Không tự nhảy lên `0.6.0` vì trước bản `1.0.0`, thay đổi `0.5 → 0.6` được phép chứa breaking change |
| `^0.0.3` | `>=0.0.3 <0.0.4` | Khóa cứng ở đúng bản `0.0.3` |

Khi bạn chạy `flutter pub get`:
1. **Pubgrub** (thuật toán giải xung đột do Natalie Weizenbaum thiết kế cho Dart pub) đọc toàn bộ cây phụ thuộc trực tiếp lẫn bắc cầu.
2. Nếu đã có tệp `pubspec.lock` và các phiên bản ghi trong đó vẫn thỏa `pubspec.yaml`, `pub get` **giữ nguyên bản trong lockfile** — không tự nâng cấp.
3. Nếu không có đường nào thỏa mãn đồng thời mọi package, Pubgrub in ra chuỗi suy luận nhân-quả chỉ rõ chính xác hai package nào đang xung đột ở phiên bản nào để bạn xử lý.

> [!IMPORTANT]
> **Quy tắc vàng về `pubspec.lock`:** Với **ứng dụng (app)**, **bắt buộc phải commit `pubspec.lock` vào Git** để toàn bộ team và CI build ra cùng một tập phiên bản. Ngược lại, với **thư viện/package chia sẻ lên pub.dev**, **không commit `pubspec.lock`** để người dùng thư viện tự giải quyết phiên bản mới nhất tương thích với app của họ.

#### Ví dụ: chẩn đoán và nâng cấp dependency an toàn với `pub outdated` và `pub deps`

**Bài toán:** Dự án của bạn đã chạy ổn định 6 tháng, nay bạn muốn nâng cấp các package lên bản mới nhưng không chắc package nào bị kẹt bởi một package khác, và bản nào sẽ gây breaking change.

**Luồng chạy:**

1. Chạy `flutter pub outdated` để xem 4 cột trạng thái: `Current` (đang dùng trong `pubspec.lock`), `Upgradable` (nâng được mà không sửa `pubspec.yaml`), `Resolvable` (nâng được nếu nới constraint), `Latest` (bản mới nhất trên `pub.dev`).
2. Dùng `flutter pub deps --style=compact` để kiểm tra xem package nào đang ghim chặt gói bạn muốn nâng (dependency bắc cầu).
3. Chạy `flutter pub upgrade` để chỉ cập nhật trong giới hạn an toàn, hoặc `flutter pub upgrade --major-versions` khi chủ động muốn nâng phiên bản lớn (lệnh này tự sửa `pubspec.yaml` và cập nhật `pubspec.lock`).

```mermaid
sequenceDiagram
    participant Dev as Lập trình viên
    participant CLI as flutter pub
    participant Lock as pubspec.lock
    participant Yaml as pubspec.yaml
    Dev->>CLI: (1) flutter pub outdated
    CLI-->>Dev: Báo Current vs Upgradable vs Resolvable vs Latest
    Dev->>CLI: (2) flutter pub deps
    CLI-->>Dev: Chỉ ra gói trung gian đang khóa phiên bản cũ
    Dev->>CLI: (3) flutter pub upgrade (hoặc --major-versions)
    CLI->>Yaml: Cập nhật constraint (nếu dùng --major-versions)
    CLI->>Lock: Ghi bộ phiên bản mới đã giải thành công
```

**Code (lệnh thực thi hằng ngày):**

```bash
# Thêm package vào dependencies hoặc dev_dependencies mà không phải gõ tay vào yaml
flutter pub add dio
flutter pub add --dev build_runner mocktail

# (1) Xem bảng tình trạng cũ/mới và nguyên nhân bị kẹt nâng cấp
flutter pub outdated

# (2) Xem cây phụ thuộc: ai đang kéo package nào vào dự án
flutter pub deps --style=compact

# (3) Nâng cấp trong phạm vi `^` hiện tại (an toàn)
flutter pub upgrade

# (3b) Nâng vượt bản Major và tự động cập nhật lại constraint trong pubspec.yaml
flutter pub upgrade --major-versions
```

**Kết quả:** Bảng `flutter pub outdated` phân tách rạch ròi gói nào nâng được ngay (`Upgradable`) và gói nào cần kiểm tra breaking change trước khi nâng (`Resolvable`), giúp quá trình bảo trì không bao giờ phải "nâng mù".

### 3. Dart Package vs Flutter Plugin và Pub Workspaces

Trên `pub.dev`, hai khái niệm hay bị gọi chung là "package" thực chất khác nhau về bản chất kiến trúc:

| Loại | Định nghĩa | Ví dụ điển hình | Chi phí bảo trì native |
|---|---|---|---|
| **Dart Package** | Viết 100% bằng code Dart (có thể dùng Flutter widget), không đụng vào mã native của hệ điều hành | `dio`, `riverpod`, `equatable`, `intl` | **Không có** — chạy mọi nền tảng Dart/Flutter hỗ trợ |
| **Flutter Plugin** | Gói có chứa cả code Dart lẫn mã native (Kotlin/Java, Swift/ObjC, C++, JS) giao tiếp qua Platform Channels / FFI | `camera`, `shared_preferences`, `geolocator`, `firebase_messaging` | **Cao** — phụ thuộc phiên bản Gradle, CocoaPods, quyền hệ điều hành và danh sách platform hỗ trợ |

Với các plugin lớn hỗ trợ nhiều nền tảng, Flutter sử dụng mô hình **Federated Plugin**: tách thành `plugin` (API mặt tiền cho app), `plugin_platform_interface` (hợp đồng chung), và các gói cài đặt riêng cho từng nền tảng (`plugin_android`, `plugin_ios`, `plugin_web`). Nhờ vậy, cộng đồng có thể đóng góp hỗ trợ Linux/Windows mà không cần sửa gói Android/iOS.

Từ **Dart 3.5 / 3.6**, hệ sinh thái chính thức hỗ trợ **Pub Workspaces** cho các dự án monorepo nhiều package nội bộ: chỉ cần khai báo danh sách `workspace:` ở `pubspec.yaml` gốc và `resolution: workspace` ở từng package con, toàn bộ workspace sẽ dùng chung **một `pubspec.lock` duy nhất** và chạy `flutter pub get` một lần cho tất cả.

```yaml
# pubspec.yaml ở thư mục gốc monorepo (Pub Workspaces)
name: _
publish_to: none
environment:
  sdk: ^3.6.0
workspace:
  - apps/mobile_app
  - packages/core_network
  - packages/design_system
```

```yaml
# packages/core_network/pubspec.yaml — Package con tham gia workspace chung
name: core_network
environment:
  sdk: ^3.6.0
resolution: workspace
dependencies:
  dio: ^5.0.0
```

### 4. Tiêu chí đánh giá một package trên `pub.dev`

Trước khi thêm bất kỳ package nào vào dự án thật, cần rà nhanh 5 tín hiệu ngay trên trang `pub.dev` của package đó:

1. **Tag nền tảng (`ANDROID`, `IOS`, `WEB`, `MACOS`...):** Đảm bảo gói hỗ trợ đủ các nền tảng sản phẩm của bạn nhắm tới.
2. **Verified Publisher & Flutter Favorite:** Badge người phát hành đã xác minh (như `dart.dev`, `flutter.dev`, `fluttercommunity.dev`) và danh hiệu *Flutter Favorite* cho thấy gói đạt chuẩn chất lượng và được bảo trì nghiêm túc.
3. **Pub Points & Downloads:** Điểm đánh giá tự động (tối đa 160 điểm) về phân tích tĩnh, null safety, tài liệu API và tương thích phiên bản Dart/Flutter mới.
4. **Ngày phát hành gần nhất & Issue tracker trên GitHub:** Một plugin native không có commit hay release nào suốt 1–2 năm rất dễ vỡ với bản Xcode/Android Gradle Plugin mới.
5. **So sánh độ nặng dependency kéo theo:** Xem tab **Dependencies** trên `pub.dev` — một tiện ích nhỏ không nên kéo theo cả một rừng package phụ thuộc nặng nề.

## Ví dụ thực tế

1. **Chuyển đổi tư duy từ Android Gradle (`libs.versions.toml`):** Nếu Android dùng Version Catalog để đồng bộ phiên bản giữa `:app`, `:core-network` và `:feature-home`, thì trong Flutter **Pub Workspaces** (`workspace:` + `resolution: workspace`) giải quyết đúng bài toán đó với một lockfile duy nhất cho cả repo.
2. **Ghim phiên bản tạm khi phát hiện bug từ thư viện ngoài:** Khi một bản vá `5.1.2` của thư viện `A` vô tình gây crash, bạn có thể tạm ghim cứng `A: 5.1.1` (bỏ dấu `^`) trong `pubspec.yaml` kèm comment giải thích link issue GitHub, rồi mở lại dấu `^` khi bản `5.1.3` ra mắt.

## Khi nào nên và không nên dùng

- **Nên thêm package từ `pub.dev`** cho các bài toán nền tảng phức tạp, dễ sai sót hoặc tốn công bảo trì lâu dài (HTTP client, mã hóa/lưu trữ an toàn, SVG, codegen JSON, định dạng đa ngôn ngữ `intl`).
- **Không nên thêm package** chỉ cho những tiện ích vài chục dòng có thể tự viết sạch sẽ bằng Dart chuẩn (ví dụ kiểm tra định dạng email, format ngày đơn giản khi không cần full locale, hay các wrapper UI quá nhỏ), để tránh phụ thuộc bên thứ ba và giảm rủi ro xung đột khi nâng cấp Flutter SDK.

## Sai lầm thường gặp

1. **Thêm `pubspec.lock` vào `.gitignore` cho một dự án app:** Hậu quả là bản build trên máy dev và máy CI dùng hai phiên bản package khác nhau, gây lỗi khó tái hiện. **Cách sửa:** Luôn commit `pubspec.lock` với app; chỉ ignore với library/package phát hành lên `pub.dev`.
2. **Để `dependency_overrides` tồn tại vĩnh viễn:** Ghi đè phiên bản giúp qua mặt lỗi `pub get` trước mắt, nhưng bỏ qua kiểm tra tương thích của Pubgrub nên có thể ném lỗi `NoSuchMethodError` lúc chạy. **Cách sửa:** Chỉ dùng tạm và gắn TODO gỡ bỏ ngay khi các gói liên quan cập nhật đồng bộ.
3. **Nhầm `dev_dependencies` vào `dependencies` (hoặc ngược lại):** Đưa `mockito` hoặc `build_runner` vào `dependencies` làm nặng app và kéo thư viện phản xạ/test vào mã sản phẩm; ngược lại đưa một annotation runtime (như `json_annotation`) vào `dev_dependencies` làm app không biên dịch được ở Release.
4. **Sửa tay file sinh trong `.dart_tool/` hoặc `~/.pub-cache/`:** Những thay đổi đó sẽ bị ghi đè ngay ở lần `flutter pub get` kế tiếp. Nếu cần sửa một thư viện ngoài, hãy fork về repo riêng hoặc trỏ tạm qua `path:`/`git:`.

## Trade-offs

- **Dùng nhiều package giúp tăng tốc ban đầu nhưng tăng chi phí nâng cấp SDK:** Mỗi Flutter plugin native đều gắn với phiên bản Android Gradle Plugin và iOS CocoaPods/Swift Package Manager tại thời điểm đó; càng nhiều plugin bên thứ ba, mỗi đợt nâng cấp Flutter major càng tốn thời gian kiểm tra tương thích.
- **Tạo monorepo với Pub Workspaces:** Giảm hẳn xung đột phiên bản giữa các module nội bộ, nhưng đòi hỏi toàn bộ các package trong workspace phải tương thích cùng một dải Dart SDK chung.

## Lịch sử phát triển

Trình quản lý gói **`pub`** xuất hiện cùng ngôn ngữ Dart ngay từ những phiên bản đầu (2012), nhưng phải tới năm **2018** khi nhóm Dart thiết kế và công bố thuật toán giải ràng buộc **Pubgrub** (sau này được nhiều hệ sinh thái khác như Poetry của Python hay `uv` học hỏi), việc báo lỗi xung đột dependency mới trở nên rõ ràng và nhanh chóng. Từ **Dart 3.5 / 3.6 (2024–2025)**, cơ chế **Pub Workspaces** ra đời thay thế nhu cầu dùng công cụ ngoài như Melos chỉ để chia sẻ lockfile trong monorepo.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [2.1.1 Flutter CLI and FVM](../setup/flutter_cli_fvm.md), [2.1.2 IDEs and Editor Setup](../setup/ides_setup.md).
- **Học tiếp theo lộ trình:** [2.2.2 DevTools and Debugging](devtools_debugging.md).
- **Ứng dụng trực tiếp trong các session đã học:** [3.2.2 Assets, Fonts and Images](../../session_03/styling/assets_fonts_images.md) (khai báo `assets:` và `fonts:` trong `pubspec.yaml`), [5.1.1 REST APIs with http and Dio](../../session_05/networking/http_rest_dio.md), [5.1.2 JSON Serialization and Codegen](../../session_05/networking/json_serialization_codegen.md) (`dev_dependencies` với `build_runner`, `freezed`).

## Tham khảo

- [Using packages](https://docs.flutter.dev/packages-and-plugins/using-packages), docs.flutter.dev.
- [pubspec.yaml specification](https://dart.dev/tools/pub/pubspec) & [Package dependencies](https://dart.dev/tools/pub/dependencies), dart.dev.
- [Pub Workspaces](https://dart.dev/tools/pub/workspaces), dart.dev.
- [Pubgrub: Next-Generation Version Solving](https://nex3.medium.com/pubgrub-2fb6470504f), Natalie Weizenbaum.
