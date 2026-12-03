---
id: flutter.firebase.firestore
title: Firestore
summary: Sử dụng Cloud Firestore trong Flutter (`cloud_firestore`) để lưu trữ và đồng bộ dữ liệu theo thời gian thực qua mô hình Collection/Document, ép kiểu an toàn bằng `withConverter<T>`, đọc `get()` vs lắng nghe `snapshots()`, phân trang cursor với `startAfterDocument`, đảm bảo nhất quán bằng `Transaction` và `WriteBatch`, tận dụng offline persistence, và bảo vệ dữ liệu trên server qua Security Rules.
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 25 phút
tags: [flutter, session-07, firebase, firestore, nosql, realtime, security-rules, pagination]
prerequisites: [flutter.firebase.auth_setup, flutter.async.streams]
related: [flutter.session07.overview, flutter.firebase.functions_remote_config, flutter.storage.sqlite_drift_hive, flutter.networking.json_serialization_codegen]
learning_outcomes:
  - Giải thích được mô hình dữ liệu NoSQL Document/Collection/Subcollection của Cloud Firestore và lý do thiết kế phi chuẩn hóa (denormalization) khác với SQLite/Drift.
  - Triển khai được truy vấn an toàn kiểu với `withConverter<T>`, lắng nghe thay đổi realtime bằng `snapshots()` và phân trang dựa trên cursor (`startAfterDocument`).
  - Phân biệt được khi nào dùng `WriteBatch` và khi nào bắt buộc dùng `Transaction` để bảo toàn tính toàn vẹn dữ liệu khi nhiều thiết bị ghi đồng thời.
  - Thiết kế được Security Rules cơ bản kiểm tra `request.auth.uid` và phạm vi dữ liệu để ngăn truy cập trái phép từ client.
knowledge_gap: >
  Thiết kế Firestore như bảng SQL chuẩn hóa rồi thực hiện N+1 truy vấn nối tay ở client làm bùng nổ chi phí đọc tài liệu (Firestore tính tiền theo số document đọc); đọc/ghi trực tiếp `Map<String, dynamic>` làm sai tên field lặng lẽ tới lúc runtime; dùng Security Rules `allow read, write: if true;` từ lúc test rồi quên khóa khi lên production làm lộ toàn bộ database; hoặc nhầm `WriteBatch` thay cho `Transaction` khi trừ tồn kho/số dư.
---

# Firestore

## Vấn đề cần giải quyết

Cloud Firestore là cơ sở dữ liệu NoSQL hướng tài liệu (document database) trên đám mây có khả năng đồng bộ thời gian thực và tự động lưu cache ngoại tuyến. Tuy nhiên, chính sự dễ bắt đầu với `FirebaseFirestore.instance.collection('...').get()` lại khiến nhiều dự án gặp bốn bẫy lớn khi đưa vào thực tế:

1. **Làm việc với `Map<String, dynamic>` thô:** Mỗi nơi đọc `doc.data()?['tite']` (gõ sai chính tả) hoặc ép kiểu `as int` trong khi Firestore trả `num` gây crash runtime.
2. **Mở stream `snapshots()` tràn lan và tải toàn bộ collection:** Lắng nghe không có `.limit()` trên một danh sách nghìn bản ghi khiến mỗi lần một field nhỏ thay đổi, app tiêu tốn hàng nghìn lượt đọc tính phí.
3. **Ghi đè dữ liệu khi hai thiết bị sửa cùng lúc (Race condition):** Đọc số ghế còn lại rồi trừ 1 bằng hai lệnh tách rời làm hai người dùng cuối cùng cùng đặt được chiếc ghế cuối cùng.
4. **Lộ toàn bộ dữ liệu vì để hở Security Rules:** Quên rằng mọi app client đều có thể bị dịch ngược lấy `projectId`/`apiKey` — nếu không khóa Security Rules trên server, bất kỳ ai cũng có thể dùng REST API của Firestore để đọc hoặc xóa sạch toàn bộ collection.

## Sau khi học xong

- Giải thích được mô hình dữ liệu NoSQL Document/Collection/Subcollection của Cloud Firestore và lý do thiết kế phi chuẩn hóa (denormalization) khác với SQLite/Drift.
- Triển khai được truy vấn an toàn kiểu với `withConverter<T>`, lắng nghe thay đổi realtime bằng `snapshots()` và phân trang dựa trên cursor (`startAfterDocument`).
- Phân biệt được khi nào dùng `WriteBatch` và khi nào bắt buộc dùng `Transaction` để bảo toàn tính toàn vẹn dữ liệu khi nhiều thiết bị ghi đồng thời.
- Thiết kế được Security Rules cơ bản kiểm tra `request.auth.uid` và phạm vi dữ liệu để ngăn truy cập trái phép từ client.

## Firestore là gì?

**Cloud Firestore (`cloud_firestore`)** là cơ sở dữ liệu NoSQL hướng tài liệu trên đám mây của Firebase, tổ chức dữ liệu theo cấu trúc xen kẽ **Collection → Document → Subcollection**, hỗ trợ lắng nghe thay đổi thời gian thực qua `Stream` (`snapshots()`), bộ nhớ đệm ngoại tuyến tự động và kiểm soát truy cập tập trung bằng **Security Rules** phía máy chủ.

**Mental model: tủ hồ sơ lồng nhau có cảm biến báo đổi tại từng ngăn.** Khác với bảng phẳng có khóa ngoại JOIN như Drift/SQLite ([6.1.2 SQLite, Drift and Hive](../../session_06/storage/sqlite_drift_hive.md)), mỗi Document trong Firestore là một **bộ hồ sơ JSON tự chứa (tối đa 1 MB)** nằm trong một ngăn Collection; khi bạn gắn cảm biến `snapshots()` vào một truy vấn, máy chủ đẩy phần chênh lệch (delta) xuống ngay khi có tài liệu khớp điều kiện thay đổi.

```mermaid
flowchart TB
    Root["Firestore Root"] --> Col["Collection: rooms"]
    Col --> Doc["Document: room_42<br/>{ title, memberIds, updatedAt }"]
    Doc --> Sub["Subcollection: messages"]
    Sub --> Msg["Document: msg_001<br/>{ senderId, text, createdAt }"]
    Doc -.->|"Bảo vệ bởi"| Rules["Security Rules (Server)<br/>request.auth.uid in resource.data.memberIds"]
```

## Cách hoạt động

### 1. Type-safety với `withConverter<T>` và đọc `get()` vs `snapshots()`

Firestore mặc định trả về `DocumentReference<Map<String, dynamic>>`. Để không làm rò rỉ `Map` thô ra ngoài tầng Repository (cùng tư duy tách API model ở [5.1.2 JSON Serialization and Codegen](../../session_05/networking/json_serialization_codegen.md)), luôn bọc truy vấn bằng **`.withConverter<T>`**:

- `fromFirestore(snapshot, _)`: chuyển `DocumentSnapshot<Map<String, dynamic>>` thành model Dart `T` có kiểu mạnh ngay tại ranh giới DB.
- `toFirestore(model, _)`: chuyển ngược `T` thành `Map<String, Object?>`.

Cách đọc dữ liệu chia làm hai lựa chọn:
- **`.get()` (`Future`):** Đọc một lần (kéo làm mới, màn chi tiết tĩnh, phân trang tiếp theo) — tốn đúng 1 lần tính phí cho số document trả về.
- **`.snapshots()` (`Stream`):** Giữ kênh đồng bộ thời gian thực (chat, bảng trạng thái đơn hàng); nếu không có thay đổi trên server, lần gắn lại cache gần nhất không bị tính lại phí đọc toàn bộ nếu dùng offline cache hợp lý.

### 2. Phân trang bằng Cursor (`startAfterDocument`) và Composite Indexes

Firestore **không hỗ trợ `OFFSET`** theo kiểu SQL truyền thống để nhảy tới trang 50 (vì bỏ qua 1.000 dòng đầu vẫn phải duyệt và tính phí đọc đủ 1.000 document đó). Thay vào đó, ta phân trang bằng **cursor**: giữ lại `DocumentSnapshot` cuối cùng của trang trước rồi truyền vào `.startAfterDocument(lastDoc)` kèm `.limit(20)`.

Lưu ý về **Index**:
- Truy vấn trên một trường đơn lẻ (`.where('ownerId', isEqualTo: uid)`) được Firestore tự lập index sẵn.
- Truy vấn kết hợp **hai trường trở lên** (ví dụ `.where('status', isEqualTo: 'OPEN').orderBy('createdAt', descending: true)`) yêu cầu **Composite Index**. Khi chạy lần đầu ở Debug mode, Firestore sẽ in thẳng một URL trong log để bạn bấm tạo index đó trên Firebase Console (hoặc khai báo trong `firestore.indexes.json`).

#### Ví dụ: đọc danh sách ghi chú có kiểu mạnh và cập nhật số lượng bằng Transaction

**Bài toán:** Màn hình hiển thị danh sách suất vé sự kiện theo thời gian thực dùng `withConverter`, hỗ trợ tải thêm trang kế tiếp bằng `startAfterDocument`. Khi người dùng đặt vé, hệ thống phải kiểm tra `remainingSeats > 0` và trừ `1` ghế một cách nguyên tử để hai người cùng bấm mua không đặt vượt quá số ghế còn lại.

**Luồng chạy:**

1. Khai báo `CollectionReference<EventSlot>` thông qua `.withConverter<EventSlot>(...)` ngay trong `EventRepository`.
2. Đọc danh sách theo trang: truyền `limit(10)` và `startAfterDocument(lastDoc)` (nếu đang tải trang tiếp theo) để nhận `QuerySnapshot<EventSlot>`.
3. Khi đặt chỗ, gọi `runTransaction`: đọc lại `EventSlot` mới nhất bên trong `tx.get(docRef)` rồi kiểm tra `remainingSeats >= seatsToBook`; nếu đủ mới gọi `tx.update(docRef, {'remainingSeats': slot.remainingSeats - seatsToBook})` — nếu có client khác vừa sửa document đó ngay trong lúc transaction chạy, Firestore tự động chạy lại transaction với dữ liệu mới.

```mermaid
sequenceDiagram
    participant VM as BookingViewModel
    participant Repo as EventRepository
    participant FS as Cloud Firestore
    VM->>Repo: (1) fetchPage(lastDoc)
    Repo->>FS: (2) orderBy('title').startAfterDocument(lastDoc).limit(10)
    FS-->>Repo: QuerySnapshot<EventSlot> (đã qua withConverter)
    VM->>Repo: (3) bookSeat(eventId, seatsToBook)
    Repo->>FS: runTransaction(tx)
    FS->>Repo: tx.get(eventRef) → đọc snapshot mới nhất
    Repo->>FS: tx.update(eventRef, remainingSeats - seatsToBook)
    FS-->>Repo: Commit thành công (hoặc tự retry nếu xung đột)
```

**Code:**

```dart
// event_repository.dart
import 'package:cloud_firestore/cloud_firestore.dart';

class EventSlot {
  const EventSlot({required this.id, required this.title, required this.remainingSeats});
  final String id;
  final String title;
  final int remainingSeats;

  factory EventSlot.fromMap(String id, Map<String, dynamic> data) => EventSlot(
    id: id,
    title: data['title'] as String? ?? '',
    remainingSeats: (data['remainingSeats'] as num?)?.toInt() ?? 0,
  );

  Map<String, Object?> toMap() => {
    'title': title,
    'remainingSeats': remainingSeats,
  };
}

class EventRepository {
  EventRepository({FirebaseFirestore? firestore})
      : _db = firestore ?? FirebaseFirestore.instance;

  final FirebaseFirestore _db;

  // (1) Ép kiểu ngay tại CollectionReference bằng withConverter
  CollectionReference<EventSlot> get _eventsRef => _db
      .collection('events')
      .withConverter<EventSlot>(
        fromFirestore: (snap, _) => EventSlot.fromMap(snap.id, snap.data() ?? {}),
        toFirestore: (slot, _) => slot.toMap(),
      );

  // (2) Phân trang cursor bằng startAfterDocument (không tốn chi phí skip như OFFSET)
  Future<QuerySnapshot<EventSlot>> fetchPage({
    DocumentSnapshot<EventSlot>? lastDoc,
    int pageSize = 10,
  }) {
    var query = _eventsRef.orderBy('title').limit(pageSize);
    if (lastDoc != null) {
      query = query.startAfterDocument(lastDoc);
    }
    return query.get();
  }

  // (3) Transaction đảm bảo không đặt vượt số ghế khi nhiều thiết bị mua cùng lúc
  Future<void> bookSeat(String eventId, int seatsToBook) {
    final docRef = _eventsRef.doc(eventId);
    return _db.runTransaction((tx) async {
      final snap = await tx.get(docRef);
      final current = snap.data();
      if (current == null) throw StateError('Sự kiện không tồn tại');
      if (current.remainingSeats < seatsToBook) {
        throw StateError('Không đủ ghế trống');
      }
      tx.update(docRef, {'remainingSeats': current.remainingSeats - seatsToBook});
    });
  }
}
```

**Kết quả:** Toàn bộ ViewModel và UI chỉ nhận đối tượng `EventSlot` có kiểu rõ ràng; nếu hai thiết bị cùng đặt chiếc ghế cuối cùng (`remainingSeats == 1`), giao dịch đến sau sẽ tự retry khi `tx.get` nhận dữ liệu mới (`remainingSeats == 0`) và ném `StateError('Không đủ ghế trống')` thay vì ghi âm số ghế.

### 3. `Transaction` vs `WriteBatch` và Offline Persistence

| Tiêu chí | `WriteBatch` | `Transaction` |
|---|---|---|
| **Mục đích** | Ghi/xóa hàng loạt (tối đa 500 thao tác) theo kiểu tất cả cùng thành công hoặc cùng hủy | **Đọc rồi mới ghi** dựa trên giá trị hiện tại trên server |
| **Hoạt động khi mất mạng (Offline)** | **Được** — xếp hàng ở cache cục bộ và tự đồng bộ khi có mạng lại | **Thất bại nếu offline hoàn toàn** (bắt buộc phải gọi lên server để xác nhận dữ liệu mới nhất) |
| **Ví dụ điển hình** | Đánh dấu "Đã đọc" 20 thông báo cùng lúc | Trừ số dư ví, trừ tồn kho, tăng bộ đếm có kiểm tra điều kiện |

**Offline Persistence:** Trên Android và iOS, Firestore **tự bật** lưu đệm đĩa cục bộ theo mặc định (kích thước cache mặc định 100 MB; cấu hình được qua `Settings(persistenceEnabled: true, cacheSizeBytes: ...)`). Khi mất mạng, ghi `set()` / `update()` vẫn cập nhật ngay vào giao diện cục bộ (optimistic UI) thông qua `snapshots()` và tự đẩy lên server khi kết nối quay lại.

### 4. Bảo vệ dữ liệu bằng Security Rules

Mọi truy vấn từ app Flutter đều đi qua **Firestore Security Rules** chạy trên máy chủ trước khi chạm tới dữ liệu. Không bao giờ chỉ dựa vào ẩn nút bấm ở UI:

```javascript
// firestore.rules — Chỉ cho phép người dùng đã đăng nhập đọc/ghi đúng thư mục ghi chú của mình
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/notes/{noteId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

## Ví dụ thực tế

1. **Lắng nghe tin nhắn mới nhất trong phòng chat với `snapshots()`:** Dùng `.orderBy('createdAt', descending: true).limit(30).snapshots()` kèm `StreamBuilder` hoặc Riverpod `StreamProvider` — nhớ đóng/hủy subscription khi rời màn hình để ngừng tính phí đọc realtime.
2. **Dùng `FieldValue.serverTimestamp()` thay vì `DateTime.now()` của client:** Đồng hồ điện thoại của người dùng có thể bị chỉnh sai múi giờ hoặc cố ý chỉnh lùi; luôn dùng `FieldValue.serverTimestamp()` cho trường `createdAt`/`updatedAt`:

```dart
await FirebaseFirestore.instance.collection('posts').add({
  'title': 'Cập nhật lịch trình',
  'createdAt': FieldValue.serverTimestamp(), // Server điền mốc giờ chuẩn
});
```

## Khi nào nên và không nên dùng

- **Nên dùng Firestore** khi cần đồng bộ dữ liệu thời gian thực giữa nhiều thiết bị/người dùng (chat, bảng trạng thái chung, ghi chú đa thiết bị) kèm hỗ trợ offline sẵn có mà không phải tự dựng server WebSocket + đồng bộ.
- **Không nên dùng Firestore** khi bài toán cần **truy vấn phân tích phức tạp, JOIN nhiều bảng, tìm kiếm toàn văn (full-text search) linh hoạt**, hoặc dữ liệu mang tính quan hệ chặt chẽ như sổ cái kế toán lớn — khi đó PostgreSQL qua REST/GraphQL (Session 05) hoặc Drift cục bộ (Session 06) phù hợp hơn.

## Sai lầm thường gặp

1. **Quên điều kiện `tx.get` trước mọi `tx.update` bên trong `runTransaction`:** Firestore bắt buộc mọi lệnh đọc trong transaction phải thực hiện **trước** bất kỳ lệnh ghi nào; đảo ngược thứ tự sẽ ném ngoại lệ ngay lúc chạy.
2. **Làm rò rỉ `StreamSubscription` của `.snapshots()`:** Mở `.listen(...)` trong `initState()` hoặc ViewModel mà quên `cancel()` trong `dispose()` khiến listener chạy ngầm mãi mãi và tiếp tục tiêu tốn lượt đọc document mỗi khi dữ liệu thay đổi.
3. **Truy vấn `whereIn` vượt giới hạn hoặc phân trang bằng `docCount` tăng dần `limit(n + 20)`:** Tải `limit(20)` rồi bấm "Xem thêm" lại gọi `limit(40)` sẽ tính phí đọc lại toàn bộ 20 bản ghi cũ thêm một lần nữa. Luôn dùng `startAfterDocument(lastDoc)`.
4. **Nghĩ Security Rules tự lọc dữ liệu (Rules are not filters):** Nếu bạn viết rule chỉ cho đọc document có `isPublic == true`, nhưng ở Flutter lại gọi `collection('posts').get()` không kèm `.where('isPublic', isEqualTo: true)`, Firestore sẽ **từ chối toàn bộ truy vấn** (`permission-denied`) chứ không tự lọc trả về phần hợp lệ. Truy vấn của client phải khớp đúng điều kiện của Security Rules.

## Trade-offs

- **Mô hình tính phí theo lượt đọc/ghi/xóa:** Truy vấn sai cấu trúc (như lắng nghe cả collection lớn không có `limit`, hoặc cập nhật một field liên tục mỗi giây trong document có nhiều người cùng nghe) làm chi phí tăng vọt nhanh chóng.
- **Phi chuẩn hóa dữ liệu (Denormalization):** Để tránh N+1 query vì Firestore không có SQL `JOIN`, ta thường sao chép sẵn tên/avatar tác giả vào từng bài viết — đổi lại phải chấp nhận cập nhật đồng bộ (thường qua Cloud Functions ở 7.1.3) khi tác giả đổi tên.

## Lịch sử phát triển

Firebase khởi đầu từ **Realtime Database** (2011, một cây JSON lớn duy nhất, khó truy vấn và chia mảnh). Năm **2017**, Google ra mắt **Cloud Firestore** nhằm giải quyết hạn chế truy vấn và khả năng mở rộng tự động của Realtime Database, bổ sung cấu trúc Collection/Document, chỉ mục tự động và offline cache mạnh hơn. Phiên bản `cloud_firestore` trên Flutter từ 2021 trở đi chuẩn hóa `withConverter<T>`, chạy SDK native (Android/iOS) dưới nền thông qua FlutterFire và bổ sung hỗ trợ `AggregateQuery` (`count()`, `sum()`, `average()`) giúp đếm số lượng document mà không cần tải toàn bộ nội dung về client.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [7.1.1 Firebase Setup and Authentication](firebase_auth_setup.md), [1.3.2 Streams](../../session_01/async/streams.md).
- **Liên quan trực tiếp:**
  - [6.1.2 SQLite, Drift and Hive](../../session_06/storage/sqlite_drift_hive.md): so sánh NoSQL đồng bộ đám mây (Firestore) với SQLite phản ứng cục bộ (Drift).
  - [5.1.2 JSON Serialization and Codegen](../../session_05/networking/json_serialization_codegen.md): chuyển đổi `fromMap`/`toMap` với `withConverter`.
- **Học tiếp theo lộ trình:** [7.1.3 Cloud Functions and Remote Config](functions_remote_config.md) (xử lý logic nhạy cảm phía server khi Security Rules không đủ).

## Tham khảo

- [Cloud Firestore for Flutter](https://firebase.google.com/docs/firestore/quickstart#dart), firebase.google.com.
- [Paginate data with query cursors](https://firebase.google.com/docs/firestore/query-data/query-cursors), firebase.google.com.
- [Transactions and batched writes](https://firebase.google.com/docs/firestore/manage-data/transactions) & [Security Rules](https://firebase.google.com/docs/firestore/security/get-started), firebase.google.com.
