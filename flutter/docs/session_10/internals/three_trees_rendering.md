---
id: flutter.internals.three_trees_rendering
title: "Three Trees: Widget, Element, RenderObject"
summary: "Flutter tách UI thành Ba Cây có vòng đời khác nhau: `Widget` là bản mô tả cấu hình bất biến và cực rẻ; `Element` là thực thể sống giữ vị trí trên cây (`BuildContext`), giữ `State` và điều phối cập nhật qua `updateChild`; còn `RenderObject` đảm nhận đo kích thước (layout), vẽ (paint) và nhận chạm (hit-testing)."
status: reviewing
difficulty: advanced
depth: deep-dive
estimated_reading_time: 28 phút
tags: [flutter, internals, widget-tree, element-tree, render-object]
prerequisites: [flutter.widgets.stateless_stateful, flutter.widgets.inherited_widget]
related: [flutter.internals.render_pipeline, flutter.performance.build_optimization_const]
learning_outcomes:
  - Giải thích được vai trò tách biệt và vòng đời của ba cây Widget, Element và RenderObject trong Flutter.
  - Phân biệt được ComponentElement (StatelessElement, StatefulElement, InheritedElement) với RenderObjectElement.
  - Áp dụng được quy tắc Element.updateChild (identical và Widget.canUpdate) để dự đoán khi nào State và RenderObject được giữ lại hay tạo mới.
  - Nhận diện được các lỗi mất State hoặc dựng lại RenderObject đắt đỏ do thiếu Key hoặc đổi runtimeType sai cách.
knowledge_gap: >
  Nghĩ rằng mỗi lần gọi `setState()` trả về `Text('Hi')` là Flutter xóa sạch vẽ lại đối tượng đồ họa trên màn hình khiến lập trình viên né tránh `StatelessWidget` hoặc sợ gọi `build()`; ngược lại, không hiểu `Widget.canUpdate` (`runtimeType && key`) khiến việc đảo thứ tự hai widget cùng kiểu làm State gắn nhầm sang phần tử khác hoặc hủy sạch cây con.
---

# Three Trees: Widget, Element, RenderObject

## Vấn đề cần giải quyết

Trong giao diện khai báo (*declarative UI*), mỗi lần trạng thái thay đổi, hàm `build()` của bạn chạy lại và tạo mới hàng loạt đối tượng `Container`, `Row`, `Padding`, `Text`. Hai câu hỏi tự nhiên nảy ra:

1. **Nếu mỗi frame đều tạo mới cả trăm object Widget, tại sao giao diện không bị xóa trắng hay tốn tài nguyên GPU dựng lại vùng vẽ từ đầu?**
2. **Tại sao một `TextField` đang giữ con trỏ gõ chữ bỗng dưng mất sạch nội dung chỉ vì bạn chèn thêm một widget vào đầu danh sách, dù chính `TextField` đó vẫn ở trong cây?**

Câu trả lời nằm ở thiết kế **Ba Cây (*Three Trees*)** của Flutter: `Widget` chỉ là tờ bản vẽ dùng một lần, còn `Element` và `RenderObject` mới là công trình thật được giữ lại và sửa chữa tại chỗ qua từng frame.

## Sau khi học xong

- Giải thích được vai trò tách biệt và vòng đời của ba cây Widget, Element và RenderObject trong Flutter.
- Phân biệt được ComponentElement (StatelessElement, StatefulElement, InheritedElement) với RenderObjectElement.
- Áp dụng được quy tắc Element.updateChild (identical và Widget.canUpdate) để dự đoán khi nào State và RenderObject được giữ lại hay tạo mới.
- Nhận diện được các lỗi mất State hoặc dựng lại RenderObject đắt đỏ do thiếu Key hoặc đổi runtimeType sai cách.

## Three Trees: Widget, Element, RenderObject là gì?

Flutter chia mỗi thành phần giao diện thành ba tầng cây song hành với tuổi thọ tăng dần:

| Cây | Bản chất & tuổi thọ | Nhiệm vụ chính | Ai tạo ra? |
|---|---|---|---|
| **Widget Tree** | Đối tượng Dart `@immutable`, **rất nhẹ, tạo mới liên tục** | Mô tả cấu hình mong muốn tại thời điểm hiện tại (`color`, `padding`, `child`) | Developer viết trong `build()` |
| **Element Tree** | Thực thể sống bám vị trí cây; **chính là `BuildContext`** | Khớp `Widget` cũ/mới, giữ `State`, nối các widget với `RenderObject` | `Widget.createElement()` (framework gọi) |
| **RenderObject Tree** | Đối tượng đồ họa nặng, **sống lâu nhất**, tái sử dụng tối đa | Đo đạc `Constraints → Size`, tính tọa độ, vẽ lên layer và xử lý chạm (*hit-test*) | `RenderObjectWidget.createRenderObject()` |

```mermaid
flowchart LR
    subgraph W["1. Widget Tree (Cấu hình bất biến)"]
        W1["Padding(16)"] --> W2["DecoratedBox(teal)"]
    end
    subgraph E["2. Element Tree (Quản lý vòng đời = BuildContext)"]
        E1["SingleChildRenderObjectElement<br/>(giữ _widget = Padding)"] --> E2["SingleChildRenderObjectElement<br/>(giữ _widget = DecoratedBox)"]
    end
    subgraph R["3. RenderObject Tree (Layout & Paint thật)"]
        R1["RenderPadding"] --> R2["RenderDecoratedBox"]
    end
    W1 -. "mount / update" .-> E1
    W2 -. "mount / update" .-> E2
    E1 -->|"sở hữu"| R1
    E2 -->|"sở hữu"| R2
```

## Cách hoạt động

### 1. Hai họ `Element`: `ComponentElement` và `RenderObjectElement`

Không phải mọi `Widget` đều tạo ra một `RenderObject`! Cây `Element` gồm hai nhánh rõ rệt:

- **`ComponentElement` (`StatelessElement`, `StatefulElement`, `InheritedElement`):**
  - Không tự vẽ bất kỳ pixel nào — chúng **không có `RenderObject` riêng**.
  - Nhiệm vụ của chúng là tổ hợp các widget con (`build()`), giữ `State` (với `StatefulElement`), hoặc đăng ký phụ thuộc dữ liệu cha-con (với `InheritedElement`, xem lại [3.1.2 InheritedWidget](../../session_03/widgets/inherited_widget.md)).
- **`RenderObjectElement` (`SingleChildRenderObjectElement`, `MultiChildRenderObjectElement`, `LeafRenderObjectElement`):**
  - Tương ứng với các widget làm layout/vẽ thật như `Padding`, `Row`, `RichText`, `Opacity`, `CustomPaint`.
  - Khi `mount()` lần đầu, nó gọi `widget.createRenderObject(context)` và gắn `RenderObject` đó vào cây dựng hình. Khi widget thay đổi cấu hình (vd đổi `color` từ đỏ sang xanh), `Element` **không tạo `RenderObject` mới** mà chỉ gọi `widget.updateRenderObject(context, renderObject)` để sửa đúng trường màu đó!

### 2. Thuật toán `Element.updateChild`: trái tim của cơ chế tái sử dụng

Mỗi lần một `Element` build lại và trả về `newWidget` cho vị trí con của nó, framework gọi `updateChild(Element? child, Widget? newWidget, Object? newSlot)` với 4 nhánh quyết định theo thứ tự:

1. **`newWidget == null`:** Widget con bị xóa → gọi `deactivateChild(child)` (rời cây, hủy `RenderObject` và gọi `dispose()` nếu cuối frame không được gắn lại bằng `GlobalKey`).
2. **`child == null`:** Vị trí chưa có Element nào → gọi `inflateWidget(newWidget)` để tạo Element mới (`createElement()`) và gắn xuống cây (`mount()`).
3. **`child.widget == newWidget` (tức `identical`):** Do `Widget` đánh dấu `@nonVirtual operator ==` là kiểm tra `identical`, nhánh này xác định hai tham chiếu có trỏ tới **cùng một instance Widget trong RAM** hay không (nhờ `const` hoặc biến `child` lưu sẵn từ ngoài như ở `AnimatedBuilder` / `ListenableBuilder`). Nếu đúng, Flutter **dừng ngay lập tức tại O(1)** — không gọi `build()` trên toàn bộ nhánh con đó!
4. **`Widget.canUpdate(child.widget, newWidget)` là `true`:** Kiểm tra **`oldWidget.runtimeType == newWidget.runtimeType && oldWidget.key == newWidget.key`**:
   - Nếu **đúng**: **giữ nguyên `Element` cũ** (và giữ nguyên `State` + `RenderObject`), chỉ gọi `child.update(newWidget)` để cập nhật cấu hình mới.
   - Nếu **sai**: tháo bỏ `child` cũ (`deactivateChild`), rồi `inflateWidget(newWidget)` tạo cặp `Element` + `State` + `RenderObject` hoàn toàn mới.

#### Ví dụ: `Element.updateChild` giữ hay đánh tráo `State` khi hoán đổi hai ô nhập có và không có `Key`

**Bài toán:** Một hàng gồm hai thẻ `StatefulWidget` (`SeatTagChip`) tự đếm số lần bấm của riêng từng người (An màu xanh, Bình màu cam). Khi người dùng bấm nút **Đảo thứ tự**, An và Bình phải đổi chỗ cho nhau mà **vẫn giữ đúng số điểm của từng người**. Hãy xem điều gì xảy ra bên trong `Element.updateChild`.

**Luồng chạy:**

1. Người dùng bấm vào thẻ `"An"` để tăng bộ đếm `_taps` — biến này sống trên **`StatefulElement` gắn `ValueKey('an')`**, không nằm trên instance Widget `SeatTagChip`.
2. Khi bấm **"Đảo thứ tự"** (`setState` trên `_SeatSwapDemoState`), mảng con đổi thành `[Bình, An]`; `MultiChildRenderObjectElement` (`Row`) thấy slot 0 đổi từ `ValueKey('an')` sang `ValueKey('binh')` nên `Widget.canUpdate` trả `false` (nếu bỏ hẳn `Key`, `canUpdate` trả `true` theo vị trí và sẽ đánh tráo `_taps = 3` sang cho `"Bình"`!).
3. Thuật toán `updateChildren` tra bảng `oldKeyedChildren` theo `ValueKey`, lấy lại đúng `StatefulElement` của `"Bình"` và `"An"` rồi giữ nguyên `State` lẫn `RenderObject`, chỉ đổi vị trí `slot` trong `RenderFlex`.

```mermaid
sequenceDiagram
    participant User as Người dùng
    participant RowEl as MultiChildElement (Row)
    participant ElAn as StatefulElement (Key: 'an')
    participant ElBinh as StatefulElement (Key: 'binh')

    User->>ElAn: (1) Chạm thẻ An → tăng _taps trên StatefulElement
    User->>RowEl: (2) Bấm "Đảo thứ tự" → danh sách thành [Bình, An]
    RowEl->>RowEl: (2) Slot 0: oldKey('an') != newKey('binh') → canUpdate == false
    RowEl->>ElBinh: (3) Tra bảng oldKeyedChildren → khớp ValueKey('binh')!
    ElBinh->>ElBinh: (3) Giữ nguyên State & RenderObject, chỉ đổi slot 1 → 0
    RowEl->>ElAn: (3) Khớp ValueKey('an') → giữ _taps tại slot 0 → 1
```

**Code:**

```dart
import 'package:flutter/material.dart';

class SeatSwapDemo extends StatefulWidget {
  const SeatSwapDemo({super.key});

  @override
  State<SeatSwapDemo> createState() => _SeatSwapDemoState();
}

class _SeatSwapDemoState extends State<SeatSwapDemo> {
  bool _reversed = false;

  @override
  Widget build(BuildContext context) {
    final seats = <Widget>[
      const SeatTagChip(
        key: ValueKey('an'),                                       // (3) Định danh giúp oldKeyedChildren giữ đúng State
        passengerName: 'An',
        badgeColor: Colors.teal,
      ),
      const SeatTagChip(
        key: ValueKey('binh'),                                     // (3) Nếu bỏ key, canUpdate chỉ khớp theo vị trí!
        passengerName: 'Bình',
        badgeColor: Colors.deepOrange,
      ),
    ];

    final ordered = _reversed ? seats.reversed.toList() : seats;

    return Column(
      mainAxisSize: MainAxisSize.min,
      children: [
        Row(mainAxisSize: MainAxisSize.min, children: ordered),
        TextButton(
          onPressed: () => setState(() => _reversed = !_reversed), // (2) Đổi thứ tự con trong RowElement
          child: const Text('Đảo thứ tự'),
        ),
      ],
    );
  }
}

class SeatTagChip extends StatefulWidget {
  const SeatTagChip({
    super.key,
    required this.passengerName,
    required this.badgeColor,
  });

  final String passengerName;
  final Color badgeColor;

  @override
  State<SeatTagChip> createState() => _SeatTagChipState();
}

class _SeatTagChipState extends State<SeatTagChip> {
  int _taps = 0; // State sống trên StatefulElement, KHÔNG nằm trên Widget

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: () => setState(() => _taps++),                       // (1) Tăng bộ đếm lưu trên StatefulElement hiện tại
      child: Chip(
        backgroundColor: widget.badgeColor.withValues(alpha: 0.15),
        label: Text('${widget.passengerName}: $_taps'),
      ),
    );
  }
}
```

**Kết quả:** Bấm vào `"An"` 3 lần thành `An: 3`, rồi bấm `"Đảo thứ tự"`, thẻ `"An: 3"` di chuyển sang bên phải cùng đúng con số `3` và màu xanh ngọc vì `StatefulElement` có `ValueKey('an')` được dời slot nguyên vẹn. Nếu thử xóa hai dòng `key: ValueKey(...)`, khi bấm đảo chỗ bạn sẽ thấy `"Bình: 3"` (tên và màu đổi, còn `_taps = 3` của An bị dính lại ở vị trí đầu!).

## Ví dụ thực tế

1. **`BuildContext` chính là `Element`:** Mỗi tham số `BuildContext context` nhận được trong `build(BuildContext context)` thực chất chính là đối tượng `Element` tương ứng (`abstract interface class BuildContext`, `class Element implements BuildContext`). Nhờ vậy gọi `Theme.of(context)` là `Element` tự tra lên chuỗi `_parent` / `_inheritedElements` của cây Element để tìm `InheritedElement` gần nhất trong O(1).
2. **Bảo toàn `State` và `RenderObject` qua nhiều route với `GlobalKey`:** Khi chuyển cùng một video player (đang gắn `GlobalKey`) từ thẻ thu nhỏ sang màn toàn màn hình trong cùng một frame, `Element.inflateWidget` lấy lại `Element` cũ từ danh sách `_globalKeys` của `BuildOwner` (`retakeInactiveElement`), giữ nguyên bộ đệm giải mã video và `RenderObject` mà không khởi tạo lại từ đầu.

## Khi nào nên và không nên dùng

- **Hiểu và áp dụng Ba Cây mỗi ngày** khi thiết kế cây Widget phân tách phần tĩnh (`const`), quyết định nơi đặt `Key` (`ValueKey` trong danh sách thêm/xóa/sắp xếp lại, `GlobalKey` chỉ khi thật sự cần đọc `RenderObject` hoặc dời `Element` sang nhánh khác), và hiểu vì sao tách nhỏ `StatelessWidget` không làm chậm UI.
- **Không nên tự viết lớp `RenderObject` (`LeafRenderObjectWidget` / `RenderBox`) tùy chỉnh** trừ khi bạn dựng widget đo-vẽ đặc thù mà `CustomPaint` + `LayoutBuilder` không đáp ứng được (vd hệ thống layout tọa độ bảng tính hoặc text editor tùy biến).

## Sai lầm thường gặp

1. **Dùng hàm helper `Widget _buildHeader()` thay vì tách thành `StatelessWidget` riêng:** Hàm helper tạo ra một cục widget hòa chung vào `Element` của widget cha. Khi cha gọi `setState()`, cả cục widget đó bị build lại và không thể tự nhận biết khi nào chỉ mình nó thay đổi; còn khi tách thành `class _Header extends StatelessWidget` có `const _Header()`, nó có `Element` riêng và dừng build ngay tại nhánh `identical()` khi tham số không đổi.
2. **Dùng `UniqueKey()` bên trong `build()` cho phần tử danh sách:** Mỗi lần `build()` chạy lại, `UniqueKey()` sinh ra một key mới hoàn toàn → `Widget.canUpdate` luôn trả `false` → `Element` và `RenderObject` cũ bị hủy rồi tạo mới sạch sẽ ở mọi frame, làm mất `State` và giật cuộn. Hãy dùng `ValueKey(item.id)` hoặc `ObjectKey(item)` gắn với định danh ổn định của dữ liệu.
3. **Bọc điều kiện `if (flag) MyStateful() else Padding(child: MyStateful())` không có `GlobalKey`:** Ở nhánh `true`, root là `MyStateful`; ở nhánh `false`, root là `Padding`. Khi `flag` đổi, `Widget.canUpdate(MyStateful, Padding)` lập tức là `false`, làm `MyStateful` bị `unmount` rồi tạo lại từ đầu mất toàn bộ `State`.

## Trade-offs

- **Tách nhiều `StatelessWidget` nhỏ vs gom vào 1 `build()` lớn:**
  - *Tách nhỏ (`const` widget):* Dài hơn vài dòng khai báo class, nhưng cho phép khoanh vùng rebuild chính xác (`setState` hoặc `ValueListenableBuilder` chỉ làm bẩn đúng `Element` nhỏ) và tận dụng nhánh `identical() == true` trong `Element.updateChild`.
  - *Gom một khối:* Viết nhanh lúc đầu, nhưng mọi lần `setState()` ở trên buộc toàn bộ cây con chạy lại `build()` và phân bổ hàng loạt Widget mới trong Young Space.

## Lịch sử phát triển

Kiến trúc Ba Cây là nền tảng gốc của Flutter từ khi ra mắt (2017–2018), lấy cảm hứng từ khả năng diff cây hiệu quả của React nhưng tách hẳn tầng đồ họa (`RenderObject`) sống lâu trên bộ nhớ thay vì DOM trình duyệt. Trong các phiên bản Flutter 3.x gần đây (tới Flutter 3.50), hợp đồng `BuildContext` được siết chặt (`BuildContext.mounted` cho cả `StatelessWidget` từ 3.7, `abstract interface class` theo Dart 3) và `Element.updateChild` vẫn giữ nguyên đường tắt `identical` làm nền cho mọi tối ưu hiệu năng hiện đại.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [Session 10 Overview](../index.md), [3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md), [3.1.2 InheritedWidget](../../session_03/widgets/inherited_widget.md).
- **Học tiếp theo lộ trình:**
  - [10.1.2 Build, Layout and Paint Pipeline](render_pipeline.md): xem 3 cây vừa học phối hợp chạy qua 7 pha trong từng khung hình VSync ra sao.
  - [10.2.2 Build Cost Optimization and Const](../performance/build_optimization_const.md): biến quy tắc `identical` của `Element.updateChild` thành tốc độ thật cho màn hình phức tạp.

## Tham khảo

- [Architectural overview — The three trees](https://docs.flutter.dev/resources/architectural-overview) & [Inside Flutter](https://docs.flutter.dev/resources/inside-flutter), docs.flutter.dev.
- Source Flutter SDK (`packages/flutter/lib/src/widgets/framework.dart`): `Widget.canUpdate`, `Element.updateChild`, `ComponentElement`, `RenderObjectElement`.
