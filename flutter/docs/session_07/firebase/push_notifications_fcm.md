---
id: flutter.firebase.push_notifications_fcm
title: Push Notifications (FCM)
summary: Triển khai thông báo đẩy đa nền tảng trong Flutter với Firebase Cloud Messaging (`firebase_messaging`): xin quyền thông báo đúng chuẩn trên iOS và Android 13+, quản lý FCM token (`getToken` và `onTokenRefresh`), phân biệt Notification vs Data message, và xử lý đầy đủ ba trạng thái ứng dụng — Foreground (`onMessage` + local notification), Background (`@pragma('vm:entry-point')` trên isolate nền + `onMessageOpenedApp`) và Terminated (`getInitialMessage`).
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 24 phút
tags: [flutter, session-07, firebase, fcm, push-notifications, isolates, deep-link]
prerequisites: [flutter.firebase.auth_setup, flutter.async.streams, flutter.async.isolates]
related: [flutter.session07.overview, flutter.firebase.functions_remote_config, flutter.storage.preferences_secure_storage]
learning_outcomes:
  - Giải thích được luồng đi của một thông báo đẩy từ backend qua FCM/APNs tới thiết bị iOS và Android, cùng sự khác biệt giữa Notification message và Data-only message.
  - Triển khai được quy trình xin quyền thông báo và đồng bộ FCM registration token (`getToken` kết hợp `onTokenRefresh`) lên server.
  - Xử lý được chính xác cả ba trạng thái ứng dụng khi nhận và bấm vào thông báo (Foreground, Background isolate với `@pragma('vm:entry-point')`, và Terminated với `getInitialMessage`).
  - Nhận diện được các bẫy phổ biến khiến thông báo không hiện trên iOS (thiếu APNs key/capability), mất sự kiện khi app tắt hẳn hoặc lỗi tree-shaking background handler ở bản Release.
knowledge_gap: >
  Cài `firebase_messaging` chỉ lắng nghe `onMessage` khiến thông báo im lặng hoàn toàn lúc đang mở app trên Android/iOS vì OS không tự bật banner ở Foreground; viết background handler là hàm lồng bên trong class hoặc thiếu `@pragma('vm:entry-point')` khiến bản Debug chạy được nhưng bản Release AOT bị tree-shaker xóa mất hàm; hoặc quên `getInitialMessage()` nên người dùng bấm vào thông báo lúc app đang tắt chỉ mở vào màn hình Home thay vì màn hình chi tiết.
---

# Push Notifications (FCM)

## Vấn đề cần giải quyết

Kết nối WebSocket hay GraphQL Subscription chỉ hoạt động ổn định khi ứng dụng đang mở trên màn hình ([5.1.4 WebSockets and GraphQL](../../session_05/networking/websockets_graphql.md)). Khi người dùng tắt màn hình hoặc đóng hẳn app, hệ điều hành Android và iOS đóng băng tiến trình để tiết kiệm pin. Lúc đó, **Push Notification** qua Firebase Cloud Messaging (FCM) và Apple Push Notification service (APNs) là con đường duy nhất để đánh thức hoặc báo tin cho người dùng.

Tuy nhiên, triển khai FCM trong Flutter rất hay sót kịch bản vì thông báo cư xử khác nhau hoàn toàn theo **trạng thái hiện tại của app**:

1. **Khi app đang mở (Foreground):** Android và iOS mặc định **không tự hiển thị thanh banner hệ thống** — app nhận sự kiện trong code Dart nhưng người dùng không thấy gì nếu bạn không tự vẽ thông báo cục bộ (`flutter_local_notifications`) hoặc banner trong app.
2. **Khi app đang chạy ngầm (Background):** Hàm xử lý chạy trên một **Dart Isolate tách biệt** không có giao diện; thiếu annotation `@pragma('vm:entry-point')` sẽ làm trình biên dịch AOT bản Release xóa mất hàm đó.
3. **Khi app đã bị tắt hẳn (Terminated):** Người dùng bấm vào thông báo để khởi động lại app — luồng `onMessageOpenedApp` chưa kịp đăng ký lúc OS phát sự kiện, nên nếu không gọi `getInitialMessage()` sẽ mất thông tin điều hướng.

## Sau khi học xong

- Giải thích được luồng đi của một thông báo đẩy từ backend qua FCM/APNs tới thiết bị iOS và Android, cùng sự khác biệt giữa Notification message và Data-only message.
- Triển khai được quy trình xin quyền thông báo và đồng bộ FCM registration token (`getToken` kết hợp `onTokenRefresh`) lên server.
- Xử lý được chính xác cả ba trạng thái ứng dụng khi nhận và bấm vào thông báo (Foreground, Background isolate với `@pragma('vm:entry-point')`, và Terminated với `getInitialMessage`).
- Nhận diện được các bẫy phổ biến khiến thông báo không hiện trên iOS (thiếu APNs key/capability), mất sự kiện khi app tắt hẳn hoặc lỗi tree-shaking background handler ở bản Release.

## Push Notifications (FCM) là gì?

**Firebase Cloud Messaging (`firebase_messaging`)** là cầu nối đa nền tảng giúp máy chủ của bạn gửi thông điệp đẩy xuống thiết bị Android (qua Google Play Services) và iOS (qua hệ thống APNs của Apple) bằng một **FCM Registration Token** duy nhất cho mỗi bản cài đặt ứng dụng.

**Mental model: trạm bưu điện phân phối theo ba tình trạng nhà.** Backend gửi thư đến trạm FCM; FCM chuyển qua xe giao của Android hoặc APNs của Apple tới nhà (thiết bị):
- **Nhà đang mở cửa (Foreground):** Thư được giao thẳng tay cho quản gia (`onMessage`) — hệ điều hành không rung chuông cửa nếu app không tự hiển thị.
- **Nhà đang đóng cửa đi vắng (Background):** Nếu là bưu phẩm cần báo ngay (Notification payload), hệ điều hành tự dán giấy lên cửa; còn nếu là chỉ dẫn kỹ thuật (Data), một người trực phụ (Background Isolate) lặng lẽ mở đọc xử lý ngầm mà không bật màn hình.
- **Nhà đã tắt đèn ngủ (Terminated):** Sáng hôm sau chủ nhà mở cửa từ tờ giấy dán (`getInitialMessage()`), app khởi động lên và đọc thông tin từ tờ giấy đó để đi thẳng tới đúng căn phòng cần xem.

```mermaid
flowchart TB
    Srv["Backend / Cloud Functions"] -->|"Gửi tới FCM Token"| FCM["FCM Server"]
    FCM -->|"Android"| GPS["Google Play Services"]
    FCM -->|"iOS"| APNs["Apple APNs"]
    GPS & APNs --> State{"Trạng thái App trên thiết bị"}
    State -- "Foreground" --> FG["onMessage.listen(...)<br/>(Tự hiện banner / local notification)"]
    State -- "Background" --> BG["OS tự hiện Notification<br/>+ onBackgroundMessage (Isolate riêng)<br/>+ onMessageOpenedApp (khi bấm)"]
    State -- "Terminated" --> TM["OS tự hiện Notification<br/>+ getInitialMessage() (khi bấm mở lại app)"]
```

## Cách hoạt động

### 1. Xin quyền, cấu hình iOS/Android và vòng đời FCM Token

- **Xin quyền (Permissions):** Từ **Android 13 (API 33)** trở lên và trên mọi phiên bản **iOS**, app bắt buộc phải xin quyền thông báo khi chạy (`await FirebaseMessaging.instance.requestPermission(...)`). Trên iOS, muốn nhận thông báo đẩy còn bắt buộc phải:
  1. Bật **Push Notifications** và **Background Modes → Remote notifications** trong Xcode (*Signing & Capabilities*).
  2. Tải **APNs Authentication Key (`.p8`)** lên Firebase Console (*Project Settings → Cloud Messaging*). *(Lưu ý: iOS Simulator trên một số cấu hình cũ hoặc không có Apple Developer account sẽ không cấp được APNs token thật — luôn kiểm tra FCM trên máy iPhone thật.)*
- **Notification message vs Data-only message:**
  - **Notification payload** (`notification: { title, body }` + `data: {...}`): Hệ điều hành tự vẽ banner khi app ở Background/Terminated; khi bấm vào, app nhận `data` qua `onMessageOpenedApp` hoặc `getInitialMessage`.
  - **Data-only payload** (chỉ có `data: {...}`): Luôn đi qua code xử lý (`onMessage` / `onBackgroundMessage`) để app tự quyết định có hiện thông báo cục bộ hay âm thầm đồng bộ dữ liệu (ví dụ dùng `SharedPreferencesAsync` ở [6.1.1](../../session_06/storage/preferences_secure_storage.md)).
- **Quản lý Token:** Token FCM có thể bị thu hồi hoặc xoay vòng khi app cài lại, xóa dữ liệu hoặc nâng cấp. Phải gửi token lên backend cả lúc `getToken()` lẫn bất kỳ khi nào `onTokenRefresh` phát giá trị mới (và xóa token khỏi backend khi người dùng đăng xuất).

### 2. Xử lý trọn vẹn 3 trạng thái: Foreground, Background, Terminated

```dart
// Hàm background bắt buộc là top-level (ngoài class) và có @pragma('vm:entry-point')
@pragma('vm:entry-point')
Future<void> firebaseMessagingBackgroundHandler(RemoteMessage message) async {
  await Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform);
  // Chạy trên Isolate riêng — không truy cập được UI hay state trên Main Isolate!
}
```

#### Ví dụ: dịch vụ điều phối thông báo đẩy qua cả 3 trạng thái app

**Bài toán:** Một ứng dụng đặt vé/giao hàng gửi thông báo đẩy kèm `data: { 'route': '/orders/42' }`. Bạn cần đảm bảo: lúc app đang mở thì vẫn báo cho người dùng, lúc app ở nền hoặc tắt hẳn mà người dùng bấm vào thông báo thì điều hướng tới đúng `/orders/42`, và bản build Release không bị mất hàm xử lý nền.

**Luồng chạy:**

1. Đăng ký hàm top-level `_fcmBackgroundHandler` (có `@pragma('vm:entry-point')`) ngay lúc khởi động với `FirebaseMessaging.onBackgroundMessage(...)`.
2. Gọi `requestPermission()`, lấy `getToken()` và lắng nghe `onTokenRefresh` để đồng bộ token thiết bị lên backend.
3. Gắn bộ ba xử lý UI trên Main Isolate: `onMessage` (khi app đang mở → hiển thị local notification/banner), `onMessageOpenedApp` (bấm thông báo khi app ở nền → điều hướng), và `getInitialMessage()` (bấm thông báo mở app từ trạng thái đã tắt → điều hướng).

```mermaid
sequenceDiagram
    participant OS as Hệ điều hành (FCM/APNs)
    participant BG as Background Isolate
    participant Svc as PushNotificationService (Main)
    participant Nav as Router / Điều hướng
    Note over OS,Svc: (1) Đăng ký onBackgroundMessage lúc khởi động
    Svc->>OS: (2) requestPermission() + getToken() + onTokenRefresh
    OS-->>Svc: FCM Token → gửi lên Backend
    alt (3a) App đang mở (Foreground)
        OS->>Svc: FirebaseMessaging.onMessage
        Svc->>Svc: Tự hiện local notification / banner trong app
    else (3b) App ở Background
        OS->>BG: Chạy _fcmBackgroundHandler (nếu có data)
        OS->>Svc: Người dùng bấm thông báo → onMessageOpenedApp
        Svc->>Nav: Mở '/orders/42'
    else (3c) App bị tắt hẳn (Terminated)
        OS->>Svc: Người dùng bấm thông báo → mở lại App
        Svc->>OS: getInitialMessage()
        OS-->>Svc: RemoteMessage(data: {'route': '/orders/42'})
        Svc->>Nav: Mở '/orders/42'
    end
```

**Code:**

```dart
// push_notification_service.dart
import 'dart:async';
import 'package:firebase_core/firebase_core.dart';
import 'package:firebase_messaging/firebase_messaging.dart';
import 'firebase_options.dart';

@pragma('vm:entry-point') // (1) Bắt buộc để AOT compiler bản Release không xóa hàm này
Future<void> _fcmBackgroundHandler(RemoteMessage message) async {
  await Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform);
  // Lưu cache nhẹ hoặc log; không gọi Widget/Navigator tại đây
}

class PushNotificationService {
  PushNotificationService({
    FirebaseMessaging? messaging,
    required void Function(String route) onNavigateToRoute,
    required void Function(RemoteMessage message) onShowForegroundBanner,
  })  : _messaging = messaging ?? FirebaseMessaging.instance,
        _onNavigateToRoute = onNavigateToRoute,
        _onShowForegroundBanner = onShowForegroundBanner;

  final FirebaseMessaging _messaging;
  final void Function(String route) _onNavigateToRoute;
  final void Function(RemoteMessage message) _onShowForegroundBanner;

  StreamSubscription<RemoteMessage>? _fgSub;
  StreamSubscription<RemoteMessage>? _openedSub;
  StreamSubscription<String>? _tokenSub;

  Future<void> initialize({required Future<void> Function(String token) onSyncToken}) async {
    FirebaseMessaging.onBackgroundMessage(_fcmBackgroundHandler); // (1) Đăng ký isolate nền

    final settings = await _messaging.requestPermission( // (2) Xin quyền iOS & Android 13+
      alert: true,
      badge: true,
      sound: true,
    );
    if (settings.authorizationStatus == AuthorizationStatus.denied) return;

    final token = await _messaging.getToken();
    if (token != null) await onSyncToken(token);
    _tokenSub = _messaging.onTokenRefresh.listen(onSyncToken);

    _fgSub = FirebaseMessaging.onMessage.listen(_onShowForegroundBanner); // (3a) Foreground
    _openedSub = FirebaseMessaging.onMessageOpenedApp.listen(_handleTap); // (3b) Từ Background

    final initialMessage = await _messaging.getInitialMessage();          // (3c) Từ Terminated
    if (initialMessage != null) _handleTap(initialMessage);
  }

  void _handleTap(RemoteMessage message) {
    final route = message.data['route'];
    if (route is String && route.isNotEmpty) {
      _onNavigateToRoute(route);
    }
  }

  Future<void> dispose() async {
    await _fgSub?.cancel();
    await _openedSub?.cancel();
    await _tokenSub?.cancel();
  }
}
```

**Kết quả:** Bất kể người dùng đang mở màn hình chính, đã thu nhỏ app ra nền, hay vuốt tắt hoàn toàn app trên Android/iOS, việc bấm vào thông báo đều đưa tới đúng tuyến đường `route` trong payload, và hàm nền vẫn hoạt động bình thường trên bản Release.

## Ví dụ thực tế

1. **Cho phép iOS hiện banner hệ thống ngay cả ở Foreground:** Ngoài cách tự hiển thị thông báo cục bộ bằng `flutter_local_notifications` (cho cả Android và iOS), riêng trên iOS bạn có thể bật tùy chọn hiển thị của hệ điều hành ngay ở Foreground:

```dart
await FirebaseMessaging.instance.setForegroundNotificationPresentationOptions(
  alert: true,
  badge: true,
  sound: true,
);
```

2. **Đăng ký nhận thông báo theo chủ đề (Topics):** Để gửi tin khuyến mãi hoặc cảnh báo cho nhóm người dùng mà không phải quản lý danh sách hàng trăm nghìn token thủ công, gọi `await FirebaseMessaging.instance.subscribeToTopic('weather_hanoi')` (chỉ hỗ trợ trực tiếp trên mobile Android/iOS; Web phải quản lý qua backend).

## Khi nào nên và không nên dùng

- **Nên dùng FCM** cho mọi nhu cầu đánh thức người dùng từ xa khi app ở nền hoặc đã tắt: tin nhắn mới, cập nhật trạng thái đơn hàng, nhắc lịch hẹn, thông báo hệ thống.
- **Không nên dùng FCM** để thay thế kênh dữ liệu thời gian thực tần suất cao khi app đang mở (như vị trí xe chạy từng giây hoặc trạng thái đang gõ trong chat) — FCM không đảm bảo thứ tự và độ trễ mili-giây như WebSocket ([5.1.4 WebSockets and GraphQL](../../session_05/networking/websockets_graphql.md)).

## Sai lầm thường gặp

1. **Quên `@pragma('vm:entry-point')` hoặc viết `onBackgroundMessage` thành method của một class:** Chạy Debug trên máy dev bình thường vì JIT không xóa code; tới khi build APK/IPA Release (AOT tree-shaking), trình biên dịch thấy không có code Dart nào gọi hàm đó nên xóa sạch → nhận thông báo nền bị im lặng hoặc crash.
2. **Dùng `SharedPreferences.getInstance()` cũ bên trong `_fcmBackgroundHandler`:** Vì background handler chạy trên một isolate tách biệt với main isolate, cache RAM không đồng bộ với nhau. Hãy dùng `SharedPreferencesAsync` ([6.1.1 SharedPreferences and Secure Storage](../../session_06/storage/preferences_secure_storage.md)).
3. **Không xóa hoặc tách FCM token khi đổi tài khoản trên cùng thiết bị:** User A đăng xuất, User B đăng nhập trên cùng điện thoại — nếu backend vẫn giữ FCM token gắn cho User A, User B sẽ nhận nhầm thông báo riêng tư của User A. Khi đăng xuất, nhớ gọi API hủy liên kết token trên server (và/hoặc `deleteToken()`).
4. **Chờ nhận APNs token trên iOS Simulator khi chưa bật capability hoặc chưa cấu hình APNs `.p8`:** Gọi `getToken()` trên iOS trả về `null` hoặc lỗi `apns-token-not-set`. Cần kiểm tra `getAPNSToken()` trên thiết bị iOS thật đã cấu hình đủ chứng chỉ Push Notifications.

## Trade-offs

- **Hiển thị thông báo ở Foreground bằng `flutter_local_notifications` vs banner tự vẽ trong app:** `flutter_local_notifications` cho trải nghiệm giống hệ điều hành trên cả Android và iOS (kể cả lúc tạo Notification Channel trên Android 8+), nhưng kéo theo cấu hình native thêm icon và channel; còn banner tự vẽ trong app nhẹ hơn nhưng không xuất hiện trong khay thông báo hệ thống.
- **Độ tin cậy giao nhận khi tắt app hoàn toàn (Force-stop trên Android):** Một số hãng điện thoại Android (tùy biến quản lý pin gắt) chặn tiến trình nền nếu người dùng bấm *Force Stop* thủ công trong Cài đặt — đây là giới hạn của hệ điều hành, không có SDK client nào vượt qua được; các thông báo quan trọng vẫn cần hiển thị lại bên trong hộp thư thông báo (In-app Inbox) tải qua API/Firestore khi mở app.

## Lịch sử phát triển

FCM thay thế Google Cloud Messaging (GCM) từ 2016 để hợp nhất cơ chế gửi thông báo đẩy cho Android, iOS và Web. Trên Flutter, từ `firebase_messaging` v8 trở đi, plugin chuyển sang cơ chế đăng ký isolate nền bằng `@pragma('vm:entry-point')` để tương thích AOT tree-shaking của Dart 2/3, và từ **Android 13 (API 33, 2022)** trở đi bổ sung bắt buộc xin quyền `POST_NOTIFICATIONS` lúc runtime thông qua `requestPermission()` tương đồng với iOS.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [7.1.1 Firebase Setup and Authentication](firebase_auth_setup.md), [1.3.2 Streams](../../session_01/async/streams.md), [1.3.3 Isolates](../../session_01/async/isolates.md).
- **Liên quan trực tiếp:**
  - [5.1.4 WebSockets and GraphQL](../../session_05/networking/websockets_graphql.md): kết hợp WebSocket khi mở app và FCM khi app đóng.
  - [6.1.1 SharedPreferences and Secure Storage](../../session_06/storage/preferences_secure_storage.md): dùng `SharedPreferencesAsync` trong background isolate.
- **Học tiếp theo lộ trình:** [7.1.5 Crashlytics and Analytics](crashlytics_analytics.md) và sau này nối điều hướng deep-link ở [8.1.1 GoRouter and Navigator 2.0](../../session_08/navigation/go_router_navigator2.md).

## Tham khảo

- [Set up a Firebase Cloud Messaging client app on Flutter](https://firebase.google.com/docs/cloud-messaging/flutter/client), firebase.google.com.
- [Receive messages in a Flutter app](https://firebase.google.com/docs/cloud-messaging/flutter/receive), firebase.google.com (`onMessage`, `onBackgroundMessage`, `getInitialMessage`).
- [Android 13 Notification runtime permission](https://developer.android.com/develop/ui/views/notifications/notification-permission), developer.android.com.
