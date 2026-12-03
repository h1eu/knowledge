---
id: flutter.state.changenotifier_valuenotifier
title: ChangeNotifier and ValueNotifier
summary: Listenable là hợp đồng "cho đăng ký nghe tín hiệu thay đổi"; ChangeNotifier là cài đặt chuẩn của hợp đồng đó, giữ một danh sách callback và gọi lần lượt, đồng bộ, mỗi khi notifyListeners() chạy; ValueNotifier<T> là ChangeNotifier giữ một giá trị và tự báo khi được gán giá trị khác theo ==. Bài giải thích cơ chế bên trong (package listen từ Flutter 3.50), vòng đời dispose, các widget lắng nghe như ListenableBuilder, và cách dựng ViewModel kiểu MVVM với Command theo hướng dẫn kiến trúc chính thức.
status: published
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 29 phút
tags: [flutter, session-04, state-management, change-notifier, value-notifier, listenable, listenable-builder, mvvm, view-model, command-pattern]
prerequisites: [flutter.widgets.stateless_stateful, flutter.widgets.inherited_widget, flutter.async.futures_async_await]
related: [flutter.session04.overview, flutter.state.provider, flutter.state.riverpod, flutter.dart.classes_mixins_sealed, flutter.async.streams]
learning_outcomes:
  - Giải thích được Listenable, ChangeNotifier và ValueNotifier khác nhau ở đâu, và vì sao notifyListeners gọi listener đồng bộ nhưng widget chỉ build lại tối đa một lần mỗi frame.
  - Phân biệt được ListenableBuilder, ValueListenableBuilder và AnimatedBuilder, và dùng tham số child để giới hạn phần cây bị build lại.
  - Triển khai được ViewModel kiểu MVVM bằng ChangeNotifier kết hợp Command để quản lý trạng thái running, error, completed của từng hành động.
  - Nhận diện được các bẫy thường gặp - mutate object bên trong ValueNotifier, dùng notifier sau dispose, gọi notifyListeners trong lúc build, tạo notifier trong build, override == trên ChangeNotifier.
  - Giải thích được vì sao từ Flutter 3.50 ChangeNotifier được export lại từ package Dart thuần listen, và hệ quả với tầng dữ liệu và unit test.
knowledge_gap: >
  Thiếu kiến thức này, lập trình viên dùng Provider hay ViewModel như hộp đen: không giải thích được vì sao thêm một phần tử
  vào list trong ValueNotifier mà màn hình không đổi, vì sao màn hình đã đóng vẫn báo "used after being disposed",
  vì sao SnackBar lỗi hiện lặp lại mỗi lần ViewModel notify, hay vì sao cả màn hình build lại khi chỉ một con số đổi.
  Khi lên Provider, Riverpod hay đọc code theo hướng dẫn kiến trúc của Flutter, họ không nhận ra mọi thứ vẫn quy về
  một danh sách callback được gọi đồng bộ.
---

# ChangeNotifier and ValueNotifier

## Vấn đề cần giải quyết

Ở [3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md), state sống trong một `State` và đổi bằng `setState`. Cách đó đủ cho **ephemeral state** (state cục bộ của một widget); phân biệt với app state và cách chọn giải pháp nằm ở [Tổng quan Session 04](../index.md). Khi màn hình có logic thật (tải dữ liệu, đang tải, lỗi, xoá rồi tải lại), nhét tất cả vào `State` gây ra ba vấn đề:

```dart
// Một màn hình tự tải dữ liệu bằng setState: logic, state và UI dính vào nhau.
class _TripListScreenState extends State<TripListScreen> {
  bool _loading = false;
  Object? _error;
  List<TripSummary> _trips = [];

  Future<void> _load() async {
    setState(() => _loading = true);
    try {
      final trips = await widget.repository.getTrips();
      setState(() => _trips = trips);          // lỗi nếu màn hình đã bị đóng: cần kiểm tra mounted
    } catch (e) {
      setState(() => _error = e);
    } finally {
      setState(() => _loading = false);
    }
  }
  // ... build() đọc _loading, _error, _trips; một widget khác muốn biết _trips thì không có đường nào.
}
```

- **Logic không tách được khỏi widget**: muốn test "tải lỗi thì hiện thông báo" phải dựng cả widget; không gọi được `_load()` từ một unit test thuần.
- **State không chia sẻ được**: một widget ở nhánh khác (badge số chuyến đi trên thanh điều hướng) không có cách nào nghe `_trips` đổi, trừ khi đẩy state lên tổ tiên chung rồi truyền xuống.
- **Rebuild quá rộng**: `setState` build lại toàn bộ `build()` của `State`, kể cả phần không đọc giá trị vừa đổi.

Cần một **object thường của Dart**, sống ngoài cây widget, giữ state và logic, và **báo cho ai quan tâm** khi nó đổi; chỉ phần widget đăng ký nghe build lại. Đó là vai trò của `Listenable`, `ChangeNotifier` và `ValueNotifier`, nền móng của `provider`, của hướng dẫn kiến trúc chính thức (MVVM), và của nhiều controller có sẵn trong framework (`TextEditingController`, `ScrollController`, `FocusNode`, `AnimationController`).

## Sau khi học xong

- Giải thích được Listenable, ChangeNotifier và ValueNotifier khác nhau ở đâu, và vì sao notifyListeners gọi listener đồng bộ nhưng widget chỉ build lại tối đa một lần mỗi frame.
- Phân biệt được ListenableBuilder, ValueListenableBuilder và AnimatedBuilder, và dùng tham số child để giới hạn phần cây bị build lại.
- Triển khai được ViewModel kiểu MVVM bằng ChangeNotifier kết hợp Command để quản lý trạng thái running, error, completed của từng hành động.
- Nhận diện được các bẫy thường gặp - mutate object bên trong ValueNotifier, dùng notifier sau dispose, gọi notifyListeners trong lúc build, tạo notifier trong build, override == trên ChangeNotifier.
- Giải thích được vì sao từ Flutter 3.50 ChangeNotifier được export lại từ package Dart thuần listen, và hệ quả với tầng dữ liệu và unit test.

## ChangeNotifier and ValueNotifier là gì?

`Listenable` là hợp đồng "cho đăng ký nghe tín hiệu thay đổi" (`addListener`, `removeListener`); `ChangeNotifier` là cài đặt chuẩn của hợp đồng đó, giữ một danh sách callback và gọi lần lượt, **đồng bộ**, mỗi khi `notifyListeners()` chạy; `ValueNotifier<T>` là `ChangeNotifier` giữ **một giá trị** và tự gọi `notifyListeners()` khi được gán giá trị khác giá trị cũ theo `==`.

**Mental model: chuông báo không kèm nội dung.** `ChangeNotifier` là một cái chuông với danh sách người đăng ký. Khi chuông reo, nó không nói *cái gì* đổi; mỗi người đăng ký tự quay lại đọc state hiện tại. `ValueNotifier` là chuông có người gác: chỉ reo khi giá trị mới thật sự khác giá trị cũ.

Vì thế listener không nhận tham số (chỉ `VoidCallback`), chuông reo bao nhiêu lần thì callback chạy bấy nhiêu lần, và người nghe là widget thì "quay lại đọc" nghĩa là build lại.

## Cách hoạt động

Từ Flutter 3.50, bốn class `Listenable`, `ValueListenable`, `ChangeNotifier`, `ValueNotifier` nằm trong package Dart thuần [`listen`](https://pub.dev/packages/listen) (publisher `flutter.dev`) và được `package:flutter/foundation.dart` export lại. Code Flutter vẫn import như cũ (`foundation.dart`, `widgets.dart` hay `material_ui.dart` đều có); lý do và hệ quả nằm ở Deep Dive và Lịch sử phát triển.

### 1. Listenable: một hợp đồng, nhiều nguồn, nhiều người nghe

`Listenable` chỉ có hai method: `addListener(VoidCallback)` và `removeListener(VoidCallback)`. Không có giá trị, không có kiểu dữ liệu sự kiện. Nhờ tối giản như vậy, rất nhiều thứ trong framework là `Listenable`:

| Nguồn | Là gì |
|---|---|
| `ChangeNotifier` | cài đặt chuẩn, để bạn kế thừa |
| `ValueNotifier<T>` | `ChangeNotifier` + `value` |
| `TextEditingController` | `ValueNotifier<TextEditingValue>` |
| `ScrollController`, `FocusNode` | `ChangeNotifier` |
| `Animation<T>`, `AnimationController` | `Listenable` (học ở [9.1.1 Animation Controller, Curves and Ticker](../../session_09/animations/controller_curves_ticker.md)) |

Nhiều thứ **nhận** một `Listenable` bất kỳ: `ListenableBuilder` (phần 5), `InheritedNotifier` ([3.1.2 InheritedWidget](../../session_03/widgets/inherited_widget.md)), `GoRouter(refreshListenable: ...)` ([8.1.1 GoRouter and Navigator 2.0](../../session_08/navigation/go_router_navigator2.md)), `CustomPainter(repaint: ...)`. Nguồn và người nghe không cần biết kiểu cụ thể của nhau.

#### Ví dụ: một trạng thái đăng nhập, hai người nghe

**Bài toán**: app thư viện sách cần (a) widget đọc trạng thái đăng nhập build lại khi nó đổi, và (b) router tự chuyển về màn đăng nhập khi đăng xuất; cả hai nghe **cùng một** object.

**Luồng chạy**:

1. `_BookstoreState` tạo một `BookstoreAuth` (một `ChangeNotifier`).
2. Nó đưa object đó cho `BookstoreAuthScope` (một `InheritedNotifier`): element của scope gọi `addListener`.
3. Nó cũng đưa object đó cho `GoRouter(refreshListenable: auth)`: router gọi `addListener`.
4. Người dùng bấm "Sign out"; `signOut()` gán `_signedIn = false` rồi gọi `notifyListeners()`.
5. Hai callback chạy lần lượt theo thứ tự đăng ký: scope đánh dấu cần notify dependent; router chạy lại `redirect` và đưa người dùng về `/sign-in`.

```mermaid
sequenceDiagram
    participant S as _BookstoreState
    participant A as BookstoreAuth
    participant I as BookstoreAuthScope element
    participant R as GoRouter
    S->>A: (1) tạo BookstoreAuth
    I->>A: (2) addListener
    R->>A: (3) addListener qua refreshListenable
    S->>A: (4) signOut, notifyListeners
    A->>I: (5) callback 1, đánh dấu notify dependent
    A->>R: (5) callback 2, chạy lại redirect
```

Phần `app.dart` dùng widget Material (`MaterialApp.router`), import từ `package:material_ui/material_ui.dart`; vì sao từ Flutter 3.50 không dùng `package:flutter/material.dart` nữa xem [3.2.1 Material 3 and Cupertino Styling](../../session_03/styling/material_cupertino_styling.md).

```dart
// lib/src/auth.dart
import 'package:flutter/widgets.dart';

class BookstoreAuth extends ChangeNotifier {               // (1)
  bool _signedIn = false;
  bool get signedIn => _signedIn;

  Future<void> signOut() async {
    await Future<void>.delayed(const Duration(milliseconds: 200));
    _signedIn = false;
    notifyListeners();                                     // (4)
  }

  Future<bool> signIn(String username, String password) async {
    await Future<void>.delayed(const Duration(milliseconds: 200));
    _signedIn = true;                                      // sample chấp nhận mọi mật khẩu
    notifyListeners();
    return _signedIn;
  }

  static BookstoreAuth of(BuildContext context) => context
      .dependOnInheritedWidgetOfExactType<BookstoreAuthScope>()!
      .notifier!;
}

class BookstoreAuthScope extends InheritedNotifier<BookstoreAuth> {
  const BookstoreAuthScope({required super.notifier, required super.child, super.key});
}

// lib/src/app.dart (rút gọn)
import 'package:go_router/go_router.dart';
import 'package:material_ui/material_ui.dart';

class _BookstoreState extends State<Bookstore> {
  final BookstoreAuth auth = BookstoreAuth();              // (1)

  late final GoRouter _router = GoRouter(
    refreshListenable: auth,                               // (3)
    redirect: (context, state) {
      final signedIn = BookstoreAuth.of(context).signedIn;
      if (!signedIn && state.uri.toString() != '/sign-in') return '/sign-in';
      return null;
    },
    routes: [/* ... */],
  );

  @override
  Widget build(BuildContext context) => MaterialApp.router(
        routerConfig: _router,
        builder: (context, child) =>
            BookstoreAuthScope(notifier: auth, child: child!), // (2)
      );
}
```

Chuyển thể từ `navigation_and_routing/lib/src/auth.dart` và `lib/src/app.dart` của flutter/samples. Phần đổi: `redirect` và `routes` rút gọn; sample tạo `GoRouter` ngay trong `build`, ở đây tạo một lần bằng `late final` để không dựng router mới mỗi lần `_BookstoreState` build lại; bỏ override `==`/`hashCode` của `BookstoreAuth` (lý do ở Sai lầm 7).

**Kết quả**: bấm "Sign out" ở bất kỳ đâu, router đưa về `/sign-in`, và mọi widget đọc `BookstoreAuth.of(context)` build lại. `BookstoreAuth` không import gì về router hay widget nào nghe nó.

### 2. ChangeNotifier: danh sách callback và notifyListeners đồng bộ

`ChangeNotifier` là một `mixin class` (từ Dart 3 / Flutter 3.10), nên dùng được cả `extends ChangeNotifier` lẫn `with ChangeNotifier` (cú pháp mixin xem [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md)). Bên trong nó chỉ có một mảng callback và một bộ đếm:

- `addListener(cb)`: thêm `cb` vào cuối mảng, O(1) (mảng gấp đôi khi đầy). Cùng một callback thêm hai lần thì được gọi hai lần.
- `removeListener(cb)`: tìm từ đầu mảng theo `==`, xoá **lần xuất hiện đầu tiên**, O(N).
- `notifyListeners()`: duyệt mảng và gọi từng callback **ngay trong call stack hiện tại**, O(N). Không có hàng đợi, không có microtask, không chờ frame.
- `hasListeners` (`@protected`): có ai đang nghe không, hữu ích để bắt đầu hoặc dừng một nguồn tốn tài nguyên.

"Đồng bộ" có hai hệ quả quan trọng:

1. **Khi `notifyListeners()` trả về, mọi listener đã chạy xong.** Listener có side effect (log, SnackBar, điều hướng, sửa lại chính notifier) chạy ngay, trước dòng code kế tiếp của người gọi; ví dụ compass ở mục Ví dụ thực tế có một hệ quả bất ngờ của điều này.
2. **Widget không build lại ngay.** Listener của widget (trong `ListenableBuilder`) chỉ gọi `setState`, tức đánh dấu element dirty; build xảy ra ở frame kế tiếp. Ba lần `notifyListeners()` liên tiếp trong một đoạn code đồng bộ chỉ cho **một** lần build (dirty list đã học ở 3.1.1).

Quy ước khi viết lớp con: **đổi state trước, notify sau**, và chỉ notify khi state thật sự đổi. Field để private, chỉ lộ getter, để không ai đổi state mà quên notify.

#### Ví dụ: đồng hồ bấm giờ có danh sách vòng

**Bài toán**: đồng hồ bấm giờ có nút "Vòng" ghi lại thời điểm mỗi vòng. Màn hình hiện danh sách vòng; một dòng tóm tắt "vòng nhanh nhất" ở chỗ khác cũng phải cập nhật. Logic phải test được không cần widget.

**Luồng chạy**:

1. Màn hình và dòng tóm tắt cùng `addListener` vào `LapRecorder`.
2. Người dùng bấm "Vòng": `lap()` tính thời lượng vòng, thêm vào list private.
3. `lap()` gọi `notifyListeners()`: cả hai listener chạy ngay, theo thứ tự đăng ký, trước khi `lap()` trả về.
4. Listener của widget chỉ `setState`; frame sau mới build lại.
5. `reset()` khi list đã rỗng thì không notify (state không đổi).

```mermaid
sequenceDiagram
    participant U as Nút Vòng
    participant L as LapRecorder
    participant W1 as Danh sách vòng
    participant W2 as Dòng tóm tắt
    W1->>L: (1) addListener
    W2->>L: (1) addListener
    U->>L: (2) lap, thêm vòng vào list
    L->>W1: (3) callback, setState
    L->>W2: (3) callback, setState
    Note over W1,W2: (4) frame sau mới build lại
```

```dart
// lib/stopwatch/lap_recorder.dart
import 'dart:collection';
import 'package:flutter/foundation.dart';

class LapRecorder extends ChangeNotifier {
  LapRecorder(this._stopwatch);

  final Stopwatch _stopwatch;
  final List<Duration> _laps = [];
  Duration _lastSplit = Duration.zero;

  UnmodifiableListView<Duration> get laps => UnmodifiableListView(_laps);

  Duration? get fastest =>
      _laps.isEmpty ? null : _laps.reduce((a, b) => a < b ? a : b);

  void lap() {
    final now = _stopwatch.elapsed;
    _laps.add(now - _lastSplit);                          // (2) đổi state trước
    _lastSplit = now;
    notifyListeners();                                    // (3) rồi mới báo
  }

  void reset() {
    if (_laps.isEmpty) return;                            // (5) không đổi thì không báo
    _laps.clear();
    _lastSplit = Duration.zero;
    notifyListeners();
  }
}
```

```dart
// test/stopwatch/lap_recorder_test.dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  test('lap thêm một vòng và báo đúng một lần', () {
    final recorder = LapRecorder(Stopwatch()..start());
    var notified = 0;
    recorder.addListener(() => notified++);               // (1)

    recorder.lap();                                       // (2)(3)

    expect(recorder.laps, hasLength(1));
    expect(notified, 1);                                  // listener đã chạy xong khi lap() trả về
    recorder.reset();
    recorder.reset();                                     // (5) lần hai không báo
    expect(notified, 2);
    recorder.dispose();
  });
}
```

Tình huống minh hoạ do bài tự dựng. `UnmodifiableListView` theo khuyến nghị trong [UI layer case study](https://docs.flutter.dev/app-architecture/case-study/ui-layer): widget đọc được list nhưng không sửa được.

**Kết quả**: test chạy bằng `test()` thường, không cần `testWidgets`; `notified` tăng đúng một mỗi lần state đổi. Trên UI, danh sách và dòng tóm tắt cùng cập nhật ở frame kế tiếp.

### 3. dispose và vòng đời: ai tạo thì người đó huỷ

`ChangeNotifier` không biết gì về cây widget hay lifecycle, và mỗi listener giữ tham chiếu tới người nghe (thường là một `State`). Vì thế có hai nghĩa vụ:

- **Người nghe** phải `removeListener` khi không nghe nữa (thường trong `State.dispose`). `ListenableBuilder`, `ValueListenableBuilder`, `InheritedNotifier` tự làm việc này; tự `addListener` thì tự gỡ.
- **Người sở hữu** (nơi gọi constructor) phải gọi `dispose()` khi hết dùng. `dispose()` xoá mảng listener và đánh dấu object đã huỷ.

Sau `dispose()`, trong debug mode, `addListener`, `notifyListeners` và `dispose` lần hai báo lỗi *"A X was used after being disposed. Once you have called dispose() on a X, it can no longer be used."* `removeListener` thì **được phép** gọi sau dispose (source ghi rõ: người sở hữu thường bị huỷ sớm hơn người nghe một frame). Gọi `dispose()` **trong lúc** `notifyListeners()` đang chạy (listener huỷ chính notifier) cũng bị assert chặn. Ở release mode các assert không chạy và `notifyListeners()` trên object đã huỷ không làm gì vì mảng rỗng, nên lỗi chỉ lộ ra ở debug.

Lỗi hay gặp nhất là **hành động async kết thúc sau khi màn hình đã đóng**: ViewModel gọi API, người dùng bấm back, `State.dispose` huỷ ViewModel, rồi API trả về và ViewModel gọi `notifyListeners()`.

#### Ví dụ: màn hồ sơ đóng trước khi tải xong

**Bài toán**: màn hồ sơ tải dữ liệu mất vài giây; người dùng mở rồi bấm back ngay. Không được ném lỗi "used after being disposed".

**Luồng chạy**:

1. `_ProfileScreenState.initState` tạo `ProfileViewModel`, ViewModel bắt đầu `load()`.
2. Người dùng bấm back; `_ProfileScreenState.dispose` gọi `viewModel.dispose()`.
3. `ProfileViewModel.dispose` ghi `_disposed = true` rồi gọi `super.dispose()`.
4. `await` trong `load()` hoàn thành; trước khi notify, ViewModel kiểm tra `_disposed` và dừng.

```mermaid
sequenceDiagram
    participant S as _ProfileScreenState
    participant VM as ProfileViewModel
    participant R as UserRepository
    S->>VM: (1) tạo và load
    VM->>R: getUser, đang chờ
    S->>VM: (2) back, dispose
    VM->>VM: (3) _disposed = true, super.dispose
    R-->>VM: (4) trả về user
    VM->>VM: (4) thấy _disposed, không notify
```

```dart
// lib/profile/profile_view_model.dart
import 'package:flutter/foundation.dart';

class ProfileViewModel extends ChangeNotifier {
  ProfileViewModel(this._userRepository) {
    load();                                               // (1)
  }

  final UserRepository _userRepository;
  User? _user;
  bool _disposed = false;

  User? get user => _user;

  Future<void> load() async {
    final user = await _userRepository.getUser();         // có thể mất vài giây
    if (_disposed) return;                                // (4) màn hình đã đóng
    _user = user;
    notifyListeners();
  }

  @override
  void dispose() {
    _disposed = true;                                     // (3)
    super.dispose();                                      // @mustCallSuper
  }
}

// lib/profile/profile_screen.dart
class _ProfileScreenState extends State<ProfileScreen> {
  late final ProfileViewModel _viewModel =
      ProfileViewModel(widget.userRepository);            // (1) State sở hữu ViewModel

  @override
  void dispose() {
    _viewModel.dispose();                                 // (2) người tạo thì người huỷ
    super.dispose();
  }
  // build() dùng ListenableBuilder(listenable: _viewModel, ...), xem phần 5
}
```

Tình huống minh hoạ do bài tự dựng; cách `State` sở hữu và huỷ ViewModel giống `HomeScreenContainer` của `compass_app` (`ui/home/widgets/home_screen_container.dart`).

**Kết quả**: mở rồi back ngay, console debug không có lỗi. Bỏ dòng kiểm tra `_disposed` thì debug mode báo "A ProfileViewModel was used after being disposed" khi API trả về. `compass_app` không chặn trường hợp này (xem ghi chú dưới ví dụ compass). Cách `provider` tự gọi `dispose` học ở [4.2.1 Provider](provider.md).

### 4. ValueNotifier: một giá trị, so sánh bằng ==

`ValueNotifier<T>` thêm đúng một thứ vào `ChangeNotifier`: field `value`. Setter của nó, trong source package `listen`, chỉ có ba dòng:

```dart
set value(T newValue) {
  if (_value == newValue) return;   // giống giá trị cũ theo == thì không báo
  _value = newValue;
  notifyListeners();
}
```

Từ đó suy ra mọi hành vi:

- **Gán lại cùng giá trị không báo.** `counter.value = 10` hai lần chỉ báo lần đầu. Đây là "người gác chuông" của mental model.
- **Mutate bên trong không báo.** `ValueNotifier<List<String>>` mà gọi `value.add('x')` thì `value` vẫn là cùng một list, setter không chạy, không ai được báo. Tài liệu chính thức (bổ sung từ Flutter 3.41) nói rõ: `ValueNotifier` hợp nhất với kiểu **bất biến**; với dữ liệu mutable, kế thừa `ChangeNotifier` và tự gọi `notifyListeners()`.
- **`==` quyết định tất cả.** List, Map, Set mặc định so sánh **danh tính**, nên phải gán một collection mới. Class override `==` theo nội dung (record, class tạo bằng `freezed`) thì gán bản sao bằng nội dung cũng không báo ([1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md)).
- `ValueNotifier` cài đặt `ValueListenable<T>`, giao diện **chỉ đọc**; lộ ra ngoài kiểu này để widget đọc được nhưng không gán được.

Đây gần như đúng ngữ nghĩa của `StateFlow` bên Android: luôn có giá trị hiện tại, và bỏ qua giá trị mới bằng `equals` với giá trị cũ (xem bài [Flow](../../../../knowledge/android/docs/session_07/design_pattern/observer/flow.md)). Khác biệt: `StateFlow` phát *giá trị* cho collector qua coroutine, còn `ValueNotifier` chỉ reo chuông đồng bộ, người nghe tự đọc `value`.

#### Ví dụ: bộ lọc nhãn của danh sách việc cần làm

**Bài toán**: danh sách việc cần làm có hàng chip nhãn ("Công việc", "Gia đình"…); chọn hoặc bỏ chọn một chip thì danh sách lọc lại. Tập nhãn đang chọn được giữ trong một `ValueNotifier<Set<String>>`.

**Luồng chạy**:

1. `selectedTags` khởi tạo bằng một set rỗng.
2. Cách sai: `selectedTags.value.add(tag)` sửa chính set cũ; setter không chạy, không ai được báo.
3. Cách đúng: tạo set mới gồm phần tử cũ cộng `tag`, gán vào `value`.
4. Setter so sánh set mới với set cũ bằng `==` (danh tính): khác object nên `notifyListeners()`.

```mermaid
flowchart TD
    A["(1) selectedTags.value = rỗng"] --> B{"Cách cập nhật"}
    B -->|"(2) value.add(tag)"| C["Cùng một Set, setter không chạy"]
    C --> D["Không ai được báo, UI đứng yên"]
    B -->|"(3) value = {...value, tag}"| E["Set mới được gán"]
    E --> F["(4) == khác, notifyListeners"]
    F --> G["Danh sách lọc lại"]
```

```dart
// lib/todos/tag_filter.dart
import 'package:flutter/foundation.dart';

final selectedTags = ValueNotifier<Set<String>>(<String>{});  // (1)

void toggleTagWrong(String tag) {
  selectedTags.value.add(tag);                                // (2) SAI: mutate tại chỗ
}

void toggleTag(String tag) {
  final current = selectedTags.value;
  selectedTags.value = current.contains(tag)                  // (3) gán set mới
      ? ({...current}..remove(tag))
      : {...current, tag};                                    // (4) setter so sánh rồi báo
}
```

Tình huống minh hoạ do bài tự dựng. Biến top-level ở đây chỉ để ví dụ ngắn; trong app thật notifier thuộc về một `State` hoặc ViewModel và được `dispose`.

**Kết quả**: dùng `toggleTagWrong`, chip không phản hồi dù debugger thấy set đã có nhãn mới; chỉ khi thứ khác làm widget build lại thì lọc mới "đột nhiên" đúng. Dùng `toggleTag`, danh sách lọc lại ngay frame sau.

### 5. Lắng nghe trong widget: ListenableBuilder, ValueListenableBuilder, AnimatedBuilder

Tự `addListener` trong `initState`, `removeListener` trong `dispose`, gọi `setState` trong callback, và xử lý cả trường hợp widget cha đưa vào một notifier khác (`didUpdateWidget`) là đoạn code lặp lại ở mọi nơi. Framework gói nó thành ba widget:

| Widget | Nhận | Builder | Dùng khi |
|---|---|---|---|
| `ListenableBuilder` (từ Flutter 3.10) | `Listenable` bất kỳ | `(context, child)` | nghe `ChangeNotifier`, ViewModel, `FocusNode`, `Listenable.merge` |
| `ValueListenableBuilder<T>` | `ValueListenable<T>` | `(context, value, child)` | nghe một `ValueNotifier`, nhận sẵn `value` |
| `AnimatedBuilder` | `Listenable` (tham số `animation`) | `(context, child)` | nghe animation; từ 3.10 chỉ là lớp con của `ListenableBuilder`, khác tên tham số |

Cả ba đều là `StatefulWidget` mà `State` làm đúng bốn việc (đọc được trong `widgets/transitions.dart` và `widgets/value_listenable_builder.dart`):

1. `initState`: `addListener(_handleChange)`.
2. `_handleChange`: `setState(() {})` (riêng `ValueListenableBuilder` chép `value` mới vào field trong `setState`).
3. `didUpdateWidget`: nếu `oldWidget.listenable != widget.listenable` thì gỡ khỏi cái cũ, đăng ký cái mới.
4. `dispose`: `removeListener`.

Phạm vi rebuild là **chỉ hàm `builder`**: widget cha và anh em không build lại. Tham số **`child`** là phần cây tạo **một lần** ở ngoài và chuyển nguyên vào `builder`; vì là cùng một instance qua các lần build, framework bỏ qua build lại nhánh đó (cơ chế học ở [10.1.1 Three Trees: Widget, Element, RenderObject](../../session_10/internals/three_trees_rendering.md)). Quy tắc: phần nào **không đọc** notifier thì đưa vào `child`.

So với Android: `ListenableBuilder` giống `collectAsStateWithLifecycle()` trong Compose hay `LiveData.observe(viewLifecycleOwner)`: gắn việc nghe vào vòng đời phần UI. Flutter không có `LifecycleOwner`; vòng đời là thời gian widget nằm trên cây.

#### Ví dụ: viền ô nhập đổi màu khi có focus

**Bài toán**: bọc một nhóm ô nhập trong khung, khung đổi màu nền và viền khi bất kỳ ô nào bên trong có focus. `FocusNode` là một `ChangeNotifier`, báo mỗi khi `hasFocus` đổi. Các ô nhập bên trong không được build lại chỉ vì khung đổi màu.

**Luồng chạy**:

1. `_FocusListenerContainerState` tạo `FocusNode` làm field, huỷ trong `dispose`.
2. `ListenableBuilder` nghe `_focusNode`; phần `Focus(child: widget.child)` được tạo một lần và truyền qua `child`.
3. Người dùng chạm một ô nhập bên trong; `_focusNode` notify.
4. `ListenableBuilder` `setState`; frame sau chỉ `builder` chạy lại, dựng `Container` với màu mới quanh **cùng** `child`.

```mermaid
sequenceDiagram
    participant U as Người dùng
    participant F as _focusNode
    participant LB as ListenableBuilder
    participant C as child gồm các ô nhập
    LB->>F: (2) addListener, child tạo một lần
    U->>F: (3) chạm ô nhập, hasFocus đổi, notify
    F->>LB: (4) callback, setState
    LB->>LB: (4) frame sau chạy builder, Container màu mới
    Note over C: child là cùng instance, không build lại
```

```dart
// lib/focus_listener_container.dart
import 'package:material_ui/material_ui.dart';

class FocusListenerContainer extends StatefulWidget {
  const FocusListenerContainer({
    super.key,
    this.focusedSide,
    this.focusedColor = Colors.black12,
    required this.child,
  });

  final BorderSide? focusedSide;
  final Color? focusedColor;
  final Widget child;

  @override
  State<FocusListenerContainer> createState() => _FocusListenerContainerState();
}

class _FocusListenerContainerState extends State<FocusListenerContainer> {
  final FocusNode _focusNode = FocusNode();               // (1)

  @override
  void dispose() {
    _focusNode.dispose();                                 // (1) State tạo thì State huỷ
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return ListenableBuilder(
      listenable: _focusNode,                             // (2)
      child: Focus(                                       // (2) tạo một lần, không đọc _focusNode
        focusNode: _focusNode,
        skipTraversal: true,
        canRequestFocus: false,
        child: widget.child,
      ),
      builder: (context, child) {                         // (4) chỉ phần này chạy lại
        return Container(
          padding: const EdgeInsets.all(8),
          decoration: ShapeDecoration(
            color: _focusNode.hasFocus ? widget.focusedColor : null,
            shape: const RoundedRectangleBorder().copyWith(
              side: _focusNode.hasFocus ? widget.focusedSide : null,
            ),
          ),
          child: child,
        );
      },
    );
  }
}
```

Chuyển thể từ `packages/flutter/examples/api/lib/widgets/transitions/listenable_builder.0.dart` (Flutter 3.50), rút gọn tham số `border`/`padding`; sample gốc vẫn import `package:flutter/material.dart`. Với `ValueNotifier`, `examples/api/lib/widgets/value_listenable_builder/value_listenable_builder.0.dart` minh hoạ cùng ý: `FlutterLogo` nằm trong `child` nên không build lại khi bộ đếm tăng.

**Kết quả**: chạm vào một ô nhập, khung đổi màu; "Track widget rebuilds" của Flutter Inspector chỉ thấy `ListenableBuilder` và `Container` build lại, các `TextField` bên trong thì không.

### 6. Listenable.merge: nghe nhiều nguồn cùng lúc

`Listenable.merge([a, b, c])` trả về một `Listenable` mà `addListener(cb)` chỉ đơn giản là gọi `a.addListener(cb)`, `b.addListener(cb)`… (phần tử `null` bị bỏ qua). Không có gì được gộp hay khử trùng lặp:

- Hai nguồn cùng notify thì `cb` chạy **hai lần**. Với `ListenableBuilder` không sao, vì hai `setState` trong cùng frame vẫn chỉ cho một lần build.
- Mỗi lần gọi `Listenable.merge` tạo **object mới**, và object đó không override `==`. Gọi nó trong `build` làm `didUpdateWidget` của builder thấy "listenable khác" mỗi lần cha build lại, nên gỡ ra rồi đăng ký lại. Đúng về chức năng nhưng lãng phí; tạo một lần trong `State`.

#### Ví dụ: nút "Đăng nhập" chỉ bật khi đã nhập đủ email và mật khẩu

**Bài toán**: form đăng nhập có hai ô; nút "Đăng nhập" chỉ bật khi cả hai ô có nội dung. `TextEditingController extends ValueNotifier<TextEditingValue>` (gán `controller.text` tạo `TextEditingValue` mới và báo), nên gộp hai controller là đủ, không cần `onChanged` hay `setState` cho cả form.

**Luồng chạy**:

1. `State` tạo hai controller và `_bothFields = Listenable.merge([...])` **một lần**.
2. `ListenableBuilder` chỉ bọc nút, nghe `_bothFields`, tức nghe cả hai controller.
3. Người dùng gõ vào ô email; controller email notify.
4. Builder chạy lại, tính `canSubmit` từ text hiện tại của cả hai controller.

```mermaid
flowchart LR
    E["Controller email"] --> M["(1) Listenable.merge"]
    P["Controller mật khẩu"] --> M
    M --> B["(2) ListenableBuilder bọc nút"]
    T["(3) gõ vào ô email"] --> E
    B --> C["(4) tính canSubmit, bật hoặc tắt nút"]
```

```dart
// lib/src/sign_in_form.dart
import 'package:material_ui/material_ui.dart';

class _SignInFormState extends State<SignInForm> {
  final _email = TextEditingController();
  final _password = TextEditingController();
  late final Listenable _bothFields = Listenable.merge([_email, _password]); // (1)

  @override
  void dispose() {
    _email.dispose();
    _password.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        TextFormField(controller: _email, decoration: const InputDecoration(labelText: 'Email')),
        TextFormField(controller: _password, obscureText: true,
            decoration: const InputDecoration(labelText: 'Password')),
        ListenableBuilder(
          listenable: _bothFields,                                          // (2)
          builder: (context, _) {
            final canSubmit = _email.text.isNotEmpty && _password.text.isNotEmpty; // (4)
            return FilledButton(
              onPressed: canSubmit ? () => widget.onSubmit(_email.text, _password.text) : null,
              child: const Text('Sign in'),
            );
          },
        ),
      ],
    );
  }
}
```

Chuyển thể từ `form_app/lib/src/sign_in_http.dart` của flutter/samples: sample gốc lưu giá trị qua `onChanged` vào `FormData`; hai controller, `Listenable.merge` và logic bật nút là phần thêm.

**Kết quả**: nút bị tắt đến khi cả hai ô có ký tự; gõ vào ô nào thì chỉ nút build lại, hai `TextFormField` không build lại theo `ListenableBuilder` (chúng tự cập nhật theo controller của riêng mình).

### 7. ViewModel kiểu MVVM và Command

Hướng dẫn kiến trúc chính thức ([Guide to app architecture](https://docs.flutter.dev/app-architecture/guide)) chia mỗi tính năng thành **View** (widget) và **ViewModel** (class Dart giữ UI state và logic UI), quan hệ một-một, phía dưới là repository và service (tổ chức tầng học ở [8.2.1 App Architecture and Layers](../../session_08/architecture/app_architecture_layers.md)). Trong `compass_app`, ViewModel `extends ChangeNotifier`: cập nhật state rồi `notifyListeners()`, View bọc trong `ListenableBuilder` build lại.

Một ViewModel thường có nhiều **hành động** (tải, xoá, sửa), mỗi hành động có trạng thái riêng, dễ thành một đống `runningLoad`, `errorLoad`, `runningDelete`… Hướng dẫn [The command pattern](https://docs.flutter.dev/app-architecture/design-patterns/command) tách mỗi hành động thành một **Command**: một `ChangeNotifier` nhỏ bọc một hàm async, lộ ra `running`, `error`, `completed`, và tự chặn chạy chồng (bấm nút hai lần). Vì Command cũng là `Listenable`, View nghe riêng được từng Command.

**Luồng chạy của `Command._execute`** (theo `compass_app/app/lib/utils/command.dart`):

1. Đang chạy thì bỏ qua lần gọi mới.
2. Đặt `_running = true`, xoá kết quả cũ, `notifyListeners()`: nút chuyển sang trạng thái đang tải.
3. `await action()`; action trả về `Result<T>` (`Ok` hoặc `Error`, một sealed class, học ở [1.2.5](../../session_01/dart/classes_mixins_sealed.md)), không ném exception.
4. `finally`: `_running = false`, `notifyListeners()`: View đọc `completed` hoặc `error`.
5. View xử lý xong kết quả (hiện SnackBar) thì gọi `clearResult()`, nếu không, lần notify sau lại thấy `error` và hiện SnackBar lần nữa.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running: "(2) execute, notify"
    Running --> Running: "(1) execute lại, bỏ qua"
    Running --> Completed: "(4) Ok, notify"
    Running --> Failed: "(4) Error, notify"
    Completed --> Idle: "(5) clearResult"
    Failed --> Idle: "(5) clearResult"
```

```dart
// lib/utils/command.dart
import 'dart:async';
import 'package:flutter/foundation.dart';
import 'result.dart';

typedef CommandAction0<T> = Future<Result<T>> Function();
typedef CommandAction1<T, A> = Future<Result<T>> Function(A);

abstract class Command<T> extends ChangeNotifier {
  bool _running = false;
  bool get running => _running;

  Result<T>? _result;
  bool get error => _result is Error;
  bool get completed => _result is Ok;
  Result? get result => _result;

  void clearResult() {                                    // (5)
    _result = null;
    notifyListeners();
  }

  Future<void> _execute(CommandAction0<T> action) async {
    if (_running) return;                                 // (1) chặn bấm hai lần

    _running = true;                                      // (2)
    _result = null;
    notifyListeners();

    try {
      _result = await action();                           // (3)
    } finally {
      _running = false;                                   // (4)
      notifyListeners();
    }
  }
}

class Command0<T> extends Command<T> {
  Command0(this._action);
  final CommandAction0<T> _action;
  Future<void> execute() => _execute(_action);
}

class Command1<T, A> extends Command<T> {
  Command1(this._action);
  final CommandAction1<T, A> _action;
  Future<void> execute(A argument) => _execute(() => _action(argument));
}
```

Lấy từ `compass_app/app/lib/utils/command.dart` của flutter/samples; chỉ bỏ doc comment và viết `execute` dạng `=>` thay cho `async { await ... }`. `Result`, `Ok`, `Error` nằm ở `utils/result.dart` cùng sample (lưu ý `Error` của sample che `Error` của `dart:core` trong file import nó). Tài liệu chính thức cũng nhắc package [`command_it`](https://pub.dev/packages/command_it) nếu muốn bản dựng sẵn.

Hai điều đáng chú ý về thiết kế này:

- **Hai mức nghe.** Nghe *Command* để biết hành động đang chạy hay lỗi; nghe *ViewModel* để biết dữ liệu đổi. Tách hai mức giúp spinner không làm build lại danh sách và ngược lại.
- **Kết quả là state, không phải event.** `error` tồn tại đến khi có người `clearResult()`. ChangeNotifier không có kênh event một lần như `SharedFlow`/`Channel` bên Android, nên View phải tự "tiêu thụ" kết quả; BLoC có `BlocListener` ([4.2.3 BLoC and Cubit](bloc_cubit.md)), Riverpod có `ref.listen` ([4.2.2 Riverpod](riverpod.md)).

Đối chiếu Android: ViewModel ở đây **không** phải `androidx.lifecycle.ViewModel`. Flutter không tạo lại màn hình khi xoay, nên không cần kho giữ ViewModel qua configuration change; ViewModel chỉ là object thường mà một `State` (hoặc `provider`) tạo và huỷ, các getter cộng `notifyListeners()` thay cho `StateFlow<UiState>` (xem [ViewModel](../../../../knowledge/android/docs/session_06/viewmodel.md) bên Android).

## Deep Dive: bên trong ChangeNotifier của package listen

Source `listen` 1.0.1 (`lib/src/listen.dart`, cùng mã nguồn với `change_notifier.dart` trước 3.50) giải thích các hành vi ở trên.

**Mảng cố định thay cho list động.** Listener nằm trong `List<VoidCallback?>` độ dài cố định, kèm `_count` là số listener thật. Đầy thì cấp phát mảng gấp đôi; xoá ngoài lúc notify thì dồn phần tử về trước, và nếu còn không quá nửa mảng thì cấp phát mảng nhỏ hơn. Mảng rỗng ban đầu là mảng tĩnh dùng chung (`_emptyListeners`). Thiết kế này có từ PR #71947 (Flutter 2.5); bản cũ chép toàn bộ danh sách mỗi lần notify.

**Xoá listener trong lúc đang notify.** `notifyListeners()` tăng `_notificationCallStackDepth`, chốt `end = _count` rồi duyệt `0..end`. Listener gọi `removeListener` trong lúc duyệt thì phần tử bị đặt thành `null` (không dồn mảng); khi lần duyệt ngoài cùng kết thúc (`depth` về 0) mảng mới được nén. Hệ quả:

- Listener **thêm vào trong lúc notify** không được gọi ở lần đó (nằm sau `end`).
- Listener **bị gỡ trong lúc notify** không được gọi nếu chưa tới lượt.
- `notifyListeners()` **lồng nhau** được phép; vì thế cần bộ đếm độ sâu thay vì một cờ.
- Callback đăng ký hai lần mà gỡ một lần trong lúc notify vẫn được gọi tiếp (tài liệu `addListener` ghi rõ).

**Lỗi trong listener.** Mỗi lời gọi listener nằm trong `try/catch`; lỗi được chuyển cho `Listenable.onError(error, stack, ErrorContext.listener)`. Package `listen` là Dart thuần nên mặc định `onError` **ném lại** lỗi. Flutter thay hàm này trong `BindingBase.initInstances` (`_initListenable` ở `foundation/binding.dart`): lỗi listener được `FlutterError.reportError` với ngữ cảnh *"while dispatching notifications for Listenable"* rồi vòng duyệt **tiếp tục**; lỗi assert (dùng sau dispose, vốn là `StateError`) được ném lại dưới dạng `FlutterError`. Vì vậy trong app đang chạy, hành vi giống trước 3.50. Khác biệt lộ ra khi **chưa có binding** (code Dart thuần, hay `test()` thường chưa gọi `TestWidgetsFlutterBinding.ensureInitialized()`). Chạy thử với `listen` 1.0.1 trên Dart 3.13 cho thấy: lỗi của listener đầu tiên bay ra khỏi `notifyListeners()`, các listener sau **không chạy**, và vì `_notificationCallStackDepth--` không nằm trong `finally`, bộ đếm kẹt ở 1, nên `dispose()` sau đó (khi bật assert) báo nhầm "called during the call to notifyListeners()". Ở tầng Dart thuần, listener không nên ném lỗi.

**Theo dõi rò rỉ.** `addListener` (và constructor của `ValueNotifier`) gọi `maybeDispatchObjectCreation`, còn `dispose` báo đã huỷ, qua hai hook `Listenable.debugMaybeDispatchCreated`/`debugMaybeDispatchDisposed`. Constructor của `FlutterMemoryAllocations` (`foundation/memory_allocations.dart`, khi `kFlutterMemoryAllocationsEnabled`) nối hai hook này vào luồng sự kiện mà `leak_tracker` và DevTools đọc để phát hiện notifier không bao giờ được `dispose` (DevTools học ở [2.2.2 DevTools and Debugging](../../session_02/tooling/devtools_debugging.md)). Các lời gọi nằm trong `assert`, không tốn gì ở release.

**Vì sao không dùng Stream?** Sự kiện của `Stream` ([1.3.2 Streams](../../session_01/async/streams.md)) đi qua microtask, có subscription object, có lỗi và done riêng. Với hàng nghìn listener nhỏ trong framework (mỗi `FocusNode`, `ScrollController`, animation tick mỗi frame), một mảng callback gọi đồng bộ rẻ hơn và dễ đoán thứ tự hơn; đổi lại là O(N) mỗi lần notify và gỡ (phần 2), nên `ChangeNotifier` hợp với số ít listener.

## Ví dụ thực tế

### Ví dụ: màn danh sách chuyến đi của compass_app

**Bài toán**: màn Home của app lên lịch trình du lịch hiện danh sách chuyến đi của người dùng. Khi mở màn hình: hiện spinner trong lúc tải, hiện nút "Thử lại" nếu lỗi. Vuốt một chuyến đi để xoá: chỉ bỏ dòng khỏi danh sách khi xoá thành công, rồi hiện SnackBar báo đã xoá hoặc báo lỗi.

**Luồng chạy**:

1. `HomeScreenContainer` (một `State`) tạo `HomeViewModel` trong `initState`, huỷ trong `dispose`.
2. Constructor ViewModel tạo `load = Command0(_load)..execute()`: tải ngay, `load` notify `running = true`.
3. `ListenableBuilder` ngoài nghe `load`: đang chạy thì spinner, lỗi thì nút "Thử lại", xong thì trả về `child`.
4. `child` là `ListenableBuilder` trong nghe **ViewModel**: dựng danh sách từ `viewModel.bookings`.
5. `_load` lấy dữ liệu từ repository, gán vào field, `notifyListeners()` trong `finally`; `load` notify `running = false`.
6. Người dùng vuốt một dòng: `confirmDismiss` gọi `deleteBooking.execute(id)` và `await`.
7. `_deleteBooking` xoá rồi tải lại danh sách; thành công thì `notifyListeners()` của ViewModel (builder trong build lại với danh sách mới).
8. `finally` của `_execute` notify; `_onResult` (đăng ký bằng `addListener` trong `initState`) chạy **đồng bộ ngay lúc đó**, thấy `completed` hoặc `error`, gọi `clearResult()` rồi hiện SnackBar. Chỉ sau đó `await` ở bước 6 mới trả về.

```mermaid
sequenceDiagram
    participant V as HomeScreen
    participant VM as HomeViewModel
    participant L as Command load
    participant D as Command deleteBooking
    participant R as BookingRepository
    V->>VM: (1) container tạo ViewModel
    VM->>L: (2) execute, running = true
    L-->>V: (3) builder ngoài hiện spinner
    L->>R: (5) getBookingsList
    R-->>VM: (5) Ok, gán bookings, notify
    L-->>V: (3)(4) running = false, hiện danh sách
    V->>D: (6) vuốt dòng, execute(id)
    D->>R: (7) delete rồi tải lại
    R-->>VM: (7) Ok, notify, danh sách build lại
    D-->>V: (8) completed, _onResult, clearResult, SnackBar, rồi execute trả về
```

```dart
// lib/ui/home/view_models/home_viewmodel.dart
import 'package:flutter/foundation.dart';
import '../../../utils/command.dart';
import '../../../utils/result.dart';

class HomeViewModel extends ChangeNotifier {
  HomeViewModel({
    required BookingRepository bookingRepository,
    required UserRepository userRepository,
  })  : _bookingRepository = bookingRepository,
        _userRepository = userRepository {
    load = Command0(_load)..execute();                    // (2)
    deleteBooking = Command1(_deleteBooking);
  }

  final BookingRepository _bookingRepository;             // repository private: View không chạm tới tầng dữ liệu
  final UserRepository _userRepository;
  List<BookingSummary> _bookings = [];
  User? _user;

  late Command0 load;
  late Command1<void, int> deleteBooking;

  List<BookingSummary> get bookings => _bookings;
  User? get user => _user;

  Future<Result> _load() async {
    try {
      final result = await _bookingRepository.getBookingsList();
      switch (result) {
        case Ok<List<BookingSummary>>():
          _bookings = result.value;                       // (5)
        case Error<List<BookingSummary>>():
          return result;
      }
      final userResult = await _userRepository.getUser();
      if (userResult case Ok<User>(:final value)) _user = value;
      return userResult;
    } finally {
      notifyListeners();                                  // (5) báo dữ liệu đổi
    }
  }

  Future<Result<void>> _deleteBooking(int id) async {
    final resultDelete = await _bookingRepository.delete(id);
    if (resultDelete is Error<void>) return resultDelete;

    final reloaded = await _bookingRepository.getBookingsList(); // (7)
    switch (reloaded) {
      case Ok<List<BookingSummary>>():
        _bookings = reloaded.value;
        notifyListeners();                                // (7) chỉ báo khi dữ liệu đổi
      case Error<List<BookingSummary>>():
        return reloaded;
    }
    return reloaded;
  }
}
```

```dart
// lib/ui/home/widgets/home_screen_container.dart
class _HomeScreenContainerState extends State<HomeScreenContainer> {
  late final HomeViewModel _viewModel;

  @override
  void initState() {
    super.initState();
    _viewModel = HomeViewModel(                           // (1)
      bookingRepository: context.read<BookingRepository>(),
      userRepository: context.read<UserRepository>(),
    );
  }

  @override
  void dispose() {
    _viewModel.dispose();                                 // (1)
    super.dispose();
  }

  @override
  Widget build(BuildContext context) =>
      HomeScreen(viewModel: _viewModel, logoutViewModel: widget.logoutViewModel);
}
```

`context.read<T>()` của package `provider` lấy repository đã được cung cấp ở gốc app mà không đăng ký phụ thuộc; nó được học ở [4.2.1 Provider](provider.md), ở đây chỉ cần biết nó trả về một instance có sẵn.

```dart
// lib/ui/home/widgets/home_screen.dart (rút gọn)
import 'package:material_ui/material_ui.dart';

class _HomeScreenState extends State<HomeScreen> {
  @override
  void initState() {
    super.initState();
    widget.viewModel.deleteBooking.addListener(_onResult); // (8)
  }

  @override
  void didUpdateWidget(covariant HomeScreen oldWidget) {
    super.didUpdateWidget(oldWidget);
    oldWidget.viewModel.deleteBooking.removeListener(_onResult);
    widget.viewModel.deleteBooking.addListener(_onResult);
  }

  @override
  void dispose() {
    widget.viewModel.deleteBooking.removeListener(_onResult);
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SafeArea(
        child: ListenableBuilder(
          listenable: widget.viewModel.load,              // (3) mức Command
          builder: (context, child) {
            if (widget.viewModel.load.running) {
              return const Center(child: CircularProgressIndicator());
            }
            if (widget.viewModel.load.error) {
              return ErrorIndicator(
                title: 'Không tải được chuyến đi',
                label: 'Thử lại',
                onPressed: widget.viewModel.load.execute,
              );
            }
            return child!;
          },
          child: ListenableBuilder(
            listenable: widget.viewModel,                 // (4) mức ViewModel
            builder: (context, _) {
              final bookings = widget.viewModel.bookings;
              return ListView.builder(
                itemCount: bookings.length,
                itemBuilder: (_, index) => Dismissible(
                  key: ValueKey(bookings[index].id),
                  direction: DismissDirection.endToStart,
                  confirmDismiss: (_) async {
                    await widget.viewModel.deleteBooking.execute(bookings[index].id); // (6)
                    return widget.viewModel.deleteBooking.completed; // luôn false: (8) đã clearResult
                  },
                  child: ListTile(title: Text(bookings[index].name)),
                ),
              );
            },
          ),
        ),
      ),
    );
  }

  void _onResult() {                                      // (8)
    final command = widget.viewModel.deleteBooking;
    if (command.completed) {
      command.clearResult();
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Đã xoá chuyến đi')),
      );
    }
    if (command.error) {
      command.clearResult();
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Không xoá được chuyến đi')),
      );
    }
  }
}
```

Chuyển thể từ `compass_app/app/lib/ui/home/view_models/home_viewmodel.dart`, `ui/home/widgets/home_screen_container.dart` và `ui/home/widgets/home_screen.dart` của flutter/samples. Phần đổi: bỏ logging, `switch` lấy user viết gọn bằng `if-case`, `CustomScrollView` thay bằng `ListView`, chuỗi `AppLocalization` thay bằng chuỗi cứng (`ErrorIndicator` là widget của sample); comment "luôn false" là phần thêm.

Đọc kỹ sample thấy ba điểm, đều suy ra từ cơ chế đã học:

- **`confirmDismiss` luôn trả về `false` khi xoá thành công.** Vì notify đồng bộ (phần 2), `_onResult` đã `clearResult()` trước khi `await execute(...)` trả về, nên `completed` đọc ra `false` (mô phỏng bằng package `listen` cho đúng kết quả này). Dòng vẫn biến mất nhờ bước (7): danh sách tải lại không còn mục đó. Muốn `confirmDismiss` có nghĩa, để `_onResult` chỉ hiện SnackBar và `confirmDismiss` đọc `completed` rồi tự `clearResult()`.
- **`_load` notify sau dispose.** `notifyListeners()` trong `finally` chạy cả khi `HomeScreenContainer` đã `dispose` ViewModel; rời màn Home lúc đang tải sẽ gặp assert "used after being disposed" ở debug, dưới dạng lỗi async không được bắt. Chặn bằng cờ `_disposed` như phần 3.
- **Hai Command không được `dispose`.** Khi màn hình đóng, các builder đã gỡ listener nên Command không còn ai nghe và được thu gom cùng ViewModel. Thêm `load.dispose()` vào `HomeViewModel.dispose` khi action đang chạy thì `finally` của `_execute` lại gặp đúng assert đó; dispose Command chỉ an toàn khi chắc không còn action nào chạy.

**Kết quả**: mở màn Home thấy spinner rồi danh sách. Vuốt xoá một dòng: dòng chỉ biến mất khi repository xoá thành công (nhờ danh sách tải lại), SnackBar hiện đúng một lần. `HomeViewModel` test được bằng `test()` thường với repository giả, như `compass_app/app/test/ui/results/results_viewmodel_test.dart` làm với `ResultsViewModel`.

### Ví dụ: repository là nguồn đổi của router

Trong `compass_app`, `AuthRepository extends ChangeNotifier` và được đưa vào `GoRouter(refreshListenable: authRepository)` (`routing/router.dart`): đăng xuất ở đâu thì repository notify, router chạy lại `redirect` và đưa về `/login`, đúng mô hình "một nguồn, nhiều người nghe" của phần 1. Từ Flutter 3.50, repository ở tầng dữ liệu có thể chỉ phụ thuộc `package:listen` thay vì cả Flutter.

## So sánh với các cách tiếp cận khác

| Tiêu chí | `setState` | `ChangeNotifier` | `ValueNotifier` | `Stream` | Android `ViewModel` + `StateFlow` |
|---|---|---|---|---|---|
| State nằm ở đâu | `State` của widget | object Dart thường | object Dart thường | nguồn phát | `ViewModel` (sống qua configuration change) |
| Tín hiệu mang gì | không (build lại cả `build`) | không, người nghe tự đọc | không, người nghe đọc `value` | giá trị, lỗi, done | giá trị |
| Thời điểm gọi người nghe | frame sau | đồng bộ | đồng bộ | microtask (async) | qua coroutine, trên dispatcher của collector |
| Lọc trùng | không | tự viết | `==` | `distinct()` | `equals` |
| Event một lần | không | tự quản (`clearResult`) | không | có (`broadcast`) | `SharedFlow`/`Channel` |
| Test không cần widget | không | có | có | có | có |

So với `LiveData`: `LiveData` tự gỡ observer theo `LifecycleOwner`, còn `ChangeNotifier` không biết lifecycle; việc gỡ do widget lắng nghe đảm nhận (xem [LiveData](../../../../knowledge/android/docs/session_06/livedata.md)). [4.2.1 Provider](provider.md) đưa `ChangeNotifier` vào cây và tự `dispose`; [4.2.2 Riverpod](riverpod.md) và [4.2.3 BLoC and Cubit](bloc_cubit.md) dùng mô hình riêng. Bảng chọn giải pháp nằm ở [Tổng quan Session 04](../index.md).

## Khi nào nên và không nên dùng

**Nên dùng:**

- ViewModel theo hướng dẫn kiến trúc chính thức (MVVM), đặc biệt khi team mới vào Flutter: không thêm thư viện, đọc source được trong một buổi.
- Một giá trị đơn lẻ, bất biến cần chia sẻ giữa vài widget (`ValueNotifier<ThemeMode>`, `ValueNotifier<int>` số chưa đọc), hoặc state cục bộ mà chỉ một phần nhỏ của `build` đọc (thay `setState` bằng `ValueListenableBuilder` để thu hẹp rebuild).
- Repository hoặc service cần báo "dữ liệu đổi" cho nhiều người nghe đồng bộ (router, scope).
- Viết widget tái sử dụng nhận controller từ ngoài (giống `TextEditingController`).

**Không nên dùng:**

- Chuỗi sự kiện cần biến đổi theo thời gian (debounce ô tìm kiếm, gộp nhiều nguồn async, huỷ request cũ): dùng `Stream` và toán tử ([4.2.4 RxDart and Reactive Streams](rxdart_reactive_streams.md)) hoặc `EventTransformer` của BLoC.
- Đồ thị state phụ thuộc lẫn nhau, cần cache, tự huỷ khi không ai dùng, tải lại theo tham số: Riverpod giải quyết sẵn, tự làm bằng `ChangeNotifier` sẽ phải viết lại những thứ đó.
- Một notifier có rất nhiều người nghe hoặc notify hàng trăm lần mỗi giây với nhiều listener: chi phí O(N) mỗi lần; tách nhỏ hoặc dùng `InheritedModel`/`select`.
- State thuần cục bộ, một widget, không logic (checkbox, tab): `setState` là đủ.

## Sai lầm thường gặp

**1. Mutate object bên trong `ValueNotifier`.** `notifier.value.add(x)` hay `notifier.value.name = 'Lan'` không gọi setter nên không ai được báo; UI chỉ đúng khi một thứ khác vô tình làm nó build lại. Sửa: gán object mới (`value = [...value, x]`, `value = value.copyWith(...)`), hoặc chuyển sang `ChangeNotifier` và tự `notifyListeners()`. Gọi `notifyListeners()` từ ngoài một `ValueNotifier` để "ép" báo cũng không hợp lệ: method đó `@protected`, analyzer cảnh báo.

**2. Dùng notifier sau khi đã dispose, hoặc dispose notifier không thuộc về mình.** Lỗi đầu thường xảy ra sau một `await` (phần 3). Lỗi sau: widget con `dispose` controller được truyền từ cha, làm cha dùng một object đã chết. Chỉ nơi gọi constructor mới `dispose`.

**3. Tạo notifier trong `build`.**

```dart
// SAI: mỗi lần build tạo ViewModel mới, state mất, ViewModel cũ không bao giờ dispose.
@override
Widget build(BuildContext context) {
  final viewModel = ProfileViewModel(repository);
  return ListenableBuilder(listenable: viewModel, builder: ...);
}
```

Sửa: tạo trong `initState` hoặc field `late final` của `State`, huỷ trong `dispose`; hoặc để `provider` tạo bằng `create`. Cùng loại lỗi: `Listenable.merge(...)` trong `build` (phần 6).

**4. Gọi `notifyListeners()` trong lúc build.** Gọi `viewModel.refresh()` (notify đồng bộ) ngay trong `build` làm listener `setState` giữa pha build: lỗi *"setState() or markNeedsBuild() called during build"*. Sửa: kích hoạt từ sự kiện người dùng, từ constructor/`initState` của người tạo ViewModel (như `Command0(_load)..execute()`, lúc chưa ai nghe), hoặc lùi sang sau frame bằng `WidgetsBinding.instance.addPostFrameCallback`.

**5. Một `ListenableBuilder` bọc cả màn hình.** Mọi notify build lại tất cả. Sửa: bọc đúng phần đọc dữ liệu, đưa phần tĩnh vào `child`, nghe Command riêng cho spinner như ví dụ compass. Ngược lại, đọc `viewModel.x` **bên ngoài** builder thì phần đó không bao giờ cập nhật.

**6. Kết quả dùng một lần mà không "tiêu thụ".** View `addListener` vào **cả ViewModel** và hiện SnackBar khi `error != null` mà không xoá: mọi lần notify sau (dữ liệu khác đổi) lại hiện SnackBar lỗi cũ ([The command pattern](https://docs.flutter.dev/app-architecture/design-patterns/command) mô tả đúng lỗi này). Sửa: xoá kết quả khi xử lý (`clearResult()` như `_onResult`), nghe riêng Command; và nhớ rằng sau khi listener đã xoá, code `await` phía sau sẽ không còn thấy kết quả (điểm `confirmDismiss` của compass).

**7. Override `==`/`hashCode` trên `ChangeNotifier`.** Sample `navigation_and_routing` so sánh hai `BookstoreAuth` theo `_signedIn` (override cả hai cho đúng hợp đồng `==`/`hashCode`, nhưng chọn sai loại class để override). `ChangeNotifier` là object mutable có danh tính, và framework dùng `!=` để phát hiện "đã đổi sang notifier khác": `didUpdateWidget` của `ListenableBuilder`/`ValueListenableBuilder` (`widget.listenable != oldWidget.listenable`), `InheritedNotifier.updateShouldNotify` và `update` của element (`oldNotifier != newNotifier`). Nếu cha đổi sang một instance khác đang cùng trạng thái, các chỗ đó coi là "bằng nhau", **không gỡ listener khỏi instance cũ, không đăng ký instance mới**. `hashCode` đổi theo state còn làm hỏng `Set`/`Map` chứa notifier. Trong sample, app chỉ có một `BookstoreAuth` nên lỗi không lộ ra, nhưng đó là mẫu không nên chép. Sửa: không override; muốn so sánh state thì so sánh dữ liệu (`a.signedIn == b.signedIn`).

**8. Tự `addListener` mà không `removeListener`, hoặc bỏ qua `didUpdateWidget`.** Lần notify sau gọi `setState` trên `State` đã dispose (lỗi *"setState() called after dispose()"*) và rò rỉ bộ nhớ; cha đổi sang ViewModel khác thì widget nghe nhầm object cũ. Sửa: dùng builder có sẵn, hoặc làm đủ bộ ba `initState`/`didUpdateWidget`/`dispose` như `_HomeScreenState`.

## Lịch sử phát triển

- **2017 (trước 1.0)**: thêm `ValueNotifier` (PR #8463) vì nhu cầu "một giá trị + báo khi đổi" lặp lại khắp nơi (controller, cờ trạng thái).
- **8/2018**: thêm `ValueListenableBuilder` (PR #19729), để widget nghe một `ValueListenable` mà không tự viết `StatefulWidget` đăng ký/gỡ listener.
- **Flutter 2.5 (2021)**: viết lại phần lưu listener (PR #71947): bỏ việc chép danh sách mỗi lần notify, chuyển sang mảng cố định với cơ chế null-hoá khi gỡ trong lúc notify, vì framework gọi `notifyListeners()` rất dày (animation, scroll).
- **Flutter 3.7 (1/2023)**: `ChangeNotifier` phát sự kiện tạo/huỷ object qua `MemoryAllocations` (PR #110230) cho công cụ phát hiện rò rỉ; Flutter 3.16 thêm `maybeDispatchObjectCreation` để lớp con báo ngay từ constructor (PR #133060).
- **Flutter 3.10 (5/2023)**: thêm `ListenableBuilder` (PR #116543), tên đúng nghĩa cho "builder nghe Listenable bất kỳ"; `AnimatedBuilder` thành lớp con của nó, vì tên cũ làm nhiều người không nghĩ tới việc dùng cho ViewModel. Cùng bản, Dart 3 class modifiers biến `ChangeNotifier` thành `mixin class` (PR #122546).
- **2024**: [Guide to app architecture](https://docs.flutter.dev/app-architecture) và sample `compass_app` khuyến nghị MVVM với ViewModel `ChangeNotifier`, `ListenableBuilder`, `Command` và `provider` cho DI: lần đầu Flutter có kiến trúc tham chiếu chính thức thay vì chỉ liệt kê lựa chọn.
- **Flutter 3.41**: tài liệu `ValueNotifier` thêm mục giới hạn về `==` và dữ liệu mutable (PR #179870).
- **Flutter 3.50 (11/2026)**: bốn class chuyển sang package Dart thuần [`listen`](https://pub.dev/packages/listen) (repo `flutter/core-packages`, PR #189111, có từ 3.49.0-0.1.pre); `foundation.dart` export lại nên code Flutter không phải đổi. Lợi ích: tầng dữ liệu, domain, CLI, server dùng được đúng `ChangeNotifier` đó mà không phụ thuộc Flutter, và vẫn là **cùng một kiểu**. Để giữ hành vi cũ, binding nối `Listenable.onError` vào `FlutterError`, còn `FlutterMemoryAllocations` nối hook bộ nhớ (xem Deep Dive).

## Kết nối hệ thống

**Tiên quyết:**

- [3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md): `setState`, dirty list, lifecycle `initState`/`didUpdateWidget`/`dispose`.
- [3.1.2 InheritedWidget](../../session_03/widgets/inherited_widget.md): `InheritedNotifier`, nền của `provider`.
- [1.3.1 Futures and async/await](../../session_01/async/futures_async_await.md): hành động async trong ViewModel và Command.

**Liên quan:**

- [Tổng quan Session 04](../index.md): ephemeral state và app state, bảng chọn giải pháp.
- [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md): `mixin class`, `==`/`hashCode`, sealed `Result`.
- [1.3.2 Streams](../../session_01/async/streams.md): cơ chế báo bất đồng bộ, so với `ChangeNotifier` đồng bộ.
- Android [ViewModel](../../../../knowledge/android/docs/session_06/viewmodel.md), [LiveData](../../../../knowledge/android/docs/session_06/livedata.md), [Flow](../../../../knowledge/android/docs/session_07/design_pattern/observer/flow.md) (`StateFlow`): đối chiếu ở mục So sánh.

**Học tiếp:**

- [4.2.1 Provider](provider.md): `ChangeNotifierProvider` tạo, phân phối và tự `dispose` ViewModel; `context.watch`/`select`.
- [4.2.2 Riverpod](riverpod.md), [4.2.3 BLoC and Cubit](bloc_cubit.md): mô hình state khác, có kênh event và đồ thị phụ thuộc.
- [8.2.1 App Architecture and Layers](../../session_08/architecture/app_architecture_layers.md): View, ViewModel, repository, service theo hướng dẫn chính thức.
- [8.1.1 GoRouter and Navigator 2.0](../../session_08/navigation/go_router_navigator2.md): `refreshListenable`.
- [9.1.1 Animation Controller, Curves and Ticker](../../session_09/animations/controller_curves_ticker.md): `Animation` là `Listenable`, `AnimatedBuilder`.
- [11.1.1 Unit Testing and Mocking](../../session_11/testing/unit_testing_mocking.md): test ViewModel với repository giả.

## Developer Curiosity Checklist

- Ba lần `notifyListeners()` liên tiếp trong một method đồng bộ làm listener chạy mấy lần, và `ListenableBuilder` build lại mấy lần?
- Vì sao `ValueNotifier<List<int>>` không báo khi `value.add(1)`, còn `ValueNotifier<int>` báo khi `value++`?
- Widget nằm trong tham số `child` của `ListenableBuilder` có build lại khi notifier báo không, và vì sao?
- Một listener gỡ chính nó trong lúc đang được gọi thì các listener phía sau có bị bỏ qua không?
- Từ Flutter 3.50, một listener ném exception trong `test()` chưa có binding thì khác gì khi app đang chạy?
- Trong compass, vì sao màn Home nghe `load` và `viewModel` bằng hai `ListenableBuilder` lồng nhau thay vì một?

## Tham khảo

- Package [`listen`](https://pub.dev/packages/listen) 1.0.1 (publisher `flutter.dev`): README (ví dụ `ValueNotifier`, `ChangeNotifier`, `Listenable.merge`), CHANGELOG, source `lib/src/listen.dart` (`addListener`, `_removeAt`, `notifyListeners`, `dispose`, `ValueNotifier.value`, `_MergingListenable`, `Listenable.onError`).
- Source Flutter 3.50.0: `packages/flutter/pubspec.yaml` (dependency `listen: ^1.0.1`), [foundation.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/lib/foundation.dart) (export lại từ `package:listen`), [foundation/binding.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/lib/src/foundation/binding.dart) (`_initListenable`), [foundation/memory_allocations.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/lib/src/foundation/memory_allocations.dart), [widgets/transitions.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/lib/src/widgets/transitions.dart) (`AnimatedWidget`, `ListenableBuilder`, `AnimatedBuilder`), [widgets/value_listenable_builder.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/lib/src/widgets/value_listenable_builder.dart).
- API: [ChangeNotifier](https://api.flutter.dev/flutter/foundation/ChangeNotifier-class.html), [ValueNotifier](https://api.flutter.dev/flutter/foundation/ValueNotifier-class.html), [Listenable](https://api.flutter.dev/flutter/foundation/Listenable-class.html), [ListenableBuilder](https://api.flutter.dev/flutter/widgets/ListenableBuilder-class.html), [ValueListenableBuilder](https://api.flutter.dev/flutter/widgets/ValueListenableBuilder-class.html).
- Sample trong `packages/flutter/examples/api` (Flutter 3.50): [listenable_builder.0.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/examples/api/lib/widgets/transitions/listenable_builder.0.dart) (focus), [listenable_builder.1.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/examples/api/lib/widgets/transitions/listenable_builder.1.dart) (`ValueNotifier`), [listenable_builder.2.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/examples/api/lib/widgets/transitions/listenable_builder.2.dart) (`ChangeNotifier`), [listenable_builder.3.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/examples/api/lib/widgets/transitions/listenable_builder.3.dart) (list), [value_listenable_builder.0.dart](https://github.com/flutter/flutter/blob/master/packages/flutter/examples/api/lib/widgets/value_listenable_builder/value_listenable_builder.0.dart) (`child`).
- [flutter/samples](https://github.com/flutter/samples):
  - `compass_app`: [utils/command.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/utils/command.dart), [utils/result.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/utils/result.dart), [ui/home/view_models/home_viewmodel.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/home/view_models/home_viewmodel.dart), [ui/home/widgets/home_screen.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/home/widgets/home_screen.dart), [ui/home/widgets/home_screen_container.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/home/widgets/home_screen_container.dart), [ui/auth/logout/widgets/logout_button.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/ui/auth/logout/widgets/logout_button.dart), [routing/router.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/routing/router.dart) (`refreshListenable`), [test/ui/results/results_viewmodel_test.dart](https://github.com/flutter/samples/blob/main/compass_app/app/test/ui/results/results_viewmodel_test.dart).
  - `navigation_and_routing`: [lib/src/auth.dart](https://github.com/flutter/samples/blob/main/navigation_and_routing/lib/src/auth.dart), [lib/src/app.dart](https://github.com/flutter/samples/blob/main/navigation_and_routing/lib/src/app.dart).
  - `form_app`: [lib/src/sign_in_http.dart](https://github.com/flutter/samples/blob/main/form_app/lib/src/sign_in_http.dart).
- Hướng dẫn kiến trúc: [Guide to app architecture](https://docs.flutter.dev/app-architecture/guide), [UI layer case study](https://docs.flutter.dev/app-architecture/case-study/ui-layer), [The command pattern](https://docs.flutter.dev/app-architecture/design-patterns/command).
- [Simple app state management](https://docs.flutter.dev/data-and-backend/state-mgmt/simple) và [Ephemeral vs app state](https://docs.flutter.dev/data-and-backend/state-mgmt/ephemeral-vs-app).
- Pull request: [#189111](https://github.com/flutter/flutter/pull/189111) (chuyển sang package `listen`), [#71947](https://github.com/flutter/flutter/pull/71947) (hiệu năng ChangeNotifier), [#116543](https://github.com/flutter/flutter/pull/116543) (ListenableBuilder), [#122546](https://github.com/flutter/flutter/pull/122546) (class modifiers), [#133060](https://github.com/flutter/flutter/pull/133060) (sự kiện tạo object), [#179870](https://github.com/flutter/flutter/pull/179870) (tài liệu ValueNotifier), [#19729](https://github.com/flutter/flutter/pull/19729) (ValueListenableBuilder), [#8463](https://github.com/flutter/flutter/pull/8463) (ValueNotifier).
