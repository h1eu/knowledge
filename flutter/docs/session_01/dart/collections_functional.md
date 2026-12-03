---
id: flutter.dart.collections_functional
title: Collections and Functional APIs
summary: Collection là object chứa một nhóm phần tử, gồm List (dãy có thứ tự), Set (không trùng lặp) và Map (tra value theo key). Functional API là các method trên Iterable nhận một hàm để mô tả cách biến đổi phần tử; phần lớn trả về một Iterable lazy, chỉ tính khi được duyệt và tính lại mỗi lần duyệt.
status: published
difficulty: beginner
depth: standard
estimated_reading_time: 28 phút
tags: [flutter, dart, session-01, collections, iterable, lazy-evaluation, functional-programming, generators]
prerequisites: [flutter.dart.variables_types, flutter.dart.functions_operators, flutter.dart.control_flow_patterns]
related: [flutter.dart.classes_mixins_sealed, flutter.dart.dart_for_kotlin_devs, flutter.async.streams]
learning_outcomes:
  - Phân biệt được List, Set, Map và chọn đúng loại theo cách truy cập dữ liệu (theo thứ tự, không trùng lặp, tra theo key).
  - Áp dụng được collection literal với collection if, collection for, spread và null-aware element để dựng collection có điều kiện.
  - Giải thích được lazy evaluation của Iterable, method nào chỉ thêm bước vào chuỗi xử lý và method nào thực sự duyệt, và vì sao duyệt lại thì callback chạy lại.
  - Triển khai được chuỗi xử lý dữ liệu bằng where, map, expand, fold, any, every, firstWhere và generator sync*.
  - Nhận diện được các bẫy mutability và equality của collection, gồm final list vẫn sửa được, const và List.unmodifiable chỉ chặn sửa lúc chạy, sort sửa tại chỗ và không ổn định, == so sánh identity.
knowledge_gap: >
  Không hiểu Iterable lazy thì callback có side effect chạy hai lần, kết quả lọc đổi theo biến đã bị sửa sau đó, và một chuỗi map lặp lại trong build làm UI chậm. Không nắm mutability và equality thì sort làm hỏng dữ liệu gốc mà màn hình khác đang dùng, sửa list const crash lúc chạy dù compile vẫn qua, và so sánh state bằng == luôn ra false khiến UI rebuild thừa hoặc không rebuild khi cần.
---

# Collections and Functional APIs

## Vấn đề cần giải quyết

Phần lớn code của một app là **biến đổi một nhóm dữ liệu thành một nhóm dữ liệu khác**: danh sách sự kiện thành các nhóm theo ngày, danh sách sách thành danh sách widget, tham số lọc thành query string. Mỗi lần như vậy phải trả lời bốn câu hỏi:

1. **Chứa dữ liệu bằng gì?** Cần giữ thứ tự, cần loại trùng, hay cần tra nhanh theo key?
2. **Dựng collection có điều kiện thế nào?** Phần tử này chỉ có khi người dùng đã đăng nhập, entry kia chỉ có khi giá trị khác null.
3. **Biến đổi xảy ra lúc nào?** Ngay khi gọi `map`, hay chỉ khi có người đọc kết quả? Đọc hai lần thì tính mấy lần?
4. **Ai được sửa collection?** Truyền một list cho hàm khác, hàm đó `sort()` thì bản của mình có đổi không?

Vòng lặp thủ công trả lời được câu 1 và 2 nhưng dài, nhiều biến tạm. Dùng `map`/`where` mà không hiểu câu 3 và 4 thì gặp lỗi rất khó thấy:

```dart
var minDuration = 2;
final longActivities = [1, 4, 8].where((duration) => duration > minDuration);
minDuration = 5;
print(longActivities.toList()); // [8], không phải [4, 8]
```

`where` không lọc ngay lúc gọi; nó chỉ lọc khi `toList()` duyệt, và lúc đó `minDuration` đã là 5.

## Sau khi học xong

- Phân biệt được List, Set, Map và chọn đúng loại theo cách truy cập dữ liệu (theo thứ tự, không trùng lặp, tra theo key).
- Áp dụng được collection literal với collection if, collection for, spread và null-aware element để dựng collection có điều kiện.
- Giải thích được lazy evaluation của Iterable, method nào chỉ thêm bước vào chuỗi xử lý và method nào thực sự duyệt, và vì sao duyệt lại thì callback chạy lại.
- Triển khai được chuỗi xử lý dữ liệu bằng where, map, expand, fold, any, every, firstWhere và generator sync*.
- Nhận diện được các bẫy mutability và equality của collection, gồm final list vẫn sửa được, const và List.unmodifiable chỉ chặn sửa lúc chạy, sort sửa tại chỗ và không ổn định, == so sánh identity.

## Collections and Functional APIs là gì?

**Collection** là object chứa một nhóm phần tử: `List` (dãy có thứ tự, truy cập theo chỉ số), `Set` (không có phần tử trùng) và `Map` (tra value theo key). `List` và `Set` là **`Iterable`**: một nguồn phần tử duyệt được lần lượt từ đầu tới cuối. **Functional API** là các method trên `Iterable` nhận một hàm (`map`, `where`, `fold`...) để mô tả cách biến đổi phần tử; phần lớn trả về một `Iterable` **lazy**, chỉ tính khi được duyệt và tính lại mỗi lần duyệt.

Mental model: một `Iterable` lazy là **một công thức nấu ăn, chưa phải món ăn**. `map`, `where` chỉ ghi thêm bước vào công thức. Chỉ khi có người "ăn" (duyệt bằng `for`, gọi `toList`, `fold`, `first`...) thì công thức mới được nấu, mỗi lần ăn là nấu lại từ đầu với nguyên liệu tại thời điểm đó. `toList()` là nấu một lần rồi cất vào hộp: `List` là món đã nấu xong.

## Cách hoạt động

### List, Set, Map: ba cách tổ chức phần tử

| | `List<E>` | `Set<E>` | `Map<K, V>` |
|---|---|---|---|
| Literal | `['a', 'b']` | `{'a', 'b'}` | `{'a': 1}` |
| Thứ tự | Theo chỉ số | Mặc định giữ thứ tự chèn | Mặc định giữ thứ tự chèn của key |
| Trùng lặp | Cho phép | Không (dựa trên `==` và `hashCode`) | Key không trùng, value tuỳ ý |
| Truy cập chính | `list[i]` | `set.contains(x)` | `map[key]` |
| Là `Iterable` | Có | Có | Không; duyệt qua `keys`, `values`, `entries` |

Những điểm khác Kotlin và dễ sai:

- **Literal mặc định**: `[...]` là list **growable** (thêm, bớt được); `{...}` có phần tử là `LinkedHashSet`, `{k: v}` là `LinkedHashMap`, nên duyệt Set và Map ra đúng thứ tự chèn.
- **`{}` rỗng là `Map`, không phải `Set`.** `var tags = {};` có kiểu `Map<dynamic, dynamic>`. Set rỗng phải viết `<String>{}`. Tương tự, list rỗng nên ghi kiểu: `<String>[]`, nếu không sẽ thành `List<dynamic>`.
- **`map[key]` luôn trả `V?`**, kể cả khi `V` không nullable, vì key có thể không tồn tại. Dùng `map[key] ?? defaultValue`, hoặc `containsKey` khi `null` cũng là một value hợp lệ. Null-aware operator nằm ở [1.2.1 Variables and Types](variables_and_types.md).
- **Constructor có bẫy**: `List.filled(n, value)` tạo list **fixed-length** (gọi `add` ném `UnsupportedError`) và mọi ô **dùng chung một object** `value`. `List.filled(3, <int>[])` là ba tham chiếu tới cùng một list; cần ba list riêng thì dùng `List.generate(3, (_) => <int>[])`.
- Thao tác Map hay dùng: `putIfAbsent(key, () => v)`, `update(key, (old) => ..., ifAbsent: () => ...)`, `remove(key)`, `entries` (các `MapEntry` có `key`, `value`), `Map.fromEntries(...)`.

#### Ví dụ: thống kê hashtag trong các bài đăng

**Bài toán:** từ danh sách bài đăng, cần biết những tác giả nào đã đăng (mỗi người một lần) và mỗi hashtag xuất hiện bao nhiêu lần. "Mỗi người một lần" là việc của `Set`; "đếm theo hashtag" là việc của `Map` với key là hashtag.

**Luồng chạy:**

1. Duyệt từng bài đăng.
2. Thêm tác giả vào `Set`: đã có thì `add` không làm gì.
3. Với mỗi hashtag, `update` tăng bộ đếm nếu key đã có, `ifAbsent` tạo key mới với giá trị 1.
4. In Set và Map: thứ tự đúng như lúc chèn.
5. Đọc một key không tồn tại trả `null`, dùng `??` để có giá trị mặc định.

```mermaid
flowchart TD
    A["(1) Bài đăng tiếp theo"] --> B["(2) authors.add(author)"]
    B --> C{"(3) tag đã có trong tagCounts?"}
    C -->|có| D["tăng count lên 1"]
    C -->|chưa| E["ifAbsent: tạo với 1"]
    D --> F{"Hết bài?"}
    E --> F
    F -->|chưa| A
    F -->|rồi| G["(4) In theo thứ tự chèn"]
    G --> H["(5) tagCounts['kotlin'] ?? 0"]
```

**Code:**

```dart
// hashtag_stats.dart
void main() {
  const posts = [
    (author: 'lan', tags: ['flutter', 'dart']),
    (author: 'minh', tags: ['dart']),
    (author: 'lan', tags: ['flutter', 'firebase']),
  ];

  final authors = <String>{};                       // Set: mỗi tác giả một lần
  final tagCounts = <String, int>{};                // Map: hashtag -> số lần

  for (final post in posts) {                       // (1) duyệt từng bài
    authors.add(post.author);                       // (2) trùng thì Set bỏ qua
    for (final tag in post.tags) {
      tagCounts.update(tag, (count) => count + 1,   // (3) đã có key: tăng
          ifAbsent: () => 1);                       //     chưa có: tạo với 1
    }
  }

  print('Tác giả: $authors');                       // (4) giữ thứ tự chèn
  print('Hashtag: $tagCounts');
  print('Số lần #kotlin: ${tagCounts['kotlin'] ?? 0}'); // (5) key vắng mặt -> null
}
```

**Kết quả:**

```text
Tác giả: {lan, minh}
Hashtag: {flutter: 2, dart: 2, firebase: 1}
Số lần #kotlin: 0
```

### Collection literal: if, for, spread, null-aware element

Trong một literal `[...]`, `{...}`, ngoài phần tử thường còn đặt được **element điều khiển**. Chúng không phải câu lệnh (không có ngoặc nhọn, không có `;`), mà là cách **sinh ra 0, 1 hoặc nhiều phần tử** ngay tại chỗ:

| Element | Cú pháp | Sinh ra |
|---|---|---|
| Collection if | `if (cond) x` hoặc `if (cond) x else y` | `x` khi điều kiện đúng; không có gì (hoặc `y`) khi sai |
| If-case | `if (value case pattern) x` | `x` khi pattern khớp (pattern ở [1.2.3 Control Flow and Patterns](control_flow_patterns.md)) |
| Collection for | `for (final item in items) f(item)` | Một phần tử cho mỗi lượt lặp |
| Spread | `...other` | Toàn bộ phần tử của `other` |
| Null-aware spread | `...?other` | Như spread, `other` là `null` thì không sinh gì |
| Null-aware element | `?value` (list, set); `?key: value` hoặc `key: ?value` (map) | `value` nếu khác `null`, bỏ qua nếu là `null` (với map: bỏ cả entry) |

Các element lồng nhau được (`for` bên trong `if`, `if` bên trong `for`). Null-aware element cần Dart 3.8 trở lên (`sdk: ^3.8.0` trong `pubspec.yaml`). Kotlin không có cú pháp tương đương trong literal; gần nhất là `buildList { if (...) add(x) }` hoặc `listOfNotNull(...)`.

#### Ví dụ: dựng query parameters cho API tìm kiếm sách

**Bài toán:** màn hình tìm sách có từ khoá bắt buộc và nhiều bộ lọc tuỳ chọn. Query gửi lên server chỉ được chứa bộ lọc người dùng đã chọn: không gửi `author=null`, không gửi `popular=false`. Một Map literal với element điều khiển mô tả đúng "map này gồm những gì" mà không cần `if` rời rạc sau khi tạo.

**Luồng chạy:**

1. `q` luôn có.
2. `author` là `String?`: null-aware value `?author` bỏ cả entry nếu null.
3. `popular` chỉ có khi bật lọc sách phổ biến: collection if.
4. Mỗi thể loại một entry `genre[i]`: collection for kết hợp `indexed` (cặp chỉ số và phần tử).
5. Bộ lọc bổ sung có thể null: null-aware spread `...?`.

```mermaid
flowchart LR
    Q["(1) q"] --> M["Map kết quả"]
    C{"(2) author khác null?"} -->|có| M
    S{"(3) popularOnly?"} -->|có| M
    B["(4) mỗi genre: genre[i]"] --> M
    X{"(5) extraFilters khác null?"} -->|có, trải ra| M
```

**Code:**

```dart
// search_query.dart
Map<String, String> buildSearchQuery({
  required String keyword,
  String? author,
  bool popularOnly = false,
  List<String> genres = const [],
  Map<String, String>? extraFilters,
}) {
  return {
    'q': keyword,                                   // (1) luôn có
    'author': ?author,                              // (2) null thì bỏ cả entry
    if (popularOnly) 'popular': 'true',             // (3) collection if
    for (final (i, genre) in genres.indexed)        // (4) collection for
      'genre[$i]': genre,
    ...?extraFilters,                               // (5) null-aware spread
  };
}

void main() {
  print(buildSearchQuery(keyword: 'darkness'));
  print(buildSearchQuery(
    keyword: 'darkness',
    author: 'Ursula K. Le Guin',
    popularOnly: true,
    genres: ['sci-fi', 'fantasy'],
    extraFilters: {'sort': 'title'},
  ));
}
```

**Kết quả:**

```text
{q: darkness}
{q: darkness, author: Ursula K. Le Guin, popular: true, genre[0]: sci-fi, genre[1]: fantasy, sort: title}
```

Trong Flutter, đây chính là cách dựng danh sách widget con, vì `children` là một `List<Widget>`. Đoạn dưới dựa trên `BookList` của sample `navigation_and_routing` (mỗi sách một `ListTile` có tên sách và tên tác giả):

```dart
// Code Flutter: book_list_screen.dart (trong build)
Column(
  children: [
    const Text('Sách'),
    if (isLoading) const LinearProgressIndicator(),
    ?signInBanner,                                  // Widget? : null thì không hiện
    for (final book in books)
      ListTile(title: Text(book.title), subtitle: Text(book.author.name)),
    if (!isLoading && books.isEmpty) const Text('Không có sách'),
  ],
)
```

### Iterable và lazy evaluation

`Iterable<E>` là bất cứ thứ gì đưa ra được một `Iterator` để lấy lần lượt từng phần tử. `for-in` chỉ cần một `Iterable`. Method của `Iterable` chia làm hai nhóm, và đây là điều quan trọng nhất của bài:

| Nhóm | Method | Khi gọi |
|---|---|---|
| **Lazy** (thêm bước vào công thức) | `map`, `where`, `whereType`, `expand`, `take`, `skip`, `takeWhile`, `skipWhile`, `followedBy`, `cast`, `nonNulls`, `indexed` | Trả về `Iterable` mới ngay lập tức, **chưa gọi callback nào** |
| **Duyệt thật** (nấu) | `for-in`, `toList`, `toSet`, `fold`, `reduce`, `forEach`, `join`, `any`, `every`, `contains`, `first`, `firstWhere`, `last`, `length` (với phần lớn Iterable lazy) | Lấy phần tử từ nguồn, gọi callback của các bước trước |

Hệ quả của mental model công thức:

- **Duyệt bao nhiêu lần, tính bấy nhiêu lần.** Mỗi lần duyệt chạy lại toàn bộ chuỗi `map`/`where` từ nguồn. Callback có side effect (log, đếm, gọi API) sẽ chạy lại.
- **Đọc nguyên liệu tại thời điểm duyệt.** Biến mà callback dùng, hoặc chính list nguồn, bị sửa sau khi gọi `where` thì kết quả theo giá trị mới (ví dụ ở "Vấn đề cần giải quyết").
- **Xử lý từng phần tử qua cả chuỗi.** Với `list.where(a).map(b)`, phần tử 1 qua `a` rồi `b`, sau đó mới tới phần tử 2; không có list trung gian.
- **Dừng sớm được.** `first`, `any`, `take(3)` chỉ kéo đủ phần tử cần dùng. Nhờ vậy chuỗi trên nguồn vô hạn (generator, mục sau) vẫn chạy được.

> [!IMPORTANT]
> Đây là khác biệt lớn nhất với Kotlin. `list.map { }` của Kotlin chạy **ngay** và trả `List`; muốn lazy phải `asSequence()`. Còn `list.map(...)` của Dart trả **`Iterable` lazy**, tương đương `Sequence` của Kotlin. Muốn có `List` phải gọi `.toList()`.

#### Ví dụ: đổi kích thước file và đếm số lần callback chạy

**Bài toán:** danh sách file đã tải lưu kích thước bằng byte, màn hình hiển thị KB. Hàm quy đổi có log để thấy rõ nó chạy lúc nào và bao nhiêu lần.

**Luồng chạy:**

1. `map(toKb)` chỉ trả về một Iterable lazy: chưa quy đổi gì.
2. `first` kéo phần tử đầu tiên: `toKb` chạy một lần rồi dừng.
3. Duyệt bằng `for-in`: `toKb` chạy cho cả ba phần tử.
4. `toList()` là một lần duyệt nữa: `toKb` chạy lại ba lần, kết quả được lưu vào một `List`.
5. Dùng `List` đã lưu: không chạy lại.

```mermaid
sequenceDiagram
    participant Main as main()
    participant Lazy as sizesInKb (Iterable lazy)
    participant Src as sizesInBytes (List)
    Main->>Lazy: (1) map(toKb): chỉ ghi bước, chưa chạy
    Main->>Lazy: (2) first
    Lazy->>Src: lấy 2048
    Lazy-->>Main: toKb(2048) chạy 1 lần
    Main->>Lazy: (3) for-in duyệt hết
    Lazy->>Src: lấy 2048, 51200, 7168
    Lazy-->>Main: toKb chạy 3 lần
    Main->>Lazy: (4) toList()
    Lazy->>Src: lấy lại 2048, 51200, 7168
    Lazy-->>Main: toKb chạy lại 3 lần, trả List
    Note over Main: (5) dùng List cached, không chạy toKb
```

**Code:**

```dart
// lazy_sizes.dart
int toKb(int bytes) {
  print('  đổi $bytes byte');                       // log để thấy lúc nào hàm chạy
  return bytes ~/ 1024;
}

void main() {
  final sizesInBytes = [2048, 51200, 7168];

  final sizesInKb = sizesInBytes.map(toKb);         // (1) chỉ tạo "công thức"
  print('Đã gọi map, kiểu: ${sizesInKb.runtimeType}');

  print('first = ${sizesInKb.first}');              // (2) duyệt tới phần tử đầu là dừng

  print('Lần duyệt 1:');
  for (final _ in sizesInKb) {}                     // (3) duyệt hết: chạy toKb 3 lần
  print('Lần duyệt 2:');
  final cached = sizesInKb.toList();                // (4) duyệt lại: chạy lại 3 lần, rồi lưu kết quả

  print('Dùng cached: $cached');                    // (5) List đã tính sẵn, không chạy lại
}
```

**Kết quả:**

```text
Đã gọi map, kiểu: MappedListIterable<int, int>
  đổi 2048 byte
first = 2
Lần duyệt 1:
  đổi 2048 byte
  đổi 51200 byte
  đổi 7168 byte
Lần duyệt 2:
  đổi 2048 byte
  đổi 51200 byte
  đổi 7168 byte
Dùng cached: [2, 50, 7]
```

`runtimeType` cho thấy kết quả của `map` không phải `List`. `length` cũng tuỳ implementation: trên kết quả `map` của một List thì không gọi callback, trên kết quả `where` thì phải duyệt hết. Đừng dựa vào chi tiết đó: kết quả dùng nhiều lần thì `toList()` một lần.

### Các thao tác functional thường dùng

| Việc | Method | Ghi chú |
|---|---|---|
| Biến đổi từng phần tử | `map(f)` | Lazy |
| Lọc | `where(test)`, `whereType<T>()` | Lazy; `whereType` lọc theo kiểu và trả đúng `Iterable<T>` (Kotlin: `filterIsInstance`) |
| Một thành nhiều, trải phẳng | `expand(f)` | Lazy; tương đương `flatMap` |
| Bỏ null | `nonNulls` | Lazy; `Iterable<T?>` thành `Iterable<T>` (Dart 3.0; Kotlin: `filterNotNull`) |
| Kèm chỉ số | `indexed` | Lazy; mỗi phần tử là record `(index, value)` (Dart 3.0) |
| Gộp thành một giá trị | `fold(initial, f)` | An toàn với collection rỗng (trả `initial`) |
| Gộp không có giá trị đầu | `reduce(f)` | Collection rỗng ném `StateError: No element` |
| Có ít nhất một / tất cả | `any(test)`, `every(test)` | Dừng sớm khi đã biết kết quả |
| Tìm phần tử | `firstWhere(test, orElse: ...)` | Không thấy và không có `orElse` thì ném `StateError` |
| Lấy an toàn | `firstOrNull`, `lastOrNull`, `singleOrNull`, `elementAtOrNull(i)` | Trả `null` thay vì ném (Dart 3.0) |
| Cắt | `take(n)`, `skip(n)`, `takeWhile`, `skipWhile` | Lazy |
| Ghép chuỗi | `join(', ')` | Gọi `toString()` từng phần tử |
| Chốt kết quả | `toList()`, `toSet()` | `toSet()` cũng loại trùng, giữ thứ tự gặp đầu tiên |

Hai điểm về null safety:

- Muốn "không thấy thì null", dùng `where(test).firstOrNull` hoặc `firstWhereOrNull(test)` của `package:collection`; `orElse: () => null` không compile trên `List<String>` (Sai lầm 5).
- `fold` suy kiểu kết quả từ giá trị đầu; khi ngữ cảnh không rõ, ghi kiểu tường minh `fold<int>(0, ...)`.

`forEach(f)` duyệt được, nhưng với thân nhiều dòng thì `for-in` dễ đọc hơn và dùng được `break`, `continue`, `await`; analyzer có lint `avoid_function_literals_in_foreach_calls` cho trường hợp này. Truyền tear-off như `forEach(print)` thì vẫn gọn.

#### Ví dụ: tóm tắt hoạt động đã chọn cho chuyến đi

**Bài toán:** màn hình chọn hoạt động của sample `compass_app` giữ danh sách hoạt động của điểm đến và một `Set` các `ref` người dùng đã chọn. Cần tính tổng thời lượng các hoạt động đã chọn, tách nhóm ban ngày, biết có hoạt động nào không hợp gia đình, lấy các hoạt động đã chọn (bỏ ref không còn tồn tại), tìm hoạt động ban đêm đầu tiên trong số đó, và tra một hoạt động theo ref. Mỗi câu hỏi là một method functional.

**Luồng chạy:**

1. `where`: giữ hoạt động có `ref` nằm trong `selected`.
2. `map`: mỗi hoạt động thành `duration` của nó.
3. `fold`: cộng dồn từ 0. Đây là lúc chuỗi lazy (1) và (2) thực sự chạy, từng hoạt động một.
4. `where` + `toList()`: nhóm ban ngày (`any`, `morning`, `afternoon`), cách `ActivitiesViewModel` của sample tách danh sách.
5. `any`/`every`: câu hỏi có/không trên cả danh sách.
6. `map` mỗi ref thành `byRef[ref]` (kiểu `Activity?`, ref không tồn tại cho `null`), `nonNulls` bỏ null; rồi `where(...).firstOrNull` lấy hoạt động ban đêm đầu tiên hoặc `null`.
7. `firstWhere`: tra hoạt động theo ref (chắc chắn có trong danh sách).

```mermaid
flowchart LR
    L["activities"] --> W["(1) where ref đã chọn"]
    W --> M["(2) map duration"]
    M --> F["(3) fold cộng dồn"]
    L --> D["(4) where ban ngày, toList"]
    L --> A["(5) any / every"]
    S["selected"] --> N["(6) map byRef, nonNulls, firstOrNull"]
    L --> H["(7) firstWhere theo ref"]
```

**Code:**

```dart
// activities_summary.dart
enum TimeOfDay { any, morning, afternoon, evening, night }

class Activity {
  const Activity(this.ref, this.name, this.timeOfDay, this.duration,
      {this.familyFriendly = true});
  final String ref;
  final String name;
  final TimeOfDay timeOfDay;
  final int duration;
  final bool familyFriendly;
}

void main() {
  const activities = [
    Activity('glacier-trekking-and-ice-climbing', 'Glacier Trekking and Ice Climbing',
        TimeOfDay.morning, 8, familyFriendly: false),
    Activity('dog-sledding-experience', 'Dog Sledding Experience', TimeOfDay.morning, 2),
    Activity('fishing-for-salmon', 'Fishing for Salmon', TimeOfDay.any, 4),
    Activity('northern-lights-viewing', 'Northern Lights Viewing', TimeOfDay.night, 4),
  ];
  // ref người dùng đã chọn; 'old-ref' trỏ tới hoạt động không còn trong dữ liệu
  final selected = {'dog-sledding-experience', 'northern-lights-viewing', 'old-ref'};
  final byRef = {for (final a in activities) a.ref: a};

  final totalDuration = activities
      .where((a) => selected.contains(a.ref))           // (1) lọc hoạt động đã chọn
      .map((a) => a.duration)                           // (2) lấy thời lượng
      .fold(0, (sum, duration) => sum + duration);      // (3) cộng dồn từ 0

  final daytime = activities
      .where((a) => const [TimeOfDay.any, TimeOfDay.morning, TimeOfDay.afternoon]
          .contains(a.timeOfDay))
      .toList();                                        // (4) nhóm ban ngày, chốt List
  final hasAdultOnly = activities.any((a) => !a.familyFriendly);  // (5) có ít nhất một?
  final allFamily = activities.every((a) => a.familyFriendly);    //     tất cả?
  final chosen = selected.map((ref) => byRef[ref]).nonNulls;      // (6) bỏ ref không tồn tại
  final firstNight = chosen.where((a) => a.timeOfDay == TimeOfDay.night).firstOrNull;
  final salmon = activities.firstWhere((a) => a.ref == 'fishing-for-salmon'); // (7)

  print('Tổng thời lượng đã chọn: $totalDuration');
  print('Ban ngày: ${daytime.length}/${activities.length}');
  print('Có hoạt động không hợp gia đình: $hasAdultOnly, tất cả hợp: $allFamily');
  print('Đã chọn: ${chosen.map((a) => a.name).join(', ')}');
  print('Hoạt động ban đêm đầu tiên: ${firstNight?.name ?? 'không có'}');
  print('Thời lượng câu cá: ${salmon.duration}');
}
```

Chuyển thể từ `compass_app/app/lib/ui/activities/view_models/activities_viewmodel.dart` (lọc `TimeOfDay`, `Set` các ref đã chọn); dữ liệu lấy từ `compass_app/app/assets/activities.json` (điểm đến `alaska`), `Activity` rút gọn còn các field cần dùng.

**Kết quả:**

```text
Tổng thời lượng đã chọn: 6
Ban ngày: 3/4
Có hoạt động không hợp gia đình: true, tất cả hợp: false
Đã chọn: Dog Sledding Experience, Northern Lights Viewing
Hoạt động ban đêm đầu tiên: Northern Lights Viewing
Thời lượng câu cá: 4
```

Tổng thời lượng là 2 + 4; `old-ref` bị bỏ ở bước (6) vì `byRef['old-ref']` là `null`.

### Generator `sync*`

Một hàm đánh dấu **`sync*`** là **generator đồng bộ**: nó trả về một `Iterable`, và thân hàm chỉ chạy khi có người duyệt Iterable đó. Mỗi `yield value` đưa ra một phần tử rồi **tạm dừng** thân hàm tại chỗ; lần lấy phần tử kế tiếp, thân hàm chạy tiếp từ ngay sau `yield`. `yield* other` đưa ra toàn bộ phần tử của một Iterable khác (hay dùng cho đệ quy).

Theo mental model công thức, generator là **công thức viết bằng code tuần tự** thay vì ghép `map`/`where`, nên có đủ tính chất lazy: gọi hàm chưa chạy gì, mỗi lần duyệt chạy lại thân hàm từ đầu, nguồn vô hạn vẫn an toàn nếu chỉ lấy hữu hạn phần tử.

Phiên bản bất đồng bộ `async*` trả về `Stream` thay vì `Iterable`, nằm ở [1.3.2 Streams](../async/streams.md). Kotlin dev sẽ thấy `sync*` tương ứng `sequence { yield(x) }`.

#### Ví dụ: sinh lịch tập luyện định kỳ, bỏ qua Chủ nhật

**Bài toán:** lịch tập chạy hai ngày một buổi, nghỉ Chủ nhật. Lịch là vô hạn; màn hình chỉ cần vài buổi tới. Generator mô tả quy tắc một lần, người dùng tự lấy bao nhiêu tuỳ ý.

**Luồng chạy:**

1. Gọi `trainingDays(...)`: nhận về Iterable, thân hàm **chưa chạy**.
2. `take(4).toList()` bắt đầu duyệt: thân hàm chạy lần đầu.
3. Ngày rơi vào Chủ nhật thì không `yield`, cộng thêm hai ngày.
4. `yield` một ngày rồi tạm dừng, chờ được hỏi phần tử tiếp theo.
5. Sau phần tử thứ tư, `take` không hỏi nữa: vòng lặp vô hạn dừng ở trạng thái tạm dừng, không bao giờ chạy tiếp.

```mermaid
sequenceDiagram
    participant Main as main()
    participant Take as take(4).toList()
    participant Gen as trainingDays sync*
    Main->>Gen: (1) gọi hàm: chưa chạy thân
    Main->>Take: (2) toList bắt đầu duyệt
    Take->>Gen: phần tử tiếp?
    Gen-->>Take: (4) yield 11/11, tạm dừng
    Take->>Gen: phần tử tiếp?
    Gen-->>Take: yield 13/11
    Take->>Gen: phần tử tiếp?
    Note over Gen: (3) 15/11 là Chủ nhật: bỏ qua
    Gen-->>Take: yield 17/11
    Take->>Gen: phần tử tiếp?
    Gen-->>Take: yield 19/11
    Note over Take,Gen: (5) đủ 4: không hỏi nữa
    Take-->>Main: List 4 ngày
```

**Code:**

```dart
// training_days.dart
Iterable<DateTime> trainingDays(DateTime start, {int everyDays = 2}) sync* {
  print('  [bắt đầu chạy thân generator]');        // (2) chỉ chạy khi có người duyệt
  var date = start;
  while (true) {                                     // vô hạn: an toàn vì lazy
    if (date.weekday != DateTime.sunday) {           // (3) Chủ nhật nghỉ
      print('  yield ${date.day}/${date.month}');
      yield date;                                    // (4) trả một phần tử rồi tạm dừng
    }
    date = date.add(Duration(days: everyDays));
  }
}

void main() {
  final schedule = trainingDays(DateTime(2026, 11, 11)); // (1) chưa chạy gì
  print('Đã tạo schedule');

  final nextFour = schedule.take(4).toList();        // (5) take dừng sau 4 phần tử
  print(nextFour.map((d) => '${d.day}/${d.month}').join(', '));
}
```

**Kết quả:**

```text
Đã tạo schedule
  [bắt đầu chạy thân generator]
  yield 11/11
  yield 13/11
  yield 17/11
  yield 19/11
11/11, 13/11, 17/11, 19/11
```

Dòng "bắt đầu chạy thân generator" in **sau** "Đã tạo schedule": đúng bước (1). Gọi `schedule.take(4).toList()` lần nữa thì thân hàm chạy lại từ đầu và in lại toàn bộ log.

`yield*` hợp với cấu trúc đệ quy, ví dụ trải phẳng cây thư mục của một project thành các đường dẫn:

```dart
Iterable<String> flatten(Map<String, Object> tree, [String prefix = '']) sync* {
  for (final MapEntry(:key, :value) in tree.entries) {
    final path = '$prefix/$key';
    yield path;
    if (value case Map<String, Object> children) {
      yield* flatten(children, path);              // đưa ra mọi phần tử của nhánh con
    }
  }
}
// {'lib': {'src': {'data': {}, 'screens': {}}}, 'test': {}}
// -> [/lib, /lib/src, /lib/src/data, /lib/src/screens, /test]
```

### Sort và các bẫy

`list.sort([compare])`:

- **Sửa list tại chỗ và trả về `void`.** `final sorted = list.sort();` dùng `sorted` ở đâu đó là lỗi compile `use_of_void_result`. Muốn bản đã sắp xếp mà giữ nguyên bản gốc: sao chép rồi sort, `[...list]..sort()` (cascade `..` ở [1.2.2 Functions and Operators](functions_operators.md)).
- **Không có `compare` thì dùng `Comparable.compare`**: phần tử phải là `Comparable` (`int`, `double`, `String`, `DateTime`...).
- **Không đảm bảo ổn định (stable)**: hai phần tử so bằng nhau có thể đổi chỗ. Cần thứ tự xác định thì so thêm tiêu chí phụ trong `compare`, hoặc dùng `mergeSort` (ổn định) của `package:collection`.
- **`String` so theo mã UTF-16**, không theo ngôn ngữ: chữ hoa đứng trước chữ thường, chữ có dấu tiếng Việt đứng sau `z`. `['Bình', 'Ánh', 'an', 'Châu']..sort()` ra `[Bình, Châu, an, Ánh]`. Số lưu dạng chuỗi sắp theo từng ký tự: `['10', '9', '1']` ra `[1, 10, 9]`.

`dart:core` không có `sortedBy`, `groupBy`, `firstWhereOrNull` như Kotlin. Package **`collection`** (của Dart team, trên pub.dev) bổ sung các extension đó và gần như có mặt trong mọi dự án Flutter: `sortedBy`, `sorted`, `groupListsBy`, `firstWhereOrNull`, `mergeSort`, cùng các lớp equality ở mục Equality. Cách khai báo dependency nằm ở [2.2.1 pub.dev and Package Management](../../session_02/tooling/pub_package_management.md).

#### Ví dụ: bảng xếp hạng cùng điểm thì xếp theo tên

**Bài toán:** bảng xếp hạng sắp theo điểm giảm dần; người cùng điểm phải có thứ tự cố định (theo tên), nếu không mỗi lần mở màn hình thứ hạng có thể nhảy lung tung. Danh sách gốc còn được màn hình khác dùng nên không được sửa.

**Luồng chạy:**

1. Sao chép bằng spread rồi mới `sort` (qua cascade `..`), bản gốc giữ nguyên.
2. So điểm giảm dần: `b.compareTo(a)`.
3. Cùng điểm (`compareTo` trả 0) thì so tên tăng dần, nên kết quả không phụ thuộc thuật toán sort có ổn định hay không.
4. Duyệt kèm chỉ số để in thứ hạng.

```mermaid
flowchart TD
    A["(1) [...players]"] --> B{"(2) so điểm b với a"}
    B -->|khác 0| R["dùng kết quả so điểm"]
    B -->|bằng 0| C["(3) so tên a với b"]
    R --> D["(4) in thứ hạng"]
    C --> D
```

**Code:**

```dart
// leaderboard.dart (cần dependency collection trong pubspec.yaml)
import 'package:collection/collection.dart';

typedef Player = ({String name, int score});

void main() {
  final players = <Player>[
    (name: 'Minh', score: 80),
    (name: 'An', score: 95),
    (name: 'Châu', score: 80),
    (name: 'Bảo', score: 95),
  ];

  final ranking = [...players]                         // (1) sao chép, không đụng bản gốc
    ..sort((a, b) {
      final byScore = b.score.compareTo(a.score);      // (2) điểm giảm dần
      if (byScore != 0) return byScore;
      return a.name.compareTo(b.name);                 // (3) cùng điểm: theo tên
    });

  for (final (index, p) in ranking.indexed) {          // (4) in thứ hạng
    print('${index + 1}. ${p.name} - ${p.score}');
  }
  print('Bản gốc giữ nguyên: ${players.map((p) => p.name).join(', ')}');

  // package:collection: trả list mới, không sửa bản gốc
  final byName = players.sortedBy((p) => p.name);
  print(byName.map((p) => p.name).join(', '));
  final groups = players.groupListsBy((p) => p.score);
  print(groups.map((score, list) => MapEntry(score, list.map((p) => p.name).toList())));
  print(players.firstWhereOrNull((p) => p.score > 100));
}
```

**Kết quả:**

```text
1. An - 95
2. Bảo - 95
3. Châu - 80
4. Minh - 80
Bản gốc giữ nguyên: Minh, An, Châu, Bảo
An, Bảo, Châu, Minh
{80: [Minh, Châu], 95: [An, Bảo]}
null
```

### Mutability: ai được sửa collection

`final` chỉ khoá **biến** (không gán biến sang object khác), không khoá **object** mà biến trỏ tới. Dart chỉ có **một** kiểu `List` cho cả list sửa được lẫn không sửa được; việc chặn sửa xảy ra **lúc chạy**:

| Cách tạo | Gán lại biến | `add`/`remove`/`[i] =` | Ghi chú |
|---|---|---|---|
| `var items = [...]` | Được | Được | |
| `final items = [...]` | Không | **Được** | Bẫy số một của Kotlin dev |
| `List.filled(n, v)` | Tuỳ biến | Sửa ô được; `add`/`remove` ném `UnsupportedError` | Fixed-length |
| `List.unmodifiable(src)` | Tuỳ biến | Ném `UnsupportedError` | **Bản sao**: `src` đổi sau đó không ảnh hưởng |
| `UnmodifiableListView(src)` (`dart:collection`) | Tuỳ biến | Ném `UnsupportedError` | **View**: `src` đổi thì view thấy thay đổi |
| `const [...]` | Không | Ném `UnsupportedError` | Hằng compile-time, các literal const giống nhau dùng chung một object |

Điều quan trọng: `const items = [1, 2]; items.add(3);` **vẫn compile được**, vì kiểu tĩnh vẫn là `List<int>`. Lỗi chỉ hiện lúc chạy: `Unsupported operation: Cannot add to an unmodifiable list`. Kotlin chặn được ở compile-time nhờ tách `List` và `MutableList`; Dart thì không. `final`/`const` nói chung nằm ở [1.2.1 Variables and Types](variables_and_types.md).

Hai hệ quả thực tế:

- **Collection được chia sẻ theo tham chiếu.** Truyền list vào hàm hay constructor là truyền cùng một object; bên kia `sort()`, `add()` thì bên này cũng thấy. Class muốn giữ dữ liệu không bị sửa từ ngoài thì sao chép khi nhận (`List.unmodifiable(items)`); phần immutability của class nằm ở [1.2.5 Classes, Mixins and Sealed Types](classes_mixins_sealed.md).
- **Không sửa kích thước collection đang được duyệt.** `for (final x in list) { list.remove(x); }` ném `ConcurrentModificationError`. Dùng `list.removeWhere(test)` / `retainWhere(test)`, hoặc duyệt một bản sao (`for (final x in [...list])`).

### Equality của collection

`==` của `List`, `Set`, `Map` là **so identity**: chỉ `true` khi hai biến trỏ tới **cùng một object**. Hai list có cùng phần tử theo cùng thứ tự vẫn khác nhau:

```dart
import 'package:collection/collection.dart';

final a = ['dart', 'flutter'];
final b = ['dart', 'flutter'];
print(a == b);                                                    // false
print(const ListEquality<String>().equals(a, b));                 // true
print(const DeepCollectionEquality().equals({'tags': a}, {'tags': b})); // true: so lồng nhau
print(const DeepCollectionEquality.unordered().equals([1, 2], [2, 1])); // true: bỏ qua thứ tự
print((tags: a) == (tags: b));                                    // false: record so field bằng ==
print(identical(const ['x'], const ['x']));                       // true: const dùng chung object
```

Đây là chỗ khác Kotlin (`listOf(1, 2) == listOf(1, 2)` là `true`). Nó quan trọng vì nhiều thư viện state management so state cũ và mới bằng `==` để quyết định có rebuild UI hay không: state chứa list mới tạo mỗi lần sẽ luôn "khác", còn state bị sửa tại chỗ thì vẫn là cùng object nên luôn "giống". Code Flutter có sẵn `listEquals`, `setEquals`, `mapEquals` trong `package:flutter/foundation.dart` cho so sánh một tầng; override `==`/`hashCode` cho class nằm ở [1.2.5 Classes, Mixins and Sealed Types](classes_mixins_sealed.md).

## Ví dụ thực tế

### Danh sách sự kiện chia theo khoảng thời gian

**Bài toán chính:** sample `date_planner` hiển thị các sự kiện (mỗi sự kiện có ngày và danh sách việc cần chuẩn bị) chia theo khoảng thời gian: 7 ngày tới, 30 ngày tới, sau này, đã qua; mỗi nhóm sắp theo ngày. Ví dụ dựng các dòng hiển thị cho màn hình đó, chỉ với sự kiện còn việc chưa xong, kèm danh sách việc cần làm trong tuần, tổng số việc còn lại, và thông báo riêng khi mọi sự kiện đã chuẩn bị xong. Bài toán dùng gần như mọi phần của bài: chuỗi lazy, Map để gom nhóm, sort, và collection literal để dựng kết quả.

**Luồng chạy:**

1. `where`: chỉ giữ sự kiện còn việc chưa xong (`remainingTaskCount > 0`, getter của sample, bản thân nó cũng là `where(...).length`).
2. `putIfAbsent`: gom sự kiện vào Map theo `Period` trong khi `for-in` duyệt chuỗi lazy (1).
3. `sort` từng nhóm tăng dần theo ngày, như `EventData.sorted` của sample.
4. `expand`: các sự kiện trong 7 ngày tới thành các việc của chúng, trải phẳng, lọc việc chưa xong, `toList()` để dùng hai lần.
5. `where` + `expand` + `fold`: tổng việc còn lại của các nhóm chưa qua.
6. List literal dựng các dòng hiển thị: collection for qua `Period.values`, if-case lấy nhóm nếu có rồi spread heading cùng các dòng (object pattern tách `Event`), collection if (kèm `else`) cho các dòng tổng kết.

```mermaid
flowchart TD
    E["events"] --> W["(1) where remainingTaskCount > 0"]
    W --> G["(2) putIfAbsent: gom vào Map theo Period"]
    G --> S["(3) sort từng nhóm theo ngày"]
    S --> X["(4) expand việc của 7 ngày tới"]
    S --> F["(5) where chưa qua, expand, fold"]
    S --> L["(6) literal: for Period, if-case nhóm, if tổng kết"]
    X --> L
    F --> L
```

**Code:**

```dart
// event_agenda.dart
class EventTask {
  const EventTask(this.text, {this.isCompleted = false});
  final String text;
  final bool isCompleted;
}

class Event {
  const Event(this.title, this.date, this.tasks);
  final String title;
  final DateTime date;
  final List<EventTask> tasks;

  int get remainingTaskCount => tasks.where((t) => !t.isCompleted).length;
}

enum Period {
  nextSevenDays('7 ngày tới'),
  nextThirtyDays('30 ngày tới'),
  future('Sau này'),
  past('Đã qua');

  const Period(this.label);
  final String label;
}

Period periodOf(Event event, DateTime now) => switch (event.date.difference(now)) {
      final d when d.isNegative => Period.past,
      final d when d.inDays < 7 => Period.nextSevenDays,
      final d when d.inDays < 30 => Period.nextThirtyDays,
      _ => Period.future,
    };

List<String> buildAgenda(List<Event> events, DateTime now) {
  final byPeriod = <Period, List<Event>>{};
  for (final event in events.where((e) => e.remainingTaskCount > 0)) { // (1) còn việc chưa xong
    byPeriod.putIfAbsent(periodOf(event, now), () => []).add(event);     // (2) nhóm theo Period
  }
  for (final group in byPeriod.values) {
    group.sort((a, b) => a.date.compareTo(b.date));                     // (3) sắp theo ngày
  }

  final todoThisWeek = (byPeriod[Period.nextSevenDays] ?? const <Event>[])
      .expand((event) => event.tasks)                                   // (4) trải phẳng các việc
      .where((task) => !task.isCompleted)
      .map((task) => task.text)
      .toList();
  final remaining = byPeriod.entries
      .where((entry) => entry.key != Period.past)
      .expand((entry) => entry.value)
      .fold(0, (sum, event) => sum + event.remainingTaskCount);         // (5) tổng việc còn lại

  return [                                                              // (6) dựng các dòng hiển thị
    for (final period in Period.values)
      if (byPeriod[period] case final group?) ...[
        '[${period.label}]',
        for (final Event(:title, :date, :remainingTaskCount) in group)
          '  ${date.day}/${date.month} $title: còn $remainingTaskCount việc',
      ],
    if (todoThisWeek.isNotEmpty) 'Cần làm tuần này: ${todoThisWeek.join(', ')}',
    if (byPeriod.isEmpty) 'Mọi sự kiện đã chuẩn bị xong'
    else 'Tổng việc còn lại (chưa tính sự kiện đã qua): $remaining',
  ];
}

void main() {
  final now = DateTime(2026, 11, 21, 9);
  final events = [
    Event("Maya's Birthday", DateTime(2026, 12, 21, 9), const [
      EventTask('Guava kombucha'),
      EventTask('Paper cups and plates', isCompleted: true),
    ]),
    Event('Camping Trip', DateTime(2026, 11, 22, 21), const [
      EventTask('Find a sleeping bag', isCompleted: true),
      EventTask('Bug spray'),
      EventTask('Straw hat'),
    ]),
    Event('Pagliacci', DateTime(2026, 11, 22, 7), const [
      EventTask('Get tickets'),
    ]),
    Event("Doctor's Appointment", DateTime(2026, 12, 5, 10), const [
      EventTask('Bring medical ID', isCompleted: true),
      EventTask('Record heart rate data', isCompleted: true),
    ]),
    Event('Game Night', DateTime(2026, 11, 20, 19), const [
      EventTask('Find a board game to bring'),
    ]),
  ];
  buildAgenda(events, now).forEach(print);
  print('---');
  buildAgenda([], now).forEach(print);
}
```

Chuyển thể từ `date_planner/lib/event_data.dart` (`Period`, `sorted`, dữ liệu mẫu `buildSampleData`) và `date_planner/lib/event.dart` (`remainingTaskCount`). Sample so ngày với `DateTime.now()`; ví dụ truyền `now` vào để output cố định, rút bớt việc của mỗi sự kiện và đặt nhãn tiếng Việt vào field `label` (sample dùng field `name` với nhãn tiếng Anh).

**Kết quả:**

```text
[7 ngày tới]
  22/11 Pagliacci: còn 1 việc
  22/11 Camping Trip: còn 2 việc
[Sau này]
  21/12 Maya's Birthday: còn 1 việc
[Đã qua]
  20/11 Game Night: còn 1 việc
Cần làm tuần này: Get tickets, Bug spray, Straw hat
Tổng việc còn lại (chưa tính sự kiện đã qua): 4
---
Mọi sự kiện đã chuẩn bị xong
```

`Doctor's Appointment` đã xong mọi việc nên bị loại ở bước (1); nhóm "30 ngày tới" rỗng nên if-case không sinh heading nào. Pagliacci đứng trước Camping Trip dù đứng sau trong list gốc, nhờ bước (3). Hai sự kiện cùng thời điểm có thể ra thứ tự bất kỳ vì `sort` không đảm bảo ổn định; màn hình thật nên thêm tiêu chí phụ (vd tên) như ví dụ bảng xếp hạng.

### Danh sách "đã xem gần đây" không trùng lặp

Mở lại một cuốn sách đã xem thì nó phải lên đầu và không xuất hiện hai lần. Set literal mặc định (`LinkedHashSet`) giữ thứ tự chèn và không trùng: `remove` rồi `add` lại để đưa phần tử xuống cuối, hiển thị bằng `toList().reversed.take(n)`. Không cần tự kiểm tra trùng bằng `List.contains` (chậm dần theo độ dài list).

## Khi nào nên và không nên dùng

**Chọn loại collection:**

- `List`: thứ tự quan trọng, cần truy cập theo chỉ số, cho phép trùng (danh sách tin nhắn, sự kiện theo ngày).
- `Set`: cần "mỗi phần tử một lần" hoặc `contains` nhanh (ref hoạt động đã chọn, tag, sách đã xem).
- `Map`: tra theo key (cache theo id, đếm theo nhóm, header HTTP). Nếu key là một tập cố định biết trước (các field của một đối tượng), dùng class hoặc record thay cho `Map<String, dynamic>` để có kiểm tra kiểu.

**Lazy hay chốt kết quả:**

- Giữ `Iterable` lazy khi kết quả chỉ được duyệt **một lần**, khi có thể dừng sớm (`first`, `any`, `take`), hoặc khi nguồn rất lớn / vô hạn.
- Gọi `toList()` khi kết quả được dùng **nhiều lần**, được lưu vào field hay state, được trả ra từ API public, hoặc khi callback có side effect hay đọc biến có thể đổi. API public nên nhận và trả `List` thay vì `Iterable` lazy, trừ khi lazy là chủ ý.

**Functional API hay vòng lặp:**

- Chuỗi `where`/`map`/`fold` ngắn gọn khi mỗi bước là một biến đổi thuần.
- Vòng lặp `for-in` dễ đọc hơn khi cần `break`, `await`, cập nhật nhiều biến cùng lúc, hoặc chuỗi đã quá ba bốn bước khó dò.

**`sync*`**: khi logic sinh phần tử có trạng thái hoặc đệ quy (lịch, cây, phân trang), khó viết bằng `map`/`where`. Không cần khi chỉ biến đổi một list có sẵn.

## Sai lầm thường gặp

### 1. Viết `{}` để tạo Set rỗng

`var selectedIds = {};` là `Map<dynamic, dynamic>`; gọi `selectedIds.add(1)` là lỗi compile vì Map không có `add`. Sửa: `final selectedIds = <int>{};`.

### 2. Dùng kết quả `map`/`where` nhiều lần mà không `toList()`

Mỗi lần duyệt chạy lại callback: việc gọi API, ghi log analytics, tạo object bị lặp, và nếu biến bên ngoài đổi giữa hai lần duyệt thì hai lần ra hai kết quả (ví dụ `minDuration` ở đầu bài). Chốt bằng `toList()` khi kết quả cần ổn định.

### 3. Tưởng `sort()` trả về list mới

```dart
final sorted = scores.sort();
print(sorted); // error - This expression has a type of 'void' so its value can't be used.
```

Và nếu không gán, `scores.sort()` đã âm thầm đổi thứ tự list gốc mà nơi khác đang dùng. Sửa: `final sorted = [...scores]..sort();` hoặc `scores.sorted()` của `package:collection`.

### 4. `List.filled` với một object sửa được

```dart
final grid = List.filled(2, <int>[]);
grid[0].add(7);
print(grid); // [[7], [7]]: hai ô là cùng một list
```

Sửa: `List.generate(2, (_) => <int>[])` tạo object mới cho từng ô.

### 5. `firstWhere` với `orElse: () => null`

Trên `List<String>` lỗi compile `return_of_invalid_type_from_closure`, vì `orElse` phải trả `String`. Không có `orElse` thì không tìm thấy là `StateError: No element`. Sửa: `names.where((n) => n == id).firstOrNull` hoặc `names.firstWhereOrNull(...)` (`package:collection`).

### 6. `reduce` trên collection có thể rỗng

`<int>[].reduce((a, b) => a + b)` ném `StateError: No element`. Chưa chọn hoạt động nào, danh sách lọc ra rỗng là chuyện bình thường; dùng `fold(0, ...)`.

### 7. Sửa list const hoặc unmodifiable

Compile qua, crash lúc chạy với `Unsupported operation: Cannot add to an unmodifiable list`. Hay gặp khi tham số mặc định là `const []` (`List<String> genres = const []`) rồi hàm gọi `genres.add(...)`. Muốn sửa thì sao chép trước: `final result = [...genres, extra];`.

### 8. Xoá phần tử trong lúc duyệt chính list đó

`for (final event in events) { if (event.isPast) events.remove(event); }` ném `ConcurrentModificationError`. Sửa: `events.removeWhere((event) => event.isPast);`.

### 9. So sánh hai list bằng `==`

`if (newTags == oldTags)` luôn `false` với hai list khác object dù cùng nội dung, nên logic "chỉ lưu khi có thay đổi" luôn lưu. Dùng `ListEquality().equals`, `DeepCollectionEquality` hoặc `listEquals` của Flutter.

## Lịch sử phát triển

- **Dart 1.0 (11/2013)**: `dart:core` đã có `List`, `Set`, `Map`, `Iterable` cùng `map`, `where`, `expand`, `fold`, `reduce`, `any`, `every`, `firstWhere`; tài liệu của `map`/`where` khi đó đã ghi rõ kết quả là Iterable lazy, callback chạy lại mỗi lần duyệt. Nghĩa là lazy (khác Kotlin) là thiết kế gốc của Dart, không phải thay đổi về sau.
- **Dart 1.9 (2015)**: thêm generator `sync*` (cùng `async`, `await`, `async*`, `yield`, `yield*`) để viết Iterable lazy bằng code tuần tự thay vì tự cài `Iterator`.
- **Dart 2.2 (2019)**: thêm Set literal `{a, b}`. Trước đó phải viết `Set.from([...])`, và `{}` đã là Map literal, nên Set rỗng phải ghi kiểu `<T>{}`.
- **Dart 2.3 (2019)**: spread `...`/`...?`, collection if và collection for, nhóm tính năng "UI-as-code". Lý do được nêu rõ trong changelog: Flutter viết UI bằng các biểu thức lồng nhau sâu, và `children: [...]` với `..add()` hay biến tạm làm code UI khó đọc.
- **Dart 2.12 (2021)**: sound null safety. `map[key]` trả `V?`, `orElse` của `firstWhere` phải trả đúng kiểu phần tử; các API trả "có thể không có" trở nên tường minh.
- **Dart 3.0 (5/2023)**: thêm vào `dart:core` các extension `nonNulls`, `firstOrNull`, `lastOrNull`, `singleOrNull`, `elementAtOrNull`, `indexed`; pattern dùng được trong `for-in` và if-case dùng được trong collection literal.
- **Dart 3.8 (5/2025)**: null-aware element `?value` trong list, set, map literal, thay cho `if (x != null) x`.

## Kết nối hệ thống

- **Tiên quyết**:
  - [1.2.1 Variables and Types](variables_and_types.md): `final`/`const`, generics (`List<E>`, `Map<K, V>`), null safety, record.
  - [1.2.2 Functions and Operators](functions_operators.md): hàm là giá trị, closure, tear-off (`map(toKb)`, `forEach(print)`), cascade `..`.
  - [1.2.3 Control Flow and Patterns](control_flow_patterns.md): `for-in`, pattern trong `for` và if-case trong collection literal.
- **Liên quan**:
  - [1.2.5 Classes, Mixins and Sealed Types](classes_mixins_sealed.md): override `==`/`hashCode` (quyết định phần tử có trùng trong `Set`, key có trùng trong `Map`), immutability và `copyWith`.
  - [1.3.2 Streams](../async/streams.md): `Stream` là phiên bản bất đồng bộ của `Iterable`, `async*` là phiên bản bất đồng bộ của `sync*`, cùng bộ method `map`/`where`/`expand`.
  - [1.1.1 Dart for Kotlin Developers](dart_for_kotlin_devs.md): khác biệt collection Kotlin và Dart ở mức tổng quan.
- **Học tiếp**: [1.2.5 Classes, Mixins and Sealed Types](classes_mixins_sealed.md) theo thứ tự mục lục. Collection if/for được dùng hằng ngày khi dựng widget tree ([3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md)); `package:collection` được khai báo qua [2.2.1 pub.dev and Package Management](../../session_02/tooling/pub_package_management.md).

## Tham khảo

- [Collections: List, Set, Map, collection if/for, spread, null-aware element](https://dart.dev/language/collections) (dart.dev)
- [Iterable collections](https://dart.dev/libraries/collections/iterables) (dart.dev)
- [Generators](https://dart.dev/language/functions#generators) (dart.dev)
- [Iterable class](https://api.dart.dev/dart-core/Iterable-class.html) và [List.sort](https://api.dart.dev/dart-core/List/sort.html) (api.dart.dev)
- [package:collection](https://pub.dev/packages/collection) (pub.dev)
- [listEquals](https://api.flutter.dev/flutter/foundation/listEquals.html) (api.flutter.dev)
- [Dart SDK CHANGELOG](https://github.com/dart-lang/sdk/blob/main/CHANGELOG.md): các mục 3.8.0, 3.0.0, 2.3.0, 2.2.0, 1.9.1
- [`iterable.dart` của Dart 1.0](https://github.com/dart-lang/sdk/blob/1.0.0.3/sdk/lib/core/iterable.dart) (mã nguồn SDK, tag 1.0.0.3): API và tài liệu lazy của `Iterable` lúc phát hành 1.0
- Sample [`compass_app/app/lib/ui/activities/view_models/activities_viewmodel.dart`](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/activities/view_models/activities_viewmodel.dart) và [`compass_app/app/assets/activities.json`](https://github.com/flutter/samples/blob/main/compass_app/app/assets/activities.json) (hoạt động, lọc theo `TimeOfDay`) (flutter/samples)
- Sample [`date_planner/lib/event_data.dart`](https://github.com/flutter/samples/blob/main/date_planner/lib/event_data.dart) và [`date_planner/lib/event.dart`](https://github.com/flutter/samples/blob/main/date_planner/lib/event.dart) (sự kiện, `Period`, sắp theo ngày) (flutter/samples)
- Sample [`navigation_and_routing/lib/src/widgets/book_list.dart`](https://github.com/flutter/samples/blob/main/navigation_and_routing/lib/src/widgets/book_list.dart) và [`navigation_and_routing/lib/src/data/library.dart`](https://github.com/flutter/samples/blob/main/navigation_and_routing/lib/src/data/library.dart) (danh sách sách) (flutter/samples)
