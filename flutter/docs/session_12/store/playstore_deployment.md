---
id: flutter.store.playstore_deployment
title: Play Store Deployment
summary: "Google Play phân phối ứng dụng qua định dạng **Android App Bundle (`.aab`)** để máy chủ tự cắt APK tối ưu theo ABI/DPI từng thiết bị; quy trình phát hành an toàn đi lần lượt qua các track (Internal → Closed → Open → Production với **Staged Rollout** tăng dần `5% → 20% → 100%`), kèm khai báo Data Safety, debug symbols và tự động hóa qua Fastlane `supply`."
status: reviewing
difficulty: intermediate
depth: standard
estimated_reading_time: 20 phút
tags: [flutter, deployment, play-store, aab, rollout]
prerequisites: [flutter.release.signing_versioning, flutter.release.cicd_codemagic_github_fastlane]
related: [flutter.store.appstore_deployment, flutter.firebase.crashlytics_analytics]
learning_outcomes:
  - Giải thích được vai trò của Android App Bundle (.aab), Play App Signing và 4 track phát hành trên Google Play Console.
  - Áp dụng được chiến lược Staged Rollout và Halt Rollout để kiểm soát rủi ro khi cập nhật ứng dụng ra người dùng thật.
  - Triển khai được Fastlane upload_to_play_store (supply) đẩy tự động file AAB và debug symbols lên Internal track hoặc Production rollout.
  - Nhận diện được các yêu cầu bắt buộc dễ gây từ chối như Target API Level, quyền nhạy cảm, Data Safety form và quy định Closed Testing 12 tester.
knowledge_gap: >
  Phát hành thẳng bản cập nhật lên 100% Production ngay lập tức thay vì dùng Staged Rollout 5–10% khiến một lỗi crash trên dòng máy Samsung/Xiaomi lan ra toàn bộ người dùng trước khi kịp bấm Halt Rollout; hoặc nộp bản build bằng tài khoản Developer cá nhân mới mà không chuẩn bị kế hoạch Closed Testing (12 tester trong 14 ngày) dẫn đến chậm lịch ra mắt cả tháng.
---

# Play Store Deployment

## Vấn đề cần giải quyết

Bạn đã có file `app-prod-release.aab` được CI build sạch sẽ ở [12.1.3 CI/CD](../release/cicd_codemagic_github_fastlane.md). Bước tiếp theo đưa gói tin lên **Google Play Store** thường gặp hai rào cản:

1. **Rủi ro khi bấm phát hành 100%:** Một bug tương thích trên Android 14 hoặc một dòng máy cụ thể đôi khi không lộ ra ở máy test nội bộ — nếu tung thẳng 100%, hàng chục nghìn người dùng sẽ bị crash đồng loạt và đánh giá 1 sao.
2. **Thủ tục tuân thủ của Play Console ngày càng chặt:** Thiếu Data Safety form, dùng quyền đọc toàn bộ thư viện ảnh (`READ_MEDIA_IMAGES`) khi chỉ chọn avatar, Target SDK lỗi thời, hoặc quy định Closed Testing cho tài khoản cá nhân mới đều khiến bản cập nhật bị từ chối hoặc đình chỉ.

## Sau khi học xong

- Giải thích được vai trò của Android App Bundle (.aab), Play App Signing và 4 track phát hành trên Google Play Console.
- Áp dụng được chiến lược Staged Rollout và Halt Rollout để kiểm soát rủi ro khi cập nhật ứng dụng ra người dùng thật.
- Triển khai được Fastlane upload_to_play_store (supply) đẩy tự động file AAB và debug symbols lên Internal track hoặc Production rollout.
- Nhận diện được các yêu cầu bắt buộc dễ gây từ chối như Target API Level, quyền nhạy cảm, Data Safety form và quy định Closed Testing 12 tester.

## Play Store Deployment là gì?

**Play Store Deployment** là quy trình đưa gói **Android App Bundle (`.aab`)** lên hệ thống Play Console để Google ký bằng **App Signing Key**, chia nhỏ thành **Split APKs** (theo kiến trúc CPU `arm64-v8a`, `armeabi-v7a`, mật độ điểm ảnh và ngôn ngữ), rồi kiểm thử và phân phối dần qua **4 tầng đường băng (Release Tracks)**.

```mermaid
flowchart LR
    AAB[".aab + Native Symbols"] --> T1["1. Internal Testing<br/>(Tối đa 100 tester, phát hành trong vài phút)"]
    T1 --> T2["2. Closed Testing<br/>(Danh sách mời; cá nhân mới cần 12 tester / 14 ngày)"]
    T2 --> T3["3. Open Testing<br/>(Beta công khai ai cũng tham gia được)"]
    T3 --> T4["4. Production (Staged Rollout)<br/>5% → 20% → 50% → 100% (Halt nếu có crash!)"]
```

## Cách hoạt động

### 1. Bốn Track phát hành và Staged Rollout

- **Internal Testing:** Gần như **không cần đợi Google Review** — bản build từ CI xuất hiện trên máy tester trong vòng 2–5 phút để QA kiểm chứng ngay lần cuối bản `.aab` thật.
- **Closed Testing (Alpha):** Kiểm thử theo nhóm email mời. Lưu ý quan trọng cho **tài khoản Developer cá nhân tạo mới (từ 11/2023 trở đi)**: Google bắt buộc hoàn thành Closed Testing với tối thiểu **12 tester đồng ý tham gia liên tục trong 14 ngày** (quy định cập nhật từ 20 người xuống 12 người cuối 2024) mới mở khóa nút nộp lên Production.
- **Open Testing (Beta):** Mở công khai cho người dùng tự đăng ký thử nghiệm.
- **Production với Staged Rollout:** Thay vì chọn `100%`, luôn đặt đợt đầu ở **`5%` hoặc `10%`** trong 24–48 giờ để theo dõi bảng điều khiển **Crashlytics** ([7.1.5 Crashlytics & Analytics](../../session_07/firebase/crashlytics_analytics.md)) và **Android Vitals** (`Crash rate < 1.09%`, `ANR rate < 0.47%`). Nếu thấy crash tăng bất thường, bấm ngay **Halt Rollout** (chặn không phát thêm cho nhóm 90% còn lại) rồi đẩy bản vá mới.

### 2. Bốn mục kiểm tra bắt buộc trước khi gửi Review

1. **Target API Level:** Đảm bảo `targetSdk` trong `android/app/build.gradle.kts` đạt mức tối thiểu hằng năm của Google Play (thường nâng thêm +1 vào tháng 8 mỗi năm, có thể gia hạn tới tháng 11).
2. **Data Safety & Privacy Policy:** Khai báo trung thực dữ liệu SDK bên thứ ba thu thập (kể cả Firebase Analytics / Crashlytics / AdMob đều thu thập Device ID & Crash logs — phải đánh dấu khớp trong Data Safety form).
3. **Quyền nhạy cảm & Photo Picker:** Không xin quyền `READ_MEDIA_IMAGES` / `READ_EXTERNAL_STORAGE` chỉ để người dùng chọn 1 tấm ảnh đại diện — hãy dùng `image_picker` tận dụng Android Photo Picker hệ thống không cần cấp quyền kho ảnh.
4. **Native Debug Symbols:** Play Console thường cảnh báo nếu thiếu file `.zip` debug symbols C++ (engine/plugin native); Fastlane hoặc Gradle tự đính kèm khi bật `ndk.debugSymbolLevel = "FULL"` hoặc upload kèm file symbols từ thư mục build.

#### Ví dụ: `android/fastlane/Fastfile` tự động hóa đẩy Internal & nâng cấp Production Staged Rollout

**Bài toán:** Sau khi CI đã build được `app-prod-release.aab` ([12.1.3 CI/CD](../release/cicd_codemagic_github_fastlane.md)), đội ngũ cần một lane tự động đẩy thẳng lên **Internal Testing** mỗi lần hợp nhất `main`, và một lane thứ hai thăng hạng bản đã test kỹ từ `internal` lên **`production` với `rollout: '0.1'` (10%)** thông qua Google Play Developer API Service Account JSON.

**Luồng chạy:**

1. Tạo Google Play Service Account trên Google Cloud / Play Console có quyền phát hành, xuất file khóa JSON lưu ngoài Git (trong GitHub Secrets / biến môi trường `SUPPLY_JSON_KEY`).
2. Định nghĩa lane `internal`: gọi `upload_to_play_store` (`supply`) truyền `track: 'internal'`, `aab: ...`, `skip_upload_metadata: true` (chỉ đẩy gói nhị phân nhanh, không ghi đè ảnh chụp Store).
3. Định nghĩa lane `promote_rollout`: dùng `upload_to_play_store(track: 'internal', track_promote_to: 'production', rollout: '0.1', skip_upload_aab: true)` để đẩy chính xác bản Internal đã qua kiểm định ra `10%` người dùng thật.

```mermaid
sequenceDiagram
    participant CI as CI Runner / CLI
    participant FL as Fastlane (supply)
    participant API as Google Play Developer API
    participant Track as Play Console Tracks

    CI->>FL: (1) Nạp Service Account JSON (SUPPLY_JSON_KEY)
    CI->>FL: (2) fastlane android internal → upload_to_play_store
    FL->>API: (2) Tải lên .aab vào track 'internal' (skip metadata)
    API-->>Track: Bản build sẵn sàng cho QA trong vài phút
    CI->>FL: (3) fastlane android promote_rollout (track_promote_to: 'production', rollout: '0.1')
    FL->>API: (3) Thăng hạng lên 10% Production (Staged Rollout)
```

**Code:**

```ruby
# android/fastlane/Fastfile
default_platform(:android)

platform :android do
  desc "Đẩy bản AAB đã ký lên Internal Testing track"
  lane :internal do
    upload_to_play_store(                                          # (2) Fastlane supply action
      track: "internal",
      aab: "../build/app/outputs/bundle/prodRelease/app-prod-release.aab",
      json_key_data: ENV["SUPPLY_JSON_KEY"],                       # (1) Service Account JSON từ Secrets
      skip_upload_metadata: true,
      skip_upload_images: true,
      skip_upload_screenshots: true
    )
  end

  desc "Thăng hạng từ Internal lên Production với Staged Rollout 10%"
  lane :promote_rollout do
    upload_to_play_store(                                          # (3) Không build lại, giữ nguyên bản QA đã duyệt
      track: "internal",
      track_promote_to: "production",
      rollout: "0.1",                                              # (3) Chỉ phát hành 10% đợt đầu
      json_key_data: ENV["SUPPLY_JSON_KEY"],
      skip_upload_aab: true,
      skip_upload_metadata: true,
      skip_upload_images: true,
      skip_upload_screenshots: true
    )
  end
end
```

**Kết quả:** Chạy `bundle exec fastlane android internal` đẩy gói `.aab` lên kênh thử nghiệm nội bộ hoàn toàn tự động sau vài giây; khi QA xác nhận ổn định, chỉ cần chạy `promote_rollout` để mở ra 10% người dùng Production thay vì phát hành 100% rủi ro.

## Ví dụ thực tế

1. **Test thử nghiệm file `.aab` trước khi nộp bằng `bundletool`:** Nếu muốn cài trực tiếp file `.aab` lên máy Android cắm dây qua USB để kiểm tra lỗi thiếu split APK hay ABI, dùng lệnh `bundletool build-apks --bundle=app-prod-release.aab --output=app.apks --connected-device` rồi `bundletool install-apks --apks=app.apks`.

## Khi nào nên và không nên dùng

- **Luôn đi theo trình tự `Internal` → `Production Staged Rollout (5–10%)`** với mọi bản phát hành thật có người dùng.
- **Không nên dùng `In-App Update` dạng Immediate (cưỡng bức)** trừ các lỗi bảo mật hoặc breaking API nghiêm trọng — phần lớn tính năng mới chỉ cần bản cập nhật tự nhiên kết hợp Staged Rollout nhẹ nhàng.

## Sai lầm thường gặp

1. **Phát hành thẳng 100% Production ngay lập tức:** Khi phát hiện crash trên một dòng máy cụ thể, bạn không thể hạ phiên bản (*downgrade*) bằng cách xóa bản build — buộc phải vá lỗi, tăng `versionCode` và chờ Google duyệt lại bản mới. Staged Rollout là phanh khẩn cấp duy nhất cứu bạn lúc đó.
2. **Dùng tài khoản Service Account vừa tạo mà quên đợi Google đồng bộ quyền (hoặc chưa tạo lần phát hành thủ công đầu tiên):** Google Play Developer API **chỉ hoạt động từ lần thứ 2 trở đi** sau khi bạn tự tay upload gói `.aab` đầu tiên lên Console và hoàn tất khai báo trang Store lần đầu.
3. **Khai báo thiếu thông tin trong Data Safety khi có gắn SDK Firebase / Ads:** Google tự động quét bytecode của `.aab`; nếu thấy SDK thu thập Device ID mà bảng Data Safety chọn *"Không thu thập dữ liệu"*, bản cập nhật sẽ bị từ chối ngay trong khâu kiểm duyệt tự động.

## Trade-offs

- **Fastlane `supply` vs dùng trực tiếp Google Play Console UI / Action cộng đồng:**
  - *Fastlane `supply`:* Tiêu chuẩn công nghiệp lâu năm, quản lý được cả promote track, rollout percentage lẫn changelog đa ngôn ngữ (`fastlane/metadata/`) bằng Git.
  - *UI thủ công / `r0adkll/upload-google-play`:* Gọn hơn khi chỉ cần đẩy mỗi file `.aab` vào `internal`, không phải cài đặt Ruby/Bundler trên môi trường local.

## Lịch sử phát triển

Google Play chính thức bắt buộc định dạng **`.aab` (Android App Bundle)** cho tất cả ứng dụng mới từ **tháng 8/2021** (thay thế `.apk` đơn lẻ truyền thống, giúp giảm trung bình ~15–20% dung lượng tải về). Trong giai đoạn **2023–2026**, Google siết mạnh quy trình bảo vệ chất lượng người dùng thông qua yêu cầu Closed Testing trước khi lên Production cho tài khoản cá nhân mới (cập nhật mức **12 tester / 14 ngày**), đồng thời kiểm soát chặt quyền truy cập ảnh/vị trí chạy nền và bảng Data Safety.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [Session 12 Overview](../index.md), [12.1.2 Signing and Versioning](../release/signing_versioning.md), [12.1.3 CI/CD: Codemagic, GitHub Actions, Fastlane](../release/cicd_codemagic_github_fastlane.md).
- **Liên quan trực tiếp:**
  - [7.1.5 Crashlytics and Analytics](../../session_07/firebase/crashlytics_analytics.md): theo dõi crash rate trong 24–48 giờ đầu của Staged Rollout trước khi mở rộng lên `100%`.
  - [12.2.2 App Store Deployment](appstore_deployment.md): đối chiếu quy trình phát hành song song phía Apple iOS.

## Tham khảo

- [Build and release an Android app](https://docs.flutter.dev/deployment/android), docs.flutter.dev.
- [Play Console Help: Set up an open, closed, or internal test](https://support.google.com/googleplay/android-developer/answer/9845334) & [Staged rollouts](https://support.google.com/googleplay/android-developer/answer/6346149), support.google.com.
- [Fastlane `upload_to_play_store` (`supply`)](https://docs.fastlane.tools/actions/upload_to_play_store/), docs.fastlane.tools.
