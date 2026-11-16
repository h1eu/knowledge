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
// quantity_label.dart: phản ví dụ
class QuantityLabel extends StatelessWidget {
  QuantityLabel({super.key});

  int quantity = 1; // field có thể đổi trong một widget

  @override
  Widget build(BuildContext context) {
    return TextButton(
      onPressed: () => quantity++, // dữ liệu đổi, nhưng không ai báo framework build lại
      child: Text('Số lượng: $quantity'),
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
flowchart LR
    subgraph W["Widget tree (tạo lại mỗi build)"]
        W1["OrderCard"] --> W2["Padding"] --> W3["Text"] --> W4["RichText"]
    end
    subgraph E["Element tree (sống lâu)"]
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

`Text` là `StatelessWidget` build ra `RichText`, và `RichText` mới tạo `RenderParagraph`.

**`BuildContext` chính là Element.** Trong `framework.dart`, `abstract class Element ... implements BuildContext`; tham số `context` của `build()` là Element của widget đang build, nhìn qua một interface hẹp hơn. Hệ quả:

- `context` là **vị trí của widget này**. `Theme.of(context)` đi ngược lên từ vị trí đó để tìm tổ tiên gần nhất; cơ chế này thuộc [3.1.2 InheritedWidget](inherited_widget.md).
- `context` của một widget nằm **trên** những widget nó vừa tạo trong `build()`, nên không tìm thấy chúng khi tra ngược lên (cách lấy context nằm dưới, `Builder`, cũng ở 3.1.2).
- Element bị gỡ thì context hết hiệu lực; `context.mounted` (từ Flutter 3.7) cho biết điều đó.

Chi tiết ba cây thuộc 10.1.1 Three Trees: Widget, Element, RenderObject (chưa có bài).

### 3. StatelessWidget: UI là hàm của cấu hình

`StatelessWidget` không có dữ liệu riêng thay đổi theo thời gian: UI chỉ phụ thuộc field do cha truyền vào và dữ liệu đọc qua `context`. `StatelessElement` gọi `widget.build(this)` khi:

1. Widget được chèn vào cây lần đầu.
2. Cha build lại và đưa vào vị trí này một widget **khác instance** (kể cả khi mọi field giống hệt).
3. Một `InheritedWidget` nó đã đọc qua `context` thay đổi (3.1.2).

"Stateless" không có nghĩa là không bao giờ build lại, mà là widget **không tự yêu cầu** build lại.

#### Ví dụ: huy hiệu trạng thái đơn hàng

**Bài toán:** danh sách đơn hàng cần nhãn trạng thái tô màu theo theme. Trạng thái do cha truyền, màu lấy từ theme: không có dữ liệu riêng, nên là `StatelessWidget`.

**Code:**

```dart
// order_status_badge.dart
import 'package:material_ui/material_ui.dart';

enum OrderStatus { pending, shipping, delivered, cancelled }

class OrderStatusBadge extends StatelessWidget {
  const OrderStatusBadge({super.key, required this.status});

  final OrderStatus status; // cấu hình duy nhất, do cha truyền vào

  @override
  Widget build(BuildContext context) {
    // Theme.of đọc ColorScheme từ vị trí của widget này trong cây (cơ chế ở 3.1.2)
    final colors = Theme.of(context).colorScheme;
    final (label, background) = switch (status) {
      OrderStatus.pending => ('Chờ xác nhận', colors.secondaryContainer),
      OrderStatus.shipping => ('Đang giao', colors.primaryContainer),
      OrderStatus.delivered => ('Đã giao', colors.tertiaryContainer),
      OrderStatus.cancelled => ('Đã huỷ', colors.errorContainer),
    };
    return DecoratedBox(
      decoration: BoxDecoration(
        color: background,
        borderRadius: BorderRadius.circular(12),
      ),
      child: Padding(
        padding: const EdgeInsets.symmetric(horizontal: 10, vertical: 4),
        child: Text(label, style: Theme.of(context).textTheme.labelMedium),
      ),
    );
  }
}
```

Từ Flutter 3.50, `package:flutter/material.dart` bị deprecate; widget Material (`Theme`, `Icons`, `ListTile`…) import từ package `material_ui` (có từ 3.47). Việc tách này và `ThemeData` được học ở [3.2.1 Material 3 and Cupertino Styling](../styling/material_cupertino_styling.md).

**Kết quả:** truyền `OrderStatus.shipping` thì nhãn hiện "Đang giao" trên nền `primaryContainer`; chuyển app sang dark mode thì nhãn tự đổi màu (trường hợp 3), không cần code thêm.

### 4. StatefulWidget và State: vì sao tách hai object

Dữ liệu **tự thay đổi** (số lượng đang chọn, text đang gõ) không thể nằm trong widget, vì widget bất biến và bị tạo lại mỗi lần cha build. Flutter tách làm hai:

- **`StatefulWidget`**: vẫn là bản vẽ bất biến chứa cấu hình từ cha; việc duy nhất là `createState()`.
- **`State<T>`**: object có thể thay đổi, chứa dữ liệu cục bộ và hàm `build()`. Nó được tạo **một lần** cùng Element và sống cùng Element đó.

Constructor của `StatefulElement` gọi `widget.createState()` rồi gán `state._element = this`, `state._widget = widget`. Từ đó `state.widget` luôn trỏ tới **widget mới nhất** ở vị trí này (cha build lại chỉ đổi tham chiếu này), `state.context` là Element, và `State` chỉ mất khi Element bị gỡ vĩnh viễn.

> [!NOTE]
> Compose lưu `remember { mutableStateOf(1) }` trong slot table theo **vị trí gọi**; Flutter lưu dữ liệu trong `State` theo **vị trí trong cây**. Cả hai dựa trên vị trí, nên đều cần key khi danh sách đổi thứ tự (mục 7). Khác biệt: Compose tự theo dõi nơi đọc `MutableState`, còn Flutter chỉ build lại khi bạn gọi `setState` (mục 6). Xem [Remember and Recomposition](../../../../knowledge/android/docs/jetpack_compose_ui/remember_and_recomposition.md).

#### Ví dụ: ô chọn số lượng giữ giá trị khi tồn kho cập nhật

**Bài toán:** trang sản phẩm có ô chọn số lượng "−"/"+". Số tối đa (tồn kho) do trang cha truyền và đổi khi server cập nhật; số người dùng đang chọn phải giữ nguyên khi cha build lại.

**Luồng chạy:**

1. Lần đầu, framework tạo `StatefulElement` và gọi `createState()`; `_quantity` bằng 1.
2. Bấm "+": `setState` tăng `_quantity`, State build lại.
3. Tồn kho đổi, cha tạo một `QuantityStepper` **mới** với `maxQuantity: 3`. Cùng kiểu, cùng key, nên framework giữ Element và `State` cũ, chỉ gán `state.widget` mới.
4. `build()` đọc `widget.maxQuantity` mới và `_quantity` cũ.

```mermaid
sequenceDiagram
    participant Page as ProductPage
    participant El as StatefulElement
    participant St as _QuantityStepperState
    Page->>El: (1) QuantityStepper(maxQuantity: 5) lần đầu
    El->>St: (1) createState(), _quantity = 1
    Note over St: (2) bấm "+" thì setState, _quantity = 2
    Page->>El: (3) QuantityStepper(maxQuantity: 3) mới
    El->>St: (3) cùng type và key nên giữ State, gán widget mới
    El->>St: (4) build() đọc widget.maxQuantity = 3, _quantity = 2
```

**Code:**

```dart
// quantity_stepper.dart
import 'package:material_ui/material_ui.dart';

class QuantityStepper extends StatefulWidget {
  const QuantityStepper({super.key, required this.maxQuantity});

  final int maxQuantity; // cấu hình từ cha, có thể khác ở mỗi lần cha build

  @override
  State<QuantityStepper> createState() => _QuantityStepperState(); // (1)
}

class _QuantityStepperState extends State<QuantityStepper> {
  int _quantity = 1; // (1) dữ liệu sống cùng Element, không mất khi widget được tạo lại

  void _change(int delta) {
    setState(() {
      _quantity = (_quantity + delta).clamp(1, widget.maxQuantity); // (2)
    });
  }

  @override
  Widget build(BuildContext context) {
    // (4) widget luôn là cấu hình mới nhất, _quantity là state được giữ lại
    return Row(
      mainAxisSize: MainAxisSize.min,
      children: [
        IconButton(
          onPressed: _quantity > 1 ? () => _change(-1) : null,
          icon: const Icon(Icons.remove),
        ),
        Text('$_quantity'),
        IconButton(
          onPressed: _quantity < widget.maxQuantity ? () => _change(1) : null,
          icon: const Icon(Icons.add),
        ),
      ],
    );
  }
}
```

**Kết quả:** bấm "+" lên 2, rồi tồn kho đổi từ 5 xuống 3: ô vẫn hiện 2. Nếu tồn kho giảm **dưới** số đang chọn, `_quantity` vẫn giữ giá trị cũ; điều chỉnh theo cấu hình mới là việc của `didUpdateWidget` (mục 5).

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
    initialized --> ready: (3) didChangeDependencies() rồi build()
    ready --> ready: (4) setState, didUpdateWidget, didChangeDependencies rồi build()
    ready --> inactive: (5) deactivate()
    inactive --> ready: (6) activate() trong cùng frame
    inactive --> defunct: (7) dispose() ở cuối frame
    defunct --> [*]
```

`inactive` là trạng thái của Element, vẽ riêng để thấy khoảng giữa `deactivate` và `dispose`.

#### Ví dụ: thẻ theo dõi giao hàng realtime

**Bài toán:** thẻ trạng thái giao hàng nhận dữ liệu từ một `Stream` theo `orderId`; trên tablet, chọn đơn khác ở danh sách bên trái thì thẻ bên phải nhận `orderId` mới. Thẻ phải mở kết nối khi xuất hiện, **đổi kết nối** khi `orderId` đổi, đóng khi biến mất. `StreamSubscription` được học ở [1.3.2 Streams](../../session_01/async/streams.md).

**Luồng chạy:**

1. Framework gọi `createState()`.
2. `initState()` đăng ký stream của `widget.orderId`.
3. `build()` lần đầu: chưa có dữ liệu, hiện "Đang kết nối…".
4. Mỗi sự kiện: `setState` lưu trạng thái mới, thẻ build lại.
5. Chọn đơn khác: framework gọi `didUpdateWidget(oldWidget)`; thẻ huỷ subscription cũ, đăng ký stream mới, rồi framework tự gọi `build()`.
6. Thẻ bị gỡ: cuối frame, `dispose()` huỷ subscription.

```mermaid
sequenceDiagram
    participant Parent as OrderDetailPane
    participant St as _DeliveryTrackerCardState
    participant Repo as DeliveryRepository
    Parent->>St: (1) createState()
    St->>Repo: (2) initState() gọi watchDelivery(A1).listen
    St->>St: (3) build() hiện Đang kết nối
    Repo-->>St: (4) DeliveryStatus thì setState rồi build()
    Parent->>St: (5) didUpdateWidget(old) với orderId B7
    St->>Repo: (5) cancel subscription A1, listen B7
    St->>St: (5) framework gọi build()
    Parent->>St: (6) thẻ bị gỡ, cuối frame dispose()
    St->>Repo: (6) cancel subscription B7
```

**Code:**

```dart
// delivery_tracker_card.dart
import 'dart:async';

import 'package:material_ui/material_ui.dart';

class DeliveryStatus {
  const DeliveryStatus({required this.description, required this.etaMinutes});
  final String description;
  final int etaMinutes;
}

abstract interface class DeliveryRepository {
  Stream<DeliveryStatus> watchDelivery(String orderId);
}

class DeliveryTrackerCard extends StatefulWidget {
  const DeliveryTrackerCard({
    super.key,
    required this.orderId,
    required this.repository,
  });

  final String orderId;
  final DeliveryRepository repository;

  @override
  State<DeliveryTrackerCard> createState() => _DeliveryTrackerCardState(); // (1)
}

class _DeliveryTrackerCardState extends State<DeliveryTrackerCard> {
  StreamSubscription<DeliveryStatus>? _subscription;
  DeliveryStatus? _status;

  @override
  void initState() {
    super.initState();
    _subscribe(); // (2)
  }

  @override
  void didUpdateWidget(DeliveryTrackerCard oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (oldWidget.orderId != widget.orderId ||
        oldWidget.repository != widget.repository) {
      _subscription?.cancel(); // (5) bỏ stream của đơn cũ
      _status = null; // không cần setState: framework luôn build sau didUpdateWidget
      _subscribe();
    }
  }

  void _subscribe() {
    _subscription = widget.repository.watchDelivery(widget.orderId).listen(
      (status) => setState(() => _status = status), // (4)
    );
  }

  @override
  void dispose() {
    _subscription?.cancel(); // (6) không huỷ thì stream còn gọi setState sau khi State đã chết
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final status = _status;
    if (status == null) {
      return const ListTile(title: Text('Đang kết nối…')); // (3)
    }
    return ListTile(
      leading: const Icon(Icons.local_shipping),
      title: Text(status.description),
      subtitle: Text('Dự kiến còn ${status.etaMinutes} phút'),
    );
  }
}
```

**Kết quả:** chọn B7 thì thẻ về "Đang kết nối…" rồi hiện trạng thái B7, không còn sự kiện nào của A1 lọt vào. Xoá thân `didUpdateWidget`: thẻ của B7 vẫn hiện trạng thái A1, vì `State` được giữ lại và `initState` không chạy lần nữa.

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
// checkout_summary.dart: _CheckoutSummaryState
void _applyCoupon(Coupon coupon) {
  setState(() => _coupon = coupon);
  setState(() => _discount = coupon.amountOff);
  setState(() => _total = _subtotal - _discount); // vẫn chỉ một lần build ở frame sau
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
    U->>St: (1) bấm, setState đổi _liked và _count
    St->>Api: (2) await setLiked(postId)
    Note over U,St: (3) người dùng có thể rời màn hình, State bị dispose
    Api-->>St: (4) xong, kiểm tra mounted
    St->>St: (5) lỗi thì setState hoàn tác và hiện SnackBar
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

#### Ví dụ: checklist chuyến đi bị lệch checkbox khi xoá dòng

**Bài toán:** checklist "Chuẩn bị chuyến đi" có ba dòng (Hộ chiếu, Sạc điện thoại, Vé máy bay), mỗi dòng tự giữ trạng thái "đã xong" trong `State` và có nút xoá. Tích "Hộ chiếu" rồi xoá nó: dòng "Sạc điện thoại" bỗng hiện đã tích.

**Luồng chạy:**

1. Cha build ba `ChecklistTile` không key; framework tạo Element E0, E1, E2, mỗi cái có `State` với `_done = false`.
2. Tích "Hộ chiếu": State của E0 có `_done = true`.
3. Xoá "Hộ chiếu": cha `setState`, `build` trả về [Sạc điện thoại, Vé máy bay].
4. `Column` ghép từ đầu danh sách: E0 (đang mang "Hộ chiếu") với widget "Sạc điện thoại". `canUpdate` đúng vì cùng kiểu và hai key đều `null`.
5. E0 được cập nhật bằng "Sạc điện thoại" và **giữ State cũ** (`_done = true`); E1 nhận "Vé máy bay"; E2 bị gỡ và `dispose`.
6. Màn hình: "Sạc điện thoại" đã tích. Dữ liệu đúng, nhưng State lệch một dòng.

Có `key: ValueKey(item.id)` thì ở bước 4 key `passport` khác `charger`, `canUpdate` sai; framework ghép tiếp từ cuối danh sách và theo key: E1 nhận `charger`, E2 nhận `ticket`, E0 không khớp key nào nên bị gỡ cùng State đã tích của nó.

```mermaid
flowchart TD
    A["(3) cha build lại với 2 widget"] --> B{"(4) canUpdate(E0, Sạc điện thoại)?"}
    B -->|"không key: cùng type, null == null"| C["(5) E0 nhận widget Sạc, giữ State _done = true"]
    C --> D["(6) Sạc điện thoại hiện đã tích"]
    B -->|"ValueKey: passport khác charger"| E["ghép từ cuối danh sách, so theo key"]
    E --> F["E1 nhận charger, E2 nhận ticket, giữ đúng State"]
    E --> G["E0 không khớp key nào: gỡ và dispose"]
```

**Code (phiên bản lỗi, dòng sửa được đánh dấu):**

```dart
// trip_checklist.dart
import 'package:material_ui/material_ui.dart';

class ChecklistItem {
  const ChecklistItem({required this.id, required this.title});
  final String id;
  final String title;
}

class ChecklistTile extends StatefulWidget {
  const ChecklistTile({super.key, required this.title, required this.onDelete});

  final String title;
  final VoidCallback onDelete;

  @override
  State<ChecklistTile> createState() => _ChecklistTileState();
}

class _ChecklistTileState extends State<ChecklistTile> {
  bool _done = false; // (1) state cục bộ của từng dòng

  @override
  Widget build(BuildContext context) {
    return CheckboxListTile(
      value: _done,
      onChanged: (value) => setState(() => _done = value ?? false), // (2)
      title: Text(widget.title),
      secondary: IconButton(
        icon: const Icon(Icons.delete_outline),
        onPressed: widget.onDelete,
      ),
    );
  }
}

class TripChecklist extends StatefulWidget {
  const TripChecklist({super.key});

  @override
  State<TripChecklist> createState() => _TripChecklistState();
}

class _TripChecklistState extends State<TripChecklist> {
  final List<ChecklistItem> _items = [
    const ChecklistItem(id: 'passport', title: 'Hộ chiếu'),
    const ChecklistItem(id: 'charger', title: 'Sạc điện thoại'),
    const ChecklistItem(id: 'ticket', title: 'Vé máy bay'),
  ];

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        for (final item in _items)
          ChecklistTile(
            // (4) thiếu dòng dưới: Element được ghép theo vị trí, State lệch dòng
            // key: ValueKey(item.id), // sửa: ghép theo id
            title: item.title,
            onDelete: () => setState(() => _items.remove(item)), // (3)
          ),
      ],
    );
  }
}
```

**Kết quả:** bỏ comment dòng `key` thì hai dòng còn lại giữ đúng trạng thái. Sắp xếp lại danh sách khi thiếu key cho cùng lỗi, cùng cách sửa.

> [!TIP]
> `ValueKey(index)` không sửa được lỗi này: sau khi xoá, index của "Sạc điện thoại" là 0, trùng key cũ của "Hộ chiếu". Key phải đi theo **dữ liệu**, không theo vị trí.

Danh sách lazy (`ListView.builder`) có cơ chế ghép riêng nhưng cùng nguyên tắc; phần "Ví dụ thực tế" dùng `findChildIndexCallback` để giữ `State` trong trường hợp đó.

### 8. const widget: cắt rebuild từ gốc

`updateChild` kiểm tra **trước tiên** `child.widget == newWidget`, tức `identical`. Cùng instance với lần trước thì framework bỏ qua hoàn toàn subtree đó. Instance mới (dù field giống hệt) luôn qua `update`, và `StatelessElement.update` gọi `rebuild(force: true)`: con build lại, rồi cháu, cho tới khi gặp widget cùng instance hoặc khác kiểu.

`const` là cách đơn giản nhất để có cùng instance: lời gọi `const` với cùng đối số được Dart **canonicalize** thành một instance lúc biên dịch ([1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md)). Vì vậy nên tách phần tĩnh thành `StatelessWidget` có `const` constructor thay vì hàm helper `Widget _buildTerms()` (tạo cây mới mỗi lần gọi, không có Element riêng). Widget phụ thuộc dữ liệu runtime thì không `const` được; khi đó cắt rebuild bằng cách đẩy state xuống thấp hơn. Đo và tối ưu sâu hơn thuộc 10.2.2 Build Cost Optimization and Const (chưa có bài).

#### Ví dụ: đồng hồ đếm ngược flash sale

**Bài toán:** đầu trang flash sale có đồng hồ cập nhật mỗi giây, bên dưới là khối điều khoản không đổi; mỗi giây chỉ chữ đếm ngược nên build lại.

**Luồng chạy:**

1. `Timer.periodic` gọi `setState` mỗi giây.
2. `build()` trả về cây mới: `Text` đếm ngược là instance mới, `const FlashSaleTerms()` là instance cũ.
3. `updateChild` thấy `FlashSaleTerms` cùng instance nên bỏ qua cả subtree; chỉ `Text` được cập nhật.

```mermaid
flowchart TD
    A["(1) Timer mỗi giây gọi setState"] --> B["(2) build() trả về cây widget mới"]
    B --> C{"(3) child.widget == newWidget?"}
    C -->|"Text mới: khác instance"| D["update, RenderParagraph vẽ lại số giây"]
    C -->|"const FlashSaleTerms: cùng instance"| E["bỏ qua cả subtree điều khoản"]
```

**Code:**

```dart
// flash_sale_header.dart
import 'dart:async';

import 'package:flutter/widgets.dart'; // chỉ dùng widget nền tảng

class FlashSaleHeader extends StatefulWidget {
  const FlashSaleHeader({super.key, required this.endsAt});

  final DateTime endsAt;

  @override
  State<FlashSaleHeader> createState() => _FlashSaleHeaderState();
}

class _FlashSaleHeaderState extends State<FlashSaleHeader> {
  late final Timer _ticker;
  late Duration _remaining;

  @override
  void initState() {
    super.initState();
    _remaining = widget.endsAt.difference(DateTime.now());
    _ticker = Timer.periodic(const Duration(seconds: 1), (_) {
      setState(() => _remaining = widget.endsAt.difference(DateTime.now())); // (1)
    });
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
        Text('Kết thúc sau $mm:$ss'), // (2) instance mới mỗi giây
        const FlashSaleTerms(), // (2)(3) cùng instance: không build lại
      ],
    );
  }
}

class FlashSaleTerms extends StatelessWidget {
  const FlashSaleTerms({super.key});

  @override
  Widget build(BuildContext context) {
    return const Padding(
      padding: EdgeInsets.all(16),
      child: Text(
        'Mỗi khách hàng mua tối đa 2 sản phẩm. Không áp dụng cùng mã giảm giá khác. '
        'Đơn huỷ sau khi thanh toán được hoàn tiền trong 7 ngày làm việc.',
      ),
    );
  }
}
```

**Kết quả:** đặt `debugPrint('build FlashSaleTerms')` trong `FlashSaleTerms.build`: log chỉ in một lần. Bỏ `const` trước `FlashSaleTerms()`: log in mỗi giây.

### 9. Lifting state up và chọn Stateless hay Stateful

Câu hỏi thiết kế quan trọng nhất là **state nên nằm ở đâu**. Quy tắc (chung với Compose): đặt state ở **widget cha chung thấp nhất** của mọi widget cần đọc hoặc ghi nó. Chuyển state từ con lên cha gọi là **lifting state up (nâng state lên)**: cha giữ state; con thành `StatelessWidget` nhận **giá trị** và **callback** (`ValueChanged<T>`, `VoidCallback`); con gọi callback, cha `setState` và truyền giá trị mới xuống.

Tài liệu Flutter phân biệt **ephemeral state** (của một widget: tab đang chọn, text đang gõ), hợp với `setState`, với **app state** (nhiều màn hình cần: giỏ hàng, phiên đăng nhập), thường cần công cụ khác: [3.1.2 InheritedWidget](inherited_widget.md), rồi 4.1.1 ChangeNotifier and ValueNotifier, 4.2.1 Provider (chưa có bài).

| Tình huống | Chọn |
|---|---|
| UI chỉ phụ thuộc cấu hình từ cha và InheritedWidget | `StatelessWidget` |
| Dữ liệu tự thay đổi mà chỉ widget đó cần | `StatefulWidget` |
| Sở hữu object có vòng đời: `TextEditingController`, `AnimationController`, `FocusNode`, `StreamSubscription`, `Timer` | `StatefulWidget`, tạo trong `initState`, huỷ trong `dispose` |
| Nhiều widget anh em hoặc widget cha cần cùng dữ liệu | Nâng state lên cha chung |
| Dữ liệu dùng ở nhiều màn hình hoặc qua nhiều tầng | State management (3.1.2, Session 04) |

#### Ví dụ: checklist hiển thị tiến độ "Đã chuẩn bị 2/3"

**Bài toán:** checklist ở mục 7 cần thêm tiêu đề "Đã chuẩn bị 2/3". Cha không đọc được `_done` nằm trong State của từng dòng, nên state phải được nâng lên.

**Luồng chạy:**

1. `ChecklistTile` thành `StatelessWidget`, nhận `item` và `onChanged`.
2. Tích một dòng: `CheckboxListTile` gọi `onChanged(true)`, dòng chuyển lên cha.
3. Cha `setState`, thay item bằng bản sao có `done: true`.
4. Cha build lại: tiêu đề tính lại tiến độ, các dòng nhận `done` mới.

```mermaid
sequenceDiagram
    participant U as Người dùng
    participant Tile as ChecklistTile
    participant Parent as _TripChecklistState
    U->>Tile: (2) tích "Hộ chiếu"
    Tile->>Parent: (2) onChanged(true)
    Parent->>Parent: (3) setState, item.copyWith(done: true)
    Parent->>Tile: (4) build lại, truyền done = true
    Parent->>Parent: (4) tiêu đề "Đã chuẩn bị 1/3"
```

**Code:**

```dart
// trip_checklist.dart (phiên bản nâng state lên)
import 'package:material_ui/material_ui.dart';

class ChecklistItem {
  const ChecklistItem({required this.id, required this.title, this.done = false});
  final String id;
  final String title;
  final bool done;

  ChecklistItem copyWith({bool? done}) =>
      ChecklistItem(id: id, title: title, done: done ?? this.done);
}

class ChecklistTile extends StatelessWidget {
  const ChecklistTile({
    super.key,
    required this.item,
    required this.onChanged,
    required this.onDelete,
  });

  final ChecklistItem item; // (1) giá trị từ cha
  final ValueChanged<bool> onChanged; // (1) callback lên cha
  final VoidCallback onDelete;

  @override
  Widget build(BuildContext context) {
    return CheckboxListTile(
      value: item.done,
      onChanged: (value) => onChanged(value ?? false), // (2)
      title: Text(item.title),
      secondary: IconButton(
        icon: const Icon(Icons.delete_outline),
        onPressed: onDelete,
      ),
    );
  }
}

class TripChecklist extends StatefulWidget {
  const TripChecklist({super.key});

  @override
  State<TripChecklist> createState() => _TripChecklistState();
}

class _TripChecklistState extends State<TripChecklist> {
  List<ChecklistItem> _items = const [
    ChecklistItem(id: 'passport', title: 'Hộ chiếu'),
    ChecklistItem(id: 'charger', title: 'Sạc điện thoại'),
    ChecklistItem(id: 'ticket', title: 'Vé máy bay'),
  ];

  void _setDone(String id, bool done) {
    setState(() { // (3)
      _items = [
        for (final item in _items) item.id == id ? item.copyWith(done: done) : item,
      ];
    });
  }

  @override
  Widget build(BuildContext context) {
    final doneCount = _items.where((item) => item.done).length;
    return Column(
      children: [
        Text('Đã chuẩn bị $doneCount/${_items.length}'), // (4)
        for (final item in _items)
          ChecklistTile(
            key: ValueKey(item.id), // vẫn giữ key: danh tính theo dữ liệu
            item: item,
            onChanged: (done) => _setDone(item.id, done),
            onDelete: () => setState(() {
              _items = _items.where((other) => other.id != item.id).toList();
            }),
          ),
      ],
    );
  }
}
```

**Kết quả:** tích hai dòng thì tiêu đề hiện "Đã chuẩn bị 2/3"; xoá một dòng đã tích thì tiêu đề và các dòng còn lại đều đúng. Key vẫn nên giữ cho dòng có state cục bộ khác (animation, text đang gõ).

## Deep Dive: đọc updateChild và updateChildren trong framework.dart

**`Element.updateChild`** đã tóm ở bước 10 mục 6 và mục 8; ngoài ra `newWidget` là `null` thì Element con bị `deactivateChild`.

**`Element.updateChildren`** ghép con của `Row`, `Column`, `Stack` (`MultiChildRenderObjectElement` gọi nó). Comment trong source mô tả sáu bước: (1) đi từ đầu hai danh sách, ghép khi `canUpdate` đúng, dừng ở cặp đầu tiên không khớp; (2) đi từ cuối, chỉ so (chưa ghép) tới cặp không khớp; (3) phần giữa của danh sách cũ lập map key → Element, Element không key bị gỡ; (4) phần giữa danh sách mới: widget có key lấy Element cùng key trong map, widget không key tạo Element mới; (5) ghép phần cuối đã so ở bước 2; (6) Element còn trong map bị gỡ. Source ghi rõ widget có key ở cả hai danh sách sẽ được ghép, còn widget không key "might be synced but there is no guarantee": lỗi ở mục 7 xảy ra ngay ở bước 1.

**Sliver tự ghép con.** `ListView.builder` không dùng `updateChildren`. `SliverMultiBoxAdaptorElement.performRebuild` giữ con theo index; với Element cũ có key, nó gọi `delegate.findIndexByKey(key)` để tìm index mới. `SliverChildListDelegate` (của `ListView(children: ...)`) tự lập map key → index; `SliverChildBuilderDelegate` (của `ListView.builder`) chỉ tìm được nếu có `findChildIndexCallback`. Không có callback: khác key thì `State` bị tạo lại (mất nhưng không lệch), không key thì lệch như mục 7. Với `ListView.separated`, dùng `findItemIndexCallback` (`findChildIndexCallback` của constructor này bị deprecate sau v3.37 vì trả index tính cả separator).

**GlobalKey dời subtree.** Widget có `GlobalKey` xuất hiện ở vị trí mới thì `inflateWidget` gọi `_retakeInactiveElement`: lấy Element đang giữ key đó (gỡ khỏi cha cũ nếu cần), gắn vào chỗ mới và gọi `activate` thay vì tạo `State` mới. Vì `dispose` chỉ chạy ở `finalizeTree`, việc dời phải xảy ra trong cùng frame. Cái giá là registry toàn cục và subtree phải build lại ở chỗ mới, nên tài liệu khuyên dùng GlobalKey tiết kiệm.

## Ví dụ thực tế

### Ví dụ: giỏ hàng sửa số lượng và vuốt để xoá

**Bài toán:** giỏ hàng có các dòng sản phẩm, mỗi dòng có ô nhập số lượng (có thể đang gõ dở) và vuốt trái để xoá; tổng tiền phải luôn khớp. Ví dụ gom bốn quyết định: nâng danh sách lên `_CartScreenState`, text đang gõ là ephemeral state trong `TextEditingController` của từng dòng, controller theo đúng vòng đời, key đặt trên `Dismissible` (widget trực tiếp do `itemBuilder` trả về) kèm `findChildIndexCallback`.

**Luồng chạy:**

1. `_CartScreenState` giữ `_lines`, tính `_total` trong `build`.
2. `ListView.builder` dựng `Dismissible` có `ValueKey(productId)` bọc `CartLineTile`.
3. Sửa số lượng và bấm xác nhận: `_CartLineTileState` kiểm tra giá trị, gọi `onQuantityChanged`; cha `setState`.
4. Cha build lại: tổng tiền mới; `CartLineTile` nhận `line` mới, `didUpdateWidget` đồng bộ controller nếu số lượng bị đổi từ bên ngoài.
5. Vuốt xoá dòng đầu: `onDismissed` gọi `_remove`, cha `setState`.
6. Sliver gọi `findChildIndexCallback` với key của từng Element cũ để tìm index mới, nên các dòng còn lại **giữ nguyên** `State`, kể cả text đang gõ dở.
7. Element của dòng bị xoá bị gỡ; cuối frame, `dispose` huỷ controller của nó.

```mermaid
sequenceDiagram
    participant U as Người dùng
    participant Cart as _CartScreenState
    participant List as SliverList
    participant Tile as _CartLineTileState
    Cart->>List: (1)(2) build ListView.builder, key = ValueKey(productId)
    U->>Tile: (3) nhập số lượng, bấm xác nhận
    Tile->>Cart: (3) onQuantityChanged(4), setState
    Cart->>Tile: (4) line mới, didUpdateWidget đồng bộ controller
    U->>Cart: (5) vuốt xoá dòng đầu, setState
    Cart->>List: (6) build lại, findChildIndexCallback(key)
    List->>Tile: (6) dòng còn lại giữ State ở index mới
    List->>Tile: (7) dòng bị xoá, cuối frame dispose() controller
```

**Code:**

```dart
// cart_screen.dart
import 'package:flutter/services.dart';
import 'package:material_ui/material_ui.dart';

class CartLine {
  const CartLine({
    required this.productId,
    required this.name,
    required this.unitPrice,
    required this.quantity,
  });

  final String productId;
  final String name;
  final int unitPrice; // VND
  final int quantity;

  CartLine copyWith({int? quantity}) => CartLine(
        productId: productId,
        name: name,
        unitPrice: unitPrice,
        quantity: quantity ?? this.quantity,
      );
}

class CartScreen extends StatefulWidget {
  const CartScreen({super.key, required this.initialLines});

  final List<CartLine> initialLines;

  @override
  State<CartScreen> createState() => _CartScreenState();
}

class _CartScreenState extends State<CartScreen> {
  late List<CartLine> _lines; // (1) state được nâng lên: tổng tiền cần nó

  @override
  void initState() {
    super.initState();
    _lines = List.of(widget.initialLines);
  }

  int get _total =>
      _lines.fold(0, (sum, line) => sum + line.unitPrice * line.quantity);

  void _updateQuantity(String productId, int quantity) {
    setState(() { // (3)
      _lines = [
        for (final line in _lines)
          line.productId == productId ? line.copyWith(quantity: quantity) : line,
      ];
    });
  }

  void _remove(String productId) {
    setState(() { // (5)
      _lines = _lines.where((line) => line.productId != productId).toList();
    });
  }

  int? _indexOfKey(Key key) { // (6) cho sliver biết Element có key này giờ ở index nào
    if (key is! ValueKey<String>) return null;
    final index = _lines.indexWhere((line) => line.productId == key.value);
    return index == -1 ? null : index;
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Giỏ hàng')),
      body: ListView.builder(
        itemCount: _lines.length,
        findChildIndexCallback: _indexOfKey,
        itemBuilder: (context, index) {
          final line = _lines[index];
          return Dismissible( // (2) widget trực tiếp trong danh sách mang key
            key: ValueKey(line.productId),
            direction: DismissDirection.endToStart,
            background: const ColoredBox(color: Colors.red),
            onDismissed: (_) => _remove(line.productId),
            child: CartLineTile(
              line: line,
              onQuantityChanged: (quantity) =>
                  _updateQuantity(line.productId, quantity),
            ),
          );
        },
      ),
      bottomNavigationBar: SafeArea(
        child: Padding(
          padding: const EdgeInsets.all(16),
          child: FilledButton(
            onPressed: _lines.isEmpty ? null : () {},
            child: Text('Thanh toán $_total đ'), // (1)(4)
          ),
        ),
      ),
    );
  }
}

class CartLineTile extends StatefulWidget {
  const CartLineTile({
    super.key,
    required this.line,
    required this.onQuantityChanged,
  });

  final CartLine line;
  final ValueChanged<int> onQuantityChanged;

  @override
  State<CartLineTile> createState() => _CartLineTileState();
}

class _CartLineTileState extends State<CartLineTile> {
  late final TextEditingController _quantityController;

  @override
  void initState() {
    super.initState();
    _quantityController = TextEditingController(text: '${widget.line.quantity}');
  }

  @override
  void didUpdateWidget(CartLineTile oldWidget) {
    super.didUpdateWidget(oldWidget);
    final text = '${widget.line.quantity}';
    // (4) số lượng đổi từ bên ngoài (ví dụ server điều chỉnh tồn kho): đồng bộ ô nhập
    if (oldWidget.line.quantity != widget.line.quantity &&
        _quantityController.text != text) {
      _quantityController.text = text;
    }
  }

  @override
  void dispose() {
    _quantityController.dispose(); // (7)
    super.dispose();
  }

  void _submit(String value) { // (3)
    final quantity = int.tryParse(value);
    if (quantity == null || quantity < 1) {
      _quantityController.text = '${widget.line.quantity}'; // nhập sai: trả lại giá trị cũ
      return;
    }
    widget.onQuantityChanged(quantity);
  }

  @override
  Widget build(BuildContext context) {
    final line = widget.line;
    return ListTile(
      title: Text(line.name),
      subtitle: Text('${line.unitPrice} đ x ${line.quantity}'),
      trailing: SizedBox(
        width: 56,
        child: TextField(
          controller: _quantityController,
          keyboardType: TextInputType.number,
          inputFormatters: [FilteringTextInputFormatter.digitsOnly],
          textAlign: TextAlign.center,
          onSubmitted: _submit,
        ),
      ),
    );
  }
}
```

**Kết quả:**

- Sửa số lượng dòng thứ hai thành 4 rồi xác nhận: phụ đề dòng đó và nút "Thanh toán" cập nhật cùng frame.
- Gõ dở "7" ở dòng thứ hai rồi vuốt xoá dòng đầu: dòng thứ hai trượt lên index 0 và **vẫn giữ** chữ "7".
- Bỏ `findChildIndexCallback` rồi lặp lại: dòng thứ hai vẫn đúng sản phẩm (key khác nhau nên không lệch), nhưng chữ "7" mất vì `State` bị tạo lại.

Định dạng tiền theo locale thuộc [3.2.3 Localization and Internationalization](../styling/localization_i18n.md); ví dụ dùng số nguyên để tập trung vào widget.

### Ví dụ: reset form khi đổi bản ghi đang sửa

Màn hình "Sửa địa chỉ giao hàng" dùng chung một form cho nhiều địa chỉ; chọn địa chỉ khác thì toàn bộ state của form (text đã sửa, lỗi validate) phải làm mới. Thay vì reset từng controller trong `didUpdateWidget`, đặt `key: ValueKey(address.id)` lên form: id đổi thì `canUpdate` sai, framework `dispose` State cũ và tạo State mới. Đây là dùng key **có chủ đích** để ép tạo state mới, chiều ngược lại của lỗi ở mục 7.

### Ví dụ: gọi validate của Form bằng GlobalKey

Chỗ dùng `GlobalKey` phổ biến và hợp lý nhất là gọi method của một `State` bên dưới từ widget bên trên: `final _formKey = GlobalKey<FormState>();` là **field của State** (tạo một lần), gắn vào `Form(key: _formKey, ...)`, rồi nút "Đăng nhập" gọi `_formKey.currentState!.validate()`.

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

- **Dữ liệu cần ở nhiều màn hình hoặc nhiều tầng** (giỏ hàng, phiên đăng nhập): nâng `setState` lên gốc làm cả cây build lại và phải truyền callback qua nhiều tầng. Dùng [3.1.2 InheritedWidget](inherited_widget.md) và Session 04.
- **Logic nghiệp vụ phức tạp** (gọi API, cache, retry) nằm trong `State`: khó test và tái sử dụng; tách ra lớp riêng (8.2.1 App Architecture and Layers, chưa có bài).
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

**3. Tạo Future hoặc gọi API trong `build`.** `FutureBuilder(future: api.fetchOrders(), ...)` gửi request mỗi lần build, mà build có thể chạy vì bàn phím hiện lên hay cha `setState`. Sửa: tạo Future một lần trong `initState`, lưu vào field.

**4. Không huỷ tài nguyên trong `dispose`.** Timer, subscription, listener giữ tham chiếu tới State đã chết (rò rỉ bộ nhớ) và gọi `setState` sau `dispose`. Sửa: mọi thứ tạo trong `initState` huỷ trong `dispose`; sau mỗi `await`, `if (!mounted) return;` (mục 6).

**5. Thiếu Key hoặc dùng key sai** (mục 7): `ValueKey(index)` không sửa được lệch state; `UniqueKey()` trong `build` làm `TextField` mất focus ngay khi gõ. Sửa: `ValueKey(item.id)` trên widget trực tiếp trong danh sách.

**6. `setState` với callback `async`.**

```dart
// ❌ debug báo "setState() callback argument returned a Future"
setState(() async {
  _orders = await repository.fetchOrders();
});

// ✅ chờ xong bên ngoài, rồi setState đồng bộ
final orders = await repository.fetchOrders();
if (!mounted) return;
setState(() => _orders = orders);
```

`setState` đánh dấu dirty ngay sau khi callback trả về; phần sau `await` chạy ở một event sau đó, khi frame có thể đã build với dữ liệu cũ.

**7. Hot reload không chạy lại `initState`.** Element và `State` được giữ qua hot reload (chỉ `reassemble` và `build` chạy lại), nên sửa code trong `initState` rồi hot reload sẽ không thấy gì đổi. Dùng hot restart; hai lệnh này được học ở 2.1.1 Flutter CLI and FVM (chưa có bài).

## Lịch sử phát triển

- **10/2015, framework "fn3"**: commit "Make fn3 the default widget framework" đưa vào kiến trúc hiện tại: widget bất biến tách khỏi `Element` (`Element implements BuildContext`), `State` tách khỏi widget, `_canUpdate` so `runtimeType` và `key`. Nhờ vậy cây mô tả được tạo lại mỗi lần build mà vẫn giữ state và RenderObject.
- **3/2016**: đổi tên `StatelessComponent`/`StatefulComponent` thành `StatelessWidget`/`StatefulWidget`.
- **5/2016**: `setState` bắt đầu kiểm tra callback trả về `Future` (PR #3992), vì lỗi truyền closure `async` quá phổ biến.
- **12/2018, Flutter 1.0**: bản stable đầu tiên; mô hình Stateless/Stateful/State ổn định từ đó.
- **5/2022, Dart 2.17 (Flutter 3.0)**: super parameters cho phép viết `{super.key}` thay vì `{Key? key} : super(key: key)`.
- **1/2023, Flutter 3.7**: thêm `BuildContext.mounted` (PR #111619). Trước đó chỉ có `State.mounted`, nên code dùng `context` sau `await` bên ngoài `State` không kiểm tra an toàn được.
- **8/2024, Flutter 3.24**: dirty list chuyển vào `BuildScope` (PR #147856, reland #149303) để `LayoutBuilder` không build hai lần; hành vi `setState` nhìn từ app không đổi.
- **`flutter_lints` 5.0.0**: bỏ `prefer_const_constructors` và hai lint `prefer_const_*` khác khỏi bộ mặc định (dart-lang/lints#205), vì cảnh báo tràn lan trong khi lợi ích của từng `const` lẻ thường nhỏ. `const` vẫn cắt rebuild (mục 8), chỉ không còn bị ép (11.2.1 Lints, Analysis and Code Style, chưa có bài).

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
- 4.1.1 ChangeNotifier and ValueNotifier (chưa có bài): khi `setState` không còn đủ để chia sẻ state.
- 9.1.1 Animation Controller, Curves and Ticker (chưa có bài): `AnimationController` trong `State`.
- 10.1.1 Three Trees: Widget, Element, RenderObject và 10.1.2 Build, Layout and Paint Pipeline (chưa có bài).
- 10.2.2 Build Cost Optimization and Const (chưa có bài): đo và giảm chi phí build.
- 11.1.2 Widget Testing and Golden Tests (chưa có bài): `pump` frame để kiểm chứng `setState` và Key.

## Tham khảo

- Source Flutter 3.50.0 (đọc trực tiếp tại tag `3.50.0`): [framework.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/widgets/framework.dart) (`Widget.canUpdate`, `State.setState`, `Element.markNeedsBuild`, `BuildOwner.scheduleBuildFor`, `BuildOwner.buildScope`, `Element.updateChild`, `Element.updateChildren`, `StatefulElement`), `widgets/binding.dart` (`WidgetsBinding.drawFrame`), `rendering/binding.dart` (`RendererBinding.drawFrame`), `widgets/sliver.dart` (`SliverMultiBoxAdaptorElement.performRebuild`).
- API: [StatelessWidget](https://api.flutter.dev/flutter/widgets/StatelessWidget-class.html), [StatefulWidget](https://api.flutter.dev/flutter/widgets/StatefulWidget-class.html), [State](https://api.flutter.dev/flutter/widgets/State-class.html), [State.setState](https://api.flutter.dev/flutter/widgets/State/setState.html), [BuildContext](https://api.flutter.dev/flutter/widgets/BuildContext-class.html), [BuildContext.mounted](https://api.flutter.dev/flutter/widgets/BuildContext/mounted.html), [BuildOwner](https://api.flutter.dev/flutter/widgets/BuildOwner-class.html), [Widget.canUpdate](https://api.flutter.dev/flutter/widgets/Widget/canUpdate.html), [Key](https://api.flutter.dev/flutter/foundation/Key-class.html), [GlobalKey](https://api.flutter.dev/flutter/widgets/GlobalKey-class.html), [SliverChildBuilderDelegate.findChildIndexCallback](https://api.flutter.dev/flutter/widgets/SliverChildBuilderDelegate/findChildIndexCallback.html).
- Docs: [Building user interfaces with Flutter](https://docs.flutter.dev/ui), [Adding interactivity](https://docs.flutter.dev/ui/interactivity) (widget tự quản state, cha quản state), [Differentiate between ephemeral state and app state](https://docs.flutter.dev/data-and-backend/state-mgmt/ephemeral-vs-app), [Flutter architectural overview](https://docs.flutter.dev/resources/architectural-overview), [DevTools Inspector](https://docs.flutter.dev/tools/devtools/inspector).
- Lint: [flutter_lints changelog](https://pub.dev/packages/flutter_lints/changelog), [use_build_context_synchronously](https://dart.dev/tools/linter-rules/use_build_context_synchronously).
- Lịch sử (repo [flutter/flutter](https://github.com/flutter/flutter)): commit 45c906d "Make fn3 the default widget framework" (10/2015), commit 95fc5ae "[rename fixit] \*Component\* -> \*Widget\*" (3/2016), [#3992](https://github.com/flutter/flutter/pull/3992), [#111619](https://github.com/flutter/flutter/pull/111619), [#147856](https://github.com/flutter/flutter/pull/147856), [#149303](https://github.com/flutter/flutter/pull/149303).
