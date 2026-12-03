---
id: flutter.release.signing_versioning
title: Signing and Versioning
summary: "Mỗi bản phát hành bắt buộc mang định danh phiên bản tăng dần (`version: 1.4.2+42` trong `pubspec.yaml` hoặc `--build-name` / `--build-number` trên CI), được ký số hợp lệ bằng Upload Key (`.jks` qua `key.properties` ngoài Git) cho Play App Signing trên Android và Distribution Certificate + Provisioning Profile (`.p8` / `fastlane match`) trên iOS, kèm `--obfuscate --split-debug-info` để bảo vệ mã nguồn và giải mã stack trace trên Crashlytics."
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 24 phút
tags: [flutter, release, signing, versioning, obfuscation]
prerequisites: [flutter.release.flavors_environments, flutter.firebase.crashlytics_analytics]
related: [flutter.release.cicd_codemagic_github_fastlane, flutter.store.playstore_deployment, flutter.store.appstore_deployment]
learning_outcomes:
  - Giải thích được cấu trúc SemVer + build number trong pubspec.yaml và cách ánh xạ xuống Android/iOS.
  - Triển khai được cấu hình ký số an toàn cho Android (key.properties ngoài Git, Play App Signing) và hiểu quy trình ký iOS (Certificate, Profile, .p8, match).
  - Áp dụng được cặp cờ --obfuscate và --split-debug-info khi build phát hành để bảo vệ tên lớp và vẫn giải mã được crash logs.
  - Nhận diện được những rủi ro nghiêm trọng như commit file keystore.jks lên Git, trùng build number khi nộp Store hoặc quên lưu trữ debug symbols.
knowledge_gap: >
  Đưa thẳng tệp `upload-keystore.jks` và mật khẩu vào Git hoặc quên giữ bản sao lưu khiến mất quyền cập nhật ứng dụng vĩnh viễn; nộp bản build mới mà quên tăng `+buildNumber` khiến Store từ chối gói tin; hoặc bật `--obfuscate` mà xóa mất thư mục `split-debug-info` khiến toàn bộ crash log của người dùng trên Crashlytics biến thành chuỗi vô nghĩa không thể sửa lỗi.
---

# Signing and Versioning

## Vấn đề cần giải quyết

Khi chuyển từ `flutter run` (dùng chứng chỉ debug mặc định) sang phát hành cho người dùng thật, cả Google Play Store lẫn Apple App Store đều chặn ngay ở cửa nếu bạn thiếu ba yếu tố:

1. **Số phiên bản duy nhất và tăng tiến:** Không thể nộp hai bản build khác nhau cùng mang số `buildNumber = 42` lên Store.
2. **Chữ ký số tin cậy không rò rỉ bí mật:** Làm sao ký bản phát hành hợp lệ trên cả máy cá nhân lẫn máy chủ CI/CD mà không lộ khóa ký (`.jks` hay Private Key iOS) vào lịch sử Git?
3. **Bảo vệ tên hàm/lớp nhưng vẫn sửa được bug:** Làm rối mã Dart (`--obfuscate`) khiến hacker khó đọc hơn, nhưng nếu xảy ra crash trên máy khách thì Crashlytics lại cần bảng ánh xạ để dịch ngược lại tên hàm thật!

## Sau khi học xong

- Giải thích được cấu trúc SemVer + build number trong pubspec.yaml và cách ánh xạ xuống Android/iOS.
- Triển khai được cấu hình ký số an toàn cho Android (key.properties ngoài Git, Play App Signing) và hiểu quy trình ký iOS (Certificate, Profile, .p8, match).
- Áp dụng được cặp cờ --obfuscate và --split-debug-info khi build phát hành để bảo vệ tên lớp và vẫn giải mã được crash logs.
- Nhận diện được những rủi ro nghiêm trọng như commit file keystore.jks lên Git, trùng build number khi nộp Store hoặc quên lưu trữ debug symbols.

## Signing and Versioning là gì?

- **Versioning** trong Flutter khai báo tại trường `version: X.Y.Z+B` của `pubspec.yaml`, trong đó `X.Y.Z` là **build name** (hiển thị cho người dùng, vd `1.4.2`) và `+B` là **build number** (số nguyên tăng dần nội bộ để Store phân biệt từng lần nộp: `versionCode` trên Android và `CFBundleVersion` trên iOS).
- **Code Signing** là cơ chế dùng cặp khóa bất đối xứng xác nhận nhà phát triển chính chủ đã tạo ra gói cài đặt; còn **Obfuscation & Debug Symbols** là bước thay tên class/method Dart thành ký tự rút gọn lúc biên dịch AOT (`--obfuscate`) đồng thời tách bảng ánh xạ ra file riêng (`--split-debug-info`).

```mermaid
flowchart LR
    Pub["pubspec.yaml: 1.4.2+42<br/>hoặc --build-name / --build-number"] --> Build["flutter build appbundle / ipa<br/>--obfuscate --split-debug-info=build/symbols"]
    Key["Bí mật ký số (Ngoài Git)<br/>Android: key.properties + .jks<br/>iOS: Cert + Profile / .p8"] --> Build
    Build --> Bin["Gói phát hành đã ký<br/>(.aab / .ipa)"]
    Build --> Sym["build/symbols/*.symbols<br/>(Upload Crashlytics / Store)"]
```

## Cách hoạt động

### 1. Quản lý phiên bản (`pubspec.yaml` vs cờ CLI trên CI)

Trong `pubspec.yaml`: `version: 1.4.2+42` sẽ tự động được Flutter chép vào `flutter.versionName` / `flutter.versionCode` (Android) và `FLUTTER_BUILD_NAME` / `FLUTTER_BUILD_NUMBER` (`CFBundleShortVersionString` / `CFBundleVersion` trên iOS).
Khi build trên CI/CD ([12.1.3 CI/CD](cicd_codemagic_github_fastlane.md)), bạn không cần tạo commit tăng `+42 → +43` mỗi lần chạy pipeline — chỉ cần truyền trực tiếp **`--build-number=${{ github.run_number }}`** (hoặc tổng số commit / số tự tăng từ API Store) và **`--build-name=1.4.3`**.

### 2. Android Signing: Upload Key & Play App Signing

Cấu hình chuẩn theo hướng dẫn chính thức của Google Play:
- **Play App Signing (bắt buộc cho app mới):** Google nắm giữ **App Signing Key** thật để ký các APK phân phối tới thiết bị; bạn tạo một **Upload Key** (`keytool -genkey ... -keystore upload-keystore.jks`) dùng để ký file `.aab` trước khi tải lên Play Console. Ưu điểm lớn: lỡ mất hoặc lộ Upload Key, bạn có thể xin Google cấp lại Upload Key mới mà **không mất app**.
- **Tách bí mật khỏi Git:** Lưu thông tin mật khẩu vào `android/key.properties` và thêm ngay `**/key.properties`, `**/*.jks`, `**/*.keystore` vào `.gitignore`. Trong `android/app/build.gradle.kts`, kiểm tra `keyPropertiesFile.exists()` trước khi đọc để đồng đội vẫn build được trên máy không có key phát hành.

### 3. iOS Signing: Certificate, Provisioning Profile và `.p8` / `match`

Hệ sinh thái Apple quản lý ký số chặt chẽ hơn thông qua hai thành phần bắt buộc đi cặp:
- **Apple Distribution Certificate (`.p12`):** Xác nhận danh tính tổ chức/cá nhân phát triển (thường dùng chung cho cả team, giới hạn số lượng trên tài khoản Developer).
- **App Store Provisioning Profile (`.mobileprovision`):** Gắn kết `Certificate` + `Bundle ID` cụ thể + quyền (*Capabilities* như Push Notifications, Associated Domains).
- **Hai hướng tự động hóa phổ biến cho CI/CD:**
  1. **App Store Connect API Key (`.p8`):** Cho phép Xcode (`-allowProvisioningUpdates`), Codemagic hoặc Fastlane tự xác thực qua 3 thông số (`Key ID`, `Issuer ID`, nội dung file `.p8`) để tải/tạo certificate và profile tự động mà không cần mật khẩu Apple ID hay 2FA.
  2. **`fastlane match`:** Lưu trữ Certificate và Profile đã mã hóa bằng mật khẩu vào một Git repository riêng tư (hoặc S3/GCS) để cả nhóm và mọi máy CI dùng chung đúng 1 bộ key đồng nhất.

### 4. `--obfuscate` và `--split-debug-info`: cặp cờ đi liền nhau

Flutter biên dịch mã Dart sang mã máy ARM64 (AOT) nên vốn đã không chứa mã nguồn Dart thô như JavaScript, nhưng **bảng tên class/method vẫn còn** để phục vụ stack trace. Khi truyền:
`--obfuscate --split-debug-info=build/symbols`
- Trình biên dịch thay thế tên hàm/class/biến thành định danh rút gọn.
- Đồng thời **xuất toàn bộ bảng đối chiếu tên thật** ra `build/symbols/app.android-arm64.symbols` (tách khỏi binary, giảm thêm vài trăm KB dung lượng app!).
- **Bắt buộc:** Lưu trữ thư mục `build/symbols` làm build artifact trên CI hoặc tải ngay lên Firebase Crashlytics ([7.1.5 Crashlytics & Analytics](../../session_07/firebase/crashlytics_analytics.md)) bằng `firebase crashlytics:symbols:upload --app=... build/symbols` — nếu thiếu, mọi crash log từ bản build đó sẽ không đọc được tên hàm!

#### Ví dụ: đọc `key.properties` an toàn trong Gradle và đóng gói phát hành kèm Obfuscation

**Bài toán:** Thiết lập `android/app/build.gradle.kts` sao cho bản `release` ký bằng `android/key.properties` (không lưu Git) và chạy lệnh build phát hành tăng `build-number` động, bật làm rối mã nguồn và tách debug symbols.

**Luồng chạy:**

1. Đặt thông tin đường dẫn `.jks` và mật khẩu vào `android/key.properties` (đã liệt kê trong `.gitignore`).
2. Trong `android/app/build.gradle.kts`, kiểm tra tệp `key.properties` tồn tại mới nạp `signingConfigs.create("release")`; cấu hình `buildTypes.release` gắn `signingConfig` này (và giữ R8/minify bật mặc định).
3. Chạy `flutter build appbundle` với `--build-number`, `--obfuscate` và `--split-debug-info=build/symbols` để xuất `.aab` đã ký và thư mục symbols tách biệt sẵn sàng upload lên Crashlytics / Play Console.

```mermaid
sequenceDiagram
    participant Props as android/key.properties (Ngoài Git)
    participant Gradle as build.gradle.kts (signingConfigs)
    participant CLI as flutter build appbundle

    Props->>Gradle: (1) Khai báo storeFile & password ngoài VCS
    Gradle->>Gradle: (2) Nạp signingConfigs.release nếu key.properties tồn tại
    CLI->>Gradle: (3) Build --release --build-number=105 --obfuscate --split-debug-info=build/symbols
    Gradle-->>CLI: Xuất app-prod-release.aab đã ký + build/symbols/*.symbols
```

**Code:**

```properties
# android/key.properties — (1) TUYỆT ĐỐI thêm vào .gitignore, KHÔNG commit!
storePassword=your-strong-store-password
keyPassword=your-strong-key-password
keyAlias=upload
storeFile=../keys/upload-keystore.jks
```

```kotlin
// android/app/build.gradle.kts — (2) Nạp cấu hình ký số an toàn
import java.util.Properties

val keystoreProperties = Properties()
val keystorePropertiesFile = rootProject.file("key.properties")
if (keystorePropertiesFile.exists()) {
    keystorePropertiesFile.inputStream().use { keystoreProperties.load(it) }
}

android {
    signingConfigs {
        if (keystorePropertiesFile.exists()) {
            create("release") {
                keyAlias = keystoreProperties.getProperty("keyAlias")
                keyPassword = keystoreProperties.getProperty("keyPassword")
                storeFile = file(keystoreProperties.getProperty("storeFile"))
                storePassword = keystoreProperties.getProperty("storePassword")
            }
        }
    }
    buildTypes {
        release {
            signingConfig = signingConfigs.findByName("release")
            isMinifyEnabled = true
            isShrinkResources = true
        }
    }
}
```

```bash
# (3) Build AAB phát hành với version động, obfuscate và tách symbols
flutter build appbundle \
  --flavor prod \
  -t lib/main_prod.dart \
  --dart-define-from-file=env/prod.json \
  --build-name=1.4.2 \
  --build-number=105 \
  --obfuscate \
  --split-debug-info=build/symbols
```

**Kết quả:** Sinh ra tệp `build/app/outputs/bundle/prodRelease/app-prod-release.aab` mang phiên bản `1.4.2 (105)`, mã nguồn Dart đã được làm rối và thu gọn, còn thư mục `build/symbols` nằm riêng sẵn sàng gửi lên Firebase Crashlytics.

## Ví dụ thực tế

1. **Giải mã offline một stack trace bị obfuscate từ file log người dùng:** Khi nhận được file crash log chỉ có địa chỉ bộ nhớ mà chưa qua Crashlytics, bạn dùng chính thư mục symbols đã lưu để khôi phục stack trace gốc:

```bash
flutter symbolize -i crash_stack.txt -d build/symbols/app.android-arm64.symbols
```

## Khi nào nên và không nên dùng

- **Luôn bật `--split-debug-info` (kèm `--obfuscate`)** cho mọi bản phát hành Production lên Store để vừa bảo vệ tên class nghiệp vụ vừa thu gọn kích thước app.
- **Không nên bật `--obfuscate`** cho bản build gửi QA test nhanh nội bộ nếu bạn chưa gắn bước upload symbols tự động (vì khi QA gửi ảnh chụp crash trên màn hình debug, rất khó đọc ngay tại chỗ).
- **Cẩn thận với `Enum.name` / `runtimeType.toString()` khi bật `--obfuscate`:** Tên class và tên enum khi bị obfuscate có thể đổi chuỗi! Không bao giờ dùng `object.runtimeType.toString()` làm key JSON, route name hoặc khóa lưu database — hãy dùng chuỗi cố định hoặc `json_serializable` ([5.1.2 JSON Serialization and Codegen](../../session_05/networking/json_serialization_codegen.md)).

## Sai lầm thường gặp

1. **Commit `upload-keystore.jks`, `key.properties` hoặc file `.p8` vào repository Git (dù là repo private):** Chỉ cần một thành viên rời dự án hoặc token clone bị lộ, toàn bộ bí mật ký số bị lộ trong lịch sử Git. Luôn dùng GitHub Secrets / Codemagic Environment Groups dưới dạng chuỗi Base64 để giải mã tạm trên CI rồi xóa sau khi build.
2. **Dùng `--obfuscate` nhưng chỉ lưu `.aab`/`.ipa` mà không lưu lại `build/symbols`:** Khi lên Store xảy ra lỗi, toàn bộ log Crashlytics chỉ hiện các ký tự địa chỉ hex không rõ dòng nào — không thể xử lý.
3. **Sửa `versionCode` thủ công trong `build.gradle.kts` đè mất cấu hình từ Flutter:** Nếu viết cứng `versionCode = 1` thay vì dùng `flutter.versionCode`, cờ `--build-number` từ CLI và giá trị `+B` trong `pubspec.yaml` sẽ bị vô hiệu hoàn toàn.

## Trade-offs

- **Tự quản lý file ký số thủ công vs `fastlane match` / Codemagic Automatic Signing:**
  - *Thủ công:* Ít công cụ trung gian, phù hợp dự án 1 lập trình viên cá nhân.
  - *`fastlane match` / API Key `.p8`:* Mất 30 phút cấu hình lúc đầu, nhưng tránh hoàn toàn lỗi hết hạn Provisioning Profile giữa đêm hay xung đột Certificate giữa nhiều lập trình viên và máy CI.

## Lịch sử phát triển

Google Play chuyển sang yêu cầu bắt buộc **Play App Signing** và định dạng **`.aab`** cho mọi ứng dụng mới từ **tháng 8/2021**, giúp tách Upload Key ra khỏi App Signing Key gốc. Bên phía Flutter, cờ `--obfuscate --split-debug-info` ổn định từ Flutter 1.16+, và từ Flutter 3.x (kết hợp R8 trên Android và `strip` symbols trên iOS) việc gắn chuỗi upload debug symbols tự động lên Firebase Crashlytics CLI đã trở thành chuẩn mực quy trình phát hành chuyên nghiệp.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [Session 12 Overview](../index.md), [12.1.1 Flavors and Environments](flavors_environments.md), [7.1.5 Crashlytics and Analytics](../../session_07/firebase/crashlytics_analytics.md) (`firebase crashlytics:symbols:upload`), [5.1.2 JSON Serialization and Codegen](../../session_05/networking/json_serialization_codegen.md).
- **Học tiếp theo lộ trình:**
  - [12.1.3 CI/CD: Codemagic, GitHub Actions, Fastlane](cicd_codemagic_github_fastlane.md): tự động hóa toàn bộ bước nạp secrets, tăng `--build-number` và build đa nền tảng.
  - [12.2.1 Play Store Deployment](../store/playstore_deployment.md) & [12.2.2 App Store Deployment](../store/appstore_deployment.md).

## Tham khảo

- [Build and release an Android app](https://docs.flutter.dev/deployment/android) & [Obfuscating Dart code](https://docs.flutter.dev/deployment/obfuscate), docs.flutter.dev.
- [fastlane match documentation](https://docs.fastlane.tools/actions/match/), docs.fastlane.tools.
