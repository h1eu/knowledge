---
id: flutter.firebase.functions_remote_config
title: Cloud Functions and Remote Config
summary: Tách nghiệp vụ nhạy cảm và khóa API bí mật lên máy chủ không cần quản trị server với Cloud Functions (`cloud_functions` — `httpsCallable` tự đính kèm Firebase Auth ID token) và điều khiển bật/tắt tính năng, ép cập nhật phiên bản động từ xa bằng Firebase Remote Config (`firebase_remote_config` — `setDefaults`, `fetchAndActivate`, `onConfigUpdated`).
status: reviewing
difficulty: intermediate
depth: standard
estimated_reading_time: 18 phút
tags: [flutter, session-07, firebase, cloud-functions, remote-config, feature-flags]
prerequisites: [flutter.firebase.auth_setup, flutter.firebase.firestore]
related: [flutter.session07.overview, flutter.networking.http_rest_dio]
learning_outcomes:
  - Giải thích được vai trò của Cloud Functions trong việc bảo vệ khóa bí mật và nghiệp vụ nhạy cảm mà client Flutter lẫn Security Rules không thể đảm nhiệm.
  - Triển khai được lời gọi `httpsCallable` từ Flutter kèm chuyển đổi `FirebaseFunctionsException` sang lỗi có nghĩa.
  - Áp dụng được `FirebaseRemoteConfig` với giá trị mặc định cục bộ (`setDefaults`), khoảng thời gian fetch hợp lý và lắng nghe cập nhật (`onConfigUpdated`).
  - Phân biệt được dữ liệu nào đặt ở Remote Config (feature flag, ngưỡng cấu hình công khai) và dữ liệu nào tuyệt đối không được đặt ở đó (API secret, cấu hình bảo mật).
knowledge_gap: >
  Nhúng thẳng API key bên thứ ba (OpenAI, Stripe Secret, gửi SMS) vào code Flutter hoặc đặt trong Remote Config khiến kẻ xấu trích xuất dễ dàng chỉ bằng một lệnh giải nén APK; hoặc quên gọi `setDefaults()` cho Remote Config dẫn đến ứng dụng lỗi ngay ở lần mở đầu tiên khi người dùng chưa có mạng; hoặc đặt `minimumFetchInterval` về `Duration.zero` ở bản production khiến app bị Firebase chặn giới hạn (throttled).
---

# Cloud Functions and Remote Config

## Vấn đề cần giải quyết

Ngay cả khi đã có Firebase Auth và Firestore Security Rules, ứng dụng vẫn gặp hai nhóm bài toán không thể (hoặc không nên) xử lý trực tiếp trên thiết bị người dùng:

1. **Nghiệp vụ cần giữ bí mật hoặc tin cậy tuyệt đối:** Tính toán thanh toán với Stripe Secret Key, gọi API AI có trả phí, xác minh hóa đơn In-App Purchase, hoặc ghi đồng bộ nhiều bảng hệ thống mà client không được phép tự ghi thẳng. Bất kỳ giá trị nào nằm trong code Flutter (kể cả `--dart-define`) đều có thể bị trích xuất từ tệp binary của app.
2. **Thay đổi hành vi app mà không cần chờ duyệt lại bản cập nhật trên Store:** Muốn tắt khẩn cấp một tính năng vừa phát hiện lỗi, đổi tỷ lệ hiển thị thử nghiệm A/B, hay yêu cầu người dùng phiên bản cũ cập nhật app (*Force Update*) — chờ Apple/Google duyệt bản build mới mất từ vài giờ đến vài ngày.

**Cloud Functions (`cloud_functions`)** giải quyết bài toán chạy code tin cậy trên server, còn **Firebase Remote Config (`firebase_remote_config`)** giải quyết bài toán thay đổi cấu hình từ xa tức thì.

## Sau khi học xong

- Giải thích được vai trò của Cloud Functions trong việc bảo vệ khóa bí mật và nghiệp vụ nhạy cảm mà client Flutter lẫn Security Rules không thể đảm nhiệm.
- Triển khai được lời gọi `httpsCallable` từ Flutter kèm chuyển đổi `FirebaseFunctionsException` sang lỗi có nghĩa.
- Áp dụng được `FirebaseRemoteConfig` với giá trị mặc định cục bộ (`setDefaults`), khoảng thời gian fetch hợp lý và lắng nghe cập nhật (`onConfigUpdated`).
- Phân biệt được dữ liệu nào đặt ở Remote Config (feature flag, ngưỡng cấu hình công khai) và dữ liệu nào tuyệt đối không được đặt ở đó (API secret, cấu hình bảo mật).

## Cloud Functions and Remote Config là gì?

**Cloud Functions for Firebase (`cloud_functions`)** là dịch vụ chạy mã nguồn phía máy chủ theo sự kiện (hoặc qua lời gọi RPC `httpsCallable` từ app), tự động xác thực danh tính `FirebaseAuth` và giữ bí mật hoàn toàn logic/API key khỏi thiết bị người dùng; còn **Firebase Remote Config (`firebase_remote_config`)** là kho lưu trữ cặp key-value công khai trên đám mây cho phép ứng dụng tải và kích hoạt cấu hình, feature flag động mà không cần phát hành bản app mới.

**Mental model: nhân viên quầy trong phòng kính và bảng thông báo điện tử.** Hãy xem **Cloud Functions** là **nhân viên làm việc phía sau quầy kính**: app chỉ gửi yêu cầu kèm thẻ danh tính (`httpsCallable`), nhân viên bên trong dùng chìa khóa bí mật (Stripe, AI key) xử lý rồi trả kết quả; còn **Remote Config** giống **bảng thông báo điện tử ở sảnh** — mọi người đều đọc được cấu hình mới (bật/tắt banner, phiên bản tối thiểu), nhưng tuyệt đối không dán mật khẩu lên bảng đó.

```mermaid
flowchart LR
    App["App Flutter"] -->|"httpsCallable + Auth ID Token"| CF["Cloud Functions (Server)<br/>Giữ Secret Key, tính phí, gọi API ngoài"]
    CF -->|"Ghi tin cậy bằng Admin SDK"| DB["Firestore / External API"]
    RC["Remote Config (Cloud)"] -->|"fetchAndActivate()"| App
    Defaults["setDefaults() trong App<br/>(Phòng khi mở lần đầu mất mạng)"] --> App
```

## Cách hoạt động

### 1. Gọi Cloud Functions bằng `httpsCallable`

Trong `cloud_functions`, bạn có hai cách giao tiếp với function trên Firebase: HTTP endpoint thông thường (dùng `Dio`/`http`) và **Callable Function (`httpsCallable`)**. Ưu điểm của `httpsCallable` là SDK tự động:
- Đính kèm **Firebase Auth ID Token** (và **App Check token** nếu bật) vào mỗi lời gọi.
- Đóng gói và giải mã JSON hai chiều (`Map<String, dynamic>`).
- Trả lỗi chuẩn hóa qua `FirebaseFunctionsException` với `code` (`unauthenticated`, `permission-denied`, `invalid-argument`...).

> [!IMPORTANT]
> Luôn chỉ định đúng **region** khớp với nơi bạn deploy function (ví dụ `FirebaseFunctions.instanceFor(region: 'asia-southeast1')`). Để mặc định là `us-central1` sẽ bị lỗi `not-found` nếu function deploy ở khu vực châu Á.

### 2. Vòng đời tải và kích hoạt của `FirebaseRemoteConfig`

Remote Config không đồng bộ liên tục từng mili-giây như Firestore; nó hoạt động theo **chu kỳ Fetch & Activate** để tiết kiệm pin và tránh vượt hạn mức server:

1. **`setDefaults(...)`:** Khai báo giá trị dự phòng ngay trong app cho lần mở đầu tiên khi chưa có mạng.
2. **`setConfigSettings(...)`:** Đặt `minimumFetchInterval` (ví dụ 1–12 giờ cho production; chỉ đặt ngắn khi đang debug, nếu fetch quá dày trong production sẽ bị server chặn *throttled*).
3. **`fetchAndActivate()`:** Tải cấu hình mới (nếu đã qua `minimumFetchInterval`) và áp dụng ngay; hoặc dùng `activate()` tách riêng để áp dụng cấu hình đã tải ngầm từ lần mở trước, tránh UI nhảy đột ngột giữa phiên.
4. **`onConfigUpdated`:** Lắng nghe thông báo đẩy nhẹ khi bạn bấm *Publish* trên Firebase Console để cập nhật ngay cấu hình mới trong phiên hiện tại.

#### Ví dụ: áp dụng mã giảm giá qua Callable Function và kiểm tra cờ tính năng từ Remote Config

**Bài toán:** Màn hình thanh toán cần kiểm tra xem tính năng nhập mã khuyến mãi (`promo_input_enabled`) có đang được bật từ xa không qua Remote Config. Khi người dùng nhập mã và bấm "Áp dụng", app gọi Callable Function `applyPromoCode` trên server để kiểm tra điều kiện và tính số tiền giảm (tuyệt đối không để logic kiểm tra mã bí mật ở client).

**Luồng chạy:**

1. Lúc khởi tạo, `FeatureFlagService` gọi `setDefaults({'promo_input_enabled': false})` rồi `fetchAndActivate()` để lấy cấu hình mới nhất.
2. Nếu cờ bật, người dùng nhập mã và gọi `PromoService.applyCode(code)` qua `FirebaseFunctions.instanceFor(region: 'asia-southeast1').httpsCallable('applyPromoCode')`.
3. Server xác thực người dùng qua ID token tự đính kèm, kiểm tra mã trong Admin Firestore và trả về `{ discountAmount }`; nếu mã không hợp lệ hoặc hết lượt, `FirebaseFunctionsException` được bắt và chuyển thành thông báo lỗi rõ nghĩa.

```mermaid
sequenceDiagram
    participant App as CheckoutScreen
    participant RC as RemoteConfigService
    participant Fn as Cloud Functions (asia-southeast1)
    App->>RC: (1) setDefaults() + fetchAndActivate()
    RC-->>App: promo_input_enabled = true
    App->>Fn: (2) httpsCallable('applyPromoCode').call({'code': 'TET26'})
    Note over Fn: Tự động kèm Firebase Auth ID Token
    alt Mã hợp lệ
        Fn-->>App: (3) { discountAmount: 50000 }
    else Mã hết hạn / không hợp lệ
        Fn-->>App: (3) FirebaseFunctionsException(code: 'failed-precondition')
    end
```

**Code:**

```dart
// promo_cloud_service.dart
import 'package:cloud_functions/cloud_functions.dart';
import 'package:firebase_remote_config/firebase_remote_config.dart';

class PromoCloudService {
  PromoCloudService({
    FirebaseRemoteConfig? remoteConfig,
    FirebaseFunctions? functions,
  })  : _remoteConfig = remoteConfig ?? FirebaseRemoteConfig.instance,
        _functions = functions ?? FirebaseFunctions.instanceFor(region: 'asia-southeast1');

  final FirebaseRemoteConfig _remoteConfig;
  final FirebaseFunctions _functions;

  Future<bool> loadPromoFlag() async {
    await _remoteConfig.setDefaults(const {'promo_input_enabled': false}); // (1) Giá trị an toàn khi offline
    await _remoteConfig.setConfigSettings(
      RemoteConfigSettings(
        fetchTimeout: const Duration(seconds: 10),
        minimumFetchInterval: const Duration(hours: 1),
      ),
    );
    await _remoteConfig.fetchAndActivate();
    return _remoteConfig.getBool('promo_input_enabled');
  }

  Future<int> applyPromoCode(String code) async {
    try {
      final callable = _functions.httpsCallable( // (2) Tự gắn Auth ID Token
        'applyPromoCode',
        options: HttpsCallableOptions(timeout: const Duration(seconds: 15)),
      );
      final result = await callable.call<Map<String, dynamic>>({'code': code});
      return (result.data['discountAmount'] as num).toInt();
    } on FirebaseFunctionsException catch (e) { // (3) Xử lý mã lỗi chuẩn từ server
      throw StateError(e.message ?? 'Không áp dụng được mã khuyến mãi (${e.code})');
    }
  }
}
```

**Kết quả:** Ở lần mở đầu tiên khi thiết bị đang tắt mạng, `loadPromoFlag()` vẫn trả về `false` an toàn nhờ `setDefaults` mà không crash. Khi người dùng gửi mã `TET26`, toàn bộ quy tắc kiểm tra hạn mức và lượt sử dụng diễn ra phía server, client không bao giờ can thiệp sửa được mức giảm giá.

## Ví dụ thực tế

1. **Kiểm tra phiên bản bắt buộc cập nhật (Force Update) bằng Remote Config + `onConfigUpdated`:** Lưu `min_supported_build: 120` trong Remote Config; khi build hiện tại nhỏ hơn `120`, điều hướng sang màn hình yêu cầu cập nhật trên Store:

```dart
// force_update_watcher.dart
Stream<int> watchMinSupportedBuild(FirebaseRemoteConfig rc) async* {
  yield rc.getInt('min_supported_build');
  await for (final updated in rc.onConfigUpdated) {
    if (updated.updatedKeys.contains('min_supported_build')) {
      await rc.activate();
      yield rc.getInt('min_supported_build');
    }
  }
}
```

2. **Proxy gọi API AI hoặc cổng thanh toán qua Cloud Functions:** Thay vì nhúng `OPENAI_API_KEY` vào Flutter qua `--dart-define`, Flutter gọi `httpsCallable('summarizeNote')`; Cloud Function đọc khóa từ Secret Manager trên Google Cloud, kiểm tra quota của `context.auth.uid` rồi mới gọi API ngoài.

## Khi nào nên và không nên dùng

- **Nên dùng Cloud Functions** cho mọi thao tác cần khóa bí mật, tính toán tiền bạc/khuyến mãi, gửi email/thông báo FCM hàng loạt, hoặc đồng bộ dữ liệu phi chuẩn hóa giữa nhiều collection.
- **Nên dùng Remote Config** cho feature flags (bật/tắt thử nghiệm), thông số UI/ngưỡng hiển thị (số banner, thời gian cache), Force Update.
- **Không nên đặt bí mật vào Remote Config:** Mọi khóa lưu trong Remote Config đều được gửi công khai về máy client qua HTTP. **Không nên dùng Cloud Functions** cho các tác vụ cực nhạy về độ trễ lạnh (*cold start*) nếu không bật `minInstances`, hoặc các xử lý thuần phía giao diện không liên quan bảo mật.

## Sai lầm thường gặp

1. **Đặt `minimumFetchInterval: Duration.zero` trong code chạy production:** Khi lượng người dùng lớn đồng loạt gọi `fetchAndActivate()`, Firebase Remote Config sẽ khóa tạm (throttle) thiết bị với lỗi `fetch-throttled`. Chỉ giữ `Duration.zero` hoặc vài phút khi `kDebugMode` bật.
2. **Quên chỉ định đúng `region` trên `FirebaseFunctions.instanceFor(region: ...)`:** Function deploy ở Singapore (`asia-southeast1`) nhưng Flutter gọi mặc định (`us-central1`) gây lỗi `not-found` khó hiểu.
3. **Tin rằng `fetchAndActivate()` luôn trả về giá trị mới ngay lập tức khi bật mạng:** Nếu chưa hết khoảng `minimumFetchInterval` so với lần fetch thành công gần nhất, SDK trả về giá trị cache hiện tại mà không gọi lên server.
4. **Dùng Cloud Functions để đọc danh sách dài thay thế cho Firestore query:** Tốn thêm chi phí CPU function và độ trễ khởi động lạnh (*cold start*), trong khi Security Rules + `withConverter` ở 7.1.2 làm trực tiếp nhanh hơn.

## Trade-offs

- **Cold start của Cloud Functions:** Một function ít được gọi có thể mất 1–3 giây khởi động lại container ở lần gọi đầu; khắc phục phần nào bằng cách chọn vùng gần người dùng (`asia-southeast1`), giữ gói gọn nhẹ hoặc bật `minInstances: 1` cho luồng quan trọng (tốn thêm phí cố định).
- **Remote Config ưu tiên tính ổn định thay vì thời gian thực tuyệt đối:** Dù có `onConfigUpdated`, Remote Config vẫn được thiết kế cho cấu hình ít biến động theo giờ/ngày, không dùng để thay thế database đồng bộ dữ liệu người dùng.

## Lịch sử phát triển

**Firebase Remote Config** ra mắt từ 2016 để giải quyết bài toán phát hành thử nghiệm A/B và feature flag di động; tới **2023**, Firebase bổ sung **Real-time Remote Config (`onConfigUpdated`)** dùng kết nối HTTP streaming nhẹ để báo ngay cho app đang mở khi có bản config mới thay vì phải đợi hết `minimumFetchInterval`. Song song đó, **Cloud Functions for Firebase** nâng cấp lên **Gen 2** (dựa trên Cloud Run & Eventarc) với giới hạn thời gian chạy dài hơn, hỗ trợ đồng thời nhiều request trên cùng một instance và giảm cold start.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [7.1.1 Firebase Setup and Authentication](firebase_auth_setup.md), [7.1.2 Firestore](firestore.md).
- **Liên quan trực tiếp:**
  - [5.1.1 REST APIs with http and Dio](../../session_05/networking/http_rest_dio.md): so sánh gọi backend REST tùy chỉnh với `httpsCallable`.
- **Học tiếp theo lộ trình:** [7.1.4 Push Notifications (FCM)](push_notifications_fcm.md) (thường kích hoạt gửi thông báo từ chính Cloud Functions khi có dữ liệu mới trong Firestore).

## Tham khảo

- [Call functions from your app (Flutter)](https://firebase.google.com/docs/functions/callable#dart), firebase.google.com.
- [Get started with Firebase Remote Config on Flutter](https://firebase.google.com/docs/remote-config/get-started?platform=flutter), firebase.google.com.
- [Real-time Remote Config](https://firebase.google.com/docs/remote-config/real-time), firebase.google.com.
