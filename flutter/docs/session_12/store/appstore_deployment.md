---
id: flutter.store.appstore_deployment
title: App Store Deployment
summary: "Phát hành ứng dụng Flutter lên Apple đòi hỏi build file `.ipa` trên môi trường **macOS (Xcode)** bằng `flutter build ipa`, kiểm thử qua **TestFlight** (Internal không cần duyệt, External cần Beta App Review), vượt qua bộ quy tắc **App Store Review Guidelines** (`PrivacyInfo.xcprivacy`, mô tả `Info.plist`, xóa tài khoản, Sign in with Apple) rồi mở rộng dần trong 7 ngày với **Phased Release**; có thể tự động hóa qua App Store Connect API Key (`.p8`) và Fastlane `pilot`."
status: reviewing
difficulty: intermediate
depth: standard
estimated_reading_time: 20 phút
tags: [flutter, deployment, app-store, testflight, ios]
prerequisites: [flutter.release.signing_versioning, flutter.release.cicd_codemagic_github_fastlane]
related: [flutter.store.playstore_deployment, flutter.firebase.crashlytics_analytics]
learning_outcomes:
  - Giải thích được quy trình build .ipa trên macOS, phân biệt TestFlight Internal với External và cơ chế Phased Release 7 ngày của Apple.
  - Triển khai được quy trình build và upload lên TestFlight bằng App Store Connect API Key (.p8) hoặc Fastlane pilot.
  - Biết khi nào cần bổ sung PrivacyInfo.xcprivacy, nút xóa tài khoản (5.1.1(v)) và Sign in with Apple (4.8) để không bị từ chối khi nộp duyệt.
  - Nhận diện được những lỗi App Store Review hay gặp nhất như thiếu tài khoản demo cho Reviewer, mô tả quyền Info.plist chung chung hay quên nâng build number.
knowledge_gap: >
  Nộp bản build lên App Store mà quên tạo **tài khoản demo** khi app có màn hình đăng nhập, viết chuỗi mô tả quyền Camera/Location sơ sài kiểu *"Để dùng app"*, hoặc thêm đăng nhập Google/Facebook mà thiếu **Sign in with Apple** và **nút xóa tài khoản trong app** — tất cả đều dẫn tới bị Apple từ chối (Reject) chỉ sau vài giờ đợi Review, làm trễ lịch phát hành.
---

# App Store Deployment

## Vấn đề cần giải quyết

Ngay cả những lập trình viên Android giàu kinh nghiệm khi chuyển sang Flutter đều thường bất ngờ trước độ khắt khe của quy trình đưa app lên **Apple App Store**:

1. **Bắt buộc biên dịch trên macOS/Xcode:** Không thể build `.ipa` trên Windows hay Linux; mọi bước build và upload lên App Store Connect đều cần máy Mac (hoặc `macos-latest` runner trên CI).
2. **Kiểm duyệt bởi con người (Human App Review):** Khác với phần lớn kiểm duyệt tự động trên Google Play, nhân viên Apple Review cài trực tiếp app của bạn, bấm từng nút đăng nhập/thanh toán và đối chiếu từng dòng mô tả quyền trong `Info.plist` lẫn **Privacy Manifest (`PrivacyInfo.xcprivacy`)**.

## Sau khi học xong

- Giải thích được quy trình build .ipa trên macOS, phân biệt TestFlight Internal với External và cơ chế Phased Release 7 ngày của Apple.
- Triển khai được quy trình build và upload lên TestFlight bằng App Store Connect API Key (.p8) hoặc Fastlane pilot.
- Biết khi nào cần bổ sung PrivacyInfo.xcprivacy, nút xóa tài khoản (5.1.1(v)) và Sign in with Apple (4.8) để không bị từ chối khi nộp duyệt.
- Nhận diện được những lỗi App Store Review hay gặp nhất như thiếu tài khoản demo cho Reviewer, mô tả quyền Info.plist chung chung hay quên nâng build number.

## App Store Deployment là gì?

**App Store Deployment** là quy trình biên dịch đóng gói ứng dụng iOS thành tệp **`.ipa`** (`flutter build ipa`), xác thực tải lên **App Store Connect** (thường bằng API Key `.p8`), thử nghiệm qua **TestFlight**, hoàn tất kiểm duyệt **App Store Review**, và phân phối tới người dùng theo lộ trình **Phased Release** kéo dài 7 ngày.

```mermaid
flowchart LR
    Mac["macOS + Xcode<br/>flutter build ipa"] --> ASC["App Store Connect<br/>(API Key .p8 / fastlane pilot)"]
    ASC --> TF["TestFlight<br/>Internal (100 dev, ~15p) / External (10.000 tester, cần Beta Review)"]
    TF --> Rev["App Store Review<br/>Human Reviewer kiểm tra Guidelines"]
    Rev -->|"Approved"| Phased["Phased Release (7 ngày)<br/>1% → 2% → 5% → 10% → 20% → 50% → 100%"]
```

## Cách hoạt động

### 1. Từ `flutter build ipa` tới TestFlight và Phased Release

- **Đóng gói bằng `flutter build ipa`:** Từ Flutter 2.x+, lệnh `flutter build ipa --release --obfuscate --split-debug-info=build/symbols` (kèm `--export-options-plist=ios/ExportOptions.plist` khi chạy trên CI) xuất ra file `.ipa` hoàn chỉnh sẵn sàng tải lên App Store Connect.
- **TestFlight chia 2 nhóm:**
  - *Internal Testing (tối đa 100 thành viên trong App Store Connect team):* Bản build sau khi xử lý xong (~10–20 phút) hiện thẳng trên máy tester mà **không cần Beta Review**.
  - *External Testing (tối đa 10.000 người qua email/link công khai):* Phải qua **Beta App Review** ở bản build đầu tiên của mỗi `version` mới (thường mất 24 giờ).
- **Phased Release for Automatic Updates:** Khi chọn phát hành tự động theo giai đoạn, Apple tự mở dần bản cập nhật trong **7 ngày (`1% → 2% → 5% → 10% → 20% → 50% → 100%`)**, kèm nút **Pause Release** (tối đa 30 ngày) nếu Crashlytics ([7.1.5](../../session_07/firebase/crashlytics_analytics.md)) ghi nhận lỗi nghiêm trọng. Lưu ý người dùng tự bấm nút *Update* trên App Store vẫn nhận được bản mới ngay.

### 2. Bốn nguyên nhân bị Apple từ chối (Reject) phổ biến nhất

1. **Thiếu `PrivacyInfo.xcprivacy` (Privacy Manifest — bắt buộc từ tháng 5/2024):** Nếu app hoặc SDK bên thứ ba (`SharedPreferences` / `NSUserDefaults`, `file_timestamp`, `disk_space`, `system_boot_time`...) gọi nhóm *Required Reason APIs* của Apple mà thiếu file khai báo lý do trong `ios/Runner/PrivacyInfo.xcprivacy`, Apple sẽ từ chối ngay khi upload hoặc gửi email cảnh báo ITMS-91053. Các package lớn như `shared_preferences`, `firebase_*` phiên bản mới đã tự nhúng Privacy Manifest riêng, nhưng ứng dụng chính vẫn nên khai báo rõ phần app sử dụng trực tiếp.
2. **Thiếu tài khoản xóa & Sign in with Apple (Guideline 5.1.1(v) & 4.8):**
   - Nếu app cho phép người dùng **tạo tài khoản**, bắt buộc phải có tính năng **xóa vĩnh viễn tài khoản ngay bên trong app** (không được chỉ đặt một link mở web hoặc bắt gửi email nhờ admin xóa!).
   - Nếu app hỗ trợ đăng nhập mạng xã hội bên thứ ba (như Google Sign-In hay Facebook ở bài [7.1.1](../../session_07/firebase/firebase_auth_setup.md)), bắt buộc phải cung cấp thêm tùy chọn **Sign in with Apple** ngang hàng.
3. **Mô tả quyền `NS*UsageDescription` trong `Info.plist` quá chung chung (Guideline 5.1.1):** Ví dụ `NSCameraUsageDescription` chỉ ghi `"Cần quyền camera"` sẽ bị từ chối ngay — phải ghi cụ thể tính năng thực tế của người dùng, ví dụ *"Ứng dụng cần truy cập máy ảnh để bạn quét mã QR vé điện tử và chụp ảnh hộ chiếu khi làm thủ tục"*.
4. **Thiếu tài khoản Demo cho Reviewer:** Nếu màn hình đầu tiên là đăng nhập (hoặc có tính năng ẩn sau đăng nhập), bắt buộc phải điền sẵn một **tài khoản test hoạt động ổn định (không yêu cầu OTP qua SIM thật ở Việt Nam)** vào mục *App Review Information* trong App Store Connect.

#### Ví dụ: `ios/fastlane/Fastfile` dùng API Key `.p8` build IPA và đẩy TestFlight

**Bài toán:** Tự động hóa bước xây dựng `.ipa` đã làm rối mã trên runner macOS và tải lên **TestFlight** bằng App Store Connect API Key (`.p8`) mà không phải nhập mật khẩu Apple ID hay mã xác thực 2FA.

**Luồng chạy:**

1. Nạp thông tin **App Store Connect API Key** (`key_id`, `issuer_id`, nội dung `key_content` giải mã từ Secrets) thông qua action `app_store_connect_api_key` — đây là bước thay thế hoàn toàn đăng nhập Apple ID thủ công trên CI.
2. Gọi `flutter build ipa` truyền kèm `--export-options-plist=ios/ExportOptions.plist`, `--build-number`, `--obfuscate` và `--split-debug-info=build/symbols` để đóng gói tệp `.ipa` chuẩn ký bằng Distribution Profile.
3. Gọi `upload_to_testflight` (`pilot`) chỉ định `ipa`, `api_key` vừa tạo và đặt `skip_waiting_for_build_processing: true` để job CI kết thúc ngay sau khi Apple nhận đủ file (tránh tốn thêm 15 phút tiền thuê máy Mac chỉ để ngồi chờ server Apple xử lý).

```mermaid
sequenceDiagram
    participant CI as macOS Runner / CLI
    participant FL as Fastlane (pilot)
    participant Flutter as flutter build ipa
    participant ASC as App Store Connect / TestFlight

    CI->>FL: (1) app_store_connect_api_key (.p8 từ Secrets)
    FL->>Flutter: (2) flutter build ipa --export-options-plist --obfuscate
    Flutter-->>FL: Xuất build/ios/ipa/*.ipa + symbols
    FL->>ASC: (3) upload_to_testflight (skip_waiting_for_build_processing: true)
    ASC-->>CI: Nhận gói tin thành công → TestFlight xử lý nền
```

**Code:**

```ruby
# ios/fastlane/Fastfile
default_platform(:ios)

platform :ios do
  desc "Build IPA phát hành và đẩy lên TestFlight bằng API Key (.p8)"
  lane :beta do
    api_key = app_store_connect_api_key(                           # (1) Xác thực không cần 2FA
      key_id: ENV["ASC_KEY_ID"],
      issuer_id: ENV["ASC_ISSUER_ID"],
      key_content: ENV["ASC_KEY_P8_CONTENT"],
      is_key_content_base64: true
    )

    sh(                                                            # (2) Build IPA kèm obfuscate & symbols
      "cd ../.. && flutter build ipa " \
      "--flavor prod " \
      "-t lib/main_prod.dart " \
      "--dart-define-from-file=env/prod.json " \
      "--build-number=#{ENV['BUILD_NUMBER'] || '1'} " \
      "--export-options-plist=ios/ExportOptions.plist " \
      "--obfuscate " \
      "--split-debug-info=build/symbols"
    )

    upload_to_testflight(                                          # (3) Tải lên TestFlight qua Fastlane pilot
      api_key: api_key,
      ipa: "../build/ios/ipa/travel_app.ipa",
      skip_waiting_for_build_processing: true                      # (3) Tiết kiệm phút chạy macOS runner
    )
  end
end
```

**Kết quả:** Pipeline macOS hoàn thành biên dịch `.ipa` và gửi lên TestFlight hoàn toàn không cần tương tác bàn phím; đội ngũ nội bộ nhận được thông báo cài bản build mới qua ứng dụng TestFlight ngay sau khi Apple xử lý xong gói tin.

## Ví dụ thực tế

1. **Nội dung tối thiểu của `ios/ExportOptions.plist` cho phân phối App Store (`method: app-store-connect` từ Xcode 15.4+):**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>method</key>
  <string>app-store-connect</string>
  <key>signingStyle</key>
  <string>automatic</string>
  <key>teamID</key>
  <string>YOUR_APPLE_TEAM_ID</string>
</dict>
</plist>
```

> [!NOTE]
> `signingStyle: automatic` phù hợp khi build trên máy Mac cá nhân đã đăng nhập Apple ID trong Xcode hoặc trên Codemagic; còn trên runner CI dùng **`fastlane match`**, hãy chuyển `signingStyle` sang `manual` kèm từ điển `provisioningProfiles` ánh xạ từng `Bundle ID` với tên Provisioning Profile tương ứng.

## Khi nào nên và không nên dùng

- **Luôn dùng TestFlight Internal** kiểm tra trên thiết bị iPhone thật trước khi nhấn gửi App Store Review (nhiều lỗi chỉ hiện ở bản Release có `--obfuscate` hoặc Push Notification môi trường Production APS mà máy Simulator không có!).
- **Luôn bật Phased Release (7 ngày)** khi phát hành bản cập nhật mới — trừ bản vá khẩn cấp cho một crash nghiêm trọng đang ảnh hưởng 100% người dùng thì mới chọn phát hành ngay 100%.

## Sai lầm thường gặp

1. **Nộp trùng `CFBundleVersion` (`--build-number`) khi đẩy lại bản sửa lỗi lên TestFlight:** Dù chỉ sửa 1 dòng text và chưa xuất bản ra App Store, nếu số `build-number` mới không **lớn hơn** mọi bản đã từng upload trong cùng `version` `1.4.2`, máy chủ Apple lập tức từ chối khi upload.
2. **Dùng chuỗi `exportOptionsPlist` cũ `app-store` trên Xcode 16+:** Xcode mới khuyến nghị đổi giá trị `<key>method</key>` sang `app-store-connect` (thay cho `app-store` cũ) để tương thích các cờ xuất `.ipa` hiện tại.
3. **Thử nghiệm thanh toán hoặc tính năng nội bộ trên app rồi để sót nút giả lập "Bypass Payment" hoặc chữ "Test / Dev" khi gửi Reviewer:** Apple Reviewer phát hiện giao diện chưa hoàn thiện (*Guideline 2.1 — App Completeness*) hoặc thanh toán ngoài In-App Purchase (*Guideline 3.1.1*) sẽ từ chối ngay lập tức.

## Trade-offs

- **Fastlane `pilot` với API Key `.p8` vs Xcode Organizer / Transporter app:**
  - *Fastlane `pilot` + `.p8`:* Tự động hóa hoàn toàn trên CI/CD (`macos-latest` hoặc Codemagic), không phụ thuộc phiên đăng nhập Apple ID 2FA của một cá nhân.
  - *Xcode Organizer / Transporter:* Trực quan, dễ bấm cho lần nộp đầu tiên ngay trên máy Mac cá nhân khi chưa dựng CI, nhưng khó lặp lại nhất quán khi team mở rộng.

## Lịch sử phát triển

Từ Flutter 2.0+ (2021), lệnh **`flutter build ipa`** thay thế quy trình phải mở Xcode Archive bằng tay qua `flutter build ios` rồi export thủ công. Đến giai đoạn **2024–2026**, Apple siết chặt hàng loạt tiêu chuẩn quyền riêng tư và vận hành: bắt buộc **Privacy Manifest (`PrivacyInfo.xcprivacy`)** kèm *Required Reason APIs*, bắt buộc nút **xóa tài khoản trong app** (`5.1.1(v)`), và chuẩn hóa xác thực CI qua **App Store Connect API Key (`.p8`)**.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [Session 12 Overview](../index.md), [12.1.2 Signing and Versioning](../release/signing_versioning.md), [12.1.3 CI/CD: Codemagic, GitHub Actions, Fastlane](../release/cicd_codemagic_github_fastlane.md).
- **Liên quan trực tiếp:**
  - [7.1.1 Firebase Setup and Authentication](../../session_07/firebase/firebase_auth_setup.md): yêu cầu *Sign in with Apple* khi app hỗ trợ đăng nhập bên thứ ba.
  - [7.1.5 Crashlytics and Analytics](../../session_07/firebase/crashlytics_analytics.md): theo dõi crash trong 7 ngày *Phased Release* và dSYM/debug symbols trên iOS.
  - [12.2.1 Play Store Deployment](playstore_deployment.md): đối chiếu quy trình phát hành song song phía Google Play.

## Tham khảo

- [Build and release an iOS app](https://docs.flutter.dev/deployment/ios), docs.flutter.dev.
- [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/) & [Privacy manifest files](https://developer.apple.com/documentation/bundleresources/privacy_manifest_files), developer.apple.com.
- [Fastlane `upload_to_testflight` (`pilot`)](https://docs.fastlane.tools/actions/upload_to_testflight/), docs.fastlane.tools.
