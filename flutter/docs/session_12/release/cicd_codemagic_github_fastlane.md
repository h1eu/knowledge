---
id: flutter.release.cicd_codemagic_github_fastlane
title: "CI/CD: Codemagic, GitHub Actions, Fastlane"
summary: "Pipeline CI/CD Flutter tách rõ hai chặng: **CI trên mọi Pull Request** chạy trên Linux runner giá rẻ (`dart format` → `dart analyze --fatal-infos` → `flutter test`), và **CD khi cắt nhánh phát hành** giải mã khóa ký từ Secrets, truyền `--build-number` + `--obfuscate --split-debug-info`, xuất `.aab` / `.ipa` và giao cho Fastlane đẩy lên Play Console & TestFlight."
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 26 phút
tags: [flutter, cicd, github-actions, codemagic, fastlane]
prerequisites: [flutter.release.signing_versioning, flutter.quality.lints_analysis_style, flutter.testing.unit_testing_mocking]
related: [flutter.store.playstore_deployment, flutter.store.appstore_deployment]
learning_outcomes:
  - Giải thích được kiến trúc tách biệt hai giai đoạn CI (kiểm tra chất lượng trên PR) và CD (ký số, build và phát hành đa nền tảng).
  - Thiết kế được pipeline GitHub Actions cho Flutter có cache SDK/Pub, giải mã Keystore an toàn và build phát hành.
  - Biết khi nào sử dụng GitHub Actions, Codemagic hoặc kết hợp Fastlane làm lớp điều phối chung cho cả local lẫn CI.
  - Nhận diện được các sai lầm phổ biến như chạy macOS runner đắt đỏ cho mọi PR, lộ secret trong log hoặc quên gắn concurrency hủy job cũ.
knowledge_gap: >
  Chạy build iOS trên macOS runner ở mọi lần push commit nhỏ khiến đội tốn sạch phút chạy miễn phí trong vài ngày; hoặc viết lệnh upload trực tiếp vào file YAML của GitHub Actions làm cả team phụ thuộc hoàn toàn vào nhà cung cấp CI, không thể chạy thử bước đẩy Store trên máy cá nhân khi khẩn cấp.
---

# CI/CD: Codemagic, GitHub Actions, Fastlane

## Vấn đề cần giải quyết

Dù bạn đã viết đủ test ([11.1.1](../../session_11/testing/unit_testing_mocking.md)), bật strict lints ([11.2.1](../../session_11/quality/lints_analysis_style.md)) và tách khóa ký số ([12.1.2](signing_versioning.md)), nếu vẫn làm bằng tay trên laptop cá nhân:

1. Chỉ cần một thành viên quên chạy `flutter test` trước khi `git merge` là nhánh `main` hỏng ngay lập tức.
2. Mỗi lần phát hành phải đợi 15 phút máy dev treo cứng để build Android + iOS, rồi tự tay upload symbols và kéo thả file lên Store — cực kỳ tốn thời gian và dễ sai sót phiên bản.

**CI/CD** (Continuous Integration / Continuous Delivery) giao toàn bộ quy trình đó cho máy chủ tự động chạy lặp lại chính xác 100% mỗi lần có PR hoặc git tag.

## Sau khi học xong

- Giải thích được kiến trúc tách biệt hai giai đoạn CI (kiểm tra chất lượng trên PR) và CD (ký số, build và phát hành đa nền tảng).
- Thiết kế được pipeline GitHub Actions cho Flutter có cache SDK/Pub, giải mã Keystore an toàn và build phát hành.
- Biết khi nào sử dụng GitHub Actions, Codemagic hoặc kết hợp Fastlane làm lớp điều phối chung cho cả local lẫn CI.
- Nhận diện được các sai lầm phổ biến như chạy macOS runner đắt đỏ cho mọi PR, lộ secret trong log hoặc quên gắn concurrency hủy job cũ.

## CI/CD: Codemagic, GitHub Actions, Fastlane là gì?

- **CI (Continuous Integration):** Tự động kiểm tra chất lượng mỗi khi mở hoặc cập nhật Pull Request (`dart format`, `dart analyze --fatal-infos`, `flutter test`). Chạy hoàn toàn trên **Linux (`ubuntu-latest`)** trong vài phút.
- **CD (Continuous Delivery/Deployment):** Tự động khi hợp nhất vào nhánh `release`/`main` hoặc gắn git tag (`v1.4.2`): giải mã bí mật, chạy `flutter build appbundle` (trên Linux) và `flutter build ipa` (trên **macOS** — yêu cầu bắt buộc của Apple Xcode), upload symbols và đẩy lên Store.
- **Fastlane:** Bộ công cụ Ruby trung lập với CI (chạy được cả trên laptop, GitHub Actions lẫn Codemagic) chuyên lo các tác vụ Store/Signing: **`match`** (đồng bộ chứng chỉ iOS), **`supply`** (đẩy lên Play Store), **`pilot`** (đẩy lên TestFlight).

```mermaid
flowchart LR
    PR["Pull Request"] --> LinuxCI["CI Job (ubuntu-latest)<br/>format → analyze → test"]
    Tag["Push main / Tag v*"] --> LinuxCI
    LinuxCI -->|"Chỉ pass mới đi tiếp"| AndroidCD["CD Android (ubuntu-latest)<br/>Giải mã JKS → build .aab → supply"]
    LinuxCI -->|"Chỉ pass mới đi tiếp"| IOSCD["CD iOS (macos-latest)<br/>API Key .p8 / match → build .ipa → pilot"]
```

## Cách hoạt động

### 1. So sánh GitHub Actions vs Codemagic vs Fastlane

| Tiêu chí | **GitHub Actions** | **Codemagic** | **Fastlane (kết hợp CI)** |
|---|---|---|---|
| **Thế mạnh lớn nhất** | Miễn phí hào phóng cho repo public, tích hợp ngay PR/Secrets trên GitHub | Chuyên biệt cho Flutter, giao diện cấu hình ký iOS `.p8`/Play Store cực nhanh | Viết logic ký & upload 1 lần trong `Fastfile`, đổi CI không phải viết lại |
| **Chi phí macOS runner** | Hệ số tính phút đắt hơn Linux (**10×** ở gói tiêu chuẩn) | Có gói cố định / M2 Mac mini build iOS nhanh | Phụ thuộc runner bên dưới |
| **Khi nào chọn?** | Dự án đã đặt code trên GitHub, muốn tự kiểm soát toàn bộ YAML | Team ít kinh nghiệm Xcode/Fastlane muốn lên TestFlight nhanh trong 1 buổi | Team cần quy trình build/upload chuẩn hóa dùng chung mọi nơi |

### 2. Kiến trúc tối ưu chi phí & bảo mật trên CI

1. **Runner nào cho việc gì:** `dart format`, `dart analyze`, `flutter test` và `flutter build appbundle` chạy 100% trên **`ubuntu-latest`** siêu rẻ và nhanh. Chỉ bước `flutter build ipa` mới gọi tới **`macos-latest`**.
2. **Cache Flutter & Pub (`subosito/flutter-action` với `cache: true`):** Giảm thời gian tải SDK và giải quyết `pubspec.lock` từ 2 phút xuống dưới 15 giây; chốt cứng version từ `.fvmrc` ([2.1.1 Flutter CLI and FVM](../../session_02/setup/flutter_cli_fvm.md)) bằng `flutter-version-file`.
3. **Truyền bí mật dưới dạng Base64:** Mã hóa file `upload-keystore.jks` (`base64 -i upload-keystore.jks | pbcopy`) lưu vào GitHub Secrets; lúc chạy trên runner thì giải mã ra file tạm, build xong và tự hủy runner (không bao giờ `echo` biến mật khẩu ra stdout).
4. **Hủy job lỗi thời với `concurrency`:** Khi dev push 3 commit liên tiếp lên cùng một PR trong 2 phút, `cancel-in-progress: true` lập tức hủy 2 lượt CI cũ để tiết kiệm phút chạy.

#### Ví dụ: workflow `.github/workflows/ci_cd.yml` tách CI kiểm tra PR và CD build Android phát hành

**Bài toán:** Thiết lập workflow GitHub Actions chạy `format` → `analyze` → `test` trên mọi Pull Request (không chạm vào secret), và chỉ khi push lên nhánh `main` mới kích hoạt job `build_android` giải mã Keystore từ Secrets, build file `.aab` gắn `--build-number=${{ github.run_number }}` kèm `--obfuscate --split-debug-info`, rồi lưu `.aab` và `build/symbols` làm artifact.

**Luồng chạy:**

1. Job `verify` chạy trên `ubuntu-latest` ở mọi PR/push: cài đúng phiên bản Flutter từ `.fvmrc` (có cache), chạy `flutter pub get`, rồi kiểm tra lần lượt `dart format`, `dart analyze --fatal-infos` và `flutter test`.
2. Chỉ khi sự kiện là push vào `main` và job `verify` thành công (`needs: verify`), job `build_android` mới khởi chạy; workflow giải mã `KEYSTORE_BASE64` và tạo `android/key.properties` tạm thời trong bộ nhớ runner.
3. Thực thi `flutter build appbundle` với `--flavor prod`, `--dart-define-from-file`, `--build-number=${{ github.run_number }}` và `--obfuscate --split-debug-info=build/symbols`, sau đó tải lên Artifacts (hoặc giao cho Fastlane đẩy lên Store).

```mermaid
sequenceDiagram
    participant GH as GitHub Event (PR / push main)
    participant CI as Job: verify (ubuntu-latest)
    participant CD as Job: build_android (ubuntu-latest)
    participant Art as GitHub Artifacts / Store

    GH->>CI: (1) Kích hoạt format → analyze --fatal-infos → flutter test
    CI-->>CD: (2) PR pass! Nếu là push main → giải mã Secrets (.jks & key.properties)
    CD->>CD: (3) flutter build appbundle --obfuscate --split-debug-info=build/symbols
    CD->>Art: (3) Upload .aab & symbols (sẵn sàng nộp Store & Crashlytics)
```

**Code:**

```yaml
# .github/workflows/ci_cd.yml
name: Flutter CI/CD

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  verify:                                                          # (1) Chạy nhanh trên mọi PR, không cần secrets
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: subosito/flutter-action@v2
        with:
          flutter-version-file: ".fvmrc"
          cache: true
      - run: flutter pub get
      - run: dart format --output=none --set-exit-if-changed .
      - run: dart analyze --fatal-infos
      - run: flutter test

  build_android:                                                   # (2) Chỉ build ký số khi merge vào main
    needs: verify
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"
      - uses: subosito/flutter-action@v2
        with:
          flutter-version-file: ".fvmrc"
          cache: true

      - name: Giải mã Keystore & env từ Secrets                   # (2) Không lưu file nhạy cảm trong Git
        env:
          KEYSTORE_B64: ${{ secrets.ANDROID_KEYSTORE_BASE64 }}
          KEY_PROPS: ${{ secrets.ANDROID_KEY_PROPERTIES }}
          PROD_ENV: ${{ secrets.ENV_PROD_JSON }}
        run: |
          mkdir -p android/keys env
          echo "$KEYSTORE_B64" | base64 -d > android/keys/upload-keystore.jks
          printf "%s" "$KEY_PROPS" > android/key.properties
          printf "%s" "$PROD_ENV" > env/prod.json

      - name: Build signed AAB & Debug Symbols                     # (3) Build phát hành kèm obfuscate
        run: |
          flutter build appbundle \
            --flavor prod \
            -t lib/main_prod.dart \
            --dart-define-from-file=env/prod.json \
            --build-number=${{ github.run_number }} \
            --obfuscate \
            --split-debug-info=build/symbols

      - uses: actions/upload-artifact@v4                           # (3) Lưu trữ AAB & symbols an toàn
        with:
          name: android-prod-${{ github.run_number }}
          path: |
            build/app/outputs/bundle/prodRelease/*.aab
            build/symbols/
```

**Kết quả:** Mọi Pull Request đều được rà soát chuẩn định dạng, strict lints và bộ test tự động trong vài phút; ngay khi hợp nhất vào `main`, pipeline tự động sinh file `.aab` đã ký hợp lệ cùng bộ `build/symbols` mà không lập trình viên nào phải chạm tay ký thủ công.

## Ví dụ thực tế

1. **Cấu trúc `codemagic.yaml` gọn cho team chọn Codemagic:** Chỉ cần khai báo `groups: [google_play_credentials, app_store_credentials]` trong `environment:`, Codemagic tự động cài chứng chỉ iOS qua App Store Connect API Key và cung cấp sẵn `flutter-build-ipa` + `publishing.google_play` / `publishing.app_store_connect`.

## Khi nào nên và không nên dùng

- **Luôn bật job CI (`verify`) từ ngày đầu** ngay cả với team 1–2 người — chi phí `ubuntu-latest` gần như bằng 0 nhưng giữ sạch sẽ chất lượng repo dài lâu.
- **Chỉ thêm job CD lên Store tự động** sau khi bạn đã hiểu và thực hiện thành công lần ký tay đầu tiên cho Play Store ([12.2.1](../store/playstore_deployment.md)) và App Store ([12.2.2](../store/appstore_deployment.md)) (vì lần nộp đầu tiên trên cả hai Store vẫn cần khai báo metadata trên Console).

## Sai lầm thường gặp

1. **Chạy `flutter build ipa` trên mọi Pull Request:** Khiến hóa đơn GitHub Actions macOS tăng vọt gấp 10 lần không cần thiết. Chỉ chạy build iOS khi merge vào nhánh `release` / gắn git tag hoặc nhấn nút thủ công `workflow_dispatch`.
2. **Để `pull_request` từ fork bên ngoài (ở repo open-source) đọc được `secrets`:** Luôn tách riêng job không cần secrets (`verify`) cho PR, còn job đụng tới secrets (`build_android` / `build_ios`) chỉ kích hoạt trên `push` vào nhánh bảo vệ hoặc `environment` có người duyệt thủ công.
3. **Không gắn `flutter-version-file: ".fvmrc"`:** Chạy `subosito/flutter-action` với `channel: stable` trôi nổi khiến ngày mai Flutter ra bản mới có breaking lints là toàn bộ PR đang mở tự dưng báo đỏ hàng loạt!

## Trade-offs

- **GitHub Actions vs Codemagic:**
  - *GitHub Actions:* Miễn phí cao, toàn bộ quy trình nằm cạnh code và Issue/PR trên GitHub; nhưng phải tự viết script giải mã `.jks` / `.p8` (hoặc cài Fastlane).
  - *Codemagic:* Giao diện thiết lập ký iOS và phát hành đa Store cực kỳ trực quan cho Flutter, tối ưu máy Mac build nhanh; nhưng giới hạn phút miễn phí ít hơn (500 phút/tháng) và phụ thuộc vào nền tảng ngoài GitHub.

## Lịch sử phát triển

Trước đây build Flutter CI/CD đòi hỏi tự duy trì Jenkins hoặc máy Mac mini tại văn phòng khá vất vả. Từ 2019, **Codemagic** (của Nevercode) ra mắt làm CI/CD chuyên Flutter đầu tiên, cùng thời điểm **GitHub Actions** bùng nổ với hệ sinh thái action cộng đồng (`subosito/flutter-action`). Hiện nay mô hình phổ biến nhất ở các công ty là dùng GitHub Actions (hoặc Codemagic) làm lớp điều phối + **Fastlane** làm lớp đóng gói đẩy Store chuẩn hóa.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [Session 12 Overview](../index.md), [12.1.2 Signing and Versioning](signing_versioning.md), [11.2.1 Lints, Analysis and Code Style](../../session_11/quality/lints_analysis_style.md), [2.1.1 Flutter CLI and FVM](../../session_02/setup/flutter_cli_fvm.md) (`.fvmrc`).
- **Học tiếp theo lộ trình:**
  - [12.2.1 Play Store Deployment](../store/playstore_deployment.md): kết nối bước cuối đẩy AAB lên Play Console qua Fastlane `supply`.
  - [12.2.2 App Store Deployment](../store/appstore_deployment.md): kết nối bước build IPA trên macOS và đẩy TestFlight qua Fastlane `pilot`.

## Tham khảo

- [Continuous delivery with Flutter](https://docs.flutter.dev/deployment/cd), docs.flutter.dev.
- [`subosito/flutter-action`](https://github.com/subosito/flutter-action), GitHub Actions Marketplace.
- [Codemagic Flutter docs](https://docs.codemagic.io/yaml-quick-start/building-a-flutter-app/) & [Fastlane docs](https://docs.fastlane.tools/), docs.fastlane.tools.
