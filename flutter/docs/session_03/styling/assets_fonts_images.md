---
id: flutter.styling.assets_fonts_images
title: Assets, Fonts and Images
summary: Asset là file tĩnh được đóng gói cùng app, khai báo trong pubspec.yaml và đọc theo key qua AssetBundle; font là asset được engine đăng ký theo family, còn ảnh (từ asset, mạng, file hay bộ nhớ) đi qua ImageProvider để được tìm key, tra ImageCache, giải mã thành bitmap rồi phát qua ImageStream. Bitmap đã giải mã tốn chiều rộng × chiều cao × 4 byte bất kể file nén nhỏ cỡ nào, nên kích thước giải mã phải được giới hạn theo ô hiển thị.
status: published
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 28 phút
tags: [flutter, session-03, assets, fonts, images, image-cache, memory]
prerequisites: [flutter.widgets.stateless_stateful, flutter.async.futures_async_await]
related: [flutter.widgets.inherited_widget, flutter.widgets.responsive_adaptive_layout, flutter.styling.material_cupertino, flutter.async.isolates]
learning_outcomes:
  - Giải thích được cách Flutter đóng gói asset khai báo trong pubspec.yaml vào AssetManifest và chọn biến thể ảnh theo devicePixelRatio.
  - Triển khai được việc đọc asset văn bản và JSON qua DefaultAssetBundle, dùng asset trong package và khai báo font tuỳ chỉnh (weight, style, variable font, google_fonts đóng gói sẵn).
  - Giải thích được luồng Image → ImageProvider.resolve → ImageCache → giải mã → ImageStream, và vì sao cache key quyết định ảnh có được dùng lại hay không.
  - Tối ưu được bộ nhớ giải mã ảnh bằng cacheWidth, cacheHeight hoặc ResizeImage theo kích thước ô hiển thị và devicePixelRatio.
  - Xử lý được trạng thái tải, lỗi và tải trước của ảnh bằng loadingBuilder, frameBuilder, errorBuilder và precacheImage, và biết khi nào cần flutter_svg hoặc cached_network_image.
knowledge_gap: >
  Không hiểu bộ nhớ giải mã khiến lập trình viên hiển thị ảnh gốc 4000×3000 trong ô 180 dp: mỗi ảnh tốn khoảng 46 MiB RAM,
  lưới ảnh cuộn giật rồi app bị hệ điều hành kill trên máy RAM thấp mà Dart heap trong DevTools vẫn trông bình thường.
  Không hiểu cache key khiến ảnh đại diện vừa đổi vẫn hiện ảnh cũ, hoặc precacheImage không có tác dụng vì widget hiển thị dùng key khác.
---

# Assets, Fonts and Images

## Vấn đề cần giải quyết

Mọi app đều có tài nguyên không phải code (logo, icon, font thương hiệu, JSON dữ liệu tĩnh) và ảnh đến lúc chạy (ảnh từ CDN hay API ảnh như Unsplash, ảnh người dùng chụp, byte từ API). Framework phải trả lời bốn câu hỏi:

- **Đóng gói thế nào?** File nào vào app, tra bằng tên gì, theo cùng một cách trên Android, iOS, web, desktop.
- **Chọn bản nào?** Icon 24 dp cần 24, 48 hay 72 pixel thật tuỳ mật độ màn hình.
- **Font hiển thị ra sao?** Xin độ đậm 700 mà chỉ có file Regular thì sao, font biến thiên dùng thế nào.
- **Ảnh tốn bao nhiêu bộ nhớ?** Câu dễ sai nhất: file JPEG 1,5 MB trên đĩa không có nghĩa ảnh tốn 1,5 MB RAM.

Một dòng code vô hại là nguyên nhân phổ biến của danh sách giật và app bị kill trên máy yếu:

```dart
// Ô thumbnail rộng khoảng 180 dp, nhưng urls.full của Unsplash là ảnh gốc 4000×3000
Image.network(photo.urls.full, width: 180, height: 180, fit: BoxFit.cover)
```

`width: 180` chỉ quyết định kích thước **vẽ**. Ảnh vẫn được giải mã đủ 4000×3000 pixel, khoảng 46 MiB cho **một** ô.

## Sau khi học xong

- Giải thích được cách Flutter đóng gói asset khai báo trong pubspec.yaml vào AssetManifest và chọn biến thể ảnh theo devicePixelRatio.
- Triển khai được việc đọc asset văn bản và JSON qua DefaultAssetBundle, dùng asset trong package và khai báo font tuỳ chỉnh (weight, style, variable font, google_fonts đóng gói sẵn).
- Giải thích được luồng Image → ImageProvider.resolve → ImageCache → giải mã → ImageStream, và vì sao cache key quyết định ảnh có được dùng lại hay không.
- Tối ưu được bộ nhớ giải mã ảnh bằng cacheWidth, cacheHeight hoặc ResizeImage theo kích thước ô hiển thị và devicePixelRatio.
- Xử lý được trạng thái tải, lỗi và tải trước của ảnh bằng loadingBuilder, frameBuilder, errorBuilder và precacheImage, và biết khi nào cần flutter_svg hoặc cached_network_image.

## Assets, Fonts and Images là gì?

**Asset** là file tĩnh được đóng gói cùng app, khai báo trong `pubspec.yaml` và đọc theo **key** (đường dẫn khai báo) qua `AssetBundle`. **Font** là asset được engine đăng ký theo tên family; **ảnh**, dù đến từ asset, mạng, file hay bộ nhớ, đi qua một `ImageProvider` để được tìm key, tra `ImageCache`, **giải mã** thành bitmap rồi phát tới widget qua `ImageStream`.

**Mental model: hộp nén và hàng đã mở hộp.** Bundle, ổ đĩa hay CDN chứa **hộp nén** (PNG, JPEG, WebP): nhỏ, rẻ để cất. Muốn vẽ, engine phải **mở hộp** thành bitmap 4 byte mỗi pixel, và cỡ "hàng đã mở" chỉ phụ thuộc số pixel. `ImageCache` là kệ trưng bày hàng đã mở. Phần lớn kỹ thuật trong bài là: chọn đúng hộp (biến thể theo mật độ), chỉ mở một lần (cache key), và chỉ mở đúng cỡ cần dùng (`cacheWidth`).

## Cách hoạt động

> [!NOTE]
> Bài mô tả API theo Flutter 3.50 stable. Ví dụ chỉ import `package:flutter/widgets.dart` (và `services.dart` khi cần); app dùng widget Material thì import `package:material_ui/material_ui.dart` (xem [3.2.1 Material 3 and Cupertino Styling](material_cupertino_styling.md)).

### 1. Khai báo asset trong pubspec.yaml

Asset chỉ vào app khi được liệt kê trong `flutter: assets:` của `pubspec.yaml` (cấu trúc file ở [2.2.1 pub.dev and Package Management](../../session_02/tooling/pub_package_management.md)). Đường dẫn tính từ thư mục chứa `pubspec.yaml` và chính là **key** lúc chạy. Hai cách khai báo:

- **Một file**: `- assets/images/logo.png`.
- **Một thư mục** (kết thúc bằng `/`): chỉ lấy file nằm **trực tiếp** trong đó, **không đệ quy**; mỗi thư mục con cần một dòng riêng. Ngoại lệ là thư mục biến thể mật độ (`2.0x/`, `3.0x/`, mục 3), được đóng gói tự động theo file chính.

Khi build, `flutter` tool chép file vào bundle của từng nền tảng (`flutter_assets` trong APK/IPA) và sinh **`AssetManifest.bin`** liệt kê mọi key cùng biến thể (Deep Dive).

Một asset cũng có thể khai báo dạng map với `path` và điều kiện: `flavors` (chỉ đóng gói cho flavor đó, từ Flutter 3.19; flavor ở [12.1.1 Flavors and Environments](../../session_12/release/flavors_environments.md)), `platforms` (chỉ đóng gói cho một số nền tảng, từ 3.41), `transformers` (chạy một Dart package biến đổi file lúc build, từ 3.22, ví dụ ở mục 10).

#### Ví dụ: tài nguyên của app lên lịch trình du lịch

**Bài toán:** app lên lịch trình du lịch `compass_app` đóng gói sẵn dữ liệu điểm đến và hoạt động dạng JSON, logo SVG và ảnh đại diện mẫu; ảnh điểm đến thì tải từ mạng. Khi app lớn lên, ảnh minh hoạ được gom vào thư mục, và bản staging cần thêm một nhãn "STAGING" không được lọt vào bản production. Đây là cấu hình, không có luồng chạy.

```yaml
# pubspec.yaml
flutter:
  uses-material-design: true
  assets:
    # Bốn dòng đầu giống compass_app: khai báo từng file
    - assets/activities.json
    - assets/destinations.json
    - assets/logo.svg
    - assets/user.jpg
    # Phần mở rộng để minh hoạ các cách khai báo khác
    - assets/illustrations/              # chỉ file nằm trực tiếp trong illustrations/
    - assets/illustrations/empty_states/ # thư mục con phải khai báo riêng
    - path: assets/badges/staging_badge.png
      flavors:
        - staging
```

Sample gom các key vào một lớp hằng để không gõ sai chuỗi ở nhiều nơi:

```dart
// lib/config/assets.dart
abstract final class Assets {
  static const activities = 'assets/activities.json';
  static const destinations = 'assets/destinations.json';
}
```

Chuyển thể từ `compass_app/app/pubspec.yaml` và `compass_app/app/lib/config/assets.dart` (flutter/samples); phần thư mục và flavor là phần thêm để minh hoạ, sample không có.

**Kết quả:** `rootBundle.loadString(Assets.destinations)` chạy được; file trong `assets/illustrations/onboarding/` mà quên khai báo `onboarding/` sẽ ném `Unable to load asset` lúc chạy, không phải lúc build.

### 2. AssetBundle: đọc asset theo key

| Phương thức | Trả về | Ghi chú |
|---|---|---|
| `load(key)` | `Future<ByteData>` | Byte thô |
| `loadString(key, {cache = true})` | `Future<String>` | Giải mã UTF-8; từ 50 KB trở lên được giải mã bằng `compute` ở isolate khác (trừ web) |
| `loadStructuredData(key, parser)` | `Future<T>` | Đọc chuỗi rồi chạy `parser`; bản có cache giữ lại **kết quả đã parse** |

`rootBundle` là bundle toàn cục của app; trên thiết bị nó là `PlatformAssetBundle`, kế thừa `CachingAssetBundle` nên chuỗi và dữ liệu đã parse nằm trong một map **không tự xoá**. File lớn chỉ đọc một lần thì truyền `cache: false`.

Trong widget, docs khuyên dùng `DefaultAssetBundle.of(context)`, một InheritedWidget ([3.1.2 InheritedWidget](../widgets/inherited_widget.md)): cây không có nó thì trả về `rootBundle`, còn widget cha có thể thay bundle giả cho widget test ([11.1.2 Widget Testing and Golden Tests](../../session_11/testing/widget_golden_testing.md)). Vì `of` đăng ký phụ thuộc, gọi nó trong `didChangeDependencies` hoặc `build`, không trong `initState` ([3.1.1 Stateless and Stateful Widgets](../widgets/stateless_stateful.md)).

`loadString` chỉ đẩy phần **giải mã UTF-8** sang isolate khác; `jsonDecode` vẫn chạy trên UI isolate, nên JSON vài MB cần `Isolate.run` ([1.3.3 Isolates](../../session_01/async/isolates.md)).

#### Ví dụ: màn hoạt động của một điểm đến đọc activities.json từ asset

**Bài toán:** trong `compass_app`, file `assets/activities.json` nặng khoảng 2 MB (2.723 hoạt động của mọi điểm đến), đóng gói sẵn để chạy offline. `LocalDataService` của sample đọc bằng `rootBundle.loadString` rồi `jsonDecode` ngay trên UI isolate, sau đó repository lọc theo `destinationRef`. Với file cỡ này, việc parse có thể làm khựng frame trên máy yếu, và `rootBundle` dùng trực tiếp thì widget test không thay được dữ liệu.

**Luồng chạy:**

1. `didChangeDependencies` lấy bundle bằng `DefaultAssetBundle.of(context)`, để test thay được bundle giả.
2. `loadString(..., cache: false)` đọc byte; vì lớn hơn 50 KB, UTF-8 được giải mã ở isolate phụ.
3. Chuỗi JSON được đưa vào `Isolate.run`, nơi `jsonDecode`, việc lọc theo điểm đến và tạo `Activity` chạy mà không chặn UI; chỉ khoảng 20 hoạt động của điểm đến đó được gửi về.
4. Kết quả về UI isolate; kiểm tra `mounted` (màn hình có thể đã đóng) rồi `setState`.

```mermaid
sequenceDiagram
    participant W as ActivitiesListState
    participant R as LocalDataService
    participant B as AssetBundle
    participant I as Isolate.run
    W->>W: (1) DefaultAssetBundle.of(context)
    W->>R: getActivities(destinationRef)
    R->>B: (2) loadString(cache false)
    B-->>R: chuỗi JSON, UTF-8 giải mã ở isolate phụ
    R->>I: (3) jsonDecode, lọc và map sang Activity
    I-->>R: List Activity của một điểm đến
    R-->>W: (4) kiểm tra mounted rồi setState
```

```dart
// lib/data/services/local/local_data_service.dart
import 'dart:convert';
import 'dart:isolate';

import 'package:flutter/services.dart';

import '../../../config/assets.dart';

/// Rút gọn từ model freezed Activity của sample, chỉ giữ field cần hiển thị.
class Activity {
  const Activity({required this.ref, required this.name, required this.destinationRef});
  final String ref;
  final String name;
  final String destinationRef;
}

class LocalDataService {
  LocalDataService(this._bundle);
  final AssetBundle _bundle;

  Future<List<Activity>> getActivities(String destinationRef) async {
    // (2) không giữ chuỗi 2 MB trong cache của bundle sau khi parse xong
    final raw = await _bundle.loadString(Assets.activities, cache: false);
    // (3) jsonDecode và lọc chạy ở isolate khác, UI isolate vẫn vẽ frame
    return Isolate.run(() {
      final list = (jsonDecode(raw) as List<Object?>).cast<Map<String, Object?>>();
      return [
        for (final item in list)
          if (item['destinationRef'] == destinationRef)
            Activity(
              ref: item['ref']! as String,
              name: item['name']! as String,
              destinationRef: destinationRef,
            ),
      ];
    });
  }
}
```

```dart
// lib/ui/activities/widgets/activities_list.dart
import 'package:flutter/widgets.dart';

import '../../../data/services/local/local_data_service.dart';

class ActivitiesList extends StatefulWidget {
  const ActivitiesList({super.key, required this.destinationRef});
  final String destinationRef; // ví dụ 'alaska'

  @override
  State<ActivitiesList> createState() => _ActivitiesListState();
}

class _ActivitiesListState extends State<ActivitiesList> {
  List<Activity>? _activities;
  bool _started = false;

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    if (_started) return;
    _started = true;
    // (1) lấy bundle từ cây widget, không dùng rootBundle trực tiếp
    final service = LocalDataService(DefaultAssetBundle.of(context));
    service.getActivities(widget.destinationRef).then((activities) {
      if (!mounted) return; // (4)
      setState(() => _activities = activities);
    });
  }

  @override
  Widget build(BuildContext context) {
    final activities = _activities;
    if (activities == null) return const Center(child: Text('Đang tải hoạt động...'));
    return ListView.builder(
      itemCount: activities.length,
      itemBuilder: (context, index) => Text(activities[index].name),
    );
  }
}
```

Chuyển thể từ `compass_app/app/lib/data/services/local/local_data_service.dart` (flutter/samples): sample dùng `rootBundle` và parse trên UI isolate; bản trên thêm `DefaultAssetBundle`, `cache: false`, `Isolate.run` và chuyển việc lọc theo `destinationRef` (sample làm ở `ActivityRepositoryLocal`) vào isolate. Sample thật đi qua ViewModel và `Result`, được lược bỏ để tập trung vào asset.

**Kết quả:** dòng "Đang tải..." hiện ngay, không frame nào bị đứng, danh sách hoạt động của Alaska xuất hiện khi isolate xong. Widget test bọc `ActivitiesList` bằng `DefaultAssetBundle(bundle: fakeBundle, child: ...)` để dùng file JSON vài hoạt động.

### 3. Resolution-aware assets: chọn biến thể theo devicePixelRatio

Flutter đo kích thước bằng **logical pixel** (tương đương dp của Android). Số **physical pixel** trên một logical pixel là **`devicePixelRatio`** (dpr): khoảng 1,0 ở mdpi, 2,0 ở xhdpi, 3,0 ở xxhdpi.

**Resolution-aware assets**: file chính coi như dành cho dpr 1,0; biến thể cho dpr N đặt trong thư mục con `Nx` **cạnh** file chính. Chỉ cần khai báo file chính; `flutter` tool tự tìm các thư mục `Nx` và ghi vào manifest.

```text
assets/icons/map_pin.png          (24×24, dpr 1.0, file chính)
assets/icons/2.0x/map_pin.png     (48×48)
assets/icons/3.0x/map_pin.png     (72×72)
```

Lúc chạy, `AssetImage` (provider của `Image.asset`) lấy dpr từ `ImageConfiguration` (đến từ `MediaQuery`; không có `MediaQuery` thì là 1,0) và chọn biến thể:

1. Có biến thể khớp **chính xác** thì chọn nó.
2. dpr nhỏ hơn mọi biến thể: chọn biến thể nhỏ nhất.
3. dpr lớn hơn mọi biến thể: chọn biến thể lớn nhất.
4. dpr nằm giữa `lower` và `upper`: chọn `upper` nếu dpr < 2,0 (pixel to, ảnh phóng lên mờ rõ) hoặc dpr vượt điểm giữa `(lower + upper) / 2`.
5. Còn lại chọn `lower`: trên màn mật độ cao, phóng nhẹ không thấy khác mà tiết kiệm bộ nhớ.

```mermaid
flowchart TD
    A["dpr từ MediaQuery"] --> B{"(1) có biến thể khớp đúng?"}
    B -->|có| R1["chọn biến thể đó"]
    B -->|không| C{"(2) nhỏ hơn mọi biến thể?"}
    C -->|có| R2["chọn biến thể nhỏ nhất"]
    C -->|không| D{"(3) lớn hơn mọi biến thể?"}
    D -->|có| R3["chọn biến thể lớn nhất"]
    D -->|không| E{"(4) dpr nhỏ hơn 2 hoặc vượt điểm giữa?"}
    E -->|có| R4["chọn upper"]
    E -->|không| R5["(5) chọn lower"]
```

```dart
// Rút gọn từ AssetImage._findBestVariant (packages/flutter/lib/src/painting/image_resolution.dart)
AssetMetadata findBestVariant(SplayTreeMap<double, AssetMetadata> byDpr, double dpr) {
  if (byDpr.containsKey(dpr)) return byDpr[dpr]!; // (1) khớp chính xác
  final lower = byDpr.lastKeyBefore(dpr);
  final upper = byDpr.firstKeyAfter(dpr);
  if (lower == null) return byDpr[upper]!; // (2) nhỏ hơn mọi biến thể
  if (upper == null) return byDpr[lower]!; // (3) lớn hơn mọi biến thể
  if (dpr < 2.0 || dpr > (lower + upper) / 2) {
    return byDpr[upper]!; // (4) màn mật độ thấp, hoặc gần upper hơn
  }
  return byDpr[lower]!; // (5) gần lower hơn, hoặc nằm đúng điểm giữa
}
```

Với ba biến thể 1.0, 2.0, 3.0: dpr 1,5 chọn 2.0 (bước 4, mật độ thấp); dpr 2,5 chọn 2.0 (bước 5, đúng điểm giữa); dpr 2,625 chọn 3.0 (bước 4, vượt điểm giữa).

Biến thể được chọn quyết định cả **scale**: ảnh được vẽ với kích thước pixel chia cho dpr của biến thể, nên `3.0x/map_pin.png` 72×72 vẽ ra đúng 24×24 logical pixel; layout không đổi giữa các máy, chỉ độ nét đổi. `Image.asset(name, scale: 2.0)` dùng `ExactAssetImage`, bỏ qua bước chọn.

**Asset trong package.** Asset khai báo trong `pubspec.yaml` của package (ví dụ design system của công ty) được đóng gói tự động; dùng với tham số `package`, key thật là `packages/<tên package>/<đường dẫn>`.

```dart
// Ảnh trong package brand_kit, khai báo ở pubspec.yaml của brand_kit
Image.asset('icons/map_pin.png', package: 'brand_kit')
// Key thật trong manifest: packages/brand_kit/icons/map_pin.png
```

> [!NOTE]
> Android `res/drawable-xxhdpi` cùng ý tưởng nhưng chọn theo **bucket**, và Google Play có thể chỉ giao bucket hợp với máy khi dùng AAB ([Android 1.2.2 AAB](../../../../knowledge/android/docs/session_01/output_packages/aab_files.md)). Asset Flutter thì mọi biến thể đi theo app: thêm biến thể làm app nặng hơn trên mọi máy.

### 4. Font tuỳ chỉnh

Font khai báo trong `flutter: fonts:` theo **family**. Mỗi family gồm một hoặc nhiều file, mỗi file có thể kèm `weight` (bội số của 100, từ 100 đến 900) và `style: italic`. Định dạng hỗ trợ: `.ttf`, `.otf`, `.ttc`; docs ghi `.woff`/`.woff2` không được hỗ trợ trên desktop.

Engine chọn file trong family có `weight`/`style` gần nhất với `TextStyle`. Flutter **không đoán weight từ tên file**: `OpenSans-Bold.ttf` không khai báo `weight: 700` thì bị coi là 400, và `weight` khai báo chỉ ảnh hưởng việc chọn file, không đổi nét chữ. Không có file đậm hoặc nghiêng phù hợp, engine **giả lập** (synthesize) bằng cách làm dày hoặc nghiêng nét, khác hẳn font thiết kế thật.

**Variable font** (font biến thiên) chứa nhiều trục (axis) như độ đậm `wght`, độ rộng `wdth` trong **một** file. Từ Flutter 3.41, `FontWeight` nhận giá trị tuỳ ý từ 1 đến 1000 (`FontWeight(650)`) và engine tự đặt trục `wght` khi font là variable font. Trục khác (hoặc `wght` trên bản cũ hơn 3.41) đặt bằng `TextStyle.fontVariations`, ví dụ `FontVariation.width(90)`.

**Font trong package**: `TextStyle(fontFamily: 'OpenSans', package: 'brand_kit')`, tương đương family `packages/brand_kit/OpenSans`. Font mặc định cho cả app đặt qua `ThemeData`, thuộc [3.2.1 Material 3 and Cupertino Styling](material_cupertino_styling.md).

**`google_fonts`** mặc định **tải font qua HTTP lúc chạy** và cache trên đĩa: lần mở đầu cần mạng, chữ hiện bằng font dự phòng rồi đổi khi tải xong. Cho production, đặt file font (giữ tên gốc, ví dụ `Lato-Bold.ttf`) vào thư mục asset đã khai báo, vì package **ưu tiên file trong asset**; `GoogleFonts.config.allowRuntimeFetching = false` lộ ra font còn thiếu file; giấy phép (`OFL.txt`) đăng ký vào `LicenseRegistry`.

Font icon (`uses-material-design: true` đóng gói MaterialIcons) được **tree-shake** khi build release, chỉ giữ glyph dùng qua `IconData` hằng; `IconData` tạo từ giá trị động làm build release báo lỗi, trừ khi dùng `--no-tree-shake-icons`.

#### Ví dụ: đóng gói font của compass_app nhiều weight và dạng variable

**Bài toán:** `compass_app` dùng Open Sans cho tên châu lục và Rubik cho tiêu đề thẻ điểm đến, cả hai lấy qua `google_fonts` lúc chạy (`GoogleFonts.openSans(...)`, `GoogleFonts.rubik(...)`). Để chạy offline ngay lần mở đầu, ta đóng gói chúng thành asset: Open Sans bốn file tĩnh cho nội dung, Rubik bản variable cho tiêu đề thẻ với độ đậm 650, mức không có ở file tĩnh nào (sample dùng `FontWeight.w800`; 650 chọn để minh hoạ variable font). Đây là khai báo, không có luồng.

```yaml
# pubspec.yaml
flutter:
  fonts:
    - family: OpenSans
      fonts:
        - asset: assets/fonts/OpenSans-Regular.ttf
        - asset: assets/fonts/OpenSans-Medium.ttf
          weight: 500
        - asset: assets/fonts/OpenSans-Bold.ttf
          weight: 700
        - asset: assets/fonts/OpenSans-Italic.ttf
          style: italic
    - family: RubikVariable
      fonts:
        - asset: assets/fonts/Rubik-VariableFont_wght.ttf
```

```dart
// lib/ui/core/themes/text_styles.dart
import 'package:flutter/widgets.dart';

abstract final class AppTextStyles {
  static const body = TextStyle(fontFamily: 'OpenSans', fontSize: 16);
  static const bodyStrong = TextStyle(
    fontFamily: 'OpenSans',
    fontSize: 16,
    fontWeight: FontWeight.w700, // chọn file khai báo weight: 700
  );
  static const cardTitle = TextStyle(
    fontFamily: 'RubikVariable',
    fontSize: 15,
    letterSpacing: 1,
    // Flutter 3.41+: đặt trục wght của variable font.
    // Bản cũ hơn: fontVariations: [FontVariation.weight(650)]
    fontWeight: FontWeight(650),
  );
}
```

Chuyển thể từ `compass_app/app/lib/ui/results/widgets/result_card.dart` và `compass_app/app/lib/ui/search_form/widgets/search_form_continent.dart` (flutter/samples): sample dùng `google_fonts` tải lúc chạy; khai báo font thành asset, Open Sans cho nội dung và độ đậm 650 là phần viết thêm.

**Kết quả:** chữ đậm dùng đúng file Bold (xoá dòng `weight: 700` thì thành Regular làm dày giả); tiêu đề thẻ có độ đậm 650.

### 5. Image và ImageProvider: ảnh đến từ đâu

`Image` là một `StatefulWidget` không tự biết tải ảnh: nó nhận một **`ImageProvider`** và lắng nghe kết quả. Các constructor tiện lợi chỉ là cách tạo provider:

| Constructor | Provider bên trong | Cache key (quyết định "cùng một ảnh") |
|---|---|---|
| `Image.asset(name)` | `AssetImage` (`ExactAssetImage` khi truyền `scale`) | `AssetBundleImageKey`: bundle, tên **biến thể đã chọn**, scale |
| `Image.network(url)` | `NetworkImage` | chính provider: `url`, `scale`, `headers` |
| `Image.file(file)` | `FileImage` | **đường dẫn** file và `scale` |
| `Image.memory(bytes)` | `MemoryImage` | **danh tính** của `Uint8List` (cùng object, không phải cùng nội dung) và `scale` |
| bất kỳ, có `cacheWidth`/`cacheHeight` | `ResizeImage` bọc provider trên | key của provider gốc cộng kích thước giải mã |

Mỗi provider cài đặt hai việc: **`obtainKey(configuration)`** tính ra key (so sánh bằng `==`, là định danh trong `ImageCache`) từ dpr, bundle, locale...; **`loadImage(key, decode)`** lấy byte nén rồi gọi `decode` để engine giải mã, trả về một `ImageStreamCompleter`.

Bảng này giải thích nhiều lỗi thực tế: `Image.file` giữ ảnh cũ sau khi ghi đè cùng đường dẫn, `Image.memory` giải mã lại mỗi lần `build` nếu `bytes` được tạo mới. `Image.network` dùng `HttpClient` của `dart:io` (mobile/desktop) và **không có cache trên đĩa**.

### 6. Luồng tải một ảnh: resolve, ImageCache, giải mã, ImageStream

Luồng chung cho mọi provider, đọc từ `widgets/image.dart` và `painting/image_provider.dart`:

1. `_ImageState.didChangeDependencies` bọc provider trong `ScrollAwareImageProvider` và dựng `ImageConfiguration` bằng `createLocalImageConfiguration(context)` (bundle, dpr, locale, text direction, platform). Việc đọc này đăng ký phụ thuộc, nên khi dpr đổi ảnh được resolve lại.
2. `provider.resolve(configuration)` trả về ngay một `ImageStream` rỗng rồi gọi `obtainKey`; key có thể có đồng bộ (`SynchronousFuture`) hoặc sau một nhịp async.
3. Danh sách đang cuộn quá nhanh (`Scrollable.recommendDeferredLoadingForContext`) thì việc tải **hoãn sang frame sau**.
4. `imageCache.putIfAbsent(key, loader)`: key đang tải dở, đang hiển thị hoặc còn trong cache thì trả về **completer có sẵn**.
5. Không có thì `provider.loadImage(key, decode)` lấy byte nén (bundle, HTTP GET, file).
6. `decode` gọi xuống engine; engine giải mã ngoài UI isolate, ở kích thước đích nếu có `getTargetSize` (do `ResizeImage` cung cấp), trả về `ui.Image`.
7. Completer phát `ImageInfo` tới mọi listener, mỗi listener nhận một bản clone. Listener của `ImageCache` ghi `sizeBytes = width × height × 4` và chuyển ảnh từ pending sang keepAlive.
8. `_ImageState` gọi `setState`; `build` trả về `RawImage`, ảnh được vẽ ở frame kế tiếp.
9. `Image` bị dispose thì gỡ listener: ảnh hết "live" nhưng bitmap còn trong keepAlive tới khi bị đẩy ra theo LRU.

```mermaid
sequenceDiagram
    participant S as _ImageState
    participant P as ImageProvider
    participant C as ImageCache
    participant L as Nguồn byte
    participant E as Engine codec
    S->>P: (1) resolve(ImageConfiguration)
    P->>P: (2) obtainKey trả về key
    P->>P: (3) ScrollAware hoãn nếu cuộn nhanh
    P->>C: (4) putIfAbsent(key, loader)
    C-->>S: có sẵn thì trả completer cũ
    C->>L: (5) loadImage đọc byte nén
    L->>E: (6) giải mã ở kích thước đích
    E-->>C: (7) ImageInfo, ghi sizeBytes
    C-->>S: (8) listener nhận ảnh rồi setState
    S->>C: (9) dispose gỡ listener, ảnh vào keepAlive
```

#### Ví dụ: đọc tỉ lệ thật của ảnh bìa mà không tải hai lần

**Bài toán:** màn chi tiết bài viết hiển thị ảnh bìa từ CDN theo tỉ lệ thật; cần biết kích thước ảnh để dựng khung mà không tải hai lần.

**Luồng chạy:** widget tự resolve cùng provider mà `Image` bên trong dùng; cùng key nên `ImageCache` trả về cùng một completer.

1. `didChangeDependencies` dựng `ImageConfiguration` từ context.
2. `provider.resolve(configuration)` trả về `ImageStream`.
3. Key của stream mới khác stream cũ thì chuyển listener sang stream mới.
4. Listener nhận `ImageInfo`, đọc `width`/`height` để tính tỉ lệ.
5. Listener **dispose** `ImageInfo` (bản clone dành riêng cho nó), rồi `setState`.

```mermaid
sequenceDiagram
    participant W as _CoverImageState
    participant P as NetworkImage
    participant C as ImageCache
    participant I as Image widget
    W->>P: (1)(2) resolve(configuration)
    P->>C: putIfAbsent(key) - miss, bắt đầu tải
    W->>W: (3) addListener vào stream
    I->>P: resolve cùng key
    P->>C: putIfAbsent(key) - pending, dùng chung completer
    C-->>W: (4) ImageInfo, đọc width và height
    W->>W: (5) dispose ImageInfo rồi setState tỉ lệ
    C-->>I: cùng bitmap, vẽ trong khung đúng tỉ lệ
```

```dart
// lib/article/cover_image.dart
import 'package:flutter/widgets.dart';

class CoverImage extends StatefulWidget {
  const CoverImage({super.key, required this.url});
  final String url;

  @override
  State<CoverImage> createState() => _CoverImageState();
}

class _CoverImageState extends State<CoverImage> {
  ImageStream? _stream;
  double? _aspectRatio;
  late final ImageStreamListener _listener = ImageStreamListener(_onImage);

  ImageProvider get _provider => NetworkImage(widget.url);

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    _resolve();
  }

  @override
  void didUpdateWidget(CoverImage oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (widget.url != oldWidget.url) _resolve();
  }

  void _resolve() {
    final configuration = createLocalImageConfiguration(context); // (1)
    final newStream = _provider.resolve(configuration); // (2)
    if (newStream.key == _stream?.key) return; // (3) cùng ảnh, giữ listener cũ
    _stream?.removeListener(_listener);
    _stream = newStream..addListener(_listener);
  }

  void _onImage(ImageInfo info, bool synchronousCall) {
    final ratio = info.image.width / info.image.height; // (4)
    info.dispose(); // (5) bản clone của listener, không dispose là rò bộ nhớ
    if (!mounted) return;
    setState(() => _aspectRatio = ratio);
  }

  @override
  void dispose() {
    _stream?.removeListener(_listener);
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return AspectRatio(
      aspectRatio: _aspectRatio ?? 16 / 9, // khung tạm trong lúc chờ
      child: Image(image: _provider, fit: BoxFit.cover),
    );
  }
}
```

**Kết quả:** tab Network của DevTools chỉ có **một** request; khung 16:9 tạm đổi sang tỉ lệ thật ngay khi ảnh có.

### 7. ImageCache: pending, live và keepAlive

`ImageCache` là instance dùng chung, giữ bởi `PaintingBinding.instance.imageCache`, theo dõi ảnh theo ba nhóm: **pending** (đang tải hoặc giải mã), **live** (completer còn ít nhất một listener, tức đang có widget dùng) và **keepAlive** (đã giải mã, nằm trong danh sách LRU, Least Recently Used).

Giới hạn mặc định **1000 ảnh** và **100 MiB** chỉ áp dụng cho keepAlive; ảnh **live không bị đẩy ra** dù tổng vượt giới hạn.

1. `putIfAbsent` không thấy key: ảnh ở pending.
2. Giải mã xong: vào keepAlive, đồng thời live nếu có widget đang nghe; ảnh lớn hơn `maximumSizeBytes` thì chỉ live.
3. Listener cuối bị gỡ: hết live, còn trong keepAlive (ảnh chỉ live thì bị giải phóng).
4. Resolve lại cùng key: lấy từ keepAlive, không giải mã lại.
5. LRU vượt giới hạn, `evict`/`clear`, hoặc memory pressure (`PaintingBinding.handleMemoryPressure` gọi `imageCache.clear()`): rời keepAlive; đang hiển thị thì chỉ còn live.

```mermaid
stateDiagram-v2
    state "Pending" as Pending
    state "Live & keepAlive" as LiveKeep
    state "Chỉ keepAlive" as KeepOnly
    state "Chỉ live" as LiveOnly
    [*] --> Pending: (1) putIfAbsent miss
    Pending --> LiveKeep: (2) Giải mã xong,<br/>vừa giới hạn
    Pending --> LiveOnly: (2) Ảnh lớn hơn<br/>maximumSizeBytes
    LiveKeep --> KeepOnly: (3) Gỡ listener cuối
    KeepOnly --> LiveKeep: (4) Resolve lại cùng key
    LiveKeep --> LiveOnly: (5) Bị đẩy khỏi LRU<br/>khi đang hiển thị
    KeepOnly --> [*]: (5) LRU, evict hoặc<br/>memory pressure
    LiveOnly --> [*]: (3) Gỡ listener cuối<br/>→ giải phóng bitmap
```

```dart
// lib/main.dart — chỉnh giới hạn trước runApp (chỉ khi đã đo và có lý do)
import 'package:flutter/widgets.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  PaintingBinding.instance.imageCache.maximumSizeBytes = 60 << 20; // 60 MiB cho máy RAM thấp
  runApp(const MainApp());
}

// Xoá một ảnh cụ thể khỏi cache (ví dụ ảnh đại diện vừa đổi):
// await NetworkImage(avatarUrl).evict();
```

Giới hạn cache **không** bảo vệ bạn khỏi OOM: 20 ảnh live, mỗi ảnh 46 MiB, vẫn là 920 MiB. Thứ bảo vệ bạn là kích thước giải mã.

### 8. Bộ nhớ giải mã: cacheWidth, cacheHeight và ResizeImage

Bitmap đã giải mã dùng RGBA, **4 byte mỗi pixel** (`ImageInfo.sizeBytes = width × height × 4`). Ảnh chụp 4000×3000:

```text
4000 × 3000 = 12.000.000 pixel
12.000.000 × 4 byte = 48.000.000 byte ≈ 45,8 MiB
```

File JPEG của nó có thể chỉ 1,5 MB. Bitmap nằm ở phía engine (native), **ngoài Dart heap**, nên Dart heap trong DevTools trông bình thường trong khi RAM của process tăng vọt và hệ điều hành kill app (low memory killer trên Android, jetsam trên iOS).

**`cacheWidth`/`cacheHeight`** bảo engine **giải mã ở kích thước nhỏ hơn**: constructor bọc provider bằng `ResizeImage`, và `ResizeImage` truyền `getTargetSize` xuống engine ở bước (6) của mục 6. Các quy tắc:

- **Cơ chế**: engine giải mã theo **physical pixel**; ô 180 logical pixel trên máy dpr 3 cần 540 px, giải mã 180 px thì ảnh mờ. Mặc định (để tương thích ngược) `cacheWidth` là physical pixel, nên phải tự nhân dpr.
- **Cách nên dùng từ Flutter 3.50**: thêm `useLogicalCacheSize: true` (trên `ResizeImage` là `useLogicalSize`) và truyền kích thước logical của ô; `ResizeImage.obtainKey` tự nhân dpr của `ImageConfiguration` rồi làm tròn lên.
- Chỉ đặt **một** chiều thì chiều kia theo tỉ lệ gốc. Đặt cả hai với chính sách mặc định `ResizeImagePolicy.exact` thì ảnh bị **kéo méo**; `ResizeImagePolicy.fit` giữ tỉ lệ. Mặc định **không phóng to** (`allowUpscaling: false`).
- Kích thước giải mã thuộc **cache key**: cùng URL ở hai `cacheWidth` là hai bitmap, với `Image.network` là hai lần tải.
- Trên web, `Image.network` bỏ qua `cacheWidth`/`cacheHeight` vì trình duyệt tự giải mã.

Dùng `ResizeImage` trực tiếp khi cần `policy` hoặc truyền provider vào `DecorationImage`.

> [!WARNING]
> Với `BoxFit.cover`, ảnh phải phủ kín ô theo **cả hai** chiều. Ô vuông 540×540 px chứa ảnh ngang 4:3 mà chỉ đặt `cacheWidth: 540` thì ảnh giải mã còn 540×405, bị phóng lên để phủ chiều cao và trông mờ. Khi ảnh và ô khác tỉ lệ, giới hạn theo **chiều ngắn** của ảnh, hoặc xin CDN cắt sẵn đúng tỉ lệ ô.

`debugInvertOversizedImages = true` (chỉ có tác dụng khi bật assert) đảo màu và lật ngang ảnh giải mã to hơn mức cần vẽ từ 128 KB trở lên, kèm log gợi ý `cacheWidth`; nút **Highlight Oversized Images** của DevTools bật đúng cờ này ([2.2.2 DevTools and Debugging](../../session_02/tooling/devtools_debugging.md)).

#### Ví dụ: ảnh đại diện 40 dp từ ảnh gốc 1024 px

**Bài toán:** danh sách bình luận hiển thị ảnh đại diện tròn 40×40 dp; API trả ảnh vuông 1024×1024. Không giới hạn: 1024 × 1024 × 4 = 4 MiB mỗi ảnh. Giới hạn trên máy dpr 3: 120 × 120 × 4 ≈ 56 KiB, nhỏ hơn khoảng 73 lần. Đây là một lời gọi constructor, không có luồng nhiều bước.

```dart
// lib/comments/comment_avatar.dart
import 'package:flutter/widgets.dart';

class CommentAvatar extends StatelessWidget {
  const CommentAvatar({super.key, required this.url});
  final String url;
  static const double size = 40;

  @override
  Widget build(BuildContext context) {
    return ClipOval(
      child: Image.network(
        url,
        width: size,
        height: size,
        fit: BoxFit.cover,
        cacheWidth: size.ceil(), // ảnh vuông nên một chiều là đủ
        // Flutter 3.50+: 40 được hiểu là logical pixel, framework nhân dpr (120 px trên máy dpr 3).
        // Bản cũ hơn: bỏ dòng dưới và truyền (size * MediaQuery.devicePixelRatioOf(context)).ceil().
        useLogicalCacheSize: true,
      ),
    );
  }
}
```

**Kết quả:** Highlight Oversized Images không còn đảo màu ảnh đại diện; RAM của process thấp hơn rõ khi cuộn danh sách dài.

### 9. Trạng thái tải, lỗi và tải trước

| Builder | Có ở | Dùng cho |
|---|---|---|
| `loadingBuilder(context, child, ImageChunkEvent? progress)` | `Image.network` và constructor mặc định `Image(...)` | Tiến độ tải theo byte; `progress == null` nghĩa là xong |
| `frameBuilder(context, child, int? frame, bool wasSynchronouslyLoaded)` | mọi constructor | Placeholder, hiệu ứng hiện dần; `frame == null` là chưa có frame nào |
| `errorBuilder(context, error, stackTrace)` | mọi constructor | Widget thay thế khi tải hoặc giải mã lỗi; có nó thì lỗi không bị báo lên `FlutterError` như lỗi chưa xử lý |

`wasSynchronouslyLoaded` là `true` khi ảnh trúng cache ngay lúc resolve: khi đó đừng chạy hiệu ứng hiện dần, kẻo ảnh "nháy". `gaplessPlayback: true` giữ ảnh cũ trong lúc provider mới đang tải. Khi hiện tiến độ tải với `loadingBuilder`, luôn kiểm tra `expectedTotalBytes != null` vì server không phải lúc nào cũng gửi header `Content-Length`:

```dart
Image.network(
  photoUrl,
  loadingBuilder: (context, child, progress) {
    if (progress == null) return child; // Đã tải xong
    final total = progress.expectedTotalBytes;
    final ratio = total != null ? progress.cumulativeBytesLoaded / total : null;
    return Center(child: Text(ratio != null ? '${(ratio * 100).round()}%' : 'Đang tải...'));
  },
)
```

**`precacheImage(provider, context)`** resolve provider với cấu hình của context, trả về `Future` hoàn thành khi ảnh đã giải mã (hoặc lỗi), giữ listener tới hết frame rồi gỡ, nên ảnh nằm lại trong keepAlive. Widget hiển thị sau đó phải dùng **cùng key** (cùng provider, URL/tên, `cacheWidth`).

#### Ví dụ: onboarding lướt sang trang sau không bị trống ảnh

**Bài toán:** app du lịch có màn onboarding ba trang (chọn điểm đến, chọn hoạt động, chia sẻ lịch trình), mỗi trang một ảnh minh hoạ lớn trong asset. Lướt sang trang mới, ảnh hiện trễ một nhịp sau chữ.

**Luồng chạy:**

1. `didChangeDependencies` gọi `precacheImage(AssetImage(path), context)` cho từng ảnh.
2. Mỗi lần gọi đi qua `resolve` → `putIfAbsent` → giải mã như mục 6.
3. Hết frame, `precacheImage` gỡ listener; ảnh nằm trong keepAlive.
4. Khi trang được dựng, `Image.asset(path)` resolve **cùng key** (cùng tên, cùng dpr nên cùng biến thể), cache trả ảnh có sẵn, `wasSynchronouslyLoaded` là `true`, ảnh vẽ ngay trong frame đầu của trang.

```mermaid
sequenceDiagram
    participant O as OnboardingFlowState
    participant C as ImageCache
    participant E as Engine codec
    participant I as Image.asset trang 2
    O->>C: (1)(2) precacheImage, putIfAbsent miss
    C->>E: giải mã ảnh trang 2
    E-->>C: ảnh đã giải mã
    O->>C: (3) hết frame, gỡ listener, ảnh vào keepAlive
    I->>C: (4) putIfAbsent cùng key - hit
    C-->>I: ảnh có ngay, vẽ trong frame đầu
```

```dart
// lib/onboarding/onboarding_flow.dart
import 'package:flutter/widgets.dart';

class OnboardingFlow extends StatefulWidget {
  const OnboardingFlow({super.key});

  @override
  State<OnboardingFlow> createState() => _OnboardingFlowState();
}

class _OnboardingFlowState extends State<OnboardingFlow> {
  static const _illustrations = [
    'assets/onboarding/pick_destination.png',
    'assets/onboarding/choose_activities.png',
    'assets/onboarding/share_itinerary.png',
  ];

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    for (final path in _illustrations) {
      // (1)(2) cùng provider và cấu hình mà Image.asset bên dưới sẽ dùng
      precacheImage(AssetImage(path), context); // (3) tự gỡ listener sau frame
    }
  }

  @override
  Widget build(BuildContext context) {
    return PageView(
      children: [
        for (final path in _illustrations)
          Image.asset(path, fit: BoxFit.contain), // (4) cùng key nên trúng cache
      ],
    );
  }
}
```

**Kết quả:** lướt sang trang 2 và 3, ảnh xuất hiện cùng lúc với chữ. Đổi lại ba ảnh chiếm RAM từ đầu; danh sách dài thì chỉ tải trước trang kế tiếp.

### 10. SVG và đồ hoạ vector

`Image` chỉ giải mã ảnh raster (PNG, JPEG, WebP, GIF, BMP, và định dạng khác tuỳ nền tảng); framework **không** hiển thị SVG. Ba lựa chọn cho vector:

- **Font icon** (`Icon` với MaterialIcons hoặc font icon riêng): nhẹ nhất cho icon một màu, đổi màu theo `IconTheme`.
- **`flutter_svg`**: `SvgPicture.asset`, `SvgPicture.network`, đổi màu bằng `colorFilter`; parse SVG lúc chạy, CSS chưa được hỗ trợ đầy đủ.
- **Biên dịch trước bằng asset transformer**: `vector_graphics_compiler` chuyển SVG sang định dạng nhị phân lúc build, hiển thị bằng `VectorGraphic` (package `vector_graphics`), không parse XML lúc chạy.

#### Ví dụ: logo SVG của compass_app, parse lúc chạy và biên dịch lúc build

**Bài toán:** màn đăng nhập của `compass_app` vẽ `assets/logo.svg` đè lên các thẻ ảnh điểm đến. Sample dùng `flutter_svg`, nên mỗi lần mở app file XML được parse trên thiết bị. Sample `asset_transformation` cho thấy cách chuyển việc đó sang lúc build. Đây là cấu hình và một widget, không có luồng nhiều bước.

```dart
// Cách của compass_app (lib/ui/auth/login/widgets/tilted_cards.dart): parse SVG lúc chạy
Center(child: SvgPicture.asset('assets/logo.svg'))
```

```yaml
# pubspec.yaml — biên dịch SVG lúc build (asset transformer, từ Flutter 3.22)
flutter:
  assets:
    - path: assets/logo.svg
      transformers:
        - package: vector_graphics_compiler   # thêm vào dev_dependencies
```

```dart
// lib/ui/core/ui/compass_logo.dart
import 'package:flutter/widgets.dart';
import 'package:vector_graphics/vector_graphics.dart';

class CompassLogo extends StatelessWidget {
  const CompassLogo({super.key});

  @override
  Widget build(BuildContext context) {
    // Byte trong bundle đã là định dạng nhị phân của vector_graphics, không còn là XML
    return const VectorGraphic(
      loader: AssetBytesLoader('assets/logo.svg'),
      width: 160,
      semanticsLabel: 'Compass',
    );
  }
}
```

Chuyển thể từ `compass_app/app/lib/ui/auth/login/widgets/tilted_cards.dart` và `asset_transformation/pubspec.yaml`, `asset_transformation/lib/main.dart` (flutter/samples). Sample `asset_transformation` còn có một transformer tự viết, `grayscale_transformer`: một chương trình Dart nhận `--input` (file gốc) và `--output` (nơi `flutter` tool chờ kết quả), đổi `colorful.jpg` sang ảnh xám; trả mã thoát khác 0 thì build thất bại và nội dung stderr được hiện ra.

**Kết quả:** logo hiển thị như cũ nhưng không còn bước parse XML lúc chạy. Một khi asset đã khai báo transformer, mọi chỗ đọc nó nhận byte đã biến đổi, nên `SvgPicture.asset` cũ cho file này phải đổi sang `VectorGraphic`.

Vector không thay được ảnh chụp, và SVG quá nhiều path (bản đồ, minh hoạ chi tiết) có thể vẽ chậm hơn một PNG đã thu nhỏ đúng cỡ.

## Deep Dive: AssetManifest.bin và đường đi đồng bộ của AssetImage

Phần này đọc từ `services/asset_manifest.dart`, `services/asset_bundle.dart` và `painting/image_resolution.dart`.

**Định dạng manifest.** `AssetManifest.bin` là một map mã hoá bằng `StandardMessageCodec` (codec nhị phân của platform channel), từ key asset chính sang danh sách biến thể `{asset, dpr}`. Trên web, cùng dữ liệu đó được bọc base64 trong JSON (`AssetManifest.bin.json`). `AssetManifest.loadFromAssetBundle(bundle)` nạp file hợp với nền tảng; `listAssets()` trả về mọi key chính, `getAssetVariants(key)` trả về danh sách `AssetMetadata` (`key`, `targetDevicePixelRatio`, `main`). Việc ép kiểu được làm **lười** theo từng key, để manifest lớn không làm chậm lần tải asset đầu.

Trước Flutter 3.10, framework đọc `AssetManifest.json` (không được document) và nhiều app tự đọc nó để liệt kê asset. Từ 3.10 framework chuyển sang file nhị phân và API `AssetManifest`; `AssetManifest.json` bị deprecate và **không còn được sinh ra từ Flutter 3.38**. Code tự `loadString('AssetManifest.json')` sẽ lỗi; thay bằng:

```dart
// Liệt kê mọi sticker đã khai báo trong thư mục assets/stickers/
final manifest = await AssetManifest.loadFromAssetBundle(rootBundle);
final stickers = manifest
    .listAssets()
    .where((key) => key.startsWith('assets/stickers/'))
    .toList();
```

**Vì sao ảnh asset có thể hiện ngay trong frame đầu.** `CachingAssetBundle.loadStructuredBinaryData` cache manifest đã parse và từ lần thứ hai trả về `SynchronousFuture`, nên callback `then` trong `AssetImage.obtainKey` chạy **đồng bộ** và `obtainKey` cũng trả về `SynchronousFuture`. Comment trong source giải thích: với Future thường, `then` chỉ chạy ở microtask sau khi frame hiện tại xong, nên hiện ảnh luôn tốn ít nhất một frame. Khi ảnh còn trong `ImageCache`, cả chuỗi resolve chạy đồng bộ và listener nhận `synchronousCall: true`, chính là `wasSynchronouslyLoaded` của `frameBuilder`.

## Ví dụ thực tế

### Lưới ảnh Unsplash từ mạng bị giật và bị kill trên máy RAM thấp

**Bài toán:** app tìm ảnh như `desktop_photo_search` gọi Unsplash API; mỗi `Photo` trả về có `width`/`height` gốc (thường 3000 đến 6000 px) và bộ URL `urls.raw`, `full`, `regular`, `small`, `thumb`, trong đó `full` là ảnh ở kích thước tối đa. Sample hiển thị kết quả dạng cây và một ảnh `urls.small` trong `PhotoDetails`; ở đây ta mở rộng thành màn kết quả dạng lưới 2 cột trên điện thoại, nhiều cột hơn trên tablet hay cửa sổ desktop. Code ban đầu:

```dart
// ❌ lib/src/widgets/photo_grid.dart (bản lỗi)
GridView.count(
  crossAxisCount: 2,
  children: [
    for (final photo in photos) // dựng toàn bộ ô ngay từ đầu
      Image.network(photo.urls.full, fit: BoxFit.cover), // giải mã đủ 4000×3000
  ],
)
```

Triệu chứng trên máy Android RAM 3 GB, dpr 2,625, rộng 411 dp: cuộn giật, sau vài lần cuộn app bị đóng mà Dart không có crash log; Highlight Oversized Images đảo màu mọi ảnh. Nguyên nhân: `children` dựng **mọi** ô ngay; mỗi ảnh giải mã 45,8 MiB, 10 ảnh live đã khoảng 458 MiB (giới hạn 100 MiB không áp dụng cho ảnh live); mỗi ô tải vài MB cho vài trăm pixel hiển thị.

**Cách sửa, theo thứ tự tác động:**

1. `GridView.builder` chỉ dựng ô trong viewport và vùng cache.
2. Mỗi ô đo chiều rộng bằng `LayoutBuilder` ([3.1.3 Responsive and Adaptive Layout](../widgets/responsive_adaptive_layout.md)) và tự nhân dpr, vì URL ảnh cần số pixel thật.
3. Làm tròn lên theo bậc 128 px để các cỡ ô gần nhau dùng chung cache key khi xoay màn hay đổi cỡ cửa sổ.
4. Dựng URL từ `urls.raw` với `w`, `h`, `fit=crop`: Unsplash (qua Imgix) trả ảnh thu nhỏ **và cắt vuông** đúng cỡ đó, bớt băng thông, bớt thời gian giải mã, tránh lỗi mờ của `BoxFit.cover`.
5. Đặt `cacheWidth` bằng cùng số physical pixel (không bật `useLogicalCacheSize` vì số đã nhân dpr), để vẫn an toàn nếu URL trả về ảnh lớn hơn yêu cầu.
6. Cuộn rất nhanh thì `ScrollAwareImageProvider` có sẵn trong `Image` hoãn việc tải.
7. `frameBuilder` hiện dần ảnh, bỏ hiệu ứng nếu ảnh có sẵn trong cache.
8. `errorBuilder` hiện ô thay thế.

```mermaid
flowchart TD
    A["(1) GridView.builder dựng ô gần viewport"] --> B["(2) LayoutBuilder đo rộng, nhân dpr"]
    B --> C["(3) làm tròn lên bậc 128 px"]
    C --> D["(4) urls.raw thêm w, h, fit=crop"]
    D --> E["(5) Image.network với cacheWidth"]
    E --> F{"(6) đang cuộn rất nhanh?"}
    F -->|có| G["hoãn sang frame sau"]
    G --> F
    F -->|không| H{"tải và giải mã thành công?"}
    H -->|có| I["(7) frameBuilder hiện dần ảnh"]
    H -->|không| J["(8) errorBuilder hiện ô thay thế"]
```

```dart
// lib/src/unsplash/photo.dart
/// Rút gọn từ model built_value Photo và Urls của desktop_photo_search.
class Urls {
  const Urls({required this.raw, required this.full, required this.small});
  final String raw; // URL gốc kèm tham số ixid, dùng để tự thêm tham số
  final String full; // ảnh ở kích thước tối đa
  final String small; // rộng 400 px
}

class Photo {
  const Photo({
    required this.id,
    required this.width,
    required this.height,
    required this.urls,
    required this.userName,
  });
  final String id;
  final int width; // kích thước gốc, thường vài nghìn pixel
  final int height;
  final Urls urls;
  final String userName;
}
```

```dart
// lib/src/unsplash/thumbnail_url.dart
/// Unsplash phục vụ ảnh qua Imgix: thêm w, h, fit vào urls.raw để nhận ảnh đã
/// thu nhỏ và cắt sẵn. Docs của Unsplash yêu cầu giữ tham số ixid có sẵn.
String squareThumbnailUrl(String rawUrl, int sizePx) {
  final uri = Uri.parse(rawUrl);
  return uri.replace(queryParameters: {
    ...uri.queryParameters, // giữ ixid
    'w': '$sizePx',
    'h': '$sizePx',
    'fit': 'crop',
  }).toString();
}
```

```dart
// lib/src/widgets/photo_grid.dart
import 'package:flutter/widgets.dart';

import '../unsplash/photo.dart';
import 'photo_thumbnail.dart';

class PhotoGrid extends StatelessWidget {
  const PhotoGrid({super.key, required this.photos});
  final List<Photo> photos;

  @override
  Widget build(BuildContext context) {
    // (1) chỉ dựng ô nằm trong viewport và vùng cache
    return GridView.builder(
      padding: const EdgeInsets.all(12),
      gridDelegate: const SliverGridDelegateWithMaxCrossAxisExtent(
        maxCrossAxisExtent: 220, // 2 cột trên điện thoại, nhiều hơn trên màn rộng
        mainAxisSpacing: 12,
        crossAxisSpacing: 12,
        childAspectRatio: 0.72,
      ),
      itemCount: photos.length,
      itemBuilder: (context, index) => PhotoTile(photo: photos[index]),
    );
  }
}

class PhotoTile extends StatelessWidget {
  const PhotoTile({super.key, required this.photo});
  final Photo photo;

  @override
  Widget build(BuildContext context) {
    final author = photo.userName;
    return Column(
      crossAxisAlignment: CrossAxisAlignment.stretch,
      children: [
        AspectRatio(aspectRatio: 1, child: PhotoThumbnail(rawUrl: photo.urls.raw)),
        const SizedBox(height: 8),
        // Ghi công tác giả theo quy định của Unsplash, như sample
        Text('Photo by $author', maxLines: 2, overflow: TextOverflow.ellipsis),
      ],
    );
  }
}
```

```dart
// lib/src/widgets/photo_thumbnail.dart
import 'package:flutter/widgets.dart';

import '../unsplash/thumbnail_url.dart';

class PhotoThumbnail extends StatelessWidget {
  const PhotoThumbnail({super.key, required this.rawUrl});
  final String rawUrl;

  static const int _bucketPx = 128;
  static const Color _placeholderColor = Color(0xFFEFEFEF);

  @override
  Widget build(BuildContext context) {
    return LayoutBuilder(
      builder: (context, constraints) {
        final dpr = MediaQuery.devicePixelRatioOf(context);
        final physicalWidth = constraints.maxWidth * dpr; // (2)
        final sizePx = (physicalWidth / _bucketPx).ceil() * _bucketPx; // (3)

        return ColoredBox(
          color: _placeholderColor,
          child: Image.network(
            squareThumbnailUrl(rawUrl, sizePx), // (4)
            cacheWidth: sizePx, // (5) physical pixel; ảnh đã vuông nên một chiều là đủ
            fit: BoxFit.cover,
            // (6) ScrollAwareImageProvider được Image tự áp dụng, không cần code
            frameBuilder: (context, child, frame, wasSynchronouslyLoaded) {
              if (wasSynchronouslyLoaded) return child; // (7) có sẵn trong cache
              return AnimatedOpacity(
                opacity: frame == null ? 0 : 1,
                duration: const Duration(milliseconds: 200),
                curve: Curves.easeOut,
                child: child,
              );
            },
            errorBuilder: (context, error, stackTrace) {
              return const Center(child: Text('Không tải được ảnh')); // (8)
            },
          ),
        );
      },
    );
  }
}
```

Chuyển thể từ `desktop_photo_search/material/lib/src/unsplash/photo.dart`, `urls.dart` và `widgets/photo_details.dart` (flutter/samples): model và URL ảnh lấy từ sample, lưới thumbnail là phần mở rộng; cách thêm `w`, `h`, `fit` vào `urls.raw` theo mục "Dynamically resizable images" trong docs Unsplash API. `AnimatedOpacity` chỉ dùng để làm mờ dần; animation học ở [9.1.2 Implicit and Explicit Animated Widgets](../../session_09/animations/animated_widgets.md).

**Kết quả:** máy rộng 411 dp, dpr 2,625: lưới 2 cột, ô rộng (411 − 24 − 12) / 2 = 187,5 dp, tức 492 pixel thật, làm tròn lên 512. Mỗi ảnh giải mã 512 × 512 × 4 = 1 MiB thay vì 45,8 MiB, ảnh tải về chỉ vài chục KB. Cuộn mượt, quay lại đầu danh sách thì ảnh hiện ngay (trúng keepAlive, không nháy).

**Thêm cache trên đĩa khi cần.** Ảnh bị đẩy khỏi `ImageCache` hoặc mở app lần sau thì `Image.network` tải lại. Ảnh người dùng xem đi xem lại thì dùng `cached_network_image` (lưu file qua `flutter_cache_manager`); `memCacheWidth` đóng vai trò như `cacheWidth`, và `CachedNetworkImageProvider` dùng được ở mọi nơi nhận `ImageProvider`. `compass_app` dùng package này cho mọi ảnh điểm đến và hoạt động, kèm `errorWidget` để hiện ô thay thế và `errorListener` để ghi log thay vì để lỗi trôi lên console:

```dart
// lib/utils/image_error_listener.dart (compass_app)
import 'package:logging/logging.dart';

final _log = Logger('ImageErrorListener');

void imageErrorListener(Object error) {
  _log.warning('Failed to load image', error);
}
```

```dart
// Thay Image.network trong PhotoThumbnail khi cần cache trên đĩa
CachedNetworkImage(
  imageUrl: squareThumbnailUrl(rawUrl, sizePx),
  memCacheWidth: sizePx,
  fit: BoxFit.cover,
  errorWidget: (context, url, error) => const Center(child: Text('Không tải được ảnh')),
  errorListener: imageErrorListener, // cách compass_app làm ở result_card.dart
)
```

Chuyển thể từ `compass_app/app/lib/utils/image_error_listener.dart` và `compass_app/app/lib/ui/results/widgets/result_card.dart` (flutter/samples).

### Ảnh đại diện vừa đổi nhưng vẫn hiện ảnh cũ

Server ghi đè ảnh đại diện mới vào cùng URL `.../avatars/42.jpg`; màn hồ sơ vẫn hiện ảnh cũ tới khi khởi động lại app, vì key của `NetworkImage` là URL nên `putIfAbsent` trả về bitmap cũ. Hai cách sửa:

- **Đổi key** (nên dùng): thêm phiên bản từ API, `.../avatars/42.jpg?v=1731830400`. Ảnh cũ tự bị đẩy ra theo LRU, và cách này vượt qua luôn cache HTTP lẫn cache trên đĩa.
- **Xoá key cũ**: `await NetworkImage(url).evict()`. Widget dùng `cacheWidth` thì key thật là `ResizeImageKey`, nên phải evict đúng provider: `ResizeImage(NetworkImage(url), width: cachePx).evict()`. Nếu bật `useLogicalSize`, truyền thêm `configuration: createLocalImageConfiguration(context)`: `evict` mặc định dùng `ImageConfiguration.empty` (dpr coi là 1,0) nên tính ra kích thước khác và không trúng key.

Với `Image.file` cũng vậy: ghi đè file cùng đường dẫn không làm ảnh đổi; gọi `FileImage(file).evict()` hoặc lưu sang tên file mới.

### Font thương hiệu và chế độ offline với google_fonts

`compass_app` gọi `GoogleFonts.rubik(...)` cho tiêu đề thẻ điểm đến và `GoogleFonts.openSans(...)` cho tên châu lục; mở lần đầu khi offline, chữ hiện bằng font hệ thống rồi "nhảy" sang Rubik, Open Sans khi có mạng. Sửa theo mục 4 mà vẫn giữ API `GoogleFonts`: đặt các file weight thật sự dùng (ví dụ `Rubik-ExtraBold.ttf` cho `FontWeight.w800` của tiêu đề thẻ) vào `assets/google_fonts/` với tên gốc, `allowRuntimeFetching = false` trong `main`, đăng ký `OFL.txt`; đổi lại app nặng thêm dung lượng font.

## So sánh với các cách tiếp cận khác

| Khía cạnh | Android (View/Compose) | Flutter |
|---|---|---|
| Tài nguyên theo mật độ | `res/drawable-xxhdpi`, chọn theo bucket; AAB có thể chỉ giao bucket của máy | Thư mục `2.0x/`, `3.0x/`, chọn lúc chạy theo dpr; mọi biến thể đi theo app |
| Truy cập tài nguyên | `R.drawable.x`, `R.raw.x` kiểm tra lúc compile | Key chuỗi, sai tên chỉ lỗi lúc chạy |
| Ảnh vector | `VectorDrawable` có sẵn | Cần `flutter_svg` hoặc `vector_graphics` |
| Tải ảnh mạng | Coil/Glide: memory cache, disk cache, tự giải mã theo kích thước đích | `Image.network`: memory cache, **không** disk cache, **không** tự thu nhỏ |
| Font | `res/font`, font family XML, downloadable fonts | `pubspec.yaml` `fonts:`, `google_fonts` |

Khác biệt lớn nhất: Coil tự đo kích thước đích để giải mã đúng cỡ ([Android 8.2.4 Coil](../../../../knowledge/android/docs/session_08/loading_image/coil.md)); trong Flutter đó là trách nhiệm của bạn qua `cacheWidth`/`ResizeImage`.

## Khi nào nên và không nên dùng

**Asset nên dùng cho:** icon và ảnh minh hoạ cố định, font, dữ liệu tĩnh nhỏ hoặc vừa, file cần có ngay khi offline. **Không nên** đóng gói nội dung thay đổi theo thời gian hoặc theo người dùng (ảnh điểm đến, ảnh bài viết, banner theo mùa: mỗi lần đổi phải phát hành bản mới; `compass_app` đóng gói `destinations.json` nhưng ảnh điểm đến thì tải từ mạng), dữ liệu rất lớn chỉ một phần người dùng cần, hay biến thể `4.0x/` cho mọi ảnh "cho chắc".

**`cacheWidth`/`cacheHeight`:** cho mọi ảnh có cỡ gốc lớn hơn rõ rệt ô hiển thị (ảnh người dùng tải lên, ảnh camera, thumbnail). Không cần với asset đã đúng cỡ qua thư mục `Nx`; không đặt giá trị thay đổi liên tục theo animation, vì mỗi giá trị là một lần giải mã mới.

**`precacheImage`:** cho ảnh chắc chắn sắp hiện (trang kế tiếp, ảnh hero của màn sắp mở), không cho cả danh sách.

**`cached_network_image`:** khi người dùng xem lại cùng ảnh nhiều lần hoặc qua nhiều phiên. Không cần cho ảnh chỉ xem một lần, hay trên web, nơi docs của package ghi chưa có cache.

## Sai lầm thường gặp

**1. Tin rằng `width`/`height` làm ảnh nhẹ đi.** Chúng chỉ quyết định kích thước vẽ. Sửa: `cacheWidth`/`cacheHeight` hoặc `ResizeImage` (mục 8).

**2. Nhầm đơn vị của `cacheWidth`.** `cacheWidth: 180` cho ô 180 dp trên máy dpr 3 mà không bật `useLogicalCacheSize` làm ảnh mờ; bật cờ này với số đã nhân dpr thì ảnh to gấp dpr lần. Sửa: chọn một trong hai cách ở mục 8.

**3. Đặt cả `cacheWidth` lẫn `cacheHeight` khác tỉ lệ ảnh.** Chính sách mặc định `exact` kéo méo ảnh. Sửa: chỉ đặt một chiều, hoặc `ResizeImage` với `ResizeImagePolicy.fit`.

**4. Tạo `Uint8List` mới trong `build` cho `Image.memory`.** Key của `MemoryImage` so sánh **danh tính** của list (mục 5).

```dart
// ❌ mỗi lần build tạo bytes mới → key mới → giải mã lại, ảnh nháy
Image.memory(base64Decode(user.avatarBase64))

// ✅ giải mã base64 một lần (trong State, model hoặc repository) rồi giữ lại
late final Uint8List _avatarBytes = base64Decode(widget.user.avatarBase64);
// ...
Image.memory(_avatarBytes, cacheWidth: avatarPx)
```

**5. `precacheImage` khác key với widget hiển thị.** `precacheImage(NetworkImage(url), context)` trong khi widget dùng `Image.network(url, cacheWidth: 512)`: hai key, ảnh bị tải và giải mã hai lần. Sửa: precache đúng `ResizeImage(NetworkImage(url), width: 512)`.

**6. Khai báo thư mục và tưởng là đệ quy.** Lỗi chỉ lộ ra lúc chạy, thường ở màn ít được test. Sửa: khai báo từng thư mục con; cân nhắc sinh hằng số key bằng code generator.

**7. Tự đọc `AssetManifest.json`.** Từ Flutter 3.38 file này không còn. Sửa: API `AssetManifest` (Deep Dive).

**8. Gọi `DefaultAssetBundle.of(context)` hoặc `precacheImage` trong `initState`.** Cả hai đọc InheritedWidget nên báo lỗi. Sửa: chuyển sang `didChangeDependencies`.

**9. Giữ `ImageInfo` từ listener tự viết mà không dispose.** Bản clone của `ui.Image` không được giải phóng dù cache đã xoá (ví dụ ở mục 6).

## Lịch sử phát triển

- **Trước Flutter 1.0 (12/2018)**: `AssetBundle`, `AssetImage` với thư mục `Nx`, `ImageCache`, `precacheImage` đã có: một cơ chế tài nguyên chung cho mọi nền tảng, không phụ thuộc `res/` của Android hay asset catalog của iOS.
- **Flutter 1.12 (12/2019)**: `cacheWidth`/`cacheHeight` và `ResizeImage` (PR #41415, reland #42785), vì trước đó không có cách bảo engine giải mã nhỏ hơn.
- **Flutter 1.17 (5/2020)**: `ScrollAwareImageProvider` hoãn tải ảnh khi cuộn nhanh (PR #49389).
- **Flutter 1.22 (10/2020)**: `debugInvertOversizedImages` (PR #61209) để lộ ảnh giải mã quá cỡ ngay khi phát triển.
- **Flutter 3.10 (5/2023)**: API `AssetManifest` và `AssetManifest.bin` thay việc đọc `AssetManifest.json`, giúp lần tải asset đầu nhanh hơn (PR #119277, #122505); cùng bản có `ImageProvider.loadImage` với `ImageDecoderCallback`/`getTargetSize` và `ResizeImagePolicy`.
- **Flutter 3.16 (11/2023)**: web dùng `AssetManifest.bin.json` (PR #131382).
- **Flutter 3.19 (2/2024)**: asset theo flavor (PR #132985); `AssetManifest.json` được công bố là sẽ bị xoá.
- **Flutter 3.22 (5/2024)**: asset transformers (PR #143557), biến đổi asset lúc build mà không cần script ngoài.
- **Flutter 3.38 (11/2025)**: `AssetManifest.json` không còn được sinh ra (PR #172594).
- **Flutter 3.41 (2/2026)**: asset theo nền tảng (PR #176393); `FontWeight` nhận giá trị tuỳ ý và đặt trục `wght` (PR #175771), để `fontWeight` cho kết quả như nhau với font tĩnh và variable font.
- **Flutter 3.50 (11/2026)**: `useLogicalCacheSize` trên các constructor của `Image` và `ResizeImage.useLogicalSize` (PR #184549), vì việc tự nhân devicePixelRatio là nguồn lỗi ảnh mờ phổ biến; mặc định vẫn là physical pixel để tương thích ngược.

## Kết nối hệ thống

**Tiên quyết:**

- [3.1.1 Stateless and Stateful Widgets](../widgets/stateless_stateful.md): `Image` là StatefulWidget; `didChangeDependencies`, `setState`, `mounted` dùng xuyên suốt bài.
- [1.3.1 Futures and Async/Await](../../session_01/async/futures_async_await.md): `loadString`, `precacheImage`, `evict` trả về Future; `SynchronousFuture` trong Deep Dive.

**Liên quan:**

- [3.1.2 InheritedWidget](../widgets/inherited_widget.md): `DefaultAssetBundle` và `MediaQuery` (nguồn của devicePixelRatio) là InheritedWidget.
- [3.1.3 Responsive and Adaptive Layout](../widgets/responsive_adaptive_layout.md): `LayoutBuilder`, logical pixel, kích thước ô để tính `cacheWidth`.
- [3.2.1 Material 3 and Cupertino Styling](material_cupertino_styling.md): font mặc định và typography qua `ThemeData`.
- [1.3.3 Isolates](../../session_01/async/isolates.md): parse JSON lớn từ asset ngoài UI isolate.
- [Android 8.2.4 Coil](../../../../knowledge/android/docs/session_08/loading_image/coil.md): thư viện Android tự giải mã theo kích thước đích.

**Học tiếp:**

- [2.2.1 pub.dev and Package Management](../../session_02/tooling/pub_package_management.md): cấu trúc `pubspec.yaml`, thêm `flutter_svg`, `cached_network_image`, `google_fonts`.
- [2.2.2 DevTools and Debugging](../../session_02/tooling/devtools_debugging.md): Flutter Inspector, Highlight Oversized Images.
- [6.1.3 File System and Path Provider](../../session_06/storage/files_path_provider.md): nguồn file cho `Image.file`.
- [10.2.1 Memory Management and Profiling](../../session_10/performance/memory_profiling.md): đo bộ nhớ native của ảnh, phân biệt Dart heap và RAM của process.
- [12.1.1 Flavors and Environments](../../session_12/release/flavors_environments.md): asset theo flavor.

## Developer Curiosity Checklist

- Tại sao một ảnh JPEG nặng 1,5 MB trên đĩa lại có thể chiếm tới ~46 MiB RAM khi hiển thị trong ô `width: 180, height: 180`, và vì sao Dart heap trong DevTools vẫn trông bình thường?
- Giới hạn mặc định 100 MiB của `ImageCache` có ngăn được OOM khi màn hình đang hiển thị 20 ảnh lớn cùng lúc không? Vì sao?
- Khác biệt giữa `cacheWidth: 180` mặc định và `cacheWidth: 180, useLogicalCacheSize: true` (Flutter 3.50+) trên máy có `devicePixelRatio == 3.0` là gì?
- Vì sao gọi `precacheImage(NetworkImage(url), context)` rồi hiển thị bằng `Image.network(url, cacheWidth: 512)` lại khiến ảnh bị tải và giải mã hai lần?
- Khi ghi đè ảnh đại diện mới vào cùng một URL hoặc cùng đường dẫn file, vì sao `Image` vẫn hiện ảnh cũ và hai cách khắc phục là gì?

## Tham khảo

- [Adding assets and images](https://docs.flutter.dev/ui/assets/assets-and-images): khai báo asset, resolution-aware images, asset trong package, `DefaultAssetBundle`.
- [Transforming assets at build time](https://docs.flutter.dev/ui/assets/asset-transformation): cú pháp `transformers`, `vector_graphics_compiler`.
- [Use a custom font](https://docs.flutter.dev/cookbook/design/fonts): khai báo font, weight/style và việc giả lập đậm/nghiêng.
- [AssetManifest.json breaking change](https://docs.flutter.dev/release/breaking-changes/asset-manifest-dot-json): chuyển sang API `AssetManifest`.
- API: [Image](https://api.flutter.dev/flutter/widgets/Image-class.html), [ImageProvider](https://api.flutter.dev/flutter/painting/ImageProvider-class.html), [ImageCache](https://api.flutter.dev/flutter/painting/ImageCache-class.html), [ResizeImage](https://api.flutter.dev/flutter/painting/ResizeImage-class.html), [AssetImage](https://api.flutter.dev/flutter/painting/AssetImage-class.html), [AssetManifest](https://api.flutter.dev/flutter/services/AssetManifest-class.html), [AssetBundle](https://api.flutter.dev/flutter/services/AssetBundle-class.html), [precacheImage](https://api.flutter.dev/flutter/widgets/precacheImage.html), [debugInvertOversizedImages](https://api.flutter.dev/flutter/painting/debugInvertOversizedImages.html), [FontWeight](https://api.flutter.dev/flutter/dart-ui/FontWeight-class.html), [FontVariation](https://api.flutter.dev/flutter/dart-ui/FontVariation-class.html).
- Source framework (tag 3.50.0): [widgets/image.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/widgets/image.dart), [painting/image_provider.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/painting/image_provider.dart), [painting/image_cache.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/painting/image_cache.dart), [painting/image_resolution.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/painting/image_resolution.dart), [services/asset_manifest.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/services/asset_manifest.dart), [services/asset_bundle.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/services/asset_bundle.dart).
- PR: [#42785 cacheWidth/ResizeImage](https://github.com/flutter/flutter/pull/42785), [#49389 ScrollAwareImageProvider](https://github.com/flutter/flutter/pull/49389), [#122505 binary asset manifest](https://github.com/flutter/flutter/pull/122505), [#172594 xoá AssetManifest.json](https://github.com/flutter/flutter/pull/172594), [#175771 FontWeight và trục wght](https://github.com/flutter/flutter/pull/175771), [#184549 useLogicalSize](https://github.com/flutter/flutter/pull/184549).
- Package: [google_fonts](https://pub.dev/packages/google_fonts), [cached_network_image](https://pub.dev/packages/cached_network_image), [flutter_svg](https://pub.dev/packages/flutter_svg), [vector_graphics](https://pub.dev/packages/vector_graphics).
- Sample trong flutter/samples (nhánh `main`):
  - `compass_app`: [pubspec.yaml](https://github.com/flutter/samples/blob/main/compass_app/app/pubspec.yaml), [config/assets.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/config/assets.dart), [data/services/local/local_data_service.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/data/services/local/local_data_service.dart), [assets/activities.json](https://github.com/flutter/samples/blob/main/compass_app/app/assets/activities.json), [utils/image_error_listener.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/utils/image_error_listener.dart), [ui/results/widgets/result_card.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/results/widgets/result_card.dart), [ui/search_form/widgets/search_form_continent.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/search_form/widgets/search_form_continent.dart), [ui/auth/login/widgets/tilted_cards.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/auth/login/widgets/tilted_cards.dart).
  - `asset_transformation`: [pubspec.yaml](https://github.com/flutter/samples/blob/main/asset_transformation/pubspec.yaml), [lib/main.dart](https://github.com/flutter/samples/blob/main/asset_transformation/lib/main.dart), [grayscale_transformer/bin/grayscale_transformer.dart](https://github.com/flutter/samples/blob/main/asset_transformation/grayscale_transformer/bin/grayscale_transformer.dart).
  - `desktop_photo_search`: [unsplash/photo.dart](https://github.com/flutter/samples/blob/main/desktop_photo_search/material/lib/src/unsplash/photo.dart), [unsplash/urls.dart](https://github.com/flutter/samples/blob/main/desktop_photo_search/material/lib/src/unsplash/urls.dart), [widgets/photo_details.dart](https://github.com/flutter/samples/blob/main/desktop_photo_search/material/lib/src/widgets/photo_details.dart).
- [Unsplash API: Dynamically resizable images](https://unsplash.com/documentation#dynamically-resizable-images): tham số `w`, `h`, `fit`, `crop` trên `urls.raw` và yêu cầu giữ `ixid`.
