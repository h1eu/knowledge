---
id: flutter.firebase.auth_setup
title: Firebase Setup and Authentication
summary: Thiết lập Firebase đa nền tảng trong Flutter bằng FlutterFire CLI (`flutterfire configure` và `firebase_options.dart`) cùng triển khai xác thực người dùng với `firebase_auth`: phân biệt ba stream trạng thái (`authStateChanges`, `idTokenChanges`, `userChanges`), đăng nhập Email/OAuth và liên kết tài khoản ẩn danh (`linkWithCredential`), ánh xạ `FirebaseAuthException` sang `Result`, và kiểm thử cục bộ trên Auth Emulator.
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 23 phút
tags: [flutter, session-07, firebase, firebase-auth, flutterfire, authentication, emulator]
prerequisites: [flutter.session07.overview, flutter.async.futures_async_await, flutter.async.streams]
related: [flutter.networking.authentication_tokens, flutter.firebase.firestore, flutter.firebase.functions_remote_config, flutter.firebase.crashlytics_analytics]
learning_outcomes:
  - Giải thích được vai trò của `flutterfire configure` trong việc tạo `firebase_options.dart` và cách `Firebase.initializeApp` hoạt động trên nhiều môi trường (dev/prod).
  - Phân biệt được ba stream trạng thái của `FirebaseAuth` (`authStateChanges`, `idTokenChanges`, `userChanges`) để chọn đúng nguồn lắng nghe cho Router và Repository.
  - Triển khai được AuthRepository bọc `FirebaseAuth` (đăng nhập, liên kết tài khoản ẩn danh sang tài khoản chính thức, chuyển đổi `FirebaseAuthException` thành `Result`).
  - Áp dụng được Firebase Auth Emulator cục bộ để kiểm thử và phát triển tính năng xác thực mà không ảnh hưởng dữ liệu người dùng thật.
knowledge_gap: >
  Thiết lập Firebase thủ công bằng cách chép file `google-services.json` và `GoogleService-Info.plist` rời rạc dễ gây lệch bundle ID hoặc quên cấu hình trên một nền tảng; lắng nghe nhầm `authStateChanges()` khi cần biết token hết hạn/refresh; hoặc gọi thẳng `FirebaseAuth.instance` trong Widget khiến màn hình không thể test độc lập và lộ thông báo lỗi thô bằng tiếng Anh của SDK cho người dùng.
---

# Firebase Setup and Authentication

## Vấn đề cần giải quyết

Trước khi gọi bất kỳ dịch vụ Firebase nào (Firestore, FCM, Crashlytics), ứng dụng phải hoàn tất hai việc nền tảng: **liên kết đúng cấu hình dự án Firebase cho từng hệ điều hành đích** và **quản lý danh tính người dùng (`uid` + ID token)**.

Nếu cấu hình và dùng theo lối chắp vá, lập trình viên thường gặp bốn vấn đề:

1. **Cấu hình thủ công dễ sai lệch:** Tải riêng `google-services.json` cho Android, `GoogleService-Info.plist` cho iOS, copy đoạn script cho Web — chỉ cần sai `applicationId` hoặc quên tạo một môi trường `dev` tách biệt là dữ liệu thử nghiệm ghi thẳng vào production.
2. **Dùng sai Stream trạng thái đăng nhập:** Dùng `userChanges()` khi chỉ cần biết đăng nhập/đăng xuất làm Router chạy lại liên tục mỗi lần cập nhật ảnh đại diện; ngược lại dùng `authStateChanges()` khi cần lấy lại ID token mới vừa được làm mới.
3. **Mất dữ liệu khi khách dùng thử đăng ký tài khoản thật:** Cho người dùng dùng thử dạng ẩn danh (Anonymous Auth), tới lúc họ đăng ký bằng Google/Email lại gọi `signIn...` tạo một `uid` hoàn toàn mới khiến toàn bộ dữ liệu tạo trước đó bị bỏ rơi.
4. **Phụ thuộc trực tiếp vào server thật lúc dev/test:** Mỗi lần test lại phải tạo email giả trên Firebase Console hoặc xóa tay tài khoản trên dashboard.

**FlutterFire CLI** và **`firebase_auth`** giải quyết gọn cả phần cấu hình đa nền tảng lẫn vòng đời danh tính.

## Sau khi học xong

- Giải thích được vai trò của `flutterfire configure` trong việc tạo `firebase_options.dart` và cách `Firebase.initializeApp` hoạt động trên nhiều môi trường (dev/prod).
- Phân biệt được ba stream trạng thái của `FirebaseAuth` (`authStateChanges`, `idTokenChanges`, `userChanges`) để chọn đúng nguồn lắng nghe cho Router và Repository.
- Triển khai được AuthRepository bọc `FirebaseAuth` (đăng nhập, liên kết tài khoản ẩn danh sang tài khoản chính thức, chuyển đổi `FirebaseAuthException` thành `Result`).
- Áp dụng được Firebase Auth Emulator cục bộ để kiểm thử và phát triển tính năng xác thực mà không ảnh hưởng dữ liệu người dùng thật.

## Firebase Setup and Authentication là gì?

**FlutterFire Setup** là quy trình sử dụng **FlutterFire CLI** (`flutterfire configure`) để sinh tệp cấu hình Dart thống nhất `firebase_options.dart` chứa `FirebaseOptions` cho mọi nền tảng, còn **`firebase_auth`** là plugin quản lý danh tính người dùng, phiên đăng nhập và tự động cấp/làm mới **Firebase ID Token (JWT)** để các dịch vụ khác như Firestore và Cloud Functions xác thực quyền truy cập.

**Mental model: hộ chiếu dùng chung cho cả khu phức hợp Firebase.** Hãy xem `Firebase.initializeApp` là bước **nối cổng vào đúng tòa nhà** (`dev` hoặc `prod`), còn `FirebaseAuth` là **quầy cấp hộ chiếu (`uid` + JWT ID token)** — bạn không cần tự viết cơ chế refresh token như ở [5.1.3 Authentication and Token Handling](../../session_05/networking/authentication_tokens.md), vì SDK tự động gia hạn ID token và gắn kèm vào mọi yêu cầu sang Firestore hay Cloud Functions.

```mermaid
flowchart LR
    CLI["flutterfire configure"] --> Opts["lib/firebase_options.dart<br/>DefaultFirebaseOptions.currentPlatform"]
    Opts --> Init["Firebase.initializeApp(options: ...)"]
    Init --> Auth["FirebaseAuth SDK<br/>(Tự giữ & refresh ID Token)"]
    Auth -->|"authStateChanges() / idTokenChanges()"| Repo["AuthRepository (Bọc SDK)"]
    Repo --> UI["Router & ViewModel"]
    Auth -.->|"Đính kèm JWT tự động"| Services["Firestore & Cloud Functions"]
```

## Cách hoạt động

### 1. Cấu hình đa nền tảng với FlutterFire CLI

Thay vì tự tải tệp JSON/Plist và sửa file Gradle/Xcode thủ công, bạn cài đặt Firebase CLI và FlutterFire CLI một lần, sau đó chạy lệnh cấu hình ngay trong thư mục gốc dự án Flutter:

```bash
# Cài FlutterFire CLI toàn cục (yêu cầu đã đăng nhập `firebase login`)
dart pub global activate flutterfire_cli

# Liên kết app với Firebase project và tự tạo cấu hình Android, iOS, macOS, Web
flutterfire configure --project=my-app-dev --out=lib/firebase_options_dev.dart
```

Lệnh này tự động:
1. Đọc `applicationId` (Android) và `BUNDLE_ID` (iOS/macOS) từ cấu hình dự án hiện tại.
2. Đăng ký ứng dụng tương ứng trên Firebase Console, tải `google-services.json` / `GoogleService-Info.plist` vào đúng thư mục native và cập nhật Gradle plugin nếu cần.
3. Sinh tệp Dart chứa `DefaultFirebaseOptions.currentPlatform` để hàm `main()` khởi tạo trước `runApp`:

```dart
// main.dart — Khởi tạo Firebase trước khi chạy cây Widget
import 'package:firebase_core/firebase_core.dart';
import 'package:flutter/widgets.dart';
import 'firebase_options.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized(); // Bắt buộc trước khi gọi plugin native qua platform channel
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  runApp(const MyApp());
}
```

> [!NOTE]
> Các khóa như `apiKey` hay `appId` nằm trong `firebase_options.dart` **không phải bí mật backend** (chúng chỉ là định danh công khai để SDK biết kết nối tới đúng Firebase project). Bảo mật thực sự của Firebase nằm ở **Security Rules** (bài 7.1.2), **Firebase App Check** và kiểm tra `uid` ở phía server.

### 2. Phân biệt 3 Stream của `FirebaseAuth`

`FirebaseAuth` phát trạng thái người dùng qua ba `Stream<User?>` khác nhau. Chọn nhầm stream là nguồn gốc của tình trạng redirect lặp hoặc thiếu cập nhật UI:

| Stream | Khi nào phát sự kiện mới? | Dùng cho việc gì? |
|---|---|---|
| **`authStateChanges()`** | Chỉ khi có người dùng **đăng nhập** hoặc **đăng xuất** (`User` ↔ `null`) | **Điều hướng bảo vệ route** (chuyển giữa màn Login và Home) |
| **`idTokenChanges()`** | Đăng nhập, đăng xuất, **và khi ID token được refresh** (ví dụ sau đổi mật khẩu hoặc đổi custom claims) | Khi backend riêng cần lấy `await user.getIdToken()` mới nhất để gửi header |
| **`userChanges()`** | Mọi thay đổi của `authStateChanges`, `idTokenChanges`, **cộng thêm `updateDisplayName`, `updatePhotoURL`, `reload()`** | Hiển thị thông tin hồ sơ trên UI (Profile screen, Avatar ở AppBar) |

### 3. Bọc `FirebaseAuth` sau `AuthRepository` và xử lý lỗi sạch

Không ném thẳng `FirebaseAuthException` lên UI. Theo cùng chuẩn `Result` từ Session 05, tầng `AuthRepository` chuyển đổi ngoại lệ kỹ thuật của Firebase thành lỗi có nghĩa cho ứng dụng.

#### Ví dụ: đăng nhập và nâng cấp tài khoản ẩn danh không mất dữ liệu

**Bài toán:** Ứng dụng cho phép người dùng trải nghiệm ngay bằng tài khoản ẩn danh (*Sign in anonymously*) để tạo dữ liệu mẫu gắn với `uid`. Sau đó, khi họ chọn đăng ký chính thức bằng Email/Password (hoặc Google/Apple), hệ thống phải **liên kết thông tin đăng nhập mới vào chính `uid` đang có** thay vì tạo tài khoản mới làm mất hết dữ liệu vừa tạo.

**Luồng chạy:**

1. Khi người dùng chọn "Dùng thử ngay", `AuthRepository.signInGuest()` gọi `signInAnonymously()` để cấp một `uid` tạm thời.
2. Khi người dùng bấm "Lưu tài khoản với Email", `AuthRepository.upgradeGuestWithEmail(email, password)` tạo `EmailAuthProvider.credential(...)` và gọi `currentUser.linkWithCredential(credential)` — **giữ nguyên `uid` cũ** mà bổ sung phương thức đăng nhập email.
3. Nếu email đó đã tồn tại từ trước (`email-already-in-use`) hoặc mật khẩu quá yếu (`weak-password`), hàm bắt `FirebaseAuthException` theo mã `e.code` và trả về `Result.error(...)` với thông điệp thân thiện.

```mermaid
sequenceDiagram
    participant UI as GuestUpgradeScreen
    participant Repo as AuthRepository
    participant FA as FirebaseAuth SDK
    UI->>Repo: (1) signInGuest()
    Repo->>FA: signInAnonymously()
    FA-->>Repo: User(uid: "anon_42")
    UI->>Repo: (2) upgradeGuestWithEmail(email, pass)
    Repo->>FA: currentUser.linkWithCredential(credential)
    alt Liên kết thành công
        FA-->>Repo: User(uid: "anon_42", isAnonymous: false)
        Repo-->>UI: Result.ok(user)
    else Email đã dùng bởi tài khoản khác
        FA-->>Repo: (3) FirebaseAuthException(code: "credential-already-in-use")
        Repo-->>UI: Result.error("Email này đã gắn với tài khoản khác")
    end
```

**Code:**

```dart
// auth_repository.dart
import 'package:firebase_auth/firebase_auth.dart';

sealed class AuthResult<T> {
  const AuthResult();
}
final class AuthOk<T> extends AuthResult<T> {
  const AuthOk(this.value);
  final T value;
}
final class AuthErr<T> extends AuthResult<T> {
  const AuthErr(this.message);
  final String message;
}

class FirebaseAuthRepository {
  FirebaseAuthRepository({FirebaseAuth? auth}) : _auth = auth ?? FirebaseAuth.instance;
  final FirebaseAuth _auth;

  Stream<String?> watchCurrentUserId() {
    return _auth.authStateChanges().map((user) => user?.uid);
  }

  Future<AuthResult<String>> signInGuest() async {
    try {
      final cred = await _auth.signInAnonymously(); // (1) Cấp uid tạm thời
      return AuthOk(cred.user!.uid);
    } on FirebaseAuthException catch (e) {
      return AuthErr(_mapAuthError(e.code));
    }
  }

  Future<AuthResult<String>> upgradeGuestWithEmail(String email, String password) async {
    final user = _auth.currentUser;
    if (user == null) return const AuthErr('Chưa có phiên dùng thử để nâng cấp');
    try {
      final credential = EmailAuthProvider.credential(email: email, password: password);
      final linked = await user.linkWithCredential(credential); // (2) Giữ nguyên uid cũ
      return AuthOk(linked.user!.uid);
    } on FirebaseAuthException catch (e) {
      return AuthErr(_mapAuthError(e.code)); // (3) Đổi lỗi kỹ thuật sang thông điệp rõ nghĩa
    }
  }

  String _mapAuthError(String code) => switch (code) {
    'credential-already-in-use' || 'email-already-in-use' => 'Email này đã được sử dụng cho tài khoản khác.',
    'weak-password' => 'Mật khẩu quá yếu (cần tối thiểu 6 ký tự).',
    'invalid-email' => 'Định dạng email không hợp lệ.',
    'network-request-failed' => 'Không có kết nối mạng. Vui lòng thử lại.',
    _ => 'Xác thực thất bại ($code).',
  };
}
```

**Kết quả:** Sau khi `upgradeGuestWithEmail` thành công, `linked.user!.uid` vẫn là `"anon_42"` giống hệt lúc dùng thử, còn `isAnonymous` đổi thành `false`. Toàn bộ tài liệu gắn với `uid = "anon_42"` trong Firestore vẫn thuộc quyền sở hữu của người dùng đó.

### 4. Kiểm thử với Firebase Auth Emulator

Khi phát triển hoặc chạy integration test, bạn có thể trỏ `FirebaseAuth` vào **Firebase Local Emulator Suite** chạy ngay trên máy cá nhân (tạo/xóa user, kiểm tra email xác nhận giả lập mà không tốn quota hay làm bẩn dữ liệu thật):

```dart
// Chỉ kết nối Emulator trong bản debug khi có cờ --dart-define=USE_FIREBASE_EMULATOR=true
if (kDebugMode && const bool.fromEnvironment('USE_FIREBASE_EMULATOR')) {
  final host = Platform.isAndroid ? '10.0.2.2' : 'localhost';
  await FirebaseAuth.instance.useAuthEmulator(host, 9099);
}
```

## Ví dụ thực tế

1. **Tách môi trường `dev` và `prod` khi dùng FlutterFire:** Chạy `flutterfire configure` hai lần với `--out=lib/firebase_options_dev.dart` và `--out=lib/firebase_options_prod.dart`, rồi chọn file `FirebaseOptions` tương ứng theo flavor trong `main_development.dart` và `main_production.dart` (tương tự cách `compass_app` tách entrypoint; flavor học ở [12.1.1 Flavors and Environments](../../session_12/release/flavors_environments.md)):

```dart
// main_development.dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(options: DevFirebaseOptions.currentPlatform);
  runApp(const MyApp());
}
```

2. **Lấy ID Token để gửi sang backend REST tự viết:** Khi backend tự viết dùng Firebase Auth làm nhà cung cấp danh tính (thay cho tự quản lý OAuth ở [5.1.3 Authentication and Token Handling](../../session_05/networking/authentication_tokens.md)), interceptor Dio chỉ cần gọi `await FirebaseAuth.instance.currentUser?.getIdToken()` — SDK tự trả token từ cache nếu còn hạn hoặc tự làm mới ngầm nếu sắp hết hạn.

## Khi nào nên và không nên dùng

- **Nên dùng `firebase_auth`** khi cần dựng nhanh đầy đủ phương thức đăng nhập (Email, Google, Apple, Phone OTP, Anonymous) có sẵn quản lý phiên và tự động làm mới token tích hợp liền mạch với Firestore/Functions.
- **Không nên dùng `firebase_auth`** nếu dự án bắt buộc sử dụng hệ thống định danh OIDC/SAML nội bộ có yêu cầu luồng tùy biến đặc thù hoàn toàn ngoài Firebase (lúc đó quay về OAuth 2.0 + PKCE ở [5.1.3 Authentication and Token Handling](../../session_05/networking/authentication_tokens.md)).

## Sai lầm thường gặp

1. **Quên `WidgetsFlutterBinding.ensureInitialized()` trước `Firebase.initializeApp()`:** App văng lỗi binding ngay lúc khởi động vì plugin channel chưa sẵn sàng.
2. **Dùng `localhost` cho Emulator khi chạy trên Android Emulator:** Bên trong Android Emulator, `localhost` trỏ vào chính thiết bị ảo Android chứ không phải máy tính chủ đang chạy Firebase Emulator. **Cách sửa:** Dùng `10.0.2.2` trên Android Emulator (và `localhost` trên iOS Simulator / macOS).
3. **Tin vào thông tin user lưu ở client hoặc quên bật Email Enumeration Protection:** Với các ứng dụng mới, Firebase mặc định bật *Email Enumeration Protection* khiến lỗi đăng nhập sai email/sai mật khẩu gộp chung thành mã `'invalid-credential'` thay vì tách `'user-not-found'` và `'wrong-password'`. Đừng viết code `switch` chỉ chờ hai mã cũ mà bỏ qua `'invalid-credential'`.
4. **Dùng `FirebaseAuth.instance.currentUser` làm nguồn sự thật duy nhất ngay lúc app khởi động mà chưa đợi `authStateChanges().first`:** Trên một số nền tảng (đặc biệt Flutter Web), SDK cần vài chục mili-giây khôi phục phiên từ IndexedDB nên `currentUser` có thể tạm thời là `null` ở khung hình đầu tiên.

## Trade-offs

- **Tiện lợi phát triển nhanh vs phụ thuộc nhà cung cấp (Vendor Lock-in):** `firebase_auth` giúp bỏ qua toàn bộ hạ tầng cấp/thu hồi JWT và tích hợp OTP/OAuth, nhưng khiến danh tính người dùng (`uid` và danh sách tài khoản) nằm trong hệ sinh thái Firebase; cần bọc sau `AuthRepository` interface để giảm chi phí chuyển đổi nếu sau này đổi hệ thống auth.
- **FlutterFire CLI tạo file native & cấu hình theo flavor:** Dự án có nhiều flavor cần truyền thêm cờ `--android-package-name`, `--ios-bundle-id` cho mỗi flavor khi chạy `flutterfire configure` để file không ghi đè lẫn nhau.

## Lịch sử phát triển

Trước năm 2021, tích hợp Firebase vào Flutter đòi hỏi thao tác thủ công nhiều bước dễ lỗi trong `build.gradle`, `AppDelegate.swift` và `Info.plist`. Từ bộ **FlutterFire 2.0 (cuối 2021)**, Google phát hành **FlutterFire CLI** (`flutterfire configure`) cùng chuẩn khởi tạo bằng Dart qua `firebase_options.dart`, thống nhất một cấu hình duy nhất cho cả Mobile, Web và Desktop. Từ `firebase_auth` v4–v5, bộ API chuyển hoàn toàn sang null-safety chuẩn Dart 3 và bổ sung hỗ trợ cấu hình *Email Enumeration Protection* mặc định của Firebase.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [Session 07 Overview](../index.md), [1.3.1 Futures and Async/Await](../../session_01/async/futures_async_await.md), [1.3.2 Streams](../../session_01/async/streams.md).
- **Liên quan trực tiếp:**
  - [5.1.3 Authentication and Token Handling](../../session_05/networking/authentication_tokens.md): so sánh tự quản JWT/OAuth PKCE với để `FirebaseAuth` lo vòng đời token.
  - [7.1.5 Crashlytics and Analytics](crashlytics_analytics.md): gắn `uid` ẩn danh vào báo cáo crash.
- **Học tiếp theo lộ trình:** [7.1.2 Firestore](firestore.md) (dùng `request.auth.uid` trong Security Rules).

## Tham khảo

- [Add Firebase to your Flutter app (FlutterFire CLI)](https://firebase.google.com/docs/flutter/setup), firebase.google.com.
- [Firebase Authentication for Flutter](https://firebase.google.com/docs/auth/flutter/start), firebase.google.com.
- [Connect your app to the Authentication Emulator](https://firebase.google.com/docs/emulator-suite/connect_auth), firebase.google.com.
