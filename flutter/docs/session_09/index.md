---
id: flutter.session09.overview
title: "Session 09 Overview: Animations"
summary: Tổng quan Session 09 — làm chủ hệ thống animation của Flutter từ tầng lõi đồng bộ khung hình (Ticker, AnimationController, Tween, Curve), lựa chọn đúng giữa Implicit và Explicit Animated Widgets để tránh rebuild thừa, đến chia sẻ phần tử chuyển cảnh với Hero và tùy biến hiệu ứng chuyển trang trong GoRouter.
status: reviewing
difficulty: intermediate
depth: overview
estimated_reading_time: 8 phút
tags: [flutter, animation, overview]
prerequisites: [flutter.widgets.stateless_stateful, flutter.state.changenotifier_valuenotifier]
related: [flutter.navigation.go_router_navigator2, flutter.styling.material_cupertino, flutter.styling.assets_fonts_images]
downstream: [flutter.animations.controller_curves_ticker]
learning_outcomes:
  - Giải thích được mối quan hệ giữa Ticker, AnimationController, Tween và Curve trong một chu kỳ khung hình của Flutter.
  - Phân biệt được khi nào chỉ cần Implicit Animated Widgets và khi nào phải dùng Explicit Animations hoặc AnimatedBuilder.
  - Biết khi nào sử dụng Hero và CustomTransitionPage để chuyển tiếp ngữ cảnh giữa hai màn hình mà giữ trải nghiệm mượt ở 60–120 FPS.
  - Áp dụng được lộ trình 3 bài (9.1.1 → 9.1.2 → 9.1.3) làm nền tảng trước khi tìm hiểu cơ chế Build, Layout, Paint ở Session 10.
knowledge_gap: >
  Tạo animation theo kiểu chép code mẫu trên mạng mà không hiểu Ticker hay Implicit vs Explicit dẫn đến ba lỗi phổ biến: quên `dispose()` `AnimationController` gây rò rỉ bộ nhớ, gọi `setState()` bọc toàn bộ cây widget lớn 60 lần/giây gây giật khung hình, hoặc dùng sai `Hero` tag khiến chuyển màn hình bị nháy và mất style chữ.
---

# Session 09: Animations

## Giới thiệu

Animation trong Flutter không phải "hiệu ứng trang trí gắn thêm vào phút chót" — đó là một lớp phản hồi liên tục giúp người dùng định vị trạng thái, hiểu mối liên hệ không gian giữa hai màn hình và cảm nhận ứng dụng phản hồi tức thì ở tốc độ **60–120 FPS**. Điểm mạnh nhất của Flutter là mọi pixel trên màn hình đều do chính engine vẽ trực tiếp, nên bạn có một API thống nhất từ hiệu ứng đổi màu một dòng cho tới chuyển động vật lý phức tạp nhiều giai đoạn.

Session 09 chia hệ thống animation thành 3 lớp tăng dần mức kiểm soát: **động cơ thời gian ở tầng dưới**, **hai họ widget dựng hiệu ứng trên màn hình**, và **chuyển tiếp giữa các tuyến đường điều hướng**.

```mermaid
flowchart TD
    Q1{"Cần chuyển động<br/>khi chuyển màn hình?"}
    Q1 -- "Có: bay phần tử chung / hiệu ứng trang" --> L3["9.1.3 Hero & Custom Transitions<br/>Hero tag, RectTween, PageRouteBuilder, GoRouter"]
    Q1 -- "Không: đổi thuộc tính trên 1 màn hình" --> Q2{"Chạy 1 lần giữa 2 giá trị<br/>(không lặp, không tua)?"}
    Q2 -- "Có" --> L2I["9.1.2 Implicit Animated Widgets<br/>AnimatedContainer, AnimatedOpacity, AnimatedSwitcher"]
    Q2 -- "Không: cần lặp, đảo chiều, đồng bộ nhiều lớp" --> L2E["9.1.2 Explicit + AnimatedBuilder<br/>FadeTransition / SlideTransition / child tĩnh"]
    L2E --> L1["9.1.1 Controller, Curves & Ticker<br/>TickerProvider, VSync, Animation&lt;T&gt;, Tween, Curve"]
    L2I -.->|"Bên trong tự quản lý"| L1
```

## Nội dung Session

- **9.1 Animation System**:
  - [9.1.1 Animation Controller, Curves and Ticker](animations/controller_curves_ticker.md): cơ chế đồng bộ VSync của `Ticker` và `SingleTickerProviderStateMixin`, vòng đời `Animation<T>` và `AnimationController` (`forward`, `reverse`, `repeat`, `dispose`), nội suy kiểu dữ liệu bằng `Tween<T>` (`ColorTween`, `TweenSequence`) và điều chỉnh nhịp bằng `CurvedAnimation` (`Interval` cho hiệu ứng lệch nhịp).
  - [9.1.2 Implicit and Explicit Animated Widgets](animations/animated_widgets.md): chọn đúng giữa nhóm Implicit (`AnimatedContainer`, `AnimatedOpacity`, `AnimatedSwitcher` với `ValueKey`, `TweenAnimationBuilder`) và nhóm Explicit (`AnimatedBuilder` tách `child` tĩnh, `AnimatedWidget`, `FadeTransition` / `ScaleTransition` / `SlideTransition` cập nhật thẳng ở tầng RenderObject).
  - [9.1.3 Hero and Custom Transitions](animations/hero_custom_transitions.md): cơ chế bay phần tử chung `Hero` qua lớp `Overlay` và `RectTween`, xử lý chữ mất style bằng `Material`, thiết kế hiệu ứng chuyển trang với `PageRouteBuilder` và gắn trực tiếp vào `CustomTransitionPage` của `GoRouter`.

## Bản đồ khái niệm từ Android sang Flutter

| Android (View / Jetpack Compose) | Flutter | Học ở |
|---|---|---|
| `Choreographer` / Frame callback theo VSync | `Ticker` & `TickerProvider` (`SingleTickerProviderStateMixin`) | 9.1.1 |
| `ValueAnimator` / `Animatable` + `Easing` | `AnimationController` + `Tween` + `CurvedAnimation` | 9.1.1 |
| `animate*AsState` / `AnimatedVisibility` | `AnimatedContainer`, `AnimatedOpacity`, `AnimatedSwitcher` | 9.1.2 |
| `rememberInfiniteTransition` / `Modifier.graphicsLayer` | `AnimationController.repeat()` + `AnimatedBuilder` / `*Transition` | 9.1.2 |
| Shared Element (`AnimatedContent` / MotionLayout) & Nav transitions | `Hero` (`flightShuttleBuilder`) & `CustomTransitionPage` (`GoRouter`) | 9.1.3 |

## Thứ tự học đề xuất

- **Đi tuần tự 9.1.1 → 9.1.2 → 9.1.3.** Hiểu `Ticker`, `AnimationController`, `Tween` và `Curve` ở **9.1.1** sẽ giúp bạn nhìn thấu bên dưới lớp vỏ của cả Implicit lẫn Explicit Widget ở **9.1.2**, sau đó áp dụng chính xác `Animation<double>` và `secondaryAnimation` vào chuyển trang trong **9.1.3**.

## Tiêu chí hoàn thành

Bạn sẵn sàng bước sang Session 10 (Rendering Internals & Performance) khi làm được các việc sau:

- Giải thích được `Ticker` nhận nhịp VSync ra sao, vì sao `SingleTickerProviderStateMixin` lại tắt khi widget bị ẩn (`TickerMode`) và bắt buộc gọi `controller.dispose()` trước `super.dispose()` (9.1.1).
- Chọn được ngay giữa `AnimatedContainer`/`AnimatedSwitcher` và `AnimatedBuilder`/`FadeTransition` cho một bài toán giao diện thực tế mà không gây rebuild cả màn hình mỗi frame (9.1.2).
- Tạo được luồng bay ảnh `Hero` mượt mà giữa danh sách và màn hình chi tiết bên trong `GoRouter` kèm hiệu ứng chuyển trang `CustomTransitionPage` (9.1.3).

## Học tiếp

- [10.1.1 Three Trees: Widget, Element, RenderObject](../session_10/internals/three_trees_rendering.md) và [10.1.2 Build, Layout and Paint Pipeline](../session_10/internals/render_pipeline.md): hiểu lý do sâu xa vì sao `FadeTransition` hay `SlideTransition` chỉ kích hoạt lại pha Paint/Compositing mà không phải Layout hay Build lại cả cây Widget.
- [10.2.2 Build Cost Optimization and Const](../session_10/performance/build_optimization_const.md): đo đạc chi phí khung hình thực tế của animation bằng DevTools Performance Overlay.

## Tham khảo

- [Introduction to animations](https://docs.flutter.dev/ui/animations), docs.flutter.dev.
- [Animations overview](https://docs.flutter.dev/ui/animations/overview), docs.flutter.dev.
- [Hero animations](https://docs.flutter.dev/ui/animations/hero-animations), docs.flutter.dev.
