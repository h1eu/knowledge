---
id: flutter.firebase.crashlytics_analytics
title: Crashlytics and Analytics
summary: Giám sát độ ổn định và hành vi người dùng trong ứng dụng Flutter production bằng Firebase Crashlytics (`firebase_crashlytics` — nối đủ ba nguồn bắt lỗi `FlutterError.onError`, `PlatformDispatcher.instance.onError` và isolate error listener, đính kèm debug symbols bản Release) và Firebase Analytics (`firebase_analytics` — `logEvent`, `FirebaseAnalyticsObserver`, DebugView và bảo vệ dữ liệu cá nhân PII).
status: reviewing
difficulty: intermediate
depth: standard
estimated_reading_time: 18 phút
tags: [flutter, session-07, firebase, crashlytics, analytics, observability, debugging]
prerequisites: [flutter.firebase.auth_setup, flutter.tooling.devtools_debugging]
related: [flutter.session07.overview, flutter.async.futures_async_await, flutter.async.isolates]
learning_outcomes:
  - Giải thích được sự khác nhau giữa ba kênh phát sinh lỗi trong Flutter (lỗi framework Widget, lỗi bất đồng bộ ngoài Flutter, lỗi trong background isolate) và cách nối đủ cả ba vào Crashlytics.
  - Triển khai được cấu hình Crashlytics gắn ngữ cảnh (`setUserIdentifier`, `setCustomKey`, `recordError`) và tải debug symbols khi build với `--split-debug-info`.
  - Thiết kế được lớp AnalyticsService bọc `FirebaseAnalytics` ghi nhận sự kiện theo chuẩn `snake_case`, tắt ghi nhận ở Debug mode và không gửi thông tin định danh cá nhân (PII).
  - Nhận diện được những lỗi cấu hình làm crash log bản Release bị rối mã hoặc dữ liệu Analytics bị nhiễu bởi môi trường phát triển.
knowledge_gap: >
  Chỉ gắn `FlutterError.onError` mà bỏ quên `PlatformDispatcher.instance.onError` khiến toàn bộ exception từ `Future` hoặc callback bất đồng bộ không bao giờ gửi về Crashlytics; bật `--split-debug-info` hoặc `--obfuscate` lúc build Release nhưng quên upload file debug symbols làm báo cáo crash trên Console chỉ toàn địa chỉ bộ nhớ vô nghĩa; hoặc log thẳng email/số điện thoại người dùng vào Analytics vi phạm chính sách quyền riêng tư và quy định Store.
---

# Crashlytics and Analytics

## Vấn đề cần giải quyết

Khi ứng dụng đã phát hành tới tay hàng nghìn người dùng thật, DevTools trên máy cá nhân không còn kết nối tới máy người dùng nữa. Lúc đó, nhóm phát triển thường mù mờ trước hai câu hỏi:

1. **App bị crash trên máy người dùng như thế nào?** Nhiều người gắn Crashlytics xong vẫn thấy dashboard trống rỗng khi các lỗi `async`/`Future` xảy ra, hoặc nhận được stack trace bản Release toàn dòng địa chỉ bộ nhớ `abs 0x0000...` không đọc được tên hàm.
2. **Người dùng sử dụng tính năng nào và bỏ cuộc ở bước nào?** Đếm bằng backend log không cho biết họ dừng lại ở màn hình thanh toán nào hay mất bao lâu trên luồng onboarding — nhưng nếu gọi `FirebaseAnalytics.instance.logEvent` tùy tiện từ khắp mọi Widget, tên event lộn xộn và cả dữ liệu test trên máy dev cũng trộn vào báo cáo production.

**`firebase_crashlytics`** và **`firebase_analytics`** giải quyết hai bài toán quan sát thực địa (*observability*) này.

## Sau khi học xong

- Giải thích được sự khác nhau giữa ba kênh phát sinh lỗi trong Flutter (lỗi framework Widget, lỗi bất đồng bộ ngoài Flutter, lỗi trong background isolate) và cách nối đủ cả ba vào Crashlytics.
- Triển khai được cấu hình Crashlytics gắn ngữ cảnh (`setUserIdentifier`, `setCustomKey`, `recordError`) và tải debug symbols khi build với `--split-debug-info`.
- Thiết kế được lớp AnalyticsService bọc `FirebaseAnalytics` ghi nhận sự kiện theo chuẩn `snake_case`, tắt ghi nhận ở Debug mode và không gửi thông tin định danh cá nhân (PII).
- Nhận diện được những lỗi cấu hình làm crash log bản Release bị rối mã hoặc dữ liệu Analytics bị nhiễu bởi môi trường phát triển.

## Crashlytics and Analytics là gì?

**Firebase Crashlytics (`firebase_crashlytics`)** là công cụ thu thập, nhóm và cảnh báo các lỗi nghiêm trọng (fatal crash) lẫn lỗi không gây sập app (non-fatal error) kèm trạng thái thiết bị; còn **Firebase Analytics (`firebase_analytics`)** là công cụ ghi nhận sự kiện hành vi và thuộc tính người dùng theo luồng sử dụng để đo tỷ lệ chuyển đổi và phân tích sản phẩm.

**Mental model: hộp đen máy bay và bộ đếm lượt khách.** Hãy xem **Crashlytics** là **hộp đen ghi lại nguyên nhân sự cố** kèm vài dòng nhật ký hành trình cuối trước khi gặp lỗi (`log()`, `setCustomKey()`); còn **Analytics** là **bộ đếm hành trình ẩn danh** ghi nhận những cột mốc quan trọng mà người dùng đi qua (`screen_view`, `checkout_completed`) mà không ghi danh tính cá nhân nhạy cảm.

```mermaid
flowchart TB
    App["Ứng dụng Flutter đang chạy"] --> E1["1. FlutterError.onError<br/>(Lỗi build, layout, paint)"]
    App --> E2["2. PlatformDispatcher.instance.onError<br/>(Lỗi Future / async chưa bắt)"]
    App --> E3["3. Isolate.current.addErrorListener<br/>(Lỗi trong background Isolate)"]
    E1 & E2 & E3 --> Crash["FirebaseCrashlytics<br/>recordFlutterFatalError / recordError"]
    App -->|"logEvent / Observer"| Ana["FirebaseAnalytics<br/>(Chỉ bật ở Release / Staging)"]
```

## Cách hoạt động

### 1. Nối đủ 3 nguồn bắt lỗi vào Crashlytics

Một lỗi trong app Flutter có thể thoát ra từ ba nơi khác nhau; thiếu bất kỳ kênh nào cũng làm mất báo cáo crash thực tế:

1. **Lỗi trong Flutter Framework (`FlutterError.onError`):** Lỗi trong hàm `build()`, lỗi assertion khi layout hoặc render. Nối bằng `FirebaseCrashlytics.instance.recordFlutterFatalError`.
2. **Lỗi bất đồng bộ ngoài vùng Flutter (`PlatformDispatcher.instance.onError`):** Các exception bay ra từ `Future`, `Timer` hoặc callback bất đồng bộ không có `try/catch`. Nối bằng `FirebaseCrashlytics.instance.recordError(error, stack, fatal: true)` và trả về `true` để báo đã xử lý. *(Từ Flutter 3.3+, cách này thay thế nhu cầu bọc `runApp` trong `runZonedGuarded`.)*
3. **Lỗi trong Isolate phụ (`Isolate.current.addErrorListener`):** Các isolate sinh ra bằng `Isolate.spawn` không tự chuyển lỗi về `PlatformDispatcher` của main isolate, cần gắn listener riêng nếu bạn dùng isolate thủ công ([1.3.3 Isolates](../../session_01/async/isolates.md)).

### 2. Giải mã Stack Trace bản Release với Debug Symbols

Khi đóng gói phát hành có tối ưu kích thước mã (`flutter build appbundle --obfuscate --split-debug-info=build/symbols`), tên class và tên hàm Dart bị rút gọn và tách ký hiệu gỡ lỗi ra thư mục `build/symbols`. Để Crashlytics Console hiển thị lại được tên hàm và số dòng chính xác thay vì địa chỉ hex, bạn phải tải các tệp `.symbols` đó lên Firebase bằng Firebase CLI trong quy trình CI/release:

```bash
# Đóng gói bản phát hành tách symbol
flutter build appbundle --obfuscate --split-debug-info=build/app/outputs/symbols

# Upload symbol lên Firebase Crashlytics sau khi build xong
firebase crashlytics:symbols:upload --app=<FIREBASE_APP_ID> build/app/outputs/symbols
```

#### Ví dụ: khởi tạo Crashlytics toàn diện và ghi nhận sự kiện Analytics chuẩn mực

**Bài toán:** Bạn cần thiết lập khung giám sát cho app Flutter: ở chế độ Debug thì tắt gửi Crashlytics/Analytics để không làm nhiễu dữ liệu production; ở bản Release thì bắt đủ cả lỗi Widget lẫn lỗi async, đính kèm `userId` ẩn danh và tên màn hình hiện tại, đồng thời ghi nhận sự kiện người dùng hoàn tất đặt vé qua `AnalyticsService`.

**Luồng chạy:**

1. Trong `main()`, sau `Firebase.initializeApp()`, bật thu thập Crashlytics & Analytics khi `!kDebugMode`, rồi gắn cả `FlutterError.onError` và `PlatformDispatcher.instance.onError`.
2. Khi người dùng đăng nhập thành công (`uid = 'user_9182'`), gọi `setUserIdentifier('user_9182')` và `setCustomKey('subscription_tier', 'pro')` (không gắn email hay số điện thoại).
3. Khi có lỗi nghiệp vụ đã được bắt nhưng cần theo dõi (`non-fatal`), gọi `recordError(..., fatal: false)`; khi người dùng hoàn tất luồng nghiệp vụ, gọi `AnalyticsService.logBookingCompleted(...)` với tên event viết `snake_case`.

```mermaid
sequenceDiagram
    participant Main as main()
    participant Crash as FirebaseCrashlytics
    participant Ana as FirebaseAnalytics
    Main->>Crash: (1) setCrashlyticsCollectionEnabled(!kDebugMode)
    Main->>Main: (1) Gắn FlutterError.onError & PlatformDispatcher.onError
    Main->>Ana: (1) setAnalyticsCollectionEnabled(!kDebugMode)
    Note over Main,Crash: (2) User đăng nhập → setUserIdentifier(uid) & setCustomKey(...)
    alt (3a) Có lỗi bất đồng bộ hoặc non-fatal
        Main->>Crash: recordError(err, stack, fatal: true/false)
    else (3b) User hoàn tất đặt vé
        Main->>Ana: logEvent(name: 'booking_completed', parameters: {...})
    end
```

**Code:**

```dart
// observability_setup.dart
import 'dart:ui';
import 'package:firebase_analytics/firebase_analytics.dart';
import 'package:firebase_crashlytics/firebase_crashlytics.dart';
import 'package:flutter/foundation.dart';

Future<void> configureObservability() async {
  const enableTelemetry = !kDebugMode; // (1) Tắt telemetry khi đang code Debug

  await FirebaseCrashlytics.instance.setCrashlyticsCollectionEnabled(enableTelemetry);
  await FirebaseAnalytics.instance.setAnalyticsCollectionEnabled(enableTelemetry);

  FlutterError.onError = (errorDetails) { // (1) Nguồn 1: lỗi trong cây Widget / layout
    if (enableTelemetry) {
      FirebaseCrashlytics.instance.recordFlutterFatalError(errorDetails);
    } else {
      FlutterError.presentError(errorDetails);
    }
  };

  PlatformDispatcher.instance.onError = (error, stack) { // (1) Nguồn 2: lỗi async ngoài Flutter
    if (enableTelemetry) {
      FirebaseCrashlytics.instance.recordError(error, stack, fatal: true);
      return true;
    }
    return false; // Trả false ở Debug mode để lỗi async vẫn in ra console
  };
}

class TelemetryService {
  TelemetryService({
    FirebaseCrashlytics? crashlytics,
    FirebaseAnalytics? analytics,
  })  : _crashlytics = crashlytics ?? FirebaseCrashlytics.instance,
        _analytics = analytics ?? FirebaseAnalytics.instance;

  final FirebaseCrashlytics _crashlytics;
  final FirebaseAnalytics _analytics;

  Future<void> bindUserContext({required String uid, required String plan}) async {
    await _crashlytics.setUserIdentifier(uid);          // (2) Chỉ dùng ID kỹ thuật, không dùng email/SĐT
    await _crashlytics.setCustomKey('plan_tier', plan); // (2) Ngữ cảnh giúp tái hiện lỗi nhanh hơn
    await _analytics.setUserId(id: uid);
  }

  Future<void> recordNonFatal(Object error, StackTrace stack, {String? reason}) {
    return _crashlytics.recordError(error, stack, reason: reason, fatal: false); // (3a) Lỗi non-fatal
  }

  Future<void> logBookingCompleted({required String routeCode, required int totalVnd}) {
    return _analytics.logEvent(                         // (3b) Tên event & key tuân thủ snake_case
      name: 'booking_completed',
      parameters: {'route_code': routeCode, 'total_vnd': totalVnd},
    );
  }
}
```

**Kết quả:** Trong quá trình dev (`kDebugMode == true`), lỗi Widget vẫn in đỏ rõ ràng ra console mà không đẩy dữ liệu rác lên server. Trên bản Release, cả lỗi Widget lẫn lỗi trong `Future` đều lên Crashlytics kèm `plan_tier` và `uid`; còn màn hình DebugView / Events của Analytics nhận được đúng sự kiện `booking_completed`.

## Ví dụ thực tế

1. **Tự động theo dõi chuyển màn hình với `FirebaseAnalyticsObserver`:** Truyền `FirebaseAnalyticsObserver(analytics: FirebaseAnalytics.instance)` vào `navigatorObservers` của `MaterialApp` / `GoRouter` để tự động ghi nhận sự kiện `screen_view` mỗi lần chuyển tuyến đường.
2. **Ghi lại "dấu vết bánh mì" (Breadcrumbs) trước khi crash bằng `log()`:** Trước các thao tác quan trọng (chuyển tab, bấm thanh toán, gọi API), gọi `FirebaseCrashlytics.instance.log('Checkout: tapped pay button')` — nhật ký này chỉ được gửi lên server khi thực sự xảy ra crash, giúp bạn đọc lại chính xác 5–10 bước người dùng vừa bấm trước khi app sập.

## Khi nào nên và không nên dùng

- **Luôn nên dùng Crashlytics (hoặc công cụ tương đương như Sentry)** trước khi phát hành bản đầu tiên ra Store hoặc bản beta TestFlight / Internal Testing.
- **Nên bật Analytics** cho các sự kiện luồng nghiệp vụ chính (onboarding, tìm kiếm, thanh toán, lỗi giữ chân người dùng), không theo dõi từng cú chạm nhỏ li ti vô nghĩa.
- **Không bao giờ gửi PII (Personally Identifiable Information)** như họ tên thật, email, số điện thoại, token hay nội dung tin nhắn riêng tư vào `logEvent`, `setUserProperty` hay `setCustomKey` của Analytics/Crashlytics — ngoài rủi ro bảo mật, việc này vi phạm điều khoản Google Analytics và có thể khiến app bị từ chối quyền riêng tư trên App Store/Play Store.

## Sai lầm thường gặp

1. **Thử ép crash trong Debug mode rồi thắc mắc vì sao không thấy trên Crashlytics Console:** Thứ nhất, nếu đã tắt ở `kDebugMode` thì crash sẽ không gửi; thứ hai, Crashlytics chỉ đẩy báo cáo crash từ thiết bị lên ở **lần mở app tiếp theo** sau khi app bị sập, chứ không kịp gửi ngay tại mili-giây tiến trình chết.
2. **Đặt tên event hoặc tham số Analytics có khoảng trắng, dấu gạch ngang hoặc chữ hoa (`"Book Ticket"`):** Firebase Analytics yêu cầu tên event tối đa 40 ký tự, chỉ gồm chữ thường/số/`_` và bắt đầu bằng chữ cái; đặt sai chuẩn khiến sự kiện bị âm thầm bỏ qua.
3. **Để chung một Firebase project cho cả Dev lẫn Production:** Dữ liệu thử nghiệm crash và event của lập trình viên/QA làm sai lệch tỷ lệ *Crash-free users* thực tế của sản phẩm. Luôn tách riêng Firebase project cho môi trường `dev` và `prod`.
4. **Dùng `runZonedGuarded` bọc sai chỗ làm mismatch Zone với `WidgetsFlutterBinding`:** Từ Flutter 3.3 trở lên, ưu tiên dùng `PlatformDispatcher.instance.onError` thay cho `runZonedGuarded` để tránh cảnh báo *Zone mismatch*.

## Trade-offs

- **Quyền riêng tư (GDPR / App Tracking Transparency) vs Độ chi tiết dữ liệu:** Trên iOS hoặc thị trường châu Âu, việc thu thập dữ liệu phân tích hành vi đòi hỏi tôn trọng cài đặt từ chối theo dõi của người dùng (`setAnalyticsCollectionEnabled(false)` khi người dùng tắt chia sẻ chẩn đoán).
- **Quản lý sự kiện tập trung:** Tạo một class `TelemetryService` / `AnalyticsService` làm hợp đồng duy nhất cho tên sự kiện và tham số giúp tránh sai chính tả khi nhiều thành viên cùng log, đổi lại cần cập nhật class này mỗi khi thêm sự kiện mới.

## Lịch sử phát triển

Crashlytics ban đầu là công ty độc lập (ra mắt 2011, qua Twitter Fabric năm 2014) trước khi được Google mua lại năm 2017 và hợp nhất vào nền tảng Firebase. Trên Flutter, bước chuyển quan trọng nhất diễn ra từ **Flutter 3.3 (2022)** khi API `PlatformDispatcher.instance.onError` ra đời thay thế cách bọc `runZonedGuarded` dễ gây lỗi *Zone mismatch*, cùng với hỗ trợ upload dSYM/Android symbols và `--split-debug-info` qua Firebase CLI để đọc rõ stack trace bản AOT obfuscated.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [7.1.1 Firebase Setup and Authentication](firebase_auth_setup.md), [2.2.2 DevTools and Debugging](../../session_02/tooling/devtools_debugging.md).
- **Liên quan trực tiếp:**
  - [1.3.1 Futures and Async/Await](../../session_01/async/futures_async_await.md) và [1.3.3 Isolates](../../session_01/async/isolates.md): hiểu vì sao lỗi async và isolate cần kênh bắt riêng ngoài `FlutterError.onError`.
- **Học tiếp theo lộ trình:** [12.1.2 Signing and Versioning](../../session_12/release/signing_versioning.md) và [12.1.3 CI/CD: Codemagic, GitHub Actions, Fastlane](../../session_12/release/cicd_codemagic_github_fastlane.md) để tự động hóa bước upload `--split-debug-info` lên Crashlytics khi build phát hành.

## Tham khảo

- [Get started with Firebase Crashlytics (Flutter)](https://firebase.google.com/docs/crashlytics/get-started?platform=flutter), firebase.google.com.
- [Deobfuscate Dart stack traces](https://firebase.google.com/docs/crashlytics/get-deobfuscated-reports?platform=flutter), firebase.google.com (`--split-debug-info`, `firebase crashlytics:symbols:upload`).
- [Get started with Google Analytics (Flutter)](https://firebase.google.com/docs/analytics/get-started?platform=flutter) & [Events naming limits](https://support.google.com/analytics/answer/9267744), support.google.com.
