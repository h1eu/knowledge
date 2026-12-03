---
id: flutter.networking.json_serialization_codegen
title: JSON Serialization and Codegen
summary: JSON serialization là việc chuyển đổi hai chiều giữa văn bản JSON không kiểu và object Dart có kiểu, thực hiện tại biên giữa app và thế giới bên ngoài. Vì Flutter không có reflection lúc runtime, mỗi model phải có code chuyển đổi tường minh, viết tay bằng dart:convert và pattern matching, hoặc sinh trước khi build bằng build_runner với json_serializable và freezed. Bài giải thích code sinh ra trông thế nào, các tuỳ chọn hay dùng, union có fromJson, parse trên isolate, tách API model khỏi domain model, và so sánh với built_value, dart_mappable, kotlinx.serialization, Moshi.
status: published
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 27 phút
tags: [flutter, session-05, networking, json, serialization, dart-convert, json-serializable, freezed, build-runner, codegen, built-value]
prerequisites: [flutter.dart.variables_types, flutter.dart.control_flow_patterns, flutter.dart.classes_mixins_sealed, flutter.async.isolates]
related: [flutter.session04.overview, flutter.dart.dart_for_kotlin_devs, flutter.state.changenotifier_valuenotifier, flutter.state.riverpod, flutter.styling.assets_fonts_images]
learning_outcomes:
  - Giải thích được vì sao Flutter không có thư viện JSON dựa trên reflection như Gson hay Moshi reflect, và code chuyển đổi phải tồn tại tường minh lúc biên dịch.
  - Triển khai được fromJson/toJson viết tay an toàn kiểu bằng dart:convert và pattern matching, báo lỗi rõ ràng khi JSON sai hình dạng.
  - Áp dụng được json_serializable và freezed (build_runner, part, @JsonSerializable, @JsonKey, fieldRename, explicitToJson, converter, generic, union có unionKey) và đọc hiểu được file .g.dart, .freezed.dart sinh ra.
  - Thiết kế được tầng parse ở data layer - tách API model khỏi domain model, bắt lỗi parse vào Result, parse JSON lớn trên isolate.
  - Phân biệt được viết tay, json_serializable, freezed, built_value và dart_mappable theo boilerplate, tính bất biến, union, tốc độ build, và biết trạng thái của Dart macros.
knowledge_gap: >
  Thiếu kiến thức này, developer coi fromJson như hộp đen: server đổi một field từ int sang chuỗi là app văng lỗi TypeError lọt qua
  khối catch on Exception, enum mới phía server làm cả danh sách không hiện, số thập phân bị cắt im lặng thành số nguyên, DateTime giờ địa phương
  gửi lên bị hiểu sai múi giờ. Họ sửa tay file .g.dart rồi mất thay đổi ở lần build sau, dùng chung một class cho API và UI nên mỗi lần backend
  đổi tên field phải sửa cả màn hình, và vẫn chờ macros trong khi dự án đã dừng từ đầu năm 2025.
---

# JSON Serialization and Codegen

## Vấn đề cần giải quyết

Gần như mọi API REST trả JSON. Thứ đến tay app là một chuỗi byte; `dart:convert` biến nó thành `Map<String, dynamic>` và `List<dynamic>` lồng nhau. Từ đó đến một object có kiểu mà ViewModel dùng được là một đoạn đường mà compiler không bảo vệ:

```dart
// Đọc thẳng từ Map: compiler không biết key nào tồn tại, kiểu gì.
final json = jsonDecode(body) as Map<String, dynamic>;
final name = json['nmae'];                 // gõ sai key: null, không ai báo
final likes = json['likes'] + 1;           // dynamic: server trả "12" là lỗi lúc chạy
final createdAt = json['created_at'];      // String, không phải DateTime
showProfile(json);                         // Map đi khắp app, mọi màn hình tự đoán cấu trúc
```

Ba vấn đề lộ ra:

- **Mất an toàn kiểu**: `dynamic` cho phép mọi phép toán và chỉ nổ lúc chạy, thường ở máy người dùng chứ không ở máy dev.
- **Không có nơi kiểm tra tập trung**: nếu `Map` lan vào UI, mỗi chỗ đọc là một chỗ có thể sai; server đổi tên field thì phải tìm khắp code.
- **Boilerplate tăng theo số model**: viết tay `fromJson`/`toJson`, `==`, `hashCode`, `copyWith` cho vài chục model là hàng nghìn dòng dễ sai và phải giữ đồng bộ với field.

Trên Android, Gson hay Moshi (bản reflect) đọc field của class lúc runtime nên bạn chỉ khai báo class. Flutter không có lựa chọn đó. Bài này giải thích Flutter giải bài toán bằng gì, code đó chạy thế nào, và đặt nó ở đâu trong kiến trúc.

## Sau khi học xong

- Giải thích được vì sao Flutter không có thư viện JSON dựa trên reflection như Gson hay Moshi reflect, và code chuyển đổi phải tồn tại tường minh lúc biên dịch.
- Triển khai được fromJson/toJson viết tay an toàn kiểu bằng dart:convert và pattern matching, báo lỗi rõ ràng khi JSON sai hình dạng.
- Áp dụng được json_serializable và freezed (build_runner, part, @JsonSerializable, @JsonKey, fieldRename, explicitToJson, converter, generic, union có unionKey) và đọc hiểu được file .g.dart, .freezed.dart sinh ra.
- Thiết kế được tầng parse ở data layer - tách API model khỏi domain model, bắt lỗi parse vào Result, parse JSON lớn trên isolate.
- Phân biệt được viết tay, json_serializable, freezed, built_value và dart_mappable theo boilerplate, tính bất biến, union, tốc độ build, và biết trạng thái của Dart macros.

## JSON Serialization and Codegen là gì?

**JSON serialization** (tuần tự hoá JSON) là việc chuyển đổi hai chiều giữa văn bản JSON không kiểu và object Dart có kiểu: chiều vào gồm *decode* văn bản thành `Map`/`List` rồi kiểm tra và dựng model (`fromJson`), chiều ra gồm đổi model thành `Map` (`toJson`) rồi *encode* thành văn bản. Vì Flutter không có reflection lúc runtime, code chuyển đổi của mỗi model phải tồn tại tường minh lúc biên dịch: viết tay, hoặc **codegen** (sinh code) trước khi build bằng `build_runner`.

**Mental model: trạm kiểm tra ở biên.** JSON là hàng đi qua biên giới giữa app và server, chưa ai kiểm. `fromJson` là trạm kiểm tra: mọi thứ qua được trạm đều có kiểu đúng; thứ gì sai bị chặn lại ngay tại trạm với một lỗi rõ ràng, không được lọt vào trong. Bên trong app chỉ có model có kiểu. Codegen không đổi mô hình này, nó chỉ là cách xây trạm tự động từ khai báo của model.

```mermaid
flowchart LR
    S["Server<br/>bytes UTF-8"] -->|"utf8.decode + jsonDecode"| M["Map/List<br/>không kiểu"]
    M -->|"fromJson: trạm kiểm tra"| D["Model Dart<br/>có kiểu"]
    D -->|"toJson"| M2["Map/List<br/>kiểu JSON"]
    M2 -->|"jsonEncode + utf8.encode"| S
    D --> R["Repository, ViewModel, UI<br/>chỉ thấy model"]
```

Thuật ngữ trong bài theo trang [JSON and serialization](https://docs.flutter.dev/data-and-backend/serialization/json): *encoding/decoding* là chuyển giữa cấu trúc dữ liệu và chuỗi; *serialization* chỉ cả quá trình.

## Cách hoạt động

### 1. dart:convert: văn bản và Map/List

`dart:convert` có hai hàm cấp cao: `jsonDecode(String)` trả `dynamic`, và `jsonEncode(Object?)` trả `String`. Hai điều cần biết về kiểu:

- **Kết quả decode chỉ gồm sáu loại**: `Map<String, dynamic>`, `List<dynamic>`, `String`, `num` (`int` hoặc `double`), `bool`, `null`. Trên native, `1` thành `int` còn `1.0` thành `double`; trên web biên dịch sang JavaScript, cả hai là number của JavaScript nên `1.0 is int` là `true`. Đừng dựa vào việc server viết `1` hay `1.0`.
- **Encode chỉ hiểu đúng sáu loại đó**. Gặp object khác, `jsonEncode` gọi method `toJson()` của nó nếu có; không có thì ném `JsonUnsupportedObjectError`. Tham số `toEncodable` cho phép tự đổi kiểu lạ.

Ở mức byte, response HTTP là UTF-8. `json.fuse(utf8)` tạo một codec decode thẳng từ `List<int>` mà không tạo chuỗi trung gian lớn; client Unsplash của sample `desktop_photo_search` dùng đúng cách này với `response.bodyBytes`. Với `package:http` bạn cũng có `response.body` đã decode sẵn (chi tiết ở [5.1.1 REST APIs with http and Dio](http_rest_dio.md)).

#### Ví dụ: lưu cấu hình hành trình có ngày đi

**Bài toán:** cấu hình hành trình (châu lục, ngày đi, ngày về, số khách) cần ghi ra chuỗi JSON để gửi lên server. `DateTime` không thuộc sáu kiểu JSON, nên `jsonEncode` không biết ghi nó thế nào.

```dart
// itinerary_encode.dart
import 'dart:convert';

void main() {
  final config = {'continent': 'Europe', 'startDate': DateTime.utc(2026, 11, 29), 'guests': 2};

  try {
    jsonEncode(config);                          // DateTime không có toJson()
  } on JsonUnsupportedObjectError catch (e) {
    print(e);
  }

  final text = jsonEncode(
    config,
    toEncodable: (value) => value is DateTime
        ? value.toIso8601String()                // tự đổi kiểu lạ thành String
        : throw UnsupportedError('Không encode được $value'),
  );
  print(text);
}
```

**Kết quả:**

```text
Converting object to an encodable object failed: Instance of 'DateTime'
{"continent":"Europe","startDate":"2026-11-29T00:00:00.000Z","guests":2}
```

`toEncodable` giải được một chỗ, nhưng nếu mỗi chỗ gọi API phải nhớ cách đổi `DateTime`, quy ước sẽ lệch nhau. Đó là lý do mỗi model nên tự biết cách đổi mình thành JSON (`toJson`) và dựng mình từ JSON (`fromJson`).

### 2. fromJson/toJson viết tay an toàn kiểu

Cách viết tay của docs.flutter.dev dùng `as`: `name = json['name'] as String`. Cách đó gọn nhưng lỗi chỉ là `TypeError` chung chung kiểu "type 'Null' is not a subtype of type 'String'", không nói key nào. Từ Dart 3, **map pattern** trong `switch` kiểm tra hình dạng và kiểu của nhiều key một lúc, và chỉ bind biến khi tất cả đều khớp ([1.2.3 Control Flow and Patterns](../../session_01/dart/control_flow_patterns.md) giải thích cơ chế; cách nhận `jsonDecode` vào `Object?` thay vì `dynamic` ở [1.2.1 Variables and Types](../../session_01/dart/variables_and_types.md)).

Ba quy tắc khi viết tay:

- **Kiểm tra cả phần tử của collection.** Pattern `'tags': List<Object?> tags` chỉ biết đó là list; phần tử phải kiểm từng cái. `as List<String>` không dùng được vì list từ `jsonDecode` có kiểu runtime `List<dynamic>`.
- **Ném lỗi có ngữ cảnh.** `FormatException` kèm hình dạng nhận được giúp debug ngay từ log; quan trọng hơn, `FormatException` là `Exception`, nên tầng repository bắt được bằng `on Exception` (mục 7 và Sai lầm 1 giải thích vì sao điều này quan trọng).
- **`toJson` chỉ trả kiểu JSON hiểu được.** `DateTime` thành chuỗi ISO 8601, enum thành `name`, object lồng nhau thành `Map`.

#### Ví dụ: Destination viết tay bằng map pattern

**Bài toán:** endpoint `GET /destination` của server compass_app trả danh sách điểm đến (`ref`, `name`, `country`, `continent`, `tags`, `imageUrl`…). Trước khi có codegen, cần một `Destination.fromJson` viết tay mà JSON sai hình dạng thì báo lỗi rõ.

**Luồng chạy:**

1. Nhận kết quả `jsonDecode` dưới dạng `Object?`, chưa giả định gì.
2. Case đầu khớp khi đó là map có đủ các key với đúng kiểu; key thừa (`knownFor`) không cản việc khớp.
3. Trong nhánh khớp, duyệt `tags` và kiểm từng phần tử là `String`.
4. Mọi hình dạng khác rơi vào wildcard và ném `FormatException` kèm dữ liệu nhận được.
5. `toJson` dựng lại map chỉ gồm kiểu JSON.

```mermaid
flowchart TD
    A["(1) Object? json"] --> B{"(2) Map có đủ key<br/>đúng kiểu?"}
    B -->|có| C{"(3) Mọi phần tử tags<br/>là String?"}
    C -->|có| OK["Destination"]
    C -->|không| E1["FormatException: tag sai kiểu"]
    B -->|không| E2["(4) FormatException: sai hình dạng"]
    OK --> T["(5) toJson: Map kiểu JSON"]
```

**Code:**

```dart
// destination.dart (viết tay)
class Destination {
  const Destination({
    required this.ref,
    required this.name,
    required this.country,
    required this.continent,
    required this.tags,
    required this.imageUrl,
  });

  final String ref;
  final String name;
  final String country;
  final String continent;
  final List<String> tags;
  final String imageUrl;

  factory Destination.fromJson(Object? json) {        // (1) chưa giả định hình dạng
    return switch (json) {
      // (2) khớp đúng hình dạng và kiểu từng key
      {
        'ref': String ref,
        'name': String name,
        'country': String country,
        'continent': String continent,
        'tags': List<Object?> tags,
        'imageUrl': String imageUrl,
      } =>
        Destination(
          ref: ref,
          name: name,
          country: country,
          continent: continent,
          // (3) kiểm từng phần tử của list
          tags: [
            for (final tag in tags)
              if (tag is String) tag else throw FormatException('tag không phải String: $tag'),
          ],
          imageUrl: imageUrl,
        ),
      // (4) mọi hình dạng khác: lỗi có thông điệp rõ ràng
      _ => throw FormatException('Destination JSON sai hình dạng: $json'),
    };
  }

  // (5) chiều ngược lại: chỉ dùng kiểu JSON hiểu được
  Map<String, Object?> toJson() => {
        'ref': ref,
        'name': name,
        'country': country,
        'continent': continent,
        'tags': tags,
        'imageUrl': imageUrl,
      };
}
```

Chuyển thể từ `compass_app/app/lib/domain/models/destination/destination.dart` (sample dùng freezed; bản viết tay và map pattern là phần thêm, bỏ field `knownFor` cho gọn).

**Kết quả:** với JSON đúng của Alaska, `jsonEncode(destination)` cho lại `{"ref":"alaska","name":"Alaska",...,"tags":["Mountain","Wildlife watching"],...}` (`jsonEncode` tự gọi `toJson()`). Với `{"ref":"alaska","name":null}`, lỗi là `FormatException: Destination JSON sai hình dạng: {ref: alaska, name: null}`.

Viết tay đủ tốt cho vài model. Khi có hàng chục model, mỗi model thêm `==`, `hashCode`, `copyWith`, chi phí giữ chúng đồng bộ với field mới là lúc codegen đáng giá.

### 3. build_runner: sinh code trước khi build

Flutter không có thư viện kiểu Gson vì cần **reflection** (đọc cấu trúc class lúc runtime), mà reflection (`dart:mirrors`) bị tắt trong Flutter. Lý do chính là **tree shaking** (loại bỏ code không dùng khỏi bản release): nếu code nào cũng có thể được gọi qua reflection, compiler AOT không chứng minh được phần nào vô dụng để bỏ, app phình to. Docs.flutter.dev nói rõ: không có tương đương GSON/Jackson/Moshi; thay vào đó là thư viện sinh code cho bạn.

`build_runner` (publisher `tools.dart.dev`, bản 2.17.1 ngày 2026-10-14) là công cụ chạy các **builder** (bộ sinh code). Mỗi builder đọc file nguồn qua analyzer, tìm annotation, và ghi ra file mới cạnh file nguồn. File sinh ra gắn vào file gốc bằng cặp `part`/`part of`: hai file là **một library**, nên code sinh ra thấy được member private (`_$PhotoFromJson`, `_LoginResponse`) và ngược lại.

**Luồng chạy của một lần build:**

1. Bạn chạy `dart run build_runner build` (hoặc `watch` để build lại mỗi khi lưu file).
2. `build_runner` tìm các builder được khai báo trong dev_dependencies (`freezed`, `json_serializable`) và biên dịch chúng (từ 2.10 có thể biên dịch AOT để chạy nhanh hơn).
3. Builder `freezed` đọc class có `@freezed`, ghi `*.freezed.dart`.
4. Builder `json_serializable` đọc class có `@JsonSerializable`, kể cả class mà freezed vừa sinh, và đóng góp phần code của nó vào một "shared part".
5. `source_gen:combining_builder` gộp mọi shared part của một file thành `*.g.dart`.
6. Compiler Flutter build app từ file nguồn và file sinh ra như code bình thường; lúc runtime không còn bước nào đặc biệt.

```mermaid
flowchart LR
    A["(1) dart run build_runner build"] --> B["(2) Biên dịch builder<br/>trong dev_dependencies"]
    B --> C["(3) freezed<br/>→ user.freezed.dart"]
    C --> D["(4) json_serializable<br/>→ shared part"]
    D --> E["(5) combining_builder<br/>→ user.g.dart"]
    E --> F["(6) flutter build<br/>code thường, không reflection"]
```

Log thật của một lần build cho thấy thứ tự này: `freezed on 6 inputs: 3 output`, rồi `json_serializable on 12 inputs` (đầu vào gồm cả file `.freezed.dart` vừa sinh), rồi `source_gen:combining_builder`.

Lệnh và cấu hình hay dùng:

```bash
dart run build_runner build                 # build một lần
dart run build_runner watch                 # build lại mỗi khi file nguồn đổi
dart run build_runner build --delete-conflicting-outputs   # xoá output xung đột, docs.flutter.dev dùng lệnh này
dart run build_runner build --only-check    # từ 2.16: không ghi gì, báo lỗi nếu file sinh ra đã cũ (dùng cho CI)
```

```yaml
# build.yaml ở gốc package: tuỳ chọn áp cho cả project
targets:
  $default:
    builders:
      json_serializable:
        generate_for:
          - lib/data/**/*.dart          # chỉ chạy cho thư mục model, build nhanh hơn
        options:
          explicit_to_json: true
          field_rename: snake
```

Có nên commit file sinh ra? `build_runner` để bạn tự chọn. compass_app commit cả `.g.dart` và `.freezed.dart`: người clone build được ngay, review thấy được code sinh ra thay đổi gì. Nếu commit, thêm `--only-check` vào CI để bắt trường hợp quên chạy lại build. Thư mục `.dart_tool/build` thì luôn bỏ qua.

### 4. json_serializable: trạm kiểm tra sinh tự động

`json_serializable` (publisher `google.dev`, bản 6.15.2 ngày 2026-10-20) đi cùng `json_annotation` (annotation, là dependency thường) và chỉ sinh hai hàm: `_$XFromJson` và `_$XToJson`. Model tự khai báo factory và method gọi tới chúng:

```yaml
# pubspec.yaml
dependencies:
  json_annotation: ^4.12.0
dev_dependencies:
  build_runner: ^2.17.1
  json_serializable: ^6.15.2
```

Đọc file `.g.dart` là cách nhanh nhất để hiểu thư viện làm gì. Đây là `Activity` của compass_app (rút gọn):

```dart
// activity.g.dart (sinh ra, rút gọn)
_Activity _$ActivityFromJson(Map<String, dynamic> json) => _Activity(
  name: json['name'] as String,                                  // cast thẳng, null là TypeError
  duration: (json['duration'] as num).toInt(),                   // nhận cả int lẫn double
  timeOfDay: $enumDecode(_$TimeOfDayEnumMap, json['timeOfDay']), // tra bảng, giá trị lạ là ArgumentError
  familyFriendly: json['familyFriendly'] as bool,
  imageUrl: json['imageUrl'] as String,
);

const _$TimeOfDayEnumMap = {
  TimeOfDay.any: 'any',
  TimeOfDay.morning: 'morning',
  // ...
};
```

Code sinh ra là đúng thứ bạn viết tay theo kiểu `as`: không reflection, không magic. Từ đó suy ra hành vi mặc định:

- **Key thừa bị bỏ qua**, key thiếu ở field non-null là `TypeError` (`null as String`). Field nullable (`String?`) nhận được cả key thiếu.
- **Số**: field `int` đi qua `(x as num).toInt()`, nên `35.7` thành `35` **không báo lỗi**; field `double` đi qua `.toDouble()`.
- **`DateTime`** đọc bằng `DateTime.parse`, ghi bằng `toIso8601String()`.
- **Enum** đọc qua bảng tra; giá trị server mới thêm mà app chưa biết ném `ArgumentError`.
- **Object lồng nhau**: `fromJson` gọi `Inner.fromJson(...)`; còn `toJson` mặc định **đặt nguyên object** vào map, chỉ khi `explicitToJson: true` mới gọi `inner.toJson()`.

Tuỳ chọn hay dùng (đặt trên class bằng `@JsonSerializable(...)`, trên field bằng `@JsonKey(...)`, hoặc toàn project trong `build.yaml`):

| Tuỳ chọn | Tác dụng |
|---|---|
| `fieldRename: FieldRename.snake` | `likedByUser` ↔ `liked_by_user` cho mọi field, thay cho `@JsonKey(name:)` từng field |
| `@JsonKey(name: 'temp')` | Đổi tên một field |
| `@JsonKey(defaultValue: ...)`, hoặc giá trị mặc định của tham số constructor | Dùng khi key thiếu hoặc `null` |
| `@JsonKey(includeFromJson: false, includeToJson: false)` | Bỏ qua field (`ignore: true` cũ đã deprecated) |
| `@JsonKey(unknownEnumValue: ...)` | Giá trị enum lạ thành một giá trị dự phòng thay vì ném lỗi |
| `@JsonValue('clear-day')` trên hằng enum | Giá trị JSON khác tên hằng |
| `@JsonKey(readValue: ...)` | Tự lấy giá trị từ map (vd đọc từ key lồng nhau) |
| `JsonConverter<T, S>` | Đổi kiểu mà JSON không có sẵn (epoch giây ↔ `DateTime`, `Color`, `Duration`) |
| `explicitToJson: true` | `toJson` gọi `toJson()` của object lồng nhau |
| `genericArgumentFactories: true` | Class generic `Page<T>` nhận hàm đổi `T` từ ngoài |
| `checked: true` | Bọc lỗi thành `CheckedFromJsonException` có tên class và key lỗi |
| `disallowUnrecognizedKeys: true` | Key lạ là lỗi (mặc định bỏ qua) |
| `@JsonKey(explicitJsonNullWhenNonNullField: true)` | Từ 6.14: phân biệt "không gửi key" với "gửi `null`" cho request PATCH |

#### Ví dụ: kết quả tìm ảnh Unsplash có phân trang

**Bài toán:** `GET /search/photos` của Unsplash trả `total`, `total_pages` và `results` là danh sách ảnh; key viết snake_case, `created_at` có offset múi giờ, `urls` là object lồng nhau. App cần `SearchPage<Photo>` dùng lại được cho các endpoint phân trang khác (`SearchPage<Collection>`…).

```dart
// photo.dart
import 'package:json_annotation/json_annotation.dart';

part 'photo.g.dart';

@JsonSerializable(fieldRename: FieldRename.snake)   // created_at, liked_by_user...
class Photo {
  Photo({
    required this.id,
    this.createdAt,
    this.width,
    this.height,
    this.description,
    this.likedByUser = false,                         // key thiếu hoặc null: false
    required this.urls,
  });

  final String id;
  final DateTime? createdAt;
  final int? width;
  final int? height;
  final String? description;
  final bool likedByUser;
  final PhotoUrls urls;                               // object lồng nhau, cũng có @JsonSerializable

  factory Photo.fromJson(Map<String, Object?> json) => _$PhotoFromJson(json);
  Map<String, Object?> toJson() => _$PhotoToJson(this);
}

@JsonSerializable()
class PhotoUrls {
  PhotoUrls({required this.small, required this.regular, required this.full});

  final String small;
  final String regular;
  final String full;

  factory PhotoUrls.fromJson(Map<String, Object?> json) => _$PhotoUrlsFromJson(json);
  Map<String, Object?> toJson() => _$PhotoUrlsToJson(this);
}

@JsonSerializable(genericArgumentFactories: true, fieldRename: FieldRename.snake)
class SearchPage<T> {
  SearchPage({required this.total, required this.totalPages, required this.results});

  final int total;
  final int totalPages;
  final List<T> results;

  // Người gọi đưa vào cách đổi từng phần tử T
  factory SearchPage.fromJson(Map<String, Object?> json, T Function(Object? json) fromJsonT) =>
      _$SearchPageFromJson(json, fromJsonT);

  Map<String, Object?> toJson(Object? Function(T value) toJsonT) => _$SearchPageToJson(this, toJsonT);
}
```

```dart
// Gọi ở data layer
final page = SearchPage<Photo>.fromJson(
  jsonDecode(body) as Map<String, Object?>,
  (item) => Photo.fromJson(item as Map<String, Object?>),
);
```

Phần sinh ra đáng chú ý:

```dart
// photo.g.dart (sinh ra, trích)
Photo _$PhotoFromJson(Map<String, dynamic> json) => Photo(
  id: json['id'] as String,
  createdAt: json['created_at'] == null ? null : DateTime.parse(json['created_at'] as String),
  likedByUser: json['liked_by_user'] as bool? ?? false,
  urls: PhotoUrls.fromJson(json['urls'] as Map<String, dynamic>),
  // ...
);

Map<String, dynamic> _$PhotoToJson(Photo instance) => <String, dynamic>{
  'created_at': instance.createdAt?.toIso8601String(),
  'urls': instance.urls,                               // không có explicitToJson: vẫn là object PhotoUrls
  // ...
};

SearchPage<T> _$SearchPageFromJson<T>(Map<String, dynamic> json, T Function(Object? json) fromJsonT) =>
    SearchPage<T>(
      total: (json['total'] as num).toInt(),
      totalPages: (json['total_pages'] as num).toInt(),
      results: (json['results'] as List<dynamic>).map(fromJsonT).toList(),
    );
```

Chuyển thể từ `desktop_photo_search/material/lib/src/unsplash/photo.dart`, `urls.dart` và `search_photos_response.dart` (sample dùng built_value; bản json_serializable và `SearchPage<T>` generic là phần thêm, chỉ giữ một phần field).

**Kết quả:** với `"created_at":"2014-11-18T14:35:36-05:00"`, `photo.createdAt` là `2014-11-18 19:35:36.000Z` (`DateTime.parse` đổi về UTC khi chuỗi có offset). `photo.toJson()['urls']` có kiểu `PhotoUrls`: `jsonEncode(photo)` vẫn ra JSON đúng vì `jsonEncode` tự gọi `toJson()` lồng nhau, nhưng nếu đưa map đó cho thứ không biết gọi `toJson()` (lưu vào database dạng map, so sánh map trong test) thì nhận một object lạ. Cần map thuần thì bật `explicitToJson: true`.

#### Ví dụ: dự báo thời tiết theo giờ với converter và enum lạ

**Bài toán:** một API thời tiết trả thời điểm dạng epoch giây, nhiệt độ ở key `temp` (có lúc `21`, có lúc `21.5`) và `condition` là chuỗi như `clear-day`, `rain`. Server có thể thêm giá trị mới (`fog`) trước khi app cập nhật; một giá trị lạ không được làm hỏng cả danh sách dự báo.

```dart
// forecast.dart
import 'package:json_annotation/json_annotation.dart';

part 'forecast.g.dart';

enum WeatherCondition {
  @JsonValue('clear-day')
  clearDay,
  @JsonValue('rain')
  rain,
  @JsonValue('snow')
  snow,
  unknown,                                  // dự phòng cho giá trị server mới thêm
}

class EpochSecondsConverter implements JsonConverter<DateTime, int> {
  const EpochSecondsConverter();

  @override
  DateTime fromJson(int json) => DateTime.fromMillisecondsSinceEpoch(json * 1000, isUtc: true);

  @override
  int toJson(DateTime object) => object.toUtc().millisecondsSinceEpoch ~/ 1000;
}

@JsonSerializable(fieldRename: FieldRename.snake)
class HourlyForecast {
  HourlyForecast({
    required this.time,
    required this.temperatureC,
    required this.condition,
    this.precipitationProbability = 0,
  });

  @EpochSecondsConverter()
  final DateTime time;

  @JsonKey(name: 'temp')
  final double temperatureC;                // double: nhận cả 21 lẫn 21.5

  @JsonKey(unknownEnumValue: WeatherCondition.unknown)
  final WeatherCondition condition;

  final int precipitationProbability;

  factory HourlyForecast.fromJson(Map<String, Object?> json) => _$HourlyForecastFromJson(json);
  Map<String, Object?> toJson() => _$HourlyForecastToJson(this);
}
```

**Kết quả:** với `{"time":1795000000,"temp":21,"condition":"fog","precipitation_probability":35.7}`:

```text
2026-11-18 11:06:40.000Z 21.0 WeatherCondition.unknown 35
```

`fog` thành `unknown` thay vì `ArgumentError`. Nhưng `35.7` thành `35` mà không ai báo: nếu số đó có thể là số thập phân, khai báo `double`. `unknownEnumValue` chỉ xử lý giá trị lạ; key `condition` bị thiếu hoặc `null` trên field non-null vẫn là `ArgumentError` ("A value must be provided").

### 5. freezed: data class bất biến và union

`json_serializable` chỉ lo phần JSON. Model trong app còn cần **value equality** (hai object cùng giá trị thì `==`), `hashCode`, `toString`, `copyWith` (tạo bản sao đổi vài field), và thường cần **union** (một kiểu có nhiều dạng loại trừ nhau, như sealed class). Viết tay các thứ đó là nội dung của [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md); `freezed` (publisher `dash-overflow.net`, bản 4.0.3 ngày 2026-10-17, annotation `freezed_annotation` 3.1.0) sinh chúng, và khi class có `fromJson` thì tự gọi `json_serializable`.

Đây là model đăng nhập của compass_app:

```dart
// login_response.dart (compass_app)
import 'package:freezed_annotation/freezed_annotation.dart';

part 'login_response.freezed.dart';
part 'login_response.g.dart';

@freezed
abstract class LoginResponse with _$LoginResponse {
  const factory LoginResponse({
    required String token,
    required String userId,
  }) = _LoginResponse;

  factory LoginResponse.fromJson(Map<String, Object?> json) => _$LoginResponseFromJson(json);
}
```

Mở `login_response.freezed.dart` để thấy freezed thật sự sinh gì:

- **Mixin `_$LoginResponse`**: khai báo getter `token`, `userId`, `toJson()`, `copyWith`, và cài `==` (so `runtimeType` và từng field), `hashCode` (`Object.hash(runtimeType, token, userId)`), `toString` (`LoginResponse(token: ..., userId: ...)`).
- **Class `_LoginResponse implements LoginResponse`**: class thật chứa field `final`, có `@JsonSerializable()` đặt sẵn. Vì annotation nằm trên class sinh ra, `json_serializable` chạy sau sẽ sinh `_$LoginResponseFromJson` trả về `_LoginResponse`. Đây là cách hai builder phối hợp.
- **`copyWith`** là một object có method `call`. Tham số mặc định là sentinel: field non-null dùng `null` (vì `null` không thể là giá trị hợp lệ), field nullable dùng hằng `freezed`. Nhờ vậy `profile.copyWith(bio: null)` đặt `bio` về `null` được, điều mà `copyWith` viết tay kiểu `bio ?? this.bio` không làm được.

```dart
// Kết quả chạy với một model freezed khác: UserProfile(name, String? bio, @Default([]) interests)
const profile = UserProfile(name: 'Lan', bio: 'Thích leo núi');
print(profile.copyWith(bio: null));        // UserProfile(name: Lan, bio: null, interests: [])
print(profile == const UserProfile(name: 'Lan', bio: 'Thích leo núi'));   // true
UserProfile.fromJson({'name': 'Lan', 'interests': ['hiking']}).interests.add('x');  // UnsupportedError
```

Dòng cuối: mặc định (`makeCollectionsUnmodifiable: true`) freezed bọc `List`/`Map`/`Set` thành view không sửa được, để "bất biến" đúng nghĩa cả với collection.

Ba thay đổi version cần biết khi đọc code freezed:

- **freezed 3.0 (2025-02-25)**: class phải là `abstract` hoặc `sealed` (vì thế compass viết `abstract class LoginResponse`); bỏ `when`/`map` vì Dart đã có pattern matching (3.1 thêm lại cho code cũ); thêm "mixed mode" cho phép viết class thường có constructor thật thay vì cú pháp `factory ... = _X`.
- **Dart 3.13 (2026-08-12)** có **primary constructors** (khai báo field ngay trên header class) và cấm `final`/`var` trên tham số không khai báo field.
- **freezed 4.0 (2026-08-22)** hỗ trợ primary constructors và, theo breaking change của Dart 3.13, không còn nhận `final` trong tham số constructor (hệ quả ghi trong CHANGELOG: `@unfreezed` không còn khai báo được field bất biến). freezed 4 yêu cầu SDK `>=3.13.0`; annotation vẫn là `freezed_annotation` 3.1.0 (freezed 4.0.3 ghim đúng bản này), nên pubspec là `freezed_annotation: ^3.1.0` cùng `freezed: ^4.0.3`. Cú pháp `factory ... = _X` vẫn chạy; compass_app khai báo `freezed: '>=3.0.0 <5.0.0'` và giữ cú pháp đó.

```dart
// freezed 4 + Dart 3.13: primary constructor (theo README của freezed)
@freezed
class Person({
  required final String firstName,
  required final String lastName,
}) with _$Person;
```

#### Ví dụ: danh sách thông báo nhiều loại từ một endpoint

**Bài toán:** `GET /notifications` trả một mảng, mỗi phần tử có key `type` quyết định hình dạng: `new_follower` có `followerName`, `photo_liked` có `photoId` và `likeCount`. Server sẽ thêm loại mới (`comment_reply`) trong lúc app cũ vẫn chạy; loại lạ phải hiện dòng "Cập nhật app để xem" chứ không làm hỏng cả danh sách.

**Luồng chạy:**

1. Model là sealed union, mỗi factory constructor là một loại; `unionKey: 'type'` chọn key phân loại, `unionValueCase: FreezedUnionCase.snake` đổi tên constructor `newFollower` thành giá trị `new_follower`.
2. `AppNotification.fromJson` sinh ra là một `switch` trên `json['type']`.
3. Giá trị khớp thì gọi `fromJson` của đúng subclass.
4. Giá trị lạ đi vào `fallbackUnion: 'unsupported'` thay vì ném lỗi; `type` gốc vẫn được giữ trong field `$type`.
5. UI dùng `switch` trên sealed class; compiler bắt buộc xử lý mọi subclass (exhaustiveness, xem 1.2.3).

```mermaid
flowchart TD
    A["(2) json['type']"] --> B{"(3) Giá trị nào?"}
    B -->|"new_follower"| C["NewFollower.fromJson"]
    B -->|"photo_liked"| D["PhotoLiked.fromJson"]
    B -->|"giá trị lạ"| E["(4) UnsupportedNotification.fromJson"]
    C --> F["(5) switch trên sealed class<br/>ở UI"]
    D --> F
    E --> F
```

**Code:**

```dart
// app_notification.dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'app_notification.freezed.dart';
part 'app_notification.g.dart';

// (1) union phân loại theo key 'type', giá trị viết snake_case
@Freezed(unionKey: 'type', unionValueCase: FreezedUnionCase.snake, fallbackUnion: 'unsupported')
sealed class AppNotification with _$AppNotification {
  const factory AppNotification.newFollower({
    required String id,
    required DateTime createdAt,
    required String followerName,
  }) = NewFollower;

  const factory AppNotification.photoLiked({
    required String id,
    required DateTime createdAt,
    required String photoId,
    required int likeCount,
  }) = PhotoLiked;

  // (4) loại app chưa biết
  const factory AppNotification.unsupported({
    required String id,
    required DateTime createdAt,
  }) = UnsupportedNotification;

  factory AppNotification.fromJson(Map<String, Object?> json) => _$AppNotificationFromJson(json);
}
```

```dart
// app_notification.freezed.dart (sinh ra, trích)
AppNotification _$AppNotificationFromJson(Map<String, dynamic> json) {
  switch (json['type']) {                              // (2)
    case 'new_follower':
      return NewFollower.fromJson(json);               // (3)
    case 'photo_liked':
      return PhotoLiked.fromJson(json);
    default:
      return UnsupportedNotification.fromJson(json);   // (4)
  }
}
```

```dart
// notification_tile.dart: (5) đọc field riêng bằng pattern matching
String notificationText(AppNotification notification) => switch (notification) {
      NewFollower(:final followerName) => '$followerName đã theo dõi bạn',
      PhotoLiked(:final likeCount) => 'Ảnh của bạn có $likeCount lượt thích',
      UnsupportedNotification() => 'Cập nhật app để xem thông báo này',
    };
```

Union, `unionKey`, `unionValueCase`, `fallbackUnion` theo README và `freezed_annotation`; bài toán thông báo là phần thêm.

**Kết quả:**

```text
Minh đã theo dõi bạn | {"id":"n1","createdAt":"2026-11-28T09:00:00.000Z","followerName":"Minh","type":"new_follower"}
Ảnh của bạn có 12 lượt thích | {...,"photoId":"eOLpJytrbsQ","likeCount":12,"type":"photo_liked"}
Cập nhật app để xem thông báo này | {"id":"n3","createdAt":"2026-11-28T11:00:00.000Z","type":"comment_reply"}
```

Không có `fallbackUnion`, phần tử `comment_reply` ném lỗi và nếu parse cả mảng trong một lệnh `map`, cả danh sách hỏng. Khi JSON không có key phân loại mà phải đoán theo field có mặt, README của freezed hướng dẫn viết một `JsonConverter` tự chọn subclass.

### 6. Parse JSON lớn ngoài UI isolate

`jsonDecode` và `fromJson` là code Dart đồng bộ, chạy trên isolate đang gọi. Với vài KB thì không đáng kể; với response vài MB, chúng chiếm UI isolate đủ lâu để mất frame. Cách xử lý là đưa **cả decode lẫn fromJson** sang isolate khác bằng `Isolate.run` (hoặc `compute` nếu app chạy cả web). Cơ chế, chi phí copy kết quả về và số đo nằm ở [1.3.3 Isolates](../../session_01/async/isolates.md); ví dụ đọc file `activities.json` 2 MB của compass_app trên isolate nằm ở [3.2.2 Assets, Fonts and Images](../../session_03/styling/assets_fonts_images.md). Ở đây chỉ cần hai lưu ý riêng cho codegen:

```dart
// photo_repository.dart: closure chỉ bắt biến cục bộ `body`
Future<SearchPage<Photo>> _parseSearchPage(String body) => Isolate.run(
      () => SearchPage<Photo>.fromJson(
        jsonDecode(body) as Map<String, Object?>,
        (item) => Photo.fromJson(item as Map<String, Object?>),
      ),
    );
```

- Hàm `_$XFromJson` sinh ra là hàm top-level, không phụ thuộc state nào, nên gọi trong isolate khác không vướng gì. Bẫy nằm ở closure của bạn: gọi `Isolate.run` trong một method và đọc field của `this` sẽ kéo cả object sang isolate (1.3.3, Sai lầm 1).
- Object freezed và json_serializable gửi về main isolate được vì chỉ gồm field thường; chi phí là copy cả cây object, nên chỉ đáng khi response đủ lớn.

### 7. Lỗi parse và vị trí của model trong kiến trúc

Hai quyết định thiết kế làm tầng parse bền trong app thật.

**Thứ nhất: lỗi parse phải thành `Result.error`, không thành crash.** Code sinh ra không `checked` ném `TypeError` hoặc `ArgumentError` khi JSON sai. Cả hai là `Error`, **không phải** `Exception`: khối `on Exception catch` mà repository hay dùng không bắt chúng. Có hai cách:

- Bật `checked: true` (trong `@JsonSerializable` trên class, trên factory constructor nếu dùng freezed, hoặc trong `build.yaml`): lỗi được bọc thành `CheckedFromJsonException`, một `Exception` có `className`, `key` và lỗi gốc (`There is a problem with "email".`).
- Hoặc tại ranh giới ApiClient, bắt riêng lỗi parse (`on TypeError`, `on ArgumentError`, `on FormatException`) và đổi thành một exception của bạn.

`checked: true` chỉ bọc lỗi xảy ra **bên trong** `_$XFromJson`. Cast trước khi gọi nó (`jsonDecode(body) as Map<String, Object?>` khi server trả mảng hoặc `null`) vẫn ném `TypeError` thường; `jsonDecode` gặp văn bản không phải JSON ném `FormatException`, vốn là `Exception`. Muốn chắc mọi lỗi parse thành `Result.error` thì cast có kiểm tra (`if (decoded is! Map<String, Object?>) return Result.error(...)`) hoặc dùng cách bắt thứ hai.

**Thứ hai: tách API model khỏi domain model.** compass_app có hai loại model:

- `data/services/api/model/**` là **API model**: hình dạng đúng như server trả (`UserApiModel` có `id`, `name`, `email`, `picture`; `BookingApiModel` chỉ giữ `destinationRef` và `activitiesRef` dạng chuỗi).
- `domain/models/**` là **domain model**: thứ app cần (`User` chỉ có `name`, `picture`; `Booking` chứa cả object `Destination` và danh sách `Activity`).

Repository là nơi đổi cái này thành cái kia. Khi server đổi tên một field, chỉ API model và hàm map trong repository đổi; ViewModel và UI không biết. Cái giá là thêm một class và một hàm map cho mỗi tài nguyên; với model mà hai bên trùng hình dạng (compass dùng thẳng `Destination`, `Activity` từ API) thì không cần tách. Kiến trúc tầng đầy đủ là nội dung của [8.2.1 App Architecture and Layers](../../session_08/architecture/app_architecture_layers.md).

## Deep Dive: vì sao Flutter đi đường codegen, và macros đã đi đâu

Gson đọc field qua reflection lúc runtime; Moshi có hai chế độ: reflect (`KotlinJsonAdapterFactory`) và codegen qua KSP (`@JsonClass(generateAdapter = true)`); kotlinx.serialization dùng compiler plugin sinh serializer lúc biên dịch. Hai cách cuối giống Flutter ở chỗ code chuyển đổi tồn tại lúc biên dịch, và cũng vì cùng lý do: R8 (tree shaking của Android) và reflection không hợp nhau, nên dùng Gson với R8 phải giữ class bằng rule ProGuard (xem [Android 8.1.2 Gson](../../../../knowledge/android/docs/session_08/networks/gson.md)).

Khác biệt của Dart là codegen nằm **ngoài** compiler: `build_runner` là một chương trình Dart riêng, đọc code qua package `analyzer`, chạy builder rồi ghi file nguồn thật. Hệ quả thực tế:

- Bạn **thấy và debug được** code sinh ra, breakpoint đặt được trong `_$PhotoFromJson`.
- Phải **chạy một bước riêng** và giữ nó đồng bộ; quên chạy là compile lỗi (`_$PhotoFromJson` chưa tồn tại) hoặc tệ hơn là code cũ âm thầm chạy với field cũ.
- Build chậm dần theo số file, vì mỗi builder phải phân tích lại library có liên quan. Các bản `build_runner` từ 2.5 (2025-06) đến 2.17 tập trung vào hiệu năng: biên dịch builder AOT (2.10), build tăng dần nhanh hơn (2.14), ở chế độ `watch` không build lại khi file được ghi mà nội dung không đổi (2.17).

**Macros** là nỗ lực đưa codegen vào trong ngôn ngữ: annotation như `@JsonCodable()` chạy lúc biên dịch, không cần `build_runner` và file `.g.dart`. Ngày 29/1/2025, bài [An update on Dart macros & data serialization](https://dart.dev/go/macros) thông báo **dừng dự án macros**: sau vài năm làm prototype, nhóm Dart không thấy thiết kế hội tụ về một tính năng đủ tin cậy để phát hành trong tương lai gần. Thay vào đó họ hứa cải thiện `build_runner`, phát hành riêng **augmentations** (phần cho phép một file bổ sung khai báo cho class ở file khác), và tiếp tục cải thiện xử lý dữ liệu bằng các tính năng ngôn ngữ nhỏ, có mục tiêu. Trên pub.dev, package `macros` và package `json` (chứa `@JsonCodable`) đều đã được đánh dấu discontinued. Tính tới Dart 3.13.7 (stable mới nhất khi viết), CHANGELOG của Dart SDK chưa ghi augmentations là tính năng đã phát hành, nên chưa thể dựa vào nó; tính năng gần nhất đã phát hành là primary constructors (giảm boilerplate khai báo class, nhưng không sinh `fromJson`). Kết luận cho dự án hiện tại: codegen bằng `build_runner` vẫn là cách chính.

## Ví dụ thực tế

### Tải hồ sơ người dùng ở compass_app: API model, parse, map sang domain

**Bài toán:** màn hình chính hiện tên và ảnh đại diện của người dùng đăng nhập. Server compass trả `{"id":"123","name":"Sofie","email":"email@example.com","picture":"assets/user.jpg"}`. App cần: parse an toàn, lỗi mạng **và** lỗi parse đều về `Result.error`, UI chỉ thấy `User(name, picture)`.

**Luồng chạy:**

1. `HomeViewModel` gọi `UserRepository.getUser()`.
2. Repository trả ngay bản cache nếu đã tải; chưa có thì gọi `ApiClient.getUser()`.
3. `ApiClient` gửi `GET /user` (chi tiết HTTP ở 5.1.1), kiểm `statusCode == 200`, decode UTF-8 rồi `jsonDecode`.
4. `UserApiModel.fromJson` kiểm tra và dựng API model; với `checked: true`, JSON sai hình dạng thành `CheckedFromJsonException`.
5. Mọi `Exception` (mạng, HTTP, parse) được bắt và trả `Result.error`.
6. Repository map `UserApiModel` sang domain `User`, bỏ `id` và `email` mà UI không cần, rồi cache.
7. ViewModel nhận `Result<User>` và báo UI qua `notifyListeners` (cơ chế ở [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md)).

```mermaid
sequenceDiagram
    participant VM as HomeViewModel
    participant Repo as UserRepositoryRemote
    participant Api as ApiClient
    participant S as compass server
    VM->>Repo: (1) getUser()
    Repo->>Repo: (2) có cache thì trả ngay
    Repo->>Api: (2) getUser()
    Api->>S: (3) GET /user
    S-->>Api: 200 + JSON
    Api->>Api: (4) jsonDecode, UserApiModel.fromJson
    Api-->>Repo: (5) Result.ok hoặc Result.error
    Repo->>Repo: (6) map sang User, lưu cache
    Repo-->>VM: (7) Result of User
```

**Code:**

```dart
// data/services/api/model/user/user_api_model.dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'user_api_model.freezed.dart';
part 'user_api_model.g.dart';

@freezed
abstract class UserApiModel with _$UserApiModel {
  @JsonSerializable(checked: true)                    // (4) lỗi parse thành CheckedFromJsonException
  const factory UserApiModel({
    required String id,
    required String name,
    required String email,
    required String picture,
  }) = _UserApiModel;

  factory UserApiModel.fromJson(Map<String, Object?> json) => _$UserApiModelFromJson(json);
}
```

```dart
// domain/models/user/user.dart: thứ UI cần, không có fromJson vì không đi qua mạng
import 'package:freezed_annotation/freezed_annotation.dart';

part 'user.freezed.dart';

@freezed
abstract class User with _$User {
  const factory User({required String name, required String picture}) = _User;
}
```

```dart
// data/services/api/api_client.dart (trích)
Future<Result<UserApiModel>> getUser() async {
  final client = _clientFactory();
  try {
    final request = await client.get(_host, _port, '/user');          // (3)
    await _authHeader(request.headers);
    final response = await request.close();
    if (response.statusCode == 200) {
      final stringData = await response.transform(utf8.decoder).join();
      final json = jsonDecode(stringData) as Map<String, Object?>;
      return Result.ok(UserApiModel.fromJson(json));                  // (4)
    } else {
      return const Result.error(HttpException('Invalid response'));
    }
  } on Exception catch (error) {                                      // (5) gồm cả CheckedFromJsonException
    return Result.error(error);
  } finally {
    client.close();
  }
}
```

```dart
// data/repositories/user/user_repository_remote.dart
class UserRepositoryRemote implements UserRepository {
  UserRepositoryRemote({required ApiClient apiClient}) : _apiClient = apiClient;

  final ApiClient _apiClient;
  User? _cachedData;

  @override
  Future<Result<User>> getUser() async {
    if (_cachedData != null) return Result.ok(_cachedData!);         // (2)

    final result = await _apiClient.getUser();
    switch (result) {
      case Ok<UserApiModel>():
        final user = User(name: result.value.name, picture: result.value.picture);  // (6)
        _cachedData = user;
        return Result.ok(user);
      case Error<UserApiModel>():
        return Result.error(result.error);
    }
  }
}
```

Chuyển thể từ `compass_app/app/lib/data/services/api/model/user/user_api_model.dart`, `domain/models/user/user.dart`, `data/services/api/api_client.dart` và `data/repositories/user/user_repository_remote.dart`; JSON lấy từ `compass_app/server/lib/config/constants.dart` và `server/lib/routes/user.dart`. Phần thêm: `@JsonSerializable(checked: true)` và cast `as Map<String, Object?>` (sample không có). Sample giữ `fromJson` trên `User` domain; ở đây bỏ vì domain model này không đi qua mạng.

**Kết quả:** server trả đúng JSON thì UI hiện "Sofie". Sửa server cho `email` thành số `7`: không có `checked`, `TypeError` thoát khỏi `on Exception` của ApiClient và đi lên như một lỗi chưa xử lý, ViewModel không nhận được `Result` nào; có `checked: true`, `getUser()` trả `Result.error(CheckedFromJsonException)` với thông điệp `There is a problem with "email"`, ViewModel hiện trạng thái lỗi như với lỗi mạng. Unit test cho trường hợp này chỉ cần gọi `UserApiModel.fromJson({...})` với map sai, không cần server.

> [!NOTE]
> Server của compass_app (`compass_app/server/`, dùng shelf) có bản model freezed **riêng** trong `server/lib/model/`, không dùng chung package với app. Một package model dùng chung cho app và backend Dart là lựa chọn hợp lý khi cùng team sở hữu cả hai, nhưng nó buộc hai bên phát hành cùng nhịp; API model riêng ở app cho phép app cũ tiếp tục đọc response mới.

### Các bài toán khác

- **Ghép nhiều endpoint thành một domain model**: `BookingRepositoryRemote.getBooking` của compass đọc `BookingApiModel` (chỉ có `destinationRef`, `activitiesRef`), tải danh sách `Destination` và `Activity`, rồi dựng `Booking` chứa object đầy đủ. Đây là trường hợp API model và domain model khác nhau thật sự, không chỉ khác tên field.
- **Request PATCH chỉ gửi field thay đổi**: hồ sơ người dùng cho phép xoá `bio` (gửi `"bio": null`) khác với không đụng tới `bio` (không gửi key). `@JsonKey(includeIfNull: false)` bỏ key khi giá trị `null`; khi cần phân biệt ba trạng thái, json_serializable 6.14 có `explicitJsonNullWhenNonNullField`.
- **Cache response để mở app offline**: lưu chuỗi JSON gốc hoặc `jsonEncode(model.toJson())` vào storage ([6.1.1 SharedPreferences and Secure Storage](../../session_06/storage/preferences_secure_storage.md) cho dữ liệu nhỏ, [6.1.2 SQLite, Drift and Hive](../../session_06/storage/sqlite_drift_hive.md) cho dữ liệu lớn); đọc lại đi qua đúng `fromJson`, nên khi model đổi field, dữ liệu cache cũ cũng phải qua được trạm kiểm tra hoặc bị bỏ.

## So sánh với các cách tiếp cận khác

Tiêu chí: lượng code tự viết, model có bất biến và value equality không, union/đa hình, cần codegen không, API trông thế nào, bảo trì (pub.dev ngày 2026-11-29).

| Cách | Code tự viết | Bất biến, `==`, `copyWith` | Union / đa hình | Codegen | Đặc điểm API | Bảo trì |
|---|---|---|---|---|---|---|
| Viết tay (`dart:convert` + pattern) | Nhiều nhất, tăng theo field | Tự viết | Tự viết bằng sealed class | Không | Toàn quyền, lỗi rõ ràng nếu viết cẩn thận | Một phần SDK |
| `json_serializable` | Factory + `toJson` một dòng | Không (class thường) | Qua converter tự viết | `.g.dart` | `fromJson(Map)`, `toJson() → Map`; docs.flutter.dev hướng dẫn | 6.15.2 (2026-10), google.dev |
| `freezed` + `json_serializable` | Chỉ khai báo constructor | Có, collection unmodifiable | Có, `unionKey`, `fallbackUnion` | `.freezed.dart` + `.g.dart` | Như trên, thêm `copyWith`; compass_app dùng | freezed 4.0.3 (2026-10), dash-overflow.net |
| `built_value` | Getter abstract + `Builder` | Có (`rebuild`, `BuiltList`) | Có (polymorphism qua serializers) | `.g.dart` | Một `Serializers` trung tâm khai báo mọi kiểu; sample đặt `fromJson(String)`; desktop_photo_search dùng | 8.13.1 (2026-11), dart.dev |
| `dart_mappable` | `@MappableClass()` + mixin | Có | Có, mạnh về generic và kế thừa | `.mapper.dart` | `XMapper.fromMap`, `XMapper.fromJson(String)`, `toMap()` | 4.11.0 (2026-11), schultek.dev |

Bản đồ sang Android:

| Android | Flutter | Khác biệt cần nhớ |
|---|---|---|
| Gson (reflection) | Không có tương đương | Gson bỏ qua constructor nên field non-null của Kotlin có thể là `null`; Dart không có đường này |
| Moshi codegen (KSP) | `json_serializable` | Moshi sinh adapter lúc build Gradle; Dart chạy `build_runner` riêng |
| kotlinx.serialization | `json_serializable` (+ freezed cho data class) | kotlinx dùng compiler plugin, không có file sinh ra để đọc; mặc định **lỗi** khi gặp key lạ (`ignoreUnknownKeys = false`), json_serializable mặc định **bỏ qua** |
| `data class` | freezed, hoặc record/class tự viết `==` | Dart class mặc định so `==` theo identity |
| `sealed class` + `@SerialName` / class discriminator | freezed union + `unionKey` | kotlinx mặc định dùng key `type`, freezed mặc định `runtimeType` |

Retrofit chọn converter (Gson, Moshi, kotlinx) bằng `Converter.Factory` ([Android 8.1.1 Retrofit](../../../../knowledge/android/docs/session_08/networks/retrofit.md)); ở Flutter, bước parse là lời gọi `fromJson` tường minh trong ApiClient hoặc repository.

## Khi nào nên và không nên dùng

**Viết tay khi:**

- Có ít model, hoặc một model có quy tắc parse đặc biệt mà annotation diễn đạt vụng (JSON không có key phân loại, phải đoán theo field).
- Package nhỏ muốn không phụ thuộc `build_runner`.

**json_serializable khi:**

- Model là class thường đã có sẵn (hoặc không cần `==`/`copyWith`), chỉ thiếu phần JSON. Đây là lựa chọn docs.flutter.dev hướng dẫn cho dự án vừa và lớn.

**freezed khi:**

- Model dùng làm state (Riverpod 3 và `emit` của BLoC so state mới với state cũ bằng `==` để quyết định có báo thay đổi không, xem [4.2.2 Riverpod](../../session_04/state/riverpod.md), [4.2.3 BLoC and Cubit](../../session_04/state/bloc_cubit.md)), cần `copyWith`, hoặc cần union. Đây là cấu hình của compass_app.

**built_value hoặc dart_mappable khi:**

- Dự án đã dùng sẵn (desktop_photo_search, nhiều codebase Google cũ dùng built_value), hoặc cần đa hình và generic phức tạp hơn mức freezed hỗ trợ dễ dàng. Không có lý do đổi một dự án đang ổn định sang thư viện khác chỉ vì cú pháp.

**Không nên:**

- Đưa `Map<String, dynamic>` lên quá tầng ApiClient/repository.
- Dùng model freezed có `fromJson` cho mọi thứ "cho chắc": domain model không đi qua mạng không cần `fromJson`, bỏ đi để không ai vô tình dùng nó làm API model.
- Chờ macros hay một tính năng ngôn ngữ chưa phát hành.

## Sai lầm thường gặp

### 1. Tưởng `on Exception` bắt được lỗi parse

```dart
try {
  return Result.ok(LoginResponse.fromJson(jsonDecode('{"token":"abc"}')));
} on Exception catch (e) {
  return Result.error(e);              // không bao giờ tới đây
}
// _TypeError: type 'Null' is not a subtype of type 'String' in type cast
```

**Lỗi lộ ra:** server bỏ field `userId`, app báo lỗi chưa xử lý (đỏ màn hình ở debug, crash report ở release) thay vì màn hình lỗi. `TypeError`, `ArgumentError` là `Error`. **Sửa:** `checked: true` (lỗi thành `CheckedFromJsonException`), hoặc bắt lỗi parse tường minh tại ApiClient. compass_app chỉ bắt `on Exception`, nên trường hợp này lọt qua trong sample; khi chuyển thể vào app thật, thêm một trong hai cách.

### 2. Sửa tay file `.g.dart` hoặc quên chạy lại build

Từ `build_runner` 2.16, mỗi lần build sửa lại file sinh ra bị sửa tay (trừ khi chạy với `--keep-modified-outputs`), nên thay đổi tay mất. Ngược lại, với class thường dùng json_serializable, thêm một field có giá trị mặc định mà quên build thì `_$XFromJson` cũ vẫn compile được và field mới luôn mang giá trị mặc định, dù server đã gửi giá trị thật. **Sửa:** đổi hành vi qua annotation/`build.yaml`; chạy `watch` khi phát triển và `--only-check` trong CI.

### 3. Field `int` cho dữ liệu có thể là số thập phân

`(json['x'] as num).toInt()` cắt `35.7` thành `35` mà không báo. **Sửa:** dùng `double` (hoặc `num`) cho mọi giá trị server không cam kết là số nguyên; nhiệt độ, toạ độ, phần trăm thường là trường hợp này.

### 4. Enum không có giá trị dự phòng

Server thêm `"condition":"fog"`, `$enumDecode` ném `ArgumentError`, và nếu parse cả danh sách bằng `map(...).toList()`, một phần tử làm hỏng cả danh sách. **Sửa:** `@JsonKey(unknownEnumValue: X.unknown)`, hoặc `JsonKey.nullForUndefinedEnumValue` cho field nullable; với union freezed dùng `fallbackUnion`.

### 5. Quên `explicitToJson` khi cần map thuần

`toJson()` của object có object lồng nhau trả map chứa instance chứ không phải map con. `jsonEncode` vẫn đúng, nhưng so sánh `toJson()` trong test, hoặc đưa map cho API nhận `Map` thuần (Firestore là ví dụ docs.flutter.dev nêu) thì sai. **Sửa:** `explicitToJson: true` trên class hoặc `explicit_to_json: true` trong `build.yaml`.

### 6. `DateTime` giờ địa phương gửi lên server

`DateTime(2026, 11, 29, 9).toIso8601String()` cho `2026-11-29T09:00:00.000`, không có `Z` hay offset; server mỗi nơi hiểu một kiểu. Ngược lại, chuỗi có offset khi đọc về đã thành UTC, hiển thị thẳng sẽ lệch giờ. **Sửa:** quy ước gửi UTC (`toUtc()`, hoặc `dateTimeUtc: true` của json_serializable từ 6.13), chỉ đổi sang giờ địa phương khi hiển thị (định dạng theo locale ở [3.2.3 Localization and Internationalization](../../session_03/styling/localization_i18n.md)).

### 7. Một class cho cả API, database và UI

Đổi tên field ở backend buộc sửa UI; thêm field chỉ UI cần (`isExpanded`) lọt vào JSON gửi lên. **Sửa:** API model ở `data/services`, domain model ở `domain/models`, repository map giữa hai bên như compass_app (mục 7).

### 8. Viết freezed theo cú pháp cũ

Code từ blog trước 2025: `@freezed class X with _$X` không có `abstract`/`sealed` báo lỗi với freezed 3+; gọi `state.when(...)` trên freezed 3.0 không có; `factory X(final int a)` lỗi với Dart 3.13. **Sửa:** thêm `abstract` (một constructor) hoặc `sealed` (union), dùng `switch` pattern matching, bỏ `final` trong tham số factory.

## Lịch sử phát triển

- **2015-10**: `built_value` 0.0.1, một trong những thư viện value type và serialization đầu tiên của Dart, từ đội Dart ở Google.
- **2016-11**: `build_runner` 0.1.0; **2017-07**: `json_serializable` 0.1.0; **2018-07**: json_serializable 1.0.
- **2021-02**: json_serializable 4.0 hỗ trợ null safety; code sinh ra phân biệt field nullable và non-null như hiện nay.
- **2020-02**: `freezed` 0.1.0; **2021-11**: 1.0; **2022-04**: 2.0.
- **2023 (Dart 3.0)**: sealed class, pattern matching và record khiến cả viết tay lẫn freezed thay đổi: union đọc bằng `switch` thay vì `when`/`map`.
- **2025-01-29**: Dart dừng dự án macros; package `macros` và `json` (`@JsonCodable`) sau đó bị đánh dấu discontinued.
- **2025-02-25**: freezed 3.0: class phải `abstract`/`sealed`, bỏ `when`/`map` (thêm lại ở 3.1, 2025-07), thêm mixed mode và kế thừa.
- **2025-06 đến 2026-10**: `build_runner` 2.5 đến 2.17 tập trung hiệu năng: builder AOT (2.10, 2025-10), `--only-check` và tự sửa file sinh ra bị sửa tay (2.16, 2026-07).
- **2026**: json_serializable 6.12 (2026-01) cho phép `@JsonKey` trên tham số constructor; 6.13 (2026-02) thêm `dateTimeUtc`; 6.14 (2026-05) thêm `explicitJsonNullWhenNonNullField`; 6.15 (2026-10) sửa nhiều trường hợp record, enum, converter.
- **2026-08-12**: Dart 3.13 có primary constructors; **2026-08-22**: freezed 4.0 hỗ trợ cú pháp này.

## Kết nối hệ thống

- **Tiên quyết**:
  - [1.2.1 Variables and Types](../../session_01/dart/variables_and_types.md): `Object?`, `dynamic`, đọc JSON không để `dynamic` lan ra.
  - [1.2.3 Control Flow and Patterns](../../session_01/dart/control_flow_patterns.md): map pattern, exhaustiveness.
  - [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md): value equality, `copyWith` viết tay, sealed class, `Result`.
  - [1.3.3 Isolates](../../session_01/async/isolates.md): parse JSON lớn ngoài UI isolate.
- **Trong Session 05**:
  - [5.1.1 REST APIs with http and Dio](http_rest_dio.md): lấy body từ response, xử lý status, đổi lỗi thành `Result`; bài này nhận body từ đó.
  - [5.1.3 Authentication and Token Handling](authentication_tokens.md): `LoginRequest`/`LoginResponse` của compass đi qua chính tầng parse này.
  - [5.1.4 WebSockets and GraphQL](websockets_graphql.md): message WebSocket thường là JSON nhiều loại, dùng union có `unionKey`; GraphQL client sinh model từ schema thay cho json_serializable.
  - [Tổng quan Session 05](../index.md).
- **Liên quan**: [1.1.1 Dart for Kotlin Developers](../../session_01/dart/dart_for_kotlin_devs.md) (vì sao không có reflection), [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md) (ViewModel nhận `Result`), [4.2.2 Riverpod](../../session_04/state/riverpod.md) (cũng dùng `build_runner`).
- **Học tiếp**: [2.2.1 pub.dev and Package Management](../../session_02/tooling/pub_package_management.md) cho dev_dependencies và cách chọn package; [6.1.1 SharedPreferences and Secure Storage](../../session_06/storage/preferences_secure_storage.md) và [6.1.2 SQLite, Drift and Hive](../../session_06/storage/sqlite_drift_hive.md) cho lưu model; [8.2.1 App Architecture and Layers](../../session_08/architecture/app_architecture_layers.md) cho API model và domain model; [11.1.1 Unit Testing and Mocking](../../session_11/testing/unit_testing_mocking.md) cho test `fromJson`.

## Tham khảo

- [JSON and serialization](https://docs.flutter.dev/data-and-backend/serialization/json), docs.flutter.dev (phản ánh Flutter 3.50, cập nhật 2026-11-20): viết tay vs codegen, reflection và tree shaking, `explicitToJson`, lệnh build_runner.
- [An update on Dart macros & data serialization](https://dart.dev/go/macros), Vijay Menon, dart.dev, 2025-01-29.
- [Dart SDK CHANGELOG](https://github.com/dart-lang/sdk/blob/main/CHANGELOG.md): Dart 3.13.0 (2026-08-12), primary constructors.
- [json_serializable](https://pub.dev/packages/json_serializable) và [CHANGELOG](https://github.com/google/json_serializable.dart/blob/master/json_serializable/CHANGELOG.md); [json_annotation `JsonKey`](https://github.com/google/json_serializable.dart/blob/master/json_annotation/lib/src/json_key.dart).
- [freezed](https://pub.dev/packages/freezed): [README](https://github.com/rrousselGit/freezed/blob/master/packages/freezed/README.md) (primary constructors, `copyWith`, FromJson/ToJson, union types) và [CHANGELOG](https://github.com/rrousselGit/freezed/blob/master/packages/freezed/CHANGELOG.md) (3.0.0, 3.1.0, 4.0.0).
- [build_runner](https://pub.dev/packages/build_runner): [README](https://github.com/dart-lang/build/blob/master/build_runner/README.md) và [CHANGELOG](https://github.com/dart-lang/build/blob/master/build_runner/CHANGELOG.md) (2.10, 2.16, 2.17).
- [built_value](https://pub.dev/packages/built_value), [dart_mappable](https://pub.dev/packages/dart_mappable) ([README](https://github.com/schultek/dart_mappable/blob/main/packages/dart_mappable/README.md)); [macros](https://pub.dev/packages/macros) và [json](https://pub.dev/packages/json) (discontinued).
- flutter/samples [compass_app](https://github.com/flutter/samples/tree/main/compass_app): `app/pubspec.yaml`, `app/lib/data/services/api/model/**` (`login_response.dart` và `.freezed.dart`, `.g.dart` sinh ra; `user/user_api_model.dart`; `booking/booking_api_model.dart`), `app/lib/domain/models/**` (`activity/activity.g.dart`, `destination/destination.dart`, `user/user.dart`, `booking/booking.dart`), `app/lib/data/services/api/api_client.dart`, `app/lib/data/repositories/user/user_repository_remote.dart`, `app/lib/data/repositories/booking/booking_repository_remote.dart`, `server/lib/config/constants.dart`, `server/lib/routes/user.dart`, `server/lib/model/`.
- flutter/samples [desktop_photo_search](https://github.com/flutter/samples/tree/main/desktop_photo_search): `material/lib/src/unsplash/photo.dart`, `urls.dart`, `search_photos_response.dart`, `unsplash.dart`, `material/lib/src/serializers.dart`, `material/pubspec.yaml`.
- Các ví dụ `Photo`/`SearchPage`, `HourlyForecast`, `AppNotification`, `UserProfile` và `UserApiModel` có `checked: true` đã được build bằng `build_runner` 2.17.1 với freezed 4.0.3 và json_serializable 6.15.2 trên Dart 3.13.7; output trong bài là output thật.
