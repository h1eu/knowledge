---
id: flutter.session03.overview
title: "Session 03 Overview: Widgets and UI Foundations"
summary: Tổng quan Session 03 — nền tảng xây giao diện Flutter theo hai trụ cột, hệ thống widget (widget và State, InheritedWidget, layout responsive và adaptive) và styling cùng tài nguyên (theme Material 3 và Cupertino, asset, font, ảnh, đa ngôn ngữ), kèm bản đồ đối chiếu với Jetpack Compose.
status: published
difficulty: beginner
depth: overview
estimated_reading_time: 5 phút
tags: [flutter, overview, session-03, widget, layout, theming, localization]
prerequisites: [flutter.session01.overview]
related: [flutter.widgets.stateless_stateful, flutter.widgets.inherited_widget, flutter.widgets.responsive_adaptive_layout, flutter.styling.material_cupertino, flutter.styling.assets_fonts_images, flutter.styling.localization_i18n]
downstream: [flutter.widgets.stateless_stateful]
learning_outcomes:
  - Giải thích được vì sao trong Flutter "mọi thứ là widget", và vì sao Session 03 học hệ thống widget trước styling và tài nguyên.
  - Nhận diện được hai trụ cột của Session 03 và Topic nào sở hữu từng kiến thức (State, InheritedWidget, layout, theme, asset, localization).
  - Phân biệt được các khái niệm Flutter với khái niệm gần nghĩa trong Jetpack Compose ở mức bản đồ, để biết chỗ nào dùng lại được trực giác cũ và chỗ nào phải đổi tư duy.
  - Áp dụng được tiêu chí hoàn thành để tự đánh giá mức sẵn sàng sang Session 04 State Management.
knowledge_gap: >
  Học Flutter bằng cách chép widget từ ví dụ mà không nắm nền tảng thì gặp đủ loại lỗi khó hiểu: checkbox lệch dòng khi xoá item trong list,
  "RenderFlex overflowed" khi bàn phím hiện lên, Theme.of trả về theme sai, ảnh nặng làm app hết bộ nhớ, chuỗi tiếng Việt bị cắt hoặc ngày giờ, số hiển thị sai định dạng.
  Sang Session 04 mà chưa hiểu setState và InheritedWidget thì Provider, Riverpod hay BLoC chỉ là cú pháp học thuộc.
---

# Session 03: Widgets and UI Foundations

## Giới thiệu

Session 03 trả lời câu hỏi: **giao diện Flutter được mô tả, cập nhật và trang trí thế nào**. Session 01 đã cho bạn ngôn ngữ Dart; từ đây mỗi dòng code UI là một cây widget.

Ví dụ trong Session chuyển thể từ sample chính chủ, chủ yếu là [flutter/samples](https://github.com/flutter/samples) và `examples/api` trong repo Flutter; mỗi ví dụ ghi nguồn ngay bên dưới và trong mục Tham khảo của bài để bạn mở code đầy đủ khi cần.

Trong Flutter, **mọi thứ là widget**: nút bấm, khoảng cách (`Padding`), căn giữa (`Center`), theme (`Theme`), cả việc truyền dữ liệu xuống cây (`InheritedWidget`). Widget là một bản mô tả immutable và nhẹ, được tạo lại liên tục mỗi lần build; framework so bản mô tả mới với bản cũ rồi chỉ cập nhật phần thay đổi. Hiểu đúng ý này thì phần lớn hành vi "lạ" của Flutter trở nên dễ đoán.

Session chia làm hai trụ cột, học theo thứ tự:

```mermaid
flowchart LR
    subgraph W["3.1 Widget System"]
        A["3.1.1 Stateless and Stateful<br/>widget, BuildContext, setState, Key"]
        B["3.1.2 InheritedWidget<br/>dữ liệu theo nhánh cây"]
        C["3.1.3 Responsive and Adaptive Layout<br/>constraints, breakpoint, platform"]
    end
    subgraph S["3.2 Styling and Resources"]
        D["3.2.1 Material 3 and Cupertino<br/>ThemeData, ColorScheme"]
        E["3.2.2 Assets, Fonts and Images<br/>asset bundle, ImageCache"]
        F["3.2.3 Localization<br/>gen-l10n, ICU message"]
    end
    A --> B
    A --> C
    B --> D
    B --> F
    A --> E
    W --> G["Session 04: State Management"]
    S --> G
```

## Nội dung Session

- **3.1 Widget System**:
  - [3.1.1 Stateless and Stateful Widgets](widgets/stateless_stateful.md): widget là cấu hình immutable, `build()`, `BuildContext` là vị trí trong cây, `State` và lifecycle, cơ chế `setState`, Keys, `const`, lifting state up.
  - [3.1.2 InheritedWidget](widgets/inherited_widget.md): giải quyết prop drilling, `dependOn` và `get`, luồng notify tới đúng dependent, `InheritedNotifier`, `InheritedModel` và `MediaQuery.sizeOf`, lỗi context.
  - [3.1.3 Responsive and Adaptive Layout](widgets/responsive_adaptive_layout.md): quy tắc "Constraints go down. Sizes go up. Parent sets position.", widget layout cốt lõi, đọc lỗi layout, `LayoutBuilder` và breakpoint, adaptive theo platform và kiểu nhập liệu.
- **3.2 Styling and Resources**:
  - [3.2.1 Material 3 and Cupertino Styling](styling/material_cupertino_styling.md): `ThemeData` và Material 3, `ColorScheme.fromSeed`, component theme, `ThemeExtension` cho design token, dark mode, Cupertino.
  - [3.2.2 Assets, Fonts and Images](styling/assets_fonts_images.md): khai báo asset, ảnh theo mật độ điểm ảnh, font tuỳ chỉnh, `Image` và `ImageProvider`, `ImageCache` và bộ nhớ giải mã ảnh.
  - [3.2.3 Localization and Internationalization](styling/localization_i18n.md): gen-l10n với ARB, `AppLocalizations.of(context)`, ICU plural/select, định dạng số, ngày, tiền tệ, RTL.

## Hai trụ cột cần nắm

### Hệ thống widget: mô tả, cập nhật, phân phối dữ liệu, bố cục

Ba Topic của 3.1 trả lời ba câu hỏi nối tiếp: widget là gì và cập nhật thế nào khi state đổi (3.1.1); dữ liệu dùng chung đi xuống cây ra sao mà không truyền qua từng tầng (3.1.2); widget được đặt kích thước, vị trí thế nào trên mọi màn hình (3.1.3). `setState` và `BuildContext` của 3.1.1 là nền cho mọi bài sau: `Theme.of(context)`, `MediaQuery.sizeOf(context)`, `AppLocalizations.of(context)` đều tra cứu `InheritedWidget` theo vị trí trong cây.

### Styling và tài nguyên: giao diện nhất quán, chạy được ở mọi thị trường

Ba Topic của 3.2 dựng lớp trình bày trên nền widget: theme tập trung màu, kiểu chữ, hình dạng vào một chỗ (3.2.1); asset, font, ảnh được tải đúng mật độ màn hình mà không tốn bộ nhớ vô ích (3.2.2); chuỗi, số, ngày được dịch và định dạng theo ngôn ngữ người dùng (3.2.3). Theme và localization đều được phân phối bằng `InheritedWidget`, nên đọc 3.1.2 trước sẽ dễ hơn.

## Bản đồ từ Jetpack Compose sang Flutter

Phần lớn trực giác từ Compose dùng lại được, vì cả hai là UI khai báo (declarative). Bảng dưới chỉ là bản đồ để định hướng; mỗi Topic giải thích chỗ giống tên nhưng khác cơ chế.

| Compose / Android | Flutter | Học ở |
|---|---|---|
| Hàm `@Composable` | `StatelessWidget` / `StatefulWidget` | 3.1.1 |
| Recomposition | Rebuild (`build` chạy lại) | 3.1.1 |
| `remember { mutableStateOf(...) }` | `State` + `setState` (gọi tường minh; Flutter không tự theo dõi nơi đọc state) | 3.1.1 |
| `key(...)`, `key` trong `LazyColumn` | `Key` (`ValueKey`, `ObjectKey`, `GlobalKey`) | 3.1.1 |
| `CompositionLocal` | `InheritedWidget` | 3.1.2 |
| `Modifier.padding`, `Row`/`Column`/`Box` | Widget `Padding`, `Row`/`Column`/`Stack`, constraints | 3.1.3 |
| Window size class | `MediaQuery.sizeOf`, `LayoutBuilder`, breakpoint tự định nghĩa (framework không có sẵn size class) | 3.1.3 |
| `MaterialTheme` | `ThemeData`, `Theme.of(context)` | 3.2.1 |
| `res/drawable-xxhdpi`, `res/font` | Asset `2.0x/`, `3.0x/`, font khai báo trong `pubspec.yaml` | 3.2.2 |
| `strings.xml`, `plurals` | File ARB, gen-l10n, ICU plural | 3.2.3 |

> [!NOTE]
> Khác biệt dễ vấp nhất: Flutter **không có `Modifier`**. Khoảng cách, căn lề, kích thước, bo góc đều là widget bọc ngoài widget khác, nên cây widget sâu hơn cây composable tương ứng. Đó là cách thiết kế bình thường, không phải dấu hiệu code xấu.

Một khác biệt ở mức dự án: từ Flutter 3.47, Material và Cupertino tách khỏi framework thành package `material_ui` và `cupertino_ui`, nên code trong Session này import `package:material_ui/material_ui.dart` thay cho `package:flutter/material.dart` đã bị deprecate; lý do và cách chuyển dự án cũ ở [3.2.1 Material 3 and Cupertino Styling](styling/material_cupertino_styling.md).

## Thứ tự học đề xuất

- **Android developer đã quen Compose**: đọc 3.1.1 và 3.1.2 kỹ (cơ chế rebuild khác recomposition ở chỗ nào), 3.1.3 tập trung vào constraints vì đây là phần khác `Modifier` nhiều nhất, sau đó đọc 3.2.1 → 3.2.3 theo nhu cầu dự án.
- **Đã quen View system (XML)**: đi tuần tự 3.1.1 → 3.2.3; đổi tư duy từ "sửa view có sẵn" sang "mô tả lại UI theo state" ở 3.1.1 trước khi đọc bài khác.
- **Đang làm dự án và cần tra cứu**: 3.2.x đọc độc lập được, chỉ cần nắm `of(context)` ở 3.1.2.

## Tiêu chí hoàn thành

Bạn sẵn sàng sang Session 04 khi làm được các việc sau mà không cần tra cứu:

- Giải thích vì sao gọi `setState` ba lần liên tiếp trong một handler chỉ làm widget build lại một lần, và vì sao phải kiểm tra `mounted` sau `await` (3.1.1).
- Sửa bug checkbox nhảy sang dòng khác khi xoá một item khỏi list bằng `Key` phù hợp (3.1.1).
- Viết một `InheritedWidget` có `of`/`maybeOf` và `updateShouldNotify` đúng, và chỉ ra widget nào build lại khi giá trị đổi (3.1.2).
- Đọc lỗi "RenderFlex overflowed" hoặc "unbounded height" và sửa bằng widget layout đúng (3.1.3).
- Chuyển một màn hình danh sách sang bố cục hai cột khi màn hình rộng (3.1.3).
- Dựng theme sáng/tối từ một màu thương hiệu và thêm token riêng bằng `ThemeExtension` (3.2.1).
- Hiển thị danh sách ảnh lớn mà bộ nhớ không tăng vô hạn (3.2.2).
- Hiển thị đúng dạng số ít/số nhiều ("1 activity selected" / "3 activities selected") cùng ngày tháng và số đúng định dạng ở hai ngôn ngữ (3.2.3).

## Học tiếp

Session 04 bắt đầu với [4.1.1 ChangeNotifier and ValueNotifier](../session_04/state/changenotifier_valuenotifier.md), rồi tới các giải pháp như [4.2.1 Provider](../session_04/state/provider.md) và [4.2.2 Riverpod](../session_04/state/riverpod.md). Chúng giải quyết bài toán state dùng chung trên nền `setState` (3.1.1) và `InheritedWidget` (3.1.2): Provider xây trực tiếp trên `InheritedWidget`, còn Riverpod chỉ dùng nó để đưa container xuống cây và tự lo việc báo thay đổi. Cơ chế bên trong của ba cây Widget, Element, RenderObject được học sâu ở [10.1.1 Three Trees: Widget, Element, RenderObject](../session_10/internals/three_trees_rendering.md).
