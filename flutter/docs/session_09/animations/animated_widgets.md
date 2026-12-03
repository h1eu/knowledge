---
id: flutter.animations.animated_widgets
title: Implicit and Explicit Animated Widgets
summary: "Implicit Animated Widgets (`AnimatedContainer`, `AnimatedOpacity`, `AnimatedSwitcher`) tự tạo và quản lý `AnimationController` bên trong để nội suy khi tham số thay đổi, phù hợp chuyển trạng thái một lần; ngược lại Explicit Animations (`AnimatedBuilder`, `AnimatedWidget`, `FadeTransition`) nhận `Animation` từ ngoài vào để lặp, đảo chiều, đồng bộ nhiều lớp và tối ưu bằng tham số `child` tĩnh."
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 25 phút
tags: [flutter, animation, implicit, explicit, animated-builder]
prerequisites: [flutter.animations.controller_curves_ticker, flutter.widgets.stateless_stateful]
related: [flutter.animations.hero_custom_transitions, flutter.styling.material_cupertino, flutter.styling.assets_fonts_images]
learning_outcomes:
  - Phân biệt được cơ chế hoạt động và ranh giới sử dụng giữa Implicit Animated Widgets và Explicit Animations.
  - Biết khi nào sử dụng AnimatedContainer, AnimatedOpacity, AnimatedSwitcher (với Key) hay TweenAnimationBuilder thay cho việc tự viết controller.
  - Áp dụng được AnimatedBuilder với tham số child tĩnh và các Transition widget (FadeTransition, SlideTransition) để đạt 60–120 FPS.
  - Nhận diện được các sai lầm hiệu năng như thiếu Key trong AnimatedSwitcher hoặc đặt widget tĩnh vào trong builder khiến cây con rebuild liên tục.
knowledge_gap: >
  Viết `AnimationController` dài dòng chỉ để ẩn/hiện một thẻ thông báo hoặc đổi chiều cao một hộp — việc mà `AnimatedOpacity`/`AnimatedContainer` làm trong 3 dòng; ngược lại cố nhồi hiệu ứng lặp vô hạn hay phối hợp nhiều chuyển động vào `TweenAnimationBuilder`, hoặc đặt toàn bộ cây UI vào trong hàm `builder` của `AnimatedBuilder` thay vì tách ra tham số `child` tĩnh làm CPU quá tải từng frame.
---

# Implicit and Explicit Animated Widgets

## Vấn đề cần giải quyết

Sau khi biết tạo `AnimationController` và `Ticker` ở [9.1.1 Animation Controller, Curves and Ticker](controller_curves_ticker.md), câu hỏi thực tế nảy sinh ngay trên bàn làm việc:

1. **Quá nhiều boilerplate cho hiệu ứng đơn giản:** Chẳng lẽ chỉ để đổi màu nền một cái thẻ khi được chọn hoặc làm mờ dần ảnh khi tải xong mà cũng phải chuyển `StatelessWidget` sang `StatefulWidget`, trộn `SingleTickerProviderStateMixin`, khởi tạo `AnimationController` và nhớ `dispose()`?
2. **Làm sao không build lại 100 widget con mỗi 16 ms khi phải tự điều khiển animation?** Nếu bạn có một biểu tượng xoay liên tục bọc lấy một thẻ chứa nhiều chữ và icon tĩnh, gọi sai cách sẽ khiến cả cụm chữ đó bị tạo lại 60–120 lần/giây.

Flutter giải quyết bài toán này bằng hai tầng Widget rõ rệt: **ImplicitlyAnimatedWidget** (tự động lo hết controller bên dưới) và **Explicit Animated Widgets** (tối ưu tối đa khi gắn `AnimationController` từ ngoài).

## Sau khi học xong

- Phân biệt được cơ chế hoạt động và ranh giới sử dụng giữa Implicit Animated Widgets và Explicit Animations.
- Biết khi nào sử dụng AnimatedContainer, AnimatedOpacity, AnimatedSwitcher (với Key) hay TweenAnimationBuilder thay cho việc tự viết controller.
- Áp dụng được AnimatedBuilder với tham số child tĩnh và các Transition widget (FadeTransition, SlideTransition) để đạt 60–120 FPS.
- Nhận diện được các sai lầm hiệu năng như thiếu Key trong AnimatedSwitcher hoặc đặt widget tĩnh vào trong builder khiến cây con rebuild liên tục.

## Implicit and Explicit Animated Widgets là gì?

- **Implicit Animated Widgets** (nhóm `Animated*` như `AnimatedContainer`, `AnimatedOpacity`, `AnimatedPadding`, `AnimatedAlign`, `AnimatedTheme`, `AnimatedCrossFade`, `AnimatedSwitcher`, và `TweenAnimationBuilder`) là các `StatefulWidget` đóng gói sẵn `AnimationController` bên trong: bạn chỉ truyền giá trị đích mới, mỗi khi `didUpdateWidget` thấy tham số thay đổi, Flutter tự động nội suy từ giá trị cũ sang giá trị mới.
- **Explicit Animated Widgets** (nhóm `*Transition` như `FadeTransition`, `ScaleTransition`, `SlideTransition`, `RotationTransition`, cùng `AnimatedBuilder` và `AnimatedWidget`) không tự tạo controller; chúng nhận `Animation<T>` (hoặc `Listenable`) từ bên ngoài để bạn toàn quyền `forward`, `reverse`, `repeat`, hay điều phối đồng bộ nhiều thành phần.

```mermaid
flowchart LR
    subgraph Implicit["Implicit (Tự động — StatelessWidget vẫn dùng được)"]
        P["Tham số mới<br/>(color, width, opacity)"] -->|"didUpdateWidget"| IC["Controller nội bộ<br/>(tự tạo & tự dispose)"]
        IC --> IW["Vẽ chuyển tiếp<br/>giá trị cũ → mới"]
    end
    subgraph Explicit["Explicit (Chủ động — cần Animation từ ngoài)"]
        EC["AnimationController /<br/>Listenable bên ngoài"] -->|"Nghe từng tick"| AB["AnimatedBuilder<br/>(chỉ rebuild phần động,<br/>tái dùng child tĩnh)"]
        EC -->|"Cập nhật trực tiếp"| FT["FadeTransition /<br/>SlideTransition<br/>(bỏ qua pha Build Widget)"]
    end
```

## Cách hoạt động

### 1. Nhóm Implicit: chọn đúng Widget cho từng tình huống

| Widget | Làm gì tốt nhất? | Lưu ý quan trọng |
|---|---|---|
| **`AnimatedContainer`** | Đổi đồng bộ `width`, `height`, `color`, `padding`, `borderRadius`, `alignment` | Chỉ animate thuộc tính của chính `Container`, **không** tự animate `Text` hay `child` bên trong |
| **`AnimatedOpacity`** | Làm mờ mượt `0.0 ↔ 1.0` | Khá gọn cho 1 lần hiện ảnh; nếu nhấp nháy/lặp liên tục nên dùng `FadeTransition` |
| **`AnimatedSwitcher`** | Hoán đổi 2 widget khác nhau (ví dụ icon *Play* ↔ *Pause*, số đếm `0` → `1`) | Nếu 2 widget **cùng runtimeType** (vd 2 cái `Text`), **bắt buộc gắn `Key`** (như `ValueKey(count)`) để Flutter nhận ra đó là widget mới |
| **`AnimatedCrossFade`** | Trộn chéo (cross-fade + đổi kích thước) giữa đúng 2 widget `firstChild` và `secondChild` | Cả 2 con đều ở trong cây nên giữ được state khi đổi qua lại |
| **`TweenAnimationBuilder<T>`** | Tự tạo implicit animation cho bất kỳ thuộc tính nào chưa có sẵn `Animated*` (vd góc xoay, giá trị số, shader) | Không cần tạo `StatefulWidget`, hỗ trợ `onEnd` |

### 2. Nhóm Explicit: vì sao `AnimatedBuilder` có tham số `child` tĩnh và `*Transition` còn nhanh hơn?

Khi dùng Explicit Animation, hai công cụ quan trọng nhất về hiệu năng là **`AnimatedBuilder`** và bộ **`*Transition`**:

1. **`AnimatedBuilder(animation: ..., builder: ..., child: ...)`:**
   - Mọi phần **không thay đổi** theo animation đặt vào tham số **`child:`** (bên ngoài `builder`). Flutter chỉ dựng nhánh `child` đó **một lần duy nhất**, rồi truyền nguyên tham chiếu Widget `child` đã dựng vào hàm `builder(context, child)` ở mỗi frame. Hàm `builder` chỉ cần bọc một lớp nhẹ bên ngoài như `Transform.rotate` hoặc `ClipRect` thay vì xây lại toàn bộ cây con.
2. **`FadeTransition`, `ScaleTransition`, `SlideTransition`, `RotationTransition`:**
   - Nhận thẳng `Animation<double>` / `Animation<Offset>`, không cần viết hàm `builder`.
   - Quan trọng hơn (sẽ phân tích sâu ở Session 10): `FadeTransition` gắn listener thẳng vào **`RenderAnimatedOpacity`** ở tầng **RenderObject** — mỗi tick VSync nó chỉ đổi giá trị opacity trên GPU Layer rồi đánh dấu **cần vẽ lại (Paint/Composite)**, **bỏ qua hoàn toàn pha `build()` Widget và Layout**! Trong khi `Opacity` đặt bên trong `AnimatedBuilder` vẫn chạy lại `builder` mỗi frame.

> [!TIP]
> Trong bài [3.2.2 Assets, Fonts and Images](../../session_03/styling/assets_fonts_images.md), `AnimatedOpacity` rất tiện cho lần ảnh tải xong hiện lên một lần; còn nếu bạn cần hiệu ứng ẩn/hiện lặp lại hay chuyển trang mượt ở tốc độ cao, `FadeTransition` luôn nhẹ hơn `AnimatedOpacity` và `Opacity`.

#### Ví dụ: kết hợp `AnimatedBuilder` (tách `child` tĩnh) và `AnimatedSwitcher` có `ValueKey`

**Bài toán:** Thẻ chuyến bay hiển thị một chiếc huy hiệu la bàn xoay nhẹ liên tục (Explicit `AnimatedBuilder` với `child` tĩnh để không vẽ lại icon SVG/vector 60 lần/giây) và nút đổi hạng ghế có bộ đếm hành khách nảy số mượt mỗi khi bấm `+` (Implicit `AnimatedSwitcher` kèm `ValueKey`).

**Luồng chạy:**

1. Khi widget mount, `_spinController` chạy `repeat()` vô hạn tạo góc xoay `0 → 2π` cho huy hiệu; phần thân `Icon(Icons.explore)` được tách vào tham số `child` của `AnimatedBuilder` để chỉ dựng 1 lần.
2. Mỗi tick VSync của `_spinController`, `AnimatedBuilder` chỉ gọi lại `Transform.rotate` bọc ngoài `child` có sẵn mà không đụng tới hàm `build()` của thẻ hay bộ đếm bên dưới.
3. Khi người dùng bấm nút tăng hành khách (`_incrementSeats`), `setState` chỉ thay đổi biến `_seats`; `AnimatedSwitcher` phát hiện `Text('$_seats', key: ValueKey(_seats))` mang `Key` mới nên tự động mờ-thu widget cũ và phóng-hiện widget mới mà không cần controller thứ hai.

```mermaid
sequenceDiagram
    participant Spin as _spinController (repeat)
    participant AB as AnimatedBuilder
    participant Child as child tĩnh (Icon)
    participant User as Người dùng
    participant AS as AnimatedSwitcher

    Note over AB,Child: build() tạo sẵn Child 1 lần duy nhất
    loop Mỗi khung hình VSync
        Spin-->>AB: (1) Báo góc xoay mới (0..2π)
        AB->>AB: (2) Chỉ chạy lại Transform.rotate(child)
        Note right of Child: Child không bị build lại!
    end
    User->>AS: (3) Bấm +1 → _seats đổi, ValueKey(_seats) thay đổi
    AS->>AS: (3) Tự chạy controller nội bộ chuyển Text cũ → mới
```

**Code:**

```dart
import 'dart:math' as math;
import 'package:flutter/material.dart';

class FlightSeatCard extends StatefulWidget {
  const FlightSeatCard({super.key});

  @override
  State<FlightSeatCard> createState() => _FlightSeatCardState();
}

class _FlightSeatCardState extends State<FlightSeatCard>
    with SingleTickerProviderStateMixin {
  late final AnimationController _spinController;
  int _seats = 1;

  @override
  void initState() {
    super.initState();
    _spinController = AnimationController(
      vsync: this,
      duration: const Duration(seconds: 6),
    )..repeat();
  }

  void _incrementSeats() => setState(() => _seats++);

  @override
  void dispose() {
    _spinController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Card(
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Row(
          children: [
            AnimatedBuilder(
              animation: _spinController,                          // (1) Lắng nghe nhịp lặp từ controller
              builder: (context, child) {
                return Transform.rotate(                           // (2) Chỉ cập nhật phép xoay quanh child có sẵn
                  angle: _spinController.value * 2 * math.pi,
                  child: child,
                );
              },
              child: const CircleAvatar(                           // (2) Cây con tĩnh chỉ khởi tạo một lần
                backgroundColor: Colors.teal,
                child: Icon(Icons.explore, color: Colors.white),
              ),
            ),
            const SizedBox(width: 16),
            const Expanded(child: Text('Số hành khách')),
            AnimatedSwitcher(
              duration: const Duration(milliseconds: 220),
              transitionBuilder: (child, animation) =>
                  ScaleTransition(scale: animation, child: child),
              child: Text(
                '$_seats',
                key: ValueKey<int>(_seats),                        // (3) Bắt buộc có Key vì đều là Widget Text
                style: Theme.of(context).textTheme.titleLarge,
              ),
            ),
            IconButton(
              onPressed: _incrementSeats,
              icon: const Icon(Icons.add_circle_outline),
            ),
          ],
        ),
      ),
    );
  }
}
```

**Kết quả:** Biểu tượng la bàn xoay đều đặn không tốn công dựng lại `CircleAvatar` + `Icon` qua từng frame, còn chữ số `1 → 2 → 3` co giãn mượt mà khi bấm dấu `+` mà không phải khai báo thêm bất kỳ `AnimationController` thứ hai nào.

## Ví dụ thực tế

1. **`AnimatedContainer` thu gọn / mở rộng thẻ trong `StatelessWidget`:**

```dart
AnimatedContainer(
  duration: const Duration(milliseconds: 250),
  curve: Curves.easeOutCubic,
  padding: EdgeInsets.all(isExpanded ? 20 : 12),
  decoration: BoxDecoration(
    color: isExpanded ? Colors.teal.shade50 : Colors.grey.shade100,
    borderRadius: BorderRadius.circular(isExpanded ? 20 : 10),
  ),
  child: const Text('Thông tin hành lý ký gửi'),
)
```

2. **`AnimatedTheme` trong Material Theme ([3.2.1 Material & Cupertino Styling](../../session_03/styling/material_cupertino_styling.md)):** `Theme` thực chất bọc sẵn `AnimatedTheme` bên dưới — mỗi khi bạn đổi `themeMode` từ sáng sang tối trên `MaterialApp`, mọi màu sắc nền và chữ đều chuyển dần mượt mà trong `200 ms` theo cơ chế Implicit Animated Widget.

## Khi nào nên và không nên dùng

- **Chọn Implicit (`AnimatedContainer`, `AnimatedSwitcher`, `TweenAnimationBuilder`)** khi hiệu ứng đi **từ trạng thái A sang trạng thái B** dựa trên biến state có sẵn, không cần lặp lại vô hạn, không cần tạm dừng/tua tay, và không cần đồng bộ nhiều phần tử lệch nhịp nhau.
- **Chọn Explicit (`AnimatedBuilder` + `child`, `*Transition`, `AnimatedWidget`)** khi hiệu ứng cần **lặp (`repeat`)**, **đảo chiều chủ động**, **phối hợp nhiều `Interval`**, **kéo theo cử chỉ tay**, hoặc chạy trên danh sách/vùng đồ họa phức tạp cần tối ưu hiệu năng tối đa bằng cách tránh pha `build()`.

## Sai lầm thường gặp

1. **Dùng `AnimatedSwitcher` cho 2 `Text` hoặc 2 `Icon` nhưng quên gắn `Key`:** Flutter so sánh `Widget.canUpdate(oldWidget, newWidget)` thấy cả hai đều có `runtimeType == Text` và `key == null`, nên chỉ thay chữ ngay lập tức mà **không hề chạy animation**.
2. **Nhét cây con nặng vào thẳng trong `builder:` của `AnimatedBuilder` thay vì tham số `child:`:** Ví dụ viết `builder: (ctx, _) => Transform.scale(scale: ..., child: ExpensiveForm())` sẽ khiến `ExpensiveForm()` bị dựng lại 60–120 lần mỗi giây! Luôn truyền `ExpensiveForm()` vào `child:` ở bên ngoài.
3. **Lồng nhiều `AnimatedOpacity` trong `ListView` dài:** `FadeTransition` nhanh hơn `Opacity`/`AnimatedOpacity` vì nó cập nhật trực tiếp lên `OpacityLayer` ở tầng compositing (**bỏ qua hoàn toàn pha `build()` Widget và Layout**), nhưng khi `0 < opacity < 1` với các widget con chồng nhau thì `OpacityLayer` vẫn có thể phải cấp bộ đệm ngoài màn hình (*saveLayer*). Ở danh sách cuộn tốc độ cao, nên dùng `FadeTransition` thay cho `AnimatedOpacity`, còn nếu muốn tránh hoàn toàn `saveLayer` cho hình khối/ảnh đơn giản thì pha thẳng alpha vào `Color.withValues(alpha: ...)` hoặc truyền `opacity: animation` trực tiếp vào widget `Image`.
4. **Kỳ vọng `AnimatedContainer` tự làm mượt `child` bên trong:** Nếu bạn đổi màu của `AnimatedContainer` nhưng đặt bên trong là một `Text` đổi nội dung hoặc đổi cỡ chữ, chỉ vỏ `AnimatedContainer` chuyển mượt còn `Text` nhảy cái rụp — muốn làm mượt cả chữ phải dùng thêm `AnimatedDefaultTextStyle` hoặc `AnimatedSwitcher`.

## Trade-offs

- **Implicit (`Animated*`) vs Explicit (`*Transition` / `AnimatedBuilder`):**
  - *Implicit:* Ít code gấp 4–5 lần, chạy ngay trong `StatelessWidget`, gần như không bao giờ quên `dispose()`; đổi lại khó phối hợp nhiều nhịp phức tạp và mỗi `AnimatedContainer` riêng lẻ tự giữ một controller bên trong (nếu hàng chục phần tử cùng chạy một nhịp thì dùng chung 1 `AnimationController` Explicit gọn tài nguyên hơn).
  - *Explicit:* Tốn thêm code khởi tạo `AnimationController` trong `State`, nhưng cho phép **một controller lái hàng loạt widget** và chọn được `*Transition` bỏ qua hoàn toàn pha build Widget.

## Lịch sử phát triển

Nhóm widget Implicit (`AnimatedContainer`, `AnimatedOpacity`, `AnimatedSwitcher`) là một trong những điểm sáng tạo nên danh tiếng "làm UI nhanh và mượt" của Flutter ngay từ bản 1.0 (2018). Đến **Flutter 1.12**, Google bổ sung **`TweenAnimationBuilder`** để bất kỳ lập trình viên nào cũng tự tạo được một implicit animation tùy ý chỉ bằng `StatelessWidget`. Ở các bản Flutter 3.x gần đây, nhiều transition widget như `SliverFadeTransition` hay `MatrixTransition` tiếp tục được thêm vào họ Explicit để giảm tối đa chi phí CPU/GPU ở 120 Hz ProMotion.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [9.1.1 Animation Controller, Curves and Ticker](controller_curves_ticker.md) (`AnimationController`, `Tween`, `Curves`), [3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md) (`Widget.canUpdate`, `Key`).
- **Liên quan trực tiếp:**
  - [3.2.1 Material & Cupertino Styling](../../session_03/styling/material_cupertino_styling.md): `AnimatedTheme` chuyển đổi sáng/tối.
  - [3.2.2 Assets, Fonts and Images](../../session_03/styling/assets_fonts_images.md): `AnimatedOpacity` hiện ảnh sau khi giải mã xong.
- **Học tiếp theo lộ trình:** [9.1.3 Hero and Custom Transitions](hero_custom_transitions.md) dùng chính `FadeTransition`, `SlideTransition` và `Animation<double>` để dựng hiệu ứng bay giữa hai màn hình.

## Tham khảo

- [Implicit animations](https://docs.flutter.dev/ui/animations/implicit-animations) & [Performance considerations](https://api.flutter.dev/flutter/widgets/Opacity-class.html), docs.flutter.dev & api.flutter.dev.
- API docs: [`AnimatedBuilder`](https://api.flutter.dev/flutter/widgets/AnimatedBuilder-class.html), [`AnimatedSwitcher`](https://api.flutter.dev/flutter/widgets/AnimatedSwitcher-class.html), [`FadeTransition`](https://api.flutter.dev/flutter/widgets/FadeTransition-class.html), [`TweenAnimationBuilder`](https://api.flutter.dev/flutter/widgets/TweenAnimationBuilder-class.html).
