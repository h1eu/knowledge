---
id: flutter.styling.material_cupertino
title: Material 3 and Cupertino Styling
summary: Theme là một object cấu hình bất biến (ThemeData cho Material, CupertinoThemeData cho Cupertino) chứa các quyết định thị giác của app theo vai trò, gồm vai trò màu, thang chữ, style mặc định của component và token riêng, được đặt vào cây widget để mọi widget bên dưới tra cứu bằng Theme.of(context) thay vì tự giữ giá trị. Bài giải thích ColorScheme Material 3 sinh từ seed, TextTheme, component theme, ThemeExtension, dark mode, override cục bộ, Cupertino và phong cách adaptive, cùng việc Material và Cupertino tách thành package material_ui và cupertino_ui từ Flutter 3.47.
status: published
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 29 phút
tags: [flutter, session-03, theming, material3, cupertino, color-scheme, theme-extension, dark-mode, design-system, material-ui]
prerequisites: [flutter.widgets.stateless_stateful, flutter.widgets.inherited_widget]
related: [flutter.widgets.responsive_adaptive_layout, flutter.styling.assets_fonts_images, flutter.styling.localization_i18n, flutter.dart.classes_mixins_sealed]
learning_outcomes:
  - Giải thích được một widget lấy màu, kiểu chữ và style component từ ThemeData qua Theme.of(context) thế nào, và thứ tự ưu tiên tham số widget, component theme, mặc định Material 3.
  - Phân biệt được các vai trò màu của ColorScheme Material 3 (primary và on-color, container, surface và surfaceContainer, error) và chọn đúng cách sinh ColorScheme bằng fromSeed, DynamicSchemeVariant hoặc dynamic color.
  - Thiết kế được design system của app trên ThemeData gồm ColorScheme, TextTheme, component theme và ThemeExtension cho token riêng, có light theme, dark theme và themeMode.
  - Áp dụng được override cục bộ bằng Theme với copyWith, CupertinoThemeData và các constructor .adaptive để giao diện đúng với từng vùng màn hình và từng nền tảng.
  - Xử lý được việc chuyển app từ package:flutter/material.dart và cupertino.dart sang package material_ui và cupertino_ui sau khi Material và Cupertino tách khỏi framework.
knowledge_gap: >
  Không hiểu theme, developer viết Color(0xFF...) và fontSize thẳng vào từng widget nên bật dark mode thì chữ tối nằm trên nền tối,
  đổi màu thương hiệu phải sửa hàng trăm chỗ, nút Material vẫn mang màu tím mặc định vì ColorScheme chưa bao giờ được truyền vào MaterialApp,
  còn màu riêng của thiết kế (nền chip nhãn trên ảnh, màu biểu đồ) bị nhét vào một vai trò Material không liên quan nên sai khi chuyển sáng tối.
  Không theo dõi việc tách Material khỏi framework thì nâng Flutter lên 3.50 sẽ gặp hàng loạt cảnh báo deprecated,
  và trộn hai import cũ mới làm lỗi kiểu khó hiểu như ColorScheme không gán được cho ColorScheme.
---

# Material 3 and Cupertino Styling

## Vấn đề cần giải quyết

Mọi màn hình của app đều phải trả lời cùng một nhóm câu hỏi: nút chính màu gì, tiêu đề cỡ bao nhiêu, nền thẻ khác nền trang thế nào. Nếu mỗi widget tự trả lời bằng một hằng số:

- **Không đổi được toàn cục.** Đổi màu thương hiệu là đi sửa từng `Color(0xFF00897B)` rải khắp code.
- **Dark mode vỡ.** Chữ `Colors.black87` ổn trên nền sáng, nhưng gần như biến mất khi nền chuyển tối.
- **Component không theo app.** `FilledButton`, `TextField`, `Switch` không được khai báo gì sẽ mang màu tím mặc định của Material 3.

```dart
// activity_entry.dart: mỗi widget tự giữ màu và cỡ chữ
Container(
  color: const Color(0xFFE0F2F1), // sáng thì đẹp, tối thì thành mảng sáng chói
  child: const Text(
    'Leo núi buổi sáng',
    style: TextStyle(fontSize: 12, color: Colors.black87), // tối: chữ đen trên nền tối
  ),
);
```

Thứ cần có là **một nơi duy nhất** giữ các quyết định thị giác, và một cơ chế để widget hỏi "màu cho vai trò X ở đây là gì" thay vì tự quyết. Trong Flutter, nơi đó là theme. Bài này giải thích theme của Material 3 và Cupertino, cách dựng design system riêng của app trên nó, và trạng thái hiện tại (11/2026) của hai thư viện này sau khi tách khỏi framework. Ví dụ trong bài lấy từ các sample chính thức trong [flutter/samples](https://github.com/flutter/samples): `material_3_demo`, `dynamic_theme`, `compass_app`, `cupertino_gallery` và `platform_design`.

## Sau khi học xong

- Giải thích được một widget lấy màu, kiểu chữ và style component từ ThemeData qua Theme.of(context) thế nào, và thứ tự ưu tiên tham số widget, component theme, mặc định Material 3.
- Phân biệt được các vai trò màu của ColorScheme Material 3 (primary và on-color, container, surface và surfaceContainer, error) và chọn đúng cách sinh ColorScheme bằng fromSeed, DynamicSchemeVariant hoặc dynamic color.
- Thiết kế được design system của app trên ThemeData gồm ColorScheme, TextTheme, component theme và ThemeExtension cho token riêng, có light theme, dark theme và themeMode.
- Áp dụng được override cục bộ bằng Theme với copyWith, CupertinoThemeData và các constructor .adaptive để giao diện đúng với từng vùng màn hình và từng nền tảng.
- Xử lý được việc chuyển app từ package:flutter/material.dart và cupertino.dart sang package material_ui và cupertino_ui sau khi Material và Cupertino tách khỏi framework.

## Theme là gì?

**Theme** là một object cấu hình bất biến (`ThemeData` cho Material, `CupertinoThemeData` cho Cupertino) chứa các quyết định thị giác của app **theo vai trò**: vai trò màu, thang chữ, style mặc định của từng component và token riêng của app. Object này được đặt vào cây widget bằng widget `Theme` (một `InheritedWidget`), để mọi widget bên dưới tra cứu bằng `Theme.of(context)` thay vì tự giữ giá trị.

**Mental model: widget hỏi vai trò, theme trả giá trị.** Widget không biết "xanh `#00897B`", chỉ biết "màu `primary`" hay "chữ `titleMedium`"; câu trả lời đến từ theme gần nhất phía trên nó. Đổi dark mode, đổi brand hay tô tối một vùng màn hình đều là **thay bảng trả lời**, code widget giữ nguyên.

> [!NOTE]
> Cơ chế "tra ngược lên cây và đăng ký phụ thuộc" của `Theme.of` là cơ chế của [3.1.2 InheritedWidget](../widgets/inherited_widget.md). Bài này chỉ dùng kết quả: widget gọi `Theme.of(context)` tự build lại khi theme đổi.

## Cách hoạt động

### 1. MaterialApp, CupertinoApp và cấu trúc của ThemeData

Theme đi vào cây qua widget gốc: `MaterialApp` nhận `theme`, `darkTheme`, `highContrastTheme`, `highContrastDarkTheme` (đều là `ThemeData`) và `themeMode`, chọn một `ThemeData` rồi bọc cây con bằng `AnimatedTheme` (bên trong là `Theme`); `CupertinoApp` nhận `theme` kiểu `CupertinoThemeData` và bọc cây bằng `CupertinoTheme`. Một `ThemeData` gom các nhóm quyết định sau (chia theo section của `theme_data.dart`):

| Nhóm | Field chính | Vai trò |
|---|---|---|
| Màu | `colorScheme` (hoặc `colorSchemeSeed`) | Toàn bộ vai trò màu Material 3 |
| Chữ và icon | `textTheme`, `typography`, `fontFamily`, `iconTheme` | Thang chữ 15 kiểu, font, icon mặc định |
| Component theme | `filledButtonTheme`, `inputDecorationTheme`, `cardTheme`, `appBarTheme`… | Style mặc định cho từng loại component |
| Cấu hình chung | `platform`, `visualDensity`, `materialTapTargetSize`, `pageTransitionsTheme`, `splashFactory` | Hành vi khác nhau theo nền tảng |
| Mở rộng | `extensions`, `adaptations`, `cupertinoOverrideTheme` | Token riêng của app, tuỳ biến adaptive, theme Cupertino trong app Material |

Các field màu rời (`primaryColor`, `canvasColor`, `cardColor`) vẫn còn, nhưng source ghi chúng "sẽ dần bị loại bỏ" (flutter/flutter#91772); component Material 3 đọc màu từ `colorScheme`. **Material 3 là mặc định từ Flutter 3.16** (`useMaterial3` mặc định `true`; theo doc của field, cờ này về lâu dài sẽ bị deprecate và chỉ còn M3). **`ThemeData` là immutable**: muốn biến thể thì `copyWith` ra object mới; `operator ==` so từng field.

```dart
// lib/main.dart
import 'package:material_ui/material_ui.dart'; // dự án dưới Flutter 3.47: package:flutter/material.dart

void main() => runApp(const App());

class App extends StatelessWidget {
  const App({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Material 3',
      // cách ngắn nhất để có theme M3 theo một màu: seed "M3 Baseline" của sample
      theme: ThemeData(colorSchemeSeed: const Color(0xff6750a4), brightness: Brightness.light),
      darkTheme: ThemeData(colorSchemeSeed: const Color(0xff6750a4), brightness: Brightness.dark),
      home: const Scaffold(body: Center(child: Text('Material 3'))),
    );
  }
}
```

Chuyển thể từ `material_3_demo/lib/main.dart`; sample giữ seed trong `State` để người dùng đổi lúc chạy (mục 7).

> [!IMPORTANT]
> Bài nhắm Flutter 3.50 stable. Code import `package:material_ui/material_ui.dart` (Cupertino: `package:cupertino_ui/cupertino_ui.dart`) vì từ 3.50 `package:flutter/material.dart` mang `@Deprecated` và `flutter create` thêm sẵn `material_ui` vào pubspec (mục 11). Tên class và API giữ nguyên; dự án dưới Flutter 3.47 chỉ cần đổi dòng import về `package:flutter/material.dart`.

### 2. ColorScheme Material 3: vai trò màu và sinh màu từ seed

`ColorScheme` là tập **vai trò màu** (color role) mà mọi component Material 3 dùng, thiết kế theo **cặp nền và nội dung**: mỗi màu nền có một màu `on…` cho chữ hoặc icon đặt lên trên, đủ tương phản.

| Nhóm vai trò | Vai trò | Dùng cho |
|---|---|---|
| Accent | `primary` / `onPrimary`, `secondary` / `onSecondary`, `tertiary` / `onTertiary` | Hành động chính (nút "Tìm kiếm" của form), điểm nhấn phụ, điểm nhấn tương phản |
| Container | `primaryContainer` / `onPrimaryContainer` (tương tự cho secondary, tertiary) | Thành phần cần nổi nhưng ít gắt hơn: chip đã chọn, FAB, thẻ được nhấn mạnh |
| Error | `error` / `onError`, `errorContainer` / `onErrorContainer` | Lỗi, hành động phá huỷ |
| Surface | `surface`, `onSurface`, `onSurfaceVariant` | Nền màn hình, chữ chính, chữ phụ |
| Surface container | `surfaceContainerLowest` → `surfaceContainerLow` → `surfaceContainer` → `surfaceContainerHigh` → `surfaceContainerHighest`, `surfaceDim`, `surfaceBright` | Các lớp nền chồng nhau: thẻ, bottom sheet, thanh điều hướng, ô nhập |
| Viền và đảo | `outline`, `outlineVariant`, `inverseSurface`, `onInverseSurface`, `inversePrimary` | Viền, đường chia, SnackBar nổi trên nền ngược màu |
| Fixed | `primaryFixed`, `onPrimaryFixed`… | Màu giữ nguyên giữa sáng và tối |

Từ Flutter 3.22, `background`, `onBackground`, `surfaceVariant` bị deprecate (thay bằng `surface`, `onSurface`, `surfaceContainerHighest`), và M3 bỏ cách "phủ lớp primary mờ theo elevation": các lớp nền giờ là vai trò `surfaceContainer*` có tone khác nhau.

**ColorScheme.fromSeed sinh cả bảng từ một màu.** Từ một **seed color**, `material_color_utilities` dựng các **tonal palette** (primary, secondary, tertiary, neutral, neutral variant, error), mỗi palette là dải tone từ 0 (đen) đến 100 (trắng). Mỗi vai trò lấy một tone, khác nhau giữa sáng và tối: với scheme mặc định, `primary` lấy tone khoảng 40 ở chế độ sáng và khoảng 80 ở chế độ tối, `onPrimary` ở đầu kia của dải. Nhờ vậy cùng seed sinh được cả hai chế độ mà vẫn giữ tương phản. Tham số chính:

- `brightness`: sáng hoặc tối; tạo hai scheme từ cùng seed.
- `dynamicSchemeVariant` (từ Flutter 3.24): cách diễn giải seed. Mặc định `tonalSpot` (dịu, sắc độ thấp); `fidelity` và `content` giữ màu gần seed; ngoài ra `monochrome`, `neutral`, `vibrant`, `expressive`, `rainbow`, `fruitSalad`.
- `contrastLevel`: `-1.0` đến `1.0`; `0` chuẩn, `0.5` trung bình, `1.0` tương phản cao (dùng cho `highContrastTheme`).
- Mọi vai trò (`primary`, `onPrimary`…) truyền được để ghi đè sau khi sinh.

Hai nguồn màu khác: **dynamic color** (Android 12+, bảng màu sinh từ hình nền) không được framework tự đọc, mà qua package `dynamic_color` (bản 2.x phụ thuộc `material_ui`): `DynamicColorBuilder` trả `ColorScheme?` sáng và tối, `null` trên nền tảng không hỗ trợ để bạn rơi về scheme từ seed. **Màu từ ảnh**: `ColorScheme.fromImageProvider(provider: …)` (async) trích màu chủ đạo từ ảnh bìa, ảnh nền; `material_3_demo` dùng cách này khi người dùng chọn một trong sáu ảnh mẫu (`ColorImageProvider`) thay cho seed.

#### Ví dụ: màu người dùng yêu cầu bị lệch sắc khi sinh scheme từ seed

**Bài toán:** sample `dynamic_theme` cho người dùng đổi theme bằng câu lệnh tự nhiên: Gemini gọi hàm `change_theme_color` với mã hex, app gán mã đó vào `ValueNotifier<Color> themeColor`, rồi hàm `theme(brightness)` dựng `ThemeData` bằng `ColorScheme.fromSeed`. Người dùng gõ "đổi sang cam rực FF6D00", nhưng nút và các thành phần dùng `primary` ra màu cam nâu, không giống màu vừa yêu cầu.

**Code:**

```dart
// lib/main.dart
import 'package:material_ui/material_ui.dart';

// Gemini gọi change_theme_color('FF6D00') thì sample gán: themeColor.value = Color(0xFFFF6D00)
final themeColor = ValueNotifier<Color>(Colors.orangeAccent);

ThemeData theme(Brightness brightness) {
  final colors = ColorScheme.fromSeed(
    brightness: brightness,
    seedColor: themeColor.value,
    // Sample không truyền variant nên dùng tonalSpot (mặc định): bảng màu dịu,
    // primary là một tone đậm, sắc độ thấp của cam, trông ngả nâu.
    // fidelity: palette bám theo sắc độ của seed, primary vẫn là cam rực nhưng đã chỉnh tone cho đủ tương phản.
    dynamicSchemeVariant: DynamicSchemeVariant.fidelity,
  );
  return ThemeData(
    brightness: brightness,
    colorScheme: colors,
    scaffoldBackgroundColor: colors.surface,
  );
}

// Bắt buộc đúng mã màu đã yêu cầu: ghi đè primary, và tự chịu trách nhiệm về onPrimary.
final ColorScheme exactScheme = ColorScheme.fromSeed(
  seedColor: themeColor.value,
  dynamicSchemeVariant: DynamicSchemeVariant.fidelity,
  primary: themeColor.value,
  onPrimary: Colors.black, // chữ trắng trên cam rực không đủ tương phản cho chữ nhỏ
);
```

Chuyển thể từ `dynamic_theme/lib/main.dart` (biến toàn cục `themeColor` và method `theme` của `_GenerativeAISampleState`; dòng `dynamicSchemeVariant` và `exactScheme` là phần thêm vào, phần gọi Gemini lược bỏ).

**Kết quả:** đặt ba scheme từ cùng seed `#FF6D00` vào ba `Theme` cạnh nhau với cùng một `FilledButton`: `tonalSpot` cho nút cam trầm, `fidelity` cho cam sáng gần màu yêu cầu, bản ghi đè đúng `#FF6D00`. Ghi đè `primary` là rời khỏi bảo đảm tương phản của thuật toán, nên phải tự đo contrast cặp `primary`/`onPrimary`. Màn "Color" của `material_3_demo` hiển thị đủ mọi vai trò của scheme sáng và tối từ seed đang chọn, còn Material Theme Builder (m3.material.io/theme-builder) giúp đội thiết kế và developer xem cùng một bảng trước khi chốt variant.

### 3. TextTheme và typography

`TextTheme` là thang chữ Material 3 gồm 15 kiểu, chia năm nhóm, mỗi nhóm ba cỡ `Large`, `Medium`, `Small`:

| Nhóm | Cỡ Large / Medium / Small (logical pixel) | Dùng cho |
|---|---|---|
| `display` | 57 / 45 / 36 | Con số lớn, màn hình chào |
| `headline` | 32 / 28 / 24 | Tiêu đề màn hình, tiêu đề lớn trên ảnh bìa |
| `title` | 22 / 16 / 14 | Tiêu đề thẻ, AppBar, mục danh sách |
| `body` | 16 / 14 / 12 | Nội dung; `bodyMedium` là chữ mặc định |
| `label` | 14 / 12 / 11 | Chữ trên nút, chip, nhãn nhỏ |

Cỡ chữ lấy từ `Typography.englishLike2021`. `TextTheme` trong `ThemeData` ghép từ hai phần: **màu và font theo nền tảng** (Roboto trên Android, font hệ thống Apple `CupertinoSystemText`/`CupertinoSystemDisplay` trên iOS và macOS; màu theo `colorScheme`), và **phần hình học** (cỡ, độ cao dòng, khoảng cách chữ) theo nhóm chữ viết `englishLike`, `dense` (Trung, Nhật, Hàn) hay `tall`, được ghép **lúc `Theme.of` chạy** theo `MaterialLocalizations` hiện tại (mục 4). `compass_app` chỉnh vài kiểu chữ theo bản Figma của nó:

```dart
// lib/ui/core/themes/theme.dart (rút gọn)
import 'package:material_ui/material_ui.dart';

import 'colors.dart';

abstract final class AppTheme {
  static const _textTheme = TextTheme(
    headlineLarge: TextStyle(fontSize: 32, fontWeight: FontWeight.w500),
    headlineSmall: TextStyle(fontSize: 18, fontWeight: FontWeight.w400), // chỉ đổi cỡ và độ đậm
    bodyMedium: TextStyle(fontSize: 16, fontWeight: FontWeight.w400),
    bodySmall: TextStyle(fontSize: 14, fontWeight: FontWeight.w400, color: AppColors.grey3),
  );

  static ThemeData lightTheme = ThemeData(
    colorScheme: AppColors.lightColorScheme, // ColorScheme viết tay, xem mục 4
    textTheme: _textTheme, // font, độ cao dòng, màu còn lại merge từ thang mặc định
    // fontFamily: '...', // nếu cần font riêng cho cả 15 kiểu; khai báo font trong pubspec học ở 3.2.2
  );
}
```

Chuyển thể từ `compass_app/app/lib/ui/core/themes/theme.dart`.

`textTheme` truyền vào **được merge** với thang mặc định, nên chỉ khai báo thuộc tính muốn đổi; kiểu không khai báo (`titleLarge`, `labelMedium`…) giữ nguyên mặc định M3. Gán `color` cố định trong `TextTheme` như `bodySmall` ở trên chỉ ổn khi màu đó đọc được trên cả nền sáng lẫn tối (sample chọn xám `grey3` vì lý do này). Khai báo font thuộc [3.2.2 Assets, Fonts and Images](assets_fonts_images.md); cỡ chữ theo trợ năng (`TextScaler`) thuộc [3.1.3 Responsive and Adaptive Layout](../widgets/responsive_adaptive_layout.md).

`Text` không khai báo `style` vẫn có kiểu vì widget `Material` (trong `Scaffold`, `Card`, `Dialog`…) bọc nội dung bằng `AnimatedDefaultTextStyle` với `textTheme.bodyMedium`. `Text` nằm ngoài mọi `Material` hiện chữ đỏ gạch chân kép vàng: style báo lỗi `_errorTextStyle` mà `MaterialApp` cố ý đặt.

### 4. Một widget lấy màu và chữ từ theme thế nào

Luồng trung tâm của bài: từ lúc `MaterialApp` chọn theme đến lúc một nút đổi màu khi người dùng bật dark mode.

#### Ví dụ: thẻ chuyến đi tự đổi màu theo dark mode

**Bài toán:** màn chủ của `compass_app` (app lên kế hoạch chuyến du lịch) liệt kê các chuyến đã đặt, mỗi chuyến có tên điểm đến, khoảng ngày và một nút mở lịch trình. Thẻ không được chứa màu cố định nào, và phải tự chuyển tối khi người dùng bật dark mode trong cài đặt hệ thống. Màu của app là hai `ColorScheme` đen trắng viết tay theo bản Figma, không sinh từ seed.

**Luồng chạy:**

1. `MaterialApp` chọn `ThemeData` theo `themeMode` và `MediaQuery.platformBrightnessOf`, rồi bọc cây con bằng `AnimatedTheme` → `Theme` → `_InheritedTheme`.
2. `BookingSummaryCard.build` gọi `Theme.of(context)`: tìm `_InheritedTheme` gần nhất và đăng ký thẻ làm dependent (cơ chế ở 3.1.2).
3. `Theme.of` trả bản đã localize: ghép phần hình học `TextTheme` theo `scriptCategory` của `MaterialLocalizations` (`ThemeData.localize`, có cache 5 phần tử).
4. Thẻ đọc vai trò: `Card` tự lấy nền `surfaceContainerLow`, tên chuyến dùng `titleLarge`, khoảng ngày dùng `bodyLarge` màu `onSurfaceVariant`.
5. `FilledButton` tìm style cho từng thuộc tính: `style` của nó, rồi `FilledButtonTheme.of(context)`, cuối cùng mặc định M3 (nền `colorScheme.primary`, chữ `labelLarge`). Các bước này cũng gọi `Theme.of`, nên nút cũng là dependent.
6. Người dùng bật dark mode. `platformBrightness` trong `MediaQuery` đổi; phần builder của `MaterialApp` (nằm dưới `MediaQuery` và đã đọc nó) build lại và chọn `darkTheme`.
7. `AnimatedTheme` nội suy bằng `ThemeData.lerp` trong `kThemeAnimationDuration` (200 ms), mỗi frame một `ThemeData` trung gian.
8. `updateShouldNotify` thấy `data` khác nên thẻ và nút build lại với màu mới; widget không gọi `Theme.of` thì không build lại vì theme.

```mermaid
sequenceDiagram
    participant OS as Hệ điều hành
    participant App as MaterialApp
    participant T as AnimatedTheme
    participant Card as BookingSummaryCard
    participant Btn as FilledButton
    App->>T: (1) Chọn ThemeData theo themeMode
    Card->>T: (2) Theme.of(context) → đăng ký dependent
    T-->>Card: (3) ThemeData đã localize TextTheme
    Note over Card: (4) Đọc surfaceContainerLow,<br/>titleLarge, bodyLarge, onSurfaceVariant
    Btn->>T: (5) style widget → FilledButtonTheme → mặc định M3
    OS->>App: (6) Bật dark mode → platformBrightness đổi
    App->>T: (7) Chọn darkTheme → lerp trong 200 ms
    T->>Card: (8) updateShouldNotify = true → build lại
    T->>Btn: (8) Build lại với primary mới
```

**Code:**

```dart
// lib/ui/core/themes/colors.dart (rút gọn)
import 'package:material_ui/material_ui.dart';

abstract final class AppColors {
  static const black1 = Color(0xFF101010);
  static const white1 = Color(0xFFFFF7FA);
  static const grey3 = Color(0xFFA4A4A4);
  static const red1 = Color(0xFFE74C3C);
  static const whiteTransparent = Color(0x4DFFFFFF); // Figma rgba(255, 255, 255, 0.3)
  static const blackTransparent = Color(0x4D000000);

  // Viết tay bằng constructor: chỉ 9 vai trò bắt buộc, vai trò còn lại lấy mặc định từ chúng.
  static const lightColorScheme = ColorScheme(
    brightness: Brightness.light,
    primary: AppColors.black1,
    onPrimary: AppColors.white1,
    secondary: AppColors.black1,
    onSecondary: AppColors.white1,
    surface: Colors.white,
    onSurface: AppColors.black1,
    error: Colors.white,
    onError: Colors.red,
  );

  static const darkColorScheme = ColorScheme(
    brightness: Brightness.dark,
    primary: AppColors.white1,
    onPrimary: AppColors.black1,
    secondary: AppColors.white1,
    onSecondary: AppColors.black1,
    surface: AppColors.black1,
    onSurface: Colors.white,
    error: Colors.black,
    onError: AppColors.red1,
  );
}
```

> [!NOTE]
> `compass_app` cố ý đặt `error` là trắng/đen và `onError` là đỏ (dùng cho chữ lỗi trên nền trang), **ngược** với quy ước chuẩn của Material 3 (`error` là nền đỏ, `onError` là chữ trắng). Trong app thật, nếu bạn tô nền nút phá huỷ bằng `colors.error` (như nút "Huỷ lịch" ở mục 5), hãy giữ `error` là màu đỏ và `onError` là màu tương phản đặt lên trên.

```dart
// lib/main.dart
import 'package:material_ui/material_ui.dart';

import 'ui/core/themes/theme.dart';
import 'ui/home/widgets/booking_summary_card.dart';

void main() => runApp(const MainApp());

class MainApp extends StatelessWidget {
  const MainApp({super.key});

  @override
  Widget build(BuildContext context) {
    // Sample dùng MaterialApp.router với go_router; phần theme giống hệt.
    return MaterialApp(
      theme: AppTheme.lightTheme, // (1) field static của AppTheme: ThemeData chỉ tạo một lần
      darkTheme: AppTheme.darkTheme, // (6) được chọn khi hệ thống ở chế độ tối
      themeMode: ThemeMode.system, // (1) (6) mặc định, sample ghi rõ cho dễ đọc
      home: Scaffold(
        body: Center(
          child: BookingSummaryCard(
            name: 'Alaska, North America',
            dates: '9 - 15 Jun',
            onOpen: () {},
          ),
        ),
      ),
    );
  }
}
```

```dart
// lib/ui/home/widgets/booking_summary_card.dart
import 'package:material_ui/material_ui.dart';

class BookingSummaryCard extends StatelessWidget {
  const BookingSummaryCard({
    super.key,
    required this.name,
    required this.dates,
    required this.onOpen,
  });

  final String name;
  final String dates;
  final VoidCallback onOpen;

  @override
  Widget build(BuildContext context) {
    final ThemeData theme = Theme.of(context); // (2) (3) đăng ký phụ thuộc, nhận ThemeData đã localize
    final ColorScheme colors = theme.colorScheme;
    final TextTheme text = theme.textTheme;

    return Card(
      // (4) không truyền color: Card tự lấy surfaceContainerLow từ theme
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          mainAxisSize: MainAxisSize.min,
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(name, style: text.titleLarge), // (4)
            Text(
              dates,
              style: text.bodyLarge?.copyWith(color: colors.onSurfaceVariant), // (4)
            ),
            const SizedBox(height: 12),
            FilledButton(
              onPressed: onOpen, // (5) không truyền style: dùng component theme hoặc mặc định M3
              child: const Text('Xem lịch trình'),
            ),
          ],
        ),
      ),
    );
    // (7) (8) không cần code: đổi theme thì AnimatedTheme và InheritedWidget tự build lại thẻ và nút
  }
}
```

Chuyển thể từ `compass_app/app/lib/ui/core/themes/colors.dart`, `compass_app/app/lib/main.dart` và widget `_Booking` trong `compass_app/app/lib/ui/home/widgets/home_screen.dart` (sample hiện mỗi chuyến bằng `InkWell`; ở đây đổi thành `Card` có nút để thấy cả component đọc theme).

**Kết quả:** ở chế độ sáng, thẻ nền trắng, tên chuyến và khoảng ngày gần đen `#101010`, nút nền đen chữ trắng ngà `#FFF7FA`. Bật dark mode trong cài đặt (không khởi động lại app): trong khoảng 200 ms nền thẻ chuyển `#101010`, chữ chuyển trắng, nút đảo thành nền trắng ngà chữ đen, dù code thẻ không có dòng nào về dark mode. Thẻ trắng nằm trên nền trang cũng trắng, chỉ tách nhau bằng bóng đổ: `ColorScheme` viết tay không khai báo `surfaceContainerLow` nên vai trò này lấy bằng `surface`, và `onSurfaceVariant` lấy bằng `onSurface` (ColorScheme sinh từ seed thì các vai trò này có tone riêng). Thuộc tính `TextTheme` có kiểu `TextStyle?`, nên code viết `text.bodyLarge?.copyWith(...)`; với `ThemeData` tạo bằng constructor chuẩn, 15 kiểu luôn có giá trị.

### 5. Component theme: style mặc định cho từng loại component

Mỗi component Material có một lớp `…ThemeData` nằm trong `ThemeData` (`filledButtonTheme`, `inputDecorationTheme`, `cardTheme`…), và nhiều component có thêm widget `…Theme` (một `InheritedTheme`) để đổi style cho một nhánh cây. Đây là cách **đổi mặc định của cả app** mà không bọc từng nút. Thứ tự tìm giá trị cho **từng thuộc tính** (theo `ButtonStyleButton`):

1. Tham số trực tiếp trên widget (`style:` của `FilledButton`).
2. Widget `FilledButtonTheme` gần nhất phía trên, nếu có.
3. Nếu không có widget đó: `ThemeData.filledButtonTheme`.
4. Mặc định Material 3, tính từ `colorScheme` và `textTheme`.

```mermaid
flowchart TD
    W{"(1) style của widget có giá trị?"} -->|có| R["Dùng giá trị đó"]
    W -->|không| T{"(2) có FilledButtonTheme phía trên?"}
    T -->|có| TS["Lấy style của FilledButtonTheme đó"]
    T -->|không| AT["(3) Lấy ThemeData.filledButtonTheme"]
    TS --> TV{"Thuộc tính có giá trị?"}
    AT --> TV
    TV -->|có| R
    TV -->|không| D["(4) Mặc định M3 từ colorScheme và textTheme"]
```

Hai điểm dễ hiểu sai:

- Bước 2 và 3 **thay thế nhau, không merge**: `FilledButtonTheme.of` trả style của widget `FilledButtonTheme` gần nhất, không có mới lấy `ThemeData.filledButtonTheme`. Một `FilledButtonTheme` cục bộ chỉ đặt `minimumSize` sẽ làm mất `shape` cấp app trong nhánh đó, trừ khi tự `merge`.
- Style là `WidgetStateProperty` (tên cũ `MaterialStateProperty`, đổi ở 3.22): giá trị có thể khác theo trạng thái `pressed`, `hovered`, `disabled`…; `FilledButton.styleFrom(...)` tạo sẵn property cho các trạng thái đó. Khi cần logic tinh hơn `styleFrom`, viết trực tiếp `WidgetStateProperty.resolveWith`:

```dart
final borderSide = WidgetStateProperty.resolveWith<BorderSide?>((states) {
  if (states.contains(WidgetState.disabled)) {
    return BorderSide(color: colors.outlineVariant);
  }
  if (states.contains(WidgetState.pressed)) {
    return BorderSide(color: colors.primary, width: 2);
  }
  return BorderSide(color: colors.outline);
});
```

`ThemeData.cardTheme`, `dialogTheme`, `tabBarTheme` nhận `CardThemeData`, `DialogThemeData`, `TabBarThemeData` (chuẩn hoá trong khoảng 3.27–3.35).

#### Ví dụ: chuẩn hoá nút và ô nhập cho toàn app đặt lịch

**Bài toán:** đội thiết kế yêu cầu mọi nút chính cao 48, bo góc 12, chữ đậm; mọi ô nhập có nền đặc, không viền. Nút "Huỷ lịch" là ngoại lệ màu đỏ, và thanh công cụ nhỏ trong màn lịch dùng nút thấp hơn.

**Luồng chạy:** (3) component theme cấp app khai báo một lần trong `ThemeData`; nút bình thường không truyền gì nên đi tới (3) hoặc (4); (1) nút "Huỷ lịch" ghi đè màu bằng `style:`; (2) thanh công cụ bọc `FilledButtonTheme` nhưng **merge** với style cấp app để giữ bo góc.

**Code:**

```dart
// lib/design_system/component_themes.dart
import 'package:material_ui/material_ui.dart';

ThemeData withComponentThemes(ThemeData base) {
  final ColorScheme colors = base.colorScheme;
  return base.copyWith(
    filledButtonTheme: FilledButtonThemeData( // (3) mặc định cấp app
      style: FilledButton.styleFrom(
        minimumSize: const Size(64, 48),
        shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
        textStyle: base.textTheme.labelLarge?.copyWith(fontWeight: FontWeight.w600),
      ),
    ),
    inputDecorationTheme: InputDecorationThemeData(
      filled: true,
      fillColor: colors.surfaceContainerHighest,
      border: OutlineInputBorder(
        borderRadius: BorderRadius.circular(12),
        borderSide: BorderSide.none,
      ),
    ),
  );
}
```

```dart
// lib/appointment/appointment_actions.dart
import 'package:material_ui/material_ui.dart';

class AppointmentActions extends StatelessWidget {
  const AppointmentActions({super.key, required this.onReschedule, required this.onCancel});

  final VoidCallback onReschedule;
  final VoidCallback onCancel;

  @override
  Widget build(BuildContext context) {
    final ColorScheme colors = Theme.of(context).colorScheme;
    // (2) theme cục bộ cho thanh công cụ: lấy style cấp app làm nền rồi chỉ đổi chiều cao
    final ButtonStyle compact = FilledButton.styleFrom(minimumSize: const Size(48, 36))
        .merge(FilledButtonTheme.of(context).style);

    return FilledButtonTheme(
      data: FilledButtonThemeData(style: compact),
      child: Row(
        children: [
          FilledButton(onPressed: onReschedule, child: const Text('Đổi giờ')), // (2) (4)
          const SizedBox(width: 8),
          FilledButton(
            style: FilledButton.styleFrom( // (1) ngoại lệ tại chỗ
              backgroundColor: colors.error,
              foregroundColor: colors.onError,
            ),
            onPressed: onCancel,
            child: const Text('Huỷ lịch'),
          ),
        ],
      ),
    );
  }
}
```

**Kết quả:** mọi `FilledButton` bo góc 12 mà không ai truyền `shape`. Trong thanh công cụ, hai nút cao 36 vẫn bo góc 12 nhờ `merge`; bỏ `.merge(...)` thì chúng quay về hình viên thuốc mặc định của M3. Nút "Huỷ lịch" màu `error`, vẫn đúng trong dark mode vì dùng vai trò.

### 6. ThemeExtension: token riêng của design system

Material 3 không có vai trò cho mọi thứ app cần (nền mờ của chip nhãn đặt trên ảnh, thang khoảng cách, màu biểu đồ). Nhét chúng vào vai trò không liên quan (dùng `tertiary` làm nền chip) làm sai nghĩa và vỡ khi scheme đổi. `ThemeExtension` (từ Flutter 3.0) là chỗ chính thức cho các token này:

```dart
// Chữ ký trong theme_data.dart
abstract class ThemeExtension<T extends ThemeExtension<T>> {
  const ThemeExtension();
  Object get type => T;
  ThemeExtension<T> copyWith();
  ThemeExtension<T> lerp(covariant ThemeExtension<T>? other, double t);
}
```

- `ThemeData(extensions: [...])` lưu extension vào map **khoá theo `Type`**, mỗi kiểu một instance; `Theme.of(context).extension<T>()` trả `T?`, `null` nếu theme hiện tại không đăng ký kiểu đó.
- `ThemeData.lerp` gọi `lerp` của từng extension khi `AnimatedTheme` chuyển theme, nên token riêng chuyển mượt cùng màu Material (extension chỉ có ở theme đích thì được thêm thẳng). `copyWith` tạo biến thể.

Widget đọc extension đi qua `Theme.of` nên cũng tự build lại khi theme đổi. Generic tự tham chiếu `T extends ThemeExtension<T>` và `covariant` xem [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md).

#### Ví dụ: chip nhãn điểm đến có màu riêng cho sáng và tối

**Bài toán:** thẻ điểm đến của `compass_app` hiện các nhãn ("Mountain", "Beach", "Hiking") dạng chip nền mờ đặt trên ảnh. Màu nền chip và màu chữ, icon do bản Figma chọn, không ứng với vai trò Material nào, khác nhau giữa sáng và tối, và phải chuyển mượt cùng phần còn lại khi đổi chế độ.

**Luồng chạy:**

1. `TagChipTheme extends ThemeExtension<TagChipTheme>` giữ `chipColor`, `onChipColor`, cài `copyWith` và `lerp`.
2. Đăng ký một instance vào `AppTheme.lightTheme` (nền trắng mờ 30%) và một instance khác vào `AppTheme.darkTheme` (nền đen mờ 30%).
3. `TagChip` gọi `Theme.of(context).extension<TagChipTheme>()`: lấy instance theo kiểu và đăng ký phụ thuộc theme. Thứ tự ưu tiên giống component theme: tham số của widget, rồi extension, cuối cùng một màu dự phòng.
4. Khi đổi chế độ, mỗi frame `ThemeData.lerp` gọi `TagChipTheme.lerp(other, t)`, chip build lại với màu trung gian.

```mermaid
sequenceDiagram
    participant Def as TagChipTheme
    participant TD as ThemeData
    participant AT as AnimatedTheme
    participant Chip as TagChip
    Def->>TD: (1) chipColor, onChipColor, có copyWith và lerp
    TD->>TD: (2) extensions của lightTheme và darkTheme
    Chip->>TD: (3) extension của TagChipTheme
    TD-->>Chip: (3) instance theo Type, có thể null
    AT->>TD: (4) ThemeData.lerp mỗi frame
    TD->>Def: (4) TagChipTheme.lerp(other, t)
    AT->>Chip: (4) build lại với màu trung gian
```

**Code:**

```dart
// lib/ui/core/ui/tag_chip.dart (phần ThemeExtension)
import 'package:material_ui/material_ui.dart';

import '../themes/colors.dart'; // AppColors dùng ở phần widget bên dưới

@immutable
class TagChipTheme extends ThemeExtension<TagChipTheme> { // (1)
  const TagChipTheme({required this.chipColor, required this.onChipColor});

  final Color chipColor;
  final Color onChipColor;

  @override
  TagChipTheme copyWith({Color? chipColor, Color? onChipColor}) {
    return TagChipTheme(
      chipColor: chipColor ?? this.chipColor,
      onChipColor: onChipColor ?? this.onChipColor,
    );
  }

  @override
  TagChipTheme lerp(TagChipTheme? other, double t) { // (4)
    if (other == null) return this;
    return TagChipTheme(
      chipColor: Color.lerp(chipColor, other.chipColor, t)!,
      onChipColor: Color.lerp(onChipColor, other.onChipColor, t)!,
    );
  }
}
```

```dart
// lib/ui/core/themes/theme.dart (phần extensions)
static ThemeData lightTheme = ThemeData(
  colorScheme: AppColors.lightColorScheme,
  textTheme: _textTheme,
  extensions: const [ // (2)
    TagChipTheme(chipColor: AppColors.whiteTransparent, onChipColor: Colors.white), // 0x4DFFFFFF
  ],
);

static ThemeData darkTheme = ThemeData(
  colorScheme: AppColors.darkColorScheme,
  textTheme: _textTheme,
  extensions: const [ // (2)
    TagChipTheme(chipColor: AppColors.blackTransparent, onChipColor: Colors.white), // 0x4D000000
  ],
);
```

```dart
// lib/ui/core/ui/tag_chip.dart (phần widget, rút gọn)
class TagChip extends StatelessWidget {
  const TagChip({super.key, required this.tag, this.chipColor, this.onChipColor});

  final String tag;
  final Color? chipColor;
  final Color? onChipColor;

  @override
  Widget build(BuildContext context) {
    final TagChipTheme? chipTheme = Theme.of(context).extension<TagChipTheme>(); // (3)
    final Color background = chipColor ?? chipTheme?.chipColor ?? AppColors.whiteTransparent; // (3)
    final Color foreground = onChipColor ?? chipTheme?.onChipColor ?? Colors.white; // (3)

    return DecoratedBox(
      decoration: BoxDecoration(
        color: background,
        borderRadius: BorderRadius.circular(10),
      ),
      child: Padding(
        padding: const EdgeInsets.symmetric(horizontal: 6, vertical: 3),
        child: Text(
          tag,
          style: Theme.of(context).textTheme.labelSmall?.copyWith(color: foreground),
        ),
      ),
    );
  }
}
```

Chuyển thể từ `compass_app/app/lib/ui/core/ui/tag_chip.dart` và `compass_app/app/lib/ui/core/themes/theme.dart`. Sample gốc khai báo `lerp(covariant ThemeExtension<TagChipTheme> other, double t)` với `if (other is! TagChipTheme) return this;`, constructor không `const`, và chip còn có icon theo nhãn cùng `BackdropFilter` làm mờ ảnh phía sau.

**Kết quả:** chế độ sáng, chip trên ảnh điểm đến nền trắng mờ chữ trắng; bật dark mode, nền chip chuyển dần sang đen mờ cùng lúc với nền màn hình. Màn chi tiết chuyến đi (`BookingHeader`) đặt chip trên nền `surface` chứ không trên ảnh, nên truyền thẳng `chipColor` (đảo: sáng dùng đen mờ, tối dùng trắng mờ) và `onChipColor: colorScheme.onSurface`; tham số thắng extension như bước 3. `TagChip` dùng `?.` kèm màu dự phòng nên quên đăng ký extension vào `darkTheme` không crash nhưng âm thầm ra màu dự phòng; viết `extension<TagChipTheme>()!` thì lỗi cấu hình lộ ra ngay lần đầu chuyển tối. Chọn cách nào là đánh đổi giữa an toàn lúc chạy và phát hiện lỗi sớm.

#### Custom Theme toàn app: `ThemeExtension` đa kiểu token vs `InheritedWidget` độc lập

Khi dựng **Custom Theme** cho cả sản phẩm, có hai con đường chính tùy mức độ phụ thuộc vào Material:

| Cách dựng Custom Theme | Khi nào chọn | Ưu / Nhược điểm |
|---|---|---|
| **Mở rộng `ThemeData` bằng `ThemeExtension`** *(90% dự án)* | App vẫn dùng `Scaffold`, `TextField`, `Dialog`, `NavigationBar` của Material, chỉ thêm màu ngữ nghĩa (`success`, `warning`), bo góc, khoảng cách riêng | Tận dụng sẵn `AnimatedTheme` (`lerp` mượt 200 ms), `themeMode`, component Material & trợ năng |
| **Tự dựng `AppTheme` bằng `InheritedWidget`** *(độc lập Material)* | Design system hoàn toàn riêng (game UI, brand siêu đặc thù, hệ widget tự viết trên `package:flutter/widgets.dart`) | Tách khỏi `material_ui`, kiểm soát 100% token; đổi lại phải tự viết component và tự animate nếu muốn chuyển mượt |

**1. Custom Design Tokens dùng chung bằng `ThemeExtension` (cả màu lẫn số đo `lerpDouble`):**

```dart
// lib/design_system/app_tokens.dart
import 'dart:ui' show lerpDouble;
import 'package:material_ui/material_ui.dart';

@immutable
class AppTokens extends ThemeExtension<AppTokens> {
  const AppTokens({
    required this.success,
    required this.warning,
    required this.cardRadius,
  });

  final Color success;
  final Color warning;
  final double cardRadius;

  static const light = AppTokens(
    success: Color(0xFF15803D),
    warning: Color(0xFFB45309),
    cardRadius: 12,
  );

  static const dark = AppTokens(
    success: Color(0xFF4ADE80),
    warning: Color(0xFFFBBF24),
    cardRadius: 12,
  );

  @override
  AppTokens copyWith({Color? success, Color? warning, double? cardRadius}) => AppTokens(
        success: success ?? this.success,
        warning: warning ?? this.warning,
        cardRadius: cardRadius ?? this.cardRadius,
      );

  @override
  AppTokens lerp(AppTokens? other, double t) {
    if (other == null) return this;
    return AppTokens(
      success: Color.lerp(success, other.success, t)!,
      warning: Color.lerp(warning, other.warning, t)!,
      cardRadius: lerpDouble(cardRadius, other.cardRadius, t)!, // Nội suy token kiểu double
    );
  }
}

// Đọc gọn ở bất kỳ widget nào:
extension AppTokensX on BuildContext {
  AppTokens get tokens => Theme.of(this).extension<AppTokens>()!;
}
// Dùng trong build: DecoratedBox(decoration: BoxDecoration(color: context.tokens.success, borderRadius: BorderRadius.circular(context.tokens.cardRadius)))
```

**2. Custom Theme độc lập không dùng `material_ui` (xây thẳng trên `InheritedWidget`):**

```dart
// lib/design_system/brand_theme.dart — Chỉ cần package:flutter/widgets.dart
import 'package:flutter/widgets.dart';

@immutable
class BrandThemeData {
  const BrandThemeData({required this.surface, required this.accent, required this.titleStyle});
  final Color surface;
  final Color accent;
  final TextStyle titleStyle;

  @override
  bool operator ==(Object other) =>
      other is BrandThemeData &&
      surface == other.surface &&
      accent == other.accent &&
      titleStyle == other.titleStyle;

  @override
  int get hashCode => Object.hash(surface, accent, titleStyle);
}

class BrandTheme extends InheritedWidget {
  const BrandTheme({super.key, required this.data, required super.child});
  final BrandThemeData data;

  static BrandThemeData of(BuildContext context) {
    final theme = context.dependOnInheritedWidgetOfExactType<BrandTheme>();
    assert(theme != null, 'Thiếu BrandTheme phía trên context này.');
    return theme!.data;
  }

  @override
  bool updateShouldNotify(BrandTheme oldWidget) => data != oldWidget.data;
}

// Bọc gốc app: BrandTheme(data: darkBrandTheme, child: WidgetsApp(...))
// Đọc trong widget con: final brand = BrandTheme.of(context);
```

### 7. Dark mode: theme, darkTheme và themeMode

Dark mode **không phải** "đảo màu" theme sáng: bạn cung cấp hai `ThemeData` độc lập (thường cùng seed, khác `brightness`) và `MaterialApp` chọn một trong `_themeBuilder`:

- Cần tối khi `themeMode` (mặc định `ThemeMode.system`) là `dark`, hoặc là `system` và `MediaQuery.platformBrightnessOf(context)` tối.
- Thứ tự: cần tối và đang tương phản cao (`MediaQuery.highContrastOf`; theo doc 3.50 chỉ được cập nhật trên iOS 13+ và Android API 34+) thì `highContrastDarkTheme`; cần tối thì `darkTheme`; tương phản cao thì `highContrastTheme`; còn lại `theme`, cuối cùng `ThemeData()`. Theme nào `null` thì bỏ qua.
- `MaterialApp` cũng đặt `SystemUiOverlayStyle` cho thanh trạng thái theo brightness của theme được chọn.

Phần chọn theme đọc `MediaQuery` nên chế độ `system` tự theo hệ điều hành. Muốn người dùng tự chọn thì giữ `ThemeMode` ở state phía trên `MaterialApp`.

#### Ví dụ: người dùng đổi chế độ sáng tối và màu seed lúc app đang chạy

**Bài toán:** `material_3_demo` cho người dùng đổi giữa sáng và tối, và chọn màu seed trong danh sách (M3 Baseline, Indigo, Blue, Teal…). Chọn xong, toàn app đổi ngay, không cần khởi động lại. Ở đây mở rộng phần chế độ thành ba lựa chọn: Sáng, Tối, Theo hệ thống.

**Luồng chạy:**

1. `State` của widget gốc giữ `ThemeMode` (khởi tạo `ThemeMode.system`) và `ColorSeed` đang chọn.
2. Người dùng chọn "Tối" trong `SegmentedButton` (hoặc chọn seed khác), callback `onThemeModeChanged(ThemeMode.dark)` được gọi.
3. Widget gốc `setState`, `MaterialApp` build lại với `themeMode` và hai `ThemeData` mới.
4. `_themeBuilder` chọn theme như trên.
5. `AnimatedTheme` chuyển dần, các dependent build lại như mục 4.

```mermaid
flowchart TD
    S1["(1) State giữ ThemeMode.system và ColorSeed"] --> U["(2) Người dùng chọn Tối hoặc seed khác"]
    U --> SS["(3) setState, MaterialApp build lại"]
    SS --> M{"(4) themeMode?"}
    M -->|light| L["Dùng theme"]
    M -->|dark| D["Dùng darkTheme, null thì theme"]
    M -->|system| P{"platformBrightness tối?"}
    P -->|có| D
    P -->|không| L
    L --> A["(5) AnimatedTheme chuyển dần, dependent build lại"]
    D --> A
```

**Code:**

```dart
// lib/main.dart
import 'package:material_ui/material_ui.dart';

import 'src/appearance_settings.dart';
import 'src/constants.dart'; // enum ColorSeed của sample: baseColor, indigo, blue, teal…

class App extends StatefulWidget {
  const App({super.key});

  @override
  State<App> createState() => _AppState();
}

class _AppState extends State<App> {
  ThemeMode _themeMode = ThemeMode.system; // (1)
  ColorSeed _colorSelected = ColorSeed.baseColor; // (1)

  void _handleThemeModeChange(ThemeMode mode) {
    setState(() => _themeMode = mode); // (3)
  }

  void _handleColorSelect(ColorSeed seed) {
    setState(() => _colorSelected = seed); // (3)
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      themeMode: _themeMode, // (4) MaterialApp tự chọn theme theo giá trị này
      theme: ThemeData(colorSchemeSeed: _colorSelected.color, brightness: Brightness.light),
      darkTheme: ThemeData(colorSchemeSeed: _colorSelected.color, brightness: Brightness.dark),
      home: AppearanceSettings(
        themeMode: _themeMode,
        colorSelected: _colorSelected,
        onThemeModeChanged: _handleThemeModeChange,
        onColorSelected: _handleColorSelect,
      ),
    );
  }
}
```

```dart
// lib/src/appearance_settings.dart
import 'package:material_ui/material_ui.dart';

import 'constants.dart';

class AppearanceSettings extends StatelessWidget {
  const AppearanceSettings({
    super.key,
    required this.themeMode,
    required this.colorSelected,
    required this.onThemeModeChanged,
    required this.onColorSelected,
  });

  final ThemeMode themeMode;
  final ColorSeed colorSelected;
  final ValueChanged<ThemeMode> onThemeModeChanged;
  final ValueChanged<ColorSeed> onColorSelected;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Giao diện')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            SegmentedButton<ThemeMode>(
              segments: const [
                ButtonSegment(value: ThemeMode.system, label: Text('Theo hệ thống')),
                ButtonSegment(value: ThemeMode.light, label: Text('Sáng')),
                ButtonSegment(value: ThemeMode.dark, label: Text('Tối')),
              ],
              selected: {themeMode},
              onSelectionChanged: (selection) => onThemeModeChanged(selection.first), // (2)
            ),
            const SizedBox(height: 16),
            Wrap(
              spacing: 8,
              children: [
                for (final ColorSeed seed in ColorSeed.values)
                  ChoiceChip(
                    avatar: Icon(Icons.circle, color: seed.color), // màu seed là dữ liệu cần hiển thị
                    label: Text(seed.label),
                    selected: seed == colorSelected,
                    onSelected: (_) => onColorSelected(seed), // (2)
                  ),
              ],
            ),
          ],
        ),
      ),
    ); // (5) không cần code: AnimatedTheme lo phần chuyển
  }
}
```

Chuyển thể từ `material_3_demo/lib/main.dart` và `material_3_demo/lib/src/constants.dart`. Sample gốc đảo sáng tối bằng một nút hai trạng thái (`_handleBrightnessChange(bool useLightMode)`), chọn seed qua menu trên thanh tiêu đề bằng chỉ số (`_handleColorSelect(int value)`), và có thêm lựa chọn màu từ ảnh (`ColorScheme.fromImageProvider`).

**Kết quả:** chọn "Tối" thì cả màn chuyển tối trong khoảng 200 ms; chọn "Theo hệ thống" thì app theo cài đặt máy, kể cả khi đổi lúc app đang mở; chọn Teal thì `primary`, các container và nền ngả xanh ngọc ở cả hai chế độ. `ThemeData` được tạo lại mỗi lần `App` build, chấp nhận được vì widget gốc chỉ build lại khi người dùng đổi lựa chọn. Sample `dynamic_theme` làm cùng việc bằng `ValueNotifier` và `AnimatedBuilder` thay cho `setState`. Lựa chọn mất khi tắt app: lưu xuống máy là việc của [6.1.1 SharedPreferences and Secure Storage](../../session_06/storage/preferences_secure_storage.md), đưa `ThemeMode` vào lớp state riêng là của [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md).

### 8. Override cục bộ: Theme với copyWith

Một vùng màn hình cần theme khác (khung xem trước bảng màu tối trong màn hình sáng, một banner nền tối): bọc vùng đó bằng `Theme(data: …)`, widget bên trong gọi `Theme.of` sẽ gặp `Theme` này trước.

- **Mở rộng theme cha** bằng `Theme.of(context).copyWith(...)`: giữ font, component theme, extension, chỉ đổi phần cần đổi. Cách tài liệu chính thức khuyên dùng.
- **Theme độc lập** bằng `ThemeData(...)` mới: bỏ qua hoàn toàn theme app, kể cả font và extension; hiếm khi là điều bạn muốn.
- **Chỉ một loại component**: dùng widget component theme (`FilledButtonTheme`…) như mục 5.

Trong `build`, widget `Theme` còn bọc `CupertinoTheme` (dựng từ theme Material nếu không có theme Cupertino riêng), `IconTheme` và `DefaultSelectionStyle`, nên icon và widget Cupertino bên trong cũng đổi theo.

#### Ví dụ: xem trước bảng màu tối ngay trong màn hình sáng

**Bài toán:** màn "Color" của `material_3_demo` hiển thị cả "Light ColorScheme" và "Dark ColorScheme" sinh từ seed đang chọn, trong khi app vẫn ở chế độ sáng. Khung xem trước tối phải có nền, chữ và nút đúng scheme tối, mà không truyền màu tay cho từng widget con.

**Code:**

```dart
// lib/src/scheme.dart (rút gọn)
import 'package:material_ui/material_ui.dart';

class SchemePreview extends StatelessWidget {
  const SchemePreview({super.key, required this.label, required this.scheme});

  final String label;
  final ColorScheme scheme;

  @override
  Widget build(BuildContext context) {
    final ThemeData theme = Theme.of(context); // theme của app (đang sáng)

    return Theme(
      data: theme.copyWith(colorScheme: scheme), // giữ font, component theme, extension
      child: Builder( // context mới nằm DƯỚI Theme vừa tạo
        builder: (context) {
          final ThemeData preview = Theme.of(context); // trả theme của khung xem trước
          return Container(
            decoration: BoxDecoration(
              color: preview.colorScheme.surface,
              borderRadius: BorderRadius.circular(12),
            ),
            padding: const EdgeInsets.all(16),
            child: Row(
              children: [
                Expanded(
                  child: Text(
                    label,
                    style: preview.textTheme.titleMedium?.copyWith(color: preview.colorScheme.onSurface),
                  ),
                ),
                FilledButton(onPressed: () {}, child: const Text('Primary')),
              ],
            ),
          );
        },
      ),
    );
  }
}
```

```dart
// lib/src/color_palettes_screen.dart (phần dùng SchemePreview)
final Color seed = Theme.of(context).colorScheme.primary;
final ColorScheme darkScheme = ColorScheme.fromSeed(seedColor: seed, brightness: Brightness.dark);

SchemePreview(label: 'Dark ColorScheme', scheme: darkScheme);
```

Chuyển thể từ `material_3_demo/lib/src/scheme.dart` và `material_3_demo/lib/src/color_palettes_screen.dart`. Sample gốc là `StatefulWidget` nhận thêm `brightness`, `contrast`, `colorMatch`, và bên trong là lưới ô màu cho từng vai trò chứ không có nút; nó không cần `Builder` vì tô nền và chữ thẳng bằng biến `scheme` nhận qua tham số. Nút `FilledButton` ở đây được thêm vào để thấy widget con tự gọi `Theme.of` nhận theme mới.

**Kết quả:** khung "Dark ColorScheme" nền tối chữ sáng, nút "Primary" màu primary nhạt của scheme tối, giữa màn hình sáng. Bỏ `Builder` và dùng `theme` để tô `Container` thì nền là `surface` **sáng** của theme cha, vì `context` của `SchemePreview` nằm trên `Theme` vừa tạo (lỗi context phân tích ở [3.1.2 InheritedWidget](../widgets/inherited_widget.md)). Gọi `fromSeed` trong `build` chấp nhận được vì màn này ít build lại (sample cũng làm vậy); vùng build thường xuyên thì tính sẵn scheme.

### 9. Cupertino: CupertinoApp, CupertinoThemeData và màu động

Cupertino là bộ widget theo Human Interface Guidelines của Apple. Theme của nó nhỏ hơn Material nhiều:

| `CupertinoThemeData` | Ý nghĩa |
|---|---|
| `brightness` | `null` thì theo độ sáng hệ thống |
| `primaryColor`, `primaryContrastingColor` | Màu nhấn (nút, link, tab đang chọn) và màu tương phản với nó |
| `textTheme` (`CupertinoTextThemeData`) | `textStyle`, `actionTextStyle`, `navTitleTextStyle`, `navLargeTitleTextStyle`, `tabLabelTextStyle`, `pickerTextStyle`… |
| `barBackgroundColor`, `scaffoldBackgroundColor` | Nền thanh điều hướng và nền trang |
| `applyThemeToAll` | Áp `primaryColor` cho cả những chỗ mặc định dùng màu hệ thống |

Không có `ColorScheme`, thang chữ 15 kiểu, component theme hay `ThemeExtension`. Đổi lại có **màu động**: `CupertinoColors.label`, `CupertinoColors.systemBlue`… là `CupertinoDynamicColor`, chứa sẵn biến thể sáng, tối, tương phản cao và nền nâng (elevated). `CupertinoTheme.of(context)` trả theme đã `resolveFrom(context)`; màu tự khai báo hoặc lấy từ `CupertinoColors` thì gọi `CupertinoDynamicColor.resolve(color, context)` trong `build` để tự chọn đúng biến thể theo brightness hiện tại:

```dart
const cardBg = CupertinoDynamicColor.withBrightness(
  color: Color(0xFFFFFFFF),     // sáng
  darkColor: Color(0xFF1C1C1E), // tối
);

// Trong build(BuildContext context):
Container(color: CupertinoDynamicColor.resolve(cardBg, context));
```

Vì vậy `CupertinoApp` không có `darkTheme`.

Hai hệ theme nối nhau: trong `MaterialApp`, `Theme` đặt sẵn `CupertinoTheme` dựng từ theme Material, nên `CupertinoSwitch`, `CupertinoDatePicker` lấy primary của Material (muốn khác thì dùng `ThemeData.cupertinoOverrideTheme`); ngược lại, `Theme.of` trong `CupertinoApp` trả `ThemeData` dựng từ theme Cupertino, nên widget Material lẻ không mang màu tím mặc định.

`platform_design` (app nghe nhạc dựng cả hai phong cách trong một `MaterialApp`) không muốn widget Cupertino ăn theo màu Material, nên đặt một `CupertinoTheme` riêng trong `MaterialApp.builder`, nằm dưới `Theme` của app:

```dart
// lib/main.dart (rút gọn)
import 'package:cupertino_ui/cupertino_ui.dart';
import 'package:material_ui/material_ui.dart';

MaterialApp(
  title: 'Adaptive Music App',
  darkTheme: ThemeData.dark(),
  builder: (context, child) {
    return CupertinoTheme(
      // Widget Cupertino bên dưới tìm thấy CupertinoTheme này trước bản dựng từ theme Material,
      // nên dùng mặc định Cupertino (primaryColor là CupertinoColors.systemBlue).
      data: const CupertinoThemeData(),
      child: Material(child: child),
    );
  },
  home: const PlatformAdaptingHomePage(),
);
```

Chuyển thể từ `platform_design/lib/main.dart`.

App chỉ dùng Cupertino thì đặt theme ở `CupertinoApp`. `cupertino_gallery` (bộ sưu tập widget Cupertino) cho người dùng bật dark mode và kéo thanh cỡ chữ trong màn Settings; theme được dựng lại từ hai giá trị đó:

```dart
// lib/main.dart (rút gọn)
import 'package:cupertino_ui/cupertino_ui.dart'; // dự án dưới Flutter 3.47: package:flutter/cupertino.dart

class _CupertinoGalleryAppState extends State<CupertinoGalleryApp> {
  bool _isDarkMode = false; // sample giữ ThemeMode, đổi qua CupertinoSwitch trong SettingsPage
  double _textSize = 1.0; // 0.5 đến 1.5, đổi qua CupertinoSlider

  @override
  Widget build(BuildContext context) {
    final baseTheme = CupertinoThemeData(
      brightness: _isDarkMode ? Brightness.dark : Brightness.light, // để null thì theo hệ thống
    );
    final textTheme = baseTheme.textTheme.copyWith(
      textStyle: baseTheme.textTheme.textStyle.copyWith(fontSize: 14 * _textSize),
      navTitleTextStyle: baseTheme.textTheme.navTitleTextStyle.copyWith(fontSize: 17 * _textSize),
      navLargeTitleTextStyle: baseTheme.textTheme.navLargeTitleTextStyle.copyWith(fontSize: 34 * _textSize),
    );
    return CupertinoApp(
      title: 'Cupertino Gallery',
      theme: baseTheme.copyWith(textTheme: textTheme), // CupertinoThemeData cũng immutable, đổi bằng copyWith
      home: GalleryHome(
        isDarkMode: _isDarkMode,
        textSize: _textSize,
        onThemeChange: (isDark) => setState(() => _isDarkMode = isDark),
        onTextSizeChange: (size) => setState(() => _textSize = size),
      ),
    );
  }
}
```

Chuyển thể từ `cupertino_gallery/lib/main.dart` (sample nhân `_textSize` cho tám kiểu chữ của `CupertinoTextThemeData`, mọi kiểu trừ `actionSmallTextStyle`; sample dùng `ThemeMode` của Material nên import thêm `material_ui`, ở đây đổi thành `bool` để chỉ cần `cupertino_ui`).

Sample khởi tạo `_themeMode = ThemeMode.system` nhưng chỉ đổi nó thành `Brightness.dark` khi bằng `ThemeMode.dark`, nên luôn truyền `brightness` cụ thể: lúc mở app giao diện sáng dù máy đang tối; muốn theo hệ thống khi người dùng chưa chọn thì để `brightness: null`. Không cần `darkTheme`: `CupertinoColors.label`, `CupertinoColors.systemBlue` và màu nền mặc định là `CupertinoDynamicColor`, tự lấy biến thể tối khi `brightness` là `dark`.

### 10. Phong cách adaptive theo nền tảng

"Adaptive" ở mức styling là trông và cư xử đúng thói quen từng nền tảng; bố cục theo kích thước và kiểu input thuộc [3.1.3 Responsive and Adaptive Layout](../widgets/responsive_adaptive_layout.md).

**Material tự thích nghi một phần qua `ThemeData.platform`** (mặc định `defaultTargetPlatform`), theo source 3.50:

- Typography: font hệ thống Apple trên iOS và macOS, Roboto trên Android.
- Chuyển trang: Android dùng `PredictiveBackPageTransitionsBuilder`; iOS, macOS dùng `CupertinoPageTransitionsBuilder` (trượt từ phải, vuốt cạnh để quay lại); Windows, Linux dùng `ZoomPageTransitionsBuilder`.
- Hiệu ứng chạm: `InkSparkle` trên Android (không phải web), `InkRipple` nơi khác. Desktop dùng `visualDensity` gọn hơn và `MaterialTapTargetSize.shrinkWrap`.

**Constructor `.adaptive`** chọn widget Cupertino trên iOS và macOS, Material ở nơi khác: `Switch.adaptive`, `Slider.adaptive`, `Checkbox.adaptive`, `Radio.adaptive`, `CircularProgressIndicator.adaptive`, `AlertDialog.adaptive` (kèm `showAdaptiveDialog`), `Icons.adaptive.share`… Riêng `Switch` tuỳ biến được thêm qua `ThemeData.adaptations` (`Adaptation<SwitchThemeData>`).

Ba chiến lược, chi phí tăng dần:

1. **Material ở mọi nơi, chỉnh theo nền tảng**: một `MaterialApp`, `.adaptive` cho switch, dialog, loading; phần lớn app chọn cách này.
2. **Design system riêng của app** trên `ThemeData` (như `compass_app` ở Ví dụ thực tế): giống nhau mọi nền tảng, chỉ chuyển trang và cử chỉ back theo nền tảng.
3. **Hai cây UI** (`MaterialApp` cho Android, `CupertinoApp` cho iOS): "native" nhất nhưng gần gấp đôi chi phí UI và test. `platform_design` là bản nhẹ hơn: một `MaterialApp`, nhưng `PlatformWidget` dựng `Scaffold` có `Drawer` trên Android và `CupertinoTabScaffold` có tab bar dưới đáy trên iOS, dùng chung nội dung từng tab.

Muốn xem giao diện iOS khi chạy trên Android, đặt `ThemeData(platform: TargetPlatform.iOS)` lúc phát triển.

### 11. Material và Cupertino tách khỏi framework: material_ui và cupertino_ui

Material và Cupertino từng nằm trong framework (`package:flutter/material.dart`, `package:flutter/cupertino.dart`), nên mọi bản sửa hay component mới phải chờ bản stable (khoảng 3 tháng một lần), và nâng SDK cũng kéo theo thay đổi giao diện. Issue tổng flutter/flutter#101479 "Move the material and cupertino packages outside of Flutter" mở từ 4/2022. Trạng thái tính đến 11/2026:

| Thời điểm | Sự kiện |
|---|---|
| 7/4/2026 | Đóng băng mọi đóng góp vào Material và Cupertino trong repo flutter/flutter |
| Flutter 3.44 (5/2026) | Bản stable đầu tiên mang code Material và Cupertino đã đóng băng |
| Flutter 3.47 (8/2026) | `material_ui` và `cupertino_ui` 1.0.0 lên pub.dev ngày 12/8/2026, là bản sao đúng code đã đóng băng; app tự chọn chuyển (opt-in) bằng `dart fix` |
| Flutter 3.50 (11/2026) | `package:flutter/material.dart`, `package:flutter/cupertino.dart` và các delegate Material/Cupertino của `flutter_localizations` mang `@Deprecated` (thông điệp ghi "deprecated after v3.47.0-0.0.pre", nhưng các bản stable 3.47.x chưa có annotation); template `flutter create` thêm `material_ui: ^1.1.0` vào pubspec và import `material_ui` |
| Chưa công bố | Ngày gỡ hẳn hai thư viện khỏi framework |

Hai package theo semantic versioning, phát hành theo nhịp riêng (dự kiến hằng tuần) và yêu cầu Flutter 3.47 trở lên. Chúng đã đi xa hơn bản đóng băng: changelog `material_ui` có enum `StyleVariant` cho Material 3 và Material 3 Expressive (1.2.0), Expressive cho `IconButton` (1.5.0) và `ElevatedButton` (1.11.0). **Tính năng Material mới chỉ có trong `material_ui`.**

Ảnh hưởng tới app:

- **Thêm dependency, đổi import, API giữ nguyên.** Các sample trong flutter/samples dùng ở bài này (nhánh `main`) đều đã import `material_ui` và `cupertino_ui`. Thêm `material_ui` (và `cupertino_ui` nếu dùng widget Cupertino) vào `dependencies`. Theo hướng dẫn migrate chính thức, tên symbol và class không đổi, chỉ khác thư viện chứa chúng. Template 3.50 vẫn giữ `uses-material-design: true` (đóng gói font Material Icons).
- **Widget nền tảng không đổi.** `package:flutter/widgets.dart` vẫn trong framework; code chỉ dùng widget nền tảng không cần `material_ui`.
- **Hai thư viện là hai kiểu khác nhau.** `ColorScheme` của `package:flutter/material.dart` và của `package:material_ui` là hai class khác nhau. Trộn import, hoặc dùng package chưa migrate có API công khai nhận `ThemeData`, `ColorScheme`, `TextTheme`, sẽ gây lỗi kiểu.
- **Localization có bẫy.** Delegate Material và Cupertino chuyển vào package mới (`GlobalMaterialLocalizations.delegates` của `material_ui` gồm cả Cupertino và Widgets). Bản cùng tên trong `flutter_localizations` bị deprecate ở 3.50 và phục vụ kiểu `MaterialLocalizations` cũ, còn hằng `AppLocalizations.localizationsDelegates` do gen-l10n 3.50 sinh ra vẫn trỏ bản cũ, nên dùng nó trong app đã migrate có thể làm date picker quay về tiếng Anh. `compass_app` tránh trùng tên bằng `import 'package:flutter_localizations/flutter_localizations.dart' hide GlobalMaterialLocalizations;` để `GlobalMaterialLocalizations.delegate` chắc chắn là bản của `material_ui`. Cách khai báo đúng ở [3.2.3 Localization and Internationalization](localization_i18n.md).
- **Package chưa migrate** nhưng chỉ đọc theme lúc chạy (`Theme.of`, `MaterialLocalizations.of`) dùng được nhờ `MaterialUiCompatibilityBridge` đặt trong `MaterialApp.builder`: nó dựng `ThemeData` và localization kiểu cũ cho cây con. Bridge không sửa được lỗi kiểu ở chữ ký API, và bản thân nó cũng mang `@Deprecated` vì chỉ là công cụ tạm thời.
- **Dự án dưới Flutter 3.47** không dùng được `material_ui` và không nhận cảnh báo deprecated: giữ `package:flutter/material.dart`, migrate khi nâng SDK.
- **Tác giả package**: hướng dẫn chính thức khuyên coi việc chuyển sang thư viện mới là tăng major version, vì với người dùng đó là thay đổi phá vỡ.

Cách migrate một app:

```yaml
# pubspec.yaml (Flutter 3.47 trở lên)
dependencies:
  flutter:
    sdk: flutter
  material_ui: ^1.1.0 # template flutter create 3.50 thêm sẵn
  cupertino_ui: ^1.1.0 # chỉ khi dùng widget Cupertino

flutter:
  uses-material-design: true
```

```bash
# Flutter 3.47 trở lên
dart fix --apply --code=migrate_design_widgets
# Nếu dart fix không tự thêm package vào pubspec:
flutter pub add material_ui
flutter pub add cupertino_ui
dart fix --apply
```

```dart
// Trước
import 'package:flutter/cupertino.dart';
import 'package:flutter/material.dart';

// Sau
import 'package:cupertino_ui/cupertino_ui.dart';
import 'package:material_ui/material_ui.dart';
```

```dart
// lib/main.dart: còn dependency chưa migrate, chỉ đọc Theme.of lúc chạy
MaterialApp(
  theme: AppTheme.light,
  builder: (context, child) => MaterialUiCompatibilityBridge(child: child!),
  home: const HomeScreen(),
);
```

> [!WARNING]
> Lộ trình cho team dưới Flutter 3.47: nâng SDK lên 3.50, chạy `dart fix`, rà package bên thứ ba chưa migrate, dùng bridge trong thời gian chờ. Đừng đợi tới khi framework gỡ hẳn thư viện cũ, lúc đó mọi package chưa migrate sẽ hỏng cùng lúc.

## Ví dụ thực tế

### Design system của compass_app trên ThemeData

**Bài toán:** `compass_app` là app lên kế hoạch chuyến du lịch có thiết kế riêng từ Figma: đen trắng thay vì bảng màu sinh từ seed, cỡ chữ riêng, chip nhãn nền mờ trên ảnh, lề màn hình rộng hơn trên màn lớn; app theo sáng tối của hệ thống. Mọi quyết định thị giác nằm trong `lib/ui/core/themes/`, để developer viết màn hình mới không phải nhớ mã màu hay số pixel nào.

**Luồng dựng theme:**

1. `AppColors` (`colors.dart`) giữ màu gốc từ Figma và dựng hai `ColorScheme` bằng constructor (mục 4), không `fromSeed`, vì thiết kế đã chốt từng màu.
2. `AppTheme` (`theme.dart`) dùng chung một `TextTheme` cho cả hai chế độ (mục 3).
3. Thêm component theme: `inputDecorationTheme` cho chữ gợi ý của ô tìm kiếm.
4. Gắn `ThemeExtension` `TagChipTheme` với instance khác nhau cho sáng và tối (mục 6).
5. `MaterialApp.router` nhận `lightTheme`, `darkTheme`, `ThemeMode.system`; mỗi `ThemeData` là field static, tạo một lần.
6. Khoảng cách không đi qua theme: `Dimens.of(context)` (`dimens.dart`) chọn bộ số cho mobile hoặc desktop theo chiều rộng màn hình.
7. Widget đọc vai trò qua `Theme.of(context)` và khoảng cách qua `Dimens.of(context)`.

```mermaid
flowchart TD
    C["(1) AppColors<br/>ColorScheme sáng & tối"] --> TT["(2) TextTheme dùng chung"]
    TT --> CT["(3) inputDecorationTheme"]
    CT --> EX["(4) ThemeExtension<br/>TagChipTheme"]
    EX --> APP["(5) MaterialApp.router<br/>light, dark, system"]
    APP --> W["(7) Widget đọc Theme.of & Dimens.of"]
    D["(6) Dimens.of<br/>mobile hoặc desktop"] --> W
```

**Code:**

```dart
// lib/ui/core/themes/theme.dart
import 'package:material_ui/material_ui.dart';

import '../ui/tag_chip.dart';
import 'colors.dart';

abstract final class AppTheme {
  static const _textTheme = TextTheme( // (2) rút gọn, đủ bản ở mục 3
    headlineLarge: TextStyle(fontSize: 32, fontWeight: FontWeight.w500),
    headlineSmall: TextStyle(fontSize: 18, fontWeight: FontWeight.w400),
    bodyLarge: TextStyle(fontSize: 18, fontWeight: FontWeight.w400),
    bodySmall: TextStyle(fontSize: 14, fontWeight: FontWeight.w400, color: AppColors.grey3),
  );

  static const _inputDecorationTheme = InputDecorationThemeData( // (3)
    hintStyle: TextStyle(
      color: AppColors.grey3, // grey3 đọc được trên cả nền sáng và tối
      fontSize: 18.0,
      fontWeight: FontWeight.w400,
    ),
  );

  static ThemeData lightTheme = ThemeData( // (5)
    brightness: Brightness.light,
    colorScheme: AppColors.lightColorScheme, // (1)
    textTheme: _textTheme,
    inputDecorationTheme: _inputDecorationTheme,
    extensions: const [ // (4)
      TagChipTheme(chipColor: AppColors.whiteTransparent, onChipColor: Colors.white),
    ],
  );

  static ThemeData darkTheme = ThemeData( // (5)
    brightness: Brightness.dark,
    colorScheme: AppColors.darkColorScheme, // (1)
    textTheme: _textTheme,
    inputDecorationTheme: _inputDecorationTheme,
    extensions: const [ // (4)
      TagChipTheme(chipColor: AppColors.blackTransparent, onChipColor: Colors.white),
    ],
  );
}
```

```dart
// lib/ui/core/themes/dimens.dart (rút gọn)
import 'package:material_ui/material_ui.dart';

abstract final class Dimens {
  const Dimens();

  static const paddingHorizontal = 20.0; // khoảng cách chung giữa các phần tử
  static const paddingVertical = 24.0;

  double get paddingScreenHorizontal; // lề hai bên màn hình, khác nhau theo bộ
  double get paddingScreenVertical;

  EdgeInsets get edgeInsetsScreenHorizontal =>
      EdgeInsets.symmetric(horizontal: paddingScreenHorizontal);

  static const Dimens desktop = _DimensDesktop(); // lề 100 / 64
  static const Dimens mobile = _DimensMobile(); // lề 20 / 24

  // (6) chọn theo chiều rộng màn hình, không theo theme
  factory Dimens.of(BuildContext context) =>
      switch (MediaQuery.sizeOf(context).width) {
        > 600 && < 840 => desktop,
        _ => mobile,
      };
}
```

```dart
// lib/ui/booking/widgets/booking_header.dart (rút gọn phần tiêu đề)
class _Headline extends StatelessWidget {
  const _Headline({required this.booking});

  final Booking booking;

  @override
  Widget build(BuildContext context) {
    final TextTheme text = Theme.of(context).textTheme; // (7)
    return Padding(
      padding: Dimens.of(context).edgeInsetsScreenHorizontal, // (7)
      child: Column(
        mainAxisSize: MainAxisSize.min,
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(booking.destination.name, style: text.headlineLarge), // (7) cỡ 32 từ AppTheme
          Text(
            dateFormatStartEnd(DateTimeRange(start: booking.startDate, end: booking.endDate)),
            style: text.headlineSmall,
          ),
        ],
      ),
    );
  }
}
```

Chuyển thể từ `compass_app/app/lib/ui/core/themes/theme.dart`, `dimens.dart` và `compass_app/app/lib/ui/booking/widgets/booking_header.dart`. Sample viết `const InputDecorationTheme(...)`; `ThemeData` vẫn nhận kiểu này (tham số có kiểu `Object?`) nhưng lưu thành `InputDecorationThemeData`, nên code mới nên dùng thẳng `InputDecorationThemeData` như mục 5. Lớp con `_DimensMobile`, `_DimensDesktop` chỉ khai báo con số (lề ngang, lề dọc, cỡ ảnh đại diện) nên lược bỏ; sample còn có getter `edgeInsetsScreenSymmetric`, và `_Headline` gốc dùng getter này.

**Kết quả:** màn chủ và màn chuyến đi theo đúng đen trắng của bản Figma; bật dark mode thì nền chuyển `#101010`, chữ trắng, chip nhãn chuyển nền đen mờ, tất cả chuyển mượt cùng nhau. Đổi thiết kế chỉ phải sửa trong `ui/core/themes/`; luật code review: ngoài thư mục này không có `Color(0x` hay số pixel khoảng cách viết tay. `compass_app` gọi thẳng `Theme.of(context)`; nhiều design system thêm extension trên `BuildContext` làm điểm truy cập ngắn (getter bên trong vẫn gọi `Theme.of` nên vẫn đăng ký phụ thuộc):

```dart
extension ThemeContextX on BuildContext {
  ColorScheme get colors => Theme.of(this).colorScheme;
  TextTheme get textTheme => Theme.of(this).textTheme;
  TagChipTheme? get tagChipTheme => Theme.of(this).extension<TagChipTheme>();
}
```

Ba đánh đổi đáng chú ý của cách sample làm:

- **`ColorScheme` viết tay** giữ đúng từng màu thiết kế, nhưng vai trò không khai báo (`surfaceContainer*`, `outlineVariant`, `primaryContainer`…) lấy bằng `surface`, `onSurface`, `primary`, nên component M3 dùng các vai trò đó (`Card`, `NavigationBar`, ô nhập `filled`) gần như cùng màu nền. Cần nhiều tầng nền thì khai báo thêm vai trò, hoặc sinh bằng `fromSeed` rồi ghi đè `primary`, `surface` (mục 2).
- **Khoảng cách là class thường chọn theo `MediaQuery`**, không phải `ThemeExtension`, vì nó đổi theo kích thước màn hình chứ không theo sáng tối hay brand; `ThemeExtension` chỉ đáng khi token đổi theo theme. Lưu ý điều kiện của sample chỉ chọn `desktop` khi chiều rộng trong khoảng 600 đến 840, màn rộng hơn lại dùng `mobile`; muốn mọi màn rộng hơn 600 dùng `desktop` thì viết `> 600 => desktop`. Breakpoint học ở [3.1.3 Responsive and Adaptive Layout](../widgets/responsive_adaptive_layout.md).
- **Không có theme tương phản cao.** Muốn hỗ trợ Increase Contrast (iOS 13+, Android API 34+) thì thêm `highContrastTheme`, `highContrastDarkTheme`; với scheme từ seed chỉ cần `contrastLevel: 1.0`, với scheme viết tay phải tự chọn bộ màu.

### Các bài toán thường gặp khác

- **White-label nhiều brand.** Đổi `AppColors` thành một `BrandConfig` (hai `ColorScheme` hoặc seed, font, `TagChipTheme` riêng) và `AppTheme.forBrand(config, brightness)`; brand do flavor quyết định (`compass_app` đã tách entrypoint `main_development.dart`, `main_staging.dart` cho môi trường; flavor học ở [12.1.1 Flavors and Environments](../../session_12/release/flavors_environments.md)). Widget không đổi vì chỉ đọc vai trò.
- **Dynamic color có fallback.** Bọc `MaterialApp` bằng `DynamicColorBuilder`: có scheme động (Android 12+) thì dùng `lightDynamic.harmonized()`, không thì scheme từ seed. Màu riêng trong `ThemeExtension` (màu biểu đồ, màu trạng thái) nên `harmonizeWith(colorScheme.primary)` để không lạc tông mà vẫn giữ nghĩa.
- **App lớn chuyển sang material_ui.** Chạy `dart fix` (mục 11) trong PR riêng, không trộn thay đổi giao diện; liệt kê dependency còn import `package:flutter/material.dart`, dùng bridge cho package chỉ đọc theme lúc chạy, thay hoặc chờ package có API công khai nhận `ThemeData`.

## So sánh với các cách tiếp cận khác

**So với `MaterialTheme` của Jetpack Compose.** Cùng hiện thực Material 3 nên khái niệm gần như trùng, khác ở cơ chế và mức "tự động". Đối chiếu với [9.4.1 Material Design Theme](../../../../knowledge/android/docs/jetpack_compose_ui/theming/material_design_theme.md) và [9.4.2 Custom Theme](../../../../knowledge/android/docs/jetpack_compose_ui/theming/custom_theme.md):

| Khía cạnh | Compose | Flutter |
|---|---|---|
| Đặt theme vào cây | Composable `MaterialTheme(colorScheme, typography, shapes)` | `MaterialApp(theme: ThemeData)` hoặc widget `Theme` |
| Đọc theme | `MaterialTheme.colorScheme.primary` (CompositionLocal) | `Theme.of(context).colorScheme.primary` (InheritedWidget) |
| Dark mode | Tự chọn scheme với `isSystemInDarkTheme()` | `theme`, `darkTheme`, `themeMode`; `MaterialApp` tự chọn |
| Chuyển theme | Đổi ngay, muốn mượt phải tự animate | `AnimatedTheme` tự nội suy 200 ms |
| Dynamic color | `dynamicLightColorScheme(context)` có sẵn | Package `dynamic_color` |
| Shape | Có `Shapes` scale | Không có shape scale; shape đặt trong từng component theme |
| Style mặc định cho mọi nút | Không có component theme; viết composable bọc hoặc truyền `ButtonDefaults` | `filledButtonTheme` và các component theme khác trong `ThemeData` |
| Token riêng | Data class + `CompositionLocal` riêng | `ThemeExtension` (có `lerp`) hoặc `InheritedWidget` riêng |

Điểm dễ vấp cho dev Compose: Flutter **có** component theme toàn cục, nên đừng vội viết `AppPrimaryButton` bọc `FilledButton` chỉ để đặt bo góc; ngược lại, không có shape scale nên bo góc thống nhất phải đặt ở từng component theme hoặc một extension.

**So với package dựng theme.** `flex_color_scheme` (bản 9.x yêu cầu `material_ui`) sinh `ThemeData` và component theme nhất quán từ vài tham số; đổi lại thêm một tầng trừu tượng và phụ thuộc nhịp cập nhật của package. Design system lớn thường tự viết `AppTheme` để kiểm soát từng token.

**So với design system không dựa Material** (`fluent_ui`, `macos_ui`): tự dựng widget trên `widgets` với `InheritedWidget` theme riêng, cái giá là tự viết lại mọi component, trợ năng và trạng thái tương tác.

## Khi nào nên và không nên dùng

**Nên đưa vào theme:**

- Giá trị thị giác lặp lại ở hai nơi trở lên, hoặc đổi theo sáng tối, brand, tương phản.
- Token riêng của thiết kế không có vai trò Material tương ứng (nền chip nhãn trên ảnh, màu trạng thái, màu biểu đồ): `ThemeExtension`.
- Style mặc định của component: component theme thay cho widget bọc.

**Không nên:**

- Đưa dữ liệu hay state nghiệp vụ (người dùng hiện tại, danh sách chuyến đi, cờ tính năng) vào `ThemeExtension`; đó là việc của state management ([Session 04: State Management](../../session_04/index.md)).
- Tạo token cho giá trị chỉ một widget dùng: để nó là hằng cục bộ.
- Bọc `Theme` quanh một nút đơn lẻ để đổi một màu: dùng tham số `style:` của chính nút đó.
- Tạo `ThemeData` hay gọi `ColorScheme.fromSeed` trong `build` của widget build thường xuyên.

Chọn Material, Cupertino hay hai cây UI theo ba chiến lược ở mục 10; chỉ tự dựng trên `widgets` khi design system khác Material tới mức ghi đè tốn hơn viết lại.

## Sai lầm thường gặp

**1. Hardcode màu và chữ thay vì đọc vai trò.**

```dart
// Sai: tối thì chữ đen trên nền tối
Text(activity.name, style: TextStyle(color: Colors.black87, fontSize: 16));

// Đúng: vai trò và kiểu chữ từ theme (ActivityEntry của compass_app)
Text(activity.name, style: Theme.of(context).textTheme.bodyMedium);
```

Phát hiện sớm: tìm `Colors.` và `Color(0x` ngoài thư mục design system khi review, hoặc golden test cả hai chế độ ([11.1.2 Widget Testing and Golden Tests](../../session_11/testing/widget_golden_testing.md)).

**2. Ghép sai cặp nền và nội dung.** Chữ `onSurface` trên nền `primary`, hay `onPrimary` trên `primaryContainer`: seed hiện tại có thể vẫn đọc được, đổi seed hoặc dynamic color là mất tương phản. Quy tắc: nền `X` thì chữ `onX`.

**3. Gọi `Theme.of(context)` bằng context nằm trên theme.**

```dart
// Sai: context này nằm TRÊN MaterialApp, Theme.of trả ThemeData.fallback() màu tím
@override
Widget build(BuildContext context) {
  return MaterialApp(
    theme: AppTheme.light,
    home: Scaffold(backgroundColor: Theme.of(context).colorScheme.surface),
  );
}
```

Sửa: đọc theme trong widget con (`home: const HomeScreen()`) hoặc bọc `Builder`, cùng loại lỗi với khung xem trước ở mục 8.

**4. `copyWith(extensions: ...)` làm mất extension khác.**

```dart
// Sai: chỉ muốn đổi TagChipTheme cho nhánh này, nhưng mọi extension khác của app biến mất
Theme.of(context).copyWith(extensions: const [
  TagChipTheme(chipColor: AppColors.blackTransparent, onChipColor: Colors.white),
]);
```

`copyWith` **thay cả map** extension, không merge, nên extension khác mà app đăng ký (ví dụ một `ChartColors` tự thêm) trả `null` trong nhánh đó, và `extension<ChartColors>()!` ném lỗi. Sửa: truyền đủ, ví dụ `extensions: [...Theme.of(context).extensions.values, const TagChipTheme(chipColor: AppColors.blackTransparent, onChipColor: Colors.white)]` (map khoá theo kiểu nên phần tử cùng kiểu đứng sau thay phần tử trước).

**5. Quên đăng ký extension ở `darkTheme`, hoặc `lerp` trả `this`.** Thiếu ở `darkTheme` thì code đọc bằng `!` crash khi chuyển tối, còn code đọc bằng `?.` kèm màu dự phòng (như `TagChip` ở mục 6) âm thầm ra màu dự phòng. `lerp` qua loa (`return this;`) làm token riêng "nhảy" ở cuối chuyển cảnh trong khi màu Material chuyển mượt. Viết `lerp` thật bằng `Color.lerp`, `lerpDouble`.

**6. Dùng API deprecated vì copy code cũ.** `colorScheme.background`, `surfaceVariant` (từ 3.22), `color.withOpacity(0.5)` (thay bằng `withValues(alpha: 0.5)` từ 3.27), `ThemeData.dialogBackgroundColor` (3.29), `indicatorColor` (3.32); `ThemeData(primarySwatch: …)` không ảnh hưởng component M3: khi `useMaterial3` bật và không có `colorScheme`, `ThemeData` lấy bảng M3 mặc định màu tím (sample `platform_design` vẫn còn `primarySwatch: Colors.green` với comment "green theme", nhưng widget Material đọc `colorScheme` của nó thực ra mang màu tím mặc định). Bật `flutter analyze` trong CI để cảnh báo không tích tụ.

**7. Trộn import cũ và mới.**

```text
The argument type 'ColorScheme (where ColorScheme is defined in .../flutter/lib/src/material/color_scheme.dart)'
can't be assigned to the parameter type 'ColorScheme (where ColorScheme is defined in .../material_ui/lib/src/color_scheme.dart)'.
```

Cùng tên nhưng là hai class ở hai thư viện (đường dẫn trong thông báo chỉ minh hoạ). Sửa: đưa cả app về một thư viện bằng `dart fix`, nâng package bên thứ ba lên bản đã migrate.

**8. Widget Cupertino trong app Material không ra màu mong muốn.** Chúng đọc `CupertinoTheme` dựng từ theme Material (mục 9); muốn màu khác thì đặt `ThemeData.cupertinoOverrideTheme`.

## Lịch sử phát triển

- **Flutter 1.0 (12/2018):** Material và Cupertino là thư viện của chính package `flutter`; `ThemeData` xoay quanh field màu rời (`primaryColor`, `accentColor`, `primarySwatch`).
- **Flutter 1.22 tới 2.5 (2020 tới 2021):** `TextButton`, `ElevatedButton`, `OutlinedButton` cùng `ButtonStyle` và component theme riêng từng loại nút (1.22) thay `FlatButton`, `RaisedButton`, `ButtonTheme`; component dần đọc `ColorScheme`, các field `accent…` bị deprecate ở 2.5 vì field rời không mô tả được quan hệ nền và nội dung.
- **Flutter 2.10 và 3.0 (2022):** Material 3 opt-in qua `useMaterial3`; `ColorScheme.fromSeed` và các vai trò M3 (2.10); `ThemeExtension` (3.0, PR flutter/flutter#98033) cho token riêng mà không phải fork `ThemeData`.
- **Flutter 3.16 (11/2023):** `useMaterial3` mặc định `true`.
- **Flutter 3.22 tới 3.24 (2024):** vai trò `surfaceContainer*`, `surfaceDim`, `surfaceBright` thay lớp phủ mờ theo elevation; deprecate `background`, `onBackground`, `surfaceVariant`; `fromSeed` dùng thuật toán `DynamicScheme` mới; `MaterialState` đổi tên `WidgetState` vì cơ chế trạng thái thuộc lớp `widgets` (3.22). `dynamicSchemeVariant` có từ 3.24.
- **Flutter 3.27 tới 3.35 (12/2024 tới 2025):** `Color` hỗ trợ wide gamut (`withValues`, deprecate `withOpacity`); chuẩn hoá component theme sang lớp `…ThemeData`, đưa `dialogBackgroundColor`, `indicatorColor` về component theme tương ứng.
- **Flutter 3.41 (2/2026):** `material_color_utilities` 0.13 đổi tone của bốn vai trò `on…Container` theo bản cập nhật token M3, nên scheme từ seed có thể khác bản cũ ở các vai trò này.
- **4/2026 tới 11/2026:** tách Material và Cupertino thành `material_ui`, `cupertino_ui` (mốc ở mục 11). Lý do: thư viện thiết kế có nhịp phát hành riêng, nâng SDK không kéo theo thay đổi giao diện, mở đường cho Material 3 Expressive.

## Kết nối hệ thống

**Tiên quyết:**

- [3.1.1 Stateless and Stateful Widgets](../widgets/stateless_stateful.md): `build`, `setState` trong ví dụ đổi `ThemeMode`.
- [3.1.2 InheritedWidget](../widgets/inherited_widget.md): cơ chế của `Theme.of` và lỗi context nằm trên provider.

**Liên quan:**

- [3.1.3 Responsive and Adaptive Layout](../widgets/responsive_adaptive_layout.md): adaptive theo kích thước và input, `TextScaler`.
- [3.2.2 Assets, Fonts and Images](assets_fonts_images.md): khai báo font thương hiệu dùng trong `fontFamily`.
- [3.2.3 Localization and Internationalization](localization_i18n.md): khai báo delegate sau khi tách package.
- [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md): generic tự tham chiếu và `covariant` trong `ThemeExtension`.
- Android: [9.4.1 Material Design Theme](../../../../knowledge/android/docs/jetpack_compose_ui/theming/material_design_theme.md) và [9.4.2 Custom Theme](../../../../knowledge/android/docs/jetpack_compose_ui/theming/custom_theme.md) (Compose).

**Học tiếp:**

- [2.2.1 pub.dev and Package Management](../../session_02/tooling/pub_package_management.md): thêm `material_ui`, `dynamic_color` và quản lý version.
- [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md): đưa `ThemeMode` ra khỏi widget gốc.
- [6.1.1 SharedPreferences and Secure Storage](../../session_06/storage/preferences_secure_storage.md): lưu lựa chọn giao diện.
- [9.1.2 Implicit and Explicit Animated Widgets](../../session_09/animations/animated_widgets.md): `AnimatedTheme` là một implicit animated widget.
- [11.1.2 Widget Testing and Golden Tests](../../session_11/testing/widget_golden_testing.md): golden test cho cả sáng và tối.
- [12.1.1 Flavors and Environments](../../session_12/release/flavors_environments.md): theme theo brand khi build white-label.

## Developer Curiosity Checklist

- Vì sao widget không gọi `Theme.of` thì không build lại khi đổi dark mode, còn `FilledButton` không truyền `style` vẫn build lại?
- Một `FilledButtonTheme` cục bộ chỉ đặt `minimumSize` làm mất bo góc cấp app. Vì sao, và sửa bằng gì?
- Cùng seed `#FF6D00`, vì sao `tonalSpot` cho nút cam nâu còn `fidelity` cho cam rực? Khi nào nên ghi đè thẳng `primary`?
- Điều gì xảy ra với chip nhãn khi đổi dark mode nếu `TagChipTheme.lerp` trả `this`? Và vì sao `TagChip` của `compass_app` dùng `?.` kèm màu dự phòng thay vì `!`?
- App của bạn đang ở Flutter nào, và còn package nào import `package:flutter/material.dart`?

## Tham khảo

- Sample chính thức (flutter/samples, nhánh `main`): `material_3_demo` ([main.dart](https://github.com/flutter/samples/blob/main/material_3_demo/lib/main.dart), [constants.dart](https://github.com/flutter/samples/blob/main/material_3_demo/lib/src/constants.dart), [scheme.dart](https://github.com/flutter/samples/blob/main/material_3_demo/lib/src/scheme.dart), [color_palettes_screen.dart](https://github.com/flutter/samples/blob/main/material_3_demo/lib/src/color_palettes_screen.dart)); `dynamic_theme` ([main.dart](https://github.com/flutter/samples/blob/main/dynamic_theme/lib/main.dart)); `compass_app` ([themes/colors.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/core/themes/colors.dart), [themes/theme.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/core/themes/theme.dart), [themes/dimens.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/core/themes/dimens.dart), [ui/tag_chip.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/core/ui/tag_chip.dart), [main.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/main.dart), [home_screen.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/home/widgets/home_screen.dart), [booking_header.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/booking/widgets/booking_header.dart)); `cupertino_gallery` ([main.dart](https://github.com/flutter/samples/blob/main/cupertino_gallery/lib/main.dart), [settings_page.dart](https://github.com/flutter/samples/blob/main/cupertino_gallery/lib/settings_page.dart)); `platform_design` ([main.dart](https://github.com/flutter/samples/blob/main/platform_design/lib/main.dart), [widgets.dart](https://github.com/flutter/samples/blob/main/platform_design/lib/widgets.dart)).
- [Use themes to share colors and font styles](https://docs.flutter.dev/cookbook/design/themes): theme cấp app, override bằng `Theme` và `copyWith`, thứ tự ưu tiên style.
- API: [ThemeData](https://api.flutter.dev/flutter/material/ThemeData-class.html), [Theme.of](https://api.flutter.dev/flutter/material/Theme/of.html), [ColorScheme.fromSeed](https://api.flutter.dev/flutter/material/ColorScheme/ColorScheme.fromSeed.html), [DynamicSchemeVariant](https://api.flutter.dev/flutter/material/DynamicSchemeVariant.html), [ThemeExtension](https://api.flutter.dev/flutter/material/ThemeExtension-class.html), [TextTheme](https://api.flutter.dev/flutter/material/TextTheme-class.html), [MaterialApp.themeMode](https://api.flutter.dev/flutter/material/MaterialApp/themeMode.html), [CupertinoThemeData](https://api.flutter.dev/flutter/cupertino/CupertinoThemeData-class.html), [CupertinoDynamicColor](https://api.flutter.dev/flutter/cupertino/CupertinoDynamicColor-class.html).
- Source framework (Flutter 3.50.0; `material_ui` 1.0.0 là bản sao của code này, các bản sau có thể khác): [material/theme.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/material/theme.dart) (`Theme.of`, `_InheritedTheme`), [material/theme_data.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/material/theme_data.dart) (`ThemeExtension`, `localize`, `lerp`), [material/app.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/material/app.dart) (`_themeBuilder`, `AnimatedTheme`), [material/button_style_button.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/material/button_style_button.dart) (thứ tự tìm style), [material/typography.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/material/typography.dart).
- Breaking changes: [Material 3 by default](https://docs.flutter.dev/release/breaking-changes/material-3-default), [New ColorScheme roles](https://docs.flutter.dev/release/breaking-changes/new-color-scheme-roles), [material_color_utilities update](https://docs.flutter.dev/release/breaking-changes/material-color-utilities), [danh sách breaking changes](https://docs.flutter.dev/release/breaking-changes).
- Tách Material và Cupertino: [Flutter's Material and Cupertino code freeze](https://flutter.dev/blog/flutters-material-and-cupertino-code-freeze), [Material and Cupertino decoupling are here](https://flutter.dev/blog/decoupling-material-cupertino), [What's new in Flutter 3.47](https://flutter.dev/blog/whats-new-in-flutter-3-47), [What's new in Flutter 3.50](https://flutter.dev/blog/whats-new-in-flutter-3-50), [Migrate to standalone material_ui and cupertino_ui packages](https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui), issue [flutter/flutter#101479](https://github.com/flutter/flutter/issues/101479), PR deprecate [flutter/flutter#192957](https://github.com/flutter/flutter/pull/192957).
- Package: [material_ui](https://pub.dev/packages/material_ui) (và [changelog](https://pub.dev/packages/material_ui/changelog)), [cupertino_ui](https://pub.dev/packages/cupertino_ui), [dynamic_color](https://pub.dev/packages/dynamic_color).
- [Introduce Theme extensions (flutter/flutter#98033)](https://github.com/flutter/flutter/pull/98033).
- Material Design 3: [Color roles](https://m3.material.io/styles/color/roles), [Material Theme Builder](https://m3.material.io/theme-builder).
