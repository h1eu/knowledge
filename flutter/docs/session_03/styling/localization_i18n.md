---
id: flutter.styling.localization_i18n
title: Localization and Internationalization
summary: Internationalization (i18n) là thiết kế app sao cho chuỗi, số nhiều, số, tiền, ngày giờ và hướng chữ không nằm cứng trong code mà được tra theo locale; localization (l10n) là cung cấp dữ liệu cho từng locale cụ thể. Trong Flutter, widget Localizations giữ locale đã chọn và bộ tài nguyên của locale đó trên cây widget, còn gen-l10n sinh class AppLocalizations từ file ARB để widget tra chuỗi qua AppLocalizations.of(context).
status: published
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 28 phút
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
  hiển thị số tiền VND kèm hai chữ số thập phân hoặc đổi ký hiệu tiền theo ngôn ngữ giao diện,
  để lọt key chưa dịch ra production mà không ai biết, date picker vẫn hiện tiếng Anh dù app đã dịch,
  và kẹt ở import package:flutter_gen không còn tồn tại khi nâng Flutter.
---

# Localization and Internationalization

## Vấn đề cần giải quyết

Màn hình chi tiết một chuyến đi (điểm đến, ngày đi, các hoạt động đã chọn, chi phí) chứa nhiều thứ phụ thuộc vào ngôn ngữ và vùng của người dùng:

- **Chuỗi**: "Hoạt động bạn đã chọn" hay "Your chosen activities".
- **Số nhiều**: tiếng Anh "1 activity" nhưng "3 activities"; tiếng Việt chỉ có một dạng; tiếng Nga có bốn dạng, tiếng Ả Rập có sáu.
- **Số và tiền**: người Việt đọc `1.250.000 ₫`, người Mỹ đọc `₫1,250,000`. Dấu chấm và dấu phẩy đổi vai, ký hiệu đổi chỗ, VND không có phần lẻ còn USD có hai chữ số thập phân.
- **Ngày giờ**: `17/11/2026 14:30` hay `11/17/2026 2:30 PM`.
- **Hướng chữ**: tiếng Ả Rập và tiếng Do Thái viết từ phải sang trái, cả layout phải lật.
- **Widget có sẵn**: nút "OK" của dialog, tooltip "Back", tên tháng trong date picker cũng cần dịch dù ta không tự viết chúng.

Cách làm ngây thơ là ghép chuỗi trong code:

```dart
// Mọi thứ đều sai khi đổi sang ngôn ngữ khác
Text('$count hoạt động - Chi phí: ${cost.toStringAsFixed(2)} đ - ${date.day}/${date.month}');
```

Đoạn này khoá cứng ngôn ngữ và quy tắc số nhiều, in `1250000.00 đ`, đặt ngày trước tháng cho cả người Mỹ, và translator không làm việc được vì chuỗi nằm rải rác trong file Dart. Ngay cả sample chính thức `compass_app` (app lên lịch trình du lịch trong flutter/samples) cũng có dạng lỗi này vì chỉ hỗ trợ tiếng Anh: nhãn `'{1} selected'` thay số bằng `replaceAll`, ngày chuyến đi format bằng pattern cứng `DateFormat('d MMM')`, nội dung chia sẻ chuyến đi ghép chuỗi tiếng Anh cứng (`'Trip to ...'`). Các ví dụ trong bài lấy chính những chỗ đó làm điểm xuất phát.

## Sau khi học xong

- Phân biệt được internationalization và localization, và vai trò của flutter_localizations, intl và gen-l10n trên đường đi từ file ARB tới chuỗi hiển thị.
- Triển khai được gen-l10n theo cấu hình hiện tại (l10n.yaml, flutter generate, file sinh trong lib, không còn package:flutter_gen) và viết đúng cú pháp ICU cho placeholder có format, plural và select.
- Giải thích được cách Flutter chọn locale từ danh sách ngôn ngữ của thiết bị và supportedLocales, và cách AppLocalizations.of(context) lấy chuỗi qua InheritedWidget của Localizations.
- Áp dụng được NumberFormat và DateFormat theo locale cho tiền tệ, số và ngày giờ, và đổi ngôn ngữ trong app lúc đang chạy mà không mất state.
- Nhận diện được các lỗi localization hay gặp ở production (ghép chuỗi, suy tiền tệ từ locale, thiếu key, quên cấu hình iOS, layout không theo hướng chữ) và kiểm tra chúng trong quy trình làm việc với translator.

## Localization and Internationalization là gì?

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

Locale chỉ quyết định **cách viết** (ngôn ngữ, dấu phân cách, thứ tự ngày tháng). **Tiền tệ** là thuộc tính của dữ liệu (số tiền VND vẫn là VND khi giao diện chuyển sang tiếng Anh), **múi giờ** là thuộc tính của thiết bị hoặc sự kiện; cả hai không suy ra được từ locale.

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

#### Ví dụ: date range picker vẫn hiện tiếng Anh dù app đã dịch

**Bài toán:** form tìm chuyến đi của `compass_app` có ô "When"; bấm vào thì `showDateRangePicker` mở để chọn ngày đi và ngày về. App đã dịch chuỗi riêng sang tiếng Việt, nhưng picker vẫn hiện "Select range", "Save" và tên tháng tiếng Anh.

**Nguyên nhân và cách sửa:** `showDateRangePicker` lấy chuỗi từ `MaterialLocalizations.of(context)`, không từ bản dịch của app. Không delegate nào hỗ trợ `vi` cho kiểu `MaterialLocalizations` thì `MaterialApp` dùng bản tiếng Anh Mỹ mặc định (`DefaultMaterialLocalizations`) và ở debug in cảnh báo "Warning: This application's locale, vi, is not supported by all of its localization delegates." Code Material trong bài import `package:material_ui/material_ui.dart`; vì sao Material tách khỏi framework từ Flutter 3.47 và cách migrate xem ở [3.2.1 Material 3 and Cupertino Styling](material_cupertino_styling.md).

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
  home: const SearchFormScreen(), // màn hình có ô "When" gọi showDateRangePicker
);
```

Chuyển thể từ `compass_app/app/lib/ui/search_form/widgets/search_form_date.dart` (ô chọn ngày) và `compass_app/app/lib/main.dart` (danh sách delegate).

**Kết quả:** khi thiết bị đặt tiếng Việt, picker hiện "Chọn phạm vi", nút "Lưu" và tên tháng tiếng Việt (chuỗi của `MaterialLocalizationVi` trong `material_ui` 1.2.0). Lệnh thêm dependency (`flutter pub add`) học ở [2.2.1 pub.dev and Package Management](../../session_02/tooling/pub_package_management.md).

> [!WARNING]
> Từ Flutter 3.50, `GlobalMaterialLocalizations`/`GlobalCupertinoLocalizations` của `flutter_localizations` bị `@Deprecated`, thay bằng bản trong `material_ui`/`cupertino_ui`. Hai bản phục vụ hai kiểu `MaterialLocalizations` **khác nhau** (của `package:flutter/material.dart` cũ và của `material_ui`), nên delegate bản cũ không cấp chuỗi cho widget `material_ui`: date picker lại hiện tiếng Anh; import đầy đủ cả hai thư viện thì trùng tên (`ambiguous_import`). `AppLocalizations.localizationsDelegates` do gen-l10n 3.50 sinh ra vẫn trỏ tới bản cũ, nên app `material_ui` tự ghép `[AppLocalizations.delegate, ...GlobalMaterialLocalizations.delegates]`. `compass_app` (đã chuyển sang `material_ui`) đi đường khác cho cùng mục đích: `import 'package:flutter_localizations/flutter_localizations.dart' hide GlobalMaterialLocalizations;` để lấy `GlobalWidgetsLocalizations` từ `flutter_localizations` còn `GlobalMaterialLocalizations` từ `material_ui`, tránh trùng tên.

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
  "appTitle": "Trip planner",
  "@appTitle": {
    "description": "App name shown in the OS task switcher."
  }
}
```

```json
// lib/l10n/app_vi.arb
{
  "@@locale": "vi",
  "appTitle": "Lên lịch chuyến đi"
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
// hoặc: import 'package:compass_app/l10n/app_localizations.dart';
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
7. `l10n.selectedActivities(3)` chạy `Intl.pluralLogic` với `localeName = 'vi'`, trả `"Đã chọn 3 hoạt động"`.
8. Locale đổi: bước 2–4 tạo map mới, `updateShouldNotify` thấy map khác nên mọi dependent ở bước 5 build lại.

```mermaid
sequenceDiagram
    participant App as WidgetsApp
    participant Loc as _LocalizationsState
    participant Del as AppLocalizations.delegate
    participant Scope as _LocalizationsScope
    participant W as BookingScreen
    App->>Loc: (1) Localizations(locale vi, delegates)
    Loc->>Del: (2) isSupported(vi) rồi load(vi)
    Del-->>Loc: (3) SynchronousFuture với AppLocalizationsVi
    Loc->>Scope: (4) build scope giữ map Type → tài nguyên, kèm Directionality
    W->>Scope: (5) AppLocalizations.of(context) đăng ký phụ thuộc
    Scope-->>W: (6) AppLocalizationsVi
    W->>W: (7) selectedActivities(3) trả "Đã chọn 3 hoạt động"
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

Giá trị trong ARB là **ICU MessageFormat**: cú pháp mô tả chỗ chèn giá trị và các nhánh theo số lượng hoặc lựa chọn. Lợi ích chính: **quyết định ngữ pháp nằm trong bản dịch**, không nằm trong code. Code chỉ truyền `count = 3`; bản tiếng Anh tự chọn "activities", bản tiếng Việt không cần chọn.

**Placeholder** đặt trong `{}`, khai báo trong metadata với `type` (`String`, `int`, `double`, `num`, `DateTime`, `Object`) và tuỳ chọn `format`:

```json
"nameTrips": "{name}'s Trips",
"@nameTrips": {
  "description": "Title of the home screen, above the user's list of booked trips.",
  "placeholders": {
    "name": { "type": "String", "example": "Sofie" }
  }
}
```

`compass_app` có đúng chuỗi này nhưng tự thay bằng `_get('nameTrips').replaceAll('{name}', name)`; với ARB, generator sinh method `nameTrips(String name)` và kiểm tra placeholder lúc sinh code. Nháy đơn trong `'s` là chữ thường vì `use-escaping` đang tắt (xem cuối mục).

**Plural**: `{count, plural, =0{...} =1{...} other{...}}`. Nhánh hợp lệ gồm `=0`, `=1`, `=2` (khớp đúng số) và các **category** của CLDR: `zero`, `one`, `two`, `few`, `many`, `other`; chỉ `other` bắt buộc. Mỗi ngôn ngữ dùng một tập category: tiếng Việt chỉ có `other`, tiếng Anh có `one` và `other`, tiếng Nga có `one`, `few`, `many`, `other`. Translator viết đúng các nhánh ngôn ngữ mình cần, và `Intl.pluralLogic` chọn nhánh theo quy tắc CLDR của locale lúc chạy.

**Select**: `{timeOfDay, select, morning{...} evening{...} other{...}}`. So sánh phân biệt hoa thường, giá trị không khớp rơi vào `other`; hợp với giá trị enum từ server. Plural và select lồng nhau được (từ Flutter 3.7).

**Format** của số dùng tên constructor của `NumberFormat` (`compact`, `currency`, `decimalPattern`, `percentPattern`, `simpleCurrency`...); tham số tên như `name`, `decimalDigits` truyền qua `optionalParameters`. **Format** của `DateTime` dùng tên skeleton của `DateFormat` (`yMd`, `yMMMd`, `jm`...), ghép bằng `+` (`"yMMMd+jm"` sinh `DateFormat.yMMMd(locale).add_jm()`), hoặc pattern tự do khi đặt `"isCustomDateFormat": "true"`.

#### Ví dụ: số hoạt động đã chọn, buổi trong ngày và ngày chuyến đi

**Bài toán:** màn hình chọn hoạt động của `compass_app` có thanh dưới đếm số hoạt động đã chọn; sample viết `'{1} selected'` và thay số bằng `replaceAll`, không có số nhiều và không dịch được. Cần "No activities selected" / "1 activity selected" / "3 activities selected" và "Chưa chọn hoạt động nào" / "Đã chọn 3 hoạt động". Mỗi hoạt động có `timeOfDay` từ dữ liệu (`any`, `morning`, `afternoon`, `evening`, `night`), sample hiện thẳng `activity.timeOfDay.name.toUpperCase()` nên luôn ra chữ Anh. Ngày chuyến đi (`startDate`, `endDate` của `Booking`) sample format bằng pattern cứng.

```json
// lib/l10n/app_en.arb (trích)
"selectedActivities": "{count, plural, =0{No activities selected} =1{1 activity selected} other{{count} activities selected}}",
"@selectedActivities": {
  "description": "Bottom bar of the activities screen and summary on the booking screen.",
  "placeholders": {
    "count": { "type": "int", "format": "decimalPattern" }
  }
},
"activityTimeOfDay": "{timeOfDay, select, any{Any time} morning{Morning} afternoon{Afternoon} evening{Evening} night{Night} other{Any time}}",
"@activityTimeOfDay": {
  "description": "Label above an activity name. timeOfDay is one of: any, morning, afternoon, evening, night.",
  "placeholders": {
    "timeOfDay": { "type": "String" }
  }
},
"tripDates": "{start} – {end}",
"@tripDates": {
  "description": "Start and end date of a trip, shown under the destination name.",
  "placeholders": {
    "start": { "type": "DateTime", "format": "MMMd" },
    "end": { "type": "DateTime", "format": "MMMd" }
  }
}
```

```json
// lib/l10n/app_vi.arb (trích)
"selectedActivities": "{count, plural, =0{Chưa chọn hoạt động nào} other{Đã chọn {count} hoạt động}}",
"activityTimeOfDay": "{timeOfDay, select, any{Bất kỳ lúc nào} morning{Buổi sáng} afternoon{Buổi chiều} evening{Buổi tối} night{Ban đêm} other{Bất kỳ lúc nào}}",
"tripDates": "{start} – {end}"
```

Bản tiếng Việt không có nhánh `=1` vì tiếng Việt không đổi dạng theo số, và đặt số ở giữa câu ("Đã chọn 3 hoạt động") mà code không phải biết. `{count}` trong nhánh là giá trị **đã format** theo `decimalPattern`, nên 1200 hiện "1,200 activities selected" và "Đã chọn 1.200 hoạt động". `MMMd` là skeleton: mỗi locale tự quyết thứ tự ngày, tháng.

```dart
// Trong build của màn hình chuyến đi
final l10n = AppLocalizations.of(context);
Text(l10n.selectedActivities(booking.activity.length));
Text(l10n.activityTimeOfDay(activity.timeOfDay.name)); // enum TimeOfDay { any, morning, afternoon, evening, night }
Text(l10n.tripDates(booking.startDate, booking.endDate));
```

Chuyển thể từ `compass_app/app/lib/ui/activities/widgets/activities_screen.dart` (`_BottomArea`), `activity_entry.dart` và `compass_app/app/lib/domain/models/activity/activity.dart` (enum `TimeOfDay`).

**Kết quả** (`intl` 0.20.3):

| Gọi | `en` | `vi` |
|---|---|---|
| `selectedActivities(0)` | No activities selected | Chưa chọn hoạt động nào |
| `selectedActivities(1)` | 1 activity selected | Đã chọn 1 hoạt động |
| `selectedActivities(3)` | 3 activities selected | Đã chọn 3 hoạt động |
| `activityTimeOfDay('evening')` | Evening | Buổi tối |
| `tripDates(DateTime(2026, 11, 17), DateTime(2026, 11, 21))` | Nov 17 – Nov 21 | 17 thg 11 – 21 thg 11 |

`{` và `}` là ký tự điều khiển của ICU. Cần chúng dạng chữ thì bật `use-escaping: true` và bọc trong nháy đơn (`'{'`); nháy đơn dạng chữ viết thành hai nháy liền (`''`).

### 7. Số, tiền tệ và ngày giờ theo locale với intl

ARB hợp khi định dạng là một phần của câu và **cố định** (phí đổi ngày chuyến đi luôn tính bằng USD). Nhưng tiền tệ thường đến từ dữ liệu: cùng một lịch trình có hoạt động ở vịnh Hạ Long tính bằng VND và hoạt động ở Alaska tính bằng USD. Khi đó gọi `intl` trực tiếp, truyền **locale của giao diện** và **mã tiền tệ của dữ liệu**:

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

Bẫy tương tự với ngày: `DateFormat('d MMM')` không truyền locale thì dùng `Intl.getCurrentLocale()`, tức `Intl.defaultLocale` hoặc, khi nó `null`, `Intl.systemLocale` (mặc định `en_US`). Flutter không gán `Intl.defaultLocale` theo `Localizations` (không chỗ nào trong framework, `flutter_localizations` hay `material_ui` gán nó), nên nếu app không tự gán thì ngày ra theo `en_US`. Hàm `dateFormatStartEnd` của `compass_app` viết như vậy và in "17 - 21 Nov" kể cả khi giao diện tiếng Việt; truyền locale (`DateFormat('d MMM', 'vi')`) thì ra "21 thg 11" nhưng thứ tự vẫn do pattern cứng quyết định, còn skeleton `DateFormat.MMMd(localeName)` để locale quyết cả thứ tự.

#### Ví dụ: chi phí hoạt động theo tiền tệ của điểm đến

**Bài toán:** màn hình chuyến đi hiện chi phí từng hoạt động bằng tiền của nơi diễn ra nó (VND ở Hạ Long, USD ở Alaska), đúng cách viết của ngôn ngữ giao diện. `Activity` của `compass_app` chỉ có `price` là **mức giá** 1–4, không có số tiền; ví dụ giả định API trả thêm `cost` gồm số tiền và mã tiền tệ.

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
Text(l10n.activityCost(formatMoney(const Money(1250000, 'VND'), l10n.localeName))); // kayak ở Hạ Long
Text(l10n.activityCost(formatMoney(const Money(49.99, 'USD'), l10n.localeName))); // trekking ở Alaska
```

với `"activityCost": "Cost: {amount}"`, placeholder `amount` kiểu `String`: câu do translator quyết định, con số đã format sẵn.

**Kết quả:** tiếng Việt "Chi phí: 1.250.000 ₫" và "Chi phí: 49,99 $"; tiếng Anh "Cost: ₫1,250,000" và "Cost: $49.99". Giá trị tiền không đổi, chỉ cách viết đổi; quy đổi tỷ giá là nghiệp vụ, không phải localization.

> [!WARNING]
> `DateFormat` không đổi múi giờ. Thời điểm từ API thường là UTC; gọi `.toLocal()` (hoặc chuyển sang múi giờ của điểm đến nếu nghiệp vụ yêu cầu, như giờ bắt đầu một tour) **trước** khi format.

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

Mặc định app theo ngôn ngữ thiết bị. Cho người dùng chọn ngôn ngữ riêng: giữ lựa chọn ở **state phía trên `MaterialApp`** và truyền vào `MaterialApp.locale` (`null` là theo thiết bị). Ví dụ dùng `ValueNotifier` (object giữ một giá trị và báo listener khi giá trị đổi, học ở [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md)); app thật đặt state này trong giải pháp state management của Session 04 và lưu bằng [6.1.1 SharedPreferences and Secure Storage](../../session_06/storage/preferences_secure_storage.md).

1. Người dùng chọn "English" trong sheet; `onChanged` gọi `controller.select(Locale('en'))`.
2. `LocaleController` (một `ValueNotifier<Locale?>`) gán `value` và báo listener.
3. `ValueListenableBuilder` build lại `MaterialApp` với `locale: Locale('en')`.
4. `WidgetsApp` resolve `[en]` (mục 5, bước 2) và build `Localizations` với locale mới.
5. `_LocalizationsState.didUpdateWidget` thấy locale khác, gọi `load(en)`, có ngay map tài nguyên mới (`SynchronousFuture`).
6. `updateShouldNotify` trả `true`: mọi widget đã gọi `AppLocalizations.of`, `MaterialLocalizations.of`, `Localizations.localeOf` được đánh dấu build lại.
7. Frame kế tiếp hiện tiếng Anh. Navigator stack, text đang gõ, vị trí cuộn và bottom sheet đang mở **giữ nguyên**, vì element và `State` không bị thay, chỉ build lại.

```mermaid
sequenceDiagram
    actor User as User
    participant Sheet as SettingsSheet
    participant Ctrl as LocaleCtrl
    participant App as MaterialApp
    participant Loc as Localizations
    participant Dep as Dependent
    User->>Sheet: (1) Chọn English
    Sheet->>Ctrl: (2) select(en) → notifyListeners()
    Ctrl->>App: (3) Rebuild MaterialApp(locale: en)
    App->>Loc: (4) Resolve [en] → Localizations(en)
    Loc->>Loc: (5) didUpdateWidget → load(en)
    Loc->>Dep: (6) updateShouldNotify = true
    Dep-->>User: (7) Frame sau hiện tiếng Anh, giữ nguyên state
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
- **Key đặt theo ý nghĩa** (`errorWhileDeletingBooking` như `compass_app`, không phải `failedText`), và không dùng lại một key cho hai ngữ cảnh chỉ vì tiếng Anh trùng chữ ("Close" là nút đóng dialog, tiếng Việt "Đóng", nhưng cũng là nhãn bộ lọc khoảng cách "gần", tiếng Việt "Gần").

**Key thiếu không làm build lỗi.** `app_vi.arb` thiếu key thì gen-l10n dùng chuỗi **của file template** cho key đó và chỉ in tóm tắt trên console: người dùng thấy câu tiếng Anh lạc giữa màn hình, không test nào thất bại.

#### Ví dụ: chặn bản dịch thiếu trước khi merge

**Bài toán:** developer thêm key `followSystem` vào `app_en.arb` nhưng chưa có bản tiếng Việt; CI phải báo trước khi bản build tới tay người dùng.

**Luồng chạy:**

1. `l10n.yaml` khai báo `untranslated-messages-file`, nên mỗi lần sinh code tool ghi JSON các key còn thiếu theo từng locale.
2. CI chạy `flutter gen-l10n`.
3. Script kiểm tra file: nội dung khác `{}` nghĩa là còn key thiếu, in danh sách và trả mã lỗi.

```mermaid
flowchart LR
    A["(1) l10n.yaml khai báo<br/>untranslated-messages-file"] --> B["(2) CI chạy<br/>flutter gen-l10n"]
    B --> C{"(3) JSON có<br/>key thiếu?"}
    C -->|"Có"| D["In danh sách,<br/>CI thất bại"]
    C -->|"Không"| E["Tiếp tục<br/>analyze & test"]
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
  String selectedActivities(int count);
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
  String get appTitle => 'Lên lịch chuyến đi';

  @override
  String selectedActivities(int count) {
    final intl.NumberFormat countNumberFormat = intl.NumberFormat.decimalPattern(localeName);
    final String countString = countNumberFormat.format(count);
    String _temp0 = intl.Intl.pluralLogic(
      count,
      locale: localeName,
      other: 'Đã chọn $countString hoạt động',
      zero: 'Chưa chọn hoạt động nào',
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

### So với delegate tự viết của compass_app

gen-l10n không phải điều kiện của cơ chế ở mục 4: bất kỳ class nào cũng thành tài nguyên localization nếu có một `LocalizationsDelegate` cho nó. `compass_app` làm đúng như vậy, không dùng ARB:

```dart
// compass_app/app/lib/ui/core/localization/applocalization.dart (rút gọn)
class AppLocalization {
  static AppLocalization of(BuildContext context) {
    return Localizations.of<AppLocalization>(context, AppLocalization)!;
  }

  static const _strings = <String, String>{
    'activities': 'Activities',
    'nameTrips': '{name}\'s Trips',
    'selected': '{1} selected',
    // ... khoảng 30 chuỗi
  };

  // Key không có trong map thì hiện "[LABEL]"
  static String _get(String label) =>
      _strings[label] ?? '[${label.toUpperCase()}]';

  String get activities => _get('activities');

  String nameTrips(String name) => _get('nameTrips').replaceAll('{name}', name);

  String selected(int value) =>
      _get('selected').replaceAll('{1}', value.toString());
}

class AppLocalizationDelegate extends LocalizationsDelegate<AppLocalization> {
  @override
  bool isSupported(Locale locale) => locale.languageCode == 'en';

  @override
  Future<AppLocalization> load(Locale locale) {
    return SynchronousFuture(AppLocalization());
  }

  @override
  bool shouldReload(covariant LocalizationsDelegate<AppLocalization> old) =>
      false;
}
```

Hai cách chung phần phân phối (`Localizations.of<T>`, `load` trả `SynchronousFuture`, `shouldReload` trả `false`), khác ở phần sinh tài nguyên:

| Khía cạnh | Delegate tự viết của `compass_app` | gen-l10n |
|---|---|---|
| Nơi chứa chuỗi | `Map<String, String>` trong Dart | File ARB, TMS đọc và ghi được |
| Gõ sai key trong getter | Không lỗi compile, màn hình hiện `[NAMETRIPS]` | Không có getter đó, lỗi compile |
| Placeholder | `replaceAll('{1}', ...)` tự viết cho từng chuỗi | Method có tham số kiểu, format số và ngày theo locale |
| Số nhiều, select | Không có ("1 selected", "3 selected" cùng một dạng) | Nhánh ICU, chọn theo CLDR |
| Thêm ngôn ngữ | Thêm map, sửa `isSupported` và `load` | Thêm một file ARB |

Cách tự viết hợp với app một ngôn ngữ muốn gom chuỗi về một chỗ (đúng tình trạng của sample, `MaterialApp` không khai báo `supportedLocales` nên dùng mặc định `[Locale('en', 'US')]`); khi thêm ngôn ngữ thứ hai, chuyển sang ARB đỡ phải tự làm lại plural và format. Delegate tự viết vẫn đáng dùng cho tài nguyên không phải chuỗi giao diện, ví dụ bản dịch tải từ server: `load` trả `Future` thật và `Localizations` giữ locale cũ tới khi tải xong (điểm thứ ba ở trên).

## Ví dụ thực tế

### Bài toán chính: màn hình chuyến đi Việt–Anh của compass_app

**Yêu cầu:** đưa màn hình chi tiết chuyến đi của `compass_app` (vốn chỉ có tiếng Anh, chuỗi trong `AppLocalization` tự viết) sang gen-l10n với tiếng Việt và tiếng Anh. App theo ngôn ngữ thiết bị (tiếng Việt nếu có trong danh sách ưu tiên, ngược lại tiếng Anh), cho người dùng ép ngôn ngữ trong app, hiển thị tiêu đề có tên người dùng, ngày chuyến đi, số hoạt động đã chọn, buổi và chi phí của từng hoạt động theo tiền tệ của dữ liệu, và phí đổi ngày luôn tính bằng USD. Code đã qua `flutter analyze` và widget test với `material_ui` 1.2.0.

```text
lib/
├── l10n/
│   ├── app_en.arb              ← template, có metadata
│   ├── app_vi.arb
│   └── app_localizations*.dart ← sinh bởi gen-l10n
├── booking.dart                ← Booking, Activity, TimeOfDay rút gọn từ compass_app
├── money.dart                  ← Money + formatMoney (mục 7)
├── locale_controller.dart
├── main.dart
├── booking_screen.dart
└── language_settings_sheet.dart
l10n.yaml                       ← như ví dụ mục 11
```

```json
// lib/l10n/app_en.arb
{
  "@@locale": "en",
  "appTitle": "Trip planner",
  "@appTitle": {
    "description": "App name shown in the OS task switcher."
  },
  "nameTrips": "{name}'s Trips",
  "@nameTrips": {
    "description": "Title of the home screen, above the user's list of booked trips.",
    "placeholders": {
      "name": { "type": "String", "example": "Sofie" }
    }
  },
  "tripDates": "{start} – {end}",
  "@tripDates": {
    "description": "Start and end date of a trip, shown under the destination name.",
    "placeholders": {
      "start": { "type": "DateTime", "format": "MMMd" },
      "end": { "type": "DateTime", "format": "MMMd" }
    }
  },
  "selectedActivities": "{count, plural, =0{No activities selected} =1{1 activity selected} other{{count} activities selected}}",
  "@selectedActivities": {
    "description": "Bottom bar of the activities screen and summary on the booking screen.",
    "placeholders": {
      "count": { "type": "int", "format": "decimalPattern" }
    }
  },
  "yourChosenActivities": "Your chosen activities",
  "@yourChosenActivities": {
    "description": "Section title above the list of activities in a booking."
  },
  "activityTimeOfDay": "{timeOfDay, select, any{Any time} morning{Morning} afternoon{Afternoon} evening{Evening} night{Night} other{Any time}}",
  "@activityTimeOfDay": {
    "description": "Label above an activity name. timeOfDay is one of: any, morning, afternoon, evening, night.",
    "placeholders": {
      "timeOfDay": { "type": "String" }
    }
  },
  "activityCost": "Cost: {amount}",
  "@activityCost": {
    "description": "Cost of one activity. amount is already formatted with its currency, for example $49.99 or 1.250.000 ₫.",
    "placeholders": {
      "amount": { "type": "String", "example": "$49.99" }
    }
  },
  "rescheduleFee": "Changing dates costs {amount}",
  "@rescheduleFee": {
    "description": "Note at the bottom of the booking screen. The fee is always charged in USD.",
    "placeholders": {
      "amount": {
        "type": "int",
        "format": "simpleCurrency",
        "optionalParameters": { "name": "USD" }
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
  "appTitle": "Lên lịch chuyến đi",
  "nameTrips": "Chuyến đi của {name}",
  "tripDates": "{start} – {end}",
  "selectedActivities": "{count, plural, =0{Chưa chọn hoạt động nào} other{Đã chọn {count} hoạt động}}",
  "yourChosenActivities": "Hoạt động bạn đã chọn",
  "activityTimeOfDay": "{timeOfDay, select, any{Bất kỳ lúc nào} morning{Buổi sáng} afternoon{Buổi chiều} evening{Buổi tối} night{Ban đêm} other{Bất kỳ lúc nào}}",
  "activityCost": "Chi phí: {amount}",
  "rescheduleFee": "Phí đổi ngày: {amount}",
  "languageSetting": "Ngôn ngữ",
  "followSystem": "Theo ngôn ngữ thiết bị"
}
```

```dart
// booking.dart
import 'money.dart';

// Trùng tên với class TimeOfDay của Material: file nào import cả hai
// mà gọi tên này sẽ lỗi ambiguous_import, nên màn hình chỉ dùng `.name`.
enum TimeOfDay { any, morning, afternoon, evening, night }

class Activity {
  const Activity({
    required this.name,
    required this.timeOfDay,
    required this.cost,
  });

  final String name; // dữ liệu từ server, không nằm trong ARB
  final TimeOfDay timeOfDay;
  final Money cost; // giả định: sample chỉ có price là mức giá 1–4
}

class Booking {
  const Booking({
    required this.destinationName,
    required this.startDate,
    required this.endDate,
    required this.activity,
  });

  final String destinationName;
  final DateTime startDate;
  final DateTime endDate;
  final List<Activity> activity;
}

/// Dữ liệu mẫu; compass_app đọc điểm đến và hoạt động từ assets qua repository.
final haLongBooking = Booking(
  destinationName: 'Ha Long Bay',
  startDate: DateTime(2026, 11, 17),
  endDate: DateTime(2026, 11, 21),
  activity: const [
    Activity(
      name: 'Kayaking Adventure',
      timeOfDay: TimeOfDay.morning,
      cost: Money(1250000, 'VND'),
    ),
    Activity(
      name: 'Sunset Cruise with Squid Fishing',
      timeOfDay: TimeOfDay.evening,
      cost: Money(850000, 'VND'),
    ),
    Activity(
      name: 'Visit a Pearl Farm',
      timeOfDay: TimeOfDay.any,
      cost: Money(400000, 'VND'),
    ),
  ],
);
```

Chuyển thể từ `compass_app/app/lib/domain/models/booking/booking.dart` và `domain/models/activity/activity.dart` (bỏ `freezed` và các trường không dùng, thay `Destination destination` bằng `destinationName`, thêm `cost`; tên điểm đến và hoạt động lấy từ `assets/destinations.json`, `assets/activities.json`).

```dart
// locale_controller.dart
import 'package:flutter/widgets.dart';

/// Giữ lựa chọn ngôn ngữ của người dùng. null nghĩa là theo ngôn ngữ thiết bị.
class LocaleController extends ValueNotifier<Locale?> {
  LocaleController([super.initial]);

  void select(Locale? locale) {
    value = locale; // (2) đổi state, ValueNotifier báo cho listener
    // Lưu lựa chọn để lần mở app sau dùng lại: xem 6.1.1.
  }
}
```

```dart
// main.dart
import 'package:material_ui/material_ui.dart';

import 'booking.dart';
import 'booking_screen.dart';
import 'l10n/app_localizations.dart';
import 'locale_controller.dart';

void main() {
  runApp(MainApp(localeController: LocaleController()));
}

class MainApp extends StatelessWidget {
  const MainApp({super.key, required this.localeController});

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
          home: BookingScreen(
            booking: haLongBooking,
            localeController: localeController,
          ),
        );
      },
    );
  }
}
```

```dart
// booking_screen.dart
import 'package:material_ui/material_ui.dart';

import 'booking.dart';
import 'l10n/app_localizations.dart';
import 'language_settings_sheet.dart';
import 'locale_controller.dart';
import 'money.dart';

class BookingScreen extends StatelessWidget {
  const BookingScreen({
    super.key,
    required this.booking,
    required this.localeController,
  });

  final Booking booking;
  final LocaleController localeController;

  @override
  Widget build(BuildContext context) {
    // Đăng ký phụ thuộc vào Localizations, lấy bộ chuỗi của locale hiện tại
    final l10n = AppLocalizations.of(context);
    return Scaffold(
      appBar: AppBar(
        title: Text(l10n.nameTrips('Sofie')),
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
          Text(booking.destinationName), // dữ liệu, không dịch
          Text(l10n.tripDates(booking.startDate, booking.endDate)),
          Text(l10n.selectedActivities(booking.activity.length)),
          Text(l10n.yourChosenActivities),
          for (final activity in booking.activity)
            ListTile(
              title: Text(activity.name),
              subtitle: Text(l10n.activityTimeOfDay(activity.timeOfDay.name)),
              trailing: Text(
                l10n.activityCost(formatMoney(activity.cost, l10n.localeName)),
              ),
            ),
          Text(l10n.rescheduleFee(25)),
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
| Tiêu đề | Chuyến đi của Sofie | Sofie's Trips |
| Điểm đến | Ha Long Bay | Ha Long Bay |
| Ngày chuyến đi | 17 thg 11 – 21 thg 11 | Nov 17 – Nov 21 |
| Số hoạt động | Đã chọn 3 hoạt động | 3 activities selected |
| Hoạt động đầu | Kayaking Adventure, Buổi sáng, Chi phí: 1.250.000 ₫ | Kayaking Adventure, Morning, Cost: ₫1,250,000 |
| Hoạt động thứ ba | Visit a Pearl Farm, Bất kỳ lúc nào, Chi phí: 400.000 ₫ | Visit a Pearl Farm, Any time, Cost: ₫400,000 |
| Phí đổi ngày | Phí đổi ngày: 25,00 $ | Changing dates costs $25.00 |

Bottom sheet vẫn mở trong lúc đổi ngôn ngữ, chuỗi trong sheet đổi ngay, chi phí vẫn là VND. Tên điểm đến và tên hoạt động giữ nguyên vì là dữ liệu (xem "Khi nào nên và không nên dùng").

### Bài toán phụ: nội dung chia sẻ chuyến đi, ngoài cây widget

`compass_app` dựng nội dung chia sẻ trong `BookingShareUseCase`, một use case ở tầng domain không có `BuildContext`, bằng chuỗi tiếng Anh ghép tay. Hàm top-level `lookupAppLocalizations` do gen-l10n sinh ra lấy bộ chuỗi của một locale bất kỳ, nên use case chỉ cần nhận locale từ nơi gọi (UI truyền `Localizations.localeOf(context)`):

```dart
// booking_share_text.dart
import 'dart:ui';

import 'booking.dart';
import 'l10n/app_localizations.dart';

/// Tầng domain không có BuildContext: nhận locale từ nơi gọi.
String buildBookingShareText({
  required Locale locale,
  required Booking booking,
}) {
  final isSupported = AppLocalizations.supportedLocales
      .any((l) => l.languageCode == locale.languageCode);
  // lookupAppLocalizations ném FlutterError với locale không hỗ trợ, nên tự dự phòng
  final l10n = lookupAppLocalizations(isSupported ? locale : const Locale('en'));
  return '${booking.destinationName}\n'
      '${l10n.tripDates(booking.startDate, booking.endDate)}\n'
      '${l10n.selectedActivities(booking.activity.length)}';
}
```

Chuyển thể từ `compass_app/app/lib/domain/use_cases/booking/booking_share_use_case.dart` (phần dựng `text`).

Kết quả (mỗi phần một dòng): `vi` cho "Ha Long Bay", "17 thg 11 – 21 thg 11", "Đã chọn 3 hoạt động"; `en` cho "Ha Long Bay", "Nov 17 – Nov 21", "3 activities selected"; `ja` rơi về tiếng Anh. Ngoài cây widget, dữ liệu ngày tháng của `intl` chưa chắc đã được nạp (trong app, delegate Material nạp nó), nên chạy hàm này ở nơi chưa có delegate Material (isolate nền, test thuần Dart) cần gọi `initializeDateFormatting()` từ `package:intl/date_symbol_data_local.dart` trước.

### Bài toán phụ: một vùng màn hình dùng ngôn ngữ khác phần còn lại

Người dùng (giao diện tiếng Việt) xem trước nội dung chia sẻ đúng như bạn đồng hành nước ngoài sẽ đọc: `Localizations.override(context: context, locale: const Locale('en'), child: Builder(builder: (context) => const SharePreview()))` tạo một `Localizations` con chỉ cho cây con đó; `Builder` để `SharePreview` nhận context nằm **dưới** `Localizations` mới.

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

**Dùng ARB/gen-l10n** cho chuỗi giao diện cố định đi theo bản phát hành. **Không dùng** cho nội dung server quản lý (tên điểm đến, mô tả hoạt động, bài viết): server nên trả theo ngôn ngữ (ví dụ header `Accept-Language` mang `localeName`), vì sửa chúng không nên cần phát hành app mới.

**Không dùng `localeListResolutionCallback`** chỉ để chọn ngôn ngữ dự phòng: `preferred-supported-locales` làm việc đó mà không có code phải bảo trì.

## Sai lầm thường gặp

**1. Ghép chuỗi hoặc tự viết số nhiều trong code.** `l10n.cost + ': ' + amount` khoá thứ tự từ theo tiếng Anh; `count == 1 ? l10n.activity : l10n.activities` sai với tiếng Nga, tiếng Ả Rập; `'{1} selected'.replaceAll(...)` như `compass_app` không có chỗ cho số nhiều. Sửa: placeholder (`"Cost: {amount}"`) và nhánh `plural` trong ARB; code chỉ truyền giá trị.

**2. Viết cứng số trong nhánh `one`.** Vì `=1` và `one` cùng là tham số `one` của `Intl.pluralLogic`, bản tiếng Nga viết `one{1 занятие}` ("1 hoạt động") sẽ hiện "1 занятие" khi `count` là 21 (21 thuộc category `one` trong tiếng Nga). Sửa: trong nhánh category luôn dùng `{count}`.

**3. Suy tiền tệ từ locale.** `NumberFormat.simpleCurrency(locale: localeName)` không truyền `name` làm chi phí 1.250.000 đồng hiện "$1,250,000.00" khi giao diện tiếng Anh. Sửa: luôn truyền mã tiền tệ của dữ liệu (mục 7).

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

- [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md): cơ chế của `LocaleController`.
- [4.2.1 Provider](../../session_04/state/provider.md), [4.2.2 Riverpod](../../session_04/state/riverpod.md): đặt state ngôn ngữ trong giải pháp state management.
- [6.1.1 SharedPreferences and Secure Storage](../../session_06/storage/preferences_secure_storage.md): lưu lựa chọn ngôn ngữ giữa các lần mở app.
- [11.1.2 Widget Testing and Golden Tests](../../session_11/testing/widget_golden_testing.md): test màn hình với nhiều locale, giả lập `PlatformDispatcher.locales`.

## Developer Curiosity Checklist

- Tại sao app đã chuyển sang `material_ui` nhưng truyền `AppLocalizations.localizationsDelegates` (do `gen-l10n` 3.50 sinh ra) vẫn khiến `showDateRangePicker` hiện tiếng Anh?
- Vì sao không được suy mã tiền tệ từ `Locale` (bỏ trống `name` trong `NumberFormat.simpleCurrency`), và cần truyền hai thông tin nào để format số tiền đúng?
- Trong cú pháp ICU `plural`, tại sao viết cứng số `1` trong nhánh `one` lại sai với một số ngôn ngữ như tiếng Nga?
- Làm thế nào để lấy chuỗi bản dịch ở tầng domain/use case nơi không có `BuildContext`, và cần lưu ý gì nếu dùng `DateFormat` ngoài cây widget?
- Vì sao thêm file `app_vi.arb` đã đủ để app hiển thị tiếng Việt, nhưng trên iOS vẫn phải khai báo thêm `CFBundleLocalizations` / Xcode Localizations?

## Tham khảo

- Sample `compass_app` trong [flutter/samples](https://github.com/flutter/samples/tree/main/compass_app/app): [ui/core/localization/applocalization.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/core/localization/applocalization.dart) (delegate tự viết), [main.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/main.dart) (danh sách delegate, `hide GlobalMaterialLocalizations`), [ui/activities/widgets/activities_screen.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/activities/widgets/activities_screen.dart) và [activity_entry.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/activities/widgets/activity_entry.dart) (số hoạt động đã chọn, buổi trong ngày), [ui/core/ui/date_format_start_end.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/core/ui/date_format_start_end.dart) (format ngày chuyến đi), [ui/search_form/widgets/search_form_date.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/search_form/widgets/search_form_date.dart) (`showDateRangePicker`), [domain/models/booking/booking.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/domain/models/booking/booking.dart), [domain/models/activity/activity.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/domain/models/activity/activity.dart), [domain/use_cases/booking/booking_share_use_case.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/domain/use_cases/booking/booking_share_use_case.dart).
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
