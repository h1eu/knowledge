---
id: flutter.session02.overview
title: "Session 02 Overview: Environment & Tooling"
summary: Tổng quan Session 02 — hệ sinh thái công cụ phát triển Flutter từ SDK và FVM (chọn đúng phiên bản, chế độ build Debug/Profile/Release, Hot Reload/Hot Restart), cấu hình IDE qua Dart Analysis Server, quản lý package qua pub.dev/pubspec.yaml và Pubgrub, đến chẩn đoán UI, hiệu năng, bộ nhớ và mạng bằng Flutter DevTools.
status: reviewing
difficulty: beginner
depth: overview
estimated_reading_time: 8 phút
tags: [flutter, overview, session-02, tooling, fvm, ide, pub, devtools]
prerequisites: [flutter.session01.overview, flutter.dart.dart_for_kotlin_devs]
related: [flutter.setup.flutter_cli_fvm, flutter.setup.ides_setup, flutter.tooling.pub_package_management, flutter.tooling.devtools_debugging, flutter.widgets.stateless_stateful]
learning_outcomes:
  - Giải thích được vai trò của bốn mảnh ghép công cụ trong Session 02 (Flutter CLI/FVM, IDE/Analysis Server, Pub/pubspec, DevTools) và cách chúng nối với nhau trong vòng lặp phát triển hằng ngày.
  - Phân biệt được ba chế độ chạy Debug, Profile và Release cùng mục đích sử dụng của từng chế độ khi code, debug và đo hiệu năng.
  - Nhận diện được thành phần tương đương từ bộ công cụ Android (sdkmanager, Gradle Wrapper, build.gradle.kts, Android Studio Profiler/Layout Inspector) sang Flutter.
  - Áp dụng được tiêu chí hoàn thành để tự kiểm tra trước khi bước sang Session 03 (Widgets) và đọc hiệu năng ở các session sau.
knowledge_gap: >
  Thiếu nền tảng công cụ ở Session 02 khiến lập trình viên cài sai kênh/phiên bản SDK giữa các máy trong nhóm, đo hiệu năng mượt hay giật ngay trên Debug mode hoặc Simulator, sửa `pubspec.yaml` theo cảm tính làm kẹt dependency, và chỉ biết dùng `print()` thay vì Inspector, Memory hay Network tab của DevTools.
---

# Session 02: Environment & Tooling

## Giới thiệu

Session 01 xây nền ngôn ngữ Dart và mô hình bất đồng bộ. Trước khi dựng màn hình đầu tiên ở Session 03, Session 02 trả lời câu hỏi về **xưởng làm việc** của một kỹ sư Flutter: **chọn đúng phiên bản SDK thế nào, IDE hỗ trợ viết code và chạy thử ra sao, package ngoài được giải quyết như thế nào, và khi app chạy chậm hoặc vỡ layout thì mở công cụ nào để nhìn vào bên trong?**

Khác với Android (nơi Gradle vừa lo SDK plugin, vừa giải quyết dependency, vừa đóng gói APK/AAB), Flutter tách rõ từng phần: `flutter` CLI & FVM quản lý SDK và build, `dart` Analysis Server nuôi IDE, `pub` giải quyết package qua `pubspec.yaml`, và DevTools kết nối qua VM Service để soi ứng dụng đang chạy.

```mermaid
flowchart LR
    SDK["2.1.1 Flutter CLI & FVM<br/>SDK, Channels, Debug/Profile/Release"] --> IDE["2.1.2 IDEs & Editor<br/>Analysis Server (LSP), VS Code, Android Studio"]
    SDK --> PUB["2.2.1 pub.dev & Packages<br/>pubspec.yaml, Pubgrub, Lockfile"]
    PUB --> IDE
    IDE -->|"Chạy Debug / Profile"| DEV["2.2.2 DevTools & Debugging<br/>Inspector, CPU, Memory, Network"]
    DEV -.->|"Đọc log, sửa code,<br/>Hot Reload"| IDE
```

## Nội dung Session

- **2.1 Setup**:
  - [2.1.1 Flutter CLI and FVM](setup/flutter_cli_fvm.md): giải phẫu Flutter SDK, các channel (`stable`, `beta`, `master`), 3 chế độ build (Debug JIT, Profile AOT, Release AOT), cơ chế Hot Reload vs Hot Restart, các lệnh CLI hằng ngày (`doctor`, `run`, `build`, `analyze`, `test`), và khóa phiên bản SDK theo dự án bằng **FVM**.
  - [2.1.2 IDEs and Editor Setup](setup/ides_setup.md): kiến trúc Dart Analysis Server (LSP), cấu hình thực chiến cho VS Code (`.vscode/settings.json`, `launch.json`, closing labels, quick-fix) và Android Studio / IntelliJ, cùng quản lý emulator/simulator/thiết bị thật.
- **2.2 Tooling**:
  - [2.2.1 pub.dev and Package Management](tooling/pub_package_management.md): cấu trúc `pubspec.yaml`, Semantic Versioning (`^`), thuật toán giải phiên bản Pubgrub, `pubspec.lock`, `flutter pub add/outdated/deps`, Pub Workspaces cho monorepo, phân biệt Dart package vs Flutter plugin, và tiêu chí đánh giá package trên `pub.dev`.
  - [2.2.2 DevTools and Debugging](tooling/devtools_debugging.md): kết nối VM Service, Flutter Inspector & Layout Explorer (soi constraints, overflow, oversized images, rebuild), Performance & CPU flame chart (UI vs Raster thread), Memory snapshot & `leak_tracker`, Network & `dart:developer` logging, và DevTools Extensions.

## Bản đồ từ Android sang Flutter

| Android | Flutter | Học ở |
|---|---|---|
| Android SDK Manager (`sdkmanager`), JDK version | `flutter` SDK + `FVM` (`.fvmrc` khóa version theo repo) | 2.1.1 |
| Gradle Wrapper (`./gradlew` + `gradle-wrapper.properties`) | `fvm flutter ...` + `.fvmrc` | 2.1.1 |
| Build Variants: `debug` vs `release` | 3 mode: **Debug** (JIT), **Profile** (AOT + tracing), **Release** (AOT) | 2.1.1 |
| Apply Changes (Instant Run) | **Hot Reload** (giữ state) & **Hot Restart** (tạo lại state) | 2.1.1 |
| Android Studio (Kotlin Compiler / K2 IDE plugin) | VS Code hoặc Android Studio đều dùng chung **Dart Analysis Server** | 2.1.2 |
| `libs.versions.toml` + `build.gradle.kts` + Maven Central | `pubspec.yaml` + `pubspec.lock` + **pub.dev** | 2.2.1 |
| Layout Inspector | **Flutter Inspector** & **Layout Explorer** | 2.2.2 |
| Android Studio Profiler (CPU, Memory, Network) + Logcat | **Flutter DevTools** (Performance, Memory, Network, Logging) | 2.2.2 |

> [!TIP]
> Với lập trình viên Android chuyển sang, khác biệt lớn nhất là **chế độ Profile**: Android thường chỉ có `debug` và `release` (hoặc bật `profileable` trong manifest), còn Flutter tách hẳn một build mode `--profile` (biên dịch AOT như bản thật nhưng mở sẵn VM Service cho DevTools) để mọi phép đo FPS/memory đều phản ánh đúng hiệu năng phát hành.

## Thứ tự học đề xuất

- **Đi tuần tự từ 2.1.1 → 2.1.2 → 2.2.1 → 2.2.2.** Bốn bài lập thành một vòng lặp từ cài SDK, nối IDE, thêm package cho tới kiểm tra app đang chạy.
- **Nếu đã cài sẵn Flutter và muốn sửa bug giao diện/state ngay:** đọc nhanh bảng 3 chế độ build và Hot Reload ở **2.1.1**, rồi nhảy sang **2.2.2** để biết dùng Layout Explorer và theo dõi rebuild.

## Tiêu chí hoàn thành

Bạn sẵn sàng sang Session 03 (và đọc sâu các phần debug ở Session 03–05) khi làm được các việc sau:

- Kiểm tra môi trường bằng `flutter doctor -v`, khóa và chuyển phiên bản Flutter theo từng dự án bằng FVM mà không làm lệch môi trường hệ thống (2.1.1).
- Giải thích được khi nào dùng Hot Reload, khi nào bắt buộc phải Hot Restart hoặc Full Restart, và vì sao không được đánh giá độ mượt của app ở Debug mode (2.1.1, 2.2.2).
- Cấu hình được VS Code hoặc Android Studio nhận đúng SDK của FVM, bật format/fix khi lưu và debug bằng breakpoint hoặc `launch.json` (2.1.2).
- Thêm, nâng cấp và kiểm tra xung đột package bằng `flutter pub add`, `pub outdated`, `pub deps`, hiểu ký hiệu `^` và biết khi nào commit `pubspec.lock` (2.2.1).
- Mở được Flutter DevTools trên build `--profile` (hoặc Inspector ở `--debug`) để soi cây widget, tìm nguyên nhân overflow, kiểm tra request mạng và chụp heap snapshot khi nghi rò rỉ bộ nhớ (2.2.2).

## Học tiếp

Từ Session 02, toàn bộ công cụ được dùng xuyên suốt các session sau:

- [3.1.1 Stateless and Stateful Widgets](../session_03/widgets/stateless_stateful.md): hiểu lý do Hot Reload giữ được `State` còn `initState()` không chạy lại.
- [3.1.3 Responsive and Adaptive Layout](../session_03/widgets/responsive_adaptive_layout.md): dùng Layout Explorer trong DevTools soi BoxConstraints và lỗi overflow.
- [4.1.1 ChangeNotifier and ValueNotifier](../session_04/state/changenotifier_valuenotifier.md) và [5.1.1 REST APIs with http and Dio](../session_05/networking/http_rest_dio.md): theo dõi widget rebuild, rò rỉ listener (`leak_tracker`) và request HTTP bằng tab Network.

## Tham khảo

- [Get started with Flutter](https://docs.flutter.dev/get-started), docs.flutter.dev.
- [Flutter build modes](https://docs.flutter.dev/testing/build-modes), docs.flutter.dev.
- [FVM — Flutter Version Management](https://fvm.app/documentation/getting-started), fvm.app.
- [Dart & Flutter package manager (pub)](https://dart.dev/tools/pub/cmd), dart.dev.
- [Flutter DevTools](https://docs.flutter.dev/tools/devtools/overview), docs.flutter.dev.
