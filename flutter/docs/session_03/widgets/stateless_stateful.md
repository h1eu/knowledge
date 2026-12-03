---
id: flutter.widgets.stateless_stateful
title: Stateless and Stateful Widgets
summary: Widget là mô tả bất biến cho một phần UI, được tạo lại mỗi lần build; StatelessWidget dựng UI chỉ từ cấu hình của nó và dữ liệu đọc qua BuildContext, còn StatefulWidget gắn với một State sống cùng Element ở một vị trí trong cây, giữ dữ liệu thay đổi được và báo framework build lại bằng setState. Bài giải thích BuildContext là Element, vòng đời của State, cơ chế setState qua BuildOwner, Keys và const.
status: published
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 30 phút
tags: [flutter, session-03, widget, stateless-widget, stateful-widget, state-lifecycle, set-state, build-context, keys, element-tree]
prerequisites: [flutter.dart.classes_mixins_sealed, flutter.async.futures_async_await]
related: [flutter.widgets.inherited_widget, flutter.widgets.responsive_adaptive_layout, flutter.async.streams, flutter.dart.dart_for_kotlin_devs]
learning_outcomes:
  - Giải thích được vì sao widget là cấu hình bất biến được tạo lại liên tục, BuildContext chính là Element giữ vị trí trong cây, và vì sao StatefulWidget tách thành hai object Widget và State.
  - Triển khai được State theo đúng vòng đời, gồm khởi tạo trong initState, phản ứng với cấu hình mới trong didUpdateWidget, giải phóng tài nguyên trong dispose và kiểm tra mounted sau await.
  - Giải thích được luồng setState từ markNeedsBuild, dirty list của BuildOwner tới frame tiếp theo, và vì sao nhiều lần setState trong một frame chỉ gây một lần rebuild.
  - Debug được lỗi state bị lệch sang item khác khi xoá hoặc sắp xếp danh sách, bằng cách chọn đúng loại Key và đặt Key đúng chỗ.
  - Thiết kế được cây widget, gồm chọn Stateless hay Stateful, đặt state ở widget cha chung thấp nhất (lifting state up) và dùng const để cắt phạm vi rebuild.
knowledge_gap: >
  Không hiểu widget chỉ là cấu hình còn state sống ở Element theo vị trí khiến developer lưu dữ liệu trong field của StatelessWidget rồi thấy UI không đổi,
  copy widget.x vào State trong initState rồi màn hình hiển thị dữ liệu cũ khi cha truyền giá trị mới,
  gọi setState sau await khi màn hình đã đóng, quên huỷ Timer hay StreamSubscription trong dispose gây rò rỉ bộ nhớ,
  và xoá một dòng trong danh sách thì checkbox hay text đang gõ "nhảy" sang dòng khác vì thiếu Key.
---

# Stateless and Stateful Widgets

## Vấn đề cần giải quyết

UI phải phản ánh dữ liệu đang thay đổi. View system của Android làm việc này theo kiểu **mệnh lệnh** (imperative): giữ tham chiếu `TextView` rồi gọi `setText()` ở mọi chỗ dữ liệu đổi, quên một chỗ là UI lệch dữ liệu. Flutter, giống Jetpack Compose, chọn kiểu **khai báo** (declarative): bạn mô tả "với dữ liệu này, UI trông thế này"; dữ liệu đổi thì tạo mô tả mới, framework so với cái đang hiển thị và chỉ sửa phần khác. Cách này đặt ra ba câu hỏi:

1. Mô tả UI bị tạo lại liên tục, vậy dữ liệu cần **sống lâu hơn một lần vẽ** (text đang gõ, checkbox đã tích, kết nối realtime) nằm ở đâu?
2. Dữ liệu đổi thì ai quyết định vẽ lại phần nào, lúc nào?
3. Danh sách đổi thứ tự hoặc mất một phần tử thì framework biết dòng nào là dòng nào bằng cách nào?

Hiểu sai sẽ gặp lỗi như đoạn dưới: biên dịch được (analyzer chỉ cảnh báo `must_be_immutable`), nhưng bấm nút thì con số không bao giờ đổi.

```dart
// tap_counter.dart: phản ví dụ (bộ đếm của app mẫu `flutter create`, viết sai)
class TapCounter extends StatelessWidget {
  TapCounter({super.key});

  int counter = 0; // field có thể đổi trong một widget

  @override
  Widget build(BuildContext context) {
    return TextButton(
      onPressed: () => counter++, // dữ liệu đổi, nhưng không ai báo framework build lại
      child: Text('Đã bấm $counter lần'),
    );
  }
}
```

## Sau khi học xong

- Giải thích được vì sao widget là cấu hình bất biến được tạo lại liên tục, BuildContext chính là Element giữ vị trí trong cây, và vì sao StatefulWidget tách thành hai object Widget và State.
- Triển khai được State theo đúng vòng đời, gồm khởi tạo trong initState, phản ứng với cấu hình mới trong didUpdateWidget, giải phóng tài nguyên trong dispose và kiểm tra mounted sau await.
- Giải thích được luồng setState từ markNeedsBuild, dirty list của BuildOwner tới frame tiếp theo, và vì sao nhiều lần setState trong một frame chỉ gây một lần rebuild.
- Debug được lỗi state bị lệch sang item khác khi xoá hoặc sắp xếp danh sách, bằng cách chọn đúng loại Key và đặt Key đúng chỗ.
- Thiết kế được cây widget, gồm chọn Stateless hay Stateful, đặt state ở widget cha chung thấp nhất (lifting state up) và dùng const để cắt phạm vi rebuild.

## Stateless and Stateful Widgets là gì?

**Widget** là một mô tả **bất biến** (immutable) cho một phần UI, được tạo lại mỗi lần build. `StatelessWidget` dựng UI chỉ từ cấu hình của chính nó và dữ liệu đọc qua `BuildContext`; `StatefulWidget` gắn với một object `State` sống cùng **Element** ở một vị trí trong cây, giữ dữ liệu thay đổi được và báo framework build lại bằng `setState`.

**Mental model: bản vẽ và căn phòng.** Widget là **bản vẽ**: rẻ, vẽ mới mỗi lần build rồi bỏ đi. Element là **căn phòng thật** ở một vị trí cố định; có bản vẽ mới thì phòng chỉ sửa chỗ khác. `State` là **đồ đạc trong phòng**: đổi bản vẽ không mất đồ đạc, chỉ khi phòng bị phá (Element bị gỡ khỏi cây) đồ đạc mới mất. Key là **số phòng**: khi các phòng đổi chỗ, số phòng cho biết đồ đạc nào thuộc phòng nào.

## Cách hoạt động

### 1. Widget: bản vẽ bất biến và widget tree

Mọi thứ trên màn hình đều là widget: chữ (`Text`), khoảng cách (`Padding`), bố cục (`Row`), cả màn hình (`Scaffold`). Widget lồng nhau tạo thành **widget tree (cây widget)**; Flutter ưu tiên **ghép** (composition) widget nhỏ thay vì kế thừa một view lớn.

- **Bất biến**: class `Widget` có annotation `@immutable`, mọi field phải `final`. Muốn UI khác thì tạo widget mới.
- **Nhẹ, tạo lại liên tục**: mỗi lần `build()` chạy, nó trả về cây widget **mới hoàn toàn**; phần đắt là layout và paint, và framework chỉ làm lại phần thật sự đổi.
- **So sánh theo danh tính**: `Widget.operator ==` bị khoá (`@nonVirtual`) và là phép so `identical`; framework không so từng field (mục 8 dựa trên điều này).

`build()` phải gần như một hàm thuần: không gọi API hay ghi dữ liệu, vì framework có thể gọi nó nhiều lần mỗi giây.

### 2. Element và BuildContext: vị trí trong cây

Widget bị bỏ sau mỗi lần build, nên cần thứ sống lâu hơn để giữ cấu trúc UI: **Element**. Widget xuất hiện lần đầu ở một vị trí thì framework gọi `widget.createElement()` và `mount` Element đó; Element sống tới khi vị trí ấy bị gỡ khỏi cây và giữ `State`. Chỉ widget vẽ trực tiếp (`RenderObjectWidget` như `Padding`, `RichText`) mới tạo **RenderObject** (đối tượng đo, đặt vị trí, vẽ); `StatelessWidget` và `StatefulWidget` chỉ có Element, và Element đó gọi `build()` để lấy widget con.

```mermaid
flowchart TB
    subgraph W["Widget tree"]
        W1["SectionTitle"] --> W2["Padding"] --> W3["Text"] --> W4["RichText"]
    end
    subgraph E["Element tree"]
        E1["StatelessElement"] --> E2["SingleChildRenderObjectElement"] --> E3["StatelessElement"] --> E4["MultiChildRenderObjectElement"]
    end
    subgraph R["RenderObject tree"]
        R2["RenderPadding"] --> R4["RenderParagraph"]
    end
    W1 -.-> E1
    W2 -.-> E2
    W3 -.-> E3
    W4 -.-> E4
    E2 -.-> R2
    E4 -.-> R4
```
<!-- dd: flutter-three-trees-overview -->

`Text` là `StatelessWidget` build ra `RichText`, và `RichText` mới tạo `RenderParagraph`.

**`BuildContext` chính là Element.** Trong `framework.dart`, `abstract class Element ... implements BuildContext`; tham số `context` của `build()` là Element của widget đang build, nhìn qua một interface hẹp hơn. Hệ quả:

- `context` là **vị trí của widget này**. `Theme.of(context)` đi ngược lên từ vị trí đó để tìm tổ tiên gần nhất; cơ chế này thuộc [3.1.2 InheritedWidget](inherited_widget.md).
- `context` của một widget nằm **trên** những widget nó vừa tạo trong `build()`, nên không tìm thấy chúng khi tra ngược lên (cách lấy context nằm dưới, `Builder`, cũng ở 3.1.2).
- Element bị gỡ thì context hết hiệu lực; `context.mounted` (từ Flutter 3.7) cho biết điều đó.

Chi tiết ba cây thuộc [10.1.1 Three Trees: Widget, Element, RenderObject](../../session_10/internals/three_trees_rendering.md).

### 3. StatelessWidget: UI là hàm của cấu hình

`StatelessWidget` không có dữ liệu riêng thay đổi theo thời gian: UI chỉ phụ thuộc field do cha truyền vào và dữ liệu đọc qua `context`. `StatelessElement` gọi `widget.build(this)` khi:

1. Widget được chèn vào cây lần đầu.
2. Cha build lại và đưa vào vị trí này một widget **khác instance** (kể cả khi mọi field giống hệt).
3. Một `InheritedWidget` nó đã đọc qua `context` thay đổi (3.1.2).

"Stateless" không có nghĩa là không bao giờ build lại, mà là widget **không tự yêu cầu** build lại.

#### Ví dụ: nhãn tag của điểm đến du lịch

**Bài toán:** app đặt chuyến du lịch `compass_app` hiển thị trên mỗi điểm đến các nhãn như "Beach", "Hiking", "Skiing", mỗi nhãn có icon riêng và màu theo theme. Tên tag do cha truyền, icon suy ra từ tên, màu lấy từ theme: không có dữ liệu riêng, nên là `StatelessWidget`.

**Code:**

```dart
// tag_chip.dart
import 'package:material_ui/material_ui.dart';

class TagChip extends StatelessWidget {
  const TagChip({super.key, required this.tag});

  final String tag; // cấu hình duy nhất, do cha truyền vào

  @override
  Widget build(BuildContext context) {
    // Theme.of đọc ColorScheme từ vị trí của widget này trong cây (cơ chế ở 3.1.2)
    final colors = Theme.of(context).colorScheme;
    return DecoratedBox(
      decoration: BoxDecoration(
        color: colors.secondaryContainer,
        borderRadius: BorderRadius.circular(10),
      ),
      child: Padding(
        padding: const EdgeInsets.symmetric(horizontal: 6, vertical: 2),
        child: Row(
          mainAxisSize: MainAxisSize.min,
          children: [
            Icon(_iconFrom(tag), size: 12, color: colors.onSecondaryContainer),
            const SizedBox(width: 4),
            Text(tag, style: Theme.of(context).textTheme.labelSmall),
          ],
        ),
      ),
    );
  }

  IconData _iconFrom(String tag) => switch (tag) {
        'Beach' => Icons.beach_access_outlined,
        'Hiking' => Icons.hiking,
        'Skiing' => Icons.downhill_skiing_outlined,
        'City' => Icons.location_city_outlined,
        _ => Icons.label_outlined,
      };
}
```

Chuyển thể từ `compass_app/app/lib/ui/core/ui/tag_chip.dart`. Bản gốc lấy màu từ `TagChipTheme` (một `ThemeExtension`, học ở 3.2.1) và thêm hiệu ứng blur; ở đây rút gọn về `ColorScheme`.

Từ Flutter 3.50, `package:flutter/material.dart` bị deprecate; widget Material (`Theme`, `Icons`, `ListTile`…) import từ package `material_ui` (có từ 3.47). Việc tách này và `ThemeData` được học ở [3.2.1 Material 3 and Cupertino Styling](../styling/material_cupertino_styling.md).

**Kết quả:** truyền `tag: 'Hiking'` thì nhãn hiện icon người leo núi và chữ "Hiking" trên nền `secondaryContainer`; chuyển app sang dark mode thì nhãn tự đổi màu (trường hợp 3), không cần code thêm.

### 4. StatefulWidget và State: vì sao tách hai object

Dữ liệu **tự thay đổi** (số lần đã bấm, text đang gõ) không thể nằm trong widget, vì widget bất biến và bị tạo lại mỗi lần cha build. Flutter tách làm hai:

- **`StatefulWidget`**: vẫn là bản vẽ bất biến chứa cấu hình từ cha; việc duy nhất là `createState()`.
- **`State<T>`**: object có thể thay đổi, chứa dữ liệu cục bộ và hàm `build()`. Nó được tạo **một lần** cùng Element và sống cùng Element đó.

Constructor của `StatefulElement` gọi `widget.createState()` rồi gán `state._element = this`, `state._widget = widget`. Từ đó `state.widget` luôn trỏ tới **widget mới nhất** ở vị trí này (cha build lại chỉ đổi tham chiếu này), `state.context` là Element, và `State` chỉ mất khi Element bị gỡ vĩnh viễn.

> [!NOTE]
> Compose lưu `remember { mutableStateOf(0) }` trong slot table theo **vị trí gọi**; Flutter lưu dữ liệu trong `State` theo **vị trí trong cây**. Cả hai dựa trên vị trí, nên đều cần key khi danh sách đổi thứ tự (mục 7). Khác biệt: Compose tự theo dõi nơi đọc `MutableState`, còn Flutter chỉ build lại khi bạn gọi `setState` (mục 6). Xem [Remember and Recomposition](../../../../knowledge/android/docs/jetpack_compose_ui/remember_and_recomposition.md).

#### Ví dụ: ô màu giữ số lần bấm khi cha đổi màu

**Bài toán:** một ô vuông hiển thị số lần được bấm. Màu ô do màn hình cha truyền vào và đổi khi người dùng bấm "Đổi màu"; số lần bấm phải giữ nguyên khi cha build lại với màu mới.

**Luồng chạy:**

1. Lần đầu, framework tạo `StatefulElement` và gọi `createState()`; `_count` bằng 0.
2. Bấm vào ô: `setState` tăng `_count`, State build lại.
3. Bấm "Đổi màu": cha tạo một `ColoredWidgetsList` **mới** với `color` khác. Cùng kiểu, cùng key, nên framework giữ Element và `State` cũ, chỉ gán `state.widget` mới.
4. `build()` đọc `widget.color` mới và `_count` cũ.

```mermaid
sequenceDiagram
    participant Page as _ColorPageState
    participant El as StatefulElement
    participant St as ColoredWidgetsListState
    Page->>El: (1) ColoredWidgetsList(color: red)
    El->>St: (1) createState() → _count = 0
    Note over St: (2) Bấm ô → setState() → _count = 1
    Page->>El: (3) ColoredWidgetsList(color: pink) mới
    El->>St: (3) Cùng type & key → giữ State, gán widget mới
    El->>St: (4) build() → widget.color = pink, _count = 1
```

**Code:**

```dart
// colored_widgets_list.dart
import 'package:material_ui/material_ui.dart';

class ColoredWidgetsList extends StatefulWidget {
  const ColoredWidgetsList({super.key, required this.color});

  final Color color; // cấu hình từ cha, có thể khác ở mỗi lần cha build

  @override
  State<ColoredWidgetsList> createState() => ColoredWidgetsListState(); // (1)
}

class ColoredWidgetsListState extends State<ColoredWidgetsList> {
  int _count = 0; // (1) dữ liệu sống cùng Element, không mất khi widget được tạo lại

  @override
  Widget build(BuildContext context) {
    // (4) widget luôn là cấu hình mới nhất, _count là state được giữ lại
    return Container(
      width: 100,
      height: 100,
      color: widget.color,
      child: TextButton(
        onPressed: () => setState(() => _count++), // (2)
        child: Text('$_count', style: const TextStyle(color: Colors.white, fontSize: 24)),
      ),
    );
  }
}

class ColorPage extends StatefulWidget {
  const ColorPage({super.key});

  @override
  State<ColorPage> createState() => _ColorPageState();
}

class _ColorPageState extends State<ColorPage> {
  int _colorIndex = 0;

  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisSize: MainAxisSize.min,
      children: [
        ColoredWidgetsList(color: Colors.primaries[_colorIndex]), // (3) instance mới mỗi lần build
        TextButton(
          onPressed: () => setState(() {
            _colorIndex = (_colorIndex + 1) % Colors.primaries.length; // (3)
          }),
          child: const Text('Đổi màu'),
        ),
      ],
    );
  }
}
```

Chuyển thể từ examples/api của Flutter: `examples/api/lib/foundation/key/value_key.0.dart` (`ColoredWidgetsList`); `ColorPage` là phần thêm vào để cha đổi cấu hình.

**Kết quả:** bấm ô một lần (hiện 1), rồi bấm "Đổi màu": ô chuyển từ đỏ sang hồng và vẫn hiện 1. Nếu cấu hình mới đòi state phải đổi theo (vd mỗi màu đếm lại từ 0), đó là việc của `didUpdateWidget` (mục 5) hoặc Key (mục 7).

### 5. Vòng đời của State

Debug mode theo dõi vòng đời bằng enum `_StateLifecycle` (`created`, `initialized`, `ready`, `defunct`) và báo lỗi khi gọi sai thời điểm.

| Method | Framework gọi khi | Dùng để |
|---|---|---|
| `createState()` | `StatefulElement` được tạo, một lần | Trả về `State` mới, không thêm logic (lint `no_logic_in_create_state`) |
| `initState()` | Ngay sau khi Element mount, một lần | Tạo controller, subscription, Timer; lấy giá trị ban đầu từ `widget` |
| `didChangeDependencies()` | Ngay sau `initState`, và khi InheritedWidget đã đọc thay đổi | Việc tốn kém phụ thuộc `Theme`, `MediaQuery`, `Localizations` |
| `build()` | Lần đầu, sau `setState`, `didUpdateWidget`, `didChangeDependencies` | Trả về cây widget, không side effect |
| `didUpdateWidget(old)` | Cha đưa widget mới vào cùng vị trí (`canUpdate` đúng) | So `oldWidget` với `widget`, đổi subscription hay controller nếu cần |
| `deactivate()` | Element bị gỡ khỏi cây, có thể tạm thời | Hiếm khi cần |
| `activate()` | Element bị gỡ rồi gắn lại trong **cùng frame** (nhờ `GlobalKey`) | Lấy lại tài nguyên đã nhả trong `deactivate` |
| `dispose()` | Element bị gỡ vĩnh viễn, ở **cuối frame** | Huỷ Timer, `StreamSubscription`, controller, listener |
| `reassemble()` | Mỗi lần hot reload, chỉ debug | Hiếm khi cần |

Các quy tắc lấy từ `framework.dart`:

- **`initState` và `didUpdateWidget` không được `async`**: trả về `Future` thì debug báo lỗi. Muốn tải dữ liệu, gọi một hàm async riêng mà không `await`.
- **Không đọc InheritedWidget trong `initState`**: `dependOnInheritedWidgetOfExactType` khi State còn `created` sẽ báo lỗi; đọc trong `didChangeDependencies` hoặc `build`.
- **Sau `didUpdateWidget` luôn có `build`**: `StatefulElement.update` gọi `didUpdateWidget` rồi `rebuild(force: true)`, nên `setState` trong đó là thừa.
- **`dispose` chạy ở cuối frame**: Element bị gỡ vào danh sách inactive (`deactivate` chạy ngay); `BuildOwner.finalizeTree()` mới unmount và gọi `dispose`. Khoảng trễ này cho phép `GlobalKey` dời subtree mà không mất `State`.
- **`mounted` là `_element != null`**: sau `dispose`, `mounted` là `false` và `context` không dùng được nữa.
- **Gọi `super`** (`@mustCallSuper`): `super.initState()` ở đầu, `super.dispose()` ở cuối.

```mermaid
stateDiagram-v2
    [*] --> created: (1) createState()
    created --> initialized: (2) initState()
    initialized --> ready: (3) didChangeDependencies()<br/>→ build()
    ready --> ready: (4) setState / didUpdateWidget /<br/>didChangeDependencies → build()
    ready --> inactive: (5) deactivate()
    inactive --> ready: (6) activate()<br/>(trong cùng frame)
    inactive --> defunct: (7) dispose()<br/>(ở cuối frame)
    defunct --> [*]
```

`inactive` là trạng thái của Element, vẽ riêng để thấy khoảng giữa `deactivate` và `dispose`.

#### Ví dụ: tự viết lõi của StreamBuilder để hiển thị cảm biến gia tốc

**Bài toán:** màn hình `EventChannelDemo` của sample `platform_channels` hiển thị số đo cảm biến gia tốc từ `Accelerometer.readings`, một `Stream` đi qua `EventChannel` từ native. Sample dùng `StreamBuilder`; để thấy vòng đời mà `StreamBuilder` giấu đi, ta viết lại phần lõi của nó: widget nhận `stream` từ cha, phải mở subscription khi xuất hiện, **đổi subscription** khi cha truyền stream khác, đóng khi biến mất. `StreamSubscription` được học ở [1.3.2 Streams](../../session_01/async/streams.md).

**Luồng chạy:**

1. Framework gọi `createState()`.
2. `initState()` đăng ký `widget.stream` (stream A).
3. `build()` lần đầu: chưa có giá trị, hiện "No Data Available".
4. Mỗi sự kiện: `setState` lưu giá trị mới, widget build lại.
5. Cha truyền stream khác (stream B): framework gọi `didUpdateWidget(oldWidget)`; widget huỷ subscription cũ, đăng ký stream mới, rồi framework tự gọi `build()`.
6. Widget bị gỡ: cuối frame, `dispose()` huỷ subscription.

```mermaid
sequenceDiagram
    participant Parent as EventChannelDemo
    participant St as _LatestValueBuilderState
    participant S as Stream
    Parent->>St: (1) createState()
    St->>S: (2) initState() → streamA.listen()
    St->>St: (3) build() → "No Data Available"
    S-->>St: (4) Sự kiện mới → setState() → build()
    Parent->>St: (5) didUpdateWidget(old) với streamB
    St->>S: (5) cancel A, listen B
    St->>St: (5) framework tự gọi build()
    Parent->>St: (6) Gỡ khỏi cây → cuối frame dispose()
    St->>S: (6) cancel B
```

**Code:**

```dart
// latest_value_builder.dart
import 'dart:async';

import 'package:flutter/widgets.dart';

class LatestValueBuilder<T> extends StatefulWidget {
  const LatestValueBuilder({
    super.key,
    required this.stream,
    required this.builder,
  });

  final Stream<T> stream;
  final Widget Function(BuildContext context, T? latest) builder;

  @override
  State<LatestValueBuilder<T>> createState() => _LatestValueBuilderState<T>(); // (1)
}

class _LatestValueBuilderState<T> extends State<LatestValueBuilder<T>> {
  StreamSubscription<T>? _subscription;
  T? _latest;

  @override
  void initState() {
    super.initState();
    _subscribe(); // (2)
  }

  @override
  void didUpdateWidget(LatestValueBuilder<T> oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (oldWidget.stream != widget.stream) {
      _subscription?.cancel(); // (5) bỏ stream cũ
      _latest = null; // không cần setState: framework luôn build sau didUpdateWidget
      _subscribe();
    }
  }

  void _subscribe() {
    _subscription = widget.stream.listen(
      (value) => setState(() => _latest = value), // (4)
    );
  }

  @override
  void dispose() {
    _subscription?.cancel(); // (6) không huỷ thì stream còn gọi setState sau khi State đã chết
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => widget.builder(context, _latest); // (3)(4)
}
```

Cách dùng trong `EventChannelDemo`:

```dart
// event_channel_demo.dart
LatestValueBuilder<AccelerometerReadings>(
  stream: Accelerometer.readings,
  builder: (context, reading) => reading == null
      ? const Text('No Data Available')
      : Text('x axis: ${reading.x.toStringAsFixed(3)}'),
)
```

Chuyển thể từ `platform_channels/lib/src/event_channel_demo.dart` và `platform_channels/lib/src/accelerometer_event_channel.dart`; phần lõi rút gọn từ `_StreamBuilderBaseState` trong `packages/flutter/lib/src/widgets/async.dart` (Flutter 3.50).

**Kết quả:** số đo trục x cập nhật liên tục; khi cha truyền stream khác, widget về "No Data Available" rồi hiện giá trị của stream mới, không còn sự kiện nào của stream cũ lọt vào. Xoá thân `didUpdateWidget`: widget vẫn nghe stream cũ, vì `State` được giữ lại và `initState` không chạy lần nữa. Lưu ý `Accelerometer.readings` là getter tạo stream **mới** mỗi lần gọi (`receiveBroadcastStream().map(...)`), nên mỗi lần `EventChannelDemo` build lại, `didUpdateWidget` thấy stream khác và đăng ký lại kênh; cha build lại thường xuyên thì giữ stream trong một field của State cha. `StreamBuilder` thật làm đúng các bước đăng ký, đổi và huỷ subscription trên, xử lý thêm `onError`, `onDone`, và khi đổi stream thì **giữ** dữ liệu cũ trong `AsyncSnapshot` (chỉ chuyển `connectionState` sang `none` rồi `waiting`) thay vì xoá như `LatestValueBuilder`.

### 6. setState: từ một lần chạm tới frame mới

`setState` không vẽ lại ngay. Nó chạy callback để đổi dữ liệu, rồi **đánh dấu** Element là dirty (cần build lại); việc build xảy ra ở frame kế tiếp. Luồng dưới đây đối chiếu với `framework.dart` và `binding.dart` của Flutter 3.50:

1. Người dùng chạm nút; `onPressed` gọi `setState(fn)`.
2. `setState` chạy `fn` **đồng bộ, ngay lập tức**: khi `setState` trả về, dữ liệu đã đổi. Debug mode kiểm tra State đã `dispose` chưa và `fn` có trả `Future` không.
3. `setState` gọi `_element!.markNeedsBuild()`. Element **đã dirty** (hoặc không còn active) thì hàm này trả về ngay.
4. Nếu chưa, Element đặt `_dirty = true` và gọi `BuildOwner.scheduleBuildFor(element)`.
5. Nếu đây là Element dirty đầu tiên kể từ lần `buildScope` trước, `scheduleBuildFor` gọi `onBuildScheduled` (`WidgetsBinding._handleBuildScheduled` → `ensureVisualUpdate()` → `scheduleFrame()` xin engine một frame); sau đó Element được thêm vào **dirty list** (`_dirtyElements` của `BuildScope` chứa nó).
6. Handler kết thúc, event loop chạy tiếp; `setState` khác trước frame sau chỉ gộp vào dirty list.
7. Tới vsync, engine gọi `handleBeginFrame` (animation tick) rồi `handleDrawFrame`, dẫn tới `WidgetsBinding.drawFrame()`.
8. `drawFrame` gọi `buildOwner.buildScope(rootElement)`: dirty list được **sắp xếp theo độ sâu** (cha trước con), rồi `rebuild()` từng Element còn dirty.
9. `StatefulElement.performRebuild()` gọi `state.build(context)`, nhận widget con mới.
10. `updateChild` so widget con mới với Element con hiện tại: cùng instance thì bỏ qua; `Widget.canUpdate` đúng (cùng `runtimeType` và `key`) thì cập nhật Element cũ và đi tiếp xuống (widget vẽ trực tiếp gọi `updateRenderObject`, đánh dấu cần layout hoặc paint); sai thì gỡ Element cũ, tạo Element mới.
11. `RendererBinding.drawFrame` chạy `flushLayout`, `flushCompositingBits`, `flushPaint`, rồi `compositeFrame` gửi scene cho engine.
12. `buildOwner.finalizeTree()` unmount Element bị gỡ ở bước 10 và gọi `dispose()` cho `State` của chúng; engine rasterize scene và frame hiện lên.

```mermaid
sequenceDiagram
    participant H as onPressed
    participant St as State
    participant El as StatefulElement
    participant BO as BuildOwner
    participant WB as WidgetsBinding
    participant En as Engine
    H->>St: (1) setState(fn)
    St->>St: (2) chạy fn() đồng bộ, dữ liệu đổi ngay
    St->>El: (3) markNeedsBuild(), đã dirty thì return
    El->>BO: (4) _dirty = true, scheduleBuildFor(element)
    BO->>WB: (5) onBuildScheduled, chỉ lần đầu từ buildScope trước
    WB->>En: (5) ensureVisualUpdate() rồi scheduleFrame()
    BO->>BO: (5) thêm element vào dirty list của BuildScope
    Note over H,En: (6) handler kết thúc, setState khác chỉ gộp vào dirty list
    En->>WB: (7) vsync, handleBeginFrame rồi handleDrawFrame
    WB->>BO: (8) drawFrame() gọi buildScope(rootElement)
    BO->>El: (8) sắp xếp theo depth, rebuild()
    El->>St: (9) performRebuild() gọi build(context)
    El->>El: (10) updateChild với widget con, canUpdate thì update, không thì thay
    WB->>WB: (11) flushLayout, flushPaint, compositeFrame
    WB->>BO: (12) finalizeTree(), dispose State bị gỡ
    WB->>En: (12) scene đã gửi, frame hiện lên
```
<!-- archify: s03-flutter-setstate-rebuild | setState: từ một lần chạm tới frame mới -->

Bốn hệ quả thực tế:

**Nhiều `setState` trong một frame chỉ build một lần.** Lần đầu đưa Element vào dirty list; các lần sau dừng ở bước 3. Ba lời gọi dưới đây gây một lần `build` (gộp vào một `setState` vẫn dễ đọc hơn):

```dart
// form_widgets.dart: _FormWidgetsDemoState (form_app), thêm nút "Đặt lại"
void _resetForm() {
  setState(() => title = '');
  setState(() => date = DateTime.now());
  setState(() => maxValue = 0); // vẫn chỉ một lần build ở frame sau
}
```

**Flutter không theo dõi field nào đổi.** `setState` chỉ nói "build lại State này", nên **phạm vi rebuild là cả hàm `build`** của State đó cùng các con không bị cắt (mục 8). Muốn rebuild hẹp, đẩy state xuống widget nhỏ nhất cần nó; Compose thì tự biết scope nào đọc `MutableState`.

**Không gọi `setState` trong lúc build, layout hay paint.** Trong lúc build, chỉ được đánh dấu con cháu của Element đang build, ngược lại debug báo "setState() or markNeedsBuild() called during build"; từ callback layout hay paint thì báo "Build scheduled during frame".

**`setState` sau `await` phải kiểm tra `mounted`.** Trong lúc chờ, `State` có thể đã `dispose`: debug báo "setState() called after dispose()", release ném lỗi null check vì `_element` là `null`. `await` và event loop được học ở [1.3.1 Futures and Async/Await](../../session_01/async/futures_async_await.md).

#### Ví dụ: nút "Thích" cập nhật lạc quan

**Bài toán:** bấm "Thích" thì UI đổi **ngay** (optimistic update), request gửi sau, lỗi thì hoàn tác. Người dùng có thể đóng màn hình trước khi request xong.

**Luồng chạy:**

1. Bấm: `setState` đổi `_liked` và `_count` ngay.
2. `await` request; event loop rảnh, UI vẫn vẽ.
3. Trong lúc chờ, người dùng có thể rời màn hình, `State` bị `dispose`.
4. Request xong: kiểm tra `mounted` trước khi đụng tới `setState` hay `context`.
5. Lỗi: `setState` hoàn tác và hiện SnackBar.

```mermaid
sequenceDiagram
    participant U as Người dùng
    participant St as _LikeButtonState
    participant Api as PostApi
    U->>St: (1) Bấm Thích → setState đổi _liked & _count ngay
    St->>Api: (2) await setLiked(postId)
    Note over U,St: (3) Người dùng có thể rời màn hình → State bị dispose
    Api-->>St: (4) Request xong → kiểm tra if (!mounted) return
    alt Thành công
        St->>St: (4) setState(() => _sending = false)
    else Lỗi Exception
        St->>St: (5) setState hoàn tác & hiện SnackBar
    end
```

**Code:**

```dart
// like_button.dart
import 'package:material_ui/material_ui.dart';

abstract interface class PostApi {
  Future<void> setLiked(String postId, {required bool liked});
}

class LikeButton extends StatefulWidget {
  const LikeButton({
    super.key,
    required this.postId,
    required this.initialLiked,
    required this.initialCount,
    required this.api,
  });

  final String postId;
  final bool initialLiked;
  final int initialCount;
  final PostApi api;

  @override
  State<LikeButton> createState() => _LikeButtonState();
}

class _LikeButtonState extends State<LikeButton> {
  late bool _liked;
  late int _count;
  bool _sending = false;

  @override
  void initState() {
    super.initState();
    _liked = widget.initialLiked;
    _count = widget.initialCount;
  }

  Future<void> _toggle() async {
    final wasLiked = _liked;
    setState(() { // (1) phản hồi ngay, không chờ server
      _sending = true;
      _liked = !wasLiked;
      _count += wasLiked ? -1 : 1;
    });
    try {
      await widget.api.setLiked(widget.postId, liked: !wasLiked); // (2)
      if (!mounted) return; // (3)(4) màn hình đã đóng: không đụng tới State nữa
      setState(() => _sending = false);
    } on Exception {
      if (!mounted) return; // (4)
      setState(() { // (5) hoàn tác
        _sending = false;
        _liked = wasLiked;
        _count += wasLiked ? 1 : -1;
      });
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Chưa gửi được, thử lại sau')),
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    return TextButton.icon(
      onPressed: _sending ? null : _toggle, // chặn bấm liên tục khi đang gửi
      icon: Icon(_liked ? Icons.favorite : Icons.favorite_border),
      label: Text('$_count'),
    );
  }
}
```

**Kết quả:** bấm thì icon và số đổi ở frame kế tiếp. Tắt mạng rồi bấm: icon và số trở về như cũ, SnackBar hiện ra. Bấm rồi quay lại ngay: console không có lỗi "setState() called after dispose()". Lint `use_build_context_synchronously` (trong `flutter_lints`) cảnh báo khi dùng `context` sau `await` mà không kiểm tra `mounted`.

### 7. Keys: số phòng khi danh sách thay đổi

Ở bước 10 của mục 6, framework quyết định giữ hay thay Element bằng hàm sau:

```dart
// framework.dart (Flutter 3.50), class Widget
static bool canUpdate(Widget oldWidget, Widget newWidget) {
  return oldWidget.runtimeType == newWidget.runtimeType &&
      oldWidget.key == newWidget.key;
}
```

Không có key (`null`), hai widget cùng kiểu luôn khớp. Widget nhiều con (`Column`, `Row`) ghép con cũ với con mới **theo vị trí** trước, và `State` đi theo Element; danh sách đổi thứ tự hay mất phần tử thì `State` của dòng này có thể bị gán cho dữ liệu dòng khác. Key gắn **danh tính** để framework ghép theo key thay vì vị trí (thuật toán ở Deep Dive).

| Key | Bằng nhau khi | Dùng khi |
|---|---|---|
| `ValueKey<T>(value)` | Cùng kiểu Key và `value ==` | Item có id ổn định: `ValueKey(todo.id)`. Lựa chọn mặc định |
| `ObjectKey(object)` | Cùng **instance** (`identical`) | Item không có id nhưng chính object ổn định qua các lần build |
| `UniqueKey()` | Chỉ bằng chính nó | Muốn **ép tạo State mới**: tạo key mới (lưu trong State) khi cần reset |
| `GlobalKey<T>()` | Duy nhất trong **toàn app** | Truy cập `currentState` từ ngoài (`GlobalKey<FormState>`), hoặc dời subtree mà giữ `State` |

Ba quy tắc:

- **Đặt key trên widget nằm trực tiếp trong danh sách anh em**: việc ghép chỉ so các con của cùng một cha; key ở widget sâu bên trong item không có tác dụng.
- **Key cục bộ (`LocalKey`) chỉ cần duy nhất giữa anh em**; trùng thì debug báo "Duplicate keys found".
- **Không tạo `UniqueKey()` hay `GlobalKey()` trong `build()`**: key mới mỗi lần build làm `canUpdate` luôn sai, State bị tạo lại, text đang gõ và focus mất.

#### Ví dụ: danh sách yêu thích bị lệch ô chọn khi bỏ một mục

**Bài toán:** trang Favorites của `testing_app` liệt kê các mục đã yêu thích (Item 3, Item 7, Item 12), mỗi dòng có nút "×" để bỏ khỏi danh sách. Thêm chế độ chọn nhiều: mỗi dòng tự giữ trạng thái "đã chọn" trong `State`. Chọn "Item 3" rồi bấm "×" trên nó: dòng "Item 7" bỗng hiện đã chọn.

**Luồng chạy:**

1. Cha build ba `FavoriteItemTile` không key; framework tạo Element E0, E1, E2, mỗi cái có `State` với `_selected = false`.
2. Chọn "Item 3": State của E0 có `_selected = true`.
3. Bỏ "Item 3": cha `setState`, `build` trả về [Item 7, Item 12].
4. `Column` ghép từ đầu danh sách: E0 (đang mang "Item 3") với widget "Item 7". `canUpdate` đúng vì cùng kiểu và hai key đều `null`.
5. E0 được cập nhật bằng "Item 7" và **giữ State cũ** (`_selected = true`); E1 nhận "Item 12"; E2 bị gỡ và `dispose`.
6. Màn hình: "Item 7" đã chọn. Dữ liệu đúng, nhưng State lệch một dòng.

Có `key: ValueKey(itemNo)` thì ở bước 4 key `3` khác `7`, `canUpdate` sai; framework ghép tiếp từ cuối danh sách và theo key: E1 nhận `7`, E2 nhận `12`, E0 không khớp key nào nên bị gỡ cùng State đã chọn của nó.

```mermaid
flowchart TD
    A["(3) Cha build lại với [Item 7, Item 12]"] --> B{"(4) canUpdate(E0, Item 7)?"}
    B -->|"Không có Key<br/>(cùng type, null == null)"| C["(5) E0 nhận Item 7,<br/>giữ State _selected = true"]
    C --> D["(6) Lỗi: Item 7 hiện đã chọn"]
    B -->|"Có ValueKey(itemNo)<br/>(key 3 ≠ key 7)"| E["Ghép từ cuối danh sách,<br/>khớp theo Key"]
    E --> F["E1 nhận Item 7, E2 nhận Item 12<br/>(giữ đúng State từng dòng)"]
    E --> G["E0 không khớp key nào<br/>→ gỡ & dispose State cũ"]
```

**Code (phiên bản lỗi, dòng sửa được đánh dấu):**

```dart
// favorites.dart
import 'package:material_ui/material_ui.dart';

class FavoriteItemTile extends StatefulWidget {
  const FavoriteItemTile(this.itemNo, {super.key, required this.onRemove});

  final int itemNo;
  final VoidCallback onRemove;

  @override
  State<FavoriteItemTile> createState() => _FavoriteItemTileState();
}

class _FavoriteItemTileState extends State<FavoriteItemTile> {
  bool _selected = false; // (1) state cục bộ của từng dòng

  @override
  Widget build(BuildContext context) {
    return CheckboxListTile(
      value: _selected,
      onChanged: (value) => setState(() => _selected = value ?? false), // (2)
      title: Text('Item ${widget.itemNo}'),
      secondary: IconButton(
        icon: const Icon(Icons.close),
        onPressed: widget.onRemove,
      ),
    );
  }
}

class FavoritesPage extends StatefulWidget {
  const FavoritesPage({super.key});

  @override
  State<FavoritesPage> createState() => _FavoritesPageState();
}

class _FavoritesPageState extends State<FavoritesPage> {
  final List<int> _favoriteItems = [3, 7, 12];

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        for (final itemNo in _favoriteItems)
          FavoriteItemTile(
            itemNo,
            // (4) thiếu dòng dưới: Element được ghép theo vị trí, State lệch dòng
            // key: ValueKey(itemNo), // sửa: ghép theo số hiệu của mục
            onRemove: () => setState(() => _favoriteItems.remove(itemNo)), // (3)
          ),
      ],
    );
  }
}
```

Chuyển thể từ `testing_app/lib/screens/favorites.dart` (`FavoritesPage`, `FavoriteItemTile`). Bản gốc giữ danh sách trong `Favorites` (`ChangeNotifier` đọc qua Provider, học ở Session 04), dựng bằng `ListView.builder` và tile là `StatelessWidget`; ở đây danh sách nằm trong `State` của trang, dùng `Column` để luồng ghép ở trên đúng từng bước (với `ListView.builder` lỗi vẫn xảy ra, cơ chế ở Deep Dive), và tile có thêm state "đã chọn" để tái hiện lỗi.

**Kết quả:** bỏ comment dòng `key` thì hai dòng còn lại giữ đúng trạng thái. Sắp xếp lại danh sách khi thiếu key cho cùng lỗi, cùng cách sửa; sample `examples/api/lib/foundation/key/value_key.0.dart` đảo ngược một dãy ô đếm có `ValueKey(color)`: số đếm đi theo màu; bỏ key thì màu đổi chỗ còn số đếm ở lại vị trí cũ.

> [!TIP]
> `ValueKey(index)` không sửa được lỗi này: sau khi bỏ "Item 3", index của "Item 7" là 0, trùng key cũ của "Item 3". Key phải đi theo **dữ liệu**, không theo vị trí.

Danh sách lazy (`ListView.builder`) có cơ chế ghép riêng nhưng cùng nguyên tắc; phần "Ví dụ thực tế" dùng `findChildIndexCallback` để giữ `State` trong trường hợp đó.

### 8. const widget: cắt rebuild từ gốc

`updateChild` kiểm tra **trước tiên** `child.widget == newWidget`, tức `identical`. Cùng instance với lần trước thì framework bỏ qua hoàn toàn subtree đó. Instance mới (dù field giống hệt) luôn qua `update`, và `StatelessElement.update` gọi `rebuild(force: true)`: con build lại, rồi cháu, cho tới khi gặp widget cùng instance hoặc khác kiểu.

`const` là cách đơn giản nhất để có cùng instance: lời gọi `const` với cùng đối số được Dart **canonicalize** thành một instance lúc biên dịch ([1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md)). Vì vậy nên tách phần tĩnh thành `StatelessWidget` có `const` constructor thay vì hàm helper `Widget _buildHelp()` (tạo cây mới mỗi lần gọi, không có Element riêng). Widget phụ thuộc dữ liệu runtime thì không `const` được; khi đó cắt rebuild bằng cách đẩy state xuống thấp hơn. Đo và tối ưu sâu hơn thuộc [10.2.2 Build Cost Optimization and Const](../../session_10/performance/build_optimization_const.md).

#### Ví dụ: đồng hồ đếm ngược gửi lại mã xác thực

**Bài toán:** sau khi đăng nhập bằng email, màn hình nhập mã xác thực có dòng "Gửi lại mã sau mm:ss" cập nhật mỗi giây, bên dưới là khối hướng dẫn không đổi; mỗi giây chỉ chữ đếm ngược nên build lại.

**Luồng chạy:**

1. `Timer.periodic` gọi `setState` mỗi giây.
2. `build()` trả về cây mới: `Text` đếm ngược là instance mới, `const VerificationHelp()` là instance cũ.
3. `updateChild` thấy `VerificationHelp` cùng instance nên bỏ qua cả subtree; chỉ `Text` được cập nhật.

```mermaid
flowchart TD
    A["(1) Timer mỗi giây gọi setState()"] --> B["(2) build() trả về cây widget mới"]
    B --> C{"(3) child.widget == newWidget?"}
    C -->|"Text mới<br/>(khác instance)"| D["update → RenderParagraph<br/>vẽ lại số giây mới"]
    C -->|"const VerificationHelp<br/>(cùng instance)"| E["Bỏ qua hoàn toàn<br/>cả subtree hướng dẫn"]
```

**Code:**

```dart
// resend_code_countdown.dart
import 'dart:async';

import 'package:flutter/widgets.dart'; // chỉ dùng widget nền tảng

class ResendCodeCountdown extends StatefulWidget {
  const ResendCodeCountdown({super.key, required this.availableAt});

  final DateTime availableAt; // thời điểm được phép gửi lại mã

  @override
  State<ResendCodeCountdown> createState() => _ResendCodeCountdownState();
}

class _ResendCodeCountdownState extends State<ResendCodeCountdown> {
  late final Timer _ticker;
  late Duration _remaining;

  @override
  void initState() {
    super.initState();
    _remaining = widget.availableAt.difference(DateTime.now());
    if (!_remaining.isNegative) {
      _ticker = Timer.periodic(const Duration(seconds: 1), (timer) {
        final next = widget.availableAt.difference(DateTime.now());
        if (next <= Duration.zero) {
          timer.cancel(); // Dừng timer khi hết giờ để không gọi setState thừa mãi mãi
        }
        setState(() => _remaining = next); // (1)
      });
    } else {
      _ticker = Timer(Duration.zero, () {});
    }
  }

  @override
  void dispose() {
    _ticker.cancel();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final seconds = _remaining.isNegative ? 0 : _remaining.inSeconds;
    final mm = (seconds ~/ 60).toString().padLeft(2, '0');
    final ss = (seconds % 60).toString().padLeft(2, '0');
    return Column(
      children: [
        Text('Gửi lại mã sau $mm:$ss'), // (2) instance mới mỗi giây
        const VerificationHelp(), // (2)(3) cùng instance: không build lại
      ],
    );
  }
}

class VerificationHelp extends StatelessWidget {
  const VerificationHelp({super.key});

  @override
  Widget build(BuildContext context) {
    return const Padding(
      padding: EdgeInsets.all(16),
      child: Text(
        'Mã gồm 6 chữ số đã được gửi tới email của bạn và có hiệu lực trong 10 phút. '
        'Không thấy thư thì kiểm tra thư mục Spam.',
      ),
    );
  }
}
```

**Kết quả:** đặt `debugPrint('build VerificationHelp')` trong `VerificationHelp.build`: log chỉ in một lần. Bỏ `const` trước `VerificationHelp()`: log in mỗi giây.

### 9. Lifting state up và chọn Stateless hay Stateful

Câu hỏi thiết kế quan trọng nhất là **state nên nằm ở đâu**. Quy tắc (chung với Compose): đặt state ở **widget cha chung thấp nhất** của mọi widget cần đọc hoặc ghi nó. Chuyển state từ con lên cha gọi là **lifting state up (nâng state lên)**: cha giữ state; con thành `StatelessWidget` nhận **giá trị** và **callback** (`ValueChanged<T>`, `VoidCallback`); con gọi callback, cha `setState` và truyền giá trị mới xuống.

Tài liệu Flutter phân biệt **ephemeral state** (của một widget: tab đang chọn, text đang gõ), hợp với `setState`, với **app state** (nhiều màn hình cần: danh sách yêu thích, phiên đăng nhập), thường cần công cụ khác (`testing_app` giữ `Favorites` trong một `ChangeNotifier` vì cả `HomePage` lẫn `FavoritesPage` đều đọc nó): [3.1.2 InheritedWidget](inherited_widget.md), rồi [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md), [4.2.1 Provider](../../session_04/state/provider.md).

| Tình huống | Chọn |
|---|---|
| UI chỉ phụ thuộc cấu hình từ cha và InheritedWidget | `StatelessWidget` |
| Dữ liệu tự thay đổi mà chỉ widget đó cần | `StatefulWidget` |
| Sở hữu object có vòng đời: `TextEditingController`, `AnimationController`, `FocusNode`, `StreamSubscription`, `Timer` | `StatefulWidget`, tạo trong `initState`, huỷ trong `dispose` |
| Nhiều widget anh em hoặc widget cha cần cùng dữ liệu | Nâng state lên cha chung |
| Dữ liệu dùng ở nhiều màn hình hoặc qua nhiều tầng | State management (3.1.2, Session 04) |

#### Ví dụ: trang yêu thích hiển thị "Đã chọn 2/3" và bỏ các mục đã chọn

**Bài toán:** trang Favorites ở mục 7 cần thêm tiêu đề "Đã chọn 2/3" và nút "Bỏ mục đã chọn". Cha không đọc được `_selected` nằm trong State của từng dòng, nên state phải được nâng lên.

**Luồng chạy:**

1. `FavoriteItemTile` thành `StatelessWidget`, nhận `selected` và `onSelectedChanged`.
2. Chọn một dòng: `CheckboxListTile` gọi `onSelectedChanged(true)`, giá trị chuyển lên cha.
3. Cha `setState`, thêm số hiệu của mục vào `_selected`.
4. Cha build lại: tiêu đề tính lại số mục đã chọn, các dòng nhận `selected` mới.

```mermaid
sequenceDiagram
    participant U as Người dùng
    participant Tile as FavoriteItemTile
    participant Parent as _FavoritesPageState
    U->>Tile: (2) Chọn "Item 3"
    Tile->>Parent: (2) onSelectedChanged(true)
    Parent->>Parent: (3) setState() → _selected.add(3)
    Parent->>Tile: (4) Build lại → truyền selected = true
    Parent->>Parent: (4) Cập nhật tiêu đề "Đã chọn 1/3"
```

**Code:**

```dart
// favorites.dart (phiên bản nâng state lên)
import 'package:material_ui/material_ui.dart';

class FavoriteItemTile extends StatelessWidget {
  const FavoriteItemTile(
    this.itemNo, {
    super.key,
    required this.selected,
    required this.onSelectedChanged,
    required this.onRemove,
  });

  final int itemNo;
  final bool selected; // (1) giá trị từ cha
  final ValueChanged<bool> onSelectedChanged; // (1) callback lên cha
  final VoidCallback onRemove;

  @override
  Widget build(BuildContext context) {
    return CheckboxListTile(
      value: selected,
      onChanged: (value) => onSelectedChanged(value ?? false), // (2)
      title: Text('Item $itemNo'),
      secondary: IconButton(
        icon: const Icon(Icons.close),
        onPressed: onRemove,
      ),
    );
  }
}

class FavoritesPage extends StatefulWidget {
  const FavoritesPage({super.key});

  @override
  State<FavoritesPage> createState() => _FavoritesPageState();
}

class _FavoritesPageState extends State<FavoritesPage> {
  List<int> _favoriteItems = [3, 7, 12];
  final Set<int> _selected = {};

  void _setSelected(int itemNo, bool selected) {
    setState(() { // (3)
      selected ? _selected.add(itemNo) : _selected.remove(itemNo);
    });
  }

  void _removeSelected() {
    setState(() {
      _favoriteItems = _favoriteItems.where((n) => !_selected.contains(n)).toList();
      _selected.clear();
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('Đã chọn ${_selected.length}/${_favoriteItems.length}'), // (4)
        TextButton(
          onPressed: _selected.isEmpty ? null : _removeSelected,
          child: const Text('Bỏ mục đã chọn'),
        ),
        for (final itemNo in _favoriteItems)
          FavoriteItemTile(
            itemNo,
            key: ValueKey(itemNo), // vẫn giữ key: danh tính theo dữ liệu
            selected: _selected.contains(itemNo),
            onSelectedChanged: (selected) => _setSelected(itemNo, selected),
            onRemove: () => setState(() {
              _favoriteItems = _favoriteItems.where((n) => n != itemNo).toList();
              _selected.remove(itemNo);
            }),
          ),
      ],
    );
  }
}
```

**Kết quả:** chọn hai dòng thì tiêu đề hiện "Đã chọn 2/3"; bấm "Bỏ mục đã chọn" thì còn một dòng, tiêu đề về "Đã chọn 0/1". Key vẫn nên giữ cho dòng có state cục bộ khác (animation, text đang gõ).

## Deep Dive: đọc updateChild và updateChildren trong framework.dart

**`Element.updateChild`** đã tóm ở bước 10 mục 6 và mục 8; ngoài ra `newWidget` là `null` thì Element con bị `deactivateChild`.

**`Element.updateChildren`** ghép con của `Row`, `Column`, `Stack` (`MultiChildRenderObjectElement` gọi nó). Comment trong source mô tả sáu bước: (1) đi từ đầu hai danh sách, ghép khi `canUpdate` đúng, dừng ở cặp đầu tiên không khớp; (2) đi từ cuối, chỉ so (chưa ghép) tới cặp không khớp; (3) phần giữa của danh sách cũ lập map key → Element, Element không key bị gỡ; (4) phần giữa danh sách mới: widget có key lấy Element cùng key trong map, widget không key tạo Element mới; (5) ghép phần cuối đã so ở bước 2; (6) Element còn trong map bị gỡ. Source ghi rõ widget có key ở cả hai danh sách sẽ được ghép, còn widget không key "might be synced but there is no guarantee": lỗi ở mục 7 xảy ra ngay ở bước 1.

**Sliver tự ghép con.** `ListView.builder` không dùng `updateChildren`. `SliverMultiBoxAdaptorElement.performRebuild` giữ con theo index; với Element cũ có key, nó gọi `delegate.findIndexByKey(key)` để tìm index mới. `SliverChildListDelegate` (của `ListView(children: ...)`) tự lập map key → index; `SliverChildBuilderDelegate` (của `ListView.builder`) chỉ tìm được nếu có `findChildIndexCallback`. Không có callback: khác key thì `State` bị tạo lại (mất nhưng không lệch), không key thì lệch như mục 7. Với `ListView.separated`, dùng `findItemIndexCallback` (`findChildIndexCallback` của constructor này bị deprecate sau v3.37 vì trả index tính cả separator).

**GlobalKey dời subtree.** Widget có `GlobalKey` xuất hiện ở vị trí mới thì `inflateWidget` gọi `_retakeInactiveElement`: lấy Element đang giữ key đó (gỡ khỏi cha cũ nếu cần), gắn vào chỗ mới và gọi `activate` thay vì tạo `State` mới. Vì `dispose` chỉ chạy ở `finalizeTree`, việc dời phải xảy ra trong cùng frame. Cái giá là registry toàn cục và subtree phải build lại ở chỗ mới, nên tài liệu khuyên dùng GlobalKey tiết kiệm.

## Ví dụ thực tế

### Ví dụ: form nhập nhiều email, sửa tại chỗ và vuốt để xoá

**Bài toán:** màn hình "Mời thành viên" cho nhập nhiều email; mỗi dòng có ô nhập (có thể đang gõ dở), xác nhận bằng phím Enter, vuốt trái để xoá; nút "Gửi lời mời (N)" phải luôn đếm đúng số email đã xác nhận. Ví dụ gom bốn quyết định: nâng danh sách lên `_InviteFormState`, text đang gõ và lỗi validate là ephemeral state của từng dòng (`TextEditingController`, `_errorText`), controller theo đúng vòng đời, key đặt trên `Dismissible` (widget trực tiếp do `itemBuilder` trả về) kèm `findChildIndexCallback`.

**Luồng chạy:**

1. `_InviteFormState` giữ `_entries`, đếm email đã xác nhận trong `build`.
2. `ListView.builder` dựng `Dismissible` có `ValueKey(entry.id)` bọc `InviteEmailTile`.
3. Gõ email rồi bấm Enter: `_InviteEmailTileState` kiểm tra định dạng; sai thì `setState` hiện lỗi ngay tại dòng, đúng thì gọi `onEmailChanged`; cha `setState` lưu email đã chuẩn hoá (bỏ khoảng trắng, chữ thường).
4. Cha build lại: nút đếm lại; `InviteEmailTile` nhận `entry` mới, `didUpdateWidget` đồng bộ controller khi email cha lưu khác chữ đang hiện.
5. Vuốt xoá dòng đầu: `onDismissed` gọi `_remove`, cha `setState`.
6. Sliver gọi `findChildIndexCallback` với key của từng Element cũ để tìm index mới, nên các dòng còn lại **giữ nguyên** `State`, kể cả text đang gõ dở.
7. Element của dòng bị xoá bị gỡ; cuối frame, `dispose` huỷ controller của nó.

```mermaid
sequenceDiagram
    participant U as Người dùng
    participant Form as _InviteFormState
    participant List as SliverList
    participant Tile as _InviteEmailTileState
    Form->>List: (1)(2) Build ListView.builder (ValueKey(entry.id))
    U->>Tile: (3) Gõ email & bấm Enter
    Tile->>Form: (3) onEmailChanged(email) → setState()
    Form->>Tile: (4) Entry mới → didUpdateWidget đồng bộ controller
    U->>Form: (5) Vuốt xoá dòng đầu → setState()
    Form->>List: (6) Build lại → findChildIndexCallback(key)
    List->>Tile: (6) Dòng còn lại giữ nguyên State ở index mới
    List->>Tile: (7) Dòng bị xoá → cuối frame dispose() controller
```

**Code:**

```dart
// invite_form.dart
import 'package:material_ui/material_ui.dart';

class InviteEntry {
  const InviteEntry({required this.id, this.email = ''});

  final int id; // danh tính ổn định của dòng, không phải vị trí
  final String email; // email đã xác nhận, rỗng nếu chưa

  InviteEntry copyWith({String? email}) =>
      InviteEntry(id: id, email: email ?? this.email);
}

class InviteForm extends StatefulWidget {
  const InviteForm({super.key});

  @override
  State<InviteForm> createState() => _InviteFormState();
}

class _InviteFormState extends State<InviteForm> {
  List<InviteEntry> _entries = const [ // (1) state được nâng lên: nút gửi cần nó
    InviteEntry(id: 1),
    InviteEntry(id: 2),
    InviteEntry(id: 3),
  ];
  int _nextId = 4;

  void _add() {
    setState(() => _entries = [..._entries, InviteEntry(id: _nextId++)]);
  }

  void _updateEmail(int id, String email) {
    setState(() { // (3) lưu bản đã chuẩn hoá
      _entries = [
        for (final entry in _entries)
          entry.id == id ? entry.copyWith(email: email.trim().toLowerCase()) : entry,
      ];
    });
  }

  void _remove(int id) {
    setState(() { // (5)
      _entries = _entries.where((entry) => entry.id != id).toList();
    });
  }

  int? _indexOfKey(Key key) { // (6) cho sliver biết Element có key này giờ ở index nào
    if (key is! ValueKey<int>) return null;
    final index = _entries.indexWhere((entry) => entry.id == key.value);
    return index == -1 ? null : index;
  }

  @override
  Widget build(BuildContext context) {
    final confirmed = _entries.where((entry) => entry.email.isNotEmpty).length;
    return Scaffold(
      appBar: AppBar(
        title: const Text('Mời thành viên'),
        actions: [IconButton(onPressed: _add, icon: const Icon(Icons.add))],
      ),
      body: ListView.builder(
        itemCount: _entries.length,
        findChildIndexCallback: _indexOfKey,
        itemBuilder: (context, index) {
          final entry = _entries[index];
          return Dismissible( // (2) widget trực tiếp trong danh sách mang key
            key: ValueKey(entry.id),
            direction: DismissDirection.endToStart,
            background: const ColoredBox(color: Colors.red),
            onDismissed: (_) => _remove(entry.id),
            child: InviteEmailTile(
              entry: entry,
              onEmailChanged: (email) => _updateEmail(entry.id, email),
            ),
          );
        },
      ),
      bottomNavigationBar: SafeArea(
        child: Padding(
          padding: const EdgeInsets.all(16),
          child: FilledButton(
            onPressed: confirmed == 0 ? null : () {},
            child: Text('Gửi lời mời ($confirmed)'), // (1)(4)
          ),
        ),
      ),
    );
  }
}

class InviteEmailTile extends StatefulWidget {
  const InviteEmailTile({
    super.key,
    required this.entry,
    required this.onEmailChanged,
  });

  final InviteEntry entry;
  final ValueChanged<String> onEmailChanged;

  @override
  State<InviteEmailTile> createState() => _InviteEmailTileState();
}

class _InviteEmailTileState extends State<InviteEmailTile> {
  static final _emailPattern = RegExp(r'^[^@\s]+@[^@\s]+\.[^@\s]+$');

  late final TextEditingController _emailController;
  String? _errorText; // ephemeral state: chỉ dòng này cần biết

  @override
  void initState() {
    super.initState();
    _emailController = TextEditingController(text: widget.entry.email);
  }

  @override
  void didUpdateWidget(InviteEmailTile oldWidget) {
    super.didUpdateWidget(oldWidget);
    // (4) cha chuẩn hoá email (" An@Example.com " thành "an@example.com"): đồng bộ ô nhập
    if (oldWidget.entry.email != widget.entry.email &&
        _emailController.text != widget.entry.email) {
      _emailController.text = widget.entry.email;
    }
  }

  @override
  void dispose() {
    _emailController.dispose(); // (7)
    super.dispose();
  }

  void _submit(String value) { // (3)
    final normalized = value.trim().toLowerCase();
    if (!_emailPattern.hasMatch(normalized)) {
      setState(() => _errorText = 'Email không hợp lệ'); // lỗi hiện tại dòng, cha không biết
      return;
    }
    setState(() => _errorText = null);
    // Nếu email chuẩn hoá trùng giá trị cha đang lưu, didUpdateWidget sẽ không thấy thay đổi
    if (normalized == widget.entry.email && _emailController.text != normalized) {
      _emailController.text = normalized;
    }
    widget.onEmailChanged(value);
  }

  @override
  Widget build(BuildContext context) {
    return ListTile(
      title: TextField(
        controller: _emailController,
        keyboardType: TextInputType.emailAddress,
        decoration: InputDecoration(labelText: 'Email', errorText: _errorText),
        onSubmitted: _submit,
      ),
    );
  }
}
```

Ô email (`InputDecoration(labelText: 'Email')`) và cách giữ dữ liệu form trong `State` lấy từ `form_app/lib/src/sign_in_http.dart`. Phần còn lại tự viết cho bài: `form_app/lib/src/validation.dart` validate bằng `TextFormField.validator` qua `Form`, còn ở đây kiểm tra trong `onSubmitted` và giữ `_errorText` trong `State` của dòng để lỗi là ephemeral state; danh sách động, `Dismissible` và `findChildIndexCallback` được thêm để minh hoạ Key trong danh sách lazy (flutter/samples không có sample tương ứng).

**Kết quả:**

- Gõ " An@Example.com " ở dòng thứ hai rồi bấm Enter: ô hiện "an@example.com" và nút đổi thành "Gửi lời mời (1)" cùng frame.
- Gõ "abc" rồi Enter: dòng đó hiện "Email không hợp lệ", nút không đổi.
- Gõ dở "minh@" ở dòng thứ hai rồi vuốt xoá dòng đầu: dòng thứ hai trượt lên index 0 và **vẫn giữ** chữ "minh@".
- Bỏ `findChildIndexCallback` rồi lặp lại: dòng thứ hai vẫn đúng dòng (key khác nhau nên không lệch), nhưng chữ "minh@" mất vì `State` bị tạo lại.

### Ví dụ: reset form khi đổi bản ghi đang sửa

Form sửa sự kiện kiểu `FormWidgetsDemo` của `form_app` (title, description, date) được dùng chung cho nhiều sự kiện trong một màn hình master-detail; chọn sự kiện khác thì toàn bộ state của form (text đã sửa, lỗi validate) phải làm mới. Thay vì reset từng controller trong `didUpdateWidget`, đặt `key: ValueKey(event.id)` lên form: id đổi thì `canUpdate` sai, framework `dispose` State cũ và tạo State mới. Đây là dùng key **có chủ đích** để ép tạo state mới, chiều ngược lại của lỗi ở mục 7.

### Ví dụ: gọi validate của Form bằng GlobalKey

Chỗ dùng `GlobalKey` phổ biến và hợp lý nhất là gọi method của một `State` bên dưới từ widget bên trên. Trong `form_app/lib/src/validation.dart`, `_FormValidationDemoState` khai báo `final _formKey = GlobalKey<FormState>();` là **field của State** (tạo một lần), gắn vào `Form(key: _formKey, ...)`, rồi nút "Submit" trên `AppBar` gọi `_formKey.currentState!.validate()`; `validate()` chạy `validator` của mọi `TextFormField` bên dưới và trả `false` nếu có ô lỗi.

## So sánh với các cách tiếp cận khác

| Khía cạnh | Flutter | Jetpack Compose | Android View system |
|---|---|---|---|
| Đơn vị mô tả UI | Widget (object bất biến) | Hàm `@Composable` | View (object sửa được) |
| State cục bộ sống ở | `State` gắn với Element | Slot table qua `remember` | Field của View hoặc Fragment |
| Kích hoạt cập nhật | Gọi `setState` tường minh | Ghi `MutableState`, runtime tự theo dõi nơi đọc | Gọi setter (`setText`) |
| Phạm vi chạy lại | Cả `build` của State, đi xuống tới widget cùng instance | Recompose scope đọc state, skipping theo stability | Chỉ View được gọi setter |
| Danh tính trong danh sách | `Key`, `findChildIndexCallback` | `key {}`, `items(key = ...)` | Stable id, `DiffUtil` |
| Dọn tài nguyên | `dispose()` | `DisposableEffect` | `onDestroyView` |

Khi chuyển từ Compose, nhớ rằng Flutter **không tự biết** dữ liệu đổi: quên `setState` thì UI đứng yên; `setState` ở widget quá cao thì rebuild rộng vì không có skipping theo stability.

## Khi nào nên và không nên dùng

`StatelessWidget` là mặc định; `StatefulWidget` + `setState` khi có ephemeral state hoặc sở hữu object có vòng đời (bảng ở mục 9). **Không nên, hoặc không đủ, khi:**

- **Dữ liệu cần ở nhiều màn hình hoặc nhiều tầng** (danh sách yêu thích, phiên đăng nhập): nâng `setState` lên gốc làm cả cây build lại và phải truyền callback qua nhiều tầng. Dùng [3.1.2 InheritedWidget](inherited_widget.md) và Session 04.
- **Logic nghiệp vụ phức tạp** (gọi API, cache, retry) nằm trong `State`: khó test và tái sử dụng; tách ra lớp riêng ([8.2.1 App Architecture and Layers](../../session_08/architecture/app_architecture_layers.md)).
- **Dùng `GlobalKey` để với vào state của widget khác** thay vì truyền dữ liệu: tạo phụ thuộc ẩn. Chỉ dùng cho `Form`, `Navigator`, `ScaffoldMessenger` hoặc khi thật sự cần dời subtree.

## Sai lầm thường gặp

**1. Lưu dữ liệu thay đổi trong field của `StatelessWidget`** (phản ví dụ ở phần "Vấn đề"): không ai đánh dấu dirty, và widget tạo lại thì field về giá trị đầu. Sửa: dùng `StatefulWidget` hoặc nâng dữ liệu lên cha.

**2. Copy `widget.x` vào State rồi quên cấu hình mới.**

```dart
// ❌ initialName chỉ được đọc một lần: cha đổi tên, màn hình vẫn hiện tên cũ
class _ProfileHeaderState extends State<ProfileHeader> {
  late String _name = widget.initialName;
  @override
  Widget build(BuildContext context) => Text(_name);
}

// ✅ không có lý do giữ bản sao thì đọc thẳng widget.name trong build
@override
Widget build(BuildContext context) => Text(widget.name);
```

Nếu cần bản sao (người dùng sửa được), xử lý cấu hình mới trong `didUpdateWidget` hoặc đổi Key để tạo State mới.

**3. Tạo Future hoặc gọi API trong `build`.** `FutureBuilder(future: repository.fetchBooks(), ...)` gửi request mỗi lần build, mà build có thể chạy vì bàn phím hiện lên hay cha `setState`. Sửa: tạo Future một lần trong `initState`, lưu vào field.

**4. Không huỷ tài nguyên trong `dispose`.** Timer, subscription, listener giữ tham chiếu tới State đã chết (rò rỉ bộ nhớ) và gọi `setState` sau `dispose`. Sửa: mọi thứ tạo trong `initState` huỷ trong `dispose`; sau mỗi `await`, `if (!mounted) return;` (mục 6).

**5. Thiếu Key hoặc dùng key sai** (mục 7): `ValueKey(index)` không sửa được lệch state; `UniqueKey()` trong `build` làm `TextField` mất focus ngay khi gõ. Sửa: `ValueKey(item.id)` trên widget trực tiếp trong danh sách.

**6. `setState` với callback `async`.**

```dart
// ❌ debug báo "setState() callback argument returned a Future"
setState(() async {
  _books = await repository.fetchBooks();
});

// ✅ chờ xong bên ngoài, rồi setState đồng bộ
final books = await repository.fetchBooks();
if (!mounted) return;
setState(() => _books = books);
```

`setState` đánh dấu dirty ngay sau khi callback trả về; phần sau `await` chạy ở một event sau đó, khi frame có thể đã build với dữ liệu cũ.

**7. Hot reload không chạy lại `initState`.** Element và `State` được giữ qua hot reload (chỉ `reassemble` và `build` chạy lại), nên sửa code trong `initState` rồi hot reload sẽ không thấy gì đổi. Dùng hot restart; hai lệnh này được học ở [2.1.1 Flutter CLI and FVM](../../session_02/setup/flutter_cli_fvm.md).

## Lịch sử phát triển

- **10/2015, framework "fn3"**: commit "Make fn3 the default widget framework" đưa vào kiến trúc hiện tại: widget bất biến tách khỏi `Element` (`Element implements BuildContext`), `State` tách khỏi widget, `_canUpdate` so `runtimeType` và `key`. Nhờ vậy cây mô tả được tạo lại mỗi lần build mà vẫn giữ state và RenderObject.
- **3/2016**: đổi tên `StatelessComponent`/`StatefulComponent` thành `StatelessWidget`/`StatefulWidget`.
- **5/2016**: `setState` bắt đầu kiểm tra callback trả về `Future` (PR #3992), vì lỗi truyền closure `async` quá phổ biến.
- **12/2018, Flutter 1.0**: bản stable đầu tiên; mô hình Stateless/Stateful/State ổn định từ đó.
- **5/2022, Dart 2.17 (Flutter 3.0)**: super parameters cho phép viết `{super.key}` thay vì `{Key? key} : super(key: key)`.
- **1/2023, Flutter 3.7**: thêm `BuildContext.mounted` (PR #111619). Trước đó chỉ có `State.mounted`, nên code dùng `context` sau `await` bên ngoài `State` không kiểm tra an toàn được.
- **8/2024, Flutter 3.24**: dirty list chuyển vào `BuildScope` (PR #147856, reland #149303) để `LayoutBuilder` không build hai lần; hành vi `setState` nhìn từ app không đổi.
- **`flutter_lints` 5.0.0**: bỏ `prefer_const_constructors` và hai lint `prefer_const_*` khác khỏi bộ mặc định (dart-lang/lints#205), vì cảnh báo tràn lan trong khi lợi ích của từng `const` lẻ thường nhỏ. `const` vẫn cắt rebuild (mục 8), chỉ không còn bị ép ([11.2.1 Lints, Analysis and Code Style](../../session_11/quality/lints_analysis_style.md)).

## Kết nối hệ thống

**Tiên quyết:**

- [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md): `const` constructor và canonicalization, super parameters.
- [1.3.1 Futures and Async/Await](../../session_01/async/futures_async_await.md): `await` và event loop, nền của `mounted`.

**Liên quan:**

- [1.3.2 Streams](../../session_01/async/streams.md): `StreamSubscription` tạo trong `initState`, huỷ trong `dispose`.
- [1.1.1 Dart for Kotlin Developers](../../session_01/dart/dart_for_kotlin_devs.md): một thread của isolate, nơi `setState` và frame cùng chạy.
- [Remember and Recomposition](../../../../knowledge/android/docs/jetpack_compose_ui/remember_and_recomposition.md) (Android): so `remember`/`key {}` với `State`/`Key`.

**Học tiếp:**

- [3.1.2 InheritedWidget](inherited_widget.md): `context` tra cứu dữ liệu từ tổ tiên, `didChangeDependencies`, `Builder`.
- [3.1.3 Responsive and Adaptive Layout](responsive_adaptive_layout.md): RenderObject đo và đặt widget ra sao.
- [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md): khi `setState` không còn đủ để chia sẻ state.
- [9.1.1 Animation Controller, Curves and Ticker](../../session_09/animations/controller_curves_ticker.md): `AnimationController` trong `State`.
- [10.1.1 Three Trees: Widget, Element, RenderObject](../../session_10/internals/three_trees_rendering.md) và [10.1.2 Build, Layout and Paint Pipeline](../../session_10/internals/render_pipeline.md).
- [10.2.2 Build Cost Optimization and Const](../../session_10/performance/build_optimization_const.md): đo và giảm chi phí build.
- [11.1.2 Widget Testing and Golden Tests](../../session_11/testing/widget_golden_testing.md): `pump` frame để kiểm chứng `setState` và Key.

## Developer Curiosity Checklist

- Tại sao gọi `setState` 3 lần liên tiếp trong cùng một hàm xử lý sự kiện chỉ khiến `build()` chạy 1 lần ở frame kế tiếp?
- Khác biệt giữa `Widget`, `Element` (`BuildContext`) và `State` là gì, và vì sao `State` không bị mất khi cha build lại với instance `StatefulWidget` mới?
- Vì sao `ValueKey(index)` không sửa được lỗi checkbox nhảy dòng khi xoá phần tử đầu tiên khỏi danh sách, còn `ValueKey(item.id)` thì sửa được?
- Khi dùng `ListView.builder` có `ValueKey(item.id)` nhưng thiếu `findChildIndexCallback`, điều gì xảy ra với text đang gõ dở trong các dòng còn lại khi xoá dòng đầu?
- Tại sao `const VerificationHelp()` cắt được rebuild, còn hàm helper `Widget _buildHelp()` thì không?
- Điều gì xảy ra nếu gọi `setState` hoặc dùng `context` sau một lệnh `await` mà không kiểm tra `mounted`?

## Tham khảo

- Source Flutter 3.50.0 (đọc trực tiếp tại tag `3.50.0`): [framework.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/widgets/framework.dart) (`Widget.canUpdate`, `State.setState`, `Element.markNeedsBuild`, `BuildOwner.scheduleBuildFor`, `BuildOwner.buildScope`, `Element.updateChild`, `Element.updateChildren`, `StatefulElement`), `widgets/binding.dart` (`WidgetsBinding.drawFrame`), `rendering/binding.dart` (`RendererBinding.drawFrame`), `widgets/sliver.dart` (`SliverMultiBoxAdaptorElement.performRebuild`).
- API: [StatelessWidget](https://api.flutter.dev/flutter/widgets/StatelessWidget-class.html), [StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html), [State](https://api.flutter.dev/flutter/widgets/State-class.html), [State.setState](https://api.flutter.dev/flutter/widgets/State/setState.html), [BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html), [BuildContext.mounted](https://api.flutter.dev/flutter/widgets/BuildContext/mounted.html), [BuildOwner](https://api.flutter.dev/flutter/widgets/BuildOwner-class.html), [Widget.canUpdate](https://api.flutter.dev/flutter/widgets/Widget/canUpdate.html), [Key](https://api.flutter.dev/flutter/foundation/Key-class.html), [GlobalKey](https://api.flutter.dev/flutter/widgets/GlobalKey-class.html), [SliverChildBuilderDelegate.findChildIndexCallback](https://api.flutter.dev/flutter/widgets/SliverChildBuilderDelegate/findChildIndexCallback.html).
- Docs: [Building user interfaces with Flutter](https://docs.flutter.dev/ui), [Adding interactivity](https://docs.flutter.dev/ui/interactivity) (widget tự quản state, cha quản state), [Differentiate between ephemeral state and app state](https://docs.flutter.dev/data-and-backend/state-mgmt/ephemeral-vs-app), [Flutter architectural overview](https://docs.flutter.dev/resources/architectural-overview), [DevTools Inspector](https://docs.flutter.dev/tools/devtools/inspector).
- Sample chính chủ ([flutter/samples](https://github.com/flutter/samples), nhánh `main`): [compass_app/app/lib/ui/core/ui/tag_chip.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/core/ui/tag_chip.dart) (mục 3), [platform_channels/lib/src/event_channel_demo.dart](https://github.com/flutter/samples/blob/main/platform_channels/lib/src/event_channel_demo.dart) và [accelerometer_event_channel.dart](https://github.com/flutter/samples/blob/main/platform_channels/lib/src/accelerometer_event_channel.dart) (mục 5), [testing_app/lib/screens/favorites.dart](https://github.com/flutter/samples/blob/main/testing_app/lib/screens/favorites.dart) và [testing_app/lib/models/favorites.dart](https://github.com/flutter/samples/blob/main/testing_app/lib/models/favorites.dart) (mục 7, 9), [form_app/lib/src/form_widgets.dart](https://github.com/flutter/samples/blob/main/form_app/lib/src/form_widgets.dart), [form_app/lib/src/sign_in_http.dart](https://github.com/flutter/samples/blob/main/form_app/lib/src/sign_in_http.dart), [form_app/lib/src/validation.dart](https://github.com/flutter/samples/blob/main/form_app/lib/src/validation.dart) (mục 6, Ví dụ thực tế).
- examples/api của Flutter 3.50: [foundation/key/value_key.0.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/examples/api/lib/foundation/key/value_key.0.dart) (mục 4, 7); lõi `StreamBuilder` ở [widgets/async.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/widgets/async.dart) (`_StreamBuilderBaseState`, mục 5).
- Lint: [flutter_lints changelog](https://pub.dev/packages/flutter_lints/changelog), [use_build_context_synchronously](https://dart.dev/tools/linter-rules/use_build_context_synchronously).
- Lịch sử (repo [flutter/flutter](https://github.com/flutter/flutter)): commit 45c906d "Make fn3 the default widget framework" (10/2015), commit 95fc5ae "[rename fixit] \*Component\* -> \*Widget\*" (3/2016), [#3992](https://github.com/flutter/flutter/pull/3992), [#111619](https://github.com/flutter/flutter/pull/111619), [#147856](https://github.com/flutter/flutter/pull/147856), [#149303](https://github.com/flutter/flutter/pull/149303).
