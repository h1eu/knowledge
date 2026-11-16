---
id: flutter.styling.material_cupertino
title: Material 3 and Cupertino Styling
summary: Theme là một object cấu hình bất biến (ThemeData cho Material, CupertinoThemeData cho Cupertino) chứa các quyết định thị giác của app theo vai trò, gồm vai trò màu, thang chữ, style mặc định của component và token riêng, được đặt vào cây widget để mọi widget bên dưới tra cứu bằng Theme.of(context) thay vì tự giữ giá trị. Bài giải thích ColorScheme Material 3 sinh từ seed, TextTheme, component theme, ThemeExtension, dark mode, override cục bộ, Cupertino và phong cách adaptive, cùng việc Material và Cupertino tách thành package material_ui và cupertino_ui từ Flutter 3.47.
status: published
difficulty: intermediate
depth: standard
estimated_reading_time: 26 phút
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
  còn màu trạng thái đơn hàng bị nhét vào một vai trò Material không liên quan nên sai khi chuyển sáng tối.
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
// order_badge.dart: mỗi widget tự giữ màu và cỡ chữ
Container(
  color: const Color(0xFFE0F2F1), // sáng thì đẹp, tối thì thành mảng sáng chói
  child: const Text(
    'Đang giao',
    style: TextStyle(fontSize: 12, color: Colors.black87), // tối: chữ đen trên nền tối
  ),
);
```

Thứ cần có là **một nơi duy nhất** giữ các quyết định thị giác, và một cơ chế để widget hỏi "màu cho vai trò X ở đây là gì" thay vì tự quyết. Trong Flutter, nơi đó là theme. Bài này giải thích theme của Material 3 và Cupertino, cách dựng design system của công ty trên nó, và trạng thái hiện tại (11/2026) của hai thư viện này sau khi tách khỏi framework.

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

void main() => runApp(const BookingApp());

class BookingApp extends StatelessWidget {
  const BookingApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Đặt lịch khám',
      theme: ThemeData(colorSchemeSeed: const Color(0xFF1565C0)), // cách ngắn nhất để có theme M3 theo màu thương hiệu
      home: const Scaffold(body: Center(child: Text('Chọn bác sĩ'))),
    );
  }
}
```

> [!IMPORTANT]
> Bài nhắm Flutter 3.50 stable. Code import `package:material_ui/material_ui.dart` (Cupertino: `package:cupertino_ui/cupertino_ui.dart`) vì từ 3.50 `package:flutter/material.dart` mang `@Deprecated` và `flutter create` thêm sẵn `material_ui` vào pubspec (mục 11). Tên class và API giữ nguyên; dự án dưới Flutter 3.47 chỉ cần đổi dòng import về `package:flutter/material.dart`.

### 2. ColorScheme Material 3: vai trò màu và sinh màu từ seed

`ColorScheme` là tập **vai trò màu** (color role) mà mọi component Material 3 dùng, thiết kế theo **cặp nền và nội dung**: mỗi màu nền có một màu `on…` cho chữ hoặc icon đặt lên trên, đủ tương phản.

| Nhóm vai trò | Vai trò | Dùng cho |
|---|---|---|
| Accent | `primary` / `onPrimary`, `secondary` / `onSecondary`, `tertiary` / `onTertiary` | Hành động chính (nút "Đặt hàng"), điểm nhấn phụ, điểm nhấn tương phản |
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

Hai nguồn màu khác: **dynamic color** (Android 12+, bảng màu sinh từ hình nền) không được framework tự đọc, mà qua package `dynamic_color` (bản 2.x phụ thuộc `material_ui`): `DynamicColorBuilder` trả `ColorScheme?` sáng và tối, `null` trên nền tảng không hỗ trợ để bạn rơi về scheme từ seed. **Màu từ ảnh**: `ColorScheme.fromImageProvider(provider: …)` (async) trích màu chủ đạo từ ảnh bìa, ảnh sản phẩm.

#### Ví dụ: giữ đúng màu thương hiệu khi sinh scheme từ seed

**Bài toán:** màu thương hiệu của một app ví điện tử là cam rực `#FF6D00`. Dùng `fromSeed` mặc định, đội thiết kế phàn nàn nút "Nạp tiền" ra màu cam nâu, không giống logo.

**Code:**

```dart
// lib/design_system/wallet_colors.dart
import 'package:material_ui/material_ui.dart';

const Color walletOrange = Color(0xFFFF6D00);

// tonalSpot (mặc định): bảng màu dịu; primary là một tone đậm, sắc độ thấp của cam, trông ngả nâu.
final ColorScheme defaultScheme = ColorScheme.fromSeed(seedColor: walletOrange);

// fidelity: palette bám theo sắc độ của seed, nên primary vẫn là cam rực nhưng đã chỉnh tone cho đủ tương phản.
final ColorScheme brandScheme = ColorScheme.fromSeed(
  seedColor: walletOrange,
  dynamicSchemeVariant: DynamicSchemeVariant.fidelity,
);

// Bắt buộc đúng mã màu logo: ghi đè primary, và tự chịu trách nhiệm về onPrimary.
final ColorScheme exactBrandScheme = ColorScheme.fromSeed(
  seedColor: walletOrange,
  dynamicSchemeVariant: DynamicSchemeVariant.fidelity,
  primary: walletOrange,
  onPrimary: Colors.black, // chữ trắng trên cam rực không đủ tương phản cho chữ nhỏ
);
```

**Kết quả:** đặt ba scheme vào ba `Theme` cạnh nhau với cùng một `FilledButton`: `tonalSpot` cho nút cam trầm, `fidelity` cho cam sáng gần logo, bản ghi đè đúng `#FF6D00`. Ghi đè `primary` là rời khỏi bảo đảm tương phản của thuật toán, nên phải tự đo contrast cặp `primary`/`onPrimary`. Material Theme Builder (m3.material.io/theme-builder) giúp đội thiết kế và developer xem cùng một bảng trước khi chốt variant.

### 3. TextTheme và typography

`TextTheme` là thang chữ Material 3 gồm 15 kiểu, chia năm nhóm, mỗi nhóm ba cỡ `Large`, `Medium`, `Small`:

| Nhóm | Cỡ Large / Medium / Small (logical pixel) | Dùng cho |
|---|---|---|
| `display` | 57 / 45 / 36 | Con số lớn, màn hình chào |
| `headline` | 32 / 28 / 24 | Tiêu đề màn hình, tổng tiền |
| `title` | 22 / 16 / 14 | Tiêu đề thẻ, AppBar, mục danh sách |
| `body` | 16 / 14 / 12 | Nội dung; `bodyMedium` là chữ mặc định |
| `label` | 14 / 12 / 11 | Chữ trên nút, chip, nhãn nhỏ |

Cỡ chữ lấy từ `Typography.englishLike2021`. `TextTheme` trong `ThemeData` ghép từ hai phần: **màu và font theo nền tảng** (Roboto trên Android, font hệ thống Apple `CupertinoSystemText`/`CupertinoSystemDisplay` trên iOS và macOS; màu theo `colorScheme`), và **phần hình học** (cỡ, độ cao dòng, khoảng cách chữ) theo nhóm chữ viết `englishLike`, `dense` (Trung, Nhật, Hàn) hay `tall`, được ghép **lúc `Theme.of` chạy** theo `MaterialLocalizations` hiện tại (mục 4). Đặt font thương hiệu và chỉnh vài kiểu chữ:

```dart
// lib/design_system/app_text_theme.dart
ThemeData base = ThemeData(
  colorScheme: brandScheme,
  fontFamily: 'BeVietnamPro', // áp font cho toàn bộ 15 kiểu; khai báo font trong pubspec học ở 3.2.2
  textTheme: const TextTheme(
    headlineSmall: TextStyle(fontWeight: FontWeight.w700), // chỉ đổi độ đậm, phần còn lại merge từ mặc định
  ),
);
```

`textTheme` truyền vào **được merge** với thang mặc định, nên chỉ khai báo thuộc tính muốn đổi. Khai báo font thuộc [3.2.2 Assets, Fonts and Images](assets_fonts_images.md); cỡ chữ theo trợ năng (`TextScaler`) thuộc [3.1.3 Responsive and Adaptive Layout](../widgets/responsive_adaptive_layout.md).

`Text` không khai báo `style` vẫn có kiểu vì widget `Material` (trong `Scaffold`, `Card`, `Dialog`…) bọc nội dung bằng `AnimatedDefaultTextStyle` với `textTheme.bodyMedium`. `Text` nằm ngoài mọi `Material` hiện chữ đỏ gạch chân kép vàng: style báo lỗi `_errorTextStyle` mà `MaterialApp` cố ý đặt.

### 4. Một widget lấy màu và chữ từ theme thế nào

Luồng trung tâm của bài: từ lúc `MaterialApp` chọn theme đến lúc một nút đổi màu khi người dùng bật dark mode.

#### Ví dụ: thẻ tóm tắt đơn hàng tự đổi màu theo dark mode

**Bài toán:** thẻ tóm tắt giỏ hàng (số sản phẩm, tổng tiền, nút "Thanh toán") không được chứa màu cố định nào, và phải tự chuyển tối khi người dùng bật dark mode trong cài đặt hệ thống.

**Luồng chạy:**

1. `MaterialApp` chọn `ThemeData` theo `themeMode` và `MediaQuery.platformBrightnessOf`, rồi bọc cây con bằng `AnimatedTheme` → `Theme` → `_InheritedTheme`.
2. `OrderSummaryCard.build` gọi `Theme.of(context)`: tìm `_InheritedTheme` gần nhất và đăng ký thẻ làm dependent (cơ chế ở 3.1.2).
3. `Theme.of` trả bản đã localize: ghép phần hình học `TextTheme` theo `scriptCategory` của `MaterialLocalizations` (`ThemeData.localize`, có cache 5 phần tử).
4. Thẻ đọc vai trò: `Card` tự lấy nền `surfaceContainerLow`, số sản phẩm dùng `bodyMedium` màu `onSurfaceVariant`, tổng tiền dùng `headlineSmall` màu `primary`.
5. `FilledButton` tìm style cho từng thuộc tính: `style` của nó, rồi `FilledButtonTheme.of(context)`, cuối cùng mặc định M3 (nền `colorScheme.primary`, chữ `labelLarge`). Các bước này cũng gọi `Theme.of`, nên nút cũng là dependent.
6. Người dùng bật dark mode. `platformBrightness` trong `MediaQuery` đổi; phần builder của `MaterialApp` (nằm dưới `MediaQuery` và đã đọc nó) build lại và chọn `darkTheme`.
7. `AnimatedTheme` nội suy bằng `ThemeData.lerp` trong `kThemeAnimationDuration` (200 ms), mỗi frame một `ThemeData` trung gian.
8. `updateShouldNotify` thấy `data` khác nên thẻ và nút build lại với màu mới; widget không gọi `Theme.of` thì không build lại vì theme.

```mermaid
sequenceDiagram
    participant OS as Hệ điều hành
    participant App as MaterialApp
    participant T as AnimatedTheme và Theme
    participant Card as OrderSummaryCard
    participant Btn as FilledButton
    App->>T: (1) chọn ThemeData theo themeMode, bọc cây con
    Card->>T: (2) Theme.of(context), đăng ký dependent
    T-->>Card: (3) ThemeData đã localize TextTheme
    Note over Card: (4) đọc surfaceContainerLow, bodyMedium, headlineSmall, primary
    Btn->>T: (5) style widget, rồi FilledButtonTheme, rồi mặc định M3
    OS->>App: (6) bật dark mode, platformBrightness đổi
    App->>T: (7) chọn darkTheme, lerp trong 200 ms
    T->>Card: (8) updateShouldNotify true, build lại
    T->>Btn: (8) build lại với primary mới
```

**Code:**

```dart
// lib/main.dart
import 'package:material_ui/material_ui.dart';

import 'cart/order_summary_card.dart';

void main() => runApp(const ShopApp());

class ShopApp extends StatelessWidget {
  const ShopApp({super.key});

  // Tạo ThemeData một lần: fromSeed tính toán màu, không nên chạy lại mỗi lần build.
  static final ThemeData _light = ThemeData(
    colorScheme: ColorScheme.fromSeed(seedColor: const Color(0xFF00897B)),
  );
  static final ThemeData _dark = ThemeData(
    colorScheme: ColorScheme.fromSeed(
      seedColor: const Color(0xFF00897B),
      brightness: Brightness.dark,
    ),
  );

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: _light, // (1)
      darkTheme: _dark, // (6) được chọn khi hệ thống ở chế độ tối
      themeMode: ThemeMode.system, // (1) (6) mặc định, ghi rõ cho dễ đọc
      home: Scaffold(
        body: Center(
          child: OrderSummaryCard(
            itemCount: 3,
            totalText: '1.250.000 ₫',
            onCheckout: () {},
          ),
        ),
      ),
    );
  }
}
```

```dart
// lib/cart/order_summary_card.dart
import 'package:material_ui/material_ui.dart';

class OrderSummaryCard extends StatelessWidget {
  const OrderSummaryCard({
    super.key,
    required this.itemCount,
    required this.totalText,
    required this.onCheckout,
  });

  final int itemCount;
  final String totalText;
  final VoidCallback onCheckout;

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
            Text(
              '$itemCount sản phẩm',
              style: text.bodyMedium?.copyWith(color: colors.onSurfaceVariant), // (4)
            ),
            Text(
              totalText,
              style: text.headlineSmall?.copyWith(color: colors.primary), // (4)
            ),
            const SizedBox(height: 12),
            FilledButton(
              onPressed: onCheckout, // (5) không truyền style: dùng component theme hoặc mặc định M3
              child: const Text('Thanh toán'),
            ),
          ],
        ),
      ),
    );
    // (7) (8) không cần code: đổi theme thì AnimatedTheme và InheritedWidget tự build lại thẻ và nút
  }
}
```

**Kết quả:** ở chế độ sáng, thẻ nền gần trắng ngả xanh ngọc, tổng tiền xanh ngọc đậm, nút xanh ngọc chữ trắng. Bật dark mode trong cài đặt (không khởi động lại app): trong khoảng 200 ms nền thẻ chuyển xám tối, tổng tiền và nút chuyển xanh ngọc nhạt chữ tối, dù code thẻ không có dòng nào về dark mode. Thuộc tính `TextTheme` có kiểu `TextStyle?`, nên code viết `text.bodyMedium?.copyWith(...)`; với `ThemeData` tạo bằng constructor chuẩn, 15 kiểu luôn có giá trị.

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
- Style là `WidgetStateProperty` (tên cũ `MaterialStateProperty`, đổi ở 3.22): giá trị có thể khác theo trạng thái `pressed`, `hovered`, `disabled`…; `FilledButton.styleFrom(...)` tạo sẵn property cho các trạng thái đó.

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

Material 3 không có vai trò cho mọi thứ app cần (màu trạng thái đơn hàng, thang khoảng cách, màu biểu đồ). Nhét chúng vào vai trò không liên quan (dùng `tertiary` làm "đã giao") làm sai nghĩa và vỡ khi scheme đổi. `ThemeExtension` (từ Flutter 3.0) là chỗ chính thức cho các token này:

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

#### Ví dụ: nhãn trạng thái đơn hàng có màu riêng cho sáng và tối

**Bài toán:** nhãn trạng thái đơn hàng có cặp màu nền và chữ do đội thiết kế chọn, khác nhau giữa sáng và tối, và phải chuyển mượt cùng phần còn lại khi đổi chế độ.

**Luồng chạy:**

1. `OrderStatusColors extends ThemeExtension<OrderStatusColors>` có hai instance hằng `light`, `dark`, cài `copyWith` và `lerp`.
2. Đăng ký `light` vào `theme`, `dark` vào `darkTheme`.
3. `OrderStatusChip` gọi `Theme.of(context).extension<OrderStatusColors>()`: lấy instance theo kiểu và đăng ký phụ thuộc theme.
4. Khi đổi chế độ, mỗi frame `ThemeData.lerp` gọi `OrderStatusColors.lerp(dark, t)`, chip build lại với màu trung gian.

```mermaid
sequenceDiagram
    participant Def as OrderStatusColors
    participant TD as ThemeData
    participant AT as AnimatedTheme
    participant Chip as OrderStatusChip
    Def->>TD: (1) light và dark, có copyWith và lerp
    TD->>TD: (2) extensions của theme và darkTheme
    Chip->>TD: (3) extension của OrderStatusColors
    TD-->>Chip: (3) instance theo Type, có thể null
    AT->>TD: (4) ThemeData.lerp mỗi frame
    TD->>Def: (4) OrderStatusColors.lerp(other, t)
    AT->>Chip: (4) build lại với màu trung gian
```

**Code:**

```dart
// lib/design_system/order_status_colors.dart
import 'package:material_ui/material_ui.dart';

enum OrderStatus { pending, shipping, delivered, cancelled }

/// Cặp màu nền và chữ cho một nhãn.
@immutable
class StatusTone {
  const StatusTone(this.container, this.onContainer);

  final Color container;
  final Color onContainer;

  static StatusTone lerp(StatusTone a, StatusTone b, double t) => StatusTone(
        Color.lerp(a.container, b.container, t)!,
        Color.lerp(a.onContainer, b.onContainer, t)!,
      );
}

@immutable
class OrderStatusColors extends ThemeExtension<OrderStatusColors> { // (1)
  const OrderStatusColors({
    required this.pending,
    required this.shipping,
    required this.delivered,
    required this.cancelled,
  });

  final StatusTone pending;
  final StatusTone shipping;
  final StatusTone delivered;
  final StatusTone cancelled;

  static const OrderStatusColors light = OrderStatusColors( // (1)
    pending: StatusTone(Color(0xFFFFE08A), Color(0xFF3E2E00)),
    shipping: StatusTone(Color(0xFFD3E4FF), Color(0xFF001C3A)),
    delivered: StatusTone(Color(0xFFB7F1B9), Color(0xFF002107)),
    cancelled: StatusTone(Color(0xFFFFDAD6), Color(0xFF410002)),
  );

  static const OrderStatusColors dark = OrderStatusColors( // (1)
    pending: StatusTone(Color(0xFF594400), Color(0xFFFFE08A)),
    shipping: StatusTone(Color(0xFF00468A), Color(0xFFD3E4FF)),
    delivered: StatusTone(Color(0xFF0B5222), Color(0xFFB7F1B9)),
    cancelled: StatusTone(Color(0xFF93000A), Color(0xFFFFDAD6)),
  );

  StatusTone of(OrderStatus status) => switch (status) {
        OrderStatus.pending => pending,
        OrderStatus.shipping => shipping,
        OrderStatus.delivered => delivered,
        OrderStatus.cancelled => cancelled,
      };

  @override
  OrderStatusColors copyWith({
    StatusTone? pending,
    StatusTone? shipping,
    StatusTone? delivered,
    StatusTone? cancelled,
  }) {
    return OrderStatusColors(
      pending: pending ?? this.pending,
      shipping: shipping ?? this.shipping,
      delivered: delivered ?? this.delivered,
      cancelled: cancelled ?? this.cancelled,
    );
  }

  @override
  OrderStatusColors lerp(OrderStatusColors? other, double t) { // (4)
    if (other == null) return this;
    return OrderStatusColors(
      pending: StatusTone.lerp(pending, other.pending, t),
      shipping: StatusTone.lerp(shipping, other.shipping, t),
      delivered: StatusTone.lerp(delivered, other.delivered, t),
      cancelled: StatusTone.lerp(cancelled, other.cancelled, t),
    );
  }
}
```

```dart
// lib/orders/order_status_chip.dart
import 'package:material_ui/material_ui.dart';

import '../design_system/order_status_colors.dart';

class OrderStatusChip extends StatelessWidget {
  const OrderStatusChip({super.key, required this.status, required this.label});

  final OrderStatus status;
  final String label;

  @override
  Widget build(BuildContext context) {
    final ThemeData theme = Theme.of(context);
    final StatusTone tone = theme.extension<OrderStatusColors>()!.of(status); // (3)

    return DecoratedBox(
      decoration: BoxDecoration(
        color: tone.container,
        borderRadius: BorderRadius.circular(8),
      ),
      child: Padding(
        padding: const EdgeInsets.symmetric(horizontal: 8, vertical: 4),
        child: Text(
          label,
          style: theme.textTheme.labelMedium?.copyWith(color: tone.onContainer),
        ),
      ),
    );
  }
}
```

Đăng ký (bước 2) là một dòng trong mỗi theme: `ThemeData(colorScheme: …, extensions: const [OrderStatusColors.light])` và tương tự với `OrderStatusColors.dark` cho `darkTheme`.

**Kết quả:** chế độ sáng, nhãn "Đã giao" nền xanh lá nhạt chữ xanh lá rất đậm; bật dark mode, nhãn chuyển dần sang nền đậm chữ nhạt cùng lúc với nền màn hình. Quên đăng ký extension vào `darkTheme` thì `extension<OrderStatusColors>()` trả `null` và `!` ném lỗi khi chuyển tối: lỗi cấu hình lộ ra sớm thay vì âm thầm sai màu.

### 7. Dark mode: theme, darkTheme và themeMode

Dark mode **không phải** "đảo màu" theme sáng: bạn cung cấp hai `ThemeData` độc lập (thường cùng seed, khác `brightness`) và `MaterialApp` chọn một trong `_themeBuilder`:

- Cần tối khi `themeMode` (mặc định `ThemeMode.system`) là `dark`, hoặc là `system` và `MediaQuery.platformBrightnessOf(context)` tối.
- Thứ tự: cần tối và đang tương phản cao (`MediaQuery.highContrastOf`; theo doc 3.50 chỉ được cập nhật trên iOS 13+ và Android API 34+) thì `highContrastDarkTheme`; cần tối thì `darkTheme`; tương phản cao thì `highContrastTheme`; còn lại `theme`, cuối cùng `ThemeData()`. Theme nào `null` thì bỏ qua.
- `MaterialApp` cũng đặt `SystemUiOverlayStyle` cho thanh trạng thái theo brightness của theme được chọn.

Phần chọn theme đọc `MediaQuery` nên chế độ `system` tự theo hệ điều hành. Muốn người dùng tự chọn thì giữ `ThemeMode` ở state phía trên `MaterialApp`.

#### Ví dụ: người dùng chọn Sáng, Tối hoặc Theo hệ thống trong Cài đặt

**Bài toán:** màn Cài đặt có ba lựa chọn giao diện. Chọn xong, toàn app đổi ngay, không cần khởi động lại.

**Luồng chạy:**

1. `State` của widget gốc giữ `ThemeMode`, khởi tạo `ThemeMode.system`.
2. Người dùng chọn "Tối" trong `SegmentedButton`, `onThemeModeChanged(ThemeMode.dark)` được gọi.
3. Widget gốc `setState`, `MaterialApp` build lại với `themeMode` mới.
4. `_themeBuilder` chọn theme như trên.
5. `AnimatedTheme` chuyển dần, các dependent build lại như mục 4.

```mermaid
flowchart TD
    S1["(1) State giữ ThemeMode.system"] --> U["(2) Người dùng chọn Tối"]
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
// lib/app.dart
import 'package:material_ui/material_ui.dart';

import 'design_system/app_theme.dart';
import 'settings/appearance_settings_screen.dart';

class ShopApp extends StatefulWidget {
  const ShopApp({super.key});

  @override
  State<ShopApp> createState() => _ShopAppState();
}

class _ShopAppState extends State<ShopApp> {
  ThemeMode _themeMode = ThemeMode.system; // (1)

  void _changeThemeMode(ThemeMode mode) {
    setState(() => _themeMode = mode); // (3)
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: AppTheme.light, // ThemeData tạo sẵn một lần, xem Ví dụ thực tế
      darkTheme: AppTheme.dark,
      themeMode: _themeMode, // (4) MaterialApp tự chọn theme theo giá trị này
      home: AppearanceSettingsScreen(
        themeMode: _themeMode,
        onThemeModeChanged: _changeThemeMode,
      ),
    );
  }
}
```

```dart
// lib/settings/appearance_settings_screen.dart
import 'package:material_ui/material_ui.dart';

class AppearanceSettingsScreen extends StatelessWidget {
  const AppearanceSettingsScreen({
    super.key,
    required this.themeMode,
    required this.onThemeModeChanged,
  });

  final ThemeMode themeMode;
  final ValueChanged<ThemeMode> onThemeModeChanged;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Giao diện')),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: SegmentedButton<ThemeMode>(
          segments: const [
            ButtonSegment(value: ThemeMode.system, label: Text('Theo hệ thống')),
            ButtonSegment(value: ThemeMode.light, label: Text('Sáng')),
            ButtonSegment(value: ThemeMode.dark, label: Text('Tối')),
          ],
          selected: {themeMode},
          onSelectionChanged: (selection) => onThemeModeChanged(selection.first), // (2)
        ),
      ),
    ); // (5) không cần code: AnimatedTheme lo phần chuyển
  }
}
```

**Kết quả:** chọn "Tối" thì cả màn Cài đặt chuyển tối trong khoảng 200 ms; chọn "Theo hệ thống" thì app theo cài đặt máy, kể cả khi đổi lúc app đang mở. Lựa chọn mất khi tắt app: lưu xuống máy là việc của 6.1.1 SharedPreferences and Secure Storage (chưa có bài), đưa `ThemeMode` vào lớp state riêng là của 4.1.1 ChangeNotifier and ValueNotifier (chưa có bài).

### 8. Override cục bộ: Theme với copyWith

Một vùng màn hình cần theme khác (banner nền tối trong màn hình sáng): bọc vùng đó bằng `Theme(data: …)`, widget bên trong gọi `Theme.of` sẽ gặp `Theme` này trước.

- **Mở rộng theme cha** bằng `Theme.of(context).copyWith(...)`: giữ font, component theme, extension, chỉ đổi phần cần đổi. Cách tài liệu chính thức khuyên dùng.
- **Theme độc lập** bằng `ThemeData(...)` mới: bỏ qua hoàn toàn theme app, kể cả font và extension; hiếm khi là điều bạn muốn.
- **Chỉ một loại component**: dùng widget component theme (`FilledButtonTheme`…) như mục 5.

Trong `build`, widget `Theme` còn bọc `CupertinoTheme` (dựng từ theme Material nếu không có theme Cupertino riêng), `IconTheme` và `DefaultSelectionStyle`, nên icon và widget Cupertino bên trong cũng đổi theo.

#### Ví dụ: banner khuyến mãi nền tối trong màn hình chủ sáng

**Bài toán:** màn hình chủ app đặt đồ ăn dùng theme sáng, nhưng banner "Giảm 50% cuối tuần" phải nền tối, và nút, chữ trong banner phải tự đúng màu mà không truyền màu tay.

**Code:**

```dart
// lib/home/weekend_promo_banner.dart
import 'package:material_ui/material_ui.dart';

class WeekendPromoBanner extends StatelessWidget {
  const WeekendPromoBanner({super.key, required this.onOpenDeals});

  final VoidCallback onOpenDeals;

  @override
  Widget build(BuildContext context) {
    final ThemeData appTheme = Theme.of(context);
    final ColorScheme darkScheme = ColorScheme.fromSeed(
      seedColor: appTheme.colorScheme.primary,
      brightness: Brightness.dark,
    );

    return Theme(
      data: appTheme.copyWith(colorScheme: darkScheme), // giữ font, component theme, extension
      child: Builder( // context mới nằm DƯỚI Theme vừa tạo
        builder: (context) {
          final ThemeData promo = Theme.of(context); // trả theme tối của banner
          return Container(
            color: promo.colorScheme.surface,
            padding: const EdgeInsets.all(16),
            child: Row(
              children: [
                Expanded(
                  child: Text(
                    'Giảm 50% cuối tuần',
                    style: promo.textTheme.titleMedium?.copyWith(color: promo.colorScheme.onSurface),
                  ),
                ),
                FilledButton(onPressed: onOpenDeals, child: const Text('Xem ưu đãi')),
              ],
            ),
          );
        },
      ),
    );
  }
}
```

**Kết quả:** banner nền tối chữ sáng, nút "Xem ưu đãi" màu primary nhạt của scheme tối, giữa màn hình chủ sáng. Bỏ `Builder` và dùng `appTheme` để tô `Container` thì nền là `surface` **sáng** của theme cha, vì `context` của `WeekendPromoBanner` nằm trên `Theme` vừa tạo (lỗi context phân tích ở [3.1.2 InheritedWidget](../widgets/inherited_widget.md)). Gọi `fromSeed` trong `build` chấp nhận được vì banner ít build lại; vùng build thường xuyên thì tính sẵn scheme.

### 9. Cupertino: CupertinoApp, CupertinoThemeData và màu động

Cupertino là bộ widget theo Human Interface Guidelines của Apple. Theme của nó nhỏ hơn Material nhiều:

| `CupertinoThemeData` | Ý nghĩa |
|---|---|
| `brightness` | `null` thì theo độ sáng hệ thống |
| `primaryColor`, `primaryContrastingColor` | Màu nhấn (nút, link, tab đang chọn) và màu tương phản với nó |
| `textTheme` (`CupertinoTextThemeData`) | `textStyle`, `actionTextStyle`, `navTitleTextStyle`, `navLargeTitleTextStyle`, `tabLabelTextStyle`, `pickerTextStyle`… |
| `barBackgroundColor`, `scaffoldBackgroundColor` | Nền thanh điều hướng và nền trang |
| `applyThemeToAll` | Áp `primaryColor` cho cả những chỗ mặc định dùng màu hệ thống |

Không có `ColorScheme`, thang chữ 15 kiểu, component theme hay `ThemeExtension`. Đổi lại có **màu động**: `CupertinoColors.label`, `CupertinoColors.systemBlue`… là `CupertinoDynamicColor`, chứa sẵn biến thể sáng, tối, tương phản cao và nền nâng (elevated). `CupertinoTheme.of(context)` trả theme đã `resolveFrom(context)`; màu tự lấy từ `CupertinoColors` thì gọi `CupertinoDynamicColor.resolve(color, context)`. Vì vậy `CupertinoApp` không có `darkTheme`.

Hai hệ theme nối nhau: trong `MaterialApp`, `Theme` đặt sẵn `CupertinoTheme` dựng từ theme Material, nên `CupertinoSwitch`, `CupertinoDatePicker` lấy primary của Material (muốn khác thì dùng `ThemeData.cupertinoOverrideTheme`); ngược lại, `Theme.of` trong `CupertinoApp` trả `ThemeData` dựng từ theme Cupertino, nên widget Material lẻ không mang màu tím mặc định.

```dart
// lib/ios_app.dart: app chỉ nhắm iOS, dùng Cupertino toàn bộ
import 'package:cupertino_ui/cupertino_ui.dart'; // dự án dưới Flutter 3.47: package:flutter/cupertino.dart

class ClinicIosApp extends StatelessWidget {
  const ClinicIosApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const CupertinoApp(
      theme: CupertinoThemeData(
        primaryColor: CupertinoColors.systemTeal, // màu động: tự đổi biến thể sáng và tối
      ),
      home: CupertinoPageScaffold(
        navigationBar: CupertinoNavigationBar(middle: Text('Lịch khám')),
        child: Center(child: Text('Chưa có lịch khám nào')),
      ),
    );
  }
}
```

### 10. Phong cách adaptive theo nền tảng

"Adaptive" ở mức styling là trông và cư xử đúng thói quen từng nền tảng; bố cục theo kích thước và kiểu input thuộc [3.1.3 Responsive and Adaptive Layout](../widgets/responsive_adaptive_layout.md).

**Material tự thích nghi một phần qua `ThemeData.platform`** (mặc định `defaultTargetPlatform`), theo source 3.50:

- Typography: font hệ thống Apple trên iOS và macOS, Roboto trên Android.
- Chuyển trang: Android dùng `PredictiveBackPageTransitionsBuilder`; iOS, macOS dùng `CupertinoPageTransitionsBuilder` (trượt từ phải, vuốt cạnh để quay lại); Windows, Linux dùng `ZoomPageTransitionsBuilder`.
- Hiệu ứng chạm: `InkSparkle` trên Android (không phải web), `InkRipple` nơi khác. Desktop dùng `visualDensity` gọn hơn và `MaterialTapTargetSize.shrinkWrap`.

**Constructor `.adaptive`** chọn widget Cupertino trên iOS và macOS, Material ở nơi khác: `Switch.adaptive`, `Slider.adaptive`, `Checkbox.adaptive`, `Radio.adaptive`, `CircularProgressIndicator.adaptive`, `AlertDialog.adaptive` (kèm `showAdaptiveDialog`), `Icons.adaptive.share`… Riêng `Switch` tuỳ biến được thêm qua `ThemeData.adaptations` (`Adaptation<SwitchThemeData>`).

Ba chiến lược, chi phí tăng dần:

1. **Material ở mọi nơi, chỉnh theo nền tảng**: một `MaterialApp`, `.adaptive` cho switch, dialog, loading; phần lớn app thương mại chọn cách này.
2. **Design system riêng của công ty** trên `ThemeData` (như Ví dụ thực tế): giống nhau mọi nền tảng, chỉ chuyển trang và cử chỉ back theo nền tảng.
3. **Hai cây UI** (`MaterialApp` cho Android, `CupertinoApp` cho iOS): "native" nhất nhưng gần gấp đôi chi phí UI và test.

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

- **Thêm dependency, đổi import, API giữ nguyên.** Thêm `material_ui` (và `cupertino_ui` nếu dùng widget Cupertino) vào `dependencies`. Theo hướng dẫn migrate chính thức, tên symbol và class không đổi, chỉ khác thư viện chứa chúng. Template 3.50 vẫn giữ `uses-material-design: true` (đóng gói font Material Icons).
- **Widget nền tảng không đổi.** `package:flutter/widgets.dart` vẫn trong framework; code chỉ dùng widget nền tảng không cần `material_ui`.
- **Hai thư viện là hai kiểu khác nhau.** `ColorScheme` của `package:flutter/material.dart` và của `package:material_ui` là hai class khác nhau. Trộn import, hoặc dùng package chưa migrate có API công khai nhận `ThemeData`, `ColorScheme`, `TextTheme`, sẽ gây lỗi kiểu.
- **Localization có bẫy.** Delegate Material và Cupertino chuyển vào package mới (`GlobalMaterialLocalizations.delegates` của `material_ui` gồm cả Cupertino và Widgets). Bản cùng tên trong `flutter_localizations` bị deprecate ở 3.50 và phục vụ kiểu `MaterialLocalizations` cũ, còn hằng `AppLocalizations.localizationsDelegates` do gen-l10n 3.50 sinh ra vẫn trỏ bản cũ, nên dùng nó trong app đã migrate có thể làm date picker quay về tiếng Anh. Cách khai báo đúng ở [3.2.3 Localization and Internationalization](localization_i18n.md).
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

### Design system của công ty trên ThemeData

**Bài toán:** design system của một công ty thương mại điện tử gồm màu thương hiệu xanh ngọc, font Be Vietnam Pro, nút bo góc 12, ô nhập nền đặc, bốn màu trạng thái đơn hàng, thang khoảng cách 4/8/16/24/32; app có sáng, tối và tương phản cao, và developer viết màn hình mới không phải nhớ mã màu hay số pixel nào.

**Luồng dựng theme:**

1. `Brand` giữ token gốc (seed, font) ở một chỗ.
2. `AppTheme._build` sinh `ColorScheme.fromSeed` với `fidelity` để màu chính bám logo.
3. Áp font thương hiệu qua `fontFamily`.
4. Thêm component theme bằng `withComponentThemes` (mục 5) và `cardTheme`.
5. Gắn `ThemeExtension`: `OrderStatusColors` (mục 6) và `AppSpacing`, chọn instance theo brightness.
6. `MaterialApp` nhận bốn `ThemeData` (sáng, tối, hai bản tương phản cao), mỗi cái tính một lần.
7. Widget đọc qua extension trên `BuildContext` (`context.colors`, `context.spacing`).

```mermaid
flowchart LR
    B["(1) Brand: seed, font"] --> CS["(2) ColorScheme.fromSeed fidelity"]
    CS --> TT["(3) TextTheme với font thương hiệu"]
    TT --> CT["(4) Component themes"]
    CT --> EX["(5) ThemeExtension: trạng thái, spacing"]
    EX --> APP["(6) MaterialApp: light, dark, high contrast"]
    APP --> W["(7) Widget đọc qua context.colors, context.spacing"]
```

**Code:**

```dart
// lib/design_system/brand.dart
import 'package:material_ui/material_ui.dart';

abstract final class Brand { // (1) token gốc duy nhất
  static const Color seed = Color(0xFF00897B);
  static const String fontFamily = 'BeVietnamPro'; // khai báo trong pubspec, xem 3.2.2
}
```

```dart
// lib/design_system/app_spacing.dart
import 'dart:ui' show lerpDouble;

import 'package:material_ui/material_ui.dart';

@immutable
class AppSpacing extends ThemeExtension<AppSpacing> {
  const AppSpacing({
    required this.xs,
    required this.sm,
    required this.md,
    required this.lg,
    required this.xl,
  });

  final double xs;
  final double sm;
  final double md;
  final double lg;
  final double xl;

  static const AppSpacing regular = AppSpacing(xs: 4, sm: 8, md: 16, lg: 24, xl: 32);

  @override
  AppSpacing copyWith({double? xs, double? sm, double? md, double? lg, double? xl}) {
    return AppSpacing(
      xs: xs ?? this.xs,
      sm: sm ?? this.sm,
      md: md ?? this.md,
      lg: lg ?? this.lg,
      xl: xl ?? this.xl,
    );
  }

  @override
  AppSpacing lerp(AppSpacing? other, double t) {
    if (other == null) return this;
    return AppSpacing(
      xs: lerpDouble(xs, other.xs, t)!,
      sm: lerpDouble(sm, other.sm, t)!,
      md: lerpDouble(md, other.md, t)!,
      lg: lerpDouble(lg, other.lg, t)!,
      xl: lerpDouble(xl, other.xl, t)!,
    );
  }
}
```

```dart
// lib/design_system/app_theme.dart
import 'package:material_ui/material_ui.dart';

import 'app_spacing.dart';
import 'brand.dart';
import 'component_themes.dart';
import 'order_status_colors.dart';

abstract final class AppTheme {
  // (6) static final: mỗi ThemeData được tính đúng một lần, lần đầu được đọc
  static final ThemeData light = _build(Brightness.light);
  static final ThemeData dark = _build(Brightness.dark);
  static final ThemeData highContrastLight = _build(Brightness.light, contrastLevel: 1.0);
  static final ThemeData highContrastDark = _build(Brightness.dark, contrastLevel: 1.0);

  static ThemeData _build(Brightness brightness, {double contrastLevel = 0.0}) {
    final ColorScheme colorScheme = ColorScheme.fromSeed( // (2)
      seedColor: Brand.seed,
      brightness: brightness,
      dynamicSchemeVariant: DynamicSchemeVariant.fidelity,
      contrastLevel: contrastLevel,
    );

    final ThemeData base = ThemeData(
      colorScheme: colorScheme,
      fontFamily: Brand.fontFamily, // (3)
      extensions: <ThemeExtension<dynamic>>[ // (5)
        brightness == Brightness.dark ? OrderStatusColors.dark : OrderStatusColors.light,
        AppSpacing.regular,
      ],
    );

    return withComponentThemes(base).copyWith( // (4) nút, ô nhập từ mục 5
      cardTheme: CardThemeData(
        elevation: 0,
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(16),
          side: BorderSide(color: colorScheme.outlineVariant),
        ),
      ),
    );
  }
}
```

```dart
// lib/design_system/theme_context.dart
import 'package:material_ui/material_ui.dart';

import 'app_spacing.dart';
import 'order_status_colors.dart';

/// (7) Một điểm truy cập ngắn gọn; vẫn đi qua Theme.of nên vẫn đăng ký phụ thuộc.
extension AppThemeContext on BuildContext {
  ThemeData get theme => Theme.of(this);
  ColorScheme get colors => Theme.of(this).colorScheme;
  TextTheme get textStyles => Theme.of(this).textTheme;
  AppSpacing get spacing => Theme.of(this).extension<AppSpacing>()!;
  OrderStatusColors get statusColors => Theme.of(this).extension<OrderStatusColors>()!;
}
```

```dart
// lib/orders/order_tile.dart
import 'package:material_ui/material_ui.dart';

import '../design_system/order_status_colors.dart';
import '../design_system/theme_context.dart';
import 'order_status_chip.dart';

class OrderTile extends StatelessWidget {
  const OrderTile({
    super.key,
    required this.orderCode,
    required this.totalText,
    required this.status,
    required this.statusLabel,
  });

  final String orderCode;
  final String totalText;
  final OrderStatus status;
  final String statusLabel;

  @override
  Widget build(BuildContext context) {
    final spacing = context.spacing; // (7)
    return Card(
      child: Padding(
        padding: EdgeInsets.all(spacing.md),
        child: Row(
          children: [
            Expanded(
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  Text('Đơn $orderCode', style: context.textStyles.titleMedium),
                  SizedBox(height: spacing.xs),
                  Text(
                    totalText,
                    style: context.textStyles.bodyMedium?.copyWith(color: context.colors.onSurfaceVariant),
                  ),
                ],
              ),
            ),
            OrderStatusChip(status: status, label: statusLabel),
          ],
        ),
      ),
    );
  }
}
```

```dart
// lib/app.dart (phần MaterialApp)
MaterialApp(
  theme: AppTheme.light, // (6)
  darkTheme: AppTheme.dark,
  highContrastTheme: AppTheme.highContrastLight,
  highContrastDarkTheme: AppTheme.highContrastDark,
  themeMode: _themeMode, // giữ ở state như mục 7
  home: const OrderHistoryScreen(),
);
```

**Kết quả:** màn lịch sử đơn hàng hiện các thẻ viền mảnh, tiêu đề Be Vietnam Pro, khoảng cách 16, nhãn trạng thái đúng màu; chuyển tối thì mọi thứ, kể cả nhãn, chuyển mượt cùng nhau. Bật Increase Contrast trong cài đặt trợ năng (iOS 13+, Android API 34+), app chọn theme `contrastLevel: 1.0`. Đổi màu thương hiệu chỉ cần sửa `Brand.seed`. Luật code review: trong `lib/` ngoài `design_system/` không có `Color(0x` hay số pixel khoảng cách viết tay. Nếu thang khoảng cách không bao giờ đổi theo theme, một class hằng (`abstract final class Spacing { static const md = 16.0; }`) đơn giản hơn `ThemeExtension`.

### Các bài toán thường gặp khác

- **White-label nhiều brand.** Đổi `Brand` thành `BrandConfig` (seed, font, `OrderStatusColors` riêng) và `AppTheme.forBrand(config, brightness)`; brand do flavor quyết định (12.1.1 Flavors and Environments, chưa có bài). Widget không đổi vì chỉ đọc vai trò.
- **Dynamic color có fallback.** Bọc `MaterialApp` bằng `DynamicColorBuilder`: có scheme động (Android 12+) thì dùng `lightDynamic.harmonized()`, không thì scheme từ seed. Màu trạng thái nên `harmonizeWith(colorScheme.primary)` để không lạc tông mà vẫn giữ nghĩa.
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
- Token nghiệp vụ không có vai trò Material tương ứng (trạng thái đơn hàng, màu biểu đồ): `ThemeExtension`.
- Style mặc định của component: component theme thay cho widget bọc.

**Không nên:**

- Đưa dữ liệu hay state nghiệp vụ (người dùng hiện tại, giỏ hàng, cờ tính năng) vào `ThemeExtension`; đó là việc của state management (4.2.x, chưa có bài).
- Tạo token cho giá trị chỉ một widget dùng: để nó là hằng cục bộ.
- Bọc `Theme` quanh một nút đơn lẻ để đổi một màu: dùng tham số `style:` của chính nút đó.
- Tạo `ThemeData` hay gọi `ColorScheme.fromSeed` trong `build` của widget build thường xuyên.

Chọn Material, Cupertino hay hai cây UI theo ba chiến lược ở mục 10; chỉ tự dựng trên `widgets` khi design system khác Material tới mức ghi đè tốn hơn viết lại.

## Sai lầm thường gặp

**1. Hardcode màu và chữ thay vì đọc vai trò.**

```dart
// Sai: tối thì chữ đen trên nền tối
Text('Tổng cộng', style: TextStyle(color: Colors.black87, fontSize: 16));

// Đúng: vai trò và kiểu chữ từ theme
Text('Tổng cộng', style: Theme.of(context).textTheme.bodyLarge);
```

Phát hiện sớm: tìm `Colors.` và `Color(0x` ngoài thư mục design system khi review, hoặc golden test cả hai chế độ (11.1.2 Widget Testing and Golden Tests, chưa có bài).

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

Sửa: đọc theme trong widget con (`home: const HomeScreen()`) hoặc bọc `Builder`, cùng loại lỗi với banner ở mục 8.

**4. `copyWith(extensions: ...)` làm mất extension khác.**

```dart
// Sai: OrderStatusColors biến mất trong nhánh này
Theme.of(context).copyWith(extensions: [AppSpacing.regular.copyWith(md: 12)]);
```

`copyWith` **thay cả map** extension, không merge, nên `extension<OrderStatusColors>()!` ném lỗi trong nhánh đó. Sửa: truyền đủ, ví dụ `extensions: [...Theme.of(context).extensions.values, AppSpacing.regular.copyWith(md: 12)]` (map khoá theo kiểu nên phần tử cùng kiểu đứng sau thay phần tử trước).

**5. Quên đăng ký extension ở `darkTheme`, hoặc `lerp` trả `this`.** Thiếu ở `darkTheme` thì crash khi chuyển tối. `lerp` qua loa (`return this;`) làm token riêng "nhảy" ở cuối chuyển cảnh trong khi màu Material chuyển mượt. Viết `lerp` thật bằng `Color.lerp`, `lerpDouble`.

**6. Dùng API deprecated vì copy code cũ.** `colorScheme.background`, `surfaceVariant` (từ 3.22), `color.withOpacity(0.5)` (thay bằng `withValues(alpha: 0.5)` từ 3.27), `ThemeData.dialogBackgroundColor` (3.29), `indicatorColor` (3.32); `ThemeData(primarySwatch: …)` không ảnh hưởng component M3. Bật `flutter analyze` trong CI để cảnh báo không tích tụ.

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

- 2.2.1 pub.dev and Package Management (chưa có bài): thêm `material_ui`, `dynamic_color` và quản lý version.
- 4.1.1 ChangeNotifier and ValueNotifier (chưa có bài): đưa `ThemeMode` ra khỏi widget gốc.
- 6.1.1 SharedPreferences and Secure Storage (chưa có bài): lưu lựa chọn giao diện.
- 9.1.2 Implicit and Explicit Animated Widgets (chưa có bài): `AnimatedTheme` là một implicit animated widget.
- 11.1.2 Widget Testing and Golden Tests (chưa có bài): golden test cho cả sáng và tối.
- 12.1.1 Flavors and Environments (chưa có bài): theme theo brand khi build white-label.

## Developer Curiosity Checklist

- Vì sao widget không gọi `Theme.of` thì không build lại khi đổi dark mode, còn `FilledButton` không truyền `style` vẫn build lại?
- Một `FilledButtonTheme` cục bộ chỉ đặt `minimumSize` làm mất bo góc cấp app. Vì sao, và sửa bằng gì?
- Cùng seed `#FF6D00`, vì sao `tonalSpot` cho nút cam nâu còn `fidelity` cho cam rực? Khi nào nên ghi đè thẳng `primary`?
- Điều gì xảy ra với nhãn trạng thái nếu `OrderStatusColors.lerp` trả `this`?
- App của bạn đang ở Flutter nào, và còn package nào import `package:flutter/material.dart`?

## Tham khảo

- [Use themes to share colors and font styles](https://docs.flutter.dev/cookbook/design/themes): theme cấp app, override bằng `Theme` và `copyWith`, thứ tự ưu tiên style.
- API: [ThemeData](https://api.flutter.dev/flutter/material/ThemeData-class.html), [Theme.of](https://api.flutter.dev/flutter/material/Theme/of.html), [ColorScheme.fromSeed](https://api.flutter.dev/flutter/material/ColorScheme/ColorScheme.fromSeed.html), [DynamicSchemeVariant](https://api.flutter.dev/flutter/material/DynamicSchemeVariant.html), [ThemeExtension](https://api.flutter.dev/flutter/material/ThemeExtension-class.html), [TextTheme](https://api.flutter.dev/flutter/material/TextTheme-class.html), [MaterialApp.themeMode](https://api.flutter.dev/flutter/material/MaterialApp/themeMode.html), [CupertinoThemeData](https://api.flutter.dev/flutter/cupertino/CupertinoThemeData-class.html), [CupertinoDynamicColor](https://api.flutter.dev/flutter/cupertino/CupertinoDynamicColor-class.html).
- Source framework (Flutter 3.50.0; `material_ui` 1.0.0 là bản sao của code này, các bản sau có thể khác): [material/theme.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/material/theme.dart) (`Theme.of`, `_InheritedTheme`), [material/theme_data.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/material/theme_data.dart) (`ThemeExtension`, `localize`, `lerp`), [material/app.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/material/app.dart) (`_themeBuilder`, `AnimatedTheme`), [material/button_style_button.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/material/button_style_button.dart) (thứ tự tìm style), [material/typography.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/material/typography.dart).
- Breaking changes: [Material 3 by default](https://docs.flutter.dev/release/breaking-changes/material-3-default), [New ColorScheme roles](https://docs.flutter.dev/release/breaking-changes/new-color-scheme-roles), [material_color_utilities update](https://docs.flutter.dev/release/breaking-changes/material-color-utilities), [danh sách breaking changes](https://docs.flutter.dev/release/breaking-changes).
- Tách Material và Cupertino: [Flutter's Material and Cupertino code freeze](https://flutter.dev/blog/flutters-material-and-cupertino-code-freeze), [Material and Cupertino decoupling are here](https://flutter.dev/blog/decoupling-material-cupertino), [What's new in Flutter 3.47](https://flutter.dev/blog/whats-new-in-flutter-3-47), [What's new in Flutter 3.50](https://flutter.dev/blog/whats-new-in-flutter-3-50), [Migrate to standalone material_ui and cupertino_ui packages](https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui), issue [flutter/flutter#101479](https://github.com/flutter/flutter/issues/101479), PR deprecate [flutter/flutter#192957](https://github.com/flutter/flutter/pull/192957).
- Package: [material_ui](https://pub.dev/packages/material_ui) (và [changelog](https://pub.dev/packages/material_ui/changelog)), [cupertino_ui](https://pub.dev/packages/cupertino_ui), [dynamic_color](https://pub.dev/packages/dynamic_color).
- [Introduce Theme extensions (flutter/flutter#98033)](https://github.com/flutter/flutter/pull/98033).
- Material Design 3: [Color roles](https://m3.material.io/styles/color/roles), [Material Theme Builder](https://m3.material.io/theme-builder).
