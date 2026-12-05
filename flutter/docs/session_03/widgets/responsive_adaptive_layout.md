---
id: flutter.widgets.responsive_adaptive_layout
title: Responsive and Adaptive Layout
summary: Layout trong Flutter là một lượt đi qua cây render, trong đó constraints đi xuống, kích thước đi lên và cha đặt vị trí cho con. Responsive layout là điều chỉnh kích thước và cách xếp phần tử theo constraints được cấp; adaptive layout là chọn cấu trúc UI và cách tương tác hợp với không gian cửa sổ, thiết bị nhập và platform.
status: published
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 34 phút
tags: [flutter, session-03, layout, constraints, flex, responsive, adaptive, mediaquery, layoutbuilder, master-detail]
prerequisites: [flutter.widgets.stateless_stateful, flutter.widgets.inherited_widget]
related: [flutter.styling.material_cupertino, flutter.dart.control_flow_patterns, flutter.styling.localization_i18n]
learning_outcomes:
  - Giải thích được quy tắc "constraints go down, sizes go up, parent sets position" và dự đoán được kích thước của một widget từ loại BoxConstraints (tight, loose, unbounded) mà nó nhận.
  - Áp dụng được các widget layout cốt lõi (Padding, Align, SizedBox, ConstrainedBox, Container, Row/Column với Expanded/Flexible, Stack, Wrap, AspectRatio, FittedBox) để dựng bố cục đúng ý định.
  - Debug được các lỗi layout thường gặp như RenderFlex overflowed, viewport nhận chiều cao không giới hạn, Expanded đặt sai chỗ và TextField trong Row.
  - Phân biệt được responsive và adaptive, và biết khi nào dùng MediaQuery.sizeOf (quyết định cấp cửa sổ) hay LayoutBuilder (quyết định cấp component) với breakpoint theo window size class của Material.
  - Thiết kế được màn hình chuyển từ danh sách sang master-detail khi cửa sổ rộng, có xử lý SafeArea, text scaling, input chuột và bàn phím, foldable.
knowledge_gap: >
  Không hiểu constraints khiến developer đặt width: 100 rồi ngạc nhiên khi widget phủ cả màn hình, rải SizedBox và shrinkWrap khắp nơi để "chữa" lỗi overflow,
  và để chữ tràn khỏi màn hình mà bản release không báo gì khi người dùng phóng cỡ chữ. Không phân biệt responsive và adaptive dẫn tới logic "isTablet" theo loại thiết bị,
  vỡ giao diện khi chia đôi màn hình hoặc mở foldable, khoá dọc màn hình làm app bị letterbox trên tablet, và màn master-detail mất mục đang chọn khi xoay máy.
---

# Responsive and Adaptive Layout

## Vấn đề cần giải quyết

Cùng một codebase Flutter chạy trên điện thoại rộng 360 logical pixel, tablet 1280, foldable lúc gập lúc mở, cửa sổ desktop bị kéo giãn liên tục và trình duyệt; người dùng còn phóng cỡ chữ lên 200%, xoay máy, chia đôi màn hình. Giao diện phải đúng trong mọi trường hợp mà không viết lại màn hình cho từng thiết bị.

Muốn vậy, trước hết phải hiểu Flutter **quyết định kích thước và vị trí** của widget thế nào. Developer đến từ XML hay Compose thường gặp những tình huống "vô lý" ngay tuần đầu:

```dart
// Mong muốn: một dòng hoạt động gồm ảnh, tên hoạt động và ô chọn.
Row(
  children: [
    Image.network(activity.imageUrl, width: 80, height: 80),
    Text(activity.name), // tên dài -> sọc vàng đen bên phải
    Checkbox(value: selected, onChanged: onChanged),
  ],
)
```

Trên máy dev tên ngắn nên mọi thứ ổn. Với tên dài, debug build hiện dải sọc vàng đen và log `A RenderFlex overflowed by 42 pixels on the right.`; bản release không sọc, không log, ô chọn **bị đẩy ra ngoài mép màn hình** mà không ai biết. Tương tự, `Container(width: 100)` đặt thẳng dưới gốc app vẫn phủ kín màn hình, còn `ListView` trong `Column` làm app báo `Vertical viewport was given unbounded height.`

Tầng thứ hai là **thích ứng**: trên tablet, một cột danh sách rộng 1280 pixel trống trải và khó đọc. App cần biết khi nào hiện hai pane, khi nào chuyển thanh điều hướng sang bên cạnh, dựa trên **không gian cửa sổ** chứ không phải "đây là tablet".

## Sau khi học xong

- Giải thích được quy tắc "constraints go down, sizes go up, parent sets position" và dự đoán được kích thước của một widget từ loại BoxConstraints (tight, loose, unbounded) mà nó nhận.
- Áp dụng được các widget layout cốt lõi (Padding, Align, SizedBox, ConstrainedBox, Container, Row/Column với Expanded/Flexible, Stack, Wrap, AspectRatio, FittedBox) để dựng bố cục đúng ý định.
- Debug được các lỗi layout thường gặp như RenderFlex overflowed, viewport nhận chiều cao không giới hạn, Expanded đặt sai chỗ và TextField trong Row.
- Phân biệt được responsive và adaptive, và biết khi nào dùng MediaQuery.sizeOf (quyết định cấp cửa sổ) hay LayoutBuilder (quyết định cấp component) với breakpoint theo window size class của Material.
- Thiết kế được màn hình chuyển từ danh sách sang master-detail khi cửa sổ rộng, có xử lý SafeArea, text scaling, input chuột và bàn phím, foldable.

## Responsive and Adaptive Layout là gì?

**Layout** trong Flutter là một lượt đi qua cây render, trong đó mỗi node nhận **constraints** (giới hạn kích thước) từ cha, tự chọn kích thước trong giới hạn đó và báo lên, còn **cha đặt vị trí** cho con. Trên nền đó, **responsive layout** là điều chỉnh kích thước và cách xếp phần tử theo constraints được cấp, còn **adaptive layout** là chọn cấu trúc UI và cách tương tác hợp với không gian cửa sổ, thiết bị nhập và platform.

**Mental model: cha giao khung, con chọn cỡ, cha đặt chỗ**, docs Flutter gọi là quy tắc "Constraints go down. Sizes go up. Parent sets position." Cha nói "con được rộng từ 0 đến 358, cao tuỳ ý"; con trả lời "con rộng 120, cao 40", bắt buộc nằm trong khung; vị trí của con do cha quyết. Responsive là con chọn cỡ và cách xếp tuỳ theo khung; adaptive là khi khung đủ lớn thì dựng hẳn một bố cục khác.

## Cách hoạt động

### 1. Quy tắc nền: constraints xuống, kích thước lên, cha đặt vị trí

Widget chỉ là cấu hình (xem [3.1.1 Stateless and Stateful Widgets](stateless_stateful.md)); việc đo và đặt do **RenderObject** làm, phần lớn là `RenderBox`. Trong phase layout của mỗi frame, mỗi `RenderBox`:

1. Nhận constraints từ cha.
2. Với từng con: tính constraints cho con, gọi con layout, nhận lại kích thước của con.
3. Chọn kích thước của chính mình, **trong** constraints đã nhận.
4. Đặt vị trí từng con (offset so với góc trên trái của mình).

Hệ quả: widget **không có kích thước tuỳ ý** (`width: 100` chỉ là mong muốn; khung chặt 390×844 thì con buộc 390×844), **không biết vị trí** của mình, và kích thước của nó phụ thuộc cả cây chứ không nhìn riêng một widget mà biết được. Mỗi con thường chỉ được layout **một lần** mỗi frame (one pass), nên lồng `Row`, `Column` sâu không chậm theo cấp số nhân như View system, nơi `RelativeLayout` hay `LinearLayout` có weight đo con hai lần. Compose dùng cùng mô hình (xem [Layout and View](../../../../knowledge/android/docs/jetpack_compose_ui/layout_and_view.md) bên Android).

#### Ví dụ: ô 100×100 trên màn hình chào lại phủ cả màn hình

**Bài toán:** muốn một ô vuông 100×100 ở giữa màn hình chào. `Container(width: 100, height: 100)` làm widget gốc thì phủ kín cửa sổ; bọc trong `Center` thì đúng 100×100.

**Luồng chạy:**

1. `RenderView` ở gốc giao cho widget gốc constraints **chặt** bằng kích thước cửa sổ, ví dụ 390×844.
2. Nếu `Container` là con trực tiếp, yêu cầu 100×100 của nó không nới được khung chặt của cha, nên `Container` thành 390×844.
3. Có `Center` ở giữa thì `Center` nhận khung chặt và chọn 390×844 cho mình.
4. `Center` giao cho con constraints **lỏng**: rộng 0–390, cao 0–844.
5. `Container` chọn 100×100, nằm trong khung lỏng, và báo lên.
6. `Center` đặt con ở offset (145, 372), tức chính giữa.

```mermaid
sequenceDiagram
    participant V as RenderView
    participant C as Center
    participant B as Container
    V->>C: (1) constraints chặt 390x844
    Note over B: (2) nếu không có Center, Container buộc thành 390x844
    Note over C: (3) Center chọn 390x844
    C->>B: (4) constraints lỏng 0-390 x 0-844
    B-->>C: (5) kích thước 100x100
    Note over C: (6) đặt con ở offset 145, 372
```

**Code:**

```dart
// main.dart
import 'package:flutter/widgets.dart';

void main() {
  // (1) runApp gắn widget gốc vào RenderView với constraints chặt bằng cửa sổ.
  // (2) Nếu viết runApp(Container(width: 100, ...)) thì Container phủ cả màn hình.
  runApp(
    // (3) Center nhận khung chặt, tự chọn kích thước bằng cửa sổ
    // (4) và trao cho con khung lỏng.
    Center(
      child: Container(
        width: 100, // (5) mong muốn 100x100 nằm trong khung lỏng nên được chấp nhận
        height: 100,
        color: const Color(0xFFE53935),
      ),
    ), // (6) Center đặt con vào giữa
  );
}
```

**Kết quả:** có `Center`, ô đỏ 100×100 nằm giữa màn hình; bỏ `Center`, ô đỏ phủ toàn màn hình. Layout Explorer trong DevTools ([2.2.2 DevTools and Debugging](../../session_02/tooling/devtools_debugging.md)) hiện constraints mà `Container` nhận ở cả hai trường hợp.

### 2. BoxConstraints: tight, loose, unbounded

`BoxConstraints` là bốn số `minWidth`, `maxWidth`, `minHeight`, `maxHeight`, tính bằng **logical pixel** (tương tự `dp` của Android); con phải chọn `Size` thoả `min ≤ size ≤ max` trên mỗi trục. Ba dạng cần thuộc:

| Dạng | Điều kiện | Nơi thường gặp | Con chọn được gì |
|---|---|---|---|
| **Tight** (chặt) | `min == max` trên trục đó | Gốc app (`RenderView`), `SizedBox`, `SizedBox.expand`, con `Expanded` theo trục chính | Đúng một kích thước |
| **Loose** (lỏng) | `min == 0`, `max` hữu hạn | `Center`, `Align`, body của `Scaffold`, con không định vị của `Stack` | Từ 0 tới `max` |
| **Unbounded** (không giới hạn) | `max == double.infinity` | Trục cuộn của `ListView`, `SingleChildScrollView`; trục chính của `Row`/`Column` khi đo con không flex; `UnconstrainedBox` | Bất kỳ, nhưng phải hữu hạn |

Hai trục độc lập: `ListView` dọc giao cho item chiều rộng **chặt** và chiều cao **không giới hạn**. API hay gặp: `BoxConstraints.tight(size)`, `tightFor(width: ...)`, `loose(size)`, `expand()`, `isTight`, `hasBoundedWidth`, `biggest`, `constrain(size)`.

Constraints không giới hạn là nguồn của nhiều lỗi nhất, vì mỗi widget "to nhất có thể" xử lý `max = infinity` theo cách riêng: `Center`/`Align` chuyển sang co bằng con, `Container` không có con co về 0 (bên trong nó là `LimitedBox`), còn viewport như `ListView` theo trục cuộn không có phương án nào nên báo lỗi. Khung **chặt** vô hạn (`min = infinity`) thì luôn là lỗi, vì không kích thước hữu hạn nào thoả.

So với View system: `MeasureSpec.EXACTLY` ứng với tight, `AT_MOST` với loose, `UNSPECIFIED` với unbounded; Flutter có thêm `min` riêng nên diễn đạt được "rộng ít nhất 70, nhiều nhất 150".

Bốn widget chuyên "sửa khung":

- `ConstrainedBox` **chỉ thêm** ràng buộc (giao của khung cha và khung mình), không nới được khung chặt của cha; đó là lý do ví dụ trên bỏ qua `width: 100`.
- `LimitedBox` chỉ có tác dụng **khi khung cha không giới hạn**: cho widget "to nhất có thể" một kích thước mặc định trong `ListView` hay `Row`.
- `UnconstrainedBox` bỏ khung của cha cho con tự chọn; con to hơn chỗ thì báo overflow.
- `OverflowBox` giống `UnconstrainedBox` nhưng không báo overflow, dùng khi cố ý vẽ tràn.

### 3. Các widget layout cốt lõi

Bảng dưới tóm từng widget theo mental model: giao khung gì cho con, chọn cỡ gì cho mình.

| Widget | Khung giao cho con | Kích thước của chính nó |
|---|---|---|
| `Padding` | Khung cha trừ phần đệm | Con cộng phần đệm |
| `Align` / `Center` | Khung **lỏng** | To nhất có thể (nếu khung bị giới hạn); `widthFactor`/`heightFactor` để bằng bội số của con |
| `SizedBox` | Khung **chặt** theo `width`/`height` đã đặt (kẹp trong khung cha; chiều không đặt thì giữ khung cha) | Bằng `width`/`height`; `SizedBox.expand` lấy hết, `SizedBox.shrink` là 0 |
| `ConstrainedBox` | Giao của khung cha và `constraints` | Bằng con |
| `AspectRatio` | Khung chặt theo tỉ lệ, chọn chiều rộng lớn nhất có thể | Theo tỉ lệ |
| `FittedBox` (số lớn trên dashboard) | Không giới hạn (con tự chọn cỡ tự nhiên, phải hữu hạn), rồi **co giãn** con khi vẽ theo `BoxFit` | Cỡ của con, kẹp vào khung cha mà giữ tỉ lệ |
| `Row` / `Column` (`Flex`) | Xem mục 4 | Trục chính: hết chỗ (`MainAxisSize.max`) hoặc bằng tổng con (`min`) |
| `Stack` | Con không định vị: khung lỏng (`StackFit.loose`); con `Positioned`: chặt theo chiều có đủ hai cạnh hoặc có `width`/`height`, không giới hạn ở chiều còn lại | Bằng con không định vị lớn nhất (không có thì to nhất có thể) |
| `Wrap` (tag, chip lọc) | Trục chính tối đa bằng khung cha, trục phụ không giới hạn | Co theo các dòng (run): rộng bằng run dài nhất, cao bằng tổng các run |

`Container` là **widget hợp thành**: tuỳ tham số, bên trong nó là `Padding`, `ConstrainedBox`, `Align`, `DecoratedBox`…, nên hành vi thay đổi: không có con thì to nhất có thể; có con thì bằng con (cộng padding); có `alignment` thì to ra để căn con. Khi chỉ cần một việc, widget chuyên trách (`Padding`, `SizedBox`, `ColoredBox`) cho ý định rõ hơn.

**`Row` và `Column`** là hai hướng của `Flex`: **trục chính** (main axis) là hướng xếp con, **trục phụ** (cross axis) vuông góc với nó.

- `mainAxisAlignment` chia chỗ trống còn lại theo trục chính: `start`, `end`, `center`, `spaceBetween`, `spaceAround`, `spaceEvenly`.
- `crossAxisAlignment` căn con theo trục phụ: `start`, `center`, `end`, `stretch` (ép con bằng chiều trục phụ của Flex), `baseline` (cần `textBaseline`).
- `mainAxisSize`: `max` (mặc định) chiếm hết trục chính nếu khung giới hạn; `min` co lại bằng tổng con.
- `spacing` (từ Flutter 3.27) chèn khoảng cách cố định giữa các con, thay cho rải `SizedBox(width: 12)`.

**`Expanded`, `Flexible`, `Spacer`** là widget **ParentData**: không tự layout mà gắn `flex` và `fit` lên con để `Flex` cha đọc. `Expanded` chính là `Flexible(fit: FlexFit.tight)` (con buộc lấp đầy phần được chia); `Flexible` mặc định `FlexFit.loose` (con được nhỏ hơn); `Spacer` là `Expanded` bọc ô rỗng để đẩy các con ra hai phía. `Positioned` là ParentData của `Stack`. Widget ParentData phải là **con trực tiếp** của `Flex`/`Stack` tương ứng; ở giữa chỉ được có widget không tạo RenderObject (như một `StatelessWidget`).

#### Ví dụ: ảnh bìa bài viết không bị kéo giãn trên tablet

**Bài toán:** màn đọc tin có ảnh bìa 16:9, góc trên trái có nhãn "Video". Trên tablet, ảnh rộng hết màn sẽ cao gần nửa màn hình, nên cần giới hạn bề rộng 720 mà vẫn giữ tỉ lệ.

**Luồng chạy:**

1. `Align` (căn trên giữa) giao cho con khung lỏng rộng 0–W (W là bề rộng body).
2. `ConstrainedBox(maxWidth: 720)` lấy giao: rộng 0–min(W, 720).
3. `AspectRatio(16 / 9)` chọn chiều rộng lớn nhất được phép, cao bằng rộng chia 16/9, rồi giao cho `Stack` khung **chặt** đúng kích thước đó.
4. `Stack` giao cho `Image` (bọc `Positioned.fill`) khung chặt bằng chính nó. Nhãn `Positioned(top: 12, left: 12)` chỉ neo hai cạnh, không có `width`/`height`, nên nhận khung **không giới hạn** và tự chọn cỡ theo chữ.
5. Kích thước đi lên `Stack` → `AspectRatio` → `ConstrainedBox` → `Align`; `Align` đặt khối ảnh giữa theo chiều ngang.

```mermaid
flowchart TD
    A["(1) Align<br/>khung lỏng 0–W"] --> B["(2) ConstrainedBox<br/>rộng 0–min(W, 720)"]
    B --> C["(3) AspectRatio 16/9<br/>khung chặt rộng × rộng/1.78"]
    C --> D["(4) Stack"]
    D --> E["Positioned.fill<br/>Image chặt bằng Stack"]
    D --> F["Positioned top-left<br/>nhãn Video, khung vô hạn"]
    D -.->|"(5) kích thước đi lên,<br/>Align đặt vị trí"| A
```

**Code** (`Colors` và widget Material đến từ package `material_ui`, xem [3.2.1 Material 3 and Cupertino Styling](../styling/material_cupertino_styling.md); widget layout nằm trong `package:flutter/widgets.dart`):

```dart
// article_cover.dart
import 'package:material_ui/material_ui.dart';

class ArticleCover extends StatelessWidget {
  const ArticleCover({super.key, required this.imageUrl, required this.isVideo});

  final String imageUrl;
  final bool isVideo;

  @override
  Widget build(BuildContext context) {
    return Align(
      alignment: Alignment.topCenter, // (1) khung lỏng cho con, (5) đặt khối ảnh ở giữa
      child: ConstrainedBox(
        constraints: const BoxConstraints(maxWidth: 720), // (2) giới hạn bề rộng
        child: AspectRatio(
          aspectRatio: 16 / 9, // (3) khung chặt theo tỉ lệ
          child: Stack(
            children: [
              Positioned.fill( // (4) ảnh lấp đầy Stack
                child: Image.network(imageUrl, fit: BoxFit.cover),
              ),
              if (isVideo)
                const Positioned( // (4) nhãn neo góc trên trái
                  top: 12,
                  left: 12,
                  child: DecoratedBox(
                    decoration: BoxDecoration(
                      color: Colors.black54,
                      borderRadius: BorderRadius.all(Radius.circular(4)),
                    ),
                    child: Padding(
                      padding: EdgeInsets.symmetric(horizontal: 8, vertical: 4),
                      child: Text('Video', style: TextStyle(color: Colors.white)),
                    ),
                  ),
                ),
            ],
          ),
        ),
      ),
    );
  }
}
```

**Kết quả:** điện thoại 390 pixel: ảnh 390×219. Tablet 1280: ảnh dừng ở 720×405, nằm giữa. Nhãn "Video" luôn cách góc 12 pixel.

### 4. Một lượt layout của Row có Expanded

`Row` (thực chất là `RenderFlex`) layout con theo **hai lượt** trong một lần layout của nó:

- **Lượt 1, con không flex:** đo với trục chính **không giới hạn**, tức hỏi "nếu tự do thì con cần rộng bao nhiêu?". Một `Text` dài trả lời bằng độ dài cả câu, không xuống dòng.
- **Lượt 2, con flex:** chia chỗ còn lại theo `flex`; `Expanded` nhận khung chặt, `Flexible` nhận khung lỏng.

Theo trục phụ, con nhận `0..max` của `Row`, trừ khi `crossAxisAlignment: stretch` (khung chặt). Tổng con vượt chỗ có thì chỗ trống âm, và phần âm đó là con số trong `RenderFlex overflowed by N pixels`: **con nào có nội dung dài theo trục chính mà không bọc `Expanded`/`Flexible` đều có thể overflow**.

#### Ví dụ: dòng hoạt động trong màn chọn hoạt động của chuyến đi

**Bài toán:** màn chọn hoạt động cho một chuyến đi liệt kê từng hoạt động thành một dòng cao 80: ảnh 80×80, cột chữ (buổi trong ngày và tên hoạt động, tên dài tối đa hai dòng rồi "…") và ô chọn tròn ở mép phải. Tên dài không được đẩy mất ô chọn.

**Luồng chạy:**

1. Danh sách đệm hai bên 20 (`SliverPadding`), `SizedBox(height: 80)` bọc dòng, nên trên điện thoại 390 `Row` nhận khung **chặt** rộng 350, cao 80.
2. Lượt 1: đo con không flex với rộng 0–∞, cao 0–80. Ảnh trả 80×80, ô chọn trả 24×24.
3. Cộng dồn trục chính: 80 + 24 + `spacing` 2×20 = 144. Chỗ còn lại cho flex: 350 − 144 = 206.
4. Lượt 2: tổng `flex` là 1, nên `Expanded` nhận khung rộng **chặt** 206, cao 0–80. `Column` bên trong giao cho hai `Text` rộng tối đa 206; tên dài xuống dòng, quá hai dòng thì cắt bằng `TextOverflow.ellipsis`.
5. `Row` chọn kích thước: khung chặt nên đúng 350×80.
6. Đặt vị trí: `mainAxisAlignment.start` nên ảnh ở x = 0, cột chữ ở x = 100, ô chọn ở x = 326; `crossAxisAlignment.center` (mặc định) đưa ô chọn xuống giữa theo chiều dọc (y = 28).
7. Bỏ `Expanded` thì cột chữ được đo ở lượt 1 với rộng vô hạn, tên nằm trên một dòng dài, tổng vượt 350, chỗ trống âm: debug báo overflow, release im lặng để ô chọn tràn ra ngoài mép.

```mermaid
sequenceDiagram
    participant P as Cha (350×80)
    participant R as Row
    participant I as Ảnh
    participant A as Ô chọn
    participant E as Expanded
    P->>R: (1) Khung chặt 350×80
    R->>I: (2) Lượt 1: rộng 0–∞, cao 0–80
    I-->>R: 80×80
    R->>A: (2) Lượt 1: rộng 0–∞, cao 0–80
    A-->>R: 24×24
    Note over R: (3) 80 + 24 + 2×20 = 144 → còn 206 cho flex
    R->>E: (4) Lượt 2: rộng chặt 206
    E-->>R: 206×80
    Note over R: (5)(6) Row chọn 350×80, đặt con theo start & center
    Note over R,E: (7) Bỏ Expanded → chỗ trống âm → overflow
```

**Code** (`Activity` là model của sample, có `name`, `timeOfDay`, `imageUrl`, `ref`; `CustomCheckbox` là ô chọn tròn 24×24 của sample):

```dart
// lib/ui/activities/widgets/activity_entry.dart
import 'package:material_ui/material_ui.dart';

import '../../../domain/models/activity/activity.dart';
import '../../core/ui/custom_checkbox.dart';

class ActivityEntry extends StatelessWidget {
  const ActivityEntry({
    super.key,
    required this.activity,
    required this.selected,
    required this.onChanged,
  });

  final Activity activity;
  final bool selected;
  final ValueChanged<bool?> onChanged;

  @override
  Widget build(BuildContext context) {
    final textTheme = Theme.of(context).textTheme;
    // (1) cao chặt 80; rộng chặt đến từ SliverPadding của danh sách
    return SizedBox(
      height: 80,
      child: Row(
        spacing: 20, // (3) khoảng cách giữa các con, được tính trước khi chia flex
        // (6) crossAxisAlignment mặc định là center
        children: [
          // (2) con không flex: đo với rộng không giới hạn
          ClipRRect(
            borderRadius: BorderRadius.circular(8),
            child: Image.network(activity.imageUrl, width: 80, height: 80, fit: BoxFit.cover),
          ),
          // (4) con flex: nhận rộng chặt bằng phần còn lại
          Expanded(
            child: Column(
              crossAxisAlignment: CrossAxisAlignment.start,
              children: [
                Text(
                  activity.timeOfDay.name.toUpperCase(),
                  style: textTheme.labelSmall,
                ),
                Text(
                  activity.name,
                  maxLines: 2,
                  overflow: TextOverflow.ellipsis,
                  style: textTheme.bodyMedium,
                ),
              ],
            ),
          ),
          // (2) con không flex: ô chọn luôn hiện đủ
          CustomCheckbox(
            key: ValueKey('${activity.ref}-checkbox'),
            value: selected,
            onChanged: onChanged,
          ),
        ],
      ), // (5) Row đúng bằng khung chặt 350x80
    );
  }
}
```

**Kết quả:** tên dài như "Glacier Trekking and Ice Climbing" xuống hai dòng, dài hơn nữa thì "…", ô chọn vẫn nằm sát mép phải. Xoá `Expanded` sẽ thấy lỗi ở bước 7 trên debug build. Chiều cao 80 thì vẫn cố định: phóng chữ 200%, nhãn buổi cộng hai dòng tên đã cao hơn 80 và `Column` báo overflow ở đáy (sai lầm 6 bên dưới).

Chuyển thể từ `compass_app/app/lib/ui/activities/widgets/activity_entry.dart`: sample dùng `CachedNetworkImage` và `SizedBox(width: 20)` giữa các con; ở đây đổi thành `Image.network` và `spacing: 20` cho gọn, cách chia chỗ không đổi.

> [!TIP]
> Quy tắc nhanh khi viết `Row`: phần tử có nội dung **thay đổi độ dài** (tên, địa chỉ, mô tả) thì bọc `Expanded`/`Flexible`; phần tử **cố định** (icon, avatar, ô chọn, nút) để trần. Số phần tử thay đổi và phải xuống dòng thì dùng `Wrap`.

**Khi nào chọn `Flexible` thay vì `Expanded`?** Khi muốn phần tử đứng sau **bám sát** nội dung ngắn, nhưng vẫn cắt gọn nội dung dài để không overflow. Ví dụ tên tác giả kèm huy hiệu xác minh ngay sát sau tên:

```dart
// author_badge_row.dart
Row(
  spacing: 6,
  children: [
    // Dùng Expanded: icon bị đẩy ra tít mép phải khi tên ngắn.
    // Dùng Flexible (FlexFit.loose): tên ngắn → co vừa chữ, icon bám sát; tên dài → cắt "…".
    Flexible(
      child: Text(authorName, maxLines: 1, overflow: TextOverflow.ellipsis),
    ),
    const Icon(Icons.verified, size: 16),
  ],
)
```

### 5. Lỗi layout hay gặp và cách đọc

Lỗi layout của Flutter dài nhưng có cấu trúc: dòng tóm tắt, gợi ý sửa, dòng `The relevant error-causing widget was:` trỏ tới file và dòng code, rồi thông tin RenderObject (constraints, size). Đọc theo thứ tự tóm tắt → widget gây lỗi → constraints nó nhận; mọi lỗi dưới đây đều quy về "khung không như mình nghĩ".

| Thông báo | Nguyên nhân theo constraints | Cách sửa đúng |
|---|---|---|
| `A RenderFlex overflowed by N pixels on the right.` (hoặc `bottom`) | Tổng con không flex vượt chỗ trên trục chính | Bọc phần dài bằng `Expanded`/`Flexible` kèm `maxLines`/`overflow`; dùng `Wrap`; hoặc cho cuộn |
| `Vertical viewport was given unbounded height.` | `ListView` trong `Column` nhận chiều cao vô hạn | Bọc `ListView` bằng `Expanded`, hoặc cho chiều cao cố định |
| `RenderFlex children have non-zero flex but incoming height constraints are unbounded.` | `Column` có con `Expanded` nằm trong vùng cuộn dọc: không có "phần còn lại" để chia | Bỏ `Expanded`, hoặc đổi cấu trúc (mục 6) |
| `Incorrect use of ParentDataWidget.` | `Expanded`/`Flexible` không là con trực tiếp của `Flex`, hoặc `Positioned` không trực tiếp trong `Stack` | Đưa widget ParentData lên làm con trực tiếp |
| `An InputDecorator, which is typically created by a TextField, cannot have an unbounded width.` | `TextField` đặt trần trong `Row`, nhận rộng vô hạn ở lượt 1 | Bọc `TextField` bằng `Expanded` |
| `BoxConstraints forces an infinite width.` (hoặc `height`) | Con bị ép khung chặt vô hạn: `width: double.infinity` trong `UnconstrainedBox`, hay `crossAxisAlignment: stretch` khi trục phụ không giới hạn | Cho khung hữu hạn, hoặc bỏ yêu cầu "lấp đầy" |

Thông báo overflow và dải sọc vàng đen chỉ có ở **debug mode**. Trong release, `RenderFlex` vẫn tính ra overflow nhưng im lặng; `clipBehavior` mặc định là `Clip.none` nên phần tràn vẽ ra ngoài biên của `Row`, ra khỏi màn hình hoặc đè lên widget bên cạnh. Vì vậy overflow phải bắt bằng kiểm thử với chữ dài, cỡ chữ lớn, màn hình hẹp. Để thấy khung: Layout Explorer của DevTools ([2.2.2 DevTools and Debugging](../../session_02/tooling/devtools_debugging.md)), hoặc tạm đặt `debugPaintSizeEnabled = true` (`package:flutter/rendering.dart`).

### 6. Cuộn ở mức layout

Vùng cuộn (`ListView`, `SingleChildScrollView`, `GridView`) giao cho nội dung khung **không giới hạn theo trục cuộn**; mọi tổ hợp suy ra từ quy tắc đó. Màn cài đặt có khối hồ sơ cố định và danh sách tuỳ chọn cuộn bên dưới viết `Column(children: [ProfileHeader(), Expanded(child: ListView(...))])`: `Column` đo `ProfileHeader` trước (mục 4) rồi giao cho `ListView` chiều cao chặt bằng chỗ còn lại.

| Tổ hợp | Có chạy không | Vì sao |
|---|---|---|
| `Column` chứa `Expanded(ListView)` | Chạy | `ListView` nhận cao chặt |
| `Column` chứa `ListView` trần | Lỗi viewport | `ListView` nhận cao vô hạn và muốn to nhất có thể |
| `SingleChildScrollView` chứa `Column` | Chạy | `Column` nhận cao vô hạn nên co bằng tổng con |
| `SingleChildScrollView` chứa `Column` có `Expanded` | Lỗi flex | Không có "phần còn lại" khi cao vô hạn |
| `ListView` chứa `ListView` cùng chiều | Lỗi viewport | Con nhận cao vô hạn |
| `ListView(shrinkWrap: true)` trong `Column` | Chạy nhưng tốn | `ListView` phải layout **mọi** item để biết tổng chiều cao, mất lợi ích lazy |

`shrinkWrap: true` là cách "chữa cháy" phổ biến và đắt nhất: biến danh sách lazy thành danh sách dựng hết. Trộn header, lưới, danh sách trong một vùng cuộn thì dùng `CustomScrollView` với sliver; `SingleChildScrollView` hợp với nội dung ít (form), `ListView.builder` hợp với danh sách dài vì chỉ dựng item đang thấy.

**`IntrinsicHeight` và `IntrinsicWidth`:** Khi một `Row` nằm trong vùng cuộn dọc (`ListView` hay `SingleChildScrollView`), chiều cao nhận vào là vô hạn nên `crossAxisAlignment: CrossAxisAlignment.stretch` sẽ báo lỗi `BoxConstraints forces an infinite height`. Bọc `Row` bằng `IntrinsicHeight` buộc Flutter chạy thêm một lượt đo chiều cao tự nhiên của từng con rồi giao chiều cao chặt bằng con cao nhất (giúp hai cột/thẻ cạnh nhau hoặc `VerticalDivider` cao bằng nhau). Vì phá vỡ quy tắc một lượt layout (lồng sâu có thể tốn `O(N²)`), chỉ dùng cho một khối đơn lẻ nhỏ (như form hoặc cặp thẻ tổng quan), tránh đặt bên trong item của danh sách dài.

### 7. Responsive: đo không gian bằng MediaQuery và LayoutBuilder

Có hai câu hỏi khác nhau, và hai công cụ tương ứng:

- **"Cửa sổ app rộng bao nhiêu?"** → `MediaQuery.sizeOf(context)`: `Size` của **cửa sổ** (không phải màn hình vật lý) theo logical pixel. Dùng cho quyết định **cấp cửa sổ** (bố cục toàn màn hình, loại thanh điều hướng).
- **"Chỗ cha cấp cho widget này rộng bao nhiêu?"** → `LayoutBuilder`: `BoxConstraints` tại đúng vị trí đó trong cây. Dùng cho quyết định **cấp component** (thẻ ảnh ngang hay dọc tuỳ ô của nó).

**`MediaQuery`** là một `InheritedModel` do widget `View` đặt ở gốc cây (`runApp` tự bọc `View`; `WidgetsApp`/`MaterialApp` không tạo `MediaQuery` riêng), chứa `MediaQueryData` của cửa sổ (`size`, `padding`, `viewInsets`, `textScaler`, `displayFeatures`…). Luôn đọc qua accessor theo khía cạnh: `sizeOf` (từ Flutter 3.10), `widthOf`/`heightOf` (từ 3.35), `paddingOf`, `viewInsetsOf`, `textScalerOf`, `displayFeaturesOf`…, vì `MediaQuery.of` phụ thuộc **mọi** thuộc tính và rebuild cả khi bàn phím trượt lên (cơ chế aspect ở [3.1.2 InheritedWidget](inherited_widget.md)).

**`LayoutBuilder`** khác `Builder` ở **thời điểm** gọi: builder chạy **trong phase layout**, khi đã biết constraints, và chỉ chạy lại khi constraints đổi, khi widget cha dựng lại nó, hoặc khi dependency của builder đổi. Nhờ vậy nó đọc được `constraints.maxWidth` thật của vị trí đó, kể cả trong một pane hẹp của màn hình rộng. Compose có `BoxWithConstraints` với vai trò tương tự.

**Breakpoint.** Flutter không có class "window size class" dựng sẵn; tự định nghĩa theo mốc chiều rộng của Material 3:

| Window size class | Chiều rộng cửa sổ | Gợi ý bố cục |
|---|---|---|
| Compact | < 600 | Một pane, `NavigationBar` ở dưới |
| Medium | 600–839 | Một pane (có thể hai pane hẹp), `NavigationRail` |
| Expanded | 840–1199 | Hai pane (list-detail), `NavigationRail` |
| Large | 1200–1599 | Hai pane, có thể navigation drawer |
| Extra-large | ≥ 1600 | Hai pane rộng hoặc ba pane |

Ánh xạ bề rộng sang nhóm là một `switch` expression với relational pattern ([1.2.3 Control Flow and Patterns](../../session_01/dart/control_flow_patterns.md)). Các mốc là gợi ý (sample `material_3_demo` dùng 450, 1000, 1500); điều quan trọng là mốc dựa trên **cửa sổ**, đặt ở một chỗ và dùng chung. Sample `compass_app` gom chỗ đó vào `Dimens.of(context)` (`ui/core/themes/dimens.dart`): một factory `switch` trên `MediaQuery.sizeOf(context).width` trả bộ padding màn hình của `mobile` hoặc `desktop`, các màn đọc padding qua nó. Pattern của sample là `> 600 && < 840 => desktop, _ => mobile`, nên cửa sổ từ 840 trở lên lại rơi về nhánh `mobile`; khi viết mapping kiểu này, kiểm tra từng khoảng, và để nhánh `_` là nhóm rộng nhất như `WindowWidthClass.fromWidth` ở ví dụ thực tế.

**`OrientationBuilder`** **không** đọc hướng thiết bị mà so `maxWidth > maxHeight` của constraints cha. Docs khuyên không đổi bố cục lớn theo hướng: điện thoại xoay ngang (844×390) và tablet dọc (800×1280) cần bố cục ngược với điều "ngang/dọc" gợi ý.

#### Ví dụ: lưới điểm đến tự đổi số cột theo độ rộng

**Bài toán:** màn kết quả tìm kiếm điểm đến du lịch hiện lưới thẻ ảnh (ảnh nền, tên điểm đến, tag). Càng rộng càng nhiều cột, mỗi thẻ không rộng quá khoảng 220. Không cần breakpoint: `SliverGridDelegateWithMaxCrossAxisExtent` tự tính số cột từ bề rộng nhận được, thay cho gán cứng số cột theo "có phải tablet".

**Luồng chạy:**

1. `Center` + `ConstrainedBox(maxWidth: 1200)` giới hạn bề rộng nội dung trên màn rất rộng.
2. `GridView` nhận bề rộng W (≤ 1200) và hỏi delegate cách chia.
3. Số cột = làm tròn lên của W chia (220 + `crossAxisSpacing`).
4. Rộng thẻ = (W trừ khoảng cách giữa các cột) chia số cột; cao = rộng chia `childAspectRatio`.
5. Cửa sổ đổi kích thước → constraints mới → `GridView` layout lại với số cột mới, không cần rebuild cả màn.

```mermaid
flowchart TD
    A["(1) Center + ConstrainedBox maxWidth 1200"] --> B["(2) GridView nhận bề rộng W"]
    B --> C["(3) số cột = ceil(W / (220 + 12)), tối thiểu 1"]
    C --> D["(4) rộng thẻ = (W - 12 x (cột - 1)) / cột"]
    D --> E["Vẽ lưới"]
    F["(5) cửa sổ đổi kích thước"] -->|"constraints mới"| B
```

**Code** (`Destination` và `ResultCard` là model và thẻ ảnh của sample):

```dart
// lib/ui/results/widgets/destination_grid.dart
import 'package:material_ui/material_ui.dart';

import '../../../domain/models/destination/destination.dart';
import 'result_card.dart';

class DestinationGrid extends StatelessWidget {
  const DestinationGrid({super.key, required this.destinations, required this.onSelect});

  final List<Destination> destinations;
  final ValueChanged<Destination> onSelect;

  @override
  Widget build(BuildContext context) {
    return Center(
      child: ConstrainedBox(
        constraints: const BoxConstraints(maxWidth: 1200), // (1)
        child: GridView.builder(
          padding: const EdgeInsets.all(16),
          // (2) GridView nhận bề rộng W và giao cho delegate
          gridDelegate: const SliverGridDelegateWithMaxCrossAxisExtent(
            maxCrossAxisExtent: 220, // (3) mỗi thẻ rộng tối đa khoảng 220
            crossAxisSpacing: 12,
            mainAxisSpacing: 12,
            childAspectRatio: 182 / 222, // (4) tỉ lệ thẻ của sample: cao = rộng x 222 / 182
          ),
          itemCount: destinations.length,
          itemBuilder: (context, index) {
            final destination = destinations[index];
            return ResultCard(
              key: ValueKey(destination.ref),
              destination: destination,
              onTap: () => onSelect(destination),
            );
          },
        ),
      ),
    ); // (5) đổi kích thước cửa sổ chỉ làm GridView layout lại
  }
}
```

**Kết quả:** điện thoại 390 (W = 358 sau padding) cho 2 cột rộng khoảng 173; cửa sổ 1000 (W = 968) cho 5 cột rộng khoảng 184; màn 1600 bị giới hạn ở 1200. Kéo cửa sổ desktop sẽ thấy số cột tăng dần mà thẻ không vượt 220.

Chuyển thể từ `compass_app/app/lib/ui/results/widgets/results_screen.dart` (`_Grid`): sample dùng `SliverGrid` với `SliverGridDelegateWithFixedCrossAxisCount(crossAxisCount: 2)`, nên trên desktop vẫn hai cột thẻ rất to; ở đây đổi sang `MaxCrossAxisExtent` để số cột đi theo bề rộng.

### 8. SafeArea, insets và text scaling

Không gian của cửa sổ không phải lúc nào cũng dùng được hết. `MediaQueryData` phân biệt ba loại phần bị che:

- `viewPadding`: phần bị che **vật lý** hoặc bởi system UI (tai thỏ, camera đục lỗ, thanh trạng thái, thanh cử chỉ); không đổi khi bàn phím mở.
- `viewInsets`: phần bị **che hoàn toàn**, thường là bàn phím ảo.
- `padding`: `viewPadding` trừ phần đã bị `viewInsets` che (bàn phím mở thì padding đáy thường về 0).

`SafeArea` đọc `MediaQuery` để đệm con tránh các vùng đó, cho phép tắt từng cạnh (`left`, `top`, `right`, `bottom`), đặt `minimum` (lấy giá trị lớn hơn giữa `minimum` và vùng che) và `maintainBottomViewPadding`. Nó **xoá phần padding đã dùng** khỏi `MediaQuery` của con, nên `SafeArea` lồng nhau không đệm hai lần. Docs khuyên bọc **body** của `Scaffold` thay vì cả `Scaffold`, vì `AppBar`, `NavigationBar` tự xử lý vùng an toàn. Thanh tự dựng ở đáy (vd dòng "N selected" và nút "Confirm" ở đáy màn chọn hoạt động của `compass_app`; sample đặt nó làm con cuối của `Column` trong body và tự bọc `SafeArea`) nếu đặt vào `bottomNavigationBar` thì bọc `SafeArea(top: false, minimum: EdgeInsets.all(16))`: tránh thanh cử chỉ, home indicator, và vẫn đệm 16 trên máy không có vùng che. Từ Android 15, app target SDK 35 bị buộc vẽ tràn viền (edge-to-edge), nên quên vùng an toàn lộ lỗi cả trên Android.

**Text scaling.** Cỡ chữ hệ thống đến qua `MediaQuery.textScalerOf(context)`, kiểu `TextScaler` (từ Flutter 3.16, thay `textScaleFactor` để hỗ trợ phóng chữ phi tuyến của Android 14). Với layout: để chiều cao đi lên từ chữ thay vì cố định, mọi `Row` có chữ cần phương án khi chữ to gấp đôi (`Expanded` + `maxLines`, hoặc `Wrap`), và chỉ dùng `MediaQuery.withClampedTextScaling(maxScaleFactor: ...)` khi thật sự không còn cách, vì nó giảm khả năng tiếp cận.

> [!TIP]
> **Kiểm thử nhanh mà không cần mở nhiều máy ảo:** Chạy app trên desktop/web rồi kéo cửa sổ liên tục từ 360 tới 1600px để soi lỗi ở giữa các breakpoint. Để kiểm thử phóng chữ 200% ngay trong Widget Test ([11.1.2 Widget Testing and Golden Tests](../../session_11/testing/widget_golden_testing.md)), đặt `tester.view.physicalSize = const Size(360, 640); tester.view.devicePixelRatio = 1.0;` và bọc widget bằng `MediaQuery(data: const MediaQueryData(textScaler: TextScaler.linear(2.0)), child: ...)` — mọi lỗi `RenderFlex overflowed` sẽ làm bài test đỏ ngay lập tức.

### 9. Adaptive: cấu trúc UI theo không gian, input và platform

Responsive trả lời "xếp các phần tử thế nào cho vừa"; adaptive trả lời "với không gian và cách tương tác này, **bố cục nào** tốt nhất". Docs Flutter đề xuất ba bước: **Abstract** (tách dữ liệu dùng chung khỏi widget cụ thể), **Measure** (`MediaQuery.sizeOf` hoặc `LayoutBuilder`, mục 7), **Branch** (chọn breakpoint, dựng phiên bản UI tương ứng). Rẽ nhánh theo **kích thước cửa sổ**, không theo **loại thiết bị**: tablet chia đôi màn hình có cửa sổ hẹp hơn điện thoại, foldable mở ra khi app đang chạy, cửa sổ desktop bị kéo về 400 pixel.

Ví dụ thường gặp nhất là **thanh điều hướng**: khai báo danh sách đích một lần; đọc `MediaQuery.widthOf(context)`; dưới 600 dựng `Scaffold(bottomNavigationBar: NavigationBar(...))`, từ 600 dựng `Row` gồm `NavigationRail`, `VerticalDivider(width: 1)` và `Expanded` chứa trang. Tab đang chọn nằm trong `State` **trên** chỗ rẽ nhánh nên không mất khi mở foldable hay kéo cửa sổ qua mốc. Sample `material_3_demo` (`lib/src/home.dart`) làm đúng như vậy với mốc riêng: `screenIndex` nằm trong `_HomeState`, cửa sổ rộng hơn `mediumWidthBreakpoint` (1000) thì `NavigationBar` chuyển thành `NavigationRail` qua một animation, rộng hơn `largeWidthBreakpoint` (1500) thì rail mở rộng (`extended: true`) và nhóm nút cài đặt ở cuối rail chuyển sang dạng đầy đủ (`ExpandedTrailingActions`). Sample đọc `MediaQuery.of(context).size`; code mới nên dùng `widthOf` hoặc `sizeOf`.

#### Ví dụ: thanh điều hướng thích ứng theo 3 bước Abstract → Measure → Branch

**Bài toán:** App có 3 mục chính (*Khám phá*, *Đã lưu*, *Hồ sơ*). Cửa sổ hẹp (< 600) dùng `NavigationBar` ở đáy; từ 600 dùng `NavigationRail` bên trái; từ 1200 mở rộng `NavigationRail` (`extended: true`). Chuyển kích thước cửa sổ không được làm mất tab đang chọn.

```dart
// adaptive_nav_scaffold.dart
import 'package:material_ui/material_ui.dart';

class _NavDest {
  const _NavDest(this.label, this.icon);
  final String label;
  final IconData icon;
}

class AdaptiveNavScaffold extends StatefulWidget {
  const AdaptiveNavScaffold({super.key, required this.pages});
  final List<Widget> pages;

  @override
  State<AdaptiveNavScaffold> createState() => _AdaptiveNavScaffoldState();
}

class _AdaptiveNavScaffoldState extends State<AdaptiveNavScaffold> {
  // Abstract: khai báo đích một lần, state đặt TRÊN chỗ rẽ nhánh.
  static const _destinations = [
    _NavDest('Khám phá', Icons.explore_outlined),
    _NavDest('Đã lưu', Icons.bookmark_outline),
    _NavDest('Hồ sơ', Icons.person_outline),
  ];

  int _selectedIndex = 0;

  @override
  Widget build(BuildContext context) {
    final width = MediaQuery.widthOf(context); // Measure: đo chiều rộng cửa sổ
    final body = IndexedStack(index: _selectedIndex, children: widget.pages);

    if (width < 600) { // Branch 1: Compact → NavigationBar ở đáy
      return Scaffold(
        body: body,
        bottomNavigationBar: NavigationBar(
          selectedIndex: _selectedIndex,
          onDestinationSelected: (i) => setState(() => _selectedIndex = i),
          destinations: [
            for (final d in _destinations)
              NavigationDestination(icon: Icon(d.icon), label: d.label),
          ],
        ),
      );
    }

    // Branch 2: Medium / Expanded / Large → NavigationRail bên trái
    return Scaffold(
      body: SafeArea(
        child: Row(
          children: [
            NavigationRail(
              extended: width >= 1200, // Large trở lên hiện nhãn ngay cạnh icon
              selectedIndex: _selectedIndex,
              onDestinationSelected: (i) => setState(() => _selectedIndex = i),
              destinations: [
                for (final d in _destinations)
                  NavigationRailDestination(icon: Icon(d.icon), label: Text(d.label)),
              ],
            ),
            const VerticalDivider(width: 1),
            Expanded(child: body),
          ],
        ),
      ),
    );
  }
}
```

**Kết quả:** Kéo cửa sổ từ 400 → 900 → 1300px: thanh điều hướng chuyển mượt từ đáy sang rail thu gọn rồi rail mở rộng, tab đang chọn và trạng thái bên trong `IndexedStack` được giữ nguyên.

**Input.** Widget Material đã hỗ trợ hover, focus, con trỏ chuột, điều hướng bằng Tab; widget tự vẽ thì tự thêm `MouseRegion` (con trỏ, hover), `FocusableActionDetector` (gộp focus, hover, phím tắt), `Shortcuts` + `Actions` + `Intent` cho phím tắt của một nhánh cây (vd `SingleActivator(LogicalKeyboardKey.keyN, control: true)`, chỉ chạy khi nhánh có focus); `VisualDensity` trong `ThemeData` làm control gọn hơn khi dùng chuột. Docs khuyên **làm tốt cảm ứng trước**, rồi thêm chuột và bàn phím như phần tăng tốc.

**Platform.** Flutter tự điều chỉnh hiệu ứng chuyển trang, vật lý cuộn, font mặc định, hành vi chọn chữ theo platform. Constructor `.adaptive` của widget Material hiện bản Cupertino trên iOS và macOS (theo `Theme.of(context).platform`): `Switch`, `Slider`, `Checkbox`, `Radio`, `CircularProgressIndicator`, `RefreshIndicator`, `AlertDialog` (cùng `showAdaptiveDialog`). Logic thật sự khác theo platform thì gom vào lớp `Capability` (thiết bị **làm được** gì) và `Policy` (app **nên** làm gì), method đặt tên theo hành vi (docs lấy ví dụ capability `requirePermissionDialogFlow`), thay vì rải `Platform.isIOS` trong UI.

**Foldable.** `MediaQuery.displayFeaturesOf(context)` trả về các `DisplayFeature` (`dart:ui`) với `bounds`, `type` (`fold`, `hinge`, `cutout`) và `state` (`postureFlat`, `postureHalfOpened`). Không đặt nút hay chữ đè lên bản lề; `DisplayFeatureSubScreen` (dialog Material dùng sẵn) chọn một nửa màn hình để hiện nội dung. Khoá hướng dọc bằng `SystemChrome.setPreferredOrientations` dễ làm app bị **letterbox** (đóng khung giữa viền đen) khi mở máy; từ Android 16, app target SDK 36 trên màn hình smallest width ≥ 600dp bị bỏ qua khai báo khoá hướng và giới hạn đổi kích thước.

**Desktop và web.** Cửa sổ đổi kích thước **liên tục**, nên bố cục phải đúng ở mọi giá trị giữa các breakpoint; giới hạn bề rộng nội dung, hỗ trợ phím tắt, cân nhắc `SelectionArea` cho chữ cần sao chép.

## Deep Dive: đọc RenderFlex và LayoutBuilder trong source framework

Muốn biết chính xác một widget layout thế nào thì đọc `performLayout()` của RenderObject tương ứng. Đường đi cho `Row`: `Flex` trong `widgets/basic.dart` → `createRenderObject()` trả về `RenderFlex` → `rendering/flex.dart`. Đoạn dưới theo source Flutter 3.50.0.

**Constraints cho con không flex** (`_constraintsForNonFlexChild`): với `Row`, `crossAxisAlignment: stretch` thì trả `BoxConstraints.tightFor(height: constraints.maxHeight)`, còn lại trả `BoxConstraints(maxHeight: constraints.maxHeight)`. Chiều rộng không được nhắc tới, tức `maxWidth` mặc định vô hạn: đây là dòng code đứng sau mọi lỗi overflow của `Row`.

**Hai lượt trong `_computeSizes`:** `accumulatedSize` khởi đầu bằng `spacing * (childCount - 1)`, nên `spacing` bị trừ **trước** khi chia flex. Lượt 1 layout con không flex và cộng dồn; con có `flex > 0` (khi trục chính hữu hạn) chỉ cộng vào `totalFlex`. Sau đó `spacePerFlex = max(0, maxMainSize - accumulated) / totalFlex`, và lượt 2 (`_constraintsForFlexChild`) giao `maxWidth = spacePerFlex * flex`, `minWidth` bằng chính số đó nếu `FlexFit.tight` (`Expanded`), bằng 0 nếu `FlexFit.loose` (`Flexible`). Kích thước `Row`: `MainAxisSize.max` khi trục chính hữu hạn thì lấy `maxMainSize`, ngược lại lấy tổng con, rồi kẹp vào constraints của cha.

**Nguồn của overflow:** `performLayout` gán `_overflow = max(0, -mainAxisFreeSpace)`. Khi có overflow, `paint` gọi `pushClipRect` với `clipBehavior`; mặc định `Clip.none` nên không cắt gì. Dải sọc và lỗi `A RenderFlex overflowed by ...` (`DebugOverflowIndicatorMixin`) nằm trong khối `assert`, nên release không còn dấu hiệu nào.

**Nguồn của lỗi flex trong vùng cuộn:** `_debugCheckConstraints` ném lỗi khi trục chính không hữu hạn mà có con `flex > 0` cùng `mainAxisSize.max` hoặc `FlexFit.tight`.

**LayoutBuilder chạy build trong layout:** `_RenderLayoutBuilder.performLayout()` gọi `runLayoutCallback()` trước, rồi mới layout con với chính constraints nhận được. Callback (`_rebuildWithConstraints` trong `widgets/layout_builder.dart`) chỉ gọi `builder(context, constraints)` khi constraints khác lần trước hoặc element bị đánh dấu cần build, rồi cập nhật cây con trong `buildScope`. Build chen vào giữa layout như vậy làm `LayoutBuilder` đắt hơn widget thường; đừng đặt cho từng item của danh sách dài khi một breakpoint cấp màn hình là đủ.

## Ví dụ thực tế

Bốn bài toán production hay gặp:

1. **Danh sách chuyển sang master-detail trên cửa sổ rộng** (bài toán chính, code bên dưới).
2. **Form đăng nhập cuộn được khi bàn phím mở (nút neo đáy khi đủ chỗ):** `LayoutBuilder` lấy chiều cao khả dụng của viewport, `ConstrainedBox(minHeight: constraints.maxHeight)` ép form cao ít nhất bằng màn hình, và `IntrinsicHeight` cho phép `Spacer()` đẩy nút "Đăng nhập" xuống đáy mà vẫn cuộn gọn khi bàn phím trượt lên (pattern chính thức trong API docs của `SingleChildScrollView`):

```dart
// scrollable_bottom_cta_form.dart
LayoutBuilder(
  builder: (context, constraints) => SingleChildScrollView(
    padding: const EdgeInsets.all(24),
    child: ConstrainedBox(
      constraints: BoxConstraints(minHeight: constraints.maxHeight - 48),
      child: IntrinsicHeight(
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.stretch,
          children: [
            const EmailField(),
            const SizedBox(height: 16),
            const PasswordField(),
            const Spacer(), // Đủ chỗ → đẩy nút xuống đáy; bàn phím mở → co về 0 và cuộn được
            const SizedBox(height: 24),
            FilledButton(onPressed: _submit, child: const Text('Đăng nhập')),
          ],
        ),
      ),
    ),
  ),
)
```
3. **Split view kéo được trên desktop:** sample `desktop_photo_search` đặt cây kết quả tìm kiếm ảnh bên trái, chi tiết ảnh bên phải, trong widget `Split` tự viết (`lib/src/widgets/split.dart`). `Split` dùng `LayoutBuilder` lấy bề rộng, nhân với `firstFraction` (khởi đầu 0.4) để ra bề rộng từng pane, giao mỗi pane một `SizedBox` chặt; vạch chia rộng 10 bắt `onHorizontalDragUpdate` và cập nhật `firstFraction` trong `setState`. Sample chưa đổi con trỏ chuột trên vạch chia; app thật nên bọc nó bằng `MouseRegion(cursor: SystemMouseCursors.resizeColumn)` (mục 9, Input).
4. **Foldable mở dạng sách:** có `hinge`/`fold` dọc trong `MediaQuery.displayFeaturesOf` thì đặt hai pane hai bên `bounds` của nó thay vì chia đôi theo tỉ lệ.

### Ví dụ: danh sách sách chuyển sang master-detail khi cửa sổ rộng

**Bài toán:** màn "Sách" của một app thư viện. Cửa sổ hẹp: chỉ danh sách, chạm một cuốn thì chi tiết thay chỗ, back quay lại. Từ 840 (Expanded): danh sách rộng 360 bên trái, chi tiết bên phải. Sách đang chọn **không mất** khi xoay máy, mở foldable, kéo cửa sổ qua mốc 840; giữ vị trí cuộn; pane chi tiết tự chọn một hay hai cột theo **chỗ được cấp cho nó**; back hệ thống đóng chi tiết trước khi thoát màn.

**Thiết kế:** một hay hai pane là quyết định **cấp cửa sổ** (`MediaQuery.sizeOf`); bố cục trong pane chi tiết là quyết định **cấp component** (`LayoutBuilder`). `selectedBookId` nằm trong `State` của `BookBrowserScreen`, **trên** chỗ rẽ nhánh, và bố cục suy ra từ nó; không `Navigator.push` cho chi tiết, vì route đã push không tự biến mất khi cửa sổ rộng ra.

**Luồng chạy:**

1. `BookBrowserScreen.build` đọc `MediaQuery.widthOf(context)` và phân loại thành `WindowWidthClass`.
2. Rẽ nhánh: `expanded` trở lên → hai pane; còn lại → một pane.
3. Hai pane: `Row` gồm `SizedBox(width: 360)` chứa danh sách (con không flex), đường kẻ dọc, `Expanded` chứa chi tiết. `crossAxisAlignment: stretch` cho hai pane chiều cao chặt bằng `Row`; thiếu nó, chi tiết ngắn trong `SingleChildScrollView` co theo nội dung và bị căn giữa theo chiều dọc.
4. Chạm một cuốn → `setState` gán `_selectedBookId`; danh sách tô sáng cuốn đó, pane phải hiện chi tiết.
5. `BookDetailsPane` dùng `LayoutBuilder`: chỗ được cấp từ 600 trở lên → thông tin sách và khối "sách cùng tác giả" đặt cạnh nhau; hẹp hơn → xếp dọc.
6. Cửa sổ thu hẹp dưới 840 → `BookBrowserScreen` rebuild ở nhánh một pane; `_selectedBookId` vẫn còn nên chi tiết hiện ngay.
7. Ở một pane, `PopScope(canPop: false)` chặn back khi đang xem chi tiết; `onPopInvokedWithResult` xoá `_selectedBookId`, danh sách hiện lại với vị trí cuộn cũ nhờ `PageStorageKey`.

```mermaid
sequenceDiagram
    participant W as Cửa sổ (MediaQuery)
    participant S as BookBrowserScreen State
    participant L as BookList
    participant D as BookDetailsPane
    W->>S: (1) widthOf → width 1024
    Note over S: (2) expanded, dựng hai pane
    S->>L: (3) rộng chặt 360
    S->>D: (3) Expanded, rộng chặt 663
    L->>S: (4) chạm sách, setState selectedBookId
    Note over D: (5) LayoutBuilder thấy 663, xếp hai cột
    W->>S: (6) width 700, rebuild nhánh một pane
    S->>D: (6) selectedBookId còn, hiện chi tiết
    Note over S,L: (7) back xoá selectedBookId, danh sách hiện lại đúng vị trí cuộn
```

**Code** (model `Book`, `Author` và dữ liệu mẫu `libraryInstance` giữ nguyên từ `lib/src/data/` của sample: `Book` có `id`, `title`, `author`, `isPopular`, `isNew`; `Author` có `id`, `name` và danh sách `books`):

```dart
// lib/src/layout/window_width_class.dart
import 'package:flutter/widgets.dart';

/// Mốc chiều rộng theo window size class của Material 3.
enum WindowWidthClass {
  compact,
  medium,
  expanded,
  large,
  extraLarge;

  static WindowWidthClass fromWidth(double width) => switch (width) {
        < 600 => compact,
        < 840 => medium,
        < 1200 => expanded,
        < 1600 => large,
        _ => extraLarge,
      };

  /// (1) Chỉ rebuild khi chiều rộng cửa sổ đổi (Flutter 3.35+, hẹp hơn sizeOf).
  static WindowWidthClass of(BuildContext context) =>
      fromWidth(MediaQuery.widthOf(context));

  bool get showsTwoPanes => index >= expanded.index;
}
```

```dart
// lib/src/screens/book_browser.dart
import 'package:material_ui/material_ui.dart';

import '../data.dart';
import '../layout/window_width_class.dart';
import '../widgets/book_details_pane.dart';
import '../widgets/book_list.dart';

class BookBrowserScreen extends StatefulWidget {
  const BookBrowserScreen({super.key, required this.books});

  final List<Book> books;

  @override
  State<BookBrowserScreen> createState() => _BookBrowserScreenState();
}

class _BookBrowserScreenState extends State<BookBrowserScreen> {
  // Nằm trên chỗ rẽ nhánh: đổi bố cục không làm mất sách đang chọn.
  int? _selectedBookId;

  Book? get _selectedBook {
    for (final book in widget.books) {
      if (book.id == _selectedBookId) return book;
    }
    return null; // sách không còn trong danh sách thì coi như chưa chọn
  }

  void _select(Book book) => setState(() => _selectedBookId = book.id); // (4)

  void _clearSelection() => setState(() => _selectedBookId = null);

  @override
  Widget build(BuildContext context) {
    final twoPanes = WindowWidthClass.of(context).showsTwoPanes; // (1)
    final selected = _selectedBook;

    final list = BookList(
      books: widget.books,
      // Chỉ tô sáng khi hai pane cùng hiện; ở một pane, danh sách không hiện cùng chi tiết.
      selectedBookId: twoPanes ? _selectedBookId : null,
      onTap: _select,
    );

    if (twoPanes) {
      // (2) nhánh hai pane
      return Scaffold(
        appBar: AppBar(title: const Text('Sách')),
        body: SafeArea(
          child: Row(
            // stretch: hai pane cao bằng nhau, chi tiết ngắn không bị căn giữa theo chiều dọc
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
              SizedBox(width: 360, child: list), // (3) con không flex, rộng cố định
              const VerticalDivider(width: 1),
              Expanded(
                // (3) con flex: nhận toàn bộ phần còn lại
                child: selected == null
                    ? const Center(child: Text('Chọn một cuốn sách để xem chi tiết'))
                    : BookDetailsPane(book: selected, onBookTapped: _select),
              ),
            ],
          ),
        ),
      );
    }

    // (2) nhánh một pane; (6) khi cửa sổ thu hẹp, selection vẫn còn nên hiện chi tiết
    return PopScope(
      canPop: selected == null, // (7) đang xem chi tiết thì back chỉ đóng chi tiết
      onPopInvokedWithResult: (didPop, result) {
        if (!didPop) _clearSelection(); // (7)
      },
      child: Scaffold(
        appBar: AppBar(
          title: Text(selected?.title ?? 'Sách'),
          leading: selected == null
              ? null
              : BackButton(onPressed: _clearSelection),
        ),
        body: SafeArea(
          child: selected == null
              ? list
              : BookDetailsPane(book: selected, onBookTapped: _select),
        ),
      ),
    );
  }
}
```

```dart
// lib/src/widgets/book_list.dart
import 'package:material_ui/material_ui.dart';

import '../data.dart';

class BookList extends StatelessWidget {
  const BookList({
    super.key,
    required this.books,
    required this.selectedBookId,
    required this.onTap,
  });

  final List<Book> books;
  final int? selectedBookId;
  final ValueChanged<Book> onTap;

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      // (7) cùng PageStorageKey ở cả hai bố cục nên vị trí cuộn được khôi phục
      key: const PageStorageKey('book-list'),
      itemCount: books.length,
      itemBuilder: (context, index) {
        final book = books[index];
        return ListTile(
          selected: book.id == selectedBookId, // (4) tô sáng ở chế độ hai pane
          title: Text(book.title, maxLines: 1, overflow: TextOverflow.ellipsis),
          subtitle: Text(book.author.name),
          onTap: () => onTap(book), // (4)
        );
      },
    );
  }
}
```

```dart
// lib/src/widgets/book_details_pane.dart
import 'package:material_ui/material_ui.dart';

import '../data.dart';

class BookDetailsPane extends StatelessWidget {
  const BookDetailsPane({super.key, required this.book, required this.onBookTapped});

  final Book book;
  final ValueChanged<Book> onBookTapped;

  @override
  Widget build(BuildContext context) {
    // (5) quyết định cấp component: dựa trên chỗ được cấp cho pane, không dựa trên cửa sổ
    return LayoutBuilder(
      builder: (context, constraints) {
        final summary = _BookSummary(book: book);
        final authorBooks = _AuthorBooks(book: book, onBookTapped: onBookTapped);

        if (constraints.maxWidth >= 600) {
          // (5) đủ rộng: thông tin sách và sách cùng tác giả đặt cạnh nhau
          return SingleChildScrollView(
            padding: const EdgeInsets.all(24),
            child: Row(
              crossAxisAlignment: CrossAxisAlignment.start,
              spacing: 24,
              children: [
                Expanded(flex: 3, child: summary),
                Expanded(flex: 2, child: authorBooks),
              ],
            ),
          );
        }

        // (5) hẹp: xếp dọc, thông tin sách ở trên
        return ListView(
          padding: const EdgeInsets.all(16),
          children: [summary, const SizedBox(height: 16), authorBooks],
        );
      },
    );
  }
}

class _BookSummary extends StatelessWidget {
  const _BookSummary({required this.book});

  final Book book;

  @override
  Widget build(BuildContext context) {
    final textTheme = Theme.of(context).textTheme;
    return Card(
      child: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          spacing: 8,
          children: [
            Text(book.title, style: textTheme.headlineMedium),
            Text(book.author.name, style: textTheme.titleMedium),
            Wrap(
              spacing: 8,
              children: [
                if (book.isPopular) const Chip(label: Text('Popular')),
                if (book.isNew) const Chip(label: Text('New')),
              ],
            ),
          ],
        ),
      ),
    );
  }
}

class _AuthorBooks extends StatelessWidget {
  const _AuthorBooks({required this.book, required this.onBookTapped});

  final Book book;
  final ValueChanged<Book> onBookTapped;

  @override
  Widget build(BuildContext context) {
    return Card(
      child: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          ListTile(title: Text('Sách của ${book.author.name}')),
          for (final other in book.author.books)
            ListTile(
              selected: other.id == book.id,
              title: Text(other.title),
              onTap: () => onBookTapped(other), // chọn cuốn khác, vẫn đi qua (4)
            ),
        ],
      ),
    );
  }
}
```

**Kết quả** (với `BookBrowserScreen(books: libraryInstance.allBooks)`):

- Điện thoại (390): chỉ danh sách; chạm một cuốn → chi tiết xếp dọc thay chỗ; back quay về danh sách đúng vị trí cuộn.
- Cửa sổ 1024: danh sách 360 bên trái, chi tiết rộng 663 xếp hai cột.
- Kéo cửa sổ từ 1024 về 700 khi đang chọn "Left Hand of Darkness": chuyển sang một pane và hiện ngay chi tiết cuốn đó; kéo ngược lại, cuốn đó vẫn được tô sáng.
- Chạm "The Lathe of Heaven" trong khối "Sách của Ursula K. Le Guin": selection đổi sang cuốn đó ở bố cục nào cũng vậy, vì mọi lần chọn đều đi qua `_select`.
- Tablet dọc (800): nhóm medium nên một pane, nhưng pane chi tiết rộng 800 nên vẫn hai cột; đây là lý do tách quyết định cửa sổ và quyết định component.

Chuyển thể từ `navigation_and_routing`: model và dữ liệu từ `lib/src/data/`, danh sách từ `lib/src/widgets/book_list.dart`, nội dung chi tiết gộp từ `lib/src/screens/book_details.dart` và `author_details.dart`. Sample gốc mở chi tiết bằng route go_router `book/:bookId` (push lên trên danh sách) và để package `adaptive_navigation` lo thanh điều hướng; ở đây chi tiết suy ra từ selection để cùng một màn chuyển được giữa một và hai pane.

> [!IMPORTANT]
> Chữ hiển thị trong app thật phải lấy từ file dịch ([3.2.3 Localization and Internationalization](../styling/localization_i18n.md)). Khi sách đang chọn cần dùng ở nhiều màn hoặc giữ qua khi process bị huỷ, nó chuyển lên tầng state management ([Session 04: State Management](../../session_04/index.md)) và restoration; URL cho từng cuốn trên web (như route `book/:bookId` của sample) thuộc [8.1.1 GoRouter and Navigator 2.0](../../session_08/navigation/go_router_navigator2.md).

## So sánh với các cách tiếp cận khác

| Khía cạnh | Flutter | Jetpack Compose | View system (XML) |
|---|---|---|---|
| Mô hình đo | Constraints xuống, kích thước lên, một lượt | Giống Flutter, cấm đo con hai lần | `onMeasure` với `MeasureSpec`, có layout đo con nhiều lần |
| Chia phần còn lại | `Expanded`/`Flexible` (`flex`, `fit`) | `Modifier.weight(fill = ...)` | `layout_weight` của `LinearLayout`, chain của `ConstraintLayout` |
| Căn và giới hạn | Widget riêng: `Align`, `ConstrainedBox`, `SizedBox` | Chuỗi `Modifier`: `wrapContentSize`, `widthIn`, `size` | Thuộc tính XML: `layout_gravity`, `maxWidth` |
| Đo chỗ cấp cho component | `LayoutBuilder` | `BoxWithConstraints` | Custom `View`/`onSizeChanged` |
| Cấp cửa sổ | `MediaQuery.sizeOf` + mốc tự định nghĩa | `currentWindowAdaptiveInfo().windowSizeClass` | `WindowMetricsCalculator`, thư mục `res/layout-sw600dp` |
| Scaffold list-detail dựng sẵn | Không có trong framework (`flutter_adaptive_scaffold` đã ngừng phát triển) | `ListDetailPaneScaffold` | `SlidingPaneLayout` |

Khác biệt lớn nhất so với Compose: mỗi ràng buộc là **một widget bọc ngoài** thay vì một mắt xích `Modifier`; thứ tự lồng widget đóng vai trò thứ tự `Modifier`.

## Khi nào nên và không nên dùng

**Nên:**

- Dùng widget tự co giãn (`Expanded`/`Flexible`, `Wrap`, `GridView` với `MaxCrossAxisExtent`) trước khi nghĩ tới breakpoint; breakpoint chỉ cần khi **cấu trúc** đổi.
- Dùng `MediaQuery.sizeOf` (hoặc `widthOf`) ở widget gốc của màn hình cho quyết định một/hai pane, loại thanh điều hướng.
- Dùng `LayoutBuilder` cho component tái sử dụng ở nhiều chỗ có độ rộng khác nhau.
- Giới hạn bề rộng nội dung đọc (văn bản, form) trên màn rộng bằng `ConstrainedBox`.

**Không nên:**

- Dùng `LayoutBuilder` cho quyết định cấp cửa sổ: nó chạy build trong layout và phụ thuộc vị trí đặt.
- Dùng `OrientationBuilder` để đổi bố cục cả màn hình, hoặc khoá hướng để khỏi làm bố cục ngang.
- Rải `shrinkWrap: true`, `SizedBox(height: ...)` cố định để chặn lỗi mà không hiểu constraints.

## Sai lầm thường gặp

**1. Kiểm tra "tablet" theo thiết bị thay vì theo cửa sổ.**

```dart
// Sai: dựa vào kích thước màn hình vật lý
final view = View.of(context);
final isTablet = view.physicalSize.shortestSide / view.devicePixelRatio >= 600;
```

Tablet chia đôi màn hình: cửa sổ chỉ rộng 500 nhưng app vẫn dựng hai pane hẹp và overflow. Sửa: phân loại theo `MediaQuery.sizeOf(context).width` như `WindowWidthClass.of`; chỉ app buộc khoá hướng dọc trên foldable mới đọc kích thước vật lý qua `View.of(context).display`.

**2. Dùng `MediaQuery.of(context)` chỉ để lấy kích thước.**

Màn có ô tìm kiếm: bàn phím trượt lên làm `viewInsets` đổi gần như mỗi frame, cả màn rebuild theo, gây giật. Sửa: `sizeOf`, `widthOf`, `viewInsetsOf` đúng thứ cần.

**3. Đặt state chọn ở dưới chỗ rẽ nhánh.**

```dart
// Sai: mỗi nhánh tự giữ selection riêng
twoPanes ? const TwoPaneBooks() : const SinglePaneBooks();
```

Hai widget khác kiểu nên khi đổi nhánh, `State` của nhánh cũ bị `dispose`: xoay tablet là mất sách đang chọn. Sửa: nâng state lên widget nằm trên chỗ rẽ nhánh (lifting state up ở [3.1.1 Stateless and Stateful Widgets](stateless_stateful.md)).

**4. Push route chi tiết ở chế độ một pane.**

Mở foldable khi đang xem chi tiết: route đã push vẫn phủ toàn màn hình, che mất bố cục hai pane bên dưới. Sửa: để bố cục suy ra từ selection như ví dụ thực tế.

**5. Bọc cả `Scaffold` trong `SafeArea`.**

Cả `Scaffold` bị thu vào trong vùng an toàn: dải phía trên `AppBar` và phía dưới `NavigationBar` nằm ngoài `Scaffold` nên lộ nền phía sau thay vì màu của thanh. Sửa: bọc `body`, để `AppBar`, `NavigationBar` tự xử lý vùng an toàn.

**6. Cố định chiều cao khối có chữ.**

```dart
// Sai: chữ phóng 200% bị cắt
SizedBox(height: 48, child: Text(book.title));
```

Sửa: bỏ chiều cao cố định, dùng `ConstrainedBox(constraints: BoxConstraints(minHeight: 48))` nếu cần vùng chạm tối thiểu, và kiểm thử với cỡ chữ lớn nhất.

## Lịch sử phát triển

- **Flutter 1.0 (12/2018):** box constraints, `Flex` với `Expanded`/`Flexible`, `Stack`, `Wrap`, `LayoutBuilder`, `MediaQuery`, `SafeArea` đã có; mô hình một lượt được chọn từ đầu để layout nhanh với cây sâu.
- **Flutter 2.0 (3/2021) và 2.10 (2/2022):** web rồi Windows lên stable (macOS, Linux ở 3.0, 5/2022), nên adaptive thành yêu cầu thật. 2.10 cũng thêm `MediaQueryData.displayFeatures` (PR flutter/flutter#92906) cho bản lề và nếp gập; 3.0 có `DisplayFeatureSubScreen` để dialog tránh bản lề.
- **Flutter 3.10 (5/2023):** `MediaQuery` thành `InheritedModel` với accessor theo khía cạnh (`sizeOf`, `paddingOf`…), vì `MediaQuery.of` làm cả cây rebuild mỗi khi bàn phím bật hay bất kỳ thuộc tính nào đổi.
- **Flutter 3.16 (11/2023):** `TextScaler` thay `textScaleFactor` (deprecated) để chuẩn bị cho phóng chữ phi tuyến của Android 14.
- **Flutter 3.27 (12/2024):** `Row`, `Column`, `Flex` có tham số `spacing`, thay pattern chèn `SizedBox` giữa các con.
- **2025:** package `flutter_adaptive_scaffold` (publisher flutter.dev) bị đánh dấu discontinued; hướng còn lại là tự dựng bằng `MediaQuery`, `LayoutBuilder` và widget Material.
- **Flutter 3.35 (8/2025):** thêm `MediaQuery.widthOf`/`heightOf`, để widget chỉ phụ thuộc chiều rộng không rebuild khi chiều cao đổi (vd thanh hệ thống ẩn hiện).
- **Flutter 3.47 (8/2026) và 3.50 (11/2026):** 3.47 phát hành package `material_ui`, `cupertino_ui`; 3.50 stable gắn `@Deprecated` cho `package:flutter/material.dart` và `package:flutter/cupertino.dart`. Widget layout nền tảng ở lại `package:flutter/widgets.dart`; chi tiết ở [3.2.1 Material 3 and Cupertino Styling](../styling/material_cupertino_styling.md).

## Kết nối hệ thống

**Tiên quyết:**

- [3.1.1 Stateless and Stateful Widgets](stateless_stateful.md): widget là cấu hình, lifting state up.
- [3.1.2 InheritedWidget](inherited_widget.md): vì sao `MediaQuery.sizeOf` rebuild ít hơn `of`.

**Liên quan:**

- [1.2.3 Control Flow and Patterns](../../session_01/dart/control_flow_patterns.md): `switch` expression với relational pattern để phân loại breakpoint.
- [3.2.1 Material 3 and Cupertino Styling](../styling/material_cupertino_styling.md): phong cách theo platform, `VisualDensity` trong `ThemeData`.
- [3.2.3 Localization and Internationalization](../styling/localization_i18n.md): RTL đảo trục chính của `Row`, chữ dài hơn khi dịch làm lộ lỗi overflow.
- [Layout and View](../../../../knowledge/android/docs/jetpack_compose_ui/layout_and_view.md) (Android): constraints, window size class và `BoxWithConstraints` trong Compose.

**Học tiếp:**

- [2.2.2 DevTools and Debugging](../../session_02/tooling/devtools_debugging.md): Layout Explorer để xem constraints.
- [8.1.1 GoRouter and Navigator 2.0](../../session_08/navigation/go_router_navigator2.md): URL và deep link cho màn master-detail.
- [10.1.2 Build, Layout and Paint Pipeline](../../session_10/internals/render_pipeline.md): RenderObject, relayout boundary, intrinsic.
- [11.1.2 Widget Testing and Golden Tests](../../session_11/testing/widget_golden_testing.md): kiểm thử bố cục ở nhiều kích thước và cỡ chữ.

## Developer Curiosity Checklist

- Một `Text` dài trong `Row` được đo với constraints gì ở lượt đầu, và tại sao điều đó gây overflow?
- `Expanded` và `Flexible` khác nhau ở dòng nào trong `_constraintsForFlexChild`?
- Khi nào `LayoutBuilder` và `MediaQuery.sizeOf` cho hai con số khác nhau, và bạn tin con số nào cho quyết định nào?
- Trong ví dụ master-detail, điều gì xảy ra với sách đang chọn nếu `_selectedBookId` nằm trong `BookList`?
- Vì sao nên bọc `SafeArea` quanh `body` của `Scaffold` thay vì bọc cả `Scaffold`?

## Tham khảo

- [Understanding constraints](https://docs.flutter.dev/ui/layout/constraints): quy tắc constraints, tight/loose/unbounded, 29 ví dụ, cách đọc `performLayout`.
- [Adaptive and responsive design](https://docs.flutter.dev/ui/adaptive-responsive), [General approach](https://docs.flutter.dev/ui/adaptive-responsive/general), [SafeArea and MediaQuery](https://docs.flutter.dev/ui/adaptive-responsive/safearea-mediaquery), [Large screens and foldables](https://docs.flutter.dev/ui/adaptive-responsive/large-screens), [User input and accessibility](https://docs.flutter.dev/ui/adaptive-responsive/input), [Capabilities and policies](https://docs.flutter.dev/ui/adaptive-responsive/capabilities), [Automatic platform adaptations](https://docs.flutter.dev/ui/adaptive-responsive/platform-adaptations), [Best practices](https://docs.flutter.dev/ui/adaptive-responsive/best-practices).
- API: [BoxConstraints](https://api.flutter.dev/flutter/rendering/BoxConstraints-class.html), [Flex](https://api.flutter.dev/flutter/widgets/Flex-class.html), [Expanded](https://api.flutter.dev/flutter/widgets/Expanded-class.html), [Flexible](https://api.flutter.dev/flutter/widgets/Flexible-class.html), [LayoutBuilder](https://api.flutter.dev/flutter/widgets/LayoutBuilder-class.html), [MediaQuery](https://api.flutter.dev/flutter/widgets/MediaQuery-class.html), [SafeArea](https://api.flutter.dev/flutter/widgets/SafeArea-class.html), [SingleChildScrollView](https://api.flutter.dev/flutter/widgets/SingleChildScrollView-class.html), [SliverGridDelegateWithMaxCrossAxisExtent](https://api.flutter.dev/flutter/rendering/SliverGridDelegateWithMaxCrossAxisExtent-class.html), [TextScaler](https://api.flutter.dev/flutter/painting/TextScaler-class.html), [DisplayFeatureSubScreen](https://api.flutter.dev/flutter/widgets/DisplayFeatureSubScreen-class.html), [PopScope](https://api.flutter.dev/flutter/widgets/PopScope-class.html).
- Source framework (Flutter 3.50.0): [rendering/flex.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/rendering/flex.dart) (`_computeSizes`, `_constraintsForNonFlexChild`, `_debugCheckConstraints`), [widgets/layout_builder.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/widgets/layout_builder.dart), [widgets/media_query.dart](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/lib/src/widgets/media_query.dart).
- Sample chính chủ: [examples/api LayoutBuilder](https://github.com/flutter/flutter/blob/3.50.0/packages/flutter/examples/api/lib/widgets/layout_builder/layout_builder.0.dart). Trong [flutter/samples](https://github.com/flutter/samples) (nhánh `main`):
  - `compass_app`: [activity_entry.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/activities/widgets/activity_entry.dart) (dòng `Row` có `Expanded`, mục 4), [results_screen.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/results/widgets/results_screen.dart) và [result_card.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/results/widgets/result_card.dart) (lưới điểm đến, mục 7), [dimens.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/core/themes/dimens.dart) (`Dimens.of` theo `MediaQuery.sizeOf`), [activities_screen.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/activities/widgets/activities_screen.dart) (thanh đáy `_BottomArea`, mục 8).
  - `navigation_and_routing`: [data/](https://github.com/flutter/samples/tree/main/navigation_and_routing/lib/src/data), [widgets/book_list.dart](https://github.com/flutter/samples/blob/main/navigation_and_routing/lib/src/widgets/book_list.dart), [screens/book_details.dart](https://github.com/flutter/samples/blob/main/navigation_and_routing/lib/src/screens/book_details.dart), [screens/author_details.dart](https://github.com/flutter/samples/blob/main/navigation_and_routing/lib/src/screens/author_details.dart) (ví dụ master-detail); [screens/scaffold.dart](https://github.com/flutter/samples/blob/main/navigation_and_routing/lib/src/screens/scaffold.dart) (scaffold điều hướng adaptive bằng package `adaptive_navigation`).
  - `material_3_demo`: [lib/src/home.dart](https://github.com/flutter/samples/blob/main/material_3_demo/lib/src/home.dart), [lib/src/constants.dart](https://github.com/flutter/samples/blob/main/material_3_demo/lib/src/constants.dart) (đổi `NavigationBar` sang `NavigationRail` theo mốc chiều rộng, mục 9).
  - `desktop_photo_search`: [lib/src/widgets/split.dart](https://github.com/flutter/samples/blob/main/desktop_photo_search/material/lib/src/widgets/split.dart), [unsplash_search_content.dart](https://github.com/flutter/samples/blob/main/desktop_photo_search/material/lib/src/widgets/unsplash_search_content.dart) (split view kéo được).
  - `platform_design` (`Switch.adaptive`).
- [Material 3: window size classes](https://m3.material.io/foundations/layout/applying-layout/window-size-classes).
- [Migrate to standalone material_ui and cupertino_ui packages](https://docs.flutter.dev/release/breaking-changes/material-ui-and-cupertino-ui).
- [flutter_adaptive_scaffold (discontinued)](https://pub.dev/packages/flutter_adaptive_scaffold).
- [Android 16 behavior changes: large screen orientation and resizability](https://developer.android.com/about/versions/16/behavior-changes-16).
