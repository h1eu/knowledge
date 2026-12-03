---
id: flutter.session06.overview
title: "Session 06 Overview: Storage & Persistence"
summary: Tổng quan Session 06 — bản đồ ba tầng lưu trữ cục bộ trong Flutter (Key-Value & Secret với SharedPreferences/Secure Storage, cơ sở dữ liệu có cấu trúc với sqflite/Drift/Hive, và tệp thô với path_provider/dart:io), ma trận chọn công cụ theo bản chất dữ liệu, và ánh xạ từ Android Storage (DataStore, Keystore, Room, filesDir) sang Flutter.
status: reviewing
difficulty: intermediate
depth: overview
estimated_reading_time: 8 phút
tags: [flutter, overview, session-06, storage, persistence, sqlite, drift, secure-storage]
prerequisites: [flutter.session05.overview, flutter.async.futures_async_await, flutter.async.streams]
related: [flutter.storage.preferences_secure_storage, flutter.storage.sqlite_drift_hive, flutter.storage.files_path_provider, flutter.networking.authentication_tokens, flutter.async.isolates]
learning_outcomes:
  - Giải thích được vai trò của ba tầng lưu trữ cục bộ (Key-Value/Secret, Database có cấu trúc, File System) trong một ứng dụng Flutter offline-ready.
  - Biết khi nào chọn SharedPreferences, Secure Storage, sqflite, Drift, Hive hay File System dựa trên kích thước, độ nhạy cảm và nhu cầu truy vấn dữ liệu.
  - Phân biệt được các giải pháp lưu trữ quen thuộc của Android (SharedPreferences/DataStore, Android Keystore, Room, filesDir/cacheDir) với công cụ tương ứng trong Flutter.
  - Áp dụng được tiêu chí hoàn thành để tự đánh giá trước khi chuyển sang Firebase (Session 07) và tầng Kiến trúc tổng thể (Session 08).
knowledge_gap: >
  Không phân biệt rõ ba tầng lưu trữ khiến lập trình viên lưu token JWT vào `shared_preferences` dạng văn bản thường, nhét cả danh sách hàng nghìn bản ghi JSON vào một key chuỗi trong Preferences làm chậm khởi động app, hoặc tải nguyên file PDF 50 MB vào RAM thay vì stream ra thư mục cache của `path_provider`.
---

# Session 06: Storage & Persistence

## Giới thiệu

Session 05 giải quyết đường đi của dữ liệu từ server về app qua mạng. Session 06 giải quyết nửa còn lại của tầng dữ liệu: **giữ dữ liệu lại trên thiết bị** để app không mất cài đặt khi tắt máy, bảo vệ được thông tin nhạy cảm, đọc nhanh dữ liệu cũ khi mất mạng và lưu trữ tệp dung lượng lớn an toàn.

Trong kiến trúc tầng Repository của Flutter ([Session 05 Overview](../session_05/index.md)), cả remote client lẫn local storage đều đứng **phía sau Repository**. Nhờ vậy, khi bạn bổ sung cache SQLite/Drift hoặc lưu token vào Secure Storage, ViewModel và UI không phải đổi một dòng nào.

```mermaid
flowchart LR
    Repo["Repository (Tầng dữ liệu)"] --> KV["6.1.1 Key-Value & Secret<br/>SharedPreferences / Secure Storage"]
    Repo --> DB["6.1.2 Structured Database<br/>sqflite / Drift / Hive"]
    Repo --> FS["6.1.3 File System<br/>path_provider + dart:io"]
    KV --> P1["Cài đặt nhỏ, Theme, Locale<br/>Token, Khóa bí mật"]
    DB --> P2["Cache offline, Tìm kiếm, Lọc<br/>Reactive Stream Watch"]
    FS --> P3["Ảnh, PDF, Audio, Video<br/>Tải xuống & Cache file lớn"]
```

## Nội dung Session

- **6.1 Local Storage**:
  - [6.1.1 SharedPreferences and Secure Storage](storage/preferences_secure_storage.md): phân biệt `SharedPreferences` cũ với `SharedPreferencesAsync` và `SharedPreferencesWithCache` (an toàn đa isolate), cơ chế mã hóa iOS Keychain & Android Keystore của `flutter_secure_storage`, bẫy Keychain còn sót sau gỡ app và Android Auto Backup.
  - [6.1.2 SQLite, Drift and Hive](storage/sqlite_drift_hive.md): `sqflite` cho SQL thuần gọn nhẹ, `drift` cho SQL kiểm tra kiểu biên dịch kèm reactive `watch()` stream và background isolate, `hive_ce` cho NoSQL key-value box tốc độ cao, chiến lược migration schema và thiết kế repository offline-first.
  - [6.1.3 File System and Path Provider](storage/files_path_provider.md): mô hình sandbox của iOS/Android, phân biệt thư mục Documents vs Support vs Temporary/Cache trong `path_provider`, đọc ghi tệp lớn bằng `Stream` (`openRead`/`openWrite`), ghi nguyên tử (*atomic write*), và giới hạn trên Web / bộ nhớ công cộng.

## Ma trận chọn công cụ lưu trữ

| Loại dữ liệu | Nên dùng | Không nên dùng | Học ở |
|---|---|---|---|
| Cài đặt nhỏ (`ThemeMode`, `Locale`, cờ onboarding) | `SharedPreferencesAsync` / `WithCache` | SQLite/Drift (cồng kềnh quá mức) | 6.1.1 |
| Access/Refresh Token, PIN, khóa bí mật | `flutter_secure_storage` (Keychain / Keystore) | `shared_preferences` (lưu plain text) | 6.1.1 |
| Danh sách có quan hệ, lọc, sắp xếp, tìm kiếm, sync | **Drift** hoặc **sqflite** | `shared_preferences` (đọc toàn bộ vào RAM) | 6.1.2 |
| Cache object đơn giản theo key (hoặc `HiveStore` GraphQL) | `hive_ce` | `sqflite` (nếu không cần SQL/join) | 6.1.2 |
| Ảnh tải về, PDF, âm thanh, video, log file lớn | `path_provider` + `dart:io` `File` | Nhét blob BLOB lớn vào SQLite | 6.1.3 |

## Bản đồ từ Android sang Flutter

| Android | Flutter | Học ở |
|---|---|---|
| `SharedPreferences` / Jetpack `DataStore` (Preferences) | `shared_preferences` (`SharedPreferencesAsync`, `SharedPreferencesWithCache`) | 6.1.1 |
| `Android Keystore` (+ `EncryptedSharedPreferences` cũ) | `flutter_secure_storage` (Keychain trên iOS, Keystore + AES-GCM trên Android) | 6.1.1 |
| `SQLiteOpenHelper` | `sqflite` | 6.1.2 |
| Jetpack **Room** (`@Dao`, `Flow<List<T>>`, `Migration`) | **Drift** (`watch()` trả `Stream<List<T>>`, `MigrationStrategy`) | 6.1.2 |
| Thư mục `app_flutter` / `context.filesDir` / `cacheDir` | `getApplicationDocumentsDirectory` / `getApplicationSupportDirectory` / `getTemporaryDirectory` | 6.1.3 |
| `MediaStore` / Storage Access Framework (SAF) | Plugin chia sẻ / chọn file hệ thống (không ghi thẳng bằng `dart:io` ngoài sandbox) | 6.1.3 |

> [!NOTE]
> Khác với Android nơi `Room` là chuẩn mặc định chính thống duy nhất của Google, hệ sinh thái Flutter không có một thư viện DB tích hợp sẵn trong SDK — **Drift** (cho SQL reactive chuẩn mực), **sqflite** (cho SQL tối giản không codegen) và **hive_ce** (cho key-value box) cùng tồn tại cho từng nhu cầu cụ thể.

## Thứ tự học đề xuất

- **Đi tuần tự 6.1.1 → 6.1.2 → 6.1.3.** Mức độ phức tạp tăng dần từ cặp key-value đơn giản, sang cơ sở dữ liệu có schema/migration, rồi tới quản lý vòng đời tệp và stream byte trên hệ điều hành.
- **Nếu đang làm luồng đăng nhập từ 5.1.3:** đọc ngay **6.1.1** để biết cấu hình an toàn cho Keychain/Keystore khi lưu token.

## Tiêu chí hoàn thành

Bạn sẵn sàng chuyển sang Session 07 và Session 08 khi làm được các việc sau:

- Chọn đúng `SharedPreferencesAsync` thay cho `SharedPreferences` cũ khi app có dùng background isolate, và tách dữ liệu nhạy cảm sang `flutter_secure_storage` kèm tắt backup cho file khóa trên Android (6.1.1).
- Thiết kế được bảng, truy vấn `watch()` trả về `Stream` và quy trình nâng cấp phiên bản schema (`onUpgrade` / `MigrationStrategy`) không làm mất dữ liệu người dùng khi cập nhật app (6.1.2).
- Phân biệt được thư mục nào bị hệ điều hành xóa khi thiếu bộ nhớ (`Temporary`/`Cache`), thư mục nào được sao lưu lên iCloud/Google Drive (`Documents`), và biết ghi tệp an toàn qua atomic write hoặc `Stream` (6.1.3).

## Học tiếp

- [7.1.1 Firebase Setup and Authentication](../session_07/firebase/firebase_auth_setup.md) và [7.1.2 Firestore](../session_07/firebase/firestore.md): đồng bộ dữ liệu cục bộ lên đám mây với Firestore offline persistence.
- [8.2.1 App Architecture and Layers](../session_08/architecture/app_architecture_layers.md): kết nối nguồn dữ liệu cục bộ (Session 06) và mạng (Session 05) bên trong tầng Repository sạch.
- [11.1.1 Unit Testing and Mocking](../session_11/testing/unit_testing_mocking.md): kiểm thử Repository có storage bằng in-memory database và fake storage.

## Tham khảo

- [Persist data with SQLite](https://docs.flutter.dev/cookbook/persistence/sqlite) & [Read and write files](https://docs.flutter.dev/cookbook/persistence/reading-writing-files), docs.flutter.dev.
- [Store key-value data on disk](https://docs.flutter.dev/cookbook/persistence/key-value), docs.flutter.dev.
- [shared_preferences](https://pub.dev/packages/shared_preferences), [flutter_secure_storage](https://pub.dev/packages/flutter_secure_storage), [sqflite](https://pub.dev/packages/sqflite), [drift](https://pub.dev/packages/drift), [path_provider](https://pub.dev/packages/path_provider), pub.dev.
