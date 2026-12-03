---
id: flutter.networking.http_rest_dio
title: REST APIs with http and Dio
summary: Gọi REST API trong Flutter là chuyển một lời gọi Dart thành HTTP request đi qua ba tầng (lời gọi API của app, pipeline của client, adapter gửi lên mạng) rồi chuyển response ngược lại thành giá trị hoặc lỗi có kiểu. Package http cho hợp đồng tối giản Client.send làm nền; Dio thêm cấu hình chung, chuỗi interceptor, CancelToken và tiến độ upload/download cho app production. Bài đi từ dart:io HttpClient của compass_app sang http rồi Dio, kèm phân loại lỗi về Result, test bằng MockClient và cấu hình platform.
status: published
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 32 phút
tags: [flutter, session-05, networking, rest, http, dio, interceptor, cancel-token, mock-client, error-handling]
prerequisites: [flutter.async.futures_async_await, flutter.dart.classes_mixins_sealed, flutter.state.changenotifier_valuenotifier]
related: [flutter.session05.overview, flutter.networking.json_serialization_codegen, flutter.networking.authentication_tokens, flutter.networking.websockets_graphql, flutter.async.isolates, flutter.dart.control_flow_patterns]
learning_outcomes:
  - Giải thích được một request đi qua ba tầng (lời gọi API của app, pipeline của client, adapter gửi lên mạng) trong dart:io HttpClient, package http và Dio, và vì sao app nên giữ một client sống lâu thay vì tạo mới mỗi request.
  - Triển khai được ApiClient bằng package http trả về Result - gửi GET, POST, PUT, DELETE với body JSON, đặt timeout huỷ thật bằng AbortableRequest, phân loại lỗi mạng, lỗi status và lỗi parse, và test bằng MockClient.
  - Giải thích được cách Dio dựng chuỗi interceptor (onRequest, onResponse, onError chạy theo thứ tự thêm vào) và tác dụng của handler.next, handler.resolve, handler.reject; triển khai được interceptor gắn header, log và retry có giới hạn.
  - Áp dụng được CancelToken, FormData và callback tiến độ của Dio cho tìm kiếm huỷ request cũ, upload và download file.
  - Nhận diện được các lỗi cấu hình và sử dụng thường gặp - thiếu quyền INTERNET ở bản release, body Map bị gửi dạng form, giải mã sai charset, retry request không idempotent, interceptor không gọi handler.
knowledge_gap: >
  Thiếu kiến thức này, lập trình viên gọi http.get rải rác trong widget, không phân biệt được mất mạng với server trả 500 hay
  JSON sai dạng, nên màn hình chỉ có một thông báo "Có lỗi xảy ra" cho mọi trường hợp. App chạy tốt khi debug nhưng bản
  release trên Android không gọi được mạng vì thiếu quyền INTERNET; ô tìm kiếm hiện kết quả của từ khoá cũ vì request trước
  về sau; interceptor retry gửi lại một POST hai lần; request treo mãi vì một interceptor quên gọi handler. Khi chuyển từ
  Retrofit và OkHttp, họ mang theo giả định "response đi ngược chuỗi interceptor" vốn không đúng với Dio.
---

# REST APIs with http and Dio

## Vấn đề cần giải quyết

Gần như mọi app đọc và ghi dữ liệu qua REST API. Viết một lời gọi HTTP chạy được thì dễ; viết **tầng mạng** cho cả app thì khó. Đoạn code dưới đây chạy đúng lần đầu, nhưng chứa gần đủ vấn đề của bài:

```dart
// Gọi API thẳng trong State: chạy được, nhưng không dùng được ở production.
Future<void> _loadProfile() async {
  final response = await http.get(Uri.parse('https://api.example.com/user')); // mỗi lần gọi một client mới
  final user = User.fromJson(jsonDecode(response.body));                      // 404 hay 500 vẫn parse như 200
  setState(() => _user = user);                                               // mất mạng: exception bay lên UI
}
```

- **Không có ranh giới lỗi**: mất mạng, 500, HTML thay vì JSON đều thành exception không phân loại; UI không biết hiện "Kiểm tra kết nối" hay "Thử lại sau".
- **Không có cấu hình chung**: base URL, `Authorization`, timeout, log lặp ở mỗi lời gọi.
- **Không kiểm soát vòng đời**: không timeout, không huỷ được khi rời màn hình hoặc gõ tiếp từ khoá.
- **Không test được** nếu không dựng server thật.

Cần một **lớp client** sống lâu, nhận lời gọi kiểu Dart (`getUser()`), áp cấu hình chung, rồi trả giá trị hoặc lỗi **đã phân loại**, để repository và ViewModel ở [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md) chỉ làm việc với `Result`. Bài dựng lớp đó bằng `http`, rồi nâng lên Dio cho production.

## Sau khi học xong

- Giải thích được một request đi qua ba tầng (lời gọi API của app, pipeline của client, adapter gửi lên mạng) trong dart:io HttpClient, package http và Dio, và vì sao app nên giữ một client sống lâu thay vì tạo mới mỗi request.
- Triển khai được ApiClient bằng package http trả về Result - gửi GET, POST, PUT, DELETE với body JSON, đặt timeout huỷ thật bằng AbortableRequest, phân loại lỗi mạng, lỗi status và lỗi parse, và test bằng MockClient.
- Giải thích được cách Dio dựng chuỗi interceptor (onRequest, onResponse, onError chạy theo thứ tự thêm vào) và tác dụng của handler.next, handler.resolve, handler.reject; triển khai được interceptor gắn header, log và retry có giới hạn.
- Áp dụng được CancelToken, FormData và callback tiến độ của Dio cho tìm kiếm huỷ request cũ, upload và download file.
- Nhận diện được các lỗi cấu hình và sử dụng thường gặp - thiếu quyền INTERNET ở bản release, body Map bị gửi dạng form, giải mã sai charset, retry request không idempotent, interceptor không gọi handler.

## REST APIs with http and Dio là gì?

Gọi REST API trong Flutter là **chuyển một lời gọi Dart thành HTTP request rồi chuyển response ngược lại thành giá trị hoặc lỗi có kiểu**; `http` cung cấp hợp đồng tối giản cho việc đó (`Client.send(BaseRequest)` trả về `StreamedResponse`), còn Dio bọc cùng việc đó trong một pipeline có cấu hình chung và chuỗi **interceptor** (bộ chặn: đoạn code chạy trước khi request đi và sau khi response hoặc lỗi về).

**Mental model: đường ống ba tầng.**

1. **Lời gọi API của app**: `ApiClient.getDestinations()` biết endpoint, model, và trả `Result`.
2. **Pipeline của client**: áp thứ chung cho mọi request (base URL, header, timeout, log, retry); với `http` là các `Client` bọc nhau, với Dio là `BaseOptions` cộng chuỗi interceptor.
3. **Adapter gửi lên mạng**: mở socket và nói HTTP; mặc định `dart:io HttpClient` (mobile, desktop) hoặc Fetch API (web), thay được bằng stack native (Cronet, `NSURLSession`).

dart:io, `http` và Dio đều có đủ ba tầng; khác nhau ở chỗ tầng 2 dày hay mỏng, và bạn phải tự viết bao nhiêu ở tầng 1.

```mermaid
flowchart LR
    A["(1) Lời gọi API của app<br/>ApiClient.getUser()"] --> B["(2) Pipeline của client<br/>http: Client bọc Client<br/>Dio: BaseOptions + interceptors"]
    B --> C["(3) Adapter<br/>dart:io HttpClient / Fetch / Cronet / NSURLSession"]
    C --> S[("REST API")]
    S --> C
    C --> B
    B --> A
```

## Cách hoạt động

### 1. dart:io HttpClient: tầng thấp nhất mà compass_app dùng

`dart:io` có sẵn `HttpClient`, không cần package: mở request, ghi header và body, `close()` request để nhận `HttpClientResponse`, rồi tự đọc body như một `Stream<List<int>>` ([1.3.2 Streams](../../session_01/async/streams.md)). `HttpClient` giữ một **connection pool** (nhóm kết nối TCP/TLS dùng lại cho cùng host); tạo client mới cho mỗi request nghĩa là bắt tay TCP và TLS lại từ đầu. `dart:io` không chạy trên web, nên tài liệu Flutter khuyên tránh gọi HTTP thẳng bằng nó.

#### Ví dụ: compass_app tải danh sách điểm đến bằng dart:io

**Bài toán:** `compass_app` (app mẫu lên lịch trình du lịch của Flutter team) có server Dart riêng; `ApiClient` gọi `GET /destination` và trả `Result<List<Destination>>`, với tầng 2 gần như trống.

**Luồng chạy:**

1. Tạo một `HttpClient` mới từ `_clientFactory`.
2. Mở request `GET host:port/destination`.
3. Gắn header `Authorization` nếu đã đăng nhập.
4. `request.close()` gửi request và chờ response.
5. Status 200: đọc stream byte, giải mã UTF-8, `jsonDecode`, map sang `Destination`.
6. Status khác 200: trả `Result.error`. Mọi `Exception` (mất mạng, JSON hỏng) cũng thành `Result.error`.
7. `finally` đóng client.

```mermaid
sequenceDiagram
    participant Repo as DestinationRepository
    participant Api as ApiClient
    participant IO as dart:io HttpClient
    participant S as compass server
    Repo->>Api: getDestinations()
    Api->>IO: (1) _clientFactory()
    Api->>IO: (2) get(host, port, '/destination')
    Api->>IO: (3) headers.add(authorization)
    IO->>S: (4) request.close() gửi GET
    S-->>IO: 200 + JSON
    IO-->>Api: (5) transform(utf8.decoder).join() rồi jsonDecode
    Api-->>Repo: Result.ok(destinations) hoặc (6) Result.error
    Api->>IO: (7) client.close()
```

**Code:**

```dart
// compass_app/app/lib/data/services/api/api_client.dart (trích, thêm comment (n))
Future<Result<List<Destination>>> getDestinations() async {
  final client = _clientFactory();                                     // (1)
  try {
    final request = await client.get(_host, _port, '/destination');    // (2)
    await _authHeader(request.headers);                                // (3)
    final response = await request.close();                            // (4)
    if (response.statusCode == 200) {
      final stringData = await response.transform(utf8.decoder).join(); // (5)
      final json = jsonDecode(stringData) as List<dynamic>;
      return Result.ok(
        json.map((element) => Destination.fromJson(element)).toList(),
      );
    } else {
      return const Result.error(HttpException("Invalid response"));    // (6)
    }
  } on Exception catch (error) {
    return Result.error(error);                                        // (6)
  } finally {
    client.close();                                                    // (7)
  }
}
```

Nguồn: [flutter/samples `compass_app/app/lib/data/services/api/api_client.dart`](https://github.com/flutter/samples/blob/main/compass_app/app/lib/data/services/api/api_client.dart); chỉ thêm comment đánh số.

**Kết quả:** chạy đúng với server của sample và test được nhờ nhận `HttpClient Function()` qua constructor (`testing/mocks.dart` mock bốn class `dart:io` bằng `mocktail`). Nhưng mỗi method lặp cùng 15 dòng, mỗi request tạo và đóng một `HttpClient` nên không dùng lại kết nối, không có timeout, status lỗi nào cũng là `"Invalid response"`, và không build được cho web.

### 2. Package http: Client, Response và vòng đời client

[`package:http`](https://pub.dev/packages/http) (publisher `dart.dev`, bản 1.6.0) là lựa chọn tài liệu Flutter giới thiệu đầu tiên, chạy trên mọi platform kể cả web. Thiết kế xoay quanh một interface:

- `Client` khai báo `get`, `post`, `put`, `patch`, `delete`, `head`, `read`, `readBytes`, và hai method nền `send(BaseRequest)`, `close()`.
- `BaseClient` cài mọi method tiện ích bằng cách dựng một `Request` rồi gọi `send`; client mới chỉ cần viết `send`, điểm mở rộng duy nhất của `http`.
- `Client()` là factory: mobile và desktop trả `IOClient` (bọc `dart:io HttpClient`), web trả `BrowserClient` (Fetch API từ 1.3.0), nên `ApiClient` không import `dart:io` và build được cho web.
- `Response` có `statusCode`, `headers` (tên viết thường), `bodyBytes` (byte thô) và `body` (chuỗi giải mã theo `charset` trong `content-type`).

**Vòng đời client.** Hàm top-level `http.get(...)` tạo một `Client()` mới và đóng trong `finally` ở mỗi lần gọi (`_withClient` trong `lib/http.dart`), nên không dùng lại kết nối. Nên giữ một `Client` cho nhiều request tới cùng server và `close()` khi object sở hữu nó bị huỷ (ví dụ `Provider(dispose: ...)`); gọi client đã đóng ném `ClientException: HTTP request failed. Client is already closed.`

Status thành công hay gặp: `get` 200, `post` 201 (tạo mới), `delete` 204. **Idempotent** (gọi nhiều lần cho cùng kết quả như một lần) quyết định retry ở phần 7: theo RFC 9110, `GET`, `HEAD`, `PUT`, `DELETE` là idempotent; `POST`, `PATCH` thì không.

#### Ví dụ: chuyển ApiClient của compass_app sang package http

**Bài toán:** giữ chữ ký `Future<Result<...>>` để repository không đổi, nhưng dùng một `http.Client` sống lâu, bỏ `dart:io`, tách lỗi status khỏi lỗi mạng.

**Luồng chạy:**

1. `ApiClient` nhận `baseUrl` và `http.Client` qua constructor (mặc định `http.Client()`).
2. Mỗi request ghép đường dẫn vào `baseUrl`, gắn header chung.
3. Status khác mong đợi thì trả `HttpStatusException`.
4. Giải mã `bodyBytes` bằng UTF-8, `jsonDecode`, map sang model.
5. `close()` đóng client.

**Code:**

```dart
// lib/data/services/api/api_client.dart (phiên bản dùng package:http)
import 'dart:convert';

import 'package:http/http.dart' as http;

import '../../../domain/models/destination/destination.dart';
import '../../../utils/result.dart';
import 'model/user/user_api_model.dart';

typedef AuthHeaderProvider = String? Function();

final class HttpStatusException implements Exception {
  const HttpStatusException(this.statusCode);
  final int statusCode;
  @override
  String toString() => 'HttpStatusException($statusCode)';
}

class ApiClient {
  ApiClient({required Uri baseUrl, http.Client? client})          // (1)
    : _baseUrl = baseUrl,
      _client = client ?? http.Client();

  final Uri _baseUrl;
  final http.Client _client;
  AuthHeaderProvider? authHeaderProvider;

  Map<String, String> get _headers => {                           // (2)
    'accept': 'application/json',
    if (authHeaderProvider?.call() case final auth?) 'authorization': auth,
  };

  Future<Result<List<Destination>>> getDestinations() async {
    try {
      final response = await _client.get(
        _baseUrl.resolve('/destination'),                          // (2)
        headers: _headers,
      );
      if (response.statusCode != 200) {
        return Result.error(HttpStatusException(response.statusCode)); // (3)
      }
      final json = jsonDecode(utf8.decode(response.bodyBytes)) as List<dynamic>; // (4)
      return Result.ok(
        json.map((e) => Destination.fromJson(e as Map<String, Object?>)).toList(),
      );
    } on Exception catch (error) {
      return Result.error(error);
    }
  }

  Future<Result<UserApiModel>> getUser() async {
    try {
      final response = await _client.get(_baseUrl.resolve('/user'), headers: _headers);
      if (response.statusCode != 200) {
        return Result.error(HttpStatusException(response.statusCode));
      }
      final json = jsonDecode(utf8.decode(response.bodyBytes)) as Map<String, Object?>;
      return Result.ok(UserApiModel.fromJson(json));
    } on Exception catch (error) {
      return Result.error(error);
    }
  }

  void close() => _client.close();                                 // (5)
}
```

Chuyển thể từ `compass_app/app/lib/data/services/api/api_client.dart`; phần thêm: dùng `package:http`, `baseUrl` kiểu `Uri`, `HttpStatusException`, `close()`. Model `Destination`, `UserApiModel` giữ nguyên (freezed + json_serializable, học ở [5.1.2 JSON Serialization and Codegen](json_serialization_codegen.md)).

**Kết quả:** `DestinationRepositoryRemote` không sửa dòng nào; kết nối được dùng lại vì `IOClient` giữ một `HttpClient` duy nhất; build được cho web (nếu server cho phép CORS, phần 10). Code lặp và timeout để phần 4.

### 3. Gửi body JSON: header, encoding và bẫy body Map

Với `post`, `put`, `patch`, `delete`, tham số `body` nhận ba kiểu, và `BaseClient._sendUnstreamed` xử lý mỗi kiểu khác nhau:

- `String`: gán vào `request.body`, mã hoá theo `encoding` (mặc định UTF-8). Đây là cách gửi JSON: `body: jsonEncode(data)` kèm header `content-type: application/json`.
- `List<int>`: gửi nguyên byte.
- `Map`: gán vào `request.bodyFields`, tức **form-urlencoded** (`email=a%40b.com&password=...`) và tự đặt `content-type: application/x-www-form-urlencoded`. Nếu header đã đặt `content-type` khác (vd `application/json`), setter `bodyFields` ném `StateError: Cannot set the body fields of a Request with content-type "application/json"` ngay ở client. Map phải là `Map<String, String>`; giá trị số gây lỗi cast lúc chạy.

Chiều về, `Response.body` giải mã theo `charset` trong `content-type`. Từ 1.4.0, `application/json` không có charset được giải mã UTF-8; kiểu khác không có charset vẫn rơi về **latin1**, nên `text/plain` tiếng Việt không kèm charset ra chữ vỡ. Giải mã `bodyBytes` bằng `utf8.decode` (hoặc `json.fuse(utf8).decode(bodyBytes)` như client Unsplash trong sample `desktop_photo_search`) bỏ hẳn sự phụ thuộc vào header đó.

#### Ví dụ: đăng nhập gửi email và mật khẩu dạng JSON

**Bài toán:** form đăng nhập của sample `form_app` gửi `POST /signin` với body JSON. Bản đúng và bản sai chỉ khác kiểu của `body`.

**Code:**

```dart
// form_app/lib/src/sign_in_http.dart (trích)
var result = await widget.httpClient!.post(
  Uri.parse('https://example.com/signin'),
  body: json.encode(formData.toJson()),               // String → gửi đúng JSON
  headers: {'content-type': 'application/json'},
);

_showDialog(switch (result.statusCode) {
  200 => 'Successfully signed in.',
  401 => 'Unable to sign in.',
  _ => 'Something went wrong. Please try again.',
});
```

```dart
// Sai: truyền Map, http gửi form-urlencoded; server chờ JSON trả 400 hoặc 415.
await client.post(
  Uri.parse('https://example.com/signin'),
  body: {'email': email, 'password': password},
);
// Thêm headers: {'content-type': 'application/json'} cũng không "sửa" được:
// http ném StateError trước khi gửi vì content-type không phải form.
```

Nguồn: [flutter/samples `form_app/lib/src/sign_in_http.dart`](https://github.com/flutter/samples/blob/main/form_app/lib/src/sign_in_http.dart); đoạn "Sai" là phần thêm để đối chiếu.

**Kết quả:** bản đúng gửi `{"email":"...","password":"..."}`, bản sai gửi `email=...&password=...`. Sample còn cho thấy `http` **không ném exception khi status là 401**: status lỗi chỉ là giá trị trong `Response`, code phải tự xét. Chỉ `read()` và `readBytes()` ném `ClientException` khi status từ 400 trở lên.

### 4. Lỗi và timeout: phân loại rồi map sang Result

Một request có thể hỏng ở ba chỗ khác nhau, và UI cần phản ứng khác nhau với từng chỗ:

| Loại lỗi | Ví dụ | `http` báo thế nào | UI nên làm gì |
|---|---|---|---|
| **Transport** (không có response) | Mất mạng, DNS lỗi, TLS lỗi, server không chạy | Ném `ClientException`; trên `IOClient`, lỗi socket là một class vừa là `ClientException` vừa là `SocketException` | "Kiểm tra kết nối", cho thử lại |
| **Status** (có response, nhưng không thành công) | 400, 401, 404, 409, 500, 503 | Không ném gì; `statusCode` mang giá trị đó | Tuỳ status: 401 đăng nhập lại (5.1.3), 404 "không tìm thấy", 5xx "thử lại sau" |
| **Parse** (response 2xx nhưng sai dạng) | Server trả HTML của proxy, thiếu field | `FormatException` từ `jsonDecode`, hoặc lỗi từ `fromJson` | Báo lỗi và gửi log; thử lại thường vô ích |

Bắt `on ClientException` thay vì `on SocketException`: `ClientException` có trên mọi platform, còn `SocketException` chỉ có trong `dart:io` (trên web không tồn tại).

**Timeout.** `http` không có tham số timeout. `.timeout(...)` trên `Future` ([1.3.1 Futures and Async/Await](../../session_01/async/futures_async_await.md)) chỉ **ngừng chờ**: request vẫn chạy và chiếm kết nối. Từ 1.5.0 có `AbortableRequest` với `abortTrigger` là một `Future`; khi nó hoàn thành, `IOClient`, `BrowserClient` và `RetryClient` **huỷ thật** request, `send` (hoặc stream body nếu đang đọc dở) ném `RequestAbortedException` (lớp con của `ClientException`). Huỷ phải đi qua `client.send(request)`; `get`, `post` chưa nhận `abortTrigger`. `MockClient` không hỗ trợ huỷ.

Phân loại xong, gom vào một kiểu lỗi sealed ([1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md)) để `switch` ở ViewModel được kiểm tra đủ trường hợp.

#### Ví dụ: một hàm _send cho mọi request của ApiClient

**Bài toán:** bỏ try/catch lặp; mọi request có timeout huỷ thật; mọi lỗi về một trong bốn kiểu: mạng, timeout, status, dữ liệu sai.

**Luồng chạy:**

1. Hẹn giờ: hết `_timeout` thì hoàn thành `abortTrigger`.
2. Dựng `AbortableRequest`, gắn header chung; có body thì `jsonEncode` và đặt `content-type`.
3. `client.send` rồi `Response.fromStream` đọc hết body.
4. Status không nằm trong tập mong đợi → `HttpStatusException`.
5. Giải mã UTF-8 và JSON, gọi hàm `decode` của từng endpoint; hỏng ở đây → `InvalidResponseException`.
6. `RequestAbortedException` → `ApiTimeoutException`; `ClientException` khác → `NetworkException`.
7. `finally` huỷ timer.

```mermaid
flowchart TD
    A["(1) Timer(_timeout) hoàn thành abortTrigger"] --> B["(2) AbortableRequest + header + jsonEncode(body)"]
    B --> C{"(3) client.send + Response.fromStream"}
    C -->|"RequestAbortedException"| T["(6) ApiTimeoutException"]
    C -->|"ClientException khác"| N["(6) NetworkException"]
    C -->|có response| D{"(4) status thuộc expected?"}
    D -->|không| H["HttpStatusException(status)"]
    D -->|có| E{"(5) utf8 + jsonDecode + decode()"}
    E -->|lỗi| I["InvalidResponseException"]
    E -->|ok| OK["Result.ok(model)"]
    T & N & H & I --> ERR["Result.error(ApiException)"]
```

**Code:**

```dart
// lib/data/services/api/api_exception.dart
sealed class ApiException implements Exception {
  const ApiException();
}

final class NetworkException extends ApiException {
  const NetworkException(this.cause);
  final Object cause;
}

final class ApiTimeoutException extends ApiException {
  const ApiTimeoutException();
}

final class HttpStatusException extends ApiException {
  const HttpStatusException(this.statusCode);
  final int statusCode;
}

final class InvalidResponseException extends ApiException {
  const InvalidResponseException(this.cause);
  final Object cause;
}
```

```dart
// lib/data/services/api/api_client.dart (phần _send, thay cho try/catch ở từng method)
import 'dart:async';
import 'dart:convert';

import 'package:http/http.dart' as http;

class ApiClient {
  // ... constructor, _baseUrl, _client, _headers như phần 2
  static const _timeout = Duration(seconds: 10);

  Future<Result<T>> _send<T>(
    String method,
    String path, {
    Object? jsonBody,
    Set<int> expected = const {200},
    required T Function(Object? json) decode,
  }) async {
    final abort = Completer<void>();
    final timer = Timer(_timeout, abort.complete);                         // (1)
    final request = http.AbortableRequest(
      method,
      _baseUrl.resolve(path),
      abortTrigger: abort.future,
    )..headers.addAll(_headers);                                           // (2)
    if (jsonBody != null) {
      request.headers['content-type'] = 'application/json';
      request.body = jsonEncode(jsonBody);
    }
    try {
      final response = await http.Response.fromStream(
        await _client.send(request),                                       // (3)
      );
      if (!expected.contains(response.statusCode)) {
        return Result.error(HttpStatusException(response.statusCode));     // (4)
      }
      try {
        final json = response.bodyBytes.isEmpty
            ? null
            : jsonDecode(utf8.decode(response.bodyBytes));
        return Result.ok(decode(json));                                    // (5)
      } catch (error) {
        // Ranh giới parse: cả FormatException lẫn lỗi cast trong fromJson.
        return Result.error(InvalidResponseException(error));              // (5)
      }
    } on http.RequestAbortedException {
      return const Result.error(ApiTimeoutException());                    // (6)
    } on http.ClientException catch (error) {
      return Result.error(NetworkException(error));                        // (6)
    } finally {
      timer.cancel();                                                      // (7)
    }
  }

  Future<Result<List<Destination>>> getDestinations() => _send(
    'GET',
    '/destination',
    decode: (json) => [
      for (final e in json as List<dynamic>) Destination.fromJson(e as Map<String, Object?>),
    ],
  );

  Future<Result<UserApiModel>> getUser() => _send(
    'GET',
    '/user',
    decode: (json) => UserApiModel.fromJson(json as Map<String, Object?>),
  );

  Future<Result<void>> deleteBooking(int id) =>
      _send('DELETE', '/booking/$id', expected: const {204}, decode: (_) {});
}
```

Chuyển thể từ `compass_app/app/lib/data/services/api/api_client.dart` (các endpoint `/destination`, `/user`, `DELETE /booking/:id` trả 204); phần thêm: `_send`, `ApiException`, timeout bằng `AbortableRequest`. Cách bọc lỗi vào `Result` theo [hướng dẫn kiến trúc của Flutter](https://docs.flutter.dev/app-architecture/design-patterns/result).

`HttpStatusException` của phần 2 giờ là một nhánh của `ApiException`. `catch (error)` trần ở bước 5 là chủ ý: model json_serializable ép kiểu bằng `as`, JSON thiếu field ném `TypeError` (một `Error`, không phải `Exception`) mà `on Exception` như compass_app để lọt; khoanh nó trong đúng đoạn parse.

**Kết quả:** ViewModel nhận `HttpStatusException(404)` và `NetworkException` như hai nhánh riêng của một `switch` đủ bốn nhánh. Tắt server: nhận `NetworkException` gần như ngay. Server ngủ 30 giây: sau 10 giây nhận `ApiTimeoutException` và kết nối bị đóng thật.

### 5. Test bằng MockClient

Vì `ApiClient` nhận `http.Client` qua constructor, test chỉ cần truyền client giả. `package:http/testing.dart` có `MockClient`: một `BaseClient` mà `send` gọi handler của bạn với `Request` đã đọc hết body và trả `Response` bạn tạo, không socket, không server. Handler có thể `throw http.ClientException(...)` để giả mất mạng; `MockClient.streaming` cho response dạng stream; `MockClient.pngResponse()` (1.2.0+) trả ảnh PNG 1×1 cho test widget ảnh mạng.

#### Ví dụ: test ApiClient với ba tình huống server

**Bài toán:** kiểm chứng `_send` phân loại đúng 200 hợp lệ, 500 và mất kết nối, dựng mock như `form_app/lib/src/http/mock_client.dart` (trả 200 hoặc 401 tuỳ email, mật khẩu trong body).

**Code:**

```dart
// test/data/services/api/api_client_test.dart
import 'dart:convert';

import 'package:compass_app/data/services/api/api_client.dart';
import 'package:compass_app/data/services/api/api_exception.dart';
import 'package:compass_app/domain/models/destination/destination.dart';
import 'package:compass_app/utils/result.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:http/http.dart' as http;
import 'package:http/testing.dart';

void main() {
  final baseUrl = Uri.parse('http://localhost:8080');
  const alaska = {
    'ref': 'alaska', 'name': 'Alaska', 'country': 'United States',
    'continent': 'North America', 'knownFor': 'Wildlife and glaciers',
    'tags': ['Mountain', 'Wildlife watching'],
    'imageUrl': 'https://example.com/alaska.jpg',
  };

  test('200 với JSON hợp lệ thì trả Ok và gửi đúng header', () async {
    final client = MockClient((request) async {
      expect(request.method, 'GET');
      expect(request.url.path, '/destination');
      expect(request.headers['authorization'], 'Bearer test-token');
      return http.Response(jsonEncode([alaska]), 200,
          headers: {'content-type': 'application/json'});
    });
    final api = ApiClient(baseUrl: baseUrl, client: client)
      ..authHeaderProvider = () => 'Bearer test-token';

    final result = await api.getDestinations();

    expect(result, isA<Ok<List<Destination>>>());
    expect((result as Ok<List<Destination>>).value.single.name, 'Alaska');
  });

  test('500 thì trả HttpStatusException', () async {
    final api = ApiClient(
      baseUrl: baseUrl,
      client: MockClient((_) async => http.Response('oops', 500)),
    );
    final result = await api.getDestinations();
    expect(
      (result as Error<List<Destination>>).error,
      isA<HttpStatusException>().having((e) => e.statusCode, 'statusCode', 500),
    );
  });

  test('mất kết nối thì trả NetworkException', () async {
    final api = ApiClient(
      baseUrl: baseUrl,
      client: MockClient((_) async => throw http.ClientException('Connection refused')),
    );
    final result = await api.getDestinations();
    expect((result as Error<List<Destination>>).error, isA<NetworkException>());
  });
}
```

Chuyển thể từ cách dùng `MockClient` trong `form_app/lib/src/http/mock_client.dart`; dữ liệu `alaska` lấy từ ví dụ trong model `Destination` của compass_app.

**Kết quả:** ba test chạy trong vài mili giây, không cần mạng. So với mock bốn class `dart:io` bằng `mocktail` như compass_app, `MockClient` gọn hơn hẳn: lý do chọn `http` ngay cả khi không cần web. Tổ chức test đầy đủ thuộc [11.1.1 Unit Testing and Mocking](../../session_11/testing/unit_testing_mocking.md).

### 6. Dio: cùng ba tầng, tầng giữa dày hơn

[Dio](https://pub.dev/packages/dio) (publisher `flutter.cn`, bản 5.11.1) giữ mô hình ba tầng nhưng đưa vào tầng 2 những thứ `http` bắt bạn tự viết:

- **`BaseOptions`**: cấu hình chung của một instance `Dio` (`baseUrl`, `headers`, `queryParameters`, `responseType`, `validateStatus`, timeout); mỗi request ghi đè bằng `Options`. Hai lớp gộp thành `RequestOptions`, object đi suốt pipeline, có `extra` (một `Map` để interceptor gửi dữ liệu cho nhau).
- **Ba timeout** kiểu `Duration` (từ 5.0.0; `null` hoặc `Duration.zero` là không giới hạn), huỷ thật request: `connectTimeout` (mở kết nối), `sendTimeout` (gửi body), `receiveTimeout` (khoảng giữa hai lần nhận dữ liệu, **không** phải tổng thời gian tải).
- **`validateStatus`**: mặc định chỉ 200–299 thành công; khác `http`, status ngoài khoảng đó **ném** `DioException` với `type == badResponse`, kèm `response`.
- **`Response<T>.data` đã giải mã**: `responseType: json` (mặc định) thì Dio tự `jsonDecode`. `Dio` mặc định dùng `FusedTransformer(contentLengthIsolateThreshold: 50 * 1024)` (từ 5.5.0): `content-length` trên 50 KB thì giải mã trên isolate khác ([1.3.3 Isolates](../../session_01/async/isolates.md)).
- **`DioExceptionType`**: `connectionTimeout`, `sendTimeout`, `receiveTimeout`, `badCertificate`, `badResponse`, `cancel`, `connectionError`, `unknown`, `transformTimeout` (5.10.0).
- **Adapter**: `IOHttpClientAdapter` (mobile, desktop; bọc `dart:io HttpClient`), web ở package `dio_web_adapter` (tách từ 5.5.0), `native_dio_adapter` cho Cronet (Android) và `NSURLSession` (iOS, macOS).

`DioException` chỉ nên sống trong `ApiClient`; repository và ViewModel chỉ thấy `ApiException` qua `Result`, nên đổi `http` sang Dio không lan ra ngoài.

#### Ví dụ: map DioException sang ApiException

**Bài toán:** giữ hợp đồng `Result` với `ApiException` khi đổi tầng dưới sang Dio.

**Code:**

```dart
// lib/data/services/api/dio_errors.dart
import 'package:dio/dio.dart';

import 'api_exception.dart';

ApiException toApiException(DioException e) => switch (e.type) {
  DioExceptionType.connectionTimeout ||
  DioExceptionType.sendTimeout ||
  DioExceptionType.receiveTimeout => const ApiTimeoutException(),
  DioExceptionType.badResponse => HttpStatusException(e.response?.statusCode ?? -1),
  DioExceptionType.connectionError ||
  DioExceptionType.badCertificate => NetworkException(e),
  DioExceptionType.transformTimeout => InvalidResponseException(e),
  DioExceptionType.cancel => RequestCancelledException(e),
  DioExceptionType.unknown => e.error is FormatException
      ? InvalidResponseException(e)
      : NetworkException(e),
};
```

`RequestCancelledException` là kiểu thứ năm (`final class RequestCancelledException extends ApiException`, cùng dạng `NetworkException`), thêm vào `api_exception.dart` cho `CancelToken` ở phần 8. Vì `switch` trên enum không có nhánh `_`, lần nâng Dio nào thêm giá trị mới (như `transformTimeout`) sẽ báo lỗi biên dịch ngay tại đây.

**Kết quả:** ViewModel và test của nó không đổi; chỉ test `ApiClient` đổi.

### 7. Chuỗi interceptor của Dio

Interceptor là class kế thừa `Interceptor` và override tối đa ba callback:

- `onRequest(RequestOptions options, RequestInterceptorHandler handler)`: trước khi request đi.
- `onResponse(Response response, ResponseInterceptorHandler handler)`: khi có response thành công (qua `validateStatus`).
- `onError(DioException err, ErrorInterceptorHandler handler)`: khi có lỗi ở bất kỳ đâu phía trước.

Mỗi callback **phải gọi đúng một lần** một method của `handler`: gọi lần hai ném `StateError`, không gọi thì request treo (từ 5.10.0, callback async *ném lỗi* trước khi gọi handler được chuyển thành lỗi, nhưng callback *quên* gọi vẫn treo).

| Gọi trong | `next(...)` | `resolve(response)` | `reject(error)` |
|---|---|---|---|
| `onRequest` | Đi tiếp tới interceptor sau, cuối cùng là adapter | Dừng: không gửi mạng, trả `response` cho caller (cache, dữ liệu giả). `resolve(r, true)` cho chạy tiếp các `onResponse` | Dừng: trả lỗi cho caller, **bỏ qua** mọi `onError`. `reject(e, true)` cho chạy các `onError` |
| `onResponse` | Đi tiếp tới `onResponse` sau | Dừng, trả `response` ngay cho caller | Biến thành công thành lỗi; `reject(e, true)` cho chạy các `onError` |
| `onError` | Chuyển lỗi tới `onError` sau; hết chuỗi thì caller nhận lỗi | Cứu lỗi: trả `response` (vd kết quả retry) cho caller | Dừng, trả lỗi cho caller, bỏ qua các `onError` sau |

**Thứ tự chạy**, chỗ người từ OkHttp hay nhầm: `DioMixin.fetch` duyệt **cùng một danh sách** `interceptors` ba lần: `onRequest` của 1, 2, 3, rồi adapter, rồi `onResponse` của 1, 2, 3, rồi `onError` của 1, 2, 3. Cả ba chiều đều theo **thứ tự thêm vào** (FIFO). Ở OkHttp, interceptor lồng nhau nên response đi **ngược** thứ tự. Hệ quả: interceptor log đặt sau interceptor gắn header thấy header đầy đủ ở chiều đi, và cũng là cái thứ hai (không phải cuối cùng) thấy response.

**Luồng chạy** của một `GET /destination` qua ba interceptor `AuthHeaderInterceptor`, `LogInterceptor`, `RetryInterceptor` (thêm theo thứ tự đó):

1. `ApiClient` gọi `dio.get('/destination')`; Dio gộp `BaseOptions` và `Options` thành `RequestOptions`.
2. `AuthHeaderInterceptor.onRequest` gắn `Authorization`, `handler.next(options)`.
3. `LogInterceptor.onRequest` in method, URL, `next` (`RetryInterceptor` không override `onRequest`, mặc định `next`).
4. Adapter gửi request.
5. Server trả 200: `onResponse` chạy theo thứ tự 1, 2, 3, mỗi cái `next`.
6. Caller nhận `Response`.
7. Nếu server trả 503 (hoặc mất kết nối): `DioException` đi qua `onError` theo thứ tự; Auth và Log `next(err)`.
8. `RetryInterceptor.onError` thấy lỗi tạm thời và method idempotent: chờ backoff, tăng bộ đếm trong `options.extra`.
9. `dio.fetch(options)`: request đi lại **toàn bộ chuỗi** từ bước 2.
10. Thành công: `handler.resolve(response)`, caller nhận response như chưa từng lỗi.
11. Hết lượt hoặc lỗi không đáng thử: `handler.next(err)`, caller nhận `DioException`.

```mermaid
sequenceDiagram
    participant Api as ApiClient
    participant Dio as Dio.fetch
    participant Auth as AuthHeaderInterceptor
    participant Log as LogInterceptor
    participant Retry as RetryInterceptor
    participant Net as Adapter + server
    Api->>Dio: (1) dio.get('/destination')
    Dio->>Auth: (2) onRequest, gắn Authorization, next
    Dio->>Log: (3) onRequest, in GET /destination, next
    Dio->>Net: (4) gửi HTTP request
    alt 200 OK
        Net-->>Dio: response
        Dio->>Auth: (5) onResponse next
        Dio->>Log: (5) onResponse next
        Dio->>Retry: (5) onResponse next
        Dio-->>Api: (6) Response
    else 503 hoặc mất kết nối
        Net-->>Dio: DioException
        Dio->>Auth: (7) onError next
        Dio->>Log: (7) onError, in lỗi, next
        Dio->>Retry: (8) onError, kiểm tra và chờ backoff
        Retry->>Dio: (9) dio.fetch(options) chạy lại từ (2)
        alt lần thử thành công
            Retry-->>Api: (10) handler.resolve(response)
        else hết lượt
            Retry-->>Api: (11) handler.next(err) thành DioException
        end
    end
```
<!-- archify: s05-flutter-dio-interceptors | Một request đi qua chuỗi interceptor của Dio -->

#### Ví dụ: interceptor gắn header, log và retry có giới hạn

**Bài toán:** mọi request của compass_app cần `Authorization` khi đã đăng nhập, log khi debug, và thử lại tối đa hai lần khi lỗi mạng tạm thời hoặc 503, **chỉ** với method idempotent. Refresh token thuộc [5.1.3 Authentication and Token Handling](authentication_tokens.md); ở đây chỉ đọc token hiện có.

**Code:**

```dart
// lib/data/services/api/interceptors.dart
import 'package:dio/dio.dart';

typedef AuthHeaderProvider = String? Function();

class AuthHeaderInterceptor extends Interceptor {
  AuthHeaderInterceptor(this._authHeader);
  final AuthHeaderProvider _authHeader;

  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    if (_authHeader() case final header?) {
      options.headers['authorization'] = header;                    // (2)
    }
    handler.next(options);
  }
}

class RetryInterceptor extends Interceptor {
  RetryInterceptor({required Dio dio, this.maxRetries = 2}) : _dio = dio;

  final Dio _dio;
  final int maxRetries;
  static const _attemptKey = 'retry_attempt';
  static const _idempotent = {'GET', 'HEAD', 'PUT', 'DELETE'};

  @override
  Future<void> onError(DioException err, ErrorInterceptorHandler handler) async {
    final options = err.requestOptions;
    final attempt = options.extra[_attemptKey] as int? ?? 0;
    if (attempt >= maxRetries || !_shouldRetry(err)) {
      return handler.next(err);                                      // (11)
    }
    await Future<void>.delayed(Duration(milliseconds: 300 * (1 << attempt))); // (8)
    options.extra[_attemptKey] = attempt + 1;
    try {
      final response = await _dio.fetch<dynamic>(options);          // (9)
      handler.resolve(response);                                     // (10)
    } on DioException catch (e) {
      handler.next(e);                                               // (11)
    }
  }

  bool _shouldRetry(DioException err) {
    if (!_idempotent.contains(err.requestOptions.method.toUpperCase())) return false;
    return switch (err.type) {
      DioExceptionType.connectionTimeout ||
      DioExceptionType.receiveTimeout ||
      DioExceptionType.connectionError => true,
      DioExceptionType.badResponse => err.response?.statusCode == 503,
      _ => false,
    };
  }
}
```

```dart
// lib/data/services/api/api_dio.dart
import 'package:dio/dio.dart';
import 'package:flutter/foundation.dart';

import 'interceptors.dart';

Dio createApiDio({required String baseUrl, required AuthHeaderProvider authHeader}) {
  final dio = Dio(
    BaseOptions(
      baseUrl: baseUrl,                                               // (1)
      connectTimeout: const Duration(seconds: 5),
      receiveTimeout: const Duration(seconds: 10),
      sendTimeout: const Duration(seconds: 10),
      headers: {'accept': 'application/json'},
    ),
  );
  dio.interceptors.addAll([
    AuthHeaderInterceptor(authHeader),                                // (2)
    if (kDebugMode) LogInterceptor(requestHeader: false, responseHeader: false), // (3)
    RetryInterceptor(dio: dio),                                       // (8)
  ]);
  return dio;
}
```

Chuyển thể từ `AuthHeaderProvider` trong `compass_app/app/lib/data/services/api/api_client.dart`; retry theo mẫu "`dio.fetch(err.requestOptions)` rồi `handler.resolve`" trong README của Dio, phần thêm: giới hạn lượt, kiểm tra idempotent, backoff (xem [1.3.1 Futures and Async/Await](../../session_01/async/futures_async_await.md)).

`dio.fetch` ở bước 9 đi lại cả chuỗi, kể cả `RetryInterceptor.onError` của chính nó; bộ đếm trong `extra` đi theo `RequestOptions` nên lần lồng trong tự dừng ở `maxRetries` (tối đa `1 + maxRetries` lần gửi). `LogInterceptor` mặc định in **cả header**, tức in token; `logPrint` mặc định chỉ in trong debug (qua `assert`), nhưng tắt `requestHeader` vẫn đúng khi log bị chuyển sang công cụ khác.

**Kết quả:** server trả 503 hai lần rồi 200: log in ba lượt `GET /destination`, caller nhận 200 sau khoảng 900 ms chờ thêm. `POST /login` gặp 503: không retry, lỗi về ngay.

### 8. CancelToken: huỷ request không còn cần

`CancelToken` bọc một `Completer<DioException>`. Truyền vào request (`cancelToken: token`); `token.cancel(reason)` dừng mọi request dùng token đó, kể cả khi đang ở giữa interceptor async (mỗi callback được bọc bằng `listenCancelForAsyncTask`). Request bị huỷ kết thúc bằng `DioException` có `type == cancel` (`CancelToken.isCancel(e)`). Một token dùng chung được cho nhiều request (example `cancel_request.dart` huỷ ba request bằng một token) nhưng **không dùng lại được** sau khi huỷ. Với `http`, vai trò tương đương là `abortTrigger` ở phần 4.

#### Ví dụ: ô tìm ảnh Unsplash huỷ request của từ khoá cũ

**Bài toán:** gõ "mount" rồi "mountain"; request "mount" có thể về **sau** và ghi đè kết quả. Lấy từ client Unsplash của sample `desktop_photo_search` (`/search/photos`, header `Accept-Version` và `Authorization: Client-ID`).

**Luồng chạy:**

1. Mỗi lần tìm, huỷ token của lượt trước (nếu còn đang chạy).
2. Tạo token mới cho lượt này.
3. Gọi API với token đó.
4. Nhận `Result`: lỗi do huỷ thì bỏ qua lặng lẽ; còn lại cập nhật state.
5. ViewModel bị dispose thì huỷ request đang chạy.

```mermaid
sequenceDiagram
    participant UI as Ô tìm kiếm
    participant VM as PhotoSearchViewModel
    participant Api as UnsplashApi (Dio)
    UI->>VM: search("mount")
    VM->>Api: (2)(3) searchPhotos("mount", tokenA)
    UI->>VM: search("mountain")
    VM->>Api: (1) tokenA.cancel()
    Api-->>VM: (4) Result.error(RequestCancelled) bỏ qua
    VM->>Api: (2)(3) searchPhotos("mountain", tokenB)
    Api-->>VM: (4) Result.ok(ảnh "mountain")
    VM-->>UI: notifyListeners()
    Note over VM,Api: (5) dispose() thì tokenB.cancel()
```

**Code:**

```dart
// lib/data/services/unsplash_api.dart
class UnsplashApi {
  UnsplashApi({required Dio dio}) : _dio = dio; // baseUrl: https://api.unsplash.com/
  final Dio _dio;

  Future<Result<SearchPhotosResponse>> searchPhotos(
    String query, {
    CancelToken? cancelToken,
  }) async {
    try {
      final response = await _dio.get<Map<String, dynamic>>(
        '/search/photos',
        queryParameters: {'query': query},
        cancelToken: cancelToken,                                    // (3)
      );
      return Result.ok(SearchPhotosResponse.fromMap(response.data!));
    } on DioException catch (e) {
      return Result.error(toApiException(e));
    }
  }
}
```

```dart
// lib/ui/search/photo_search_view_model.dart
class PhotoSearchViewModel extends ChangeNotifier {
  PhotoSearchViewModel({required UnsplashApi api}) : _api = api;

  final UnsplashApi _api;
  CancelToken? _inFlight;
  List<Photo> photos = const [];
  ApiException? error;
  bool loading = false;

  Future<void> search(String query) async {
    _inFlight?.cancel('query changed');                              // (1)
    final token = _inFlight = CancelToken();                         // (2)
    loading = true;
    notifyListeners();

    final result = await _api.searchPhotos(query, cancelToken: token); // (3)
    if (token.isCancelled) return;                                   // (4) lượt cũ, bỏ
    loading = false;
    switch (result) {
      case Ok(:final value):
        photos = value.results;
        error = null;
      case Error(:final error):
        this.error = error as ApiException;
    }
    notifyListeners();
  }

  @override
  void dispose() {
    _inFlight?.cancel('disposed');                                   // (5)
    super.dispose();
  }
}
```

Chuyển thể từ `desktop_photo_search/material/lib/src/unsplash/unsplash.dart` (sample dùng `package:http` và model `built_value`); phần thêm: chuyển sang Dio, `CancelToken`, ViewModel. `SearchPhotosResponse.fromMap` là tên minh hoạ cho hàm parse model; cách sinh model thuộc 5.1.2. Header `Authorization: Client-ID ...` gắn bằng interceptor như phần 7.

**Kết quả:** gõ nhanh năm ký tự thì bốn request đầu bị huỷ (tab Network của DevTools cho thấy chúng kết thúc sớm), danh sách luôn khớp từ khoá cuối, và thoát màn hình giữa lúc tìm không còn lỗi "used after being disposed". Thực tế thường thêm debounce 300 ms trước `search`.

### 9. Upload, download và tiến độ

Dio có sẵn ba thứ mà `http` phải tự dựng từ `MultipartRequest` và stream:

- **`FormData`** dựng body `multipart/form-data` từ `Map`, file là `MultipartFile.fromFile(path, filename: ...)` hoặc `fromBytes(...)`; từ 5.9.0 `content-type` của file được đoán từ `filename` bằng `package:mime`. Một `FormData` chỉ gửi được một lần; retry phải `formData.clone()` (5.10.0 sửa `clone()` làm mất `boundaryName`).
- **`onSendProgress(sent, total)`**, **`onReceiveProgress(received, total)`**: `total` là `-1` khi không có `content-length` (thường do gzip); example `download.dart` đặt `accept-encoding: *` để có `total` thật.
- **`dio.download(url, savePath, ...)`** ghi response ra file theo chunk, không giữ cả file trong RAM.

#### Ví dụ: tải ảnh đại diện mới lên hồ sơ người dùng

**Bài toán:** màn sửa hồ sơ upload ảnh lên `POST /user/avatar`, hiện tiến độ, cho huỷ giữa chừng. Widget Material import theo [3.2.1 Material 3 and Cupertino Styling](../../session_03/styling/material_cupertino_styling.md).

**Luồng chạy:**

1. Dựng `FormData` với file ảnh.
2. Gửi `POST` kèm `onSendProgress` và `CancelToken`.
3. Mỗi chunk gửi đi, cập nhật `ValueNotifier<double>` tiến độ.
4. Widget `ValueListenableBuilder` vẽ `LinearProgressIndicator`; nút "Huỷ" gọi `cancel()`.

**Code:**

```dart
// lib/data/services/api/api_client.dart (phần upload, Dio)
Future<Result<UserApiModel>> uploadAvatar(
  String filePath, {
  required void Function(double progress) onProgress,
  CancelToken? cancelToken,
}) async {
  try {
    final form = FormData.fromMap({
      'avatar': await MultipartFile.fromFile(filePath, filename: 'avatar.jpg'), // (1)
    });
    final response = await _dio.post<Map<String, dynamic>>(
      '/user/avatar',
      data: form,
      cancelToken: cancelToken,                                         // (2)
      onSendProgress: (sent, total) {
        if (total > 0) onProgress(sent / total);                        // (3)
      },
    );
    return Result.ok(UserApiModel.fromJson(response.data!));
  } on DioException catch (e) {
    return Result.error(toApiException(e));
  }
}
```

```dart
// lib/ui/profile/avatar_upload_progress.dart
import 'package:material_ui/material_ui.dart';

class AvatarUploadProgress extends StatelessWidget {
  const AvatarUploadProgress({super.key, required this.progress, required this.onCancel});

  final ValueListenable<double> progress;
  final VoidCallback onCancel;

  @override
  Widget build(BuildContext context) {
    return Row(
      children: [
        Expanded(
          child: ValueListenableBuilder<double>(
            valueListenable: progress,
            builder: (context, value, _) => LinearProgressIndicator(value: value), // (4)
          ),
        ),
        TextButton(onPressed: onCancel, child: const Text('Huỷ')),     // (4)
      ],
    );
  }
}
```

Chuyển thể từ example `example_dart/lib/formdata.dart` của Dio (`FormData.fromMap`, `MultipartFile.fromFile`, `onSendProgress`); phần thêm: endpoint hồ sơ, `Result`, widget tiến độ. Endpoint `/user/avatar` không có trong server của compass_app, đây là phần mở rộng minh hoạ.

Download dùng cùng mẫu: `await dio.download(photoUrl, savePath, onReceiveProgress: (r, t) { ... }, cancelToken: token)`, với `savePath` lấy từ thư mục của app (package `path_provider`).

**Kết quả:** ảnh 4 MB thì thanh tiến độ chạy từ 0 tới 1; bấm "Huỷ" thì `uploadAvatar` trả `Result.error(RequestCancelledException)`. Tiến độ đo byte **đã ghi vào socket**, có thể đạt 100% trước khi server xử lý xong; "đang xử lý" nên hiện riêng sau mốc đó.

### 10. Cấu hình platform: quyền, cleartext và CORS

Code mạng giống nhau trên mọi platform, nhưng mỗi platform có cổng riêng phải mở:

- **Android: quyền `INTERNET`.** Template Flutter 3.50 chỉ khai báo `android.permission.INTERNET` trong `src/debug` và `src/profile` (công cụ Flutter cần nó cho hot reload, debugger), **không** có trong `src/main/AndroidManifest.xml`. Debug gọi mạng bình thường, release thì mọi request lỗi kết nối; phải tự thêm vào manifest `main`.
- **macOS: entitlement.** Thêm `com.apple.security.network.client` vào cả `DebugProfile.entitlements` và `Release.entitlements`.
- **HTTP không mã hoá (cleartext).** Hai lớp chặn khác nhau:
  - *Socket của Dart (`dart:io`, tức `IOClient` và `IOHttpClientAdapter`)*: Flutter 3.50 **không chặn** `http://`. `dart:io` hỏi một hook do engine cài (`_getHttpConnectionHookClosure` trong `lib/ui/hooks.dart`); hook chỉ ném `UnsupportedError` khi engine tắt `may_insecurely_connect_to_all_domains`, mà iOS đặt cứng `true` ("Disabled in" issue #72723) còn Android không truyền cờ `--disallow-insecure-connections`. Chính sách chặn của Flutter 2.0 đã bị gỡ (trang breaking change ghi "Reverted in version: 2.2.0 (proposed)" và nói rõ socket do Dart sở hữu không bị áp policy nào).
  - *Stack native*: Android (API 28+, `cleartextTrafficPermitted`) và iOS ATS (App Transport Security) chặn `http://` của `HttpURLConnection`/OkHttp, `NSURLSession`, WebView và mọi plugin native dùng chúng (`cupertino_http`, `native_dio_adapter`, `webview_flutter`, video player…). `network_security_config.xml` hay `NSAppTransportSecurity` chỉ ảnh hưởng lớp này, không ảnh hưởng `dart:io`.

  Vì vậy cùng một URL `http://` có thể chạy qua `IOClient` nhưng hỏng khi đổi sang adapter native. Đừng dựa vào khác biệt đó (engine có thể bật lại chặn, issue #54448): bản release dùng HTTPS; cần gọi server local qua HTTP thì chỉ mở cleartext ở bản debug cho các stack native.
- **Android emulator gọi máy dev**: `localhost` trong emulator là chính emulator; máy dev là `10.0.2.2` (compass_app mặc định `localhost:8080`).
- **Web: CORS** (Cross-Origin Resource Sharing: trình duyệt chỉ cho trang đọc response từ origin khác khi server trả `Access-Control-Allow-Origin` phù hợp). Request đi qua Fetch API nên chịu CORS; không sửa được ở phía Flutter, server phải trả header đúng hoặc gọi qua proxy cùng origin. Triệu chứng: `ClientException` kiểu `Failed to fetch` (bản cũ `XMLHttpRequest error`) trong khi URL chạy tốt trên mobile. Trình duyệt còn tự quản lý cookie và cấm đặt một số header.

#### Ví dụ: khai báo quyền mạng cho bản release

**Code:**

```xml
<!-- android/app/src/main/AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- Required to fetch data from the internet. -->
    <uses-permission android:name="android.permission.INTERNET" />
    <application ...>
    </application>
</manifest>
```

```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- android/app/src/debug/res/xml/network_security_config.xml:
     chỉ bản debug cho stack native (WebView, OkHttp, plugin) gọi http:// -->
<network-security-config>
    <base-config cleartextTrafficPermitted="true" />
</network-security-config>
```

Nguồn: [Networking](https://docs.flutter.dev/data-and-backend/networking), [Fetch data from the internet](https://docs.flutter.dev/cookbook/networking/fetch-data) và [Insecure HTTP connections are disabled by default on iOS and Android](https://docs.flutter.dev/release/breaking-changes/network-policy-ios-android); file `network_security_config.xml` còn cần `android:networkSecurityConfig="@xml/network_security_config"` trên thẻ `<application>` của manifest debug.

**Kết quả:** `flutter run --release` trên thiết bị Android thật gọi được API. Kiểm tra nhanh bằng `aapt dump permissions build/app/outputs/flutter-apk/app-release.apk` (hoặc mở APK trong Android Studio) để thấy `android.permission.INTERNET`.

## Deep Dive: Dio dựng chuỗi interceptor bằng Future như thế nào

Đọc `DioMixin.fetch` (`dio/lib/src/dio_mixin.dart`) giải thích bảng ở phần 7.

**Trạng thái.** Mỗi handler giữ một `Completer<InterceptorState>`; state gồm `data` (`RequestOptions`, `Response` hoặc `DioException`) và `type` thuộc `InterceptorResultType { next, resolve, resolveCallFollowing, reject, rejectCallFollowing }`. `next`, `resolve` hoàn thành completer **thành công**; `reject` và `next` của `ErrorInterceptorHandler` hoàn thành **bằng lỗi**.

**Dựng chuỗi.** Từ `Future(() => InterceptorState(requestOptions))`, `fetch` nối lần lượt: một `then(requestWrapper(onRequest))` cho mỗi interceptor; một `then` gọi adapter (`_dispatchRequest`, thành công thì `resolve(response, true)`, lỗi thì `reject(e, true)`); một `then(responseWrapper(onResponse))` cho mỗi interceptor; một `catchError(errorWrapper(onError))` cho mỗi interceptor. Wrapper chỉ gọi callback khi `type` hợp lệ (`onRequest`: `next`; `onResponse`: `next` hoặc `resolveCallFollowing`; `onError`: `next` hoặc `rejectCallFollowing`), còn lại cho state đi xuyên qua (`errorWrapper` thì `throw` lại). Từ đó:

- `resolve(r)` trong `onRequest`: các `onRequest` sau, bước adapter và mọi `onResponse` đều đi xuyên qua.
- `reject(e)` trong `onRequest`: future lỗi nên mọi `then` sau bị bỏ, `errorWrapper` thấy `reject` nên ném lại; không `onError` nào chạy.
- Adapter dùng `..., true`, nên response thật luôn qua `onResponse`, lỗi thật luôn qua `onError`.
- `resolve(r)` trong `onError` trả giá trị cho `catchError`: future thành công trở lại, `catchError` sau không chạy.

**Huỷ.** `listenCancelForAsyncTask` là `Future.any([callback, cancelToken.whenCancel.then((e) => throw e)])`, nên huỷ giữa chuỗi kết thúc bước hiện tại ngay. **`QueuedInterceptor`** (4.0.2) thêm hàng đợi cho mỗi loại callback: request sau chỉ vào callback khi request trước đã gọi handler, nền cho "nhiều request cùng 401 nhưng refresh một lần" ở [5.1.3 Authentication and Token Handling](authentication_tokens.md).

Với `http`, "interceptor" là một `BaseClient` bọc client khác và override `send`, như `RetryClient` bọc `_inner`.

## Ví dụ thực tế

### Ví dụ: tầng mạng production cho compass_app bằng Dio

**Bài toán:** gom các phần trên: một `Dio` cho cả app, `ApiClient` trả `Result` có lỗi phân loại, đăng ký qua `provider` để có một instance và được đóng đúng lúc; repository, ViewModel giữ nguyên.

**Luồng chạy:**

1. `dependencies.dart` tạo một `Dio` bằng `createApiDio` (phần 7), đọc token từ `AuthRepository` qua callback.
2. `ApiClient` nhận `Dio`; mỗi method chỉ còn endpoint và hàm parse, phần bắt lỗi nằm trong `_guard`.
3. `_guard` map `DioException` sang `ApiException` (phần 6); lỗi khi parse thành `InvalidResponseException`.
4. Repository giữ cache như cũ và trả `Result`.
5. ViewModel chạy qua `Command` và hiện thông báo theo kiểu lỗi.
6. `Provider(dispose:)` đóng `Dio` khi cây provider bị huỷ.

```mermaid
flowchart LR
    VM["(5) HomeViewModel<br/>Command0"] --> R["(4) DestinationRepositoryRemote"]
    R --> A["(2) ApiClient._guard"]
    A --> D["(1) Dio: BaseOptions<br/>Auth → Log → Retry"]
    D --> N["IOHttpClientAdapter"]
    A -.->|"(3) DioException → ApiException"| R
    P["(6) Provider dispose"] -.-> D
```

**Code:**

```dart
// lib/data/services/api/api_client.dart (phiên bản Dio)
import 'package:dio/dio.dart';

import '../../../domain/models/destination/destination.dart';
import '../../../utils/result.dart';
import 'api_exception.dart';
import 'dio_errors.dart';
import 'model/user/user_api_model.dart';

class ApiClient {
  ApiClient({required Dio dio}) : _dio = dio;
  final Dio _dio;

  Future<Result<List<Destination>>> getDestinations() => _guard(() async {   // (2)
    final response = await _dio.get<List<dynamic>>('/destination');
    return [
      for (final e in response.data!) Destination.fromJson(e as Map<String, Object?>),
    ];
  });

  Future<Result<UserApiModel>> getUser() => _guard(() async {
    final response = await _dio.get<Map<String, Object?>>('/user');
    return UserApiModel.fromJson(response.data!);
  });

  Future<Result<void>> deleteBooking(int id) => _guard(() async {
    await _dio.delete<void>('/booking/$id');                                // 204, retry được vì DELETE idempotent
  });

  Future<Result<T>> _guard<T>(Future<T> Function() call) async {
    try {
      return Result.ok(await call());
    } on DioException catch (e) {
      return Result.error(toApiException(e));                               // (3)
    } catch (e) {
      return Result.error(InvalidResponseException(e));                     // (3) lỗi parse model
    }
  }

  void close() => _dio.close();
}
```

```dart
// lib/config/dependencies.dart (trích, phần mạng)
List<SingleChildWidget> get providersRemote => [
  Provider<SharedPreferencesService>(create: (_) => SharedPreferencesService()),
  ChangeNotifierProvider<AuthRepository>(
    create: (context) => AuthRepositoryRemote(                             // bản sửa: không nhận apiClient
      authApiClient: AuthApiClient(),
      sharedPreferencesService: context.read(),
    ),
  ),
  Provider<ApiClient>(
    create: (context) {
      final auth = context.read<AuthRepository>();
      return ApiClient(
        dio: createApiDio(
          baseUrl: 'https://compass.example.com',                          // (1)
          authHeader: () => auth.authHeader,                                // token hiện tại; refresh ở 5.1.3
        ),
      );
    },
    dispose: (_, client) => client.close(),                                 // (6)
  ),
  Provider<DestinationRepository>(
    create: (context) => DestinationRepositoryRemote(apiClient: context.read()), // (4) không đổi
  ),
];
```

```dart
// lib/ui/home/widgets/home_screen.dart (trích: hiện lỗi theo kiểu)
String messageFor(Exception error) => switch (error) {                        // (5)
  NetworkException() => 'Không có kết nối mạng. Kiểm tra Wi-Fi hoặc dữ liệu di động.',
  ApiTimeoutException() => 'Máy chủ phản hồi chậm. Thử lại sau ít phút.',
  HttpStatusException(statusCode: 404) => 'Không tìm thấy dữ liệu.',
  HttpStatusException(statusCode: >= 500) => 'Máy chủ đang gặp sự cố.',
  HttpStatusException() || InvalidResponseException() => 'Có lỗi khi tải dữ liệu.',
  RequestCancelledException() => '',
  _ => 'Có lỗi không xác định.',
};
```

Chuyển thể từ `compass_app/app/lib/data/services/api/api_client.dart` và `compass_app/app/lib/config/dependencies.dart`. Phần thêm: Dio, `_guard`, `ApiException`, `dispose`, và **đảo chiều phụ thuộc auth**: trong sample, `AuthRepositoryRemote` nhận `apiClient` (tham số bắt buộc) rồi gán `_apiClient.authHeaderProvider = _authHeaderProvider`; ở đây `AuthRepositoryRemote` được sửa để bỏ tham số `apiClient` và có getter `authHeader` (không có trong sample, minh hoạ; lưu và refresh token thuộc 5.1.3), còn `ApiClient` đọc header qua callback truyền vào `createApiDio`. Repository, ViewModel và `Command` giữ nguyên như ở [4.1.1](../../session_04/state/changenotifier_valuenotifier.md); tổ chức tầng và DI thuộc 8.2.1 App Architecture and Layers và [8.2.2 Dependency Injection](../../session_08/architecture/dependency_injection.md).

**Kết quả:** tắt Wi-Fi rồi mở Home: thấy "Không có kết nối mạng" sau hai lần retry; server trả 404: thấy "Không tìm thấy dữ liệu" ngay, không retry. Test ViewModel cũ vẫn chạy (fake repository); test `ApiClient` viết lại bằng `HttpClientAdapter` giả (hoặc `http_mock_adapter`).

### Các bài toán khác cùng kiến thức

- **Giữ `http` nhưng cần "interceptor"**: `class AuthClient extends http.BaseClient` giữ `_inner`, override `send` thêm header rồi `return _inner.send(request)`; bọc `RetryClient(AuthClient(http.Client()))` để retry (mặc định 3 lần khi 503, chờ 500 ms × 1,5^n). `googleapis_auth` gắn token vào `http` theo cách này.
- **Dùng stack native** (HTTP/3, cache và proxy hệ thống, VPN, chứng chỉ doanh nghiệp): thay adapter bằng `cronet_http`, `cupertino_http` (cho `http`) hoặc `native_dio_adapter`; tầng 1 và 2 không đổi. Lưu ý stack native chịu cleartext policy (phần 10).

## So sánh với các cách tiếp cận khác

| Tiêu chí | `dart:io HttpClient` | `package:http` | Dio |
|---|---|---|---|
| Web | Không | Có (`BrowserClient`, Fetch) | Có (`dio_web_adapter`) |
| Cấu hình chung (base URL, header) | Tự viết | Tự viết, hoặc bọc `BaseClient` | `BaseOptions` |
| Interceptor | Không | Bọc `BaseClient` và override `send` | Chuỗi `onRequest`/`onResponse`/`onError` có handler |
| Status lỗi | Tự kiểm tra | Tự kiểm tra (không ném) | Ném `DioException.badResponse` theo `validateStatus` |
| Timeout | `connectionTimeout`, `idleTimeout` | Tự làm, huỷ thật bằng `AbortableRequest` (1.5.0+) | `connectTimeout`, `sendTimeout`, `receiveTimeout` |
| Huỷ request | `HttpClientRequest.abort()` | `abortTrigger` | `CancelToken` |
| Upload multipart, tiến độ | Tự làm | `MultipartRequest`, tiến độ tự đếm stream | `FormData`, `onSendProgress`, `onReceiveProgress`, `download` |
| JSON | Tự `jsonDecode` | Tự `jsonDecode` | Tự động, body lớn hơn 50 KB giải mã trên isolate |
| Test | Mock 4 class `dart:io` | `MockClient` có sẵn | `HttpClientAdapter` giả hoặc package bên thứ ba |
| Dependency | Không | Nhỏ, `dart.dev` | Lớn hơn, `flutter.cn` |

**Với người từ Android:**

| Android | Flutter | Ghi chú |
|---|---|---|
| `OkHttpClient` dùng chung cả app | Một `http.Client` hoặc một `Dio` cho cả app | Cùng lý do: connection pool ([Android 8.1.3 OkHttp](../../../../knowledge/android/docs/session_08/networks/okhttp.md)) |
| OkHttp `Interceptor` (`chain.proceed`) | Dio `Interceptor` (`handler.next`) | OkHttp lồng nhau, response đi ngược; Dio ba vòng FIFO |
| OkHttp `Authenticator` | Dio `QueuedInterceptor` + `onError` 401 | Xem 5.1.3 |
| Retrofit interface + annotation | Tự viết `ApiClient`, hoặc package `retrofit` (codegen trên Dio, bên thứ ba) | [Android 8.1.1 Retrofit](../../../../knowledge/android/docs/session_08/networks/retrofit.md) |
| `Call.cancel()`, huỷ coroutine | `CancelToken.cancel()`, `abortTrigger` | Dart không có structured concurrency: phải tự huỷ khi `dispose` |
| `Response<T>.isSuccessful`, `HttpException` của Retrofit | `validateStatus`, `DioExceptionType.badResponse` | Mô hình "status lỗi là exception" của Dio gần Retrofit `suspend fun` hơn `http` |
| Moshi / kotlinx.serialization converter | `jsonDecode` + `fromJson` sinh bởi json_serializable/freezed | Xem 5.1.2 |

Khác biệt sâu nhất là **huỷ**: coroutine của Kotlin tự huỷ request khi `viewModelScope` bị huỷ; `Future` của Dart không huỷ được, nên huỷ request là việc chủ động bằng `CancelToken` hoặc `abortTrigger`.

## Khi nào nên và không nên dùng

**Dùng `package:http` khi:**

- App gọi vài endpoint REST, hoặc bạn viết package Dart dùng lại được (phụ thuộc nhẹ, chạy cả server Dart).
- Muốn thay stack native (`cronet_http`, `cupertino_http`) sau một interface chuẩn mà nhiều package (`googleapis`, client OAuth) cũng nhận.
- `MockClient` và một hàm `_send` tự viết là đủ.

**Dùng Dio khi:**

- App production nhiều endpoint, cần header chung, log, retry, refresh token: chuỗi interceptor có quy ước giúp cả team viết một kiểu.
- Cần upload multipart có tiến độ, download file lớn, huỷ request theo màn hình.
- Team quen OkHttp/Retrofit, muốn sinh client từ annotation bằng package `retrofit`.

**Không nên:**

- Dùng thẳng `dart:io HttpClient` trong app: mất web, mất `MockClient`.
- Trộn `http` và Dio cho cùng một API: hai cấu hình timeout, hai nơi gắn token, hai kiểu lỗi.
- Thêm Dio cho app gọi ba endpoint chỉ vì "nhiều tính năng".
- Viết REST client khi API thật ra là realtime hoặc GraphQL: xem [5.1.4 WebSockets and GraphQL](websockets_graphql.md).

## Sai lầm thường gặp

**1. Tạo client mới cho mỗi request, hoặc quên `close()`.** `http.get(...)` top-level trong vòng lặp hay `Dio()` trong mỗi method: bắt tay TCP/TLS lại mỗi lần, cấu hình không áp chung. Sửa: một client cho mỗi server, do object sống lâu sở hữu và đóng ở `Provider(dispose:)`.

**2. Truyền `Map` làm body và tưởng là JSON.** `http` gửi form-urlencoded (server trả 400 hoặc 415), còn kèm header JSON thì ném `StateError` (phần 3). Sửa: `body: jsonEncode(map)` kèm `content-type: application/json`. Dio ngược lại: `data: map` được encode JSON tự động.

**3. Đọc `response.body` khi không có charset, hoặc bỏ qua `statusCode`.** `text/plain` không charset ra latin1 ("Ä‘"); 404 hay 500 không ném nên parse thẳng body thành `FormatException` khó hiểu. Sửa: `utf8.decode(response.bodyBytes)` và kiểm status trong `_send` (phần 4).

**4. Chỉ có quyền `INTERNET` ở bản debug.** Sửa: khai báo trong `src/main/AndroidManifest.xml` (phần 10), kiểm APK release trước khi phát hành.

**5. Retry mọi lỗi, kể cả `POST`.** Retry `POST /messages` sau `receiveTimeout` có thể tạo tin nhắn trùng vì server đã xử lý lần đầu. Sửa: chỉ retry method idempotent và lỗi tạm thời; `POST` cần retry thì server phải hỗ trợ `Idempotency-Key`, quyết định của API chứ không phải client.

**6. Retry không giới hạn, hoặc bằng `Dio` khác.** Không có bộ đếm thì thành vòng lặp vô hạn; `Dio()` trống thì lần hai mất `Authorization`. Sửa: bộ đếm trong `options.extra`, retry bằng chính `Dio` đã cấu hình.

**7. Interceptor không gọi handler, hoặc gọi hai lần.**

```dart
// Sai: không có token thì return mà không gọi handler → request treo mãi.
@override
void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
  final token = _authHeader();
  if (token == null) return;
  options.headers['authorization'] = token;
  handler.next(options);
}
```

Sửa: mọi nhánh kết thúc bằng đúng một lời gọi `next`, `resolve` hoặc `reject`; gọi hai lần ném `StateError` ("The `handler` has already been called").

**8. Tưởng `.timeout()` huỷ request.** Request vẫn chạy và chiếm kết nối, gọi liên tục API chậm thì chồng chất. Sửa: `AbortableRequest` (`http` 1.5.0+) hoặc timeout của Dio.

**9. Để `DioException` lọt ra ngoài tầng data.** ViewModel đọc `e.response?.statusCode` thì đổi thư viện phải sửa mọi màn hình. Sửa: map sang `ApiException` trong `ApiClient`, chỉ trả `Result`.

## Lịch sử phát triển

- **11/2012**: `package:http` 0.2.7 lên pub, do Dart team duy trì. **04/2018**: Dio 0.0.1 (tác giả wendux, cộng đồng Flutter Trung Quốc); repo hiện ở `cfug`, publisher `flutter.cn`.
- **02/2021**: `http` 0.13.0 null safety, API nhận `Uri` thay `String`; **04/2021** 0.13.2 thêm `RetryClient`.
- **03/2021**: Dio 4.0.0 đổi interceptor sang `handler` (`next`/`resolve`/`reject`); **11/2021** 4.0.2 thêm `QueuedInterceptor`.
- **03/2021**: Flutter 2.0 chặn HTTP cleartext từ `dart:io` trên Android và iOS; chặn này bị gỡ (trang breaking change ghi "Reverted in version: 2.2.0 (proposed)"), và engine 3.50 vẫn cho socket của Dart kết nối `http://` trên cả hai platform.
- **02/2023**: Dio 5.0.0: timeout đổi sang `Duration`, tách import `dio/io.dart` và `dio/browser.dart`, `HttpClientAdapter` phải `implements`. **05/2023**: `http` 1.0.0 yêu cầu Dart 3, thêm class modifier. **07/2023**: Dio 5.3.0 đổi `DioError` thành `DioException`.
- **07/2024**: Dio 5.5.0 dùng `FusedTransformer` làm mặc định và tách web sang `dio_web_adapter`.
- **2025**: `http` 1.3.0 (01) `BrowserClient` sang Fetch API; 1.4.0 (05) `application/json` không charset giải mã UTF-8; 1.5.0 (08) `AbortableRequest`; 1.6.0 (11) chỉ thêm charset vào `content-type` cho kiểu text và XML (RFC 8259).
- **2026**: Dio 5.10.0 (06) thêm `transformTimeout`, sửa treo khi interceptor async ném lỗi; 5.11.0 (07) thêm method `QUERY`; 5.11.1 (09) sửa backpressure của response stream và class `implements Interceptor`.

Xu hướng: `http` giữ interface tối giản, đẩy năng lực xuống adapter; Dio vá dần độ tin cậy của chuỗi interceptor (treo, huỷ, hàng đợi).

## Kết nối hệ thống

**Tiên quyết:**

- [1.3.1 Futures and Async/Await](../../session_01/async/futures_async_await.md): mọi request là một `Future`; timeout, retry với backoff, `Completer`.
- [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md): `Result` và `ApiException` sealed, `switch` đủ nhánh.
- [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md): ViewModel, `Command`, repository trả `Result`, `dispose`.

**Liên quan:**

- [Tổng quan Session 05](../index.md): bản đồ từ HTTP client tới UI và lựa chọn REST, WebSocket, GraphQL.
- [1.3.2 Streams](../../session_01/async/streams.md): body response là `Stream<List<int>>`; download theo chunk.
- [1.3.3 Isolates](../../session_01/async/isolates.md): giải mã JSON lớn ngoài main isolate (Dio tự làm khi body lớn hơn 50 KB).
- [1.2.3 Control Flow and Patterns](../../session_01/dart/control_flow_patterns.md): pattern matching trong `switch` theo status và kiểu lỗi.
- Android: [8.1.1 Retrofit](../../../../knowledge/android/docs/session_08/networks/retrofit.md), [8.1.3 OkHttp](../../../../knowledge/android/docs/session_08/networks/okhttp.md).

**Học tiếp:**

- [5.1.2 JSON Serialization and Codegen](json_serialization_codegen.md): `fromJson`/`toJson` của các model trong bài.
- [5.1.3 Authentication and Token Handling](authentication_tokens.md): token, refresh khi 401 bằng `QueuedInterceptor`, OAuth với PKCE.
- [5.1.4 WebSockets and GraphQL](websockets_graphql.md): khi REST không đủ.
- [6.1.1 SharedPreferences and Secure Storage](../../session_06/storage/preferences_secure_storage.md), [6.1.2 SQLite, Drift and Hive](../../session_06/storage/sqlite_drift_hive.md): lưu token và cache offline.
- [2.2.2 DevTools and Debugging](../../session_02/tooling/devtools_debugging.md): tab Network để xem request thật.
- [8.2.1 App Architecture and Layers](../../session_08/architecture/app_architecture_layers.md), [8.2.2 Dependency Injection](../../session_08/architecture/dependency_injection.md), [11.1.1 Unit Testing and Mocking](../../session_11/testing/unit_testing_mocking.md).

## Tham khảo

- [Networking (docs.flutter.dev)](https://docs.flutter.dev/data-and-backend/networking): `http` đa nền tảng, quyền Android, entitlement macOS.
- [Cookbook: Fetch data from the internet](https://docs.flutter.dev/cookbook/networking/fetch-data), [Send data to the internet](https://docs.flutter.dev/cookbook/networking/send-data), [Parse JSON in the background](https://docs.flutter.dev/cookbook/networking/background-parsing).
- [Insecure HTTP connections are disabled by default on iOS and Android](https://docs.flutter.dev/release/breaking-changes/network-policy-ios-android): cleartext, cấu hình debug, timeline revert.
- [Result pattern trong hướng dẫn kiến trúc Flutter](https://docs.flutter.dev/app-architecture/design-patterns/result).
- [package:http trên pub.dev](https://pub.dev/packages/http) và source [dart-lang/http `pkgs/http/lib/src`](https://github.com/dart-lang/http/tree/master/pkgs/http/lib/src): `client.dart`, `base_client.dart`, `io_client.dart`, `abortable.dart`, `mock_client.dart`, `lib/retry.dart`, `CHANGELOG.md`.
- [Dio trên pub.dev](https://pub.dev/packages/dio) và source [cfug/dio `dio/lib/src`](https://github.com/cfug/dio/tree/main/dio/lib/src): `dio_mixin.dart` (`fetch`), `interceptor.dart`, `cancel_token.dart`, `dio_exception.dart`, `options.dart`, `interceptors/log.dart`, `CHANGELOG.md`; example [`example_dart/lib`](https://github.com/cfug/dio/tree/main/example_dart/lib) (`cancel_request.dart`, `download.dart`, `formdata.dart`, `request_interceptors.dart`).
- flutter/samples: [`compass_app/app/lib/data/services/api/api_client.dart`](https://github.com/flutter/samples/blob/main/compass_app/app/lib/data/services/api/api_client.dart), `auth_api_client.dart`, `lib/config/dependencies.dart`, `lib/data/repositories/destination/destination_repository_remote.dart`, `testing/mocks.dart`; [`form_app/lib/src/sign_in_http.dart`](https://github.com/flutter/samples/blob/main/form_app/lib/src/sign_in_http.dart) và `form_app/lib/src/http/mock_client.dart`; [`desktop_photo_search/material/lib/src/unsplash/unsplash.dart`](https://github.com/flutter/samples/blob/main/desktop_photo_search/material/lib/src/unsplash/unsplash.dart).
- Template Android của Flutter 3.50: `packages/flutter_tools/templates/app/android.tmpl/app/src/{main,debug,profile}/AndroidManifest.xml.tmpl`; engine 3.50: `engine/src/flutter/lib/ui/hooks.dart` (`_getHttpConnectionHookClosure`), `shell/common/switches.cc` (`--disallow-insecure-connections`), `shell/platform/darwin/ios/framework/Source/FlutterDartProject.mm`.
- [RFC 9110 HTTP Semantics, mục 9.2.2 Idempotent Methods](https://www.rfc-editor.org/rfc/rfc9110#section-9.2.2).
- [MDN: Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS).
