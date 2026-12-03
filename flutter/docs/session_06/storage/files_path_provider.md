---
id: flutter.storage.files_path_provider
title: File System and Path Provider
summary: Làm việc với hệ thống tệp cục bộ trong Flutter bằng `path_provider` (xác định đúng thư mục Documents, Application Support, Temporary/Cache theo quy tắc sandbox của từng hệ điều hành) kết hợp `dart:io` (`File`, `Directory`, `Stream` đọc ghi tệp lớn, `package:path`) và kỹ thuật ghi nguyên tử (atomic write) tránh hỏng tệp khi tắt app đột ngột.
status: reviewing
difficulty: intermediate
depth: standard
estimated_reading_time: 18 phút
tags: [flutter, session-06, storage, files, path-provider, dart-io, streams]
prerequisites: [flutter.session06.overview, flutter.async.streams]
related: [flutter.storage.sqlite_drift_hive, flutter.styling.assets_fonts_images, flutter.networking.http_rest_dio]
learning_outcomes:
  - Phân biệt được mục đích, vòng đời và chính sách sao lưu iCloud/Google Drive của từng thư mục trong `path_provider` (Documents, Application Support, Temporary/Cache).
  - Triển khai được thao tác đọc, ghi tệp nhỏ và tệp lớn bằng `dart:io` (kết hợp `Stream` và `package:path`) mà không làm tràn RAM hay lỗi ký tự phân tách đường dẫn.
  - Áp dụng được kỹ thuật ghi nguyên tử (atomic write qua tệp tạm + rename) để tránh hỏng tệp khi app bị đóng đột ngột giữa chừng.
  - Nhận diện được các giới hạn sandbox trên iOS, Android và Flutter Web khi hiển thị ảnh bằng `Image.file` hoặc xuất tệp ra thư mục công cộng.
knowledge_gap: >
  Hard-code đường dẫn chuỗi hoặc lưu file nhầm thư mục khiến dữ liệu quan trọng bị hệ điều hành tự động xóa sạch (nếu đặt vào `TemporaryDirectory`), hoặc bị App Store từ chối duyệt vì đẩy cả trăm MB cache vào `Documents` làm phình dung lượng sao lưu iCloud của người dùng; đọc toàn bộ file lớn bằng `readAsBytes()` gây văng lỗi hết RAM; ghi đè trực tiếp lên file cấu hình đang mở làm file bị cắt nửa chừng khi crash.
---

# File System and Path Provider

## Vấn đề cần giải quyết

Ngoài các cặp key-value nhỏ và bảng dữ liệu trong SQLite, ứng dụng thường xuyên phải lưu tệp nhị phân hoặc tài liệu thô: ảnh đại diện tải về để dùng cho `Image.file`, tài liệu PDF người dùng tải để đọc trên máy bay, bản ghi âm, hoặc tệp xuất báo cáo JSON/CSV.

Tuy nhiên, làm việc trực tiếp với tệp trên thiết bị di động khác hẳn với viết script trên máy tính cá nhân:

1. **Sandbox chặt chẽ:** App trên iOS và Android bị nhốt trong thư mục riêng (sandbox); bạn không được phép tự viết thẳng vào `/data/...` hay `/var/...` bằng đường dẫn cố định.
2. **Đặt nhầm chỗ dẫn tới mất dữ liệu hoặc bị Store từ chối:** Lưu cơ sở dữ liệu vào thư mục `Temporary` thì hệ điều hành có thể xóa sạch bất cứ lúc nào khi thiếu bộ nhớ; ngược lại đổ hàng trăm MB file cache tải lại được vào `Documents` khiến iOS sao lưu toàn bộ lên iCloud và có nguy cơ bị Apple từ chối review (*iOS Data Storage Guidelines*).
3. **Tràn RAM hoặc hỏng tệp giữa chừng:** Gọi `file.readAsBytes()` cho một tệp video/backup 200 MB nạp thẳng vào heap gây crash Out-of-Memory; còn ghi đè trực tiếp lên tệp cũ nếu app bị tắt ngang sẽ để lại một tệp nửa vời bị hỏng cấu trúc.

Plugin **`path_provider`** kết hợp với **`dart:io`** và **`package:path`** giải quyết trọn vẹn bài toán này.

## Sau khi học xong

- Phân biệt được mục đích, vòng đời và chính sách sao lưu iCloud/Google Drive của từng thư mục trong `path_provider` (Documents, Application Support, Temporary/Cache).
- Triển khai được thao tác đọc, ghi tệp nhỏ và tệp lớn bằng `dart:io` (kết hợp `Stream` và `package:path`) mà không làm tràn RAM hay lỗi ký tự phân tách đường dẫn.
- Áp dụng được kỹ thuật ghi nguyên tử (atomic write qua tệp tạm + rename) để tránh hỏng tệp khi app bị đóng đột ngột giữa chừng.
- Nhận diện được các giới hạn sandbox trên iOS, Android và Flutter Web khi hiển thị ảnh bằng `Image.file` hoặc xuất tệp ra thư mục công cộng.

## File System and Path Provider là gì?

**`path_provider`** là plugin chính thức của Flutter dùng để truy vấn đường dẫn chuẩn tới các thư mục sandbox đặc thù do từng hệ điều hành cấp phát (Temporary, Application Support, Documents...), còn **`dart:io`** cung cấp các lớp `File`, `Directory` và luồng `Stream` để đọc, ghi và quản lý tệp thực tế tại các đường dẫn đó.

**Mental model: các ngăn tủ với quy định dọn dẹp khác nhau trong phòng riêng.** Hãy hình dung sandbox của app là **căn phòng riêng** mà `path_provider` chỉ cho bạn vị trí từng ngăn tủ: **ngăn Documents** là nơi cất tài liệu của chính người dùng (được nhân viên sao lưu giữ kỹ), **ngăn Application Support** là nơi cất máy móc/database nội bộ của app, còn **ngăn Temporary/Cache** là sọt giấy nháp — hết chỗ là hệ điều hành tự dọn không báo trước.

```mermaid
flowchart TB
    PP["path_provider"] --> Temp["getTemporaryDirectory()<br/>(Cache / Tạm — OS có thể tự xóa)"]
    PP --> Supp["getApplicationSupportDirectory()<br/>(Dữ liệu nội bộ app: .sqlite, config, hidden)"]
    PP --> Docs["getApplicationDocumentsDirectory()<br/>(Tài liệu do người dùng tạo — Sync iCloud/Backup)"]
    Docs --> IO["dart:io File / Directory<br/>+ package:path (p.join)"]
    Supp --> IO
    Temp --> IO
```

## Cách hoạt động

### 1. Bản đồ thư mục của `path_provider`

Chọn sai thư mục là lỗi phổ biến nhất khi lưu tệp trên mobile. Bảng dưới đây phân biệt chính xác từng hàm của `path_provider`:

| Hàm `path_provider` | Vị trí & ý nghĩa | Bị OS tự xóa khi thiếu chỗ? | Được sao lưu (iCloud/Backup)? | Dùng cho loại tệp nào? |
|---|---|---|---|---|
| **`getTemporaryDirectory()`** | Thư mục cache/tạm (`NSCachesDirectory` / `context.cacheDir`) | **Có** | Không | Ảnh thumbnail tải lại được, file giải nén tạm, file tải dở |
| **`getApplicationSupportDirectory()`** | Dữ liệu hỗ trợ nội bộ app (`NSApplicationSupportDirectory` / `filesDir`) | Không | Thường có (tùy cấu hình) | **File SQLite (`.sqlite`), chỉ mục tìm kiếm, log nội bộ** — user không thấy trực tiếp |
| **`getApplicationDocumentsDirectory()`** | Tài liệu người dùng trực tiếp tạo (`NSDocumentDirectory` / `app_flutter`) | Không | **Có** | File PDF/hồ sơ người dùng tải/xuất chủ động, dự án người dùng tạo |
| **`getApplicationCacheDirectory()`** | Tương tự thư mục cache riêng của ứng dụng (hỗ trợ đa nền tảng mới hơn) | **Có** | Không | Cache HTTP, cache ảnh tải từ mạng |
| **`getDownloadsDirectory()`** | Thư mục Downloads (chủ yếu Desktop; trên iOS/Android có thể trả `null`) | Không | Tùy OS | File xuất cho người dùng trên Windows/macOS/Linux |

> [!IMPORTANT]
> Luôn dùng `p.join(dir.path, 'invoices', '2026.pdf')` từ **`package:path`** thay vì tự nối chuỗi `'${dir.path}/invoices'` — tránh lỗi dấu phân tách `\` vs `/` trên Windows và xử lý đúng trường hợp đường dẫn kết thúc bằng `/` hoặc không.

### 2. Đọc ghi tệp nhỏ, tệp lớn bằng `Stream` và ghi nguyên tử (Atomic Write)

`dart:io` hỗ trợ hai nhóm API rõ rệt:
- **Tệp nhỏ (vài KB đến vài trăm KB):** `await file.readAsString()`, `await file.writeAsString(...)`, `await file.readAsBytes()`, `await file.writeAsBytes(...)` — đọc/ghi trọn một lần bằng Future.
- **Tệp lớn (hàng chục MB trở lên):** Dùng **`Stream`** ([1.3.2 Streams](../../session_01/async/streams.md)) qua `file.openRead()` (`Stream<List<int>>`) và `file.openWrite()` (`IOSink`) để xử lý từng khối (chunk) nhỏ mà mức RAM luôn cố định.
- **Ghi nguyên tử (Atomic Write):** Không ghi đè thẳng lên tệp đích quan trọng; hãy ghi vào tệp tạm cùng thư mục (`target.json.tmp`) kèm `flush: true`, sau đó gọi `await tempFile.rename(targetFile.path)` để thay thế tức thì ở mức hệ thống tệp.

#### Ví dụ: lưu ảnh tải về vào thư mục cache với Atomic Write để dùng cho `Image.file`

**Bài toán:** Màn hình chi tiết tải một ảnh hoặc bản vẽ kỹ thuật từ mạng về lưu cục bộ để hiển thị qua `Image.file` ([3.2.2 Assets, Fonts and Images](../../session_03/styling/assets_fonts_images.md)). Nếu app bị tắt giữa lúc đang ghi byte xuống đĩa, tệp ảnh bị hỏng nửa chừng sẽ khiến `Image.file` báo lỗi giải mã ở lần mở sau.

**Luồng chạy:**

1. Gọi `getApplicationCacheDirectory()` để lấy thư mục cache hợp lệ (có thể tải lại nên không đặt vào `Documents`), rồi dùng `p.join` tạo thư mục con `thumbnails/` nếu chưa có (`create(recursive: true)`).
2. Mở `IOSink` vào một tệp tạm `<cache>/thumbnails/<id>.png.tmp`, đẩy từng chunk byte từ `Stream` mạng vào rồi `flush()` và `close()`.
3. Gọi `tempFile.rename(finalPath)` để hoàn tất nguyên tử — tệp đích chỉ tồn tại khi toàn bộ byte đã ghi xong hoàn chỉnh.

```mermaid
sequenceDiagram
    participant Repo as MediaCacheRepository
    participant PP as path_provider
    participant Tmp as file.png.tmp
    participant Final as file.png (Đích)
    Repo->>PP: (1) getApplicationCacheDirectory()
    PP-->>Repo: /app_cache_dir
    Repo->>Tmp: (2) openWrite() ghi từng chunk Stream → flush → close
    Repo->>Final: (3) tempFile.rename(finalPath) (Atomic swap)
    Note over Final: Image.file(Final) chỉ thấy file hoàn chỉnh
```

**Code:**

```dart
// media_cache_repository.dart
import 'dart:io';
import 'package:path/path.dart' as p;
import 'package:path_provider/path_provider.dart';

class MediaCacheRepository {
  Future<File> saveImageStreamAtomically(
    String cacheKey,
    Stream<List<int>> byteStream,
  ) async {
    final cacheDir = await getApplicationCacheDirectory(); // (1) Đặt đúng vào Cache dir
    final folder = Directory(p.join(cacheDir.path, 'thumbnails'));
    if (!await folder.exists()) {
      await folder.create(recursive: true);
    }

    final finalPath = p.join(folder.path, '$cacheKey.png');
    final tempFile = File('$finalPath.tmp');

    final sink = tempFile.openWrite(); // (2) Ghi từng chunk từ Stream, không nạp cả file vào RAM
    try {
      await byteStream.pipe(sink);
    } catch (e) {
      await sink.close(); // Đóng file descriptor trước khi xóa trên Windows/OS chặt khóa file
      if (await tempFile.exists()) await tempFile.delete(); // Dọn file tạm nếu đứt kết nối
      rethrow;
    }

    return tempFile.rename(finalPath); // (3) Đổi tên nguyên tử khi đã ghi trọn vẹn
  }
}
```

**Kết quả:** Nếu kết nối mạng rớt giữa chừng, khối `catch` xóa sạch `.tmp`, tệp đích `finalPath` không bị tạo ở trạng thái dở dang; khi hoàn tất, `Image.file(savedFile)` hiển thị đúng ảnh đã lưu mà bộ nhớ RAM không tăng đột biến dù tệp lớn.

### 3. Giới hạn trên Flutter Web và lưu ra thư mục công cộng

- **Flutter Web:** Trình duyệt không có hệ thống tệp `dart:io` — gọi `File` từ `dart:io` hoặc `path_provider` trên Web sẽ ném `UnsupportedError`. Trên Web, phải kiểm tra `kIsWeb` và dùng cơ chế bộ nhớ trình duyệt (`IndexedDB` / `Blob` download) hoặc gói đa nền tảng như `cross_file` (`XFile`).
- **Thư mục công cộng (Ảnh trong Thư viện, Downloads trên Android/iOS):** `path_provider` chỉ trỏ vào vùng **nội bộ của app**; khi người dùng gỡ app, các tệp này bị xóa theo. Nếu muốn xuất hóa đơn PDF hay lưu ảnh cho người dùng mở bằng ứng dụng ngoài hoặc lưu vào Thư viện ảnh, hãy dùng hộp thoại chia sẻ/lưu hệ thống (`share_plus`, `file_selector` / SAF trên Android) hoặc plugin ghi MediaStore thay vì tự ghi bằng `dart:io`.

## Ví dụ thực tế

1. **Dọn cache tệp cũ vượt ngưỡng dung lượng:** Duyệt danh sách tệp trong `getApplicationCacheDirectory()` qua `dir.list()`, kiểm tra `stat()` (`modified`, `size`) để xóa dần các tệp quá 7 ngày, tránh app phình hàng GB trên thiết bị người dùng:

```dart
// cache_cleaner.dart
Future<void> purgeExpiredCache({Duration maxAge = const Duration(days: 7)}) async {
  final cacheDir = await getApplicationCacheDirectory();
  final cutoff = DateTime.now().subtract(maxAge);
  await for (final entity in cacheDir.list(recursive: true, followLinks: false)) {
    if (entity is File) {
      final stat = await entity.stat();
      if (stat.modified.isBefore(cutoff)) {
        await entity.delete();
      }
    }
  }
}
```

2. **Đọc tệp ảnh bằng `Image.file` ([3.2.2 Assets, Fonts and Images](../../session_03/styling/assets_fonts_images.md)):** Sau khi `saveImageStreamAtomically()` trả về `File`, truyền vào `Image.file(file, cacheWidth: 400)` để Flutter giải mã đúng kích thước cần hiển thị trên màn hình.

## Khi nào nên và không nên dùng

- **Nên dùng `path_provider` + `dart:io`** cho tệp nhị phân lớn (ảnh, video, âm thanh, PDF), tệp log nén để gửi hỗ trợ kỹ thuật, hoặc xác định đường dẫn đặt tệp `.sqlite` cho Drift/sqflite.
- **Không nên dùng tệp JSON thô tự ghi** để thay thế database khi dữ liệu có nhiều bản ghi cần lọc, tìm kiếm hay cập nhật từng phần — mỗi lần sửa một dòng lại phải đọc và ghi lại cả tệp JSON dễ gặp race condition; hãy dùng [6.1.2 SQLite, Drift and Hive](sqlite_drift_hive.md).

## Sai lầm thường gặp

1. **Lưu đường dẫn tuyệt đối của `File` vào SQLite rồi dùng lại ở lần mở app sau:** Trên **iOS**, mỗi lần app cập nhật phiên bản (hoặc chạy lại bản build dev mới), UUID của thư mục sandbox ở đầu đường dẫn sẽ **thay đổi**. Đường dẫn tuyệt đối cũ lưu trong DB lập tức thành file không tồn tại! **Cách sửa:** Chỉ lưu **tên file hoặc đường dẫn tương đối** (vd `thumbnails/avatar_12.png`) trong DB, và ghép lại với `getApplicationDocumentsDirectory()` lúc đọc.
2. **Dùng các hàm đồng bộ (`readAsStringSync`, `writeAsBytesSync`, `existsSync`) trong hàm `build()` hoặc vòng lặp trên UI:** Chặn trực tiếp event loop của main isolate trong lúc chờ ổ đĩa flash, gây giật khung hình. **Cách sửa:** Luôn dùng bản `async` (hoặc đẩy xử lý file nặng sang isolate riêng).
3. **Quên tham số `recursive: true` khi tạo file trong thư mục con mới:** `await File('${dir.path}/sub/a.txt').writeAsString(...)` ném `PathNotFoundException` nếu thư mục `sub/` chưa tồn tại. Luôn gọi `await file.parent.create(recursive: true)` (hoặc `create(recursive: true)` trên `Directory`).
4. **Đổ dữ liệu tải lại được từ mạng vào `getApplicationDocumentsDirectory()`:** Làm phình bản sao lưu iCloud của người dùng và vi phạm hướng dẫn App Store Review. Dùng `getApplicationCacheDirectory()` hoặc `getTemporaryDirectory()`.

## Trade-offs

- **Ghi bằng `Stream` vs đọc/ghi một lần:** `openRead`/`openWrite` bảo vệ bộ nhớ RAM tuyệt đối cho tệp lớn và tải file qua mạng, nhưng code phức tạp hơn và cần tự dọn tệp tạm khi có lỗi giữa chừng. Với tệp cấu hình nhỏ dưới 100 KB, `writeAsString` sau khi ghi tạm vẫn gọn gàng hơn.
- **Tách tệp lưu ngoài DB giúp DB nhẹ nhưng đòi hỏi tự giữ đồng bộ xóa:** Khi xóa một bản ghi ghi chú trong SQLite có đính kèm ảnh lưu ngoài `File`, bạn phải chủ động xóa cả tệp ảnh tương ứng trên đĩa để tránh sinh "file mồ côi" chiếm dung lượng mãi mãi.

## Lịch sử phát triển

`dart:io` có mặt từ những ngày đầu của Dart (2011) cho môi trường server/CLI, còn **`path_provider`** ra đời cùng Flutter SDK (2017) để giải quyết sự khác biệt đường dẫn sandbox giữa Android và iOS. Về sau, `path_provider` chuyển sang kiến trúc **Federated Plugin** hỗ trợ đồng thời macOS, Windows, Linux và bổ sung `getApplicationCacheDirectory()` nhằm tách bạch rõ dữ liệu hỗ trợ ứng dụng với dữ liệu cache có thể bị hệ thống dọn.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [Session 06 Overview](../index.md), [1.3.2 Streams](../../session_01/async/streams.md).
- **Liên quan trực tiếp:**
  - [6.1.2 SQLite, Drift and Hive](sqlite_drift_hive.md): đặt tệp `.sqlite` vào `ApplicationSupportDirectory` và lưu tên tệp ảnh tương đối thay vì BLOB/đường dẫn tuyệt đối.
  - [3.2.2 Assets, Fonts and Images](../../session_03/styling/assets_fonts_images.md): hiển thị ảnh từ đĩa qua `Image.file`.
  - [5.1.1 REST APIs with http and Dio](../../session_05/networking/http_rest_dio.md): tải tệp từ mạng xuống đường dẫn do `path_provider` cung cấp.
- **Học tiếp theo lộ trình:** [7.1.1 Firebase Setup and Authentication](../../session_07/firebase/firebase_auth_setup.md) hoặc [8.2.1 App Architecture and Layers](../../session_08/architecture/app_architecture_layers.md).

## Tham khảo

- [Read and write files](https://docs.flutter.dev/cookbook/persistence/reading-writing-files), docs.flutter.dev.
- [path_provider](https://pub.dev/packages/path_provider) & [path](https://pub.dev/packages/path), pub.dev.
- [iOS Data Storage Guidelines](https://developer.apple.com/icloud/documentation/data-storage/) (quy tắc Documents vs Caches), developer.apple.com.
- [Android App-specific files overview](https://developer.android.com/training/data-storage/app-specific), developer.android.com.
