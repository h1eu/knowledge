---
id: flutter.internals.render_pipeline
title: Build, Layout and Paint Pipeline
summary: "Trong ngân sách 16,6 ms (60 Hz) hoặc 8,3 ms (120 Hz), Flutter đẩy mỗi khung hình qua 7 pha: Animate → Build → Layout một lượt O(N) (*Constraints go down, Sizes go up*) → Compositing bits → Paint → Composite Layer Tree trên UI Thread, rồi giao sang Raster Thread (Impeller/Skia) biến thành pixel."
status: reviewing
difficulty: advanced
depth: deep-dive
estimated_reading_time: 26 phút
tags: [flutter, internals, rendering, layout, paint, impeller]
prerequisites: [flutter.internals.three_trees_rendering, flutter.widgets.responsive_adaptive_layout]
related: [flutter.animations.animated_widgets, flutter.performance.build_optimization_const]
learning_outcomes:
  - Giải thích được 7 pha của một khung hình Flutter và sự phân công giữa UI Thread (Dart) với Raster Thread (Impeller/Skia).
  - Áp dụng được quy tắc Layout một lượt O(N) (Constraints go down, Sizes go up, Parent sets position) để tránh bẫy IntrinsicWidth/IntrinsicHeight.
  - Biết khi nào sử dụng RepaintBoundary và hiểu cơ chế Relayout Boundary để khoanh vùng cập nhật giao diện khi chỉ một phần màn hình đổi.
  - Nhận diện được nguyên nhân gây Shader Compilation Jank, lạm dụng saveLayer và đặt sai RepaintBoundary làm tốn VRAM.
knowledge_gap: >
  Không phân biệt được **UI Thread** (nơi chạy Dart `build()`, `layout()`, `paint()`) và **Raster Thread** (nơi GPU tô pixel từ Layer Tree) dẫn đến tình huống tìm sai chỗ: UI Thread hoàn thành trong `2 ms` nhưng màn hình vẫn giật 30 FPS vì quá nhiều `saveLayer`/`BackdropFilter` làm nghẽn Raster Thread; hoặc bọc `RepaintBoundary` vào từng ô nhỏ trong `ListView` làm bùng nổ bộ nhớ texture GPU.
---

# Build, Layout and Paint Pipeline

## Vấn đề cần giải quyết

Ở [10.1.1 Three Trees: Widget, Element, RenderObject](three_trees_rendering.md), ta đã có Ba Cây nằm sẵn trong bộ nhớ. Nhưng khi một `AnimationController` đổi giá trị `0.41 → 0.45` hoặc `setState()` kích hoạt lại:

1. **Làm thế nào Flutter hoàn thành cả Build, đo kích thước, tô màu và đẩy ra màn hình trong vỏn vẹn `8,33 ms` (ở màn 120 Hz)?**
2. **Tại sao một đồng hồ đếm giây nhỏ xíu ở góc màn hình lại có thể kéo toàn bộ màn hình xung quanh phải vẽ lại (repaint) theo mỗi giây, hoặc một `FadeTransition` lại chạy mượt mà dù không hề gọi lại `build()` của bất kỳ Widget nào?**

Hiểu dây chuyền **Rendering Pipeline** giúp bạn trả lời chính xác từng pha nào đang chạy và cắt bỏ đúng pha không cần thiết.

## Sau khi học xong

- Giải thích được 7 pha của một khung hình Flutter và sự phân công giữa UI Thread (Dart) với Raster Thread (Impeller/Skia).
- Áp dụng được quy tắc Layout một lượt O(N) (Constraints go down, Sizes go up, Parent sets position) để tránh bẫy IntrinsicWidth/IntrinsicHeight.
- Biết khi nào sử dụng RepaintBoundary và hiểu cơ chế Relayout Boundary để khoanh vùng cập nhật giao diện khi chỉ một phần màn hình đổi.
- Nhận diện được nguyên nhân gây Shader Compilation Jank, lạm dụng saveLayer và đặt sai RepaintBoundary làm tốn VRAM.

## Build, Layout and Paint Pipeline là gì?

Mỗi khi xung VSync báo chuẩn bị vẽ khung hình mới, `SchedulerBinding` → `WidgetsBinding.drawFrame()` → `RendererBinding.drawFrame()` chạy tuần tự **7 pha** trên hai luồng song song:

```mermaid
flowchart LR
    VSync["VSync"] --> P1["1. Animate<br/>(Ticker)"]
    subgraph UI["UI Thread (Dart Isolate)"]
        P1 --> P2["2. Build<br/>BuildOwner.buildScope()<br/>(dirty Elements)"]
        P2 --> P3["3. Layout<br/>PipelineOwner.flushLayout()<br/>(Constraints↓ Size↑ O(N))"]
        P3 --> P4["4. Compositing bits<br/>Xác định Layer cần tách"]
        P4 --> P5["5. Paint<br/>flushPaint() → Canvas Picture"]
        P5 --> P6["6. Composite<br/>Xuất Layer Tree → Engine"]
    end
    subgraph Raster["Raster Thread (C++ Engine + GPU)"]
        P6 -->|"Layer Tree"| P7["7. Rasterize<br/>Impeller / Skia<br/>đẩy Framebuffer ra màn hình"]
    end
```

Nếu tổng thời gian trên UI Thread **hoặc** Raster Thread vượt quá **`16,67 ms`** (60 Hz) hoặc **`8,33 ms`** (120 Hz), khung hình đó bị rớt (*dropped frame* / *jank*) và lặp lại khung cũ.

## Cách hoạt động

### 1. Pha Layout một lượt O(N) và Relayout Boundary

Không giống hệ thống CSS hay Android `LinearLayout` có thể đo nhiều lượt (*multi-pass*), Flutter ép buộc Layout chạy **đúng một lượt tuyến tính O(N)** theo quy tắc bất di bất dịch đã gặp ở [3.1.3 Responsive and Adaptive Layout](../../session_03/widgets/responsive_adaptive_layout.md):

1. **Constraints go down:** Cha truyền `BoxConstraints(minW..maxW, minH..maxH)` xuống con.
2. **Sizes go up:** Con tự chọn `Size` thỏa mãn ràng buộc đó rồi báo lên cha (nếu cần đo con trước, con chạy trước rồi trả `Size`).
3. **Parent sets position:** Cha đặt vị trí `(dx, dy)` của con trong hệ tọa độ của cha.

**Relayout Boundary:** Khi một `RenderObject` gọi `markNeedsLayout()`, thông thường nó phải báo ngược lên cha vì kích thước của nó đổi có thể làm cha đổi theo. Chuỗi báo ngược đó dừng lại ngay tại **Relayout Boundary** gần nhất — một `RenderObject` thỏa mãn ít nhất 1 trong 4 điều kiện trong `RenderObject.layout()`: `!parentUsesSize` (cha không đọc `size` của con), `sizedByParent == true`, `constraints.isTight == true` (ví dụ `SizedBox(width: 200, height: 100)`), hoặc là nút gốc `RenderView`.

**Bẫy phá O(N):** Dùng **`IntrinsicWidth`** hoặc **`IntrinsicHeight`** ép Flutter phải chạy thêm **một lượt đo dò (speculative pass)** cho toàn bộ cây con trước lượt layout thật — nếu lồng trong danh sách cuộn, độ phức tạp nhảy vọt thành O(N²).

### 2. Pha Paint, Layer Tree và `RepaintBoundary`

Ở pha Paint, mỗi `RenderObject` phát ra các lệnh vẽ vào một **`PictureLayer`** (bản ghi vector, chưa tô thành pixel). Mặc định, nhiều anh em cạnh nhau dùng chung một `Layer` để tiết kiệm bộ nhớ GPU. Vì thế, nếu **một đồng hồ đếm khung hình** nằm chung `Layer` với cả danh sách văn bản tĩnh, khi đồng hồ `markNeedsPaint()` thì toàn bộ `Layer` chung đó phải ghi lại lệnh vẽ!

**`RepaintBoundary`** là một `RenderRepaintBoundary` chèn một **`OffsetLayer` riêng** vào Layer Tree tại đúng điểm đặt nó:
- Khi con bên trong `RepaintBoundary` gọi `markNeedsPaint()`, pha Paint **dừng lại ngay tại ranh giới đó** — mọi widget bên ngoài giữ nguyên ảnh đệm cũ trên GPU.
- **Lý do `*Transition` nhanh vượt trội:** Như đã thấy ở [9.1.2 Implicit and Explicit Animated Widgets](../../session_09/animations/animated_widgets.md), `FadeTransition` (`RenderAnimatedOpacity`) hay `SlideTransition` gắn thẳng `Animation` vào `RenderObject` ở tầng Rendering, đánh dấu thẳng `markNeedsPaint()` hoặc `markNeedsCompositingBitsUpdate()` trên `OpacityLayer`/`TransformLayer` — **bỏ qua hoàn toàn pha 2 (Build) và pha 3 (Layout)**!

### 3. Raster Thread: Impeller vs Skia

Từ Flutter 3.x (mặc định trên cả iOS và Android API 29+ ở các bản Flutter mới), **Impeller** thay thế Skia để giải quyết triệt để bệnh **Shader Compilation Jank** (khựng khung hình lần đầu khi Skia phải biên dịch shader lúc người dùng vừa mở màn hình): Impeller **biên dịch trước (AOT)** toàn bộ shader gọn nhẹ ngay lúc build app.

#### Ví dụ: cô lập vùng vẽ động tần suất cao bằng `RepaintBoundary`

**Bài toán:** Màn hình ghi nhật ký hành trình có phần bản đồ nền + danh sách tĩnh khá nặng, và một **bộ đếm thời gian (`CustomPaint` vẽ vòng tiến trình theo `AnimationController`)** cập nhật liên tục ở 60–120 FPS. Ta cần cô lập vòng tiến trình vào một `Layer` riêng để danh sách xung quanh không bị Paint lại mỗi frame.

**Luồng chạy:**

1. Mỗi nhịp VSync, `AnimationController` tăng tiến trình từ `0.0 → 1.0` và truyền thẳng vào `CustomPaint(painter: _StopwatchArcPainter(repaint: _controller))` — vì `CustomPainter` nhận tham số `repaint: _controller`, Flutter **không cần chạy lại pha Build** của Widget.
2. `_StopwatchArcPainter` đánh dấu `markNeedsPaint()` lên `RenderCustomPaint`; khi lan ngược lên cây RenderObject, tín hiệu dừng ngay tại **`RepaintBoundary`** bao quanh vòng đếm (nút ranh giới `isRepaintBoundary == true`).
3. Pha Paint chỉ ghi lại `PictureLayer` cho đúng hình tròn `96×96` rồi chuyển sang Raster Thread ghép (*composite*) lên Layer tĩnh sẵn có của trang; các phần tử tĩnh bên ngoài không tốn một micro-giây Paint nào.

```mermaid
sequenceDiagram
    participant Ctrl as AnimationController (Ticker)
    participant Painter as CustomPainter (repaint: _controller)
    participant RB as RepaintBoundary (OffsetLayer riêng)
    participant Parent as Column / Static List (Ngoài ranh giới)

    Ctrl->>Painter: (1) Nhịp VSync mới → markNeedsPaint() trực tiếp (bỏ qua Build & Layout)
    Painter->>RB: (2) Lan tín hiệu cần Paint lên trên
    Note over RB: Ranh giới isRepaintBoundary = true → Chặn lan tiếp!
    RB-->>Parent: (2) Phần tử tĩnh ngoài ranh giới KHÔNG phải paint lại
    RB->>RB: (3) Raster Thread chỉ vẽ lại đúng PictureLayer 96×96 rồi ghép cảnh
```

**Code:**

```dart
import 'dart:math' as math;
import 'package:flutter/material.dart';

class IsolatedTimerPanel extends StatefulWidget {
  const IsolatedTimerPanel({super.key});

  @override
  State<IsolatedTimerPanel> createState() => _IsolatedTimerPanelState();
}

class _IsolatedTimerPanelState extends State<IsolatedTimerPanel>
    with SingleTickerProviderStateMixin {
  late final AnimationController _controller;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      vsync: this,
      duration: const Duration(seconds: 10),
    )..repeat();
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisSize: MainAxisSize.min,
      children: [
        const Text('Chặng 1: Hà Nội — Ninh Bình (không paint lại)'), // (2) Ngoài ranh giới RepaintBoundary
        const SizedBox(height: 12),
        RepaintBoundary(                                           // (2) Tách thành Layer riêng trên GPU
          child: SizedBox(
            width: 96,
            height: 96,
            child: CustomPaint(
              painter: _StopwatchArcPainter(progress: _controller), // (1) Nhận repaint trực tiếp ở tầng Paint
            ),
          ),
        ),
      ],
    );
  }
}

class _StopwatchArcPainter extends CustomPainter {
  _StopwatchArcPainter({required this.progress}) : super(repaint: progress); // (1) Bỏ qua pha Build Widget
  final Animation<double> progress;

  @override
  void paint(Canvas canvas, Size size) {                           // (3) Chỉ vẽ đúng vùng 96x96 trong Layer này
    final paint = Paint()
      ..color = Colors.teal
      ..strokeWidth = 6
      ..style = PaintingStyle.stroke
      ..strokeCap = StrokeCap.round;

    canvas.drawArc(
      Offset.zero & size,
      -math.pi / 2,
      progress.value * 2 * math.pi,
      false,
      paint,
    );
  }

  @override
  bool shouldRepaint(_StopwatchArcPainter oldDelegate) =>
      oldDelegate.progress != progress;
}
```

**Kết quả:** Bật `debugRepaintRainbowEnabled = true` (hoặc mục **Highlight Repaints** trong DevTools Inspector), bạn sẽ thấy **chỉ ô vuông `96×96` quanh vòng tròn đổi màu viền cầu vồng liên tục**, còn dòng chữ và các widget khác đứng yên hoàn toàn về màu viền (không bị paint lại).

## Ví dụ thực tế

1. **Cách kiểm tra nhanh các ranh giới trong lúc phát triển:** Bật tạm `debugRepaintRainbowEnabled = true;` (trong `package:flutter/rendering.dart`) hoặc dùng nút *Show Repaint Rainbow* trong [2.2.2 DevTools and Debugging](../../session_02/tooling/devtools_debugging.md) trên Profile/Debug mode: mỗi khi một `Layer` được vẽ lại, viền của nó đổi màu cầu vồng — nơi nào cả màn hình nhấp nháy màu theo một spinner nhỏ chính là nơi thiếu `RepaintBoundary`.
2. **Cách `ListView` tận dụng `RepaintBoundary` sẵn có:** Mặc định `ListView.builder` đặt `addRepaintBoundaries: true` tự động bọc từng item khi cuộn để trình raster tái sử dụng layer của các dòng cũ khi trượt dọc.

## Khi nào nên và không nên dùng

- **Nên đặt `RepaintBoundary`** xung quanh một phần tử vẽ lại rất thường xuyên (`CustomPaint`, thanh tiến trình, bản đồ động) nằm cạnh giao diện tĩnh phức tạp, hoặc dùng làm chụp ảnh widget thành bitmap (`RenderRepaintBoundary.toImage()`).
- **Không nên rải `RepaintBoundary` bừa bãi** quanh từng `Text`, từng `Icon` hay vùng tĩnh ít đổi — mỗi `RepaintBoundary` cấp phát thêm bộ nhớ texture trên GPU (VRAM) và tăng chi phí ghép (*compositing*) các lớp chồng nhau.

## Sai lầm thường gặp

1. **Lạm dụng `saveLayer()` gián tiếp qua `Opacity`, `ShaderMask`, `BackdropFilter`, `ColorFilter`:** Mỗi lệnh `saveLayer` ép GPU chuyển đích vẽ sang một offscreen framebuffer rồi ghép ngược lại. Đặt 10 thẻ dùng `Opacity(opacity: 0.7, child: ...)` hoặc `BackdropFilter` trong một danh sách cuộn làm **Raster Thread** vọt quá `16 ms` dù UI Thread chỉ tốn `1 ms`. **Cách sửa:** Pha alpha thẳng vào `Color.withValues(alpha: ...)`, dùng `FadeTransition` cho animation, và giới hạn `BackdropFilter` ở vùng cố định nhỏ.
2. **Đặt `IntrinsicHeight` bên trong từng phần tử của `ListView.builder`:** Để căn chiều cao hai cột bằng nhau trong mỗi thẻ danh sách, nhiều người bọc thẻ bằng `IntrinsicHeight` — khiến mọi thẻ đều chạy layout hai lượt mỗi khi cuộn vào khung hình. Thay bằng chiều cao cố định hoặc bố cục `Column`/`Stack` không phụ thuộc kích thước chéo.
3. **Tin vào FPS ở chế độ Debug (`flutter run`):** Chế độ Debug chạy JIT trên máy ảo VM chưa tối ưu hóa, bật mọi assert và không đại diện cho tốc độ thật; chỉ đánh giá hiệu năng pipeline trên **Profile mode (`flutter run --profile`)**.

## Trade-offs

- **Cô lập bằng `RepaintBoundary` vs vẽ chung 1 Layer:**
  - *Tách `RepaintBoundary`:* Cắt giảm thời gian chạy pha Paint trên UI Thread khi phần tử con biến thiên liên tục, đổi lại tốn thêm VRAM cho bề mặt GPU riêng và tăng nhẹ số lượng Layer cần composite.
  - *Chung 1 Layer:* Tốn ít VRAM và ít thao tác composite nhất cho các màn hình tĩnh (sau lần vẽ đầu, khung hình tiếp theo gần như `0 ms`).

## Lịch sử phát triển

Mô hình Layout một lượt O(N) và 7 pha pipeline của Flutter là di sản thiết kế từ năm 2015–2018 (được cựu kỹ sư Chrome/WebKit tạo ra nhằm khắc phục tình trạng *layout thrashing* của trình duyệt). Bước nhảy vọt lớn nhất của tầng Raster Thread diễn ra từ **Flutter 3.10+ (2023–2026)** khi công cụ **Impeller** thay thế Skia làm trình raster mặc định trên iOS và Android mới, loại bỏ hiện tượng giật khựng lần đầu (*shader compilation jank*) và tận dụng Metal/Vulkan trực tiếp.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [10.1.1 Three Trees: Widget, Element, RenderObject](three_trees_rendering.md), [3.1.3 Responsive and Adaptive Layout](../../session_03/widgets/responsive_adaptive_layout.md) (`BoxConstraints`), [9.1.2 Implicit and Explicit Animated Widgets](../../session_09/animations/animated_widgets.md) (`FadeTransition`).
- **Học tiếp theo lộ trình:**
  - [10.2.1 Memory Management and Profiling](../performance/memory_profiling.md): đo chính xác UI Thread vs Raster Thread bằng DevTools Timeline trên Profile mode.
  - [10.2.2 Build Cost Optimization and Const](../performance/build_optimization_const.md): tối ưu trực tiếp pha 2 (`Build`) bằng `const`, đẩy state xuống thấp và `itemExtent`.

## Tham khảo

- [Flutter architectural overview — Rendering and layout](https://docs.flutter.dev/resources/architectural-overview), docs.flutter.dev.
- [Rendering performance](https://docs.flutter.dev/perf/rendering-performance) & [Impeller rendering engine](https://docs.flutter.dev/perf/impeller), docs.flutter.dev.
- [`RepaintBoundary` API](https://api.flutter.dev/flutter/widgets/RepaintBoundary-class.html) & [`CustomPainter` API](https://api.flutter.dev/flutter/rendering/CustomPainter-class.html), api.flutter.dev.
