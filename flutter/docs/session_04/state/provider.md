---
id: flutter.state.provider
title: Provider
summary: Provider là package bọc InheritedWidget. Nó đặt một object vào một nhánh của cây widget và quản lý vòng đời của object đó (tạo lazy khi có người đọc lần đầu, dispose khi nhánh rời cây). Widget con cháu lấy object theo kiểu, và tự chọn có đăng ký rebuild hay không bằng watch, read hoặc select. Bài giải thích cơ chế InheritedProvider, cách đọc giá trị, ProxyProvider, và cách dùng provider làm dependency injection như sample compass_app.
status: published
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 27 phút
tags: [flutter, session-04, state-management, provider, change-notifier, dependency-injection, inherited-widget, rebuild]
prerequisites: [flutter.widgets.inherited_widget, flutter.widgets.stateless_stateful]
related: [flutter.async.streams, flutter.async.futures_async_await, flutter.dart.classes_mixins_sealed, flutter.styling.material_cupertino]
learning_outcomes:
  - Giải thích được provider dựng trên InheritedWidget thế nào, gồm việc InheritedProvider tạo giá trị lazy, nối Listenable vào cơ chế notify bằng markNeedsNotifyDependents, và context.select đăng ký aspect để chỉ rebuild khi giá trị chọn ra thay đổi.
  - Phân biệt được context.watch, context.read, context.select, Consumer và Selector, và biết khi nào dùng từng cách.
  - Phân biệt được ChangeNotifierProvider(create) với ChangeNotifierProvider.value về quyền sở hữu object và việc dispose.
  - Áp dụng được MultiProvider, ProxyProvider và ChangeNotifierProxyProvider để làm dependency injection theo tầng như compass_app, gồm đổi cấu hình local/remote và thay bằng fake trong test.
  - Debug được ProviderNotFoundException, lỗi gọi read trong build hoặc watch ngoài build, provider đặt sai tầng và lỗi dùng nhầm .value.
knowledge_gap: >
  Không hiểu provider thì chỉ học thuộc "watch để rebuild, read để gọi hàm" mà không giải thích được vì sao
  màn hình được push không thấy provider của màn trước, vì sao ViewModel bị dispose hai lần hoặc không bao giờ được dispose,
  vì sao context.select trên một List không làm widget rebuild, hay vì sao đăng ký AuthRepositoryRemote rồi đọc AuthRepository
  lại báo ProviderNotFoundException. Ở tầng kiến trúc, thiếu kiến thức này khiến repository bị tạo rải rác trong widget,
  không đổi được giữa dữ liệu local và remote, và test phải gọi server thật.
---

# Provider

## Vấn đề cần giải quyết

Ở [4.1.1 ChangeNotifier and ValueNotifier](changenotifier_valuenotifier.md), state được gom vào một object `ChangeNotifier` (ViewModel) và UI lắng nghe nó bằng `ListenableBuilder`. Còn lại ba câu hỏi mà `ChangeNotifier` không tự trả lời:

1. **Ai tạo object, và ai dispose nó?** State dùng chung (người dùng đang đăng nhập, danh sách yêu thích) cần sống lâu hơn một màn hình, nhưng vẫn phải được `dispose` khi không còn ai dùng, nếu không listener và subscription bị rò rỉ.
2. **Widget ở sâu lấy object bằng cách nào?** Truyền qua constructor là prop drilling, vấn đề mà [3.1.2 InheritedWidget](../../session_03/widgets/inherited_widget.md) đã nêu. Còn tự viết `InheritedNotifier` thì mỗi kiểu dữ liệu cần một class với một hàm `of()` riêng:

```dart
// Tự viết cho từng kiểu: FavoritesScope, AuthScope, SettingsScope...
class FavoritesScope extends InheritedNotifier<Favorites> {
  const FavoritesScope({super.key, required super.notifier, required super.child});

  static Favorites of(BuildContext context) =>
      context.dependOnInheritedWidgetOfExactType<FavoritesScope>()!.notifier!;
}
// Còn phải tự giữ Favorites trong một State, tự gọi dispose(),
// và không có cách nào rebuild chỉ khi "một phần" của Favorites đổi.
```

3. **Các tầng nối với nhau thế nào?** Repository cần service (API client, database), ViewModel cần repository. Mỗi ViewModel tự `new` repository thì không đổi được giữa dữ liệu thật và local, test không thay được bằng bản giả. Android có Hilt; framework Flutter không có DI chuẩn.

Package `provider` gom cả ba việc: đặt object vào cây kèm vòng đời, cho con cháu lấy theo kiểu với mức rebuild chọn được, và nối các object phụ thuộc nhau. Hướng dẫn kiến trúc chính thức của Flutter dùng nó cho dependency injection.

## Sau khi học xong

- Giải thích được provider dựng trên InheritedWidget thế nào, gồm việc InheritedProvider tạo giá trị lazy, nối Listenable vào cơ chế notify bằng markNeedsNotifyDependents, và context.select đăng ký aspect để chỉ rebuild khi giá trị chọn ra thay đổi.
- Phân biệt được context.watch, context.read, context.select, Consumer và Selector, và biết khi nào dùng từng cách.
- Phân biệt được ChangeNotifierProvider(create) với ChangeNotifierProvider.value về quyền sở hữu object và việc dispose.
- Áp dụng được MultiProvider, ProxyProvider và ChangeNotifierProxyProvider để làm dependency injection theo tầng như compass_app, gồm đổi cấu hình local/remote và thay bằng fake trong test.
- Debug được ProviderNotFoundException, lỗi gọi read trong build hoặc watch ngoài build, provider đặt sai tầng và lỗi dùng nhầm .value.

## Provider là gì?

`provider` là package bọc `InheritedWidget`. Nó đặt một object vào một nhánh của cây widget và **quản lý vòng đời** của object đó: tạo lazy khi có người đọc lần đầu, dispose khi nhánh rời cây. Widget con cháu lấy object **theo kiểu**, và tự chọn có đăng ký rebuild hay không bằng `watch`, `read` hoặc `select`.

**Mental model: bảng tin của 3.1.2, có thêm người giữ kho.** Người giữ kho chỉ mang đồ ra khi có người hỏi lần đầu (lazy), gọi báo những ai trong sổ khi món đồ tự thay đổi (`notifyListeners`), và dọn đồ khi nhánh bị gỡ (`dispose`). Người đọc chọn: đọc và ký sổ (`watch`), đọc lướt (`read`), hoặc ký sổ chỉ cho một dòng cụ thể (`select`).

## Cách hoạt động

Bài dùng package `provider` 6.1.5+1 (bản mới nhất trên pub.dev, phát hành 8/2025). Ví dụ chuyển thể từ [flutter/samples](https://github.com/flutter/samples), vốn import Material bằng `package:material_ui/material_ui.dart` (xem [3.2.1 Material 3 and Cupertino Styling](../../session_03/styling/material_cupertino_styling.md)). `ChangeNotifier` và `Listenable` coi như đã biết từ [4.1.1 ChangeNotifier and ValueNotifier](changenotifier_valuenotifier.md).

```yaml
# pubspec.yaml
dependencies:
  provider: ^6.1.5
```

### 1. Provider<T>: đặt object vào cây, tạo lazy, dispose khi rời cây

Mọi loại provider trong package đều là lớp con của `InheritedProvider<T>`. Dạng đơn giản nhất là `Provider<T>`, nhận ba tham số chính:

| Tham số | Ý nghĩa |
|---|---|
| `create: (context) => T` | Hàm tạo object. Mặc định chỉ chạy **lần đầu có người đọc**, không chạy lúc provider được gắn vào cây |
| `dispose: (context, value) {...}` | Chạy khi provider rời cây (unmount), và chỉ chạy nếu object đã từng được tạo |
| `lazy: false` | Ép tạo object ngay lần build đầu của provider |

Provider tìm theo **kiểu chính xác** giống như `InheritedWidget`. `Provider(create: (_) => DestinationRepositoryRemote(...))` đăng ký kiểu `DestinationRepositoryRemote`, nên `context.read<DestinationRepository>()` không tìm thấy nó. Muốn đọc theo interface thì phải khai báo kiểu interface, bằng `Provider<DestinationRepository>(...)` hoặc ép `as DestinationRepository` trong `create` như compass_app.

`Provider<T>` **không lắng nghe** object, nên dành cho object không phát thông báo thay đổi: service, repository, use case. Đặt `Listenable`/`Stream` vào nó bị chặn ở bản debug (lỗi 7 ở "Sai lầm thường gặp").

Bên trong `create`, `context` là context của chính provider, nên gọi `context.read()` để lấy các provider **phía trên** nó. Đây là cách nối phụ thuộc đơn giản nhất.

#### Ví dụ: use case của compass_app chỉ được tạo khi màn hình cần

**Bài toán**: compass_app (app lên kế hoạch chuyến đi) có `BookingCreateUseCase` cần ba repository. Nó chỉ dùng ở màn tạo chuyến đi, nên không cần tạo nó (và ba repository) lúc app khởi động.

**Luồng chạy**:

1. `MultiProvider` ở gốc gắn các provider vào cây. Chưa object nào được tạo.
2. Người dùng mở màn tạo chuyến đi. Builder của route gọi `context.read<BookingCreateUseCase>()`.
3. Provider của use case thấy giá trị chưa có, nên gọi `create`. Trong `create`, `context.read()` hỏi lần lượt ba repository phía trên. Repository nào chưa có thì được tạo ngay lúc đó, cũng theo kiểu lazy.
4. Lần đọc sau trả lại đúng instance đã tạo.
5. Khi `MultiProvider` rời cây (app đóng, hoặc test kết thúc), mỗi provider đã tạo object sẽ gọi `dispose` của nó.

```mermaid
sequenceDiagram
    participant Root as MultiProvider
    participant UC as "Provider BookingCreateUseCase"
    participant Repo as "Provider các Repository"
    participant Route as "GoRoute builder"
    Root->>UC: (1) mount, chưa tạo gì
    Route->>UC: (2) context.read
    UC->>Repo: (3) create gọi context.read x3
    Repo-->>UC: tạo repository lazy rồi trả về
    UC-->>Route: (3) BookingCreateUseCase mới
    Route->>UC: (4) đọc lại, cùng instance
    Root->>UC: (5) unmount, gọi dispose nếu có
```

```dart
// lib/config/dependencies.dart (compass_app)
import 'package:provider/provider.dart';
import 'package:provider/single_child_widget.dart';

List<SingleChildWidget> _sharedProviders = [
  Provider(
    lazy: true, // mặc định đã là lazy; sample ghi rõ cho dễ đọc
    // (3) create chạy lần đầu có người đọc; context.read() lấy provider phía trên.
    create: (context) => BookingCreateUseCase(
      destinationRepository: context.read(),
      activityRepository: context.read(),
      bookingRepository: context.read(),
    ),
  ),
  Provider(
    lazy: true,
    create: (context) => BookingShareUseCase.withSharePlus(),
  ),
];
```

Lấy nguyên từ `compass_app/app/lib/config/dependencies.dart`. Comment là phần thêm.

**Kết quả**: breakpoint trong `create` không dừng lúc app khởi động, chỉ dừng một lần khi mở màn tạo chuyến đi. Kiểu của `context.read()` không cần ghi vì Dart suy ra từ kiểu tham số constructor (`required DestinationRepository destinationRepository`).

### 2. ChangeNotifierProvider: create hay .value

`ChangeNotifierProvider<T extends ChangeNotifier>` kế thừa `ListenableProvider`: khi giá trị được tạo, nó `addListener` lên object; khi rời cây, nó `removeListener`. Thứ duy nhất `ChangeNotifierProvider` thêm vào so với `ListenableProvider` là tự gọi `dispose()` của object.

Hai constructor khác nhau ở **quyền sở hữu**:

| | `ChangeNotifierProvider(create: ...)` | `ChangeNotifierProvider.value(value: ...)` |
|---|---|---|
| Ai tạo object | Provider, lazy, đúng một lần | Bên ngoài tạo sẵn rồi đưa vào |
| Ai dispose | Provider, khi rời cây | **Không ai**. Bên tạo phải tự dispose |
| Khi widget cha build lại | `create` không chạy lại, object được giữ | Nếu `value` là instance khác (`!=`), dependent được báo và provider chuyển sang lắng nghe object mới |
| Dùng khi | Provider là chủ của object | Object đã có chủ: phần tử của một list, object tạo ở `main`, object truyền sang route mới |

Quy tắc ngắn: **tạo mới thì dùng `create`, đưa vào object có sẵn thì dùng `.value`.** Làm ngược lại là một trong những lỗi phổ biến nhất (xem "Sai lầm thường gặp").

#### Ví dụ: danh sách yêu thích dùng chung cho hai màn hình

**Bài toán**: sample `testing_app` có màn Home (100 mục, mỗi mục có nút tim) và màn Favorites (các mục đã thả tim). Hai màn là hai trang riêng trên cùng một `Navigator` (GoRouter, `/favorites_page` là route con của `/`), nhưng cùng phải thấy một danh sách yêu thích.

**Luồng chạy**:

1. `ChangeNotifierProvider<Favorites>` đặt **phía trên** `MaterialApp.router`. Mọi route nằm dưới `Navigator` của `MaterialApp` nên đều nhìn thấy nó.
2. Lần đầu một `ItemTile` gọi `context.watch<Favorites>()`, provider gọi `create` để tạo `Favorites`, rồi gọi `addListener` lên object đó (`startListening`).
3. Người dùng bấm tim. `add()` sửa list rồi gọi `notifyListeners()`.
4. Listener của provider không rebuild ngay: nó đánh dấu element của provider là dirty và ghi nhớ "cần báo dependent" (chi tiết ở Deep Dive).
5. Ở frame kế tiếp, provider build lại và gọi `notifyClients`. Mọi widget đã `watch` nhận `didChangeDependencies` rồi build lại.
6. App đóng, provider rời cây. Nó gỡ listener rồi gọi `Favorites.dispose()`.

```mermaid
sequenceDiagram
    participant Tile as ItemTile
    participant P as "ChangeNotifierProvider Favorites"
    participant F as Favorites
    Tile->>P: (2) context.watch, ký sổ dependent
    P->>F: (2) create rồi addListener
    Tile->>F: (3) add(itemNo)
    F->>P: (4) notifyListeners gọi markNeedsNotifyDependents
    Note over P: (5) frame sau, build rồi notifyClients
    P->>Tile: (5) didChangeDependencies, rebuild
    P->>F: (6) unmount, removeListener rồi dispose
```

```dart
// lib/models/favorites.dart (testing_app)
import 'package:material_ui/material_ui.dart'; // ChangeNotifier được export lại qua đây

class Favorites extends ChangeNotifier {
  final List<int> _favoriteItems = [];

  List<int> get items => _favoriteItems;

  void add(int itemNo) {
    _favoriteItems.add(itemNo);
    notifyListeners(); // (3)
  }

  void remove(int itemNo) {
    _favoriteItems.remove(itemNo);
    notifyListeners();
  }
}

// lib/main.dart (testing_app)
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';
import 'package:provider/provider.dart';

class TestingApp extends StatelessWidget {
  const TestingApp({super.key});

  @override
  Widget build(BuildContext context) {
    // (1) Đặt trên MaterialApp, nên route Home và route Favorites đều thấy.
    return ChangeNotifierProvider<Favorites>(
      create: (context) => Favorites(), // (2) tạo lazy; (6) tự dispose khi rời cây
      child: MaterialApp.router(
        title: 'Testing Sample',
        theme: ThemeData(colorSchemeSeed: Colors.blue),
        routerConfig: router(), // GoRouter có route '/' và '/favorites_page'
      ),
    );
  }
}
```

Chuyển thể từ `testing_app/lib/models/favorites.dart` và `testing_app/lib/main.dart`. Phần thêm: comment, và bỏ `visualDensity` khỏi `ThemeData` cho gọn.

**Kết quả**: thả tim "Item 3" ở Home thì Favorites có "Item 3"; bỏ tim ở Favorites thì quay lại Home thấy icon viền rỗng. Dời `ChangeNotifierProvider` xuống **bên trong** builder của route Home thì mở Favorites ném `ProviderNotFoundException`, vì trang Favorites là anh em của trang Home dưới `Navigator`, không phải con cháu (lỗi 5).

### 3. Đọc giá trị: watch, read, select, Consumer, Selector

Có năm cách đọc. Tất cả đều quy về `Provider.of<T>(context, listen: ...)`, cộng với một cơ chế lọc rebuild:

| Cách đọc | Đăng ký rebuild | Gọi ở đâu | Ghi chú |
|---|---|---|---|
| `context.watch<T>()` | Có, mỗi khi `T` báo đổi | `build`, `didChangeDependencies` | Bằng `Provider.of<T>(context)` |
| `context.read<T>()` | Không | Callback sự kiện, `initState`, `create` của provider khác | Bằng `Provider.of<T>(context, listen: false)` |
| `context.select<T, R>((T t) => r)` | Có, nhưng chỉ khi `r` mới **khác** `r` cũ (so sánh sâu với list/map/set) | Chỉ trong `build` | Lọc ở tầng `InheritedElement`, không tạo widget mới |
| `Consumer<T>(builder: (context, value, child) => ...)` | Có | Trong cây widget | Tạo một `BuildContext` mới bên dưới, nên chỉ phần `builder` rebuild. Tham số `child` giữ nguyên subtree không phụ thuộc `T` |
| `Selector<T, R>(selector: ..., builder: ...)` | Có, rồi lọc theo `R` | Trong cây widget | Dạng widget của `select`, có thêm `shouldRebuild` để tự so sánh |

Hai quy tắc cần nhớ, giống hệt quy tắc dependOn/get ở 3.1.2:

- **Giá trị dùng để vẽ UI thì phải đăng ký** (`watch`, `select`, `Consumer`, `Selector`). Nếu không, UI hiển thị giá trị cũ.
- **Giá trị chỉ dùng khi một hành động xảy ra thì dùng `read` ngay trong callback.** `read` trong `build` rồi giữ kết quả cho `onPressed` vẫn chạy, nhưng tài liệu provider khuyên tránh: khi refactor, ai đó sẽ dùng chính biến đó để vẽ UI mà quên đổi sang `watch`.

So với Compose: `watch` gần giống `collectAsStateWithLifecycle()`, `read` gần giống gọi hàm ViewModel trong `onClick`, `select` gần giống `map().distinctUntilChanged()` trên Flow. Khác ở chỗ provider lọc lúc **notify**, trong `InheritedElement`, không tạo luồng dữ liệu mới.

#### Ví dụ: chỉ rebuild đúng mục vừa thả tim

**Bài toán**: trong `testing_app`, mỗi `ItemTile` gọi `context.watch<Favorites>()`, nên thả tim một mục làm **mọi** `ItemTile` đang hiển thị build lại, dù mỗi mục chỉ cần biết "mình có trong danh sách không".

**Luồng chạy**:

1. Trong `build`, `ItemTile` gọi `context.select((Favorites f) => f.items.contains(itemNo))`. Hàm chọn chạy ngay một lần và trả về `false`.
2. `select` đăng ký `ItemTile` làm dependent kèm một **aspect**: closure "chạy lại hàm chọn với giá trị mới, rồi so với `false`" (chi tiết ở Deep Dive).
3. Người dùng thả tim mục 7. `Favorites.notifyListeners()` khiến provider báo các dependent.
4. Với từng dependent, provider chạy aspect. `ItemTile(7)` thấy `true != false` nên được `didChangeDependencies` và build lại. Các `ItemTile` khác vẫn ra `false`, không bị đánh dấu, không build lại.
5. Nút tim dùng `context.read<Favorites>()` trong `onPressed`, nên bản thân lần đọc này không đăng ký gì.

```mermaid
flowchart TD
    A["(1) ItemTile.build gọi select"] --> B["(2) Ký sổ dependent kèm aspect"]
    C["(3) Favorites.notifyListeners"] --> D{"(4) Aspect: giá trị chọn ra có khác không?"}
    B --> D
    D -->|"Khác, ItemTile 7"| E["didChangeDependencies, rebuild"]
    D -->|"Giống, ItemTile khác"| F["Bỏ qua"]
    G["(5) onPressed gọi read"] --> C
```

```dart
// lib/screens/home.dart (testing_app), bản dùng select
class ItemTile extends StatelessWidget {
  final int itemNo;

  const ItemTile(this.itemNo, {super.key});

  @override
  Widget build(BuildContext context) {
    // (1)(2) Chỉ đăng ký một bool, không đăng ký cả Favorites.
    final isFavorite = context.select((Favorites f) => f.items.contains(itemNo));

    return ListTile(
      leading: CircleAvatar(
        backgroundColor: Colors.primaries[itemNo % Colors.primaries.length],
      ),
      title: Text('Item $itemNo', key: Key('text_$itemNo')),
      trailing: IconButton(
        key: Key('icon_$itemNo'),
        icon: Icon(isFavorite ? Icons.favorite : Icons.favorite_border),
        onPressed: () {
          // (5) Hành động: đọc một lần, không đăng ký.
          final favorites = context.read<Favorites>();
          isFavorite ? favorites.remove(itemNo) : favorites.add(itemNo); // (3)
        },
      ),
    );
  }
}

// lib/screens/favorites.dart (testing_app), dùng Consumer
class FavoritesPage extends StatelessWidget {
  const FavoritesPage({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Favorites')), // không rebuild khi Favorites đổi
      body: Consumer<Favorites>(
        builder: (context, value, child) => value.items.isNotEmpty
            ? ListView.builder(
                itemCount: value.items.length,
                itemBuilder: (context, index) => FavoriteItemTile(value.items[index]),
              )
            : const Center(child: Text('No favorites added.')),
      ),
    );
  }
}
```

Chuyển thể từ `testing_app/lib/screens/home.dart` và `favorites.dart`. Sample gốc dùng `context.watch<Favorites>()` trong `ItemTile` và hiện `SnackBar` sau khi bấm. Bản dùng `select` là phần thêm để minh hoạ. `FavoritesPage` giữ nguyên cách dùng `Consumer` của sample, chỉ lược bớt padding.

**Kết quả**: bật "Track widget rebuilds" trong DevTools ([2.2.2 DevTools and Debugging](../../session_02/tooling/devtools_debugging.md)). Bản `watch` build lại mọi `ItemTile` đang hiển thị mỗi lần thả tim; bản `select` chỉ build lại mục vừa bấm. Ở `FavoritesPage`, `AppBar` không build lại vì chỉ `builder` của `Consumer` là dependent. Hàm chọn phải trả về giá trị như `bool`; trả về chính `f.items` thì widget **không bao giờ** rebuild (lỗi 6).

### 4. MultiProvider và ProxyProvider: nối các object phụ thuộc nhau

**`MultiProvider`** chỉ là cú pháp: `MultiProvider(providers: [A, B, C], child: app)` tương đương lồng `A(child: B(child: C(child: app)))` (nhờ package `nested`). Vì vậy **thứ tự trong list là thứ tự trên/dưới**: provider đứng sau đọc được provider đứng trước, ngược lại thì ném `ProviderNotFoundException`.

`context.read()` trong `create` chỉ đọc **một lần**. Nếu B cần cập nhật mỗi khi A thay đổi (A notify, hoặc A bị thay instance), dùng **ProxyProvider**:

| Loại | Khi A đổi thì làm gì |
|---|---|
| `ProxyProvider<A, B>(update: (context, a, previous) => B(...))` | Gọi `update`. Nếu trả về instance khác `previous` thì dispose bản cũ (nếu có `dispose`) và báo dependent của B |
| `ChangeNotifierProxyProvider<A, B>(create: ..., update: (context, a, b) => b!..cậpNhật(a))` | `create` tạo B **một lần**. `update` nhận B cũ, cập nhật nó theo A, rồi trả về **chính nó**. B tự `notifyListeners` khi state của nó đổi. Provider tự dispose B khi rời cây |
| `ProxyProvider2` … `ProxyProvider6` | Như trên, với 2 đến 6 phụ thuộc |

Với `ChangeNotifierProxyProvider`, đừng tạo B mới trong `update`: state của B sẽ mất mỗi lần A đổi. Tài liệu của provider khuyên "`create` một lần, `update` thì sửa".

#### Ví dụ: hồ sơ người dùng tự tải lại khi đăng nhập hoặc đăng xuất

**Bài toán**: trong compass_app, `AuthRepository` là `ChangeNotifier` và gọi `notifyListeners()` sau khi đăng nhập hoặc đăng xuất. Ta muốn một `UserProfileViewModel` dùng chung cho mọi màn hình, tự tải hồ sơ khi đăng nhập và tự xoá khi đăng xuất.

**Luồng chạy**:

1. Trong `MultiProvider`, `ChangeNotifierProxyProvider<AuthRepository, UserProfileViewModel>` đứng **sau** `AuthRepository` và `UserRepository`.
2. Lần đầu có người đọc, provider gọi `create` (lấy `UserRepository` bằng `context.read()`), rồi **gọi `update` ngay sau đó**. Trong `update`, provider đọc `AuthRepository` theo cách có đăng ký: proxy là dependent của `AuthRepository`.
3. `update` gọi `onAuthChanged(auth)`. Hàm này `await auth.isAuthenticated`, rồi tải hồ sơ qua `UserRepository` và `notifyListeners()`.
4. Người dùng đăng xuất. `AuthRepository.notifyListeners()` báo các dependent, trong đó có element của proxy.
5. Proxy build lại và gọi `update(context, auth, profile)`, trả về **cùng instance** nên provider không báo gì thêm. `onAuthChanged` thấy `false`, xoá `_user` và `notifyListeners()`; widget đang `watch` hồ sơ build lại.

```mermaid
sequenceDiagram
    participant Auth as "AuthRepository (ChangeNotifier)"
    participant Proxy as ChangeNotifierProxyProvider
    participant VM as UserProfileViewModel
    participant UI as "Widget watch VM"
    Proxy->>VM: (2) create rồi update lần đầu
    Proxy->>Auth: (2) đọc có đăng ký, proxy là dependent
    VM->>VM: (3) onAuthChanged tải hồ sơ
    VM->>UI: (3) notifyListeners
    Auth->>Proxy: (4) logout gọi notifyListeners
    Proxy->>VM: (5) update cùng instance, gọi onAuthChanged
    VM->>UI: (5) xoá hồ sơ, notifyListeners
```

```dart
// lib/ui/profile/user_profile_viewmodel.dart (phần thêm, dùng class của compass_app)
import 'package:flutter/foundation.dart';

class UserProfileViewModel extends ChangeNotifier {
  UserProfileViewModel({required UserRepository userRepository})
      : _userRepository = userRepository;

  final UserRepository _userRepository;
  bool? _wasAuthenticated;
  bool _disposed = false;
  User? _user;

  User? get user => _user;

  // (3)(5) Gọi từ update của proxy. Hàm await trước khi notify,
  // nên không bao giờ notifyListeners đồng bộ trong lúc provider đang build.
  Future<void> onAuthChanged(AuthRepository auth) async {
    final authenticated = await auth.isAuthenticated;
    if (_disposed || authenticated == _wasAuthenticated) return;
    _wasAuthenticated = authenticated;

    if (!authenticated) {
      _user = null; // (5)
      notifyListeners();
      return;
    }
    final result = await _userRepository.getUser();
    if (_disposed) return; // tránh notify sau dispose (xem 4.1.1)
    if (result case Ok<User>(:final value)) {
      _user = value;
      notifyListeners(); // (3)
    }
  }

  @override
  void dispose() {
    _disposed = true;
    super.dispose();
  }
}

// lib/config/dependencies.dart: thêm vào cuối providersRemote (phần thêm)
ChangeNotifierProxyProvider<AuthRepository, UserProfileViewModel>( // (1)
  create: (context) => UserProfileViewModel(userRepository: context.read()), // (2)
  update: (context, auth, profile) => profile!..onAuthChanged(auth), // (2)(5) cùng instance
),
```

`AuthRepository`, `UserRepository`, `User`, `Result`/`Ok` là class có thật của compass_app (`data/repositories/auth/auth_repository.dart`, `data/repositories/user/user_repository.dart`, `utils/result.dart`). `UserProfileViewModel` và dòng proxy là phần thêm để minh hoạ. Sample gốc tải hồ sơ trong `HomeViewModel`, không dùng ProxyProvider.

**Kết quả**: đăng nhập thì widget hiện tên người dùng, đăng xuất thì tên biến mất mà không màn hình nào phải tự "xoá hồ sơ". Log trong `update` cho thấy nó chạy ngay sau `create`, rồi mỗi lần `AuthRepository` notify, và **không** chạy khi chính `UserProfileViewModel` notify.

### 5. FutureProvider và StreamProvider

Hai provider này đưa giá trị **hiện tại** của một `Future` hoặc `Stream` vào cây. Kiến thức nền nằm ở [1.3.1 Futures and async/await](../../session_01/async/futures_async_await.md) và [1.3.2 Streams](../../session_01/async/streams.md).

- `initialData` **bắt buộc** (từ provider 5.0), nên dependent luôn có giá trị để vẽ trước khi `Future` hoàn tất hoặc `Stream` phát phần tử đầu.
- Có lỗi mà không truyền `catchError` thì provider chỉ `FlutterError.reportError`, giá trị giữ nguyên; muốn biến lỗi thành state thì truyền `catchError: (context, error) => ...`.
- `StreamProvider` subscribe khi có người đọc lần đầu, `cancel` khi rời cây. Phần tử mới được so với giá trị cũ bằng `==` (hoặc `updateShouldNotify`); khác thì dependent được báo.

Chúng hợp với giá trị đơn giản, chỉ đọc (cấu hình tải một lần, trạng thái kết nối, người dùng hiện tại từ stream xác thực). Cần loading/error/retry hoặc hành động từ UI thì bọc vào ViewModel `ChangeNotifier`.

#### Ví dụ: đồng hồ dùng chung cho các nhãn "cập nhật x phút trước"

**Bài toán**: nhiều widget hiện "cập nhật 3 phút trước" và phải tự đổi theo thời gian. Mỗi widget tự tạo `Timer` thì tốn và lệch nhau; một stream phát `DateTime` mỗi phút đặt ở gốc là đủ.

**Luồng chạy**:

1. `StreamProvider<DateTime>` có `initialData` là thời điểm hiện tại, nên nhãn vẽ được ngay.
2. Lần đầu một nhãn `watch`, provider subscribe vào `Stream.periodic`.
3. Mỗi phút stream phát `DateTime` mới. Giá trị khác giá trị cũ nên các nhãn build lại.
4. Provider rời cây thì subscription bị cancel.

```mermaid
sequenceDiagram
    participant Label as UpdatedAgoLabel
    participant SP as "StreamProvider DateTime"
    participant S as Stream.periodic
    SP-->>Label: (1) initialData
    Label->>SP: (2) watch lần đầu
    SP->>S: (2) listen
    S-->>SP: (3) DateTime mới mỗi phút
    SP->>Label: (3) báo dependent, rebuild
    SP->>S: (4) unmount, cancel
```

```dart
// lib/main.dart
StreamProvider<DateTime>(
  initialData: DateTime.now(), // (1)
  create: (_) => Stream.periodic(const Duration(minutes: 1), (_) => DateTime.now()), // (2)(3)
  child: const MyApp(),
);

// lib/widgets/updated_ago_label.dart
class UpdatedAgoLabel extends StatelessWidget {
  const UpdatedAgoLabel({super.key, required this.updatedAt});

  final DateTime updatedAt;

  @override
  Widget build(BuildContext context) {
    final now = context.watch<DateTime>(); // (3) rebuild mỗi phút
    final minutes = now.difference(updatedAt).inMinutes;
    return Text(minutes < 1 ? 'vừa cập nhật' : 'cập nhật $minutes phút trước');
  }
}
```

Tình huống trung tính, viết cho bài này.

**Kết quả**: mọi nhãn đổi cùng lúc mỗi phút, app chỉ có một timer. Vì tra cứu theo kiểu, nhiều provider cùng kiểu (`DateTime`, `int`, `String`) thì widget chỉ thấy cái gần nhất; khi đó nên bọc giá trị vào kiểu riêng (`class Clock`).

## Deep Dive: bên trong InheritedProvider

Phần này đọc source provider 6.1.5+1 (`lib/src/inherited_provider.dart`, `provider.dart`, `listenable_provider.dart`, `proxy_provider.dart`, `selector.dart`) để giải thích vì sao các quy tắc ở trên đúng. Các hook của `InheritedElement` được override ở đây (`updateDependencies`, `setDependencies`, `notifyDependent`, `notifyClients`) đã giới thiệu ở [3.1.2 InheritedWidget](../../session_03/widgets/inherited_widget.md).

### Ba lớp: widget, InheritedWidget, InheritedElement

```text
InheritedProvider<T>                 (SingleChildStatelessWidget, cái bạn viết)
  └─ build ra _InheritedProviderScope<T?>   (một InheritedWidget, updateShouldNotify luôn false)
        └─ element: _InheritedProviderScopeElement<T?>   (InheritedElement, giữ giá trị)
              └─ _DelegateState: _CreateInheritedProviderState (create/update/dispose)
                                 hoặc _ValueInheritedProviderState (.value)
```

- **Giá trị sống trong element, không sống trong widget.** Widget provider bị tạo lại mỗi lần cha build, nhưng element giữ `_value` cũ, nên `create` không chạy lại và viết `ChangeNotifierProvider(create: ...)` ngay trong `build` vẫn an toàn.
- **Key tra cứu là `_InheritedProviderScope<T?>`.** `Provider.of<T>` gọi `getElementForInheritedWidgetOfExactType<_InheritedProviderScope<T?>>()`, một lần đọc map O(1) như 3.1.2 đã mô tả. Nếu `listen: true`, nó gọi thêm `dependOnInheritedWidgetOfExactType` để ký sổ. Không tìm thấy, và `T` không nullable, thì ném `ProviderNotFoundException`. Kiểu là kiểu **chính xác**, nên `AuthRepositoryRemote` khác `AuthRepository`.
- **Từ provider 6.0**, key dùng `T?` cho cả hai trường hợp, nên `Provider<Model>` và `Provider<Model?>` không còn là hai provider khác nhau. Đọc `context.watch<Model?>()` khi không có provider thì trả về `null` thay vì ném lỗi.

### Lazy: giá trị được tạo trong getter

Ở lần đọc đầu tiên, getter `value` của `_CreateInheritedProviderState` gọi `create(element)`, rồi `update` nếu có (ProxyProvider), rồi `startListening(element, value)` nếu provider có hàm này. `build()` của element chỉ chạm vào `value` khi `lazy == false`. Đó là toàn bộ cơ chế lazy.

Khi `create` đang chạy, element bật một khoá debug: gọi `context.watch()` trong `create` bị chặn với lỗi "Tried to listen to an InheritedWidget in a life-cycle that will never be called again", vì `create` chỉ chạy một lần nên không xử lý được lần thay đổi sau. Trong `create` chỉ dùng `read`; cần cập nhật theo phụ thuộc thì dùng ProxyProvider.

### Vì sao updateShouldNotify luôn trả về false

Với `InheritedWidget` thường, dependent chỉ được báo khi **cha build lại** và tạo widget mới. `ChangeNotifier` thay đổi mà không có ai build lại cha cả. Provider giải bài này bằng một đường khác:

1. `ListenableProvider._startListening` gọi `value.addListener(element.markNeedsNotifyDependents)`.
2. `markNeedsNotifyDependents()` gọi `markNeedsBuild()` lên element của provider và bật cờ `_shouldNotifyDependents`.
3. Ở frame sau, `build()` của element thấy cờ đang bật, nên gọi `notifyClients(widget)`. Cơ chế notify chuẩn của `InheritedElement` chạy, rồi gọi `notifyDependent` cho từng dependent.

Vì đường notify đi qua `build`, nhiều lần `notifyListeners()` trong cùng một frame chỉ gây **một** lượt rebuild cho dependent. `updateShouldNotify` trả về `false` để đường "cha build lại" thông thường không báo thừa. Trường hợp `.value` nhận instance mới thì `update()` của element tự so sánh (`willUpdateDelegate`: `!=` hoặc `updateShouldNotify` bạn truyền vào) rồi tự gọi `notifyClients`.

### select: aspect là một closure

`context.select` tính `selected = selector(value)`, rồi gọi `dependOnInheritedElement(element, aspect: closure)`. Closure đó trả về `!DeepCollectionEquality().equals(selector(newValue), selected)`. Element của provider override hai hàm:

- `updateDependencies` gom các closure vào một `_Dependency` cho mỗi dependent. Nó lên lịch một microtask để lần `build` sau của dependent **xoá và gom lại** từ đầu. Nhờ vậy, mỗi lần build có danh sách selector mới với giá trị `selected` mới. Nếu dependent từng gọi `watch` (aspect `null`), nó được đánh dấu "đăng ký tất cả" và từ đó luôn được báo.
- `notifyDependent` bỏ qua dependent đã dirty (đằng nào nó cũng build lại). Với các dependent còn lại, nó chạy từng closure, gặp closure trả về `true` thì gọi `didChangeDependencies()`.

```mermaid
flowchart TD
    N["(1) ChangeNotifier.notifyListeners"] --> M["(2) markNeedsNotifyDependents, markNeedsBuild"]
    M --> B["(3) Frame sau: element.build gọi notifyClients"]
    B --> D{"Dependent đăng ký kiểu gì?"}
    D -->|"watch, Consumer"| R["didChangeDependencies, rebuild"]
    D -->|"select"| S{"Chạy closure: giá trị chọn ra khác?"}
    S -->|"Khác"| R
    S -->|"Giống"| K["Bỏ qua"]
```

Hệ quả: hàm chọn chạy ở **mỗi lần notify** cho mọi dependent dùng `select`, nên phải rẻ và không có side effect (gọi `read`/`watch`/`select` bên trong bị assert chặn). So sánh là **sâu** giữa giá trị mới và giá trị đã lưu, nên một list bị sửa tại chỗ luôn "bằng" chính nó (lỗi 6).

`Selector` widget đi theo một đường khác. Nó `watch` cả provider (dependent "đăng ký tất cả"), nhưng trong `build` nó so giá trị chọn ra với giá trị cũ, rồi trả lại **widget đã cache** nếu không đổi. `Selector` vẫn build, nhưng subtree của `builder` thì không. `context.select` chặn sớm hơn, ở tầng `notifyDependent`.

### ProxyProvider: update chạy khi nào

Trong ProxyProvider, `update` đọc phụ thuộc bằng `Provider.of(context)` (có đăng ký), nên element của proxy là dependent của phụ thuộc. Khi phụ thuộc báo đổi, element của proxy nhận `didChangeDependencies`, bật cờ `_isBuildFromExternalSources` và build lại. Lúc đó `_CreateInheritedProviderState.build` gọi `update(element, _value)`. Nếu giá trị trả về khác giá trị cũ, provider gỡ listener cũ, gọi `dispose` cho giá trị cũ và báo dependent của proxy. Nếu trả về cùng instance (dạng `ChangeNotifierProxyProvider`), nó không làm gì thêm. Cờ này tồn tại để lần build do chính `markNeedsNotifyDependents` gây ra **không** gọi `update` thừa.

## Ví dụ thực tế

### Bài toán chính: dependency injection theo tầng trong compass_app

compass_app là sample đi kèm hướng dẫn [docs.flutter.dev/app-architecture](https://docs.flutter.dev/app-architecture); trang case study về dependency injection viết rằng các team ở Google khuyên dùng `package:provider` cho DI. App dùng provider có kỷ luật:

- **Service và repository** được đăng ký bằng provider ở gốc, theo kiểu interface.
- **ViewModel không nằm trong provider.** Nó được tạo ở builder của route bằng `context.read()` rồi truyền cho màn hình qua constructor; màn hình lắng nghe bằng `ListenableBuilder` (4.1.1).
- **Hai cấu hình**, mỗi cấu hình một entry point: `providersLocal` (dữ liệu local, luôn đăng nhập) và `providersRemote` (gọi server).

**Luồng chạy**:

1. `main_development.dart` gọi `runApp(MultiProvider(providers: providersLocal, child: MainApp()))`. `main_staging.dart` dùng `providersRemote`. Phần còn lại của app không biết đang chạy cấu hình nào.
2. `MainApp.build` gọi `context.read()` để lấy `AuthRepository` và đưa vào `router(...)`. GoRouter dùng nó làm `refreshListenable`.
3. Người dùng mở `/search`. Builder của route tạo `SearchFormViewModel(continentRepository: context.read(), itineraryConfigRepository: context.read())`. `ContinentRepositoryLocal` được tạo lazy lúc này, và nó lại `read` `LocalDataService`.
4. ViewModel được truyền cho `SearchFormScreen` qua constructor; màn hình không biết gì về provider.
5. Màn Home dùng `HomeScreenContainer` (`StatefulWidget`): tạo `HomeViewModel` trong `initState` bằng `context.read<...>()`, gọi `dispose()` trong `dispose`.
6. Người dùng đăng xuất. `AuthRepositoryRemote` gọi `notifyListeners()`. GoRouter (đang lắng nghe qua `refreshListenable`) chạy `_redirect`. Hàm này đọc `context.read<AuthRepository>().isAuthenticated` và chuyển sang `/login`.

```mermaid
sequenceDiagram
    participant Main as "main_development / main_staging"
    participant MP as "MultiProvider (providersLocal / Remote)"
    participant App as MainApp
    participant Route as "GoRoute builder"
    participant VM as ViewModel
    participant Screen as "Screen (ListenableBuilder)"
    Main->>MP: (1) chọn list provider
    App->>MP: (2) read AuthRepository cho router
    Route->>MP: (3) read repository, tạo lazy
    Route->>VM: (3) new ViewModel
    Route->>Screen: (4) truyền VM qua constructor
    Screen->>VM: (5) lắng nghe, Container dispose khi rời cây
    MP-->>App: (6) AuthRepository notify, redirect về login
```

```dart
// lib/config/dependencies.dart (compass_app, rút gọn)
List<SingleChildWidget> get providersRemote {
  return [
    Provider(create: (context) => AuthApiClient()),
    Provider(create: (context) => ApiClient()),
    Provider(create: (context) => SharedPreferencesService()),
    // AuthRepository là ChangeNotifier, nên dùng ChangeNotifierProvider; ép kiểu về interface.
    ChangeNotifierProvider(
      create: (context) => AuthRepositoryRemote(
        authApiClient: context.read(),
        apiClient: context.read(),
        sharedPreferencesService: context.read(),
      ) as AuthRepository,
    ),
    Provider(
      create: (context) =>
          ContinentRepositoryRemote(apiClient: context.read()) as ContinentRepository,
    ),
    Provider.value(
      value: ItineraryConfigRepositoryMemory() as ItineraryConfigRepository,
    ),
    // ... Destination, Activity, Booking, User repository cùng mẫu
    ..._sharedProviders,
  ];
}

List<SingleChildWidget> get providersLocal {
  return [
    // .value: object tạo sẵn, provider không dispose nó (bản dev không giữ tài nguyên gì).
    ChangeNotifierProvider.value(value: AuthRepositoryDev() as AuthRepository),
    Provider.value(value: LocalDataService()),
    Provider(
      create: (context) =>
          ContinentRepositoryLocal(localDataService: context.read()) as ContinentRepository,
    ),
    // ... các repository Local khác
    ..._sharedProviders,
  ];
}

// lib/main_development.dart (compass_app)
void main() {
  Logger.root.level = Level.ALL;
  runApp(MultiProvider(providers: providersLocal, child: const MainApp())); // (1)
}

// lib/main.dart (compass_app)
class MainApp extends StatelessWidget {
  const MainApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      theme: AppTheme.lightTheme,
      darkTheme: AppTheme.darkTheme,
      themeMode: ThemeMode.system,
      routerConfig: router(context.read()), // (2) AuthRepository không bao giờ đổi instance
    );
  }
}

// lib/routing/router.dart (compass_app, rút gọn)
GoRouter router(AuthRepository authRepository) => GoRouter(
  initialLocation: Routes.home,
  redirect: _redirect,
  refreshListenable: authRepository, // (6)
  routes: [
    GoRoute(
      path: Routes.home,
      builder: (context, state) {
        final logoutViewModel = LogoutViewModel(
          authRepository: context.read(),
          itineraryConfigRepository: context.read(),
        );
        return HomeScreenContainer(logoutViewModel: logoutViewModel);
      },
      routes: [
        GoRoute(
          path: Routes.searchRelative,
          builder: (context, state) {
            final viewModel = SearchFormViewModel( // (3)
              continentRepository: context.read(),
              itineraryConfigRepository: context.read(),
            );
            return SearchFormScreen(viewModel: viewModel); // (4)
          },
        ),
      ],
    ),
  ],
);

Future<String?> _redirect(BuildContext context, GoRouterState state) async {
  final loggedIn = await context.read<AuthRepository>().isAuthenticated; // (6)
  if (!loggedIn) return Routes.login;
  if (state.matchedLocation == Routes.login) return Routes.home;
  return null;
}

// lib/ui/home/widgets/home_screen_container.dart (compass_app)
class _HomeScreenContainerState extends State<HomeScreenContainer> {
  late final HomeViewModel _viewModel;

  @override
  void initState() {
    super.initState();
    // (5) read trong initState hợp lệ: không đăng ký, chỉ lấy dependency một lần.
    _viewModel = HomeViewModel(
      bookingRepository: context.read<BookingRepository>(),
      userRepository: context.read<UserRepository>(),
    );
  }

  @override
  Widget build(BuildContext context) =>
      HomeScreen(viewModel: _viewModel, logoutViewModel: widget.logoutViewModel);

  @override
  void dispose() {
    _viewModel.dispose(); // (5) ViewModel không nằm trong provider nên tự dispose
    super.dispose();
  }
}
```

Chuyển thể từ `compass_app/app/lib/config/dependencies.dart`, `main_development.dart`, `main.dart`, `routing/router.dart` và `ui/home/widgets/home_screen_container.dart`. Code được rút gọn: bỏ bớt repository, localization, các route khác và `debugLogDiagnostics`. Comment là phần thêm.

Ba chi tiết đáng để ý:

- `MainApp.build` gọi `context.read()` **trong `build`**, thường là dấu hiệu lỗi. Ở đây nó chạy đúng vì instance `AuthRepository` không bao giờ bị thay; thứ thay đổi là *state bên trong* nó, và GoRouter tự lắng nghe qua `refreshListenable`. Cũng vì `read` không đăng ký, `MainApp` không build lại khi `AuthRepository` notify, nên `GoRouter` không bị tạo lại. Đây là ngoại lệ, không phải mẫu để chép.
- ViewModel không nằm trong provider, nên provider **không dispose** nó. Builder của route có thể chạy lại, và `LoginScreen` của sample xử lý ViewModel mới bằng `didUpdateWidget`. ViewModel giữ tài nguyên cần dọn thì tạo trong `StatefulWidget` như `HomeScreenContainer`.
- Ép `as AuthRepository` là bắt buộc. Thiếu nó, provider đăng ký kiểu `AuthRepositoryRemote`, và mọi `context.read<AuthRepository>()` đều ném `ProviderNotFoundException`.

**Kết quả**: chạy `flutter run --target lib/main_development.dart` thì app dùng dữ liệu JSON trong `assets/` và luôn ở trạng thái đăng nhập. Chạy `--target lib/main_staging.dart` thì cùng UI đó gọi server thật. Không một ViewModel hay màn hình nào phải sửa.

### Bài toán 2: thay dependency bằng fake trong widget test

compass_app test màn hình bằng cách **truyền thẳng ViewModel có fake repository qua constructor** (`test/ui/home/widgets/home_screen_test.dart`), không qua provider: giữ provider ở "composition root" thì phần lớn test không cần biết provider tồn tại. Chỉ widget tự `read` từ cây (như `HomeScreenContainer`) mới cần provider trong test, và "override" chỉ là đặt provider chứa fake phía trên nó:

```dart
// test/ui/home/widgets/home_screen_container_test.dart (phần thêm)
testWidgets('HomeScreenContainer lấy repository từ provider', (tester) async {
  await testApp( // helper của compass_app: MaterialApp + localization + InheritedGoRouter
    tester,
    MultiProvider(
      providers: [
        // Khai báo kiểu interface rõ ràng; .value vì test sở hữu các fake này.
        Provider<BookingRepository>.value(value: FakeBookingRepository()..createBooking(kBooking)),
        Provider<UserRepository>.value(value: FakeUserRepository()),
      ],
      child: HomeScreenContainer(
        logoutViewModel: LogoutViewModel(
          authRepository: FakeAuthRepository(),
          itineraryConfigRepository: FakeItineraryConfigRepository(),
        ),
      ),
    ),
    goRouter: MockGoRouter(),
  );
  await tester.pumpAndSettle();

  expect(find.text("NAME's Trips"), findsOneWidget); // tên từ FakeUserRepository
});
```

Các fake, `kBooking`, `MockGoRouter` và `testApp` có sẵn trong `compass_app/app/testing/`; bản thân test này là phần thêm, phép kiểm `"NAME's Trips"` lấy từ `home_screen_test.dart`. `testing_app` làm tương tự trong `test/home_test.dart`: mỗi test bọc `MaterialApp.router` bằng một `ChangeNotifierProvider<Favorites>(create: ...)` mới, nên bắt đầu với danh sách rỗng.

### Bài toán 3: state cục bộ cho một màn hình

Không phải provider nào cũng nằm ở gốc. Màn chỉnh sửa hồ sơ có `ProfileFormViewModel` mà nhiều widget con cần đọc thì đặt `ChangeNotifierProvider(create: (_) => ProfileFormViewModel(...))` ở **đầu màn đó**: ViewModel được tạo khi vào màn, dispose khi rời màn, không mang dữ liệu cũ sang lần mở sau. Vòng đời này gần với `by viewModels()` theo màn hình trên Android; khác ở chỗ Flutter không cần cơ chế giữ ViewModel qua configuration change, vì xoay màn hình không tạo lại cây widget.

## So sánh với các cách tiếp cận khác

| Tiêu chí | `InheritedNotifier` tự viết | `provider` | Hilt (Android) |
|---|---|---|---|
| Tra cứu | Theo kiểu, O(1) | Theo kiểu, O(1), qua `InheritedWidget` | Đồ thị sinh lúc build (Dagger), tra cứu lúc chạy rất rẻ |
| Phát hiện thiếu dependency | Lúc chạy | **Lúc chạy** (`ProviderNotFoundException`) | **Lúc build** (lỗi biên dịch "missing binding") |
| Phạm vi (scope) | Vị trí trong cây | Vị trí trong cây: gốc là toàn app, đầu route là một màn | Component: `SingletonComponent`, `ActivityRetainedComponent`, `ViewModelComponent`… |
| Vòng đời | Tự quản lý trong `State` | `create` lazy, `dispose` khi rời cây | Theo component, ViewModel sống qua thay đổi cấu hình |
| Rebuild chọn lọc | Không có sẵn | `select`, `Selector`, `Consumer` | Không phải việc của Hilt (thuộc Compose/Flow) |
| Thay bằng fake trong test | Đặt scope khác phía trên | Đặt provider chứa fake phía trên | `@TestInstallIn`, `@UninstallModules` |

So với [Hilt](../../../../knowledge/android/docs/session_07/design_pattern/di/hilt.md), provider đơn giản hơn nhiều (không codegen, không annotation, scope là vị trí trong cây), đổi lại **lỗi chỉ lộ ra lúc chạy**, ở đúng màn hình đọc dependency đó. [4.2.2 Riverpod](riverpod.md) ra đời phần lớn để giải bài này: provider không phụ thuộc `BuildContext`. [4.2.3 BLoC and Cubit](bloc_cubit.md) dùng lại provider bên dưới (`BlocProvider`, `RepositoryProvider`) nhưng thay `ChangeNotifier` bằng luồng event → state. Bảng chọn giải pháp nằm ở [tổng quan Session 04](../index.md).

## Khi nào nên và không nên dùng

**Nên dùng khi:**

- App theo kiến trúc MVVM của docs.flutter.dev (ViewModel `ChangeNotifier`, repository, service), nơi provider được dùng và khuyên dùng.
- Cần dependency injection đơn giản: đổi cấu hình local/remote, thay bằng fake trong test, không muốn codegen.
- State dùng chung trong một nhánh cây (toàn app, một nhóm màn, một màn nhiều widget con) và cần rebuild chọn lọc.
- Team mới với Flutter: API nhỏ, dựa trên `InheritedWidget` sẵn có.

**Không nên, hoặc cần cân nhắc khi:**

- State chỉ thuộc một widget (trạng thái mở/đóng, text đang nhập). `setState` hoặc một `ValueNotifier` cục bộ là đủ, xem [3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md).
- Logic không có `BuildContext` cần đọc state (một service chạy nền, một isolate). Provider gắn chặt với cây widget, Riverpod hợp hơn.
- Đồ thị phụ thuộc lớn, có tham số, cần cache theo khoá, tự huỷ khi không ai dùng, tính lại khi phụ thuộc đổi. ProxyProvider làm được nhưng rối; đây là thế mạnh của Riverpod.
- Cần luồng sự kiện truy vết được và kiểm soát concurrency (debounce, huỷ request cũ): BLoC (4.2.3) có `EventTransformer`.
- Muốn lỗi thiếu dependency hiện lúc build. Provider chỉ báo lúc chạy.

Về bảo trì: provider 6.1.5+1 (8/2025) hỗ trợ Dart `>=2.12.0 <4.0.0`, các bản gần đây chỉ sửa lỗi, và tác giả (Remi Rousselet) hiện tập trung vào Riverpod. Package ổn định, vẫn là nền của hướng dẫn kiến trúc chính thức, nhưng không nên chờ tính năng mới.

## Sai lầm thường gặp

### 1. ProviderNotFoundException vì context nằm phía trên provider

```dart
// SAI: context của build này là cha của Provider, nên không thấy Provider.
@override
Widget build(BuildContext context) {
  return ChangeNotifierProvider(
    create: (_) => ProfileFormViewModel(),
    child: Text(context.watch<ProfileFormViewModel>().displayName), // ném lỗi
  );
}
```

Lỗi lộ ra là "Could not find the correct Provider<ProfileFormViewModel> above this ProfileScreen Widget". Sửa bằng `builder` (có từ 4.1) để lấy context mới bên dưới provider, hoặc tách phần con thành widget riêng:

```dart
return ChangeNotifierProvider(
  create: (_) => ProfileFormViewModel(),
  builder: (context, child) => Text(context.watch<ProfileFormViewModel>().displayName),
);
```

Thông báo lỗi của package còn nêu hai tình huống khác: vừa thêm provider vào `main.dart` rồi hot reload (`main()` không chạy lại, cần hot restart), và provider nằm ở route khác (lỗi 5). Nguyên nhân thứ tư thông báo không nhắc: kiểu không khớp, đăng ký `AuthRepositoryRemote` nhưng đọc `AuthRepository`; sửa bằng cách khai báo kiểu interface ở provider.

### 2. read trong build cho giá trị dùng để vẽ

```dart
// SAI: chỉ đọc một lần; Favorites đổi thì icon không đổi.
final favorites = context.read<Favorites>();
return Icon(favorites.items.contains(itemNo) ? Icons.favorite : Icons.favorite_border);
```

Không lỗi nào được báo, UI chỉ đứng yên ở giá trị cũ (từ provider 5.0, assert chặn `read` trong `build` đã bị gỡ). Sửa: vẽ thì dùng `watch`/`select`, `read` chỉ trong callback. Ngoại lệ là object không bao giờ đổi instance, như `router(context.read())` của compass_app.

### 3. watch trong callback hoặc initState

```dart
onPressed: () => context.watch<Favorites>().add(itemNo), // SAI
```

Bản debug báo "Tried to listen to a value exposed with provider, from outside of the widget tree". Trong `initState`, chính Flutter assert vì `dependOnInheritedWidgetOfExactType` bị gọi trước khi `initState` chạy xong. Sửa: dùng `read` trong callback và `initState`; cần phản ứng khi phụ thuộc đổi thì dùng `didChangeDependencies` hoặc ProxyProvider.

### 4. Nhầm create và .value

```dart
// SAI 1: .value với instance mới trong build.
// Mỗi lần cha build lại thì có một Favorites mới: mất state, object cũ không bao giờ được dispose.
ChangeNotifierProvider.value(value: Favorites(), child: const FavoritesPage());

// SAI 2: create với object đã có chủ (vd phần tử lấy từ list hoặc từ route trước).
// Khi provider rời cây, nó gọi dispose() trên object vẫn đang được nơi khác dùng.
ChangeNotifierProvider(create: (_) => existingViewModel, child: const DetailPage());
```

Lỗi thứ hai lộ ra muộn: ở màn trước, lần dùng tiếp theo (vd `notifyListeners()`) báo "A ... was used after being disposed" ([4.1.1](changenotifier_valuenotifier.md)). Sửa theo quy tắc ở phần 2; truyền một `ChangeNotifier` sang route mới bằng `Navigator.push` thì dùng `.value`.

### 5. Provider đặt sai tầng

- **Quá thấp**: đặt provider trong `builder` của route A rồi đọc ở route B push sau đó. B là anh em của A dưới `Navigator`, nên không thấy provider. State dùng cho nhiều route phải đặt **phía trên** `MaterialApp`/`Navigator`, hoặc phía trên một `ShellRoute` nếu chỉ một nhóm route dùng ([8.1.1 GoRouter and Navigator 2.0](../../session_08/navigation/go_router_navigator2.md)).
- **Quá cao**: đặt state của một form ở gốc app: mở lại màn vẫn thấy dữ liệu cũ, object không bao giờ được dispose. State của một màn đặt ở đầu màn đó.

### 6. select trả về object bị sửa tại chỗ

```dart
// SAI: f.items luôn là cùng một List; add() sửa nó tại chỗ.
final items = context.select((Favorites f) => f.items);
```

Widget **không bao giờ rebuild**: `select` lưu tham chiếu tới list rồi so sánh sâu "cũ" với "mới", mà hai cái là cùng một object đã bị sửa, nên luôn bằng nhau. `Selector` cũng vậy. Sửa theo một trong hai cách: chọn ra giá trị bất biến (`f.items.length`, `f.items.contains(id)`, `List.unmodifiable(f.items)`), hoặc để model thay list mới mỗi lần đổi (`_items = [..._items, id]`). Nguyên tắc về giá trị bất biến và `==` ở [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md).

### 7. Dùng Provider<T> cho ChangeNotifier

`Provider<Favorites>(create: (_) => Favorites())` ném lỗi ở bản debug: "Tried to use Provider with a subtype of Listenable/Stream". Lỗi này cố ý: `Provider` không lắng nghe nên UI không bao giờ cập nhật, và `dispose()` của notifier không được gọi. Sửa bằng `ChangeNotifierProvider` (hoặc `StreamProvider` cho `Stream`). Chỉ tắt kiểm tra bằng `Provider.debugCheckInvalidValueType = null` khi thật sự muốn inject object đó mà không lắng nghe.

## Lịch sử phát triển

- **10/2018, provider 1.0.0**: Remi Rousselet phát hành package, dưới dạng một lớp mỏng trên `InheritedWidget`. Lý do: tự viết `InheritedWidget` cho mỗi kiểu dữ liệu tốn nhiều boilerplate và không quản lý vòng đời. Các bản 1.x thêm `Consumer`, `MultiProvider`, `StreamProvider` và (1.6) `ChangeNotifierProvider`.
- **5/2019, provider 2.0** và **Google I/O 2019**: bản 2.0 chuẩn hoá cặp constructor "constructor mặc định tự tạo object (tham số lúc đó tên `builder`), `.value` cho object có sẵn", tách rõ quyền sở hữu. Cùng tháng, phiên "Pragmatic State Management in Flutter" ở Google I/O 2019 giới thiệu provider làm điểm khởi đầu được khuyên cho state management. Trang "Simple app state management" trên docs.flutter.dev dạy `ChangeNotifierProvider` + `Consumer` từ đó tới nay.
- **6/2019, provider 3.0**: thêm `ProxyProvider`/`ChangeNotifierProxyProvider` (dựng object phụ thuộc provider khác mà không mất tính reactive) và `FutureProvider`; `Provider` ném lỗi khi dùng với `Listenable`/`Stream` để chặn lỗi UI không cập nhật.
- **12/2019, provider 4.0**: tạo object **lazy** theo mặc định, đổi tên `builder` thành `create` (và `update` cho ProxyProvider), đổi `ProviderNotFoundError` thành `ProviderNotFoundException`, `Selector` so sánh sâu collection. Lazy giúp app không tạo object khi chưa ai dùng.
- **5/2020, provider 4.1**: thêm `context.watch`, `context.read`, `context.select` và tham số `builder`. Lý do: `Provider.of<T>(context, listen: false)` dài và dễ quên `listen`, còn `Selector` thì dài dòng cho một phép chọn đơn giản.
- **3/2021, provider 5.0**: null safety. `initialData` của `FutureProvider`/`StreamProvider` thành bắt buộc, và các assert "cứng" chặn `watch`/`read` trong một số ngữ cảnh bị gỡ.
- **8/2021, provider 6.0**: `Provider<T>` và `Provider<T?>` không còn là hai provider khác nhau; đọc `watch<T?>()` khi không có provider trả về `null`. Lý do theo CHANGELOG: tránh lỗi hay gặp khi khai báo `Model?` mà đọc `Model`, và giúp codebase lớn chuyển dần sang null safety.
- **11/2023, provider 6.1**: tích hợp extension cho Flutter DevTools để xem cây provider và giá trị của chúng.
- **Từ 2024**: hướng dẫn [app-architecture](https://docs.flutter.dev/app-architecture) và sample compass_app dùng provider cho dependency injection, kèm nhận định các team ở Google khuyên dùng `package:provider` cho việc này. Các bản 6.1.2 đến 6.1.5+1 (2024–2025) chỉ sửa lỗi (vd `Selector` không rebuild khi `builder` phụ thuộc InheritedWidget khác, đọc nhầm giá trị của provider khác).

## Kết nối hệ thống

**Tiên quyết:**

- [3.1.2 InheritedWidget](../../session_03/widgets/inherited_widget.md): tra cứu theo kiểu O(1), dependOn/get, `updateShouldNotify`, aspect; provider bọc đúng cơ chế này.
- [3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md): `BuildContext` là `Element`, `initState`/`didChangeDependencies`/`dispose`.
- [4.1.1 ChangeNotifier and ValueNotifier](changenotifier_valuenotifier.md): `ChangeNotifier`, dùng sau dispose, ViewModel MVVM và `Command` của compass_app.

**Liên quan:**

- [Session 04: tổng quan](../index.md): ephemeral state và app state, bảng chọn giải pháp state management.
- [4.2.2 Riverpod](riverpod.md): cùng tác giả, provider không phụ thuộc `BuildContext`, lỗi thiếu provider bị loại bỏ.
- [4.2.3 BLoC and Cubit](bloc_cubit.md): `BlocProvider` và `RepositoryProvider` được xây trên package provider.
- [1.3.2 Streams](../../session_01/async/streams.md) và [1.3.1 Futures and async/await](../../session_01/async/futures_async_await.md): nền của `StreamProvider`, `FutureProvider`.
- Android [Hilt](../../../../knowledge/android/docs/session_07/design_pattern/di/hilt.md) và [ViewModel](../../../../knowledge/android/docs/session_06/viewmodel.md): bản tương đương trên Android cho DI và vòng đời của ViewModel.

**Học tiếp:**

- [8.1.1 GoRouter and Navigator 2.0](../../session_08/navigation/go_router_navigator2.md): `refreshListenable`, `redirect`, `ShellRoute` để đặt provider cho một nhóm route.
- [8.2.1 App Architecture and Layers](../../session_08/architecture/app_architecture_layers.md) và [8.2.2 Dependency Injection](../../session_08/architecture/dependency_injection.md): tầng UI/domain/data và các cách DI khác (get_it, injectable).
- [11.1.1 Unit Testing and Mocking](../../session_11/testing/unit_testing_mocking.md) và [11.1.2 Widget Testing and Golden Tests](../../session_11/testing/widget_golden_testing.md): fake, mock và `pumpWidget` với provider.
- [10.2.2 Build Cost Optimization and Const](../../session_10/performance/build_optimization_const.md): đo rebuild để chọn giữa `watch`, `select` và `Consumer`.

## Developer Curiosity Checklist

- Vì sao `_InheritedProviderScope.updateShouldNotify` luôn trả về `false` mà dependent vẫn được báo khi `ChangeNotifier` đổi?
- Gọi `notifyListeners()` ba lần liên tiếp trong một hàm thì widget đang `watch` build lại mấy lần? Vì sao?
- `context.select` và `Selector` cùng tránh rebuild, nhưng chặn ở hai tầng khác nhau. Đó là hai tầng nào?
- Trong `ChangeNotifierProxyProvider`, nếu `update` trả về một instance **mới** mỗi lần thì chuyện gì xảy ra với state và với instance cũ?
- Vì sao compass_app phải viết `as AuthRepository` trong `create`, và vì sao `router(context.read())` trong `build` của `MainApp` không phải lỗi?
- Một ViewModel được truyền từ màn A sang màn B bằng `Navigator.push`. Màn B nên bọc nó bằng `create` hay `.value`? Chọn sai thì lỗi lộ ra ở màn nào?

## Tham khảo

- provider trên pub.dev: <https://pub.dev/packages/provider> (6.1.5+1) và CHANGELOG: <https://pub.dev/packages/provider/changelog>
- Source provider: <https://github.com/rrousselGit/provider/tree/master/packages/provider/lib/src>, gồm `inherited_provider.dart`, `provider.dart`, `listenable_provider.dart`, `change_notifier_provider.dart`, `proxy_provider.dart`, `selector.dart`, `consumer.dart`, `async_provider.dart`
- Flutter docs, Simple app state management: <https://docs.flutter.dev/data-and-backend/state-mgmt/simple>
- Flutter docs, Architecture case study, Dependency injection: <https://docs.flutter.dev/app-architecture/case-study/dependency-injection>
- Flutter docs, Guide to app architecture: <https://docs.flutter.dev/app-architecture>
- flutter/samples, compass_app: <https://github.com/flutter/samples/tree/main/compass_app/app>, gồm `lib/config/dependencies.dart`, `lib/main.dart`, `lib/main_development.dart`, `lib/main_staging.dart`, `lib/routing/router.dart`, `lib/ui/home/widgets/home_screen_container.dart`, `testing/`, `test/ui/home/widgets/home_screen_test.dart`
- flutter/samples, testing_app: <https://github.com/flutter/samples/tree/main/testing_app>, gồm `lib/main.dart`, `lib/models/favorites.dart`, `lib/screens/home.dart`, `lib/screens/favorites.dart`, `test/home_test.dart`
- Flutter API, InheritedElement: <https://api.flutter.dev/flutter/widgets/InheritedElement-class.html>
