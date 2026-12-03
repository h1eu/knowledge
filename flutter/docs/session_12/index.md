---
id: flutter.session12.overview
title: "Session 12 Overview: CI/CD & Deployment"
summary: Tổng quan Session 12 — đưa ứng dụng Flutter từ máy cá nhân lên tay hàng triệu người dùng qua quy trình Release Engineering bài bản: tách môi trường với Flavors & `--dart-define-from-file`, ký số & obfuscate mã nguồn kèm debug symbols, tự động hóa kiểm thử/build bằng GitHub Actions / Codemagic / Fastlane, và phát hành an toàn lên Google Play Store lẫn Apple App Store.
status: reviewing
difficulty: intermediate
depth: overview
estimated_reading_time: 8 phút
tags: [flutter, release, cicd, deployment, overview]
prerequisites: [flutter.setup.flutter_cli_fvm, flutter.testing.unit_testing_mocking, flutter.quality.lints_analysis_style]
related: [flutter.firebase.auth_setup, flutter.firebase.crashlytics_analytics, flutter.architecture.dependency_injection]
downstream: [flutter.release.flavors_environments]
learning_outcomes:
  - Giải thích được toàn bộ dây chuyền đưa ứng dụng Flutter từ mã nguồn lên Google Play Store và Apple App Store.
  - Phân biệt được vai trò của Flavors/Environments, Signing/Obfuscation, CI/CD Pipeline và cơ chế phát hành theo giai đoạn trên hai Store.
  - Biết khi nào sử dụng GitHub Actions, Codemagic hay Fastlane phù hợp với nguồn lực và nhu cầu iOS/Android của dự án.
  - Áp dụng được tiêu chí kiểm tra toàn khóa Flutter trước khi phát hành ứng dụng lên môi trường sản xuất.
knowledge_gap: >
  Build tay trên laptop cá nhân bằng file `.jks` lưu thẳng trong repository hoặc quên `--split-debug-info` làm lộ secret và không thể giải mã crash trên Crashlytics; đẩy thẳng bản cập nhật cho 100% người dùng mà không qua Internal/TestFlight hay Staged Rollout khiến một lỗi nghiêm trọng ảnh hưởng toàn bộ người dùng trước khi kịp thu hồi.
---

# Session 12: CI/CD & Deployment

## Giới thiệu

Ở 11 Session trước, bạn đã đi từ ngôn ngữ Dart, Widget, State, Networking, Storage, Firebase, Navigation & Architecture, Animations, Internals & Performance cho tới Testing & Quality. Session 12 là chặng cuối cùng: **biến mã nguồn đã được kiểm thử thành sản phẩm thương mại an toàn, ký số chuẩn mực, build tự động trên CI/CD và phát hành có kiểm soát lên Google Play Store & Apple App Store.**

```mermaid
flowchart LR
    Code["Mã nguồn & Tests<br/>(Session 11)"] --> CI["12.1.3 CI Checks<br/>format → analyze → test"]
    CI --> Env["12.1.1 Flavors & Environments<br/>dev / staging / prod<br/>--dart-define-from-file"]
    Env --> Sign["12.1.2 Signing & Versioning<br/>Keystore / .p8 + SemVer<br/>--obfuscate --split-debug-info"]
    Sign --> Play["12.2.1 Play Store<br/>.aab → Internal → Closed → Staged Rollout"]
    Sign --> AppStore["12.2.2 App Store<br/>.ipa → TestFlight → Phased Release 7 ngày"]
```

## Nội dung Session

- **12.1 Release Engineering**:
  - [12.1.1 Flavors and Environments](release/flavors_environments.md): kết hợp 3 lớp tách môi trường (Dart entrypoints, `--dart-define-from-file`, Native `productFlavors` Android & Xcode Schemes iOS), cấu hình assets theo flavor, tách Firebase theo môi trường và giới hạn bảo mật của `--dart-define`.
  - [12.1.2 Signing and Versioning](release/signing_versioning.md): quy chuẩn SemVer trong `pubspec.yaml` (`--build-name` / `--build-number`), Android Upload Key (`key.properties` ngoài Git) & Play App Signing, iOS Distribution Certificate / `.p8` / `fastlane match`, cùng `--obfuscate --split-debug-info` upload lên Crashlytics.
  - [12.1.3 CI/CD: Codemagic, GitHub Actions, Fastlane](release/cicd_codemagic_github_fastlane.md): thiết kế workflow tách pha CI (Linux runner chạy format/analyze/test) và CD (build signed AAB/IPA với secrets mã hóa), đối chiếu GitHub Actions vs Codemagic vs Fastlane.
- **12.2 Store and Operations**:
  - [12.2.1 Play Store Deployment](store/playstore_deployment.md): đóng gói `.aab`, các track Internal / Closed (12 tester / 14 ngày cho tài khoản cá nhân) / Open / Production, Staged Rollout + Halt Rollout, Data Safety & tự động hóa bằng Fastlane `supply`.
  - [12.2.2 App Store Deployment](store/appstore_deployment.md): `flutter build ipa`, TestFlight Internal/External Review, Phased Release 7 ngày của Apple, xử lý 4 lỗi Review hay bị từ chối nhất (`PrivacyInfo.xcprivacy`, mô tả quyền, Sign in with Apple / xóa tài khoản, tài khoản demo) và Fastlane `pilot`.

## Bản đồ khái niệm từ Android sang Flutter

| Android | Flutter | Học ở |
|---|---|---|
| `productFlavors` + `BuildConfig` | `productFlavors` (Android) + Xcode Schemes (iOS) + `--dart-define-from-file` | 12.1.1 |
| `versionName` / `versionCode` + `.jks` + R8 mapping | `pubspec.yaml` `version` + `--build-number` + `--split-debug-info` | 12.1.2 |
| GitHub Actions + Fastlane (`supply`) | GitHub Actions / Codemagic + Fastlane (`supply` & `pilot`) | 12.1.3 |
| Google Play Console Tracks & Staged Rollout | `.aab` + Play Console Tracks & Staged Rollout | 12.2.1 |
| *(iOS mới khi sang Flutter)* App Store Connect & TestFlight | `.ipa` + TestFlight + `PrivacyInfo.xcprivacy` + Phased Release | 12.2.2 |

## Thứ tự học đề xuất

- **Đi tuần tự 12.1.1 → 12.1.2 → 12.1.3 → 12.2.1 → 12.2.2.** Ba bài đầu chuẩn hóa dự án về mặt kỹ thuật (`flavor`, chữ ký, CI/CD), hai bài sau đưa sản phẩm vượt qua quy trình kiểm duyệt và phát hành thực tế trên hai kho ứng dụng lớn nhất.

## Tiêu chí hoàn thành toàn khóa

Bạn đã hoàn tất trọn bộ **12 Session Flutter Knowledge OS** khi tự tin thực hiện trọn vẹn quy trình sau:

- Tách được tối thiểu `dev` và `prod` cài song song trên cùng điện thoại bằng Flavor + `--dart-define-from-file` (12.1.1).
- Thiết lập được quy trình build `--release --obfuscate --split-debug-info` không chứa secret trong Git và giải mã được stack trace trên Crashlytics (12.1.2).
- Dựng được pipeline CI/CD tự động chạy `format` → `analyze` → `test` trên mỗi PR và đẩy bản build ký số lên Internal Track / TestFlight (12.1.3, 12.2.1, 12.2.2).

## Tham khảo

- [Deployment overview](https://docs.flutter.dev/deployment), docs.flutter.dev.
- [Build and release an Android app](https://docs.flutter.dev/deployment/android) & [Build and release an iOS app](https://docs.flutter.dev/deployment/ios), docs.flutter.dev.
- [Continuous delivery with Flutter](https://docs.flutter.dev/deployment/cd), docs.flutter.dev.
