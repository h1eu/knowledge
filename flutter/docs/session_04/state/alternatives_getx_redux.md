---
id: flutter.state.alternatives
title: "Alternatives: GetX, Redux, MobX"
summary: GetX, Redux và MobX là ba thư viện state management cộng đồng vẫn gặp nhiều trong code Flutter đang chạy, mỗi thư viện trả lời câu hỏi state nằm đâu, ai được sửa và UI biết thay đổi bằng cách nào theo một mô hình riêng; GetX dùng biến observable tự theo dõi cùng service locator toàn cục, Redux dùng một store đổi qua action và reducer thuần, MobX dùng observable, action, computed sinh bằng codegen. Bài giúp đọc được code cũ, đánh giá tình trạng bảo trì và migrate từng phần sang provider, Riverpod hoặc BLoC.
status: published
difficulty: intermediate
depth: standard
estimated_reading_time: 25 phút
tags: [flutter, session-04, state-management, getx, redux, mobx, migration, legacy-code]
prerequisites: [flutter.session04.overview, flutter.state.changenotifier_valuenotifier, flutter.widgets.inherited_widget, flutter.async.streams]
related: [flutter.state.provider, flutter.state.riverpod, flutter.state.bloc_cubit, flutter.state.rxdart_reactive_streams, flutter.dart.classes_mixins_sealed]
learning_outcomes:
  - Nhận diện được GetX, Redux và MobX trong một codebase qua đoạn code đặc trưng của từng thư viện.
  - Giải thích được mỗi thư viện giữ state ở đâu, thay đổi state bằng gì và báo widget rebuild bằng cơ chế nào.
  - Phân biệt được ưu nhược và tình trạng bảo trì hiện tại của GetX, Redux, MobX để quyết định giữ nguyên hay migrate.
  - Áp dụng được cách migrate từng màn hình sang ChangeNotifier kèm provider, Riverpod hoặc BLoC mà không phải viết lại cả app.
knowledge_gap: >
  Không đọc được GetX, Redux hay MobX thì khi nhận một dự án cũ, lập trình viên sửa bug bằng cách đoán: thêm setState vào chỗ Obx không cập nhật,
  sửa thẳng state trong reducer rồi không hiểu vì sao màn hình đứng yên, hoặc quên chạy build_runner nên file .g.dart lệch với store.
  Họ cũng không có cơ sở để trả lời câu hỏi của team "có nên viết lại không", dễ dẫn tới viết lại cả app tốn hàng tháng thay vì migrate dần từng màn hình.
---

# Alternatives: GetX, Redux, MobX

## Vấn đề cần giải quyết

Các bài trước trong Session 04 dạy những lựa chọn hợp lý cho dự án mới: ChangeNotifier kèm provider theo hướng dẫn chính thức, Riverpod, BLoC. Nhưng phần lớn công việc thực tế là đọc và sửa code đã có. Một codebase Flutter viết từ 2019–2022 rất có thể dùng một trong ba thư viện khác: GetX (rất phổ biến trong các khoá học và dự án outsource), Redux (mang sang từ thế giới React), hoặc MobX (mang sang từ MobX bên JavaScript).

Ba thư viện này giải cùng một bài toán nhưng theo mô hình khác hẳn nhau, nên nếu chỉ biết provider hay BLoC thì đọc code của chúng giống đọc một framework lạ:

```dart
// Ba dòng, ba thư viện. Bạn có biết widget nào rebuild, và vì sao?
Obx(() => Text('Clicks: ${c.count}'));
StoreConnector<SearchState, SearchState>(converter: (store) => store.state, builder: ...);
Observer(builder: (_) => Text(list.itemsDescription));
```

Bài này không dạy sâu từng thư viện. Mục tiêu là: nhận ra thư viện đang dùng, hiểu đủ cơ chế để sửa bug mà không phá luồng dữ liệu, biết tình trạng bảo trì hiện tại, và có lộ trình migrate từng phần khi team quyết định chuyển.

## Sau khi học xong

- Nhận diện được GetX, Redux và MobX trong một codebase qua đoạn code đặc trưng của từng thư viện.
- Giải thích được mỗi thư viện giữ state ở đâu, thay đổi state bằng gì và báo widget rebuild bằng cơ chế nào.
- Phân biệt được ưu nhược và tình trạng bảo trì hiện tại của GetX, Redux, MobX để quyết định giữ nguyên hay migrate.
- Áp dụng được cách migrate từng màn hình sang ChangeNotifier kèm provider, Riverpod hoặc BLoC mà không phải viết lại cả app.

## GetX, Redux và MobX là gì?

GetX, Redux và MobX là ba thư viện state management cộng đồng, mỗi thư viện trả lời ba câu hỏi "state nằm đâu, ai được sửa, UI biết thay đổi bằng cách nào" theo một mô hình riêng: **GetX** dùng biến observable (`.obs`) mà widget `Obx` tự theo dõi, cộng một service locator toàn cục (`Get.put`/`Get.find`); **Redux** dùng một store duy nhất chỉ đổi được bằng cách dispatch action qua reducer thuần; **MobX** dùng observable, action và computed sinh bằng codegen, widget `Observer` tự theo dõi những gì nó đọc.

Mental model: hãy đọc mọi thư viện state management bằng **bốn câu hỏi** ở phần dưới. Khi trả lời được bốn câu đó cho một màn hình, bạn đã hiểu màn hình ấy, bất kể nó viết bằng thư viện nào.

## Cách hoạt động

### Bốn câu hỏi để đọc một thư viện state management

| Câu hỏi | provider + ChangeNotifier | GetX | Redux | MobX |
|---|---|---|---|---|
| 1. State nằm đâu? | Field trong class `ChangeNotifier` | Field `.obs` trong `GetxController` | Một object state bất biến trong `Store` | Field `@observable` trong class `Store` |
| 2. Ai sửa, sửa bằng gì? | Method của ViewModel | Method của controller, gán thẳng vào `.value` | Chỉ reducer, khi nhận action qua `dispatch` | Method `@action` (hoặc setter sinh sẵn) |
| 3. UI biết thay đổi thế nào? | `notifyListeners()` → widget đã `watch` | `Obx` tự ghi nhận biến `.obs` đọc trong builder | Store phát `onChange`; `StoreConnector` so `ViewModel` rồi rebuild | `Observer` tự ghi nhận observable đọc trong builder |
| 4. Dependency lấy từ đâu, khi nào huỷ? | provider theo cây widget, huỷ khi provider rời cây | Registry toàn cục, huỷ theo route của GetX | `StoreProvider` (một `InheritedWidget`), store sống cả app | Tự quản (example dùng provider) |

Cột provider là mốc so sánh; chi tiết của nó ở [4.1.1 ChangeNotifier and ValueNotifier](changenotifier_valuenotifier.md) và [4.2.1 Provider](provider.md). Hai thư viện tự theo dõi (GetX, MobX) cho trải nghiệm gần với Compose: bạn đọc state trong builder là đủ, không cần khai báo phụ thuộc. Redux thì ngược lại, mọi thứ tường minh và đi qua một cửa.

### GetX: observable tự theo dõi và service locator toàn cục

GetX (package `get`) gộp nhiều thứ vào một package: state management (hai kiểu, `GetBuilder` đơn giản và `Obx` reactive), dependency injection, điều hướng không cần `BuildContext`, snackbar/dialog, đa ngôn ngữ, cả HTTP client (`GetConnect`). Bài này chỉ quan tâm phần reactive, vì đó là phần hay gặp nhất.

Dấu hiệu nhận ra GetX trong code:

- `import 'package:get/get.dart';` và `GetMaterialApp` thay cho `MaterialApp`.
- Biến kết thúc bằng `.obs` (`0.obs`, `''.obs`, `<Item>[].obs`), kiểu `RxInt`, `RxList`, `Rx<T>`.
- Widget `Obx(() => ...)`, `GetX<Controller>(...)`, `GetBuilder<Controller>(...)`, hoặc `controller.obx(...)`.
- Class `extends GetxController` / `SuperController` / `GetView<T>`; `Get.put`, `Get.lazyPut`, `Get.find`, class `Bindings`.
- Điều hướng `Get.to(...)`, `Get.toNamed(...)`, `Get.back()`; chuỗi `'key'.tr`.

#### Ví dụ: đếm số lần bấm và chia sẻ bộ đếm giữa hai màn hình

Bài toán: màn hình `Home` có nút tăng bộ đếm và nút mở màn hình `Other`; `Other` hiển thị cùng giá trị đó. Đây chính là "Counter App with GetX" trong README của package, ví dụ mà gần như mọi dự án GetX học theo.

Luồng chạy:

1. `Home.build` gọi `Get.put(Controller())`: GetX đăng ký instance vào registry toàn cục theo kiểu `Controller`.
2. `Obx` build: trước khi gọi builder, nó đặt observer của chính nó vào một biến tĩnh (`RxInterface.proxy`).
3. Builder đọc `c.count` (qua `toString()` trong chuỗi nội suy, tức getter `value`): getter thấy có `proxy` nên đăng ký `Obx` này làm người nghe của `count`. Builder chạy xong, `proxy` được trả lại giá trị cũ.
4. Người dùng bấm nút: `c.increment()` chạy `count++`, tức gán `value` mới.
5. Setter so sánh giá trị cũ và mới; khác nhau thì đẩy giá trị vào stream nội bộ của `count`.
6. `Obx` nhận sự kiện và gọi `setState` của chính nó: chỉ `Obx` (cái `Text` trong `AppBar`) build lại, `Home` thì không.
7. Mở `Other`: `Get.find()` tra registry theo kiểu và trả về đúng instance đã `put` ở bước 1.

```mermaid
sequenceDiagram
    participant H as "Home.build"
    participant R as "Registry toàn cục"
    participant O as "Obx"
    participant C as "count (RxInt)"
    participant X as "Other"
    H->>R: "(1) Get.put(Controller())"
    O->>O: "(2) đặt RxInterface.proxy = observer của Obx"
    O->>C: "(3) đọc value, getter đăng ký Obx làm listener"
    H->>C: "(4) increment(): count++"
    C->>C: "(5) giá trị khác, add vào stream"
    C-->>O: "(6) Obx gọi setState, chỉ Obx rebuild"
    X->>R: "(7) Get.find(), trả về cùng instance"
```

```dart
import 'package:get/get.dart';
import 'package:material_ui/material_ui.dart';

void main() => runApp(GetMaterialApp(home: Home()));

class Controller extends GetxController {
  var count = 0.obs;
  increment() => count++; // (4) (5) setter của RxInt so sánh rồi phát sự kiện
}

class Home extends StatelessWidget {
  @override
  Widget build(context) {
    final Controller c = Get.put(Controller()); // (1) đăng ký vào registry toàn cục

    return Scaffold(
      // (2) (3) Obx ghi nhận count vì builder đọc nó; (6) chỉ Text này rebuild
      appBar: AppBar(title: Obx(() => Text('Clicks: ${c.count}'))),
      body: Center(
        child: ElevatedButton(
          child: Text('Go to Other'),
          onPressed: () => Get.to(Other()), // điều hướng không cần context
        ),
      ),
      floatingActionButton: FloatingActionButton(
        child: Icon(Icons.add),
        onPressed: c.increment,
      ),
    );
  }
}

class Other extends StatelessWidget {
  final Controller c = Get.find(); // (7) lấy lại instance theo kiểu

  @override
  Widget build(context) => Scaffold(body: Center(child: Text('${c.count}')));
}
```

Chuyển thể từ README của `get` 4.7.3, mục "Counter App with GetX"; đổi import sang `package:material_ui/material_ui.dart` theo quy ước Flutter 3.50 ([3.2.1 Material 3 and Cupertino Styling](../../session_03/styling/material_cupertino_styling.md)), phần còn lại giữ nguyên cách viết của README (thiếu `const`, `super.key`, kiểu trả về) vì đó chính là dạng code bạn sẽ gặp.

Kết quả: bấm nút thì tiêu đề tăng; mở `Other` thấy cùng giá trị. Đặt breakpoint trong `Home.build` sẽ thấy nó **không** chạy lại khi bấm nút, chỉ builder của `Obx` chạy.

Hai chi tiết cơ chế cần nhớ khi sửa bug GetX:

- **Chỉ những gì đọc trực tiếp trong builder của `Obx` mới được theo dõi.** Biến đọc trong một widget con có `build` riêng, trong callback `onPressed`, hoặc trong `FutureBuilder` lồng bên trong thì không. Nếu builder không đọc biến `.obs` nào, GetX 4.x ném lỗi "the improper use of a GetX has been detected" ngay lúc build.
- **Setter chỉ phát khi giá trị khác (`==`).** Với `Rx<T>` bọc một object mutable, sửa field bên trong không đổi tham chiếu nên không phát gì; phải gọi `refresh()` (README minh hoạ bằng `user.refresh()`) hoặc dùng `RxList`/`RxMap` vốn tự phát khi thêm, xoá. Đây cùng loại bẫy với `ValueNotifier` ở [4.1.1](changenotifier_valuenotifier.md).

Về vòng đời: GetX giữ instance trong registry toàn cục và tự xoá controller khi route đã tạo nó bị đóng, ở chế độ mặc định `SmartManagement.full`. Việc này dựa vào `GetObserver` mà `GetMaterialApp` gắn vào `Navigator`, nên nó chỉ đúng khi điều hướng bằng GetX. Dùng `Get.put` trong một app điều hướng bằng `Navigator` thường hay go_router thì controller có thể sống mãi.

### Redux: một store, action, reducer thuần và middleware

Redux (package `redux`, cùng `flutter_redux` cho phần widget) là bản Dart của Redux bên JavaScript. Mô hình có bốn mảnh:

- **State**: một object bất biến mô tả toàn bộ dữ liệu UI cần (hoặc của một tính năng).
- **Action**: object mô tả "chuyện gì vừa xảy ra" (`SearchAction('flutter')`).
- **Reducer**: hàm thuần `(state, action) => newState`, không gọi mạng, không đọc đồng hồ, không sửa state cũ.
- **Middleware**: hàm chặn giữa `dispatch` và reducer, chỗ duy nhất được làm side effect (gọi API, debounce, log), rồi gọi `next(action)` để chuyển tiếp hoặc dispatch action mới.

Dấu hiệu nhận ra Redux:

- `import 'package:redux/redux.dart';`, `import 'package:flutter_redux/flutter_redux.dart';`.
- `Store<AppState>(reducer, initialState: ..., middleware: [...])` tạo trong `main`.
- `StoreProvider<AppState>(store: store, child: ...)` bọc gốc app.
- `StoreConnector<AppState, ViewModel>(converter: ..., builder: ...)`, `StoreBuilder`.
- `combineReducers`, `TypedReducer`, class `...Action`, `store.dispatch(...)`; thư viện kèm `redux_thunk`, `redux_epics`.

`StoreProvider` là một `InheritedWidget` ([3.1.2 InheritedWidget](../../session_03/widgets/inherited_widget.md)) chỉ để đưa store xuống cây. Việc báo thay đổi đi qua `Stream`: store có `onChange` là một `StreamController.broadcast` ([1.3.2 Streams](../../session_01/async/streams.md)), `StoreConnector` lắng nghe stream đó.

#### Ví dụ: tìm repository GitHub với debounce và huỷ request cũ

Bài toán: ô tìm kiếm gọi API GitHub khi người dùng gõ, nhưng chỉ gọi sau khi ngừng gõ 250 ms, và kết quả của từ khoá cũ không được ghi đè kết quả của từ khoá mới.

Luồng chạy:

1. Mỗi lần gõ, `TextField.onChanged` gọi `vm.onTextChanged`, tức `store.dispatch(SearchAction(term))`.
2. `dispatch` đưa action vào chuỗi middleware. `SearchMiddleware` huỷ timer và request đang chạy (nếu có), đặt timer 250 ms, rồi gọi `next(action)`.
3. `next` đưa `SearchAction` tới reducer; không có `TypedReducer` nào cho kiểu này nên state giữ nguyên.
4. Hết 250 ms không gõ thêm: middleware dispatch `SearchLoadingAction`, reducer trả về `SearchLoading()`.
5. Store gán state mới và phát nó qua `onChange`.
6. `StoreConnector` nhận sự kiện, gọi `converter(store)` để tạo `_SearchScreenViewModel` mới, rồi rebuild builder (hiện vòng xoay).
7. Request xong: middleware dispatch `SearchResultAction(result)`, reducer trả `SearchPopulated` hoặc `SearchEmpty`, các bước 5–6 lặp lại.

```mermaid
sequenceDiagram
    participant UI as "TextField"
    participant S as "Store.dispatch"
    participant M as "SearchMiddleware"
    participant Rd as "searchReducer"
    participant C as "StoreConnector"
    UI->>S: "(1) dispatch(SearchAction(term))"
    S->>M: "(2) huỷ timer cũ, đặt timer 250 ms, next(action)"
    M->>Rd: "(3) SearchAction, state giữ nguyên"
    M->>S: "(4) hết 250 ms, dispatch(SearchLoadingAction)"
    S->>Rd: "(4) reducer trả SearchLoading()"
    S-->>C: "(5) onChange phát state mới"
    C->>C: "(6) converter tạo ViewModel, rebuild"
    M->>S: "(7) dispatch(SearchResultAction), lặp lại 5 và 6"
```

```dart
// search_state.dart: state bất biến, mỗi trạng thái màn hình là một class
abstract class SearchState {}
class SearchInitial implements SearchState {}
class SearchLoading implements SearchState {}
class SearchEmpty implements SearchState {}
class SearchError implements SearchState {}
class SearchPopulated implements SearchState {
  final SearchResult result;
  SearchPopulated(this.result);
}

// search_actions.dart: action mô tả chuyện vừa xảy ra
class SearchAction {
  final String term;
  SearchAction(this.term);
}
class SearchEmptyAction {}
class SearchLoadingAction {}
class SearchErrorAction {}
class SearchResultAction {
  final SearchResult result;
  SearchResultAction(this.result);
}

// search_reducer.dart: hàm thuần, chọn reducer theo kiểu action
final searchReducer = combineReducers<SearchState>([
  TypedReducer<SearchState, SearchEmptyAction>((s, a) => SearchInitial()),
  TypedReducer<SearchState, SearchLoadingAction>((s, a) => SearchLoading()), // (4)
  TypedReducer<SearchState, SearchErrorAction>((s, a) => SearchError()),
  TypedReducer<SearchState, SearchResultAction>(                             // (7)
    (s, a) => a.result.items.isEmpty ? SearchEmpty() : SearchPopulated(a.result),
  ),
]);

// search_middleware.dart: chỗ duy nhất làm side effect
class SearchMiddleware implements MiddlewareClass<SearchState> {
  SearchMiddleware(this.api);
  final GithubClient api;
  Timer? _timer;
  CancelableOperation<Store<SearchState>>? _operation;

  @override
  void call(Store<SearchState> store, dynamic action, NextDispatcher next) {
    if (action is SearchAction) {
      _timer?.cancel();      // (2) huỷ debounce cũ
      _operation?.cancel();  // (2) bỏ kết quả của từ khoá cũ
      _timer = Timer(const Duration(milliseconds: 250), () {
        if (action.term.isEmpty) {
          store.dispatch(SearchEmptyAction());
        } else {
          store.dispatch(SearchLoadingAction()); // (4)
          _operation = CancelableOperation.fromFuture(api
              .search(action.term)
              .then((result) => store..dispatch(SearchResultAction(result))) // (7)
              .catchError((Object e, StackTrace s) => store..dispatch(SearchErrorAction())));
        }
      });
    }
    next(action); // (3) luôn chuyển tiếp cho middleware sau và reducer
  }
}

// search_screen.dart
class SearchScreen extends StatelessWidget {
  const SearchScreen({super.key});

  @override
  Widget build(BuildContext context) {
    return StoreConnector<SearchState, _SearchScreenViewModel>(
      converter: (store) => _SearchScreenViewModel(        // (6)
        state: store.state,
        onTextChanged: (term) => store.dispatch(SearchAction(term)), // (1)
      ),
      builder: (context, vm) => Column(
        children: [
          TextField(onChanged: vm.onTextChanged),
          Expanded(child: _buildVisible(vm.state)), // chọn view theo kiểu state
        ],
      ),
    );
  }
}
```

Chuyển thể từ `brianegan/flutter_redux`, `example/github_search/lib/` (`search_state.dart`, `search_actions.dart`, `search_reducer.dart`, `search_middleware.dart`, `search_screen.dart`); rút gọn phần giao diện, viết reducer dạng lambda thay cho hàm đặt tên, `main.dart` tạo `Store(searchReducer, initialState: SearchInitial(), middleware: [SearchMiddleware(GithubClient())])` và bọc app trong `StoreProvider`. `CancelableOperation` đến từ package `async`.

Kết quả: gõ nhanh "flutter" chỉ gửi một request; xoá hết chữ thì về màn hình ban đầu. Nhờ reducer thuần, toàn bộ logic chuyển trạng thái test được bằng một dòng `expect(searchReducer(SearchInitial(), SearchLoadingAction()), isA<SearchLoading>())`, không cần widget.

Hai chi tiết cơ chế đáng nhớ:

- `onChange` của `Store` mặc định là broadcast stream **bất đồng bộ** (`syncStream: false`), nên widget rebuild ở microtask sau `dispatch`, không phải ngay trong lời gọi.
- `StoreConnector` mặc định rebuild mỗi khi store phát, kể cả khi phần nó cần không đổi. Muốn chỉ rebuild khi `ViewModel` đổi thì đặt `distinct: true` **và** cài `==`/`hashCode` cho `ViewModel`; thiếu một trong hai thì hoặc không có tác dụng, hoặc so sánh theo tham chiếu luôn khác.

Code Redux viết trước Dart 3 dùng `abstract class` + chuỗi `if (state is ...)` như trên. Nếu bạn còn bảo trì nó, đổi `SearchState` thành `sealed class` ([1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md)) để `switch` được kiểm tra đủ trường hợp lúc compile là một cải tiến nhỏ, an toàn.

### MobX: observable, action, computed và reaction với codegen

MobX (package `mobx`, `flutter_mobx` cho widget, `mobx_codegen` + `build_runner` để sinh code) là bản Dart của MobX bên JavaScript. Bốn khái niệm:

- **Observable**: field mà MobX theo dõi (`@observable`).
- **Action**: method thay đổi observable (`@action`); nhiều lần gán trong một action chỉ gây một lượt cập nhật.
- **Computed**: getter suy ra từ observable (`@computed`), được cache và chỉ tính lại khi observable nó đọc thay đổi.
- **Reaction**: đoạn code chạy lại khi observable đổi: widget `Observer` cho UI, `reaction`/`autorun`/`when` cho side effect.

Dấu hiệu nhận ra MobX:

- Cặp khai báo lạ mắt `class TodoList = _TodoList with _$TodoList;` (hoặc `class TodoList extends _TodoList with _$TodoList`) và `abstract class _TodoList with Store`.
- `part 'todo_list.g.dart';` cùng annotation `@observable`, `@action`, `@computed`.
- `ObservableList`, `ObservableMap`, `ObservableFuture`, `ObservableStream`.
- Widget `Observer(builder: ...)`, `ReactionBuilder`; `build_runner` trong `dev_dependencies`.

File `.g.dart` sinh ra một mixin ghi đè getter và setter. Ví dụ với một field `int value`, getter gọi `_$valueAtom.reportRead()` trước khi trả giá trị, setter gọi `reportWrite`, bỏ qua nếu giá trị mới bằng giá trị cũ và tự bọc lần gán trong một action. `Observer` chạy builder bên trong một `Reaction`: mọi `reportRead` xảy ra trong lúc đó được ghi lại làm phụ thuộc. Đây là cùng ý tưởng "tự theo dõi" với GetX, nhưng do codegen sinh ra và có thêm tầng computed.

#### Ví dụ: danh sách todo có bộ lọc và dòng mô tả tự cập nhật

Bài toán: danh sách todo có bộ lọc All/Pending/Completed và một dòng mô tả "2 pending todos, 1 completed". Đánh dấu một todo hoàn thành thì dòng mô tả và danh sách đang lọc phải tự cập nhật, không ai gọi "refresh" bằng tay.

Luồng chạy:

1. `Observer` của `Description` chạy builder trong một reaction; builder đọc `list.itemsDescription`.
2. `itemsDescription` là computed: nó đọc `todos`, `pendingTodos`, `completedTodos`; MobX ghi nhận chuỗi phụ thuộc `Observer → itemsDescription → pendingTodos/completedTodos → todos, todo.done`.
3. Người dùng tích checkbox: `todo.done = true` đi qua setter sinh sẵn, `reportWrite` thấy giá trị khác nên báo thay đổi trong một action.
4. MobX đánh dấu các computed phụ thuộc `done` là cũ.
5. Khi action kết thúc, reaction của các `Observer` liên quan chạy lại; computed được tính lại (một lần, dù nhiều nơi đọc).
6. Chỉ các `Observer` có giá trị đọc được thay đổi gọi rebuild; `Observer` của nhóm nút lọc trong `ActionBar` (chỉ đọc `filter`) không rebuild.

```mermaid
sequenceDiagram
    participant U as "Checkbox"
    participant T as "todo.done (atom)"
    participant P as "computed pendingTodos"
    participant D as "computed itemsDescription"
    participant O as "Observer Description"
    O->>D: "(1) builder đọc itemsDescription"
    D->>P: "(2) đọc pendingTodos, ghi nhận phụ thuộc"
    P->>T: "(2) đọc done của từng todo"
    U->>T: "(3) todo.done = true, reportWrite trong action"
    T-->>P: "(4) đánh dấu cũ"
    P-->>D: "(4) đánh dấu cũ"
    D-->>O: "(5) action kết thúc, reaction chạy lại"
    O->>O: "(6) giá trị đổi, rebuild"
```

```dart
// todo.dart
part 'todo.g.dart';

class Todo = _Todo with _$Todo;

abstract class _Todo with Store {
  _Todo(this.description);

  @observable
  String description = '';

  @observable
  bool done = false; // (3) setter sinh sẵn gọi reportWrite
}

// todo_list.dart
part 'todo_list.g.dart';

enum VisibilityFilter { all, pending, completed }

class TodoList = _TodoList with _$TodoList;

abstract class _TodoList with Store {
  @observable
  ObservableList<Todo> todos = ObservableList<Todo>();

  @observable
  VisibilityFilter filter = VisibilityFilter.all;

  @computed // (2) (4) cache, chỉ tính lại khi todos hoặc todo.done đổi
  ObservableList<Todo> get pendingTodos =>
      ObservableList.of(todos.where((todo) => todo.done != true));

  @computed
  ObservableList<Todo> get completedTodos =>
      ObservableList.of(todos.where((todo) => todo.done == true));

  @computed // (2)
  String get itemsDescription {
    if (todos.isEmpty) return "There are no Todos here. Why don't you add one?.";
    final suffix = pendingTodos.length == 1 ? 'todo' : 'todos';
    return '${pendingTodos.length} pending $suffix, ${completedTodos.length} completed';
  }

  @action
  void addTodo(String description) => todos.add(Todo(description));

  @action // nhiều lần gán, một lượt cập nhật
  void markAllAsCompleted() {
    for (final todo in todos) {
      todo.done = true;
    }
  }
}

// todo_widgets.dart
class Description extends StatelessWidget {
  const Description({super.key});

  @override
  Widget build(BuildContext context) {
    final list = Provider.of<TodoList>(context); // example dùng provider để đưa store xuống cây
    return Observer( // (1) (5) (6)
      builder: (_) => Text(list.itemsDescription),
    );
  }
}
```

Chuyển thể từ `mobxjs/mobx.dart`, `mobx_examples/lib/todos/` (`todo.dart`, `todo_list.dart`, `todo_widgets.dart`); bỏ phần `json_serializable`, các computed `visibleTodos`, `canRemoveAllCompleted` và một số action, dùng dạng `class X = _X with _$X` như example `counter` và `settings` cùng repo. Example hiện tại đã import `package:material_ui/material_ui.dart`. File `.g.dart` sinh bằng `dart run build_runner build`.

Kết quả: tích một todo thì dòng mô tả đổi ngay; bấm "mark all" với ba todo chỉ làm dòng mô tả build lại một lần.

Với side effect (hiện snackbar, điều hướng), MobX dùng reaction thay vì `Observer`. Example `connectivity` của repo bọc màn hình trong `ReactionBuilder` và trả về `reaction((_) => store.connectivityStream.value, (result) { ... showSnackBar ... }, delay: 4000)`: hàm đầu chọn dữ liệu cần theo dõi, hàm sau chạy khi dữ liệu đó đổi, và reaction bị huỷ cùng widget. Vai trò này tương đương `BlocListener` ở [4.2.3 BLoC and Cubit](bloc_cubit.md).

## Deep Dive: hai cách tự theo dõi phụ thuộc

GetX và MobX đều cho phép "đọc là được theo dõi", nhưng cài đặt khác nhau, và khác biệt đó giải thích hành vi của chúng.

**GetX dùng một biến tĩnh.** `ObxState.build` gọi `RxInterface.notifyChildren(_observer, widget.build)`: lưu `RxInterface.proxy` cũ, gán observer của `Obx` vào, gọi builder, rồi trả lại giá trị cũ. Getter `value` của mọi `Rx` kiểm tra `RxInterface.proxy?.addListener(subject)`. Vì `proxy` chỉ được đặt trong lúc builder chạy đồng bộ, đọc biến trong callback hay sau `await` không bị ghi nhận. Mỗi `Rx` có một `GetStream` riêng; `Obx` nghe tất cả stream đã ghi nhận và gọi `setState` khi bất kỳ stream nào phát. Không có tầng computed: một getter tính từ hai biến `.obs` sẽ được tính lại mỗi lần `Obx` build.

**MobX dùng đồ thị derivation.** Mỗi observable là một `Atom`; mỗi computed và reaction là một derivation giữ danh sách atom nó đọc ở lần chạy gần nhất. Khi atom đổi, MobX lan truyền trạng thái "cũ" qua đồ thị, rồi chạy lại reaction sau khi action ngoài cùng kết thúc. Computed được cache, nên ba `Observer` cùng đọc `itemsDescription` chỉ khiến nó tính một lần. Phụ thuộc được ghi lại **mỗi lần chạy**, nên nhánh `if` không đi vào lần này sẽ không được theo dõi, đúng như mong muốn. Cách làm này gần với Riverpod ([4.2.2 Riverpod](riverpod.md)) ở ý tưởng đồ thị phụ thuộc, khác ở chỗ Riverpod khai báo phụ thuộc tường minh bằng `ref.watch`.

Hệ quả thực tế: với cả hai thư viện, khi một widget "không cập nhật", câu hỏi đầu tiên là **builder có thực sự đọc observable đó trong lần chạy đồng bộ của nó không**, chứ không phải "đã gọi notify chưa".

## Ví dụ thực tế

### Migrate một màn hình GetX sang ChangeNotifier kèm provider

Đây là bài toán thường gặp nhất: app GetX đang chạy, team quyết định viết tính năng mới theo hướng dẫn chính thức và chuyển dần màn hình cũ. Example của `get` 4.7.3 có màn hình tổng hợp số ca COVID-19 toàn cầu: `HomeBinding` đăng ký repository và controller, `HomeController extends SuperController<CasesModel>` gọi `append(() => homeRepository.getCases)` trong `onInit` (một dòng xử lý loading, thành công, lỗi), và `HomeView extends GetView<HomeController>` hiển thị bằng `controller.obx(...)`.

Code GetX gốc, rút gọn:

```dart
class HomeBinding extends Bindings {
  @override
  void dependencies() {
    Get.lazyPut<IHomeProvider>(() => HomeProvider());
    Get.lazyPut<IHomeRepository>(() => HomeRepository(provider: Get.find()));
    Get.lazyPut(() => HomeController(homeRepository: Get.find()));
  }
}

class HomeController extends SuperController<CasesModel> {
  HomeController({required this.homeRepository});
  final IHomeRepository homeRepository;

  @override
  void onInit() {
    super.onInit();
    append(() => homeRepository.getCases); // loading → success hoặc error
  }
  // ... các override vòng đời app (onPaused, onResumed...) bỏ qua
}

class HomeView extends GetView<HomeController> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: controller.obx(
          (state) => Text('${state!.global.totalConfirmed}'),
          onLoading: const CircularProgressIndicator(),
          onError: (error) => Text(error ?? ''),
        ),
      ),
    );
  }
}
```

Chuyển thể từ `jonataslaw/getx` bản 4.7.3 trên pub.dev, `example/lib/pages/home/` (`bindings/home_binding.dart`, `presentation/controllers/home_controller.dart`, `presentation/views/home_view.dart`); giao diện rút còn một con số.

Luồng migrate:

1. Giữ nguyên `IHomeRepository`: nó đã là abstract class, không phụ thuộc GetX. Đây là lý do nên migrate từ dưới lên. Lưu ý tầng dưới nữa: `HomeProvider` của example `extends GetConnect` (HTTP client của get) và đặt `baseUrl`, decoder trong `onInit()`, hàm mà `Get.lazyPut` tự gọi khi tạo instance; còn `HomeRepository` trả lỗi bằng `Future.error(cases.statusText!)`, tức ném một `String` chứ không phải `Exception`.
2. Thay `HomeBinding` bằng provider ở tầng trên màn hình: `Provider<IHomeRepository>` thay `Get.lazyPut`, `context.read` thay `Get.find`. Vì provider không biết vòng đời của GetX, `HomeProvider` phải được gọi `onInit()` bằng tay cho tới khi thay nó bằng http hoặc Dio ([5.1.1 REST APIs with http and Dio](../../session_05/networking/http_rest_dio.md)).
3. Thay `HomeController` bằng `HomeViewModel extends ChangeNotifier`; `append` thay bằng một `Command0` (lớp `Command` của `compass_app`, giải thích ở [4.1.1](changenotifier_valuenotifier.md)) bọc thao tác tải và tự `notifyListeners` khi bắt đầu, khi kết thúc.
4. Thay `controller.obx(onLoading:, onError:)` bằng `ListenableBuilder` nghe `Command`, rẽ nhánh theo `running`/`error`.
5. Màn hình mới mở bằng `Navigator` thường; các màn hình khác vẫn chạy GetX như cũ trong cùng `GetMaterialApp`.

```mermaid
flowchart LR
    A["(1) IHomeRepository<br/>giữ nguyên"] --> B["(2) Provider thay Binding<br/>context.read thay Get.find"]
    B --> C["(3) HomeViewModel<br/>ChangeNotifier + Command0"]
    C --> D["(4) ListenableBuilder<br/>thay controller.obx"]
    D --> E["(5) Các màn hình GetX khác<br/>chạy song song"]
```

```dart
import 'package:flutter/foundation.dart';
import 'package:material_ui/material_ui.dart';
import 'package:provider/provider.dart';

// (3) ViewModel thay GetxController; không còn phụ thuộc package get
class HomeViewModel extends ChangeNotifier {
  HomeViewModel({required IHomeRepository homeRepository})
      : _homeRepository = homeRepository {
    load = Command0(_load)..execute(); // thay append(...) trong onInit
  }

  final IHomeRepository _homeRepository;
  late final Command0<void> load;

  CasesModel? _cases;
  CasesModel? get cases => _cases;

  Future<Result<void>> _load() async {
    try {
      _cases = await _homeRepository.getCases();
      return const Result.ok(null);
    } catch (e) {
      // HomeRepository gốc ném String (Future.error(statusText)), không phải Exception;
      // `on Exception` sẽ để lọt lỗi đó và Command không bao giờ ở trạng thái error
      return Result.error(e is Exception ? e : Exception('$e'));
    } finally {
      notifyListeners();
    }
  }
}

// (2) provider thay HomeBinding; đặt phía trên màn hình (hoặc ở gốc app)
Widget buildHomeRoute() {
  return MultiProvider(
    providers: [
      // HomeProvider vẫn extends GetConnect: onInit() (đặt baseUrl, decoder) vốn do
      // Get.lazyPut gọi, nay phải gọi tay
      Provider<IHomeProvider>(create: (_) => HomeProvider()..onInit()),
      Provider<IHomeRepository>(
        create: (context) => HomeRepository(provider: context.read()),
      ),
      ChangeNotifierProvider(
        create: (context) => HomeViewModel(homeRepository: context.read()),
      ),
    ],
    child: const HomeScreen(),
  );
}

// (4) View: rẽ nhánh theo trạng thái Command thay cho controller.obx
class HomeScreen extends StatelessWidget {
  const HomeScreen({super.key});

  @override
  Widget build(BuildContext context) {
    final viewModel = context.watch<HomeViewModel>();
    return Scaffold(
      body: Center(
        child: ListenableBuilder(
          listenable: viewModel.load,
          builder: (context, _) {
            if (viewModel.load.running) return const CircularProgressIndicator();
            if (viewModel.load.error) {
              return TextButton(onPressed: viewModel.load.execute, child: const Text('Retry'));
            }
            return Text('${viewModel.cases?.global.totalConfirmed}');
          },
        ),
      ),
    );
  }
}
```

Cấu trúc ViewModel và `Command0`/`Result` chuyển thể từ `flutter/samples`, `compass_app/app/lib/ui/home/view_models/home_viewmodel.dart` và `compass_app/app/lib/utils/command.dart`, `utils/result.dart`; nút "Retry" là phần thêm. Cách dùng `context.read` trong `create` và `MultiProvider` được giải thích ở [4.2.1 Provider](provider.md).

Kết quả: màn hình chạy như cũ (vòng xoay rồi con số), nhưng `HomeViewModel` test được bằng một repository giả mà không cần `Get.testMode` hay `Get.resetInstance()`, và màn hình không còn phụ thuộc vòng đời route của GetX. Khi không còn màn hình nào dùng `Get.to`/`Get.find` và các class `GetConnect` đã được thay bằng HTTP client khác, đổi `GetMaterialApp` về `MaterialApp` và gỡ package.

### Migrate Redux sang BLoC: cùng bài toán tìm kiếm GitHub

Redux và BLoC rất gần nhau: action tương ứng event, reducer cộng middleware gộp lại thành handler `on<Event>`, state bất biến giữ nguyên. Repo `felangel/bloc` có đúng bài toán trên trong `examples/github_search/common_github_search`: `GithubSearchBloc` đăng ký `on<TextChanged>(_onTextChanged, transformer: debounce(_duration))`, trong đó `debounce` là một `EventTransformer` viết bằng `stream_transform`: `(events, mapper) => events.debounce(duration).switchMap(mapper)`. Hai dòng đó thay cả `SearchMiddleware`: `debounce` thay `Timer`, `switchMap` huỷ handler của từ khoá cũ thay `CancelableOperation`. Handler gọi `emit(SearchStateLoading())`, `await` repository, rồi `emit(SearchStateSuccess(...))` hoặc `emit(SearchStateError(...))`, đúng các nhánh reducer cũ. Cơ chế `EventTransformer` ở [4.2.3 BLoC and Cubit](bloc_cubit.md); operator `switchMap` ở [4.2.4 RxDart and Reactive Streams](rxdart_reactive_streams.md).

Cách migrate: mỗi "slice" của store Redux (một reducer con trong `combineReducers`) thành một Bloc riêng; component nào chỉ đọc slice đó chuyển từ `StoreConnector` sang `BlocBuilder`. Trong thời gian chuyển, middleware có thể dispatch action Redux khi Bloc phát state, để phần còn lại của app vẫn thấy dữ liệu.

### Migrate MobX sang ChangeNotifier hoặc Riverpod

Store MobX đã là class Dart với method rõ ràng, nên migrate chủ yếu là bỏ codegen: `@observable` thành field private + getter, `@action` thành method kết thúc bằng `notifyListeners()`, `@computed` thành getter thường (mất cache; nếu tính toán nặng thì tự cache, hoặc chuyển sang Riverpod nơi provider suy ra được cache và tự tính lại theo phụ thuộc). `Observer` thành `ListenableBuilder` hoặc `context.watch`. Khác biệt cần kiểm tra kỹ: MobX chỉ rebuild `Observer` nào đọc đúng observable đổi, còn `notifyListeners` báo mọi listener; màn hình có danh sách dài nên tách ViewModel theo item hoặc dùng `context.select` ([4.2.1 Provider](provider.md)).

## So sánh với các cách tiếp cận khác

| Tiêu chí | GetX | Redux | MobX |
|---|---|---|---|
| Gần nhất với | Provider + ChangeNotifier, nhưng DI toàn cục | `Bloc` (event → state) | Riverpod (đồ thị phụ thuộc), ChangeNotifier |
| Boilerplate | Rất ít | Nhiều: action, reducer, state, connector | Vừa: annotation, `part`, build_runner |
| Luồng dữ liệu | Hai chiều, ai giữ controller cũng sửa được | Một chiều nghiêm ngặt | Một chiều nếu tự giữ kỷ luật dùng action |
| Theo dõi phụ thuộc | Tự động, biến tĩnh trong lúc build | Tường minh qua `converter` | Tự động, đồ thị derivation có computed |
| Test | Cần `Get.testMode`, `Get.resetInstance()`; registry toàn cục dễ rò giữa các test | Reducer thuần, dễ nhất | Store là class thuần, dễ |
| Phạm vi | State, DI, routing, i18n, HTTP trong một package | Chỉ state | Chỉ state |
| Bản mới nhất trên pub.dev | `get` 4.7.3 (2025-11-24); nhánh 5.0 còn release candidate | `redux` 5.0.0 (2021-02-23), `flutter_redux` 0.10.0 (2022-05-14) | `mobx` 2.7.0, `flutter_mobx` 2.4.0, `mobx_codegen` 2.8.0 (cùng 2026-09-11) |
| Publisher | getx.site | fluttercommunity.dev (redux), brianegan.com (flutter_redux) | vyuh.tech |
| Flutter Favorite | Không | Có (`redux`, `flutter_redux`) | Có (`mobx`, `flutter_mobx`) |

Số liệu tra trên pub.dev ngày 2026-11-28; cả ba đều có tag `is:dart3-compatible`. `redux` và `flutter_redux` khai báo SDK `<3.0.0` nhưng có cận dưới từ 2.12 (null safety), nên Dart 3 vẫn chấp nhận theo quy tắc nới cận trên của Dart 3; repo `redux.dart` không có commit nào sau 3/2023, repo `flutter_redux` không có commit nào sau 7/2022. Đó là dấu hiệu "ổn định, đóng băng" hơn là "hỏng", nhưng nghĩa là không có ai sửa nếu Flutter thay đổi API nó dùng.

## Khi nào nên và không nên dùng

**Giữ nguyên** thư viện cũ khi app đang chạy ổn, team quen nó, và không có kế hoạch mở rộng lớn. Viết lại tầng state management của một app đang có người dùng là việc tốn kém mà người dùng không thấy được.

**Migrate dần** khi gặp một trong các dấu hiệu: bug do vòng đời controller GetX (controller chết sớm hoặc sống mãi) lặp lại; test khó viết vì phụ thuộc toàn cục; team mới không ai đọc được Redux boilerplate; hoặc package chặn việc nâng Flutter. Cách làm an toàn là migrate **từng màn hình, từ dưới lên**: repository và model trước (thường đã độc lập), rồi ViewModel, cuối cùng là widget và điều hướng.

**Không chọn cho dự án mới**:

- **GetX**: phần lớn rủi ro không nằm ở `Obx` mà ở việc gộp DI toàn cục, routing và vòng đời vào một package. Khi muốn thay một phần (ví dụ chuyển sang go_router theo khuyến nghị chính thức), bạn phải gỡ cả phần DI và vòng đời đi kèm. Nhánh 5.0 ở trạng thái pre-release từ 2022 (beta từ 1/2022, release candidate từ 2/2023, bản RC mới nhất 2026-06) và đổi API so với 4.x (ví dụ `Bindings.dependencies()` thành `Binding` trả về `List<Bind>`, `SuperController`/`append` thành `StateController`/`futurize` trong example ở nhánh `master`), nên tài liệu và code mẫu trên mạng trộn lẫn hai API.
- **Redux**: mô hình vẫn tốt, nhưng `Bloc` cho cùng lợi ích (event có tên, state bất biến, test theo chuỗi) với hệ sinh thái đang phát triển (bloc_test, bloc_concurrency, DevTools) và ít boilerplate hơn.
- **MobX**: vẫn được bảo trì tích cực năm 2026 và là lựa chọn hợp lý nếu cả team đến từ MobX; với team Android, Riverpod hoặc ChangeNotifier ít khái niệm mới hơn và không cần chạy codegen để thêm một field.

## Sai lầm thường gặp

### GetX: gọi `Get.put(Controller())` trong `build`

README đặt `Get.put` trong `build`, nên rất nhiều code làm theo. `build` có thể chạy nhiều lần; mỗi lần biểu thức `Controller()` vẫn được đánh giá (constructor chạy, object mới bị bỏ đi) vì đó là tham số, còn registry giữ instance đầu tiên đã đăng ký. Nếu constructor có side effect (mở stream, gọi API) thì side effect chạy lặp lại. Sửa: đăng ký trong `Bindings` gắn với route (`GetPage(binding: ...)`), hoặc `Get.lazyPut(() => Controller())` để chỉ tạo khi `find` lần đầu; nếu đang migrate thì chuyển sang provider như ví dụ trên.

### GetX: `Obx` không cập nhật vì không đọc biến trong builder

```dart
// Sai: count được đọc ngoài builder, Obx không ghi nhận gì, và GetX 4.x ném lỗi
// "the improper use of a GetX has been detected" ngay khi build.
final label = 'Clicks: ${c.count}';
return Obx(() => Text(label));

// Đúng: đọc trong builder
return Obx(() => Text('Clicks: ${c.count}'));
```

Biến thể khó thấy hơn: builder của `Obx` trả về một widget con có `build` riêng, và biến `.obs` được đọc trong `build` của widget con đó. Lỗi không nổ (nếu builder đọc ít nhất một biến khác), nhưng phần đó không cập nhật. Bọc chỗ đọc thật sự bằng `Obx` riêng.

### GetX: sửa field bên trong object `.obs`

`final profile = UserProfile().obs; profile.value.name = 'An';` không phát gì vì tham chiếu không đổi. Gọi `profile.refresh()` sau khi sửa, hoặc dùng `profile.update((p) => p!.name = 'An')`, hoặc tốt hơn là model bất biến với `copyWith` và gán `profile.value = profile.value.copyWith(name: 'An')`.

### Redux: sửa state trong reducer

```dart
// Sai: sửa list cũ và trả lại chính object cũ
AppState addNote(AppState state, AddNoteAction action) {
  state.notes.add(action.note);
  return state;
}
```

Store tạo với `distinct: true` so `state == _state` và bỏ qua vì cùng tham chiếu, nên UI đứng yên; với `distinct: false`, UI rebuild nhưng `StoreConnector(distinct: true)` so `ViewModel` cũ và mới cùng trỏ một list đã bị sửa nên cũng không thấy khác. Ngoài ra lịch sử state (cho debug) bị hỏng. Sửa: luôn tạo state mới, `state.copyWith(notes: [...state.notes, action.note])`.

### Redux: middleware quên gọi `next(action)`

Action bị "nuốt": reducer không bao giờ nhận được, và middleware phía sau (logger chẳng hạn) cũng không. Triệu chứng là bấm nút không có gì xảy ra, không lỗi. Mọi nhánh của middleware phải kết thúc bằng `next(action)`, trừ khi bạn cố ý chặn action.

### MobX: quên chạy build_runner hoặc file `.g.dart` lệch

Thêm field `@observable` mới mà không chạy lại `dart run build_runner build` thì mixin sinh ra không có getter, setter cho field đó: field vẫn đọc ghi được nhưng không ai theo dõi, `Observer` không cập nhật. Nếu sửa tên class thì lỗi compile ở dòng `with _$...`. Trong lúc phát triển, chạy `dart run build_runner watch`; trong CI, kiểm tra file sinh ra khớp với nguồn.

### MobX: `@observable List` thay vì `ObservableList`

`@observable List<Todo> todos = [];` chỉ theo dõi phép **gán** `todos = ...`; `todos.add(x)` không báo gì. Dùng `ObservableList` (như example), hoặc gán list mới trong action. `Observer` không đọc được observable nào sẽ in cảnh báo "No observables detected in the build method of Observer" trong debug, đó là gợi ý đầu tiên để tìm lỗi loại này.

## Lịch sử phát triển

- **2016–2017, Redux đến Dart trước Flutter 1.0**: `redux` 1.0.0 lên pub.dev tháng 5/2016 như bản port của Redux JavaScript; `flutter_redux` 0.1.0 (Brian Egan) ra tháng 8/2017. Lúc đó Flutter chưa có giải pháp state chính thức nào, và Redux là mô hình quen thuộc nhất với lập trình viên web chuyển sang.
- **2018–2019, MobX và GetX xuất hiện**: `mobx` 0.0.1 ra tháng 12/2018, `flutter_mobx` tháng 1/2019, mang mô hình observable tự theo dõi của MobX JavaScript; `mobx` 1.0.0 ra tháng 1/2020. `get` 1.0.0 ra tháng 11/2019, ban đầu nổi tiếng với điều hướng không cần context, sau đó thêm state management và DI. Cũng năm 2019, talk "Pragmatic State Management in Flutter" ở Google I/O giới thiệu provider; trang Options của docs.flutter.dev vẫn liệt kê video này.
- **2021, null safety**: cả ba thư viện ra bản lớn cho null safety: `redux` 5.0.0 (2/2021), `get` 4.0.0 (3/2021), `mobx`/`flutter_mobx` 2.0.0 (4/2021). Với Redux, đây gần như là đợt cập nhật lớn cuối cùng; `flutter_redux` 0.10.0 (5/2022) là bản mới nhất.
- **2022–2026, GetX 5 kéo dài**: `get` 5.0.0-beta.1 ra tháng 1/2022 và đến 2026 vẫn ở dạng release candidate (bản 5.0.0-release-candidate-9.3.3, 6/2026), với nhiều thay đổi API. Nhánh 4.x tiếp tục nhận bản vá tương thích: CHANGELOG của 4.7.0 (2/2025) ghi rõ thêm hỗ trợ wasm để người dùng bản 4 dùng được lâu hơn trong khi bản 5 đang được đưa lên stable; 4.7.3 (11/2025) sửa snackbar cho Flutter 3.38.
- **2024–2026, hướng dẫn chính thức**: docs.flutter.dev ra bộ hướng dẫn kiến trúc dùng MVVM, `ChangeNotifier` và provider cho DI, với `compass_app` làm app mẫu. Trang Options về state management chuyển sang chỉ nêu các cách có sẵn và trỏ tới topic `#state-management` trên pub.dev, không xếp hạng thư viện. MobX chuyển publisher sang vyuh.tech và tiếp tục phát hành (2.6.0 tháng 1/2026, 2.7.0 tháng 9/2026 tập trung vào hiệu năng và độ đúng của hệ reactive).

## Kết nối hệ thống

**Tiên quyết:**

- [Session 04 Overview](../index.md): ephemeral state và app state, bảng so sánh tất cả giải pháp.
- [4.1.1 ChangeNotifier and ValueNotifier](changenotifier_valuenotifier.md): mốc so sánh cho cả ba thư viện, và là đích migrate chính.
- [3.1.2 InheritedWidget](../../session_03/widgets/inherited_widget.md): `StoreProvider` của Redux là một `InheritedWidget`; GetX cố tình bỏ qua cơ chế này.
- [1.3.2 Streams](../../session_01/async/streams.md): store Redux và `Rx` của GetX đều báo thay đổi qua stream.

**Liên quan:**

- [4.2.1 Provider](provider.md): đích migrate cho GetX và MobX, cũng là cách example MobX đưa store xuống cây.
- [4.2.2 Riverpod](riverpod.md): gần MobX ở ý tưởng đồ thị phụ thuộc và computed có cache.
- [4.2.3 BLoC and Cubit](bloc_cubit.md): đích migrate tự nhiên cho Redux.
- [4.2.4 RxDart and Reactive Streams](rxdart_reactive_streams.md): operator `switchMap`, `debounce` thay cho middleware Redux.
- [Android 7.2.4 MVI](../../../../knowledge/android/docs/session_07/architecture/mvi.md): Redux và MVI cùng mô hình intent/action → reducer → state.

**Học tiếp:**

- [8.1.1 GoRouter and Navigator 2.0](../../session_08/navigation/go_router_navigator2.md): thay điều hướng `Get.to` khi gỡ GetX.
- [8.2.2 Dependency Injection](../../session_08/architecture/dependency_injection.md): thay `Get.put`/`Get.find` bằng DI có phạm vi rõ ràng.
- [11.1.1 Unit Testing and Mocking](../../session_11/testing/unit_testing_mocking.md): test ViewModel sau khi migrate.

## Tham khảo

- pub.dev (truy cập 2026-11-28, kể cả dữ liệu từ `https://pub.dev/api/packages/<package>`): [get](https://pub.dev/packages/get), [redux](https://pub.dev/packages/redux), [flutter_redux](https://pub.dev/packages/flutter_redux), [mobx](https://pub.dev/packages/mobx), [flutter_mobx](https://pub.dev/packages/flutter_mobx), [mobx_codegen](https://pub.dev/packages/mobx_codegen).
- GetX: [README và CHANGELOG của get 4.7.3](https://pub.dev/packages/get) (mục "Counter App with GetX", "The Three pillars"); `documentation/en_US/dependency_management.md` (SmartManagement); source 4.7.3 `lib/get_state_manager/src/rx_flutter/rx_obx_widget.dart` (`ObxState`), `lib/get_rx/src/rx_types/rx_core/rx_interface.dart` (`notifyChildren`), `lib/get_rx/src/rx_types/rx_core/rx_impl.dart` (getter/setter `value`, `refresh`), `lib/get_instance/src/get_instance.dart` (`put`, `_insert`), `lib/get_navigation/src/router_report.dart`; thư mục `example/` trong gói get 4.7.3 tải từ pub.dev (API 4.x), và [example ở nhánh master](https://github.com/jonataslaw/getx/tree/master/example) (API 5.0).
- Redux: [fluttercommunity/redux.dart](https://github.com/fluttercommunity/redux.dart) (`lib/src/store.dart`: `onChange`, `distinct`, `syncStream`); [brianegan/flutter_redux](https://github.com/brianegan/flutter_redux) (`lib/flutter_redux.dart`: `StoreProvider`, `StoreConnector`), [example/github_search](https://github.com/brianegan/flutter_redux/tree/master/example/github_search).
- MobX: [mobxjs/mobx.dart](https://github.com/mobxjs/mobx.dart), [mobx_examples/lib/todos](https://github.com/mobxjs/mobx.dart/tree/main/mobx_examples/lib/todos), [counter](https://github.com/mobxjs/mobx.dart/tree/main/mobx_examples/lib/counter) (`counter.g.dart`), [connectivity](https://github.com/mobxjs/mobx.dart/tree/main/mobx_examples/lib/connectivity) (`ReactionBuilder`); `mobx/lib/src/core/atom_extensions.dart` (`reportWrite`), `mobx/lib/src/core/context.dart` (`ReactiveWritePolicy`), `flutter_mobx/lib/src/observer_widget_mixin.dart`; [mobx.netlify.app](https://mobx.netlify.app).
- BLoC: [felangel/bloc, examples/github_search/common_github_search](https://github.com/felangel/bloc/tree/master/examples/github_search/common_github_search) (`GithubSearchBloc`, `debounce` transformer).
- flutter/samples: [compass_app/app/lib/ui/home/view_models/home_viewmodel.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/home/view_models/home_viewmodel.dart), [compass_app/app/lib/utils/command.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/utils/command.dart), [compass_app/app/lib/utils/result.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/utils/result.dart).
- docs.flutter.dev: [Approaches to state management](https://docs.flutter.dev/data-and-backend/state-mgmt/options), [Architecture recommendations](https://docs.flutter.dev/app-architecture/recommendations).
