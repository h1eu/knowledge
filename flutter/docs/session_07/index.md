---
id: flutter.session07.overview
title: "Session 07 Overview: Firebase & Cloud Services"
summary: Tổng quan Session 07 — hệ sinh thái FlutterFire từ thiết lập đa nền tảng (FlutterFire CLI, FirebaseAuth), cơ sở dữ liệu thời gian thực Firestore (withConverter, snapshots, Security Rules), logic phía server và cấu hình động (Cloud Functions, Remote Config), thông báo đẩy FCM qua 3 trạng thái app, đến giám sát lỗi và hành vi (Crashlytics, Analytics).
status: reviewing
difficulty: intermediate
depth: overview
estimated_reading_time: 8 phút
tags: [flutter, overview, session-07, firebase, flutterfire, firestore, fcm, crashlytics]
prerequisites: [flutter.session05.overview, flutter.session06.overview, flutter.async.streams]
related: [flutter.firebase.auth_setup, flutter.firebase.firestore, flutter.firebase.functions_remote_config, flutter.firebase.push_notifications_fcm, flutter.firebase.crashlytics_analytics]
learning_outcomes:
  - Giải thích được vai trò của năm nhóm dịch vụ cốt lõi trong FlutterFire và cách bọc chúng sau tầng Service/Repository để tránh dính chặt vào UI.
  - Biết khi nào sử dụng Firebase (BaaS + realtime sync + FCM) thay cho hoặc kết hợp cùng REST API tự xây dựng ở Session 05.
  - Phân biệt được các SDK Firebase trên Android gốc (Firebase BoM, Task/addSnapshotListener, FirebaseMessagingService) với các package Dart tương ứng trong FlutterFire.
  - Áp dụng được tiêu chí hoàn thành để tự đánh giá trước khi chuyển sang Navigation & Architecture (Session 08).
knowledge_gap: >
  Dùng Firebase theo kiểu gọi `FirebaseFirestore.instance` hay `FirebaseAuth.instance` trực tiếp trong `build()` hoặc callback nút bấm làm UI dính chặt vào SDK đám mây, không thể viết Unit Test nếu thiếu mạng; bỏ qua Security Rules vì nghĩ app mobile không đọc được; hoặc cài FCM mà không xử lý đủ 3 trạng thái Foreground, Background và Terminated.
---

# Session 07: Firebase & Cloud Services

## Giới thiệu

Session 05 hướng dẫn kết nối với backend tự xây (REST, WebSocket, GraphQL) và Session 06 đưa dữ liệu xuống lưu trữ cục bộ. Session 07 giải quyết hai nhu cầu thực tế tiếp theo: **dùng hệ sinh thái đám mây Firebase (FlutterFire) làm backend hoàn chỉnh hoặc làm lớp bổ trợ** (xác thực người dùng, thông báo đẩy FCM, cấu hình từ xa, báo cáo crash và phân tích hành vi) mà vẫn giữ được kiến trúc sạch tách khỏi tầng UI.

Nguyên tắc xuyên suốt toàn bộ Session 07 không đổi so với Session 05 & 06: **mọi lệnh gọi SDK Firebase phải đứng sau tầng Service/Repository**. ViewModel và Widget chỉ nhận `Result`, model domain và `Stream` sạch — nhờ đó bạn có thể test bằng Fake Repository hoặc Firebase Local Emulator Suite mà không phụ thuộc môi trường production.

```mermaid
flowchart LR
    UI["UI / ViewModel"] --> Repo["Repository / Service Layer<br/>(Bọc FlutterFire SDK)"]
    Repo --> Auth["7.1.1 Firebase Setup & Auth<br/>FlutterFire CLI, authStateChanges"]
    Repo --> FS["7.1.2 Firestore<br/>withConverter, snapshots(), Rules"]
    Repo --> CF["7.1.3 Functions & Remote Config<br/>httpsCallable, Feature Flags"]
    FCM["7.1.4 Push Notifications (FCM)<br/>Foreground / Background / Terminated"] --> UI
    Crash["7.1.5 Crashlytics & Analytics<br/>3 nguồn bắt lỗi, logEvent"] -.->|"Giám sát toàn app"| UI
```

## Nội dung Session

- **7.1 Firebase Core**:
  - [7.1.1 Firebase Setup and Authentication](firebase/firebase_auth_setup.md): cấu hình đa nền tảng bằng `flutterfire configure` (`firebase_options.dart`), khởi tạo an toàn `Firebase.initializeApp`, phân biệt 3 stream của `FirebaseAuth` (`authStateChanges`, `idTokenChanges`, `userChanges`), đăng nhập OAuth/ẩn danh (`linkWithCredential`), xử lý `FirebaseAuthException` và chạy kiểm thử trên Firebase Local Emulator Suite.
  - [7.1.2 Firestore](firebase/firestore.md): mô hình Document/Collection, ép kiểu tĩnh bằng `withConverter<T>`, đọc một lần `get()` vs lắng nghe realtime `snapshots()`, Composite Indexes, phân trang cursor `startAfterDocument`, phân biệt `Transaction` vs `WriteBatch`, offline persistence và thiết kế Security Rules.
  - [7.1.3 Cloud Functions and Remote Config](firebase/functions_remote_config.md): gọi Callable Functions (`httpsCallable`) tự động đính kèm ID token để giữ bí mật API key/nghiệp vụ phía server; dùng `FirebaseRemoteConfig` (`setDefaults`, `minimumFetchInterval`, `fetchAndActivate`, `onConfigUpdated`) làm Feature Flag / Force Update.
  - [7.1.4 Push Notifications (FCM)](firebase/push_notifications_fcm.md): luồng FCM + APNs, xin quyền iOS & Android 13+, quản lý FCM token (`getToken` / `onTokenRefresh`), phân biệt Notification vs Data message, và xử lý đầy đủ 3 trạng thái app (Foreground, Background isolate `@pragma('vm:entry-point')`, Terminated `getInitialMessage`).
  - [7.1.5 Crashlytics and Analytics](firebase/crashlytics_analytics.md): nối đủ 3 kênh bắt lỗi (`FlutterError.onError`, `PlatformDispatcher.instance.onError`, isolate error listener), gắn ngữ cảnh không PII, tải `--split-debug-info` symbols để giải mã stack trace bản Release, và log sự kiện chuẩn trên Firebase Analytics.

## Bản đồ từ Android sang Flutter

| Android Native (Firebase BoM) | Flutter (FlutterFire) | Học ở |
|---|---|---|
| `google-services.json` + Gradle plugin | `flutterfire configure` → `firebase_options.dart` (cho cả Android, iOS, Web, macOS) | 7.1.1 |
| `FirebaseAuth` + `AuthStateListener` | `firebase_auth` (`authStateChanges()`, `idTokenChanges()`) | 7.1.1 |
| `FirebaseFirestore` + `addSnapshotListener` | `cloud_firestore` (`snapshots()` trả về `Stream` Dart + `withConverter`) | 7.1.2 |
| `FirebaseFunctions` + `FirebaseRemoteConfig` | `cloud_functions` + `firebase_remote_config` | 7.1.3 |
| `FirebaseMessagingService` (`onMessageReceived`) | `firebase_messaging` (`onMessage`, top-level `onBackgroundMessage`, `getInitialMessage`) | 7.1.4 |
| `FirebaseCrashlytics` (`UncaughtExceptionHandler`) + `FirebaseAnalytics` | `firebase_crashlytics` (`FlutterError` + `PlatformDispatcher`) + `firebase_analytics` | 7.1.5 |

> [!TIP]
> Ngay cả khi dự án của bạn dùng backend tự xây dựng (REST/GraphQL ở Session 05), hai mảnh ghép **7.1.4 Push Notifications (FCM)** và **7.1.5 Crashlytics & Analytics** vẫn được sử dụng gần như trong mọi ứng dụng Flutter production.

## Thứ tự học đề xuất

- **Đi theo thứ tự 7.1.1 → 7.1.2 → 7.1.3 → 7.1.4 → 7.1.5.** Bài `7.1.1` đặt nền cấu hình `firebase_options.dart` và danh tính `uid` dùng chung cho Firestore, Security Rules, Functions và Crashlytics.
- **Nếu app đã có backend riêng và chỉ cần thông báo đẩy + theo dõi lỗi:** đọc phần `flutterfire configure` ở **7.1.1**, rồi nhảy thẳng tới **7.1.4** và **7.1.5**.

## Tiêu chí hoàn thành

Bạn sẵn sàng chuyển sang Session 08 (Navigation & Architecture) khi làm được các việc sau:

- Thiết lập dự án Firebase cho cả Android và iOS qua `flutterfire configure` và phân biệt được khi nào nghe `authStateChanges()` vs `idTokenChanges()` (7.1.1).
- Ánh xạ dữ liệu Firestore qua `withConverter`, viết truy vấn phân trang cursor không dùng offset, chọn đúng `Transaction` vs `WriteBatch`, và viết được Security Rules cơ bản chặn đọc/ghi trái phép (7.1.2).
- Tách logic nhạy cảm sang Cloud Functions thay vì nhúng API key vào Flutter, và thiết kế Remote Config an toàn có `setDefaults` cho lần mở offline đầu tiên (7.1.3).
- Xử lý được thông báo đẩy FCM ở cả 3 trạng thái Foreground, Background và Terminated mà không mất điều hướng deep-link khi người dùng bấm vào thông báo (7.1.4).
- Bắt được cả lỗi đồng bộ cây Widget lẫn lỗi bất đồng bộ ngoài vùng Flutter gửi về Crashlytics kèm debug symbols bản Release (7.1.5).

## Học tiếp

- [8.1.1 GoRouter and Navigator 2.0](../session_08/navigation/go_router_navigator2.md): chuyển hướng tự động theo `authStateChanges()` của Firebase Auth và xử lý deep-link từ thông báo FCM (`onMessageOpenedApp` / `getInitialMessage`).
- [8.2.1 App Architecture and Layers](../session_08/architecture/app_architecture_layers.md) và [8.2.2 Dependency Injection](../session_08/architecture/dependency_injection.md): đưa các Firebase Service vào kiến trúc tổng thể cùng Fake Implementation để test độc lập.

## Tham khảo

- [Add Firebase to your Flutter app](https://firebase.google.com/docs/flutter/setup), firebase.google.com.
- [FlutterFire Official Documentation](https://firebase.flutter.dev/), firebase.flutter.dev.
- [Firebase Local Emulator Suite](https://firebase.google.com/docs/emulator-suite), firebase.google.com.
