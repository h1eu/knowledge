---
id: flutter.dart.functions_operators
title: Functions and Operators
summary: Trong Dart, function là một object có kiểu (function type), gói một đoạn code nhận tham số theo chữ ký positional hoặc named và trả về một giá trị; operator là cú pháp viết tắt cho lời gọi một method đặc biệt trên operand bên trái, trừ vài toán tử do ngôn ngữ tự xử lý như &&, ||, ?:, ?? và cascade.
status: published
difficulty: beginner
depth: deep-dive
estimated_reading_time: 23 phút
tags: [flutter, dart, session-01, functions, closures, tear-off, operators, cascade]
prerequisites: [flutter.dart.variables_types]
related: [flutter.dart.dart_for_kotlin_devs, flutter.dart.control_flow_patterns, flutter.dart.collections_functional, flutter.dart.classes_mixins_sealed]
learning_outcomes:
  - Phân biệt được tham số positional, optional positional và named, cùng vai trò của required và giá trị default khi thiết kế chữ ký hàm.
  - Giải thích được vì sao function là object có kiểu, closure capture biến chứ không capture giá trị, và tear-off khác lambda ở điểm nào.
  - Áp dụng được function type, typedef và closure để thiết kế API nhận callback, như validator hay listener.
  - Nhận diện được các toán tử có hành vi khác Kotlin như /, ~/, %, == so với identical, độ ưu tiên của bitwise, và cascade .. trả về chính receiver.
  - Triển khai được operator overloading cho kiểu giá trị của domain, giữ == và hashCode nhất quán.
knowledge_gap: >
  Flutter dựng UI hoàn toàn bằng lời gọi hàm có tham số named và callback, nên hiểu sai chữ ký hàm thì đọc không nổi widget tree. Thiếu kiến thức này, developer viết onPressed: submit() khiến hàm chạy ngay khi build, để named parameter quan trọng bị bỏ qua vì quên required, huỷ listener bằng một lambda mới nên listener không bao giờ được gỡ, hoặc tin % và / chạy giống Kotlin rồi tính sai phân trang và chỉ số vòng lặp.
---

# Functions and Operators

## Vấn đề cần giải quyết

Trong một ngôn ngữ, hàm là đơn vị nhỏ nhất để đặt tên cho một hành vi và tái sử dụng nó. Hai câu hỏi thiết kế quyết định code gọi hàm có dễ đọc và an toàn không:

- **Caller truyền đối số thế nào?** Hàm có năm tham số `bool`, `int` truyền theo vị trí thì `uploadPhotos(true, false, 3, 0, true)` không ai đọc hiểu, và đổi thứ tự là bug im lặng. Tham số tuỳ chọn mà không có default rõ ràng thì mỗi caller tự đoán.
- **Hành vi có được truyền đi như dữ liệu không?** Callback khi bấm nút, hàm kiểm tra form, listener khi dữ liệu đổi: tất cả đều là "một đoạn code đưa cho người khác gọi sau". Ngôn ngữ phải cho biết đoạn code đó nhìn thấy biến nào và hai callback khi nào được coi là một.

Toán tử có vấn đề riêng: chúng trông giống nhau giữa các ngôn ngữ nhưng ngữ nghĩa thì không. `-7 % 3` trong Kotlin là `-1`, trong Dart là `2`; `a & b != 0` trong Java là lỗi compile, trong Dart lại đúng ý. Không biết toán tử thực chất là gì thì không biết khi nào nó được override, khi nào nó so identity, khi nào nó trả về chính object bên trái.

Flutter làm vấn đề này rõ hơn: UI là cây lời gọi constructor với tham số named, và mọi tương tác là callback.

```dart
// Code Flutter: chỉ cần thấy hình dạng lời gọi
FilledButton(
  onPressed: signIn,               // truyền hàm, không gọi hàm
  child: const Text('Đăng nhập'),
)
```

## Sau khi học xong

- Phân biệt được tham số positional, optional positional và named, cùng vai trò của required và giá trị default khi thiết kế chữ ký hàm.
- Giải thích được vì sao function là object có kiểu, closure capture biến chứ không capture giá trị, và tear-off khác lambda ở điểm nào.
- Áp dụng được function type, typedef và closure để thiết kế API nhận callback, như validator hay listener.
- Nhận diện được các toán tử có hành vi khác Kotlin như /, ~/, %, == so với identical, độ ưu tiên của bitwise, và cascade .. trả về chính receiver.
- Triển khai được operator overloading cho kiểu giá trị của domain, giữ == và hashCode nhất quán.

## Functions and Operators là gì?

Trong Dart, **function** là một **object có kiểu** (function type), gói một đoạn code nhận tham số theo chữ ký đã khai báo (positional hoặc named) và trả về một giá trị. **Operator** là cú pháp viết tắt cho lời gọi một method đặc biệt trên operand bên trái (`a + b` là `a.+(b)`), trừ vài toán tử do ngôn ngữ tự xử lý: `&&`, `||`, `!`, `?:`, `??`, `is`, `as` và cascade `..`.

Mental model dùng xuyên suốt bài: **mọi thứ là lời gọi**. Hàm là một giá trị có thể gọi được, nên cất vào biến, truyền đi, trả về như mọi giá trị khác; toán tử là lời gọi method được viết gọn, nên class của bạn tự định nghĩa được ý nghĩa của `+` hay `==`.

## Cách hoạt động

### Khai báo hàm và arrow syntax

Kiểu trả về đứng **trước** tên hàm, không có từ khoá `fun`. Thân hàm chỉ có một biểu thức thì viết bằng arrow `=>`, tương đương `= expr` của Kotlin.

```dart
// trip_utils.dart
int tripNights(DateTime startDate, DateTime endDate) { // kiểu trả về đứng trước tên hàm
  return endDate.difference(startDate).inDays;
}

String tripLength(int nights) => nights >= 7 ? 'chuyến dài ngày' : 'chuyến ngắn ngày'; // arrow: thân là một biểu thức

void logSelection(String destinationRef) {
  print('đã chọn $destinationRef');             // không có return: hàm trả về null
}

void main() {
  final nights = tripNights(DateTime(2026, 7, 1), DateTime(2026, 7, 4));
  print('$nights đêm, ${tripLength(nights)}');
  logSelection('alaska');
}
```

**Kết quả:**

```text
3 đêm, chuyến ngắn ngày
đã chọn alaska
```

- Mọi hàm đều trả về một giá trị; không có `return` thì Dart ngầm thêm `return null;`. Kiểu `void` nói rằng giá trị đó không được dùng.
- Sau `=>` chỉ là **biểu thức**, không phải câu lệnh: không viết được `=> if (...)`, nhưng viết được `=> a ? b : c`.
- Hàm khai báo được ở top-level, trong class (method) và **bên trong hàm khác** (local function).
- Điểm vào chương trình là hàm top-level `main()`, có thể nhận `List<String> args`.
- Hàm có type parameter (`T first<T>(List<T> items)`) là generics, được học ở [1.2.1 Variables and Types](variables_and_types.md). Hàm `async` thuộc [1.3.1 Futures and Async/Await](../async/futures_async_await.md), hàm generator `sync*` thuộc [1.2.4 Collections and Functional APIs](collections_functional.md).

### Tham số: positional, optional positional, named

Dart có ba kiểu tham số, mỗi kiểu một cách gọi:

| Kiểu | Khai báo | Khi gọi | Bỏ qua được không |
|---|---|---|---|
| Positional bắt buộc | `(String baseUrl)` | Theo vị trí, không kèm tên | Không |
| Optional positional | `([String site = 'Unsplash'])` | Theo vị trí, không kèm tên | Được, nhận default hoặc null |
| Named | `({int perPage = 10, String? orientation})` | **Bắt buộc kèm tên**, thứ tự tuỳ ý | Được, trừ khi có `required` |

Quy tắc của chữ ký:

- Một hàm có thể có positional bắt buộc, theo sau là **hoặc** nhóm `[...]` **hoặc** nhóm `{...}`, không có cả hai.
- Tham số tuỳ chọn có kiểu non-nullable thì **phải** có default (`int perPage = 10`); nếu không, compiler báo lỗi vì default ngầm là `null`. Kiểu nullable (`String? orientation`) thì default là `null`.
- Giá trị default phải là **hằng compile-time**. Không viết được `{DateTime at = DateTime.now()}`; cách thường dùng là `DateTime? at` rồi `at ?? DateTime.now()` trong thân hàm.
- `required` biến tham số named thành bắt buộc. Khác Kotlin, nơi mọi tham số không có default đều bắt buộc, named của Dart **mặc định là tuỳ chọn**.
- Từ Dart 2.17, đối số named có thể đặt ở bất kỳ vị trí nào trong lời gọi, kể cả trước đối số positional.

#### Ví dụ: dựng URL tìm ảnh trên Unsplash

**Bài toán:** app tìm ảnh gọi API `GET /search/photos` của Unsplash: địa chỉ server luôn có (positional), từ khoá bắt buộc nhưng phải đọc được ở chỗ gọi (named + `required`), số trang và cỡ trang có giá trị chuẩn (default), lọc theo hướng ảnh có thể không có (nullable).

**Luồng chạy:**

1. Đối số positional được gán theo vị trí cho `baseUrl`.
2. Đối số named được gán theo tên; thiếu `query` là lỗi compile vì có `required`.
3. Tham số named không được truyền nhận default (`page = 1`, `perPage = 10`) hoặc `null` (`orientation`).
4. Thân hàm rẽ nhánh theo `orientation` có null hay không.

```mermaid
flowchart TD
    A["Lời gọi searchPhotosUrl(api, page: 2, query: 'ha long bay', orientation: 'landscape')"] --> B["(1) gán theo vị trí: baseUrl"]
    B --> C["(2) gán theo tên: page, query, orientation"]
    C --> D["(3) thiếu perPage: nhận default 10"]
    D --> E{"(4) orientation == null?"}
    E -->|"có"| F["trả URL không lọc"]
    E -->|"không"| G["trả URL kèm orientation=..."]
```

```dart
// photo_search_api.dart
String searchPhotosUrl(
  String baseUrl, {         // (1) positional bắt buộc: truyền theo vị trí, không kèm tên
  required String query,    // (2) named + required: phải truyền, kèm tên
  int page = 1,             // (3) named có default: bỏ qua thì nhận 1
  int perPage = 10,         // (3) named có default: bỏ qua thì nhận 10
  String? orientation,      // (3) named nullable: bỏ qua thì nhận null
}) {
  final url = '$baseUrl/search/photos'
      '?query=${Uri.encodeQueryComponent(query)}&page=$page&per_page=$perPage';
  if (orientation == null) return url;                        // (4) không lọc hướng ảnh
  return '$url&orientation=$orientation';                     // (4) có lọc
}

String photoCredit(String author, [String site = 'Unsplash']) => 'Photo by $author on $site'; // optional positional

void main() {
  const api = 'https://api.unsplash.com';
  print(searchPhotosUrl(api, query: 'mountain'));
  print(searchPhotosUrl(api, page: 2, query: 'ha long bay', orientation: 'landscape')); // named: thứ tự tuỳ ý
  print(searchPhotosUrl(query: 'forest', api, perPage: 30));  // named đặt trước positional (Dart 2.17+)
  print(photoCredit('Lan'));
  print(photoCredit('Lan', 'Flickr'));
  // searchPhotosUrl(api);              // lỗi compile: thiếu 'query'
  // searchPhotosUrl(api, 'forest');    // lỗi compile: query là named, phải ghi query: 'forest'
}
```

Chuyển thể từ `desktop_photo_search/material/lib/src/unsplash/unsplash.dart`: method thật là `searchPhotos({required String query, num page = 1, num perPage = 10, List<num> collections = const [], SearchPhotosOrientation? orientation})`, cùng bộ ba named `required`, có default và nullable như trên.

**Kết quả** (`dart run photo_search_api.dart`):

```text
https://api.unsplash.com/search/photos?query=mountain&page=1&per_page=10
https://api.unsplash.com/search/photos?query=ha+long+bay&page=2&per_page=10&orientation=landscape
https://api.unsplash.com/search/photos?query=forest&page=1&per_page=30
Photo by Lan on Unsplash
Photo by Lan on Flickr
```

Bản thật dựng URL bằng `Uri.replace(queryParameters: {...})` thay vì nối chuỗi, để `Uri` tự encode từng giá trị; ở đây nối chuỗi chỉ để luồng tham số dễ nhìn. Hướng ảnh trong sample là enum `SearchPhotosOrientation` chứ không phải `String` (enum học ở [1.2.5](classes_mixins_sealed.md)).

Quy ước thực tế (cũng là cách API của Flutter được thiết kế): positional cho một hai đối số hiển nhiên từ tên hàm, named cho mọi thứ còn lại, đặc biệt là cờ `bool`. Optional positional `[...]` ít dùng.

### Function là object và function type

Hàm là object, thuộc một **function type** viết theo dạng `ReturnType Function(ParamTypes)`: `int Function(int)`, `void Function()`, `String? Function(String value)`. Function type khai báo được cả tham số named: `void Function({required int page})`. Mọi function type đều là kiểu con của `Function`.

Vì là object, hàm:

- gán được vào biến và field;
- truyền được làm đối số (callback), trả về được từ hàm khác (higher-order function);
- được tạo tại chỗ dưới dạng **anonymous function** (lambda): `(attempt) => attempt * 500` hoặc `(int attempt) { ... }`.

Ví dụ dưới chọn thời gian chờ trước khi gửi lại một request lỗi (retry): chiến lược tính thời gian chờ là một hàm `int Function(int)` nhận số lần thử, trả số mili giây.

```dart
// retry_delay.dart
int delayFor(int attempt, int Function(int) strategy) => strategy(attempt);

int fixedDelay(int attempt) => 1000;                         // hàm top-level

void main() {
  int Function(int) strategy = fixedDelay;                   // gán hàm vào biến
  print(delayFor(3, strategy));                              // truyền hàm như tham số
  print(delayFor(3, (attempt) => attempt * 500));            // anonymous function dạng arrow
  final quadratic = (int attempt) {                          // anonymous function có thân block
    final delay = 1000 * attempt * attempt;
    if (delay > 5000) return 5000;                           // trần thời gian chờ
    return delay;
  };
  print(delayFor(3, quadratic));
  print(quadratic.runtimeType);
}
```

**Kết quả:**

```text
1000
1500
5000
(int) => int
```

Khác Kotlin: Dart không có cú pháp trailing lambda (đặt lambda ngoài ngoặc), không có `it` ngầm định, và lambda viết bằng `(x) => ...` hoặc `(x) { ... }` chứ không phải `{ x -> ... }`. Tham số của callback không dùng tới thì đặt tên `_`; từ Dart 3.7, `_` là wildcard nên viết được `(_, _) => ...` cho hai tham số đều bỏ qua.

Một class có method `call` cũng gọi được như hàm (callable object): `validator(value)` gọi `validator.call(value)`. Đây là cùng ý "mọi thứ là lời gọi".

### typedef: đặt tên cho kiểu

`typedef` đặt một cái tên cho một kiểu có sẵn, thường là function type dài hoặc lặp lại:

```dart
typedef ShareFunction = Future<void> Function(String text); // compass_app: BookingShareUseCase
typedef Validator = String? Function(String value);
typedef LatLng = ({double lat, double lng});      // từ Dart 2.13 typedef dùng được cho mọi kiểu, kể cả record
```

`typedef` **không tạo kiểu mới**: `ShareFunction` và `Future<void> Function(String)` là cùng một kiểu, gán qua lại tự do. Tên tham số trong typedef (`text`, `value`) chỉ để làm tài liệu. `BookingShareUseCase` của `compass_app` nhận một `ShareFunction`: app thật truyền tear-off `Share.share` của package `share_plus`, test truyền một hàm giả ghi lại đoạn text, nhờ vậy test được logic chia sẻ mà không mở share sheet (`Future` học ở [1.3.1](../async/futures_async_await.md)). Flutter dùng typedef khắp nơi: `VoidCallback` là `void Function()`, `ValueChanged<T>` là `void Function(T value)`, `FormFieldValidator<T>` là `String? Function(T? value)`. Cần một kiểu thật sự mới (không gán lẫn được) thì dùng class hoặc extension type ở [1.2.5 Classes, Mixins and Sealed Types](classes_mixins_sealed.md).

### Closure: hàm mang theo phạm vi nơi nó được tạo

Dart dùng **lexical scope**: một hàm nhìn thấy biến dựa vào **nơi hàm được viết** trong code, không phải nơi nó được gọi. Hàm lồng bên trong nhìn thấy biến của hàm bao ngoài.

**Closure** là một function object cùng với các biến của phạm vi bao ngoài mà nó dùng tới. Điểm mấu chốt: closure **capture chính biến**, không chụp lại giá trị tại lúc tạo. Biến đó sống tiếp sau khi hàm bao ngoài đã return, và mọi thay đổi qua closure đều thấy được ở lần gọi sau.

#### Ví dụ: bộ sinh tên file ảnh theo từng chế độ chụp

**Bài toán:** app camera đặt tên file tăng dần riêng cho từng chế độ (`IMG-0001.jpg`, `IMG-0002.jpg` khi chụp ảnh, `SCAN-0001.jpg` khi quét tài liệu). Bộ đếm không được lộ ra ngoài để code khác sửa nhầm.

**Luồng chạy:**

1. Gọi `fileNameGenerator('IMG')`: tạo biến local `sequence = 0` của riêng lần gọi này.
2. Hàm trả về một closure capture `prefix` và `sequence`; hàm bao ngoài kết thúc nhưng hai biến vẫn sống vì closure còn giữ.
3. Mỗi lần gọi closure, nó tăng **đúng biến `sequence` đã capture** và trả về tên file mới.
4. Closure của SCAN tăng biến `sequence` riêng, tạo ra ở lần gọi `fileNameGenerator('SCAN')`, nên hai chế độ đếm độc lập.

```mermaid
sequenceDiagram
    participant M as main
    participant G as fileNameGenerator
    participant C1 as closure IMG
    participant C2 as closure SCAN
    M->>G: (1) fileNameGenerator('IMG')
    G-->>M: (2) closure C1 giữ sequence = 0
    M->>G: (1) fileNameGenerator('SCAN')
    G-->>M: (2) closure C2 giữ một sequence khác
    M->>C1: (3) gọi lần 1
    C1-->>M: IMG-0001.jpg
    M->>C1: (3) gọi lần 2
    C1-->>M: IMG-0002.jpg
    M->>C2: (4) gọi lần 1
    C2-->>M: SCAN-0001.jpg
```

```dart
// file_name.dart
String Function() fileNameGenerator(String prefix) {
  var sequence = 0;                                   // (1) biến local của riêng lần gọi này
  return () {                                         // (2) closure capture prefix và sequence
    sequence++;                                       // (3) sửa đúng biến đã capture, không phải bản sao
    return '$prefix-${sequence.toString().padLeft(4, '0')}.jpg';
  };
}

void main() {
  final nextPhoto = fileNameGenerator('IMG');         // (1)(2) một biến sequence cho ảnh chụp
  final nextScan = fileNameGenerator('SCAN');         // (1)(2) một biến sequence khác cho ảnh quét
  print(nextPhoto());                                 // (3)
  print(nextPhoto());
  print(nextScan());                                  // (4) SCAN đếm độc lập với IMG
  print(nextPhoto());
}
```

**Kết quả:**

```text
IMG-0001.jpg
IMG-0002.jpg
SCAN-0001.jpg
IMG-0003.jpg
```

#### Closure trong vòng lặp

Vì closure capture biến, câu hỏi là: mỗi vòng lặp có biến riêng không? Với `for (var i = 0; ...)` của Dart, **có**: mỗi vòng lặp có một bản riêng của biến lặp (khác `var` của JavaScript). Bẫy thật nằm ở biến khai báo **bên ngoài** vòng lặp:

```dart
void main() {
  final retryActions = <void Function()>[];
  for (var attempt = 1; attempt <= 3; attempt++) {
    retryActions.add(() => print('thử lại lần $attempt'));   // mỗi vòng có biến attempt riêng
  }
  for (final retry in retryActions) {
    retry();
  }

  var current = 1;                                            // một biến chung, khai báo ngoài vòng lặp
  final logActions = <void Function()>[];
  while (current <= 3) {
    logActions.add(() => print('log lần $current'));
    current++;
  }
  for (final log in logActions) {
    log();                                                    // cả ba đọc cùng biến current, đã là 4
  }
}
```

**Kết quả:**

```text
thử lại lần 1
thử lại lần 2
thử lại lần 3
log lần 4
log lần 4
log lần 4
```

Muốn closure giữ giá trị tại thời điểm tạo thì chép vào một biến `final` khai báo bên trong vòng lặp (`final snapshot = current;`) rồi capture biến đó. Vòng lặp được học ở [1.2.3 Control Flow and Patterns](control_flow_patterns.md).

### Tear-off: dùng chính hàm có sẵn làm giá trị

**Tear-off** là việc nhắc tên một hàm, method hoặc constructor **mà không có ngoặc gọi**, để lấy function object của nó:

| Loại | Ví dụ | Ý nghĩa |
|---|---|---|
| Hàm top-level hoặc static | `print`, `int.parse` | Function object trỏ tới hàm đó |
| Instance method | `buffer.write`, `_onResult` | Function object **gắn với receiver** cụ thể (`buffer`, `this`) |
| Constructor (từ Dart 2.15) | `Book.new`, `DateTime.fromMillisecondsSinceEpoch` | Function object tạo object mới |

So với lambda bọc lại (`(x) => print(x)`), tear-off ngắn hơn, và quan trọng hơn: **tear-off của cùng một method trên cùng một object thì bằng nhau** (`==`), còn mỗi lần viết lambda là một function object mới, không bằng lambda nào khác. Các API "đăng ký rồi huỷ" (`addListener`/`removeListener` của `ChangeNotifier` trong Flutter) tìm callback cần huỷ bằng `==`, nên khác biệt này quyết định listener có được gỡ hay không.

#### Ví dụ: màn hình đăng nhập lắng nghe kết quả của command

**Bài toán:** trong `compass_app`, màn hình đăng nhập đăng ký lắng nghe `login` (một `Command`, tức một `ChangeNotifier` bọc thao tác đăng nhập) để chuyển trang khi đăng nhập xong. Khi màn hình bị huỷ phải gỡ listener, nếu không command vẫn giữ màn hình đã đóng (rò bộ nhớ) và tiếp tục gọi vào nó.

**Luồng chạy:**

1. `initState()` đăng ký tear-off `_onResult`, function object gắn với chính state này.
2. `execute()` chạy xong thì duyệt danh sách listener và gọi từng cái.
3. `dispose()` tạo tear-off `_onResult` lần nữa; nó `==` tear-off ở bước 1 nên `remove` tìm thấy và gỡ được.
4. Lần `execute()` sau không còn listener nào. Bản dùng lambda thì bước 3 tạo một lambda mới, `remove` không tìm thấy, listener còn lại.

```mermaid
sequenceDiagram
    participant S as LoginScreenState
    participant C as LoginCommand
    S->>C: (1) addListener(_onResult)
    C->>S: (2) execute xong, gọi _onResult()
    S->>C: (3) removeListener(_onResult), tear-off mới nhưng bằng cái cũ
    Note over C: remove tìm thấy, danh sách rỗng
    C->>C: (4) execute lần nữa, không gọi ai
```

```dart
// login_listener.dart
typedef VoidCallback = void Function();               // cùng định nghĩa với Flutter

class LoginCommand {                                  // thay cho Command1 (một ChangeNotifier) của compass_app
  final _listeners = <VoidCallback>[];
  bool completed = false;

  void addListener(VoidCallback listener) => _listeners.add(listener);
  void removeListener(VoidCallback listener) => _listeners.remove(listener); // remove so bằng ==
  void execute() {
    completed = true;
    for (final listener in _listeners) {              // tương đương notifyListeners()
      listener();
    }
  }
  int get listenerCount => _listeners.length;
}

class LoginScreenState {
  LoginScreenState(this.login);
  final LoginCommand login;

  void initState() => login.addListener(_onResult);    // (1) tear-off: giá trị hàm gắn với this
  void dispose() => login.removeListener(_onResult);   // (3) tear-off mới, nhưng == tear-off ở (1)
  void _onResult() => print('Đăng nhập xong: completed = ${login.completed}');
}

class BuggyLoginScreenState {
  BuggyLoginScreenState(this.login);
  final LoginCommand login;

  void initState() => login.addListener(() => _onResult());    // closure A
  void dispose() => login.removeListener(() => _onResult());   // closure B, khác A
  void _onResult() => print('BuggyLoginScreenState nhận kết quả');
}

void main() {
  final login = LoginCommand();
  final screen = LoginScreenState(login);
  screen.initState();                                 // (1)
  login.execute();                                    // (2) command gọi listener
  screen.dispose();                                   // (3)
  login.execute();                                    // (4) không còn ai nhận
  print('Sau dispose LoginScreenState: ${login.listenerCount} listener');

  final buggy = BuggyLoginScreenState(login);
  buggy.initState();
  buggy.dispose();
  print('Sau dispose BuggyLoginScreenState: ${login.listenerCount} listener'); // vẫn còn 1: rò listener
}
```

Chuyển thể từ `compass_app/app/lib/ui/auth/login/widgets/login_screen.dart` (gọi `widget.viewModel.login.addListener(_onResult)` trong `initState` và `removeListener(_onResult)` trong `dispose`) và `compass_app/app/lib/utils/command.dart`. Bản Dart thuần thay `ChangeNotifier` bằng một danh sách listener tự viết để chạy được bằng `dart run`.

**Kết quả** (`dart run login_listener.dart`):

```text
Đăng nhập xong: completed = true
Sau dispose LoginScreenState: 0 listener
Sau dispose BuggyLoginScreenState: 1 listener
```

Lần `execute()` thứ hai không in gì: listener đã bị gỡ ở bước 3. Nếu thật sự cần lambda (ví dụ phải truyền thêm tham số), lưu lambda vào một field rồi dùng **cùng field đó** cho cả `add` và `remove`.

### Toán tử: bức tranh chung và độ ưu tiên

Phần lớn toán tử của Dart là method trên operand bên trái: `a + b` gọi `a.+(b)`, `a[i]` gọi method `operator []` của `a`, `-a` gọi `a.-()` (unary minus). Vì vậy `int`, `String`, `List` mỗi kiểu tự định nghĩa `+` riêng, và class của bạn cũng làm được (phần operator overloading bên dưới). Một số toán tử thì do ngôn ngữ xử lý trực tiếp và không override được: `&&`, `||`, `!`, `?:`, `??`, `is`, `as`, `..`, và `!=` (luôn là phủ định của `==`).

Độ ưu tiên từ cao xuống thấp, rút gọn từ bảng của dart.dev:

| Mức | Toán tử |
|---|---|
| Postfix | `expr++`, `expr--`, `()`, `[]`, `?[]`, `.`, `?.`, `!` |
| Prefix | `-expr`, `!expr`, `~expr`, `++expr`, `--expr`, `await expr` |
| Nhân | `*`, `/`, `%`, `~/` |
| Cộng | `+`, `-` |
| Shift | `<<`, `>>`, `>>>` |
| Bitwise | `&`, rồi `^`, rồi `|` |
| So sánh và kiểm tra kiểu | `>=`, `>`, `<=`, `<`, `as`, `is`, `is!` |
| Bằng nhau | `==`, `!=` |
| Logic | `&&`, rồi `||` |
| If-null | `??` |
| Điều kiện | `?:` |
| Cascade | `..`, `?..` |
| Gán | `=`, `+=`, `??=` và các dạng gán kép khác |

Hai hệ quả hay gặp:

- Bitwise đứng **trên** so sánh bằng, nên `flags & mask != 0` của Dart được hiểu là `(flags & mask) != 0`. Trong Java/C thì ngược lại.
- `??` đứng **dưới** `+`, nên `count ?? 0 + 1` là `count ?? (0 + 1)` (sai lầm 8 bên dưới). Bản thân toán tử null-aware được học ở [1.2.1 Variables and Types](variables_and_types.md).

### Toán tử số học

```dart
void main() {
  print(7 / 2);            // 3.5: / luôn trả về double
  print(6 / 2);            // 3.0: kể cả khi chia hết
  print(7 ~/ 2);           // 3: chia lấy phần nguyên (cắt về phía 0)
  print(-7 ~/ 2);          // -3
  print(-7 % 3);           // 2: % của Dart luôn không âm
  print((-7).remainder(3)); // -1: giống % của Kotlin/Java
  var unread = 10;
  unread -= 3;             // compound assignment
  unread++;
  print(unread);           // 8
}
```

**Kết quả:**

```text
3.5
3.0
3
-3
2
-1
8
```

| Toán tử | Dart | Kotlin |
|---|---|---|
| `7 / 2` | `3.5` (`double`) | `3` (`Int / Int` là chia nguyên) |
| Chia nguyên | `7 ~/ 2` | `7 / 2` |
| `-7 % 3` | `2` (modulo Euclid, không âm) | `-1` (dấu theo số bị chia) |
| Phần dư theo dấu số bị chia | `(-7).remainder(3)` | `-7 % 3` hoặc `(-7).rem(3)` |

`++`, `--`, `+=` và các dạng gán kép hoạt động như Kotlin. Viết `x += y` là gọi `x = x + y`, nên class chỉ cần định nghĩa `+`.

### So sánh và equality: == và identical

- `==` hỏi "hai object có **tương đương** không", theo định nghĩa của class. Mặc định (kế thừa từ `Object`) là so identity; `String`, `int` override để so theo giá trị.
- `identical(a, b)` hỏi "có phải **cùng một object** không", không override được. Tương đương `===` của Kotlin.
- Trước khi gọi method `==`, ngôn ngữ xử lý null: hai vế cùng null là `true`, một vế null là `false`; chỉ khi cả hai khác null mới gọi `a.==(b)`. Vì vậy method `==` không bao giờ nhận `null`.

```dart
class Book {
  const Book(this.id);
  final int id;
}
void main() {
  final a = Book(7);
  final b = Book(7);
  print(a == b);                          // false: == mặc định của Object so identity
  print(identical(a, a));                 // true
  print('Flutter' == 'Flut' 'ter');       // true: String override == theo nội dung
  print(identical(const Book(7), const Book(7))); // true: hằng const được canonicalize
}
```

**Kết quả:**

```text
false
true
true
true
```

Class thường không có `equals` tự sinh như `data class` của Kotlin: muốn so theo giá trị thì override `operator ==` (phần operator overloading bên dưới; `hashCode` và codegen ở [1.2.5 Classes, Mixins and Sealed Types](classes_mixins_sealed.md)). Equality của record ở [1.2.1](variables_and_types.md); `List` **không** so theo phần tử như Kotlin, xem [1.2.4 Collections and Functional APIs](collections_functional.md).

### Toán tử logic, bitwise và điều kiện

- **Logic**: `&&`, `||`, `!` chỉ nhận `bool` và đánh giá tắt (short-circuit): `user != null && user.isActive` không đọc `isActive` khi `user` null.
- **Bitwise và shift** trên `int`: `&`, `|`, `^`, `~`, `<<`, `>>` (shift có dấu), `>>>` (shift không dấu, từ Dart 2.14). Kotlin dùng infix function `and`, `or`, `xor`, `shl`; Dart dùng ký hiệu như Java.
- **Điều kiện**: `condition ? a : b` là biểu thức, dùng được trong interpolation, trong đối số, sau `=>`. Kotlin không cần toán tử này vì `if` của Kotlin là biểu thức; `if` của Dart là câu lệnh ([1.2.3](control_flow_patterns.md)).

Bitwise ít gặp trong code app, chủ yếu khi đọc cờ từ API hoặc platform, ví dụ bit quyền đọc/ghi/chạy kiểu Unix trong `FileStat.mode` của `dart:io`:

```dart
// file_permissions.dart
const execute = 1 << 0;   // 0b001
const write = 1 << 1;     // 0b010
const read = 1 << 2;      // 0b100

void main() {
  var mode = read | execute;                       // bật hai quyền: r-x
  print(mode);                                     // 5
  print(mode & write != 0);                        // false: & đứng trên !=, đọc là (mode & write) != 0
  mode ^= write;                                   // đảo quyền ghi
  print((mode & write) != 0);                      // true
  print(mode.toRadixString(2));                    // 111
}
```

**Kết quả:**

```text
5
false
true
111
```

Trong code mới, ưu tiên `Set` của enum thay cho bitmask; bitmask chỉ đáng dùng khi định dạng dữ liệu đã quy định sẵn. Dù độ ưu tiên đúng ý, vẫn nên viết ngoặc như dòng `(mode & write) != 0`.

### Cascade: .. và ?..

Cascade `..` thực hiện **một chuỗi thao tác trên cùng một object** (gán field, gọi method) và cả biểu thức **trả về chính object đó**, bỏ qua giá trị trả về của từng thao tác. Gần với `apply { }` của Kotlin, nhưng là cú pháp chứ không phải hàm. `?..` là dạng null-aware: đặt ở thao tác đầu tiên, receiver null thì cả chuỗi bị bỏ qua.

Ví dụ dưới dựng bản tóm tắt chuyến đi (điểm đến và các hoạt động), dữ liệu lấy từ `compass_app`:

```dart
// trip_summary.dart
class TripSummary {
  String? destination;
  final activities = <String>[];
  void addActivity(String name) => activities.add(name);
}

TripSummary? findDraft(String destinationRef) => null;  // giả lập: không có bản nháp

void main() {
  final trip = TripSummary()
    ..destination = 'Alaska'                   // gán field trên cùng object
    ..addActivity('Dog Sledding Experience')   // gọi method, bỏ qua giá trị trả về
    ..addActivity('Wildlife Viewing Cruise');
  print('${trip.destination}: ${trip.activities}');

  final text = StringBuffer()
    ..write('Trip to ')
    ..write(trip.destination)
    ..toString();                   // kết quả toString() bị bỏ, cả biểu thức vẫn là StringBuffer
  print(text.runtimeType);

  final draft = findDraft('alaska');   // kiểu TripSummary?
  draft?..addActivity('Không chạy')    // ?.. : draft null thì bỏ qua cả chuỗi cascade
    ..addActivity('Cũng không chạy');
  print(draft);
}
```

**Kết quả:**

```text
Alaska: [Dog Sledding Experience, Wildlife Viewing Cruise]
StringBuffer
null
```

`..toString()` ở cuối **không** biến `text` thành `String` (sai lầm 6). Muốn lấy chuỗi thì gọi `.toString()` (một dấu chấm) trên kết quả: `(StringBuffer()..write('a')).toString()`.

### Operator overloading

Class định nghĩa toán tử bằng method có tên `operator` + ký hiệu. Các toán tử định nghĩa được: `<`, `>`, `<=`, `>=`, `==`, `+`, `-`, `*`, `/`, `~/`, `%`, `|`, `^`, `&`, `<<`, `>>`, `>>>`, `~`, `[]`, `[]=` và unary minus (`operator -()`). Không định nghĩa được `!=`, `&&`, `||`, `??`, `+=`: chúng được suy ra hoặc do ngôn ngữ xử lý.

Toán tử nhị phân được tra trên **operand bên trái**: `offset * 2` gọi `Offset.*`, còn `2 * offset` gọi `int.*` và là lỗi compile vì `int.*` không nhận `Offset`. Kotlin dùng `operator fun plus` với tên chữ; Dart dùng chính ký hiệu.

#### Ví dụ: kiểu Offset cho vị trí khi kéo thả

**Bài toán:** khi người dùng kéo một phần tử trên màn hình, vị trí mới là vị trí cũ cộng độ dịch chuyển (có thể nhân hệ số), và cần so với giới hạn của vùng chứa. Dùng hai biến `double` rời thì dễ cộng nhầm `dx` với `dy`; một kiểu `Offset` có toán tử riêng giữ code đọc như công thức vector mà vẫn đúng kiểu. Flutter có sẵn kiểu này (`Offset` trong `dart:ui`, với `+`, `-`, `*`, unary `-` và `<`); bản dưới viết lại rút gọn bằng Dart thuần để thấy toán tử được khai báo thế nào.

```dart
// offset.dart
class Offset {
  const Offset(this.dx, this.dy);
  final double dx;
  final double dy;

  Offset operator +(Offset other) => Offset(dx + other.dx, dy + other.dy); // a + b gọi a.+(b)
  Offset operator *(double operand) => Offset(dx * operand, dy * operand); // vế phải là double, không phải Offset
  Offset operator -() => Offset(-dx, -dy);                                 // unary minus: -a
  bool operator <(Offset other) => dx < other.dx && dy < other.dy;

  @override
  bool operator ==(Object other) => other is Offset && other.dx == dx && other.dy == dy;
  @override
  int get hashCode => Object.hash(dx, dy);    // override == thì phải override hashCode
  @override
  String toString() => 'Offset($dx, $dy)';
}

void main() {
  const start = Offset(10, 20);
  const dragDelta = Offset(5, -2);
  var position = start + dragDelta * 2;    // * trước +, như số học thường
  print(position);
  position += -Offset(4, 4);               // += tự có từ +, unary - từ operator -()
  print(position);
  print(position < const Offset(100, 100));
  print(Offset(5, -2) == dragDelta);       // true: so theo giá trị
  print(Offset(5, -2) != dragDelta);       // false: != là !(a == b), không override riêng
  // print(2 * dragDelta);                 // lỗi compile: int.* không nhận Offset
}
```

Chuyển thể từ class `Offset` của `dart:ui` (API docs: `Offset` class trên api.flutter.dev). `Offset` thật còn có `-`, `/`, `~/`, `%`, `&`, `<=`, `>`, `>=` và `toString` in một chữ số thập phân.

**Kết quả** (`dart run offset.dart`):

```text
Offset(20.0, 16.0)
Offset(16.0, 12.0)
true
true
false
```

Literal `10`, `20` được đổi thành `double` vì tham số có kiểu `double` (context type, [1.2.1](variables_and_types.md)). `Object.hash` kết hợp hashCode của nhiều field; quy tắc đầy đủ ở [1.2.5](classes_mixins_sealed.md).

- Toán tử giữ nguyên độ ưu tiên của ngôn ngữ: định nghĩa lại `*` không làm nó đứng sau `+`.
- `operator ==` nhận `Object` (không phải `Object?`, vì null đã được xử lý trước) và phải đi kèm `hashCode` nhất quán (sai lầm 7; quy tắc đầy đủ ở [1.2.5](classes_mixins_sealed.md)).
- Chỉ overload khi ý nghĩa toán tử là hiển nhiên với kiểu đó (tiền, vector, toạ độ, thời lượng). `user + group` là method đội lốt toán tử, nên đặt tên rõ ràng.

## Ví dụ thực tế

### Ghép validator cho form từ các hàm nhỏ

**Bài toán:** form đăng ký có nhiều ô, mỗi ô một bộ luật (bắt buộc, độ dài tối thiểu, phải có chữ số...). Viết một hàm kiểm tra riêng cho mỗi ô thì lặp code; cần các luật nhỏ có tham số, ghép lại được. Đây chính là hình dạng mà Flutter dùng: `TextFormField(validator: ...)` nhận một hàm trả về thông báo lỗi hoặc `null`. Sample `form_app` (`lib/src/validation.dart`) viết validator inline cho từng ô: ô rỗng thì trả `'Please enter an adjective.'`, không phải tính từ thì trả `'Not a valid adjective.'`, hợp lệ thì trả `null`, và ô danh từ lặp lại đúng khuôn đó; ví dụ dưới tách các luật thành hàm nhỏ để dùng lại giữa các ô.

**Luồng chạy:**

1. Các factory `requiredField`, `minLength`, `pattern` trả về closure; mỗi closure capture cấu hình của nó (tên ô, độ dài, regex).
2. `all` nhận danh sách validator và trả về **một** validator mới, capture danh sách đó.
3. Khi kiểm tra, validator ghép chạy lần lượt từng luật theo thứ tự khai báo.
4. Gặp luật đầu tiên trả về lỗi thì dừng, trả lỗi đó.
5. Qua hết các luật thì trả `null`, nghĩa là hợp lệ.

```mermaid
flowchart TD
    A["(1) requiredField, minLength, pattern trả về closure"] --> B["(2) all ghép thành passwordValidator"]
    B --> C["(3) passwordValidator(input): lấy luật tiếp theo"]
    C --> D{"luật trả về lỗi?"}
    D -->|"có"| E["(4) dừng, trả thông báo lỗi"]
    D -->|"không"| F{"còn luật?"}
    F -->|"còn"| C
    F -->|"hết"| G["(5) trả null: hợp lệ"]
```

```dart
// validators.dart
typedef Validator = String? Function(String value); // null = hợp lệ, String = thông báo lỗi

Validator requiredField(String fieldName) =>        // (1) factory trả về closure, capture fieldName
    (value) => value.trim().isEmpty ? '$fieldName không được để trống' : null;

Validator minLength(int length) =>                  // (1) capture length
    (value) => value.length < length ? 'Cần ít nhất $length ký tự' : null;

Validator pattern(RegExp regex, String message) =>  // (1) capture regex và message
    (value) => regex.hasMatch(value) ? null : message;

Validator all(List<Validator> validators) {         // (2) ghép nhiều validator thành một
  return (value) {
    for (final validate in validators) {            // (3) chạy lần lượt theo thứ tự khai báo
      final error = validate(value);
      if (error != null) return error;              // (4) gặp lỗi đầu tiên thì dừng
    }
    return null;                                    // (5) qua hết: hợp lệ
  };
}

final passwordValidator = all([
  requiredField('Mật khẩu'),
  minLength(8),
  pattern(RegExp(r'\d'), 'Cần ít nhất một chữ số'),
]);

void main() {
  for (final input in ['', 'abc', 'matkhaumoi', 'matkhau2026']) {
    print('"$input" -> ${passwordValidator(input) ?? 'hợp lệ'}');
  }
}
```

**Kết quả:**

```text
"" -> Mật khẩu không được để trống
"abc" -> Cần ít nhất 8 ký tự
"matkhaumoi" -> Cần ít nhất một chữ số
"matkhau2026" -> hợp lệ
```

Gắn vào Flutter (code Flutter, không chạy bằng `dart run`): `FormFieldValidator<String>` có kiểu `String? Function(String? value)`, nên bọc một lớp để xử lý `null`:

```dart
// sign_up_form.dart (Flutter)
TextFormField(
  obscureText: true,
  validator: (value) => passwordValidator(value ?? ''),
)
```

### Truyền callback, không gọi callback

`onPressed` của button có kiểu `VoidCallback?` (`void Function()?`). Truyền **tear-off** hoặc lambda; đừng gọi hàm.

```dart
// sign_in_button.dart (Flutter)
FilledButton(
  onPressed: viewModel.login.running ? null : _submit,   // null: button bị vô hiệu hoá
  child: const Text('Đăng nhập'),
)

// Sai: _submit() chạy ngay mỗi lần build, onPressed nhận kết quả void của nó
// onPressed: _submit(),
```

Hàm cần đối số thì bọc lambda, như nút đăng nhập của `compass_app` (`lib/ui/auth/login/widgets/login_screen.dart`) gọi `login.execute` với record email, mật khẩu đọc từ hai ô nhập:

```dart
// login_screen.dart (Flutter), trích từ compass_app
FilledButton(
  onPressed: () {
    widget.viewModel.login.execute((
      _email.value.text,
      _password.value.text,
    ));
  },
  child: Text(AppLocalization.of(context).login),
)
```

Lambda được tạo lại mỗi lần `build`, nhưng ở đây không sao: button chỉ gọi nó, không cần so sánh hay huỷ đăng ký như listener ở trên. `running` là getter của `Command` cho biết thao tác đang chạy.

### Cấu hình object nhiều thuộc tính bằng cascade

API của Flutter có nhiều object cấu hình bằng setter, cascade giữ chúng trong một biểu thức:

```dart
// progress_ring_painter.dart (Flutter)
final ringPaint = Paint()
  ..color = Colors.teal
  ..strokeWidth = 6
  ..style = PaintingStyle.stroke
  ..strokeCap = StrokeCap.round;
```

## Khi nào nên và không nên dùng

| Lựa chọn | Nên dùng khi | Không nên dùng khi |
|---|---|---|
| Positional | Một hai đối số, ý nghĩa hiển nhiên từ tên hàm (`tripNights(startDate, endDate)`) | Cờ `bool`, nhiều đối số cùng kiểu, đối số tuỳ chọn |
| Named + `required` | Đối số bắt buộc nhưng cần đọc được ở chỗ gọi (`query: 'forest'`) | Hàm một tham số rõ nghĩa |
| Named có default | Đối số có giá trị chuẩn mà đa số caller dùng | Default phải tính lúc runtime: dùng nullable rồi `??` trong thân hàm |
| Optional positional `[...]` | Đối số phụ rất ngắn, rõ nghĩa | Từ hai đối số tuỳ chọn trở lên: dùng named |
| Arrow `=>` | Thân hàm là một biểu thức | Cần nhiều câu lệnh, hoặc biểu thức dài khó đọc |
| Closure | Callback cần nhớ cấu hình hoặc trạng thái riêng | Trạng thái phức tạp, nhiều thao tác: dùng class có tên |
| Tear-off | Truyền hàm có sẵn, đặc biệt khi cần huỷ đăng ký sau | Cần cố định thêm đối số: dùng lambda và lưu lại nếu phải huỷ |
| `typedef` | Function type dài hoặc dùng ở nhiều chỗ | Cần một kiểu riêng không gán lẫn được: dùng class hoặc extension type |
| Cascade | Nhiều thao tác lên cùng một object vừa tạo | Cần giá trị trả về của thao tác cuối; chuỗi dài làm mờ luồng dữ liệu |
| Operator overloading | Kiểu giá trị mà toán tử có nghĩa toán học hiển nhiên | Hành vi có tác dụng phụ hoặc ý nghĩa không hiển nhiên |

## Sai lầm thường gặp

**1. Quên `required` cho named parameter quan trọng.**

```dart
void sendOtp({String? phoneNumber}) { /* ... */ }
sendOtp();   // compile được, phoneNumber là null, lỗi chỉ lộ khi chạy
```

Named của Dart mặc định là tuỳ chọn. Đối số mà hàm không thể chạy thiếu thì khai báo `required String phoneNumber`.

**2. Gọi hàm thay vì truyền hàm.** `onPressed: signIn()` chạy hàm ngay lúc build. Hàm trả về `void` thì analyzer báo `use_of_void_result`, nhưng hàm trả về một function hoặc tham số kiểu `dynamic` thì lỗi lọt qua. Viết `onPressed: signIn`.

**3. Huỷ listener bằng một lambda mới.** Hai lambda không bằng nhau nên `remove` không tìm thấy (xem `BuggyLoginScreenState` ở trên). Dùng tear-off cho cả hai lần, hoặc lưu lambda vào field.

**4. Tear-off instance method từ tên class.** `names.map(String.toUpperCase)` là lỗi compile (`Instance member 'toUpperCase' can't be accessed using static access`). Instance method chỉ tear-off được từ một object (`buffer.write`); với từng phần tử thì viết `names.map((name) => name.toUpperCase())`.

**5. Mang thói quen số học của Kotlin sang.**

```dart
final lastPage = totalItems / pageSize;   // double, không phải int: 2.5 trang
final index = (current - 1) % length;     // current = 0: Kotlin ra -1, Dart ra length - 1
```

Chia lấy số trang dùng `~/` (hoặc `(totalItems / pageSize).ceil()`); khi chỉ số âm có ý nghĩa thì cân nhắc rõ `%` hay `remainder`.

**6. Tưởng cascade trả về kết quả của thao tác cuối.** `final s = StringBuffer()..write('a')..toString();` cho `s` là `StringBuffer`: cascade luôn trả về receiver.

**7. Override `==` mà không override `hashCode`.** Hai `Offset(5, -2)` bằng nhau theo `==` nhưng khác `hashCode`, nên `Set<Offset>` giữ cả hai và `Map` không tìm thấy key. Luôn override cả hai, như chính `Offset` của `dart:ui`. Chỉ so sánh theo giá trị cho object bất biến; object có trạng thái thay đổi và có listener như `ChangeNotifier` thì đừng override `==`, vì framework dựa vào phép so `!=` để biết khi nào đổi đăng ký (xem Sai lầm 7 của [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md)).

**8. Đọc sai độ ưu tiên của `??`.** `unreadCount ?? 0 + newMessages` là `unreadCount ?? (0 + newMessages)`: khi `unreadCount` khác null thì số tin mới bị bỏ mất. Viết `(unreadCount ?? 0) + newMessages`.

## Lịch sử phát triển

| Phiên bản | Thay đổi | Vì sao |
|---|---|---|
| Dart 1.0 (11/2013) | Hàm là first-class object, closure, cascade `..`, operator overloading, tham số positional/optional/named | Dart ra đời cho lập trình web, nơi callback và closure là cách làm việc chính |
| Dart 2.12 (03/2021) | Từ khoá `required` thay annotation `@required`; cascade null-aware `?..` | Null safety cần phân biệt "named bắt buộc" với "named nullable"; `@required` chỉ là cảnh báo của analyzer |
| Dart 2.13 | `typedef` dùng được cho mọi kiểu, không chỉ function type | Đặt tên cho kiểu generic và (sau này) record |
| Dart 2.14 | Toán tử `>>>` | Shift không dấu vốn có trong Java và JavaScript; trước đó Dart phải tự mô phỏng bằng mask |
| Dart 2.15 (12/2021) | Constructor tear-off (`Book.new`) | Truyền constructor như hàm mà không bọc lambda |
| Dart 2.17 (05/2022) | Đối số named đặt được ở bất kỳ vị trí nào | Đặt được đối số named lên trước để đối số positional dài (thường là callback) nằm cuối lời gọi |
| Dart 3.0 (05/2023) | Bỏ cú pháp `:` cho default của named parameter, chỉ còn `=` | Thống nhất một cách viết |
| Dart 3.7 | Wildcard `_`: nhiều tham số tên `_` trong cùng hàm | Callback có nhiều tham số không dùng tới không phải đặt `_`, `__` |

## Kết nối hệ thống

- **Tiên quyết:** [1.2.1 Variables and Types](variables_and_types.md): kiểu, null safety và toán tử null-aware (`?.`, `??`, `??=`, `!`), generics dùng cho hàm generic.
- **Liên quan:**
  - [1.1.1 Dart for Kotlin Developers](dart_for_kotlin_devs.md): bảng ánh xạ cú pháp hàm và tham số từ Kotlin.
  - [1.2.3 Control Flow and Patterns](control_flow_patterns.md): vòng lặp, switch expression thay cho `when`, exception.
  - [1.2.4 Collections and Functional APIs](collections_functional.md): `map`, `where`, `fold` nhận chính các function và closure học ở bài này; spread `...`.
  - [1.2.5 Classes, Mixins and Sealed Types](classes_mixins_sealed.md): method, getter/setter, `==`/`hashCode` đầy đủ, constructor dùng tham số named và `this.`.
  - [1.3.1 Futures and Async/Await](../async/futures_async_await.md): hàm `async` và callback bất đồng bộ.
- **Trong Flutter:** `VoidCallback`, `ValueChanged`, `onPressed`, `builder` ở [3.1 Widget System](../../session_03/index.md); `addListener`/`removeListener` của `ChangeNotifier` ở [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md).

## Developer Curiosity Checklist

- Vì sao named parameter của Dart mặc định là tuỳ chọn, và điều đó ảnh hưởng thế nào tới thiết kế API?
- Một closure tạo trong hàm đã return vẫn đọc và sửa được biến local của hàm đó; biến ấy sống ở đâu?
- Vì sao `removeListener(_onChanged)` gỡ được listener còn `removeListener(() => _onChanged())` thì không?
- Vì sao `2 * offset` lỗi còn `offset * 2` thì không?
- Cascade khác gì một chuỗi method trả về `this` (builder pattern), và khi nào sự khác biệt đó gây bug?

## Tham khảo

- [Functions](https://dart.dev/language/functions), dart.dev
- [Operators](https://dart.dev/language/operators), dart.dev
- [Methods: operators](https://dart.dev/language/methods), dart.dev
- [Typedefs](https://dart.dev/language/typedefs), dart.dev
- [Loops: closures trong vòng lặp for](https://dart.dev/language/loops), dart.dev
- [Effective Dart: Design](https://dart.dev/effective-dart/design), dart.dev
- [Language evolution](https://dart.dev/resources/language/evolution), dart.dev
- [num operator %](https://api.dart.dev/dart-core/num/operator_modulo.html), api.dart.dev
- [FormFieldValidator](https://api.flutter.dev/flutter/widgets/FormFieldValidator.html), api.flutter.dev
- [ChangeNotifier.removeListener](https://api.flutter.dev/flutter/foundation/ChangeNotifier/removeListener.html), api.flutter.dev
- [Offset class](https://api.flutter.dev/flutter/dart-ui/Offset-class.html), api.flutter.dev: nguồn của ví dụ operator overloading
- [desktop_photo_search/material/lib/src/unsplash/unsplash.dart](https://github.com/flutter/samples/blob/main/desktop_photo_search/material/lib/src/unsplash/unsplash.dart), flutter/samples: chữ ký `searchPhotos` với tham số named
- [compass_app/app/lib/ui/auth/login/widgets/login_screen.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/auth/login/widgets/login_screen.dart) và [compass_app/app/lib/utils/command.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/utils/command.dart), flutter/samples: tear-off `_onResult` khi đăng ký và huỷ listener, callback `onPressed`
- [compass_app/app/lib/domain/use_cases/booking/booking_share_use_case.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/domain/use_cases/booking/booking_share_use_case.dart), flutter/samples: `typedef ShareFunction`
- [form_app/lib/src/validation.dart](https://github.com/flutter/samples/blob/main/form_app/lib/src/validation.dart), flutter/samples: validator của `TextFormField`
- [navigation_and_routing/lib/src/auth.dart](https://github.com/flutter/samples/blob/main/navigation_and_routing/lib/src/auth.dart), flutter/samples: override `==` cùng `hashCode`
