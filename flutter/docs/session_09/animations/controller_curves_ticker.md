---
id: flutter.animations.controller_curves_ticker
title: Animation Controller, Curves and Ticker
summary: "`Ticker` bám nhịp VSync phần cứng để gọi callback mỗi khung hình (16,6 ms ở 60 Hz hoặc 8,3 ms ở 120 Hz); `AnimationController` là một `Animation<double>` tự tăng giá trị từ 0.0 lên 1.0 theo `Ticker`, còn `Tween<T>` và `CurvedAnimation` biến dải tuyến tính 0..1 đó thành màu sắc, kích thước hay nhịp chuyển động tự nhiên."
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 25 phút
tags: [flutter, animation, controller, ticker, curves]
prerequisites: [flutter.widgets.stateless_stateful, flutter.state.changenotifier_valuenotifier]
related: [flutter.animations.animated_widgets, flutter.animations.hero_custom_transitions]
learning_outcomes:
  - Giải thích được cơ chế Ticker đồng bộ VSync phần cứng và lý do dùng SingleTickerProviderStateMixin hay TickerProviderStateMixin.
  - Phân biệt được vai trò của Animation<T> (Listenable), AnimationController, Tween<T> và CurvedAnimation trong một chuyển động.
  - Triển khai được animation có điều khiển trạng thái (forward, reverse, repeat, Interval staggered) và giải phóng controller đúng vòng đời State.
  - Nhận diện được các lỗi rò rỉ Ticker, assert đa Ticker trên SingleTickerProviderStateMixin và lỗi không dispose AnimationController.
knowledge_gap: >
  Tự dùng `Timer.periodic` để vẽ chuyển động thay cho `Ticker` làm frame bị lệch nhịp màn hình và vẫn chạy ngầm khi widget không hiển thị; quên gọi `_controller.dispose()` trước `super.dispose()` dẫn tới assert `Ticker must be disposed` trong debug và rò rỉ tài nguyên vĩnh viễn trên production.
---

# Animation Controller, Curves and Ticker

## Vấn đề cần giải quyết

Nếu bạn viết một vòng `Timer.periodic(Duration(milliseconds: 16), ...)` để tăng dần chiều rộng nút bấm từ `120` lên `240`, giao diện vẫn đổi — nhưng gặp ngay ba vấn đề nghiêm trọng:

1. **Lệch nhịp màn hình (Jank & Frame Tear):** Màn hình 120 Hz cần cập nhật mỗi **8,33 ms**, màn hình 60 Hz cần mỗi **16,67 ms**. `Timer` chạy độc lập với xung làm tươi **VSync** của GPU, khiến hai khung hình liên tiếp nhảy bước không đều hoặc tính toán dư thừa.
2. **Chạy ngầm vô ích:** Khi người dùng chuyển sang route khác che khuất màn hình hoặc đưa app xuống nền, `Timer` vẫn tiếp tục chạy và đốt pin.
3. **Chuyển động cơ học khô cứng:** Tăng tuyến tính 10 pixel mỗi nhịp nhìn như robot; chuyển động tự nhiên ngoài đời có gia tốc lúc khởi hành và hãm phanh nhẹ khi dừng lại.

Flutter giải quyết trọn bộ ba vấn đề này bằng bốn khối ghép gọn gàng: **`Ticker`**, **`AnimationController`**, **`CurvedAnimation`** và **`Tween`**.

## Sau khi học xong

- Giải thích được cơ chế Ticker đồng bộ VSync phần cứng và lý do dùng SingleTickerProviderStateMixin hay TickerProviderStateMixin.
- Phân biệt được vai trò của Animation<T> (Listenable), AnimationController, Tween<T> và CurvedAnimation trong một chuyển động.
- Triển khai được animation có điều khiển trạng thái (forward, reverse, repeat, Interval staggered) và giải phóng controller đúng vòng đời State.
- Nhận diện được các lỗi rò rỉ Ticker, assert đa Ticker trên SingleTickerProviderStateMixin và lỗi không dispose AnimationController.

## Animation Controller, Curves and Ticker là gì?

`Ticker` bám nhịp VSync phần cứng để gọi callback mỗi khung hình; `AnimationController` là một `Animation<double>` điều khiển tiến trình `0.0 → 1.0` theo `Ticker`; còn `CurvedAnimation` và `Tween<T>` lần lượt uốn cong nhịp thời gian và ánh xạ tiến trình đó sang giá trị giao diện cụ thể.

```mermaid
flowchart LR
    VSync["VSync phần cứng<br/>(60Hz / 120Hz)"] -->|"Mỗi khung hình"| T["Ticker<br/>(tạm dừng khi ẩn)"]
    T -->|"elapsed Duration"| AC["AnimationController<br/>value: 0.0 → 1.0<br/>(Listenable)"]
    AC -->|"Uốn cong thời gian"| CA["CurvedAnimation<br/>Curves.easeOutCubic / Interval"]
    CA -->|"t ∈ [0.0, 1.0]"| TW["Tween&lt;T&gt;<br/>lerp(begin, end, t)"]
    TW -->|"Size, Color, Offset"| UI["Widget / RenderObject"]
```

Điểm cốt lõi cần nhớ: **`Animation<T>` KHÔNG phải Widget**. Nó thực chất là một **`Listenable`** ([4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md)) mang hai thứ:
- `value`: giá trị hiện tại (ví dụ `0.42` hay `Color(0xFF...)`).
- `status` (`AnimationStatus`): `dismissed` (dừng ở `0.0`), `forward` (đang chạy `0 → 1`), `reverse` (đang chạy ngược `1 → 0`), hoặc `completed` (dừng ở `1.0`).

## Cách hoạt động

### 1. `Ticker` và `TickerProvider` (`SingleTickerProviderStateMixin` vs `TickerProviderStateMixin`)

Để tạo `AnimationController`, tham số bắt buộc `vsync` yêu cầu một đối tượng triển khai `TickerProvider`. Bạn gắn nó vào `State` ([3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md)) thông qua hai mixin sẵn có:

| Mixin gắn vào `State` | Số `AnimationController` trong `State` | Cơ chế bảo vệ |
|---|---|---|
| **`SingleTickerProviderStateMixin`** | Tối đa **1** controller | Nhẹ hơn; tự ném assert ở debug nếu tạo controller thứ 2 |
| **`TickerProviderStateMixin`** | **Nhiều** controller (2 trở lên) hoặc khi `AnimationController` bị tạo động trong vòng đời | Quản lý một `Set<Ticker>` và kiểm tra tất cả đã `dispose` chưa |

**Vì sao `vsync: this` lại "thông minh" hơn `Timer`?** Cả hai mixin đều lắng nghe **`TickerMode.of(context)`** — một `InheritedWidget` ngầm định trong Navigator/TabBar. Ngay khi route hiện tại bị một route khác phủ kín lên trên hoặc tab bị ẩn đi, `TickerMode` tự động tắt (`muted = true`), `Ticker` ngừng xin callback VSync từ engine cho đến khi màn hình hiện trở lại.

### 2. `AnimationController`: Động cơ kiểm soát tiến trình

`AnimationController` nhận `vsync` và `duration` (cùng tùy chọn `reverseDuration`, `lowerBound`, `upperBound` — mặc định `0.0` đến `1.0`):

- **`forward()`:** Chạy từ vị trí hiện tại tới `upperBound` (`1.0`).
- **`reverse()`:** Chạy ngược từ vị trí hiện tại về `lowerBound` (`0.0`).
- **`repeat(reverse: true)`:** Lặp vô hạn (dùng cho vòng xoay, hiệu ứng nhấp nháy chờ tải).
- **`stop()` & `reset()`:** Dừng tại chỗ hoặc đưa ngay về `0.0`.
- **`animateTo(target)`:** Chạy tới một mốc cụ thể (ví dụ `0.65` cho thanh tiến trình).

> [!CAUTION]
> Luôn gọi `_controller.dispose()` **trước** `super.dispose()`. Khi `super.dispose()` chạy trong `TickerProviderStateMixin`, Flutter kiểm tra xem còn `Ticker` nào đang hoạt động không; nếu bạn gọi `dispose()` của controller sau `super.dispose()` hoặc quên hẳn, ứng dụng sẽ ném `FlutterError: ... A Ticker was still active when dispose() was called`.

### 3. `CurvedAnimation`, `Interval` và `Tween<T>`

`AnimationController` chạy **tuyến tính** (`0.0, 0.1, 0.2 ... 1.0`). Để chuyển động có cảm giác tự nhiên:

- **`CurvedAnimation`:** Bọc bên ngoài `controller` để biến đổi `t` theo đường cong toán học (`Curves.easeOutCubic` vào nhanh dừng êm, `Curves.easeInOut`, `Curves.elasticOut` bật nhẹ, hoặc `Cubic(0.2, 0.0, 0.0, 1.0)` theo chuẩn Material 3).
- **`Interval(begin, end, curve: ...)`:** Là một `Curve` đặc biệt cắt một phân đoạn trong tổng thời lượng `[0.0, 1.0]`. Ví dụ dùng **1 `AnimationController` duy nhất** chạy `800 ms`: tiêu đề dùng `Interval(0.0, 0.5, curve: Curves.easeOut)` hiện trong `0–400 ms`, còn nút CTA dùng `Interval(0.4, 1.0, curve: Curves.easeOutCubic)` trễ nhịp hiện ở `320–800 ms` (*staggered animation*).
- **`Tween<T>(begin: ..., end: ...)`:** Ánh xạ `t ∈ [0.0, 1.0]` sang bất kỳ kiểu dữ liệu nào hỗ trợ nội suy (`lerp`): `Tween<double>`, `ColorTween`, `AlignmentTween`, `EdgeInsetsTween`, hoặc nối nhiều đoạn bằng `TweenSequence`. Khi gọi `.animate(parent)` hoặc `.evaluate(animation)`, `Tween` trả ra giá trị tương ứng tại từng khung hình.

#### Ví dụ: nút phản hồi nhấn giữ có nhịp bật và đổi màu bằng một `AnimationController`

**Bài toán:** Tạo một nút xác nhận đặt vé: khi người dùng bấm chọn, nút vừa co nhẹ tạo cảm giác đàn hồi (từ `1.0` xuống `0.94` rồi bung lên) vừa chuyển dần màu nền từ xanh nhạt sang xanh đậm trong `280 ms`, và có thể bấm đảo trạng thái bất cứ lúc nào.

**Luồng chạy:**

1. Khi người dùng chạm nút (`_toggleSelection`), dựa vào trạng thái hiện tại để kích hoạt `_controller.forward()` hoặc `_controller.reverse()`.
2. Mỗi nhịp VSync của `Ticker`, `_controller` cập nhật giá trị qua `_curved` cùng `_scaleAnimation` / `_colorAnimation` và báo `AnimatedBuilder` (sẽ học kỹ cơ chế ở 9.1.2) vẽ lại đúng phần nền và tỉ lệ phóng của nút.
3. Khi animation chạm `1.0` (`completed`) hoặc `0.0` (`dismissed`), `Ticker` tự dừng; khi widget rời cây, giải phóng cả `_curved.dispose()` và `_controller.dispose()` trước `super.dispose()`.

```mermaid
sequenceDiagram
    participant State as _PulseTicketButtonState
    participant Ticker as Ticker (VSync)
    participant Ctrl as AnimationController
    participant Curves as Curved + Tweens
    Note over State,Ctrl: initState() tạo _controller với vsync: this
    State->>Ctrl: (1) _toggleSelection() → _controller.forward()
    Ctrl->>Ticker: (2) Bắt đầu đăng ký khung hình VSync
    loop Mỗi khung hình (~8.3ms / ~16.6ms)
        Ticker-->>Ctrl: Tick(elapsed) → cập nhật value ∈ [0..1]
        Ctrl->>Curves: evaluate(t) → Scale & Color hiện tại
        Curves-->>State: (2) Listener báo vẽ lại nút theo giá trị mới
    end
    Ctrl-->>State: (3) Đạt 1.0 (completed) / dispose() trước super.dispose()
```

**Code:**

```dart
import 'package:flutter/material.dart';

class PulseTicketButton extends StatefulWidget {
  const PulseTicketButton({super.key});

  @override
  State<PulseTicketButton> createState() => _PulseTicketButtonState();
}

class _PulseTicketButtonState extends State<PulseTicketButton>
    with SingleTickerProviderStateMixin {
  late final AnimationController _controller;
  late final CurvedAnimation _curved;
  late final Animation<double> _scaleAnimation;
  late final Animation<Color?> _colorAnimation;
  bool _selected = false;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      vsync: this,
      duration: const Duration(milliseconds: 280),
      reverseDuration: const Duration(milliseconds: 220),
    );

    _curved = CurvedAnimation(
      parent: _controller,
      curve: Curves.easeOutCubic,
      reverseCurve: Curves.easeInCubic,
    );

    _scaleAnimation = TweenSequence<double>([
      TweenSequenceItem(tween: Tween(begin: 1.0, end: 0.94), weight: 40),
      TweenSequenceItem(tween: Tween(begin: 0.94, end: 1.04), weight: 60),
    ]).animate(_curved);

    _colorAnimation = ColorTween(
      begin: Colors.blueGrey.shade700,
      end: Colors.teal.shade600,
    ).animate(_curved);
  }

  void _toggleSelection() {                                        // (1) Đổi hướng animation theo trạng thái
    _selected = !_selected;
    if (_selected) {
      _controller.forward();
    } else {
      _controller.reverse();
    }
  }

  @override
  void dispose() {
    _curved.dispose();                                             // (3) Giải phóng CurvedAnimation trước controller
    _controller.dispose();                                         // (3) Giải phóng Ticker trước super.dispose()
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return GestureDetector(
      onTap: _toggleSelection,
      child: AnimatedBuilder(
        animation: _controller,                                    // (2) Nhận thông báo mỗi nhịp VSync
        builder: (context, child) {
          return Transform.scale(
            scale: _scaleAnimation.value,
            child: Container(
              padding: const EdgeInsets.symmetric(horizontal: 24, vertical: 14),
              decoration: BoxDecoration(
                color: _colorAnimation.value,
                borderRadius: BorderRadius.circular(14),
              ),
              child: child,
            ),
          );
        },
        child: const Text(
          'Xác nhận giữ chỗ',
          style: TextStyle(color: Colors.white, fontWeight: FontWeight.w600),
        ),
      ),
    );
  }
}
```

**Kết quả:** Bấm lần đầu nút nhún nhẹ xuống `0.94` rồi nở ra `1.04` đồng thời chuyển màu sang xanh ngọc mượt mà đúng theo xung VSync của thiết bị; bấm lại ở bất kỳ thời điểm nào giữa chừng, animation tự đảo chiều mượt mà từ vị trí hiện tại mà không giật cục.

## Ví dụ thực tế

1. **Dùng `Interval` tạo hiệu ứng staggered cho 2 dòng chữ chỉ với 1 controller:**

```dart
final titleSlide = Tween<Offset>(
  begin: const Offset(0, 0.25),
  end: Offset.zero,
).animate(
  CurvedAnimation(
    parent: _controller,
    curve: const Interval(0.0, 0.6, curve: Curves.easeOutCubic),
  ),
);

final subtitleOpacity = Tween<double>(begin: 0.0, end: 1.0).animate(
  CurvedAnimation(
    parent: _controller,
    curve: const Interval(0.35, 1.0, curve: Curves.easeOut),
  ),
);
```

2. **Tạo `CurvedAnimation` riêng phải lưu biến để `dispose()` (hoặc dùng `CurveTween`, Flutter 3.18+):** Khi bạn khởi tạo `CurvedAnimation(parent: _controller, curve: ...)` lưu thành field trong `State`, hãy gọi `_curved.dispose()` cùng lúc trong `State.dispose()` để gỡ listener khỏi `_controller` (chuẩn `leak_tracker`). Nếu muốn viết gọn trong biểu thức mà không phải tự `dispose()`, dùng `tween.chain(CurveTween(curve: ...)).animate(_controller)` — hàm `Tween.animate(...)` tạo `_AnimatedEvaluation` gọn nhẹ không giữ tài nguyên cần giải phóng.

## Khi nào nên và không nên dùng

- **Nên tự tạo `AnimationController` + `Ticker`** khi bạn cần kiểm soát vòng đời chuyển động: lặp vô hạn (`repeat`), tua tiến/lùi theo thao tác kéo tay (`controller.value = dragRatio`), đồng bộ nhiều thành phần bằng `Interval`, hoặc lắng nghe `addStatusListener` để chuỗi hành động kế tiếp.
- **Không nên dùng tay `AnimationController`** nếu giao diện chỉ cần đổi kích thước, độ mờ hay màu sắc một lần khi state đổi — nhóm *Implicit Animated Widgets* ở [9.1.2 Implicit and Explicit Animated Widgets](animated_widgets.md) làm việc này trong 3 dòng code mà tự quản lý `Ticker` và `dispose()`.

## Sai lầm thường gặp

1. **Gọi `setState(() {})` bên trong `_controller.addListener` ở gốc màn hình lớn:** Mỗi giây hàm `build()` của cả màn hình sẽ bị gọi 60–120 lần, kéo theo build lại cả `AppBar`, `ListView`, văn bản tĩnh không hề di chuyển. **Cách sửa:** Chỉ đặt `AnimatedBuilder` hoặc `*Transition` bao quanh đúng nhánh Widget đang thay đổi (xem chi tiết ở bài `9.1.2`).
2. **Dùng `SingleTickerProviderStateMixin` cho màn hình có 2 `AnimationController` (hoặc kết hợp `TabController` + `AnimationController` tự viết):** Debug build lập tức ném lỗi *"State is a SingleTickerProviderStateMixin but multiple tickers were created"*. Chuyển sang `TickerProviderStateMixin`.
3. **Quên `dispose()` `AnimationController` (hoặc gọi sau `super.dispose()`):** Gây assert ngay khi pop màn hình và làm `Ticker` tiếp tục chạy ngầm.
4. **Dùng `TickerProvider` làm thay đổi animation nhưng không truyền `reverseCurve`:** Mặc định khi `reverse()`, `CurvedAnimation` đảo ngược toán học của `curve` (`easeOut` sẽ biến thành `easeIn` khi quay về), đôi khi không hợp mắt — hãy truyền tường minh `reverseCurve` khi cần hiệu ứng quay về riêng.

## Trade-offs

- **Một `AnimationController` + nhiều `Interval` vs nhiều `AnimationController` độc lập:**
  - *Một controller + `Interval`:* Rất dễ đồng bộ chính xác tổng thời gian (`forward()` / `reverse()` toàn cảnh chỉ mất 1 lệnh) và tiết kiệm `Ticker`; nhưng khó thay đổi thời lượng riêng từng phần tử một cách độc lập lúc runtime.
  - *Nhiều controller:* Linh hoạt bật/tắt từng phần tử vào các thời điểm hoàn toàn tách biệt, đổi lại tốn thêm `TickerProviderStateMixin` và công dọn dẹp vòng đời.

## Lịch sử phát triển

Bộ ba `Ticker` → `AnimationController` → `Tween`/`Curve` đã có mặt từ những phiên bản tiền 1.0 của Flutter (2017–2018), kế thừa trực tiếp tư duy animation của nhóm Chrome/Skia tại Google. Từ **Flutter 3.x**, cùng với chuẩn thiết kế **Material 3**, framework bổ sung thêm các đường cong chuẩn hóa `Curves.easeInOutCubicEmphasized` và nhóm đường cong chuẩn Material Motion (`Easing.emphasizedDecelerate`), đồng thời nhấn mạnh việc giải phóng `CurvedAnimation` tường minh khi tách làm biến thành viên để tránh giữ tham chiếu listener.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [Session 09 Overview](../index.md), [3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md) (`initState`, `dispose`, `BuildContext`), [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md) (`Animation<T>` triển khai `Listenable`).
- **Học tiếp theo lộ trình:**
  - [9.1.2 Implicit and Explicit Animated Widgets](animated_widgets.md): dùng sức mạnh của `AnimationController` đúng cách qua `AnimatedBuilder` (tách `child` tĩnh) và so sánh với nhóm widget tự động (*Implicit*).
  - [9.1.3 Hero and Custom Transitions](hero_custom_transitions.md): ứng dụng `Animation<double>` vào `CustomTransitionPage` trên `GoRouter`.

## Tham khảo

- [Introduction to animations](https://docs.flutter.dev/ui/animations) & [Animations tutorial](https://docs.flutter.dev/ui/animations/tutorial), docs.flutter.dev.
- API docs: [`AnimationController`](https://api.flutter.dev/flutter/animation/AnimationController-class.html), [`SingleTickerProviderStateMixin`](https://api.flutter.dev/flutter/widgets/SingleTickerProviderStateMixin-mixin.html), [`Curves`](https://api.flutter.dev/flutter/animation/Curves-class.html), [`TweenSequence`](https://api.flutter.dev/flutter/animation/TweenSequence-class.html).
