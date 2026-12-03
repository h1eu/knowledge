---
id: flutter.session05.overview
title: "Session 05 Overview: Networking and APIs"
summary: Tổng quan Session 05 — đường đi của dữ liệu từ server tới UI trong app Flutter (HTTP client, JSON, model, repository trả Result, ViewModel), cách chọn REST, WebSocket hay GraphQL theo nhu cầu, bản đồ từ stack mạng Android (Retrofit, OkHttp, Moshi/kotlinx.serialization, AppAuth) sang Flutter, và cách nhìn lỗi mạng, trải nghiệm offline ở mức bản đồ.
status: published
difficulty: intermediate
depth: overview
estimated_reading_time: 8 phút
tags: [flutter, overview, session-05, networking, rest, json, authentication, websocket, graphql, architecture]
prerequisites: [flutter.session04.overview, flutter.async.futures_async_await, flutter.state.changenotifier_valuenotifier]
related: [flutter.async.streams, flutter.async.isolates, flutter.dart.classes_mixins_sealed, flutter.state.provider, flutter.session01.overview]
learning_outcomes:
  - Giải thích được dữ liệu đi từ server tới UI qua những tầng nào (HTTP client, JSON, model, service, repository, ViewModel) và Topic nào trong Session 05 sở hữu từng tầng.
  - Biết khi nào chọn REST, WebSocket hay GraphQL cho một tính năng, dựa trên hướng dữ liệu, độ trễ và hình dạng dữ liệu.
  - Phân biệt được các thành phần mạng của Android (Retrofit, OkHttp Interceptor và Authenticator, Moshi/kotlinx.serialization, AppAuth, OkHttp WebSocket, Apollo Kotlin) với thành phần tương ứng trong Flutter.
  - Nhận diện được các loại lỗi mạng (không có kết nối, timeout, lỗi HTTP, lỗi parse, token hết hạn) và tầng nào chịu trách nhiệm đổi chúng thành trạng thái UI.
knowledge_gap: >
  Không có bản đồ chung, người mới gọi http.get thẳng trong widget, để Map JSON lan vào UI, nhét token vào từng lời gọi và bắt lỗi rải rác
  ở mỗi màn hình. App chạy được trên máy dev, nhưng gặp mạng chập chờn, token hết hạn hay server đổi một field là treo spinner hoặc crash,
  và không ai biết sửa ở tầng nào. Người từ Android thì tìm "Retrofit của Flutter" mà không biết các vai trò đó được chia cho những package nào.
---

# Session 05: Networking and APIs

## Giới thiệu

Session 04 trả lời câu hỏi state nằm ở đâu và UI biết nó đổi bằng cách nào. Session 05 trả lời câu hỏi tiếp theo: **state đó đến từ server thế nào**. Một lần tải dữ liệu thật đi qua nhiều bước: mở kết nối HTTP, gắn token, nhận byte, đổi JSON thành model có kiểu, xử lý lỗi, rồi đưa kết quả cho ViewModel. Mỗi bước có một chủ, và Session này dạy từng chủ một.

Session giả định bạn đã quen `Future`, `async`/`await`, timeout và retry ([1.3.1 Futures and Async/Await](../session_01/async/futures_async_await.md)), `Stream` ([1.3.2 Streams](../session_01/async/streams.md)), `Result` và sealed class ([1.2.5 Classes, Mixins and Sealed Types](../session_01/dart/classes_mixins_sealed.md)), và ViewModel `ChangeNotifier` kèm `Command` ([4.1.1 ChangeNotifier and ValueNotifier](../session_04/state/changenotifier_valuenotifier.md)). Các bài không dạy lại những thứ đó.

Ví dụ chính chuyển thể từ nguồn chính chủ: `compass_app` trong [flutter/samples](https://github.com/flutter/samples) (app mẫu của hướng dẫn kiến trúc, có cả backend Dart trong `compass_app/server/`), `desktop_photo_search` (client Unsplash), các bài [networking cookbook](https://docs.flutter.dev/cookbook/networking) và thư mục example của từng package.

```mermaid
flowchart LR
    S["Server<br/>REST, WebSocket, GraphQL"] <-->|"byte qua HTTP"| H["HTTP client<br/>http, dio · 5.1.1"]
    A["Auth: gắn token,<br/>refresh khi 401 · 5.1.3"] -.-> H
    H --> J["JSON → model<br/>5.1.2"]
    J --> C["Service / ApiClient<br/>trả Result"]
    W["WebSocket, GraphQL<br/>5.1.4"] --> R
    C --> R["Repository<br/>nguồn sự thật, cache"]
    R --> V["ViewModel + Command<br/>4.1.1"]
    V --> U["UI"]
    R -.->|"trạng thái đăng nhập"| G["Router redirect<br/>5.1.3, 8.1.1"]
```

Sơ đồ theo luồng của `compass_app` (sample không có WebSocket hay GraphQL; nhánh 5.1.4 là phần thêm): `ApiClient` và `AuthApiClient` (tầng service) gọi server và trả `Result`; repository là thứ duy nhất ViewModel biết, như `UserRepositoryRemote` đổi `UserApiModel` thành domain `User` rồi cache, `AuthRepositoryRemote` giữ token và trạng thái đăng nhập; provider nối các tầng ở `lib/config/dependencies.dart`. Cùng file đó có `providersLocal`, thay repository remote bằng bản đọc dữ liệu local mà ViewModel không đổi một dòng, nhờ ViewModel chỉ phụ thuộc interface repository.

## Nội dung Session

- **5.1 Networking**:
  - [5.1.1 REST APIs with http and Dio](networking/http_rest_dio.md): `package:http` làm nền (`get`/`post`/`put`/`delete`, `Client`, `Response`, timeout, map lỗi sang `Result`, `MockClient`), `HttpClient` của `dart:io` như compass_app dùng, Dio cho production (`BaseOptions`, chuỗi interceptor, `CancelToken`, retry, upload/download có tiến độ, `DioException`), cấu hình platform.
  - [5.1.2 JSON Serialization and Codegen](networking/json_serialization_codegen.md): `dart:convert`, viết tay `fromJson`/`toJson` bằng pattern matching, `json_serializable`, `freezed`, `build_runner`, parse trên isolate, API model và domain model, trạng thái Dart macros.
  - [5.1.3 Authentication and Token Handling](networking/authentication_tokens.md): access/refresh token, JWT, gắn `Authorization`, refresh khi 401 kể cả nhiều request đồng thời, logout khi refresh thất bại, trạng thái đăng nhập làm nguồn cho router, OAuth 2.0/OIDC với PKCE, lỗi bảo mật thường gặp.
  - [5.1.4 WebSockets and GraphQL](networking/websockets_graphql.md): giao thức WebSocket, `web_socket_channel`, heartbeat, reconnect có exponential backoff và jitter; GraphQL với schema, normalized cache, codegen, subscription, phân trang.

## Chọn REST, WebSocket hay GraphQL

Ba lựa chọn không loại trừ nhau; một app thường dùng REST làm chính và thêm một kênh khác cho đúng tính năng cần nó. Tiêu chí là **ai khởi động việc truyền dữ liệu**, **dữ liệu cần tới nhanh cỡ nào**, và **hình dạng dữ liệu do ai quyết định**.

| Tiêu chí | REST qua HTTP | WebSocket | GraphQL |
|---|---|---|---|
| Ai khởi động | Client hỏi, server trả lời | Hai chiều, server tự đẩy khi có sự kiện | Client gửi query; subscription cho phép server đẩy |
| Độ trễ cập nhật | Tới lần hỏi kế tiếp (kéo làm mới, polling) | Gần như tức thì trên kết nối đang mở | Như REST với query/mutation; như WebSocket với subscription |
| Hình dạng dữ liệu | Server quyết định theo endpoint | Tuỳ giao thức bạn định nghĩa trên từng message | Client chọn field cần lấy theo schema |
| Cache | Cache HTTP và cache theo URL dễ hiểu | Không có sẵn, tự đồng bộ lại sau reconnect | Normalized cache theo object của client GraphQL |
| Chi phí vận hành | Thấp nhất, mọi hạ tầng hiểu | Giữ kết nối sống, xử lý background, reconnect | Schema, codegen, tầng resolver ở server |
| Tình huống điển hình | Hồ sơ, danh sách, form, upload | Chat, trạng thái "đang gõ", vị trí theo thời gian thực | Màn hình gom dữ liệu từ nhiều nguồn, nhiều client khác nhau dùng chung backend |

> [!TIP]
> Câu hỏi thực dụng: "Nếu dữ liệu tới chậm 30 giây có sao không?" Không sao thì REST kèm kéo làm mới là đủ. Có sao, và chỉ server biết khi nào có thay đổi, thì cần một kênh server đẩy (WebSocket, subscription, hoặc push notification ở [7.1.4 Push Notifications (FCM)](../session_07/firebase/push_notifications_fcm.md) khi app không mở). GraphQL là câu hỏi về hình dạng dữ liệu, không phải về thời gian thực.

## Lỗi mạng và trải nghiệm offline

Mạng trên điện thoại là thứ không đáng tin nhất trong app. Session này đi theo một nguyên tắc: **lỗi được đổi thành giá trị càng sớm càng tốt, và chỉ đổi một lần**. Service trả `Result.error` thay vì ném exception lên trên; repository quyết định thử lại, trả cache hay báo lỗi; ViewModel chỉ đổi `Result` thành trạng thái UI qua `Command` (running, error, completed).

| Loại lỗi | Lộ ra thế nào | Tầng xử lý | Học ở |
|---|---|---|---|
| Không có kết nối, DNS lỗi | `SocketException`, `ClientException`, `DioException` loại connection | Service đổi thành `Result.error`; UI cho phép thử lại | 5.1.1 |
| Timeout | `TimeoutException` hoặc `DioException` loại timeout | Service; retry có giới hạn và backoff ở repository hoặc interceptor | 5.1.1, 1.3.1 |
| HTTP 4xx/5xx | Status code, body lỗi của server | Service đọc status, map sang lỗi có nghĩa | 5.1.1 |
| JSON sai hình dạng | `TypeError`, `CheckedFromJsonException` | Trạm `fromJson`, bắt tại service | 5.1.2 |
| Token hết hạn (401) | Status 401 | Interceptor refresh, refresh thất bại thì logout | 5.1.3 |
| Kết nối realtime rớt | Stream đóng, `WebSocketChannelException` | Reconnect có backoff, đồng bộ lại | 5.1.4 |

Trải nghiệm offline thật (đọc dữ liệu cũ khi mất mạng, ghi tạm rồi đồng bộ sau) cần lưu trữ cục bộ, là nội dung Session 06: [6.1.1 SharedPreferences and Secure Storage](../session_06/storage/preferences_secure_storage.md) và [6.1.2 SQLite, Drift and Hive](../session_06/storage/sqlite_drift_hive.md). Ở Session 05, repository là chỗ đặt quyết định đó, nên khi thêm cache cục bộ, ViewModel không đổi.

> [!WARNING]
> Biết thiết bị đang có Wi-Fi hay dữ liệu di động không có nghĩa là gọi được server: mạng có thể bị chặn bởi captive portal hoặc server có thể đang lỗi. Dùng trạng thái kết nối để gợi ý UI ("Đang offline") và để thử lại khi có mạng, không dùng nó thay cho việc xử lý lỗi của từng request.

## Bản đồ từ Android sang Flutter

| Android | Flutter | Học ở |
|---|---|---|
| OkHttp (`OkHttpClient`, connection pool) | `http.Client`, `HttpClient` của `dart:io`, `Dio`; trên Android/iOS cũng có client native qua `cronet_http`, `cupertino_http` | 5.1.1 |
| Retrofit (interface + annotation, sinh implementation lúc runtime) | Không có tương đương trong SDK: tự viết lớp service như `ApiClient` của compass, hoặc package `retrofit` (port sinh code trên Dio, không học trong Session) | 5.1.1 |
| OkHttp `Interceptor` | Dio `Interceptor` (`onRequest`/`onResponse`/`onError`); với `http`, một `BaseClient` bọc client gốc | 5.1.1 |
| OkHttp `Authenticator` (tự refresh khi 401) | Dio `QueuedInterceptor`, hoặc logic refresh tự viết quanh client | 5.1.3 |
| Moshi, kotlinx.serialization, Gson | `json_serializable`, `freezed`; không có thư viện dựa trên reflection | 5.1.2 |
| AppAuth-Android (OAuth 2.0 + PKCE qua Custom Tabs) | Package OAuth dùng trình duyệt hệ thống, chọn và xác minh ở 5.1.3 | 5.1.3 |
| OkHttp `WebSocket` | `web_socket_channel` (`WebSocketChannel`, `stream`, `sink`) | 5.1.4 |
| Apollo Kotlin | Client GraphQL của Dart, chọn theo tình trạng bảo trì ở 5.1.4 | 5.1.4 |
| `ConnectivityManager` + `NetworkCallback` | Plugin cộng đồng như `connectivity_plus` | Ngoài Session |
| `INTERNET` permission, Network Security Config | Vẫn là `AndroidManifest.xml` của module Android; iOS có App Transport Security, macOS cần entitlement `network.client` | 5.1.1 |

Bài Android tương ứng nếu cần ôn: [Android 5.3 Networking](../../../knowledge/android/docs/session_05/networking.md), [Android 8.1.3 OkHttp](../../../knowledge/android/docs/session_08/networks/okhttp.md), [Android 8.1.1 Retrofit](../../../knowledge/android/docs/session_08/networks/retrofit.md), [Android 8.1.2 Gson](../../../knowledge/android/docs/session_08/networks/gson.md), [Android 8.1.5 Ktor and Apollo Android](../../../knowledge/android/docs/session_08/networks/ktor_apollo.md).

> [!NOTE]
> Khác biệt lớn nhất với Android không nằm ở API mà ở thread: Flutter không cấm gọi mạng trên main isolate vì I/O của Dart là bất đồng bộ, không chặn event loop. Thứ chặn UI là **xử lý** dữ liệu lớn sau khi nhận (decode JSON vài MB), và đó là lúc dùng isolate ([1.3.3 Isolates](../session_01/async/isolates.md), 5.1.2).

## Thứ tự học đề xuất

- **Mọi người đọc 5.1.1 rồi 5.1.2.** Hai bài này là đường đi của mọi request REST; mọi thứ khác gắn thêm vào đó.
- **App có đăng nhập**: tiếp 5.1.3. Đọc sau 5.1.1 vì phần refresh token dựa trên cơ chế interceptor của Dio.
- **App có chat, cập nhật thời gian thực, hoặc backend GraphQL**: 5.1.4, sau khi đã nắm Stream ở 1.3.2.
- **Từ Android sang**: đọc bảng bản đồ trên trước, rồi đọc phần so sánh ở cuối mỗi bài; đừng tìm một package "giống Retrofit" trước khi hiểu lớp service tự viết của compass_app làm gì.

## Tiêu chí hoàn thành

Bạn sẵn sàng sang Session 06 khi làm được các việc sau mà không cần tra cứu:

- Viết một service gọi REST API bằng `http` có timeout, đổi lỗi kết nối, timeout và status lỗi thành `Result.error`, và test nó bằng `MockClient` (5.1.1).
- Cấu hình một `Dio` có interceptor log và gắn header, giải thích thứ tự chạy của `onRequest`, `onResponse`, `onError` và khi nào dùng `handler.next`, `resolve`, `reject` (5.1.1).
- Viết một model freezed có `fromJson`, đọc được file `.g.dart` sinh ra, và đảm bảo JSON sai hình dạng thành `Result.error` chứ không crash (5.1.2).
- Tách API model khỏi domain model và giải thích lợi ích khi server đổi tên field (5.1.2).
- Triển khai refresh token khi nhiều request cùng nhận 401 mà chỉ gọi refresh một lần, và đưa app về màn đăng nhập khi refresh thất bại (5.1.3).
- Giải thích luồng OAuth 2.0 với PKCE và vì sao app mobile không được nhúng client secret (5.1.3).
- Giữ một kết nối WebSocket có heartbeat và reconnect với exponential backoff kèm jitter, đồng bộ lại dữ liệu sau khi nối lại (5.1.4).
- Giải thích normalized cache của client GraphQL và vì sao một mutation có thể tự cập nhật màn hình khác (5.1.4).

## Học tiếp

Session 06 đưa dữ liệu đã tải vào lưu trữ cục bộ: [6.1.1 SharedPreferences and Secure Storage](../session_06/storage/preferences_secure_storage.md) cho tuỳ chọn và token, [6.1.2 SQLite, Drift and Hive](../session_06/storage/sqlite_drift_hive.md) cho cache offline, [6.1.3 File System and Path Provider](../session_06/storage/files_path_provider.md) cho file tải về. Firebase như một backend thay cho REST tự viết ở [7.1.1 Firebase Setup and Authentication](../session_07/firebase/firebase_auth_setup.md). Điều hướng theo trạng thái đăng nhập ở [8.1.1 GoRouter and Navigator 2.0](../session_08/navigation/go_router_navigator2.md); tầng service, repository và DI được hệ thống hoá ở [8.2.1 App Architecture and Layers](../session_08/architecture/app_architecture_layers.md) và [8.2.2 Dependency Injection](../session_08/architecture/dependency_injection.md); test service bằng mock ở [11.1.1 Unit Testing and Mocking](../session_11/testing/unit_testing_mocking.md).

## Tham khảo

- [Networking](https://docs.flutter.dev/data-and-backend/networking), docs.flutter.dev (Flutter 3.50): `package:http`, quyền `INTERNET` trên Android, entitlement trên macOS.
- [Networking cookbook](https://docs.flutter.dev/cookbook/networking), docs.flutter.dev: fetch, send, update, delete data, authenticated requests, WebSockets, parse JSON in the background.
- [JSON and serialization](https://docs.flutter.dev/data-and-backend/serialization/json), docs.flutter.dev.
- [Guide to app architecture](https://docs.flutter.dev/app-architecture/guide), docs.flutter.dev: tầng service, repository, ViewModel.
- flutter/samples [compass_app](https://github.com/flutter/samples/tree/main/compass_app): `app/lib/config/dependencies.dart` (`providersRemote`, `providersLocal`), `app/lib/data/services/api/api_client.dart`, `app/lib/data/repositories/user/user_repository_remote.dart`, `server/`.
- flutter/samples [desktop_photo_search](https://github.com/flutter/samples/tree/main/desktop_photo_search): `material/lib/src/unsplash/unsplash.dart`.
- Trang pub.dev (truy cập 2026-11-29): [http](https://pub.dev/packages/http) 1.6.0 (dart.dev), [dio](https://pub.dev/packages/dio) 5.11.1 (flutter.cn), [web_socket_channel](https://pub.dev/packages/web_socket_channel) 3.0.3 (tools.dart.dev), [json_serializable](https://pub.dev/packages/json_serializable) 6.15.2, [freezed](https://pub.dev/packages/freezed) 4.0.3, [build_runner](https://pub.dev/packages/build_runner) 2.17.1, [retrofit](https://pub.dev/packages/retrofit) 4.10.0, [connectivity_plus](https://pub.dev/packages/connectivity_plus) 7.3.2.
