---
id: flutter.tooling.devtools_debugging
title: DevTools and Debugging
summary: Flutter DevTools là bộ công cụ chẩn đoán và gỡ lỗi chạy trên trình duyệt, kết nối trực tiếp với ứng dụng đang chạy qua giao thức VM Service. Nắm vững Flutter Inspector & Layout Explorer (soi cây widget, constraints và overflow), tab Performance & CPU Profiler (tách UI thread vs Raster thread trên Profile mode), tab Memory (snapshot và leak_tracker), tab Network/Logging (dart:developer log vs debugPrint) và DevTools Extensions giúp tìm đúng nguyên nhân gốc thay vì đoán mò.
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 25 phút
tags: [flutter, session-02, devtools, debugging, inspector, performance, memory, network]
prerequisites: [flutter.setup.flutter_cli_fvm, flutter.setup.ides_setup]
related: [flutter.session02.overview, flutter.async.isolates, flutter.widgets.responsive_adaptive_layout, flutter.state.changenotifier_valuenotifier, flutter.networking.http_rest_dio]
learning_outcomes:
  - Giải thích được kiến trúc kết nối VM Service của Flutter DevTools và lý do bắt buộc phải đo hiệu năng ở Profile mode trên thiết bị thật.
  - Áp dụng được Flutter Inspector và Layout Explorer để soi BoxConstraints, tìm lỗi RenderFlex overflow, phát hiện ảnh quá khổ và theo dõi widget rebuild.
  - Phân biệt được sự cố ở UI thread (Dart) với Raster thread (Impeller/Skia) trong tab Performance để khoanh vùng đúng nguyên nhân giật khung hình (jank).
  - Áp dụng được tab Memory (Heap Snapshot và leak_tracker), tab Network và `dart:developer` logging để bắt rò rỉ bộ nhớ, kiểm tra API và debug luồng chạy thực tế.
knowledge_gap: >
  Không thành thạo DevTools khiến lập trình viên chỉ biết rải `print()` khắp nơi rồi tự đoán lỗi: thấy giao diện tràn khung (`RenderFlex overflowed`) thì thử bọc `Expanded` hoặc `SingleChildScrollView` một cách mù quáng; thấy app lag trên máy ảo Debug mode thì tối ưu nhầm chỗ; không phát hiện được `ChangeNotifier` hay `StreamSubscription` bị rò rỉ cho tới khi app bị hệ điều hành đóng vì tràn RAM.
---

# DevTools and Debugging

## Vấn đề cần giải quyết

Khi một ứng dụng Flutter gặp lỗi thực tế — giao diện hiện dải sọc vàng đen *overflow*, một màn hình cuộn bị khựng khung hình, RAM tăng dần mỗi lần mở đóng một trang, hay một API bị gọi trùng hai lần — việc nhìn vào mã nguồn tĩnh hoặc rải `print()` vào console thường không trả lời được nguyên nhân:

1. **Không thấy bức tranh thời điểm chạy:** Lỗi bố cục (`RenderFlex overflow`) phụ thuộc vào `BoxConstraints` mà widget cha truyền xuống, không nhìn ra ngay nếu chỉ đọc file `.dart` của widget con.
2. **Nhầm nguyên nhân gây lag (Jank):** App giật khung hình có thể do hàm `build()` hoặc parse JSON chặn **UI thread**, nhưng cũng có thể do hiệu ứng mờ/bóng đổ nặng làm nghẽn **Raster thread** — hai nguyên nhân này có cách xử lý hoàn toàn khác nhau.
3. **Rò rỉ bộ nhớ âm thầm:** Quên `dispose()` một `ChangeNotifier` hoặc `StreamSubscription` không làm app crash ngay lập tức, mà chỉ làm phình heap sau 10–15 phút sử dụng.

**Flutter DevTools** giải quyết các bài toán này bằng cách gắn trực tiếp vào Dart VM đang chạy qua VM Service để hiển thị trạng thái thật của cây UI, từng khung hình, bộ nhớ và lưu lượng mạng.

## Sau khi học xong

- Giải thích được kiến trúc kết nối VM Service của Flutter DevTools và lý do bắt buộc phải đo hiệu năng ở Profile mode trên thiết bị thật.
- Áp dụng được Flutter Inspector và Layout Explorer để soi BoxConstraints, tìm lỗi RenderFlex overflow, phát hiện ảnh quá khổ và theo dõi widget rebuild.
- Phân biệt được sự cố ở UI thread (Dart) với Raster thread (Impeller/Skia) trong tab Performance để khoanh vùng đúng nguyên nhân giật khung hình (jank).
- Áp dụng được tab Memory (Heap Snapshot và leak_tracker), tab Network và `dart:developer` logging để bắt rò rỉ bộ nhớ, kiểm tra API và debug luồng chạy thực tế.

## DevTools and Debugging là gì?

**Flutter DevTools** là bộ công cụ phân tích và gỡ lỗi chạy trên trình duyệt web, giao tiếp với ứng dụng Flutter thông qua **VM Service Protocol** (kết nối WebSocket tới Dart VM) để kiểm tra cây widget, bố cục, thời gian dựng khung hình, bộ nhớ, lưu lượng HTTP và nhật ký hệ thống theo thời gian thực.

**Mental model: phòng điều khiển gắn cảm biến vào động cơ.** Hãy xem VM Service như **cổng chẩn đoán OBD-II** trên xe, còn DevTools là **màn hình máy đo** cắm vào cổng đó: ở **Debug mode**, bạn mở được cả nội soi chi tiết bên trong khung xe (Widget Inspector); còn khi muốn đo tốc độ và mức tiêu hao thực tế (**Performance / Memory**), bạn phải chuyển sang **Profile mode** trên đường chạy thật (thiết bị vật lý) để phép đo không bị méo bởi chế độ chạy thử.

```mermaid
flowchart LR
    App["App Flutter trên thiết bị<br/>(Debug hoặc Profile Mode)"] <-->|"VM Service (WebSocket)"| DT["Flutter DevTools (Web UI)"]
    DT --> T1["Inspector & Layout Explorer<br/>(Debug Mode)"]
    DT --> T2["Performance & CPU Profiler<br/>(Profile Mode trên máy thật)"]
    DT --> T3["Memory & leak_tracker<br/>(Snapshot & GC)"]
    DT --> T4["Network & Logging<br/>(HTTP, WebSocket, Timeline)"]
```

## Cách hoạt động

### 1. Flutter Inspector và Layout Explorer (Debug mode)

Tab **Flutter Inspector** hoạt động ở chế độ **Debug** (nơi thông tin vị trí source code và cây Widget được giữ đầy đủ):

- **Select Widget Mode:** Bấm trực tiếp vào một thành phần trên màn hình điện thoại để nhảy thẳng tới Widget tương ứng trong cây và dòng code tạo ra nó trong IDE.
- **Layout Explorer:** Hiển thị trực quan **BoxConstraints** (min/max width và height) mà widget cha truyền xuống cho `Row`, `Column`, `Flex` — giúp phát hiện ngay nguyên nhân lỗi *RenderFlex overflow* ([3.1.3 Responsive and Adaptive Layout](../../session_03/widgets/responsive_adaptive_layout.md)).
- **Highlight Oversized Images:** Đảo ngược màu các ảnh giải mã trong RAM lớn hơn đáng kể so với kích thước hiển thị thực tế (từ 128 KB trở lên) để nhắc bổ sung `cacheWidth`/`cacheHeight`.
- **Track Widget Rebuilds:** Đánh dấu và đếm số lần mỗi widget chạy lại `build()`, cực kỳ hữu ích khi kiểm tra xem `select` hoặc `Consumer` ở Session 04 có khoanh vùng rebuild đúng hay chưa.

#### Ví dụ: chẩn đoán lỗi RenderFlex overflow bằng Layout Explorer

**Bài toán:** Bạn đặt một `Text` tiêu đề rất dài cạnh một icon trong `Row`, màn hình hiện dải sọc vàng đen *A RenderFlex overflowed by ... pixels on the right*. Cần xác định chính xác ràng buộc nào khiến `Text` tràn ra ngoài thay vì xuống dòng.

**Luồng chạy:**

1. Chạy app ở **Debug mode** và mở **Widget Inspector** → bật **Select Widget Mode**, chạm vào dòng chữ bị tràn trên màn hình.
2. Mở tab **Layout Explorer** trong DevTools để xem hộp ràng buộc của `Row` và `Text`: `Row` mặc định truyền ràng buộc chiều ngang không giới hạn (`maxWidth = Infinity`) cho các con không bọc `Flexible`/`Expanded`, nên `Text` kéo dài vượt quá mép phải màn hình.
3. Bọc `Text` trong `Expanded` (hoặc `Flexible`) để `Row` ép `maxWidth` hữu hạn xuống cho `Text`, đồng thời đặt `overflow: TextOverflow.ellipsis` hoặc cho phép xuống dòng.

```mermaid
sequenceDiagram
    participant Dev as Lập trình viên
    participant App as App (Debug Mode)
    participant Insp as DevTools Layout Explorer
    Dev->>App: (1) Bấm chọn dòng Text bị sọc vàng đen
    App->>Insp: Gửi cây Widget & BoxConstraints
    Insp-->>Dev: (2) Hiển thị Row cấp maxWidth = Infinity cho Text
    Dev->>App: (3) Bọc Expanded quanh Text + Hot Reload ('r')
    App->>Insp: Cập nhật constraint hữu hạn → hết overflow
```

**Code:**

```dart
// overflow_fix_example.dart
import 'package:flutter/material.dart';

// TRƯỚC: Row truyền maxWidth = Infinity → Text dài gây RenderFlex overflow
Widget brokenTitleRow(String longTitle) {
  return Row(
    children: [
      const Icon(Icons.location_on),
      const SizedBox(width: 8),
      Text(longTitle), // (2) Layout Explorer báo nhận constraint unbounded ngang
    ],
  );
}

// SAU: Bọc Expanded để nhận đúng phần chiều rộng còn lại của Row
Widget fixedTitleRow(String longTitle) {
  return Row(
    children: [
      const Icon(Icons.location_on),
      const SizedBox(width: 8),
      Expanded( // (3) Nhận phần không gian còn lại, ép Text xuống dòng hoặc cắt gọn
        child: Text(
          longTitle,
          maxLines: 1,
          overflow: TextOverflow.ellipsis,
        ),
      ),
    ],
  );
}
```

**Kết quả:** Sau khi bấm `r` (Hot Reload), dải sọc vàng đen biến mất; nhìn lại trong Layout Explorer thấy `Expanded` có thuộc tính `flex: 1` và `Text` nhận được `maxWidth` hữu hạn khớp đúng phần màn hình còn lại.

### 2. Performance & CPU Profiler: UI Thread vs Raster Thread

Để ứng dụng đạt 60 FPS (hoặc 120 FPS trên màn hình tần số quét cao), **mỗi khung hình** phải hoàn tất trong ngân sách tối đa **16.6 ms** (hoặc **8.3 ms**). Khi mở tab **Performance** trên bản **`flutter run --profile`** (trên thiết bị thật), biểu đồ **Frame Rendering Chart** tách rõ hai thanh cho mỗi khung hình:

| Luồng | Nhiệm vụ chính | Nguyên nhân phổ biến gây vượt 16.6 ms (cột đỏ) | Hướng xử lý điển hình |
|---|---|---|---|
| **UI Thread (Dart)** | Chạy code Dart: thực thi `build()`, tính bố cục (`layout`), cập nhật cây Layer | Hàm `build()` làm việc nặng, decode JSON lớn trên main isolate, lặp lại rebuild cả trang | Tách widget nhỏ, dùng `const`, đẩy xử lý nặng sang isolate ([1.3.3 Isolates](../../session_01/async/isolates.md)) |
| **Raster Thread (GPU / Impeller / Skia)** | Nhận cây Layer từ UI thread, raster hóa thành pixel trên GPU | Quá nhiều `Opacity`, `BackdropFilter` (blur), đổ bóng phức tạp, `saveLayer()` lồng nhau | Giảm `saveLayer()`, dùng `AnimatedOpacity` hoặc màu alpha trực tiếp thay `Opacity`, bật `RepaintBoundary` đúng chỗ |

Khi một thanh cột vọt qua vạch đỏ, bấm vào thanh đó để xem **Timeline Events** và **CPU Profiler (Flame Chart)** bên dưới nhằm tìm chính xác tên hàm đang chiếm CPU lâu nhất.

### 3. Memory Tab: Heap Snapshot và bắt rò rỉ bộ nhớ

Tab **Memory** giúp theo dõi mức RAM qua hai công cụ thực chiến:

1. **Diff Snapshots (So sánh hai mốc bộ nhớ):** Chụp một Heap Snapshot ở trạng thái sạch (màn hình Home), mở màn hình cần kiểm tra rồi quay lại Home, bấm nút **GC** (thu gom rác thủ công) rồi chụp Snapshot thứ hai. Chọn chế độ *Diff* để xem những object nào của màn hình kia vẫn tăng số lượng mà không được giải phóng.
2. **Leak Tracking (`leak_tracker`):** Hỗ trợ tự động theo dõi vòng đời các đối tượng `ChangeNotifier`, `ValueNotifier` hay `Disposable` ([4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md)) để cảnh báo ngay nếu object bị tách khỏi cây nhưng quên gọi `dispose()`.

### 4. Network Tab, Logging và `dart:developer`

- **Tab Network:** Tự động ghi lại toàn bộ request HTTP (`dart:io HttpClient`, `package:http`, `Dio`) và kết nối `WebSocket` đang mở — hiển thị URL, status code, thời gian phản hồi, request/response headers và body JSON mà không cần viết interceptor in log dài dòng (rất hữu ích khi kết hợp với [5.1.1 REST APIs with http and Dio](../../session_05/networking/http_rest_dio.md)).
- **Ba cách ghi log và sự khác biệt thực tế:**
  - `print(...)`: Trên Android dễ bị cắt cụt chuỗi dài (giới hạn buffer Logcat ~4 KB) và **vẫn chạy cả trong Release mode** (làm lộ thông tin và tốn I/O).
  - `debugPrint(...)` (`package:flutter/foundation.dart`): Tự chia nhỏ log dài và tiết lưu tốc độ ghi để không rớt dòng trên Logcat; tuy nhiên vẫn là log thô.
  - `log(...)` (`dart:developer`): Gắn được `name` (tag), `level`, `error`, `stackTrace`, hiển thị đẹp trong tab **Logging** của DevTools và không tràn buffer.
- **Công cụ `dart:developer` nâng cao:**
  - `debugger(when: condition)`: Đặt breakpoint có điều kiện thẳng trong mã Dart.
  - `Timeline.startSync('parse_catalog')` / `Timeline.finishSync()`: Gắn mốc đo thời gian tùy chỉnh để hiển thị trực tiếp trên biểu đồ **Performance** của DevTools.

```dart
// dev_logging_example.dart — So sánh các công cụ chẩn đoán trong dart:developer
import 'dart:developer' as developer;
import 'package:flutter/foundation.dart';

void loadProductCatalog(List<String> rawItems) {
  developer.Timeline.startSync('normalize_catalog'); // Hiện trực tiếp trong tab Performance
  try {
    if (kDebugMode) {
      developer.log(
        'Đang chuẩn hóa ${rawItems.length} sản phẩm',
        name: 'CatalogService',
      );
    }
    developer.debugger(when: rawItems.isEmpty); // Tự dừng debugger nếu danh sách bất ngờ rỗng
  } finally {
    developer.Timeline.finishSync();
  }
}
```

### 5. DevTools Extensions

Từ Flutter 3.16 trở đi, các package trên `pub.dev` có thể đóng gói thêm màn hình giao diện riêng ngay bên trong DevTools (gọi là **DevTools Extensions**). Khi bạn cài `riverpod`, `provider`, `drift` hoặc `shared_preferences`, DevTools tự hiện thêm tab tương ứng (ví dụ **Riverpod Inspector** để xem toàn bộ state hiện tại của từng provider mà không cần viết lệnh log).

## Bản đồ từ Android sang Flutter

| Android Studio Tooling | Flutter DevTools | Ghi chú khác biệt |
|---|---|---|
| Layout Inspector | **Flutter Inspector + Layout Explorer** | Có biểu đồ `BoxConstraints` và tính năng Highlight Oversized Images |
| System Trace / CPU Profiler | **Performance + CPU Profiler** | Tách rõ **UI Thread** (Dart) vs **Raster Thread** (GPU) |
| Memory Profiler (Heap Dump) | **Memory (Diff Snapshot + GC + leak_tracker)** | Theo dõi trực tiếp object Dart và phân tích retaining path |
| Network Inspector | **Network Tab** | Bắt được HTTP từ `HttpClient`, `http`, `Dio` và WebSocket |
| Logcat (`Log.d`) | **Logging Tab + `dart:developer.log`** | Dùng `kDebugMode` / `debugPrint` thay vì `print` trần |

## Ví dụ thực tế

1. **Điều tra màn hình danh sách ảnh bị giật trên Android máy tầm trung:** Chạy `flutter run --profile -d <device_id>`, mở tab **Performance** thấy cột UI thread chỉ 3 ms nhưng cột Raster thread vọt lên 28 ms. Bật thử *Track `saveLayer()`* hoặc kiểm tra widget card phát hiện lạm dụng `BackdropFilter` + `ClipRRect` trên từng item cuộn → thay bằng nền bán trong suốt đơn giản đưa Raster frame time xuống dưới 5 ms.
2. **Kiểm tra state bị reset hoặc rebuild thừa với Riverpod/Provider:** Mở DevTools → chọn tab **Flutter Inspector** bật *Track Widget Rebuilds*, đồng thời mở tab Extension của **Provider/Riverpod** để quan sát chính xác giá trị state đang lưu và widget nào đang lắng nghe không cần thiết.

## Khi nào nên và không nên dùng

- **Dùng Debug mode + Inspector/Network:** Khi dựng bố cục UI, kiểm tra constraints/overflow, kiểm tra JSON/headers HTTP đang gửi đi hoặc đặt breakpoint từng dòng.
- **Dùng Profile mode trên máy thật + Performance/Memory:** Khi đánh giá độ mượt, đo frame time, tìm nguyên nhân giật cuộn và kiểm tra tăng RAM bất thường.
- **Không dùng Performance tab khi đang chạy Debug mode hoặc Simulator/Emulator:** Kết quả đo CPU/GPU ở Debug mode và trình giả lập máy tính hoàn toàn không đại diện cho hiệu năng thật trên điện thoại người dùng.

## Sai lầm thường gặp

1. **Tối ưu hiệu năng dựa trên cảm nhận ở Debug mode:** Nhìn màn hình giật khi chạy `flutter run` mặc định (JIT) rồi rewrite cả kiến trúc. **Cách sửa:** Luôn đo trước bằng `flutter run --profile` trên thiết bị thật để có số liệu frame time chính xác.
2. **Quên bấm nút GC trước khi chụp Heap Snapshot thứ hai:** Tưởng app bị memory leak vì thấy hàng trăm object chưa biến mất, trong khi Garbage Collector của Dart đơn giản là chưa cần chạy đợt dọn dẹp mới. **Cách sửa:** Luôn bấm **GC** trước khi so sánh Snapshot 1 và Snapshot 2.
3. **Dùng `print()` tràn lan trong mã nguồn production:** Gây nghẽn I/O console, bị cắt log dài và lộ dữ liệu nội bộ (token, email người dùng) ra system log của thiết bị. **Cách sửa:** Dùng `developer.log(...)` hoặc `debugPrint(...)` bọc trong `kDebugMode` hoặc gỡ bỏ qua interceptor cấu hình theo môi trường.
4. **Chạy app bằng lệnh CLI nhưng không biết mở DevTools ở đâu:** Sau khi chạy `flutter run`, link `The Flutter DevTools debugger and profiler ... is available at: http://127.0.0.1:...` được in ngay trong terminal — chỉ cần click mở trên trình duyệt, hoặc gọi lệnh `Flutter: Open DevTools` ngay trong Command Palette của VS Code.

## Trade-offs

- **Mở quá nhiều cờ theo dõi cùng lúc làm chậm app tạm thời:** Các tùy chọn trong Inspector như *Track Widget Rebuilds*, *Track Layouts* hay *Show Debug Paint* gửi nhiều sự kiện qua VM Service mỗi khung hình; chỉ bật đúng cờ cần kiểm tra rồi tắt đi sau khi xong.
- **Profile mode tắt Inspector chi tiết của cây Widget:** Để giữ đúng tốc độ thực thi AOT gần nhất với Release, chế độ Profile không giữ toàn bộ metadata vị trí source file cho Widget Inspector — bạn cần chuyển qua lại giữa Debug (soi bố cục) và Profile (đo tốc độ).

## Lịch sử phát triển

Trước năm 2019, việc debug Flutter chủ yếu dựa vào cửa sổ **Observatory** thuần văn bản của Dart VM và panel tích hợp nhỏ trong IntelliJ. Google sau đó viết lại **Flutter DevTools** (từ 2019, viết bằng chính Flutter Web từ phiên bản 2.x) trở thành giao diện thống nhất cho cả VS Code, Android Studio và CLI. Từ Flutter **3.16+** đến nay, DevTools mở kiến trúc **DevTools Extensions** cho phép các thư viện hệ sinh thái như Riverpod, Provider, Drift hay Patrol gắn thêm công cụ chẩn đoán trực tiếp vào thanh tab chung.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [2.1.1 Flutter CLI and FVM](../setup/flutter_cli_fvm.md) (chế độ Debug vs Profile), [2.1.2 IDEs and Editor Setup](../setup/ides_setup.md).
- **Ứng dụng trực tiếp trong lộ trình:**
  - [1.3.3 Isolates](../../session_01/async/isolates.md): kiểm chứng tác động lên UI thread khi tách tác vụ nặng sang isolate.
  - [3.1.3 Responsive and Adaptive Layout](../../session_03/widgets/responsive_adaptive_layout.md) và [3.2.2 Assets, Fonts and Images](../../session_03/styling/assets_fonts_images.md): dùng Layout Explorer và *Highlight Oversized Images*.
  - [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md), [4.2.1 Provider](../../session_04/state/provider.md), [4.2.3 BLoC and Cubit](../../session_04/state/bloc_cubit.md): dùng *Track Widget Rebuilds* và `leak_tracker`.
  - [5.1.1 REST APIs with http and Dio](../../session_05/networking/http_rest_dio.md): kiểm tra request/response thực tế trong tab Network.
- **Học tiếp theo lộ trình:** [3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md) (bắt đầu dựng cây Widget đầu tiên), và sau này đào sâu ở [10.2.1 Memory Management and Profiling](../../session_10/performance/memory_profiling.md).

## Tham khảo

- [DevTools overview](https://docs.flutter.dev/tools/devtools/overview), docs.flutter.dev.
- [Flutter Inspector & Layout Explorer](https://docs.flutter.dev/tools/devtools/inspector), docs.flutter.dev.
- [Performance view & UI/Raster threads](https://docs.flutter.dev/tools/devtools/performance), docs.flutter.dev.
- [Memory view & leak_tracker](https://docs.flutter.dev/tools/devtools/memory), docs.flutter.dev.
- [Logging & Network view](https://docs.flutter.dev/tools/devtools/logging), docs.flutter.dev.
