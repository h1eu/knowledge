---
id: flutter.state.riverpod
title: Riverpod
summary: Riverpod là thư viện state management trong đó mỗi provider là một khai báo toàn cục mô tả cách tạo ra một giá trị, còn giá trị thật nằm trong ProviderContainer, ngoài widget tree. Giá trị được tạo lazy khi có người đọc, được cache, tự tính lại khi provider nó ref.watch thay đổi, và tự huỷ khi không còn ai nghe (autoDispose). Bài dùng Riverpod 3 với codegen @riverpod.
status: published
difficulty: advanced
depth: deep-dive
estimated_reading_time: 30 phút
tags: [flutter, session-04, state-management, riverpod, provider, notifier, async-value, codegen, dependency-graph]
prerequisites: [flutter.widgets.inherited_widget, flutter.async.futures_async_await, flutter.dart.control_flow_patterns]
related: [flutter.session04.overview, flutter.state.provider, flutter.state.changenotifier_valuenotifier, flutter.state.bloc_cubit, flutter.dart.classes_mixins_sealed, flutter.async.streams]
learning_outcomes:
  - Giải thích được vì sao state của Riverpod nằm trong ProviderContainer thay vì widget tree, và hệ quả của việc đó với lỗi runtime, test và việc đọc state ngoài BuildContext.
  - Triển khai được functional provider và class Notifier/AsyncNotifier bằng codegen @riverpod, kèm tham số (family), keepAlive và autoDispose.
  - Phân biệt được ref.watch, ref.read, ref.listen, ref.invalidate và chọn đúng loại consumer (ConsumerWidget, Consumer, ConsumerStatefulWidget) cho từng chỗ trong UI.
  - Giải thích được luồng invalidation trong đồ thị phụ thuộc, từ lúc một provider đổi state tới lúc provider phụ thuộc tính lại và widget rebuild, dựa trên ProviderElement và scheduler.
  - Áp dụng được AsyncValue với pattern matching, override provider trong test, và đọc được code Riverpod không codegen hoặc code 2.x.
knowledge_gap: >
  Không hiểu Riverpod thì chỉ học thuộc "watch trong build, read trong callback" mà không giải thích được vì sao
  một màn hình tìm kiếm bắn request cho mọi ký tự gõ vào, vì sao state biến mất khi rời màn hình (autoDispose),
  vì sao provider không rebuild dù đã sửa list bên trong state, hay vì sao code dùng ref sau await bắt đầu ném lỗi khi lên Riverpod 3.
  Khi đọc code cũ dùng StateNotifierProvider hoặc AutoDisposeFamilyNotifier, cũng không biết phải chuyển sang cú pháp hiện tại thế nào.
---

# Riverpod

## Vấn đề cần giải quyết

[3.1.2 InheritedWidget](../../session_03/widgets/inherited_widget.md) và package provider ([4.2.1 Provider](provider.md)) chia sẻ state bằng cách **đặt state vào một vị trí trong widget tree**, widget con cháu tra cứu theo kiểu qua `BuildContext`. Khi app lớn dần, cách này lộ ra các giới hạn mang tính cấu trúc:

- **Lỗi tra cứu chỉ lộ ra lúc chạy**: đọc từ context không có tổ tiên tương ứng (dialog, route ở navigator khác, provider đặt sai tầng) vẫn compile được.
- **Tra cứu theo kiểu**: hai giá trị cùng kiểu `String` không thể cùng nằm trong cây nếu không bọc thêm class.
- **Cần `BuildContext` để đọc state**: logic không phải widget (repository cần token hiện tại) phải được truyền context.
- **Kết hợp, bất đồng bộ, cache theo tham số và huỷ cache phải tự viết.**

Ví dụ lỗi đầu tiên:

```dart
// Màn hình cài đặt được mở bằng showDialog: dialog nằm dưới Navigator gốc,
// không nằm dưới ChangeNotifierProvider<SettingsModel> đặt bên trong HomePage.
onPressed: () => showDialog<void>(
  context: context,
  builder: (dialogContext) {
    final settings = dialogContext.watch<SettingsModel>(); // ném ProviderNotFoundException lúc chạy
    return SettingsDialog(settings: settings);
  },
),
```

Cần một cơ chế mà state **không phụ thuộc vị trí trong cây**, được compiler kiểm tra, tự tính lại khi giá trị nó dựa vào thay đổi, và tự quản lý cache, loading/error, vòng đời. Riverpod (cùng tác giả với provider, tên là đảo chữ của "Provider") được thiết kế cho việc đó.

## Sau khi học xong

- Giải thích được vì sao state của Riverpod nằm trong ProviderContainer thay vì widget tree, và hệ quả của việc đó với lỗi runtime, test và việc đọc state ngoài BuildContext.
- Triển khai được functional provider và class Notifier/AsyncNotifier bằng codegen @riverpod, kèm tham số (family), keepAlive và autoDispose.
- Phân biệt được ref.watch, ref.read, ref.listen, ref.invalidate và chọn đúng loại consumer (ConsumerWidget, Consumer, ConsumerStatefulWidget) cho từng chỗ trong UI.
- Giải thích được luồng invalidation trong đồ thị phụ thuộc, từ lúc một provider đổi state tới lúc provider phụ thuộc tính lại và widget rebuild, dựa trên ProviderElement và scheduler.
- Áp dụng được AsyncValue với pattern matching, override provider trong test, và đọc được code Riverpod không codegen hoặc code 2.x.

## Riverpod là gì?

Riverpod là thư viện state management (quản lý trạng thái) trong đó mỗi **provider** là một khai báo toàn cục, bất biến, mô tả *cách tạo ra* một giá trị; còn giá trị thật nằm trong một `ProviderContainer` ngoài widget tree, được tạo lazy khi có người đọc, được cache, tự tính lại khi các provider nó `ref.watch` thay đổi, và tự huỷ khi không còn ai nghe.

**Mental model: bảng tính.** Mỗi provider là một ô có công thức; `ref.watch` là tham chiếu sang ô khác; `ProviderContainer` là file bảng tính chứa giá trị đã tính của mọi ô. Sửa một ô thì chỉ những ô tham chiếu tới nó (trực tiếp hay gián tiếp) được tính lại; ô không ai nhìn tới thì không cần tính, và có thể bị xoá khỏi bộ nhớ. Widget là người đang nhìn vào một số ô.

## Cách hoạt động

### 1. Cài đặt, ProviderScope và ProviderContainer

Riverpod 3 gồm package lõi `riverpod` (Dart thuần) và `flutter_riverpod` (thêm widget). Với codegen cần thêm `riverpod_annotation` và, ở dev dependency, `riverpod_generator` cùng `build_runner`. Version tại thời điểm viết (pub.dev, 06/11/2026): `riverpod`/`flutter_riverpod` 3.5.0, `riverpod_annotation` 4.0.8, `riverpod_generator` 4.0.10, `riverpod_lint` 3.2.0. Các package yêu cầu Dart SDK `^3.12.0` (riverpod_lint yêu cầu `>=3.13.0-0`), nên chạy được với Flutter 3.50 (Dart 3.13).

```yaml
# pubspec.yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^3.5.0
  riverpod_annotation: ^4.0.8

dev_dependencies:
  build_runner: ^2.11.0
  riverpod_generator: ^4.0.10
```

```yaml
# analysis_options.yaml: riverpod_lint chạy qua analysis_server_plugin, hiện cảnh báo ngay trong IDE và trong `dart analyze`
plugins:
  riverpod_lint: ^3.2.0
```

Sinh code bằng `dart run build_runner watch -d`; mỗi file có `@riverpod` khai báo `part '<tên file>.g.dart';`.

Ba khái niệm nền:

- **Provider** là object mô tả, không giữ state: một biến `final` toàn cục (codegen sinh ra), nên tham chiếu sai tên là lỗi compile. Hai provider cùng kiểu `String` là hai biến khác nhau.
- **`ProviderContainer`** giữ state: ánh xạ từ provider sang `ProviderElement` (giữ giá trị hiện tại, người nghe và phụ thuộc, xem [Deep Dive](#deep-dive-providerelement-scheduler-và-consumerstatefulelement)). Container là Dart thuần, dùng được trong test, script, server.
- **`ProviderScope`** là widget tạo container và đặt nó vào cây qua một `InheritedWidget` nội bộ (`_UncontrolledProviderScope`). Widget chỉ dùng `BuildContext` để tìm *container*, không tìm từng state, nên một `ProviderScope` ở gốc app là đủ cho mọi route, dialog, bottom sheet.

```dart
// main.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:material_ui/material_ui.dart';

void main() {
  runApp(const ProviderScope(child: TodoApp())); // một container cho cả app
}
```

Code Material dùng `package:material_ui` theo quy ước Flutter 3.50, xem [3.2.1 Material 3 and Cupertino Styling](../../session_03/styling/material_cupertino_styling.md); ví dụ chính thức của Riverpod cũng đã chuyển sang import này từ 3.5.0.

> [!NOTE]
> Quên `ProviderScope` thì `ref.watch` đầu tiên ném `StateError('No ProviderScope found')`. Lint `missing_provider_scope` của riverpod_lint bắt lỗi này ngay trong `main`.

### 2. Functional provider với @riverpod

Cách đơn giản nhất để khai báo provider là một **hàm** gắn `@riverpod`. Tham số đầu luôn là `Ref`; kiểu trả về quyết định loại provider được sinh ra:

| Hàm trả về | Provider sinh ra | Người đọc nhận được |
|---|---|---|
| `T` | `Provider<T>` | `T` |
| `Future<T>` | `FutureProvider<T>` | `AsyncValue<T>` |
| `Stream<T>` | `StreamProvider<T>` | `AsyncValue<T>` |

Tên provider được sinh từ tên hàm thêm hậu tố `Provider`: hàm `pubRepository` thành `pubRepositoryProvider`.

#### Ví dụ: repository và chi tiết một package trên pub.dev

**Bài toán:** app duyệt pub.dev cần một `PubRepository` dùng chung, và một provider tải chi tiết package. Chi tiết phụ thuộc repository, nên đổi repository (vd khi test) thì chi tiết phải dùng repository mới.

**Luồng chạy:**

1. Widget đọc `fetchPackageDetailsProvider(...)` lần đầu; container tạo element cho nó và chạy hàm.
2. Hàm gọi `ref.watch(pubRepositoryProvider)`: container tạo luôn `PubRepository` (lazy) và ghi nhận "chi tiết phụ thuộc repository".
3. Hàm trả về `Future`; người đọc nhận `AsyncLoading`, rồi `AsyncData` khi Future hoàn thành.

```mermaid
sequenceDiagram
    participant W as PackageDetailPage
    participant C as ProviderContainer
    participant D as fetchPackageDetailsProvider
    participant R as pubRepositoryProvider
    W->>C: (1) ref.watch(fetchPackageDetailsProvider)
    C->>D: tạo element, chạy hàm
    D->>R: (2) ref.watch(pubRepositoryProvider)
    R-->>D: PubRepository (tạo lazy)
    D-->>W: (3) AsyncLoading rồi AsyncData(Package)
```

```dart
// detail.dart
import 'package:dio/dio.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:riverpod_annotation/riverpod_annotation.dart';

import 'pub_repository.dart';

part 'detail.g.dart';

// Extension tiện ích: tạo CancelToken của Dio và huỷ nó khi state của provider bị huỷ.
extension CancelTokenX on Ref {
  CancelToken cancelToken() {
    final cancelToken = CancelToken();
    onDispose(cancelToken.cancel);
    return cancelToken;
  }
}

@riverpod
PubRepository pubRepository(Ref ref) => PubRepository(); // (2) chỉ được tạo khi có người đọc

@riverpod
Future<Package> fetchPackageDetails(Ref ref, {required String packageName}) {
  final cancelToken = ref.cancelToken();
  return ref
      .watch(pubRepositoryProvider) // (2) ghi nhận phụ thuộc
      .getPackageDetails(packageName: packageName, cancelToken: cancelToken); // (3)
}
```

Chuyển thể từ `riverpod/examples/pub/lib/detail.dart` (giữ nguyên provider; bản gốc import `hooks_riverpod`, ở đây dùng `flutter_riverpod`).

**Kết quả:** `PubRepository` chỉ được tạo một lần dù nhiều provider dùng nó; mở lại cùng package khi trang cũ còn sống thì không có request mới, vì giá trị đã nằm trong container.

Tham số `packageName` biến provider thành một **family**, nội dung của phần 6. `Ref` ở Riverpod 3 là một kiểu duy nhất cho mọi provider (2.x có `FutureProviderRef`, `ExampleRef`…).

### 3. Class Notifier và AsyncNotifier: state có phương thức để sửa

Functional provider chỉ *tính* giá trị. Khi UI cần *sửa* state (thêm todo, đổi bộ lọc), dùng **class** gắn `@riverpod` kế thừa `_$TênClass` (do codegen sinh):

- `build()` trả về state ban đầu, đóng vai trò của hàm trong functional provider: `ref.watch` trong `build` cũng tạo phụ thuộc.
- Các phương thức public sửa state bằng cách **gán** `state = giá trị mới`.
- `build()` trả về `T` thì class là `Notifier<T>`; trả về `Future<T>` thì là `AsyncNotifier<T>` và `state` có kiểu `AsyncValue<T>`; `Stream<T>` thì là `StreamNotifier<T>`.

Mỗi lần gán `state`, element so giá trị mới với giá trị cũ bằng `==` (Riverpod 3: mọi provider dùng `==` qua `updateShouldNotify`) và chỉ báo người nghe khi khác. Vì vậy state nên **bất biến**, mỗi lần sửa tạo object mới (`==` và immutability: [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md)).

Tên provider của class bỏ hậu tố `Notifier` nếu có (mặc định `provider_name_strip_pattern` là `Notifier$`): `TodoListFilterNotifier` sinh ra `todoListFilterProvider`. Đọc state bằng `ref.watch(todoListProvider)`, lấy object notifier để gọi phương thức bằng `ref.read(todoListProvider.notifier)`.

#### Ví dụ: danh sách việc cần làm

**Bài toán:** danh sách todo là app state, sống suốt phiên làm việc, có các thao tác thêm và đánh dấu xong. Mỗi thao tác phải làm mọi màn hình đang hiển thị danh sách cập nhật.

**Luồng chạy:**

1. Người dùng gõ xong và nhấn Enter; `onSubmitted` lấy notifier bằng `ref.read(todoListProvider.notifier)` và gọi `add`.
2. `add` gán `state = [...state, todoMới]`: một list mới.
3. Element so sánh list mới với list cũ bằng `==`; hai list khác instance nên khác nhau, element báo cho người nghe.
4. Widget đang `ref.watch(todoListProvider)` được đánh dấu cần build lại và hiển thị list mới ở frame kế tiếp.

```mermaid
sequenceDiagram
    participant U as TextField
    participant N as TodoList notifier
    participant E as ProviderElement
    participant W as TodoListView
    U->>N: (1) ref.read(todoListProvider.notifier).add(text)
    N->>E: (2) state = list mới
    E->>E: (3) list cũ == list mới? khác, báo người nghe
    E-->>W: (4) markNeedsBuild, frame sau build lại
```

```dart
// todo.dart
import 'package:flutter/foundation.dart' show immutable;
import 'package:riverpod_annotation/riverpod_annotation.dart';
import 'package:uuid/uuid.dart';

part 'todo.g.dart';

const _uuid = Uuid();

@immutable
class Todo {
  const Todo({required this.id, required this.description, this.completed = false});
  final String id;
  final String description;
  final bool completed;
}

@Riverpod(keepAlive: true) // app state: không huỷ khi màn hình đóng (phần 7)
class TodoList extends _$TodoList {
  @override
  List<Todo> build() => const [
        Todo(id: 'todo-0', description: 'Buy cookies'),
        Todo(id: 'todo-1', description: 'Star Riverpod'),
      ];

  void add(String description) {
    state = [...state, Todo(id: _uuid.v4(), description: description)]; // (2) list mới
  }

  void toggle(String id) {
    state = [
      for (final todo in state)
        if (todo.id == id)
          Todo(id: todo.id, description: todo.description, completed: !todo.completed)
        else
          todo,
    ]; // (2) cũng là list mới, các Todo không đổi được dùng lại
  }
}
```

Chuyển thể từ `riverpod/examples/todos/lib/todo.dart`: bản gốc khai báo `NotifierProvider` không codegen (tương đương `keepAlive`), ở đây chuyển sang `@Riverpod(keepAlive: true)`; bỏ `edit`/`remove` cho gọn.

**Kết quả:** gọi `add` thì danh sách cập nhật; viết `state.add(todo)` thay cho gán list mới thì UI đứng yên (xem [Sai lầm thường gặp](#sai-lầm-thường-gặp)).

### 4. Đọc provider: watch, read, listen và các loại consumer

Widget thường (`StatelessWidget`) không có `ref`. Riverpod cung cấp ba cách có `WidgetRef`:

| Consumer | Dùng khi |
|---|---|
| `ConsumerWidget` | Thay `StatelessWidget`; `build(BuildContext context, WidgetRef ref)` |
| `ConsumerStatefulWidget` + `ConsumerState` | Cần `State` (controller, `initState`, `dispose`); `ref` là thuộc tính của `ConsumerState` |
| `Consumer(builder: (context, ref, child) {...})` | Chỉ một nhánh nhỏ trong widget cần đọc provider, để chỉ nhánh đó rebuild |

Bốn thao tác trên `ref` (cả `Ref` trong provider lẫn `WidgetRef` trong widget):

- **`ref.watch(p)`**: đọc *và đăng ký phụ thuộc*. Trong widget, giá trị đổi thì widget rebuild; trong provider, giá trị đổi thì provider tính lại. Gọi trong `build` (của widget hoặc của provider), không gọi trong callback.
- **`ref.read(p)`**: đọc một lần, không đăng ký. Dùng trong callback và trong phương thức của notifier; không dùng trong `build` để "tối ưu" (UI sẽ lệch state), muốn giảm rebuild thì dùng `select`.
- **`ref.listen(p, (previous, next) {...})`**: chạy callback khi giá trị đổi, không rebuild; dùng cho side effect (SnackBar, điều hướng, log). `WidgetRef.listen` chỉ gọi trong `build` (có assert); ngoài `build` (vd `initState`) dùng `ref.listenManual`.
- **`ref.watch(p.select((v) => v.phần))`**: chỉ rebuild khi phần được chọn đổi (so bằng `==`).

`ref.invalidate(p)` và `ref.refresh(p)` thuộc phần 8.

So với [4.2.1 Provider](provider.md): `ref.watch`/`read`/`select` tương ứng `context.watch`/`read`/`select`, nhưng `ref.watch` dùng được trong provider khác (thay `ProxyProvider`) và state nằm trong container.

#### Ví dụ: ô nhập todo và thông báo khi thêm thành công

**Bài toán:** ô nhập cần `TextEditingController` (phải `dispose`), nên cần `State`; ngoài ra muốn hiện SnackBar khi danh sách dài thêm, là side effect, không phải rebuild.

**Luồng chạy:**

1. `build` gọi `ref.listen(todoListProvider, ...)` để đăng ký callback side effect.
2. Người dùng nhấn Enter; `onSubmitted` gọi `ref.read(todoListProvider.notifier).add(value)`.
3. State đổi; callback của `listen` nhận `previous` và `next`, thấy list dài hơn thì hiện SnackBar.
4. Phần hiển thị số việc còn lại nằm trong `Consumer` với `select`, nên chỉ nhánh đó rebuild, và chỉ khi con số đổi.

```mermaid
sequenceDiagram
    participant S as AddTodoField
    participant N as TodoList notifier
    participant L as ref.listen callback
    participant C as Consumer đếm việc
    S->>S: (1) build đăng ký ref.listen
    S->>N: (2) onSubmitted, ref.read(...notifier).add
    N-->>L: (3) previous, next, hiện SnackBar
    N-->>C: (4) select(length) đổi, chỉ Consumer rebuild
```

```dart
// add_todo_field.dart
class AddTodoField extends ConsumerStatefulWidget {
  const AddTodoField({super.key});

  @override
  ConsumerState<AddTodoField> createState() => _AddTodoFieldState();
}

class _AddTodoFieldState extends ConsumerState<AddTodoField> {
  final _controller = TextEditingController();

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    ref.listen(todoListProvider, (previous, next) { // (1) side effect, không rebuild
      if (previous != null && next.length > previous.length) { // (3)
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Đã thêm "${next.last.description}"')),
        );
      }
    });

    return Column(
      children: [
        TextField(
          controller: _controller,
          decoration: const InputDecoration(labelText: 'What needs to be done?'),
          onSubmitted: (value) {
            ref.read(todoListProvider.notifier).add(value); // (2) read trong callback
            _controller.clear();
          },
        ),
        Consumer(
          builder: (context, ref, child) {
            final count = ref.watch(todoListProvider.select((todos) => todos.length)); // (4)
            return Text('$count items');
          },
        ),
      ],
    );
  }
}
```

Chuyển thể từ `riverpod/examples/todos/lib/main.dart`: bản gốc dùng `HookConsumerWidget` với `useTextEditingController` (package flutter_hooks), ở đây đổi sang `ConsumerStatefulWidget`; `ref.listen` hiện SnackBar và `Consumer` với `select` là phần thêm để minh hoạ.

**Kết quả:** thêm một todo thì SnackBar hiện một lần và "N items" tăng; đánh dấu xong một todo thì list đổi nhưng `length` không đổi, nên `Consumer` không rebuild.

### 5. AsyncValue và pattern matching

Provider bất đồng bộ (`Future`/`Stream`, `AsyncNotifier`) không trả về `T` mà trả về `AsyncValue<T>`, một **sealed class** có ba lớp con: `AsyncLoading`, `AsyncData`, `AsyncError`. Vì sealed, `switch` bắt buộc xử lý đủ trường hợp, áp dụng đúng pattern matching ở [1.2.3 Control Flow and Patterns](../../session_01/dart/control_flow_patterns.md).

Ba điểm cần biết để không hiển thị sai:

- **Giữ giá trị cũ khi tải lại.** Provider đã có dữ liệu mà tính lại thì state vẫn mang giá trị cũ với `isLoading == true`: bị `invalidate`/`refresh` thì là `AsyncData`/`AsyncError` cũ có `isRefreshing == true`; do phụ thuộc đổi (`ref.watch`) thì là `AsyncLoading` mang giá trị cũ, `isReloading == true` (`AsyncLoading.copyWithPrevious` trong `async_value.dart`). Pattern `AsyncValue(:final value?)` bắt được cả hai, nên UI giữ nội dung cũ trong lúc tải.
- **`value` là nullable**: Riverpod 3 đổi tên `valueOrNull` thành `value` (trả `null` khi chưa có dữ liệu). `requireValue` ném lỗi khi chưa có dữ liệu.
- **Lỗi khi đọc đồng bộ được bọc.** `AsyncValue.error` nhận lỗi gốc; nhưng `ref.watch` một provider đồng bộ bị lỗi, hay `await ref.read(p.future)`, ném `ProviderException` chứa lỗi gốc (Riverpod 3).

`.when(data:, error:, loading:)` vẫn còn và tương đương; tài liệu hiện tại ưu tiên `switch`.

#### Ví dụ: trang chi tiết package với ba trạng thái

**Bài toán:** trang chi tiết cần hiện vòng tải lần đầu, hiện lỗi nếu request hỏng, nhưng khi kéo để làm mới thì giữ nội dung cũ.

**Luồng chạy:**

1. Lần đầu, `ref.watch` trả về `AsyncLoading` không có giá trị: hiện vòng tải.
2. Request xong: `AsyncData(package)`, khớp `AsyncValue(:final value?)`: hiện nội dung.
3. Kéo làm mới: state vẫn có `value` cũ và `isRefreshing == true`: vẫn khớp nhánh 2, chỉ thêm thanh tiến trình mỏng.
4. Request lỗi và không có giá trị cũ: khớp `AsyncValue(:final error?)`: hiện lỗi.

```mermaid
stateDiagram-v2
    [*] --> Loading: (1) lần đọc đầu
    Loading --> Data: (2) Future xong
    Loading --> Error: (4) Future lỗi
    Data --> Refreshing: (3) invalidate hoặc refresh
    Refreshing --> Data: dữ liệu mới
    Refreshing --> Error: lỗi, value cũ vẫn còn
```

```dart
// package_detail_page.dart
class PackageDetailPage extends ConsumerWidget {
  const PackageDetailPage({super.key, required this.packageName});
  final String packageName;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final package = ref.watch(fetchPackageDetailsProvider(packageName: packageName));

    return Scaffold(
      appBar: AppBar(title: Text(packageName)),
      body: switch (package) {
        AsyncValue(:final value?) => Column( // (2) và (3): có dữ liệu, kể cả khi đang làm mới
            children: [
              if (package.isRefreshing) const LinearProgressIndicator(), // (3)
              Text(value.latest.pubspec.description ?? ''),
            ],
          ),
        AsyncValue(:final error?) => Center(child: Text('Error $error')), // (4)
        _ => const Center(child: CircularProgressIndicator()), // (1)
      },
    );
  }
}
```

Chuyển thể từ `riverpod/examples/pub/lib/detail.dart`: bản gốc dùng `package.when(...)`, ở đây đổi sang `switch` và thêm `LinearProgressIndicator` khi refresh. Đặt nhánh `value` trước nhánh `error` thì khi làm mới bị lỗi, UI vẫn giữ dữ liệu cũ.

**Kết quả:** mở trang khi mất mạng: hiện lỗi; có mạng và làm mới: hiện nội dung; mất mạng rồi làm mới lần nữa: nội dung cũ vẫn ở đó.

> [!WARNING]
> Với `AsyncValue<int?>` (dữ liệu có thể `null`), `:final value?` bỏ sót trường hợp dữ liệu thật là `null`. Dùng `AsyncValue(:final value, hasValue: true)`; lint `async_value_nullable_pattern` cảnh báo chỗ này.

### 6. Tham số (family): một provider, nhiều state

Hàm hoặc `build` có thêm tham số ngoài `Ref` thì provider sinh ra là một **family**: `fetchPackagesProvider(page: 1, search: 'http')` và `fetchPackagesProvider(page: 2, search: 'http')` là hai provider khác nhau, mỗi cái có state, cache, vòng đời riêng, như một `Map` mà key là bộ tham số. Hệ quả:

- Tham số phải có `==`/`hashCode` ổn định. `ref.watch(p([1, 2, 3]))` tạo key mới mỗi lần build (hai list literal không bằng nhau), nên provider bị tạo lại liên tục. Dùng kiểu có `==` theo giá trị (String, int, record, enum, class tự override `==`). Lint `provider_parameters` bắt lỗi này.
- Family nên `autoDispose` (mặc định với codegen), nếu không mỗi bộ tham số từng dùng sẽ ở lại bộ nhớ mãi.
- Trong class notifier, tham số của `build` trở thành field của notifier (vd `packageName`) để các phương thức dùng.

#### Ví dụ: tìm kiếm package có debounce và huỷ request cũ

**Bài toán:** ô tìm kiếm trên pub.dev: mỗi ký tự gõ vào tạo ra một từ khoá mới. Không được bắn request cho từng ký tự, và request của từ khoá cũ phải bị huỷ.

**Luồng chạy:**

1. Người dùng gõ "h": list gọi `ref.watch(fetchPackagesProvider(page: 1, search: 'h'))`; container tạo state cho key `(1, 'h')`, provider bắt đầu chờ 250 ms.
2. Trong 250 ms người dùng gõ tiếp "t": widget rebuild và watch key `(1, 'ht')`. Key `(1, 'h')` mất người nghe cuối.
3. Vì là autoDispose, ở lượt dispose kế tiếp của scheduler mà vẫn không ai nghe, state của `(1, 'h')` bị huỷ: `onDispose` chạy và huỷ `CancelToken`.
4. Khi hết 250 ms, provider của `(1, 'h')` kiểm `cancelToken.isCancelled`, thấy đã huỷ thì dừng, không gửi request.
5. Provider của `(1, 'ht')` chờ đủ 250 ms mà không bị huỷ, gửi request và trả về kết quả.

```mermaid
sequenceDiagram
    participant W as SearchPage
    participant H as "fetchPackages(1, 'h')"
    participant T as "fetchPackages(1, 'ht')"
    participant API as PubRepository
    W->>H: (1) watch, chờ 250 ms
    W->>T: (2) gõ thêm, watch key mới
    Note over H: (3) không ai nghe, autoDispose, onDispose huỷ CancelToken
    H->>H: (4) hết 250 ms, isCancelled, dừng
    T->>API: (5) searchPackages('ht')
    API-->>W: AsyncData(List of Package)
```

```dart
// search.dart
@riverpod
Future<List<Package>> fetchPackages(
  Ref ref, {
  required int page,
  String search = '',
}) async {
  final cancelToken = ref.cancelToken(); // onDispose(cancelToken.cancel), xem phần 2

  if (search.isEmpty) {
    return ref.watch(pubRepositoryProvider).getPackages(page: page, cancelToken: cancelToken);
  }

  await Future<void>.delayed(const Duration(milliseconds: 250)); // (1) debounce
  if (cancelToken.isCancelled) {
    throw Exception('cancelled'); // (4) key cũ đã bị huỷ ở bước (3)
  }

  final searched = await ref
      .watch(pubRepositoryProvider)
      .searchPackages(page: page, search: search, cancelToken: cancelToken); // (5)

  return Future.wait([
    for (final package in searched)
      ref.watch(fetchPackageDetailsProvider(packageName: package.package).future),
  ]);
}

// Trong SearchPage.build, mỗi lần text đổi widget rebuild và watch key mới (2):
final packageList = ref.watch(
  fetchPackagesProvider(page: page, search: searchController.text),
);
```

Chuyển thể từ `riverpod/examples/pub/lib/search.dart` (giữ nguyên logic; bản gốc dùng `useTextEditingController` của flutter_hooks để rebuild khi text đổi).

**Kết quả:** gõ nhanh "http" thì chỉ có một request tìm kiếm cho "http"; mỗi `page` có cache riêng, cuộn ngược lên không tải lại. `ref.watch(...future)` sau `await` an toàn từ Riverpod 3 nhờ subscription cũ được giữ tới khi build xong (xem Deep Dive).

### 7. Vòng đời: autoDispose, keepAlive và các callback

Vòng đời của một state trong container:

- **Tạo lazy**: lần đầu có ai `watch`/`read`/`listen`.
- **Tính lại**: khi phụ thuộc đổi hoặc bị `invalidate`. Trước đó mọi callback `ref.onDispose` của lần build trước chạy (huỷ timer, đóng stream, huỷ request): `onDispose` chạy *mỗi khi state cũ bị bỏ*, không chỉ khi provider bị xoá hẳn.
- **Huỷ (autoDispose)**: số người nghe về 0 thì `ref.onCancel` chạy và element được xếp vào hàng dispose của scheduler (không huỷ ngay). Tới lượt đó mà vẫn không ai nghe thì `onDispose` chạy và element bị xoá khỏi container; có người nghe lại trước đó thì `ref.onResume` chạy và state được giữ.
- **Tạm dừng (Riverpod 3)**: widget không hiển thị (theo `TickerMode`, vd route bị route khác che kín) thì subscription của nó bị pause; provider chỉ còn người nghe đã pause cũng bị pause và không được tính lại. Ví dụ trong tài liệu: websocket của trang chủ ngừng khi người dùng ở trang cài đặt.
- **Tự thử lại (Riverpod 3)**: provider lỗi khi khởi tạo được thử lại theo exponential backoff (200 ms, nhân đôi tới 6,4 s, mặc định tối đa 10 lần; không thử lại `Error` và `ProviderException`). Tuỳ biến qua `retry` của `ProviderScope`/`ProviderContainer` hoặc `@Riverpod(retry: ...)`.

Codegen mặc định **autoDispose**, tắt bằng `@Riverpod(keepAlive: true)`; cú pháp không codegen thì ngược lại (bật bằng `.autoDispose`). App state (todo list, phiên đăng nhập) để keepAlive; dữ liệu của một màn hình, nhất là family, để autoDispose. Provider keepAlive không nên `watch` provider autoDispose (giữ nó sống mãi); lint `only_use_keep_alive_inside_keep_alive` cảnh báo.

`ref.keepAlive()` giữ state sống *có điều kiện*, trả về `KeepAliveLink` để `close()` sau. `ref.mounted` (Riverpod 3) cho biết sau một `await` state còn dùng được không; dùng `ref` của state đã huỷ ném `UnmountedRefException`.

#### Ví dụ: chỉ cache chi tiết nhân vật khi tải thành công

**Bài toán:** người dùng mở chi tiết một nhân vật Marvel qua deep link. Rời trang trước khi tải xong thì phải huỷ request; tải xong rồi thì giữ kết quả để lần mở sau không tải lại.

**Luồng chạy:**

1. Provider tạo `CancelToken` và đăng ký `onDispose(cancelToken.cancel)`.
2. Gọi `fetchCharacter`. Nếu người dùng rời trang lúc này: không còn ai nghe, autoDispose huỷ state, `onDispose` huỷ request.
3. Request thành công: gọi `ref.keepAlive()`, từ đây state không bị autoDispose nữa.
4. Lần mở sau, `ref.watch` nhận ngay `AsyncData` từ cache.

```mermaid
flowchart TD
    A["(1) build: tạo CancelToken, onDispose(cancel)"] --> B["(2) await fetchCharacter(id)"]
    B -->|rời trang khi đang tải| D["autoDispose: onDispose huỷ request"]
    B -->|thành công| C["(3) ref.keepAlive()"]
    C --> E["(4) mở lại: AsyncData từ cache"]
```

```dart
// character_detail.dart
@riverpod
Future<Character> character(Ref ref, String id) async {
  final cancelToken = CancelToken();
  ref.onDispose(cancelToken.cancel); // (1)

  final repository = ref.watch(repositoryProvider);
  final character = await repository.fetchCharacter(id, cancelToken: cancelToken); // (2)

  ref.keepAlive(); // (3) chỉ cache khi đã thành công
  return character;
}
```

Chuyển thể từ `riverpod/examples/marvel/lib/src/screens/character_detail.dart`: bản gốc khai báo `FutureProvider.autoDispose.family<Character, String>`, ở đây viết bằng `@riverpod` tương đương.

**Kết quả:** mở trang rồi quay lại ngay: request bị huỷ; mở lại sau khi đã tải xong: hiện ngay, không có request mới.

### 8. Đồ thị phụ thuộc và invalidation

Mỗi `ref.watch` trong `build` của provider A tới provider B là một cạnh trong **đồ thị phụ thuộc**: A nằm trong người nghe (`dependents`) của B, B nằm trong phụ thuộc (`subscriptions`) của A. Widget dùng `ref.watch` là nút lá. Đồ thị được dựng lại mỗi lần provider build, nên `if (x) ref.watch(b)` là hợp lệ.

Khi B có giá trị mới hoặc bị **invalidate**:

- B so bằng `==`; bằng thì dừng. Vì vậy provider dẫn xuất trả về `int` (số việc chưa xong) cắt được rebuild: list đổi mà con số không đổi thì widget hiển thị nó không rebuild.
- Khác thì B báo người nghe **đồng bộ**. A không tính lại ngay mà chỉ **đánh dấu dirty** (chạy `onDispose`, pause subscription cũ tới khi build mới xong) và xếp lịch refresh.
- A được tính lại **lazy**: khi có ai đọc A, hoặc ở lượt refresh của scheduler. Trong Flutter, lượt refresh chạy trong `build()` của state bên trong `ProviderScope` (xem Deep Dive), rồi A lại so `==` và lan tiếp xuống người nghe của A.

Bốn cách chủ động làm một provider tính lại:

| API | Hành vi |
|---|---|
| `ref.invalidate(p)` | Đánh dấu dirty; có người nghe thì tính lại ở lượt refresh sau; không ai nghe thì tính lại ở lần đọc kế tiếp (provider autoDispose thì bị huỷ). Gọi với cả family (`ref.invalidate(fetchPackagesProvider)`) là invalidate mọi bộ tham số |
| `ref.invalidateSelf()` | Provider tự invalidate chính nó (trong notifier, timer) |
| `ref.refresh(p)` | Invalidate rồi đọc ngay giá trị mới; trả về giá trị đó (`ref.refresh(p.future)` cho `RefreshIndicator`) |
| Gán `state` | Chỉ với notifier; không chạy lại `build`, chỉ thay giá trị |

Không cần giá trị ngay thì dùng `invalidate`: theo CHANGELOG 2.0, nó tránh provider bị build hai lần liên tiếp.

#### Ví dụ: danh sách todo đã lọc và bộ đếm việc còn lại

**Bài toán:** màn hình hiển thị danh sách todo theo bộ lọc (tất cả, chưa xong, đã xong) và dòng "N items left". Danh sách lọc phụ thuộc hai state: list gốc và bộ lọc. Đổi bộ lọc thì chỉ danh sách lọc tính lại; rời màn hình thì danh sách lọc bị huỷ, còn list gốc và bộ lọc giữ lại.

**Luồng chạy:**

1. `TodoListView.build` gọi `ref.watch(filteredTodosProvider)`. Container tạo element A cho `filteredTodos` (lazy) và thêm subscription của widget vào `dependents` của A.
2. A build lần đầu: `ref.watch(todoListFilterProvider)` và `ref.watch(todoListProvider)` tạo element B (bộ lọc) và L (list); A được thêm vào `dependents` của B và L.
3. A trả về list đã lọc, widget hiển thị.
4. Người dùng bấm "Active": `onPressed` gọi `ref.read(todoListFilterProvider.notifier).showActive()`, gán `state = TodoListFilter.active`.
5. B so `all == active`: khác, B báo `dependents` của nó đồng bộ.
6. Listener của A trên B gọi `invalidateSelf`: A đặt cờ dirty, chạy `onDispose`, pause subscription cũ tới B và L, đánh dấu "phụ thuộc có thể đã đổi" cho các nút phía dưới.
7. A còn người nghe nên được xếp vào hàng refresh của scheduler; state bên trong `ProviderScope` (`_UncontrolledProviderScopeState`, cài `Vsync`) gọi `setState` để có frame mới.
8. Frame mới: `build()` của state đó chạy lượt refresh, gọi `flush()` trên A; A chạy lại `build`, watch lại B (giá trị mới) và L bằng subscription mới. L không dirty nên trả giá trị đã cache, không tính lại; subscription cũ (đang pause) được đóng khi A build xong.
9. A so list mới với list cũ bằng `==`: khác instance, A báo widget; listener của widget gọi `markNeedsBuild`.
10. `TodoListView` rebuild trong cùng frame; `ref.watch(filteredTodosProvider)` trả về giá trị đã cache của A, không tính lại lần nữa.
11. Người dùng rời màn hình: widget unmount, đóng subscription; A hết người nghe, `onCancel` chạy, A được xếp lịch dispose.
12. Hết lượt mà A vẫn không có người nghe: A bị huỷ (`onDispose`), element bị xoá khỏi container. B và L là keepAlive nên giữ nguyên state.

```mermaid
sequenceDiagram
    participant W as TodoListView
    participant S as ProviderScope scheduler
    participant A as filteredTodos
    participant B as todoListFilter
    participant L as todoList
    W->>A: (1) ref.watch, tạo element A, W vào dependents của A
    A->>B: (2) ref.watch(todoListFilterProvider)
    A->>L: (2) ref.watch(todoListProvider)
    A-->>W: (3) list đã lọc
    W->>B: (4) ref.read(...notifier).showActive()
    B->>B: (5) all == active? khác, báo dependents
    B->>A: (6) invalidateSelf, dirty, onDispose, pause sub cũ
    A->>S: (7) scheduleProviderRefresh, scope setState
    S->>A: (8) frame mới, scope build, flush A, watch lại B và L
    A->>A: (9) list cũ == list mới? khác
    A-->>W: (9) báo listener, markNeedsBuild
    W->>A: (10) rebuild, đọc giá trị đã cache
    W--xA: (11) unmount, A hết người nghe, onCancel
    S->>A: (12) vẫn không ai nghe, dispose A. B và L keepAlive
```
<!-- archify: s04-flutter-riverpod-invalidation | Riverpod: đồ thị phụ thuộc và invalidation -->

```dart
// todo_filters.dart
enum TodoListFilter { all, active, completed }

@Riverpod(keepAlive: true)
class TodoListFilterNotifier extends _$TodoListFilterNotifier { // sinh ra todoListFilterProvider
  @override
  TodoListFilter build() => TodoListFilter.all;

  void showActive() => state = TodoListFilter.active; // (4) gán state, (5) so == rồi báo
  void showAll() => state = TodoListFilter.all;
}

@riverpod // autoDispose mặc định: (11)(12)
List<Todo> filteredTodos(Ref ref) {
  final filter = ref.watch(todoListFilterProvider); // (2)(8) cạnh A -> B
  final todos = ref.watch(todoListProvider); // (2)(8) cạnh A -> L

  return switch (filter) {
    TodoListFilter.completed => todos.where((todo) => todo.completed).toList(),
    TodoListFilter.active => todos.where((todo) => !todo.completed).toList(),
    TodoListFilter.all => todos,
  }; // (3) giá trị mới, (9) so == với giá trị cũ
}

@riverpod
int uncompletedTodosCount(Ref ref) {
  return ref.watch(todoListProvider).where((todo) => !todo.completed).length; // int: == cắt rebuild
}

// todo_list_view.dart
class TodoListView extends ConsumerWidget {
  const TodoListView({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final todos = ref.watch(filteredTodosProvider); // (1)(10)
    return Column(
      children: [
        TextButton(
          onPressed: () => ref.read(todoListFilterProvider.notifier).showActive(), // (4)
          child: const Text('Active'),
        ),
        for (final todo in todos) CheckboxListTile(
          value: todo.completed,
          title: Text(todo.description),
          onChanged: (_) => ref.read(todoListProvider.notifier).toggle(todo.id),
        ),
      ],
    );
  }
}
```

Chuyển thể từ `riverpod/examples/todos/lib/main.dart` (`todoListFilter`, `filteredTodos`, `uncompletedTodosCount`, `Toolbar`): bản gốc dùng `NotifierProvider`/`Provider` không codegen (đều keepAlive); ở đây chuyển sang `@riverpod`, giữ keepAlive cho hai state gốc và **đổi `filteredTodos` sang autoDispose** để minh hoạ bước (11)–(12); `switch` expression thay cho `switch` statement. Bước (5)–(12) dựa trên source (xem Deep Dive).

**Kết quả:** đặt `ref.onDispose(() => debugPrint('filteredTodos disposed'))` trong `filteredTodos`: bấm "Active" in một dòng (bước 6), rời màn hình in thêm một dòng (bước 12); sửa nội dung một todo thì `uncompletedTodosCount` không đổi và widget hiển thị nó không rebuild.

### 9. Override và test

Vì mọi state nằm trong container, test chỉ cần tạo container riêng và **override** provider cần thay (`overrides` của `ProviderContainer` hoặc `ProviderScope`):

- `p.overrideWithValue(giáTrị)`: thay bằng giá trị cố định (provider đồng bộ, và từ Riverpod 3 cả `FutureProvider`/`StreamProvider` với `AsyncValue`).
- `p.overrideWith((ref) => ...)`: thay hàm tạo.
- `notifierProvider.overrideWithBuild((ref, self) => ...)` (Riverpod 3): chỉ thay `build`, giữ nguyên phương thức của notifier.
- Với family notifier, từ 3.2 dùng `overrideWith2` (tham số được truyền vào callback); `overrideWith` cũ bị deprecate.

`ProviderContainer.test()` (Riverpod 3) tự `dispose` khi test kết thúc; trong widget test, `tester.container()` lấy container của `ProviderScope` đã pump. Tài liệu Riverpod khuyên mock thứ notifier dùng (repository) thay vì mock notifier.

#### Ví dụ: test bộ lọc todo và trang chi tiết với repository giả

**Bài toán:** kiểm bộ lọc "Active" chỉ còn việc chưa xong (unit test, không cần Flutter), và kiểm trang chi tiết hiển thị đúng mô tả khi repository trả dữ liệu giả (widget test, không gọi mạng).

**Luồng chạy:**

1. Unit test tạo `ProviderContainer.test()`; dùng `container.listen` thay `container.read` để provider autoDispose `filteredTodos` không bị huỷ giữa test.
2. Gọi `toggle` rồi `showActive` qua `container.read(...notifier)`.
3. Đọc lại giá trị qua subscription và so kết quả.
4. Widget test pump `ProviderScope` với `pubRepositoryProvider.overrideWithValue(FakePubRepository())`; mọi provider watch repository (kể cả `fetchPackageDetails`) tự dùng bản giả.

```mermaid
sequenceDiagram
    participant T as test
    participant C as ProviderContainer.test
    participant A as filteredTodos
    participant P as ProviderScope có override
    T->>C: (1) container.listen(filteredTodosProvider)
    T->>C: (2) toggle, showActive qua read(...notifier)
    C->>A: tính lại theo đồ thị phụ thuộc
    T->>C: (3) sub.read(), expect
    T->>P: (4) pumpWidget với pubRepositoryProvider.overrideWithValue
```

```dart
// test/todo_filter_test.dart
void main() {
  test('Active chỉ còn việc chưa xong', () {
    final container = ProviderContainer.test();
    final sub = container.listen(filteredTodosProvider, (_, _) {}); // (1)

    container.read(todoListProvider.notifier).toggle('todo-0'); // (2)
    container.read(todoListFilterProvider.notifier).showActive();

    expect(sub.read().map((todo) => todo.id), ['todo-1']); // (3)
  });
}

// test/package_detail_test.dart
class FakePubRepository extends PubRepository {
  @override
  Future<Package> getPackageDetails({required String packageName, CancelToken? cancelToken}) async =>
      fakePackage(name: packageName, description: 'A composable HTTP client');
}

void main() {
  testWidgets('hiển thị mô tả package', (tester) async {
    await tester.pumpWidget(
      ProviderScope(
        overrides: [pubRepositoryProvider.overrideWithValue(FakePubRepository())], // (4)
        child: const MaterialApp(home: PackageDetailPage(packageName: 'http')),
      ),
    );
    await tester.pump(); // Future của repository giả hoàn thành

    expect(find.text('A composable HTTP client'), findsOneWidget);
  });
}
```

Phần unit test chuyển thể từ trang "Testing your providers" của riverpod.dev (`ProviderContainer.test`, `container.listen` với provider autoDispose); widget test dựa trên provider của `examples/pub`, `FakePubRepository` và `fakePackage` là phần thêm (hàm dựng `Package` giả, không có trong sample).

**Kết quả:** cả hai test chạy bằng `flutter test` không cần mạng; xoá override thì widget test gọi pub.dev thật.

### 10. Ánh xạ codegen sang cú pháp không codegen

Codegen chỉ sinh ra các provider "thường"; bảng dưới giúp đọc code không codegen (nhiều dự án, và các ví dụ chính thức `todos`, `marvel`, `random_number`) và code 2.x.

| Codegen (Riverpod 3) | Không codegen tương đương | Ghi chú |
|---|---|---|
| `@riverpod T x(Ref ref)` | `final xProvider = Provider.autoDispose<T>((ref) => ...)` | Không codegen mặc định keepAlive; codegen mặc định autoDispose |
| `@Riverpod(keepAlive: true) T x(Ref ref)` | `final xProvider = Provider<T>((ref) => ...)` | |
| `@riverpod Future<T> x(Ref ref)` | `FutureProvider.autoDispose<T>((ref) async => ...)` | |
| `@riverpod Stream<T> x(Ref ref)` | `StreamProvider.autoDispose<T>((ref) => ...)` | |
| `@riverpod class X extends _$X { T build() }` | `NotifierProvider.autoDispose<X, T>(X.new)` với `class X extends Notifier<T>` | |
| `@riverpod class X extends _$X { Future<T> build() }` | `AsyncNotifierProvider.autoDispose<X, T>(X.new)` với `class X extends AsyncNotifier<T>` | Tương tự `StreamNotifierProvider` cho `Stream<T> build()` |
| `@riverpod Future<T> x(Ref ref, String id)` | `FutureProvider.autoDispose.family<T, String>((ref, id) async => ...)` | Nhiều tham số: codegen tự gói thành record; viết tay phải tự tạo kiểu có `==` |
| `@riverpod class X extends _$X { T build(String id) }` | `NotifierProvider.autoDispose.family<X, T, String>(X.new)` với `class X extends Notifier<T> { X(this.id); final String id; T build() }` | 3.0 gộp `FamilyNotifier` vào `Notifier`: tham số truyền qua constructor |
| `@Riverpod(retry: f)`, `@Riverpod(dependencies: [...])` | Tham số `retry:`, `dependencies:` của constructor provider | |
| Hàm generic `T multiply<T extends num>(Ref ref, T a, T b)` | Không có tương đương trực tiếp | Generic chỉ có với codegen (3.0) |

Các dạng cần nhận ra khi đọc code cũ:

- `StateProvider`, `StateNotifierProvider`, `ChangeNotifierProvider` không bị xoá nhưng Riverpod 3 chuyển sang `import 'package:flutter_riverpod/legacy.dart';` (hoặc `riverpod/legacy.dart`) để báo là không còn khuyến nghị. Thay bằng `Notifier`/`NotifierProvider`; riverpod.dev có trang hướng dẫn chuyển từ `StateNotifier` và từ `ChangeNotifier`.
- `AutoDisposeNotifier`, `FamilyNotifier`, `AutoDisposeFamilyAsyncNotifier`… (2.x) đều thành `Notifier`/`AsyncNotifier` ở 3.0; `ExampleRef`, `FutureProviderRef` thành `Ref`.
- `ScopedReader watch` trong `build(BuildContext context, ScopedReader watch)` là cú pháp trước 1.0; tương đương `WidgetRef ref` và `ref.watch`.
- `HookConsumerWidget` (package hooks_riverpod) là `ConsumerWidget` cho phép dùng flutter_hooks (`useTextEditingController`…); cơ chế Riverpod không đổi.

## Deep Dive: ProviderElement, scheduler và ConsumerStatefulElement

Phần này dựa trên source tại commit `a16873f` (nhánh master của rrousselGit/riverpod, sau bản 3.5.0): `packages/riverpod/lib/src/core/element.dart`, `core/ref.dart`, `core/scheduler.dart`, `flutter_riverpod/lib/src/core/consumer.dart` và `core/provider_scope.dart`. Chưa đi vào: tra cứu khi có scope lồng nhau và override, `select`/`selectAsync`, offline persistence. Tên private có thể đổi giữa các bản; hành vi công khai khớp tài liệu.

**`Ref.watch` là `listen` có listener đặc biệt.** `ref.watch(b)` gọi `_element.listen(b, ...)` với listener `(prev, value) => _invalidateSelf(asReload: true, ...)` (cả cho `onError`). Mỗi lần build tạo subscription mới, thêm vào `dependents` của B và `subscriptions` của A. Đồ thị chính là các danh sách subscription này.

**Đánh dấu dirty, không tính ngay.** `invalidateSelf` đặt `_mustRecomputeState = true` (đã dirty thì thoát sớm), gọi `runOnDispose()` (huỷ timer retry, chuyển `subscriptions` sang `_inactiveSubscriptions` và `pause()` chúng, chạy `onDispose`), gọi `mayNeedDispose()`, rồi nếu còn active và không đang flush thì `scheduleProviderRefresh(this)`. Các nút con chỉ được đặt cờ `_dependencyMayHaveChanged`, không tính lại.

**`flush()` là điểm tính lại duy nhất.** Mọi lần đọc đi qua `flush()`: mount nếu chưa, `flush()` các nút cha nếu cờ "phụ thuộc có thể đã đổi" bật, rồi `_performRebuild()` nếu `_mustRecomputeState`. Nhờ vậy cha luôn được tính trước con, và một nút chỉ tính lại khi có cha thật sự đổi. `_performRebuild` tạo `Ref` mới, gọi `buildState` (lỗi chuyển sang `triggerRetry`), rồi nếu giá trị khác instance cũ thì `_notifyListeners`, bỏ qua người nghe nếu `updateShouldNotify` (mặc định `previous != next`) trả `false`. Subscription cũ trong `_inactiveSubscriptions` chỉ bị đóng khi lần build mới hoàn tất (`_didCompleteInitialization`), đây là cơ chế của thay đổi "giữ subscription tới khi rebuild xong" ở 3.0.

**`isActive` và autoDispose.** `isActive` là `listenerCount - pausedActiveSubscriptionCount > 0` (listener `weak` nằm ở danh sách riêng, không tính). `mayNeedDispose()` chỉ làm việc với provider autoDispose: không active và không có `KeepAliveLink` thì `scheduleProviderDispose`. Khi chạy dispose, scheduler kiểm lại (có link hoặc có listener không yếu thì bỏ qua), nên element mất người nghe rồi có người nghe lại trước lượt dispose sẽ không bị huỷ.

**Scheduler và frame của Flutter.** `ProviderScheduler` gom element cần refresh/dispose rồi chạy trong một `Task` (refresh trước, dispose sau). Dart thuần: task chạy bằng `Timer(Duration.zero)`. Với Flutter, `_UncontrolledProviderScopeState` (state của widget mà `ProviderScope` dựng ra) đăng ký làm `Vsync`: refresh gọi `setState` và task chạy ở đầu `build()` của state đó (hai timer `Duration.zero` dự phòng nếu không có frame); dispose chạy trong một microtask. `BuildOwner` build các element dirty theo thứ tự độ sâu, nên provider được flush trước, consumer bên dưới bị `markNeedsBuild` lúc đó được build sau trong cùng lượt. `_performRefresh` chỉ flush element còn active: provider bị pause không được tính lại cho tới khi resume.

**Phía widget.** `ConsumerWidget` kế thừa `ConsumerStatefulWidget`; `ConsumerStatefulElement` cài đặt luôn `WidgetRef`. `watch` lưu subscription trong map `_dependencies` với listener `markNeedsBuild()` (lỗi cũng vậy, để `ref.watch` ném lại trong `build`). Mỗi lần `build`, map cũ thành `_oldDependencies`: provider được watch lại thì **dùng lại** subscription cũ, provider không còn được watch thì subscription bị đóng sau `build`, nên provider autoDispose mất người nghe ngay. Element nghe `TickerMode.getNotifier(context)` để `pause()`/`resume()` mọi subscription trong `_dependencies`. Dùng `ref` khi `context.mounted == false` ném `StateError`.

## Ví dụ thực tế

### Ví dụ: chỉ số của package tự làm mới, nút thích và kéo để làm mới

**Bài toán:** trang chi tiết package hiển thị điểm và số lượt thích, tự làm mới mỗi 5 giây khi trang đang mở; nút thích gửi request rồi phải cập nhật cả chỉ số lẫn danh sách package đã thích ở nơi khác; kéo xuống để làm mới cả chi tiết và chỉ số.

**Luồng chạy:**

1. `PackageMetrics.build` tải chỉ số, đặt `Timer` 5 giây gọi `ref.invalidateSelf()` và `onDispose(timer.cancel)`, nên timer cũ bị huỷ mỗi khi state bị bỏ.
2. Bấm thích: `like()` lấy repository bằng `ref.read` và gửi request.
3. Xong request: `ref.invalidateSelf()` tải lại chỉ số, `ref.invalidate(likedPackagesProvider)` tải lại danh sách đã thích ở mọi nơi hiển thị nó.
4. Widget dùng `ref.read(packageMetricsProvider(...).notifier).like()` trong `onPressed`, và `ref.watch(likedPackagesProvider)` để chọn biểu tượng trái tim.
5. Kéo để làm mới: `ref.refresh(p.future)` cho cả hai provider; `RefreshIndicator` chờ tới khi cả hai Future xong.

```mermaid
sequenceDiagram
    participant W as PackageDetailPage
    participant M as packageMetrics
    participant LP as likedPackages
    participant R as PubRepository
    M->>M: (1) build, Timer 5 s gọi invalidateSelf
    W->>M: (4) ref.read(...notifier).like()
    M->>R: (2) ref.read(pubRepositoryProvider).like
    M->>M: (3) invalidateSelf, onDispose huỷ Timer cũ
    M->>LP: (3) ref.invalidate(likedPackagesProvider)
    LP-->>W: tải lại, trái tim đổi
    W->>M: (5) ref.refresh(...future) khi kéo làm mới
```

```dart
// detail.dart (tiếp phần 2)
@riverpod
Future<List<String>> likedPackages(Ref ref) {
  final cancelToken = ref.cancelToken();
  return ref.watch(pubRepositoryProvider).getLikedPackages(cancelToken: cancelToken);
}

@riverpod
class PackageMetrics extends _$PackageMetrics {
  @override
  Future<PackageMetricsScore> build({required String packageName}) async {
    final metrics = await ref
        .watch(pubRepositoryProvider)
        .getPackageMetrics(packageName: packageName);

    final timer = Timer(const Duration(seconds: 5), () => ref.invalidateSelf()); // (1)
    ref.onDispose(timer.cancel); // (1) huỷ khi state bị bỏ

    return metrics;
  }

  Future<void> like() async {
    await ref.read(pubRepositoryProvider).like(packageName: packageName); // (2) packageName là field
    ref.invalidateSelf(); // (3)
    ref.invalidate(likedPackagesProvider); // (3)
  }

  Future<void> unlike() async {
    await ref.read(pubRepositoryProvider).unlike(packageName: packageName);
    ref.invalidateSelf();
    ref.invalidate(likedPackagesProvider);
  }
}

// package_detail_page.dart (phần dùng provider)
class PackageDetailPage extends ConsumerWidget {
  const PackageDetailPage({super.key, required this.packageName});
  final String packageName;

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final metrics = ref.watch(packageMetricsProvider(packageName: packageName));
    final isLiked =
        ref.watch(likedPackagesProvider).value?.contains(packageName) ?? false; // (4)

    return Scaffold(
      body: RefreshIndicator(
        onRefresh: () => Future.wait([ // (5)
          ref.refresh(packageMetricsProvider(packageName: packageName).future),
          ref.refresh(fetchPackageDetailsProvider(packageName: packageName).future),
        ]),
        child: switch (metrics) {
          AsyncValue(:final value?) => MetricsView(score: value),
          AsyncValue(:final error?) => Text('Error $error'),
          _ => const Center(child: CircularProgressIndicator()),
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          final notifier = ref.read(packageMetricsProvider(packageName: packageName).notifier);
          isLiked ? notifier.unlike() : notifier.like(); // (4)
        },
        child: Icon(isLiked ? Icons.favorite : Icons.favorite_border),
      ),
    );
  }
}
```

Chuyển thể từ `riverpod/examples/pub/lib/detail.dart`: giữ nguyên `PackageMetrics`, `likedPackages`; widget rút gọn (bỏ `useState`/`useFuture` của flutter_hooks dùng để khoá nút khi đang gửi, đổi `when` sang `switch`, `MetricsView` thay cho `PackageDetailBodyScrollView` của sample). Khoá nút trong lúc gửi là bài toán của **Mutations** (thử nghiệm từ 3.0, `package:flutter_riverpod/experimental/mutation.dart`, trạng thái `MutationIdle`/`MutationPending`/`MutationError`/`MutationSuccess`); API thử nghiệm có thể đổi mà không tăng major nên bài không dùng.

**Kết quả:** để trang mở, chỉ số được tải lại mỗi 5 giây; mở một route khác che kín trang thì subscription bị pause, timer vẫn gọi `invalidateSelf` nhưng provider không active nên không được tính lại, việc làm mới dừng tới khi quay lại; bấm thích thì trái tim đổi sau khi `likedPackages` tải lại.

### Ví dụ: số ngẫu nhiên với Notifier không codegen

`riverpod/examples/random_number/lib/main.dart` là ví dụ nhỏ nhất cho cú pháp không codegen: `class RandomNumberGenerator extends Notifier<int>`, `generate()` gán `state` mới, khai báo bằng `NotifierProvider<RandomNumberGenerator, int>(RandomNumberGenerator.new)`. Đọc cùng bảng ở phần 10.

### Ví dụ: state theo từng phần tử bằng scoping

Trong `examples/todos`, mỗi dòng được bọc `ProviderScope(overrides: [_currentTodo.overrideWithValue(todos[i])])` để `TodoItem` đọc todo của chính nó qua `ref.watch(_currentTodo)` và có thể là `const`. Đây là **scoping**: override trong một nhánh cây (bản gốc khai báo `dependencies: const []`; với codegen là `@Riverpod(dependencies: [])`, lint `scoped_providers_should_specify_dependencies` kiểm tra). Đa số trường hợp, family (truyền `id`) đơn giản hơn.

## So sánh với các cách tiếp cận khác

| Tiêu chí | Riverpod 3 | provider ([4.2.1](provider.md)) | Android: ViewModel + StateFlow + Hilt |
|---|---|---|---|
| State nằm ở đâu | `ProviderContainer`, ngoài widget tree | `InheritedElement` trong widget tree | `ViewModelStore` theo owner (Activity, Fragment, NavBackStackEntry) |
| Tìm state | Biến provider toàn cục, kiểm khi compile | Theo kiểu qua `BuildContext`, lỗi lúc chạy | Hilt inject theo kiểu, kiểm khi build |
| Kết hợp state | `ref.watch` trong provider | `ProxyProvider` | `combine`/`flatMapLatest` trên Flow |
| Bất đồng bộ | `AsyncValue` có sẵn | Tự quản lý hoặc `FutureProvider` đơn giản | Tự định nghĩa sealed `UiState` |
| Vòng đời | autoDispose theo số người nghe, keepAlive | Theo vị trí widget | Theo owner, `viewModelScope` |
| Test | `ProviderContainer.test` + override | Bọc widget với provider giả | Hilt test module, fake repository |

So với Android, `Notifier` gần với ViewModel giữ `MutableStateFlow` private và phơi phương thức; `ref.watch` trong widget gần với `collectAsStateWithLifecycle` (pause khi không hiển thị cùng tinh thần lifecycle-aware). Khác biệt: vòng đời ViewModel gắn với owner (màn hình), vòng đời provider gắn với **số người nghe**; và provider vừa là state vừa là DI (vai trò của Hilt cho repository). Xem [6.4 ViewModel](../../../../knowledge/android/docs/session_06/viewmodel.md), [7.1.4.2 Flow](../../../../knowledge/android/docs/session_07/design_pattern/observer/flow.md) và [7.1.5.3 Hilt](../../../../knowledge/android/docs/session_07/design_pattern/di/hilt.md).

So với BLoC ([4.2.3 BLoC and Cubit](bloc_cubit.md)): BLoC chuẩn hoá luồng event → state và tách rõ tầng; Riverpod tập trung vào đồ thị state dẫn xuất, cache và DI. Bảng chọn giải pháp cho cả Session nằm ở [Tổng quan Session 04](../index.md).

## Khi nào nên và không nên dùng

**Nên dùng khi:**

- App có nhiều state dẫn xuất (lọc, sắp xếp, kết hợp nhiều nguồn) và dữ liệu bất đồng bộ cần cache theo tham số: đồ thị phụ thuộc và `AsyncValue` thay cho nhiều code tự viết.
- Cần đọc state ngoài widget (repository cần token, logic Dart thuần) hoặc test logic không cần Flutter.
- Muốn một cơ chế vừa là state management vừa là DI có override cho test và môi trường.

**Không nên, hoặc cân nhắc:**

- Màn hình nhỏ với state cục bộ của một widget (ô mở rộng, tab đang chọn): `setState` hoặc `ValueNotifier` ([4.1.1 ChangeNotifier and ValueNotifier](changenotifier_valuenotifier.md)) đủ và rẻ hơn.
- Team đã chuẩn hoá theo kiến trúc khuyến nghị của Flutter (ViewModel `ChangeNotifier` + provider) hoặc BLoC: đổi giữa chừng tốn kém hơn lợi ích.
- Không chấp nhận bước sinh code: vẫn dùng được Riverpod không codegen, nhưng mất generic, `@Riverpod(dependencies:)` kiểm tĩnh và một số lint.

**Trade-offs:** codegen thêm `build_runner` và file `.g.dart`; provider toàn cục cần quy ước đặt file; vòng đời theo số người nghe khó đoán hơn vòng đời theo màn hình nếu không hiểu autoDispose; offline persistence và mutations còn thử nghiệm.

## Sai lầm thường gặp

**1. Sửa state tại chỗ thay vì gán object mới.**

```dart
void add(String description) {
  state.add(Todo(id: _uuid.v4(), description: description)); // sai: list cũ bị sửa, không có lần gán state
}
// Hoặc: state = state..add(todo); // sai: cùng instance, == trả về true, không báo
```

UI không cập nhật cho tới khi có thứ khác làm rebuild. Sửa: `state = [...state, todo]`; với object, dùng `copyWith`.

**2. `ref.read` trong `build` để "tối ưu".**

```dart
Widget build(BuildContext context, WidgetRef ref) {
  final filter = ref.read(todoListFilterProvider); // sai: đổi bộ lọc, widget không biết
  ...
}
```

UI kẹt ở giá trị lúc build đầu. Sửa: `ref.watch`, hoặc `ref.watch(p.select(...))`.

**3. `ref.watch` trong callback hoặc trong phương thức của notifier.** Đăng ký phụ thuộc ngoài lúc build. Dùng `ref.read`.

**4. Tham số family không có `==` ổn định.** `ref.watch(searchProvider(SearchQuery(text)))` với `SearchQuery` không override `==` tạo provider mới mỗi lần build: request bắn liên tục, vòng tải không dừng. Sửa: truyền `String`, record, hoặc override `==`/`hashCode`.

**5. Dùng `ref` sau `await` khi state có thể đã bị huỷ.**

```dart
Future<void> addTodo(String title) async {
  final todo = await api.addTodo(title);
  state = [...state, todo]; // Riverpod 3: ném UnmountedRefException nếu provider đã bị dispose trong lúc chờ
}
```

Sửa: `if (!ref.mounted) return;` sau `await`.

**6. Sửa provider trong lifecycle của widget.** Gọi phương thức đổi state trong `initState`/`build` ném "Tried to modify a provider while the widget tree was building" (debug). Sửa: để provider tự tải trong `build` của nó, hoặc gọi trong callback.

**7. Bắt lỗi theo kiểu gốc khi đọc đồng bộ.** `on FormatException` quanh `ref.watch(configProvider)` không còn bắt được ở Riverpod 3 vì lỗi bị bọc trong `ProviderException`. Sửa: `on ProviderException catch (e)` rồi xét `e.exception`.

**8. Provider keepAlive watch provider autoDispose, hoặc family keepAlive.** State lẽ ra được huỷ thì sống mãi, bộ nhớ tăng theo số tham số đã dùng.

## Lịch sử phát triển

- **0.1.0 (23/06/2020)**: Rémi Rousselet, tác giả provider, phát hành Riverpod để bỏ phụ thuộc vào widget tree: provider toàn cục, lỗi tra cứu thành lỗi compile, đọc được state ngoài Flutter.
- **1.0.0 (05/11/2021)**: bản ổn định. `ScopedReader watch` thành `WidgetRef ref`, `ProviderReference` thành `Ref`, thêm `select`: một cú pháp `ref.watch`/`ref.listen` cho cả widget lẫn provider.
- **2.0.0 (30/09/2022)**: thêm `Notifier`/`AsyncNotifier` (thay `StateNotifier`, gom state ban đầu và phương thức sửa vào một class có `ref`), `ref.invalidate`/`invalidateSelf` (tránh build hai lần liên tiếp như `refresh`), `onCancel`/`onResume`, `ref.keepAlive()`; `riverpod_generator` 1.0 ra cùng ngày với cú pháp `@riverpod`. 2.1 cho `AsyncLoading` giữ giá trị cũ khi tải lại.
- **3.0.0 (10/09/2025)**: hợp nhất API (một `Ref`, bỏ `AutoDispose*`/`Family*`, `StateProvider`/`StateNotifierProvider`/`ChangeNotifierProvider` chuyển sang `legacy.dart`), lọc thông báo bằng `==`, auto retry, `Ref.mounted`, pause khi không hiển thị, giữ subscription tới khi rebuild xong (sửa lỗi provider autoDispose bị huỷ khi được watch sau `await`), `ProviderException`, `ProviderContainer.test`, `overrideWithBuild`, generic cho codegen; offline persistence và mutations ở dạng thử nghiệm. Theo "What's new in Riverpod 3.0", mục tiêu là một Riverpod đơn giản và thống nhất hơn.
- **riverpod_generator 4.0.0 (26/12/2025)**: provider sinh ra không còn là `const`.
- **3.1 → 3.5 (26/12/2025 → 06/11/2026)**: 3.1 cho phép kết hợp provider bất đồng bộ bằng `requireValue` trong `build`; 3.2 thêm `Ref.isPaused`, deprecate `family.overrideWith` để dùng `overrideWith2`; 3.3.2 thêm `Ref.onManualInvalidation`; 3.4 thêm `ref.watch(p.listenable)` trả về `ValueListenable` dựa trên package `listen` (package mà `ChangeNotifier` của Flutter 3.50 dùng, xem [4.1.1](changenotifier_valuenotifier.md)); 3.5 thêm `ProviderDisposedException`, deprecate `Ref.exists` (thay bằng `provider.exists`) và chuyển import Material sang `material_ui`.

## Kết nối hệ thống

**Tiên quyết:**

- [3.1.2 InheritedWidget](../../session_03/widgets/inherited_widget.md): `ProviderScope` đặt container vào cây bằng `InheritedWidget`.
- [1.3.1 Futures and Async/Await](../../session_01/async/futures_async_await.md): provider `Future`, `await` trong `build`, `Future.wait`.
- [1.2.3 Control Flow and Patterns](../../session_01/dart/control_flow_patterns.md): `switch` và object pattern trên `AsyncValue`.

**Liên quan:**

- [Tổng quan Session 04](../index.md): ephemeral state và app state, bảng chọn giải pháp.
- [4.1.1 ChangeNotifier and ValueNotifier](changenotifier_valuenotifier.md): `Listenable`, package `listen`, ViewModel kiểu MVVM.
- [4.2.1 Provider](provider.md): thư viện tiền thân, cùng tác giả; trang "From provider" của riverpod.dev hướng dẫn chuyển dần.
- [4.2.3 BLoC and Cubit](bloc_cubit.md): mô hình event → state.
- [1.3.2 Streams](../../session_01/async/streams.md): provider và notifier dạng `Stream`.
- [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md): state bất biến, `==`/`hashCode` cho state và tham số family.
- Android [6.4 ViewModel](../../../../knowledge/android/docs/session_06/viewmodel.md), [7.1.5.3 Hilt](../../../../knowledge/android/docs/session_07/design_pattern/di/hilt.md).

**Học tiếp:**

- [5.1.1 REST APIs with http and Dio](../../session_05/networking/http_rest_dio.md): repository và `CancelToken` dùng trong ví dụ.
- [8.2.1 App Architecture and Layers](../../session_08/architecture/app_architecture_layers.md), [8.2.2 Dependency Injection](../../session_08/architecture/dependency_injection.md): đặt provider theo tầng, provider làm DI.
- [11.1.1 Unit Testing and Mocking](../../session_11/testing/unit_testing_mocking.md), [11.1.2 Widget Testing and Golden Tests](../../session_11/testing/widget_golden_testing.md).
- [2.2.2 DevTools and Debugging](../../session_02/tooling/devtools_debugging.md): Riverpod có DevTools extension để xem state từng provider.

## Developer Curiosity Checklist

- Vì sao gõ nhanh vào ô tìm kiếm mà chỉ có một request, dù `fetchPackages` được watch với mọi từ khoá trung gian?
- Trong luồng đổi bộ lọc, ở bước nào `filteredTodos` được tính lại, và vì sao `todoList` không bị tính lại?
- `onDispose` của một provider keepAlive có bao giờ chạy không? Khi nào?
- Vì sao `uncompletedTodosCount` trả về `int` lại giảm rebuild so với để widget tự đếm từ `todoListProvider`?
- Viết `@riverpod` cho một hàm có tham số `List<String>` thì điều gì xảy ra mỗi lần widget build?

## Tham khảo

- pub.dev: [riverpod](https://pub.dev/packages/riverpod), [flutter_riverpod](https://pub.dev/packages/flutter_riverpod), [riverpod_annotation](https://pub.dev/packages/riverpod_annotation), [riverpod_generator](https://pub.dev/packages/riverpod_generator), [riverpod_lint](https://pub.dev/packages/riverpod_lint) (version và ngày phát hành lấy qua API pub.dev, 28/11/2026).
- riverpod.dev: [What's new in Riverpod 3.0](https://riverpod.dev/docs/whats_new), [Migrating from 2.0 to 3.0](https://riverpod.dev/docs/3.0_migration), [Getting started](https://riverpod.dev/docs/introduction/getting_started), [Automatic disposal](https://riverpod.dev/docs/concepts2/auto_dispose), [Family](https://riverpod.dev/docs/concepts2/family), [Refs](https://riverpod.dev/docs/concepts2/refs), [Retry](https://riverpod.dev/docs/concepts2/retry), [Testing your providers](https://riverpod.dev/docs/how_to/testing), [Provider vs Riverpod](https://riverpod.dev/docs/from_provider/provider_vs_riverpod) (nguồn: thư mục `website/docs` của repo).
- CHANGELOG: [riverpod](https://github.com/rrousselGit/riverpod/blob/master/packages/riverpod/CHANGELOG.md), [flutter_riverpod](https://github.com/rrousselGit/riverpod/blob/master/packages/flutter_riverpod/CHANGELOG.md), [riverpod_generator](https://github.com/rrousselGit/riverpod/blob/master/packages/riverpod_generator/CHANGELOG.md); [README riverpod_lint](https://github.com/rrousselGit/riverpod/blob/master/packages/riverpod_lint/README.md) (các lint được nhắc trong bài).
- Source (commit `a16873f`): [core/element.dart](https://github.com/rrousselGit/riverpod/blob/master/packages/riverpod/lib/src/core/element.dart), [core/ref.dart](https://github.com/rrousselGit/riverpod/blob/master/packages/riverpod/lib/src/core/ref.dart), [core/scheduler.dart](https://github.com/rrousselGit/riverpod/blob/master/packages/riverpod/lib/src/core/scheduler.dart), [core/async_value.dart](https://github.com/rrousselGit/riverpod/blob/master/packages/riverpod/lib/src/core/async_value.dart), [flutter_riverpod core/consumer.dart](https://github.com/rrousselGit/riverpod/blob/master/packages/flutter_riverpod/lib/src/core/consumer.dart), [flutter_riverpod core/provider_scope.dart](https://github.com/rrousselGit/riverpod/blob/master/packages/flutter_riverpod/lib/src/core/provider_scope.dart), [riverpod_analyzer_utils build_yaml.dart](https://github.com/rrousselGit/riverpod/blob/master/packages/riverpod_analyzer_utils/lib/src/build_yaml.dart) (`provider_name_strip_pattern`).
- Ví dụ chính thức trong [rrousselGit/riverpod/examples](https://github.com/rrousselGit/riverpod/tree/master/examples), nguồn của các ví dụ trong bài:
  - `todos`: [lib/todo.dart](https://github.com/rrousselGit/riverpod/blob/master/examples/todos/lib/todo.dart), [lib/main.dart](https://github.com/rrousselGit/riverpod/blob/master/examples/todos/lib/main.dart), [test/main_test.dart](https://github.com/rrousselGit/riverpod/blob/master/examples/todos/test/main_test.dart).
  - `pub`: [lib/detail.dart](https://github.com/rrousselGit/riverpod/blob/master/examples/pub/lib/detail.dart), [lib/search.dart](https://github.com/rrousselGit/riverpod/blob/master/examples/pub/lib/search.dart), [lib/pub_repository.dart](https://github.com/rrousselGit/riverpod/blob/master/examples/pub/lib/pub_repository.dart).
  - `marvel`: [lib/src/screens/character_detail.dart](https://github.com/rrousselGit/riverpod/blob/master/examples/marvel/lib/src/screens/character_detail.dart).
  - `counter`: [lib/main.dart](https://github.com/rrousselGit/riverpod/blob/master/examples/counter/lib/main.dart) và [lib/main.g.dart](https://github.com/rrousselGit/riverpod/blob/master/examples/counter/lib/main.g.dart) (code sinh ra từ `@riverpod`, `isAutoDispose: true`).
  - `random_number`: [lib/main.dart](https://github.com/rrousselGit/riverpod/blob/master/examples/random_number/lib/main.dart).
- [Simple app state management](https://docs.flutter.dev/data-and-backend/state-mgmt/simple) và [State management options](https://docs.flutter.dev/data-and-backend/state-mgmt/options): vị trí của Riverpod trong danh sách giải pháp của Flutter.
