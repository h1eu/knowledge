---
id: flutter.setup.ides_setup
title: IDEs and Editor Setup
summary: Cấu hình môi trường lập trình Flutter trên VS Code và Android Studio/IntelliJ xoay quanh một bộ não chung là Dart Analysis Server (giao thức LSP), giúp đồng bộ phiên bản SDK từ FVM, tự động định dạng và sửa lỗi tĩnh khi lưu file, chạy nhiều cấu hình Debug/Profile qua `launch.json`, và quản lý thiết bị ảo/thật hiệu quả.
status: reviewing
difficulty: beginner
depth: standard
estimated_reading_time: 18 phút
tags: [flutter, session-02, ide, vscode, android-studio, analysis-server, lsp, tooling]
prerequisites: [flutter.setup.flutter_cli_fvm]
related: [flutter.session02.overview, flutter.tooling.pub_package_management, flutter.tooling.devtools_debugging]
learning_outcomes:
  - Giải thích được vai trò của Dart Analysis Server (LSP) và vì sao VS Code lẫn Android Studio cho cùng kết quả kiểm tra code và quick-fix.
  - Triển khai được cấu hình VS Code với `.vscode/settings.json` và `.vscode/launch.json` để trỏ đúng FVM SDK, tự động format/fix khi lưu và chạy đa chế độ.
  - Phân biệt được khi nào nên chọn VS Code và khi nào nên dùng Android Studio trong dự án Flutter thực tế.
  - Áp dụng được cách thiết lập và quản lý thiết bị đích (Android Emulator, iOS Simulator, thiết bị thật) để chạy và debug luồng đa nền tảng.
knowledge_gap: >
  Cấu hình IDE qua loa khiến VS Code hoặc Android Studio đọc nhầm Flutter SDK global thay vì `.fvm/flutter_sdk`, báo lỗi đỏ hàng loạt khi đổi nhánh; thiếu tự động format và `dart fix` làm mã nguồn lệch chuẩn và cây Widget lồng nhau khó đọc; không biết tạo cấu hình `launch.json` cho Profile mode hoặc flavor dẫn đến phải gõ tay dòng lệnh lặp lại mỗi lần debug.
---

# IDEs and Editor Setup

## Vấn đề cần giải quyết

Rất nhiều lập trình viên cài xong Flutter extension trên VS Code hoặc Android Studio rồi bắt đầu viết code ngay, nhưng sớm gặp các vấn đề gây mất thời gian hằng ngày:

1. **IDE và terminal chạy hai phiên bản Flutter khác nhau:** Terminal chạy `fvm flutter pub get` thành công với Flutter 3.29, nhưng IDE vẫn dùng SDK 3.38 toàn cục nên gạch đỏ toàn bộ file dù code không sai.
2. **Cây Widget lồng nhau rối mắt và sai dấu phẩy:** Viết UI Flutter mà thiếu dấu phẩy cuối (`trailing comma`) khiến formatter dồn cả màn hình thành một dòng dài khó đọc, khó tách Widget con.
3. **Chuyển đổi khó khăn giữa debug Dart và sửa cấu hình native:** Khi cần sửa file Gradle (`android/`) hay `Runner.xcworkspace` (`ios/`), trình soạn thảo nhẹ không đủ công cụ hỗ trợ native.

Hiểu đúng kiến trúc bên dưới IDE Flutter giúp bạn thiết lập một workspace chuẩn cho cả đội ngũ, chia sẻ cấu hình qua Git mà bất kỳ ai mở lên cũng chạy đồng bộ ngay.

## Sau khi học xong

- Giải thích được vai trò của Dart Analysis Server (LSP) và vì sao VS Code lẫn Android Studio cho cùng kết quả kiểm tra code và quick-fix.
- Triển khai được cấu hình VS Code với `.vscode/settings.json` và `.vscode/launch.json` để trỏ đúng FVM SDK, tự động format/fix khi lưu và chạy đa chế độ.
- Phân biệt được khi nào nên chọn VS Code và khi nào nên dùng Android Studio trong dự án Flutter thực tế.
- Áp dụng được cách thiết lập và quản lý thiết bị đích (Android Emulator, iOS Simulator, thiết bị thật) để chạy và debug luồng đa nền tảng.

## IDEs and Editor Setup là gì?

**Cấu hình IDE cho Flutter** là việc nối trình soạn thảo (VS Code, Android Studio/IntelliJ) với **Dart Analysis Server** (máy chủ phân tích ngôn ngữ theo chuẩn **LSP — Language Server Protocol**) đi kèm đúng Flutter SDK của dự án, kết hợp các thiết lập tự động hóa (format, quick-fix, launch profile) và cầu nối thiết bị đích.

**Mental model: một bộ não chung, nhiều lớp vỏ hiển thị.** Hãy xem **Dart Analysis Server** nằm trong `dart-sdk` như **bộ não chung** đảm nhiệm soi lỗi kiểu, gợi ý code, tái cấu trúc Widget và truyền lệnh tới trình gỡ lỗi; còn **VS Code** hay **Android Studio** chỉ là **lớp vỏ giao diện** gửi văn bản sang bộ não đó qua LSP và vẽ kết quả lên màn hình.

```mermaid
flowchart LR
    VSC["VS Code<br/>(Dart + Flutter Extension)"] <-->|"LSP (JSON-RPC)"| AS["Dart Analysis Server<br/>(từ .fvm/flutter_sdk/bin/cache/dart-sdk)"]
    ASStudio["Android Studio / IntelliJ<br/>(Flutter + Dart Plugin)"] <-->|"LSP / Analysis Protocol"| AS
    AS -->|"Đọc quy tắc"| OPT["analysis_options.yaml<br/>& pubspec.yaml"]
    VSC -->|"Debug / Run"| CLI["Flutter CLI + VM Service"]
    ASStudio -->|"Debug / Run"| CLI
```

## Cách hoạt động

### 1. Dart Analysis Server và trải nghiệm viết code thống nhất

Vì mọi gợi ý hoàn thành lệnh (autocomplete), kiểm tra kiểu tĩnh, cảnh báo lint, *Organize Imports* và các thao tác tái cấu trúc đặc thù của Flutter (**Wrap with Widget**, **Extract Widget**, **Convert to StatefulWidget**) đều do **Dart Analysis Server** thực hiện, nên:

- Nếu hai thành viên dùng hai IDE khác nhau (một người dùng VS Code, một người dùng Android Studio) nhưng trỏ cùng một SDK và dùng chung `analysis_options.yaml`, kết quả báo lỗi và định dạng code sẽ **giống hệt nhau**.
- Ngược lại, nếu IDE trỏ sai SDK (ví dụ SDK global khác bản trong `.fvmrc`), chính Analysis Server của SDK sai sẽ đọc nhầm package cache trong `.dart_tool/package_config.json` và báo lỗi giả.

### 2. Cấu hình chuẩn cho VS Code (kèm FVM & Debug)

Để cả nhóm mở dự án bằng VS Code là nhận đúng SDK và tự chuẩn hóa code ngay khi bấm lưu (`Cmd+S` / `Ctrl+S`), bạn chỉ cần hai extension chính thức (`Dart-Code.dart-code` và `Dart-Code.flutter`) và hai file cấu hình trong thư mục `.vscode/` (commit lên Git).

#### Ví dụ: cấu hình workspace VS Code dùng chung cho dự án có FVM

**Bài toán:** Nhóm 4 lập trình viên dùng macOS và Windows cùng làm việc trên một repo Flutter ghim SDK bằng FVM. Bạn cần đảm bảo mọi người mở VS Code lên là editor tự nhận `.fvm/flutter_sdk`, tự động sắp xếp import, thêm từ khóa `const` khi lưu file, và có sẵn nút bấm chạy Debug lẫn Profile mode.

**Luồng chạy:**

1. VS Code đọc `.vscode/settings.json`: ưu tiên tìm Flutter SDK tại `.fvm/flutter_sdk` trong thư mục dự án, đồng thời bật UI guides để nhìn rõ cấu trúc lồng nhau của cây Widget.
2. Khi người dùng lưu một file `.dart`, VS Code kích hoạt `source.fixAll` (tự động sửa các lỗi lint đơn giản như thêm `const`, bỏ import thừa) và `formatOnSave` qua `dart format`.
3. Khi bấm `F5` hoặc chọn cấu hình trong bảng **Run and Debug**, VS Code đọc `.vscode/launch.json` để khởi chạy đúng lệnh `flutter run` ở chế độ Debug hoặc Profile (có thể truyền thêm `--dart-define-from-file`).

```mermaid
sequenceDiagram
    participant Dev as Lập trình viên
    participant VSC as VS Code
    participant LSP as Dart Analysis Server (FVM SDK)
    participant Device as Thiết bị đích
    Dev->>VSC: (1) Mở workspace → đọc .vscode/settings.json
    VSC->>LSP: Khởi động Analysis Server từ .fvm/flutter_sdk
    Dev->>VSC: (2) Lưu file .dart (Cmd+S)
    VSC->>LSP: Yêu cầu fixAll + formatOnSave
    LSP-->>VSC: Trả code đã thêm const & format chuẩn
    Dev->>VSC: (3) Chọn "Flutter: Profile Mode" trong launch.json
    VSC->>Device: Chạy flutter run --profile
```

**Code:**

```jsonc
// .vscode/settings.json
{
  "dart.flutterSdkPath": ".fvm/flutter_sdk", // (1) Trỏ Analysis Server về đúng SDK của FVM
  "search.exclude": {
    "**/.fvm": true,
    "**/.dart_tool": true
  },
  "dart.previewFlutterUiGuides": true,
  "dart.previewFlutterUiGuidesCustomTracking": true,
  "dart.closingLabels": true,
  "editor.formatOnSave": true,               // (2) Tự chạy dart format mỗi lần lưu
  "[dart]": {
    "editor.defaultFormatter": "Dart-Code.dart-code",
    "editor.codeActionsOnSave": {
      "source.fixAll": "explicit",           // (2) Tự sửa lint & thêm const khi lưu
      "source.organizeImports": "explicit"
    },
    "editor.rulers": [80]
  }
}
```

```jsonc
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Flutter: Debug",
      "request": "launch",
      "type": "dart",
      "flutterMode": "debug"
    },
    {
      "name": "Flutter: Profile (Real Device)", // (3) Khởi chạy Profile mode trên máy thật
      "request": "launch",
      "type": "dart",
      "flutterMode": "profile"
    },
    {
      "name": "Flutter: Release",
      "request": "launch",
      "type": "dart",
      "flutterMode": "release"
    }
  ]
}
```

**Kết quả:** Sau khi mở lại VS Code (hoặc chạy `Developer: Reload Window`), góc dưới bên phải thanh trạng thái sẽ hiển thị đúng phiên bản Flutter từ `.fvm/flutter_sdk`. Mỗi lần lưu file, code tự động thêm `const`, xóa import thừa và căn dòng gọn gàng; trong tab Run and Debug có sẵn 3 mục Debug / Profile / Release để chuyển nhanh bằng một cú click.

### 3. VS Code vs Android Studio / IntelliJ

| Tiêu chí | VS Code | Android Studio / IntelliJ IDEA |
|---|---|---|
| **Tốc độ khởi động & tiêu thụ RAM** | Rất nhẹ, mở nhanh trong vài giây | Nặng hơn đáng kể (chạy trên JVM) |
| **Gợi ý code, Refactor Widget, Debug Dart** | Đầy đủ qua Dart Analysis Server | Đầy đủ qua Flutter/Dart plugin + Flutter Outline |
| **Chỉnh sửa code Native (`android/` Kotlin/Gradle)** | Hạn chế (thiếu Gradle sync và autocomplete Android SDK đầy đủ) | **Vượt trội** — mở thẳng thư mục `android/` với đầy đủ công cụ Android gốc |
| **Trình quản lý Android Emulator (AVD Manager)** | Phải tạo emulator qua dòng lệnh hoặc mở ngoài | Tích hợp sẵn Device Manager trực quan |
| **Lựa chọn thực tế** | Làm editor chính cho phần lớn dự án Dart/Flutter | Cần khi dự án viết nhiều MethodChannel/Platform View hoặc làm quen từ Android |

> [!TIP]
> Một thiết lập rất phổ biến với kỹ sư mobile là **viết code Dart hằng ngày trên VS Code**, còn mở **Android Studio riêng cho thư mục `android/`** (và **Xcode cho `ios/`**) mỗi khi cần sửa cấu hình Gradle, nâng cấp SDK Android hoặc viết plugin native.

### 4. Quản lý thiết bị đích và thao tác Widget nhanh

Trước khi chạy ứng dụng, IDE gọi ngầm `flutter devices` để liệt kê các mục tiêu khả dụng:

```bash
# Xem tất cả thiết bị thật, emulator, simulator và trình duyệt đang nhận
flutter devices

# Liệt kê và khởi động một Android Emulator đã tạo sẵn
flutter emulators
flutter emulators --launch Pixel_8_API_35

# Mở iOS Simulator trên macOS
open -a Simulator
```

Trong lúc code giao diện Dart, hai phím tắt giúp tiết kiệm nhiều thời gian nhất (mở Code Action bằng `Cmd+.` trên macOS hoặc `Ctrl+.` trên Windows/Linux trong VS Code; `Option+Enter` / `Alt+Enter` trong Android Studio):

- **Wrap with Widget / Padding / Column / Builder:** Bọc nhanh một widget sẵn có mà không phải cắt dán ngoặc tròn thủ công.
- **Extract Widget:** Tách một nhánh UI dài thành một `StatelessWidget` mới sạch sẽ (ưu tiên hơn *Extract Method* trả về `Widget` để Flutter tối ưu rebuild cây Element ở Session 03).

## Ví dụ thực tế

1. **Cấu hình Android Studio trỏ vào FVM:** Vào *Settings → Languages & Frameworks → Flutter*, dán đường dẫn tuyệt đối của `<project>/.fvm/flutter_sdk` vào ô *Flutter SDK path*. Từ lúc đó, cả nút Run, Hot Reload và tab Terminal tích hợp trong Android Studio đều khớp đúng SDK của dự án.
2. **Thiết lập nhiều môi trường (dev/staging/prod) trong `launch.json`:** Thêm thuộc tính `"args": ["--flavor", "staging", "--dart-define-from-file=env/staging.json"]` vào từng cấu hình trong `.vscode/launch.json` giúp chuyển đổi giữa môi trường dev và staging chỉ bằng một lần chọn dropdown (chi tiết về flavor học ở [12.1.1 Flavors and Environments](../../session_12/release/flavors_environments.md)).

## Khi nào nên và không nên dùng

- **Nên commit `.vscode/settings.json` và `.vscode/launch.json`** (không chứa đường dẫn tuyệt đối theo máy cá nhân) để mọi thành viên dùng VS Code có chung quy tắc format, `fixAll` và lệnh chạy.
- **Không nên dùng đường dẫn tuyệt đối** (như `/Users/tenban/fvm/versions/3.29.0`) trong cấu hình chia sẻ qua Git — luôn dùng đường dẫn tương đối `.fvm/flutter_sdk`.
- **Không nên tắt `formatOnSave` hoặc dùng extension format bên thứ ba** đè lên formatter mặc định của Dart (`dart format`), vì từ Dart 3.7 trở đi `dart format` sử dụng bộ phân tách theo độ rộng dòng chuẩn (*tall-style formatting*) thống nhất cho toàn hệ sinh thái.

## Sai lầm thường gặp

1. **Để VS Code tự động tìm SDK global sau khi chuyển nhánh dùng FVM mới:** Đã đổi `.fvmrc` nhưng chưa khởi động lại Analysis Server. **Cách sửa:** Bấm `Cmd+Shift+P` → `Dart: Restart Analysis Server` (hoặc `Flutter: Change SDK`) để nạp lại SDK mới.
2. **Cảnh báo `flutter` không nhận ra thiết bị iOS hoặc Android vừa cắm dây:** Thiếu xác thực USB Debugging trên Android hoặc chưa bấm *Trust This Computer* / bật *Developer Mode* trên iOS 16+. **Cách sửa:** Kiểm tra lại với `flutter doctor -v` và `flutter devices`.
3. **Lạm dụng `Extract Method` thay vì `Extract Widget` trong menu Quick Fix:** Tách hàm `Widget _buildHeader()` làm Flutter không có ranh giới `Element` riêng để cache `const` khi `setState` chạy. **Cách sửa:** Chọn **Extract Widget** khi nhánh UI đủ lớn hoặc cần tách phạm vi rebuild ([3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md)).

## Trade-offs

- **Bật `source.fixAll` khi lưu file:** Giúp mã nguồn luôn sạch `const` và import gọn, nhưng đôi khi IDE tự xóa một biến hoặc import bạn vừa viết nháp trước khi dùng tới. Nếu thấy phiền lúc đang phác thảo nhanh, có thể giữ `"source.organizeImports"` và chạy `dart fix --apply` trước khi commit.
- **Commit cấu hình IDE (`.vscode/` vs `.idea/`):** Thư mục `.vscode/` gọn nhẹ và tách bạch rõ cài đặt workspace nên commit được; ngược lại thư mục `.idea/` của Android Studio chứa nhiều file trạng thái riêng theo máy cá nhân (như `workspace.xml`), cần lọc kỹ bằng `.gitignore` nếu muốn chia sẻ run configuration.

## Lịch sử phát triển

Trước năm 2019, mỗi IDE phải tích hợp trình phân tích Dart theo giao thức riêng. Từ khi Dart SDK chuẩn hóa **Language Server Protocol (LSP)** làm giao thức mặc định cho VS Code (`Dart-Code`) và cải tiến **Dart Analysis Server** hỗ trợ đồng bộ plugin cho cả IntelliJ/Android Studio, mọi tính năng từ quick-fix, closing labels đến *tall-style formatter* (Dart 3.7) và *Flutter Property Editor* (từ Flutter 3.29/3.32) đều được phát hành trực tiếp qua SDK thay vì phụ thuộc hoàn toàn vào phiên bản IDE.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [2.1.1 Flutter CLI and FVM](flutter_cli_fvm.md) (hiểu FVM và `.fvmrc` trước khi cấu hình đường dẫn SDK cho IDE).
- **Học tiếp theo lộ trình:** [2.2.1 pub.dev and Package Management](../tooling/pub_package_management.md) để thêm package và đọc `pubspec.yaml`, và [2.2.2 DevTools and Debugging](../tooling/devtools_debugging.md) để mở Inspector và Profiler ngay từ IDE.
- **Liên quan trực tiếp:** [3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md) (phân biệt *Extract Widget* vs hàm dựng widget).

## Tham khảo

- [Set up an editor](https://docs.flutter.dev/tools/vs-code), docs.flutter.dev (VS Code, Android Studio).
- [Dart Analysis Server & LSP](https://dart.dev/tools/analysis), dart.dev.
- [Configure IDEs with FVM](https://fvm.app/documentation/getting-started/configuration), fvm.app.
