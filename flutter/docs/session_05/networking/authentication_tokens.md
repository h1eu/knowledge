---
id: flutter.networking.authentication_tokens
title: Authentication and Token Handling
summary: Token-based authentication là cách app chứng minh danh tính trên từng request HTTP bằng một credential có hạn (access token) do authorization server cấp, gửi trong header Authorization; token handling là phần việc của app quanh credential đó - lấy, lưu, gắn, làm mới khi hết hạn và huỷ khi đăng xuất. Bài giải thích access/refresh token và JWT, gắn header tập trung, refresh một lần cho nhiều request cùng nhận 401 (kể cả QueuedInterceptor của Dio), auth state làm nguồn cho router, đăng nhập OAuth 2.0/OpenID Connect với PKCE qua trình duyệt hệ thống, và cách lưu token an toàn.
status: published
difficulty: advanced
depth: deep-dive
estimated_reading_time: 32 phút
tags: [flutter, session-05, networking, authentication, access-token, refresh-token, jwt, dio, queued-interceptor, oauth2, openid-connect, pkce, flutter-appauth, secure-storage]
prerequisites: [flutter.networking.http_rest_dio, flutter.async.futures_async_await, flutter.state.changenotifier_valuenotifier]
related: [flutter.session05.overview, flutter.networking.json_serialization_codegen, flutter.networking.websockets_graphql, flutter.dart.classes_mixins_sealed, flutter.state.provider]
learning_outcomes:
  - Phân biệt được session cookie và bearer token, vai trò của access token và refresh token, và giải thích được vì sao client không được dựa vào payload của JWT để quyết định quyền.
  - Triển khai được tầng gắn header Authorization tập trung bằng wrapper http.BaseClient và interceptor Dio, với auth state trong một repository ChangeNotifier làm nguồn cho router redirect.
  - Xử lý được tình huống nhiều request đồng thời nhận 401 bằng đúng một lần refresh, retry mỗi request một lần với token mới, và đăng xuất khi refresh token bị từ chối.
  - Triển khai được đăng nhập OAuth 2.0 và OpenID Connect theo Authorization Code + PKCE qua trình duyệt hệ thống bằng flutter_appauth, kèm cấu hình redirect URI trên Android và iOS.
  - Nhận diện được các lỗi bảo mật thường gặp - lưu token trong SharedPreferences, log token, nhúng client secret vào app, đăng nhập qua WebView, refresh hoặc retry bằng chính client có interceptor refresh.
knowledge_gap: >
  Thiếu kiến thức này, lập trình viên gắn token rải rác ở từng hàm gọi API, nên khi access token hết hạn thì
  ba request song song cùng gọi refresh, refresh token bị xoay vòng làm hai lần sau thất bại và người dùng bị đá
  ra màn đăng nhập "không rõ lý do". Họ retry bằng chính Dio có interceptor rồi gặp request treo vĩnh viễn, lưu
  token ở dạng chữ thường trong SharedPreferences (đi theo bản sao lưu của máy), nhúng client secret vào APK, và
  mở trang đăng nhập Google trong WebView để rồi bị nhà cung cấp chặn.
---

# Authentication and Token Handling

## Vấn đề cần giải quyết

HTTP là giao thức **stateless** (không giữ trạng thái): server không nhớ request trước đến từ ai. Mỗi request tới một API cần đăng nhập phải tự mang theo bằng chứng danh tính. Ở [5.1.1 REST APIs with http and Dio](http_rest_dio.md) bạn đã gửi được request và map lỗi sang `Result`; khi API đòi đăng nhập, cách làm "cho chạy được" thường trông như sau:

```dart
// Mỗi hàm tự đọc token và tự gắn header: chạy được, cho tới ngày token hết hạn.
Future<List<Destination>> getDestinations() async {
  final prefs = SharedPreferencesAsync();
  final token = await prefs.getString('TOKEN');              // token ở dạng chữ thường trên đĩa
  final response = await http.get(
    Uri.parse('$baseUrl/destination'),
    headers: {'Authorization': 'Bearer $token'},             // lặp lại ở mọi hàm
  );
  if (response.statusCode == 401) {
    await refreshToken();                                    // ba hàm song song: ba lần refresh
    return getDestinations();                                // đệ quy, không giới hạn số lần
  }
  // ...
}
```

Đoạn code trên lộ ra năm vấn đề mà bài này giải quyết:

- **Gắn credential rải rác.** Quên một chỗ là có một API trả 401; đổi kiểu token là sửa hàng chục hàm.
- **Token hết hạn giữa chừng.** Access token sống ngắn có chủ đích. Khi nó hết hạn, màn hình đang tải ba API song song nhận ba lỗi 401 cùng lúc. Nếu mỗi request tự refresh, server nhận ba lần refresh với cùng một refresh token; server bật **refresh token rotation** (mỗi lần refresh cấp refresh token mới và vô hiệu cái cũ) sẽ chấp nhận lần đầu và từ chối hai lần sau, app hiểu nhầm là phiên đã chết và đăng xuất người dùng.
- **Trạng thái đăng nhập không có nguồn sự thật.** Refresh thất bại thì ai báo cho router đưa người dùng về màn đăng nhập, và ai xoá token?
- **Đăng nhập bằng nhà cung cấp bên ngoài** (Google, Microsoft, Keycloak, Auth0...): app không được thấy mật khẩu, cũng không giữ được bí mật nào vì mã của app có thể bị dịch ngược.
- **Lưu trữ.** Token nằm ở đâu để vừa sống qua lần mở app sau, vừa không bị đọc trộm.

## Sau khi học xong

- Phân biệt được session cookie và bearer token, vai trò của access token và refresh token, và giải thích được vì sao client không được dựa vào payload của JWT để quyết định quyền.
- Triển khai được tầng gắn header Authorization tập trung bằng wrapper http.BaseClient và interceptor Dio, với auth state trong một repository ChangeNotifier làm nguồn cho router redirect.
- Xử lý được tình huống nhiều request đồng thời nhận 401 bằng đúng một lần refresh, retry mỗi request một lần với token mới, và đăng xuất khi refresh token bị từ chối.
- Triển khai được đăng nhập OAuth 2.0 và OpenID Connect theo Authorization Code + PKCE qua trình duyệt hệ thống bằng flutter_appauth, kèm cấu hình redirect URI trên Android và iOS.
- Nhận diện được các lỗi bảo mật thường gặp - lưu token trong SharedPreferences, log token, nhúng client secret vào app, đăng nhập qua WebView, refresh hoặc retry bằng chính client có interceptor refresh.

## Authentication and Token Handling là gì?

**Token-based authentication** (xác thực bằng token) là cách app chứng minh danh tính trên từng request HTTP bằng một **credential có hạn**, gọi là access token, do authorization server cấp và gửi trong header `Authorization: Bearer <token>`. **Token handling** là toàn bộ phần việc của app quanh credential đó: lấy, lưu, gắn vào request, làm mới khi hết hạn và huỷ khi đăng xuất.

**Mental model: thẻ ra vào toà nhà.** Access token là **thẻ ngày**: quẹt được ở mọi cửa (mọi API), hết hạn sau vài phút đến một giờ, mất thẻ thì thiệt hại có giới hạn. Refresh token là **giấy hẹn đổi thẻ**: không quẹt được ở cửa nào, chỉ mang tới **quầy lễ tân** (token endpoint) để đổi lấy thẻ ngày mới. Đăng nhập OAuth là đi tới **quầy của toà nhà khác** (nhà cung cấp danh tính) bằng trình duyệt, trình giấy tờ ở đó, rồi mang về một mã để đổi thẻ: app không bao giờ cầm giấy tờ gốc (mật khẩu).

## Cách hoạt động

### 1. Session cookie và bearer token

Có hai cách phổ biến để request mang theo danh tính:

| | Session cookie | Bearer token |
|---|---|---|
| Server lưu gì | Bảng phiên (session id → người dùng) | Không bắt buộc (token tự chứa thông tin, hoặc tra ở authorization server) |
| Client gửi thế nào | Header `Cookie`, trình duyệt tự gửi theo domain | Header `Authorization: Bearer ...`, app tự gắn |
| Ai quản lý vòng đời | Trình duyệt (cookie jar) | App |
| Rủi ro chính | CSRF (trình duyệt tự gửi cookie cho request do trang khác tạo) | Token bị lộ thì ai cầm cũng dùng được tới khi hết hạn |
| Hợp với | Web app cùng domain | Mobile, SPA, API dùng chung nhiều client |

"Bearer" nghĩa đen là **người cầm**: ai đưa ra token thì được đối xử như chủ token (RFC 6750). Đó là lý do token phải ngắn hạn và được lưu kỹ.

Với Flutter trên mobile, bearer token là lựa chọn tự nhiên: `dart:io` `HttpClient`, package `http` và Dio **không tự lưu cookie** giữa các request như trình duyệt (Dio cần thêm `dio_cookie_manager` nếu muốn). Trên Flutter web, request đi qua trình duyệt nên cookie lại do trình duyệt quản lý; bài này tập trung vào mobile.

### 2. Access token, refresh token và JWT

Khi đăng nhập hoặc refresh thành công, token endpoint trả về một **token response** theo RFC 6749 mục 5.1:

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsImtpZCI6Ij...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "8xLOxBtZp8",
  "scope": "openid profile api"
}
```

- **`access_token`**: thẻ ngày. Gửi kèm mọi request tới API.
- **`expires_in`**: số giây thẻ còn hiệu lực, tính từ lúc server trả response.
- **`refresh_token`**: giấy hẹn đổi thẻ. Chỉ gửi tới token endpoint, với `grant_type=refresh_token` (RFC 6749 mục 6). Server có thể trả kèm refresh token mới (rotation); khi đó app phải thay cái cũ.

**JWT** (JSON Web Token, RFC 7519) là một định dạng token phổ biến: ba phần base64url nối bằng dấu chấm, `header.payload.signature`. Payload chứa **claim** (khẳng định về người dùng và token) như `sub` (id người dùng), `exp` (thời điểm hết hạn, giây Unix), `iss` (ai cấp), `aud` (cấp cho ai). Chữ ký giúp **server** kiểm tra token không bị sửa.

Điểm then chốt với client: **app không có khoá để kiểm tra chữ ký**, nên mọi thứ đọc được từ payload chỉ là dữ liệu chưa xác minh. Đọc `name` để hiện lời chào thì được; dựa vào `role: admin` trong payload để mở màn quản trị thì sai, vì quyền thật do server quyết định ở mỗi request. Hơn nữa, theo OAuth 2.0, access token là **opaque** (không trong suốt) với client: hôm nay nhà cung cấp dùng JWT, mai có thể đổi sang chuỗi ngẫu nhiên. Muốn biết khi nào hết hạn, dùng `expires_in` của token response chứ không giải mã access token.

Với OpenID Connect (phần 7), server trả thêm **ID token**: một JWT mô tả người dùng, dành cho **client** đọc (thư viện như AppAuth kiểm tra nó khi đăng nhập). ID token không phải để gửi lên API; API nhận access token.

#### Ví dụ: tính thời điểm hết hạn từ token response

**Bài toán**: lưu cặp token sau khi đăng nhập sao cho lần mở app sau biết thẻ ngày đã hết hạn hay chưa, mà không giải mã access token.

**Luồng chạy**:

1. Nhận token response, đọc `access_token`, `refresh_token`, `expires_in`.
2. Đổi `expires_in` (tương đối) sang thời điểm tuyệt đối `expiresAt`, trừ hao 30 giây cho độ lệch đồng hồ và độ trễ mạng.
3. Nếu response không có `refresh_token` mới (server không xoay vòng), giữ refresh token cũ.
4. Mã hoá thành JSON để lưu; đọc lại bằng `fromJson`.

```dart
// token_pair.dart
final class TokenPair {
  const TokenPair({
    required this.accessToken,
    required this.refreshToken,
    required this.expiresAt,
  });

  final String accessToken;
  final String refreshToken;
  final DateTime expiresAt;

  static const _clockSkew = Duration(seconds: 30);

  factory TokenPair.fromTokenResponse(
    Map<String, Object?> json, {
    String? previousRefreshToken,
    DateTime? now,
  }) {
    return switch (json) {
      {'access_token': String access, 'expires_in': int expiresIn} => TokenPair( // (1)
          accessToken: access,
          refreshToken: switch (json['refresh_token']) {                         // (3)
            String rotated => rotated,
            _ => previousRefreshToken ??
                (throw const FormatException('Thiếu refresh_token')),
          },
          expiresAt: (now ?? DateTime.now())                                     // (2)
              .add(Duration(seconds: expiresIn))
              .subtract(_clockSkew),
        ),
      _ => throw const FormatException('Token response không hợp lệ'),
    };
  }

  bool get isExpired => DateTime.now().isAfter(expiresAt);

  Map<String, Object?> toJson() => {                                             // (4)
        'access_token': accessToken,
        'refresh_token': refreshToken,
        'expires_at': expiresAt.toUtc().toIso8601String(),
      };

  factory TokenPair.fromJson(Map<String, Object?> json) => switch (json) {
        {
          'access_token': String access,
          'refresh_token': String refresh,
          'expires_at': String expiresAt,
        } =>
          TokenPair(
            accessToken: access,
            refreshToken: refresh,
            expiresAt: DateTime.parse(expiresAt),
          ),
        _ => throw const FormatException('TokenPair đã lưu bị hỏng'),
      };
}
```

Model viết tay bằng pattern matching như [1.2.3 Control Flow and Pattern Matching](../../session_01/dart/control_flow_patterns.md); dùng `json_serializable` hay `freezed` thay thế là chuyện của [5.1.2 JSON Serialization and Codegen](json_serialization_codegen.md).

**Kết quả**: `TokenPair.fromTokenResponse({'access_token': 'a', 'expires_in': 3600, 'refresh_token': 'r'})` cho `expiresAt` sớm hơn một giờ sau 30 giây; thiếu `refresh_token` mà không truyền `previousRefreshToken` thì ném `FormatException` thay vì lưu một cặp không dùng được.

### 3. Gắn header Authorization ở một chỗ

Quy tắc: **tầng gọi mạng gắn header, tầng auth giữ token**, và hai tầng nối với nhau qua một hợp đồng hẹp. Sample `compass_app` của Flutter team làm đúng như vậy: `ApiClient` chỉ biết một hàm `AuthHeaderProvider` trả về giá trị header (hoặc `null`), còn `AuthRepositoryRemote` là nơi duy nhất cầm token và tự "cắm" hàm đó vào `ApiClient` khi được tạo.

#### Ví dụ: compass_app gắn token vào mọi request tới server

**Bài toán**: mọi API của compass (`/continent`, `/destination`, `/booking`...) đòi header `Authorization: Bearer <token>`; server trả 401 nếu thiếu. `ApiClient` không được phụ thuộc vào nơi lưu token.

**Luồng chạy**:

1. Khi tạo `AuthRepositoryRemote`, constructor gán `_apiClient.authHeaderProvider = _authHeaderProvider`.
2. Một ViewModel gọi repository, repository gọi `apiClient.getDestinations()`.
3. `ApiClient` mở request bằng `HttpClient` của `dart:io`, rồi gọi `_authHeader(request.headers)`.
4. `_authHeader` gọi provider: có token thì trả `'Bearer <token>'`, chưa đăng nhập thì `null` và không gắn gì.
5. Server (middleware `authRequests` của `compass_app/server`) so header với token nó đã cấp: khớp thì cho qua, không khớp trả 401.

```mermaid
sequenceDiagram
    participant R as AuthRepositoryRemote
    participant C as ApiClient
    participant S as compass server
    R->>C: (1) authHeaderProvider = _authHeaderProvider
    Note over C: (2) repository khác gọi getDestinations
    C->>C: (3) mở request, gọi _authHeader
    C->>R: (4) gọi provider
    R-->>C: "Bearer token" hoặc null
    C->>S: (5) GET /destination kèm Authorization
    S-->>C: 200 hoặc 401
```

```dart
// data/services/api/api_client.dart (rút gọn)
typedef AuthHeaderProvider = String? Function();

class ApiClient {
  AuthHeaderProvider? _authHeaderProvider;

  set authHeaderProvider(AuthHeaderProvider authHeaderProvider) {
    _authHeaderProvider = authHeaderProvider;                  // (1) nhận từ repository
  }

  Future<void> _authHeader(HttpHeaders headers) async {
    final header = _authHeaderProvider?.call();                // (4)
    if (header != null) {
      headers.add(HttpHeaders.authorizationHeader, header);
    }
  }

  Future<Result<List<Destination>>> getDestinations() async {  // (2)
    final client = _clientFactory();
    try {
      final request = await client.get(_host, _port, '/destination');
      await _authHeader(request.headers);                      // (3)
      final response = await request.close();                  // (5)
      // ... 200 thì parse, khác 200 thì Result.error
    } finally {
      client.close();
    }
  }
}

// data/repositories/auth/auth_repository_remote.dart (rút gọn)
class AuthRepositoryRemote extends AuthRepository {
  AuthRepositoryRemote({required ApiClient apiClient, /* ... */})
      : _apiClient = apiClient {
    _apiClient.authHeaderProvider = _authHeaderProvider;       // (1)
  }

  String? _authToken;

  String? _authHeaderProvider() =>
      _authToken != null ? 'Bearer $_authToken' : null;        // (4)
}
```

Chuyển thể từ `flutter/samples` `compass_app/app/lib/data/services/api/api_client.dart` và `data/repositories/auth/auth_repository_remote.dart` (rút gọn, giữ nguyên cơ chế); phía server là `compass_app/server/lib/middleware/auth.dart`.

**Kết quả**: đổi nơi lưu token hay kiểu token chỉ sửa `AuthRepositoryRemote`; `ApiClient` không đổi. Trong test, `ApiClient` nhận một provider giả trả chuỗi cố định.

Server của compass tự ghi rõ token của nó **không hết hạn và không an toàn**, chỉ để minh hoạ kiến trúc. Vì token không hết hạn nên sample không cần refresh; các phần sau bổ sung đúng phần còn thiếu đó. Hai cách gắn header khác dùng cùng nguyên tắc:

- **Package `http`**: viết một lớp kế thừa `http.BaseClient` và override `send` (phần 5). Mọi `get/post` của client đó đều đi qua `send`.
- **Dio**: một `Interceptor` gắn header trong `onRequest` (cơ chế chuỗi interceptor ở [5.1.1](http_rest_dio.md); bản dùng cho auth ở phần 6).

### 4. Auth state là nguồn sự thật cho router

Ai cần biết người dùng đã đăng nhập hay chưa? Router (chặn màn hình cần đăng nhập), màn đăng nhập (chuyển đi khi xong), nút đăng xuất, và tầng mạng (refresh thất bại thì phải đăng xuất). Nếu mỗi nơi tự giữ một cờ `isLoggedIn`, chúng sẽ lệch nhau. Compass đặt **một** nguồn: `AuthRepository` là một `ChangeNotifier` ([4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md)); `GoRouter` nghe nó qua `refreshListenable` và chạy lại `redirect` mỗi khi nó `notifyListeners()`.

GoRouter được học kỹ ở [8.1.1 GoRouter and Navigator 2.0](../../session_08/navigation/go_router_navigator2.md). Ở đây chỉ cần hai tham số: `redirect` là hàm được gọi trước mỗi lần điều hướng, trả về đường dẫn mới hoặc `null` để giữ nguyên; `refreshListenable` là một `Listenable` mà khi nó báo, router chạy lại `redirect` cho vị trí hiện tại.

#### Ví dụ: compass_app tự về màn đăng nhập khi đăng xuất

**Bài toán**: người dùng chưa đăng nhập không được vào màn Home; đăng nhập xong tự vào Home; bấm đăng xuất ở bất kỳ đâu thì về `/login`.

**Luồng chạy**:

1. App khởi động, router gọi `_redirect` cho `initialLocation` (`/`).
2. `_redirect` đọc `isAuthenticated`. Lần đầu repository chưa có cache nên đọc token từ storage; không có token thì trả `false`.
3. Chưa đăng nhập: `_redirect` trả `/login`.
4. Người dùng đăng nhập; `login()` lưu token, đặt `_isAuthenticated = true`, và trong `finally` gọi `notifyListeners()`.
5. Router (đã đăng ký qua `refreshListenable`) chạy lại `_redirect`: đã đăng nhập mà đang ở `/login` thì trả `/` (Home).
6. Về sau, `logout()` hoặc refresh thất bại xoá token, gọi `notifyListeners()`; `_redirect` lại trả `/login`.

```mermaid
sequenceDiagram
    participant G as GoRouter
    participant A as AuthRepositoryRemote
    participant P as Token storage
    G->>A: (1)(2) redirect đọc isAuthenticated
    A->>P: đọc token lần đầu
    P-->>A: null
    A-->>G: false
    G->>G: (3) chuyển tới /login
    Note over A: (4) login thành công, lưu token, notifyListeners
    A->>G: (5) refreshListenable báo
    G->>A: chạy lại redirect, isAuthenticated = true
    G->>G: (5) từ /login chuyển tới /
    Note over A: (6) logout hoặc refresh thất bại, notifyListeners
    A->>G: router lại chuyển tới /login
```

```dart
// data/repositories/auth/auth_repository.dart
abstract class AuthRepository extends ChangeNotifier {
  /// Future vì lần đầu phải đọc trạng thái đã lưu.
  Future<bool> get isAuthenticated;                                // (2)
  Future<Result<void>> login({required String email, required String password});
  Future<Result<void>> logout();
}

// data/repositories/auth/auth_repository_remote.dart (rút gọn)
@override
Future<bool> get isAuthenticated async {
  if (_isAuthenticated != null) return _isAuthenticated!;          // đã có cache
  await _fetch();                                                  // (2) đọc token đã lưu
  return _isAuthenticated ?? false;
}

@override
Future<Result<void>> login({required String email, required String password}) async {
  try {
    final result = await _authApiClient.login(
      LoginRequest(email: email, password: password),
    );
    switch (result) {
      case Ok<LoginResponse>():
        _isAuthenticated = true;
        _authToken = result.value.token;
        return await _sharedPreferencesService.saveToken(result.value.token); // (4)
      case Error<LoginResponse>():
        return Result.error(result.error);
    }
  } finally {
    notifyListeners();                                             // (4) báo cho router
  }
}

// routing/router.dart (rút gọn)
GoRouter router(AuthRepository authRepository) => GoRouter(
      initialLocation: Routes.home,                                // (1)
      redirect: _redirect,
      refreshListenable: authRepository,                           // (5)(6)
      routes: [/* login, home và các route con */],
    );

Future<String?> _redirect(BuildContext context, GoRouterState state) async {
  final loggedIn = await context.read<AuthRepository>().isAuthenticated;
  final loggingIn = state.matchedLocation == Routes.login;
  if (!loggedIn) return Routes.login;                              // (3)(6)
  if (loggingIn) return Routes.home;                               // (5)
  return null;
}
```

Chuyển thể từ `compass_app/app/lib/data/repositories/auth/auth_repository.dart`, `auth_repository_remote.dart` và `routing/router.dart` (rút gọn; `context.read` là của `provider`, xem [4.2.1 Provider](../../session_04/state/provider.md)).

**Kết quả**: `LoginViewModel` và `LogoutViewModel` của compass không gọi `context.go` sau khi đăng nhập hay đăng xuất; chúng chỉ gọi repository qua `Command`, router tự chuyển màn. Đó cũng là đường mà phần 5 dùng để đăng xuất khi refresh thất bại: tầng mạng chỉ cần làm repository đổi state.

### 5. Refresh khi 401, kể cả nhiều request đồng thời

Có hai thời điểm để đổi thẻ:

- **Chủ động (proactive)**: trước khi gửi, thấy `expiresAt` đã qua thì refresh trước. Tiết kiệm một vòng 401, nhưng không đủ: server có thể thu hồi token sớm, hoặc đồng hồ máy sai.
- **Phản ứng (reactive)**: gửi bình thường, nhận 401 thì refresh rồi gửi lại. Đây là lưới an toàn bắt buộc phải có; refresh chủ động chỉ là tối ưu thêm.

Phần khó là khi **nhiều request cùng nhận 401** (một màn hình thường tải vài API song song). Một tầng refresh đúng phải đảm bảo bốn điều:

1. **Đúng một lần refresh** cho một lứa 401: các request đến sau chờ kết quả của lần refresh đang chạy, không tự gọi thêm.
2. **So token đã dùng với token hiện tại**: request mang token cũ tới sau khi refresh đã xong thì không refresh nữa, chỉ gửi lại với token mới.
3. **Retry đúng một lần**: token mới vẫn bị 401 thì trả lỗi, không lặp vô hạn.
4. **Phân biệt "refresh bị từ chối" với "refresh lỗi mạng"**: token endpoint trả `400 invalid_grant` (RFC 6749 mục 5.2) nghĩa là giấy hẹn đổi thẻ đã vô hiệu, phải đăng xuất; mất mạng lúc refresh thì giữ phiên, chỉ báo lỗi cho request đó.

#### Ví dụ: hai API của màn hồ sơ cùng nhận 401

**Bài toán**: màn hồ sơ gọi song song `GET /user` và `GET /booking`. Access token T1 vừa hết hạn. Yêu cầu: một lần refresh, cả hai request thành công với T2; nếu refresh token đã bị thu hồi thì đăng xuất và router về `/login`.

**Luồng chạy**:

1. Request A (`/user`) và request B (`/booking`) gửi với T1, cùng nhận 401.
2. A vào tầng refresh trước. Token A đã dùng (T1) đúng bằng token hiện tại, nên A **khởi động** refresh.
3. B vào sau. Refresh đang chạy, nên B **chờ cùng kết quả** thay vì gọi thêm (B nhận lại đúng `Future` của A).
4. Tầng refresh gọi token endpoint với refresh token, bằng một client **không có** logic auth.
5. Server trả T2 (kèm refresh token mới nếu rotation); tầng auth lưu cặp mới vào secure storage.
6. A và B mỗi request gửi lại **một lần** với T2, nhận 200; kết quả trả về ViewModel như chưa từng có 401.
7. Nhánh lỗi: token endpoint trả `400 invalid_grant`. Tầng auth xoá token, đặt trạng thái chưa đăng nhập, gọi `notifyListeners()`; A và B nhận `null` và trả 401 cho caller.
8. Router nghe repository, chạy lại `redirect`, đưa người dùng về `/login`.

```mermaid
sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant L as Auth layer
    participant T as Token endpoint
    participant R as AuthRepository và router
    A->>L: (1) 401 với T1
    B->>L: (1) 401 với T1
    L->>L: (2) A dùng T1 = token hiện tại, bắt đầu refresh
    L->>L: (3) B chờ cùng Future refresh
    L->>T: (4) grant_type=refresh_token qua client riêng
    alt refresh thành công
        T-->>L: (5) T2 và refresh token mới, lưu secure storage
        L-->>A: (6) gửi lại một lần với T2, 200
        L-->>B: (6) gửi lại một lần với T2, 200
    else invalid_grant
        T-->>L: (7) 400 invalid_grant
        L->>R: (7) xoá token, logged out, notifyListeners
        L-->>A: trả 401 cho caller
        L-->>B: trả 401 cho caller
        R->>R: (8) redirect về /login
    end
```
<!-- archify: s05-flutter-token-refresh | Nhiều request cùng 401: một lần refresh -->

Điều (1) "đúng một lần refresh" trong Dart chỉ cần **giữ lại `Future` đang chạy**. Dart chạy trên một event loop ([1.3.1 Futures and async/await](../../session_01/async/futures_async_await.md)), nên đoạn "kiểm tra có refresh đang chạy chưa, chưa thì tạo" giữa hai `await` không bị chen ngang; không cần lock như `synchronized` của Kotlin.

Code dưới đây dùng package `http`: một `TokenSource` (hợp đồng hẹp mà tầng auth cung cấp cho tầng mạng), một `RefreshGate` gói kỹ thuật single-flight, và `AuthClient` kế thừa `http.BaseClient`.

```dart
// auth/token_source.dart
/// Hợp đồng tầng mạng cần từ tầng auth.
abstract interface class TokenSource {
  String? get accessToken;

  /// Gọi khi một request dùng [usedToken] bị 401.
  /// Trả token mới để retry, hoặc null nếu không retry được
  /// (đã đăng xuất, hoặc refresh lỗi).
  Future<String?> refreshAfter401(String usedToken);
}

// auth/refresh_gate.dart
/// Single-flight: mọi lời gọi trong lúc một lần refresh đang chạy
/// nhận chung một Future.
class RefreshGate {
  Future<String?>? _inFlight;

  Future<String?> run(Future<String?> Function() refresh) =>
      _inFlight ??= refresh().whenComplete(() => _inFlight = null);   // (2)(3)
}

// data/services/api/auth_client.dart
class AuthClient extends http.BaseClient {
  AuthClient(this._tokens, {http.Client? inner}) : _inner = inner ?? http.Client();

  final TokenSource _tokens;
  final http.Client _inner;

  @override
  Future<http.StreamedResponse> send(http.BaseRequest request) async {
    final usedToken = _tokens.accessToken;
    final response = await _inner.send(_copyWithToken(request, usedToken));
    if (response.statusCode != 401 || usedToken == null) return response; // (1)

    await response.stream.drain<void>();               // bỏ body 401 để giải phóng kết nối
    final freshToken = await _tokens.refreshAfter401(usedToken);          // (2)-(5), (7)
    if (freshToken == null) {
      return http.StreamedResponse(const Stream.empty(), 401, request: request);
    }
    return _inner.send(_copyWithToken(request, freshToken));              // (6) chỉ một lần
  }

  /// Một BaseRequest chỉ gửi được một lần (bị "finalize"), nên mỗi lần gửi tạo bản sao.
  http.BaseRequest _copyWithToken(http.BaseRequest original, String? token) {
    if (original is! http.Request) {
      throw UnsupportedError('AuthClient chỉ retry được http.Request');
    }
    final copy = http.Request(original.method, original.url)
      ..headers.addAll(original.headers)
      ..encoding = original.encoding
      ..bodyBytes = original.bodyBytes;
    if (token != null) {
      copy.headers[HttpHeaders.authorizationHeader] = 'Bearer $token';
    }
    return copy;
  }

  @override
  void close() => _inner.close();
}
```

`refreshAfter401` (so token, phân biệt từ chối với lỗi mạng, đăng xuất) được cài trong repository ở mục Ví dụ thực tế, nơi giữ token và auth state.

**Kết quả**: nhiều request (kể cả `post` có body JSON) cùng nhận 401 chỉ tạo **một** request tới token endpoint rồi mỗi request gửi lại một lần; refresh bị từ chối thì tất cả trả 401. `MultipartRequest` và `StreamedRequest` không đọc lại được body nên không được retry; upload lớn nên refresh chủ động trước khi gửi. Điều (2) chính là double-check token trong `Authenticator` của OkHttp (bài [OkHttp](../../../../knowledge/android/docs/session_08/networks/okhttp.md), mục "Nhiều request cùng nhận 401"), chỉ khác lock được thay bằng một `Future` dùng chung.

### 6. Dio: interceptor auth với QueuedInterceptor

Với Dio, gắn token và refresh nằm trong một interceptor. `Interceptor` thường chạy callback async của các request **song song**, nên `onError` của A và B có thể cùng refresh. Dio có sẵn **`QueuedInterceptor`** (từ 4.0.2): mỗi loại callback có một hàng đợi riêng, callback của request sau chỉ chạy khi request trước đã gọi `handler.next`, `resolve` hoặc `reject` (cơ chế ở Deep Dive). Nhờ đó điều (1) có sẵn, nhưng điều (2) vẫn bắt buộc: tới lượt B thì token hiện tại đã là T2, B phải nhận ra T1 đã cũ và chỉ gửi lại. Ví dụ chính thức `queued_interceptor_crsftoken.dart` của Dio làm đúng phép so sánh này.

#### Ví dụ: AuthInterceptor cho Dio

**Bài toán**: cùng yêu cầu như phần 5, nhưng tầng mạng là Dio; interceptor dùng chung `TokenSource` với bản `http`.

**Luồng chạy** (số bước như sơ đồ phần 5):

1. `onRequest` gắn `Authorization: Bearer <token hiện tại>`. Request A và B nhận 401; `onError` của A chạy, của B xếp hàng.
2. `onError` của A lấy token A đã dùng từ header của chính request đó và gọi `refreshAfter401`; token đó bằng token hiện tại nên refresh chạy.
3. `onError` của B đợi trong hàng đợi của `QueuedInterceptor`. Tới lượt, `refreshAfter401(T1)` thấy token hiện tại đã là T2 và trả ngay T2, không refresh.
4. Refresh đi qua client riêng, không qua Dio này.
5. Token mới được lưu (trong repository).
6. Gửi lại bằng **`retryDio`**, một Dio khác không có `AuthInterceptor`; thành công thì `handler.resolve(response)`.
7. `refreshAfter401` trả `null`: `handler.next(err)` để lỗi 401 đi tiếp tới caller (repository đã đăng xuất).

```dart
// data/services/api/auth_interceptor.dart
class AuthInterceptor extends QueuedInterceptor {
  AuthInterceptor({required TokenSource tokens, required Dio retryDio})
      : _tokens = tokens,
        _retryDio = retryDio;

  final TokenSource _tokens;
  final Dio _retryDio; // cùng BaseOptions, KHÔNG có AuthInterceptor

  static const _bearer = 'Bearer ';

  @override
  void onRequest(RequestOptions options, RequestInterceptorHandler handler) {
    final token = _tokens.accessToken;
    if (token != null) {
      options.headers[HttpHeaders.authorizationHeader] = '$_bearer$token'; // (1)
    }
    handler.next(options);
  }

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) async {
    final usedHeader =
        err.requestOptions.headers[HttpHeaders.authorizationHeader] as String?;
    if (err.response?.statusCode != 401 || usedHeader == null) {
      return handler.next(err);                                  // không phải lỗi token
    }
    final usedToken = usedHeader.substring(_bearer.length);
    final freshToken = await _tokens.refreshAfter401(usedToken);  // (2)(3)(4)(5)
    if (freshToken == null) return handler.next(err);            // (7)

    final retryOptions = err.requestOptions
      ..headers[HttpHeaders.authorizationHeader] = '$_bearer$freshToken';
    try {
      final response = await _retryDio.fetch<dynamic>(retryOptions); // (6) một lần
      handler.resolve(response);
    } on DioException catch (retryError) {
      handler.next(retryError);
    }
  }
}
```

Chuyển thể từ `cfug/dio` `example_dart/lib/queued_interceptor_crsftoken.dart` (giữ phép so sánh token đã dùng với token hiện tại; thêm `TokenSource`, `retryDio` và nhánh refresh thất bại).

**Kết quả**: ba `dio.get` song song cùng nhận 401 tạo đúng **một** lần refresh và cả ba trả 200. Đổi `_retryDio` thành chính `dio` thì khi request retry lại bị 401, cả nhóm treo vĩnh viễn (Deep Dive).

### 7. OAuth 2.0 và OpenID Connect với PKCE

Khi danh tính do một nhà cung cấp bên ngoài quản lý (Google, Microsoft Entra ID, Keycloak, Auth0, Okta...), app không tự nhận email và mật khẩu nữa. Ba chuẩn ghép lại:

- **OAuth 2.0** (RFC 6749): khung **uỷ quyền**. Các vai: *resource owner* (người dùng), *client* (app), *authorization server* (quầy cấp thẻ), *resource server* (API). Kết quả là access token cho phép app gọi API thay mặt người dùng.
- **OpenID Connect (OIDC)**: lớp **xác thực** trên OAuth 2.0. Thêm scope `openid`, ID token (JWT mô tả người dùng) và **discovery document** ở `<issuer>/.well-known/openid-configuration` liệt kê các endpoint.
- **PKCE** (Proof Key for Code Exchange, RFC 7636): chống đánh cắp authorization code trên client không giữ được bí mật.

App mobile là **public client** (client công khai): mọi thứ đóng gói trong APK hoặc IPA đều trích xuất được, nên app **không có client secret**. RFC 8252 (OAuth 2.0 for Native Apps) quy định cách làm cho native app: dùng luồng **Authorization Code + PKCE**, mở trang đăng nhập bằng **trình duyệt hệ thống** (Custom Tabs trên Android, `ASWebAuthenticationSession` trên iOS), không dùng WebView nhúng trong app. Lý do: trong WebView, app đọc được mọi thứ người dùng gõ, kể cả mật khẩu của nhà cung cấp; trình duyệt hệ thống thì tách biệt, có sẵn phiên đăng nhập và trình quản lý mật khẩu.

**PKCE hoạt động thế nào.** Trước khi mở trình duyệt, app sinh một chuỗi ngẫu nhiên **`code_verifier`** (43 đến 128 ký tự) và gửi đi bản băm của nó, **`code_challenge = BASE64URL(SHA256(code_verifier))`** với `code_challenge_method=S256`. Khi đổi code lấy token, app gửi `code_verifier` gốc; server băm lại và so. Kẻ chặn được authorization code trên đường redirect (một app khác đăng ký cùng custom scheme) không có `code_verifier` nên không đổi được token. Theo mental model: app gửi tới quầy bên kia **ảnh chụp** một chiếc chìa khoá, chỉ người cầm đúng chìa khoá gốc mới lấy được thẻ.

```dart
// Chỉ để hiểu phép tính; flutter_appauth (qua AppAuth) tự làm bước này.
import 'dart:convert';
import 'dart:math';
import 'package:crypto/crypto.dart';

String createCodeVerifier() {
  final random = Random.secure();
  final bytes = List<int>.generate(32, (_) => random.nextInt(256));
  return base64UrlEncode(bytes).replaceAll('=', '');        // 43 ký tự
}

String codeChallengeS256(String verifier) =>
    base64UrlEncode(sha256.convert(ascii.encode(verifier)).bytes)
        .replaceAll('=', '');
```

Với giá trị mẫu ở Phụ lục B của RFC 7636, `codeChallengeS256('dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk')` cho đúng `E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM`.

**Redirect URI** là địa chỉ trình duyệt chuyển về sau khi đăng nhập, phải được đăng ký trước với nhà cung cấp. RFC 8252 cho ba loại:

| Loại | Ví dụ | Ghi chú |
|---|---|---|
| Private-use URI scheme | `com.duendesoftware.demo:/oauthredirect` | Dễ cấu hình nhất. Dùng tên miền đảo ngược để tránh trùng; app khác vẫn có thể đăng ký cùng scheme, nên PKCE là bắt buộc |
| Claimed HTTPS | `https://app.example.com/oauth` qua Android App Links hoặc iOS Universal Links | Hệ điều hành xác minh domain thuộc về app nên app khác không chiếm được; an toàn hơn, cần file xác minh trên server và nhà cung cấp, thư viện hỗ trợ (README của `flutter_appauth` chỉ hướng dẫn custom scheme) |
| Loopback | `http://127.0.0.1:<port>/` | Cho app desktop |

Package nên dùng là [`flutter_appauth`](https://pub.dev/packages/flutter_appauth) (13.1.0, phát hành 26/11/2026, yêu cầu Flutter 3.44+): cầu nối tới SDK AppAuth chính thức của OpenID Foundation trên Android và iOS, tức cùng thư viện AppAuth-Android mà app Kotlin hay dùng. Nó tự sinh PKCE, mở trình duyệt hệ thống, nhận redirect, kiểm tra `state` và ID token, rồi đổi code lấy token. `state` là giá trị ngẫu nhiên gửi đi và phải nhận lại nguyên vẹn trên redirect, chống kẻ khác "bơm" một authorization code lạ vào app (CSRF); `nonce` được server chép vào ID token, giúp client chắc ID token sinh ra cho đúng lần đăng nhập này chứ không phải bị phát lại. Vì AppAuth làm cả hai, đừng tự dựng URL authorize bằng tay rồi bỏ qua chúng.

#### Ví dụ: đăng nhập bằng nhà cung cấp OIDC

**Bài toán**: app đăng nhập qua một authorization server OIDC (ví dụ dùng server demo công khai `demo.duendesoftware.com` như example chính thức của `flutter_appauth`), nhận access token, refresh token, ID token, và refresh khi cần.

**Luồng chạy**:

1. App gọi `authorizeAndExchangeCode`; AppAuth đọc discovery document từ `issuer`.
2. AppAuth sinh `code_verifier`, `code_challenge`, `state`, `nonce`, rồi mở trình duyệt hệ thống tới authorization endpoint.
3. Người dùng đăng nhập **trên trang của nhà cung cấp**; app không thấy mật khẩu.
4. Server redirect về `com.duendesoftware.demo:/oauthredirect?code=...&state=...`; hệ điều hành mở lại app.
5. AppAuth kiểm tra `state`, gửi `code` cùng `code_verifier` tới token endpoint.
6. Server kiểm tra PKCE, trả access token, refresh token, ID token. App lưu cặp token (phần 8).
7. Sau này, refresh bằng `appAuth.token(TokenRequest(..., refreshToken: ...))`.

```mermaid
sequenceDiagram
    participant App
    participant AA as AppAuth
    participant Br as Trình duyệt hệ thống
    participant AS as Authorization server
    App->>AA: (1) authorizeAndExchangeCode
    AA->>AS: (1) GET discovery document
    AA->>Br: (2) mở authorize endpoint kèm code_challenge
    Br->>AS: (3) người dùng đăng nhập trên trang nhà cung cấp
    AS-->>Br: (4) redirect về custom scheme kèm code
    Br-->>AA: (4) hệ điều hành mở lại app
    AA->>AS: (5) đổi code kèm code_verifier
    AS-->>AA: (6) access, refresh và ID token
    AA-->>App: (6) AuthorizationTokenResponse
    App->>AS: (7) TokenRequest với refreshToken khi cần
```

```dart
// data/services/oidc_auth_service.dart
import 'package:flutter_appauth/flutter_appauth.dart';

class OidcAuthService {
  OidcAuthService({FlutterAppAuth? appAuth}) : _appAuth = appAuth ?? const FlutterAppAuth();

  final FlutterAppAuth _appAuth;

  static const _clientId = 'interactive.public';                 // public client, không có secret
  static const _redirectUrl = 'com.duendesoftware.demo:/oauthredirect';
  static const _issuer = 'https://demo.duendesoftware.com';
  static const _scopes = ['openid', 'profile', 'email', 'offline_access', 'api'];

  Future<Result<TokenResponse>> signIn() async {
    try {
      final response = await _appAuth.authorizeAndExchangeCode(  // (1)-(6)
        AuthorizationTokenRequest(
          _clientId,
          _redirectUrl,
          issuer: _issuer,
          scopes: _scopes,
        ),
      );
      return Result.ok(response);
    } on FlutterAppAuthUserCancelledException {
      return Result.error(const SignInCancelledException());     // người dùng đóng trình duyệt
    } on FlutterAppAuthPlatformException catch (e) {
      return Result.error(e);                // e.platformErrorDetails.error: mã lỗi RFC 6749
    }
  }

  Future<Result<TokenResponse>> refresh(String refreshToken) async {
    try {
      final response = await _appAuth.token(                      // (7)
        TokenRequest(
          _clientId,
          _redirectUrl,
          issuer: _issuer,
          refreshToken: refreshToken,
          scopes: _scopes,
        ),
      );
      return Result.ok(response);
    } on FlutterAppAuthPlatformException catch (e) {
      return Result.error(e);
    }
  }
}

class SignInCancelledException implements Exception {
  const SignInCancelledException();
}
```

Cấu hình redirect trên từng nền tảng:

```kotlin
// android/app/build.gradle.kts
android {
    defaultConfig {
        manifestPlaceholders["appAuthRedirectScheme"] = "com.duendesoftware.demo" // chữ thường
    }
}
```

```xml
<!-- ios/Runner/Info.plist -->
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleTypeRole</key>
        <string>Editor</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>com.duendesoftware.demo</string>
        </array>
    </dict>
</array>
```

Chuyển thể từ `MaikuB/flutter_appauth` `flutter_appauth/example/lib/main.dart` và README (giá trị client, redirect, issuer, scopes giữ nguyên; thêm lớp service và `Result`). `offline_access` là scope xin refresh token; nhà cung cấp khác có thể dùng tên khác.

**Kết quả**: `response.accessToken`, `response.refreshToken`, `response.idToken`, `response.accessTokenExpirationDateTime` có giá trị; người dùng đóng trình duyệt thì nhận `SignInCancelledException`, không phải lỗi. `TokenResponse` đã có sẵn thời điểm hết hạn nên không cần tự tính như phần 2. Đăng xuất phía nhà cung cấp (xoá phiên trong trình duyệt) dùng `appAuth.endSession(EndSessionRequest(...))` nếu server có end session endpoint.

> [!NOTE]
> Trên Android, hệ điều hành có thể huỷ Activity của app trong lúc người dùng đang ở trình duyệt. Bản 13.1.0 thêm `resumePendingAuthorization()` để nhận lại kết quả sau khi Activity được tạo lại; example chính thức gọi nó mỗi khi app resume.

Nếu danh tính nằm ở Firebase Authentication, luồng này do SDK Firebase lo; xem [7.1.1 Firebase Setup and Authentication](../../session_07/firebase/firebase_auth_setup.md).

### 8. Lưu token: SharedPreferences hay secure storage

Compass lưu token bằng `SharedPreferencesAsync`:

```dart
// data/services/shared_preferences_service.dart (rút gọn)
class SharedPreferencesService {
  static const _tokenKey = 'TOKEN';

  Future<Result<void>> saveToken(String? token) async {
    final sharedPreferences = SharedPreferencesAsync();
    if (token == null) {
      await sharedPreferences.remove(_tokenKey);
    } else {
      await sharedPreferences.setString(_tokenKey, token);   // chữ thường trên đĩa
    }
    return const Result.ok(null);
  }
}
```

Chuyển thể từ `compass_app/app/lib/data/services/shared_preferences_service.dart` (bỏ `try/catch` và log).

Với token giả của sample thì đủ; với app thật, SharedPreferences không dành cho bí mật: trên Android nó là file XML (hoặc DataStore) **không mã hoá** trong thư mục dữ liệu của app, trên iOS là `NSUserDefaults` (file plist). Ai có quyền đọc thư mục đó (máy đã root/jailbreak, công cụ debug, bản sao lưu: Auto Backup của Android mặc định gồm shared preferences nếu không loại trừ) là đọc được refresh token, tức "giấy hẹn đổi thẻ" dài hạn.

Production nên lưu token bằng **secure storage**: Keychain trên iOS, và trên Android là dữ liệu mã hoá bằng khoá nằm trong Android Keystore. Package phổ biến là [`flutter_secure_storage`](https://pub.dev/packages/flutter_secure_storage) (11.2.0); từ 10.0.0 trên Android nó dùng cipher riêng (RSA OAEP + AES-GCM) thay cho `EncryptedSharedPreferences` đã bị deprecate. So sánh các lựa chọn lưu trữ, cấu hình chi tiết và bẫy theo nền tảng là phạm vi của [6.1.1 SharedPreferences and Secure Storage](../../session_06/storage/preferences_secure_storage.md); bài này chỉ dùng ba thao tác `read`, `write`, `delete`:

```dart
// data/services/secure_token_store.dart
import 'dart:convert';
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

class SecureTokenStore {
  SecureTokenStore({FlutterSecureStorage? storage})
      : _storage = storage ?? const FlutterSecureStorage();

  final FlutterSecureStorage _storage;
  static const _key = 'auth_tokens';

  Future<TokenPair?> read() async {
    final raw = await _storage.read(key: _key);
    return raw == null
        ? null
        : TokenPair.fromJson(jsonDecode(raw) as Map<String, Object?>);
  }

  Future<void> write(TokenPair tokens) =>
      _storage.write(key: _key, value: jsonEncode(tokens.toJson()));

  Future<void> clear() => _storage.delete(key: _key);
}
```

Secure storage bảo vệ token **khi nằm trên đĩa**; nó không cứu được token bị in ra log hay gửi nhầm lên server khác (Sai lầm thường gặp). README của `flutter_appauth` còn lưu ý trên iOS, response của token endpoint có thể nằm trong cache `cache.db` của URL loading system; app nhạy cảm nên tắt cache đó.

## Deep Dive: bên trong QueuedInterceptor

Trong source của Dio (`dio/lib/src/interceptor.dart`), `QueuedInterceptor` có ba object `_TaskQueue`, một cho mỗi loại callback. Mỗi `_TaskQueue` gồm một `Queue` các cặp (dữ liệu, handler) và một cờ `processing`.

1. Khi một request tới `onError`, Dio gọi `_handleError`, hàm này đưa cặp `(DioException, handler)` vào hàng đợi lỗi.
2. Nếu `processing` đang là `false`, nó bật cờ và chạy task đầu hàng ngay; nếu không, task chỉ nằm chờ.
3. Trước khi chạy callback của bạn, Dio gắn vào handler một hàm `advance`. Khi bạn gọi `handler.next`, `resolve` hoặc `reject`, handler hoàn thành và gọi `advance`: lấy task tiếp theo ra chạy, hoặc tắt `processing` nếu hàng rỗng.
4. Hàng đợi chỉ tiến lên **qua handler**. Callback không bao giờ gọi handler thì hàng đứng yên mãi. Các bản gần đây vá hai đường thoát: callback ném exception đồng bộ thì Dio tự hoàn thành handler với lỗi đó (`reject` ở `onRequest`/`onResponse`, `next` ở `onError`); request bị huỷ bằng `CancelToken` trong lúc callback còn chờ thì Dio tự `advance` (CHANGELOG 5.9.1 và 5.10.0).

Ba hàng đợi chạy độc lập với nhau: request C mới vẫn qua được `onRequest` trong khi `onError` của A đang refresh. Nếu muốn C cũng chờ refresh, cách đơn giản là refresh chủ động trong `onRequest` (hàng đợi request cũng tuần tự) hoặc để C nhận 401 rồi đi vào nhánh so token như B.

**Vì sao retry bằng chính Dio đó có thể treo.** `onError` của A đang chạy (`processing = true`) và `await dio.fetch(retry)`. Nếu request retry lại lỗi (401 lần nữa, hoặc 500), lỗi đó đi vào `onError` của **chính interceptor này**, xếp hàng **sau** A. A chờ retry, retry chờ A gọi handler: hai bên chờ nhau, request treo không có timeout nào cứu. Ví dụ chính thức của Dio retry bằng chính `dio` nhưng đổi path retry sang endpoint luôn trả 200 nên không lộ ra. Kiểm chứng với Dio 5.11.1 và một `HttpServer` cục bộ luôn trả 401: dùng `retryDio` thì ba request kết thúc bằng lỗi 401, dùng chính `dio` thì `Future.wait` treo. Vì vậy phần 6 dùng `retryDio` riêng (thêm vào đó các interceptor log nếu cần), và refresh luôn đi qua một client không có `AuthInterceptor`.

```mermaid
sequenceDiagram
    participant Q as Hàng đợi onError
    participant A as onError của A
    participant D as Cùng Dio
    Q->>A: (1) chạy task A, processing = true
    A->>D: (2) await dio.fetch retry
    D-->>Q: (3) retry lại 401, xếp sau A
    Note over A,Q: (4) A chờ retry, retry chờ A gọi handler, treo
```

## Ví dụ thực tế

### Ví dụ: nâng tầng auth của compass_app lên access token + refresh token

**Bài toán**: giữ kiến trúc của compass (repository `ChangeNotifier` làm nguồn cho router, ViewModel gọi qua `Command`), nhưng server cấp cặp access/refresh token có hạn, tầng mạng là Dio, token lưu trong secure storage, và refresh thất bại thì tự đăng xuất.

**Luồng chạy**:

1. Dependency injection (DI) tạo `SecureTokenStore`, `AuthApiClient`, rồi `AuthRepositoryRemote` (vừa là `AuthRepository` cho router và ViewModel, vừa là `TokenSource` cho tầng mạng).
2. Tạo hai Dio cùng `BaseOptions`: `retryDio` trơn, và `dio` có `AuthInterceptor(tokens: authRepository, retryDio: retryDio)`.
3. Router nhận `authRepository` làm `refreshListenable`, như phần 4.
4. Đăng nhập: repository lưu `TokenPair` vào secure storage, `notifyListeners()`, router vào Home.
5. Các API service gọi `dio`; 401 đi vào `refreshAfter401`, xử lý theo phần 5.
6. Refresh bị từ chối (`RefreshRejectedException`): repository xoá token, `notifyListeners()`, router về `/login`. Refresh lỗi mạng: giữ phiên, request lỗi như bình thường.

```mermaid
flowchart LR
    DI["(1) DI tạo store, AuthApiClient, AuthRepositoryRemote"] --> Dio["(2) dio với AuthInterceptor, retryDio trơn"]
    DI --> Router["(3) GoRouter refreshListenable"]
    Dio --> Repo["(5) refreshAfter401 trong repository"]
    Repo --> Store["(4) SecureTokenStore"]
    Repo -->|"(6) notifyListeners"| Router
```

```dart
// data/services/api/auth_api_client.dart (thêm refresh)
class RefreshRejectedException implements Exception {
  const RefreshRejectedException();
}

class AuthApiClient {
  AuthApiClient({String? host, int? port, HttpClient Function()? clientFactory})
      : _host = host ?? 'localhost',
        _port = port ?? 8080,
        _clientFactory = clientFactory ?? HttpClient.new;

  final String _host;
  final int _port;
  final HttpClient Function() _clientFactory;

  // login(LoginRequest) giữ như compass, trả Result<Map<String, Object?>> token response.

  /// Đổi refresh token lấy cặp mới (RFC 6749 mục 6). Client này KHÔNG đi qua AuthInterceptor.
  Future<Result<Map<String, Object?>>> refresh(String refreshToken) async {
    final client = _clientFactory();
    try {
      final request = await client.post(_host, _port, '/token');
      request.headers.contentType =
          ContentType('application', 'x-www-form-urlencoded', charset: 'utf-8');
      request.write(Uri(queryParameters: {
        'grant_type': 'refresh_token',
        'refresh_token': refreshToken,
      }).query);
      final response = await request.close();
      final body = await response.transform(utf8.decoder).join();
      return switch (response.statusCode) {
        200 => Result.ok(jsonDecode(body) as Map<String, Object?>),
        400 || 401 => const Result.error(RefreshRejectedException()), // invalid_grant, client sai
        _ => Result.error(HttpException('Refresh lỗi ${response.statusCode}')),
      };
    } on Exception catch (error) {
      return Result.error(error);                                  // mất mạng, timeout
    } finally {
      client.close();
    }
  }
}

// data/repositories/auth/auth_repository_remote.dart
class AuthRepositoryRemote extends AuthRepository implements TokenSource {
  AuthRepositoryRemote({
    required AuthApiClient authApiClient,
    required SecureTokenStore tokenStore,
  })  : _authApiClient = authApiClient,
        _tokenStore = tokenStore;

  final AuthApiClient _authApiClient;
  final SecureTokenStore _tokenStore;
  final _refreshGate = RefreshGate();
  final _log = Logger('AuthRepositoryRemote');

  TokenPair? _tokens;
  bool? _isAuthenticated;

  @override
  String? get accessToken => _tokens?.accessToken;

  @override
  Future<bool> get isAuthenticated async {
    if (_isAuthenticated != null) return _isAuthenticated!;
    try {
      _tokens = await _tokenStore.read();
    } on Exception catch (e) {
      _log.severe('Không đọc được token đã lưu', e);               // log lỗi, không log token
    }
    return _isAuthenticated = _tokens != null;
  }

  @override
  Future<Result<void>> login({required String email, required String password}) async {
    try {
      final result = await _authApiClient.login(
        LoginRequest(email: email, password: password),
      );
      switch (result) {
        case Ok<Map<String, Object?>>():
          final tokens = TokenPair.fromTokenResponse(result.value);
          await _tokenStore.write(tokens);                         // (4)
          _tokens = tokens;
          _isAuthenticated = true;
          return const Result.ok(null);
        case Error<Map<String, Object?>>():
          return Result.error(result.error);
      }
    } finally {
      notifyListeners();                                           // (4) router vào Home
    }
  }

  @override
  Future<String?> refreshAfter401(String usedToken) {              // (5)
    final current = _tokens;
    if (current == null) return Future.value(null);                // đã đăng xuất
    if (current.accessToken != usedToken) {
      return Future.value(current.accessToken);                    // người khác đã refresh xong
    }
    return _refreshGate.run(() async {
      final result = await _authApiClient.refresh(current.refreshToken);
      switch (result) {
        case Ok<Map<String, Object?>>():
          final tokens = TokenPair.fromTokenResponse(
            result.value,
            previousRefreshToken: current.refreshToken,
          );
          await _tokenStore.write(tokens);
          _tokens = tokens;
          return tokens.accessToken;
        case Error<Map<String, Object?>>(error: RefreshRejectedException()):
          _log.warning('Refresh token bị từ chối, đăng xuất');
          await _endSession();                                     // (6)
          return null;
        case Error<Map<String, Object?>>():
          _log.warning('Refresh lỗi tạm thời, giữ phiên', result.error);
          return null;                                             // (6) không đăng xuất
      }
    });
  }

  @override
  Future<Result<void>> logout() async {
    await _endSession();
    return const Result.ok(null);
  }

  Future<void> _endSession() async {
    _tokens = null;
    _isAuthenticated = false;
    try {
      await _tokenStore.clear();
    } finally {
      notifyListeners();                                           // (6) router về /login
    }
  }
}

// config/dependencies.dart (rút gọn)
List<SingleChildWidget> get providersRemote {
  final authRepository = AuthRepositoryRemote(                     // (1)
    authApiClient: AuthApiClient(),
    tokenStore: SecureTokenStore(),
  );
  final options = BaseOptions(
    baseUrl: 'https://api.example.com',
    connectTimeout: const Duration(seconds: 10),
  );
  final retryDio = Dio(options);                                   // (2)
  final dio = Dio(options)
    ..interceptors.add(AuthInterceptor(tokens: authRepository, retryDio: retryDio));

  return [
    ChangeNotifierProvider<AuthRepository>.value(value: authRepository), // (3) router đọc
    Provider.value(value: dio),
    // các ApiService nhận dio, các repository khác nhận ApiService...
  ];
}
```

Chuyển thể từ `compass_app/app/lib/data/repositories/auth/auth_repository_remote.dart`, `data/services/api/auth_api_client.dart` và `config/dependencies.dart`. Phần thêm vào so với sample: `TokenPair`, `refresh`, `RefreshGate`, `TokenSource`, `SecureTokenStore`, Dio. Endpoint `/token` là giả định: server của compass không có refresh. `ChangeNotifierProvider`, `Provider` từ [4.2.1 Provider](../../session_04/state/provider.md); cách tổ chức DI đầy đủ ở [8.2.2 Dependency Injection](../../session_08/architecture/dependency_injection.md).

**Kết quả**:

- `LoginViewModel`, `LogoutViewModel`, `router.dart` của compass **không đổi một dòng**: chúng chỉ thấy `AuthRepository`.
- Unit test repository không cần mạng: `AuthApiClient` nhận `clientFactory` giả (compass có sẵn `FakeAuthApiClient` trong `testing/fakes`), `SecureTokenStore` nhận một `FlutterSecureStorage` giả. Ca cần test: hai lời gọi `refreshAfter401('T1')` song song tạo một lần `refresh`; `RefreshRejectedException` làm `isAuthenticated` thành `false` và listener được gọi; lỗi mạng giữ nguyên token.

### Ví dụ: đăng nhập bằng nhà cung cấp OIDC, dùng chung tầng refresh

Thay `AuthApiClient.login/refresh` bằng `OidcAuthService.signIn/refresh` ở phần 7. `TokenPair` dựng từ `TokenResponse` (`accessToken`, `refreshToken`, `accessTokenExpirationDateTime`); `FlutterAppAuthPlatformException` có `platformErrorDetails.error == 'invalid_grant'` được map sang `RefreshRejectedException` (thuộc tính `details` kế thừa từ `PlatformException` chỉ là dữ liệu thô kiểu cũ). Interceptor, router và ViewModel giữ nguyên, vì chúng chỉ phụ thuộc `TokenSource` và `AuthRepository`. ID token giữ riêng để gọi `endSession` khi đăng xuất, không gửi lên API.

### Ví dụ: refresh chủ động khi app quay lại foreground

App nằm nền vài giờ thì access token gần như chắc chắn đã hết hạn; lần mở lại, mọi API đầu tiên đều 401. Cách giảm: trong `onRequest` của `AuthInterceptor`, nếu `TokenPair.isExpired` thì gọi refresh trước khi `handler.next`. Vì `QueuedInterceptor` cũng xếp hàng `onRequest`, các request mở màn đi qua tuần tự và chỉ request đầu thực sự refresh; các request sau thấy token đã mới. Nhánh 401 ở `onError` vẫn giữ làm lưới an toàn.

## So sánh với các cách tiếp cận khác

| Việc | Android (Kotlin) | Flutter |
|---|---|---|
| Gắn header | OkHttp `Interceptor` | `http.BaseClient.send`, Dio `Interceptor.onRequest` |
| Phản ứng 401 | OkHttp `Authenticator`: điểm móc riêng, đồng bộ, chạy trên thread của call; tự lock + double-check | Không có điểm móc riêng: tự viết trong `send` (package `http`) hoặc `onError` (Dio) |
| Một lần refresh | `synchronized` hoặc `Mutex` | Giữ chung một `Future` (event loop đơn luồng) hoặc `QueuedInterceptor` |
| Giới hạn retry | Đếm `priorResponse` để dừng | Retry một lần bằng client riêng |
| OAuth native | AppAuth-Android | `flutter_appauth`, bọc chính AppAuth-Android và AppAuth-iOS |
| Lưu token | Keystore, DataStore mã hoá (`EncryptedSharedPreferences` đã deprecate) | `flutter_secure_storage` (Keystore, Keychain) |
| Auth state cho UI | `StateFlow<AuthState>` trong repository | `AuthRepository extends ChangeNotifier`, GoRouter `refreshListenable` |

Dart không có lớp tương đương `Authenticator`, nên bạn tự lo cả bốn điều ở phần 5.

Các lựa chọn khác trong hệ Flutter:

- Package [`oauth2`](https://pub.dev/packages/oauth2) (publisher `tools.dart.dev`, 2.0.5): client OAuth 2.0 thuần Dart, tự refresh khi gửi request; hợp với CLI hoặc server. Trên mobile nó không lo phần mở trình duyệt hệ thống và nhận redirect, nên bạn phải tự ghép thêm.
- [`flutter_web_auth_2`](https://pub.dev/packages/flutter_web_auth_2): chỉ mở trình duyệt và bắt redirect; PKCE, đổi code, kiểm tra ID token bạn tự làm. Hợp khi cần hỗ trợ cả web và desktop mà `flutter_appauth` không phủ.
- SDK riêng của nhà cung cấp (Firebase Auth, Auth0, Amplify...): ít code hơn, gắn chặt vào nhà cung cấp đó.

## Khi nào nên và không nên dùng

- **Bearer token + refresh token**: nên dùng cho mọi app mobile gọi API riêng cần đăng nhập. Không cần refresh token nếu API chỉ dùng API key công khai theo app (khi đó key cũng không phải bí mật, đừng coi nó là cơ chế bảo mật).
- **Refresh phản ứng khi 401**: luôn có. **Refresh chủ động**: thêm khi app hay vào nền lâu hoặc có upload lớn (không retry được body stream).
- **`QueuedInterceptor`**: dùng cho interceptor auth của Dio. Không dùng cho interceptor log hay đo thời gian: xếp hàng chúng làm các request song song bị tuần tự hoá vô ích.
- **OAuth 2.0/OIDC + PKCE với `flutter_appauth`**: dùng khi danh tính nằm ở nhà cung cấp chuẩn OIDC (SSO doanh nghiệp, Keycloak, Entra ID, Auth0...). Không cần khi backend của bạn tự quản lý email và mật khẩu và không có bên thứ ba; khi đó endpoint đăng nhập riêng như compass là đủ, miễn là có refresh và lưu trữ an toàn.
- **Đọc payload JWT ở client**: chỉ để hiển thị (tên, ảnh). Không dùng để quyết định quyền, không dùng thay `expires_in`.

## Sai lầm thường gặp

### 1. Lưu token trong SharedPreferences ở app thật

```dart
await SharedPreferencesAsync().setString('refresh_token', tokens.refreshToken); // sai
```

Lộ ra thế nào: không lỗi nào lúc chạy, nhưng token nằm dạng chữ thường trong dữ liệu app và bản sao lưu (phần 8); công cụ kiểm thử bảo mật như MobSF gắn cờ ngay. Sửa: `SecureTokenStore`. Cách lưu của compass chỉ hợp với token giả của sample.

### 2. Log token và header Authorization

```dart
dio.interceptors.add(LogInterceptor(requestHeader: true, responseBody: true)); // in cả Bearer và token response
_log.info('Logged in with token ${result.value.token}');                       // sai
```

Lộ ra thế nào: token xuất hiện trong `adb logcat`, Console của Xcode, file log gửi kèm báo cáo crash. Sửa: không log giá trị token; tắt `requestHeader`/`responseBody` ở bản release hoặc che header `Authorization` trước khi in. Compass chỉ log "Replaced token" chứ không in giá trị: làm theo đúng cách đó.

### 3. Nhúng client secret vào app

```dart
const clientSecret = 'k8Yt...';                // sai: ai giải nén APK cũng đọc được
await http.post(tokenUri, body: {'client_secret': clientSecret, /* ... */});
```

Lộ ra thế nào: bí mật bị trích xuất bằng công cụ dịch ngược, kẻ khác giả danh app của bạn với authorization server. Sửa: đăng ký app là **public client** và dùng PKCE (phần 7). Nếu nhà cung cấp bắt buộc secret, đặt bước đổi token ở backend của bạn.

### 4. Đăng nhập OAuth trong WebView

Lộ ra thế nào: Google và nhiều nhà cung cấp chặn trang đăng nhập trong WebView nhúng (lỗi kiểu `disallowed_useragent`); người dùng phải gõ lại mật khẩu vì WebView không có phiên và trình quản lý mật khẩu của trình duyệt; app về nguyên tắc đọc được mọi thứ người dùng gõ. Sửa: trình duyệt hệ thống qua `flutter_appauth`, đúng RFC 8252.

### 5. Mỗi request tự refresh

```dart
onError: (err, handler) async {                        // InterceptorsWrapper thường, không xếp hàng
  if (err.response?.statusCode == 401) {
    await refreshTokens();                             // ba request song song: ba lần refresh
    handler.resolve(await dio.fetch(err.requestOptions));
  }
}
```

Lộ ra thế nào: server nhận nhiều lần refresh trong cùng một giây; với rotation, lần thứ hai bị `invalid_grant` và người dùng bị đăng xuất ngẫu nhiên, thường chỉ khi mạng chậm. Sửa: single-flight cộng so token (phần 5) hoặc `QueuedInterceptor` cộng so token (phần 6).

### 6. Refresh hoặc retry bằng chính client có interceptor refresh

Lộ ra thế nào: request refresh tự nhận 401 và đi vào nhánh refresh của chính nó, hoặc với `QueuedInterceptor` thì treo vĩnh viễn (Deep Dive). Sửa: refresh qua client riêng, retry qua `retryDio`.

### 7. Đăng xuất khi refresh lỗi mạng

Lộ ra thế nào: người dùng đi vào thang máy, mất sóng đúng lúc access token hết hạn, và bị đá ra màn đăng nhập. Sửa: chỉ xoá phiên khi token endpoint **từ chối** (`400 invalid_grant`); lỗi mạng hay `5xx` thì giữ phiên và để request thất bại như lỗi mạng thường.

## Lịch sử phát triển

- **10/2012**: OAuth 2.0 ra đời với [RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749) (khung uỷ quyền, các grant, refresh token) và [RFC 6750](https://datatracker.ietf.org/doc/html/rfc6750) (cách dùng bearer token trong header `Authorization`). Luồng Implicit trong RFC 6749 trả token thẳng qua URL vì thời đó client trình duyệt không gọi được token endpoint khác domain.
- **2/2014**: [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) thêm lớp xác thực (ID token, scope `openid`, discovery) trên OAuth 2.0.
- **5/2015**: [RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519) chuẩn hoá JWT.
- **9/2015**: [RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636) thêm PKCE, sinh ra vì authorization code của app native bị app khác chặn qua custom scheme.
- **10/2017**: [RFC 8252](https://datatracker.ietf.org/doc/html/rfc8252) (BCP 212) quy định cách làm cho native app: trình duyệt hệ thống, không WebView nhúng, Authorization Code + PKCE, ba loại redirect URI.
- **Dio 4.0.2**: thêm `QueuedInterceptor` (CHANGELOG). Trước đó, ở Dio 3.x, cách phổ biến là tự khoá hàng đợi bằng `interceptors.requestLock`/`errorLock` trong lúc refresh (CHANGELOG 3.0.10 còn nhắc `errorLock.lock()`); các API khoá này không còn trong Dio 5. Bản 5.9.1 và 5.10.0 vá trường hợp hàng đợi treo khi callback ném exception đồng bộ hoặc request bị huỷ giữa chừng.
- **1/2025**: [RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700) (OAuth 2.0 Security Best Current Practice) khuyên không dùng luồng Implicit, bắt buộc PKCE với public client (khuyến nghị cả với confidential client), và với public client thì refresh token phải được xoay vòng hoặc gắn với client (sender-constrained). Đây là lý do rotation phổ biến và vì sao bài toán "nhiều request cùng refresh" trở nên quan trọng.
- **2024 đến 2026**: sample `compass_app` minh hoạ auth theo hướng dẫn kiến trúc chính thức (repository `ChangeNotifier` cộng GoRouter `redirect`), chủ ý dùng token giả không hết hạn. `flutter_appauth` 13.0 chuyển lên AppAuth-iOS 3.0 (iOS 15+); 13.1.0 (11/2026) thêm `resumePendingAuthorization()` cho Android.

## Kết nối hệ thống

**Tiên quyết:**

- [5.1.1 REST APIs with http and Dio](http_rest_dio.md): `http.Client`, Dio `BaseOptions`, chuỗi interceptor, `handler.next/resolve/reject`, `DioException`.
- [1.3.1 Futures and async/await](../../session_01/async/futures_async_await.md): event loop, vì sao một `Future` dùng chung thay được lock.
- [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md): repository `ChangeNotifier`, `Command`, router nghe qua `refreshListenable`.

**Liên quan:**

- [Tổng quan Session 05](../index.md): vị trí của auth trong luồng dữ liệu từ server tới UI.
- [5.1.2 JSON Serialization and Codegen](json_serialization_codegen.md): model cho token response và các API.
- [5.1.4 WebSockets and GraphQL](websockets_graphql.md): gắn token khi mở WebSocket và cho GraphQL client.
- [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md): sealed `Result`, `abstract interface class`.
- [4.2.1 Provider](../../session_04/state/provider.md): cung cấp `AuthRepository` cho router và ViewModel.
- Android [OkHttp](../../../../knowledge/android/docs/session_08/networks/okhttp.md) (`Interceptor`, `Authenticator`, double-check token) và [Retrofit](../../../../knowledge/android/docs/session_08/networks/retrofit.md).

**Học tiếp:**

- [6.1.1 SharedPreferences and Secure Storage](../../session_06/storage/preferences_secure_storage.md): lưu token, cấu hình Keychain/Keystore, sao lưu.
- [7.1.1 Firebase Setup and Authentication](../../session_07/firebase/firebase_auth_setup.md): khi danh tính do Firebase quản lý.
- [8.1.1 GoRouter and Navigator 2.0](../../session_08/navigation/go_router_navigator2.md): `redirect`, `refreshListenable`, deep link và App Links/Universal Links.
- [8.2.2 Dependency Injection](../../session_08/architecture/dependency_injection.md): nối `AuthRepository`, `TokenSource`, các Dio.
- [11.1.1 Unit Testing and Mocking](../../session_11/testing/unit_testing_mocking.md): test refresh đồng thời bằng client giả.

## Developer Curiosity Checklist

- Vì sao access token sống ngắn còn refresh token sống dài, và nếu chỉ có access token dài hạn thì mất gì?
- App đọc được `role: admin` trong payload JWT. Vì sao không được dùng nó để mở màn quản trị?
- Trong `RefreshGate`, vì sao không cần lock dù ba request gọi `run` gần như cùng lúc?
- Với `QueuedInterceptor`, refresh đã chỉ chạy một lần, vậy vì sao vẫn phải so token đã dùng với token hiện tại?
- Retry bằng chính Dio có `AuthInterceptor` thì vì sao request có thể treo mà không có timeout nào báo?
- PKCE chặn được kẻ tấn công nào, và vì sao app mobile không dùng client secret thay cho PKCE?
- Khi nào refresh thất bại thì nên đăng xuất, khi nào không?

## Tham khảo

- [flutter/samples](https://github.com/flutter/samples) `compass_app`: [auth_repository.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/data/repositories/auth/auth_repository.dart), [auth_repository_remote.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/data/repositories/auth/auth_repository_remote.dart), [auth_repository_dev.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/data/repositories/auth/auth_repository_dev.dart), [api_client.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/data/services/api/api_client.dart), [auth_api_client.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/data/services/api/auth_api_client.dart), [shared_preferences_service.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/data/services/shared_preferences_service.dart), [routing/router.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/routing/router.dart), [login_viewmodel.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/auth/login/view_models/login_viewmodel.dart), server [middleware/auth.dart](https://github.com/flutter/samples/blob/main/compass_app/server/lib/middleware/auth.dart) và [routes/login.dart](https://github.com/flutter/samples/blob/main/compass_app/server/lib/routes/login.dart).
- Flutter cookbook: [Make authenticated requests](https://docs.flutter.dev/cookbook/networking/authenticated-requests).
- Dio (`cfug/dio`, 5.11.1): source [interceptor.dart](https://github.com/cfug/dio/blob/main/dio/lib/src/interceptor.dart) (`QueuedInterceptor`, `_TaskQueue`, `_handleQueue`), example [queued_interceptor_crsftoken.dart](https://github.com/cfug/dio/blob/main/example_dart/lib/queued_interceptor_crsftoken.dart), [CHANGELOG](https://github.com/cfug/dio/blob/main/dio/CHANGELOG.md).
- Package `http` 1.6.0: [BaseClient](https://pub.dev/documentation/http/latest/http/BaseClient-class.html).
- [`flutter_appauth`](https://pub.dev/packages/flutter_appauth) 13.1.0: [README](https://github.com/MaikuB/flutter_appauth/blob/master/flutter_appauth/README.md), [example/lib/main.dart](https://github.com/MaikuB/flutter_appauth/blob/master/flutter_appauth/example/lib/main.dart), [CHANGELOG](https://github.com/MaikuB/flutter_appauth/blob/master/flutter_appauth/CHANGELOG.md); [AppAuth](https://appauth.io).
- [`flutter_secure_storage`](https://pub.dev/packages/flutter_secure_storage) 11.2.0: README (mục Android từ 10.0.0). [`oauth2`](https://pub.dev/packages/oauth2) 2.0.5, [`crypto`](https://pub.dev/packages/crypto).
- [`go_router`](https://pub.dev/packages/go_router): `redirect`, `refreshListenable`.
- RFC: [6749 OAuth 2.0](https://datatracker.ietf.org/doc/html/rfc6749) (mục 5.1 token response, 5.2 mã lỗi, 6 refresh), [6750 Bearer Token Usage](https://datatracker.ietf.org/doc/html/rfc6750), [7519 JWT](https://datatracker.ietf.org/doc/html/rfc7519), [7636 PKCE](https://datatracker.ietf.org/doc/html/rfc7636) (Phụ lục B: giá trị mẫu S256), [8252 OAuth 2.0 for Native Apps](https://datatracker.ietf.org/doc/html/rfc8252), [9700 OAuth 2.0 Security BCP](https://datatracker.ietf.org/doc/html/rfc9700); [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html).
