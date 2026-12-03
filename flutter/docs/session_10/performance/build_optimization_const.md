---
id: flutter.performance.build_optimization_const
title: Build Cost Optimization and Const
summary: "Từ khóa `const` giúp trình biên dịch Dart canonicalize Widget thành một instance duy nhất, kích hoạt nhánh `identical(old, new) == true` trong `Element.updateChild` để dừng toàn bộ nhánh con ở O(1); kết hợp đẩy state xuống lá (`StatelessWidget` riêng thay cho hàm helper) và dùng `itemExtent` trên `ListView.builder` giữ chi phí Build luôn gọn nhẹ dưới 8,3 ms."
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 22 phút
tags: [flutter, performance, const, rebuild, listview]
prerequisites: [flutter.internals.three_trees_rendering, flutter.internals.render_pipeline, flutter.widgets.stateless_stateful]
related: [flutter.performance.memory_profiling, flutter.state.provider, flutter.animations.animated_widgets]
learning_outcomes:
  - Giải thích được cơ chế const canonicalization và lý do identical(oldWidget, newWidget) giúp cắt ngắn hoàn toàn cây rebuild.
  - Áp dụng được nguyên tắc đẩy state xuống lá (push state down) và tách Widget class thay cho hàm helper _build...().
  - Tối ưu được danh sách dài với ListView.builder, itemExtent / prototypeItem và Sliver thay cho shrinkWrap.
  - Nhận diện được các sai lầm làm tốn chi phí build như gọi async/sort nặng trong build() hoặc dùng Column bọc cả nghìn phần tử.
knowledge_gap: >
  Đặt `setState()` ở widget gốc của cả trang (chứa `Scaffold`, header, footer và `ListView`), dùng hàm `Widget _buildHeader()` thay vì `const _Header()`, hoặc nhét `ListView(shrinkWrap: true)` vào trong `SingleChildScrollView` khiến toàn bộ hàng trăm item bị build và layout cùng một lúc mỗi khi một số đếm nhỏ thay đổi.
---

# Build Cost Optimization and Const

## Vấn đề cần giải quyết

Giả sử bạn có một màn hình chi tiết khách sạn khá dài gồm ảnh bìa, danh sách 20 tiện nghi và một nút chọn số đêm ở dưới cùng (`-  2 đêm  +`). Khi người dùng bấm nút `+`:

1. **Tại sao nếu đặt biến `_nights` ở ngay đầu màn hình, toàn bộ phần ảnh bìa, mô tả và 20 tiện nghi phía trên đều phải chạy lại hàm `build()`?**
2. **Tại sao cùng viết một giao diện nhưng dùng `const _HotelHeader()` lại nhanh hơn hẳn gọi hàm helper `_buildHotelHeader()`, và tại sao `ListView` lồng `shrinkWrap: true` lại làm đơ máy khi danh sách lên 500 dòng?**

Tối ưu chi phí **pha Build (pha 2)** không phải mẹo vặt vi mô — đó là việc sắp xếp ranh giới cây Widget sao cho khớp hoàn toàn với cách `Element.updateChild` ([10.1.1 Three Trees](../internals/three_trees_rendering.md)) cắt tỉa cây.

## Sau khi học xong

- Giải thích được cơ chế const canonicalization và lý do identical(oldWidget, newWidget) giúp cắt ngắn hoàn toàn cây rebuild.
- Áp dụng được nguyên tắc đẩy state xuống lá (push state down) và tách Widget class thay cho hàm helper _build...().
- Tối ưu được danh sách dài với ListView.builder, itemExtent / prototypeItem và Sliver thay cho shrinkWrap.
- Nhận diện được các sai lầm làm tốn chi phí build như gọi async/sort nặng trong build() hoặc dùng Column bọc cả nghìn phần tử.

## Build Cost Optimization and Const là gì?

Tối ưu chi phí build là tập hợp kỹ thuật thu hẹp số lượng `Element` bị đánh dấu *dirty* và buộc phải gọi lại hàm `build()` trong mỗi khung hình, thông qua ba đòn bẩy chính: **`const` widget (ngắt mạch bằng `identical`)**, **đẩy state xuống đúng nhánh nhỏ nhất**, và **dựng lười (`ListView.builder` / `SliverList`) kèm chiều cao biết trước (`itemExtent`)**.

```mermaid
flowchart TB
    Root["BookingPage (StatelessWidget)"] --> H["const HotelHeader()<br/>identical == true → BỎ QUA build()"]
    Root --> C["NightCounterBar (StatefulWidget riêng)<br/>setState() chỉ rebuild đúng 1 thanh này!"]
    Root --> L["ListView.builder(itemExtent: 72)<br/>Chỉ build ~10 item đang thấy trên màn hình"]
```

## Cách hoạt động

### 1. Cơ chế `const` Canonicalization và nhánh `identical` O(1)

Trong Dart, mọi lời gọi `const` cùng kiểu và cùng giá trị tham số được trình biên dịch **hợp nhất (canonicalize) thành một instance duy nhất tại thời điểm biên dịch** ([1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md)).

Nhờ đó, khi widget cha bị buộc build lại (ví dụ do `MediaQuery` hoặc trạng thái của cha đổi) và trả về `const HotelHeader()`:
1. `newWidget` và `child.widget` cũ trỏ vào **cùng một địa chỉ bộ nhớ**.
2. `Element.updateChild` kiểm tra **`identical(child.widget, newWidget)`** → trả về **`true` ngay lập tức!**
3. Toàn bộ cây con gồm hàng chục `Element` bên dưới `HotelHeader` được **bỏ qua hoàn toàn** ở O(1), không hề tạo mới bất kỳ object Widget nào trong Young Space.

*Lưu ý tương đương khi không dùng được `const`:* Các widget nhận tham số `child:` từ bên ngoài (`AnimatedBuilder`, `ListenableBuilder`, `ValueListenableBuilder`, `Consumer` của `provider` — xem lại [4.2.1 Provider](../../session_04/state/provider.md)) cũng hoạt động theo đúng cơ chế `identical`: phần `child` được dựng 1 lần ở cha và truyền nguyên tham chiếu vào `builder`, nên khi notifier đổi, `child` không bao giờ rebuild!

### 2. Đẩy state xuống thấp & tách `Widget` class thay cho hàm helper `_build...()`

- **Đẩy state xuống lá (Push State Down):** Nếu chỉ có một hộp chọn số đêm hoặc một nút tim yêu thích thay đổi khi bấm, đừng để biến trạng thái đó trên `_BookingScreenState` bọc cả `Scaffold`. Hãy tách thành `StatefulWidget` con (hoặc bọc riêng nhánh đó bằng `ValueListenableBuilder` / `context.select`). Khi gọi `setState()`, phạm vi `BuildOwner.buildScope()` chỉ thu hẹp về đúng `Element` nhỏ xíu đó.
- **Tuyệt đối ưu tiên `StatelessWidget` tách riêng thay cho `Widget _buildHeader()`:** Một hàm helper chỉ trả về cây Widget gắn chung vào `Element` của cha — không có ranh giới `Element` riêng, không gắn được `const`, và cực khó đọc trong DevTools Widget Inspector.

### 3. Danh sách dài: `ListView.builder`, `itemExtent` và bẫy `shrinkWrap`

- **`ListView(children: [...])`:** Khởi tạo toàn bộ N phần tử trong danh sách ngay lập tức dù màn hình chỉ hiển thị 8 dòng. Luôn dùng **`ListView.builder`** (hoặc `SliverList.builder` bên trong `CustomScrollView`) để dựng lười chỉ những item nằm trong khung nhìn + vùng đệm nhỏ (`cacheExtent`).
- **`itemExtent` hoặc `prototypeItem`:** Khi các hàng có chiều cao giống nhau (ví dụ `72 px`), truyền `itemExtent: 72` (hoặc `prototypeItem: const _AmenityRow(...)`) giúp `ListView` tính thẳng vị trí khi nhảy tới dòng thứ 5.000 (`scrollController.jumpTo`) trong **O(1)** thay vì phải đo thử hàng nghìn item phía trên!
- **Tránh `shrinkWrap: true` lồng nhau:** `SingleChildScrollView` + `Column` + `ListView(shrinkWrap: true)` ép `ListView` mất khả năng dựng lười — nó buộc phải **build và layout toàn bộ N dòng** cùng lúc để biết tổng chiều cao trả về cho `Column`. Giải pháp chuẩn là ghép chúng thành các **`Sliver`** (như `SliverToBoxAdapter` + `SliverList`) trong một **`CustomScrollView`** duy nhất.

#### Ví dụ: cô lập `setState` xuống nhánh nhỏ kết hợp `const` và `ListView.builder(itemExtent: ...)`

**Bài toán:** Màn hình đặt phòng gồm phần tiêu đề khách sạn tĩnh, thanh chọn số đêm (`1..10`) bấm tăng/giảm liên tục, và danh sách 200 hạng mục tiện nghi đi kèm. Trước đây đặt `_nights` ngay tại màn hình gốc khiến mỗi lần bấm `+`/`-` cả tiêu đề lẫn các hàng danh sách đang thấy bị build lại; ta tái cấu trúc để chỉ riêng thanh đếm rebuild.

**Luồng chạy:**

1. Khi người dùng bấm nút `+` trên `NightCounterBar`, hàm `setState()` chỉ chạy ngay bên trong `_NightCounterBarState`.
2. `BuildOwner` chỉ đánh dấu *dirty* duy nhất `StatefulElement` của `NightCounterBar` — ranh giới state được đẩy xuống sát nút bấm.
3. Trong frame đó, chỉ `NightCounterBar` gọi lại `build()`, còn `const _HotelInfoHeader()` và toàn bộ các dòng `ListView.builder(itemExtent: 64)` phía dưới có **số lần `build()` bằng 0**.

```mermaid
sequenceDiagram
    participant User as Người dùng
    participant Counter as NightCounterBar (Stateful)
    participant Owner as BuildOwner
    participant Header as _HotelInfoHeader (const)
    participant List as ListView.builder (itemExtent: 64)

    User->>Counter: (1) Bấm nút "+" → setState(() => _nights++)
    Counter->>Owner: (2) Chỉ đánh dấu dirty cho NightCounterBarElement
    Owner->>Counter: (3) Gọi lại build() DUY NHẤT trên NightCounterBar
    Note over Header,List: Header (const) và 200 dòng List không chạy lại build()
```

**Code:**

```dart
import 'package:flutter/material.dart';

class HotelBookingPage extends StatelessWidget {
  const HotelBookingPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Đặt phòng')),
      body: Column(
        children: [
          const _HotelInfoHeader(),                                // (3) Widget class có const constructor
          const NightCounterBar(),                                 // (2) Đẩy state xuống nhánh lá riêng biệt
          Expanded(
            child: ListView.builder(
              itemCount: 200,
              itemExtent: 64,                                      // (3) Biết trước chiều cao hàng → cuộn/nhảy O(1)
              itemBuilder: (context, index) {
                return ListTile(
                  leading: const Icon(Icons.check_circle_outline), // Tái sử dụng const icon ở mọi dòng
                  title: Text('Tiện nghi phòng #${index + 1}'),
                );
              },
            ),
          ),
        ],
      ),
    );
  }
}

class _HotelInfoHeader extends StatelessWidget {
  const _HotelInfoHeader();                                        // Tách class thay cho hàm _buildHotelInfoHeader()

  @override
  Widget build(BuildContext context) {
    return const Padding(
      padding: EdgeInsets.all(16),
      child: Text(
        'Khách sạn Tràng An — Phòng hướng hồ',
        style: TextStyle(fontSize: 18, fontWeight: FontWeight.bold),
      ),
    );
  }
}

class NightCounterBar extends StatefulWidget {
  const NightCounterBar({super.key});

  @override
  State<NightCounterBar> createState() => _NightCounterBarState();
}

class _NightCounterBarState extends State<NightCounterBar> {
  int _nights = 1;

  @override
  Widget build(BuildContext context) {
    return Row(
      mainAxisAlignment: MainAxisAlignment.center,
      children: [
        IconButton(
          onPressed: _nights > 1 ? () => setState(() => _nights--) : null,
          icon: const Icon(Icons.remove),
        ),
        Text('$_nights đêm'),
        IconButton(
          onPressed: () => setState(() => _nights++),              // (1) Chỉ rebuild đúng nhánh NightCounterBar
          icon: const Icon(Icons.add),
        ),
      ],
    );
  }
}
```

**Kết quả:** Bật **Track Widget Builds** trong DevTools Performance khi bấm liên tục `+`/`-`, chỉ có `NightCounterBar` và widget `Text('$_nights đêm')` hiển thị sự kiện build — `_HotelInfoHeader` và 200 mục `ListTile` hoàn toàn không tốn chu kỳ CPU.

## Ví dụ thực tế

1. **Dùng `CustomScrollView` + `SliverList` thay cho `SingleChildScrollView` + `ListView(shrinkWrap: true)`:**

```dart
CustomScrollView(
  slivers: [
    const SliverToBoxAdapter(child: _HotelInfoHeader()),
    SliverFixedExtentList.builder(
      itemExtent: 64,
      itemCount: 200,
      itemBuilder: (context, index) => ListTile(title: Text('Mục #$index')),
    ),
  ],
)
```

2. **Dùng `context.select` trong `provider` hoặc `ref.watch(provider.select(...))` trong Riverpod:** Khi đọc một object lớn (vd `BookingSummary` có 15 trường) chỉ để hiện tổng tiền, dùng `.select((s) => s.totalPrice)` đảm bảo widget không chạy lại `build()` mỗi khi các trường khác như ghi chú hay giờ check-in thay đổi.

## Khi nào nên và không nên dùng

- **Luôn giữ thói quen mặc định:** bật rule lint `prefer_const_constructors` (sẽ cấu hình tự động ở Session 11), tách widget con thành `StatelessWidget`, dùng `ListView.builder` cho danh sách biến thiên độ dài, và đẩy state xuống thấp nhất có thể.
- **Không nên chia nhỏ quá mức cực đoan** (ví dụ tách mỗi cái `SizedBox(width: 8)` hay một dòng chữ nhỏ không đổi trong một form tĩnh thành 15 file class riêng rẽ) làm giảm khả năng đọc code khi toàn form hiếm khi rebuild.

## Sai lầm thường gặp

1. **Thực hiện tác vụ tốn CPU hoặc khởi tạo `Future` ngay trong hàm `build()`:** Gọi `items.sort(...)`, `jsonDecode(...)` hoặc `FutureBuilder(future: fetchTrips(), ...)` thẳng trong `build()` khiến mỗi lần giao diện dựng lại (như bật bàn phím, xoay màn hình) là danh sách bị sắp xếp lại hoặc **bắn lại request mạng mới liên tục**! Hãy tính toán trước trong ViewModel/Controller hoặc gọi async một lần ở `initState()`.
2. **Dùng `ListView(shrinkWrap: true)` bên trong `SingleChildScrollView`:** Vô hiệu hóa cơ chế dựng lười (*lazy rendering*), khiến 500 dòng đều bị dựng và layout ngay lúc vừa mở màn hình. Thay bằng `CustomScrollView` + `SliverList.builder` (`SliverFixedExtentList.builder`).
3. **Bật `Track Widget Builds` rồi tối ưu những hàm `build()` vốn chỉ tốn `0.1 ms`:** Nhiều widget đơn giản không `const` được cũng chỉ tốn vài micro-giây trong Young Space. Luôn nhìn vào **Frame Timing tổng (`> 8,3 ms / 16,6 ms`)** ở Profile mode để tìm đúng điểm nghẽn thật trước khi tách cấu trúc phức tạp.

## Trade-offs

- **`itemExtent` cố định vs chiều cao tự co giãn theo nội dung:**
  - *Có `itemExtent` / `prototypeItem`:* Cuộn siêu mượt, `jumpTo` tới bất kỳ chỉ số nào trong O(1); nhưng mọi item bắt buộc có chiều cao đồng nhất (dài quá phải cắt ellipsis).
  - *Không `itemExtent`:* Mỗi item tự do co giãn nhiều dòng khác nhau, đổi lại nếu nhảy tới vị trí rất xa, `Scrollable` phải ước lượng/đo qua nhiều item hơn.

## Lịch sử phát triển

Từ Flutter 2.5+ (2021), bộ template mặc định `flutter create` chính thức bật gói `flutter_lints` với các quy tắc **`prefer_const_constructors`** và **`use_key_in_widget_constructors`** — biến việc tận dụng đường tắt `identical` của `Element.updateChild` thành chuẩn mặc định cho toàn hệ sinh thái. Từ Flutter 3.16+, `SliverFixedExtentList.builder` và `ListView.builder(prototypeItem: ...)` giúp viết danh sách hiệu năng cao gọn hơn nhiều so với `SliverChildBuilderDelegate` truyền thống.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [10.1.1 Three Trees: Widget, Element, RenderObject](../internals/three_trees_rendering.md) (`identical` trong `Element.updateChild`), [10.1.2 Build, Layout and Paint Pipeline](../internals/render_pipeline.md), [3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md).
- **Liên quan trực tiếp:**
  - [4.2.1 Provider](../../session_04/state/provider.md): so sánh `watch`, `select` và `Consumer(child: ...)`.
  - [9.1.2 Implicit and Explicit Animated Widgets](../../session_09/animations/animated_widgets.md): tham số `child` tĩnh của `AnimatedBuilder`.
- **Học tiếp theo lộ trình:** Session 11 — [11.2.1 Lints, Analysis and Code Style](../../session_11/quality/lints_analysis_style.md) để bật tự động `prefer_const_constructors`, và [11.1.2 Widget Testing and Golden Tests](../../session_11/testing/widget_golden_testing.md) để viết test đếm số lần rebuild tự động.

## Tham khảo

- [Performance best practices — Minimize expensive operations & Control build cost](https://docs.flutter.dev/perf/best-practices), docs.flutter.dev.
- [`ListView` & `itemExtent` / `prototypeItem` API](https://api.flutter.dev/flutter/widgets/ListView-class.html) & [`CustomScrollView`](https://api.flutter.dev/flutter/widgets/CustomScrollView-class.html), api.flutter.dev.
- [Dart `const` constructors](https://dart.dev/language/constructors#constant-constructors), dart.dev.
