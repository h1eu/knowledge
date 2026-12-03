---
id: flutter.session10.overview
title: "Session 10 Overview: Flutter Internals & Performance"
summary: Tổng quan Session 10 — giải mã kiến trúc lõi của Flutter qua mô hình Ba Cây (Widget, Element, RenderObject), dây chuyền 7 pha từ Ticker tới Rasterizer (Impeller/Skia) trong ngân sách 16,6 ms / 8,3 ms, quản lý bộ nhớ Dart GC + Native Bitmap bằng DevTools Profile mode, và chiến lược giảm chi phí build với const, tách nhánh state và tối ưu danh sách.
status: reviewing
difficulty: advanced
depth: overview
estimated_reading_time: 8 phút
tags: [flutter, internals, performance, overview]
prerequisites: [flutter.widgets.stateless_stateful, flutter.widgets.inherited_widget, flutter.animations.animated_widgets]
related: [flutter.tooling.devtools_debugging, flutter.async.isolates, flutter.styling.assets_fonts_images]
downstream: [flutter.internals.three_trees_rendering]
learning_outcomes:
  - Giải thích được mối liên hệ giữa Ba Cây (Widget, Element, RenderObject) và dây chuyền dựng khung hình trong một chu kỳ VSync.
  - Phân biệt được nghẽn cổ chai trên UI Thread (Build/Layout/Paint) với nghẽn trên Raster Thread (Shader/Layer/SaveLayer) khi đọc DevTools.
  - Biết khi nào sử dụng RepaintBoundary, const constructor, itemExtent và Memory Diff Snapshot để xử lý giật khung hình hoặc rò rỉ RAM.
  - Áp dụng được tư duy "đo trước khi tối ưu" trên Profile mode trước khi bước sang kiểm thử tự động ở Session 11.
knowledge_gap: >
  Tối ưu hiệu năng theo cảm tính ("thử bọc RepaintBoundary khắp nơi", "nghe nói StatefulWidget chậm nên né") trong khi chưa hiểu `Element.updateChild`, pha Layout một lượt và cách Dart GC phân vùng bộ nhớ sẽ dẫn tới hai thái cực: code rườm rà mà vẫn giật vì lạm dụng `saveLayer`/`Opacity`/`IntrinsicHeight`, hoặc đo nhầm trên Debug mode vốn chậm hơn thực tế nhiều lần.
---

# Session 10: Flutter Internals & Performance

## Giới thiệu

Từ Session 01 đến Session 09, bạn đã xây dựng đầy đủ tính năng: Widget, State, Networking, Storage, Firebase, GoRouter và Animations. Session 10 trả lời câu hỏi ở tầng nền tảng bên dưới: **Flutter thực sự biến dòng code Dart thành các điểm ảnh trên màn hình như thế nào trong chưa đầy `8,3 ms` (120 Hz), và khi ứng dụng bị giật (jank) hoặc phình RAM, ta dùng mô hình tinh thần nào để khoanh vùng đúng nguyên nhân gốc?**

Session 10 chia làm hai phần gắn chặt với nhau: **hiểu đúng cỗ máy bên trong (10.1)** trước, rồi mới **đo và tối ưu dựa trên số liệu thật (10.2)**.

```mermaid
flowchart LR
    subgraph Internals["10.1 Rendering Internals"]
        T3["10.1.1 Three Trees<br/>Widget (cấu hình) → Element (vòng đời)<br/>→ RenderObject (tọa độ & vẽ)"] --> PL["10.1.2 Render Pipeline (7 pha)<br/>Animate → Build → Layout O(N)<br/>→ Paint → Composite → Raster (Impeller)"]
    end
    subgraph Perf["10.2 Performance"]
        PL -->|"UI Thread / Dart Heap + Bitmap"| Mem["10.2.1 Memory & Profiling<br/>Profile mode, Timeline, Diff Snapshot"]
        T3 -->|"identical() / BuildOwner"| Bld["10.2.2 Build Cost & const<br/>Push state down, RepaintBoundary, itemExtent"]
    end
```

## Nội dung Session

- **10.1 Rendering Internals**:
  - [10.1.1 Three Trees: Widget, Element, RenderObject](internals/three_trees_rendering.md): vai trò tách biệt của 3 cây, `ComponentElement` vs `RenderObjectElement`, thuật toán `Element.updateChild` (`identical` O(1) và `Widget.canUpdate`), cùng lý do `Key` quyết định giữ hay hủy `State` và `RenderObject`.
  - [10.1.2 Build, Layout and Paint Pipeline](internals/render_pipeline.md): ngân sách khung hình `16,6 ms / 8,3 ms`, 7 pha xử lý mỗi nhịp VSync, quy tắc layout một lượt O(N) (*Constraints go down, Sizes go up*), Relayout Boundary, `RepaintBoundary` và kiến trúc rasterizer Impeller/Skia.
- **10.2 Performance**:
  - [10.2.1 Memory Management and Profiling](performance/memory_profiling.md): cơ chế Dart GC 2 thế hệ (*Young Space Scavenger* vs *Old Space*), phân biệt Dart Heap với Native Bitmap/GPU RAM, quy trình đo chuẩn bằng `flutter run --profile`, đọc UI Thread vs Raster Thread và bắt leak bằng Memory Diff Snapshots.
  - [10.2.2 Build Cost Optimization and Const](performance/build_optimization_const.md): `const` canonicalization lúc biên dịch, tách state xuống lá thay cho hàm helper `_buildHeader()`, tối ưu `ListView.builder` (`itemExtent` / `prototypeItem`), và tránh các bẫy `shrinkWrap`, `Opacity`, `IntrinsicHeight`.

## Bản đồ khái niệm từ Android sang Flutter

| Android (View / Compose) | Flutter | Học ở |
|---|---|---|
| `Composable` + Slot Table / Composition | `Widget` (bản thiết kế) + `Element` (nút giữ trạng thái & `BuildContext`) | 10.1.1 |
| `measure` → `layout` → `draw` + `RenderNode` | Layout 1 lượt (`BoxConstraints` → `Size`) → Paint → Layer Tree | 10.1.2 |
| `Choreographer` + `RenderThread` (HWUI) | UI Thread (Dart Isolate) + Raster Thread (Impeller / Skia) | 10.1.2 |
| Android Studio Profiler (ART Heap + Native) | DevTools Performance & Memory (**bắt buộc `--profile`**, Diff Snapshot) | 10.2.1 |
| Skippable Composable / `LazyColumn` | `const` widget (`identical() == true`) / `ListView.builder` + `itemExtent` | 10.2.2 |

## Thứ tự học đề xuất

- **Đi tuần tự 10.1.1 → 10.1.2 → 10.2.1 → 10.2.2.** `10.1.1` giải thích tại sao `const` và `Key` cắt được nhánh cây; `10.1.2` giải thích tại sao `FadeTransition` hay `RepaintBoundary` bỏ qua pha Build/Layout/Paint; `10.2.1` cho bạn công cụ đo trước khi sửa; và `10.2.2` hệ thống hóa các kỹ thuật viết code sạch để frame luôn dưới `8,3 ms`.

## Tiêu chí hoàn thành

Bạn sẵn sàng chuyển sang Session 11 (Testing & Quality) khi trả lời và làm được các việc sau:

- Vẽ lại được quan hệ 1-1 / 1-N giữa `Widget`, `Element` và `RenderObject` và giải thích được nhánh `identical` vs `Widget.canUpdate` trong `Element.updateChild` (10.1.1).
- Đọc được biểu đồ UI Thread vs Raster Thread trên DevTools trong `--profile` mode để xác định frame chậm nằm ở Build, Layout, Paint hay GPU Rasterization (10.1.2, 10.2.1).
- Sử dụng Memory Diff Snapshots để phát hiện một `StreamSubscription` hoặc `AnimationController` quên giải phóng (10.2.1).
- Tái cấu trúc được một màn hình danh sách dài bị giật bằng cách đẩy `setState` xuống nhánh nhỏ, dùng `const` widget và `itemExtent` (10.2.2).

## Học tiếp

- [11.1.1 Unit Testing and Mocking](../session_11/testing/unit_testing_mocking.md) và [11.1.2 Widget Testing and Golden Tests](../session_11/testing/widget_golden_testing.md): sử dụng `pump()` / `pumpAndSettle()` khớp đúng với các pha khung hình vừa học để kiểm chứng UI và hiệu năng rebuild tự động.

## Tham khảo

- [Flutter architectural overview](https://docs.flutter.dev/resources/architectural-overview), docs.flutter.dev.
- [Performance best practices](https://docs.flutter.dev/perf/best-practices) & [Rendering performance](https://docs.flutter.dev/perf/rendering-performance), docs.flutter.dev.
- [Impeller rendering engine](https://docs.flutter.dev/perf/impeller), docs.flutter.dev.
