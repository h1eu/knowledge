---
id: flutter.widgets.inherited_widget
title: InheritedWidget
summary: InheritedWidget là widget đặt một giá trị vào một vị trí trong cây để mọi widget con cháu tra cứu theo kiểu trong thời gian O(1); widget nào tra cứu bằng dependOnInheritedWidgetOfExactType được ghi tên làm dependent và chỉ những widget đó được rebuild khi giá trị đổi và updateShouldNotify trả về true. Đây là cơ chế đứng sau Theme.of, MediaQuery.of, Localizations.of và các thư viện như Provider.
status: published
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 29 phút
tags: [flutter, session-03, widget, inherited-widget, inherited-model, inherited-notifier, build-context, rebuild]
prerequisites: [flutter.widgets.stateless_stateful]
related: [flutter.widgets.responsive_adaptive_layout, flutter.styling.material_cupertino, flutter.styling.localization_i18n, flutter.dart.classes_mixins_sealed]
learning_outcomes:
  - Giải thích được InheritedWidget giải quyết prop drilling thế nào, và vì sao tra cứu theo kiểu tốn O(1) và luôn trả về widget gần nhất phía trên.
  - Phân biệt được dependOnInheritedWidgetOfExactType với getInheritedWidgetOfExactType, và biết khi nào cần đăng ký phụ thuộc.
  - Giải thích được luồng notify từ lúc InheritedWidget được thay bằng widget mới, qua updateShouldNotify và notifyClients, tới didChangeDependencies và rebuild đúng các dependent.
  - Áp dụng được InheritedNotifier và InheritedModel với aspect (MediaQuery.sizeOf thay cho MediaQuery.of) để giảm rebuild không cần thiết.
  - Debug được các lỗi context hay gặp: gọi of() trong initState, context nằm phía trên scope, scope không nhìn thấy được từ route khác.
knowledge_gap: >
  Không hiểu InheritedWidget thì không giải thích được vì sao Theme.of(context) "tự cập nhật", vì sao gọi of() trong initState báo lỗi,
  vì sao một màn hình form rebuild liên tục khi bàn phím trượt lên chỉ vì đọc MediaQuery.of(context).size,
  hay vì sao dữ liệu đặt trong một màn hình lại "biến mất" ở màn hình được push sau đó. Khi lên Provider hoặc Riverpod,
  lập trình viên chỉ học thuộc watch/read mà không biết hai lệnh đó khác nhau ở việc có đăng ký phụ thuộc hay không.
---

# InheritedWidget

## Vấn đề cần giải quyết

Ứng dụng nào cũng có những giá trị mà nhiều widget ở nhiều tầng cần đọc: theme, ngôn ngữ, kích thước màn hình, người dùng đang đăng nhập, định dạng giờ người dùng chọn. Cách hiển nhiên nhất là truyền qua constructor, từ gốc xuống tận widget cần dùng. Lấy sample `date_planner` (lịch sự kiện kiểu iOS): mỗi dòng sự kiện hiện giờ bằng `DateFormat.Hm()` (24 giờ) cố định. Thêm tuỳ chọn 12 giờ/24 giờ theo cách truyền tham số thì thành:

```dart
// Mỗi tầng phải nhận và chuyển tiếp use24HourFormat dù chính nó không dùng tới.
class EventList extends StatelessWidget {
  const EventList({super.key, required this.events, required this.use24HourFormat});
  final List<Event> events;
  final bool use24HourFormat;

  @override
  Widget build(BuildContext context) => ListView(
        children: [for (final e in events) EventRow(event: e, use24HourFormat: use24HourFormat)],
      );
}

class EventRow extends StatelessWidget {
  const EventRow({super.key, required this.event, required this.use24HourFormat});
  final Event event;
  final bool use24HourFormat;

  @override
  Widget build(BuildContext context) => CupertinoListTile(
        title: Text(event.title),
        subtitle: EventDateLabel(date: event.date, use24HourFormat: use24HourFormat),
      );
}
// ... EventDateLabel là widget duy nhất thật sự cần use24HourFormat.
```

Chuyển thể từ `date_planner/lib/event_list.dart` và `event_row.dart`; tuỳ chọn 12/24 giờ là phần thêm để minh hoạ.

Cách này gọi là **prop drilling** (khoan tham số xuyên tầng). Sample `material_3_demo` có một ca thật: `_AppState` truyền chín tham số (`useLightMode`, `useMaterial3`, `colorSelected`, các callback đổi theme…) vào `Home`, rồi `Home` chuyển tiếp tiếp xuống các nút trên thanh tiêu đề. Nó gây ra hai vấn đề:

- **Ghép nối sai chỗ**: `EventList`, `EventRow` phải biết về `use24HourFormat` chỉ để chuyển tiếp. Thêm một giá trị dùng chung mới là sửa chữ ký của cả chuỗi widget.
- **Rebuild quá rộng**: khi `use24HourFormat` đổi, cách duy nhất để giá trị mới tới được `EventDateLabel` là build lại toàn bộ chuỗi từ widget giữ state trở xuống, kể cả những widget không dùng giá trị đó.

Cần một cơ chế để widget ở sâu **tự tìm** giá trị từ tổ tiên, và khi giá trị đổi thì **chỉ** những widget đã đọc nó build lại. Cơ chế đó là `InheritedWidget`, đứng sau mọi `Theme.of`, `MediaQuery.of`, `Localizations.of` và cả Provider ở Session 04.

## Sau khi học xong

- Giải thích được InheritedWidget giải quyết prop drilling thế nào, và vì sao tra cứu theo kiểu tốn O(1) và luôn trả về widget gần nhất phía trên.
- Phân biệt được dependOnInheritedWidgetOfExactType với getInheritedWidgetOfExactType, và biết khi nào cần đăng ký phụ thuộc.
- Giải thích được luồng notify từ lúc InheritedWidget được thay bằng widget mới, qua updateShouldNotify và notifyClients, tới didChangeDependencies và rebuild đúng các dependent.
- Áp dụng được InheritedNotifier và InheritedModel với aspect (MediaQuery.sizeOf thay cho MediaQuery.of) để giảm rebuild không cần thiết.
- Debug được các lỗi context hay gặp: gọi of() trong initState, context nằm phía trên scope, scope không nhìn thấy được từ route khác.

## InheritedWidget là gì?

`InheritedWidget` (widget được kế thừa theo cây) là widget đặt một giá trị vào một vị trí trong cây để mọi widget con cháu tra cứu theo kiểu trong thời gian O(1); widget nào tra cứu bằng `dependOnInheritedWidgetOfExactType` được ghi tên làm **dependent**, và chỉ những dependent đó được rebuild khi `InheritedWidget` bị thay bằng widget mới mà `updateShouldNotify` trả về `true`.

**Mental model: bảng tin của một khu, kèm sổ đăng ký.** Mỗi `InheritedWidget` là một bảng tin treo ở đầu một nhánh cây; chỉ con cháu trong nhánh nhìn thấy, và có hai bảng cùng loại thì thấy bảng gần nhất. Có hai cách đọc: **đọc và ký tên vào sổ** (`dependOn...`) để được gọi báo khi bảng tin thay nội dung, hoặc **đọc lướt** (`get...`), không ai báo. Khi bảng tin thay nội dung, người quản lý (`updateShouldNotify`) quyết định nội dung mới có khác không; nếu có, chỉ những người trong sổ được gọi.

## Cách hoạt động

Phần này dùng hai khái niệm của [3.1.1 Stateless and Stateful Widgets](stateless_stateful.md): `BuildContext` chính là `Element`, tức vị trí của widget trong cây; và `setState` đánh dấu element là dirty để frame sau build lại. Cây Element và cách nó đối chiếu widget cũ/mới được học kỹ ở [10.1.1 Three Trees: Widget, Element, RenderObject](../../session_10/internals/three_trees_rendering.md).

### 1. Tra cứu theo kiểu và quy tắc "gần nhất thắng"

Một lớp con của `InheritedWidget` gồm ba phần: dữ liệu muốn chia sẻ (field `final`), `child` (nhánh cây được nhìn thấy dữ liệu), và `updateShouldNotify`. Khi lên cây, nó tạo ra một `InheritedElement`.

Mỗi `Element` giữ một map `_inheritedElements` từ **kiểu** (`Type`) tới `InheritedElement` gần nhất phía trên. Element mới gắn vào cây nhận lại map của cha; riêng `InheritedElement` nhận map của cha rồi **thêm chính mình** với key là `runtimeType` của widget. Vì thế:

- Tra cứu `context.dependOnInheritedWidgetOfExactType<T>()` chỉ là một lần đọc map, **O(1)**, không phải đi ngược lên từng tổ tiên.
- Hai `InheritedWidget` cùng kiểu lồng nhau thì cái ở dưới **ghi đè** key trong map của nhánh con, nên widget con cháu luôn thấy cái **gần nhất**. Đây là cách `Theme(data: ..., child: ...)` ghi đè theme cho một nhánh.
- Key là kiểu **chính xác** (`ExactType`): tra `T` không tìm thấy một lớp con của `T`. Muốn có nhiều biến thể thì dùng cùng một class với dữ liệu khác nhau, không kế thừa.

Đối lập với cách này là `findAncestorStateOfType` (dùng bởi `Navigator.of`, `Scaffold.of`): nó đi ngược lên từng element, tốn O(độ sâu), và không đăng ký phụ thuộc.

#### Ví dụ: định dạng giờ của sự kiện và khung xem trước trong Settings

**Bài toán**: giờ của sự kiện hiện ở nhiều nơi trong app lịch (danh sách, chi tiết), theo định dạng 12 hoặc 24 giờ người dùng chọn. Màn Settings có khung "xem trước" hiện cùng một mốc giờ ở **cả hai** định dạng, mà không đổi lựa chọn thật.

**Luồng chạy**:

1. `HourFormatScope` đặt ở gần gốc chứa lựa chọn thật (`use24HourFormat: true`).
2. `EventDateLabel` ở bất kỳ đâu bên dưới gọi `HourFormatScope.of(context)`, tra map theo kiểu, thấy scope gần nhất.
3. Khung xem trước bọc mỗi dòng của nó bằng một `HourFormatScope` khác; `EventDateLabel` trong dòng "12 giờ" thấy `false`, phần còn lại của app vẫn thấy `true`.

Ví dụ trong bài chuyển thể từ sample chính chủ, nên dùng đúng thư viện widget của sample đó: `date_planner` dùng widget Cupertino (`CupertinoListTile`, `CupertinoApp`…) nên import `package:cupertino_ui/cupertino_ui.dart`; `navigation_and_routing` và `form_app` dùng widget Material nên import `package:material_ui/material_ui.dart`. Vì sao Material và Cupertino tách khỏi framework và cách chuyển dự án cũ xem [3.2.1 Material 3 and Cupertino Styling](../styling/material_cupertino_styling.md). Code chỉ dùng widget nền tảng thì import `package:flutter/widgets.dart`. Định dạng giờ bằng `DateFormat` của package `intl` được học ở [3.2.3 Localization and Internationalization](../styling/localization_i18n.md); ở đây chỉ cần biết `DateFormat.Hm()` cho `14:30`, `DateFormat.jm()` cho `2:30 PM`.

```dart
// lib/hour_format_scope.dart
import 'package:cupertino_ui/cupertino_ui.dart'; // các file khác trong ví dụ cũng import dòng này
import 'package:intl/intl.dart';

class HourFormatScope extends InheritedWidget {
  const HourFormatScope({super.key, required this.use24HourFormat, required super.child});

  final bool use24HourFormat;

  // (2) Tra map theo kiểu: O(1), lấy scope gần nhất phía trên context.
  static bool of(BuildContext context) {
    final scope = context.dependOnInheritedWidgetOfExactType<HourFormatScope>();
    assert(scope != null, 'Không tìm thấy HourFormatScope phía trên context này.');
    return scope!.use24HourFormat;
  }

  @override
  bool updateShouldNotify(HourFormatScope oldWidget) =>
      use24HourFormat != oldWidget.use24HourFormat;
}

// lib/event_date_label.dart
class EventDateLabel extends StatelessWidget {
  const EventDateLabel({super.key, required this.date});

  final DateTime date;

  @override
  Widget build(BuildContext context) {
    final time = HourFormatScope.of(context) ? DateFormat.Hm() : DateFormat.jm(); // (2)
    return Text('${DateFormat.yMMMd().format(date)} at ${time.format(date)}');
  }
}

// lib/settings/hour_format_preview.dart
class HourFormatPreview extends StatelessWidget {
  const HourFormatPreview({super.key, required this.sample});

  final DateTime sample;

  @override
  Widget build(BuildContext context) {
    // (3) Scope lồng bên trong ghi đè scope bên ngoài cho riêng nhánh của nó.
    return CupertinoListSection(
      header: const Text('XEM TRƯỚC'),
      children: [
        CupertinoListTile(
          title: const Text('24 giờ'),
          subtitle: HourFormatScope(use24HourFormat: true, child: EventDateLabel(date: sample)),
        ),
        CupertinoListTile(
          title: const Text('12 giờ'),
          subtitle: HourFormatScope(use24HourFormat: false, child: EventDateLabel(date: sample)),
        ),
      ],
    );
  }
}

// lib/main.dart
void main() {
  runApp(
    const HourFormatScope(
      use24HourFormat: true, // (1)
      child: CupertinoApp(home: EventList()), // EventList chứa các EventRow, mỗi dòng có EventDateLabel
    ),
  );
}
```

Chuyển thể từ `date_planner/lib/event.dart` (getter `dateFormated` dùng `DateFormat.yMMMd()` và `DateFormat.Hm()`) và `event_row.dart`.

**Kết quả**: dòng sự kiện trong danh sách hiện dạng "Nov 21, 2026 at 14:30"; trong khung xem trước, dòng "12 giờ" hiện "… at 2:30 PM". Không widget trung gian nào nhận tham số `use24HourFormat`. Lựa chọn này là của riêng app; tuỳ chọn 24 giờ của hệ điều hành đọc bằng `MediaQuery.alwaysUse24HourFormatOf(context)`.

### 2. dependOn hay get: có đăng ký phụ thuộc hay không

`BuildContext` có hai cách đọc một `InheritedWidget`:

| | `dependOnInheritedWidgetOfExactType<T>()` | `getInheritedWidgetOfExactType<T>()` |
|---|---|---|
| Trả về | Widget `T` gần nhất, hoặc `null` | Widget `T` gần nhất, hoặc `null` |
| Đăng ký phụ thuộc | Có: element hiện tại thành dependent của `InheritedElement` | Không |
| Khi giá trị đổi | Element được báo và build lại | Không biết gì |
| Dùng trong | `build`, `didChangeDependencies`, callback layout/paint | Callback sự kiện (bấm nút), nơi chỉ cần đọc một lần |

Quy tắc chọn: **giá trị ảnh hưởng tới UI đang vẽ thì phải dependOn**, nếu không UI hiển thị giá trị cũ mãi mãi. **Giá trị chỉ cần đọc lúc một hành động xảy ra** thì dùng `get`: tra cứu đúng lúc đó nên giá trị vẫn mới, và widget không phải build lại theo giá trị. Gọi `dependOn...` trong callback vẫn chạy, nhưng element bị ghi vào sổ dependent từ đó. `getInheritedWidgetOfExactType` có từ Flutter 3.10 để nói đúng ý "đọc mà không phụ thuộc"; trước đó người ta dùng `getElementForInheritedWidgetOfExactType<T>()?.widget`.

#### Ví dụ: nút sao chép giờ sự kiện theo định dạng đang chọn

**Bài toán**: màn chi tiết sự kiện có nút với icon cố định; bấm thì chép tên và giờ sự kiện vào clipboard, theo định dạng 12/24 giờ **đang chọn**. Nút không cần build lại khi định dạng đổi.

**Luồng chạy**:

1. `build` của nút không đọc `HourFormatScope`, nên nút không phải dependent.
2. Khi người dùng bấm, callback tra `HourFormatScope` bằng `get`, nhận định dạng **tại thời điểm bấm**.
3. Định dạng đổi sau đó không làm nút build lại; lần bấm kế tiếp tra cứu lại nên vẫn đọc được lựa chọn mới.

```dart
// lib/event_copy_button.dart
import 'package:cupertino_ui/cupertino_ui.dart';
import 'package:flutter/services.dart'; // Clipboard
import 'package:intl/intl.dart';

class EventCopyButton extends StatelessWidget {
  const EventCopyButton({super.key, required this.event});

  final Event event;

  @override
  Widget build(BuildContext context) {
    // (1) build không đọc HourFormatScope.
    return CupertinoButton(
      onPressed: () {
        // (2) Đọc một lần, không ghi tên vào sổ dependent.
        final scope = context.getInheritedWidgetOfExactType<HourFormatScope>();
        final time = (scope?.use24HourFormat ?? true) ? DateFormat.Hm() : DateFormat.jm();
        Clipboard.setData(ClipboardData(text: '${event.title}, ${time.format(event.date)}'));
        // (3) Lần bấm sau tra cứu lại nên luôn thấy lựa chọn mới nhất.
      },
      child: const Icon(CupertinoIcons.doc_on_clipboard),
    );
  }
}
```

`Event` (có `title`, `date`) là model của `date_planner/lib/event.dart`.

**Kết quả**: bật theo dõi rebuild trong DevTools ([2.2.2 DevTools and Debugging](../../session_02/tooling/devtools_debugging.md)): khi đổi định dạng, `EventDateLabel` build lại còn `EventCopyButton` thì không, nhưng chuỗi chép vào clipboard vẫn theo định dạng đúng (sau khi chuyển sang 12 giờ, chuỗi chép ra có dạng "Game Night, 8:00 PM" thay cho "Game Night, 20:00").

### 3. updateShouldNotify: quyết định có báo hay không

`InheritedWidget` là immutable như mọi widget, nên "giá trị đổi" thực chất là **widget tổ tiên build lại và tạo ra một `InheritedWidget` mới** đặt vào đúng vị trí cũ. Lúc đó framework gọi `updateShouldNotify(oldWidget)` trên widget **mới**, truyền widget **cũ** vào. Trả về `true` thì mọi dependent được báo; `false` thì không ai được báo.

Hàm này tồn tại vì tổ tiên có thể build lại vì lý do không liên quan, tạo `InheritedWidget` mới với dữ liệu **y hệt**; không so sánh thì mọi dependent build lại vô ích. Ba cách viết thường gặp:

| Cách viết | Khi nào đúng |
|---|---|
| `value != oldWidget.value` với `value` có `==` theo giá trị (enum, `String`, record, class immutable có `==`) | Trường hợp phổ biến nhất |
| `!identical(controller, oldWidget.controller)` | Dữ liệu là một object dịch vụ; chỉ báo khi đổi sang object khác |
| `false` | Giá trị không bao giờ thay đổi sau khi tạo (ví dụ repository được inject một lần) |

`==` mặc định của class Dart so sánh danh tính (identity), nên chất lượng của `updateShouldNotify` phụ thuộc vào `==` của dữ liệu (xem [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md)). Hai hướng sai ngược nhau (báo quá nhiều, hoặc không bao giờ báo) được phân tích ở Sai lầm thường gặp số 4 và 5.

#### Ví dụ: bộ lọc sự kiện dùng record làm dữ liệu

**Bài toán**: bộ lọc sự kiện (từ khoá, và khoảng thời gian `Period` của `date_planner`: Next 7 Days, Next 30 Days, Future, Past) được chip bộ lọc và danh sách sự kiện đọc. `State` của màn hình còn giữ trạng thái mở/đóng thanh tìm kiếm; mở thanh tìm kiếm không được làm danh sách build lại.

**Luồng chạy**:

1. Bộ lọc là một record `({String keyword, Period? period})`; record có `==` theo giá trị sẵn.
2. Người dùng mở thanh tìm kiếm: `setState` đổi `_searchOpen`, `build` tạo `EventFilterScope` mới với record **bằng** record cũ.
3. `updateShouldNotify` trả về `false`, danh sách sự kiện không build lại.
4. Người dùng chọn "Next 7 Days": record mới khác record cũ, `updateShouldNotify` trả về `true`, chip và danh sách build lại.

```dart
// lib/event_filter_scope.dart
import 'package:flutter/widgets.dart';

import 'event_data.dart'; // enum Period của sample

typedef EventFilter = ({String keyword, Period? period}); // (1)

class EventFilterScope extends InheritedWidget {
  const EventFilterScope({super.key, required this.filter, required super.child});

  final EventFilter filter;

  static EventFilter of(BuildContext context) =>
      context.dependOnInheritedWidgetOfExactType<EventFilterScope>()!.filter;

  @override
  bool updateShouldNotify(EventFilterScope oldWidget) =>
      filter != oldWidget.filter; // (3) (4) record so sánh theo giá trị
}
```

Chuyển thể từ `date_planner/lib/event_data.dart` (enum `Period` và hàm `sorted(period)` lọc sự kiện theo khoảng thời gian).

**Kết quả**: mở/đóng thanh tìm kiếm không làm `FilteredEventList` build lại; đổi khoảng thời gian thì có.

### 4. Luồng notify: từ setState phía trên tới rebuild đúng dependent

Ghép ba phần trên lại thành toàn bộ đường đi khi một giá trị dùng chung thay đổi; đây là lý do `InheritedWidget` rebuild **hẹp** hơn prop drilling. Ví dụ đi tiếp `HourFormatScope` của phần 1, nay do một `StatefulWidget` giữ lựa chọn và đổi được bằng công tắc "24-Hour Time" ở màn Settings; scope có thêm field `onChanged` để công tắc gửi lựa chọn mới lên host.

1. Lần build đầu, `EventDateLabel` gọi `HourFormatScope.of(context)`.
2. `of` gọi `dependOnInheritedWidgetOfExactType`, tra map `_inheritedElements` và tìm thấy `InheritedElement` của `HourFormatScope`.
3. `dependOnInheritedElement`: element của `EventDateLabel` thêm `InheritedElement` vào tập `_dependencies` của mình; `InheritedElement` ghi `EventDateLabel` vào map `_dependents`. Widget được trả về, `EventDateLabel` đọc `use24HourFormat`.
4. Người dùng tắt công tắc "24-Hour Time". `_HourFormatHostState` gọi `setState`, element của host bị đánh dấu dirty.
5. Frame sau, `BuildOwner.buildScope` build lại host; `build` trả về một `HourFormatScope` **mới** (`false`) nhưng với **cùng instance** `child`.
6. Host gọi `updateChild`; vì cùng kiểu và key (`Widget.canUpdate`), `InheritedElement` được giữ lại và nhận `update(newWidget)`, rồi gọi `updated(oldWidget)`.
7. `updated` gọi `updateShouldNotify(oldWidget)`; `false != true` nên trả về `true`. Nếu `false`, luồng dừng ở đây.
8. `notifyClients` duyệt `_dependents`, gọi `notifyDependent` cho từng dependent, mặc định là `dependent.didChangeDependencies()`, tức `markNeedsBuild()`. Với `StatefulElement`, `State.didChangeDependencies()` còn được gọi ngay trước `build` kế tiếp.
9. `InheritedElement` build lại chính nó (`rebuild(force: true)`): `build()` của nó chỉ trả về `child`, cùng instance với lần trước, nên `updateChild` dừng ngay (`child.widget == newWidget`). `EventList`, `EventRow`, icon của sự kiện **không** build lại.
10. `buildScope` tiếp tục với dirty list trong cùng frame: `EventDateLabel` build lại, `of(context)` trả về `false`.
11. Chỉ `RenderParagraph` của các `EventDateLabel` đổi nội dung, layout và paint cập nhật vùng đó; frame mới hiện giờ dạng 12 giờ.

```mermaid
sequenceDiagram
    participant L as EventDateLabel (dependent)
    participant IE as InheritedElement của HourFormatScope
    participant U as Người dùng
    participant H as _HourFormatHostState
    participant BO as BuildOwner
    participant C as Cây con không phụ thuộc (EventRow)
    L->>IE: (1)(2) of(context) gọi dependOnInheritedWidgetOfExactType
    IE-->>L: (3) ghi EventDateLabel vào _dependents, trả về widget (24 giờ)
    U->>H: (4) tắt 24-Hour Time, setState đánh dấu host dirty
    BO->>H: (5) buildScope build lại host, tạo HourFormatScope mới (12 giờ) với cùng child
    H->>IE: (6) updateChild, canUpdate đúng, update(newWidget) rồi updated(old)
    IE->>IE: (7) updateShouldNotify(old) trả về true
    IE->>L: (8) notifyClients, didChangeDependencies, markNeedsBuild
    IE->>C: (9) build trả về child cùng instance, updateChild dừng ngay
    Note over C: Không build lại
    BO->>L: (10) build lại dependent trong cùng frame, đọc 12 giờ
    L-->>BO: (11) RenderParagraph đổi text, layout và paint
```

<!-- archify: s03-flutter-inherited-notify | InheritedWidget: đăng ký phụ thuộc và notify -->

```dart
// lib/hour_format_scope.dart
import 'package:cupertino_ui/cupertino_ui.dart'; // các file khác trong ví dụ cũng import dòng này
import 'package:intl/intl.dart';

class HourFormatScope extends InheritedWidget {
  const HourFormatScope({
    super.key,
    required this.use24HourFormat,
    required this.onChanged,
    required super.child,
  });

  final bool use24HourFormat;
  final ValueChanged<bool> onChanged;

  // (1) (2) (3) Đọc và đăng ký phụ thuộc.
  static bool of(BuildContext context) {
    final scope = context.dependOnInheritedWidgetOfExactType<HourFormatScope>();
    assert(scope != null, 'Thiếu HourFormatHost phía trên context này.');
    return scope!.use24HourFormat;
  }

  // Dùng trong callback: không đăng ký phụ thuộc (phần 2).
  static void select(BuildContext context, bool use24HourFormat) {
    context.getInheritedWidgetOfExactType<HourFormatScope>()!.onChanged(use24HourFormat);
  }

  // (7) Chỉ báo khi định dạng thật sự đổi.
  @override
  bool updateShouldNotify(HourFormatScope oldWidget) =>
      use24HourFormat != oldWidget.use24HourFormat;
}

// lib/hour_format_host.dart
class HourFormatHost extends StatefulWidget {
  const HourFormatHost({super.key, required this.child});

  final Widget child;

  @override
  State<HourFormatHost> createState() => _HourFormatHostState();
}

class _HourFormatHostState extends State<HourFormatHost> {
  bool _use24HourFormat = true;

  void _select(bool next) {
    setState(() => _use24HourFormat = next); // (4)
  }

  @override
  Widget build(BuildContext context) {
    // (5) HourFormatScope mới mỗi lần build, nhưng child là CÙNG instance widget.child.
    return HourFormatScope(
      use24HourFormat: _use24HourFormat,
      onChanged: _select,
      child: widget.child, // (9) nhờ vậy cây bên dưới không build lại
    );
  }
}

// lib/event_date_label.dart
class EventDateLabel extends StatelessWidget {
  const EventDateLabel({super.key, required this.date});

  final DateTime date;

  @override
  Widget build(BuildContext context) {
    final use24Hour = HourFormatScope.of(context); // (1) (10)
    final time = use24Hour ? DateFormat.Hm() : DateFormat.jm();
    return Text('${DateFormat.yMMMd().format(date)} at ${time.format(date)}'); // (11)
  }
}

// lib/settings/hour_format_switch.dart
class HourFormatSwitch extends StatelessWidget {
  const HourFormatSwitch({super.key});

  @override
  Widget build(BuildContext context) {
    final current = HourFormatScope.of(context); // công tắc cũng hiển thị lựa chọn hiện tại
    return CupertinoListTile(
      title: const Text('24-Hour Time'),
      trailing: CupertinoSwitch(
        value: current,
        onChanged: (value) => HourFormatScope.select(context, value),
      ),
    );
  }
}

// lib/main.dart
void main() {
  // HourFormatHost bọc ngoài CupertinoApp: mọi route đều thấy scope,
  // và CupertinoApp là child cố định nên không build lại khi đổi định dạng.
  runApp(const HourFormatHost(child: CupertinoApp(home: EventList())));
}
```

Chuyển thể từ `date_planner/lib/main.dart`, `event_list.dart`, `event_row.dart`; sample dùng `ChangeNotifierProvider` cho dữ liệu sự kiện, phần đó được lược để chỉ còn đường đi của `HourFormatScope`.

**Kết quả**: tắt "24-Hour Time" trên `HourFormatSwitch`, mọi giờ trong danh sách sự kiện đổi sang dạng `8:00 PM` trong frame kế tiếp. Với theo dõi rebuild trong DevTools, ngoài `HourFormatHost` và `HourFormatScope` (bước 5, 9), chỉ `EventDateLabel` và `HourFormatSwitch` (cùng widget con của chúng) tăng bộ đếm rebuild; `EventRow`, icon sự kiện và chính `EventList` thì không.

> [!IMPORTANT]
> Bước (9) là lý do pattern "StatefulWidget giữ state, nhận `child` từ bên ngoài, bọc `child` trong `InheritedWidget`" hiệu quả. Nếu `_HourFormatHostState.build` tự tạo `EventList()` (không `const`) thay vì dùng `widget.child`, mỗi lần đổi định dạng cả danh sách build lại. Cơ chế "cùng instance thì dừng" của `updateChild` được học ở [3.1.1 Stateless and Stateful Widgets](stateless_stateful.md) và [10.2.2 Build Cost Optimization and Const](../../session_10/performance/build_optimization_const.md).

### 5. Quy ước of và maybeOf, và đóng gói InheritedWidget

Quy ước của framework (ghi trong API docs của `InheritedWidget`) là cung cấp hai static method thay cho việc gọi `dependOn...` khắp nơi:

- `maybeOf(context)`: trả về kiểu nullable, `null` khi không có scope phía trên; dùng khi có giá trị dự phòng.
- `of(context)`: trả về kiểu non-null, thường gọi `maybeOf` rồi `assert` với thông báo lỗi rõ ràng.

```dart
static bool? maybeOf(BuildContext context) =>
    context.dependOnInheritedWidgetOfExactType<HourFormatScope>()?.use24HourFormat;

static bool of(BuildContext context) {
  final value = maybeOf(context);
  assert(value != null, 'Không tìm thấy HourFormatScope phía trên context này.');
  return value!;
}
```

Hai method này thường trả về **dữ liệu** chứ không phải widget (`Theme.of` trả về `ThemeData`), và `InheritedWidget` thường là **class private** nằm sau một widget công khai. `Theme` build ra `_InheritedTheme`; `Form` có `FormState` build ra `_FormScope`, và `Form.of(context)` trả về chính `FormState` để gọi `validate()`. Pattern này tách hai vai: `State` sở hữu dữ liệu và vòng đời (tạo, `dispose`), `InheritedWidget` private chỉ lo phân phối và báo thay đổi. Phần Ví dụ thực tế xem scope đăng nhập của sample `navigation_and_routing` theo đúng hai vai này: `State` của app sở hữu `BookstoreAuth`, `BookstoreAuthScope` chỉ phân phối.

### 6. InheritedNotifier: báo theo Listenable

Ở phần 4, giá trị đổi phải đi qua `setState` của tổ tiên. Nhiều khi dữ liệu đã nằm trong một `Listenable`, object tự phát tín hiệu khi đổi (học ở [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md); ở đây chỉ cần biết `ValueNotifier<T>` gọi các listener mỗi khi `value` được gán giá trị khác). `InheritedNotifier<T extends Listenable>` nối thẳng tín hiệu đó vào cơ chế notify:

- Widget giữ field `notifier`. `updateShouldNotify` mặc định chỉ trả về `true` khi `notifier` là **object khác** (`oldWidget.notifier != notifier`).
- Element của nó (`_InheritedNotifierElement`) `addListener` vào `notifier`. Khi `notifier` phát tín hiệu, element tự `markNeedsBuild()` và ghi nhớ "có thay đổi"; ở lần build kế tiếp, nó gọi `notifyClients` để báo mọi dependent.
- Nhiều tín hiệu giữa hai frame được gộp lại: dependent chỉ build lại **một lần** mỗi frame.
- Element tự `removeListener` khi bị gỡ khỏi cây hoặc khi được thay bằng widget giữ `notifier` khác.

#### Ví dụ: badge số thông báo chưa đọc trên thanh điều hướng

**Bài toán**: số thông báo chưa đọc tăng khi có push message, và được hiển thị ở badge trên `NavigationBar` cùng tiêu đề màn hình hộp thư.

**Luồng chạy**:

1. `_InboxHostState` giữ một `ValueNotifier<int>` làm field và đặt nó vào `UnreadCountScope`.
2. `UnreadBadge` đọc `UnreadCountScope.of(context)` và trở thành dependent.
3. Có push message, service gán `notifier.value += 1`; notifier gọi listener.
4. `_InheritedNotifierElement` đánh dấu chính nó dirty; frame sau nó `notifyClients`.
5. `UnreadBadge` build lại với số mới; `_InboxHostState` không build lại.
6. Khi host bị gỡ khỏi cây, `dispose` giải phóng notifier.

```mermaid
sequenceDiagram
    participant S as PushService
    participant N as ValueNotifier của số chưa đọc
    participant E as Element của UnreadCountScope
    participant B as UnreadBadge (dependent)
    B->>E: (2) of(context), đăng ký phụ thuộc
    S->>N: (3) value += 1
    N->>E: (4) listener chạy, element tự markNeedsBuild
    E->>B: (4) frame sau, build gọi notifyClients
    B->>B: (5) build lại với số mới
```

```dart
// lib/inbox/unread_count_scope.dart
import 'package:material_ui/material_ui.dart'; // các file khác trong ví dụ cũng import dòng này

class UnreadCountScope extends InheritedNotifier<ValueNotifier<int>> {
  const UnreadCountScope({super.key, required ValueNotifier<int> counter, required super.child})
      : super(notifier: counter);

  static int of(BuildContext context) {
    final scope = context.dependOnInheritedWidgetOfExactType<UnreadCountScope>(); // (2)
    return scope?.notifier?.value ?? 0;
  }
}

// lib/inbox/inbox_host.dart
class InboxHost extends StatefulWidget {
  const InboxHost({super.key, required this.pushService, required this.child});

  final PushService pushService;
  final Widget child;

  @override
  State<InboxHost> createState() => _InboxHostState();
}

class _InboxHostState extends State<InboxHost> {
  final _unread = ValueNotifier<int>(0); // (1)

  @override
  void initState() {
    super.initState();
    widget.pushService.onMessage = (_) => _unread.value += 1; // (3)
  }

  @override
  void dispose() {
    widget.pushService.onMessage = null;
    _unread.dispose(); // (6)
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return UnreadCountScope(counter: _unread, child: widget.child); // (1)
  }
}

// lib/inbox/unread_badge.dart
class UnreadBadge extends StatelessWidget {
  const UnreadBadge({super.key, required this.icon});

  final Widget icon;

  @override
  Widget build(BuildContext context) {
    final count = UnreadCountScope.of(context); // (5)
    return Badge(isLabelVisible: count > 0, label: Text('$count'), child: icon);
  }
}
```

**Kết quả**: mỗi push message làm số trên badge tăng ngay ở frame kế tiếp; nếu ba message tới trong cùng một frame, badge chỉ build lại một lần với số đã cộng đủ ba. `_InboxHostState.build` không chạy lại.

### 7. InheritedModel và aspect: chỉ báo cho người quan tâm đúng phần đổi

`InheritedWidget` báo theo kiểu "tất cả hoặc không ai". Với object lớn như `MediaQueryData` (kích thước, padding, inset bàn phím, độ sáng hệ thống, hệ số chữ…), widget chỉ cần chiều rộng màn hình cũng bị build lại khi bàn phím trượt lên. `InheritedModel<T>` giải quyết bằng **aspect** (khía cạnh): khi đăng ký phụ thuộc, dependent nói rõ nó quan tâm phần nào.

- Dependent gọi `InheritedModel.inheritFrom<M>(context, aspect: x)`. Element của model (`InheritedModelElement`) lưu, cho mỗi dependent, một `Set<T>` các aspect nó đã đăng ký.
- Gọi **không có aspect** (qua `dependOnInheritedWidgetOfExactType` thông thường) thì set rỗng được lưu, nghĩa là "phụ thuộc vào tất cả".
- Khi model được thay bằng widget mới và `updateShouldNotify` trả về `true`, element không báo hết mà gọi `updateShouldNotifyDependent(oldWidget, dependencies)` cho **từng** dependent có set khác rỗng. Chỉ dependent nào có aspect bị đổi mới được báo.

Ví dụ thật nằm ngay trong framework: từ Flutter 3.10, `MediaQuery` là `InheritedModel<_MediaQueryAspect>`. `MediaQuery.of(context)` đăng ký không aspect (phụ thuộc mọi field), còn `sizeOf`, `paddingOf`, `viewInsetsOf`, `platformBrightnessOf`, `textScalerOf`… (từ 3.35 thêm `widthOf`/`heightOf` khi chỉ cần một chiều) mỗi hàm đăng ký đúng một aspect, và `updateShouldNotifyDependent` so sánh field tương ứng.

#### Ví dụ: form đăng nhập build lại liên tục khi bàn phím trượt lên

**Bài toán**: logo màn hình đăng nhập cao bằng 25% chiều cao màn hình; màn hình tự đẩy form lên trên bàn phím (`Scaffold(resizeToAvoidBottomInset: false)` để tự xử lý inset). Khi bàn phím trượt lên, engine gửi metrics mới, `MediaQuery` gốc của app nhận `viewInsets.bottom` mới nhiều lần trong lúc bàn phím trượt (số lần tuỳ platform và phiên bản OS, không nên giả định). Logo đọc `MediaQuery.of(context).size` thì phụ thuộc **mọi** field, nên build lại theo từng lần cập nhật inset dù chiều cao màn hình không đổi.

**Luồng chạy**:

1. `LoginHeader` gọi `MediaQuery.sizeOf(context)`, framework lưu set `{size}` cho nó.
2. Bàn phím trượt lên: widget `MediaQuery` phía trên được thay bằng widget mới có `viewInsets` khác; `updateShouldNotify` (so sánh `data`) trả về `true`.
3. `InheritedModelElement` gọi `updateShouldNotifyDependent` cho `LoginHeader` với set `{size}`; `size` không đổi nên trả về `false`, `LoginHeader` không được báo.
4. `LoginForm` cần đẩy nút lên trên bàn phím nên đọc `MediaQuery.viewInsetsOf(context)`; aspect `viewInsets` đổi nên nó được báo và build lại.

```mermaid
flowchart TD
    A["(2) MediaQuery mới<br/>(viewInsets đổi)"] --> B{"updateShouldNotify<br/>(data khác?)"}
    B -->|"Không"| Z["Không báo ai"]
    B -->|"Có"| C["Duyệt từng dependent"]
    C --> D{"Set aspect đã đăng ký"}
    D -->|"Rỗng<br/>(MediaQuery.of)"| R1["Build lại"]
    D -->|"{size}<br/>(sizeOf)"| E{"(3) size đổi?"}
    E -->|"Không"| S1["Bỏ qua"]
    D -->|"{viewInsets}<br/>(viewInsetsOf)"| F{"(4) viewInsets đổi?"}
    F -->|"Có"| R2["Build lại"]
```

```dart
// lib/auth/login_header.dart
import 'package:material_ui/material_ui.dart'; // login_form.dart cũng import dòng này

class LoginHeader extends StatelessWidget {
  const LoginHeader({super.key});

  @override
  Widget build(BuildContext context) {
    // (1) Chỉ phụ thuộc vào size. Viết MediaQuery.of(context).size.height
    // sẽ phụ thuộc mọi field, kể cả viewInsets.
    final height = MediaQuery.sizeOf(context).height;
    return SizedBox(height: height * 0.25, child: const FlutterLogo());
  }
}

// lib/auth/login_form.dart
class LoginForm extends StatelessWidget {
  const LoginForm({super.key});

  @override
  Widget build(BuildContext context) {
    // (4) Thật sự cần inset bàn phím nên đăng ký đúng aspect viewInsets.
    final keyboardInset = MediaQuery.viewInsetsOf(context).bottom;
    return Padding(
      padding: EdgeInsets.only(bottom: keyboardInset),
      child: const Column(mainAxisSize: MainAxisSize.min, children: [EmailField(), PasswordField(), SignInButton()]),
    );
  }
}
```

**Kết quả**: trong lúc bàn phím trượt lên, DevTools cho thấy `LoginForm` build lại theo từng lần inset đổi còn `LoginHeader` không build lại lần nào.

> [!NOTE]
> Với `resizeToAvoidBottomInset` mặc định (`true`), `Scaffold` tự thu nhỏ `body` và đặt cho `body` một `MediaQuery` đã xoá inset đáy (`removeViewInsets`), nên bên trong `body`, `MediaQuery.viewInsetsOf(context).bottom` luôn là `0` và tự cộng padding như `LoginForm` là thừa. Đó cũng là ví dụ thật của việc một `InheritedWidget` cùng kiểu đặt thấp hơn ghi đè giá trị cho nhánh con (phần 1).

Cách đọc `MediaQuery` cho bố cục responsive được học tiếp ở [3.1.3 Responsive and Adaptive Layout](responsive_adaptive_layout.md).

Tự viết một `InheritedModel` khi dữ liệu dùng chung có vài phần độc lập, đổi ở tần suất khác nhau; sample chính thức `inherited_model.0.dart` (`LogoModel` với hai aspect `backgroundColor` và `large`) là mẫu tối giản.

### 8. Các InheritedWidget có sẵn trong framework

Phần lớn "dữ liệu môi trường" trong Flutter được phân phối bằng cơ chế này, nên biết widget đứng sau giúp đoán đúng ai rebuild khi nó đổi.

| API bạn gọi | Widget đứng sau | Ghi chú |
|---|---|---|
| `Theme.of(context)` | `_InheritedTheme` (private, kế thừa `InheritedTheme`) | Báo khi `ThemeData` khác; chi tiết theme ở [3.2.1 Material 3 and Cupertino Styling](../styling/material_cupertino_styling.md) |
| `MediaQuery.of` / `sizeOf` / `paddingOf`… | `MediaQuery` (`InheritedModel`) | Ưu tiên các hàm `xxxOf` theo aspect |
| `Localizations.of`, `AppLocalizations.of` | `_LocalizationsScope` | Báo khi bộ tài nguyên ngôn ngữ đổi; xem [3.2.3 Localization and Internationalization](../styling/localization_i18n.md) |
| `DefaultTextStyle.of`, `IconTheme.of` | `DefaultTextStyle`, `IconTheme` (`InheritedTheme`) | Kiểu chữ/icon mặc định cho nhánh con |
| `Directionality.of` | `Directionality` | LTR/RTL; dùng element đặc biệt, xem Deep Dive |
| `Form.of`, `ScaffoldMessenger.of` | `_FormScope`, `_ScaffoldMessengerScope` | Trả về `State` để gọi hành động |
| `Navigator.of`, `Scaffold.of` | Không phải `InheritedWidget` | Đi ngược cây bằng `findAncestorStateOfType`, không đăng ký phụ thuộc |

`InheritedTheme` là lớp con của `InheritedWidget` thêm `InheritedTheme.capture`/`wrap`: chụp các theme ở một context để bọc vào nội dung hiển thị ở chỗ khác trong cây, nơi không còn nằm dưới các theme gốc.

### 9. Context đúng chỗ: initState, context phía trên scope, Builder

Mọi lỗi khi dùng `of(context)` quy về một câu hỏi: **`context` này nằm ở đâu trong cây, và lúc gọi nó có đang ở trạng thái được phép tra cứu không?**

- **Trong `initState`**: gọi `dependOn...` sẽ assert "dependOnInheritedWidgetOfExactType<X>() or dependOnInheritedElement() was called before X.initState() completed", vì `initState` chỉ chạy một lần nên giá trị đọc ở đó không bao giờ được cập nhật. Đọc trong `build` hoặc `didChangeDependencies` (Sai lầm thường gặp số 1).
- **Trong `dispose`**: cây không còn ổn định; cần gì từ tổ tiên thì lưu tham chiếu từ `didChangeDependencies`.
- **`context` nằm phía trên scope**: `context` của một `build` là vị trí của **widget đang build**, không phải của những widget nó trả về. `build` vừa tạo scope vừa gọi `of(context)` thì không tìm thấy.
- **Sau `await`**: widget có thể đã rời cây; kiểm tra `context.mounted` (học ở [3.1.1 Stateless and Stateful Widgets](stateless_stateful.md)).

#### Ví dụ: form đăng nhập tự tạo Form rồi gọi Form.of ngay

**Bài toán**: màn đăng nhập tạo `Form` bao các ô nhập, và nút "Sign in" nằm trong cùng `build` muốn gọi `Form.of(context).validate()` trước khi gửi. `Form` phân phối `FormState` bằng một `InheritedWidget` private (`_FormScope`, phần 5), nên đây đúng là bài toán "đọc scope do chính mình tạo".

**Luồng chạy**:

1. `_SignInHttpDemoState.build` trả về `Scaffold(body: Form(child: ...))`; nút "Sign in" nằm trong `Form`.
2. Bản sai gọi `Form.of(context)` với `context` của `SignInHttpDemo`, vị trí nằm phía trên `Form`: lỗi "Form.of() was called with a context that does not contain a Form widget."
3. Bản đúng tạo một vị trí mới **bên dưới** `Form` bằng `Builder` (hoặc tách nút thành một widget riêng); `context` của `Builder` nhìn thấy `_FormScope`.

```dart
// lib/src/sign_in_http.dart
import 'package:material_ui/material_ui.dart';

class _SignInHttpDemoState extends State<SignInHttpDemo> {
  FormData formData = FormData();

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Sign in Form')),
      body: Form(
        // (1)
        child: Column(
          children: [
            TextFormField(
              decoration: const InputDecoration(labelText: 'Email'),
              validator: (value) => (value ?? '').contains('@') ? null : 'Email không hợp lệ',
              onChanged: (value) => formData.email = value,
            ),
            Builder(
              // (3) innerContext là vị trí của Builder, nằm dưới Form.
              builder: (innerContext) => TextButton(
                onPressed: () {
                  if (Form.of(innerContext).validate()) _submit(); // _submit: phần gửi HTTP của sample
                },
                child: const Text('Sign in'),
              ),
            ),
          ],
        ),
      ),
    );
    // (2) Bản sai: TextButton(onPressed: () => Form.of(context).validate(), ...)
    // context ở đây là vị trí của SignInHttpDemo, phía trên Form.
  }
}
```

Chuyển thể từ `form_app/lib/src/sign_in_http.dart`; sample không validate trước khi gửi, phần `validator` và `Form.of` là phần thêm. Màn `form_widgets.dart` của cùng sample dùng cách thứ ba: gắn `GlobalKey<FormState>` (`_formKey`) vào `Form`, nhờ đó gọi được `_formKey.currentState!.validate()` từ bất kỳ đâu mà không cần `context` nằm dưới `Form`.

**Kết quả**: bản đúng hiện lỗi "Email không hợp lệ" dưới ô nhập khi email thiếu `@`; bản sai ném `FlutterError` ngay lần bấm đầu (debug) hoặc lỗi null check (release, vì assert bị bỏ).

## Deep Dive: InheritedElement bên trong framework

Phần này đọc trực tiếp `packages/flutter/lib/src/widgets/framework.dart` (Flutter 3.50; các đoạn được nêu không đổi so với 3.44).

**Map tra cứu dùng chung cấu trúc.** Trường thật trên `Element` là `PersistentHashMap<Type, InheritedElement>? _inheritedElements`. `Element._updateInheritance()` (gọi khi `mount` và `activate`) chỉ gán lại đúng object map của cha; `InheritedElement` override thành `incomingWidgets.put(widget.runtimeType, this)`. `PersistentHashMap` là cấu trúc bất biến chia sẻ phần lớn nút với bản cũ, nên mỗi lần `put` chỉ tạo vài nút mới. Trước Flutter 3.7, mỗi `InheritedElement` sao chép toàn bộ `HashMap` của cha, chi phí tăng theo bậc hai khi có nhiều `InheritedWidget` lồng nhau (PR #107068 ghi nhận bộ nhớ cho cây có 150 `InheritedWidget` giảm từ khoảng 970 KB xuống khoảng 70 KB).

**Hai phía của một phụ thuộc.** `dependOnInheritedElement(ancestor, aspect:)` làm hai việc: thêm `ancestor` vào `Set<InheritedElement>? _dependencies` của element đang gọi, và gọi `ancestor.updateDependencies(this, aspect)`. Mặc định `updateDependencies` gọi `setDependencies(dependent, null)`, tức ghi vào `Map<Element, Object?> _dependents`. Giá trị trong map là chỗ `InheritedModelElement` cất `Set<T>` aspect; `InheritedElement` thường để `null`.

**Ba điểm mở rộng.** Chuỗi ở phần 4 có ba chỗ cho lớp con override: `updateDependencies` (ghi gì cho dependent), `notifyDependent` (có báo dependent này không), và thời điểm gọi `notifyClients`. `InheritedModelElement` override hai chỗ đầu (phần 7); `_InheritedNotifierElement` override `build` để gọi `notifyClients` khi notifier đã phát tín hiệu (phần 6). `notifyClients` chỉ được gọi trong build phase (source assert điều này), nên dependent bị đánh dấu dirty ngay trong `buildScope` đang chạy và được build trong cùng vòng.

**State.didChangeDependencies chạy muộn có chủ đích.** `StatefulElement.didChangeDependencies()` chỉ bật cờ `_didChangeDependencies`; `performRebuild` thấy cờ mới gọi `state.didChangeDependencies()` ngay trước `build`. Source giải thích: dependent có thể đã rời cây trong cùng frame, khi đó không cần gọi cho một `State` sẽ không build nữa.

**Phụ thuộc chỉ thêm, không tự gỡ.** Không có bước nào xoá một phụ thuộc khi `build` lần sau không còn gọi `of()`. Phụ thuộc chỉ bị gỡ khi element bị `deactivate` (`_ensureDeactivated` gọi `removeDependent` trên từng `InheritedElement`), và tập `_dependencies` được làm sạch khi element được `activate` lại. Tài liệu API nói rõ: dependent sẽ build lại theo `InheritedWidget` "cho tới lần kế tiếp widget đó hoặc một tổ tiên của nó bị di chuyển". Hệ quả thực tế: một widget gọi `Theme.of(context)` trong một nhánh `if` dù chỉ một lần thì từ đó vẫn build lại mỗi khi theme đổi.

**Directionality đánh đổi theo hướng ngược lại.** Hầu như mọi `Text` phụ thuộc `Directionality`, nhưng giá trị này gần như không đổi. Từ Flutter 3.3 (PR #102336), `Directionality` dùng `_UbiquitousInheritedElement`: không ghi gì vào `_dependents`, và khi cần báo thì duyệt toàn bộ cây con để tìm element có `doesDependOnInheritedElement(this)`. Build nhanh hơn, cập nhật chậm hơn nhưng hiếm khi xảy ra: `_dependents` không miễn phí, và framework chọn cấu trúc theo tần suất đọc/ghi thực tế.

## Ví dụ thực tế

### Ví dụ: scope đăng nhập của sample navigation_and_routing

**Bài toán**: app thư viện sách cần biết người dùng đã đăng nhập chưa ở mọi route, và nhiều nơi cần **gọi hành động** đăng nhập/đăng xuất (màn Sign in, nút "Sign out" trong Settings). Chỉ widget hiển thị theo trạng thái đăng nhập mới được build lại khi trạng thái đổi.

Thiết kế của sample: `BookstoreAuth extends ChangeNotifier` giữ trạng thái và logic; `BookstoreAuthScope extends InheritedNotifier<BookstoreAuth>` chỉ phân phối. `ChangeNotifier` là một `Listenable` gọi các listener mỗi khi `notifyListeners()` chạy (học ở [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md)), nên nó cắm thẳng vào `InheritedNotifier` của phần 6. Sample chỉ có một hàm `BookstoreAuth.of` **đăng ký phụ thuộc**; bản chuyển thể thêm `BookstoreAuth.read` **không đăng ký** để dùng trong callback (phần 2).

**Luồng chạy**:

1. `_BookstoreState` tạo `BookstoreAuth` làm field; `builder` của `MaterialApp` bọc `Navigator` của app trong `BookstoreAuthScope`, nên route nào, dialog nào cũng thấy scope.
2. `AuthGate` gọi `BookstoreAuth.of(context)` trong `build`, trở thành dependent.
3. Ở màn Settings, người dùng bấm "Sign out": `SettingsContent` lấy `BookstoreAuth` bằng `read` (không phụ thuộc) và gọi `signOut`.
4. `signOut` xong, gán `_signedIn = false` rồi `notifyListeners()`; listener của element chạy.
5. Element của `BookstoreAuthScope` đánh dấu chính nó dirty; frame sau `notifyClients`.
6. `AuthGate` build lại, thấy `signedIn == false` và trả về `SignInScreen`. `SettingsContent` không build lại vì không phải dependent.

```mermaid
sequenceDiagram
    participant App as _BookstoreState
    participant Scope as BookstoreAuthScope
    participant Gate as AuthGate (dependent)
    participant Set as SettingsContent (read)
    App->>Scope: (1) Bọc Navigator bằng BookstoreAuthScope(auth)
    Gate->>Scope: (2) BookstoreAuth.of(context) → đăng ký dependent
    Set->>Scope: (3) Bấm Sign out → BookstoreAuth.read(context) (không phụ thuộc)
    Set->>App: (4) auth.signOut() → _signedIn = false → notifyListeners()
    App->>Scope: (5) Element đánh dấu dirty → frame sau notifyClients()
    Scope->>Gate: (6) AuthGate build lại → hiện SignInScreen
    Note over Set: SettingsContent không build lại
```

```dart
// lib/src/auth.dart
import 'package:flutter/widgets.dart';

/// Dịch vụ đăng nhập giả lập của sample: chấp nhận mọi mật khẩu.
class BookstoreAuth extends ChangeNotifier {
  bool _signedIn = false;

  bool get signedIn => _signedIn;

  Future<void> signOut() async {
    await Future<void>.delayed(const Duration(milliseconds: 200));
    _signedIn = false;
    notifyListeners(); // (4)
  }

  Future<bool> signIn(String username, String password) async {
    await Future<void>.delayed(const Duration(milliseconds: 200));
    _signedIn = true;
    notifyListeners();
    return _signedIn;
  }

  // (2) Như sample: dùng trong build, đăng ký phụ thuộc.
  static BookstoreAuth of(BuildContext context) =>
      context.dependOnInheritedWidgetOfExactType<BookstoreAuthScope>()!.notifier!;

  // (3) Thêm so với sample: dùng trong callback, không đăng ký phụ thuộc.
  static BookstoreAuth read(BuildContext context) =>
      context.getInheritedWidgetOfExactType<BookstoreAuthScope>()!.notifier!;
}

class BookstoreAuthScope extends InheritedNotifier<BookstoreAuth> {
  const BookstoreAuthScope({required super.notifier, required super.child, super.key});
}

// lib/src/app.dart
import 'package:material_ui/material_ui.dart'; // các file widget bên dưới cũng import dòng này

class Bookstore extends StatefulWidget {
  const Bookstore({super.key});

  @override
  State<Bookstore> createState() => _BookstoreState();
}

class _BookstoreState extends State<Bookstore> {
  final BookstoreAuth auth = BookstoreAuth(); // (1)

  @override
  void dispose() {
    auth.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      // (1) builder nằm phía trên Navigator: mọi route đều là con cháu của scope.
      builder: (context, child) => BookstoreAuthScope(notifier: auth, child: child!),
      home: const AuthGate(),
    );
  }
}

// lib/src/auth_gate.dart
class AuthGate extends StatelessWidget {
  const AuthGate({super.key});

  @override
  Widget build(BuildContext context) {
    // (2) (6)
    if (BookstoreAuth.of(context).signedIn) return const BookstoreHome();
    return SignInScreen(
      onSignIn: (credentials) async {
        final auth = BookstoreAuth.read(context); // lấy trước await
        final ok = await auth.signIn(credentials.username, credentials.password);
        if (!ok && context.mounted) {
          // widget có thể đã rời cây sau await
          ScaffoldMessenger.of(context).showSnackBar(
            const SnackBar(content: Text('Đăng nhập thất bại')),
          );
        }
      },
    );
  }
}

// lib/src/screens/settings.dart
class SettingsContent extends StatelessWidget {
  const SettingsContent({super.key});

  @override
  Widget build(BuildContext context) {
    return FilledButton(
      // (3) Sample gọi BookstoreAuth.of ở đây; read không ghi SettingsContent vào sổ dependent.
      onPressed: () => BookstoreAuth.read(context).signOut(),
      child: const Text('Sign out'),
    );
  }
}
```

Chuyển thể từ `navigation_and_routing/lib/src/auth.dart`, `app.dart` và `screens/settings.dart`; sample dùng `MaterialApp.router` và không override `dispose` (`Bookstore` sống suốt vòng đời app), bản chuyển thể dùng `MaterialApp` với `home` và thêm `dispose` cho đúng vòng đời của notifier. `SignInScreen` (nhận callback `onSignIn` với `Credentials`) giữ nguyên từ `screens/sign_in.dart`; `BookstoreHome` đại diện cho phần màn hình sách, tác giả, Settings của sample.

**Kết quả**: bấm "Sign out" ở Settings thì `AuthGate` chuyển sang `SignInScreen` ngay frame kế tiếp; `SettingsContent` không build lại vì không phải dependent. Đăng nhập ở `SignInScreen` đưa app về `BookstoreHome` theo cùng đường đi. Sample thật không dùng `AuthGate`: việc chuyển màn hình theo trạng thái đăng nhập giao cho `redirect` của GoRouter, với `refreshListenable: auth` để router chạy lại `redirect` mỗi khi `BookstoreAuth` phát tín hiệu ([8.1.1 GoRouter and Navigator 2.0](../../session_08/navigation/go_router_navigator2.md)); `redirect` cũng đọc trạng thái bằng `BookstoreAuth.of(context)`, nên scope vẫn giữ vai trò như trên.

> [!NOTE]
> Hai chỗ bản chuyển thể khác sample, đều để khớp kiến thức của bài. Thứ nhất, sample gọi `BookstoreAuth.of` (có đăng ký phụ thuộc) ngay trong `onPressed` của nút "Sign out" và trong `onSignIn`; code vẫn chạy, nhưng theo phần 2, từ lần bấm đầu widget đó bị ghi vào sổ dependent và build lại theo mọi lần đổi trạng thái đăng nhập. Thứ hai, sample override `==`/`hashCode` của `BookstoreAuth` theo `_signedIn`; bản rút gọn bỏ đi vì `InheritedNotifier` dùng `!=` giữa notifier cũ và mới để quyết định cả việc chuyển listener lẫn `updateShouldNotify`, nên `==` theo giá trị trên một object mutable có thể khiến hai instance khác nhau bị coi là một. Sample không vướng vì chỉ tạo đúng một instance.

Cặp `of`/`read` chính là ý tưởng của `context.watch<T>()`/`context.read<T>()` trong Provider: `watch` đăng ký phụ thuộc, `read` thì không. Hiểu điểm này thì Provider ở [4.2.1 Provider](../../session_04/state/provider.md) chỉ còn là cú pháp gọn hơn.

### Ví dụ: inject repository không bao giờ đổi

Sample `compass_app` (app lên lịch trình du lịch) đưa các repository (`DestinationRepository`, `ActivityRepository`, `UserRepository`…) xuống cây ở `config/dependencies.dart`, với hai bộ cài đặt chọn theo entrypoint: `main_development.dart` gọi `runApp(MultiProvider(providers: providersLocal, child: const MainApp()))` với repository đọc dữ liệu local, còn `main_staging.dart` dùng `providersRemote` với repository gọi server. Sample dùng Provider (Session 04), vốn xây trên `InheritedWidget`; riêng `AuthRepository` phát tín hiệu khi trạng thái đăng nhập đổi nên được đưa xuống bằng `ChangeNotifierProvider`, tức trường hợp `InheritedNotifier` của phần 6, không thuộc nhóm "không bao giờ đổi". Viết tay thì là một `InheritedWidget` giữ các object này với `updateShouldNotify` trả về `false`, đọc bằng `getInheritedWidgetOfExactType` vì không cần build lại. Trong widget test ([11.1.2 Widget Testing and Golden Tests](../../session_11/testing/widget_golden_testing.md)), chỉ cần bọc widget cần test trong scope chứa bản giả, đúng như cách sample đổi local/remote mà không sửa màn hình nào.

### Ví dụ: scope theo luồng nhiều màn hình

Luồng đăng ký tài khoản gồm ba màn hình (thông tin cơ bản, hồ sơ, xác nhận) dùng chung một bản nháp. Đặt scope ở màn đầu tiên rồi `Navigator.push` màn hình thứ hai thì màn hình thứ hai **không** thấy scope: các route nằm cạnh nhau dưới `Navigator`, không lồng nhau. Hai cách đúng: đặt scope phía trên `Navigator` của luồng (một `Navigator` lồng chỉ cho luồng đăng ký), hoặc bọc scope quanh widget của route mới khi push (`MaterialPageRoute(builder: (_) => SignUpDraftScope(draft: draft, child: const ProfileStepPage()))`).

Sample chính thức `inherited_theme.0.dart` cho thấy cùng hiện tượng với theme: `DefaultTextStyle` bọc `body` của màn đầu không áp dụng cho route được push từ đó, nên sample chụp các theme bằng `InheritedTheme.capture(from: context, to: navigator.context)` trước khi push rồi `themes.wrap(...)` nội dung route mới (phần 8).

## So sánh với các cách tiếp cận khác

| Cách | Ai rebuild khi giá trị đổi | Phù hợp |
|---|---|---|
| Truyền qua constructor | Cả chuỗi từ widget giữ state trở xuống (trừ nhánh `const`) | Dữ liệu chỉ đi 1–2 tầng |
| `InheritedWidget` + `setState` tổ tiên | Chỉ dependent (nếu `child` được giữ nguyên instance) | Dữ liệu môi trường đổi không thường xuyên |
| `InheritedNotifier` | Chỉ dependent; tổ tiên không build lại | Dữ liệu nằm trong một `Listenable` |
| `InheritedModel` | Chỉ dependent có aspect bị đổi | Object lớn, nhiều phần đổi độc lập |
| [Provider (4.2.1)](../../session_04/state/provider.md) | Như `InheritedWidget`, thêm `select` theo phần | Phần lớn app; bọc `InheritedWidget` sẵn, quản lý `dispose` |
| [Riverpod (4.2.2)](../../session_04/state/riverpod.md) | Widget đang `watch` provider đó | State không phụ thuộc vị trí trong cây |

Provider (package `provider` 6.x) xây trực tiếp trên cơ chế này: `InheritedProvider` build ra một `InheritedWidget` private (`_InheritedProviderScope`) với `InheritedElement` tự viết; element đó giữ object, gọi `dispose` khi bị gỡ, và override `updateDependencies`/`notifyDependent` để `select` chỉ báo dependent có phần được chọn đổi, cùng ý tưởng với aspect của `InheritedModel`. Riverpod (`flutter_riverpod` 3.x) chỉ dùng `InheritedWidget` để đưa `ProviderContainer` xuống cây (`ProviderScope` → `UncontrolledProviderScope` → một `InheritedWidget` private); widget `Consumer`/`ConsumerWidget` tự `listen` provider trên container và gọi `markNeedsBuild` khi giá trị đổi, nên việc báo thay đổi không đi qua `notifyClients` và state của Riverpod không gắn vào vị trí trong cây.

**So với `CompositionLocal` của Jetpack Compose** (Android 9.4.2 [Custom Theme (Dimens, Factories, Data)](../../../../knowledge/android/docs/jetpack_compose_ui/theming/custom_theme.md)):

- Giống nhau: truyền giá trị ngầm theo nhánh cây, provider gần nhất thắng, và là cơ chế đứng sau theme (`MaterialTheme.colorScheme` ↔ `Theme.of(context).colorScheme`).
- `compositionLocalOf` gần với `dependOnInheritedWidgetOfExactType`: chỉ nơi đọc `.current` bị recompose. `staticCompositionLocalOf` không theo dõi nơi đọc mà recompose toàn bộ nội dung bên trong provider; Flutter không có biến thể tương đương.
- Khác nhau: Compose định danh bằng một **object key** có giá trị mặc định và so sánh bằng policy của `State`; Flutter định danh bằng **kiểu** của widget, không có mặc định (thiếu scope là `null` hoặc assert), và giao việc so sánh cho `updateShouldNotify` do bạn viết.

## Khi nào nên và không nên dùng

**Nên dùng** `InheritedWidget` (hoặc biến thể) khi:

- Dữ liệu mang tính **môi trường** cho cả một nhánh: theme riêng, cấu hình tenant/brand, định dạng giờ hoặc đơn vị đo người dùng chọn, người dùng hiện tại, quyền truy cập.
- Nhiều widget ở **nhiều tầng khác nhau** cần đọc, và tầng giữa không quan tâm.
- Cần **ghi đè cho một nhánh** (xem trước giao diện, một khu vực dùng theme tối).
- Bạn viết package/widget có thể tái sử dụng và không muốn ép người dùng chọn thư viện state management.

**Không nên dùng** khi:

- Dữ liệu chỉ đi qua 1–2 tầng: tham số constructor rõ ràng hơn và dễ đọc khi review.
- Dữ liệu đổi **liên tục** (vị trí cuộn, tiến trình animation từng frame) và có nhiều dependent: dùng `ValueListenableBuilder`/`AnimatedBuilder` đặt sát chỗ cần vẽ, hoặc cơ chế animation ở [Session 09: Animations](../../session_09/index.md).
- State nghiệp vụ phức tạp (nhiều nguồn, phụ thuộc lẫn nhau, cần cache): dùng giải pháp ở Session 04, vốn đóng gói sẵn những việc tự viết `InheritedWidget` phải làm tay.
- Cần đọc giá trị **bên ngoài cây widget** (repository, isolate): `InheritedWidget` chỉ tra được qua `BuildContext`.

## Sai lầm thường gặp

**1. Gọi `of(context)` trong `initState`.** Assert "was called before initState() completed". Chuyển sang `build`, hoặc sang `didChangeDependencies` nếu cần chạy một việc tốn kém (ví dụ tải dữ liệu theo locale) mỗi khi giá trị đổi:

```dart
@override
void didChangeDependencies() {
  super.didChangeDependencies();
  final locale = Localizations.localeOf(context);
  if (locale != _loadedLocale) {
    _loadedLocale = locale;
    _loadCategories(locale); // chỉ chạy lại khi locale thật sự đổi
  }
}
```

**2. `context` nằm phía trên scope.** Assert "không tìm thấy" dù scope nằm ngay trong code của `build`; cũng là nguyên nhân của lỗi `Scaffold.of() called with a context that does not contain a Scaffold`. Sửa bằng `Builder` hoặc tách widget con (phần 9).

**3. Đặt scope trong một route rồi đọc ở route được push sau.** Route mới nằm cạnh, không nằm dưới route cũ; xem ví dụ "scope theo luồng nhiều màn hình" ở trên.

**4. Sửa object mutable tại chỗ rồi `setState`.**

```dart
// Sai: _event là cùng một object (Event của date_planner có field mutable),
// widget cũ và mới cùng trỏ vào nó.
setState(() => _event.tasks.add(EventTask(text: 'Mang theo áo mưa')));
// updateShouldNotify: event != oldWidget.event  → false, không dependent nào được báo.
```

Số việc còn lại (`remainingTaskCount`) trên dòng sự kiện không cập nhật dù dữ liệu đã đổi. Sửa: tạo object mới mang list mới thay vì sửa tại chỗ (class immutable kèm `copyWith`, xem [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md)), hoặc để một `Listenable` tự phát tín hiệu qua `InheritedNotifier`. Sample `date_planner` đi theo hướng thứ hai: `EventData` là `ChangeNotifier`, sửa `Event` tại chỗ (`updateWith`) rồi gọi `notifyListeners()` sau mỗi lần thêm, sửa, xoá sự kiện; nó được đưa xuống cây bằng `ChangeNotifierProvider` của package `provider` (Session 04) thay cho một `InheritedNotifier` tự viết, cùng nguyên lý: tín hiệu đến từ notifier chứ không từ so sánh widget cũ/mới.

**5. `updateShouldNotify` luôn đúng vì dữ liệu là object mới mỗi lần build.** Ví dụ `HourFormatScope(config: TimeDisplayConfig(use24HourFormat: _use24HourFormat), ...)` với `TimeDisplayConfig` không override `==`: mọi lần tổ tiên build đều làm mọi dependent build lại. Override `==`/`hashCode`, dùng record, hoặc so sánh từng field.

**6. Đọc `MediaQuery.of(context).size` thay cho `MediaQuery.sizeOf(context)`.** Widget build lại theo mọi thay đổi của `MediaQueryData` (phần 7). Thay bằng các hàm `xxxOf` theo aspect. Sample `material_3_demo` có đúng mẫu này: `Home` đọc `MediaQuery.of(context).size.width` trong `didChangeDependencies` để chọn bố cục, nên logic đó chạy lại cả khi chỉ inset bàn phím hay padding đổi; `MediaQuery.widthOf(context)` (từ 3.35) thu hẹp phụ thuộc về đúng chiều rộng.

**7. Tạo object có vòng đời (controller, notifier) ngay trong `build` rồi đưa vào scope.** Mỗi lần build tạo notifier mới, `InheritedNotifier` thấy `notifier` khác và báo hết dependent, còn notifier cũ không được `dispose`. Tạo trong `State` (field hoặc `initState`) và `dispose` trong `dispose`, như `_BookstoreState` ở phần Ví dụ thực tế.

## Lịch sử phát triển

- **Trước Flutter 1.0**: `InheritedWidget` có từ những phiên bản đầu của framework, với API tra cứu `context.inheritFromWidgetOfExactType(Type)` nhận `Type` làm tham số và trả về `InheritedWidget` cần ép kiểu.
- **2018**: thêm `InheritedModel` (PR #19739, 9/2018) để báo theo aspect, và `InheritedNotifier` (PR #23393, 10/2018) để nối `Listenable` vào cơ chế notify, hai nhu cầu lặp lại nhiều và tự cài đặt dễ sai.
- **Cuối 2019** (PR #44189): API chuyển sang generic `dependOnInheritedWidgetOfExactType<T>()`, `dependOnInheritedElement`, `getElementForInheritedWidgetOfExactType<T>()`. Generic cho kiểu trả về đúng mà không cần ép kiểu, và tên mới nói rõ việc **tạo phụ thuộc**, điều mà tên cũ "inheritFrom" che mất. Các API `inheritFrom...` bị deprecate, rồi bị xoá ở **Flutter 2.0** (3/2021, PR #69620, kèm `dart fix` để tự chuyển code).
- **Flutter 3.3** (8/2022): `Directionality` bỏ theo dõi dependent (PR #102336) để tăng tốc build, vì gần như mọi `Text` phụ thuộc nó mà nó hiếm khi đổi.
- **Flutter 3.7** (1/2023): map `_inheritedElements` chuyển sang `PersistentHashMap` (PR #107068), loại bỏ chi phí sao chép map theo bậc hai.
- **Flutter 3.10** (5/2023): `MediaQuery` trở thành `InheritedModel` với các hàm `sizeOf`, `paddingOf`, `viewInsetsOf`… (PR #114459), và `BuildContext` có thêm `getInheritedWidgetOfExactType` (PR #121276). Cả hai cùng hướng tới một mục tiêu: giảm rebuild bằng cách để widget nói chính xác nó phụ thuộc vào cái gì, hoặc không phụ thuộc.

## Kết nối hệ thống

**Tiên quyết:**

- [3.1.1 Stateless and Stateful Widgets](stateless_stateful.md): `BuildContext` là `Element`, `setState` và dirty list, lifecycle `State` (`initState`, `didChangeDependencies`, `dispose`), `mounted`.

**Liên quan:**

- [3.1.3 Responsive and Adaptive Layout](responsive_adaptive_layout.md): dùng `MediaQuery.sizeOf`, `LayoutBuilder` cho bố cục theo kích thước.
- [3.2.1 Material 3 and Cupertino Styling](../styling/material_cupertino_styling.md): `Theme`, `ThemeData`, `ThemeExtension`, ghi đè theme cục bộ.
- [3.2.3 Localization and Internationalization](../styling/localization_i18n.md): `Localizations` và `AppLocalizations.of(context)`.
- [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md): `==`/`hashCode` và immutability, quyết định `updateShouldNotify` đúng hay sai.
- Android 9.4.2 [Custom Theme (Dimens, Factories, Data)](../../../../knowledge/android/docs/jetpack_compose_ui/theming/custom_theme.md): `CompositionLocal` trong Compose.

**Học tiếp:**

- [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md): `Listenable` dùng với `InheritedNotifier`.
- [4.2.1 Provider](../../session_04/state/provider.md) và [4.2.2 Riverpod](../../session_04/state/riverpod.md): giải pháp state management xây trên (hoặc đi qua) cơ chế này.
- [10.1.1 Three Trees: Widget, Element, RenderObject](../../session_10/internals/three_trees_rendering.md): cây Element, `mount`/`activate`/`deactivate`, nơi `_inheritedElements` được dựng.
- [10.2.2 Build Cost Optimization and Const](../../session_10/performance/build_optimization_const.md): đo và giảm rebuild.

## Developer Curiosity Checklist

- Vì sao tra cứu `Theme.of(context)` không phải đi ngược lên từng tầng cây, còn `Navigator.of(context)` thì có?
- `updateShouldNotify` được gọi trên widget cũ hay mới, và nếu nó trả về `false` thì chuyện gì không xảy ra?
- Trong luồng notify, vì sao `EventRow` không build lại dù `HourFormatScope` (tổ tiên của nó) vừa build lại?
- Viết `InheritedNotifier` mà tạo `ValueNotifier` mới trong `build` thì hậu quả là gì?
- Tại sao `MediaQuery.of(context).size` làm widget build lại liên tục khi bàn phím trượt lên, còn `MediaQuery.sizeOf(context)` thì không?
- Vì sao đặt một `InheritedWidget` bên trong màn hình A rồi `Navigator.push` sang màn hình B thì màn hình B không nhìn thấy scope đó?

## Tham khảo

- [InheritedWidget class](https://api.flutter.dev/flutter/widgets/InheritedWidget-class.html): quy ước `of`/`maybeOf`, ví dụ `FrogColor`, lỗi context phía trên scope.
- [BuildContext.dependOnInheritedWidgetOfExactType](https://api.flutter.dev/flutter/widgets/BuildContext/dependOnInheritedWidgetOfExactType.html), [BuildContext.getInheritedWidgetOfExactType](https://api.flutter.dev/flutter/widgets/BuildContext/getInheritedWidgetOfExactType.html).
- [InheritedNotifier class](https://api.flutter.dev/flutter/widgets/InheritedNotifier-class.html), [InheritedModel class](https://api.flutter.dev/flutter/widgets/InheritedModel-class.html), [MediaQuery.sizeOf](https://api.flutter.dev/flutter/widgets/MediaQuery/sizeOf.html).
- Source framework (Flutter 3.50): [framework.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/lib/src/widgets/framework.dart) (`Element._updateInheritance`, `dependOnInheritedElement`, `ProxyElement.update`, `InheritedElement.updated`/`notifyClients`, `StatefulElement.performRebuild`), [inherited_model.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/lib/src/widgets/inherited_model.dart), [inherited_notifier.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/lib/src/widgets/inherited_notifier.dart), [media_query.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/lib/src/widgets/media_query.dart), [basic.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/lib/src/widgets/basic.dart) (`_UbiquitousInheritedElement`).
- Sample chính thức trong `packages/flutter/examples/api` (Flutter 3.50): [inherited_model.0.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/examples/api/lib/widgets/inherited_model/inherited_model.0.dart), [inherited_notifier.0.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/examples/api/lib/widgets/inherited_notifier/inherited_notifier.0.dart), [inherited_theme.0.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/examples/api/lib/widgets/inherited_theme/inherited_theme.0.dart) (`InheritedTheme.capture`/`wrap` cho route được push).
- [flutter/samples](https://github.com/flutter/samples), nguồn của các ví dụ trong bài:
  - `navigation_and_routing`: [lib/src/auth.dart](https://github.com/flutter/samples/blob/main/navigation_and_routing/lib/src/auth.dart) (`BookstoreAuth`, `BookstoreAuthScope`), [lib/src/app.dart](https://github.com/flutter/samples/blob/main/navigation_and_routing/lib/src/app.dart) (scope trong `MaterialApp.router` `builder`, `redirect` và `refreshListenable`), [lib/src/screens/settings.dart](https://github.com/flutter/samples/blob/main/navigation_and_routing/lib/src/screens/settings.dart), [lib/src/screens/sign_in.dart](https://github.com/flutter/samples/blob/main/navigation_and_routing/lib/src/screens/sign_in.dart).
  - `date_planner`: [lib/event.dart](https://github.com/flutter/samples/blob/main/date_planner/lib/event.dart) (`Event`, `dateFormated`), [lib/event_row.dart](https://github.com/flutter/samples/blob/main/date_planner/lib/event_row.dart), [lib/event_list.dart](https://github.com/flutter/samples/blob/main/date_planner/lib/event_list.dart), [lib/event_data.dart](https://github.com/flutter/samples/blob/main/date_planner/lib/event_data.dart) (`EventData`, `Period`), [lib/main.dart](https://github.com/flutter/samples/blob/main/date_planner/lib/main.dart).
  - `form_app`: [lib/src/sign_in_http.dart](https://github.com/flutter/samples/blob/main/form_app/lib/src/sign_in_http.dart), [lib/src/form_widgets.dart](https://github.com/flutter/samples/blob/main/form_app/lib/src/form_widgets.dart) (`GlobalKey<FormState>`).
  - `compass_app`: [app/lib/config/dependencies.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/config/dependencies.dart) (`providersLocal`, `providersRemote`), [app/lib/main_development.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/main_development.dart), [app/lib/main_staging.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/main_staging.dart).
  - `material_3_demo`: [lib/main.dart](https://github.com/flutter/samples/blob/main/material_3_demo/lib/main.dart) (`_AppState` truyền tham số vào `Home`), [lib/src/home.dart](https://github.com/flutter/samples/blob/main/material_3_demo/lib/src/home.dart) (`MediaQuery.of(context).size.width` trong `didChangeDependencies`).
- [Simple app state management](https://docs.flutter.dev/data-and-backend/state-mgmt/simple): vị trí của `InheritedWidget`, `InheritedNotifier`, `InheritedModel` so với `provider`.
- [Flutter 3.10.0 release notes](https://docs.flutter.dev/release/release-notes/release-notes-3.10.0): "MediaQuery as InheritedModel" (#114459), "Add getInheritedWidgetOfExactType to BuildContext" (#121276).
- Pull request: [#107068](https://github.com/flutter/flutter/pull/107068) (PersistentHashMap), [#102336](https://github.com/flutter/flutter/pull/102336) (Directionality), [#44189](https://github.com/flutter/flutter/pull/44189) (đổi sang dependOn generic), [#69620](https://github.com/flutter/flutter/pull/69620) (xoá API inheritFrom).
- [Locally scoped data with CompositionLocal](https://developer.android.com/develop/ui/compose/compositionlocal): đối chiếu với Compose.
