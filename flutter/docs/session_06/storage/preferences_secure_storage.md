---
id: flutter.storage.preferences_secure_storage
title: SharedPreferences and Secure Storage
summary: Lưu trữ dữ liệu key-value nhẹ và thông tin bí mật trong Flutter thông qua `shared_preferences` (phân biệt `SharedPreferences` cũ với `SharedPreferencesAsync` và `SharedPreferencesWithCache`) và `flutter_secure_storage` (mã hóa bằng iOS Keychain và Android Keystore). Nắm rõ cách chọn đúng loại storage, tránh bẫy stale cache giữa các isolate, bẫy Keychain còn sót sau gỡ app và lỗi Auto Backup trên Android.
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 22 phút
tags: [flutter, session-06, storage, shared-preferences, secure-storage, keychain, keystore]
prerequisites: [flutter.session06.overview, flutter.async.futures_async_await]
related: [flutter.async.isolates, flutter.styling.material_cupertino, flutter.styling.localization_i18n, flutter.networking.authentication_tokens, flutter.storage.sqlite_drift_hive]
learning_outcomes:
  - Phân biệt được ba API của `shared_preferences` (`SharedPreferences` cũ, `SharedPreferencesAsync`, `SharedPreferencesWithCache`) và chọn đúng API khi app có nhiều isolate.
  - Giải thích được cơ chế bảo mật của `flutter_secure_storage` trên iOS Keychain và Android Keystore, bao gồm thay đổi bỏ `EncryptedSharedPreferences`.
  - Triển khai được lớp lưu trữ cài đặt giao diện/ngôn ngữ và token xác thực sạch sẽ tách khỏi UI widget.
  - Nhận diện được các bẫy thực tế như dữ liệu Keychain còn tồn tại sau khi xóa app, lỗi `BadPaddingException` do Android Auto Backup, và lưu dữ liệu quá lớn vào Preferences.
knowledge_gap: >
  Dùng nhầm `SharedPreferences` cho dữ liệu nhạy cảm khiến token nằm dạng plain text trên máy đã root hoặc trong bản backup; dùng `SharedPreferences.getInstance()` cũ cùng lúc với background isolate làm hai isolate đọc ra hai giá trị lệch nhau vì cache trong RAM; quên tắt Android Auto Backup cho file mã hóa khiến app crash ngay khi người dùng đổi máy mới.
---

# SharedPreferences and Secure Storage

## Vấn đề cần giải quyết

Mọi ứng dụng đều cần giữ lại các mảnh thông tin nhỏ giữa các lần tắt/mở app: người dùng đang chọn giao diện Sáng hay Tối, ngôn ngữ Tiếng Việt hay Tiếng Anh, đã xem màn hình hướng dẫn chưa, hay chuỗi `refresh_token` để tự đăng nhập lại.

Tuy nhiên, nếu gom tất cả vào một chỗ hoặc dùng sai API mặc định, lập trình viên thường vướng bốn lỗi nghiêm trọng:

1. **Lộ thông tin nhạy cảm:** Lưu token đăng nhập hoặc PIN bằng `shared_preferences` — thực chất chỉ ghi ra tệp XML (`SharedPreferences`) hoặc `plist` (`NSUserDefaults`) không mã hóa, đọc được trực tiếp trên máy đã root/jailbreak hoặc trích xuất từ bản sao lưu.
2. **Dữ liệu bị lệch giữa các Isolate:** API `SharedPreferences.getInstance()` cũ đọc toàn bộ file lên bộ nhớ RAM một lần rồi cache lại. Nếu một background isolate (như FCM background handler hay worker [1.3.3 Isolates](../../session_01/async/isolates.md)) ghi giá trị mới xuống đĩa, main isolate vẫn đọc giá trị cũ trong cache.
3. **Crash sau khi cài lại app từ bản sao lưu Android:** Android Auto Backup đồng bộ file chứa dữ liệu đã mã hóa sang máy mới, nhưng khóa giải mã nằm trong Android Keystore **không được sao lưu theo** → lần đầu mở app trên máy mới ném lỗi giải mã và treo ở màn hình khởi động.
4. **Dữ liệu "ma" trên iOS:** Người dùng xóa app đi cài lại để đăng nhập tài khoản mới, nhưng bất ngờ thấy app vẫn tự nhận lại token cũ nằm trong iOS Keychain.

## Sau khi học xong

- Phân biệt được ba API của `shared_preferences` (`SharedPreferences` cũ, `SharedPreferencesAsync`, `SharedPreferencesWithCache`) và chọn đúng API khi app có nhiều isolate.
- Giải thích được cơ chế bảo mật của `flutter_secure_storage` trên iOS Keychain và Android Keystore, bao gồm thay đổi bỏ `EncryptedSharedPreferences`.
- Triển khai được lớp lưu trữ cài đặt giao diện/ngôn ngữ và token xác thực sạch sẽ tách khỏi UI widget.
- Nhận diện được các bẫy thực tế như dữ liệu Keychain còn tồn tại sau khi xóa app, lỗi `BadPaddingException` do Android Auto Backup, và lưu dữ liệu quá lớn vào Preferences.

## SharedPreferences and Secure Storage là gì?

**`shared_preferences`** là plugin lưu trữ các cặp key-value đơn giản không nhạy cảm (kiểu `bool`, `int`, `double`, `String`, `List<String>`) xuống vùng cấu hình mặc định của từng hệ điều hành; còn **`flutter_secure_storage`** là plugin lưu trữ chuỗi khóa-giá trị **được mã hóa bởi phần cứng/hệ điều hành** (iOS Keychain và Android Keystore) dành cho bí mật của người dùng.

**Mental model: bảng ghi chú dán tủ lạnh vs két sắt cá nhân.** Hãy xem `shared_preferences` như **tờ ghi chú dán trên tủ lạnh** — cực nhanh để liếc xem hôm nay chọn chữ to hay nhỏ, chế độ tối hay sáng, nhưng ai đi ngang mở cửa cũng đọc được; còn `flutter_secure_storage` là **két sắt dùng vân tay/chip bảo mật của thiết bị** — chậm hơn một chút khi mở khóa nhưng bắt buộc phải dùng để cất chìa khóa nhà (token, secret).

```mermaid
flowchart TB
    App["Ứng dụng Flutter"] --> D{"Dữ liệu có nhạy cảm\n(token, key, secret)?"}
    D -- "Không (Theme, Locale, Cờ)" --> SP["shared_preferences<br/>NSUserDefaults (iOS) / SharedPreferences XML (Android)"]
    D -- "Có (Access/Refresh Token, PIN)" --> SS["flutter_secure_storage<br/>Keychain (iOS) / Keystore + AES-GCM (Android)"]
```

## Cách hoạt động

### 1. Ba bộ API của `shared_preferences`: vì sao có `SharedPreferencesAsync`?

Trong nhiều năm, `shared_preferences` chỉ có lớp `SharedPreferences.getInstance()`. Tuy nhiên, lớp cũ này tải toàn bộ key của app vào một `Map` trong RAM khi khởi động và phục vụ hàm đọc (`getString`, `getBool`) một cách đồng bộ. Cách này gây ra hai vấn đề:
- Khi file lớn dần, app khởi động chậm vì phải đọc toàn bộ XML/`plist` ngay lập tức.
- Nếu native code hoặc một background isolate khác sửa dữ liệu trên đĩa, cache trong RAM của main isolate không biết để cập nhật (dù gọi `reload()` vẫn dễ trễ hoặc xung đột).

Từ `shared_preferences` 2.3.0 trở đi, Flutter team khuyến nghị chuyển sang **hai API mới**:

| API | Cơ chế đọc/ghi | Đồng bộ đa Isolate | Khi nào nên chọn |
|---|---|---|---|
| **`SharedPreferences` (cũ)** | Cache toàn bộ file vào RAM lúc `getInstance()` | **Kém** — dễ đọc dữ liệu cũ | Chỉ dùng để bảo trì code cũ |
| **`SharedPreferencesAsync`** | Gọi thẳng xuống platform channel mỗi lần đọc/ghi, **không giữ cache RAM** | **Tốt** — luôn đọc dữ liệu mới nhất trên đĩa | **Khuyên dùng mặc định**, đặc biệt khi dùng với Isolate / WorkManager |
| **`SharedPreferencesWithCache`** | Chỉ cache tập key cho phép (`allowList`), cho phép đọc **đồng bộ** sau khi khởi tạo | Không tự đồng bộ giữa isolate | Khi UI cần đọc đồng bộ tức thì vài key cài đặt cụ thể |

#### Ví dụ: lưu tùy chọn giao diện và ngôn ngữ bằng `SharedPreferencesAsync`

**Bài toán:** Ở [3.2.1 Material 3 and Cupertino Styling](../../session_03/styling/material_cupertino_styling.md) và [3.2.3 Localization and Internationalization](../../session_03/styling/localization_i18n.md), người dùng chọn chế độ sáng/tối (`ThemeMode`) và ngôn ngữ (`Locale`), nhưng khi tắt app mở lại thì bị mất. Ta cần một lớp `SettingsStorage` lưu và khôi phục hai giá trị đó sạch sẽ bằng `SharedPreferencesAsync`.

**Luồng chạy:**

1. `SettingsStorage` khởi tạo một instance `SharedPreferencesAsync()` (không cần `await getInstance()` như API cũ).
2. Khi người dùng đổi theme hoặc ngôn ngữ, ViewModel gọi `saveThemeMode()` / `saveLocaleCode()` để ghi bất đồng bộ thẳng xuống platform storage.
3. Khi app khởi động lại, `loadSettings()` đọc song song hai key bằng `Future.wait` để khôi phục `ThemeMode` và `Locale` trước khi dựng màn hình chính.

```mermaid
sequenceDiagram
    participant VM as SettingsViewModel
    participant Store as SettingsStorage
    participant SP as SharedPreferencesAsync
    participant OS as iOS/Android Disk
    VM->>Store: (1) Khởi tạo SettingsStorage
    VM->>Store: (2) saveThemeMode(ThemeMode.dark)
    Store->>SP: setString('theme_mode', 'dark')
    SP->>OS: Ghi thẳng xuống đĩa (không stale cache)
    Note over VM,OS: Lần mở app kế tiếp
    VM->>Store: (3) loadSettings()
    Store->>SP: getString('theme_mode') & getString('locale_code')
    SP->>OS: Đọc trực tiếp từ đĩa
    OS-->>VM: Trả về ThemeMode.dark & Locale('vi')
```

**Code:**

```dart
// settings_storage.dart
import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';

class AppSettings {
  const AppSettings({required this.themeMode, this.localeCode});
  final ThemeMode themeMode;
  final String? localeCode;
}

class SettingsStorage {
  SettingsStorage({SharedPreferencesAsync? prefs})
      : _prefs = prefs ?? SharedPreferencesAsync(); // (1) Không cần await getInstance()

  static const _keyThemeMode = 'app_theme_mode';
  static const _keyLocale = 'app_locale_code';

  final SharedPreferencesAsync _prefs;

  Future<void> saveThemeMode(ThemeMode mode) {
    return _prefs.setString(_keyThemeMode, mode.name); // (2) Ghi thẳng xuống platform
  }

  Future<void> saveLocaleCode(String? languageCode) {
    if (languageCode == null) return _prefs.remove(_keyLocale);
    return _prefs.setString(_keyLocale, languageCode);
  }

  Future<AppSettings> loadSettings() async {
    final (themeName, localeCode) = await ( // (3) Đọc song song hai key từ đĩa
      _prefs.getString(_keyThemeMode),
      _prefs.getString(_keyLocale),
    ).wait;

    final themeMode = ThemeMode.values.firstWhere(
      (m) => m.name == themeName,
      orElse: () => ThemeMode.system,
    );
    return AppSettings(themeMode: themeMode, localeCode: localeCode);
  }
}
```

**Kết quả:** Chọn Dark Mode và tiếng Việt, tắt hẳn ứng dụng rồi mở lại — `loadSettings()` khôi phục đúng `ThemeMode.dark` và `localeCode: 'vi'`. Khi một isolate nền cũng dùng `SharedPreferencesAsync` đọc cùng key, giá trị nhận được luôn đồng bộ với đĩa.

### 2. Cơ chế mã hóa của `flutter_secure_storage` theo từng nền tảng

`flutter_secure_storage` chỉ lưu kiểu `String`, nhưng phía dưới gọi trực tiếp hệ thống bảo mật phần cứng/hệ điều hành:

- **Trên iOS / macOS (Keychain Services):**
  - Dữ liệu được mã hóa và lưu vào **Keychain** của thiết bị.
  - Có thể kiểm soát khi nào ứng dụng được phép giải mã bằng tham số `AppleOptions(accessibility: KeychainAccessibility.first_unlock_this_device)`: ví dụ `first_unlock_this_device` cho phép đọc token ngay cả khi app được đánh thức ngầm ở nền sau lần mở khóa đầu tiên, đồng thời không đồng bộ sang thiết bị khác qua iCloud Keychain.
  - **Đặc điểm quan trọng của iOS:** Khác với thư mục sandbox bị xóa sạch khi gỡ app, **dữ liệu trong Keychain vẫn tồn tại trên máy sau khi người dùng xóa app**. Để xóa sạch token của lần cài đặt trước, nhiều app kết hợp một cờ `has_run_before` trong `shared_preferences` (thứ *chắc chắn bị xóa* khi gỡ app): nếu cờ chưa tồn tại lúc khởi động, chủ động gọi `secureStorage.deleteAll()`.
- **Trên Android (Android Keystore + AES-GCM):**
  - Trước bản `flutter_secure_storage` 10.0.0, plugin dựa vào `EncryptedSharedPreferences` của Jetpack Security — nhưng thư viện Jetpack này đã bị Google **deprecate**.
  - Từ `flutter_secure_storage` **10.0.0 trở lên**, plugin mặc định tự quản lý cặp khóa RSA OAEP lưu trong **Android Keystore** (được chip bảo mật TEE/StrongBox bảo vệ) để bọc một khóa đối xứng AES, rồi dùng **AES-GCM** mã hóa từng giá trị lưu xuống tệp `SharedPreferences` riêng.
  - **Bẫy Android Auto Backup:** Mặc định từ Android 6.0+, hệ thống tự động sao lưu file `SharedPreferences` lên Google Drive, nhưng **không sao lưu khóa trong Android Keystore**. Khi người dùng chuyển sang điện thoại mới hoặc cài lại từ backup, file mã hóa được tải về nhưng khóa giải mã không còn → gọi `read()` ném `BadPaddingException`. Giải pháp bắt buộc là loại trừ file của `flutter_secure_storage` trong cấu hình backup hoặc bắt lỗi giải mã để xóa sạch và yêu cầu đăng nhập lại.

```xml
<!-- android/app/src/main/res/xml/backup_rules.xml (Android <= 11) -->
<full-backup-content>
    <exclude domain="sharedpref" path="FlutterSecureStorage"/>
</full-backup-content>
```

```xml
<!-- android/app/src/main/res/xml/data_extraction_rules.xml (Android 12+) -->
<data-extraction-rules>
    <cloud-backup>
        <exclude domain="sharedpref" path="FlutterSecureStorage"/>
    </cloud-backup>
</data-extraction-rules>
```

### 3. So sánh nhanh: Đặt dữ liệu ở đâu?

| Dữ liệu | `shared_preferences` | `flutter_secure_storage` | Lý do |
|---|---|---|---|
| `theme_mode`, `locale`, `onboarding_seen` | **Đúng** | Không cần | Không bí mật, cần đọc nhanh |
| `access_token`, `refresh_token`, `api_secret` | **Sai (lỗ hổng bảo mật)** | **Đúng** | Phải mã hóa bằng Keychain/Keystore |
| Hàng trăm bản ghi tin nhắn, sản phẩm | **Sai** | **Sai** | Phải dùng SQLite/Drift ([6.1.2](sqlite_drift_hive.md)) |

## Ví dụ thực tế

1. **Lưu và xóa sạch token an toàn sau cài lại app (kết hợp [5.1.3 Authentication and Token Handling](../../session_05/networking/authentication_tokens.md)):**

```dart
// token_vault.dart — Xử lý cả cờ cài mới trên iOS lẫn lỗi giải mã backup trên Android
class TokenVault {
  TokenVault(this._secure, this._prefs);

  final FlutterSecureStorage _secure;
  final SharedPreferencesAsync _prefs;

  Future<void> clearStaleKeychainOnFreshInstall() async {
    final initialized = await _prefs.getBool('app_initialized') ?? false;
    if (!initialized) {
      await _secure.deleteAll(); // Xóa token còn sót trong Keychain iOS từ lần cài trước
      await _prefs.setBool('app_initialized', true);
    }
  }

  Future<String?> readRefreshTokenSafely() async {
    try {
      return await _secure.read(key: 'refresh_token');
    } catch (_) {
      await _secure.deleteAll(); // Phục hồi sạch nếu gặp BadPaddingException sau restore backup
      return null;
    }
  }
}
```

2. **Kiểm thử Unit Test không cần thiết bị thật:** Đóng gói `SharedPreferencesAsync` và `FlutterSecureStorage` sau interface của Repository/Service (hoặc dùng `SharedPreferencesAsyncPlatform.instance` giả lập trong `flutter_test`), giúp chạy test token và settings nhanh trong vài mili-giây.

## Khi nào nên và không nên dùng

- **Nên dùng `SharedPreferencesAsync` / `WithCache`** cho cài đặt người dùng, trạng thái UI nhỏ gọn, cờ tính năng (feature flags) dạng key-value độc lập.
- **Nên dùng `flutter_secure_storage`** cho token OAuth/JWT, khóa mã hóa database (như passphrase của SQLCipher), thông tin đăng nhập sinh trắc học.
- **Không nên dùng cả hai** để lưu danh sách hàng trăm phần tử hay chuỗi JSON vài trăm KB (như cache danh mục sản phẩm): mỗi lần đọc/ghi đều phải serialize/deserialize và giải mã toàn bộ chuỗi đó, gây chậm và tốn pin — chuyển sang [6.1.2 SQLite, Drift and Hive](sqlite_drift_hive.md).

## Sai lầm thường gặp

1. **Trộn lẫn API cũ `SharedPreferences` và API mới `SharedPreferencesAsync` cùng trỏ một key:** API cũ mặc định thêm tiền tố `flutter.` vào tên key trên nền tảng, còn `SharedPreferencesAsync` có cấu hình độc lập (và dùng bộ lưu khác trên một số nền tảng). **Cách sửa:** Khi nâng cấp từ bản cũ, dùng hàm `migrateLegacySharedPreferencesToSharedPreferencesAsyncIfNecessary` đi kèm package trước khi đọc bằng API mới.
2. **Lưu token bằng `shared_preferences` vì nghĩ app mình "đã đóng gói Release":** Trên Android, chỉ cần bật `adb backup` (khi chưa tắt) hoặc chạy trên máy đã root là đọc nguyên văn `FlutterSharedPreferences.xml`. **Cách sửa:** Luôn đặt token trong `flutter_secure_storage`.
3. **Bật `resetOnError: true` hoặc bỏ qua ngoại lệ một cách thầm lặng mà không đăng xuất:** Cần xóa sạch khóa hỏng và đưa người dùng về luồng đăng nhập rõ ràng thay vì để app gửi token `null` liên tục gây lỗi 401 dây chuyền.
4. **Dùng `SharedPreferencesWithCache` với `allowList: null` trên app lớn:** Bỏ trống `allowList` vô hiệu hóa lợi ích lọc key và lại kéo toàn bộ dữ liệu vào RAM như API cũ. Luôn liệt kê rõ danh sách key được phép cache.

## Trade-offs

- **Tốc độ của `flutter_secure_storage` vs `shared_preferences`:** Đọc/ghi Keychain/Keystore tốn chi phí mã hóa/giải mã (thường vài mili-giây mỗi lần gọi qua platform channel). Trong thực tế, chỉ đọc token từ Secure Storage một lần lúc khởi động hoặc khi refresh, rồi giữ bản sao ngắn hạn trong RAM của `AuthRepository` để tránh giải mã lại mỗi request.
- **`SharedPreferencesAsync` luôn là bất đồng bộ (`Future`):** Không thể đọc đồng bộ ngay trong hàm `build()` của Widget — đây thực chất là thói quen tốt vì buộc bạn tách bước đọc dữ liệu vào Repository/ViewModel trước khi dựng UI.

## Lịch sử phát triển

`shared_preferences` là một trong những plugin đầu tiên của Flutter (2017), ban đầu sao chép mô hình cache đồng bộ của `SharedPreferences` Android. Sau nhiều năm phát sinh lỗi đồng bộ đa isolate (đặc biệt khi kết hợp với `firebase_messaging` và WorkManager), đội ngũ Flutter phát hành **`SharedPreferencesAsync`** và **`SharedPreferencesWithCache`** (từ v2.3.0, 2024) gần với triết lý bất đồng bộ của Jetpack `DataStore`. Với `flutter_secure_storage`, bước ngoặt lớn nhất diễn ra ở **v10.0.0** khi chuyển khỏi `EncryptedSharedPreferences` (đã bị AndroidX Security ngừng phát triển/deprecate) sang cơ chế RSA + AES-GCM tự quản trên Android Keystore.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [Session 06 Overview](../index.md), [1.3.1 Futures and Async/Await](../../session_01/async/futures_async_await.md).
- **Liên quan trực tiếp:**
  - [1.3.3 Isolates](../../session_01/async/isolates.md): lý do `SharedPreferencesAsync` cần thiết khi gọi plugin từ background isolate.
  - [3.2.1 Material 3 and Cupertino Styling](../../session_03/styling/material_cupertino_styling.md) và [3.2.3 Localization and Internationalization](../../session_03/styling/localization_i18n.md): lưu bền vững lựa chọn `ThemeMode` và `Locale`.
  - [5.1.3 Authentication and Token Handling](../../session_05/networking/authentication_tokens.md): lưu trữ access/refresh token an toàn.
- **Học tiếp theo lộ trình:** [6.1.2 SQLite, Drift and Hive](sqlite_drift_hive.md) cho dữ liệu có cấu trúc và cache offline.

## Tham khảo

- [Store key-value data on disk](https://docs.flutter.dev/cookbook/persistence/key-value), docs.flutter.dev.
- [shared_preferences](https://pub.dev/packages/shared_preferences), pub.dev (tài liệu về `SharedPreferencesAsync`, `SharedPreferencesWithCache` và migration từ bản cũ).
- [flutter_secure_storage](https://pub.dev/packages/flutter_secure_storage), pub.dev (cấu hình Android `backup_rules.xml` / `data_extraction_rules.xml`, iOS `KeychainAccessibility`).
