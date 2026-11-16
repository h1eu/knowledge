---
id: flutter.widgets.inherited_widget
title: InheritedWidget
summary: InheritedWidget là widget đặt một giá trị vào một vị trí trong cây để mọi widget con cháu tra cứu theo kiểu trong thời gian O(1); widget nào tra cứu bằng dependOnInheritedWidgetOfExactType được ghi tên làm dependent và chỉ những widget đó được rebuild khi giá trị đổi và updateShouldNotify trả về true. Đây là cơ chế đứng sau Theme.of, MediaQuery.of, Localizations.of và các thư viện như Provider.
status: published
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 26 phút
tags: [flutter, session-03, widget, inherited-widget, inherited-model, inherited-notifier, build-context, rebuild]
prerequisites: [flutter.widgets.stateless_stateful]
related: [flutter.widgets.responsive_adaptive_layout, flutter.styling.material_cupertino, flutter.styling.localization_i18n, flutter.dart.classes_mixins_sealed]
learning_outcomes:
  - Giải thích được InheritedWidget giải quyết prop drilling thế nào, và vì sao tra cứu theo kiểu tốn O(1) và luôn trả về widget gần nhất phía trên.
  - Phân biệt được dependOnInheritedWidgetOfExactType với getInheritedWidgetOfExactType, và biết khi nào cần đăng ký phụ thuộc.
  - Giải thích được luồng notify từ lúc InheritedWidget được thay bằng widget mới, qua updateShouldNotify và notifyClients, tới didChangeDependencies và rebuild đúng các dependent.
  - Áp dụng được InheritedNotifier và InheritedModel với aspect (MediaQuery.sizeOf thay cho MediaQuery.of) để giảm rebuild không cần thiết.
  - Debug được các lỗi context hay gặp: gọi of() trong initState, context nằm phía trên scope, scope không nhìn thấy được từ route khác.
knowledge_gap: >
  Không hiểu InheritedWidget thì không giải thích được vì sao Theme.of(context) "tự cập nhật", vì sao gọi of() trong initState báo lỗi,
  vì sao một màn hình form rebuild liên tục khi bàn phím trượt lên chỉ vì đọc MediaQuery.of(context).size,
  hay vì sao dữ liệu đặt trong một màn hình lại "biến mất" ở màn hình được push sau đó. Khi lên Provider hoặc Riverpod,
  lập trình viên chỉ học thuộc watch/read mà không biết hai lệnh đó khác nhau ở việc có đăng ký phụ thuộc hay không.
---

# InheritedWidget

## Vấn đề cần giải quyết

Ứng dụng nào cũng có những giá trị mà nhiều widget ở nhiều tầng cần đọc: theme, ngôn ngữ, kích thước màn hình, người dùng đang đăng nhập, đơn vị tiền tệ. Cách hiển nhiên nhất là truyền qua constructor, từ gốc xuống tận widget cần dùng:

```dart
// Mỗi tầng phải nhận và chuyển tiếp currency dù chính nó không dùng tới.
class CatalogPage extends StatelessWidget {
  const CatalogPage({super.key, required this.currency});
  final DisplayCurrency currency;

  @override
  Widget build(BuildContext context) => ProductGrid(currency: currency);
}

class ProductGrid extends StatelessWidget {
  const ProductGrid({super.key, required this.currency});
  final DisplayCurrency currency;

  @override
  Widget build(BuildContext context) => ProductCard(currency: currency);
}
// ... ProductCard lại chuyển tiếp xuống PriceLabel, widget duy nhất thật sự cần currency.
```

Cách này gọi là **prop drilling** (khoan tham số xuyên tầng). Nó gây ra hai vấn đề:

- **Ghép nối sai chỗ**: `CatalogPage`, `ProductGrid`, `ProductCard` phải biết về `currency` chỉ để chuyển tiếp. Thêm một giá trị dùng chung mới là sửa chữ ký của cả chuỗi widget.
- **Rebuild quá rộng**: khi `currency` đổi, cách duy nhất để giá trị mới tới được `PriceLabel` là build lại toàn bộ chuỗi từ widget giữ state trở xuống, kể cả những widget không dùng giá trị đó.

Cần một cơ chế để widget ở sâu **tự tìm** giá trị từ tổ tiên, và khi giá trị đổi thì **chỉ** những widget đã đọc nó build lại. Cơ chế đó là `InheritedWidget`, đứng sau mọi `Theme.of`, `MediaQuery.of`, `Localizations.of` và cả Provider ở Session 04.

## Sau khi học xong

- Giải thích được InheritedWidget giải quyết prop drilling thế nào, và vì sao tra cứu theo kiểu tốn O(1) và luôn trả về widget gần nhất phía trên.
- Phân biệt được dependOnInheritedWidgetOfExactType với getInheritedWidgetOfExactType, và biết khi nào cần đăng ký phụ thuộc.
- Giải thích được luồng notify từ lúc InheritedWidget được thay bằng widget mới, qua updateShouldNotify và notifyClients, tới didChangeDependencies và rebuild đúng các dependent.
- Áp dụng được InheritedNotifier và InheritedModel với aspect (MediaQuery.sizeOf thay cho MediaQuery.of) để giảm rebuild không cần thiết.
- Debug được các lỗi context hay gặp: gọi of() trong initState, context nằm phía trên scope, scope không nhìn thấy được từ route khác.

## InheritedWidget là gì?

`InheritedWidget` (widget được kế thừa theo cây) là widget đặt một giá trị vào một vị trí trong cây để mọi widget con cháu tra cứu theo kiểu trong thời gian O(1); widget nào tra cứu bằng `dependOnInheritedWidgetOfExactType` được ghi tên làm **dependent**, và chỉ những dependent đó được rebuild khi `InheritedWidget` bị thay bằng widget mới mà `updateShouldNotify` trả về `true`.

**Mental model: bảng tin của một khu, kèm sổ đăng ký.** Mỗi `InheritedWidget` là một bảng tin treo ở đầu một nhánh cây; chỉ con cháu trong nhánh nhìn thấy, và có hai bảng cùng loại thì thấy bảng gần nhất. Có hai cách đọc: **đọc và ký tên vào sổ** (`dependOn...`) để được gọi báo khi bảng tin thay nội dung, hoặc **đọc lướt** (`get...`), không ai báo. Khi bảng tin thay nội dung, người quản lý (`updateShouldNotify`) quyết định nội dung mới có khác không; nếu có, chỉ những người trong sổ được gọi.

## Cách hoạt động

Phần này dùng hai khái niệm của [3.1.1 Stateless and Stateful Widgets](stateless_stateful.md): `BuildContext` chính là `Element`, tức vị trí của widget trong cây; và `setState` đánh dấu element là dirty để frame sau build lại. Cây Element và cách nó đối chiếu widget cũ/mới được học kỹ ở 10.1.1 Three Trees (chưa có bài).

### 1. Tra cứu theo kiểu và quy tắc "gần nhất thắng"

Một lớp con của `InheritedWidget` gồm ba phần: dữ liệu muốn chia sẻ (field `final`), `child` (nhánh cây được nhìn thấy dữ liệu), và `updateShouldNotify`. Khi lên cây, nó tạo ra một `InheritedElement`.

Mỗi `Element` giữ một map `_inheritedElements` từ **kiểu** (`Type`) tới `InheritedElement` gần nhất phía trên. Element mới gắn vào cây nhận lại map của cha; riêng `InheritedElement` nhận map của cha rồi **thêm chính mình** với key là `runtimeType` của widget. Vì thế:

- Tra cứu `context.dependOnInheritedWidgetOfExactType<T>()` chỉ là một lần đọc map, **O(1)**, không phải đi ngược lên từng tổ tiên.
- Hai `InheritedWidget` cùng kiểu lồng nhau thì cái ở dưới **ghi đè** key trong map của nhánh con, nên widget con cháu luôn thấy cái **gần nhất**. Đây là cách `Theme(data: ..., child: ...)` ghi đè theme cho một nhánh.
- Key là kiểu **chính xác** (`ExactType`): tra `T` không tìm thấy một lớp con của `T`. Muốn có nhiều biến thể thì dùng cùng một class với dữ liệu khác nhau, không kế thừa.

Đối lập với cách này là `findAncestorStateOfType` (dùng bởi `Navigator.of`, `Scaffold.of`): nó đi ngược lên từng element, tốn O(độ sâu), và không đăng ký phụ thuộc.

#### Ví dụ: hiển thị hạng thành viên và xem trước giao diện hạng khác

**Bài toán**: nhiều widget ở sâu cần hạng thành viên của người dùng; trang quản trị có thêm khung "xem trước" giao diện hạng Gold mà không đổi hạng thật.

**Luồng chạy**:

1. `MembershipScope` đặt ở gần gốc chứa hạng thật (`silver`).
2. `MemberBadge` ở bất kỳ đâu bên dưới gọi `MembershipScope.of(context)`, tra map theo kiểu, thấy scope gần nhất.
3. Khung xem trước bọc nhánh của nó bằng một `MembershipScope` khác (`gold`); `MemberBadge` trong nhánh đó thấy `gold`, phần còn lại vẫn thấy `silver`.

Ví dụ trong bài dùng widget Material (`Chip`, `Card`, `MaterialApp`…) nên import `package:material_ui/material_ui.dart`; vì sao Material tách khỏi framework và cách chuyển dự án cũ xem [3.2.1 Material 3 and Cupertino Styling](../styling/material_cupertino_styling.md). Code chỉ dùng widget nền tảng thì import `package:flutter/widgets.dart`.

```dart
// lib/membership/membership_scope.dart
import 'package:material_ui/material_ui.dart'; // các file khác trong ví dụ cũng import dòng này

enum MembershipTier { standard, silver, gold }

class MembershipScope extends InheritedWidget {
  const MembershipScope({super.key, required this.tier, required super.child});

  final MembershipTier tier;

  // (2) Tra map theo kiểu: O(1), lấy scope gần nhất phía trên context.
  static MembershipTier of(BuildContext context) {
    final scope = context.dependOnInheritedWidgetOfExactType<MembershipScope>();
    assert(scope != null, 'Không tìm thấy MembershipScope phía trên context này.');
    return scope!.tier;
  }

  @override
  bool updateShouldNotify(MembershipScope oldWidget) => tier != oldWidget.tier;
}

// lib/membership/member_badge.dart
class MemberBadge extends StatelessWidget {
  const MemberBadge({super.key});

  @override
  Widget build(BuildContext context) {
    final tier = MembershipScope.of(context); // (2)
    return Chip(label: Text('Hạng ${tier.name.toUpperCase()}'));
  }
}

// lib/admin/tier_preview_panel.dart
class TierPreviewPanel extends StatelessWidget {
  const TierPreviewPanel({super.key});

  @override
  Widget build(BuildContext context) {
    // (3) Scope lồng bên trong ghi đè scope bên ngoài cho riêng nhánh này.
    return const MembershipScope(
      tier: MembershipTier.gold,
      child: Card(child: Padding(padding: EdgeInsets.all(16), child: MemberBadge())),
    );
  }
}

// lib/main.dart
void main() {
  runApp(
    const MembershipScope(
      tier: MembershipTier.silver, // (1)
      child: MaterialApp(home: AdminDashboard()), // AdminDashboard chứa MemberBadge và TierPreviewPanel
    ),
  );
}
```

**Kết quả**: huy hiệu ở header hiện "Hạng SILVER", huy hiệu trong khung xem trước hiện "Hạng GOLD". Không widget trung gian nào nhận tham số `tier`.

### 2. dependOn hay get: có đăng ký phụ thuộc hay không

`BuildContext` có hai cách đọc một `InheritedWidget`:

| | `dependOnInheritedWidgetOfExactType<T>()` | `getInheritedWidgetOfExactType<T>()` |
|---|---|---|
| Trả về | Widget `T` gần nhất, hoặc `null` | Widget `T` gần nhất, hoặc `null` |
| Đăng ký phụ thuộc | Có: element hiện tại thành dependent của `InheritedElement` | Không |
| Khi giá trị đổi | Element được báo và build lại | Không biết gì |
| Dùng trong | `build`, `didChangeDependencies`, callback layout/paint | Callback sự kiện (bấm nút), nơi chỉ cần đọc một lần |

Quy tắc chọn: **giá trị ảnh hưởng tới UI đang vẽ thì phải dependOn**, nếu không UI hiển thị giá trị cũ mãi mãi. **Giá trị chỉ cần đọc lúc một hành động xảy ra** thì dùng `get`: tra cứu đúng lúc đó nên giá trị vẫn mới, và widget không phải build lại theo giá trị. Gọi `dependOn...` trong callback vẫn chạy, nhưng element bị ghi vào sổ dependent từ đó. `getInheritedWidgetOfExactType` có từ Flutter 3.10 để nói đúng ý "đọc mà không phụ thuộc"; trước đó người ta dùng `getElementForInheritedWidgetOfExactType<T>()?.widget`.

#### Ví dụ: nút "Nâng cấp" ghi log hạng hiện tại khi bấm

**Bài toán**: nút "Nâng cấp" có nhãn cố định, khi bấm thì gửi analytics kèm hạng hiện tại; nút không cần build lại khi hạng đổi.

**Luồng chạy**:

1. `build` của nút không đọc `MembershipScope`, nên nút không phải dependent.
2. Khi người dùng bấm, callback tra `MembershipScope` bằng `get`, nhận hạng **tại thời điểm bấm**.
3. Hạng đổi sau đó không làm nút build lại; lần bấm kế tiếp tra cứu lại nên vẫn đọc được hạng mới.

```dart
// lib/membership/upgrade_button.dart
import 'package:material_ui/material_ui.dart';

class UpgradeButton extends StatelessWidget {
  const UpgradeButton({super.key, required this.analytics});

  final AnalyticsService analytics;

  @override
  Widget build(BuildContext context) {
    // (1) build không đọc MembershipScope.
    return FilledButton(
      onPressed: () {
        // (2) Đọc một lần, không ghi tên vào sổ dependent.
        final scope = context.getInheritedWidgetOfExactType<MembershipScope>();
        analytics.log('upgrade_tapped', {'tier': scope?.tier.name ?? 'unknown'});
        // (3) Lần bấm sau tra cứu lại nên luôn thấy hạng mới nhất.
      },
      child: const Text('Nâng cấp'),
    );
  }
}
```

**Kết quả**: bật theo dõi rebuild trong DevTools (2.2.2 DevTools and Debugging, chưa có bài): khi hạng đổi, `MemberBadge` build lại còn `UpgradeButton` thì không, nhưng sự kiện log vẫn mang hạng đúng.

### 3. updateShouldNotify: quyết định có báo hay không

`InheritedWidget` là immutable như mọi widget, nên "giá trị đổi" thực chất là **widget tổ tiên build lại và tạo ra một `InheritedWidget` mới** đặt vào đúng vị trí cũ. Lúc đó framework gọi `updateShouldNotify(oldWidget)` trên widget **mới**, truyền widget **cũ** vào. Trả về `true` thì mọi dependent được báo; `false` thì không ai được báo.

Hàm này tồn tại vì tổ tiên có thể build lại vì lý do không liên quan, tạo `InheritedWidget` mới với dữ liệu **y hệt**; không so sánh thì mọi dependent build lại vô ích. Ba cách viết thường gặp:

| Cách viết | Khi nào đúng |
|---|---|
| `value != oldWidget.value` với `value` có `==` theo giá trị (enum, `String`, record, class immutable có `==`) | Trường hợp phổ biến nhất |
| `!identical(controller, oldWidget.controller)` | Dữ liệu là một object dịch vụ; chỉ báo khi đổi sang object khác |
| `false` | Giá trị không bao giờ thay đổi sau khi tạo (ví dụ repository được inject một lần) |

`==` mặc định của class Dart so sánh danh tính (identity), nên chất lượng của `updateShouldNotify` phụ thuộc vào `==` của dữ liệu (xem [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md)). Hai hướng sai ngược nhau (báo quá nhiều, hoặc không bao giờ báo) được phân tích ở Sai lầm thường gặp số 4 và 5.

#### Ví dụ: bộ lọc tìm kiếm dùng record làm dữ liệu

**Bài toán**: bộ lọc tìm kiếm (từ khoá, khoảng giá) được chip bộ lọc và danh sách kết quả đọc. `State` của màn hình còn giữ trạng thái mở/đóng ngăn kéo bộ lọc; mở ngăn kéo không được làm danh sách build lại.

**Luồng chạy**:

1. Bộ lọc là một record `({String keyword, int? maxPrice})`; record có `==` theo giá trị sẵn.
2. Người dùng mở ngăn kéo: `setState` đổi `_drawerOpen`, `build` tạo `SearchFilterScope` mới với record **bằng** record cũ.
3. `updateShouldNotify` trả về `false`, danh sách kết quả không build lại.
4. Người dùng đổi khoảng giá: record mới khác record cũ, `updateShouldNotify` trả về `true`, chip và danh sách build lại.

```dart
// lib/search/search_filter_scope.dart
import 'package:flutter/widgets.dart';

typedef SearchFilter = ({String keyword, int? maxPrice}); // (1)

class SearchFilterScope extends InheritedWidget {
  const SearchFilterScope({super.key, required this.filter, required super.child});

  final SearchFilter filter;

  static SearchFilter of(BuildContext context) =>
      context.dependOnInheritedWidgetOfExactType<SearchFilterScope>()!.filter;

  @override
  bool updateShouldNotify(SearchFilterScope oldWidget) =>
      filter != oldWidget.filter; // (3) (4) record so sánh theo giá trị
}
```

**Kết quả**: mở/đóng ngăn kéo không làm `SearchResultList` build lại; đổi khoảng giá thì có.

### 4. Luồng notify: từ setState phía trên tới rebuild đúng dependent

Ghép ba phần trên lại thành toàn bộ đường đi khi một giá trị dùng chung thay đổi; đây là lý do `InheritedWidget` rebuild **hẹp** hơn prop drilling.

1. Lần build đầu, `PriceLabel` gọi `CurrencyScope.of(context)`.
2. `of` gọi `dependOnInheritedWidgetOfExactType`, tra map `_inheritedElements` và tìm thấy `InheritedElement` của `CurrencyScope`.
3. `dependOnInheritedElement`: element của `PriceLabel` thêm `InheritedElement` vào tập `_dependencies` của mình; `InheritedElement` ghi `PriceLabel` vào map `_dependents`. Widget được trả về, `PriceLabel` đọc `currency`.
4. Người dùng chọn USD. `_CurrencyHostState` gọi `setState`, element của host bị đánh dấu dirty.
5. Frame sau, `BuildOwner.buildScope` build lại host; `build` trả về một `CurrencyScope` **mới** (`usd`) nhưng với **cùng instance** `child`.
6. Host gọi `updateChild`; vì cùng kiểu và key (`Widget.canUpdate`), `InheritedElement` được giữ lại và nhận `update(newWidget)`, rồi gọi `updated(oldWidget)`.
7. `updated` gọi `updateShouldNotify(oldWidget)`; `vnd != usd` nên trả về `true`. Nếu `false`, luồng dừng ở đây.
8. `notifyClients` duyệt `_dependents`, gọi `notifyDependent` cho từng dependent, mặc định là `dependent.didChangeDependencies()`, tức `markNeedsBuild()`. Với `StatefulElement`, `State.didChangeDependencies()` còn được gọi ngay trước `build` kế tiếp.
9. `InheritedElement` build lại chính nó (`rebuild(force: true)`): `build()` của nó chỉ trả về `child`, cùng instance với lần trước, nên `updateChild` dừng ngay (`child.widget == newWidget`). `CatalogPage`, `ProductCard`, `ProductImage` **không** build lại.
10. `buildScope` tiếp tục với dirty list trong cùng frame: `PriceLabel` build lại, `of(context)` trả về `usd`.
11. Chỉ `RenderParagraph` của các `PriceLabel` đổi nội dung, layout và paint cập nhật vùng đó; frame mới hiện giá bằng USD.

```mermaid
sequenceDiagram
    participant L as PriceLabel (dependent)
    participant IE as InheritedElement của CurrencyScope
    participant U as Người dùng
    participant H as _CurrencyHostState
    participant BO as BuildOwner
    participant C as Cây con không phụ thuộc (ProductCard)
    L->>IE: (1)(2) of(context) gọi dependOnInheritedWidgetOfExactType
    IE-->>L: (3) ghi PriceLabel vào _dependents, trả về widget (vnd)
    U->>H: (4) chọn USD, setState đánh dấu host dirty
    BO->>H: (5) buildScope build lại host, tạo CurrencyScope mới (usd) với cùng child
    H->>IE: (6) updateChild, canUpdate đúng, update(newWidget) rồi updated(old)
    IE->>IE: (7) updateShouldNotify(old) trả về true
    IE->>L: (8) notifyClients, didChangeDependencies, markNeedsBuild
    IE->>C: (9) build trả về child cùng instance, updateChild dừng ngay
    Note over C: Không build lại
    BO->>L: (10) build lại dependent trong cùng frame, đọc usd
    L-->>BO: (11) RenderParagraph đổi text, layout và paint
```

<!-- archify: s03-flutter-inherited-notify | InheritedWidget: đăng ký phụ thuộc và notify -->

```dart
// lib/pricing/currency_scope.dart
import 'package:material_ui/material_ui.dart'; // các file khác trong ví dụ cũng import dòng này

enum DisplayCurrency { vnd, usd }

class CurrencyScope extends InheritedWidget {
  const CurrencyScope({
    super.key,
    required this.currency,
    required this.onSelect,
    required super.child,
  });

  final DisplayCurrency currency;
  final ValueChanged<DisplayCurrency> onSelect;

  // (1) (2) (3) Đọc và đăng ký phụ thuộc.
  static DisplayCurrency of(BuildContext context) {
    final scope = context.dependOnInheritedWidgetOfExactType<CurrencyScope>();
    assert(scope != null, 'Thiếu CurrencyHost phía trên context này.');
    return scope!.currency;
  }

  // Dùng trong callback: không đăng ký phụ thuộc (phần 2).
  static void select(BuildContext context, DisplayCurrency next) {
    context.getInheritedWidgetOfExactType<CurrencyScope>()!.onSelect(next);
  }

  // (7) Chỉ báo khi đơn vị tiền thật sự đổi.
  @override
  bool updateShouldNotify(CurrencyScope oldWidget) => currency != oldWidget.currency;
}

// lib/pricing/currency_host.dart
class CurrencyHost extends StatefulWidget {
  const CurrencyHost({super.key, required this.child});

  final Widget child;

  @override
  State<CurrencyHost> createState() => _CurrencyHostState();
}

class _CurrencyHostState extends State<CurrencyHost> {
  DisplayCurrency _currency = DisplayCurrency.vnd;

  void _select(DisplayCurrency next) {
    setState(() => _currency = next); // (4)
  }

  @override
  Widget build(BuildContext context) {
    // (5) CurrencyScope mới mỗi lần build, nhưng child là CÙNG instance widget.child.
    return CurrencyScope(
      currency: _currency,
      onSelect: _select,
      child: widget.child, // (9) nhờ vậy cây bên dưới không build lại
    );
  }
}

// lib/catalog/price_label.dart
class PriceLabel extends StatelessWidget {
  const PriceLabel({super.key, required this.amountVnd});

  final int amountVnd;
  static const _vndPerUsd = 25000; // tỷ giá minh hoạ

  @override
  Widget build(BuildContext context) {
    final currency = CurrencyScope.of(context); // (1) (10)
    final text = switch (currency) {
      DisplayCurrency.vnd => '$amountVnd ₫',
      DisplayCurrency.usd => '${(amountVnd / _vndPerUsd).toStringAsFixed(2)} USD',
    };
    return Text(text); // (11)
  }
}

// lib/catalog/currency_toggle.dart
class CurrencyToggle extends StatelessWidget {
  const CurrencyToggle({super.key});

  @override
  Widget build(BuildContext context) {
    final current = CurrencyScope.of(context); // nút cũng hiển thị lựa chọn hiện tại
    return SegmentedButton<DisplayCurrency>(
      segments: const [
        ButtonSegment(value: DisplayCurrency.vnd, label: Text('VND')),
        ButtonSegment(value: DisplayCurrency.usd, label: Text('USD')),
      ],
      selected: {current},
      onSelectionChanged: (selection) => CurrencyScope.select(context, selection.first),
    );
  }
}

// lib/main.dart
void main() {
  // CurrencyHost bọc ngoài MaterialApp: mọi route đều thấy scope,
  // và MaterialApp là child cố định nên không build lại khi đổi tiền tệ.
  runApp(const CurrencyHost(child: MaterialApp(home: CatalogPage())));
}
```

**Kết quả**: bấm "USD" trên `CurrencyToggle`, mọi giá trên lưới sản phẩm đổi sang USD trong frame kế tiếp. Với theo dõi rebuild trong DevTools, ngoài `CurrencyHost` và `CurrencyScope` (bước 5, 9), chỉ `PriceLabel` và `CurrencyToggle` (cùng widget con của chúng) tăng bộ đếm rebuild; `ProductCard`, ảnh sản phẩm và chính `CatalogPage` thì không.

> [!IMPORTANT]
> Bước (9) là lý do pattern "StatefulWidget giữ state, nhận `child` từ bên ngoài, bọc `child` trong `InheritedWidget`" hiệu quả. Nếu `_CurrencyHostState.build` tự tạo `CatalogPage()` (không `const`) thay vì dùng `widget.child`, mỗi lần đổi tiền tệ cả trang build lại. Cơ chế "cùng instance thì dừng" của `updateChild` được học ở [3.1.1 Stateless and Stateful Widgets](stateless_stateful.md) và 10.2.2 Build Cost Optimization and Const (chưa có bài).

### 5. Quy ước of và maybeOf, và đóng gói InheritedWidget

Quy ước của framework (ghi trong API docs của `InheritedWidget`) là cung cấp hai static method thay cho việc gọi `dependOn...` khắp nơi:

- `maybeOf(context)`: trả về kiểu nullable, `null` khi không có scope phía trên; dùng khi có giá trị dự phòng.
- `of(context)`: trả về kiểu non-null, thường gọi `maybeOf` rồi `assert` với thông báo lỗi rõ ràng.

Hai method này thường trả về **dữ liệu** chứ không phải widget (`Theme.of` trả về `ThemeData`), và `InheritedWidget` thường là **class private** nằm sau một widget công khai. `Theme` build ra `_InheritedTheme`; `Form` có `FormState` build ra `_FormScope`, và `Form.of(context)` trả về chính `FormState` để gọi `validate()`. Pattern này tách hai vai: `State` sở hữu dữ liệu và vòng đời (tạo, `dispose`), `InheritedWidget` private chỉ lo phân phối và báo thay đổi. Phần Ví dụ thực tế dựng một scope đăng nhập theo pattern này.

### 6. InheritedNotifier: báo theo Listenable

Ở phần 4, giá trị đổi phải đi qua `setState` của tổ tiên. Nhiều khi dữ liệu đã nằm trong một `Listenable`, object tự phát tín hiệu khi đổi (học ở 4.1.1 ChangeNotifier and ValueNotifier, chưa có bài; ở đây chỉ cần biết `ValueNotifier<T>` gọi các listener mỗi khi `value` được gán giá trị khác). `InheritedNotifier<T extends Listenable>` nối thẳng tín hiệu đó vào cơ chế notify:

- Widget giữ field `notifier`. `updateShouldNotify` mặc định chỉ trả về `true` khi `notifier` là **object khác** (`oldWidget.notifier != notifier`).
- Element của nó (`_InheritedNotifierElement`) `addListener` vào `notifier`. Khi `notifier` phát tín hiệu, element tự `markNeedsBuild()` và ghi nhớ "có thay đổi"; ở lần build kế tiếp, nó gọi `notifyClients` để báo mọi dependent.
- Nhiều tín hiệu giữa hai frame được gộp lại: dependent chỉ build lại **một lần** mỗi frame.
- Element tự `removeListener` khi bị gỡ khỏi cây hoặc khi được thay bằng widget giữ `notifier` khác.

#### Ví dụ: badge số thông báo chưa đọc trên thanh điều hướng

**Bài toán**: số thông báo chưa đọc tăng khi có push message, và được hiển thị ở badge trên `NavigationBar` cùng tiêu đề màn hình hộp thư.

**Luồng chạy**:

1. `_InboxHostState` giữ một `ValueNotifier<int>` làm field và đặt nó vào `UnreadCountScope`.
2. `UnreadBadge` đọc `UnreadCountScope.of(context)` và trở thành dependent.
3. Có push message, service gán `notifier.value += 1`; notifier gọi listener.
4. `_InheritedNotifierElement` đánh dấu chính nó dirty; frame sau nó `notifyClients`.
5. `UnreadBadge` build lại với số mới; `_InboxHostState` không build lại.
6. Khi host bị gỡ khỏi cây, `dispose` giải phóng notifier.

```mermaid
sequenceDiagram
    participant S as PushService
    participant N as ValueNotifier của số chưa đọc
    participant E as Element của UnreadCountScope
    participant B as UnreadBadge (dependent)
    B->>E: (2) of(context), đăng ký phụ thuộc
    S->>N: (3) value += 1
    N->>E: (4) listener chạy, element tự markNeedsBuild
    E->>B: (4) frame sau, build gọi notifyClients
    B->>B: (5) build lại với số mới
```

```dart
// lib/inbox/unread_count_scope.dart
import 'package:material_ui/material_ui.dart'; // các file khác trong ví dụ cũng import dòng này

class UnreadCountScope extends InheritedNotifier<ValueNotifier<int>> {
  const UnreadCountScope({super.key, required ValueNotifier<int> counter, required super.child})
      : super(notifier: counter);

  static int of(BuildContext context) {
    final scope = context.dependOnInheritedWidgetOfExactType<UnreadCountScope>(); // (2)
    return scope?.notifier?.value ?? 0;
  }

  static ValueNotifier<int> counterOf(BuildContext context) =>
      context.getInheritedWidgetOfExactType<UnreadCountScope>()!.notifier!;
}

// lib/inbox/inbox_host.dart
class InboxHost extends StatefulWidget {
  const InboxHost({super.key, required this.pushService, required this.child});

  final PushService pushService;
  final Widget child;

  @override
  State<InboxHost> createState() => _InboxHostState();
}

class _InboxHostState extends State<InboxHost> {
  final _unread = ValueNotifier<int>(0); // (1)

  @override
  void initState() {
    super.initState();
    widget.pushService.onMessage = (_) => _unread.value += 1; // (3)
  }

  @override
  void dispose() {
    widget.pushService.onMessage = null;
    _unread.dispose(); // (6)
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return UnreadCountScope(counter: _unread, child: widget.child); // (1)
  }
}

// lib/inbox/unread_badge.dart
class UnreadBadge extends StatelessWidget {
  const UnreadBadge({super.key, required this.icon});

  final Widget icon;

  @override
  Widget build(BuildContext context) {
    final count = UnreadCountScope.of(context); // (5)
    return Badge(isLabelVisible: count > 0, label: Text('$count'), child: icon);
  }
}
```

**Kết quả**: mỗi push message làm số trên badge tăng ngay ở frame kế tiếp; nếu ba message tới trong cùng một frame, badge chỉ build lại một lần với số đã cộng đủ ba. `_InboxHostState.build` không chạy lại.

### 7. InheritedModel và aspect: chỉ báo cho người quan tâm đúng phần đổi

`InheritedWidget` báo theo kiểu "tất cả hoặc không ai". Với object lớn như `MediaQueryData` (kích thước, padding, inset bàn phím, độ sáng hệ thống, hệ số chữ…), widget chỉ cần chiều rộng màn hình cũng bị build lại khi bàn phím trượt lên. `InheritedModel<T>` giải quyết bằng **aspect** (khía cạnh): khi đăng ký phụ thuộc, dependent nói rõ nó quan tâm phần nào.

- Dependent gọi `InheritedModel.inheritFrom<M>(context, aspect: x)`. Element của model (`InheritedModelElement`) lưu, cho mỗi dependent, một `Set<T>` các aspect nó đã đăng ký.
- Gọi **không có aspect** (qua `dependOnInheritedWidgetOfExactType` thông thường) thì set rỗng được lưu, nghĩa là "phụ thuộc vào tất cả".
- Khi model được thay bằng widget mới và `updateShouldNotify` trả về `true`, element không báo hết mà gọi `updateShouldNotifyDependent(oldWidget, dependencies)` cho **từng** dependent có set khác rỗng. Chỉ dependent nào có aspect bị đổi mới được báo.

Ví dụ thật nằm ngay trong framework: từ Flutter 3.10, `MediaQuery` là `InheritedModel<_MediaQueryAspect>`. `MediaQuery.of(context)` đăng ký không aspect (phụ thuộc mọi field), còn `sizeOf`, `paddingOf`, `viewInsetsOf`, `platformBrightnessOf`, `textScalerOf`… (từ 3.35 thêm `widthOf`/`heightOf` khi chỉ cần một chiều) mỗi hàm đăng ký đúng một aspect, và `updateShouldNotifyDependent` so sánh field tương ứng.

#### Ví dụ: form đăng nhập build lại liên tục khi bàn phím trượt lên

**Bài toán**: logo màn hình đăng nhập cao bằng 25% chiều cao màn hình; màn hình tự đẩy form lên trên bàn phím (`Scaffold(resizeToAvoidBottomInset: false)` để tự xử lý inset). Khi bàn phím trượt lên, engine gửi metrics mới, `MediaQuery` gốc của app nhận `viewInsets.bottom` mới nhiều lần trong lúc bàn phím trượt (số lần tuỳ platform và phiên bản OS, không nên giả định). Logo đọc `MediaQuery.of(context).size` thì phụ thuộc **mọi** field, nên build lại theo từng lần cập nhật inset dù chiều cao màn hình không đổi.

**Luồng chạy**:

1. `LoginHeader` gọi `MediaQuery.sizeOf(context)`, framework lưu set `{size}` cho nó.
2. Bàn phím trượt lên: widget `MediaQuery` phía trên được thay bằng widget mới có `viewInsets` khác; `updateShouldNotify` (so sánh `data`) trả về `true`.
3. `InheritedModelElement` gọi `updateShouldNotifyDependent` cho `LoginHeader` với set `{size}`; `size` không đổi nên trả về `false`, `LoginHeader` không được báo.
4. `LoginForm` cần đẩy nút lên trên bàn phím nên đọc `MediaQuery.viewInsetsOf(context)`; aspect `viewInsets` đổi nên nó được báo và build lại.

```mermaid
flowchart TD
    A["(2) MediaQuery mới, viewInsets đổi"] --> B{"updateShouldNotify: data khác?"}
    B -- "không" --> Z[Không ai được báo]
    B -- "có" --> C["Duyệt từng dependent"]
    C --> D{"Set aspect của dependent"}
    D -- "rỗng, gọi MediaQuery.of" --> R1[Build lại]
    D -- "size, gọi sizeOf" --> E{"(3) size đổi?"}
    E -- "không" --> S1[Bỏ qua]
    D -- "viewInsets, gọi viewInsetsOf" --> F{"(4) viewInsets đổi?"}
    F -- "có" --> R2[Build lại]
```

```dart
// lib/auth/login_header.dart
import 'package:material_ui/material_ui.dart'; // login_form.dart cũng import dòng này

class LoginHeader extends StatelessWidget {
  const LoginHeader({super.key});

  @override
  Widget build(BuildContext context) {
    // (1) Chỉ phụ thuộc vào size. Viết MediaQuery.of(context).size.height
    // sẽ phụ thuộc mọi field, kể cả viewInsets.
    final height = MediaQuery.sizeOf(context).height;
    return SizedBox(height: height * 0.25, child: const FlutterLogo());
  }
}

// lib/auth/login_form.dart
class LoginForm extends StatelessWidget {
  const LoginForm({super.key});

  @override
  Widget build(BuildContext context) {
    // (4) Thật sự cần inset bàn phím nên đăng ký đúng aspect viewInsets.
    final keyboardInset = MediaQuery.viewInsetsOf(context).bottom;
    return Padding(
      padding: EdgeInsets.only(bottom: keyboardInset),
      child: const Column(mainAxisSize: MainAxisSize.min, children: [EmailField(), PasswordField(), SignInButton()]),
    );
  }
}
```

**Kết quả**: trong lúc bàn phím trượt lên, DevTools cho thấy `LoginForm` build lại theo từng lần inset đổi còn `LoginHeader` không build lại lần nào.

> [!NOTE]
> Với `resizeToAvoidBottomInset` mặc định (`true`), `Scaffold` tự thu nhỏ `body` và đặt cho `body` một `MediaQuery` đã xoá inset đáy (`removeViewInsets`), nên bên trong `body`, `MediaQuery.viewInsetsOf(context).bottom` luôn là `0` và tự cộng padding như `LoginForm` là thừa. Đó cũng là ví dụ thật của việc một `InheritedWidget` cùng kiểu đặt thấp hơn ghi đè giá trị cho nhánh con (phần 1).

Cách đọc `MediaQuery` cho bố cục responsive được học tiếp ở [3.1.3 Responsive and Adaptive Layout](responsive_adaptive_layout.md).

Tự viết một `InheritedModel` khi dữ liệu dùng chung có vài phần độc lập, đổi ở tần suất khác nhau; sample chính thức `inherited_model.0.dart` (`LogoModel` với hai aspect `backgroundColor` và `large`) là mẫu tối giản.

### 8. Các InheritedWidget có sẵn trong framework

Phần lớn "dữ liệu môi trường" trong Flutter được phân phối bằng cơ chế này, nên biết widget đứng sau giúp đoán đúng ai rebuild khi nó đổi.

| API bạn gọi | Widget đứng sau | Ghi chú |
|---|---|---|
| `Theme.of(context)` | `_InheritedTheme` (private, kế thừa `InheritedTheme`) | Báo khi `ThemeData` khác; chi tiết theme ở [3.2.1 Material 3 and Cupertino Styling](../styling/material_cupertino_styling.md) |
| `MediaQuery.of` / `sizeOf` / `paddingOf`… | `MediaQuery` (`InheritedModel`) | Ưu tiên các hàm `xxxOf` theo aspect |
| `Localizations.of`, `AppLocalizations.of` | `_LocalizationsScope` | Báo khi bộ tài nguyên ngôn ngữ đổi; xem [3.2.3 Localization and Internationalization](../styling/localization_i18n.md) |
| `DefaultTextStyle.of`, `IconTheme.of` | `DefaultTextStyle`, `IconTheme` (`InheritedTheme`) | Kiểu chữ/icon mặc định cho nhánh con |
| `Directionality.of` | `Directionality` | LTR/RTL; dùng element đặc biệt, xem Deep Dive |
| `Form.of`, `ScaffoldMessenger.of` | `_FormScope`, `_ScaffoldMessengerScope` | Trả về `State` để gọi hành động |
| `Navigator.of`, `Scaffold.of` | Không phải `InheritedWidget` | Đi ngược cây bằng `findAncestorStateOfType`, không đăng ký phụ thuộc |

`InheritedTheme` là lớp con của `InheritedWidget` thêm `InheritedTheme.capture`/`wrap`: chụp các theme ở một context để bọc vào nội dung hiển thị ở chỗ khác trong cây, nơi không còn nằm dưới các theme gốc.

### 9. Context đúng chỗ: initState, context phía trên scope, Builder

Mọi lỗi khi dùng `of(context)` quy về một câu hỏi: **`context` này nằm ở đâu trong cây, và lúc gọi nó có đang ở trạng thái được phép tra cứu không?**

- **Trong `initState`**: gọi `dependOn...` sẽ assert "dependOnInheritedWidgetOfExactType<X>() or dependOnInheritedElement() was called before X.initState() completed", vì `initState` chỉ chạy một lần nên giá trị đọc ở đó không bao giờ được cập nhật. Đọc trong `build` hoặc `didChangeDependencies` (Sai lầm thường gặp số 1).
- **Trong `dispose`**: cây không còn ổn định; cần gì từ tổ tiên thì lưu tham chiếu từ `didChangeDependencies`.
- **`context` nằm phía trên scope**: `context` của một `build` là vị trí của **widget đang build**, không phải của những widget nó trả về. `build` vừa tạo scope vừa gọi `of(context)` thì không tìm thấy.
- **Sau `await`**: widget có thể đã rời cây; kiểm tra `context.mounted` (học ở [3.1.1 Stateless and Stateful Widgets](stateless_stateful.md)).

#### Ví dụ: màn hình checkout tự tạo scope rồi đọc ngay

**Bài toán**: màn hình checkout tạo `CheckoutScope` cho các bước con, và trong cùng `build` muốn hiện tổng tiền từ scope đó ở `AppBar`.

**Luồng chạy**:

1. `CheckoutPage.build` trả về `CheckoutScope(child: Scaffold(...))`.
2. Bản sai gọi `CheckoutScope.of(context)` với `context` của `CheckoutPage`, vị trí nằm phía trên `CheckoutScope`: assert lỗi "Không tìm thấy CheckoutScope".
3. Bản đúng tạo một vị trí mới **bên dưới** scope bằng `Builder` (hoặc tách phần đó thành một widget riêng); `context` của `Builder` nhìn thấy scope.

```dart
// lib/checkout/checkout_page.dart
import 'package:material_ui/material_ui.dart';

class CheckoutPage extends StatelessWidget {
  const CheckoutPage({super.key, required this.order});

  final Order order;

  @override
  Widget build(BuildContext context) {
    return CheckoutScope(
      order: order, // (1)
      child: Builder(
        // (3) innerContext là vị trí của Builder, nằm dưới CheckoutScope.
        builder: (innerContext) => Scaffold(
          appBar: AppBar(title: Text('Tổng: ${CheckoutScope.of(innerContext).totalLabel}')),
          body: const CheckoutSteps(),
        ),
      ),
    );
    // (2) Bản sai: AppBar(title: Text(CheckoutScope.of(context).totalLabel)),
    // context ở đây là vị trí của CheckoutPage, phía trên CheckoutScope.
  }
}
```

**Kết quả**: bản đúng hiện tổng tiền trên `AppBar`; bản sai dừng ở assert ngay lần build đầu (debug) hoặc ném lỗi null check (release).

## Deep Dive: InheritedElement bên trong framework

Phần này đọc trực tiếp `packages/flutter/lib/src/widgets/framework.dart` (Flutter 3.50; các đoạn được nêu không đổi so với 3.44).

**Map tra cứu dùng chung cấu trúc.** Trường thật trên `Element` là `PersistentHashMap<Type, InheritedElement>? _inheritedElements`. `Element._updateInheritance()` (gọi khi `mount` và `activate`) chỉ gán lại đúng object map của cha; `InheritedElement` override thành `incomingWidgets.put(widget.runtimeType, this)`. `PersistentHashMap` là cấu trúc bất biến chia sẻ phần lớn nút với bản cũ, nên mỗi lần `put` chỉ tạo vài nút mới. Trước Flutter 3.7, mỗi `InheritedElement` sao chép toàn bộ `HashMap` của cha, chi phí tăng theo bậc hai khi có nhiều `InheritedWidget` lồng nhau (PR #107068 ghi nhận bộ nhớ cho cây có 150 `InheritedWidget` giảm từ khoảng 970 KB xuống khoảng 70 KB).

**Hai phía của một phụ thuộc.** `dependOnInheritedElement(ancestor, aspect:)` làm hai việc: thêm `ancestor` vào `Set<InheritedElement>? _dependencies` của element đang gọi, và gọi `ancestor.updateDependencies(this, aspect)`. Mặc định `updateDependencies` gọi `setDependencies(dependent, null)`, tức ghi vào `Map<Element, Object?> _dependents`. Giá trị trong map là chỗ `InheritedModelElement` cất `Set<T>` aspect; `InheritedElement` thường để `null`.

**Ba điểm mở rộng.** Chuỗi ở phần 4 có ba chỗ cho lớp con override: `updateDependencies` (ghi gì cho dependent), `notifyDependent` (có báo dependent này không), và thời điểm gọi `notifyClients`. `InheritedModelElement` override hai chỗ đầu (phần 7); `_InheritedNotifierElement` override `build` để gọi `notifyClients` khi notifier đã phát tín hiệu (phần 6). `notifyClients` chỉ được gọi trong build phase (source assert điều này), nên dependent bị đánh dấu dirty ngay trong `buildScope` đang chạy và được build trong cùng vòng.

**State.didChangeDependencies chạy muộn có chủ đích.** `StatefulElement.didChangeDependencies()` chỉ bật cờ `_didChangeDependencies`; `performRebuild` thấy cờ mới gọi `state.didChangeDependencies()` ngay trước `build`. Source giải thích: dependent có thể đã rời cây trong cùng frame, khi đó không cần gọi cho một `State` sẽ không build nữa.

**Phụ thuộc chỉ thêm, không tự gỡ.** Không có bước nào xoá một phụ thuộc khi `build` lần sau không còn gọi `of()`. Phụ thuộc chỉ bị gỡ khi element bị `deactivate` (`_ensureDeactivated` gọi `removeDependent` trên từng `InheritedElement`), và tập `_dependencies` được làm sạch khi element được `activate` lại. Tài liệu API nói rõ: dependent sẽ build lại theo `InheritedWidget` "cho tới lần kế tiếp widget đó hoặc một tổ tiên của nó bị di chuyển". Hệ quả thực tế: một widget gọi `Theme.of(context)` trong một nhánh `if` dù chỉ một lần thì từ đó vẫn build lại mỗi khi theme đổi.

**Directionality đánh đổi theo hướng ngược lại.** Hầu như mọi `Text` phụ thuộc `Directionality`, nhưng giá trị này gần như không đổi. Từ Flutter 3.3 (PR #102336), `Directionality` dùng `_UbiquitousInheritedElement`: không ghi gì vào `_dependents`, và khi cần báo thì duyệt toàn bộ cây con để tìm element có `doesDependOnInheritedElement(this)`. Build nhanh hơn, cập nhật chậm hơn nhưng hiếm khi xảy ra: `_dependents` không miễn phí, và framework chọn cấu trúc theo tần suất đọc/ghi thực tế.

## Ví dụ thực tế

### Ví dụ: scope đăng nhập cho toàn app

**Bài toán**: cả app cần biết người dùng đã đăng nhập chưa, và nhiều nơi cần **gọi hành động** đăng nhập/đăng xuất. Chỉ widget hiển thị trạng thái mới được build lại khi trạng thái đổi.

Thiết kế: trạng thái là `sealed class AuthState` immutable (xem [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md)); `AuthController extends ValueNotifier<AuthState>` sở hữu logic; `AuthScope extends InheritedNotifier<AuthController>` phân phối, với `stateOf` **đăng ký phụ thuộc** để vẽ UI và `controllerOf` **không đăng ký** để gọi hành động.

**Luồng chạy**:

1. `_AppState` tạo `AuthController` và đặt `AuthScope` bao ngoài `MaterialApp`.
2. `AuthGate` gọi `AuthScope.stateOf(context)` trong `build`, trở thành dependent.
3. Người dùng bấm "Đăng nhập": `SignInButton` lấy controller bằng `controllerOf` (không phụ thuộc) và gọi `signIn`.
4. `signIn` hoàn tất, gán `value = SignedIn(...)`; `ValueNotifier` gọi listener.
5. `AuthScope` element đánh dấu chính nó dirty; frame sau `notifyClients`.
6. `AuthGate` build lại, `switch` trên `AuthState` trả về `HomePage`.

```mermaid
flowchart LR
    A["(1) _AppState tạo AuthController"] --> B["AuthScope bọc MaterialApp"]
    B --> C["(2) AuthGate gọi stateOf, là dependent"]
    B --> D["(3) SignInButton gọi controllerOf, không phụ thuộc"]
    D --> E["(4) signIn xong, value = SignedIn"]
    E --> F["(5) AuthScope notifyClients"]
    F --> C
    C --> G["(6) AuthGate build lại, hiện HomePage"]
```

```dart
// lib/auth/auth_state.dart
sealed class AuthState {
  const AuthState();
}

final class SignedOut extends AuthState {
  const SignedOut();
}

final class SignedIn extends AuthState {
  const SignedIn({required this.userId, required this.displayName});

  final String userId;
  final String displayName;
}

// lib/auth/auth_controller.dart
import 'package:flutter/foundation.dart'; // ValueNotifier; các file widget bên dưới import material_ui

class AuthController extends ValueNotifier<AuthState> {
  AuthController(this._api) : super(const SignedOut());

  final AuthApi _api;

  Future<void> signIn(String email, String password) async {
    final user = await _api.signIn(email: email, password: password);
    value = SignedIn(userId: user.id, displayName: user.name); // (4)
  }

  Future<void> signOut() async {
    await _api.signOut();
    value = const SignedOut();
  }
}

// lib/auth/auth_scope.dart
class AuthScope extends InheritedNotifier<AuthController> {
  const AuthScope({super.key, required AuthController controller, required super.child})
      : super(notifier: controller);

  // (2) Dùng trong build: đăng ký phụ thuộc, build lại khi trạng thái đổi.
  static AuthState stateOf(BuildContext context) {
    final scope = context.dependOnInheritedWidgetOfExactType<AuthScope>();
    assert(scope != null, 'Thiếu AuthScope. Hãy bọc AuthScope ngoài MaterialApp.');
    return scope!.notifier!.value;
  }

  // (3) Dùng trong callback: không đăng ký phụ thuộc.
  static AuthController controllerOf(BuildContext context) {
    final scope = context.getInheritedWidgetOfExactType<AuthScope>();
    assert(scope != null, 'Thiếu AuthScope. Hãy bọc AuthScope ngoài MaterialApp.');
    return scope!.notifier!;
  }
}

// lib/main.dart
void main() => runApp(App(authApi: HttpAuthApi()));

class App extends StatefulWidget {
  const App({super.key, required this.authApi});

  final AuthApi authApi;

  @override
  State<App> createState() => _AppState();
}

class _AppState extends State<App> {
  late final AuthController _auth = AuthController(widget.authApi); // (1)

  @override
  void dispose() {
    _auth.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    // (1) Bọc ngoài MaterialApp để route nào cũng thấy AuthScope.
    return AuthScope(
      controller: _auth,
      child: const MaterialApp(home: AuthGate()),
    );
  }
}

// lib/auth/auth_gate.dart
class AuthGate extends StatelessWidget {
  const AuthGate({super.key});

  @override
  Widget build(BuildContext context) {
    // (2) (6)
    return switch (AuthScope.stateOf(context)) {
      SignedIn(:final displayName) => HomePage(greeting: 'Xin chào, $displayName'),
      SignedOut() => const SignInPage(),
    };
  }
}

// lib/auth/sign_in_button.dart
class SignInButton extends StatelessWidget {
  const SignInButton({super.key, required this.email, required this.password});

  final TextEditingController email;
  final TextEditingController password;

  @override
  Widget build(BuildContext context) {
    return FilledButton(
      onPressed: () async {
        final auth = AuthScope.controllerOf(context); // (3) lấy trước await
        try {
          await auth.signIn(email.text, password.text);
        } on AuthException catch (e) {
          if (!context.mounted) return; // widget có thể đã rời cây sau await
          ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text(e.message)));
        }
      },
      child: const Text('Đăng nhập'),
    );
  }
}
```

**Kết quả**: đăng nhập thành công thì `AuthGate` chuyển sang `HomePage` ngay frame kế tiếp; `SignInButton` không build lại vì không phải dependent. Đăng xuất từ bất kỳ màn hình nào (`AuthScope.controllerOf(context).signOut()`) đưa app về `SignInPage`. Ở app thật, việc chuyển màn hình theo trạng thái đăng nhập thường giao cho redirect của router (8.1.1 GoRouter and Navigator 2.0, chưa có bài); scope vẫn giữ vai trò như trên.

Cặp `stateOf`/`controllerOf` chính là ý tưởng của `context.watch<T>()`/`context.read<T>()` trong Provider: `watch` đăng ký phụ thuộc, `read` thì không. Hiểu điểm này thì Provider ở 4.2.1 Provider (chưa có bài) chỉ còn là cú pháp gọn hơn.

### Ví dụ: inject repository không bao giờ đổi

App cần đưa `OrderRepository`, `AnalyticsService` xuống các màn hình mà không dùng biến global (để test có thể thay bằng bản giả). Một `InheritedWidget` giữ các object này với `updateShouldNotify` trả về `false`, đọc bằng `getInheritedWidgetOfExactType` vì không cần build lại. Trong widget test (11.1.2 Widget Testing, chưa có bài), chỉ cần bọc widget cần test trong scope chứa bản giả.

### Ví dụ: scope theo luồng nhiều màn hình

Luồng checkout gồm ba màn hình (địa chỉ, thanh toán, xác nhận) dùng chung một giỏ hàng tạm. Đặt scope ở `CheckoutPage` đầu tiên rồi `Navigator.push` màn hình thứ hai thì màn hình thứ hai **không** thấy scope: các route nằm cạnh nhau dưới `Navigator`, không lồng nhau. Hai cách đúng: đặt scope phía trên `Navigator` của luồng (một `Navigator` lồng chỉ cho checkout), hoặc bọc scope quanh widget của route mới khi push (`MaterialPageRoute(builder: (_) => CheckoutScope(order: order, child: const PaymentPage()))`).

## So sánh với các cách tiếp cận khác

| Cách | Ai rebuild khi giá trị đổi | Phù hợp |
|---|---|---|
| Truyền qua constructor | Cả chuỗi từ widget giữ state trở xuống (trừ nhánh `const`) | Dữ liệu chỉ đi 1–2 tầng |
| `InheritedWidget` + `setState` tổ tiên | Chỉ dependent (nếu `child` được giữ nguyên instance) | Dữ liệu môi trường đổi không thường xuyên |
| `InheritedNotifier` | Chỉ dependent; tổ tiên không build lại | Dữ liệu nằm trong một `Listenable` |
| `InheritedModel` | Chỉ dependent có aspect bị đổi | Object lớn, nhiều phần đổi độc lập |
| Provider (4.2.1, chưa có bài) | Như `InheritedWidget`, thêm `select` theo phần | Phần lớn app; bọc `InheritedWidget` sẵn, quản lý `dispose` |
| Riverpod (4.2.2, chưa có bài) | Widget đang `watch` provider đó | State không phụ thuộc vị trí trong cây |

Provider (package `provider` 6.x) xây trực tiếp trên cơ chế này: `InheritedProvider` build ra một `InheritedWidget` private (`_InheritedProviderScope`) với `InheritedElement` tự viết; element đó giữ object, gọi `dispose` khi bị gỡ, và override `updateDependencies`/`notifyDependent` để `select` chỉ báo dependent có phần được chọn đổi, cùng ý tưởng với aspect của `InheritedModel`. Riverpod (`flutter_riverpod` 3.x) chỉ dùng `InheritedWidget` để đưa `ProviderContainer` xuống cây (`ProviderScope` → `UncontrolledProviderScope` → một `InheritedWidget` private); widget `Consumer`/`ConsumerWidget` tự `listen` provider trên container và gọi `markNeedsBuild` khi giá trị đổi, nên việc báo thay đổi không đi qua `notifyClients` và state của Riverpod không gắn vào vị trí trong cây.

**So với `CompositionLocal` của Jetpack Compose** (Android 9.4.2 [Custom Theme (Dimens, Factories, Data)](../../../../knowledge/android/docs/jetpack_compose_ui/theming/custom_theme.md)):

- Giống nhau: truyền giá trị ngầm theo nhánh cây, provider gần nhất thắng, và là cơ chế đứng sau theme (`MaterialTheme.colorScheme` ↔ `Theme.of(context).colorScheme`).
- `compositionLocalOf` gần với `dependOnInheritedWidgetOfExactType`: chỉ nơi đọc `.current` bị recompose. `staticCompositionLocalOf` không theo dõi nơi đọc mà recompose toàn bộ nội dung bên trong provider; Flutter không có biến thể tương đương.
- Khác nhau: Compose định danh bằng một **object key** có giá trị mặc định và so sánh bằng policy của `State`; Flutter định danh bằng **kiểu** của widget, không có mặc định (thiếu scope là `null` hoặc assert), và giao việc so sánh cho `updateShouldNotify` do bạn viết.

## Khi nào nên và không nên dùng

**Nên dùng** `InheritedWidget` (hoặc biến thể) khi:

- Dữ liệu mang tính **môi trường** cho cả một nhánh: theme riêng, cấu hình tenant/brand, đơn vị tiền, người dùng hiện tại, quyền truy cập.
- Nhiều widget ở **nhiều tầng khác nhau** cần đọc, và tầng giữa không quan tâm.
- Cần **ghi đè cho một nhánh** (xem trước giao diện, một khu vực dùng theme tối).
- Bạn viết package/widget có thể tái sử dụng và không muốn ép người dùng chọn thư viện state management.

**Không nên dùng** khi:

- Dữ liệu chỉ đi qua 1–2 tầng: tham số constructor rõ ràng hơn và dễ đọc khi review.
- Dữ liệu đổi **liên tục** (vị trí cuộn, tiến trình animation từng frame) và có nhiều dependent: dùng `ValueListenableBuilder`/`AnimatedBuilder` đặt sát chỗ cần vẽ, hoặc cơ chế animation ở 9.1.x (chưa có bài).
- State nghiệp vụ phức tạp (nhiều nguồn, phụ thuộc lẫn nhau, cần cache): dùng giải pháp ở Session 04, vốn đóng gói sẵn những việc tự viết `InheritedWidget` phải làm tay.
- Cần đọc giá trị **bên ngoài cây widget** (repository, isolate): `InheritedWidget` chỉ tra được qua `BuildContext`.

## Sai lầm thường gặp

**1. Gọi `of(context)` trong `initState`.** Assert "was called before initState() completed". Chuyển sang `build`, hoặc sang `didChangeDependencies` nếu cần chạy một việc tốn kém (ví dụ tải dữ liệu theo locale) mỗi khi giá trị đổi:

```dart
@override
void didChangeDependencies() {
  super.didChangeDependencies();
  final locale = Localizations.localeOf(context);
  if (locale != _loadedLocale) {
    _loadedLocale = locale;
    _loadCategories(locale); // chỉ chạy lại khi locale thật sự đổi
  }
}
```

**2. `context` nằm phía trên scope.** Assert "không tìm thấy" dù scope nằm ngay trong code của `build`; cũng là nguyên nhân của lỗi `Scaffold.of() called with a context that does not contain a Scaffold`. Sửa bằng `Builder` hoặc tách widget con (phần 9).

**3. Đặt scope trong một route rồi đọc ở route được push sau.** Route mới nằm cạnh, không nằm dưới route cũ; xem ví dụ "scope theo luồng nhiều màn hình" ở trên.

**4. Sửa object mutable tại chỗ rồi `setState`.**

```dart
// Sai: _cart là cùng một object, widget cũ và mới cùng trỏ vào nó.
setState(() => _cart.items.add(item));
// updateShouldNotify: cart != oldWidget.cart  → false, không dependent nào được báo.
```

Giỏ hàng trên header không cập nhật dù dữ liệu đã đổi. Sửa: tạo object mới (`_cart = _cart.copyWith(items: [..._cart.items, item])`), hoặc chuyển sang `InheritedNotifier` để notifier tự phát tín hiệu.

**5. `updateShouldNotify` luôn đúng vì dữ liệu là object mới mỗi lần build.** Ví dụ `CurrencyScope(config: CurrencyConfig(currency: _currency), ...)` với `CurrencyConfig` không override `==`: mọi lần tổ tiên build đều làm mọi dependent build lại. Override `==`/`hashCode`, dùng record, hoặc so sánh từng field.

**6. Đọc `MediaQuery.of(context).size` thay cho `MediaQuery.sizeOf(context)`.** Widget build lại theo mọi thay đổi của `MediaQueryData` (phần 7). Thay bằng các hàm `xxxOf` theo aspect.

**7. Tạo object có vòng đời (controller, notifier) ngay trong `build` rồi đưa vào scope.** Mỗi lần build tạo notifier mới, `InheritedNotifier` thấy `notifier` khác và báo hết dependent, còn notifier cũ không được `dispose`. Tạo trong `State` (field hoặc `initState`) và `dispose` trong `dispose`, như `_AppState` ở phần Ví dụ thực tế.

## Lịch sử phát triển

- **Trước Flutter 1.0**: `InheritedWidget` có từ những phiên bản đầu của framework, với API tra cứu `context.inheritFromWidgetOfExactType(Type)` nhận `Type` làm tham số và trả về `InheritedWidget` cần ép kiểu.
- **2018**: thêm `InheritedModel` (PR #19739, 9/2018) để báo theo aspect, và `InheritedNotifier` (PR #23393, 10/2018) để nối `Listenable` vào cơ chế notify, hai nhu cầu lặp lại nhiều và tự cài đặt dễ sai.
- **Cuối 2019** (PR #44189): API chuyển sang generic `dependOnInheritedWidgetOfExactType<T>()`, `dependOnInheritedElement`, `getElementForInheritedWidgetOfExactType<T>()`. Generic cho kiểu trả về đúng mà không cần ép kiểu, và tên mới nói rõ việc **tạo phụ thuộc**, điều mà tên cũ "inheritFrom" che mất. Các API `inheritFrom...` bị deprecate, rồi bị xoá ở **Flutter 2.0** (3/2021, PR #69620, kèm `dart fix` để tự chuyển code).
- **Flutter 3.3** (8/2022): `Directionality` bỏ theo dõi dependent (PR #102336) để tăng tốc build, vì gần như mọi `Text` phụ thuộc nó mà nó hiếm khi đổi.
- **Flutter 3.7** (1/2023): map `_inheritedElements` chuyển sang `PersistentHashMap` (PR #107068), loại bỏ chi phí sao chép map theo bậc hai.
- **Flutter 3.10** (5/2023): `MediaQuery` trở thành `InheritedModel` với các hàm `sizeOf`, `paddingOf`, `viewInsetsOf`… (PR #114459), và `BuildContext` có thêm `getInheritedWidgetOfExactType` (PR #121276). Cả hai cùng hướng tới một mục tiêu: giảm rebuild bằng cách để widget nói chính xác nó phụ thuộc vào cái gì, hoặc không phụ thuộc.

## Kết nối hệ thống

**Tiên quyết:**

- [3.1.1 Stateless and Stateful Widgets](stateless_stateful.md): `BuildContext` là `Element`, `setState` và dirty list, lifecycle `State` (`initState`, `didChangeDependencies`, `dispose`), `mounted`.

**Liên quan:**

- [3.1.3 Responsive and Adaptive Layout](responsive_adaptive_layout.md): dùng `MediaQuery.sizeOf`, `LayoutBuilder` cho bố cục theo kích thước.
- [3.2.1 Material 3 and Cupertino Styling](../styling/material_cupertino_styling.md): `Theme`, `ThemeData`, `ThemeExtension`, ghi đè theme cục bộ.
- [3.2.3 Localization and Internationalization](../styling/localization_i18n.md): `Localizations` và `AppLocalizations.of(context)`.
- [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md): `==`/`hashCode` và immutability, quyết định `updateShouldNotify` đúng hay sai.
- Android 9.4.2 [Custom Theme (Dimens, Factories, Data)](../../../../knowledge/android/docs/jetpack_compose_ui/theming/custom_theme.md): `CompositionLocal` trong Compose.

**Học tiếp:**

- 4.1.1 ChangeNotifier and ValueNotifier (chưa có bài): `Listenable` dùng với `InheritedNotifier`.
- 4.2.1 Provider (chưa có bài) và 4.2.2 Riverpod (chưa có bài): giải pháp state management xây trên (hoặc đi qua) cơ chế này.
- 10.1.1 Three Trees (chưa có bài): cây Element, `mount`/`activate`/`deactivate`, nơi `_inheritedElements` được dựng.
- 10.2.2 Build Cost Optimization and Const (chưa có bài): đo và giảm rebuild.

## Developer Curiosity Checklist

- Vì sao tra cứu `Theme.of(context)` không phải đi ngược lên từng tầng cây, còn `Navigator.of(context)` thì có?
- `updateShouldNotify` được gọi trên widget cũ hay mới, và nếu nó trả về `false` thì chuyện gì không xảy ra?
- Trong luồng notify, vì sao `ProductCard` không build lại dù `CurrencyScope` (cha của nó) vừa build lại?
- Viết `InheritedNotifier` mà tạo `ValueNotifier` mới trong `build` thì hậu quả là gì?

## Tham khảo

- [InheritedWidget class](https://api.flutter.dev/flutter/widgets/InheritedWidget-class.html): quy ước `of`/`maybeOf`, ví dụ `FrogColor`, lỗi context phía trên scope.
- [BuildContext.dependOnInheritedWidgetOfExactType](https://api.flutter.dev/flutter/widgets/BuildContext/dependOnInheritedWidgetOfExactType.html), [BuildContext.getInheritedWidgetOfExactType](https://api.flutter.dev/flutter/widgets/BuildContext/getInheritedWidgetOfExactType.html).
- [InheritedNotifier class](https://api.flutter.dev/flutter/widgets/InheritedNotifier-class.html), [InheritedModel class](https://api.flutter.dev/flutter/widgets/InheritedModel-class.html), [MediaQuery.sizeOf](https://api.flutter.dev/flutter/widgets/MediaQuery/sizeOf.html).
- Source framework (Flutter 3.50): [framework.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/lib/src/widgets/framework.dart) (`Element._updateInheritance`, `dependOnInheritedElement`, `ProxyElement.update`, `InheritedElement.updated`/`notifyClients`, `StatefulElement.performRebuild`), [inherited_model.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/lib/src/widgets/inherited_model.dart), [inherited_notifier.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/lib/src/widgets/inherited_notifier.dart), [media_query.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/lib/src/widgets/media_query.dart), [basic.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/lib/src/widgets/basic.dart) (`_UbiquitousInheritedElement`).
- Sample chính thức trong `examples/api`: [inherited_model.0.dart](https://github.com/flutter/flutter/blob/master/examples/api/lib/widgets/inherited_model/inherited_model.0.dart), [inherited_notifier.0.dart](https://github.com/flutter/flutter/blob/master/examples/api/lib/widgets/inherited_notifier/inherited_notifier.0.dart).
- [Simple app state management](https://docs.flutter.dev/data-and-backend/state-mgmt/simple): vị trí của `InheritedWidget`, `InheritedNotifier`, `InheritedModel` so với `provider`.
- [Flutter 3.10.0 release notes](https://docs.flutter.dev/release/release-notes/release-notes-3.10.0): "MediaQuery as InheritedModel" (#114459), "Add getInheritedWidgetOfExactType to BuildContext" (#121276).
- Pull request: [#107068](https://github.com/flutter/flutter/pull/107068) (PersistentHashMap), [#102336](https://github.com/flutter/flutter/pull/102336) (Directionality), [#44189](https://github.com/flutter/flutter/pull/44189) (đổi sang dependOn generic), [#69620](https://github.com/flutter/flutter/pull/69620) (xoá API inheritFrom).
- [Locally scoped data with CompositionLocal](https://developer.android.com/develop/ui/compose/compositionlocal): đối chiếu với Compose.
