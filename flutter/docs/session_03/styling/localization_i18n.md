---
id: flutter.styling.localization_i18n
title: Localization and Internationalization
summary: Internationalization (i18n) là thiết kế app sao cho chuỗi, số nhiều, số, tiền, ngày giờ và hướng chữ không nằm cứng trong code mà được tra theo locale; localization (l10n) là cung cấp dữ liệu cho từng locale cụ thể. Trong Flutter, widget Localizations giữ locale đã chọn và bộ tài nguyên của locale đó trên cây widget, còn gen-l10n sinh class AppLocalizations từ file ARB để widget tra chuỗi qua AppLocalizations.of(context).
status: published
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 25 phút
tags: [flutter, session-03, localization, i18n, l10n, intl, arb, gen-l10n]
prerequisites: [flutter.widgets.inherited_widget, flutter.widgets.stateless_stateful]
related: [flutter.styling.material_cupertino, flutter.widgets.responsive_adaptive_layout, flutter.async.futures_async_await, flutter.dart.classes_mixins_sealed]
learning_outcomes:
  - Phân biệt được internationalization và localization, và vai trò của flutter_localizations, intl và gen-l10n trên đường đi từ file ARB tới chuỗi hiển thị.
  - Triển khai được gen-l10n theo cấu hình hiện tại (l10n.yaml, flutter generate, file sinh trong lib, không còn package:flutter_gen) và viết đúng cú pháp ICU cho placeholder có format, plural và select.
  - Giải thích được cách Flutter chọn locale từ danh sách ngôn ngữ của thiết bị và supportedLocales, và cách AppLocalizations.of(context) lấy chuỗi qua InheritedWidget của Localizations.
  - Áp dụng được NumberFormat và DateFormat theo locale cho tiền tệ, số và ngày giờ, và đổi ngôn ngữ trong app lúc đang chạy mà không mất state.
  - Nhận diện được các lỗi localization hay gặp ở production (ghép chuỗi, suy tiền tệ từ locale, thiếu key, quên cấu hình iOS, layout không theo hướng chữ) và kiểm tra chúng trong quy trình làm việc với translator.
knowledge_gap: >
  Không hiểu cơ chế localization khiến app ghép chuỗi bằng tay và sai số nhiều ở ngôn ngữ thứ ba,
  hiển thị giá VND kèm hai chữ số thập phân hoặc đổi ký hiệu tiền theo ngôn ngữ giao diện,
  để lọt key chưa dịch ra production mà không ai biết, date picker vẫn hiện tiếng Anh dù app đã dịch,
  và kẹt ở import package:flutter_gen không còn tồn tại khi nâng Flutter.
---

# Localization and Internationalization

## Vấn đề cần giải quyết

Một màn hình đơn hàng chứa nhiều thứ phụ thuộc vào ngôn ngữ và vùng của người dùng:

- **Chuỗi**: "Đang giao" hay "On the way".
- **Số nhiều**: tiếng Anh "1 item" nhưng "3 items"; tiếng Việt chỉ có một dạng; tiếng Nga có bốn dạng, tiếng Ả Rập có sáu.
- **Số và tiền**: người Việt đọc `1.250.000 ₫`, người Mỹ đọc `₫1,250,000`. Dấu chấm và dấu phẩy đổi vai, ký hiệu đổi chỗ, VND không có phần lẻ còn USD có hai chữ số thập phân.
- **Ngày giờ**: `17/11/2026 14:30` hay `11/17/2026 2:30 PM`.
- **Hướng chữ**: tiếng Ả Rập và tiếng Do Thái viết từ phải sang trái, cả layout phải lật.
- **Widget có sẵn**: nút "OK" của dialog, tooltip "Back", tên tháng trong date picker cũng cần dịch dù ta không tự viết chúng.

Cách làm ngây thơ là ghép chuỗi trong code:

```dart
// Mọi thứ đều sai khi đổi sang ngôn ngữ khác
Text('$count sản phẩm - Tổng: ${total.toStringAsFixed(2)} đ - ${date.day}/${date.month}');
```

Đoạn này khoá cứng ngôn ngữ và quy tắc số nhiều, in `1250000.00 đ`, đặt ngày trước tháng cho cả người Mỹ, và translator không làm việc được vì chuỗi nằm rải rác trong file Dart.

## Sau khi học xong

- Phân biệt được internationalization và localization, và vai trò của flutter_localizations, intl và gen-l10n trên đường đi từ file ARB tới chuỗi hiển thị.
- Triển khai được gen-l10n theo cấu hình hiện tại (l10n.yaml, flutter generate, file sinh trong lib, không còn package:flutter_gen) và viết đúng cú pháp ICU cho placeholder có format, plural và select.
- Giải thích được cách Flutter chọn locale từ danh sách ngôn ngữ của thiết bị và supportedLocales, và cách AppLocalizations.of(context) lấy chuỗi qua InheritedWidget của Localizations.
- Áp dụng được NumberFormat và DateFormat theo locale cho tiền tệ, số và ngày giờ, và đổi ngôn ngữ trong app lúc đang chạy mà không mất state.
- Nhận diện được các lỗi localization hay gặp ở production (ghép chuỗi, suy tiền tệ từ locale, thiếu key, quên cấu hình iOS, layout không theo hướng chữ) và kiểm tra chúng trong quy trình làm việc với translator.

## Localization và Internationalization là gì?

**Internationalization (i18n, quốc tế hoá)** là thiết kế app sao cho mọi thứ phụ thuộc ngôn ngữ và vùng (chuỗi, số nhiều, số, tiền, ngày giờ, hướng chữ) không nằm cứng trong code mà được **tra theo locale**. **Localization (l10n, bản địa hoá)** là cung cấp dữ liệu cho từng locale cụ thể: bản dịch, quy tắc số nhiều, mẫu định dạng. i18n làm một lần trong code; l10n lặp lại cho mỗi ngôn ngữ thêm vào.

**Mental model: bộ từ điển theo locale treo trên cây widget.** Widget `Localizations` là cái kệ đặt bộ từ điển của locale đang dùng. Widget nào cần chuỗi thì hỏi cái kệ gần nhất phía trên nó. Đổi locale là thay cả bộ từ điển trên kệ, và mọi widget đã từng hỏi được build lại với bộ mới.

## Cách hoạt động

### 1. Locale: ngôn ngữ, chữ viết, vùng

`Locale` (trong `dart:ui`) gồm ba phần theo chuẩn BCP 47 / Unicode:

| Phần | Ví dụ | Ý nghĩa |
|---|---|---|
| `languageCode` | `vi`, `en`, `zh` | Ngôn ngữ, bắt buộc |
| `scriptCode` | `Hans`, `Hant` | Hệ chữ viết, cần khi một ngôn ngữ có nhiều hệ chữ |
| `countryCode` | `VN`, `US`, `GB` | Vùng: chính tả (`color`/`colour`), định dạng ngày, tiền mặc định |

```dart
const Locale('vi');                 // tiếng Việt, không chỉ định vùng
const Locale('en', 'US');           // tiếng Anh Mỹ
const Locale.fromSubtags(languageCode: 'zh', scriptCode: 'Hant', countryCode: 'TW');
```

Thiết bị có một **danh sách ngôn ngữ ưu tiên** (ví dụ `[fr_FR, vi_VN]`), Flutter nhận qua `PlatformDispatcher.locales`; app khai báo `supportedLocales`. Ghép hai danh sách ra **một** locale gọi là locale resolution (mục 5).

Locale chỉ quyết định **cách viết** (ngôn ngữ, dấu phân cách, thứ tự ngày tháng). **Tiền tệ** là thuộc tính của dữ liệu (giá VND vẫn là VND khi giao diện chuyển sang tiếng Anh), **múi giờ** là thuộc tính của thiết bị hoặc sự kiện; cả hai không suy ra được từ locale.

### 2. Các thành phần: flutter_localizations, material_ui, intl và gen-l10n

| Thành phần | Là gì | Cung cấp |
|---|---|---|
| `flutter_localizations` | Package đi kèm SDK | Bản dịch cho tầng widgets (`GlobalWidgetsLocalizations`, gồm hướng chữ) và nạp dữ liệu ngày tháng của `intl` |
| `material_ui` / `cupertino_ui` | Package Material/Cupertino trên pub.dev | `GlobalMaterialLocalizations` / `GlobalCupertinoLocalizations`: chuỗi của widget Material/Cupertino (82 ngôn ngữ ở `material_ui` 1.2.0) |
| `intl` | Package của Dart team | Dữ liệu CLDR và `NumberFormat`, `DateFormat`, `Intl.pluralLogic`, `Intl.selectLogic` |
| gen-l10n | Lệnh trong `flutter` tool | Đọc file ARB, sinh class `AppLocalizations` với một getter hoặc method cho mỗi chuỗi |

Tất cả gặp nhau ở `MaterialApp` (hoặc `CupertinoApp`, `WidgetsApp`) qua hai tham số:

- `supportedLocales`: các locale app có bản dịch.
- `localizationsDelegates`: danh sách **delegate**. Mỗi `LocalizationsDelegate<T>` cho biết nó hỗ trợ locale nào (`isSupported`) và tạo đối tượng tài nguyên kiểu `T` cho locale đó (`load`).

#### Ví dụ: date picker vẫn hiện tiếng Anh dù app đã dịch

**Bài toán:** app đặt lịch giao hàng đã dịch chuỗi riêng sang tiếng Việt, nhưng `showDatePicker` vẫn hiện "Select date", "Cancel" và tên tháng tiếng Anh.

**Nguyên nhân và cách sửa:** `showDatePicker` lấy chuỗi từ `MaterialLocalizations.of(context)`, không từ bản dịch của app. Không delegate nào hỗ trợ `vi` cho kiểu `MaterialLocalizations` thì `MaterialApp` dùng bản tiếng Anh Mỹ mặc định (`DefaultMaterialLocalizations`) và ở debug in cảnh báo "Warning: This application's locale, vi, is not supported by all of its localization delegates." Code Material trong bài import `package:material_ui/material_ui.dart`; vì sao Material tách khỏi framework từ Flutter 3.47 và cách migrate xem ở [3.2.1 Material 3 and Cupertino Styling](material_cupertino_styling.md).

```yaml
# pubspec.yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_localizations: # GlobalWidgetsLocalizations; code gen-l10n sinh ra cũng import nó
    sdk: flutter
  material_ui: ^1.1.0
  intl: any
```

```dart
// main.dart
import 'package:material_ui/material_ui.dart';

MaterialApp(
  supportedLocales: const [Locale('en'), Locale('vi')],
  // Bản của material_ui: gồm delegate Cupertino, Material và Widgets
  localizationsDelegates: GlobalMaterialLocalizations.delegates,
  home: const DeliverySchedulePage(),
);
```

**Kết quả:** khi thiết bị đặt tiếng Việt, date picker hiện "Chọn ngày", nút "Huỷ" và tên tháng tiếng Việt. Lệnh thêm dependency (`flutter pub add`) học ở 2.2.1 pub.dev and Package Management (chưa có bài).

> [!WARNING]
> Từ Flutter 3.50, `GlobalMaterialLocalizations`/`GlobalCupertinoLocalizations` của `flutter_localizations` bị `@Deprecated`, thay bằng bản trong `material_ui`/`cupertino_ui`. Hai bản phục vụ hai kiểu `MaterialLocalizations` **khác nhau** (của `package:flutter/material.dart` cũ và của `material_ui`), nên delegate bản cũ không cấp chuỗi cho widget `material_ui`: date picker lại hiện tiếng Anh; import đầy đủ cả hai thư viện thì trùng tên (`ambiguous_import`). `AppLocalizations.localizationsDelegates` do gen-l10n 3.50 sinh ra vẫn trỏ tới bản cũ, nên app `material_ui` tự ghép `[AppLocalizations.delegate, ...GlobalMaterialLocalizations.delegates]`.

`intl: any` để pub chọn version thoả ràng buộc của `flutter_localizations` và `material_ui` (Flutter 3.50: `^0.20.3`); ghi version nằm ngoài ràng buộc đó thì `pub get` thất bại.

### 3. gen-l10n: từ file ARB tới class AppLocalizations

Chuỗi của app nằm trong file **ARB** (Application Resource Bundle): JSON với mỗi key là tên chuỗi, kèm key `@<tên>` chứa metadata cho translator và generator. **File template** (thường tiếng Anh) định nghĩa đầy đủ key và metadata; file của ngôn ngữ khác chỉ cần key và bản dịch.

```yaml
# pubspec.yaml
flutter:
  generate: true # bắt buộc để flutter tool chạy gen-l10n
```

```yaml
# l10n.yaml (ở thư mục gốc project)
arb-dir: lib/l10n
template-arb-file: app_en.arb
output-localization-file: app_localizations.dart
nullable-getter: false
```

```json
// lib/l10n/app_en.arb
{
  "@@locale": "en",
  "appTitle": "Shop",
  "@appTitle": {
    "description": "App name shown in the app bar and the OS task switcher."
  }
}
```

```json
// lib/l10n/app_vi.arb
{
  "@@locale": "vi",
  "appTitle": "Cửa hàng"
}
```

Mỗi lần `flutter pub get`, `flutter run` hoặc `flutter build`, tool đọc `l10n.yaml` và sinh code; chạy riêng thì gọi `flutter gen-l10n`. File sinh ra nằm **trong source của app**, tại `arb-dir` (hoặc `output-dir`), và được import như mọi file Dart:

```text
lib/l10n/
├── app_en.arb
├── app_vi.arb
├── app_localizations.dart      ← abstract class AppLocalizations + delegate
├── app_localizations_en.dart   ← class AppLocalizationsEn
└── app_localizations_vi.dart   ← class AppLocalizationsVi
```

```dart
import 'l10n/app_localizations.dart';
// hoặc: import 'package:shop/l10n/app_localizations.dart';
```

> [!IMPORTANT]
> **`package:flutter_gen` không còn tồn tại.** Bài viết cũ import `package:flutter_gen/gen_l10n/app_localizations.dart`, một synthetic package mà tool tự tạo (mặc định tới 3.29). Từ 3.32 code sinh vào `arb-dir`, từ 3.35 synthetic package bị gỡ hẳn: `synthetic-package: true` trong `l10n.yaml` làm lệnh dừng với lỗi, `false` chỉ còn cảnh báo "no longer has any effect" (vẫn vậy ở 3.50). Nâng cấp project cũ: xoá dòng `synthetic-package`, đổi import sang file trong `lib/`, giữ `flutter: generate: true`.

Một số tuỳ chọn `l10n.yaml` đáng biết:

| Tuỳ chọn | Mặc định | Tác dụng |
|---|---|---|
| `nullable-getter` | `true` | `false`: `AppLocalizations.of(context)` trả kiểu non-null, không phải viết `!` ở mọi chỗ |
| `untranslated-messages-file` | không có | Ghi ra JSON các key mà từng ngôn ngữ chưa dịch (mục 11) |
| `preferred-supported-locales` | không có | Đưa locale này lên đầu `supportedLocales`; mặc định xếp theo alphabet |
| `use-escaping` | `false` | Cho phép viết `{` `}` dạng chữ bằng nháy đơn (mục 6) |

> [!TIP]
> File sinh ra nằm trong `lib/`: hoặc commit chúng, hoặc đưa vào `.gitignore` và bảo đảm CI chạy `flutter gen-l10n` trước `flutter analyze`, nếu không CI sẽ báo lỗi import mà máy dev vẫn chạy.

### 4. AppLocalizations.of(context): chuỗi đi từ cây widget tới Text

`Localizations` là widget mà `WidgetsApp` (bên trong `MaterialApp`) đặt phía trên `Navigator`. Nó phân phối tài nguyên bằng một `InheritedWidget` riêng, đúng cơ chế đăng ký phụ thuộc và notify ở [3.1.2 InheritedWidget](../widgets/inherited_widget.md). Từ khi app khởi động tới khi một `Text` có chuỗi tiếng Việt:

1. `WidgetsApp` dựng `Localizations(locale: vi, delegates: [...])` với locale đã resolve (mục 5), thêm `DefaultWidgetsLocalizations.delegate` cuối danh sách làm dự phòng.
2. `_LocalizationsState.load(vi)`: với mỗi **kiểu** tài nguyên chỉ lấy delegate **đầu tiên** có `isSupported(vi)` trả `true`, rồi gọi `load(vi)`.
3. `AppLocalizations.delegate.load(vi)` trả `AppLocalizationsVi()` trong `SynchronousFuture`: có ngay, không chờ event loop.
4. Kết quả gom thành map `Type → tài nguyên` (`AppLocalizations → AppLocalizationsVi`, `MaterialLocalizations → MaterialLocalizationVi`...). `Localizations` build `_LocalizationsScope` (InheritedWidget giữ map) và `Directionality` lấy hướng chữ từ `WidgetsLocalizations`.
5. `AppLocalizations.of(context)` gọi `Localizations.of<AppLocalizations>`, bên trong là `dependOnInheritedWidgetOfExactType<_LocalizationsScope>()`: widget thành dependent của scope.
6. Scope trả `typeToResources[AppLocalizations]`, tức `AppLocalizationsVi`.
7. `l10n.cartItemCount(3)` chạy `Intl.pluralLogic` với `localeName = 'vi'`, trả `"3 sản phẩm"`.
8. Locale đổi: bước 2–4 tạo map mới, `updateShouldNotify` thấy map khác nên mọi dependent ở bước 5 build lại.

```mermaid
sequenceDiagram
    participant App as WidgetsApp
    participant Loc as _LocalizationsState
    participant Del as AppLocalizations.delegate
    participant Scope as _LocalizationsScope
    participant W as OrderSummaryPage
    App->>Loc: (1) Localizations(locale vi, delegates)
    Loc->>Del: (2) isSupported(vi) rồi load(vi)
    Del-->>Loc: (3) SynchronousFuture với AppLocalizationsVi
    Loc->>Scope: (4) build scope giữ map Type → tài nguyên, kèm Directionality
    W->>Scope: (5) AppLocalizations.of(context) đăng ký phụ thuộc
    Scope-->>W: (6) AppLocalizationsVi
    W->>W: (7) cartItemCount(3) trả "3 sản phẩm"
    Note over Loc,W: (8) locale đổi thì map mới, updateShouldNotify true, W build lại
```

Hệ quả: mọi chỗ gọi `of(context)` tự rebuild khi đổi ngôn ngữ; context của widget tạo `MaterialApp` nằm **trên** `Localizations` nên `of` trả `null` ở đó (vì vậy tiêu đề app dùng `onGenerateTitle: (context) => ...`, callback nhận context nằm dưới); và không lưu `AppLocalizations` vào field trong `initState` (gọi `dependOn...` ở đó là lỗi, xem 3.1.2, và bản lưu không đổi theo locale).

### 5. Locale resolution: chọn một locale từ hai danh sách

`LocalizationsResolver` mà `WidgetsApp` dùng chọn đúng **một** locale nằm trong `supportedLocales`:

1. Lấy danh sách ưu tiên của thiết bị từ `PlatformDispatcher.instance.locales`, ví dụ `[fr_FR, vi_VN]`.
2. Nếu `MaterialApp.locale` khác `null` (người dùng đã chọn ngôn ngữ trong app), danh sách đầu vào được thay bằng `[locale]`. Locale bị ép này **vẫn đi qua** các bước dưới.
3. Nếu có `localeListResolutionCallback` và nó trả `Locale` khác `null`, dùng kết quả đó.
4. Nếu không, thử `localeResolutionCallback`, callback cũ chỉ nhận phần tử **đầu** của danh sách.
5. Không có callback hoặc callback trả `null`: chạy `basicLocaleListResolution`. Với từng locale ưu tiên theo thứ tự, thử khớp đủ ba phần → `languageCode` + `scriptCode` → `languageCode` + `countryCode`; khớp là trả ngay. Nếu locale **trước đó** đã khớp chỉ `languageCode` thì trả kết quả đó. Nếu không, ghi nhận khớp chỉ `languageCode` của locale hiện tại (trả ngay nếu đây là locale số một) và khớp chỉ `countryCode` làm dự phòng, rồi sang locale kế.
6. Hết danh sách: dùng khớp `languageCode` đã ghi nhận, không có thì khớp `countryCode`, không có nữa thì `supportedLocales.first`.
7. Locale kết quả đưa vào `Localizations` (mục 4). Người dùng đổi ngôn ngữ hệ thống thì `didChangeLocales` chạy lại bước 1–6; kết quả khác locale cũ thì app rebuild.

```mermaid
flowchart TD
    A["(1) PlatformDispatcher.locales"] --> B{"(2) MaterialApp.locale khác null?"}
    B -- có --> C["Danh sách đầu vào = [locale]"]
    B -- không --> D
    C --> D{"(3) localeListResolutionCallback trả Locale?"}
    D -- có --> R["(7) Localizations nạp tài nguyên cho locale này"]
    D -- không --> E{"(4) localeResolutionCallback trả Locale?"}
    E -- có --> R
    E -- không --> F["(5) basicLocaleListResolution: lấy locale ưu tiên kế tiếp"]
    F --> G{"Khớp đủ, language+script hoặc language+country?"}
    G -- có --> R
    G -- không --> K{"Locale trước đã khớp languageCode?"}
    K -- có --> R
    K -- không --> H["Ghi nhận khớp languageCode hoặc countryCode"]
    H --> I{"Còn locale ưu tiên?"}
    I -- còn --> F
    I -- hết --> J["(6) khớp languageCode, rồi countryCode, rồi supportedLocales.first"]
    J --> R
```

Hai hệ quả. **Thứ tự `supportedLocales` là quyết định sản phẩm**: phần tử đầu là ngôn ngữ dự phòng; gen-l10n xếp alphabet nên `[en, vi]`, muốn dự phòng tiếng Việt thì khai báo `preferred-supported-locales: [vi]`. **Thuật toán mặc định không tính "khoảng cách" ngôn ngữ** theo Unicode TR35: app hỗ trợ `zh_Hans` và `zh_Hant`, thiết bị gửi `zh_TW` không có script thì rơi về khớp `languageCode` và chọn `zh` đầu tiên, có thể là chữ giản thể cho người Đài Loan; trường hợp này cần `localeListResolutionCallback`.

#### Ví dụ: người dùng có tiếng Việt ở vị trí thứ hai trong danh sách ngôn ngữ

**Bài toán:** app Việt–Anh muốn chọn tiếng Việt nếu tiếng Việt có **ở bất kỳ đâu** trong danh sách ưu tiên, còn lại tiếng Anh. Thử với `[fr_FR, vi_VN]` và `[ja_JP]`.

**Luồng chạy với thuật toán mặc định:** `fr_FR` không khớp gì; `vi_VN` chỉ khớp `languageCode` nên được ghi nhận; hết danh sách, trả `vi` (bước 6). `[ja_JP]` trả `supportedLocales.first` là `en`. Kết quả đúng nhưng chỉ vì thứ tự `[en, vi]` tình cờ hợp; callback đưa ý định vào code:

```dart
// main.dart, trong MaterialApp
localeListResolutionCallback: (deviceLocales, supported) {
  // (3) Có tiếng Việt ở bất kỳ vị trí nào thì chọn vi, còn lại tiếng Anh
  final prefersVietnamese =
      deviceLocales?.any((l) => l.languageCode == 'vi') ?? false;
  return prefersVietnamese ? const Locale('vi') : const Locale('en');
},
```

**Kết quả:** như trên nhưng không phụ thuộc thứ tự `supportedLocales`. Cái giá: thêm ngôn ngữ phải sửa callback; và vì callback cũng nhận `[locale]` khi người dùng chọn trong app (bước 2), nó phải trả lại đúng lựa chọn đó.

> [!NOTE]
> Locale đang dùng trong widget: `Localizations.localeOf(context)`. Đã có `l10n` thì `l10n.localeName` cho chuỗi locale đã chuẩn hoá (`'vi'`, `'en_US'`) để truyền vào `intl`.

### 6. ICU message: placeholder, plural, select

Giá trị trong ARB là **ICU MessageFormat**: cú pháp mô tả chỗ chèn giá trị và các nhánh theo số lượng hoặc lựa chọn. Lợi ích chính: **quyết định ngữ pháp nằm trong bản dịch**, không nằm trong code. Code chỉ truyền `count = 3`; bản tiếng Anh tự chọn "items", bản tiếng Việt không cần chọn.

**Placeholder** đặt trong `{}`, khai báo trong metadata với `type` (`String`, `int`, `double`, `num`, `DateTime`, `Object`) và tuỳ chọn `format`:

```json
"greeting": "Hello, {userName}!",
"@greeting": {
  "description": "Greeting on the home screen.",
  "placeholders": {
    "userName": { "type": "String", "example": "Lan" }
  }
}
```

**Plural**: `{count, plural, =0{...} =1{...} other{...}}`. Nhánh hợp lệ gồm `=0`, `=1`, `=2` (khớp đúng số) và các **category** của CLDR: `zero`, `one`, `two`, `few`, `many`, `other`; chỉ `other` bắt buộc. Mỗi ngôn ngữ dùng một tập category: tiếng Việt chỉ có `other`, tiếng Anh có `one` và `other`, tiếng Nga có `one`, `few`, `many`, `other`. Translator viết đúng các nhánh ngôn ngữ mình cần, và `Intl.pluralLogic` chọn nhánh theo quy tắc CLDR của locale lúc chạy.

**Select**: `{status, select, pending{...} shipping{...} other{...}}`. So sánh phân biệt hoa thường, giá trị không khớp rơi vào `other`; hợp với giá trị enum từ server. Plural và select lồng nhau được (từ Flutter 3.7).

**Format** của số dùng tên constructor của `NumberFormat` (`compact`, `currency`, `decimalPattern`, `percentPattern`, `simpleCurrency`...); tham số tên như `name`, `decimalDigits` truyền qua `optionalParameters`. **Format** của `DateTime` dùng tên skeleton của `DateFormat` (`yMd`, `yMMMd`, `jm`...), ghép bằng `+` (`"yMMMd+jm"` sinh `DateFormat.yMMMd(locale).add_jm()`), hoặc pattern tự do khi đặt `"isCustomDateFormat": "true"`.

#### Ví dụ: số sản phẩm trong giỏ và trạng thái đơn hàng

**Bài toán:** badge giỏ hàng cần "Your cart is empty" / "1 item" / "3 items" và "Giỏ hàng trống" / "3 sản phẩm"; nhãn trạng thái nhận `pending`/`shipping`/`delivered` từ API; dòng ngày đặt cần cả ngày và giờ.

```json
// lib/l10n/app_en.arb (trích)
"cartItemCount": "{count, plural, =0{Your cart is empty} =1{1 item} other{{count} items}}",
"@cartItemCount": {
  "description": "Number of products in the cart, shown on the cart badge and summary.",
  "placeholders": {
    "count": { "type": "int", "format": "decimalPattern" }
  }
},
"orderStatus": "{status, select, pending{Waiting for confirmation} shipping{On the way} delivered{Delivered} other{Unknown status}}",
"@orderStatus": {
  "description": "Order status label. status is one of: pending, shipping, delivered.",
  "placeholders": {
    "status": { "type": "String" }
  }
},
"orderPlacedAt": "Ordered on {date}",
"@orderPlacedAt": {
  "description": "Order date and time in the order summary.",
  "placeholders": {
    "date": { "type": "DateTime", "format": "yMMMd+jm" }
  }
}
```

```json
// lib/l10n/app_vi.arb (trích)
"cartItemCount": "{count, plural, =0{Giỏ hàng trống} other{{count} sản phẩm}}",
"orderStatus": "{status, select, pending{Chờ xác nhận} shipping{Đang giao} delivered{Đã giao} other{Không rõ trạng thái}}",
"orderPlacedAt": "Đặt lúc {date}"
```

Bản tiếng Việt không có nhánh `=1` vì tiếng Việt không đổi dạng theo số. `{count}` trong nhánh là giá trị **đã format** theo `decimalPattern`, nên 1200 hiện "1,200 items" và "1.200 sản phẩm".

```dart
// Trong build của màn hình đơn hàng
final l10n = AppLocalizations.of(context);
Text(l10n.cartItemCount(order.itemCount));
Text(l10n.orderStatus(order.status.name)); // enum OrderStatus { pending, shipping, delivered }
Text(l10n.orderPlacedAt(order.placedAt));
```

**Kết quả** (`intl` 0.20.3):

| Gọi | `en` | `vi` |
|---|---|---|
| `cartItemCount(0)` | Your cart is empty | Giỏ hàng trống |
| `cartItemCount(1)` | 1 item | 1 sản phẩm |
| `cartItemCount(3)` | 3 items | 3 sản phẩm |
| `orderStatus('shipping')` | On the way | Đang giao |
| `orderPlacedAt(DateTime(2026, 11, 17, 14, 30))` | Ordered on Nov 17, 2026 2:30 PM | Đặt lúc 17 thg 11, 2026 14:30 |

`{` và `}` là ký tự điều khiển của ICU. Cần chúng dạng chữ thì bật `use-escaping: true` và bọc trong nháy đơn (`'{'`); nháy đơn dạng chữ viết thành hai nháy liền (`''`).

### 7. Số, tiền tệ và ngày giờ theo locale với intl

ARB hợp khi định dạng là một phần của câu và **cố định** (ngưỡng miễn phí vận chuyển luôn tính bằng VND). Nhưng tiền tệ thường đến từ dữ liệu: cùng một danh sách có sản phẩm giá VND và gói dịch vụ giá USD. Khi đó gọi `intl` trực tiếp, truyền **locale của giao diện** và **mã tiền tệ của dữ liệu**:

`NumberFormat.simpleCurrency` in ký hiệu ngắn và lấy số chữ số thập phân theo ISO 4217 (VND 0, USD 2); `currency` mặc định in mã; `decimalPattern`, `compact` cho số thường và số rút gọn ("1,25 Tr", "1.25M"). Skeleton của `DateFormat` (`yMd`, `jm`...) chỉ mô tả **thành phần** cần hiện, thứ tự và dấu phân cách do locale quyết định; pattern cứng như `'dd/MM/yyyy'` bỏ qua quy tắc của locale.

| Biểu thức (`intl` 0.20.3) | `vi` | `en` |
|---|---|---|
| `simpleCurrency(name: 'VND').format(1250000)` | 1.250.000 ₫ | ₫1,250,000 |
| `simpleCurrency(name: 'USD').format(49.99)` | 49,99 $ | $49.99 |
| `currency(name: 'VND').format(1250000)` | 1.250.000 VND | VND1,250,000 |
| `simpleCurrency()` không truyền `name` | 1.250.000 ₫ (VND) | $1,250,000.00 (USD) |
| `DateFormat.yMd()` | 17/11/2026 | 11/17/2026 |
| `DateFormat.yMMMMEEEEd()` | Thứ Ba, 17 tháng 11, 2026 | Tuesday, November 17, 2026 |

Dòng thứ tư là cái bẫy: không truyền `name` thì `intl` lấy tiền tệ **mặc định của locale**, nên đổi giao diện sang tiếng Anh biến 1.250.000 đồng thành 1.250.000 đô la.

#### Ví dụ: hiển thị giá sản phẩm VND và gói dịch vụ USD

**Bài toán:** màn hình thanh toán hiện giá sản phẩm (VND) và phí giao nhanh quốc tế (USD), đúng cách viết của ngôn ngữ giao diện.

```dart
// money.dart
import 'package:intl/intl.dart';

/// Số tiền luôn đi kèm mã tiền tệ của chính nó (ISO 4217), không suy từ locale.
class Money {
  const Money(this.amount, this.currencyCode);

  final num amount; // VND: 1250000, USD: 49.99
  final String currencyCode; // 'VND', 'USD'
}

/// Locale quyết định dấu phân cách và vị trí ký hiệu,
/// currencyCode quyết định ký hiệu và số chữ số thập phân.
String formatMoney(Money money, String localeName) {
  final format = NumberFormat.simpleCurrency(
    locale: localeName,
    name: money.currencyCode,
  );
  return format.format(money.amount);
}
```

```dart
// Trong build
final l10n = AppLocalizations.of(context);
Text(l10n.orderTotal(formatMoney(const Money(1250000, 'VND'), l10n.localeName)));
Text(l10n.orderTotal(formatMoney(const Money(49.99, 'USD'), l10n.localeName)));
```

với `"orderTotal": "Total: {amount}"`, placeholder `amount` kiểu `String`: câu do translator quyết định, con số đã format sẵn.

**Kết quả:** tiếng Việt "Tổng cộng: 1.250.000 ₫" và "Tổng cộng: 49,99 $"; tiếng Anh "Total: ₫1,250,000" và "Total: $49.99". Giá trị tiền không đổi, chỉ cách viết đổi; quy đổi tỷ giá là nghiệp vụ, không phải localization.

> [!WARNING]
> `DateFormat` không đổi múi giờ. Thời điểm từ API thường là UTC; gọi `.toLocal()` (hoặc chuyển sang múi giờ của cửa hàng nếu nghiệp vụ yêu cầu) **trước** khi format.

### 8. Hướng chữ: RTL và Directionality

Ở bước 4 mục 4, `Localizations` bọc cây con trong `Directionality` lấy từ `WidgetsLocalizations` của locale; `GlobalWidgetsLocalizations` trả `TextDirection.rtl` cho các ngôn ngữ như `ar`, `he`, `fa`, `ur`. Widget đọc hướng qua `Directionality.of(context)`: `Row` xếp con từ phải sang trái, `Text` căn theo đầu dòng, `ListTile` đặt `leading` bên phải.

Để layout tự lật, code nói theo **đầu/cuối** (start/end) thay vì **trái/phải**:

| Theo trái/phải (không lật) | Theo hướng chữ (tự lật) |
|---|---|
| `EdgeInsets.only(left: 16)` | `EdgeInsetsDirectional.only(start: 16)` |
| `Alignment.centerLeft` | `AlignmentDirectional.centerStart` |
| `Positioned(left: 0)` | `PositionedDirectional(start: 0)` |
| `TextAlign.left` | `TextAlign.start` |

Icon như `Icons.arrow_back` có `matchTextDirection: true` nên tự lật; ảnh mũi tên tự vẽ thì phải tự xử lý. Viết `start`/`end` từ đầu không tốn gì, còn sửa sau khi thêm tiếng Ả Rập thì phải rà toàn bộ layout (bố trí widget thuộc [3.1.3 Responsive and Adaptive Layout](../widgets/responsive_adaptive_layout.md)). Xem nhanh layout RTL: bọc màn hình trong `Directionality(textDirection: TextDirection.rtl, child: ...)` ở widget test hoặc màn hình debug.

### 9. Đổi ngôn ngữ trong app lúc đang chạy

Mặc định app theo ngôn ngữ thiết bị. Cho người dùng chọn ngôn ngữ riêng: giữ lựa chọn ở **state phía trên `MaterialApp`** và truyền vào `MaterialApp.locale` (`null` là theo thiết bị). Ví dụ dùng `ValueNotifier` (object giữ một giá trị và báo listener khi giá trị đổi, học ở 4.1.1 ChangeNotifier and ValueNotifier (chưa có bài)); app thật đặt state này trong giải pháp state management của Session 04 và lưu bằng 6.1.1 SharedPreferences and Secure Storage (chưa có bài).

1. Người dùng chọn "English" trong sheet; `onChanged` gọi `controller.select(Locale('en'))`.
2. `LocaleController` (một `ValueNotifier<Locale?>`) gán `value` và báo listener.
3. `ValueListenableBuilder` build lại `MaterialApp` với `locale: Locale('en')`.
4. `WidgetsApp` resolve `[en]` (mục 5, bước 2) và build `Localizations` với locale mới.
5. `_LocalizationsState.didUpdateWidget` thấy locale khác, gọi `load(en)`, có ngay map tài nguyên mới (`SynchronousFuture`).
6. `updateShouldNotify` trả `true`: mọi widget đã gọi `AppLocalizations.of`, `MaterialLocalizations.of`, `Localizations.localeOf` được đánh dấu build lại.
7. Frame kế tiếp hiện tiếng Anh. Navigator stack, text đang gõ, vị trí cuộn và bottom sheet đang mở **giữ nguyên**, vì element và `State` không bị thay, chỉ build lại.

```mermaid
sequenceDiagram
    actor User as Người dùng
    participant Sheet as LanguageSettingsSheet
    participant Ctrl as LocaleController
    participant App as MaterialApp
    participant Loc as Localizations
    participant Dep as Widget gọi of(context)
    User->>Sheet: (1) chọn English
    Sheet->>Ctrl: (2) select(Locale en), notifyListeners
    Ctrl->>App: (3) ValueListenableBuilder build MaterialApp(locale en)
    App->>Loc: (4) resolve [en], Localizations(locale en)
    Loc->>Loc: (5) didUpdateWidget, load(en), map tài nguyên mới
    Loc->>Dep: (6) updateShouldNotify true, đánh dấu dependent
    Dep-->>User: (7) frame kế tiếp hiện tiếng Anh, state giữ nguyên
```

Code đầy đủ nằm trong phần Ví dụ thực tế (`locale_controller.dart`, `main.dart`, `language_settings_sheet.dart`, comment `// (1)` tới `// (4)`).

Trên Android, đổi ngôn ngữ không tạo lại Activity: template `flutter create` khai báo `locale|layoutDirection` trong `android:configChanges` của `MainActivity`, nên đổi ngôn ngữ hệ thống cũng chỉ đi vào Flutter dưới dạng `didChangeLocales` (mục 5, bước 7).

### 10. Cấu hình nền tảng: iOS và Android

Bản dịch nằm trong code Dart, nhưng **hệ điều hành** không đọc code Dart; nó cần metadata riêng để biết app hỗ trợ ngôn ngữ nào.

**iOS** coi app chỉ có ngôn ngữ phát triển (thường là tiếng Anh) nếu bundle không khai báo thêm: Settings không có mục chọn tiếng Việt cho app, App Store không liệt kê tiếng Việt. Nên làm cả hai cách: thêm ngôn ngữ trong Xcode (project Runner → Info → Localizations → `+`, cách docs.flutter.dev hướng dẫn; Xcode tạo thư mục `vi.lproj`), và key `CFBundleLocalizations` trong `Info.plist` (cách comment đầu file `app_localizations.dart` hướng dẫn; Apple mô tả key này là các localization app tự xử lý ngoài `.lproj`, đúng trường hợp Flutter).

```xml
<!-- ios/Runner/Info.plist -->
<key>CFBundleLocalizations</key>
<array>
  <string>en</string>
  <string>vi</string>
</array>
```

**Android** không cần khai báo để hiển thị bản dịch. Muốn app có trong mục ngôn ngữ riêng cho từng app (Android 13+), khai báo `android:localeConfig="@xml/locales_config"` trong thẻ `<application>` và tạo `res/xml/locales_config.xml` liệt kê các locale. AGP tự sinh file này dựa vào thư mục `res/values-*`, thứ app Flutter thường không có, nên hãy viết tay. Khi người dùng chọn ngôn ngữ ở đó, hệ thống đổi locale trong `Configuration` của app, và engine Android (`LocalizationPlugin`) gửi `Configuration.getLocales()` sang Dart, nên lựa chọn hiện ra như ngôn ngữ đầu của `PlatformDispatcher.locales`. Điều này suy từ source engine, docs Flutter chưa mô tả: kiểm trên thiết bị thật trước khi dựa vào nó.

Mọi danh sách ở đây phải khớp `AppLocalizations.supportedLocales`.

### 11. Làm việc với translator và kiểm tra thiếu key

Nhiều hệ thống quản lý bản dịch (TMS) đọc và ghi ARB trực tiếp, nên quy trình thường là: developer thêm key vào **file template**, TMS đưa key mới cho translator, bản dịch được kéo về thành các file `app_<locale>.arb`. Để quy trình không sinh lỗi:

- **Metadata là ngữ cảnh**: `description` nói chuỗi nằm ở đâu, giới hạn độ dài, các giá trị của select; `example` cho thấy câu hoàn chỉnh.
- **Key đặt theo ý nghĩa** (`orderStatusShipping`, không phải `onTheWay`), và không dùng lại một key cho hai ngữ cảnh chỉ vì tiếng Anh trùng chữ ("Order" danh từ và động từ).

**Key thiếu không làm build lỗi.** `app_vi.arb` thiếu key thì gen-l10n dùng chuỗi **của file template** cho key đó và chỉ in tóm tắt trên console: người dùng thấy câu tiếng Anh lạc giữa màn hình, không test nào thất bại.

#### Ví dụ: chặn bản dịch thiếu trước khi merge

**Bài toán:** developer thêm key `followSystem` vào `app_en.arb` nhưng chưa có bản tiếng Việt; CI phải báo trước khi bản build tới tay người dùng.

**Luồng chạy:**

1. `l10n.yaml` khai báo `untranslated-messages-file`, nên mỗi lần sinh code tool ghi JSON các key còn thiếu theo từng locale.
2. CI chạy `flutter gen-l10n`.
3. Script kiểm tra file: nội dung khác `{}` nghĩa là còn key thiếu, in danh sách và trả mã lỗi.

```mermaid
flowchart LR
    A["(1) l10n.yaml có untranslated-messages-file"] --> B["(2) CI chạy flutter gen-l10n"]
    B --> C{"(3) File JSON có key thiếu?"}
    C -- có --> D["In danh sách, CI thất bại"]
    C -- không --> E["Tiếp tục analyze và test"]
```

```yaml
# l10n.yaml
arb-dir: lib/l10n
template-arb-file: app_en.arb
output-localization-file: app_localizations.dart
nullable-getter: false
untranslated-messages-file: build/l10n_untranslated.json # (1)
```

```bash
# Bước CI
flutter gen-l10n                                                    # (2)
[ "$(tr -d '[:space:]' < build/l10n_untranslated.json)" = "{}" ] \
  || { cat build/l10n_untranslated.json; exit 1; }                  # (3)
```

**Kết quả:** thiếu bản dịch thì tool ghi file dạng `{"vi": ["followSystem"]}` và CI dừng, in đúng key thiếu. Đủ bản dịch thì file vẫn được ghi với nội dung `{}`, bước kiểm tra đi qua.

## Deep Dive: mã gen-l10n sinh ra

Đọc file sinh ra cho thấy chính xác điều gì xảy ra khi gọi `AppLocalizations.of(context)`. Phần cốt lõi của `app_localizations.dart` và `app_localizations_vi.dart` sinh từ ARB ở mục 6 (theo template gen-l10n của Flutter 3.50, đã lược comment):

```dart
// lib/l10n/app_localizations.dart (sinh tự động, không sửa tay)
abstract class AppLocalizations {
  AppLocalizations(String locale)
    : localeName = intl.Intl.canonicalizedLocale(locale.toString());

  final String localeName;

  static AppLocalizations of(BuildContext context) {
    return Localizations.of<AppLocalizations>(context, AppLocalizations)!;
  }

  static const LocalizationsDelegate<AppLocalizations> delegate =
      _AppLocalizationsDelegate();

  // Trỏ tới delegate của flutter_localizations (bản Material/Cupertino đã deprecated ở 3.50)
  static const List<LocalizationsDelegate<dynamic>> localizationsDelegates = [
    delegate,
    GlobalMaterialLocalizations.delegate,
    GlobalCupertinoLocalizations.delegate,
    GlobalWidgetsLocalizations.delegate,
  ];

  static const List<Locale> supportedLocales = <Locale>[Locale('en'), Locale('vi')];

  String get appTitle;
  String cartItemCount(int count);
  // ... một khai báo cho mỗi key
}

class _AppLocalizationsDelegate extends LocalizationsDelegate<AppLocalizations> {
  const _AppLocalizationsDelegate();

  @override
  Future<AppLocalizations> load(Locale locale) {
    return SynchronousFuture<AppLocalizations>(lookupAppLocalizations(locale));
  }

  @override
  bool isSupported(Locale locale) => <String>['en', 'vi'].contains(locale.languageCode);

  @override
  bool shouldReload(_AppLocalizationsDelegate old) => false;
}

AppLocalizations lookupAppLocalizations(Locale locale) {
  switch (locale.languageCode) {
    case 'en': return AppLocalizationsEn();
    case 'vi': return AppLocalizationsVi();
  }
  throw FlutterError('AppLocalizations.delegate failed to load unsupported locale "$locale". ...');
}
```

```dart
// lib/l10n/app_localizations_vi.dart (sinh tự động)
class AppLocalizationsVi extends AppLocalizations {
  AppLocalizationsVi([String locale = 'vi']) : super(locale);

  @override
  String get appTitle => 'Cửa hàng';

  @override
  String cartItemCount(int count) {
    final intl.NumberFormat countNumberFormat = intl.NumberFormat.decimalPattern(localeName);
    final String countString = countNumberFormat.format(count);
    String _temp0 = intl.Intl.pluralLogic(
      count,
      locale: localeName,
      other: '$countString sản phẩm',
      zero: 'Giỏ hàng trống',
    );
    return '$_temp0';
  }
}
```

Những điểm thiết kế đáng chú ý:

- **Mỗi ngôn ngữ là một subclass** của abstract class ([1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md)); key thiếu được chép chuỗi template vào để subclass vẫn compile. Gõ sai tên key là lỗi compile, không phải lỗi runtime như tra map theo string.
- **`isSupported` chỉ xét `languageCode`**, nên `vi_VN` được hỗ trợ dù ARB chỉ có `vi`. Có ARB theo vùng (`app_en_GB.arb`) thì generator sinh thêm nhánh `switch` theo `countryCode`/`scriptCode` trước, và `AppLocalizationsEnGb` kế thừa `AppLocalizationsEn`, chỉ override key khác biệt.
- **`load` trả `SynchronousFuture`** ([1.3.1 Futures and Async/Await](../../session_01/async/futures_async_await.md)): mọi delegate đồng bộ thì `_loadAll` gán tài nguyên ngay trong cùng lần build, không frame nào hiện locale cũ. Có delegate bất đồng bộ (`use-deferred-loading` trên web, delegate tải bản dịch từ server) thì `Localizations` giữ locale cũ tới khi tải xong, và lúc khởi động gọi `deferFirstFrame()` để chưa vẽ frame đầu.
- **`=0`, `=1` thành tham số `zero:`, `one:`** của `Intl.pluralLogic`, hàm này ưu tiên khớp **đúng số** rồi mới áp quy tắc CLDR. Vì `=1` và `one` cùng đổ vào `one`, một message không thể có hai nhánh khác nhau cho chúng (tool cảnh báo nhánh sau đè nhánh trước), và `=3` trở lên là lỗi cú pháp.

## Ví dụ thực tế

### Bài toán chính: app bán hàng Việt–Anh có giá, ngày giờ, số nhiều và đổi ngôn ngữ trong app

**Yêu cầu:** app theo ngôn ngữ thiết bị (tiếng Việt nếu có trong danh sách ưu tiên, ngược lại tiếng Anh), cho người dùng ép ngôn ngữ trong app, hiển thị đơn hàng gồm số sản phẩm, tổng tiền VND, ngày giờ đặt, trạng thái từ API, và banner miễn phí vận chuyển với ngưỡng luôn tính bằng VND. Code đã qua `flutter analyze` với `material_ui` 1.2.0.

```text
lib/
├── l10n/
│   ├── app_en.arb              ← template, có metadata
│   ├── app_vi.arb
│   └── app_localizations*.dart ← sinh bởi gen-l10n
├── money.dart                  ← Money + formatMoney (mục 7)
├── locale_controller.dart
├── main.dart
├── order_summary_page.dart
└── language_settings_sheet.dart
l10n.yaml                       ← như ví dụ mục 11
```

```json
// lib/l10n/app_en.arb
{
  "@@locale": "en",
  "appTitle": "Shop",
  "@appTitle": {
    "description": "App name shown in the app bar and the OS task switcher."
  },
  "greeting": "Hello, {userName}!",
  "@greeting": {
    "description": "Greeting on the home screen.",
    "placeholders": {
      "userName": { "type": "String", "example": "Lan" }
    }
  },
  "cartItemCount": "{count, plural, =0{Your cart is empty} =1{1 item} other{{count} items}}",
  "@cartItemCount": {
    "description": "Number of products in the cart, shown on the cart badge and summary.",
    "placeholders": {
      "count": { "type": "int", "format": "decimalPattern" }
    }
  },
  "orderPlacedAt": "Ordered on {date}",
  "@orderPlacedAt": {
    "description": "Order date and time in the order summary.",
    "placeholders": {
      "date": { "type": "DateTime", "format": "yMMMd+jm" }
    }
  },
  "orderStatus": "{status, select, pending{Waiting for confirmation} shipping{On the way} delivered{Delivered} other{Unknown status}}",
  "@orderStatus": {
    "description": "Order status label. status is one of: pending, shipping, delivered.",
    "placeholders": {
      "status": { "type": "String" }
    }
  },
  "orderTotal": "Total: {amount}",
  "@orderTotal": {
    "description": "Order total. amount is already formatted with its currency, for example $49.99 or 1.250.000 ₫.",
    "placeholders": {
      "amount": { "type": "String", "example": "$49.99" }
    }
  },
  "freeShippingThreshold": "Free shipping on orders over {amount}",
  "@freeShippingThreshold": {
    "description": "Promotion banner. The threshold is always in VND.",
    "placeholders": {
      "amount": {
        "type": "int",
        "format": "simpleCurrency",
        "optionalParameters": { "name": "VND" }
      }
    }
  },
  "languageSetting": "Language",
  "@languageSetting": {
    "description": "Title of the language setting."
  },
  "followSystem": "Use device language",
  "@followSystem": {
    "description": "Option to follow the device language."
  }
}
```

```json
// lib/l10n/app_vi.arb
{
  "@@locale": "vi",
  "appTitle": "Cửa hàng",
  "greeting": "Xin chào, {userName}!",
  "cartItemCount": "{count, plural, =0{Giỏ hàng trống} other{{count} sản phẩm}}",
  "orderPlacedAt": "Đặt lúc {date}",
  "orderStatus": "{status, select, pending{Chờ xác nhận} shipping{Đang giao} delivered{Đã giao} other{Không rõ trạng thái}}",
  "orderTotal": "Tổng cộng: {amount}",
  "freeShippingThreshold": "Miễn phí vận chuyển cho đơn từ {amount}",
  "languageSetting": "Ngôn ngữ",
  "followSystem": "Theo ngôn ngữ thiết bị"
}
```

```dart
// locale_controller.dart
import 'package:flutter/widgets.dart';

/// Giữ lựa chọn ngôn ngữ của người dùng. null nghĩa là theo ngôn ngữ thiết bị.
class LocaleController extends ValueNotifier<Locale?> {
  LocaleController([super.initial]);

  void select(Locale? locale) {
    value = locale; // (2) đổi state, ValueNotifier báo cho listener
    // Lưu lựa chọn để lần mở app sau dùng lại: xem 6.1.1 (chưa có bài).
  }
}
```

```dart
// main.dart
import 'package:material_ui/material_ui.dart';

import 'l10n/app_localizations.dart';
import 'locale_controller.dart';
import 'order_summary_page.dart';

void main() {
  runApp(ShopApp(localeController: LocaleController()));
}

class ShopApp extends StatelessWidget {
  const ShopApp({super.key, required this.localeController});

  final LocaleController localeController;

  @override
  Widget build(BuildContext context) {
    // (3) MaterialApp được build lại mỗi khi localeController đổi giá trị
    return ValueListenableBuilder<Locale?>(
      valueListenable: localeController,
      builder: (context, selectedLocale, _) {
        return MaterialApp(
          // Context của callback nằm dưới Localizations nên of() dùng được
          onGenerateTitle: (context) => AppLocalizations.of(context).appTitle,
          // (4) null: theo thiết bị; khác null: ép locale người dùng chọn
          locale: selectedLocale,
          supportedLocales: AppLocalizations.supportedLocales,
          // Không dùng AppLocalizations.localizationsDelegates: nó trỏ tới
          // delegate Material cũ của flutter_localizations (mục 2)
          localizationsDelegates: const [
            AppLocalizations.delegate,
            ...GlobalMaterialLocalizations.delegates, // của material_ui
          ],
          localeListResolutionCallback: (deviceLocales, supported) {
            final prefersVietnamese =
                deviceLocales?.any((l) => l.languageCode == 'vi') ?? false;
            return prefersVietnamese ? const Locale('vi') : const Locale('en');
          },
          home: OrderSummaryPage(localeController: localeController),
        );
      },
    );
  }
}
```

```dart
// order_summary_page.dart
import 'package:material_ui/material_ui.dart';

import 'l10n/app_localizations.dart';
import 'language_settings_sheet.dart';
import 'locale_controller.dart';
import 'money.dart';

enum OrderStatus { pending, shipping, delivered }

class Order {
  const Order({
    required this.itemCount,
    required this.total,
    required this.placedAt,
    required this.status,
  });

  final int itemCount;
  final Money total;
  final DateTime placedAt; // giờ địa phương; dữ liệu UTC từ API thì gọi toLocal() khi parse
  final OrderStatus status;
}

class OrderSummaryPage extends StatelessWidget {
  const OrderSummaryPage({super.key, required this.localeController});

  final LocaleController localeController;

  static final _order = Order(
    itemCount: 3,
    total: const Money(1250000, 'VND'),
    placedAt: DateTime(2026, 11, 17, 14, 30),
    status: OrderStatus.shipping,
  );

  @override
  Widget build(BuildContext context) {
    // Đăng ký phụ thuộc vào Localizations, lấy bộ chuỗi của locale hiện tại
    final l10n = AppLocalizations.of(context);
    return Scaffold(
      appBar: AppBar(
        title: Text(l10n.appTitle),
        actions: [
          IconButton(
            icon: const Icon(Icons.language),
            tooltip: l10n.languageSetting,
            onPressed: () => showModalBottomSheet<void>(
              context: context,
              builder: (_) => LanguageSettingsSheet(controller: localeController),
            ),
          ),
        ],
      ),
      body: ListView(
        padding: const EdgeInsetsDirectional.all(16),
        children: [
          Text(l10n.greeting('Lan')),
          Text(l10n.cartItemCount(_order.itemCount)),
          Text(l10n.orderPlacedAt(_order.placedAt)),
          Text(l10n.orderStatus(_order.status.name)),
          Text(l10n.orderTotal(formatMoney(_order.total, l10n.localeName))),
          Text(l10n.freeShippingThreshold(500000)),
        ],
      ),
    );
  }
}
```

```dart
// language_settings_sheet.dart
import 'package:material_ui/material_ui.dart';

import 'l10n/app_localizations.dart';
import 'locale_controller.dart';

class LanguageSettingsSheet extends StatelessWidget {
  const LanguageSettingsSheet({super.key, required this.controller});

  final LocaleController controller;

  @override
  Widget build(BuildContext context) {
    final l10n = AppLocalizations.of(context);
    return ValueListenableBuilder<Locale?>(
      valueListenable: controller,
      builder: (context, selected, _) {
        return RadioGroup<Locale?>(
          groupValue: selected,
          onChanged: controller.select, // (1) người dùng chọn một ngôn ngữ
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              ListTile(title: Text(l10n.languageSetting)),
              RadioListTile<Locale?>(value: null, title: Text(l10n.followSystem)),
              // Tên ngôn ngữ viết bằng chính ngôn ngữ đó, không dịch
              const RadioListTile<Locale?>(value: Locale('vi'), title: Text('Tiếng Việt')),
              const RadioListTile<Locale?>(value: Locale('en'), title: Text('English')),
            ],
          ),
        );
      },
    );
  }
}
```

**Kết quả** (thiết bị đặt `[fr_FR, vi_VN]`, mở sheet rồi bấm English):

| Dòng | Theo thiết bị (vi) | Sau khi chọn English |
|---|---|---|
| Tiêu đề | Cửa hàng | Shop |
| Lời chào | Xin chào, Lan! | Hello, Lan! |
| Số sản phẩm | 3 sản phẩm | 3 items |
| Ngày đặt | Đặt lúc 17 thg 11, 2026 14:30 | Ordered on Nov 17, 2026 2:30 PM |
| Trạng thái | Đang giao | On the way |
| Tổng | Tổng cộng: 1.250.000 ₫ | Total: ₫1,250,000 |
| Banner | Miễn phí vận chuyển cho đơn từ 500.000 ₫ | Free shipping on orders over ₫500,000 |

Bottom sheet vẫn mở trong lúc đổi ngôn ngữ, chuỗi trong sheet đổi ngay, tổng tiền vẫn là VND.

### Bài toán phụ: nội dung thông báo theo ngôn ngữ của khách, ngoài cây widget

Handler chạy nền dựng thông báo bằng ngôn ngữ khách chọn khi đặt hàng thì không có `BuildContext`. Hàm top-level `lookupAppLocalizations` do gen-l10n sinh ra lấy bộ chuỗi của một locale bất kỳ:

```dart
// order_notification.dart
import 'dart:ui';

import 'l10n/app_localizations.dart';

String buildShippedNotification({
  required String customerLanguageCode,
  required int itemCount,
}) {
  final isSupported = AppLocalizations.supportedLocales
      .any((l) => l.languageCode == customerLanguageCode);
  // lookupAppLocalizations ném FlutterError với locale không hỗ trợ, nên tự dự phòng
  final l10n = lookupAppLocalizations(Locale(isSupported ? customerLanguageCode : 'en'));
  return '${l10n.orderStatus('shipping')}: ${l10n.cartItemCount(itemCount)}';
}
```

Kết quả: `vi` cho "Đang giao: 1 sản phẩm", `en` cho "On the way: 1 item", `ja` rơi về tiếng Anh. Ngoài cây widget, dữ liệu ngày tháng của `intl` chưa chắc đã được nạp (trong app, delegate Material nạp nó), nên message có `DateTime` cần gọi `initializeDateFormatting()` từ `package:intl/date_symbol_data_local.dart` trước.

### Bài toán phụ: một vùng màn hình dùng ngôn ngữ khác phần còn lại

Nhân viên (giao diện tiếng Việt) xem trước hoá đơn đúng như khách nước ngoài nhận: `Localizations.override(context: context, locale: const Locale('en'), child: Builder(builder: (context) => const InvoicePreview()))` tạo một `Localizations` con chỉ cho cây con đó; `Builder` để `InvoicePreview` nhận context nằm **dưới** `Localizations` mới.

## So sánh với các cách tiếp cận khác

| Khía cạnh | Android (View và Compose) | Flutter (gen-l10n) |
|---|---|---|
| Nơi chứa chuỗi | `res/values/strings.xml`, `res/values-vi/strings.xml` | `lib/l10n/app_en.arb`, `app_vi.arb` |
| Truy cập | `getString(R.string.x)`, `stringResource(R.string.x)` | `AppLocalizations.of(context).x`, an toàn kiểu như `R.string` |
| Số nhiều | `<plurals>`, `getQuantityString`, `pluralStringResource` | Nhánh `plural` ngay trong message ICU |
| Chọn tài nguyên | Hệ thống chọn theo qualifier của configuration, fallback về `values/` | Flutter tự resolve trong Dart (mục 5), fallback về `supportedLocales.first` |
| Key thiếu bản dịch | Dùng chuỗi trong `values/`, lint `MissingTranslation` cảnh báo | Dùng chuỗi template, chỉ báo qua console hoặc `untranslated-messages-file` |
| Đổi ngôn ngữ trong app | `AppCompatDelegate.setApplicationLocales`, mặc định tạo lại Activity | Đổi `MaterialApp.locale`, chỉ build lại widget phụ thuộc |
| Phạm vi | `Context` theo configuration | Cây con dưới `Localizations` gần nhất, gần với `CompositionLocal` của Compose |

Khác biệt bản chất: Android giao việc chọn tài nguyên cho **hệ điều hành** qua configuration, Flutter tự làm **trong Dart** ở tầng widget. Nhờ vậy Flutter làm được việc Android khó làm (`Localizations.override` cho một cây con), nhưng hệ điều hành không tự biết app hỗ trợ ngôn ngữ nào (mục 10). Package cộng đồng như `easy_localization`, `slang` đáng cân nhắc khi bản dịch đã có ở JSON/YAML hoặc cần tải bản dịch từ server; gen-l10n là mặc định vì đi kèm SDK, dùng ARB mà TMS hiểu và sinh code an toàn kiểu.

## Khi nào nên và không nên dùng

**Nên** thiết lập i18n từ đầu khi app có thể hỗ trợ hơn một ngôn ngữ: chi phí ban đầu là một `l10n.yaml` và một file ARB, còn rút chuỗi cứng ra sau thì tốn công tỷ lệ với số màn hình. **Ngay cả app một ngôn ngữ** cũng nên dùng delegate Material và `intl`, vì mặc định Material hiện tiếng Anh Mỹ và `DateTime.toString()` không dành cho người đọc.

**Dùng ARB/gen-l10n** cho chuỗi giao diện cố định đi theo bản phát hành. **Không dùng** cho nội dung server quản lý (tên sản phẩm, bài viết, khuyến mãi): server nên trả theo ngôn ngữ (ví dụ header `Accept-Language` mang `localeName`), vì sửa chúng không nên cần phát hành app mới.

**Không dùng `localeListResolutionCallback`** chỉ để chọn ngôn ngữ dự phòng: `preferred-supported-locales` làm việc đó mà không có code phải bảo trì.

## Sai lầm thường gặp

**1. Ghép chuỗi hoặc tự viết số nhiều trong code.** `l10n.total + ': ' + price` khoá thứ tự từ theo tiếng Anh; `count == 1 ? l10n.item : l10n.items` sai với tiếng Nga, tiếng Ả Rập. Sửa: placeholder (`"Total: {amount}"`) và nhánh `plural` trong ARB; code chỉ truyền giá trị.

**2. Viết cứng số trong nhánh `one`.** Vì `=1` và `one` cùng là tham số `one` của `Intl.pluralLogic`, bản tiếng Nga viết `one{1 товар}` sẽ hiện "1 товар" khi `count` là 21 (21 thuộc category `one` trong tiếng Nga). Sửa: trong nhánh category luôn dùng `{count}`.

**3. Suy tiền tệ từ locale.** `NumberFormat.simpleCurrency(locale: localeName)` không truyền `name` làm giá VND hiện "$1,250,000.00" khi giao diện tiếng Anh. Sửa: luôn truyền mã tiền tệ của dữ liệu (mục 7).

**4. Thiếu hoặc dùng nhầm delegate Material.** Date picker, menu copy/paste, nút dialog vẫn tiếng Anh, kèm cảnh báo "not supported by all of its localization delegates": quên delegate, hoặc app `material_ui` lại truyền `AppLocalizations.localizationsDelegates` (trỏ tới bản cũ, khác kiểu). Sửa: `[AppLocalizations.delegate, ...GlobalMaterialLocalizations.delegates]` của `material_ui` (mục 2).

**5. Giữ import `package:flutter_gen` sau khi nâng Flutter.** Từ 3.35 import này không resolve được và `synthetic-package: true` làm lệnh sinh code dừng. Sửa: xoá `synthetic-package`, import `l10n/app_localizations.dart` từ `lib/` (mục 3).

**6. Test so chuỗi giờ bằng dấu cách thường.** Với CLDR của `intl` 0.20, `DateFormat.jm('en')` chèn U+202F (narrow no-break space) trước "PM", tiền tiếng Việt dùng U+00A0 trước "₫", nên `find.text('2:30 PM')` gõ tay không tìm thấy. Sửa: so với chuỗi sinh bằng chính `DateFormat`/`NumberFormat`, hoặc chuẩn hoá khoảng trắng.

**7. Thêm ngôn ngữ trong ARB mà quên nền tảng.** App hiện tiếng Việt đúng nhưng App Store chỉ liệt kê English và Settings của iOS không có mục chọn ngôn ngữ cho app. Sửa: đưa `CFBundleLocalizations`, Localizations của project Xcode và `locales_config.xml` của Android vào checklist thêm ngôn ngữ (mục 10).

**8. Layout theo trái/phải.** `EdgeInsets.only(left: 16)` và `Alignment.centerLeft` không lật khi thêm ngôn ngữ RTL. Sửa: biến thể `Directional` và `start`/`end` (mục 8).

## Lịch sử phát triển

- **8/2017 (trước Flutter 1.0)**: `Localizations`, `LocalizationsDelegate` được thiết kế lại thành dạng hiện nay (flutter#11497 "Updated I18N API for Flutter"), tách việc **nạp** tài nguyên (delegate, có thể bất đồng bộ) khỏi việc **phân phối** (InheritedWidget), để app và thư viện cùng thêm bộ tài nguyên riêng mà không đụng nhau.
- **Flutter 1.0 (12/2018)**: chuỗi của app viết thành class Dart bằng tay hoặc qua `intl_translation` (trích ARB từ code rồi sinh code ngược lại), quy trình hai chiều rườm rà.
- **Flutter 1.22 (10/2020)**: `flutter gen-l10n` vào flutter tool, sinh code vào synthetic package `package:flutter_gen`; ARB thành nguồn duy nhất. Các bản sau thêm `nullable-getter` (2.2) và `isCustomDateFormat` (2.8).
- **Flutter 3.7 (1/2023)**: viết lại parser ICU: plural và select lồng nhau, báo lỗi cú pháp có vị trí, thêm `use-escaping`, vì parser cũ chỉ hiểu một tầng và lỗi cú pháp thường im lặng sinh chuỗi sai.
- **Flutter 3.32 (5/2025)**: "explicit package dependencies" bật mặc định, gen-l10n sinh file vào `arb-dir`/`output-dir`, `package:flutter_gen` deprecated, `format` mặc định `true`. Lý do: synthetic package phải sửa `package_config.json` sau mỗi lần `pub get`, gây lỗi với công cụ không biết tới nó (flutter#73870, flutter#102983).
- **Flutter 3.35 (8/2025)**: synthetic package bị gỡ hẳn; `synthetic-package: true` thành lỗi, `false` thành cảnh báo vô tác dụng.
- **Flutter 3.41 (2/2026)**: đổi `supportedLocales` lúc chạy giờ làm locale được resolve lại (flutter#178526).
- **Flutter 3.50 (11/2026)**: theo việc tách `material_ui`/`cupertino_ui` (3.2.1), bản dịch Material/Cupertino trong `flutter_localizations` bị deprecated, chuyển sang hai package đó (flutter#192954).

## Kết nối hệ thống

**Tiên quyết:**

- [3.1.2 InheritedWidget](../widgets/inherited_widget.md): cơ chế đăng ký phụ thuộc và notify mà `Localizations` dùng.
- [3.1.1 Stateless and Stateful Widgets](../widgets/stateless_stateful.md): `BuildContext` là vị trí trong cây, `didChangeDependencies`.

**Liên quan:**

- [3.2.1 Material 3 and Cupertino Styling](material_cupertino_styling.md): `MaterialApp`/`CupertinoApp` khai báo cả theme lẫn localization; việc tách `material_ui`/`cupertino_ui`.
- [3.2.2 Assets, Fonts and Images](assets_fonts_images.md): font phải có glyph cho mọi ngôn ngữ hỗ trợ.
- [3.1.3 Responsive and Adaptive Layout](../widgets/responsive_adaptive_layout.md): layout theo `start`/`end`, chuỗi dịch dài gây overflow.
- [1.3.1 Futures and Async/Await](../../session_01/async/futures_async_await.md): `SynchronousFuture`.

**Học tiếp:**

- 4.1.1 ChangeNotifier and ValueNotifier (chưa có bài): cơ chế của `LocaleController`.
- 4.2.1 Provider (chưa có bài), 4.2.2 Riverpod (chưa có bài): đặt state ngôn ngữ trong giải pháp state management.
- 6.1.1 SharedPreferences and Secure Storage (chưa có bài): lưu lựa chọn ngôn ngữ giữa các lần mở app.
- 11.1.2 Widget Testing (chưa có bài): test màn hình với nhiều locale, giả lập `PlatformDispatcher.locales`.

## Tham khảo

- [Internationalizing Flutter apps](https://docs.flutter.dev/ui/accessibility-and-internationalization/internationalization): cấu hình gen-l10n, ARB, placeholder, plural, select, định dạng số và ngày, cấu hình iOS bằng Xcode, `Localizations.override`.
- [Breaking change: flutter generate i10n source](https://docs.flutter.dev/release/breaking-changes/flutter-generate-i10n-source): bỏ synthetic package `package:flutter_gen`, cách migrate.
- [material_ui](https://pub.dev/packages/material_ui) (README, mục "Migrate localizations"): dùng `GlobalMaterialLocalizations.delegates` của `material_ui`.
- [basicLocaleListResolution](https://api.flutter.dev/flutter/widgets/basicLocaleListResolution.html), [Localizations](https://api.flutter.dev/flutter/widgets/Localizations-class.html), [WidgetsApp.localeListResolutionCallback](https://api.flutter.dev/flutter/widgets/WidgetsApp/localeListResolutionCallback.html).
- Source framework: [widgets/localizations.dart](https://github.com/flutter/flutter/blob/stable/packages/flutter/lib/src/widgets/localizations.dart) (`_loadAll`, `_LocalizationsState`, `LocalizationsResolver`), [widgets/app.dart](https://github.com/flutter/flutter/blob/stable/packages/flutter/lib/src/widgets/app.dart) (`basicLocaleListResolution`).
- Source gen-l10n: [flutter_tools/lib/src/localizations](https://github.com/flutter/flutter/tree/stable/packages/flutter_tools/lib/src/localizations) (`gen_l10n_templates.dart` cho mã sinh ra, `gen_l10n.dart` cho nhánh plural, `localizations_utils.dart` cho `l10n.yaml` và thông báo về `synthetic-package`).
- Engine Android: [LocalizationPlugin.java](https://github.com/flutter/flutter/blob/stable/engine/src/flutter/shell/platform/android/io/flutter/plugin/localization/LocalizationPlugin.java) (`sendLocalesToFlutter`).
- [NumberFormat](https://pub.dev/documentation/intl/latest/intl/NumberFormat-class.html), [DateFormat](https://pub.dev/documentation/intl/latest/intl/DateFormat-class.html), [Intl.pluralLogic](https://pub.dev/documentation/intl/latest/intl/Intl/pluralLogic.html) trong package `intl`.
- [CFBundleLocalizations](https://developer.apple.com/documentation/bundleresources/information-property-list/cfbundlelocalizations) (Apple).
- [Per-app language preferences](https://developer.android.com/guide/topics/resources/app-languages) (Android): `android:localeConfig`, `AppCompatDelegate.setApplicationLocales`.
- [Unicode CLDR Language Plural Rules](https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html): tập category số nhiều của từng ngôn ngữ.
