---
id: flutter.animations.hero_custom_transitions
title: Hero and Custom Transitions
summary: "`Hero` tạo hiệu ứng chuyển tiếp phần tử chung giữa hai màn hình bằng cách khớp `tag` duy nhất rồi tạm nhấc widget lên lớp `Overlay` và nội suy khung chữ nhật qua `RectTween`; còn `PageRouteBuilder` và `CustomTransitionPage` (trong `GoRouter`) nhận cặp `animation` / `secondaryAnimation` để dựng mọi hiệu ứng chuyển trang tùy chỉnh."
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 22 phút
tags: [flutter, animation, hero, transitions, go-router]
prerequisites: [flutter.animations.controller_curves_ticker, flutter.animations.animated_widgets, flutter.navigation.go_router_navigator2]
related: [flutter.styling.assets_fonts_images]
learning_outcomes:
  - Giải thích được cơ chế Overlay, khớp tag và nội suy RectTween giúp Hero chuyển mượt phần tử chung giữa hai route.
  - Triển khai được hiệu ứng chuyển trang tùy chỉnh với PageRouteBuilder và tích hợp CustomTransitionPage vào GoRouter.
  - Biết khi nào sử dụng flightShuttleBuilder, placeholderBuilder và bọc Material để tránh chữ gạch chân vàng khi bay Text.
  - Nhận diện được lỗi trùng Hero tag trên cùng một route, lỗi lệch tỷ lệ khung ảnh hoặc mất style văn bản trong lúc bay.
knowledge_gap: >
  Đặt trùng `Hero.tag` trên nhiều thẻ của `ListView` hoặc trên cùng nhánh tab `IndexedStack` gây crash *"There are multiple heroes that share the same tag within a subtree"*; bay thẳng một widget `Text` mà không bọc `Material` làm chữ bị gạch chân vàng kép chói mắt giữa không trung; hoặc mở màn hình bằng `GoRouter` nhưng quên gắn `CustomTransitionPage` nên hiệu ứng chuyển trang không bao giờ chạy.
---

# Hero and Custom Transitions

## Vấn đề cần giải quyết

Hai vấn đề thị giác hay gặp nhất khi chuyển từ màn danh sách sang màn chi tiết:

1. **Mất kết nối không gian:** Người dùng bấm vào tấm ảnh thu nhỏ của một địa điểm, màn hình mới trượt ngang vào và tấm ảnh xuất hiện lại ở kích thước lớn — mắt phải "tìm lại" điểm neo vừa bấm thay vì thấy chính tấm ảnh đó phóng to mượt ra giữa màn hình.
2. **Hiệu ứng chuyển trang cứng nhắc theo hệ điều hành:** Đôi khi màn hình bộ lọc cần trượt từ dưới lên, màn ảnh cần phóng mờ (*fade-through*), hoặc toàn app dùng `GoRouter` ([8.1.1 GoRouter and Navigator 2.0](../../session_08/navigation/go_router_navigator2.md)) cần đồng bộ hiệu ứng trang thống nhất giữa Android, iOS và Web thay vì lệ thuộc hoàn toàn vào `MaterialPageRoute` mặc định.

Flutter giải quyết hai bài toán này bằng **`Hero`** (cho phần tử bay chung) và **`PageRouteBuilder` / `CustomTransitionPage`** (cho hiệu ứng toàn trang).

## Sau khi học xong

- Giải thích được cơ chế Overlay, khớp tag và nội suy RectTween giúp Hero chuyển mượt phần tử chung giữa hai route.
- Triển khai được hiệu ứng chuyển trang tùy chỉnh với PageRouteBuilder và tích hợp CustomTransitionPage vào GoRouter.
- Biết khi nào sử dụng flightShuttleBuilder, placeholderBuilder và bọc Material để tránh chữ gạch chân vàng khi bay Text.
- Nhận diện được lỗi trùng Hero tag trên cùng một route, lỗi lệch tỷ lệ khung ảnh hoặc mất style văn bản trong lúc bay.

## Hero and Custom Transitions là gì?

- **`Hero`** là một widget đánh dấu phần tử có danh tính chung giữa hai route thông qua thuộc tính `tag`. Khi chuyển trang, `HeroController` tìm các cặp `Hero` có cùng `tag`, tính tọa độ khởi đầu/đích trên màn hình, rồi **nhấc phần tử lên lớp `Overlay` nằm trên cả hai trang** để bay theo đường nội suy `RectTween` trong suốt thời gian chuyển trang.
- **Custom Page Transition** là cách định nghĩa trực tiếp `transitionsBuilder` trên tuyến đường thông qua **`PageRouteBuilder`** (khi dùng `Navigator.push`) hoặc **`CustomTransitionPage`** (khi dùng `GoRouter`), nhận hai luồng `Animation<double>` là `animation` (trang đang đi vào `0 → 1`) và `secondaryAnimation` (trang cũ đang lùi lại nhường chỗ).

```mermaid
sequenceDiagram
    participant R1 as Route nguồn (Overlay ẩn gốc)
    participant HC as HeroController + Overlay
    participant R2 as Route đích (CustomTransitionPage)
    R1->>HC: (1) Bắt đầu chuyển trang → đo Rect đầu & giữ chỗ (placeholder)
    R2->>HC: (1) Đo Rect đích & ẩn Hero trên Route đích
    HC->>HC: (2) Đưa shuttle lên Overlay, nội suy RectTween(begin, end) + animation trang
    HC-->>R2: (3) Đáp xuống vị trí đích (0→1 hoàn tất) → gỡ Overlay, hiện lại Widget thật trên R2
```

## Cách hoạt động

### 1. Cơ chế bên trong `Hero` và những điểm tùy biến quan trọng

Trong một chuyến bay (`push` hoặc `pop`), `Hero` đi qua 4 bước:
1. **Khớp `tag`:** Hai widget `Hero` ở route cũ và route mới phải có `tag` bằng nhau theo `==` (thường dùng chuỗi định danh duy nhất như `'trip-photo-${trip.id}'`).
2. **Đo khung chữ nhật & tạo đường bay (`createRectTween`):** Mặc định Flutter dùng `MaterialRectArcTween` (bay theo đường cong nhẹ tự nhiên thay vì đường thẳng cứng); bạn có thể đổi sang `MaterialRectCenterArcTween` nếu muốn tâm phần tử đi đều.
3. **Thay thế trong lúc bay (`flightShuttleBuilder`) & giữ chỗ (`placeholderBuilder`):**
   - Trong lúc phần tử đang bay trên `Overlay`, vị trí cũ trên trang nguồn bị trống — mặc định để một khoảng trống cùng kích thước (`SizedBox`), nhưng có thể dùng `placeholderBuilder` để giữ lại mờ mờ khung nền.
   - Nếu hai màn hình có tỷ lệ ảnh hoặc kiểu khung khác nhau (vd ảnh tròn ở danh sách bay sang ảnh vuông bo góc ở chi tiết), truyền **`flightShuttleBuilder`** để trả về widget trung gian gọn nhẹ nhất trong lúc bay — đặc biệt hữu ích nếu Hero chứa **`Text`**, vì lúc tách lên `Overlay` thì `Text` không còn tổ tiên `Scaffold`/`Material` nên bị mất theme (hiện chữ đỏ gạch chân vàng); chỉ cần bọc `Material(type: MaterialType.transparency, child: ...)` bên trong `flightShuttleBuilder` là hết ngay.

### 2. `PageRouteBuilder` vs `CustomTransitionPage` (trong `GoRouter`)

Cả hai đều nhận hàm **`transitionsBuilder(context, animation, secondaryAnimation, child)`**, nhưng dùng ở hai lớp điều hướng khác nhau:

- **`PageRouteBuilder`:** Dùng trực tiếp với `Navigator.of(context).push(...)` cho các dialog/luồng cục bộ không gắn URL.
- **`CustomTransitionPage`:** Dùng trong thuộc tính `pageBuilder:` của `GoRoute` khi dựng hệ thống điều hướng khai báo bằng `go_router`. Nó kế thừa `Page` chuẩn của Navigator 2.0, giữ nguyên URL, Deep Link và nút Back của trình duyệt/hệ điều hành.

**Ý nghĩa cặp `animation` và `secondaryAnimation`:**
- `animation`: đi từ `0.0 → 1.0` khi trang này được mở (`push`/`go`), và `1.0 → 0.0` khi đóng (`pop`). Dùng để làm trang mới trượt lên hoặc hiện dần.
- `secondaryAnimation`: đi từ `0.0 → 1.0` trên **chính trang bên dưới** khi có một trang khác đè lên trên nó (giúp trang cũ đẩy nhẹ sang trái hoặc thu nhỏ nhẹ về phía sau tạo chiều sâu).

#### Ví dụ: Hero bay ảnh chuyến đi kết hợp hiệu ứng chuyển trang `CustomTransitionPage` trong `GoRouter`

**Bài toán:** Người dùng bấm vào thẻ ảnh địa điểm ở màn danh sách (`/trips`) để mở màn chi tiết (`/trips/ha-long`). Bức ảnh phải bay mượt từ thẻ danh sách lên banner đầu trang chi tiết bằng `Hero`, đồng thời nền trang chi tiết hiện dần và trượt nhẹ từ dưới lên (`FadeTransition` + `SlideTransition`) qua `CustomTransitionPage` của `GoRouter`.

**Luồng chạy:**

1. Trên màn hình danh sách, mỗi thẻ ảnh được bọc trong `Hero(tag: 'trip-cover-${trip.id}')` với `tag` duy nhất gắn theo ID chuyến đi; khi bấm vào thẻ, gọi `context.go('/trips/${trip.id}')`.
2. Trên tuyến đường `GoRoute` đích, cấu hình `pageBuilder` trả về `CustomTransitionPage` (thời lượng `320 ms`) phối hợp `FadeTransition` và `SlideTransition` sử dụng chính `animation` mà `GoRouter` cấp vào `transitionsBuilder`.
3. Trên màn hình chi tiết, banner đầu trang bọc cùng `Hero(tag: 'trip-cover-$tripId')` (và cùng `fit: BoxFit.cover`); `HeroController` của `GoRouter` tự bắt cặp hai `Hero` đó, đưa ảnh lên `Overlay` bay đồng bộ cùng `320 ms` hiệu ứng trượt-mờ của `CustomTransitionPage`.

```mermaid
sequenceDiagram
    participant List as TripListPage (/trips)
    participant Router as GoRouter (CustomTransitionPage)
    participant Overlay as Overlay (HeroController)
    participant Detail as TripDetailPage (/trips/ha-long)

    List->>Router: (1) Tap thẻ → context.go('/trips/ha-long')
    Router->>Detail: (2) Tạo CustomTransitionPage (320ms, Fade + Slide)
    List->>Overlay: (3) Khớp tag 'trip-cover-ha-long' từ danh sách
    Detail->>Overlay: (3) Khớp tag đích 'trip-cover-ha-long' trên banner
    Overlay-->>Detail: Bay Rect ảnh song song Fade/Slide → đáp gọn lên đầu trang
```

**Code:**

```dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';

// router.dart — Gắn CustomTransitionPage vào GoRoute
final GoRouter appRouter = GoRouter(
  initialLocation: '/trips',
  routes: [
    GoRoute(
      path: '/trips',
      builder: (context, state) => const TripListPage(),
      routes: [
        GoRoute(
          path: ':tripId',
          pageBuilder: (context, state) {
            final tripId = state.pathParameters['tripId']!;
            return CustomTransitionPage<void>(                      // (2) Điều khiển hiệu ứng trang trên GoRouter
              key: state.pageKey,
              transitionDuration: const Duration(milliseconds: 320),
              reverseTransitionDuration: const Duration(milliseconds: 260),
              child: TripDetailPage(tripId: tripId),
              transitionsBuilder: (context, animation, secondaryAnimation, child) {
                final curved = animation.drive(
                  CurveTween(curve: Curves.easeOutCubic),
                );
                return FadeTransition(
                  opacity: curved,
                  child: SlideTransition(
                    position: Tween<Offset>(
                      begin: const Offset(0, 0.06),
                      end: Offset.zero,
                    ).animate(curved),
                    child: child,
                  ),
                );
              },
            );
          },
        ),
      ],
    ),
  ],
);

class TripListPage extends StatelessWidget {
  const TripListPage({super.key});

  @override
  Widget build(BuildContext context) {
    const tripId = 'ha-long';
    return Scaffold(
      appBar: AppBar(title: const Text('Điểm đến')),
      body: ListTile(
        onTap: () => context.go('/trips/$tripId'),                 // (1) Chuyển route khai báo bằng URL
        leading: Hero(
          tag: 'trip-cover-$tripId',                               // (3) Tag duy nhất theo ID điểm đến
          child: ClipRRect(
            borderRadius: BorderRadius.circular(8),
            child: Image.network(
              'https://example.com/halong.jpg',
              width: 56,
              height: 56,
              fit: BoxFit.cover,
            ),
          ),
        ),
        title: const Text('Vịnh Hạ Long'),
      ),
    );
  }
}

class TripDetailPage extends StatelessWidget {
  const TripDetailPage({super.key, required this.tripId});
  final String tripId;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Chi tiết $tripId')),
      body: Column(
        children: [
          Hero(
            tag: 'trip-cover-$tripId',                             // (3) Khớp đúng tag trên route đích
            child: AspectRatio(
              aspectRatio: 16 / 9,
              child: Image.network(
                'https://example.com/halong.jpg',
                fit: BoxFit.cover,
              ),
            ),
          ),
        ],
      ),
    );
  }
}
```

**Kết quả:** Bấm vào dòng "Vịnh Hạ Long", màn chi tiết vừa mờ dần hiện lên vừa trượt nhẹ từ dưới lên `6%`, đồng thời ảnh thu nhỏ `56×56` tách khỏi `ListTile` bay lên bung mượt thành banner `16:9` trên đầu trang chi tiết; bấm Back sẽ thu gọn ngược ảnh về đúng hàng cũ trong danh sách.

## Ví dụ thực tế

1. **Dùng `flightShuttleBuilder` tránh lỗi chữ gạch chân vàng khi bay `Hero` chứa `Text`:**

```dart
Hero(
  tag: 'trip-title-$tripId',
  flightShuttleBuilder: (flightContext, animation, direction, fromContext, toContext) {
    return Material(
      type: MaterialType.transparency, // Cung cấp DefaultTextStyle cho Overlay lúc đang bay
      child: (toContext.widget as Hero).child,
    );
  },
  child: Text(tripTitle, style: Theme.of(context).textTheme.headlineSmall),
)
```

2. **Dùng `PageRouteBuilder` cho một hộp thoại toàn màn hình dùng `Navigator` cục bộ:**

```dart
Navigator.of(context).push(
  PageRouteBuilder<void>(
    opaque: false, // Giữ nền mờ phía dưới có thể nhìn xuyên
    barrierColor: Colors.black54,
    transitionDuration: const Duration(milliseconds: 240),
    pageBuilder: (context, animation, secondaryAnimation) => const PhotoPreviewOverlay(),
    transitionsBuilder: (context, animation, secondaryAnimation, child) {
      return FadeTransition(opacity: animation, child: child);
    },
  ),
);
```

## Khi nào nên và không nên dùng

- **Nên dùng `Hero`** cho ảnh bìa, avatar, thẻ sản phẩm hoặc nút FAB thu gọn mở rộng thành thanh tìm kiếm/chi tiết khi hai màn hình chia sẻ chung một vật thể trung tâm.
- **Không nên dùng `Hero` tràn lan cho văn bản dài hoặc nhiều thẻ cùng lúc** — nhiều widget bay chéo nhau trên `Overlay` gây rối mắt, dễ lệch kích thước khiến chữ bị wrap dòng nhảy giật giữa chuyến bay.

## Sai lầm thường gặp

1. **Trùng `Hero.tag` giữa 2 màn hình hoặc các tab trong `IndexedStack`:** Nếu đặt cứng `Hero(tag: 'avatar', ...)` trên một component tái sử dụng ở 2 tab của `StatefulShellRoute.indexedStack` ([8.1.1 GoRouter and Navigator 2.0](../../session_08/navigation/go_router_navigator2.md)), cả 2 nhánh đều tồn tại trong cây nên Flutter lập tức ném lỗi *"There are multiple heroes that share the same tag"*. **Cách sửa:** Ghép thêm tiền tố tab/context vào tag (vd `'tab-explore-avatar-${user.id}'`), hoặc bọc các tab ẩn bằng `HeroMode(enabled: isCurrentTab, child: ...)`.
2. **Đổi `BoxFit` hoặc tỷ lệ ảnh đột ngột mà không xử lý:** Ở màn danh sách dùng `BoxFit.contain` còn chi tiết dùng `BoxFit.cover` sẽ làm ảnh bị giật khớp khung hình ở giây cuối khi đáp xuống. Nên thống nhất `BoxFit.cover` ở cả hai đầu (và truyền cùng `ImageProvider` đã cache như hướng dẫn ở [3.2.2 Assets, Fonts and Images](../../session_03/styling/assets_fonts_images.md) để ảnh không nháy trắng khi bay).
3. **Dùng `CustomTransitionPage` nhưng quên truyền `key: state.pageKey`:** Thiếu `pageKey` khiến `GoRouter` khó phân biệt hai lần điều hướng tới cùng route khác tham số (ví dụ từ `/trips/1` sang `/trips/2`), làm animation chuyển trang không chạy.

## Trade-offs

- **`Hero` mặc định vs `OpenContainer` (`animations` package):**
  - `Hero` có sẵn trong SDK, cực gọn để bay **một phần tử** (ảnh/icon) qua `Overlay`; nhưng không tự chuyển biến hình dáng cả thẻ chứa nền trắng và nội dung chữ bên trong thành trang chi tiết mới. Nếu muốn hiệu ứng Material *Container Transform* (cả card phóng to thành màn hình mới), cần dùng thêm `OpenContainer` từ package chính thức `animations` của Flutter team (cài đặt và quản lý phiên bản theo [2.2.1 pub.dev and Package Management](../../session_02/tooling/pub_package_management.md)).
- **Đặt `CustomTransitionPage` cho từng `GoRoute` vs `PageTransitionsTheme` toàn cục:**
  - Nếu muốn **mọi màn hình trong app** dùng chung một kiểu chuyển trang (ví dụ đồng bộ iOS slide trên cả Android, hoặc zoom chuẩn Android 14), cấu hình `pageTransitionsTheme` một lần trong `ThemeData` ([3.2.1 Material & Cupertino Styling](../../session_03/styling/material_cupertino_styling.md)) thay vì lặp lại `CustomTransitionPage` ở hàng chục `GoRoute`.

## Lịch sử phát triển

`Hero` và `PageRouteBuilder` có mặt từ Flutter 1.0 (2018), giải quyết sớm bài toán Shared Element vốn khá phức tạp trên Android View truyền thống (Fragment Transitions). Năm 2020, team Flutter phát hành package `animations` bổ sung các mẫu Material Motion (Container Transform, Shared Axis, Fade Through). Khi **Navigator 2.0** và **`go_router`** trở thành chuẩn điều hướng, **`CustomTransitionPage`** được bổ sung để lập trình viên viết hiệu ứng chuyển trang khai báo gắn thẳng vào `GoRoute` mà vẫn giữ trọn vẹn sức mạnh của `HeroController` mặc định.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [Session 09 Overview](../index.md), [9.1.1 Animation Controller, Curves and Ticker](controller_curves_ticker.md), [9.1.2 Implicit and Explicit Animated Widgets](animated_widgets.md) (`FadeTransition`, `SlideTransition`).
- **Liên quan trực tiếp:**
  - [8.1.1 GoRouter and Navigator 2.0](../../session_08/navigation/go_router_navigator2.md): cấu hình `pageBuilder` + `CustomTransitionPage` và lưu ý `StatefulShellRoute.indexedStack` với `HeroMode`.
  - [3.2.2 Assets, Fonts and Images](../../session_03/styling/assets_fonts_images.md): tái sử dụng ảnh trong `ImageCache` để Hero không chớp trắng lúc mới bay.
- **Học tiếp theo lộ trình:** Session 10 — [10.1.2 Build, Layout and Paint Pipeline](../../session_10/internals/render_pipeline.md) để hiểu cơ chế `Overlay` và lớp Compositing giúp các chuyển động này đạt 60–120 FPS.

## Tham khảo

- [Hero animations](https://docs.flutter.dev/ui/animations/hero-animations) & [Animate a page route transition](https://docs.flutter.dev/cookbook/animation/page-route-animation), docs.flutter.dev.
- [`CustomTransitionPage` API & Transition Guide](https://pub.dev/documentation/go_router/latest/go_router/CustomTransitionPage-class.html), pub.dev (`go_router`).
- Package chính thức [`animations`](https://pub.dev/packages/animations) (Material motion patterns), pub.dev.
