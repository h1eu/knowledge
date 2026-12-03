---
id: flutter.performance.memory_profiling
title: Memory Management and Profiling
summary: "Dart quản lý bộ nhớ bằng Garbage Collector hai thế hệ (Young Space cho Widget ngắn hạn cực rẻ và Old Space Mark-Sweep), nhưng bộ nhớ thật (RSS) còn chứa Native Bitmap ảnh giải mã và GPU textures ngoài tầm Dart Heap; săn rò rỉ và jank chuẩn xác bắt buộc chạy trên Profile mode (`--profile`) với thiết bị thật bằng DevTools Timeline và Memory Diff Snapshots."
status: reviewing
difficulty: advanced
depth: deep-dive
estimated_reading_time: 25 phút
tags: [flutter, performance, memory, profiling, devtools, gc]
prerequisites: [flutter.tooling.devtools_debugging, flutter.async.isolates, flutter.styling.assets_fonts_images]
related: [flutter.performance.build_optimization_const, flutter.internals.render_pipeline]
learning_outcomes:
  - Giải thích được cơ chế GC hai thế hệ của Dart (Young Space vs Old Space) và sự khác biệt giữa Dart Heap với Native/GPU memory.
  - Áp dụng được quy trình đo hiệu năng chuẩn trên Profile mode để phân loại jank trên UI Thread hay Raster Thread.
  - Debug được rò rỉ StreamSubscription, Controller và Timer bị giữ lại sau khi đóng màn hình bằng DevTools Memory Diff Snapshots.
  - Nhận diện được các sai lầm phổ biến như đo FPS trên Debug mode, giữ tham chiếu BuildContext trong callback dài hạn hay nạp ảnh gốc độ phân giải khổng lồ vào RAM.
knowledge_gap: >
  Nhìn thấy `Dart Heap` trong DevTools chỉ có `45 MB` nhưng app vẫn bị hệ điều hành giết (*OOM crash*) trên iOS/Android vì hàng trăm MB ảnh bitmap chưa co nhỏ (`cacheWidth`) nằm ở Native/GPU memory; hoặc cố điều chỉnh code theo cảm tính mà chưa chụp **Diff Snapshot** trước-và-sau khi đóng màn hình để tìm đúng lớp giữ `StreamSubscription` / `AnimationController` rò rỉ.
---

# Memory Management and Profiling

## Vấn đề cần giải quyết

Hai lỗi sản phẩm âm thầm nhất trước ngày phát hành:

1. **App ngày càng nặng và tự văng (OOM) sau 10 phút lướt:** Bạn mở màn hình chi tiết, quay lại, mở lại vài chục lần — bộ nhớ RAM tăng dần không giảm, cuối cùng iOS Jetsam hoặc Android LMK giết thẳng tiến trình mà không hề có stack trace Dart!
2. **"Máy dev chạy mượt lắm" nhưng máy người dùng giật tung:** Hoặc ngược lại, bạn bật `flutter run` (Debug mode) thấy frame đỏ lòm và đi tối ưu lung tung những thứ vốn chẳng chậm ở bản phát hành.

Để xử lý dứt điểm, cần nắm đúng **cơ chế cấp phát bộ nhớ của Dart + Native Engine** và **quy trình đo đạc chuẩn trên Profile mode**.

## Sau khi học xong

- Giải thích được cơ chế GC hai thế hệ của Dart (Young Space vs Old Space) và sự khác biệt giữa Dart Heap với Native/GPU memory.
- Áp dụng được quy trình đo hiệu năng chuẩn trên Profile mode để phân loại jank trên UI Thread hay Raster Thread.
- Debug được rò rỉ StreamSubscription, Controller và Timer bị giữ lại sau khi đóng màn hình bằng DevTools Memory Diff Snapshots.
- Nhận diện được các sai lầm phổ biến như đo FPS trên Debug mode, giữ tham chiếu BuildContext trong callback dài hạn hay nạp ảnh gốc độ phân giải khổng lồ vào RAM.

## Memory Management and Profiling là gì?

Quản lý bộ nhớ và Profiling trong Flutter là sự phối hợp giữa việc hiểu hai vùng RAM của tiến trình ứng dụng (**Dart Heap** do Garbage Collector quản lý + **Native/GPU Memory** cho bitmap/Impeller/plugin) và sử dụng **DevTools trên bản `--profile`** để đo chính xác thời gian từng khung hình lẫn số lượng object sống sót (*retained instances*).

```mermaid
flowchart TB
    Proc["Tổng RAM Tiến trình (RSS)"]
    Proc --> Dart["Dart Heap (Dart GC quản lý)"]
    Proc --> Native["Native & GPU RAM (Ngoài tầm Dart GC)"]
    Dart --> YS["Young Space (Scavenger)<br/>Widget dùng 1 lần, cấp phát & dọn cực nhanh"]
    Dart --> OS["Old Space (Mark-Sweep)<br/>State, Repository, StreamSubscription sống lâu"]
    Native --> Img["ui.Image / ImageCache (RGBA 4 bytes/px)"]
    Native --> GPU["GPU Textures / Layers / RepaintBoundary"]
```

## Cách hoạt động

### 1. Dart GC hai thế hệ: vì sao tạo mới Widget rẻ nhưng giữ nhầm `State` lại đắt?

Dart chia vùng nhớ mỗi Isolate ([1.3.3 Isolates](../../session_01/async/isolates.md)) làm 2 thế hệ theo giả thuyết *hầu hết object chết trẻ*:

- **Young Space (New Space — *Cheney Scavenger*):** Các đối tượng ngắn hạn (hàng trăm `Widget`, `EdgeInsets`, `TextStyle` tạo ra trong hàm `build()`) được cấp phát bằng phép tăng con trỏ (*bump pointer*) siêu nhanh và quét theo kiểu sao chép (*semi-space copying*) chỉ copy những gì còn sống — thứ chết rồi tự biến mất gần như miễn phí (`~1 ms` xen giữa các frame rỗi).
- **Old Space (*Mark-Sweep* / *Mark-Compact*):** Object nào sống sót qua vài chu kỳ Young Space sẽ được đẩy lên Old Space. Khi một `StreamSubscription`, `Timer` hoặc `ChangeNotifier` toàn cục vô tình giữ tham chiếu tới một `State` đáng lẽ đã đóng, toàn bộ `State` + `Element` + dữ liệu đi kèm bị đẩy lên Old Space và **không bao giờ thu hồi được**.

### 2. Dart Heap vs Native Memory (vùng mù gây OOM)

Một tấm ảnh 4000×3000 px ở định dạng JPEG chỉ nặng ~2 MB trên đĩa, nhưng khi giải mã thành `ui.Image` RGBA trên RAM sẽ chiếm `4000 × 3000 × 4 bytes ≈ 48 MB` trong **Native Memory** (xem lại phép tính và `cacheWidth` ở [3.2.2 Assets, Fonts and Images](../../session_03/styling/assets_fonts_images.md)). Đối tượng `ImageInfo` trên Dart Heap chỉ là vài trăm byte giữ con trỏ C++ — nếu chỉ nhìn biểu đồ *Dart Heap* mà quên cột **RSS (Resident Set Size)** hoặc mục **Raster / Native** trong DevTools Memory, bạn sẽ bỏ sót 90% nguyên nhân gây OOM!

### 3. Quy trình đo chuẩn: Profile mode & Memory Diff Snapshots

| Chế độ build | Mục đích | Dùng để đo hiệu năng? |
|---|---|---|
| **Debug (`flutter run`)** | Hot Reload, assert, JIT VM | **KHÔNG** — chậm hơn thực tế rất nhiều |
| **Profile (`flutter run --profile`)** | Biên dịch AOT gần giống Release + giữ cổng nối DevTools | **CÓ (bắt buộc)** — chạy trên **thiết bị thật** |
| **Release (`flutter build ...`)** | Phát hành tới người dùng (tắt mọi kênh DevTools) | Chỉ đo cảm nhận cuối / crashlytics thực tế |

**Quy trình 4 bước bắt leak bằng DevTools Memory:**
1. Chạy `flutter run --profile` trên máy thật, mở tab **Memory** của [2.2.2 DevTools and Debugging](../../session_02/tooling/devtools_debugging.md) và chuyển sang **Diff Snapshots**.
2. Ở màn hình gốc (Home), nhấn **GC** rồi chụp **Snapshot #1 (Before)**.
3. Mở màn hình nghi ngờ (ví dụ màn chi tiết đơn hàng), thao tác vài lần rồi **đóng (pop)** quay lại Home.
4. Nhấn **GC** ép dọn Young/Old Space, chụp **Snapshot #2 (After)** → chọn **Diff with #1**: nếu tổng **Allocated / Retained** của class thuộc màn hình đã đóng vẫn là `+1` (thay vì `0`), bấm vào **Shortest Retaining Path** để thấy ngay biến static, `StreamSubscription` hay singleton nào đang níu giữ nó!

#### Ví dụ: dọn sạch tài nguyên vòng đời để không rò rỉ trong Diff Snapshot

**Bài toán:** Màn hình theo dõi giá vé máy bay nhận luồng giá theo thời gian thực qua `Stream<int>`, có ô nhập mã khuyến mãi (`TextEditingController`) và hiển thị ảnh bìa điểm đến kích thước lớn từ mạng. Cần viết sao cho khi người dùng bấm Back, mọi tài nguyên trên cả Dart Heap (Old Space) lẫn Native Bitmap đều được trả sạch về `0` retained instances.

**Luồng chạy:**

1. Trong `initState()`, đăng ký `StreamSubscription` (gán vào `_priceSub`) và khởi tạo `TextEditingController` để lắng nghe giá vé và nội dung ô nhập.
2. Khi hiển thị ảnh bìa `300×160` từ mạng, truyền `cacheWidth: 900` (theo thiết bị `dpr ≈ 3`) để engine chỉ giải mã bitmap vừa khít kích thước hiển thị thay vì ảnh gốc 4K.
3. Khi người dùng rời màn hình (`dispose()`), gọi `_priceSub?.cancel()` và `_promoController.dispose()` **trước** `super.dispose()`, giúp GC thu hồi sạch `_LiveFareTrackerState` ở lần chụp **Diff Snapshot #2**.

```mermaid
sequenceDiagram
    participant User as Người dùng
    participant DevTools as DevTools Memory
    participant State as _LiveFareTrackerState
    participant Native as Native Engine (ImageCache)

    DevTools->>DevTools: Chụp Snapshot #1 tại màn Home
    User->>State: Mở màn LiveFareTracker
    State->>State: (1) initState(): tạo TextEditingController & _priceSub
    State->>Native: (2) Giải mã ảnh với cacheWidth vừa khung (~2.3 MB thay vì 48 MB)
    User->>State: Bấm Back → đóng màn hình
    State->>State: (3) dispose(): _priceSub?.cancel() & _promoController.dispose()
    DevTools->>DevTools: Ép GC → Chụp Snapshot #2 (Diff = 0 retained instances)
```

**Code:**

```dart
import 'dart:async';
import 'package:flutter/material.dart';

class LiveFareTracker extends StatefulWidget {
  const LiveFareTracker({super.key, required this.fareStream});
  final Stream<int> fareStream;

  @override
  State<LiveFareTracker> createState() => _LiveFareTrackerState();
}

class _LiveFareTrackerState extends State<LiveFareTracker> {
  final TextEditingController _promoController = TextEditingController(); // (1) Giữ controller cục bộ
  StreamSubscription<int>? _priceSub;                                     // (1) Lưu tham chiếu để hủy
  int _latestFare = 0;

  @override
  void initState() {
    super.initState();
    _subscribe();
  }

  @override
  void didUpdateWidget(LiveFareTracker oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (oldWidget.fareStream != widget.fareStream) {
      _priceSub?.cancel();                                                // Đổi stream phải hủy subscription cũ
      _subscribe();
    }
  }

  void _subscribe() {
    _priceSub = widget.fareStream.listen((fare) {                         // (1) Nếu quên cancel(), Stream giữ mãi State này!
      if (!mounted) return;
      setState(() => _latestFare = fare);
    });
  }

  @override
  void dispose() {
    _priceSub?.cancel();                                                  // (3) Cắt đứt tham chiếu từ Stream về State
    _promoController.dispose();                                           // (3) Trả listener của TextEditingController
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Theo dõi giá vé')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          children: [
            Image.network(
              'https://example.com/banner-4k.jpg',
              width: 300,
              height: 160,
              cacheWidth: 900,                                            // (2) Giới hạn bitmap trong Native RAM
              fit: BoxFit.cover,
            ),
            const SizedBox(height: 16),
            Text('Giá hiện tại: $_latestFare đ'),
            TextField(
              controller: _promoController,
              decoration: const InputDecoration(labelText: 'Mã ưu đãi'),
            ),
          ],
        ),
      ),
    );
  }
}
```

**Kết quả:** Sau khi đóng màn hình và bấm **GC** trong DevTools Memory, Diff Snapshot giữa #1 và #2 cho kết quả **`0` instance còn sót** của `_LiveFareTrackerState`, còn bộ nhớ Native từ ảnh giải mã giảm hơn 10 lần so với việc nạp ảnh 4K nguyên bản.

## Ví dụ thực tế

1. **Cách đọc nhanh nguyên nhân Jank trên tab DevTools Performance (Profile mode):**
   - Cột **UI Thread** vượt vạch đỏ (`> 8,3 ms` hoặc `> 16,6 ms`): nguyên nhân nằm ở code Dart — chạy hàm `build()` quá lớn, decode JSON khổng lồ trên main isolate (cần đưa sang `Isolate.run` của [1.3.3 Isolates](../../session_01/async/isolates.md)), hoặc `IntrinsicHeight` làm layout 2 lượt.
   - Cột **Raster Thread** vượt vạch đỏ: nguyên nhân nằm ở GPU/Compositor — lạm dụng `saveLayer()` (`Opacity`, `BackdropFilter`), quá nhiều `RepaintBoundary`, hoặc ảnh chưa scale quá khổng lồ.
2. **Định mức lại `ImageCache` cho thiết bị RAM thấp:** Mặc định `PaintingBinding.instance.imageCache` giữ tối đa `1000` ảnh hoặc **`100 MiB`**. Với app xem nhiều ảnh trên thiết bị RAM 2–3 GB, có thể hạ xuống `PaintingBinding.instance.imageCache.maximumSizeBytes = 50 << 20;` (`50 MiB`) ngay khi khởi động app.

## Khi nào nên và không nên dùng

- **Luôn dùng `--profile` trên máy thật** trước khi kết luận bất kỳ vấn đề giật hoặc tràn RAM nào (không tối ưu mù theo phỏng đoán hay số liệu Debug mode).
- **Chỉ viết code dọn dẹp (`dispose`/`cancel`) phức tạp hoặc hạ `ImageCache`** khi vòng đời tài nguyên do bạn tạo ra (`Controller`, `StreamSubscription`, `Timer`, `FocusNode`) hoặc khi số liệu Snapshot/RSS xác nhận có ngưỡng cao bất thường.

## Sai lầm thường gặp

1. **Đo tốc độ trên Simulator/Emulator hoặc Debug mode rồi kết luận Impeller/Flutter chậm:** Máy ảo dùng giả lập GPU OpenGL của máy tính, còn Debug mode tắt tối ưu AOT. Luôn cắm dây test trên **máy Android/iOS vật lý** với `--profile`.
2. **Quên hủy `StreamSubscription` từ một singleton hoặc `EventBus` toàn cục:** Khi `Stream` tồn tại suốt vòng đời app, closure truyền vào `.listen(...)` giữ tham chiếu tới `this` (`State`) → kéo theo cả `Element` và cây Widget con nằm vĩnh viễn trong Old Space.
3. **Ném nguyên toàn bộ đối tượng `BuildContext` vào `Timer` hoặc `Future.delayed` kéo dài:** Nếu người dùng bấm Back trước khi timer nổ, `context` (`Element` đã bị unmount) vẫn bị closure níu giữ tới tận lúc timer hoàn thành. Luôn kiểm tra `if (!mounted) return;` và hủy `Timer` trong `dispose()`.

## Trade-offs

- **`ImageCache` lớn (`100–200 MiB`) vs nhỏ (`40–50 MiB`):**
  - *Lớn:* Cuộn ngược lên danh sách ảnh hiện lại tức thì từ RAM (zero flash), nhưng dễ chạm trần RAM tiến trình trên thiết bị Android giá rẻ nếu kết hợp với webview hoặc bản đồ native.
  - *Nhỏ:* An toàn trước OOM trên thiết bị yếu, đổi lại ảnh cuộn trôi quá xa phải giải mã lại từ cache đĩa (`cached_network_image`).

## Lịch sử phát triển

Từ Flutter 3.x (2022–2026), **Flutter DevTools** bổ sung mạnh công cụ **Memory Diff Snapshots** với *Shortest Retaining Path* (chỉ thẳng chuỗi tham chiếu giữ object không cho GC dọn) và tích hợp theo dõi **Native / Raster Memory** song song với Dart Heap. Bên cạnh đó, **Dart 3.x** tối ưu bộ thu gom rác đa luồng cho Scavenger/Concurrent Marking, giảm đáng kể các khoảng dừng (*GC pause*) ở 120 Hz.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [2.2.2 DevTools and Debugging](../../session_02/tooling/devtools_debugging.md), [1.3.3 Isolates](../../session_01/async/isolates.md), [3.2.2 Assets, Fonts and Images](../../session_03/styling/assets_fonts_images.md), [10.1.2 Build, Layout and Paint Pipeline](../internals/render_pipeline.md).
- **Học tiếp theo lộ trình:**
  - [10.2.2 Build Cost Optimization and Const](build_optimization_const.md): cách cắt giảm trực tiếp thời gian UI Thread và lượng cấp phát trong Young Space.
  - Session 11 — [11.1.2 Widget Testing and Golden Tests](../../session_11/testing/widget_golden_testing.md) và [11.1.3 Integration Testing and TDD Workflow](../../session_11/testing/integration_tdd.md) (`traceAction`) đo frame timing tự động.

## Tham khảo

- [Using the Memory view](https://docs.flutter.dev/tools/devtools/memory) & [Using the Performance view](https://docs.flutter.dev/tools/devtools/performance), docs.flutter.dev.
- [Performance best practices](https://docs.flutter.dev/perf/best-practices), docs.flutter.dev.
- [Dart VM Garbage Collection](https://medium.com/flutter/flutter-dont-fear-the-garbage-collector-d69b3ff1ea30), Flutter Engineering Blog.
