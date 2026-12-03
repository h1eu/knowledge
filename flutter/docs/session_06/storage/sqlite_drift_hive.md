---
id: flutter.storage.sqlite_drift_hive
title: SQLite, Drift and Hive
summary: Lưu trữ dữ liệu có cấu trúc và xây dựng bộ nhớ đệm offline cho ứng dụng Flutter qua ba lựa chọn chính — `sqflite` (SQLite thuần qua platform channel), `drift` (reactive SQLite biên dịch kiểm tra kiểu mạnh kèm `Stream` và isolate nền) và `hive_ce` (NoSQL key-value box nhúng tốc độ cao). Nắm vững cấu trúc bảng, schema migration, reactive query `watch()`, chiến lược Repository offline-first và cách chọn đúng công cụ.
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 25 phút
tags: [flutter, session-06, storage, database, sqlite, sqflite, drift, hive]
prerequisites: [flutter.session06.overview, flutter.async.streams, flutter.async.isolates]
related: [flutter.storage.preferences_secure_storage, flutter.storage.files_path_provider, flutter.networking.http_rest_dio, flutter.networking.json_serialization_codegen, flutter.networking.websockets_graphql]
learning_outcomes:
  - Giải thích được kiến trúc và sự khác nhau giữa ba giải pháp lưu trữ cục bộ phổ biến trong Flutter là sqflite, Drift và Hive (hive_ce).
  - Triển khai được truy vấn bất đồng bộ, transaction và schema migration an toàn với SQLite / Drift mà không làm mất dữ liệu người dùng khi nâng cấp app.
  - Áp dụng được truy vấn reactive (`watch()`) của Drift và background isolate (`NativeDatabase.createInBackground`) để UI tự động cập nhật mà không chặn main isolate.
  - Biết khi nào chọn sqflite, Drift hay hive_ce dựa trên độ phức tạp quan hệ dữ liệu, nhu cầu reactive stream và kích thước tập bản ghi.
knowledge_gap: >
  Lưu toàn bộ danh sách sản phẩm hoặc tin nhắn bằng một chuỗi JSON khổng lồ trong Preferences hoặc ghi bừa vào Hive không có khóa ngoại làm app chậm rõ rệt khi vượt vài nghìn bản ghi, không tìm kiếm/phân trang được ở mức đĩa, và vỡ toàn bộ dữ liệu cũ ngay ở lần cập nhật app đầu tiên vì thiếu chiến lược schema migration.
---

# SQLite, Drift and Hive

## Vấn đề cần giải quyết

Khi ứng dụng vượt qua giai đoạn chỉ lưu vài cài đặt nhỏ — chẳng hạn cần lưu danh bạ hàng nghìn ghi chú, lịch sử tin nhắn chat, giỏ hàng ngoại tuyến, hay bộ nhớ đệm danh sách điểm đến để mở app không cần mạng — cặp key-value đơn giản không còn đáp ứng được:

1. **Không thể lọc, sắp xếp và phân trang hiệu quả:** Nếu lưu cả danh sách thành một chuỗi JSON, mỗi lần chỉ muốn lấy 20 mục mới nhất lại phải đọc và giải mã toàn bộ 5.000 phần tử vào RAM.
2. **Dữ liệu mất đồng bộ với UI:** Khi màn hình A vừa thêm hoặc sửa một bản ghi trong database, màn hình B đang hiển thị danh sách không tự cập nhật nếu không có cơ chế lắng nghe thay đổi (reactive query).
3. **Thay đổi cấu trúc dữ liệu khi nâng cấp phiên bản app:** Phiên bản 1 bảng `tasks` có 3 cột, sang phiên bản 2 cần thêm cột `priority`. Nếu không viết migration chuẩn, người dùng cũ cập nhật app sẽ gặp crash SQLite ngay lúc mở DB.
4. **Truy vấn nặng làm giật khung hình:** Chạy batch chèn hàng nghìn dòng SQLite ngay trên main isolate dễ làm UI khựng vượt ngưỡng 16.6 ms.

Flutter không cài sẵn Room như Android, mà cung cấp hệ sinh thái ba lựa chọn rõ rệt: **`sqflite`**, **`drift`** và **`hive_ce`**.

## Sau khi học xong

- Giải thích được kiến trúc và sự khác nhau giữa ba giải pháp lưu trữ cục bộ phổ biến trong Flutter là sqflite, Drift và Hive (hive_ce).
- Triển khai được truy vấn bất đồng bộ, transaction và schema migration an toàn với SQLite / Drift mà không làm mất dữ liệu người dùng khi nâng cấp app.
- Áp dụng được truy vấn reactive (`watch()`) của Drift và background isolate (`NativeDatabase.createInBackground`) để UI tự động cập nhật mà không chặn main isolate.
- Biết khi nào chọn sqflite, Drift hay hive_ce dựa trên độ phức tạp quan hệ dữ liệu, nhu cầu reactive stream và kích thước tập bản ghi.

## SQLite, Drift and Hive là gì?

**`sqflite`**, **`drift`** và **`hive_ce`** là ba giải pháp cơ sở dữ liệu cục bộ trên thiết bị cho Flutter: **`sqflite`** bọc trực tiếp SQLite gốc của hệ điều hành để chạy câu lệnh SQL thuần; **`drift`** là thư viện ORM/query builder phản ứng (reactive) trên nền SQLite FFI hỗ trợ kiểm tra kiểu lúc biên dịch và trả về `Stream`; còn **`hive_ce`** là kho key-value nhị phân (NoSQL Box) viết thuần bằng Dart cho tốc độ đọc theo khóa cực nhanh.

**Mental model: sổ tay ghi tay, hệ thống kho tự động có băng chuyền, và tủ hộc kéo đánh số.**
- **`sqflite`** giống **sổ tay kế toán viết câu lệnh SQL trực tiếp**: nhẹ, ít công cụ đi kèm, nhưng bạn tự chịu trách nhiệm gõ đúng tên cột và tự báo cho màn hình mỗi khi ghi sổ xong.
- **`drift`** giống **hệ thống kho có băng chuyền tự động (như Jetpack Room)**: định nghĩa kệ hàng một lần, trình biên dịch kiểm tra sai kiểu ngay lúc viết code, và cứ có hàng nhập/xuất là băng chuyền `Stream` tự đẩy danh sách mới ra màn hình.
- **`hive_ce`** giống **tủ hộc kéo đánh nhãn theo key**: mở đúng hộc `'user_feed'` lấy đồ ra cực nhanh trong nháy mắt, nhưng không thể hỏi "tìm tất cả món đồ màu đỏ có giá dưới 100k nằm ở hai ngăn khác nhau".

```mermaid
flowchart TB
    Need{"Đặc thù dữ liệu cục bộ"} --> Q1{"Cần truy vấn SQL, JOIN,\nlọc/sắp xếp hoặc Stream tự cập nhật?"}
    Q1 -- "Không (chỉ lưu/đọc theo key\nhoặc cache GraphQL)" --> Hive["hive_ce<br/>Box / LazyBox + TypeAdapter"]
    Q1 -- "Có" --> Q2{"Cần type-safety biên dịch,\nStream watch() và Isolate nền?"}
    Q2 -- "Có (App vừa/lớn, Offline-first)" --> Drift["Drift<br/>Reactive SQLite + Codegen + FFI"]
    Q2 -- "Không (Schema nhỏ, thích SQL thuần)" --> Sqf["sqflite<br/>SQLite qua Platform Channel"]
```

## Cách hoạt động

### 1. `sqflite` — SQLite thuần qua Platform Channel

`sqflite` gọi trực tiếp vào SQLite engine có sẵn trên Android/iOS thông qua platform channel. Bạn tự viết chuỗi SQL và làm việc với `List<Map<String, Object?>>`.

- **Điểm mạnh:** Không cần `build_runner`, gói nhẹ, kiểm soát từng câu SQL.
- **Điểm yếu:** Lỗi gõ sai tên cột hay sai kiểu dữ liệu chỉ lộ ra **lúc chạy (runtime)**; không tự phát `Stream` khi bảng thay đổi; không chạy được trên Flutter Web (nếu không thêm gói cầu nối riêng).
- **Transaction & Batch:** Luôn gói các thao tác ghi liên quan vào `db.transaction(...)` để đảm bảo tính nguyên tử (tất cả cùng thành công hoặc cùng rollback), và dùng `db.batch()` khi chèn hàng trăm dòng để giảm số lần qua lại platform channel.

```dart
// sqflite_task_dao.dart — Mở DB, migration thủ công và ghi batch trong transaction
Future<Database> openAppDatabase() async {
  final dbPath = await getDatabasesPath();
  return openDatabase(
    '$dbPath/tasks.db',
    version: 2,
    onCreate: (db, version) async {
      await db.execute('''
        CREATE TABLE tasks (
          id TEXT PRIMARY KEY,
          title TEXT NOT NULL,
          done INTEGER NOT NULL DEFAULT 0,
          priority INTEGER NOT NULL DEFAULT 0
        )
      ''');
    },
    onUpgrade: (db, oldVersion, newVersion) async {
      if (oldVersion < 2) {
        await db.execute('ALTER TABLE tasks ADD COLUMN priority INTEGER NOT NULL DEFAULT 0');
      }
    },
  );
}
```

### 2. `drift` — Reactive SQLite chuẩn mực (tương đương Room của Android)

`drift` (trước đây gọi là `moor`) chạy trên `sqlite3` qua **Dart FFI** (`drift_flutter`), giúp vượt qua giới hạn chậm của platform channel và chạy được trên Android, iOS, Desktop lẫn Web (qua WASM).

Ba điểm cốt lõi khiến `drift` được ưu tiên cho ứng dụng production:
1. **Kiểm tra kiểu lúc biên dịch (Compile-time safety):** Định nghĩa bảng bằng class Dart (hoặc file `.drift`); `build_runner` sinh sẵn lớp dữ liệu, companion insert và query builder.
2. **Reactive `watch()` Stream:** Bất kỳ truy vấn nào dùng `.watch()` (hoặc `.watchSingle()`) đều trả về `Stream<List<T>>`. Mỗi khi một `insert`, `update` hay `delete` chạm tới bảng đó ở bất kỳ đâu trong app, Drift tự động chạy lại truy vấn và phát dữ liệu mới xuống UI (`StreamBuilder`, Riverpod `StreamProvider`, BLoC `emit.forEach`).
3. **Chạy SQLite trên Background Isolate:** Dùng `driftDatabase(name: ..., native: DriftNativeOptions(shareAcrossIsolates: true))` hoặc `NativeDatabase.createInBackground(file)` giúp toàn bộ phép đọc/ghi đĩa chạy trên một isolate riêng, giữ main isolate luôn rảnh rỗi cho 60/120 FPS ([1.3.3 Isolates](../../session_01/async/isolates.md)).

#### Ví dụ: quản lý danh sách ghi chú offline với bảng reactive `watch()` và Isolate của Drift

**Bài toán:** Màn hình chính hiển thị danh sách ghi chú chưa hoàn thành sắp xếp theo thời gian cập nhật, còn một nút ở màn hình khác thêm mới hoặc đánh dấu hoàn thành. Ta muốn danh sách ở màn hình chính tự động cập nhật ngay lập tức khi bảng thay đổi, đồng thời việc ghi/đọc SQLite chạy ở isolate nền để không khựng UI.

**Luồng chạy:**

1. Khai báo bảng `Notes` bằng Dart và gắn `@DriftDatabase(tables: [Notes])` để `build_runner` sinh lớp cha `_$AppDatabase`.
2. Mở kết nối bằng `NativeDatabase.createInBackground` bên trong `LazyDatabase` (hoặc `driftDatabase` từ `drift_flutter`) và cấu hình `MigrationStrategy` với `onCreate` / `onUpgrade`.
3. Định nghĩa truy vấn phản ứng `watchPendingNotes()` trả về `Stream<List<Note>>` và nối trực tiếp vào `StreamBuilder` / ViewModel; khi gọi `addNote()` ở nơi khác, Drift tự phát lại snapshot mới.

```mermaid
sequenceDiagram
    participant UI as NotesScreen (StreamBuilder)
    participant DB as AppDatabase (Main Isolate)
    participant BG as Drift Background Isolate (SQLite FFI)
    UI->>DB: (3) Đăng ký lắng nghe watchPendingNotes()
    DB->>BG: Chạy SELECT ban đầu trên Isolate nền
    BG-->>UI: Phát danh sách hiện tại [Note A]
    Note over DB,BG: Nơi khác gọi addNote("Mua vé tàu")
    DB->>BG: INSERT INTO notes ...
    BG-->>DB: Đánh dấu bảng `notes` vừa thay đổi
    DB->>BG: Tự động chạy lại SELECT
    BG-->>UI: Tự đẩy danh sách mới [Note B, Note A]
```

**Code:**

```dart
// app_database.dart
import 'dart:io';
import 'package:drift/drift.dart';
import 'package:drift/native.dart';
import 'package:path/path.dart' as p;
import 'package:path_provider/path_provider.dart';

part 'app_database.g.dart'; // Sinh bởi dart run build_runner build

// (1) Định nghĩa bảng có kiểm tra kiểu lúc biên dịch
class Notes extends Table {
  IntColumn get id => integer().autoIncrement()();
  TextColumn get title => text().withLength(min: 1, max: 200)();
  BoolColumn get isDone => boolean().withDefault(const Constant(false))();
  DateTimeColumn get updatedAt => dateTime().withDefault(currentDateAndTime)();
}

LazyDatabase _openConnection() {
  return LazyDatabase(() async {
    final dir = await getApplicationSupportDirectory();
    final file = File(p.join(dir.path, 'notes.sqlite'));
    return NativeDatabase.createInBackground(file); // (2) Chạy SQLite trên isolate nền
  });
}

@DriftDatabase(tables: [Notes])
class AppDatabase extends _$AppDatabase {
  AppDatabase([QueryExecutor? executor]) : super(executor ?? _openConnection());

  @override
  int get schemaVersion => 2;

  @override
  MigrationStrategy get migration => MigrationStrategy(
    onCreate: (m) => m.createAll(),
    onUpgrade: (m, from, to) async {
      if (from < 2) {
        await m.addColumn(notes, notes.updatedAt); // Bảo toàn dữ liệu cũ khi nâng version
      }
    },
  );

  // (3) Reactive Stream: tự phát lại khi bảng `notes` có insert/update/delete
  Stream<List<Note>> watchPendingNotes() {
    return (select(notes)
          ..where((t) => t.isDone.equals(false))
          ..orderBy([(t) => OrderingTerm.desc(t.updatedAt)]))
        .watch();
  }

  Future<int> addNote(String title) {
    return into(notes).insert(NotesCompanion.insert(title: title));
  }
}
```

**Kết quả:** Trong Unit Test, chỉ cần truyền `AppDatabase(NativeDatabase.memory())` (chạy hoàn toàn trên RAM trong vài mili-giây); gọi `addNote('Học Drift')` sẽ làm `watchPendingNotes()` lập tức phát danh sách mới mà không cần gọi tay `notifyListeners()`.

### 3. `hive` / `hive_ce` — NoSQL Key-Value Box nhúng

**Hive** lưu dữ liệu theo các ngăn gọi là **`Box<T>`** dưới dạng nhị phân gọn nhẹ và đọc gần như tức thì theo key (vì mặc định `Box` nạp toàn bộ vào bộ nhớ, còn `LazyBox` chỉ nạp chỉ mục key và đọc giá trị từ đĩa theo yêu cầu).

Hai lưu ý thực tế cực kỳ quan trọng về Hive:
- **Trạng thái bảo trì:** Package `hive` gốc (và `isar` cùng tác giả) đã ngừng cập nhật trong thời gian dài; cộng đồng duy trì tích cực bản rẽ nhánh tương thích là **`hive_ce`** (*Hive Community Edition*). Với dự án mới cần Hive (ví dụ làm `HiveStore` cho cache GraphQL ở [5.1.4 WebSockets and GraphQL](../../session_05/networking/websockets_graphql.md)), ưu tiên dùng `hive_ce`.
- **Giới hạn truy vấn:** Hive không có SQL, không có khóa ngoại, không có chỉ mục phụ đa cột. Muốn lọc `where` trên 10.000 phần tử, bạn phải duyệt toàn bộ các phần tử trong RAM.
- **Đánh số `TypeAdapter`:** Mỗi `HiveField(index)` và `typeId` khi đã phát hành là **bất biến** — chỉ được thêm field mới với index mới hoặc đánh dấu bỏ field cũ, tuyệt đối không tái sử dụng lại `HiveField` index cũ nếu không muốn hỏng dữ liệu của người dùng đang cài app.

```dart
// hive_cache_example.dart — Lưu và theo dõi cache nhanh theo key với hive_ce
Future<void> cacheRecentSearches() async {
  final box = await Hive.openBox<List<String>>('search_cache');
  await box.put('recent_keywords', ['flutter', 'drift', 'isolate']);
  final keywords = box.get('recent_keywords', defaultValue: const <String>[]);
  // Theo dõi thay đổi trực tiếp của một key cụ thể qua Stream
  final changes = box.watch(key: 'recent_keywords');
}
```

### 4. Bảng so sánh tổng hợp (và ánh xạ từ Android Room)

| Tiêu chí | `sqflite` | `drift` (như Android **Room**) | `hive_ce` |
|---|---|---|---|
| **Mô hình dữ liệu** | Quan hệ (SQL thuần) | Quan hệ (SQL + Dart ORM) | Key-Value NoSQL (`Box`) |
| **Type-safety biên dịch** | Không (chuỗi SQL + `Map`) | **Có** (sinh code qua `build_runner`) | Có phần model qua `TypeAdapter` |
| **Reactive Stream (`watch`)** | Không có sẵn | **Có sẵn (`Stream<List<T>>`)** | Có `box.watch(key: ...)` theo key/box |
| **Truy vấn lọc, JOIN, phân trang** | Đầy đủ sức mạnh SQLite | Đầy đủ SQLite + biểu thức Dart | Yếu (lọc thủ công trong RAM) |
| **Chạy trên Isolate nền** | Hạn chế (qua platform channel) | **Có sẵn (`createInBackground`)** | Chỉ một isolate ghi tại một thời điểm (tránh mở trùng ở 2 isolate) |
| **Hỗ trợ Flutter Web** | Không mặc định | Có (WASM / IndexedDB) | Có (IndexedDB) |

## Ví dụ thực tế

1. **Repository Offline-first (kết nối Session 05 + Session 06):** Trong mô hình của `compass_app` và [Guide to app architecture](https://docs.flutter.dev/app-architecture/guide), UI không bao giờ gọi thẳng `AppDatabase` hay `Dio` — tất cả đi qua `DestinationRepository`:

```dart
// destination_repository.dart — Đọc DB cục bộ trước, đồng bộ từ mạng ở nền
class DestinationRepository {
  DestinationRepository(this._api, this._db);
  final ApiClient _api;
  final AppDatabase _db;

  Stream<List<Note>> watchCached() => _db.watchPendingNotes();

  Future<void> syncFromServer() async {
    final remoteTitles = await _api.fetchDestinationTitles();
    await _db.batch((batch) {
      batch.insertAll(
        _db.notes,
        remoteTitles.map((t) => NotesCompanion.insert(title: t)).toList(),
      );
    });
  }
}
```

2. **Dùng `hive_ce` làm cache đơn giản cho màn danh sách cấu hình hoặc `HiveStore` của GraphQL:** Lưu các đối tượng cache ngắn hạn theo khóa (`'home_banner'`, `'last_search_queries'`) khi không cần JOIN hay truy vấn phức tạp.

## Khi nào nên và không nên dùng

- **Chọn Drift** khi app có dữ liệu quan hệ nhiều bảng, cần lọc/sắp xếp/tìm kiếm toàn văn (FTS5), cần reactive `watch()` nối vào Riverpod/BLoC, hoặc xây kiến trúc offline-first nghiêm túc.
- **Chọn `sqflite`** khi bạn chỉ có 1–2 bảng đơn giản, rất quen viết SQL tay và muốn tránh hoàn toàn `build_runner` trong quy trình build.
- **Chọn `hive_ce`** cho bộ nhớ đệm key-value nhỏ/trung bình (như cache GraphQL `HiveStore` hoặc lịch sử tìm kiếm) mà `shared_preferences` không chứa hợp lý nhưng SQLite lại thừa công khai báo schema.
- **Không nên** nhét tệp nhị phân lớn (ảnh, PDF, video vài MB) dưới dạng cột `BLOB` vào SQLite hay `Box` của Hive — chỉ lưu **đường dẫn tương đối hoặc tên file** trong DB, còn byte thực tế ghi ra hệ thống tệp ở [6.1.3 File System and Path Provider](files_path_provider.md).

## Sai lầm thường gặp

1. **Bỏ qua `MigrationStrategy` hoặc dùng `deleteTable` + `createAll()` khi nâng `schemaVersion`:** Mỗi lần tăng version lại xóa sạch toàn bộ dữ liệu người dùng đang làm dở. **Cách sửa:** Viết `onUpgrade` tăng dần (`if (from < 2) ...`, `if (from < 3) ...`) và viết Unit Test kiểm tra migration từ bản cũ sang bản mới trên `NativeDatabase.memory()`.
2. **Mở một `Hive.box` từ hai isolate khác nhau cùng lúc:** Hive khóa file theo tiến trình/isolate để giữ nhất quán chỉ mục; mở trùng rất dễ gây lỗi ghi đè hoặc hỏng file box. Nếu cần đa isolate, dùng Drift (hỗ trợ `shareAcrossIsolates` / `Isolate` server).
3. **Đặt file `.sqlite` hoặc `.hive` vào thư mục `TemporaryDirectory`:** Hệ điều hành có quyền tự xóa thư mục tạm bất cứ lúc nào khi thiếu dung lượng lưu trữ → người dùng mất sạch dữ liệu database. Luôn đặt database ở `getApplicationSupportDirectory()` (xem bài 6.1.3).
4. **Chèn từng dòng đơn lẻ trong vòng lặp `for` mà không bọc `transaction` / `batch`:** Chèn 1.000 dòng lẻ tẻ tạo 1.000 lần commit đĩa (fsync) mất vài giây; bọc trong `batch` hoặc `transaction` chỉ mất vài chục mili-giây.

## Trade-offs

- **Codegen của Drift vs sự gọn nhẹ của `sqflite`:** Drift yêu cầu chạy `dart run build_runner build` khi sửa định nghĩa bảng và tăng thời gian build ban đầu, nhưng đổi lại loại bỏ gần như toàn bộ lỗi SQL runtime và cho sẵn `Stream` cập nhật UI.
- **Mở rộng quy mô dữ liệu:** `Box` thông thường của Hive nạp toàn bộ giá trị vào RAM nên cực nhanh khi ít bản ghi, nhưng sẽ ăn RAM tuyến tính khi dữ liệu lớn lên (buộc phải chuyển sang `LazyBox` hoặc SQLite). SQLite chỉ nạp phần trang dữ liệu cần thiết theo truy vấn `LIMIT/OFFSET` hoặc cursor.

## Lịch sử phát triển

`sqflite` xuất hiện sớm nhất từ 2017 dưới dạng cầu nối SQLite của hệ điều hành và giữ vị trí thư viện SQL nhẹ phổ biến suốt nhiều năm. Năm 2019, **Moor** (sau đổi tên thành **Drift**, do Simon Binder phát triển) mang triết lý của Android Room (type-safe + reactive stream) kết hợp với **Dart FFI** (`sqlite3`) lên Flutter đa nền tảng. Cùng thời điểm, **Hive** (2019) bùng nổ nhờ cú pháp đơn giản không cần SQL, nhưng sau khi tác giả chuyển hướng sang Isar rồi tạm ngưng cập nhật, cộng đồng đã tiếp quản qua **`hive_ce`**, trong khi Drift tiếp tục là lựa chọn tiêu chuẩn cho dữ liệu có cấu trúc nghiêm túc.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [Session 06 Overview](../index.md), [1.3.2 Streams](../../session_01/async/streams.md), [1.3.3 Isolates](../../session_01/async/isolates.md).
- **Liên quan trực tiếp:**
  - [6.1.1 SharedPreferences and Secure Storage](preferences_secure_storage.md): lưu passphrase mã hóa SQLCipher hoặc cài đặt nhỏ.
  - [5.1.1 REST APIs with http and Dio](../../session_05/networking/http_rest_dio.md), [5.1.2 JSON Serialization and Codegen](../../session_05/networking/json_serialization_codegen.md), [5.1.4 WebSockets and GraphQL](../../session_05/networking/websockets_graphql.md): đồng bộ API model xuống cache cục bộ và `HiveStore`.
- **Học tiếp theo lộ trình:** [6.1.3 File System and Path Provider](files_path_provider.md) (chọn đúng thư mục đặt file `.sqlite` và lưu tệp media).

## Tham khảo

- [Persist data with SQLite](https://docs.flutter.dev/cookbook/persistence/sqlite), docs.flutter.dev.
- [Drift documentation](https://drift.simonbinder.eu/docs/) (`drift_flutter`, `NativeDatabase.createInBackground`, `MigrationStrategy`), drift.simonbinder.eu.
- [sqflite](https://pub.dev/packages/sqflite) & [hive_ce](https://pub.dev/packages/hive_ce), pub.dev.
