---
id: flutter.release.flavors_environments
title: Flavors and Environments
summary: "Tách môi trường `dev`, `staging`, `prod` trong Flutter gồm ba lớp phối hợp: biến cấu hình Dart qua `--dart-define-from-file` (`String.fromEnvironment`), entrypoint riêng (`main_dev.dart` / `main_prod.dart`) để tiêm DI/Firebase tương ứng, và Native Flavors (`productFlavors` Android + Xcode Schemes iOS) để có Bundle ID riêng, cài song song trên một thiết bị."
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 24 phút
tags: [flutter, release, flavors, environments, dart-define]
prerequisites: [flutter.setup.flutter_cli_fvm, flutter.setup.ides_setup, flutter.architecture.dependency_injection]
related: [flutter.release.signing_versioning, flutter.firebase.auth_setup, flutter.styling.assets_fonts_images]
learning_outcomes:
  - Giải thích được vai trò của ba lớp tách môi trường: Dart-define, Entrypoint và Native Flavors trên Android/iOS.
  - Triển khai được cấu hình đa môi trường với --dart-define-from-file, productFlavors trong build.gradle.kts và Xcode Schemes.
  - Biết khi nào sử dụng tách FirebaseOptions và assets theo flavor để tránh lẫn dữ liệu dev với production.
  - Nhận diện được rủi ro bảo mật khi hiểu nhầm --dart-define là nơi lưu giữ secret bí mật của ứng dụng.
knowledge_gap: >
  Thay đổi tay hằng số `baseUrl` mỗi lần build giao bản test dễ gây thảm họa đẩy nhầm API staging lên App Store; cài bản `dev` bị ghi đè mất bản `prod` trên điện thoại vì dùng chung `applicationId`; hoặc đưa API secret nhạy cảm vào `--dart-define` mà tưởng rằng người khác không đọc được từ tệp nhị phân của app.
---

# Flavors and Environments

## Vấn đề cần giải quyết

Một ứng dụng thực tế luôn tồn tại song song ít nhất 2–3 môi trường: **Dev** (dữ liệu test, cho phép log chi tiết), **Staging** (cho QA nghiệm thu gần giống thật) và **Production** (cho người dùng thật). Nếu làm thủ công bằng cách sửa biến `const apiUrl = ...`, bạn sớm muộn cũng gặp ba sự cố:

1. **Ghi đè ứng dụng trên điện thoại:** Không thể cài cùng lúc bản `Dev` và bản `Prod` trên một máy nếu cả hai dùng chung `applicationId` (Android) / `Bundle Identifier` (iOS).
2. **Trộn lẫn dữ liệu & Analytics:** Bản dev vô tình bắn event lên Firebase Production hoặc ghi vào tài khoản thật.
3. **Sửa tay quên đổi lại:** Dẫn tới phát hành nhầm bản trỏ vào server staging ra Store.

Flutter giải quyết bài toán này bằng sự kết hợp giữa **Dart Configuration (`--dart-define-from-file`)** và **Native Flavors (Android `productFlavors` + iOS Schemes)**.

## Sau khi học xong

- Giải thích được vai trò của ba lớp tách môi trường: Dart-define, Entrypoint và Native Flavors trên Android/iOS.
- Triển khai được cấu hình đa môi trường với --dart-define-from-file, productFlavors trong build.gradle.kts và Xcode Schemes.
- Biết khi nào sử dụng tách FirebaseOptions và assets theo flavor để tránh lẫn dữ liệu dev với production.
- Nhận diện được rủi ro bảo mật khi hiểu nhầm --dart-define là nơi lưu giữ secret bí mật của ứng dụng.

## Flavors and Environments là gì?

Tách môi trường trong Flutter là sự kết hợp của **3 lớp** đi từ mã nguồn Dart xuống tầng build hệ điều hành:

```mermaid
flowchart TB
    CMD["flutter build / run --flavor prod<br/>-t lib/main_prod.dart<br/>--dart-define-from-file=env/prod.json"]
    CMD --> L1["Lớp 1: Dart-define (Compile-time)<br/>const String.fromEnvironment('API_URL')"]
    CMD --> L2["Lớp 2: Dart Entrypoint (-t)<br/>main_dev.dart vs main_prod.dart<br/>(providersLocal / FirebaseOptions riêng)"]
    CMD --> L3["Lớp 3: Native Flavor (--flavor)<br/>Android productFlavors (.dev / .prod)<br/>iOS Xcode Schemes + .xcconfig"]
```

## Cách hoạt động

### 1. Lớp 1 & Lớp 2: `--dart-define-from-file` và Entrypoints (`main_*.dart`)

- **`--dart-define-from-file=env/prod.json`** (có từ Flutter 3.7): Thay vì liệt kê hàng loạt cờ `--dart-define=KEY=VAL`, bạn gom toàn bộ cấu hình của một môi trường vào một tệp JSON (như `env/dev.json`, `env/prod.json`) và đọc trong Dart bằng **`const String.fromEnvironment(...)`** (hoặc `bool.fromEnvironment`, `int.fromEnvironment`). Quan trọng: các hàm `.fromEnvironment` này chỉ đánh giá ở **lúc biên dịch (compile-time)** khi gắn với `const` / `static const`.
- **Entrypoints riêng (`lib/main_development.dart`, `lib/main_production.dart`):** Như đã thấy ở [8.2.2 Dependency Injection](../../session_08/architecture/dependency_injection.md), tách entrypoint cho phép môi trường `dev` nạp `providersLocal` + `DefaultFirebaseOptionsDev` và môi trường `prod` nạp `providersRemote` + `DefaultFirebaseOptionsProd`, mà **không phải giữ mã giả (`FakeRepository`) trong bản phát hành production** (tree-shaking tự loại bỏ).

### 2. Lớp 3: Native Flavors trên Android & iOS (cài song song trên 1 máy)

- **Android (`android/app/build.gradle.kts`):** Khai báo khối `flavorDimensions += "env"` và `productFlavors` (`dev`, `prod`). Môi trường `dev` gắn `applicationIdSuffix = ".dev"` (tạo ID `com.example.travel.dev`) cùng `resValue("string", "app_name", "[DEV] Travel")`, còn `prod` giữ nguyên ID gốc. Khi chạy dùng `flutter run --flavor dev ...`.
- **iOS (`ios/Runner.xcodeproj`):** Tạo thêm Build Configurations (`Debug-dev`, `Release-dev`, `Debug-prod`, `Release-prod`) và **Xcode Schemes** tương ứng (`dev`, `prod`), nối tới `PRODUCT_BUNDLE_IDENTIFIER` và `DISPLAY_NAME` khác nhau (hoặc dùng thêm file `Flutter/dev.xcconfig` chứa biến từ `--dart-define`). Khi dùng Firebase, gắn riêng `GoogleService-Info.plist` theo từng flavor bằng script copy phase hoặc sử dụng Dart `FirebaseOptions` như bài [7.1.1 Firebase Setup and Authentication](../../session_07/firebase/firebase_auth_setup.md).

### 3. Assets và Dependencies theo Flavor

Từ **Flutter 3.19**, ngay trong `pubspec.yaml` ([3.2.2 Assets, Fonts and Images](../../session_03/styling/assets_fonts_images.md)) bạn có thể khai báo đóng gói asset riêng cho một flavor cụ thể:

```yaml
flutter:
  assets:
    - path: assets/dev_mock_data/
      flavors:
        - dev
```

Nhờ vậy dữ liệu giả nặng hàng chục MB phục vụ phát triển sẽ **không bao giờ lọt vào gói APK/IPA production** khi build `--flavor prod`.

#### Ví dụ: cấu hình trọn bộ 3 lớp cho `dev` và `prod`

**Bài toán:** Cần chạy song song app `dev` (tên `"[DEV] Travel"`, ID `com.example.travel.dev`, trỏ API local) và app `prod` (tên `"Travel"`, ID `com.example.travel`, trỏ API thật) bằng 1 lệnh duy nhất từ CLI hoặc cấu hình `launch.json` trong [2.1.2 IDEs and Editor Setup](../../session_02/setup/ides_setup.md).

**Luồng chạy:**

1. Truyền tệp `env/prod.json` qua `--dart-define-from-file` để trình biên dịch Dart nạp giá trị hằng số vào `EnvConfig` tại thời điểm compile.
2. Entrypoint `lib/main_prod.dart` khởi chạy app với tập providers và `FirebaseOptions` dành riêng cho production.
3. Cờ `--flavor prod` khớp với `productFlavors { create("prod") ... }` trong `android/app/build.gradle.kts` (và Xcode Scheme `prod` trên iOS) để gắn đúng Application ID, App Name và icon.

```mermaid
sequenceDiagram
    participant CLI as flutter build / IDE
    participant Dart as EnvConfig + main_prod.dart
    participant Native as Gradle productFlavors / Xcode Scheme

    CLI->>Dart: (1) Nạp env/prod.json qua --dart-define-from-file
    CLI->>Dart: (2) Chạy entrypoint -t lib/main_prod.dart
    CLI->>Native: (3) Chọn --flavor prod → Application ID & tên app chuẩn
    Native-->>CLI: Xuất gói APK/AAB/IPA riêng biệt hoàn toàn với bản dev
```

**Code:**

```json
// env/prod.json — (1) Khai báo biến cấu hình theo môi trường
{
  "APP_ENV": "prod",
  "API_BASE_URL": "https://api.example.com/v1"
}
```

```dart
// lib/config/env_config.dart — (1) Đọc hằng số lúc biên dịch
abstract final class EnvConfig {
  static const String appEnv = String.fromEnvironment('APP_ENV', defaultValue: 'dev');
  static const String apiBaseUrl = String.fromEnvironment('API_BASE_URL');
}

// lib/main_prod.dart — (2) Entrypoint riêng cho production
import 'package:flutter/material.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  runApp(MyApp(baseUrl: EnvConfig.apiBaseUrl));
}
```

```kotlin
// android/app/build.gradle.kts — (3) Khai báo Native Flavor cho Android
android {
    flavorDimensions += "env"
    productFlavors {
        create("dev") {
            dimension = "env"
            applicationIdSuffix = ".dev"
            resValue("string", "app_name", "[DEV] Travel")
        }
        create("prod") {
            dimension = "env"
            resValue("string", "app_name", "Travel")
        }
    }
}
```

```bash
# Lệnh chạy hoặc đóng gói chuẩn — dùng trực tiếp trong CI và launch.json
flutter build appbundle --flavor prod -t lib/main_prod.dart --dart-define-from-file=env/prod.json
```

**Kết quả:** Bạn có thể cài đặt và mở song song biểu tượng `[DEV] Travel` và `Travel` trên cùng một máy Android/iOS, mỗi bản đọc đúng URL API và cơ sở dữ liệu độc lập hoàn toàn.

## Ví dụ thực tế

1. **White-label đa thương hiệu dùng chung 1 codebase:** Ngoài `dev`/`prod`, nhiều công ty xây dựng *flavor dimension* theo thương hiệu (`brandA`, `brandB`) để thay thế `ColorScheme`, font chữ ([3.2.1 Material & Cupertino Styling](../../session_03/styling/material_cupertino_styling.md)), logo và tên app khi đóng gói nhiều app khách hàng từ cùng một repository.
2. **Định nghĩa trong `.vscode/launch.json`:** Gắn `"args": ["--flavor", "dev", "-t", "lib/main_dev.dart", "--dart-define-from-file=env/dev.json"]` giúp cả nhóm chỉ cần nhấn `F5` là chạy đúng môi trường mà không phải gõ lệnh dài mỗi ngày.

## Khi nào nên và không nên dùng

- **Luôn tách ít nhất `dev` và `prod`** bằng `--dart-define-from-file` + entrypoint riêng ngay từ tuần đầu dự án — nếu dự án cần cài song song 2 bản trên cùng máy (hoặc phát hành tách biệt app nhân viên/khách hàng), cấu hình thêm Native Flavors.
- **Không nên dùng hàng chục file `.xcconfig` phức tạp** nếu bạn mới chỉ cần đổi vài biến URL trên cùng một Application ID: chỉ cần kết hợp `--dart-define-from-file` + entrypoints là đã đủ cho bước MVP ban đầu.

## Sai lầm thường gặp

1. **Tưởng `--dart-define` mã hóa an toàn cho khóa bí mật (API Secret, Stripe Secret Key, HMAC Secret):** Giá trị truyền qua `String.fromEnvironment(...)` được nhúng thẳng dưới dạng chuỗi tĩnh bên trong file nhị phân `libapp.so` / `App.framework` — bất kỳ ai giải nén APK/IPA chạy `strings` đều đọc được trong 5 giây! Khóa bí mật tuyệt đối phải đặt trên **Backend hoặc Cloud Functions** ([7.1.3 Cloud Functions and Remote Config](../../session_07/firebase/functions_remote_config.md)); `--dart-define` chỉ chứa public ID hoặc URL.
2. **Gọi `String.fromEnvironment(key)` với `key` là biến động lúc runtime:** Trình biên dịch Dart **bắt buộc cả tên key lẫn lời gọi phải dùng `const`**. Nếu bạn viết `String getEnv(String k) => String.fromEnvironment(k);`, giá trị trả về luôn là chuỗi rỗng `""`!
3. **Quên không truyền lại `--flavor` và `-t` khi chạy `flutter build`:** Chạy thiếu `-t lib/main_prod.dart` sẽ mặc định lấy `lib/main.dart`, còn thiếu `--flavor` sẽ báo lỗi Gradle/Xcode *"Product flavor missing"*.

## Trade-offs

- **Native Flavors + Entrypoints vs chỉ dùng `--dart-define` đổi URL:**
  - *Full Native Flavors:* Tốn thêm công thiết lập Xcode Schemes/Configurations ban đầu, nhưng cho phép cài song song app Dev và Prod trên 1 máy, có icon/tên app riêng và tách sạch push notification/deep link giữa 2 bản.
  - *Chỉ `--dart-define`:* Thiết lập trong 5 phút, nhưng dev và prod ghi đè lên nhau khi cài cùng lúc.

## Lịch sử phát triển

Trước **Flutter 3.7 (2023)**, quản lý biến môi trường dựa vào package ngoài như `flutter_dotenv` (phải nhúng tệp `.env` như một asset đọc lúc runtime và có nguy cơ quên loại khỏi git/build) hoặc nối chuỗi `--dart-define` dài dằng dặc. Flutter 3.7 giới thiệu **`--dart-define-from-file`**, và **Flutter 3.19 (2024)** bổ sung thuộc tính **`flavors:`** trực tiếp vào khai báo `assets` trong `pubspec.yaml`, giúp chuẩn hóa toàn bộ bài toán đa môi trường bằng công cụ chính chủ SDK.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [Session 12 Overview](../index.md), [2.1.1 Flutter CLI and FVM](../../session_02/setup/flutter_cli_fvm.md), [2.1.2 IDEs and Editor Setup](../../session_02/setup/ides_setup.md), [8.2.2 Dependency Injection](../../session_08/architecture/dependency_injection.md).
- **Liên quan trực tiếp:**
  - [7.1.1 Firebase Setup and Authentication](../../session_07/firebase/firebase_auth_setup.md): tách `firebase_options_dev.dart` và `firebase_options_prod.dart` theo entrypoint.
  - [3.2.2 Assets, Fonts and Images](../../session_03/styling/assets_fonts_images.md): đóng gói asset theo flavor.
  - [3.2.1 Material & Cupertino Styling](../../session_03/styling/material_cupertino_styling.md): app white-label nhiều thương hiệu.
- **Học tiếp theo lộ trình:** [12.1.2 Signing and Versioning](signing_versioning.md) để ký số các flavor vừa tạo và mã hóa symbol phát hành.

## Tham khảo

- [Set up Flutter flavors for Android](https://docs.flutter.dev/deployment/flavors) & [Flavors on iOS](https://docs.flutter.dev/deployment/flavors-ios), docs.flutter.dev.
- [Dart environment declarations (`fromEnvironment`)](https://api.dart.dev/dart-core/String/String.fromEnvironment.html), api.dart.dev.
