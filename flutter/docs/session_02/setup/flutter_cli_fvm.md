---
id: flutter.setup.flutter_cli_fvm
title: Flutter CLI and FVM
summary: Flutter CLI là bộ công cụ dòng lệnh trung tâm điều khiển tạo dự án, kiểm tra môi trường, chạy và đóng gói ứng dụng Flutter qua ba chế độ biên dịch (Debug JIT, Profile AOT, Release AOT) cùng cơ chế Hot Reload/Hot Restart; FVM (Flutter Version Management) cho phép khóa và chuyển đổi nhiều phiên bản Flutter SDK theo từng dự án mà không xung đột môi trường toàn cục.
status: reviewing
difficulty: beginner
depth: deep-dive
estimated_reading_time: 24 phút
tags: [flutter, session-02, cli, fvm, sdk, hot-reload, build-modes, tooling]
prerequisites: [flutter.session02.overview, flutter.dart.dart_for_kotlin_devs]
related: [flutter.setup.ides_setup, flutter.tooling.pub_package_management, flutter.tooling.devtools_debugging, flutter.widgets.stateless_stateful]
learning_outcomes:
  - Giải thích được cấu trúc của Flutter SDK, sự khác nhau giữa các release channel (stable, beta, master) và cách công cụ `flutter` quản lý Dart SDK đi kèm.
  - Phân biệt được ba chế độ build (Debug, Profile, Release) cùng cơ chế Hot Reload, Hot Restart và Full Restart để chọn đúng lúc phát triển và đo hiệu năng.
  - Áp dụng được bộ lệnh Flutter CLI hằng ngày (doctor, create, run, build, analyze, test, clean) và xử lý các lỗi môi trường thường gặp.
  - Triển khai được FVM để cài đặt, khóa phiên bản SDK qua file `.fvmrc` cho từng dự án và cấu hình Git đúng chuẩn nhóm.
knowledge_gap: >
  Không nắm rõ Flutter CLI và FVM khiến cả nhóm chạy lệch phiên bản SDK dẫn đến lỗi "máy tôi build được, máy bạn lỗi"; lập trình viên sửa `initState()` hoặc plugin native rồi bấm Hot Reload và thắc mắc vì sao code không chạy; hoặc chạy đo FPS ngay trên build Debug (JIT) rồi kết luận sai rằng Flutter chậm.
---

# Flutter CLI and FVM

## Vấn đề cần giải quyết

Khi mới cài đặt Flutter trên máy cá nhân hoặc nhận một dự án có sẵn từ Git, lập trình viên thường vướng vào bốn rắc rối lặp đi lặp lại:

1. **Xung đột phiên bản SDK giữa các dự án:** Dự án cũ của công ty chạy Flutter 3.24, trong khi dự án mới thử nghiệm Flutter 3.38. Nếu cài duy nhất một Flutter SDK toàn cục, mỗi lần chuyển repo lại phải chạy `flutter downgrade` / `flutter upgrade` mất hàng chục phút tải lại engine.
2. **Môi trường thiếu thành phần ngầm:** Chạy `flutter run` báo lỗi Android licenses, thiếu Xcode CocoaPods, hoặc không tìm thấy thiết bị nhưng không biết kiểm tra từ đâu.
3. **Nhầm lẫn cơ chế nạp lại code:** Sửa giá trị trong `initState()`, thêm dependency trong `pubspec.yaml`, hoặc sửa file Kotlin/Swift nhưng vẫn bấm Hot Reload rồi tưởng IDE bị treo.
4. **Đánh giá hiệu năng sai chế độ:** Mở app ở chế độ mặc định (`flutter run`) thấy cuộn danh sách bị khựng nhẹ và vội kết luận app lag, mà không biết chế độ Debug đang chạy JIT compiler kèm hàng loạt kiểm tra debug.

Để làm chủ môi trường Flutter chuyên nghiệp, cần hiểu rõ bên dưới lệnh `flutter` có gì, ba chế độ biên dịch vận hành ra sao, và cách **FVM** khóa phiên bản SDK theo từng repository giống Gradle Wrapper bên Android.

## Sau khi học xong

- Giải thích được cấu trúc của Flutter SDK, sự khác nhau giữa các release channel (stable, beta, master) và cách công cụ `flutter` quản lý Dart SDK đi kèm.
- Phân biệt được ba chế độ build (Debug, Profile, Release) cùng cơ chế Hot Reload, Hot Restart và Full Restart để chọn đúng lúc phát triển và đo hiệu năng.
- Áp dụng được bộ lệnh Flutter CLI hằng ngày (doctor, create, run, build, analyze, test, clean) và xử lý các lỗi môi trường thường gặp.
- Triển khai được FVM để cài đặt, khóa phiên bản SDK qua file `.fvmrc` cho từng dự án và cấu hình Git đúng chuẩn nhóm.

## Flutter CLI and FVM là gì?

**Flutter CLI** (`flutter`) là trình điều phối dòng lệnh chính thức đi kèm Flutter SDK, chịu trách nhiệm tải các engine artifact theo nền tảng, gọi trình biên dịch Dart (JIT hoặc AOT), phối hợp với Gradle/Xcode để đóng gói ứng dụng và mở cầu nối VM Service phục vụ debug. **FVM (Flutter Version Management)** là công cụ dòng lệnh bổ sung giúp cài đặt song song nhiều phiên bản Flutter SDK trên cùng một máy và ghim chính xác phiên bản mà mỗi dự án sử dụng thông qua file cấu hình `.fvmrc`.

**Mental model: nhà máy đa dây chuyền có khóa khuôn mẫu.** Hãy xem `flutter` CLI như **bộ điều khiển dây chuyền** quyết định ép sản phẩm ở chế độ chạy thử nhanh (Debug), chế độ đo kiểm (Profile) hay chế độ xuất xưởng (Release); còn **FVM** giống như **bộ khuôn ghim theo từng đơn hàng** — mở thư mục dự án A thì tự động lắp khuôn 3.24, mở dự án B thì dùng khuôn 3.38 mà không phải tháo lắp lại nhà máy toàn cục.

```mermaid
flowchart TB
    Dev["Lập trình viên / CI"] -->|"fvm flutter run / build"| FVM["FVM<br/>Đọc .fvmrc → trỏ tới .fvm/flutter_sdk"]
    FVM --> CLI["Flutter CLI (flutter_tools)<br/>Điều phối Dart SDK + Engine + Native Build"]
    CLI -->|"--debug"| D["Debug Mode (JIT)<br/>Hot Reload, Asserts, VM Service"]
    CLI -->|"--profile"| P["Profile Mode (AOT)<br/>Đo FPS/CPU thật, bật Tracing"]
    CLI -->|"--release"| R["Release Mode (AOT)<br/>Tree-shaking, không VM Service, xuất Store"]
```

## Cách hoạt động

### 1. Cấu trúc Flutter SDK và các Release Channels

Khi bạn tải Flutter SDK (thực chất là một Git repository được đóng gói sẵn), bên trong chứa ba thành phần chính:

- **`bin/flutter` và `packages/flutter_tools`:** Chính là công cụ CLI viết bằng Dart, được biên dịch sẵn thành snapshot để chạy nhanh.
- **`bin/cache/dart-sdk`:** Dart SDK đi kèm theo **đúng phiên bản khớp với Flutter SDK đó**. Bạn không nên cài Dart SDK rời rồi trỏ chéo phiên bản vì tính năng ngôn ngữ và compiler phải đồng bộ với Flutter framework.
- **`bin/cache/artifacts/engine`:** Các thư viện native đã biên dịch sẵn (`libflutter.so`, `Flutter.xcframework`, Impeller/Skia) cho Android, iOS, Web, Desktop. Lần đầu chạy `flutter`, CLI tự tải các artifact cần thiết cho hệ điều hành đích về thư mục cache này.

Flutter phân phối mã nguồn theo các **channel** (tương ứng các nhánh ổn định khác nhau):

| Channel | Mức ổn định | Đối tượng sử dụng | Lưu ý |
|---|---|---|---|
| `stable` | Cao nhất (được kiểm thử kỹ, ra mắt theo chu kỳ quý) | **Mọi dự án production** | Mặc định cần chọn; chỉ nhận hotfix quan trọng giữa các bản lớn |
| `beta` | Trung bình (chụp nhánh trước khi lên stable) | Thử nghiệm API sắp phát hành, kiểm tra tương thích package | Không dùng làm SDK chính cho sản phẩm đang phát hành |
| `master` / `main` | Thấp (commit mới nhất hằng ngày) | Đóng góp PR vào Flutter repo hoặc test bản vá khẩn cấp | Dễ gặp lỗi build hoặc thay đổi phá vỡ API nội bộ |

### 2. Ba chế độ build: Debug, Profile và Release

Một trong những điểm khác biệt lớn giữa Flutter và phát triển native thông thường là Flutter sử dụng **hai trình biên dịch Dart hoàn toàn khác nhau** tùy vào mục đích chạy:

| Thuộc tính | Debug (`--debug`) | Profile (`--profile`) | Release (`--release`) |
|---|---|---|---|
| **Trình biên dịch** | **JIT** (Just-In-Time) | **AOT** (Ahead-Of-Time) | **AOT** (Ahead-Of-Time) |
| **Hot Reload / Breakpoint** | Có đầy đủ | Không | Không |
| **Assertions (`assert(...)`)** | Đang bật (kể cả viền sọc Overflow) | Đã tắt | Đã tắt |
| **DevTools / VM Service** | Mở toàn bộ (kể cả Widget Inspector) | Mở riêng phần đo hiệu năng & tracing | Tắt hoàn toàn để bảo mật & nhẹ binary |
| **Tree-shaking & Obfuscation** | Không tối ưu kích thước | Tối ưu mã máy AOT | Tối ưu tối đa (`--obfuscate` tùy chọn) |
| **Chạy trên Emulator/Simulator** | Được | **Không hỗ trợ trên iOS Simulator / Android Emulator phổ thông** (chỉ đo trên máy thật) | Được (tùy cấu hình ABI) |
| **Mục đích duy nhất** | Viết code, sửa giao diện, debug logic | **Đo hiệu năng (jank, frame time, memory)** | Đóng gói xuất xưởng lên Store |

> [!CAUTION]
> **Không bao giờ đo hiệu năng bằng chế độ Debug.** Ở Debug mode, Dart chạy JIT, bật hàng loạt `assert` kiểm tra render và tắt tối ưu hóa mã máy, nên animation hoặc cuộn list có thể giật dù bản Release chạy mượt 60/120 FPS. Mọi số liệu hiệu năng chỉ có giá trị khi chạy `flutter run --profile` trên **thiết bị thật**.

### 3. Hot Reload vs Hot Restart vs Full Restart

Khi app đang chạy ở chế độ Debug, Flutter CLI duy trì một kết nối qua **VM Service** với Dart VM đang chạy trên thiết bị. Tùy bạn sửa phần nào trong dự án mà cơ chế nạp lại code sẽ khác nhau:

1. **Hot Reload (`r` trong terminal):** Flutter CLI quét các file `.dart` vừa sửa, biên dịch phần thay đổi thành tệp delta nhỏ rồi bơm thẳng vào Dart VM đang chạy. Máy ảo cập nhật các định nghĩa hàm/class mới và kích hoạt `reassemble()` → `build()` lại cây Widget từ gốc **nhưng giữ nguyên toàn bộ `State` đang có trong bộ nhớ** (biến đếm, nội dung ô nhập liệu, trang hiện tại không bị mất).
2. **Hot Restart (`R` trong terminal):** Khởi động lại toàn bộ Dart VM isolate từ hàm `main()`, **xóa sạch toàn bộ `State` hiện tại** và chạy lại `initState()`, constructor, Provider/Riverpod từ đầu — nhưng **không** biên dịch lại phần native Android/iOS (Gradle/Xcode), nên chỉ mất 1–3 giây.
3. **Full Restart (chạy lại `flutter run`):** Dừng ứng dụng, biên dịch lại cả phần native (Gradle/Xcode) và cài lại gói lên thiết bị.

```mermaid
flowchart TD
    Change["Bạn vừa sửa mã nguồn và lưu file"] --> Q1{"Có sửa file native (Kotlin/Swift),\nassets mới, hoặc pubspec.yaml?"}
    Q1 -- "Có" --> Full["Full Restart (chạy lại flutter run)<br/>Build lại Gradle / Xcode"]
    Q1 -- "Không (chỉ sửa Dart)" --> Q2{"Có sửa main(), biến global/static,\nhoặc logic trong initState()?"}
    Q2 -- "Có" --> Restart["Hot Restart (phím R)<br/>Khởi động lại Dart VM, reset State"]
    Q2 -- "Không (chỉ sửa build() / helper)" --> Reload["Hot Reload (phím r)<br/>Bơm code mới, giữ nguyên State"]
```

#### Ví dụ: kiểm chứng vì sao `initState()` không phản hồi với Hot Reload

**Bài toán:** Bạn mở một màn hình bộ đếm đơn giản ([3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md)), sửa giá trị khởi tạo trong `initState()` từ `0` thành `100` và bấm Hot Reload (`r`), nhưng trên màn hình số đếm vẫn giữ giá trị cũ.

**Luồng chạy:**

1. Lần chạy đầu tiên, Flutter tạo `State` object, chạy `initState()` gán `_count = 0`, rồi gọi `build()` hiển thị `0`.
2. Bạn bấm nút tăng biến `_count` lên `3`, sau đó sửa code `initState()` thành `_count = 100` và kích hoạt **Hot Reload (`r`)**.
3. Dart VM nạp code mới của class `_CounterPageState`, gọi lại `build()`, nhưng **không tạo lại instance `State` và không gọi lại `initState()`**, nên màn hình vẫn giữ `_count = 3`.
4. Khi kích hoạt **Hot Restart (`R`)**, Dart VM hủy cây Element/State cũ, chạy lại `main()` → tạo mới `State` → chạy `initState()` mới, lúc này màn hình mới hiển thị `100`.

```mermaid
sequenceDiagram
    participant Dev as Lập trình viên
    participant CLI as Flutter CLI
    participant VM as Dart VM (State đang có _count = 3)
    Dev->>CLI: (1) Sửa initState(): _count = 100
    Dev->>CLI: (2) Bấm 'r' (Hot Reload)
    CLI->>VM: Bơm code mới + gọi build()
    VM-->>Dev: (3) Giữ nguyên _count = 3 (initState không chạy)
    Dev->>CLI: (4) Bấm 'R' (Hot Restart)
    CLI->>VM: Reset Dart VM, chạy lại main() & initState()
    VM-->>Dev: Hiện _count = 100
```

**Code:**

```dart
// counter_page.dart — Minh họa vòng đời State qua Hot Reload và Hot Restart
import 'package:flutter/material.dart';

class CounterPage extends StatefulWidget {
  const CounterPage({super.key});

  @override
  State<CounterPage> createState() => _CounterPageState();
}

class _CounterPageState extends State<CounterPage> {
  late int _count;

  @override
  void initState() {
    super.initState();
    // (1) Sửa từ 0 -> 100: Hot Reload không chạy lại hàm này
    _count = 100; // (4) Chỉ có hiệu lực sau Hot Restart ('R')
  }

  @override
  Widget build(BuildContext context) {
    // (2) Hot Reload chỉ chạy lại từ hàm build() với _count đang lưu trong RAM
    return Scaffold(
      body: Center(child: Text('Count: $_count')), // (3) Vẫn hiện 3 nếu chỉ Hot Reload
      floatingActionButton: FloatingActionButton(
        onPressed: () => setState(() => _count++),
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

**Kết quả:** Bấm `r` sau khi sửa `initState()` vẫn thấy `Count: 3`; bấm `R` (Hot Restart) thấy ngay `Count: 100`. Nếu muốn thay đổi cả dòng chữ `'Count: $_count'` thành `'Tổng: $_count'` trong `build()`, chỉ cần bấm `r` là chữ đổi ngay mà `_count` vẫn giữ nguyên.

### 4. Bộ lệnh Flutter CLI cốt lõi hằng ngày

```bash
# 1. Kiểm tra sức khỏe môi trường (Android SDK, Xcode, Chrome, thiết bị, licenses)
flutter doctor -v

# 2. Chấp nhận toàn bộ license của Android SDK khi mới cài
flutter doctor --android-licenses

# 3. Tạo dự án mới với organization ID chuẩn (reverse domain)
flutter create --org com.example --platforms=android,ios my_app

# 4. Chạy trên thiết bị chỉ định ở Debug hoặc Profile mode
flutter devices
flutter run -d <device_id>
flutter run --profile -d <real_device_id>

# 5. Phân tích tĩnh (lint, lỗi kiểu) và chạy toàn bộ unit/widget test
flutter analyze
flutter test

# 6. Đóng gói phát hành (Release là mặc định của lệnh build)
flutter build appbundle
flutter build ipa

# 7. Xóa thư mục build/ và .dart_tool/ khi gặp lỗi cache Gradle/Xcode cứng đầu
flutter clean && flutter pub get
```

### 5. Quản lý phiên bản SDK theo dự án bằng FVM

Cơ chế của **FVM** khá giống **Gradle Wrapper** (`./gradlew` + `gradle-wrapper.properties`) trong Android: mỗi repository tự khai báo phiên bản Flutter chuẩn xác trong file `.fvmrc` để cả team và CI dùng chung một SDK, tránh lỗi sai khác phiên bản.

#### Ví dụ: ghim Flutter 3.29.0 cho một dự án có sẵn với FVM

**Bài toán:** Máy bạn đang cài sẵn Flutter 3.38 ở global, nhưng bạn vừa clone một dự án production yêu cầu đúng Flutter `3.29.0`. Bạn cần cài đặt và chạy dự án đó bằng đúng bản `3.29.0` mà không làm hỏng môi trường global.

**Luồng chạy:**

1. Chạy `fvm use 3.29.0`: FVM tự tải Flutter `3.29.0` vào cache trung tâm (nếu chưa có), tạo file `.fvmrc` ở gốc dự án và tạo symlink `.fvm/flutter_sdk` trỏ tới bản SDK đó.
2. Cấu hình `.gitignore` bỏ qua thư mục `.fvm/` (chứa symlink SDK nặng hàng trăm MB và file phụ theo từng máy cá nhân) nhưng **commit `.fvmrc`** lên Git.
3. Mọi lệnh phát triển trong thư mục dự án được gọi qua tiền tố `fvm flutter ...` (hoặc cấu hình IDE trỏ vào `.fvm/flutter_sdk` ở bài [2.1.2 IDEs and Editor Setup](ides_setup.md)).

Tệp `.fvmrc` (commit lên Git để đồng bộ SDK giữa cả team và CI):

```json
{
  "flutter": "3.29.0"
}
```

```gitignore
# (2) .gitignore — Bỏ qua thư mục .fvm/ cục bộ trên từng máy, chỉ giữ lại .fvmrc
.fvm/
```

```bash
# (1) Cài và ghim phiên bản SDK cho dự án hiện tại
fvm use 3.29.0

# (3) Chạy lệnh Flutter bằng đúng SDK đã ghim trong .fvmrc
fvm flutter doctor
fvm flutter pub get
fvm flutter run

# Kiểm tra các phiên bản đã cache trên máy
fvm list
```

**Kết quả:** Chạy `fvm flutter --version` trong thư mục dự án luôn in đúng `Flutter 3.29.0`, trong khi mở terminal ở một dự án khác vẫn giữ nguyên bản `3.38` global mà không cần tải lại SDK.

## Ví dụ thực tế

1. **Đóng gói bản thử nghiệm đo hiệu năng cho QA/Dev:** Thay vì gửi APK debug (`flutter build apk --debug`) khiến QA test thấy app giật và nặng tới 80–100 MB, chạy `flutter build apk --profile` hoặc `flutter build apk --release` (có thể thêm `--split-per-abi` khi test nội bộ) để giảm dung lượng và chạy đúng trình biên dịch AOT.
2. **Thiết lập CI trên GitHub Actions với FVM:** Workflow CI đọc trực tiếp phiên bản từ file `.fvmrc` qua `subosito/flutter-action` (`flutter-version-file`), đảm bảo môi trường build trên server trùng khớp tuyệt đối từng bản vá nhỏ với máy lập trình viên:

```yaml
# .github/workflows/ci.yml
steps:
  - uses: actions/checkout@v4
  - uses: subosito/flutter-action@v2
    with:
      flutter-version-file: '.fvmrc'
      channel: 'stable'
  - run: flutter pub get && flutter analyze && flutter test
```

## Khi nào nên và không nên dùng

- **Nên dùng FVM** ngay từ ngày đầu nếu bạn làm từ 2 dự án Flutter trở lên, làm việc theo nhóm có từ 2 người trở lên, hoặc cần bảo trì một app production ổn định trong thời gian dài mà không muốn SDK tự nâng cấp làm vỡ build.
- **Không nhất thiết dùng FVM** nếu bạn chỉ có một máy cá nhân đang học thử các bài tập nhỏ trên phiên bản `stable` mới nhất — lúc đó dùng thẳng `flutter` toàn cục giúp giảm một lớp công cụ trung gian.
- **Chỉ dùng Debug mode** để viết giao diện và chạy test từng bước; **chỉ dùng Profile mode** để đo FPS/jank/memory; **chỉ dùng Release mode** để đóng gói phát hành hoặc kiểm tra kích thước gói thật.

## Sai lầm thường gặp

1. **Chạy `flutter upgrade` tùy tiện trên dự án production:** Nâng cấp Flutter global kéo theo nâng Dart SDK, thay đổi hành vi mặc định của Material 3 hoặc lỗi biên dịch Gradle/Xcode của các plugin cũ. **Cách sửa:** Dùng `.fvmrc` để khóa version và chỉ nâng cấp trên một nhánh thử nghiệm riêng.
2. **Commit cả thư mục `.fvm/` lên Git:** Đưa symlink hoặc cache SDK vào commit làm hỏng checkout trên máy hệ điều hành khác (Windows vs macOS). **Cách sửa:** Commit `.fvmrc` và thêm `.fvm/` vào `.gitignore`.
3. **Đo tốc độ khởi động app hoặc cuộn `ListView` trên Debug mode:** Kết luận sai nguyên nhân chậm do code Dart hoặc `ListView` nặng, dẫn đến tối ưu sớm không cần thiết. **Cách sửa:** Luôn xác minh lại bằng `flutter run --profile` trên thiết bị thật trước khi kết luận có jank.
4. **Quên chạy `flutter clean` hoặc cập nhật Pod sau khi thay đổi cấu hình native:** Chỉnh `Info.plist` / `build.gradle.kts` / thêm native plugin nhưng chỉ bấm Hot Restart (`R`), khiến lỗi `MissingPluginException` xuất hiện. **Cách sửa:** Thoát app hoàn toàn và chạy lại `flutter run` (Full Restart).

## Trade-offs

- **Dung lượng ổ đĩa của FVM:** Mỗi phiên bản Flutter SDK được FVM lưu lại chiếm khoảng 1.5–2.5 GB (kèm engine cache). Đổi lại sự tiện lợi chuyển dự án tức thì, bạn cần dọn định kỳ các phiên bản cũ không còn dùng bằng `fvm remove <version>`.
- **Đánh đổi giữa Debug JIT và Release AOT:** Trình biên dịch JIT giúp Hot Reload diễn ra trong dưới 1 giây, nhưng đổi lại binary debug lớn hơn nhiều và tốc độ thực thi không phản ánh bản thật.

## Lịch sử phát triển

Flutter ban đầu được Google công bố dưới tên mã *Sky* (2015) với động lực cốt lõi là rút ngắn vòng phản hồi giao diện xuống mức tức thì nhờ **Stateful Hot Reload** trên Dart VM JIT — điều mà bản AOT hay các công cụ native truyền thống khó đạt được nhanh tương đương. Từ Flutter 3.x trở đi, hệ sinh thái CLI mở rộng thêm hỗ trợ đa nền tảng (Web, macOS, Windows, Linux) và công cụ **FVM** (phát triển bởi Leo Farias và cộng đồng từ 2020, chuẩn hóa file `.fvmrc` từ bản FVM 3.0) đã trở thành tiêu chuẩn thực tế trong hầu hết các đội ngũ Flutter chuyên nghiệp.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [2.1 Overview: Environment & Tooling](../index.md), [1.1.1 Dart for Kotlin Developers](../../session_01/dart/dart_for_kotlin_devs.md).
- **Học tiếp theo lộ trình:** [2.1.2 IDEs and Editor Setup](ides_setup.md) để nối `.fvm/flutter_sdk` vào VS Code / Android Studio, và [2.2.1 pub.dev and Package Management](../tooling/pub_package_management.md) để quản lý dependency cho dự án.
- **Liên quan trực tiếp:** [2.2.2 DevTools and Debugging](../tooling/devtools_debugging.md) (Profile mode & VM Service), [3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md) (vòng đời `initState` và `build` khi Hot Reload).

## Tham khảo

- [Flutter build modes](https://docs.flutter.dev/testing/build-modes), docs.flutter.dev.
- [Hot reload](https://docs.flutter.dev/tools/hot-reload), docs.flutter.dev.
- [Flutter CLI reference](https://docs.flutter.dev/reference/flutter-cli), docs.flutter.dev.
- [FVM Documentation — Configuration & .fvmrc](https://fvm.app/documentation/getting-started/configuration), fvm.app.
