---
id: flutter.state.rxdart_reactive_streams
title: RxDart and Reactive Streams
summary: RxDart là thư viện hiện thực API ReactiveX ngay trên Stream của Dart. Nó không tạo kiểu dữ liệu mới mà bổ sung ba thứ, kết quả vẫn là Stream: toán tử (extension method trên Stream như debounceTime, switchMap, combineLatest), hàm tạo stream (Rx.*) và Subject (StreamController broadcast có thể nhớ giá trị). Bài giải thích các nhóm toán tử, Subject và ValueStream, hot/cold, mẫu BLoC dựa trên Stream từ năm 2018, cách hiện lên UI và khi nào nên dùng rxdart thay cho async*, stream_transform hay thư viện bloc.
status: published
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 28 phút
tags: [flutter, session-04, state-management, rxdart, reactive-programming, stream, bloc-pattern]
prerequisites: [flutter.async.streams, flutter.widgets.stateless_stateful]
related: [flutter.state.bloc_cubit, flutter.state.changenotifier_valuenotifier, flutter.async.futures_async_await, flutter.dart.classes_mixins_sealed]
learning_outcomes:
  - Giải thích được rxdart mở rộng Stream của Dart thế nào (extension method, Rx.*, Subject) và vì sao mọi kết quả vẫn là Stream dùng được với StreamBuilder và await for.
  - Phân biệt được switchMap, exhaustMap, asyncExpand và flatMap, và chọn đúng toán tử làm phẳng cùng debounceTime, throttleTime cho từng kiểu tương tác.
  - Phân biệt được PublishSubject, BehaviorSubject, ReplaySubject với StreamController.broadcast, và dùng ValueStream để giữ state hiện tại cho UI.
  - Triển khai được mẫu BLoC dựa trên Stream (Sink vào, ValueStream ra) với switchMap, startWith, onErrorReturn và publishValueSeeded như example github_search của rxdart.
  - Nhận diện được các bẫy Subject không close, pipeline cold chạy lại cho mỗi listener, error event lọt tới UI, và chọn được giữa rxdart, async*, stream_transform và thư viện bloc.
knowledge_gap: >
  Thiếu kiến thức này, lập trình viên tự viết debounce bằng Timer ở mọi màn hình, dùng asyncExpand hoặc flatMap cho ô tìm kiếm
  nên kết quả cũ đè kết quả mới khi mạng chậm, để hai widget cùng listen một pipeline khiến API bị gọi hai lần,
  quên close Subject làm rò rỉ listener, và đọc code BLoC cũ dùng BehaviorSubject mà không hiểu vì sao nó khác thư viện bloc hiện tại.
---

# RxDart and Reactive Streams

## Vấn đề cần giải quyết

[1.3.2 Streams](../../session_01/async/streams.md) đã dạy Stream của Dart: sự kiện, single-subscription và broadcast, `StreamController`, `map`/`where`/`distinct`/`asyncExpand`, `StreamTransformer`. Core API đủ để **tạo** và **tiêu thụ** một luồng sự kiện. Khi giao diện phản ứng theo thời gian và theo nhiều nguồn cùng lúc, nó bắt đầu thiếu:

- **Toán tử thời gian**: chờ người dùng ngừng gõ (debounce), chặn bấm nút liên tục (throttle). Ví dụ ô tìm ảnh ở 1.3.2 phải tự viết `debounce` bằng `Timer` và `StreamTransformer.fromBind`, gần 30 dòng cho một ý.
- **Huỷ việc cũ khi có việc mới**: `asyncExpand` xử lý từ khoá tuần tự; người dùng gõ "lake" rồi "lakes", kết quả "lake" vẫn hiện trước. Kotlin có `flatMapLatest`, Dart core không có.
- **Kết hợp nhiều nguồn**: từ khoá tìm kiếm *và* bộ lọc, email *và* mật khẩu. Mỗi khi một nguồn đổi phải tính lại từ giá trị mới nhất của tất cả.
- **Giá trị hiện tại**: broadcast stream không nhớ gì, màn hình mở sau khi đăng nhập không biết trạng thái đăng nhập (ví dụ `AuthState` ở 1.3.2). Dart core không có `StateFlow`.

Mỗi đội tự viết lại những thứ này thì mỗi đội viết một kiểu, và lỗi về huỷ subscription, timer, thứ tự sự kiện lặp lại ở khắp nơi. Đây là phần mà reactive programming (lập trình phản ứng) đã có bộ từ vựng chuẩn từ lâu: ReactiveX, thứ mà lập trình viên Android biết qua RxJava.

## Sau khi học xong

- Giải thích được rxdart mở rộng Stream của Dart thế nào (extension method, Rx.*, Subject) và vì sao mọi kết quả vẫn là Stream dùng được với StreamBuilder và await for.
- Phân biệt được switchMap, exhaustMap, asyncExpand và flatMap, và chọn đúng toán tử làm phẳng cùng debounceTime, throttleTime cho từng kiểu tương tác.
- Phân biệt được PublishSubject, BehaviorSubject, ReplaySubject với StreamController.broadcast, và dùng ValueStream để giữ state hiện tại cho UI.
- Triển khai được mẫu BLoC dựa trên Stream (Sink vào, ValueStream ra) với switchMap, startWith, onErrorReturn và publishValueSeeded như example github_search của rxdart.
- Nhận diện được các bẫy Subject không close, pipeline cold chạy lại cho mỗi listener, error event lọt tới UI, và chọn được giữa rxdart, async*, stream_transform và thư viện bloc.

## RxDart là gì?

**RxDart** là thư viện hiện thực API ReactiveX **ngay trên `Stream` của Dart**. Nó không tạo kiểu dữ liệu mới. Nó chỉ bổ sung ba thứ: **toán tử** (extension method trên `Stream`: `debounceTime`, `switchMap`, `scan`…), **hàm tạo stream** (`Rx.combineLatest2`, `Rx.merge`, `Rx.fromCallable`…) và **Subject** (một `StreamController` broadcast có thể nhớ giá trị). Mọi thứ rxdart trả về vẫn là một `Stream`.

**Mental model: bộ trạm lắp sẵn cho băng chuyền.** Ở 1.3.2, Stream là băng chuyền và listener đứng cuối băng. Core Dart cho bạn băng chuyền và vài trạm đơn giản (`map`, `where`). RxDart bán thêm các trạm lắp sẵn: trạm "chờ băng im lặng 300 ms" (`debounceTime`), trạm "món mới tới thì vứt món đang làm dở" (`switchMap`), trạm "ghép hai băng" (`combineLatest`). Subject là băng chuyền có thêm một chiếc kệ nhớ món gần nhất cho người đến muộn. Lắp bao nhiêu trạm thì đầu ra vẫn là một băng chuyền bình thường: `StreamBuilder`, `await for`, `listen` dùng được như cũ.

Package hiện tại là `rxdart` 0.28.0 (phát hành 14/6/2024), publisher `fluttercommunity.dev`, gắn nhãn Flutter Favorite trên pub.dev. Tình trạng bảo trì nằm ở mục [Lịch sử phát triển](#lịch-sử-phát-triển).

```yaml
# pubspec.yaml
dependencies:
  rxdart: ^0.28.0
  rxdart_flutter: ^0.0.2 # chỉ khi dùng ValueStreamBuilder (mục 8)
```

## Cách hoạt động

### 1. Mọi thứ vẫn là Stream: extension method và Rx.*

Từ rxdart 0.23.0 (12/2019), toán tử là **extension method** trên `Stream<T>`. Sau `import 'package:rxdart/rxdart.dart';`, mọi Stream, kể cả Stream do Firestore, `EventChannel` hay `async*` tạo ra, đều có thêm `.debounceTime(...)`, `.switchMap(...)`. Trước đó, bạn phải bọc stream trong class `Observable` riêng.

Mỗi toán tử là một `StreamTransformer` (khái niệm ở 1.3.2 mục 6) được gói lại. Bên trong, rxdart dùng chung một khung `forwardStream` + `ForwardingSink`. Khi có listener, khung này listen stream nguồn và chuyển từng sự kiện qua `onData`/`onError`/`onDone` của sink. Nó cũng chuyển `pause`, `resume`, `cancel` ngược về nguồn. Nhờ vậy một chuỗi toán tử rxdart giữ đúng hợp đồng Stream của Dart:

- **Lười**: chưa ai listen thì không toán tử nào chạy, giống `async*`.
- **Theo từng subscription**: mỗi lần listen chuỗi toán tử tạo một bộ trạng thái riêng (timer của debounce, subscription con của switchMap). Hệ quả quan trọng này được bàn ở mục 7.
- **Lỗi là một sự kiện, không tự kết thúc chuỗi**: README của rxdart ghi Observable của Rx kết thúc khi có lỗi, còn Stream của Dart phát error event rồi có thể chạy tiếp. Toán tử rxdart chuyển error event đi và vẫn nghe nguồn; nguồn có dừng sau lỗi hay không là do nguồn quyết định (1.3.2 mục 9). `PublishSubject` đầu vào thì không dừng.

Hàm tạo stream nằm trong class tĩnh `Rx`: `Rx.combineLatest2`/`combineLatestList`, `Rx.merge`, `Rx.zip2`, `Rx.concat`, `Rx.fromCallable`, `Rx.defer`, `Rx.timer`, `Rx.retry`, `Rx.forkJoin2`… Các stream con như `CombineLatestStream`, `MergeStream` đều `extends Stream`.

> [!NOTE]
> Toán tử nào core đã có thì rxdart không làm lại: `map`, `where`, `distinct`, `asyncMap`, `asyncExpand`, `take`, `handleError` vẫn là của `dart:async`. Ví dụ, `concatMap` bị deprecate từ 0.23.0 và đã bị gỡ, vì `asyncExpand` của core làm đúng việc đó.

### 2. Toán tử thời gian: debounceTime và throttleTime

Hai toán tử này đều bỏ bớt sự kiện đến dồn dập. Khác nhau ở chỗ **giữ cái nào**:

| | `debounceTime(d)` | `throttleTime(d)` |
|---|---|---|
| Giữ | Sự kiện **cuối cùng** sau khi nguồn im lặng đủ `d` | Sự kiện **đầu tiên**, rồi bỏ qua mọi sự kiện trong `d` sau đó (mặc định `leading: true, trailing: false`) |
| Phản hồi | Trễ ít nhất `d` sau lần cuối | Ngay lập tức với lần đầu |
| Hợp với | Ô tìm kiếm, kiểm tra tên người dùng đã tồn tại, lưu nháp tự động | Nút "Tải lại", nút thích, sự kiện cuộn gọi tải trang |
| Khi nguồn đóng | Sự kiện đang chờ vẫn được phát ra trước done event | Không phát thêm (mặc định `trailing: false`) |

Kotlin Flow có `debounce` tương đương `debounceTime`. Flow không có `throttleFirst` dựng sẵn; RxJava có `throttleFirst`, tương đương `throttleTime` mặc định.

#### Ví dụ: nút "Tải lại" và ô tìm kiếm cùng nhận sự kiện dồn dập

**Bài toán:** người dùng bấm "Tải lại" bốn lần liền trong 300 ms và đồng thời gõ "l", "la", "lak", "lake". Feed chỉ nên tải lại một lần, ngay lần bấm đầu. Ô tìm kiếm chỉ tìm "lake", sau khi người dùng ngừng gõ.

**Luồng chạy:**

1. Mỗi lần bấm và mỗi phím gõ được đẩy vào một `PublishSubject` (Subject học ở mục 6; ở đây coi như `StreamController.broadcast`).
2. `throttleTime(500ms)` cho lần bấm #1 đi qua ngay, rồi bỏ mọi lần bấm trong 500 ms sau.
3. `debounceTime(500ms)` khởi động lại hẹn giờ ở mỗi phím gõ; 500 ms sau phím cuối ("lake", lúc 300 ms) mới cho "lake" đi qua.
4. Màn hình đóng thì close các Subject.

```mermaid
sequenceDiagram
    participant U as Người dùng
    participant T as throttleTime 500ms
    participant D as debounceTime 500ms
    participant F as Feed và Search
    U->>T: (1) bấm 1, 2, 3, 4 trong 300ms
    T->>F: (2) chỉ lần bấm 1, ngay lúc 0ms
    U->>D: (1) gõ l, la, lak, lake
    Note over D: (3) mỗi phím khởi động lại hẹn giờ
    D->>F: (3) lake, lúc 800ms
    U->>T: bấm 5 lúc 900ms, đã hết cửa sổ
    T->>F: lần bấm 5
```

**Code:**

```dart
// reload_and_search.dart
import 'dart:async';

import 'package:rxdart/rxdart.dart';

final _clock = Stopwatch()..start();
String get _t => '${(_clock.elapsedMilliseconds / 100).round() * 100}ms';

Future<void> main() async {
  final reloadTaps = PublishSubject<int>(); // (1) mỗi lần bấm "Tải lại"
  final queries = PublishSubject<String>(); // (1) mỗi phím gõ trong ô tìm kiếm

  reloadTaps
      .throttleTime(const Duration(milliseconds: 500)) // (2) lấy lần đầu, bỏ qua 500ms sau đó
      .listen((tap) => print('[$_t] Tải lại feed (lần bấm #$tap)'));

  queries
      .debounceTime(const Duration(milliseconds: 500)) // (3) chờ im lặng 500ms
      .listen((q) => print('[$_t] Tìm "$q"'));

  for (var i = 1; i <= 4; i++) {
    reloadTaps.add(i);
    queries.add('lake'.substring(0, i)); // l, la, lak, lake
    await Future<void>.delayed(const Duration(milliseconds: 100));
  }
  await Future<void>.delayed(const Duration(milliseconds: 500));
  reloadTaps.add(5);
  await Future<void>.delayed(const Duration(milliseconds: 600));

  await reloadTaps.close(); // (4) Subject do mình tạo thì mình close
  await queries.close();
}
```

**Kết quả** (đã chạy với rxdart 0.28.0):

```text
[0ms] Tải lại feed (lần bấm #1)
[800ms] Tìm "lake"
[900ms] Tải lại feed (lần bấm #5)
```

So với 1.3.2: một dòng `debounceTime` thay cho cả hàm `debounce` tự viết, gồm cả việc huỷ timer khi listener cancel.

### 3. Toán tử làm phẳng: switchMap, exhaustMap, asyncExpand, flatMap

Rất nhiều sự kiện UI kích hoạt một **việc bất đồng bộ**: từ khoá thành request tìm kiếm, lần bấm thành request gửi form. Mỗi việc được mô tả bằng một stream con, và câu hỏi thiết kế là: **sự kiện mới tới khi việc cũ chưa xong thì làm gì?** Bốn toán tử là bốn câu trả lời:

| Toán tử | Việc cũ chưa xong, sự kiện mới tới | Hợp với | Kotlin Flow |
|---|---|---|---|
| `switchMap` | **Huỷ** subscription của việc cũ, chạy việc mới | Tìm kiếm, tải chi tiết theo mục đang chọn: chỉ cái mới nhất có nghĩa | `flatMapLatest` |
| `exhaustMap` | **Bỏ qua** sự kiện mới cho tới khi việc cũ xong | Nút gửi, đăng nhập, kéo để làm mới: chống gửi trùng | Không có dựng sẵn |
| `asyncExpand` (core) | **Xếp hàng**, chạy việc mới sau khi việc cũ xong | Ghi tuần tự, đồng bộ từng trang | `flatMapConcat` |
| `flatMap` | **Chạy song song**, kết quả đến theo thứ tự hoàn thành (tham số `maxConcurrent` để giới hạn) | Tải nhiều ảnh độc lập | `flatMapMerge` |

Cách `switchMap` huỷ và chuyển sang stream con mới được đọc từ source ở [Deep Dive](#deep-dive-switchmap-và-behaviorsubject-bên-trong-rxdart-0280).

> [!IMPORTANT]
> "Huỷ" ở đây là huỷ **subscription**, không phải huỷ công việc. Một `Future` đang chạy (request `http.get`) không dừng được: nó vẫn chạy tới cuối, chỉ là kết quả không ai nhận. Muốn dừng thật thì nguồn con phải hỗ trợ huỷ trong `onCancel` (như `abort()` ở ví dụ `StreamController` của 1.3.2 mục 4).

#### Ví dụ: kết quả tìm ảnh cũ đè kết quả mới

**Bài toán:** ô tìm ảnh gửi "lake" (server trả lời chậm, 300 ms) rồi 150 ms sau gửi "lakes" (trả lời nhanh, 100 ms). Kết quả hiển thị cuối cùng phải là "lakes".

**Luồng chạy:**

1. "lake" tới, toán tử tạo stream con gọi API "lake".
2. Stream con dùng `Rx.fromCallable`: chỉ gọi API khi có listener, kết quả thành một data event.
3. "lakes" tới lúc 150 ms, khi request "lake" chưa xong.
4. Mỗi toán tử xử lý (3) theo cách riêng:
   - (4a) `asyncExpand` chờ "lake" xong rồi mới chạy "lakes".
   - (4b) `switchMap` huỷ subscription "lake" và chạy "lakes" ngay.
   - (4c) `exhaustMap` bỏ qua "lakes".
   - (4d) `flatMap` chạy cả hai, "lakes" xong trước, "lake" đến sau và **đè** lên.

```mermaid
sequenceDiagram
    participant Q as queries
    participant S as switchMap
    participant A as searchPhotos
    participant UI as Lưới ảnh
    Q->>S: (1) lake
    S->>A: (2) listen stream con, gọi API lake
    Q->>S: (3) lakes lúc 150ms
    S->>S: (4b) cancel subscription lake
    S->>A: (4b) gọi API lakes
    A-->>S: kết quả lakes lúc 250ms
    S-->>UI: hiện lakes
    A-->>S: kết quả lake lúc 300ms, không ai nhận
```

**Code:**

```dart
// stale_results.dart
import 'dart:async';

import 'package:rxdart/rxdart.dart';

// Giả lập Unsplash.searchPhotos: "lake" chậm (300ms), "lakes" nhanh (100ms).
Future<List<String>> searchPhotos(String query) async {
  await Future<void>.delayed(Duration(milliseconds: query == 'lake' ? 300 : 100));
  print('  API trả về: $query');
  return ['$query #1', '$query #2'];
}

// (2) mỗi từ khoá thành một stream con phát kết quả của request đó
Stream<String> search(String query) =>
    Rx.fromCallable(() => searchPhotos(query)).map((photos) => '$query -> $photos');

Future<void> run(
  String name,
  Stream<String> Function(Stream<String> queries) flatten,
) async {
  print(name);
  final queries = PublishSubject<String>();
  final done = flatten(queries).listen((r) => print('  UI hiện: $r')).asFuture<void>();
  queries.add('lake'); // (1) từ khoá đầu, request chậm
  await Future<void>.delayed(const Duration(milliseconds: 150));
  queries.add('lakes'); // (3) từ khoá mới tới khi "lake" chưa xong
  await Future<void>.delayed(const Duration(milliseconds: 400));
  await queries.close();
  await done;
}

Future<void> main() async {
  await run('asyncExpand (concatMap):', (q) => q.asyncExpand(search)); // (4a)
  await run('switchMap:', (q) => q.switchMap(search)); // (4b)
  await run('exhaustMap:', (q) => q.exhaustMap(search)); // (4c)
  await run('flatMap:', (q) => q.flatMap(search)); // (4d)
}
```

**Kết quả:**

```text
asyncExpand (concatMap):
  API trả về: lake
  UI hiện: lake -> [lake #1, lake #2]
  API trả về: lakes
  UI hiện: lakes -> [lakes #1, lakes #2]
switchMap:
  API trả về: lakes
  UI hiện: lakes -> [lakes #1, lakes #2]
  API trả về: lake
exhaustMap:
  API trả về: lake
  UI hiện: lake -> [lake #1, lake #2]
flatMap:
  API trả về: lakes
  UI hiện: lakes -> [lakes #1, lakes #2]
  API trả về: lake
  UI hiện: lake -> [lake #1, lake #2]
```

Với `flatMap`, màn hình kết thúc ở kết quả **sai** ("lake") dù người dùng gõ "lakes": lỗi kinh điển của ô tìm kiếm trên mạng chậm. Dòng "API trả về: lake" trong khối switchMap xác nhận callout trên: request vẫn chạy xong, chỉ là không ai nhận.

Kịch bản mô phỏng `Unsplash.searchPhotos` của flutter/samples `desktop_photo_search` (API giả lập, độ trễ là phần thêm).

### 4. Kết hợp nhiều stream: combineLatest, merge, zip, withLatestFrom

| Toán tử | Phát khi | Giá trị phát ra | Hợp với |
|---|---|---|---|
| `Rx.combineLatest2(a, b, f)` | **Bất kỳ** nguồn nào phát, sau khi **mọi** nguồn đã phát ít nhất một lần | `f(giá trị mới nhất của a, của b)` | Từ khoá + bộ lọc; form nhiều trường |
| `Rx.merge([a, b])` | Bất kỳ nguồn nào phát | Chính giá trị đó (cùng kiểu) | Gộp nhiều nguồn sự kiện cùng loại: pull-to-refresh và nút "Thử lại" |
| `Rx.zip2(a, b, f)` | Khi đủ một cặp mới, ghép theo thứ tự | `f(a thứ n, b thứ n)` | Ghép từng cặp request/response; ít dùng cho UI |
| `a.withLatestFrom(b, f)` | Chỉ khi **a** phát | `f(a, giá trị mới nhất của b)` | Lần bấm "Gửi" lấy nội dung form hiện tại; b đổi thì không gửi |

`combineLatest` **chờ mọi nguồn có giá trị đầu tiên**. Bộ lọc chưa từng được chọn thì không có kết quả nào, nên nguồn có giá trị mặc định thường đi kèm `startWith(mặcĐịnh)`. Tương đương Kotlin: `combine`, `merge`, `zip`; Flow không có `withLatestFrom` dựng sẵn.

#### Ví dụ: tìm ảnh theo từ khoá và hướng ảnh

**Bài toán:** API tìm ảnh nhận `query` và `orientation` (landscape, portrait, squarish). Mặc định là portrait. Người dùng đổi một trong hai thì tìm lại, chọn lại đúng giá trị đang có thì không gọi API.

**Luồng chạy:**

1. Từ khoá đi qua `debounceTime` như mục 2.
2. Hướng ảnh bắt đầu bằng `startWith(portrait)` để `combineLatest2` không phải chờ người dùng chọn.
3. `combineLatest2` gộp giá trị mới nhất của hai nguồn thành một record `(query:, orientation:)`.
4. `distinct` bỏ yêu cầu trùng yêu cầu ngay trước. Record của Dart so sánh theo giá trị, nên không cần tự viết `==` (record ở [1.2.2 Variables and Types](../../session_01/dart/variables_and_types.md)).
5. `switchMap` gọi API; yêu cầu mới huỷ kết quả cũ.
6. Đổi hướng ảnh: `combineLatest2` phát lại với từ khoá cũ và hướng mới.

```mermaid
flowchart LR
    Q["queries"] --> D["(1) debounceTime 300ms"]
    O["orientations"] --> S["(2) startWith portrait"]
    D --> C["(3) combineLatest2 thành record"]
    S --> C
    C --> X["(4) distinct"]
    X --> M["(5) switchMap gọi searchPhotos"]
    M --> UI["Lưới ảnh"]
```

**Code:**

```dart
// photo_search_filters.dart
import 'dart:async';

import 'package:rxdart/rxdart.dart';

enum SearchPhotosOrientation { landscape, portrait, squarish }

// Giả lập Unsplash.searchPhotos(query:, orientation:).
Future<List<String>> searchPhotos({
  required String query,
  SearchPhotosOrientation? orientation,
}) async {
  await Future<void>.delayed(const Duration(milliseconds: 50));
  print('  GET /search/photos?query=$query&orientation=${orientation?.name}');
  return ['$query (${orientation?.name}) #1'];
}

Future<void> main() async {
  final queries = PublishSubject<String>();
  final orientations = PublishSubject<SearchPhotosOrientation>();

  final results = Rx.combineLatest2(
    queries.debounceTime(const Duration(milliseconds: 300)), // (1)
    orientations.startWith(SearchPhotosOrientation.portrait), // (2) có giá trị mặc định
    (query, orientation) => (query: query, orientation: orientation), // (3) gộp thành record
  )
      .distinct() // (4) cùng query + orientation thì bỏ
      .switchMap((request) => Stream.fromFuture(searchPhotos(
            query: request.query,
            orientation: request.orientation,
          ))); // (5)

  final sub = results.listen((photos) => print('UI: $photos'));

  print('Người dùng gõ "lake"');
  queries.add('lake');
  await Future<void>.delayed(const Duration(milliseconds: 500));
  print('Người dùng chọn Landscape');
  orientations.add(SearchPhotosOrientation.landscape); // (6) tìm lại với query cũ
  await Future<void>.delayed(const Duration(milliseconds: 200));
  print('Người dùng chọn lại Landscape');
  orientations.add(SearchPhotosOrientation.landscape); // (4) distinct chặn
  await Future<void>.delayed(const Duration(milliseconds: 200));

  await sub.cancel();
  await queries.close();
  await orientations.close();
}
```

**Kết quả:**

```text
Người dùng gõ "lake"
  GET /search/photos?query=lake&orientation=portrait
UI: [lake (portrait) #1]
Người dùng chọn Landscape
  GET /search/photos?query=lake&orientation=landscape
UI: [lake (landscape) #1]
Người dùng chọn lại Landscape
```

Chuyển thể từ flutter/samples `desktop_photo_search/material/lib/src/unsplash/unsplash.dart`: `searchPhotos` nhận `query` và `orientation` kiểu `SearchPhotosOrientation`, còn `PhotoSearchModel.addSearch` gọi nó với `SearchPhotosOrientation.portrait` cố định. Phần thêm: cho người dùng đổi hướng ảnh và ghép hai nguồn bằng rxdart. Sample gốc dùng `ChangeNotifier`, không dùng rxdart.

### 5. Trạng thái trong một pipeline: startWith, scan, onErrorReturn

Khi dùng Stream làm **state** cho UI, mỗi sự kiện đầu vào phải thành một chuỗi state: đang tải, có kết quả, rỗng, lỗi. Ba nhóm toán tử làm việc đó:

- **Giá trị khởi đầu**: `startWith(x)`, `startWithMany([...])` phát `x` trước mọi sự kiện của nguồn. Đặt trong stream con thì mỗi request đều bắt đầu bằng `SearchLoading`.
- **Tích luỹ**: `scan((tíchLuỹ, giáTrị, index) => ..., seed)` giống `fold` nhưng phát kết quả trung gian sau mỗi sự kiện. Ví dụ gộp từng trang kết quả thành danh sách dài dần khi cuộn. Kotlin: `scan`/`runningFold`.
- **Biến lỗi thành state**: `onErrorReturn(value)`, `onErrorReturnWith((e, st) => value)`, `onErrorResume((e, st) => stream)`, `onErrorResumeNext(stream)` thay error event bằng giá trị hoặc stream khác. Kotlin: `catch { emit(...) }`.

**Đặt xử lý lỗi ở đâu?** Error event không tự kết thúc chuỗi toán tử (mục 1), nên một request lỗi không làm "chết" ô tìm kiếm có đầu vào là Subject như trong RxJava. Vẫn nên đặt `onErrorReturn` **trong stream con** của `switchMap`, vì lỗi thuộc về một request và phải thành state của request đó. UI khi đó chỉ nhận data event, không phải xử lý `snapshot.hasError`, và `BehaviorSubject`/`ValueStreamBuilder` (mục 6, 8) không phải giữ lỗi lẫn với giá trị.

#### Ví dụ: hàm _search của example github_search

**Bài toán:** mỗi từ khoá tìm repository GitHub phải cho ra chuỗi state: ô trống thì về màn hình giới thiệu; có từ khoá thì Loading rồi Populated, Empty hoặc Error.

**Luồng chạy:**

1. Từ khoá rỗng: trả về ngay `Stream.value(SearchNoTerm())`.
2. `Rx.fromCallable` gọi API khi stream con được listen, tức là khi `switchMap` chọn từ khoá này.
3. `map` đổi kết quả thành `SearchEmpty` hoặc `SearchPopulated`.
4. `startWith` phát `SearchLoading` trước khi có kết quả.
5. `onErrorReturn` đổi lỗi mạng của riêng request này thành `SearchError`.

```mermaid
flowchart TD
    T["term"] --> E{"(1) term rỗng?"}
    E -->|Có| N["SearchNoTerm"]
    E -->|Không| F["(2) Rx.fromCallable gọi api.search"]
    F --> M["(3) map thành Empty hoặc Populated"]
    M --> S["(4) startWith SearchLoading"]
    S --> R["(5) onErrorReturn SearchError"]
```

**Code:**

```dart
// search_states.dart
import 'dart:async';

import 'package:rxdart/rxdart.dart';

sealed class SearchState {
  const SearchState();
}

class SearchNoTerm extends SearchState {
  const SearchNoTerm();
}

class SearchLoading extends SearchState {
  const SearchLoading();
}

class SearchEmpty extends SearchState {
  const SearchEmpty();
}

class SearchError extends SearchState {
  const SearchError();
}

class SearchPopulated extends SearchState {
  const SearchPopulated(this.repos);
  final List<String> repos;
}

// Giả lập GithubApi.search: "x" trả rỗng, "err" lỗi mạng.
Future<List<String>> searchRepos(String term) async {
  await Future<void>.delayed(const Duration(milliseconds: 50));
  if (term == 'err') throw Exception('SocketException: Failed host lookup');
  if (term == 'x') return [];
  return ['$term/$term', '$term/awesome-$term'];
}

Stream<SearchState> search(String term) => term.isEmpty
    ? Stream.value(const SearchNoTerm()) // (1)
    : Rx.fromCallable(() => searchRepos(term)) // (2)
        .map<SearchState>(
            (repos) => repos.isEmpty ? const SearchEmpty() : SearchPopulated(repos)) // (3)
        .startWith(const SearchLoading()) // (4)
        .onErrorReturn(const SearchError()); // (5)

String describe(SearchState s) => switch (s) {
      SearchNoTerm() => 'NoTerm',
      SearchLoading() => 'Loading',
      SearchEmpty() => 'Empty',
      SearchError() => 'Error',
      SearchPopulated(:final repos) => 'Populated $repos',
    };

Future<void> main() async {
  final terms = PublishSubject<String>();
  final sub = terms.switchMap(search).listen((s) => print('UI: ${describe(s)}'));
  for (final term in ['rxdart', 'err', 'x', '']) {
    terms.add(term);
    await Future<void>.delayed(const Duration(milliseconds: 100));
  }
  await sub.cancel();
  await terms.close();
}
```

**Kết quả:**

```text
UI: Loading
UI: Populated [rxdart/rxdart, rxdart/awesome-rxdart]
UI: Loading
UI: Error
UI: Loading
UI: Empty
UI: NoTerm
```

Sau lỗi của "err", từ khoá "x" vẫn được tìm bình thường. Chuyển thể từ `examples/flutter/github_search/lib/bloc/search_bloc.dart` (hàm `_search`) và `search_state.dart` của repo ReactiveX/rxdart. Bản gốc gọi `GithubApi` thật, và `SearchState` kế thừa `Equatable`. Phần thêm: API giả lập và `main` để chạy bằng `dart run`. `sealed class` và `switch` theo pattern thuộc [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md) và [1.2.3 Control Flow and Patterns](../../session_01/dart/control_flow_patterns.md).

### 6. Subjects: PublishSubject, BehaviorSubject, ReplaySubject

Subject là chỗ **đưa sự kiện từ code mệnh lệnh** (callback `onChanged`, lần bấm nút) **vào thế giới Stream**, giống `StreamController`. Đọc source `subject.dart` thấy rõ bản chất: `abstract class Subject<T> extends StreamView<T> implements StreamController<T>`. Constructor bọc một `StreamController.broadcast` và `assert` rằng stream là broadcast. Vì vậy mọi Subject đều:

- **Là broadcast**: nhiều listener, listener đến muộn không nhận sự kiện cũ (trừ phần Behavior/Replay nhớ thêm).
- **Không hỗ trợ pause về nguồn**: getter/setter `onPause`, `onResume` ném `UnsupportedError`.
- **Có `add`, `addError`, `close`, `sink`, `stream`** như `StreamController`. Lớp con can thiệp qua hook `onAdd`/`onAddError` để ghi nhớ giá trị, không override `add`.

| | `StreamController.broadcast()` | `PublishSubject` | `BehaviorSubject` | `ReplaySubject` |
|---|---|---|---|---|
| Listener đến muộn nhận | Không gì | Không gì | **Giá trị (hoặc lỗi) gần nhất** | **Mọi giá trị đã phát** (giới hạn bởi `maxSize`) |
| Đọc đồng bộ | Không | Không | `value`, `valueOrNull`, `hasValue`, `error`, `lastEventOrNull` | `values`, `errors` |
| Kotlin gần nhất | `MutableSharedFlow()` | `MutableSharedFlow()` | `MutableStateFlow` (khác ở dưới) | `MutableSharedFlow(replay = n)` |

`PublishSubject` gần như chính là `StreamController.broadcast` (source chỉ truyền `controller.stream` qua); nó tồn tại cho đủ bộ Rx và có kiểu `Subject` chung. `BehaviorSubject` trả lời câu "giá trị hiện tại là gì": nó nhớ sự kiện gần nhất, phát lại sự kiện đó cho **mỗi** listener mới, và implement `ValueStream<T>` (có `value` đọc đồng bộ). Cách nó làm được đọc từ source ở Deep Dive.

`BehaviorSubject` **không phải** `MutableStateFlow`:

| | `BehaviorSubject` | `MutableStateFlow` |
|---|---|---|
| Giá trị ban đầu | Không bắt buộc (`BehaviorSubject()` rỗng, `value` ném `ValueStreamError`); dùng `.seeded(x)` để có | Bắt buộc |
| Giá trị trùng | Phát lại mọi lần `add`, kể cả bằng giá trị cũ | Bỏ qua (so sánh `equals`) |
| Lỗi | Có thể giữ lỗi (`addError`) | Không có trạng thái lỗi |
| Kết thúc | Phải `close()` | Không kết thúc |

#### Ví dụ: màn hình mở sau khi trạng thái đăng nhập đã đổi

**Bài toán:** tiếp tục ví dụ `AuthState` của 1.3.2. Người dùng đăng nhập, đăng xuất, đăng nhập lại *trước khi* màn hình Settings mở. Settings cần biết ngay trạng thái hiện tại, và sau đó nhận mọi thay đổi.

**Luồng chạy:**

1. `BehaviorSubject.seeded(signedOut)` có giá trị ngay từ đầu.
2. Ba sự kiện được phát khi chưa ai nghe.
3. Settings listen: broadcast và `PublishSubject` không đưa gì; `BehaviorSubject` đưa `signedIn` (gần nhất); `ReplaySubject(maxSize: 2)` đưa hai sự kiện cuối.
4. Code mệnh lệnh đọc `behavior.value` đồng bộ, không cần listen.
5. Sự kiện mới tới mọi listener.
6. Close mọi Subject khi không dùng nữa.

```mermaid
sequenceDiagram
    participant A as AuthService
    participant B as BehaviorSubject
    participant S as Settings
    A->>B: (1) seeded signedOut
    A->>B: (2) signedIn, signedOut, signedIn
    S->>B: (3) listen
    B-->>S: (3) signedIn, giá trị gần nhất
    S->>B: (4) đọc value đồng bộ
    A->>B: (5) signedOut
    B-->>S: (5) signedOut
    A->>B: (6) close
```

**Code:**

```dart
// auth_subjects.dart
import 'dart:async';

import 'package:rxdart/rxdart.dart';

enum AuthState { signedOut, signedIn }

Future<void> main() async {
  final broadcast = StreamController<AuthState>.broadcast();
  final publish = PublishSubject<AuthState>();
  final behavior = BehaviorSubject<AuthState>.seeded(AuthState.signedOut); // (1)
  final replay = ReplaySubject<AuthState>(maxSize: 2); // nhớ 2 sự kiện gần nhất

  // (2) đăng nhập, đăng xuất, đăng nhập lại; chưa màn hình nào nghe
  for (final s in [AuthState.signedIn, AuthState.signedOut, AuthState.signedIn]) {
    broadcast.add(s);
    publish.add(s);
    behavior.add(s);
    replay.add(s);
  }

  // (3) màn hình Settings mở sau đó mới listen
  broadcast.stream.listen((s) => print('broadcast -> Settings: $s'));
  publish.listen((s) => print('PublishSubject -> Settings: $s'));
  behavior.listen((s) => print('BehaviorSubject -> Settings: $s'));
  replay.listen((s) => print('ReplaySubject -> Settings: $s'));

  print('behavior.value = ${behavior.value}'); // (4) đọc đồng bộ
  await Future<void>.delayed(Duration.zero);

  print('Người dùng đăng xuất');
  for (final c in <StreamSink<AuthState>>[broadcast, publish, behavior, replay]) {
    c.add(AuthState.signedOut); // (5)
  }
  await Future<void>.delayed(Duration.zero);

  await Future.wait([broadcast.close(), publish.close(), behavior.close(), replay.close()]); // (6)
}
```

**Kết quả:**

```text
behavior.value = AuthState.signedIn
BehaviorSubject -> Settings: AuthState.signedIn
ReplaySubject -> Settings: AuthState.signedOut
ReplaySubject -> Settings: AuthState.signedIn
Người dùng đăng xuất
broadcast -> Settings: AuthState.signedOut
PublishSubject -> Settings: AuthState.signedOut
BehaviorSubject -> Settings: AuthState.signedOut
ReplaySubject -> Settings: AuthState.signedOut
```

`behavior.value` in ra trước mọi dòng listener: đọc `value` là đồng bộ, còn sự kiện tới listener vẫn đi qua microtask như mọi Stream (1.3.2 mục 1).

> [!WARNING]
> Sau một lần `addError`, `BehaviorSubject` giữ lỗi đó trong `error`/`hasError` **kể cả khi đã `add` giá trị mới** (source 0.28.0: `setValue` không xoá lỗi; chạy thử `seeded(1)` → `addError` → `add(2)` cho `hasError == true`, `value == 2`). Giữa lúc lỗi và lần `add` kế tiếp, `value` vẫn trả giá trị trước lỗi. Muốn biết sự kiện **cuối cùng** là giá trị hay lỗi, dùng `isLastEventValue`/`isLastEventError` hoặc `lastEventOrNull` (thêm ở 0.28.0). Cách an toàn hơn là đừng đưa lỗi vào Subject dùng làm state (mục 5).

### 7. Hot, cold và chia sẻ một pipeline

Theo bảng "Rx Observables vs Dart Streams" trong README của rxdart: Observable "cold" của Rx cho mỗi subscriber một luồng dữ liệu riêng, còn Stream single-subscription của Dart chỉ cho một subscriber. "Hot" tương ứng với broadcast stream, và mọi Subject đều hot.

Bẫy nằm ở chỗ: **nguồn hot không làm pipeline hot.** `queries` là `PublishSubject` (hot), nhưng `queries.debounceTime(...).switchMap(search)` là một chuỗi toán tử, và theo mục 1, mỗi lần listen chuỗi này tạo bộ timer và subscription con riêng. Hai widget cùng listen thì có hai debounce, hai `switchMap`, **hai request**.

Để nhiều listener dùng chung một lần chạy, rxdart có `ConnectableStream`. Nó listen nguồn **một lần** và phát lại qua một Subject bên trong:

| Toán tử | Subject bên trong | Bắt đầu chạy | Dừng |
|---|---|---|---|
| `publish()` / `publishValue()` / `publishValueSeeded(x)` / `publishReplay()` | Publish / Behavior / Behavior có seed / Replay | Khi gọi `connect()` | Cancel subscription mà `connect()` trả về |
| `share()` / `shareValue()` / `shareValueSeeded(x)` / `shareReplay()` | Như trên | Listener đầu tiên (`refCount`) | Listener cuối cùng rời đi |

Kotlin: `shareIn`/`stateIn` (`SharingStarted.WhileSubscribed` gần với `share*`, `Eagerly` gần với `publish*` + `connect()` ngay). RxJava: `shareValue` ≈ `replay(1).refCount()`, `publishValue` + `connect()` ≈ `replay(1)` + `connect()`.

#### Ví dụ: hai widget cùng hiện kết quả tìm kiếm

**Bài toán:** danh sách kết quả và dòng "N kết quả" trên AppBar cùng nghe một stream kết quả. Mỗi từ khoá chỉ được gọi API một lần.

**Luồng chạy:**

1. Hai listener cùng listen `results`.
2. Một từ khoá được đẩy vào.
3. Không chia sẻ: mỗi listener có pipeline riêng, API bị gọi hai lần.
4. `shareValueSeeded([])`: một subscription tới pipeline, kết quả phát cho cả hai, listener mới nhận ngay giá trị gần nhất.

```mermaid
flowchart LR
    T["terms"] --> P1["debounce + switchMap bản 1"] --> L["ResultList"]
    T --> P2["debounce + switchMap bản 2"] --> C["AppBarCount"]
    T2["terms"] --> P["debounce + switchMap"] --> SH["(4) shareValueSeeded"]
    SH --> L2["ResultList"]
    SH --> C2["AppBarCount"]
```

**Code:**

```dart
// shared_search.dart
import 'dart:async';

import 'package:rxdart/rxdart.dart';

var apiCalls = 0;
Future<List<String>> searchRepos(String term) async {
  apiCalls++;
  await Future<void>.delayed(const Duration(milliseconds: 50));
  return ['$term/$term'];
}

Future<void> demo(String name, Stream<List<String>> Function(Stream<String>) build) async {
  apiCalls = 0;
  final terms = PublishSubject<String>();
  final results = build(terms);
  // (1) hai widget cùng nghe
  final list = results.listen((r) => print('  ResultList: $r'));
  final counter = results.listen((r) => print('  AppBarCount: ${r.length} kết quả'));
  terms.add('rxdart'); // (2)
  await Future<void>.delayed(const Duration(milliseconds: 400));
  print('$name: API được gọi $apiCalls lần');
  await list.cancel();
  await counter.cancel();
  await terms.close();
}

Future<void> main() async {
  // (3) không chia sẻ
  await demo('Không share', (terms) => terms
      .debounceTime(const Duration(milliseconds: 250))
      .switchMap((t) => Rx.fromCallable(() => searchRepos(t))));

  // (4) một subscription tới pipeline, mọi listener dùng chung
  await demo('shareValueSeeded', (terms) => terms
      .debounceTime(const Duration(milliseconds: 250))
      .switchMap((t) => Rx.fromCallable(() => searchRepos(t)))
      .shareValueSeeded(const []));
}
```

**Kết quả:**

```text
  ResultList: [rxdart/rxdart]
  AppBarCount: 1 kết quả
Không share: API được gọi 2 lần
  ResultList: []
  AppBarCount: 0 kết quả
  ResultList: [rxdart/rxdart]
  AppBarCount: 1 kết quả
shareValueSeeded: API được gọi 1 lần
```

UI giống nhau ở hai trường hợp; chỉ bộ đếm (trong app: log network, rate limit) lộ ra request trùng.

### 8. Hiện lên UI: StreamBuilder và ValueStreamBuilder

`StreamBuilder` (widget của framework, đã gặp ở 1.3.2) listen stream trong `State` và cancel khi widget bị gỡ. Với stream state, có hai điểm cần làm đúng:

- **Tạo stream một lần**, trong `initState` hoặc trong đối tượng sống lâu hơn widget, không tạo trong `build`. Mỗi lần `build` tạo pipeline mới thì `StreamBuilder` cancel cái cũ, listen cái mới, và theo mục 7 thì chạy lại request ([3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md) về `initState`/`dispose`).
- **Frame đầu tiên**: `StreamBuilder` build lần đầu *trước khi* có sự kiện, nên `snapshot.data` là `null`. Lần build đầu này không đợi được microtask chứa giá trị của `BehaviorSubject`. Truyền `initialData: bloc.state.value` (đọc đồng bộ từ `ValueStream`) để tránh một frame trống. Bài companion của Google I/O 2018 cũng nêu `ValueObservable` (tên cũ của `ValueStream`) để bỏ "one-frame flash" này.

Package `rxdart_flutter` (0.0.2, 3/2025, cùng repo ReactiveX/rxdart) có widget dành riêng cho `ValueStream`:

- `ValueStreamBuilder<T>(stream:, builder: (context, value, child), buildWhen:)`: đọc `stream.value` trong `initState`, nên `builder` luôn nhận **giá trị không null**. Nó yêu cầu `hasValue == true`, không thì hiện `ErrorWidget` với `ValueStreamHasNoValueError`. Stream phát error event thì nó báo `UnhandledStreamError`. Đây là lý do thêm để biến lỗi thành state ở mục 5.
- `ValueStreamListener`: chạy side effect (SnackBar, điều hướng) khi giá trị đổi, không rebuild.
- `ValueStreamConsumer`: gộp cả hai.

`buildWhen` và `Listener`/`Consumer` có cùng ý tưởng với `BlocBuilder`/`BlocListener` ở [4.2.3 BLoC and Cubit](bloc_cubit.md).

### 9. Mẫu BLoC gốc 2018: Sink vào, Stream ra

BLoC (Business Logic Component) **ra đời như một mẫu thiết kế, trước khi có thư viện**. Paolo Soares (Google) trình bày nó ở DartConf 1/2018 trong talk "Flutter / AngularDart – Code sharing, better together", với mục tiêu dùng chung logic giữa app Flutter và web AngularDart; bài companion của Google I/O 2018 ghi mẫu do Cong Hui, Paolo Soares và Wenfan Huang ở Google nghĩ ra. Ý chính: logic nằm trong một class Dart thuần, không phụ thuộc nền tảng, giao diện công khai **chỉ gồm Sink (đầu vào) và Stream (đầu ra)**. Flutter và AngularDart đều listen được Stream nên cùng một class chạy ở cả hai. Bài companion (1/6/2018) khuyên: một BLoC cho mỗi màn hình hoặc widget đủ phức tạp, tránh truyền BLoC này làm tham số của BLoC kia mà chỉ nối output cần thiết vào input tương ứng, và cẩn thận vì hàng trăm stream có thể ảnh hưởng hiệu năng.

Cộng đồng hiện thực mẫu chủ yếu bằng rxdart: `PublishSubject`/`StreamController` làm Sink, chuỗi toán tử ở giữa, `BehaviorSubject`/`ValueStream` làm Stream ra. Example `github_search` của rxdart chính là dạng này ("Ví dụ thực tế").

**Vì sao thư viện `bloc` hiện tại khác.** Package `bloc` (Felix Angelov, từ 10/2018) đóng gói mẫu thành class có quy ước: event vào qua `add`, state ra luôn có giá trị ban đầu, logic viết **mệnh lệnh** trong handler `on<Event>` gọi `emit`, còn toán tử thời gian/làm phẳng chỉ nằm ở biên là `EventTransformer` (`bloc_concurrency`: `restartable` ≈ `switchMap`, `droppable` ≈ `exhaustMap`, `sequential` ≈ `asyncExpand`, dựng trên `stream_transform`). Thư viện không còn phụ thuộc rxdart. Đổi lại sự linh hoạt nối stream tuỳ ý là code dễ đọc, dễ test và có tooling; chi tiết API ở [4.2.3 BLoC and Cubit](bloc_cubit.md). Khi đọc một codebase cũ, thấy class tên `...Bloc` có field `Sink`/`StreamController`/`BehaviorSubject` và không `extends Bloc` thì đó là mẫu 2018, không phải thư viện `bloc`.

## Deep Dive: switchMap và BehaviorSubject bên trong rxdart 0.28.0

**`switchMap`** (`lib/src/transformers/switch_map.dart`) là một `ForwardingSink` giữ `_mapperSubscription` (subscription con hiện tại):

1. `onData(giáTrị)`: gọi `mapper(giáTrị)` lấy stream con. `mapper` ném lỗi thì lỗi được đẩy ra stream kết quả và dừng ở đó.
2. Chưa có subscription con: listen ngay.
3. Đang có subscription con: gán `_mapperSubscription = null`, **pause** subscription ngoài, gọi `cancel()` trên subscription con cũ. Lỗi từ `cancel()` được chuyển ra stream kết quả. **Sau khi** `cancel()` hoàn thành (`whenComplete`) mới resume subscription ngoài và listen stream con mới.
4. `onDone` của stream ngoài chỉ đánh dấu `_inputClosed`. Stream kết quả chỉ đóng khi stream con cuối cùng cũng xong.

Bước 3 là thay đổi của 0.28.0 (CHANGELOG: "pause the outer subscription and wait for the inner subscription to be completely canceled"). Nhờ vậy dọn dẹp của stream con cũ (ví dụ `finally` trong `async*`, `onCancel` gọi `abort()`) chạy xong trước khi việc mới bắt đầu. Bước 4 giải thích vì sao close Subject đầu vào không cắt ngang request đang chạy.

**`BehaviorSubject`** (`lib/src/subjects/behavior_subject.dart`):

- Factory tạo `StreamController<T>.broadcast(...)` (có `// ignore: close_sinks`, vì Subject tự đóng nó trong `close()`), một `_Wrapper` (cờ `isValue`, `value`, `errorAndStackTrace`), và stream `Rx.defer(_deferStream(...), reusable: true)`.
- `_deferStream` chạy **ở mỗi lần listen**. Sự kiện cuối là lỗi thì gắn `StartWithErrorStreamTransformer`, có giá trị thì gắn `StartWithStreamTransformer(value)`, chưa có gì thì trả `controller.stream` trơn.
- `onAdd` gọi `_wrapper.setValue`, `onAddError` gọi `_wrapper.setError`. `setValue` chỉ bật `isValue = true` mà không xoá `errorAndStackTrace`, nên `hasError` còn `true` sau khi đã có giá trị mới (callout ở mục 6).
- `stream` trả về `_BehaviorSubjectStream` mới mỗi lần gọi, nhưng override `==`/`hashCode` theo Subject. Hai lần `subject.stream` vì vậy "bằng nhau", và `StreamBuilder` không coi đó là stream mới để cancel rồi listen lại.

## Ví dụ thực tế

Ngoài ô tìm kiếm dưới đây (ghép mọi mục ở trên vào một BLoC), hai chỗ rxdart hay xuất hiện trong app thật: **form đăng nhập** (`Rx.combineLatest2(emailValid, passwordValid, (a, b) => a && b)` bật nút, `exhaustMap` chặn gửi hai lần) và **gộp nguồn realtime** trong repository (`Rx.merge` các stream WebSocket/Firestore, `scan` thành danh sách, `shareValueSeeded` cho nhiều widget; WebSocket ở [5.1.4 WebSockets and GraphQL](../../session_05/networking/websockets_graphql.md)).

### Ví dụ: SearchBloc của example github_search

**Bài toán:** màn hình tìm repository GitHub. Gõ tới đâu tìm tới đó nhưng không gọi API cho mỗi phím. Từ khoá mới huỷ kết quả cũ. Màn hình mở ra có ngay state ban đầu. Đóng màn hình thì dọn sạch.

**Luồng chạy:**

1. `TextField.onChanged` đẩy text vào Sink `onTextChanged` (một `PublishSubject`).
2. `debounceTime(250ms)` chờ người dùng ngừng gõ.
3. `distinct` bỏ từ khoá trùng từ khoá vừa tìm.
4. `switchMap` gọi `_search`; từ khoá mới huỷ subscription của request cũ.
5. `_search` (mục 5) phát Loading, rồi Populated/Empty, hoặc Error cho riêng request đó.
6. `publishValueSeeded(SearchNoTerm())` biến pipeline thành một `ValueStream` dùng chung, có giá trị ngay.
7. `connect()` bắt đầu chạy pipeline một lần, độc lập với số widget đang nghe.
8. `ValueStreamBuilder` đọc `state.value` cho frame đầu, rebuild khi có state mới.
9. `dispose` cancel subscription của `connect()` và close Sink.

```mermaid
sequenceDiagram
    participant UI as SearchScreen
    participant In as onTextChanged
    participant P as debounce, distinct, switchMap
    participant API as GithubApi
    participant Out as state ValueStream
    UI->>In: (1) f, fl, flu, flutter
    In->>P: (2) debounce 250ms - chỉ flutter
    Note over P: (3) distinct
    P->>API: (4) switchMap gọi search flutter
    P-->>Out: (5) SearchLoading
    API-->>P: danh sách repo
    P-->>Out: (5) SearchPopulated
    Note over Out: (6)(7) publishValueSeeded và connect
    Out-->>UI: (8) ValueStreamBuilder rebuild
    UI->>In: (9) dispose - cancel và close
```

**Code:**

```dart
// lib/bloc/search_bloc.dart
import 'dart:async';

import 'package:rxdart/rxdart.dart';

import '../api/github_api.dart';
import 'search_state.dart';

class SearchBloc {
  factory SearchBloc(GithubApi api) {
    final onTextChanged = PublishSubject<String>(); // (1) Sink đầu vào

    final state = onTextChanged
        .debounceTime(const Duration(milliseconds: 250)) // (2) chờ ngừng gõ
        .distinct() // (3) cùng từ khoá với lần trước thì không tìm lại
        .switchMap<SearchState>((term) => _search(term, api)) // (4) bỏ kết quả cũ
        .publishValueSeeded(const SearchNoTerm()); // (6) ValueStream dùng chung, có giá trị đầu

    final subscription = state.connect(); // (7) chạy pipeline một lần

    return SearchBloc._(onTextChanged, state, subscription);
  }

  SearchBloc._(this.onTextChanged, this.state, this._subscription);

  final Sink<String> onTextChanged; // UI chỉ thấy Sink: không listen ngược được
  final ValueStream<SearchState> state; // UI chỉ thấy Stream ra
  final StreamSubscription<void> _subscription;

  void dispose() {
    _subscription.cancel(); // (9)
    onTextChanged.close();
  }

  // (5) mỗi từ khoá thành một chuỗi state; lỗi của request thành SearchError
  static Stream<SearchState> _search(String term, GithubApi api) => term.isEmpty
      ? Stream.value(const SearchNoTerm())
      : Rx.fromCallable(() => api.search(term))
          .map((result) => result.isEmpty ? const SearchEmpty() : SearchPopulated(result))
          .startWith(const SearchLoading())
          .onErrorReturn(const SearchError());
}
```

Code dưới đây dùng widget Material; quy ước import `material_ui` ở [3.2.1 Material 3 and Cupertino Styling](../../session_03/styling/material_cupertino_styling.md).

```dart
// lib/search_screen.dart
import 'package:material_ui/material_ui.dart';
import 'package:rxdart_flutter/rxdart_flutter.dart';

import 'api/github_api.dart';
import 'bloc/search_bloc.dart';
import 'bloc/search_state.dart';

class SearchScreen extends StatefulWidget {
  const SearchScreen({super.key, required this.api});
  final GithubApi api;

  @override
  State<SearchScreen> createState() => _SearchScreenState();
}

class _SearchScreenState extends State<SearchScreen> {
  late final SearchBloc bloc;

  @override
  void initState() {
    super.initState();
    bloc = SearchBloc(widget.api); // tạo một lần, không tạo trong build
  }

  @override
  void dispose() {
    bloc.dispose(); // (9)
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('RxDart Github Search')),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(12),
            child: TextField(
              decoration: const InputDecoration(hintText: 'Search Github...'),
              onChanged: bloc.onTextChanged.add, // (1)
            ),
          ),
          Expanded(
            child: ValueStreamBuilder<SearchState>(
              stream: bloc.state, // (8) đọc state.value cho frame đầu
              buildWhen: (previous, current) => previous != current,
              builder: (context, state, child) => switch (state) {
                SearchNoTerm() => const Center(child: Text('Nhập từ khoá để tìm repository')),
                SearchLoading() => const Center(child: CircularProgressIndicator()),
                SearchEmpty() => const Center(child: Text('Không có kết quả')),
                SearchError() => const Center(child: Text('Lỗi mạng, thử lại')),
                SearchPopulated(:final result) => ListView(
                    children: [
                      for (final item in result.items)
                        ListTile(title: Text(item.fullName), subtitle: Text(item.url)),
                    ],
                  ),
              },
            ),
          ),
        ],
      ),
    );
  }
}
```

**Kết quả:** gõ "f", "fl", "flu", "flutter" nhanh chỉ tạo một request `GET /search/repositories?q=flutter`. Chạy phần `SearchBloc` bằng Dart thuần với API giả lập, log là:

```text
state.value lúc mở màn hình: SearchNoTerm
UI: SearchNoTerm
  GET /search/repositories?q=flutter
UI: SearchLoading
UI: SearchPopulated [flutter/flutter]
UI: SearchNoTerm
```

Dòng `SearchNoTerm` cuối cùng là lúc xoá hết ô tìm kiếm. Gõ thêm "x" rồi xoá nhanh về "flutter" không gọi API: debounce chỉ thấy "flutter", và `distinct` chặn vì trùng từ khoá vừa tìm.

Chuyển thể từ ReactiveX/rxdart `examples/flutter/github_search/lib/bloc/search_bloc.dart` và `lib/search_screen.dart`. Những chỗ khác bản gốc:

- Bản gốc đặt `.distinct()` **trước** `.debounceTime(...)`, nên `distinct` chỉ so từng phím gõ liền nhau: gõ "flutterx" rồi xoá nhanh về "flutter" thì bản gốc vẫn tìm lại "flutter" (đã chạy thử cả hai thứ tự). Bài đổi thứ tự để `distinct` so với từ khoá *đã đi qua debounce*. Bản gốc vẫn ổn trong thực tế vì `GithubApi` của nó cache theo từ khoá (chỉ thoáng hiện Loading). Cái giá của thứ tự mới: sau `SearchError`, gõ lại đúng từ khoá cũ không tìm lại; muốn có "Thử lại" thì cần một input riêng (ví dụ `Rx.merge` với stream retry).
- Bản gốc import `package:flutter/material.dart` (bài dùng `material_ui` theo quy ước Flutter 3.50), bọc cả `Scaffold` trong `ValueStreamBuilder`, và tách từng state thành widget riêng (`SearchIntro`, `LoadingWidget`, `SearchResultWidget`…). Bài gom lại thành `switch` cho ngắn.
- `GithubApi`, `SearchResult`, `SearchResultItem` (field `items`, `fullName`, `url`) ở `lib/api/github_api.dart` và các state ở `lib/bloc/search_state.dart` giữ nguyên bản gốc. State của bản gốc kế thừa `Equatable`, nhờ vậy `buildWhen: previous != current` so theo giá trị (bản rút gọn ở mục 5 không có `==` nên không dùng thay được).

## So sánh với các cách tiếp cận khác

**Với Kotlin Flow và RxJava.** Tên toán tử gần như trùng (đã ghi ở từng mục); khác biệt thật nằm ở nền Stream của Dart. Đối chiếu chi tiết: [Android 8.4.4 RxJava, RxAndroid, RxKotlin](../../../../knowledge/android/docs/session_08/async_threads/rxjava.md) và [Android 7.1.4.2 Flow](../../../../knowledge/android/docs/session_07/design_pattern/observer/flow.md).

| Khía cạnh | rxdart trên Stream | Kotlin Flow / RxJava |
|---|---|---|
| Lỗi | Error event đi qua toán tử, chuỗi không tự kết thúc (nguồn quyết định) | Lỗi kết thúc chuỗi |
| Huỷ | `cancel()` subscription, không huỷ `Future` đang chạy; không tự huỷ theo scope, `StreamBuilder`/`dispose` làm thay | Flow: structured concurrency theo `CoroutineScope`; RxJava: `Disposable` |
| Luồng chạy | Không có scheduler: chạy trên event loop của isolate, việc nặng CPU sang isolate khác ([1.3.3 Isolates](../../session_01/async/isolates.md)) | `flowOn`/`Dispatchers`; `subscribeOn`/`observeOn` |
| State hiện tại | `BehaviorSubject` (khác `MutableStateFlow`, bảng ở mục 6) | RxJava có `BehaviorSubject` cùng tên |
| `exhaustMap` | Có sẵn | Flow và RxJava core không có toán tử tên này |

**Với các cách trong Dart và Flutter:**

| Cách | Dùng khi | Không đủ khi |
|---|---|---|
| `async*` + toán tử core ([1.3.2](../../session_01/async/streams.md)) | Một nguồn, biến đổi tuần tự | Cần debounce, huỷ việc cũ, ghép nhiều nguồn |
| `stream_transform` (đội Dart, `tools.dart.dev`, 2.1.2 phát hành 8/2026) | Chỉ cần vài toán tử (`debounce`, `throttle`, `switchMap`, `combineLatest`, `scan`, `startWith`, `merge`), package nhỏ | Cần Subject, `ValueStream`, `ConnectableStream`, bộ toán tử đầy đủ |
| `ValueNotifier`/`ChangeNotifier` ([4.1.1](changenotifier_valuenotifier.md)) | Giữ state hiện tại, notify đồng bộ | Cần toán tử thời gian, làm phẳng |
| Thư viện `bloc` ([4.2.3](bloc_cubit.md)) | Mẫu event → state có quy ước, tooling, test | Logic thực sự là đồ thị stream phức tạp |
| Riverpod ([4.2.2](riverpod.md)) | State phụ thuộc nhau, cache, auto dispose; `StreamProvider` nhận cả stream rxdart | |

## Khi nào nên và không nên dùng

**Nên dùng rxdart khi:**

- Tương tác có **thời gian và đồng thời**: tìm kiếm khi gõ, chống bấm trùng, tự lưu nháp, kết quả cũ phải bị bỏ. Đây là chỗ `switchMap` + `debounceTime` tiết kiệm nhiều code nhất.
- **Kết hợp nhiều nguồn** realtime: bộ lọc + từ khoá + trạng thái mạng, nhiều stream Firestore.
- Repository/data layer đã trả về Stream và bạn cần `ValueStream` để UI có giá trị hiện tại.
- **Bảo trì codebase BLoC kiểu 2018** dựa trên `BehaviorSubject`.
- Trong thư viện `bloc`, khi `bloc_concurrency` không đủ: viết `EventTransformer` bằng toán tử rxdart như `(events, mapper) => events.debounceTime(d).switchMap(mapper)`.

**Không nên dùng khi:**

- State chỉ là giá trị hiện tại thay đổi theo hành động người dùng (bộ đếm, tab đang chọn, form đơn giản): `setState`, `ValueNotifier`, `ChangeNotifier` rõ ràng hơn.
- Bạn dùng rxdart **làm kiến trúc state management chính cho app mới**: hướng dẫn kiến trúc của Flutter dùng ChangeNotifier + provider, còn BLoC và Riverpod có quy ước và tooling (bảng chọn ở [Session 04 overview](../index.md)). Một app toàn `BehaviorSubject` không quy ước dễ thành mạng stream khó lần theo.
- Chỉ cần một hai toán tử: dùng `stream_transform`.
- Đội chưa quen stream: chi phí học (cold/hot, close, error event) cao hơn lợi ích.

## Sai lầm thường gặp

**1. Không close Subject.** Subject là `StreamController`. Không close thì listener (kể cả `StreamBuilder` của màn hình khác) không nhận done event, và closure trong pipeline giữ tham chiếu tới object lớn.

```dart
class ProfileEditor {
  final _nameChanges = BehaviorSubject<String>.seeded('');
  // Sai: không có dispose, Subject sống mãi sau khi màn hình đóng.
}
```

Sửa: class nào tạo Subject thì có `dispose()` gọi `close()`, và `State.dispose` gọi nó. Lint `close_sinks` bắt được field hoặc biến Subject chưa close (Subject implement `StreamController`, tức là `Sink`), nhưng lint này không có trong `lints`/`flutter_lints`; phải tự bật trong `analysis_options.yaml`.

**2. Dùng `flatMap` cho tìm kiếm** (kết quả cũ đè kết quả mới) **hoặc `asyncExpand`** (chờ từng request cũ). Sửa: `switchMap` (mục 3).

**3. Nhiều widget cùng listen một pipeline chưa share.** Mỗi listener có debounce và request riêng, UI vẫn đúng nên khó thấy. Sửa: `shareValueSeeded` hoặc `publishValueSeeded` + `connect()` (mục 7).

**4. Tạo pipeline trong `build`.**

```dart
// Sai: mỗi lần build tạo pipeline mới, StreamBuilder cancel cái cũ rồi listen lại
StreamBuilder(stream: repository.watchPhotos().debounceTime(d), builder: ...)
```

Sửa: tạo một lần trong `initState`/BLoC và giữ trong field.

**5. Mang tư duy RxJava vào error event.** Có hai biểu hiện ngược nhau. Thứ nhất: tưởng một lỗi làm chết cả chuỗi nên bọc `retry` khắp nơi, trong khi chuỗi toán tử trên Subject vẫn chạy tiếp sau lỗi. Thứ hai: để lỗi lọt ra stream state. `StreamBuilder` khi đó nhận snapshot lỗi, `ValueStreamBuilder` báo `UnhandledStreamError`, và `BehaviorSubject` giữ `hasError` cả sau khi có giá trị mới. Sửa: `onErrorReturn` trong stream con, state lỗi là một class trong `sealed class`.

**6. Đọc `BehaviorSubject().value` khi chưa có giá trị.** `BehaviorSubject()` không seed thì `value` ném `ValueStreamError`. Sửa: `.seeded(...)`, hoặc dùng `valueOrNull`/`hasValue`.

**7. Tưởng `switchMap` huỷ request HTTP.** Nó chỉ huỷ subscription (mục 3). Request nặng (upload, tải file) cần nguồn có `onCancel` gọi abort thật.

**8. `combineLatest` không phát gì** vì một nguồn chưa từng phát. Sửa: `startWith(mặcĐịnh)` hoặc `BehaviorSubject.seeded` cho nguồn đó (mục 4).

## Lịch sử phát triển

- **10/2015, rxdart 0.1.0**: Frank Pepermans phát hành rxdart trên pub. Thời này toán tử nằm trên class `Observable` bọc quanh Stream, vì Dart chưa có extension method.
- **1/2017, 0.6.0**: thêm `BehaviorSubject` (khi đó viết `BehaviourSubject`) và `ReplaySubject`, cả hai implement `StreamController`.
- **2018, mẫu BLoC** (mục 9): DartConf 1/2018, rồi talk "Build reactive mobile apps with Flutter" (Filip Hracek, Matt Sullivan) ở Google I/O 5/2018 so sánh BLoC với `ValueNotifier`, `InheritedWidget`, Redux; rxdart thành công cụ phổ biến để hiện thực mẫu. rxdart 0.19.0 (10/2018) thêm `ValueObservable` và `ConnectableObservable`; bài companion của I/O được cập nhật để khuyên dùng `ValueObservable` cho output, bỏ "one-frame flash".
- **10/2018, bloc 0.1.0**: thư viện `bloc` đóng gói mẫu với quy ước event/state; ban đầu phụ thuộc rxdart, bỏ ở 4.0.0 (4/2020). Handler `on<Event>` có từ 7.2.0 (9/2021), 8.0.0 (11/2021) gỡ `mapEventToState`, chuyển logic sang kiểu mệnh lệnh.
- **12/2019, rxdart 0.23.0**: Dart 2.7 có extension method, nên rxdart gỡ class `Observable`. Toán tử thành extension trên mọi Stream, factory dời sang class `Rx`, `ValueObservable` đổi thành `ValueStream`, `concatMap` bị deprecate để dùng `asyncExpand`. Lý do: không cần bọc và mở bọc Stream nữa, rxdart dùng chung được với mọi API trả về Stream.
- **2/2021, rxdart 0.26.0**: null safety.
- **6/2024, rxdart 0.28.0**: đổi `Notification` thành `StreamNotification` để tránh trùng tên với `Notification` của Flutter. Thêm `lastEventOrNull`, `isLastEventValue`/`isLastEventError` cho `ValueStream`. `switchMap` chờ subscription con huỷ xong mới chạy stream con mới. `ForkJoinStream.combineN` đổi thành `joinN`.
- **2–3/2025, rxdart_flutter 0.0.1–0.0.2**: `ValueStreamBuilder`, `ValueStreamListener`, `ValueStreamConsumer` trong cùng repo, có `buildWhen` giống `flutter_bloc`.
- **Tình trạng hiện tại (kiểm tra 11/2026)**: 0.28.0 vẫn là bản mới nhất trên pub.dev, tức hơn hai năm không có release. Repo ReactiveX/rxdart vẫn có commit trong 2026, như sửa lỗi `Stream.first` treo khi kết hợp `combineLatest2`/`switchMap` với `async*` (3/2026) và thêm `ValueStream.isReplayValueStream` (4/2026), nhưng chưa phát hành. Package vẫn là Flutter Favorite, khoảng 6,7 triệu lượt tải mỗi 30 ngày và tương thích Dart 3. Hiểu đúng là: **ổn định, bảo trì chậm, không chết**. Dùng được cho code mới ở vai trò thư viện toán tử, nhưng đừng chờ tính năng mới.

## Kết nối hệ thống

**Tiên quyết:**

- [1.3.2 Streams](../../session_01/async/streams.md): sự kiện, single-subscription và broadcast, `StreamController`, `StreamTransformer`, lỗi trong Stream; mọi thứ ở bài này dựng trên đó.
- [3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md): `initState`/`dispose`, nơi tạo và dọn BLoC.

**Liên quan:**

- [1.3.1 Futures and Async/Await](../../session_01/async/futures_async_await.md): `Future` bên trong `Rx.fromCallable`, microtask.
- [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md): `sealed class` cho state, `==` cho `distinct`.
- [4.1.1 ChangeNotifier and ValueNotifier](changenotifier_valuenotifier.md): giữ state hiện tại mà không cần Stream.
- [4.2.3 BLoC and Cubit](bloc_cubit.md): thư viện bloc, `EventTransformer`, `bloc_concurrency`.
- [Session 04 overview](../index.md): bảng so sánh và hướng dẫn chọn giải pháp state management.
- [Android 8.4.4 RxJava, RxAndroid, RxKotlin](../../../../knowledge/android/docs/session_08/async_threads/rxjava.md), [Android 7.1.4.2 Flow](../../../../knowledge/android/docs/session_07/design_pattern/observer/flow.md).

**Học tiếp:**

- [4.2.5 Alternatives: GetX, Redux, MobX](alternatives_getx_redux.md): các mô hình khác để đọc code cũ.
- [5.1.4 WebSockets and GraphQL](../../session_05/networking/websockets_graphql.md): nguồn Stream realtime để `merge`/`scan`.
- [8.2.1 App Architecture and Layers](../../session_08/architecture/app_architecture_layers.md): đặt pipeline ở repository hay ở tầng state.
- [11.1.1 Unit Testing and Mocking](../../session_11/testing/unit_testing_mocking.md): test pipeline thời gian bằng `fake_async` và matcher `emitsInOrder`.

## Developer Curiosity Checklist

- Vì sao `queries.debounceTime(d).switchMap(f)` gọi API hai lần khi hai widget listen, dù `queries` là `PublishSubject` (hot)?
- `switchMap` "huỷ" request cũ thì `http.get` cũ có dừng không? Cần gì để dừng thật?
- Màn hình mở sau khi đăng nhập: `PublishSubject`, `BehaviorSubject`, `ReplaySubject(maxSize: 2)` lần lượt đưa gì cho listener mới?
- Tại sao bài đặt `distinct` sau `debounceTime`, khác example gốc?
- Một class `SearchBloc` có `Sink` và `ValueStream` nhưng không `extends Bloc` thuộc mẫu nào, ra đời năm nào, và khác thư viện `bloc` hiện tại ở ba điểm nào?

## Tham khảo

- [rxdart trên pub.dev](https://pub.dev/packages/rxdart): version 0.28.0, publisher, Flutter Favorite.
- [ReactiveX/rxdart](https://github.com/ReactiveX/rxdart): `packages/rxdart/README.md` (phần "Rx Observables vs Dart Streams"), `CHANGELOG.md`; source `lib/src/subjects/subject.dart`, `behavior_subject.dart`, `publish_subject.dart`, `replay_subject.dart`, `lib/src/transformers/switch_map.dart`, `exhaust_map.dart`, `on_error_resume.dart`, `backpressure/debounce.dart`, `backpressure/throttle.dart`, `lib/src/streams/connectable_stream.dart`.
- [Example github_search của rxdart](https://github.com/ReactiveX/rxdart/tree/master/examples/flutter/github_search): `lib/bloc/search_bloc.dart`, `lib/bloc/search_state.dart`, `lib/search_screen.dart`, `lib/api/github_api.dart`, nguồn của ví dụ mục 5 và "Ví dụ thực tế".
- [rxdart_flutter trên pub.dev](https://pub.dev/packages/rxdart_flutter): `ValueStreamBuilder`, `ValueStreamListener`, `ValueStreamConsumer` (0.0.2).
- [BehaviorSubject API](https://pub.dev/documentation/rxdart/latest/rx/BehaviorSubject-class.html), [Rx class](https://pub.dev/documentation/rxdart/latest/rx/Rx-class.html).
- flutter/samples, `desktop_photo_search`: [unsplash.dart](https://github.com/flutter/samples/blob/main/desktop_photo_search/material/lib/src/unsplash/unsplash.dart) (`searchPhotos`, `SearchPhotosOrientation`), [photo_search_model.dart](https://github.com/flutter/samples/blob/main/desktop_photo_search/material/lib/src/model/photo_search_model.dart), nguồn của ví dụ mục 3 và 4.
- [stream_transform trên pub.dev](https://pub.dev/packages/stream_transform): README, phần "Comparison to Rx Operators".
- [Flutter / AngularDart – Code sharing, better together (DartConf 2018)](https://www.youtube.com/watch?v=PLHln7wHgPE): talk giới thiệu mẫu BLoC.
- [Build reactive mobile apps with Flutter (Google I/O '18)](https://www.youtube.com/watch?v=RS36gBEp8OI) và [bài companion](https://flutter.dev/blog/build-reactive-mobile-apps-in-flutter-companion-article) (Filip Hracek, 1/6/2018): người nghĩ ra BLoC, hướng dẫn tổ chức BLoC, `ValueObservable`.
- felangel/bloc: [CHANGELOG của bloc](https://github.com/felangel/bloc/blob/master/packages/bloc/CHANGELOG.md) (4.0.0 bỏ rxdart, 7.2.0 `on<Event>`, 8.0.0 bỏ `mapEventToState`), [example github_search](https://github.com/felangel/bloc/tree/master/examples/github_search) (`EventTransformer` dùng `stream_transform`), [bloc_concurrency](https://pub.dev/packages/bloc_concurrency).
- [Asynchronous programming: Streams](https://dart.dev/libraries/async/using-streams), [StreamBuilder class](https://api.flutter.dev/flutter/widgets/StreamBuilder-class.html).
