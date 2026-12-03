---
id: flutter.state.bloc_cubit
title: BLoC and Cubit
summary: Cubit và Bloc là hai loại đối tượng của thư viện bloc, cùng kế thừa BlocBase. Mỗi đối tượng giữ đúng một state hiện tại và phát mỗi state mới qua một Stream broadcast. Cubit đổi state khi một method của nó gọi emit; Bloc đổi state khi nhận event qua add và handler on<Event> của loại event đó gọi emit, đi qua một EventTransformer quyết định các event dồn dập được xử lý song song, tuần tự, bỏ bớt hay huỷ lượt cũ.
status: published
difficulty: advanced
depth: deep-dive
estimated_reading_time: 30 phút
tags: [flutter, session-04, state-management, bloc, cubit, flutter-bloc, bloc-concurrency, bloc-test, event-transformer, stream]
prerequisites: [flutter.async.streams, flutter.dart.classes_mixins_sealed, flutter.widgets.inherited_widget]
related: [flutter.state.changenotifier_valuenotifier, flutter.state.provider, flutter.state.riverpod, flutter.state.rxdart_reactive_streams, flutter.dart.control_flow_patterns, flutter.session04.overview]
learning_outcomes:
  - Giải thích được Cubit và Bloc cùng là BlocBase giữ một state hiện tại và phát state mới qua Stream, và khác nhau ở chỗ Cubit đổi state qua method còn Bloc qua event và handler on<Event>.
  - Thiết kế được state bất biến bằng sealed class hoặc class kèm enum status, so sánh theo giá trị, để emit không bị bỏ qua và UI xử lý đủ mọi trường hợp bằng switch.
  - Áp dụng được EventTransformer, gồm bốn transformer của bloc_concurrency (concurrent, sequential, droppable, restartable) và transformer tự ghép như debounce, để kiểm soát event đến dồn dập như tìm kiếm khi gõ hay cuộn để tải thêm.
  - Phân biệt được BlocBuilder, BlocSelector, BlocListener, BlocConsumer cùng buildWhen và listenWhen, và đặt BlocProvider, RepositoryProvider đúng tầng của cây widget.
  - Triển khai được test cho Cubit và Bloc bằng bloc_test, và quan sát mọi thay đổi state của app bằng BlocObserver.
knowledge_gap: >
  Không hiểu Bloc bên trong là các Stream thì developer không giải thích được vì sao kết quả tìm kiếm cũ đè lên kết quả mới
  (handler mặc định chạy song song), vì sao emit một List vừa sửa tại chỗ không làm UI đổi (state bằng nhau bị bỏ qua),
  vì sao BlocBuilder mới gắn vào không nhận được state "lần đầu" qua stream, hay vì sao điều hướng đặt trong builder bị gọi nhiều lần.
  Kết quả là màn hình nhấp nháy, request thừa, bloc không được close, và code test phải dựng cả cây widget chỉ để kiểm một chuỗi state.
---

# BLoC and Cubit

## Vấn đề cần giải quyết

Khi logic của một màn hình lớn dần, việc gom nó vào `State` của widget hoặc vào một `ChangeNotifier` ([4.1.1 ChangeNotifier and ValueNotifier](changenotifier_valuenotifier.md)) bắt đầu lộ ba vấn đề, không phụ thuộc loại app:

1. **Nhiều thao tác bất đồng bộ giao nhau.** Ô tìm kiếm gọi API mỗi lần gõ. Người dùng gõ "flu" rồi "flutter"; nếu response của "flu" về sau thì nó đè lên kết quả của "flutter". Muốn debounce, huỷ request cũ, hay bỏ qua thao tác lặp khi đang tải, mỗi màn hình lại tự viết `Timer` và cờ `_isLoading` theo một kiểu.
2. **Không biết vì sao state đổi.** State chuyển từ "đã đăng nhập" sang "chưa đăng nhập" có thể do người dùng bấm đăng xuất hoặc do token hết hạn. Nếu chỉ có hàm `notifyListeners()` thì log chỉ cho biết state đã đổi, không cho biết nguyên nhân.
3. **Side effect lẫn vào phần vẽ.** Điều hướng, hiện SnackBar, rung máy được viết ngay trong `build`. Mà `build` có thể chạy nhiều lần, nên side effect cũng chạy nhiều lần.

```dart
// Kiểu viết hay gặp: logic, async và side effect nằm chung một chỗ.
Future<void> _onQueryChanged(String query) async {
  setState(() => _loading = true);
  final items = await _repository.search(query); // response cũ có thể về sau response mới
  setState(() {
    _loading = false;
    _items = items;                                 // ghi đè kết quả mới bằng kết quả cũ
  });
  if (items.isEmpty) Navigator.of(context).push(_emptyRoute); // side effect trong luồng cập nhật state
}
```

Bài này học thư viện **bloc** (package `bloc` thuần Dart và `flutter_bloc` cho widget). Thư viện này tách logic nghiệp vụ ra khỏi widget và biểu diễn mọi thay đổi state thành dòng dữ liệu có thể quan sát, kiểm soát và test được.

## Sau khi học xong

- Giải thích được Cubit và Bloc cùng là BlocBase giữ một state hiện tại và phát state mới qua Stream, và khác nhau ở chỗ Cubit đổi state qua method còn Bloc qua event và handler on<Event>.
- Thiết kế được state bất biến bằng sealed class hoặc class kèm enum status, so sánh theo giá trị, để emit không bị bỏ qua và UI xử lý đủ mọi trường hợp bằng switch.
- Áp dụng được EventTransformer, gồm bốn transformer của bloc_concurrency (concurrent, sequential, droppable, restartable) và transformer tự ghép như debounce, để kiểm soát event đến dồn dập như tìm kiếm khi gõ hay cuộn để tải thêm.
- Phân biệt được BlocBuilder, BlocSelector, BlocListener, BlocConsumer cùng buildWhen và listenWhen, và đặt BlocProvider, RepositoryProvider đúng tầng của cây widget.
- Triển khai được test cho Cubit và Bloc bằng bloc_test, và quan sát mọi thay đổi state của app bằng BlocObserver.

## BLoC and Cubit là gì?

**Cubit** và **Bloc** là hai loại đối tượng của thư viện bloc, cùng kế thừa `BlocBase`. Mỗi đối tượng giữ đúng một state hiện tại và phát mỗi state mới qua một `Stream` broadcast. **Cubit** đổi state khi một method của nó gọi `emit`. **Bloc** đổi state khi nhận một event qua `add`: handler `on<Event>` đăng ký cho loại event đó gọi `emit`, và mỗi handler có một `EventTransformer` quyết định các event dồn dập được xử lý song song, tuần tự, bỏ bớt hay huỷ lượt cũ.

Mental model dùng cho cả bài: **một chiếc máy biến đổi một chiều**. Đầu vào là lời gọi method (Cubit) hoặc event (Bloc). Đầu ra là chuỗi state. UI chỉ làm hai việc: gửi đầu vào và vẽ đầu ra; nó không bao giờ tự sửa state.

```mermaid
flowchart LR
    UI["UI"] -->|"method hoặc add(event)"| M["Cubit / Bloc"]
    M -->|"emit(state)"| S["Stream của state"]
    S -->|"state mới"| UI
```

BLoC (Business Logic Component) ban đầu là tên một *pattern* do Google giới thiệu năm 2018. Thư viện `bloc` hiện tại hiện thực ý tưởng đó theo cách riêng (xem [Lịch sử phát triển](#lịch-sử-phát-triển)); trong bài, "Bloc" viết hoa chữ đầu là class `Bloc` của thư viện.

Với người từ Android: Cubit gần với một ViewModel chỉ lộ ra một `StateFlow` và vài hàm; Bloc gần với MVI ([MVI](../../../../knowledge/android/docs/session_07/architecture/mvi.md)), trong đó event đóng vai Intent. Hai điểm khác cần nhớ ngay: handler của Bloc là hàm async có thể `emit` nhiều state, không phải reducer thuần; và stream của bloc **không phát lại** state hiện tại cho subscriber mới như `StateFlow`.

## Cách hoạt động

Các phiên bản dùng trong bài (đã đối chiếu pub.dev ngày 2026-11-28): `bloc` 9.2.2, `flutter_bloc` 9.1.2, `bloc_concurrency` 0.3.1, `bloc_test` 10.0.1, `hydrated_bloc` 11.0.0. Code nhắm Flutter 3.50.0 (Dart 3.13).

```yaml
# pubspec.yaml
dependencies:
  bloc: ^9.2.2
  flutter_bloc: ^9.1.2
  bloc_concurrency: ^0.3.1
  equatable: ^3.0.0

dev_dependencies:
  bloc_test: ^10.0.1
  mocktail: ^1.0.5
```

### 1. BlocBase: một state hiện tại và một Stream state

Cubit và Bloc chia sẻ toàn bộ phần lõi trong `BlocBase<State>` (`packages/bloc/lib/src/bloc_base.dart`):

- `state`: state hiện tại, đọc đồng bộ bất cứ lúc nào.
- `stream`: `Stream<State>` broadcast, tạo từ một `StreamController.broadcast()` (khái niệm broadcast học ở [1.3.2 Streams](../../session_01/async/streams.md)). Từ bloc 7.0, `Bloc` và `Cubit` **không còn là** `Stream`; muốn dùng toán tử Stream thì gọi trên `bloc.stream`.
- `emit(state)`: nếu đã `close` thì ném `StateError`. Nếu state mới `==` state hiện tại và đã từng emit thì **bỏ qua**. Ngược lại thì gọi `onChange`, gán `_state` và đẩy state vào stream.
- `close()`: gọi `onClose` rồi đóng stream. Sau đó mọi `emit` đều lỗi.

Hai hệ quả: **stream không phát state hiện tại cho subscriber mới** (có chủ đích từ bloc 6.0), nên ai cần giá trị ban đầu phải đọc `bloc.state` trước rồi mới nghe `bloc.stream`, như `BlocBuilder` làm (phần 7); và **state bằng nhau bị nuốt** (phần 3).

#### Ví dụ: bộ đếm bằng Cubit

**Bài toán:** một màn hình có hai nút tăng và giảm một số nguyên. Logic chỉ là `state ± 1`, nên đây là ví dụ nhỏ nhất cho thấy vòng "gọi method → emit → stream → vẽ lại".

**Luồng chạy:**

1. `CounterPage` tạo `CounterCubit` qua `BlocProvider`, state ban đầu là `0`.
2. `BlocBuilder` đọc `cubit.state` (bằng `0`) để vẽ lần đầu, rồi bắt đầu nghe `cubit.stream`.
3. Người dùng bấm nút cộng; `onPressed` gọi `context.read<CounterCubit>().increment()`.
4. `increment` gọi `emit(state + 1)`; `BlocBase.emit` gọi `onChange` rồi đẩy `1` vào stream.
5. `BlocBuilder` nhận `1`, gọi `setState`, và `Text` hiện `1`.

```mermaid
sequenceDiagram
    participant Page as CounterPage
    participant Cubit as CounterCubit
    participant Builder as BlocBuilder
    participant Btn as FloatingActionButton
    Page->>Cubit: "(1) create, state = 0"
    Builder->>Cubit: "(2) đọc state, nghe stream"
    Btn->>Cubit: "(3) increment()"
    Cubit->>Cubit: "(4) emit(state + 1), onChange"
    Cubit-->>Builder: "(5) stream phát 1, setState"
```

```dart
// counter/cubit/counter_cubit.dart
import 'package:bloc/bloc.dart';

class CounterCubit extends Cubit<int> {
  CounterCubit() : super(0);                     // (1) state ban đầu

  void increment() => emit(state + 1);           // (4)
  void decrement() => emit(state - 1);
}
```

```dart
// counter/view/counter_page.dart và counter_view.dart
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:material_ui/material_ui.dart';

class CounterPage extends StatelessWidget {
  const CounterPage({super.key});

  @override
  Widget build(BuildContext context) {
    return BlocProvider(
      create: (_) => CounterCubit(),             // (1)
      child: const CounterView(),
    );
  }
}

class CounterView extends StatelessWidget {
  const CounterView({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: BlocBuilder<CounterCubit, int>(   // (2) đọc state rồi nghe stream
          builder: (context, state) => Text('$state'), // (5)
        ),
      ),
      floatingActionButton: FloatingActionButton(
        child: const Icon(Icons.add),
        onPressed: () => context.read<CounterCubit>().increment(), // (3)
      ),
    );
  }
}
```

Chuyển thể từ `felangel/bloc/examples/flutter_counter/lib/counter/` (`cubit/counter_cubit.dart`, `view/counter_page.dart`, `view/counter_view.dart`). Bản gốc import `package:flutter/material.dart` và có thêm nút trừ; ở đây import `material_ui` theo quy ước Flutter 3.50 (xem [3.2.1 Material 3 and Cupertino Styling](../../session_03/styling/material_cupertino_styling.md)) và rút gọn còn một nút.

**Kết quả:** bấm nút cộng ba lần, `Text` lần lượt hiện 1, 2, 3. Cách tách hai widget `CounterPage` (tạo cubit) và `CounterView` (dùng cubit) là quy ước của các sample bloc: `CounterView` test được riêng bằng cách bọc nó trong `BlocProvider.value` với một cubit giả.

### 2. Cubit: method công khai gọi emit

Cubit là `BlocBase` gần như trống (`packages/bloc/lib/src/cubit.dart` chỉ có constructor). Mọi thứ của Cubit là các method mà bạn tự viết:

- `emit` là `@protected`, nên chỉ chính Cubit (hoặc subclass) được gọi. Bên ngoài chỉ có thể *yêu cầu* đổi state qua method công khai.
- Tài liệu bloc khuyên method công khai của Cubit chỉ trả về `void` hoặc `Future<void>`. Kết quả nằm trong state, không trả qua giá trị return.
- Method async có thể `emit` nhiều lần: trạng thái đang tải, rồi thành công hoặc lỗi.
- Cubit **không kiểm soát được việc gọi chồng**. Hai lời gọi `fetchWeather` liên tiếp chạy song song; lời gọi nào về sau thì state của nó thắng. Khi cần kiểm soát việc này, chuyển sang Bloc (phần 5).

#### Ví dụ: tra thời tiết theo tên thành phố

**Bài toán:** người dùng nhập tên thành phố; màn hình hiện vòng xoay trong lúc gọi API, rồi hiện nhiệt độ hoặc thông báo lỗi. Đây là dạng "một thao tác, ba trạng thái" phù hợp nhất với Cubit.

**Luồng chạy:**

1. Nút tìm kiếm mở `SearchPage`, nhận lại tên thành phố, rồi gọi `fetchWeather(city)`.
2. Cubit `emit` state với `status: loading`; `BlocBuilder` vẽ `WeatherLoading`.
3. Cubit `await _weatherRepository.getWeather(city)`.
4. Thành công thì `emit` state với `status: success` và dữ liệu thời tiết. Có `Exception` thì `emit` với `status: failure`.
5. `BlocBuilder` `switch` theo `status` và vẽ widget tương ứng.

```mermaid
sequenceDiagram
    participant UI as WeatherPage
    participant Cubit as WeatherCubit
    participant Repo as WeatherRepository
    UI->>Cubit: "(1) fetchWeather(city)"
    Cubit-->>UI: "(2) emit status loading"
    Cubit->>Repo: "(3) await getWeather(city)"
    alt thành công
        Repo-->>Cubit: Weather
        Cubit-->>UI: "(4) emit status success"
    else Exception
        Cubit-->>UI: "(4) emit status failure"
    end
    UI->>UI: "(5) switch theo status"
```

```dart
// weather/cubit/weather_cubit.dart
class WeatherCubit extends Cubit<WeatherState> {
  WeatherCubit(this._weatherRepository) : super(WeatherState());

  final WeatherRepository _weatherRepository;

  Future<void> fetchWeather(String? city) async {            // (1)
    if (city == null || city.isEmpty) return;

    emit(state.copyWith(status: WeatherStatus.loading));     // (2)

    try {
      final weather = Weather.fromRepository(
        await _weatherRepository.getWeather(city),           // (3)
      );
      emit(state.copyWith(status: WeatherStatus.success, weather: weather)); // (4)
    } on Exception {
      emit(state.copyWith(status: WeatherStatus.failure));   // (4)
    }
  }
}
```

```dart
// weather/view/weather_page.dart (phần body)
BlocBuilder<WeatherCubit, WeatherState>(
  builder: (context, state) {
    return switch (state.status) {                            // (5)
      WeatherStatus.initial => const WeatherEmpty(),
      WeatherStatus.loading => const WeatherLoading(),
      WeatherStatus.failure => const WeatherError(),
      WeatherStatus.success => WeatherPopulated(weather: state.weather),
    };
  },
)
```

Chuyển thể từ `felangel/bloc/examples/flutter_weather/lib/weather/cubit/weather_cubit.dart` và `lib/weather/view/weather_page.dart`. Bản gốc kế thừa `HydratedCubit` (lưu state xuống đĩa, xem phần 9) và đổi đơn vị °C/°F; ở đây dùng `Cubit` thường và bỏ phần đổi đơn vị.

**Kết quả:** nhập "London", màn hình hiện vòng xoay rồi hiện nhiệt độ; nhập tên không tồn tại, repository ném exception và màn hình hiện `WeatherError`.

### 3. State bất biến: sealed class hoặc class kèm enum status

Vì `emit` bỏ qua state `==` state hiện tại, **cách so sánh bằng của state quyết định UI có cập nhật hay không**. Class mặc định so theo *identity*: emit instance mới cùng dữ liệu vẫn phát (build thừa), còn sửa tại chỗ rồi emit lại *cùng instance* thì bị bỏ qua (UI đứng yên). Vì vậy state phải **bất biến** (field `final`, `copyWith`) và **so sánh theo giá trị**; `==`, immutability và `copyWith` học ở [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md) (mục 10). Các sample bloc dùng package `equatable`: class khai báo `props`, `Equatable` sinh `==`/`hashCode` từ đó. Field `List`/`Map` thì luôn tạo bản mới (`[...state.posts, ...posts]`).

Tài liệu "Modeling State" của bloclibrary.dev nêu hai cách mô hình hoá state, dùng được cho cả Cubit lẫn Bloc:

| Cách | Hợp khi | Sample |
|---|---|---|
| Một class + `enum` status + `copyWith` | Dữ liệu cũ cần giữ khi chuyển trạng thái (đang tải thêm vẫn hiện danh sách cũ) | `flutter_weather`, `flutter_infinite_list` |
| `sealed class` + mỗi trạng thái một subclass | Các trạng thái loại trừ nhau, mỗi trạng thái có field riêng | `flutter_timer`, `github_search` |

Với sealed class (cũng ở 1.2.5), `switch` trong UI được kiểm tra đầy đủ lúc biên dịch ([1.2.3 Control Flow and Patterns](../../session_01/dart/control_flow_patterns.md)): thêm một trạng thái mới mà quên vẽ nó thì code không biên dịch được.

#### Ví dụ: các trạng thái của đồng hồ đếm ngược

**Bài toán:** đồng hồ đếm ngược 60 giây có bốn trạng thái loại trừ nhau: chưa chạy, đang chạy, tạm dừng, đã xong. Mỗi trạng thái có bộ nút khác nhau, nên sealed class là lựa chọn tự nhiên.

```dart
// timer/bloc/timer_state.dart
sealed class TimerState extends Equatable {
  const TimerState(this.duration);
  final int duration;

  @override
  List<Object> get props => [duration];   // hai state cùng kiểu, cùng duration thì bằng nhau
}

final class TimerInitial extends TimerState {
  const TimerInitial(super.duration);
}

final class TimerRunInProgress extends TimerState {
  const TimerRunInProgress(super.duration);
}

final class TimerRunPause extends TimerState {
  const TimerRunPause(super.duration);
}

final class TimerRunComplete extends TimerState {
  const TimerRunComplete() : super(0);
}
```

Chuyển thể từ `felangel/bloc/examples/flutter_timer/lib/timer/bloc/timer_state.dart` (bỏ các `toString`).

**Kết quả:** `switch (state)` ở UI phải có đủ bốn nhánh `TimerInitial()`, `TimerRunInProgress()`, `TimerRunPause()`, `TimerRunComplete()`; xoá một nhánh thì analyzer báo lỗi "non-exhaustive". `Equatable.==` so `runtimeType` trước rồi mới so `props`, nên `TimerRunPause(30)` khác `TimerRunInProgress(30)` dù cùng `duration`.

### 4. Bloc: event → on<Event> → emit

Bloc thêm một tầng giữa UI và state: **event**. UI không gọi method nghiệp vụ mà `add` một object event (`TimerStarted`, `TextChanged`). Bloc đăng ký handler cho từng loại event trong constructor:

```dart
on<TimerStarted>(_onStarted);
```

Những gì xảy ra khi `add(event)` (theo `packages/bloc/lib/src/bloc.dart`):

1. Ở debug mode, `add` kiểm tra có handler cho kiểu event đó chưa; nếu chưa thì ném `StateError` kèm gợi ý `on<EventType>`.
2. Gọi `onEvent(event)`, rồi đưa event vào `_eventController`, một `StreamController.broadcast()` dùng chung cho mọi event.
3. Mỗi `on<E>` tạo một **đường ống riêng**: lọc stream event theo kiểu `E`, cho qua `EventTransformer` của handler đó (mặc định là `Bloc.transformer`, xử lý song song), rồi gọi handler.
4. Handler nhận `(event, emit)`, trong đó `emit` là một `Emitter<State>` riêng cho *lượt xử lý này*. Mỗi lần gọi `emit(state)`, bloc tạo một `Transition(currentState, event, nextState)`, gọi `onTransition`, rồi mới đi tiếp vào `BlocBase.emit` (gọi `onChange`, đẩy vào stream).
5. Handler xong (kể cả khi ném lỗi) thì gọi `onDone`, và emitter của lượt đó bị đóng.

Các quy tắc đi kèm:

- **Mỗi kiểu event chỉ một handler.** Gọi `on<E>` hai lần cho cùng `E` sẽ ném `StateError` (kiểm tra trong `assert`, tức debug mode).
- **Không `emit` sau khi handler đã xong.** Một `Future` không được `await` trong handler mà sau đó gọi `emit` sẽ gây `AssertionError` ("emit was called after an event handler completed normally"). Mọi việc async trong handler phải được `await`.
- **`emit.forEach` / `emit.onEach`** nghe một Stream bên ngoài (repository) suốt thời gian handler chạy, và tự huỷ subscription khi bloc đóng hoặc khi lượt bị huỷ. Phải `await` (hoặc `return`) chúng.
- **`emit.isDone`** cho biết lượt đã bị huỷ hoặc đã xong (dùng ở phần 5).
- Trong `Bloc`, `emit` công khai bị đánh dấu `@visibleForTesting`: code nghiệp vụ chỉ đổi state qua `Emitter` của handler.
- Bloc được phép tự `add` event cho chính nó; khi đó đặt tên event private (`_TimerTicked`) để bên ngoài không gửi được.

#### Ví dụ: đồng hồ đếm ngược bằng Bloc

**Bài toán:** đồng hồ có bốn thao tác (bắt đầu, tạm dừng, tiếp tục, đặt lại) và một nguồn tick mỗi giây. Dùng event giúp mỗi thay đổi state đều ghi được *vì sao* nó xảy ra, kể cả tick nội bộ.

**Luồng chạy:**

1. Người dùng bấm Play; UI `add(TimerStarted(duration: 60))`.
2. Handler `_onStarted` `emit(TimerRunInProgress(60))`.
3. Handler huỷ subscription cũ (nếu có), nghe `Ticker.tick(ticks: 60)`, một `Stream.periodic` phát 59, 58… mỗi giây.
4. Mỗi giá trị tick được bloc tự `add(_TimerTicked(duration))`, một event private.
5. Handler `_onTicked` `emit(TimerRunInProgress(d))` khi `d > 0`, và `emit(TimerRunComplete())` khi `d == 0`.
6. `TimerPaused` gọi `pause()` trên subscription và `emit(TimerRunPause(state.duration))`.
7. Khi bloc bị `close` (màn hình bị huỷ), `close()` được override để huỷ subscription tick.

```mermaid
sequenceDiagram
    participant UI as Actions
    participant Bloc as TimerBloc
    participant Ticker as Ticker
    UI->>Bloc: "(1) add(TimerStarted(60))"
    Bloc-->>UI: "(2) emit TimerRunInProgress(60)"
    Bloc->>Ticker: "(3) listen tick(ticks: 60)"
    loop mỗi giây
        Ticker-->>Bloc: "(4) giá trị d, add(_TimerTicked(d))"
        Bloc-->>UI: "(5) emit TimerRunInProgress(d) hoặc TimerRunComplete"
    end
    UI->>Bloc: "(6) add(TimerPaused())"
    Bloc-->>UI: "(6) emit TimerRunPause"
    Note over Bloc,Ticker: "(7) close() huỷ subscription tick"
```

```dart
// timer/bloc/timer_event.dart
sealed class TimerEvent {
  const TimerEvent();
}

final class TimerStarted extends TimerEvent {
  const TimerStarted({required this.duration});
  final int duration;
}

final class TimerPaused extends TimerEvent {
  const TimerPaused();
}

final class TimerResumed extends TimerEvent {
  const TimerResumed();
}

final class TimerReset extends TimerEvent {
  const TimerReset();
}

final class _TimerTicked extends TimerEvent {   // event private: chỉ bloc tự add
  const _TimerTicked({required this.duration});
  final int duration;
}
```

```dart
// timer/bloc/timer_bloc.dart
class TimerBloc extends Bloc<TimerEvent, TimerState> {
  TimerBloc({required Ticker ticker})
      : _ticker = ticker,
        super(const TimerInitial(_duration)) {
    on<TimerStarted>(_onStarted);
    on<TimerPaused>(_onPaused);
    on<TimerResumed>(_onResumed);
    on<TimerReset>(_onReset);
    on<_TimerTicked>(_onTicked);
  }

  final Ticker _ticker;
  static const int _duration = 60;
  StreamSubscription<int>? _tickerSubscription;

  @override
  Future<void> close() {
    _tickerSubscription?.cancel();                                 // (7)
    return super.close();
  }

  void _onStarted(TimerStarted event, Emitter<TimerState> emit) {
    emit(TimerRunInProgress(event.duration));                     // (2)
    _tickerSubscription?.cancel();
    _tickerSubscription = _ticker
        .tick(ticks: event.duration)                               // (3)
        .listen((d) => add(_TimerTicked(duration: d)));            // (4)
  }

  void _onPaused(TimerPaused event, Emitter<TimerState> emit) {
    if (state is TimerRunInProgress) {
      _tickerSubscription?.pause();                                // (6)
      emit(TimerRunPause(state.duration));
    }
  }

  void _onResumed(TimerResumed event, Emitter<TimerState> emit) {
    if (state is TimerRunPause) {
      _tickerSubscription?.resume();
      emit(TimerRunInProgress(state.duration));
    }
  }

  void _onReset(TimerReset event, Emitter<TimerState> emit) {
    _tickerSubscription?.cancel();
    emit(const TimerInitial(_duration));
  }

  void _onTicked(_TimerTicked event, Emitter<TimerState> emit) {
    emit(event.duration > 0
        ? TimerRunInProgress(event.duration)                       // (5)
        : const TimerRunComplete());
  }
}
```

Chuyển thể từ `felangel/bloc/examples/flutter_timer/lib/timer/bloc/timer_bloc.dart`, `timer_event.dart` và `lib/ticker.dart`. Bản gốc viết `TimerBloc({required this._ticker})`: private named parameter, có từ Dart 3.12 (sample khai báo SDK `^3.12.0`; xem [1.2.5](../../session_01/dart/classes_mixins_sealed.md) mục 1), người gọi vẫn viết `TimerBloc(ticker: ...)`. Ở đây, cũng như trong `PostBloc` và `GithubSearchBloc` bên dưới, dùng initializer list tương đương để đọc được cả với Dart cũ hơn. Bản gốc để `TimerReset` và `_TimerTicked` là `class` thường; ở đây thêm `final` cho đồng nhất.

**Kết quả:** bấm Play, số giảm dần mỗi giây; Pause thì dừng; Resume chạy tiếp từ số đang dừng; về 0 thì chỉ còn nút Replay. Bật `BlocObserver` (phần 8) sẽ thấy mỗi giây một `Transition` có `event: _TimerTicked`. Đây chính là khả năng truy vết (traceability) mà Cubit không có.

> [!NOTE]
> Handler ở đây đăng ký subscription thủ công thay vì dùng `emit.forEach`, vì cần `pause()`/`resume()` subscription. Tài liệu FAQ của bloc nêu đúng đánh đổi này: `emit.forEach` tự quản lý subscription nhưng không pause được và không đặt transformer riêng cho từng giá trị.

### 5. EventTransformer và bloc_concurrency

`EventTransformer<E>` là một hàm `Stream<E> Function(Stream<E> events, EventMapper<E> mapper)`. Nó nhận stream event của một handler và một `mapper` (biến mỗi event thành một Stream con chạy handler), rồi quyết định **ghép các Stream con đó thế nào**. Chọn transformer là chọn chiến lược xử lý khi event thứ hai tới trong lúc event thứ nhất chưa xong.

- **Mặc định** (`Bloc.transformer`): `events.map(mapper)` rồi flat-map, nghĩa là mọi event chạy **song song**. Đây là nguồn gốc của lỗi "response cũ đè response mới".
- **Theo từng handler**: mỗi `on<E>` có đường ống riêng. Handler A dùng `sequential` không ảnh hưởng hàng đợi của handler B dùng `restartable` (tài liệu bloc nhấn mạnh điều này từ bloc_concurrency 0.3.1).
- Đổi mặc định cho cả app: gán `Bloc.transformer = sequential();` trước khi tạo bloc. Cách này ít dùng; nên đặt transformer ở từng handler để đọc code là biết.

Package `bloc_concurrency` cung cấp bốn transformer, mỗi cái ứng với một toán tử Stream quen thuộc (đối chiếu source `packages/bloc_concurrency/lib/src/`):

| Transformer | Cài đặt | Khi event mới tới lúc đang xử lý | Bài toán hợp |
|---|---|---|---|
| `concurrent()` | `concurrentAsyncExpand` | Chạy song song | Các thao tác độc lập (đánh dấu nhiều todo) |
| `sequential()` | `asyncExpand` | Xếp hàng, chạy lần lượt theo thứ tự | Ghi dữ liệu phải đúng thứ tự; hàng đợi có thể phình ra nếu event dồn |
| `droppable()` | exhaustMap tự viết | Bỏ event mới cho tới khi lượt hiện tại xong; event bị bỏ không bao giờ gọi handler | Nút gửi form, tải thêm khi cuộn |
| `restartable()` | `switchMap` | Huỷ lượt đang chạy, chạy event mới | Tìm kiếm khi gõ, lọc theo tham số mới nhất |

"Huỷ" trong `restartable` có nghĩa cụ thể: emitter của lượt cũ bị cancel, nên mọi `emit` sau đó bị **bỏ qua** và các `emit.forEach`/`onEach` bị huỷ. Nhưng `Future` đang chờ (request HTTP, truy vấn DB) **vẫn chạy tới cùng**: Dart không huỷ được một `Future`. Doc comment của `restartable` khuyên kiểm tra `emit.isDone` sau mỗi khoảng `await` để tránh làm tiếp việc tốn kém.

Transformer tự viết là ghép các toán tử Stream (từ `package:stream_transform` hoặc `rxdart`, xem [4.2.4 RxDart and Reactive Streams](rxdart_reactive_streams.md)): ví dụ dưới ghép `throttle` với `droppable`, còn `debounce` + `switchMap` cho tìm kiếm khi gõ nằm ở [Ví dụ thực tế](#ví-dụ-thực-tế).

#### Ví dụ: danh sách bài viết tải thêm khi cuộn

**Bài toán:** danh sách tải 20 bài mỗi lần; khi cuộn gần cuối, `ScrollController` bắn sự kiện liên tục, hàng chục lần mỗi giây. Chỉ được có một request tải thêm tại một thời điểm, nếu không trang 2 sẽ bị tải nhiều lần.

**Luồng chạy:**

1. Listener của `ScrollController` `add(PostFetched())` mỗi khi gần chạm đáy.
2. `throttle(100ms)` chỉ cho đi tối đa một event mỗi 100 ms.
3. `droppable` kiểm tra: đang có lượt tải chạy thì bỏ event.
4. Không có lượt nào chạy thì gọi handler `_onFetched`: đã hết dữ liệu (`hasReachedMax`) thì dừng.
5. Ngược lại gọi API với `startIndex = state.posts.length`.
6. Kết quả rỗng thì `emit` `hasReachedMax: true`; có dữ liệu thì `emit` danh sách mới `[...state.posts, ...posts]`.

```mermaid
flowchart TD
    A["(1) add(PostFetched)"] --> B{"(2) qua throttle 100ms?"}
    B -- không --> X["bỏ event"]
    B -- có --> C{"(3) đang có lượt chạy?"}
    C -- có --> X
    C -- không --> D{"(4) hasReachedMax?"}
    D -- có --> Z["kết thúc lượt"]
    D -- không --> E["(5) gọi API startIndex"]
    E --> F["(6) emit state mới"]
```

```dart
// posts/bloc/post_bloc.dart
const throttleDuration = Duration(milliseconds: 100);

EventTransformer<E> throttleDroppable<E>(Duration duration) {
  return (events, mapper) =>
      droppable<E>().call(events.throttle(duration), mapper); // (2) rồi (3)
}

class PostBloc extends Bloc<PostEvent, PostState> {
  PostBloc({required http.Client httpClient})
      : _httpClient = httpClient,
        super(const PostState()) {
    on<PostFetched>(_onFetched, transformer: throttleDroppable(throttleDuration));
  }

  final http.Client _httpClient;

  Future<void> _onFetched(PostFetched event, Emitter<PostState> emit) async {
    if (state.hasReachedMax) return;                                       // (4)
    try {
      final posts = await _fetchPosts(startIndex: state.posts.length);     // (5)
      if (posts.isEmpty) return emit(state.copyWith(hasReachedMax: true)); // (6)
      emit(state.copyWith(
        status: PostStatus.success,
        posts: [...state.posts, ...posts],                                 // (6) list mới
      ));
    } catch (_) {
      emit(state.copyWith(status: PostStatus.failure));
    }
  }
}
```

Chuyển thể từ `felangel/bloc/examples/flutter_infinite_list/lib/posts/bloc/post_bloc.dart` (lược bỏ hàm `_fetchPosts` gọi `jsonplaceholder.typicode.com/posts?_start=&_limit=20` và parse JSON; constructor viết lại bằng initializer list); `(1)` nằm ở `lib/posts/view/posts_list.dart`, hàm `_onScroll`.

**Kết quả:** cuộn nhanh xuống đáy, tab Network của DevTools chỉ thấy một request cho mỗi trang, không có request trùng `_start`. Bỏ `transformer:` (dùng mặc định, xử lý song song) sẽ thấy nhiều request cùng `_start=20`, và danh sách bị lặp bài.

### 6. Đưa bloc vào cây widget: BlocProvider, MultiBlocProvider, RepositoryProvider

`flutter_bloc` không tự làm DI; nó dựa trên package `provider` ([4.2.1 Provider](provider.md)), và provider lại dựa trên `InheritedWidget` ([3.1.2 InheritedWidget](../../session_03/widgets/inherited_widget.md)). Mỗi widget dưới đây là một provider được đặt tên lại cho đúng vai trò:

- **`BlocProvider(create: ...)`**: tạo bloc khi lần đầu có widget con đọc nó (`lazy: true` mặc định), và **tự `close()`** khi `BlocProvider` bị gỡ khỏi cây. `lazy: false` để tạo ngay. `flutter_login` dùng cách này cho `AuthenticationBloc` vì nó phải bắt đầu nghe trạng thái đăng nhập từ lúc app mở.
- **`BlocProvider.value(value: bloc)`**: chỉ chia sẻ một bloc *đã có*, **không close** nó. Dùng khi đưa bloc sẵn có sang một route mới (`Navigator.push`) hoặc vào test.
- **`MultiBlocProvider`** / **`MultiRepositoryProvider`**: gộp nhiều provider để tránh lồng nhau sâu, kết quả tương đương.
- **`RepositoryProvider`**: một `Provider<T>` bình thường cho object không phải bloc (repository, client). Từ flutter_bloc 9.1.0, nó có tham số `dispose` để giải phóng tài nguyên.
- Đọc bloc: `context.read<B>()` (không đăng ký rebuild, dùng trong callback), `context.watch<B>()` (rebuild mỗi khi bloc phát state), `context.select((B b) => b.state.x)` (chỉ rebuild khi `x` đổi). Ba extension này được `flutter_bloc` export lại từ `provider`; `BlocProvider.of<B>(context)` tương đương `read`.

Quy tắc đặt tầng: provider phải nằm **phía trên** mọi widget đọc nó, và **thấp nhất có thể**. Bloc của một màn hình đặt ở widget gốc của màn hình đó (`CounterPage`); bloc dùng toàn app (đăng nhập, theme) đặt trên `MaterialApp`.

#### Ví dụ: repository và bloc ở gốc app

**Bài toán:** app thời tiết có một `WeatherRepository` giữ HTTP client (phải đóng khi app thoát) và một `WeatherCubit` dùng repository đó; màu theme của cả app đổi theo thời tiết, nên cubit phải nằm trên `MaterialApp`.

```dart
// app.dart
class WeatherApp extends StatelessWidget {
  const WeatherApp({super.key});

  @override
  Widget build(BuildContext context) {
    return RepositoryProvider(
      create: (_) => WeatherRepository(),
      dispose: (repository) => repository.dispose(),     // flutter_bloc ≥ 9.1.0
      child: BlocProvider(
        create: (context) => WeatherCubit(context.read<WeatherRepository>()),
        child: const WeatherAppView(),
      ),
    );
  }
}

class WeatherAppView extends StatelessWidget {
  const WeatherAppView({super.key});

  @override
  Widget build(BuildContext context) {
    // Chỉ rebuild MaterialApp khi màu suy ra từ thời tiết đổi, không phải mỗi lần state đổi.
    final seedColor = context.select((WeatherCubit cubit) => cubit.state.weather.toColor);
    return MaterialApp(
      theme: ThemeData(colorScheme: ColorScheme.fromSeed(seedColor: seedColor)),
      home: const WeatherPage(),
    );
  }
}
```

Chuyển thể từ `felangel/bloc/examples/flutter_weather/lib/app.dart` (bỏ `appBarTheme` và Google Fonts). Đây là code khai báo, không có luồng nên không vẽ sơ đồ.

**Kết quả:** tra một thành phố đang mưa, toàn app đổi sang tông chàm; đổi °C/°F (chỉ đổi `temperatureUnits`) thì `MaterialApp` không build lại vì `toColor` không đổi.

### 7. Widget phản ứng với state: BlocBuilder, BlocSelector, BlocListener, BlocConsumer

Bốn widget này trả lời hai câu hỏi khác nhau: **vẽ gì** (builder) và **làm gì một lần** (listener).

| Widget | Việc | Điều kiện lọc | Chạy với state ban đầu? |
|---|---|---|---|
| `BlocBuilder<B, S>` | Vẽ lại phần UI theo state | `buildWhen(previous, current)` | Có (vẽ lần đầu bằng `bloc.state`) |
| `BlocSelector<B, S, T>` | Vẽ lại theo **một phần** state | `selector(state)`, chỉ rebuild khi giá trị chọn ra `!=` giá trị cũ | Có |
| `BlocListener<B, S>` | Side effect: điều hướng, SnackBar, dialog, analytics | `listenWhen(previous, current)` | **Không**, chỉ gọi khi có state mới qua stream |
| `BlocConsumer<B, S>` | Gộp builder và listener cho cùng một bloc | `buildWhen` và `listenWhen` | Builder có, listener không |

Những điểm hay bị hiểu sai:

- `builder` có thể bị framework gọi nhiều lần (ví dụ parent rebuild), nên nó phải là **hàm thuần**: chỉ trả về widget. Side effect đặt trong `BlocListener`.
- `previous` trong `buildWhen` là **state phát ra gần nhất**, không phải state đã được build gần nhất. Lý do: bên trong, `_previousState` được cập nhật sau *mọi* state, dù điều kiện trả `false` (xem Deep Dive).
- Không truyền `bloc:` thì widget tự tìm bloc bằng `context.read<B>()` và tự đổi sang bloc mới nếu provider phía trên thay instance.
- `MultiBlocListener` gộp nhiều listener. Từ flutter_bloc 9.1.2, `BlocListener` không bắt buộc có `child` (dùng được trong `MultiBlocListener`).

#### Ví dụ: nút điều khiển đồng hồ và báo lỗi đăng nhập

**Bài toán:** (a) hàng nút của đồng hồ đếm ngược chỉ đổi khi *loại* trạng thái đổi, còn số giây đổi mỗi giây; (b) form đăng nhập phải hiện SnackBar đúng một lần khi đăng nhập thất bại.

**Luồng chạy:**

1. Bloc phát state mới qua stream.
2. `BlocBuilder` của hàng nút gọi `buildWhen(prev, state)`: chỉ `true` khi `runtimeType` khác nhau, ví dụ `TimerRunInProgress` → `TimerRunPause`.
3. `true` thì `setState` và vẽ bộ nút mới; `false` thì giữ nguyên widget cũ.
4. `TimerText` dùng `context.select` trên `duration`, nên nó rebuild mỗi giây mà không kéo theo hàng nút.
5. Ở form đăng nhập, `BlocListener` nhận state mới; nếu `status.isFailure` thì hiện SnackBar, và không vẽ gì thêm.

```mermaid
flowchart TD
    A["(1) state mới trên stream"] --> B{"(2) buildWhen: runtimeType khác?"}
    B -- có --> C["(3) setState, vẽ bộ nút mới"]
    B -- không --> D["(3) giữ nút cũ"]
    A --> E["(4) select duration đổi, TimerText rebuild"]
    A --> F{"(5) BlocListener: status.isFailure?"}
    F -- có --> G["hiện SnackBar một lần"]
    F -- không --> H["không làm gì"]
```

```dart
// timer/view/timer_page.dart
class TimerText extends StatelessWidget {
  const TimerText({super.key});

  @override
  Widget build(BuildContext context) {
    final duration = context.select((TimerBloc bloc) => bloc.state.duration); // (4)
    final minutes = (duration ~/ 60).toString().padLeft(2, '0');
    final seconds = (duration % 60).toString().padLeft(2, '0');
    return Text('$minutes:$seconds');
  }
}

class Actions extends StatelessWidget {
  const Actions({super.key});

  @override
  Widget build(BuildContext context) {
    return BlocBuilder<TimerBloc, TimerState>(
      buildWhen: (prev, state) => prev.runtimeType != state.runtimeType,      // (2)
      builder: (context, state) {                                             // (3)
        final bloc = context.read<TimerBloc>();
        return Row(
          children: switch (state) {
            TimerInitial() => [
              FloatingActionButton(
                onPressed: () => bloc.add(TimerStarted(duration: state.duration)),
                child: const Icon(Icons.play_arrow),
              ),
            ],
            TimerRunInProgress() => [
              FloatingActionButton(
                onPressed: () => bloc.add(const TimerPaused()),
                child: const Icon(Icons.pause),
              ),
              FloatingActionButton(
                onPressed: () => bloc.add(const TimerReset()),
                child: const Icon(Icons.replay),
              ),
            ],
            TimerRunPause() => [
              FloatingActionButton(
                onPressed: () => bloc.add(const TimerResumed()),
                child: const Icon(Icons.play_arrow),
              ),
              FloatingActionButton(
                onPressed: () => bloc.add(const TimerReset()),
                child: const Icon(Icons.replay),
              ),
            ],
            TimerRunComplete() => [
              FloatingActionButton(
                onPressed: () => bloc.add(const TimerReset()),
                child: const Icon(Icons.replay),
              ),
            ],
          },
        );
      },
    );
  }
}
```

```dart
// login/view/login_form.dart
BlocListener<LoginBloc, LoginState>(
  listener: (context, state) {
    if (state.status.isFailure) {                                             // (5)
      ScaffoldMessenger.of(context)
        ..hideCurrentSnackBar()
        ..showSnackBar(const SnackBar(content: Text('Authentication Failure')));
    }
  },
  child: const _LoginFields(),
)
```

Chuyển thể từ `felangel/bloc/examples/flutter_timer/lib/timer/view/timer_page.dart` (bỏ nền gradient, tính phút bằng `~/`) và `felangel/bloc/examples/flutter_login/lib/login/view/login_form.dart` (`_LoginFields` là tên thêm vào để thay cột ba ô nhập của bản gốc).

**Kết quả:** trong DevTools, bật theo dõi số lần rebuild của widget ([2.2.2 DevTools and Debugging](../../session_02/tooling/devtools_debugging.md)): `TimerText` rebuild mỗi giây, `Actions` chỉ rebuild khi bấm Play/Pause/Reset hoặc khi về 0. Nhập sai mật khẩu, SnackBar hiện một lần; xoay màn hình hay parent rebuild cũng không làm nó hiện lại.

### 8. BlocObserver: quan sát mọi bloc trong app

`BlocObserver` là điểm móc toàn cục cho mọi Cubit và Bloc. Các hook (theo `packages/bloc/lib/src/bloc_observer.dart`):

| Hook | Cubit | Bloc | Gọi khi |
|---|---|---|---|
| `onCreate` | có | có | Constructor của `BlocBase` chạy |
| `onEvent` | không | có | `add(event)` |
| `onTransition` | không | có | Handler gọi `emit`, kèm event gây ra thay đổi |
| `onChange` | có | có | State thật sự đổi (sau `onTransition` với Bloc) |
| `onError` | có | có | Lỗi khi `emit`/`add`, handler ném lỗi, hoặc gọi `addError` |
| `onDone` | không | có | Handler của một event kết thúc (thêm ở bloc 9.1.0) |
| `onClose` | có | có | `close()` |

Thứ tự với một event của Bloc: `onEvent` → (handler chạy) → `onTransition` → `onChange` → … → `onDone`.

Hai chi tiết đến từ source:

- `BlocBase` đọc `Bloc.observer` **một lần lúc khởi tạo** (`final _blocObserver = Bloc.observer;`). Gán observer sau khi bloc đã được tạo thì bloc đó không bao giờ báo về observer mới. Vì vậy gán observer ở đầu `main()`, trước `runApp`.
- Muốn nhiều observer (log và Crashlytics chẳng hạn) thì dùng `MultiBlocObserver(observers: [...])` (từ bloc 9.2.0).
- Một bloc cũng override được `onChange`/`onTransition`/`onError` của chính nó, nhớ gọi `super` (các hook có `@mustCallSuper`).

```dart
// counter_observer.dart và main.dart
class CounterObserver extends BlocObserver {
  const CounterObserver();

  @override
  void onChange(BlocBase<dynamic> bloc, Change<dynamic> change) {
    super.onChange(bloc, change);
    final blocType = bloc.runtimeType;
    debugPrint('$blocType $change');
  }
}

void main() {
  Bloc.observer = const CounterObserver();   // trước khi bất kỳ bloc nào được tạo
  runApp(const CounterApp());
}
```

Chuyển thể từ `felangel/bloc/examples/flutter_counter/lib/counter_observer.dart` và `lib/main.dart` (bản gốc dùng `print`).

Bấm cộng một lần, log ghi `CounterCubit Change { currentState: 0, nextState: 1 }`. Với Bloc, override `onTransition` thì log có thêm `event: ...`: đó là câu trả lời cho "vì sao state đổi" ở phần Vấn đề.

### 9. Test bằng bloc_test và lưu state bằng hydrated_bloc

Vì Cubit/Bloc là Dart thuần, không phụ thuộc `BuildContext`, nên test logic là unit test bình thường. `bloc_test` thêm hàm `blocTest` để mô tả một kịch bản theo các bước:

1. `setUp` (tuỳ chọn): chuẩn bị mock.
2. `build`: tạo bloc cần test.
3. `seed` (tuỳ chọn): đặt state xuất phát.
4. `act`: gọi method hoặc `add` event.
5. `wait` (tuỳ chọn): chờ thêm, dùng cho debounce và throttle.
6. `expect`: danh sách state **phát ra sau** `act`, không gồm state ban đầu, so khớp đúng thứ tự và không được thừa state.
7. `verify` / `errors` (tuỳ chọn): kiểm tra mock đã được gọi, kiểm tra lỗi.

`blocTest` tự `close` bloc sau mỗi test. Với widget test, `MockBloc`/`MockCubit` và `whenListen` (cũng trong `bloc_test`) cho phép giả lập một chuỗi state mà không cần bloc thật ([11.1.2 Widget Testing and Golden Tests](../../session_11/testing/widget_golden_testing.md)).

```dart
// test/counter/cubit/counter_cubit_test.dart
blocTest<CounterCubit, int>(
  'emits [42] when state is 41',
  build: CounterCubit.new,                 // (2)
  seed: () => 41,                          // (3)
  act: (cubit) => cubit.increment(),       // (4)
  expect: () => const <int>[42],           // (6)
);
```

```dart
// test/todos_overview/bloc/todos_overview_bloc_test.dart
class MockTodosRepository extends Mock implements TodosRepository {}

blocTest<TodosOverviewBloc, TodosOverviewState>(
  'emits failure status when repository getTodos stream emits error',
  setUp: () {                                                                  // (1)
    when(() => todosRepository.getTodos())
        .thenAnswer((_) => Stream.error(Exception('oops')));
  },
  build: () => TodosOverviewBloc(todosRepository: todosRepository),            // (2)
  act: (bloc) => bloc.add(const TodosOverviewSubscriptionRequested()),         // (4)
  expect: () => const [                                                        // (6)
    TodosOverviewState(status: TodosOverviewStatus.loading),
    TodosOverviewState(status: TodosOverviewStatus.failure),
  ],
);
```

Trích từ `felangel/bloc/examples/flutter_counter/test/counter/cubit/counter_cubit_test.dart` và `felangel/bloc/examples/flutter_todos/test/todos_overview/bloc/todos_overview_bloc_test.dart` (bản gốc khởi tạo `todosRepository` trong `setUp` của `group`). Mock dùng package `mocktail`; kỹ thuật mock học ở [11.1.1 Unit Testing and Mocking](../../session_11/testing/unit_testing_mocking.md).

`expect` so sánh bằng `==`, nên test chỉ chạy đúng khi state so sánh theo giá trị (phần 3). Đây cũng là cách phát hiện sớm việc thiếu field trong `props`.

`hydrated_bloc` (11.0.0) cung cấp `HydratedCubit`/`HydratedBloc`: bạn viết `toJson`/`fromJson`, thư viện tự lưu state mỗi lần đổi và khôi phục khi mở lại app (`flutter_weather` dùng nó để nhớ thành phố gần nhất). Lưu trữ cục bộ học ở [Session 06: Storage & Persistence](../../session_06/index.md).

## Deep Dive: bên trong Bloc.on, Emitter và BlocBuilder

Phần này đọc source để giải thích ba hành vi ở trên: "huỷ" của `restartable`, `close` chờ handler, và ngữ nghĩa của `buildWhen`.

**`on<E>` dựng một đường ống Stream.** Rút gọn từ `packages/bloc/lib/src/bloc.dart`:

```dart
final subscription = (transformer ?? _eventTransformer)(
  _eventController.stream.where((event) => event is E).cast<E>(), // lọc theo kiểu
  (dynamic event) {                                                // mapper
    final emitter = _Emitter(onEmit);
    final controller = StreamController<E>.broadcast(
      sync: true,
      onCancel: emitter.cancel,          // transformer huỷ Stream con = huỷ emitter
    );
    handleEvent();                       // chạy handler(event, emitter), xong thì đóng controller
    return controller.stream;
  },
).listen(null);
```

Mỗi event sinh ra một Stream con. Stream con này không chở dữ liệu nào; nó chỉ là "tay cầm" để transformer biết lượt xử lý còn sống hay đã xong, và để transformer huỷ được lượt đó. `switchMap` (restartable) huỷ subscription Stream con cũ, dẫn tới `onCancel`, dẫn tới `emitter.cancel()`, và từ đó `_isCanceled = true` khiến mọi `emit` sau đều bị bỏ qua. Hàm handler vẫn đang `await` thì vẫn chạy tiếp; chỉ là mọi `emit` của nó không còn tác dụng. `droppable` thì không bao giờ gọi `mapper` cho event tới khi Stream con hiện tại chưa `onDone`, nên handler không hề chạy.

`onEmit` (trong mapper, lược ở trên) chính là bước 4 của phần 4: bỏ qua nếu bloc đã đóng hoặc state bằng nhau, nếu không thì `onTransition` rồi `BlocBase.emit`.

**`close()` chờ handler dọn dẹp.** Thứ tự là: đóng `_eventController` (từ đó `add` ném lỗi), cancel mọi emitter đang sống, chờ `future` của chúng hoàn tất, cancel mọi subscription của các đường ống, rồi `BlocBase.close()` đóng stream state. Từ bloc 9.2.1, `isClosed` trả `true` ngay khi event controller đã đóng.

**`BlocBuilder` là `BlocListener` gọi `setState`.** Trong `packages/flutter_bloc/lib/src/bloc_builder.dart`, `_BlocBuilderBaseState.build` trả về:

```dart
BlocListener<B, S>(
  bloc: _bloc,
  listenWhen: widget.buildWhen,                        // buildWhen chính là listenWhen
  listener: (context, state) => setState(() => _state = state),
  child: widget.build(context, _state),
)
```

`_state` được khởi tạo bằng `_bloc.state` trong `initState`, vì stream không phát lại state hiện tại. Trong `bloc_listener.dart`, subscription làm như sau:

```dart
_subscription = _bloc.stream.listen((state) {
  if (!mounted) return;
  if (widget.listenWhen?.call(_previousState, state) ?? true) {
    widget.listener(context, state);
  }
  _previousState = state;                              // cập nhật kể cả khi điều kiện false
});
```

Dòng cuối giải thích vì sao `previous` là state *phát ra* gần nhất. Còn `BlocSelector` cũng là `BlocListener` không có `listenWhen`, chỉ `setState` khi `selector(state) != _state`.

**`BlocProvider` báo cho `context.watch`.** `BlocProvider` dựng `InheritedProvider` với `startListening` nghe `bloc.stream` và gọi `markNeedsNotifyDependents()` cho mỗi state. Vì thế `context.watch<B>()` rebuild với **mọi** state, còn `context.select` chỉ rebuild khi giá trị chọn ra đổi (cơ chế `select` học ở [4.2.1 Provider](provider.md)).

## Ví dụ thực tế

### Ví dụ: tìm repository GitHub khi gõ, có debounce

**Bài toán:** ô tìm kiếm gọi GitHub Search API theo từ khoá. Phải chờ người dùng ngừng gõ 300 ms mới gọi, chỉ hiện kết quả của từ khoá mới nhất, và báo lỗi bằng SnackBar (ví dụ khi bị giới hạn tốc độ). Bài toán này gom đủ các phần của bài: event, transformer, handler async, sealed state, builder và listener.

**Luồng chạy:**

1. Người dùng gõ; `TextField.onChanged` gọi `bloc.add(TextChanged(text: ...))`.
2. `add` gọi `onEvent` (observer ghi log) và đưa event vào stream event.
3. Transformer `debounce(300ms)` giữ event lại; một event mới tới trong 300 ms sẽ thay thế event đang chờ.
4. Hết 300 ms yên lặng, `switchMap` gọi mapper để chạy handler `_onTextChanged`. Nếu lượt cũ còn chạy thì emitter của nó bị cancel.
5. Từ khoá rỗng thì `emit(SearchStateEmpty())` và kết thúc. Ngược lại `emit(SearchStateLoading())`, kéo theo `onTransition`, `onChange`, rồi stream state.
6. Phần builder của `BlocConsumer` nhận `SearchStateLoading` và vẽ vòng xoay.
7. Handler `await _githubRepository.search(term)`; repository trả từ cache nếu có, nếu không thì gọi HTTP.
8. Có kết quả thì `emit(SearchStateSuccess(items))`; lỗi thì `emit(SearchStateError(message))`. Nếu lượt này đã bị huỷ ở bước 4 thì `emit` bị bỏ qua.
9. Builder `switch` trên state và vẽ danh sách, "No Results" hoặc dòng lỗi.
10. Phần listener của `BlocConsumer`, với `listenWhen` chỉ đúng khi state mới là `SearchStateError`, hiện SnackBar một lần.
11. Handler kết thúc; bloc gọi `onDone`.

```mermaid
sequenceDiagram
    participant UI as SearchBar
    participant Bloc as GithubSearchBloc
    participant T as "debounce + switchMap"
    participant H as "_onTextChanged"
    participant Repo as GithubRepository
    participant B as "BlocConsumer builder"
    participant L as "BlocConsumer listener"
    UI->>Bloc: "(1) add(TextChanged)"
    Bloc->>Bloc: "(2) onEvent, đưa vào stream event"
    Bloc->>T: "(3) chờ 300ms không có event mới"
    T->>H: "(4) chạy handler, huỷ emitter lượt cũ"
    H-->>B: "(5) emit SearchStateLoading"
    B->>B: "(6) vẽ vòng xoay"
    H->>Repo: "(7) await search(term)"
    Repo-->>H: "SearchResult hoặc lỗi"
    H-->>B: "(8) emit Success hoặc Error"
    B->>B: "(9) switch state, vẽ kết quả"
    H-->>L: "(10) listenWhen Error, hiện SnackBar"
    H->>Bloc: "(11) onDone"
```
<!-- archify: s04-flutter-bloc-event-state | BLoC: từ event tới state và rebuild -->

```dart
// common_github_search/lib/src/github_search_bloc/github_search_event.dart và _state.dart
sealed class GithubSearchEvent extends Equatable {
  const GithubSearchEvent();
}

final class TextChanged extends GithubSearchEvent {
  const TextChanged({required this.text});
  final String text;

  @override
  List<Object> get props => [text];
}

sealed class GithubSearchState extends Equatable {
  const GithubSearchState();

  @override
  List<Object> get props => [];
}

final class SearchStateEmpty extends GithubSearchState {}

final class SearchStateLoading extends GithubSearchState {}

final class SearchStateSuccess extends GithubSearchState {
  const SearchStateSuccess(this.items);
  final List<SearchResultItem> items;

  @override
  List<Object> get props => [items];
}

final class SearchStateError extends GithubSearchState {
  const SearchStateError(this.error);
  final String error;

  @override
  List<Object> get props => [error];
}
```

```dart
// common_github_search/lib/src/github_search_bloc/github_search_bloc.dart
import 'package:bloc/bloc.dart';
import 'package:stream_transform/stream_transform.dart';

const _duration = Duration(milliseconds: 300);

EventTransformer<Event> debounce<Event>(Duration duration) {
  return (events, mapper) => events.debounce(duration).switchMap(mapper); // (3) (4)
}

class GithubSearchBloc extends Bloc<GithubSearchEvent, GithubSearchState> {
  GithubSearchBloc({required GithubRepository githubRepository})
      : _githubRepository = githubRepository,
        super(SearchStateEmpty()) {
    on<TextChanged>(_onTextChanged, transformer: debounce(_duration));
  }

  final GithubRepository _githubRepository;

  Future<void> _onTextChanged(
    TextChanged event,
    Emitter<GithubSearchState> emit,
  ) async {
    final searchTerm = event.text;
    if (searchTerm.isEmpty) return emit(SearchStateEmpty());   // (5)

    emit(SearchStateLoading());                                // (5)

    try {
      final results = await _githubRepository.search(searchTerm); // (7)
      emit(SearchStateSuccess(results.items));                 // (8) bị bỏ qua nếu lượt đã huỷ
    } catch (error) {
      emit(error is SearchResultError
          ? SearchStateError(error.message)
          : const SearchStateError('something went wrong'));   // (8)
    }
  }                                                            // (11) onDone sau khi return
}
```

```dart
// flutter_github_search/lib/search_form.dart
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:material_ui/material_ui.dart';

class _SearchBarState extends State<_SearchBar> {
  final _textController = TextEditingController();
  late final GithubSearchBloc _githubSearchBloc;

  @override
  void initState() {
    super.initState();
    _githubSearchBloc = context.read<GithubSearchBloc>(); // read: không đăng ký rebuild
  }

  @override
  void dispose() {
    _textController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return TextField(
      controller: _textController,
      onChanged: (text) => _githubSearchBloc.add(TextChanged(text: text)), // (1), add gọi onEvent (2)
      decoration: const InputDecoration(hintText: 'Enter a search term'),
    );
  }
}

class _SearchBody extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return BlocConsumer<GithubSearchBloc, GithubSearchState>(
      listenWhen: (previous, current) => current is SearchStateError,      // (10)
      listener: (context, state) {
        if (state is SearchStateError) {
          ScaffoldMessenger.of(context)
              .showSnackBar(SnackBar(content: Text(state.error)));
        }
      },
      builder: (context, state) {                                         // (6) (9)
        return switch (state) {
          SearchStateEmpty() => const Text('Please enter a term to begin'),
          SearchStateLoading() => const CircularProgressIndicator.adaptive(),
          SearchStateError() => Text(state.error),
          SearchStateSuccess() => state.items.isEmpty
              ? const Text('No Results')
              : Expanded(child: _SearchResults(items: state.items)),
        };
      },
    );
  }
}
```

Chuyển thể từ `felangel/bloc/examples/github_search/common_github_search/lib/src/github_search_bloc/` (`github_search_bloc.dart`, `github_search_event.dart`, `github_search_state.dart`) và `felangel/bloc/examples/github_search/flutter_github_search/lib/search_form.dart`; bản gốc viết constructor bằng `required this._githubRepository` và import `package:flutter/material.dart`. Phần thêm vào: bản gốc dùng `BlocBuilder` thuần; ở đây đổi thành `BlocConsumer` với `listenWhen` và SnackBar để minh hoạ bước (10). Bản gốc còn có nút xoá ô nhập và mở trang repo bằng `url_launcher`; ở đây lược bỏ. Bloc nằm trong package `common_github_search` thuần Dart, được dùng chung cho bản Flutter và bản AngularDart của sample: đúng tinh thần "logic không phụ thuộc UI" của pattern BLoC.

**Kết quả:** gõ nhanh "flutter" (mỗi phím cách nhau chưa tới 300 ms), log observer có 7 `onEvent` nhưng chỉ 1 request HTTP và 2 `onTransition` (Loading, Success). Gõ "flu", dừng nửa giây, rồi gõ tiếp "tter": nếu request "flu" chưa về khi lượt "flutter" bắt đầu, nó vẫn chạy xong nhưng `emit(SearchStateSuccess)` của nó bị bỏ qua vì emitter đã bị huỷ, nên kết quả cũ không bao giờ đè kết quả mới. (Nếu "flu" về trước, màn hình hiện nó thoáng qua rồi chuyển sang Loading của "flutter".) Test bằng `blocTest` với `wait: const Duration(milliseconds: 300)` để vượt qua debounce.

### Ví dụ: điều hướng theo trạng thái đăng nhập ở gốc app

`flutter_login` đặt `AuthenticationBloc` (`lazy: false`) trên `MaterialApp`. Handler của event `AuthenticationSubscriptionRequested` `return emit.onEach(_authenticationRepository.status, ...)` để nghe stream trạng thái đăng nhập suốt vòng đời bloc. Một `BlocListener` đặt trong `MaterialApp.builder` gọi `pushAndRemoveUntil` sang `HomePage` hoặc `LoginPage` khi `status` đổi. Điều hướng là side effect, nên nó nằm trong listener, không nằm trong builder. Nguồn: `felangel/bloc/examples/flutter_login/lib/app.dart` và `lib/authentication/bloc/authentication_bloc.dart`.

### Ví dụ: nhiều bloc cùng nghe một repository

Trong `flutter_todos`, `TodosOverviewBloc` và `StatsBloc` không biết đến nhau. Cả hai cùng `await emit.forEach(_todosRepository.getTodos(), ...)` trên cùng một stream của repository, nên đánh dấu xong một todo ở màn hình danh sách thì màn hình thống kê tự cập nhật. Đây là cách "nối bloc qua tầng domain" mà tài liệu Architecture của bloc khuyên dùng thay cho việc bloc này nghe trực tiếp bloc kia. Nguồn: `felangel/bloc/examples/flutter_todos/lib/todos_overview/bloc/todos_overview_bloc.dart` và `lib/stats/bloc/stats_bloc.dart`.

## So sánh với các cách tiếp cận khác

| Tiêu chí | Cubit | Bloc | ViewModel `ChangeNotifier` ([4.1.1](changenotifier_valuenotifier.md)) | Riverpod `Notifier` ([4.2.2](riverpod.md)) | Android ViewModel + StateFlow / MVI |
|---|---|---|---|---|---|
| Đầu vào | Method | Event (`add`) | Method / `Command` | Method | Hàm (MVVM) / Intent (MVI) |
| Đầu ra | `Stream<State>` + `state` | như Cubit | `notifyListeners()`, UI tự đọc field | `state`, đồ thị provider | `StateFlow` (phát lại giá trị hiện tại) |
| Bỏ qua state bằng nhau | Có (`==`) | Có (`==`) | Không, tự quyết khi gọi notify | Có, theo `updateShouldNotify` (xem 4.2.2) | Có (`StateFlow` so `equals`) |
| Kiểm soát event dồn dập | Không | `EventTransformer` theo handler | Tự viết | Tự viết | `debounce`/`flatMapLatest` của Flow |
| Truy vết nguyên nhân | `onChange` | `onTransition` có event | Không | `ProviderObserver` | Tự log Intent |
| DI | `BlocProvider`/`RepositoryProvider` (provider) | như Cubit | `provider` | Có sẵn | Hilt |
| Boilerplate | Thấp | Cao (event + state + handler) | Thấp | Thấp với codegen | Trung bình |

Bảng chọn giải pháp cho cả Session nằm ở [Session 04 overview](../index.md). Bloc cũng khác "BLoC pattern 2018" dùng `Sink`/`Stream` và rxdart: chi tiết ở [4.2.4 RxDart and Reactive Streams](rxdart_reactive_streams.md).

## Khi nào nên và không nên dùng

**Nên dùng Cubit khi:**

- Màn hình có vài thao tác rõ ràng, mỗi thao tác là một method, và không cần kiểm soát việc gọi chồng (bộ đếm, cài đặt, tra cứu một lần).
- Muốn state bất biến, test bằng chuỗi state, mà không muốn viết class event.

**Nên dùng Bloc khi:**

- Cần biết **event nào** gây ra mỗi thay đổi (đăng nhập, quyền truy cập, luồng nhiều bước), để log và debug.
- Có event đến dồn dập cần debounce, throttle, bỏ bớt hoặc huỷ lượt cũ (tìm kiếm, cuộn tải thêm, nút gửi).
- State đổi theo nguồn thời gian thực (stream từ repository, socket, tick) và muốn gom mọi nguồn về một kênh event.
- Team lớn cần một khuôn bắt buộc giống nhau giữa các feature: event, state, handler, test.

Một bloc có thể bắt đầu là Cubit và nâng lên Bloc khi cần transformer; UI gần như không đổi, chỉ thay lời gọi method bằng `add(event)`.

**Không nên dùng khi:**

- State chỉ thuộc một widget (ô đang mở rộng, tab đang chọn): dùng `setState` hoặc `ValueNotifier` (xem phân biệt ephemeral state và app state ở [Session 04 overview](../index.md)).
- Team đã thống nhất `ChangeNotifier` + provider theo hướng dẫn kiến trúc của Flutter, hoặc dùng Riverpod. Trộn nhiều thư viện state trong cùng một codebase làm tăng chi phí đọc code.
- Chỉ để bọc một `Future` đơn lẻ không có trạng thái trung gian nào đáng quản lý.

## Sai lầm thường gặp

**1. Sửa state tại chỗ rồi emit lại, UI không đổi.**

```dart
// Sai: cùng instance List, state == state nên emit bị bỏ qua.
state.posts.add(newPost);
emit(state.copyWith(posts: state.posts));

// Đúng: tạo List mới.
emit(state.copyWith(posts: [...state.posts, newPost]));
```

Biến thể của lỗi này: quên một field trong `props` của `Equatable`. Field đó đổi nhưng hai state vẫn "bằng nhau", nên emit cũng bị bỏ qua. FAQ "State Not Updating" của bloclibrary.dev nêu đúng hai nguyên nhân này.

**2. Không `await` việc async trong handler.**

```dart
// Sai: handler return ngay, emit sau đó gây AssertionError.
on<TodosSaved>((event, emit) {
  _repository.save(event.todos).then((_) => emit(const TodosState.saved()));
});

// Đúng
on<TodosSaved>((event, emit) async {
  await _repository.save(event.todos);
  emit(const TodosState.saved());
});
```

Tương tự, `emit.forEach(...)` không `await`/`return` sẽ gây assertion "An event handler completed but left pending subscriptions behind".

**3. Dùng nhầm `create` và `.value`.** `BlocProvider.value(value: MyBloc())` tạo bloc mới mà không ai close nó (leak subscription). `BlocProvider(create: (_) => existingBloc)` trên route mới thì khi route pop, bloc dùng chung bị close, và màn hình cũ ném `StateError: Cannot add new events after calling close`. Quy tắc: **tự tạo thì `create`, dùng lại thì `.value`**.

**4. Side effect trong `builder`.** `Navigator.push`/`showSnackBar` trong `builder` chạy lại mỗi lần rebuild; đặt trong `BlocListener` hoặc `BlocConsumer.listener` (phần 7).

**5. `context.watch` trong callback, `context.read` trong `build`.** `read` trong `build` không đăng ký rebuild, nên UI đứng yên dù state đổi. `watch` trong `onPressed` thì provider báo lỗi vì gọi ngoài `build`. Lỗi `ProviderNotFoundException` / "BlocProvider.of() called with a context that does not contain a ..." nghĩa là `context` nằm *phía trên* `BlocProvider`; tách widget con hoặc dùng `Builder`.

**6. Bloc nghe trực tiếp bloc khác.** Truyền `FirstBloc` vào `SecondBloc` rồi `firstBloc.stream.listen(...)` tạo phụ thuộc chặt giữa hai thành phần cùng tầng. Tài liệu Architecture khuyên dùng `BlocListener` ở tầng presentation để chuyển state bloc này thành event bloc kia, hoặc cho cả hai cùng nghe một stream của repository (như `flutter_todos` ở Ví dụ thực tế).

**7. Tin rằng `restartable` huỷ được request.** Lượt cũ chỉ bị bỏ `emit` (phần 5). Thêm `if (emit.isDone) return;` sau mỗi `await` trước việc tốn kém tiếp theo; cần huỷ thật thì dùng client hỗ trợ huỷ ([5.1.1 REST APIs with http and Dio](../../session_05/networking/http_rest_dio.md)).

**8. Gán `Bloc.observer` muộn.** Bloc tạo trước đó không bao giờ báo về observer mới (phần 8). Gán ở dòng đầu `main()`; `Bloc.transformer` cũng được đọc lúc khởi tạo bloc nên có cùng quy tắc.

**9. Hiểu sai `previous` của `buildWhen`.** `prev` là state phát ra ngay trước, không phải lần build trước (Deep Dive). Cần so với giá trị đã vẽ thì dùng `BlocSelector` hoặc `context.select`.

## Lịch sử phát triển

- **01/2018, DartConf: pattern BLoC.** Cong Hui, Paolo Soares và Wenfan Huang (Google) giới thiệu BLoC trong bài "Flutter / AngularDart – Code sharing, better together". Mục tiêu là đưa logic nghiệp vụ ra Dart thuần, nhận đầu vào qua `Sink` và trả đầu ra qua `Stream`, để dùng chung giữa Flutter và AngularDart. Cách hiện thực ban đầu dựa vào rxdart, được học ở [4.2.4 RxDart and Reactive Streams](rxdart_reactive_streams.md).
- **10/2018, bloc 0.1.0** (Felix Angelov): đóng khung pattern thành thư viện với event, state và `mapEventToState` (một `async*` generator). Lý do: pattern tự viết bằng `StreamController` lặp code và dễ quên `close`.
- **07/2020, bloc 6.0.0:** gộp `Cubit` (trước là package `cubit` riêng) vào thư viện, thêm `onChange`. Stream ngừng phát state hiện tại cho subscriber mới, và cho phép emit lại initial state. Lý do: nhiều state đơn giản không cần event; tách hành vi stream khỏi giá trị hiện tại cho rõ ràng hơn.
- **03/2021, bloc 7.0.0:** `Bloc`/`Cubit` không còn extend `Stream`, mà kế thừa `BlocBase` và lộ ra `.stream`. Lý do: tránh API Stream tràn vào bề mặt của bloc và các lỗi khi dùng bloc như một Stream.
- **09/2021, bloc 7.2.0:** API `on<Event>`, `Emitter` (`call`, `forEach`, `onEach`, `isDone`), `Bloc.transformer`, mặc định xử lý song song; cùng lúc ra `bloc_concurrency`. Lý do: `mapEventToState` dồn mọi event qua một generator tuần tự, khó kiểm soát concurrency theo từng loại event.
- **11/2021, bloc 8.0.0:** bỏ `mapEventToState`, `transformEvents`; giới hạn `emit` (protected ở Cubit, nội bộ ở Bloc); `add`/`emit` sau `close` ném `StateError`; thay `Bloc.observer` bằng `BlocOverrides.runZoned`.
- **08/2022, bloc 8.1.0:** khôi phục `Bloc.observer`/`Bloc.transformer`, deprecate `BlocOverrides`, vì cấu hình theo Zone khó dùng và dễ sai.
- **01/2025, bloc 9.0.0 / flutter_bloc 9.0.0 / bloc_test 10.0.0:** xoá hẳn `BlocOverrides`; thêm interface `EmittableStateStreamableSource` để `blocTest` phụ thuộc vào interface lõi thay vì `BlocBase`.
- **2025–2026:** `onDone` (bloc 9.1.0, 10/2025), `RepositoryProvider.dispose` (flutter_bloc 9.1.0, 03/2025), `MultiBlocObserver` (bloc 9.2.0, 01/2026), `BlocListener` không cần `child` (flutter_bloc 9.1.2, 11/2026), sửa lan truyền lỗi của `droppable` (bloc_concurrency 0.3.1, 11/2026).

## Kết nối hệ thống

**Tiên quyết:**

- [1.3.2 Streams](../../session_01/async/streams.md): broadcast stream, `StreamSubscription`, toán tử biến đổi; bloc là các Stream được đóng khung.
- [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md) và [1.2.3 Control Flow and Patterns](../../session_01/dart/control_flow_patterns.md): sealed class cho event/state, `switch` đầy đủ trong UI.
- [3.1.2 InheritedWidget](../../session_03/widgets/inherited_widget.md): nền của `BlocProvider` qua provider.

**Liên quan trong Session 04:**

- [Session 04 overview](../index.md): ephemeral state và app state, bảng chọn giải pháp.
- [4.1.1 ChangeNotifier and ValueNotifier](changenotifier_valuenotifier.md): ViewModel kiểu MVVM mà hướng dẫn kiến trúc của Flutter dùng.
- [4.2.1 Provider](provider.md): `InheritedProvider`, `read`/`watch`/`select` mà flutter_bloc export lại.
- [4.2.2 Riverpod](riverpod.md): cách tiếp cận không phụ thuộc `BuildContext`, so sánh với Bloc.
- [4.2.4 RxDart and Reactive Streams](rxdart_reactive_streams.md): pattern BLoC gốc 2018, toán tử dùng trong transformer tự viết.
- [4.2.5 Alternatives: GetX, Redux, MobX](alternatives_getx_redux.md): Redux cũng có action → reducer, đọc để phân biệt với Bloc.

**Đối chiếu Android:** [MVI](../../../../knowledge/android/docs/session_07/architecture/mvi.md), [ViewModel](../../../../knowledge/android/docs/session_06/viewmodel.md), [Flow](../../../../knowledge/android/docs/session_07/design_pattern/observer/flow.md).

**Học tiếp:** [8.2.1 App Architecture and Layers](../../session_08/architecture/app_architecture_layers.md) cho cách tách repository/data layer mà bloc phụ thuộc; [8.2.2 Dependency Injection](../../session_08/architecture/dependency_injection.md); [11.1.1 Unit Testing and Mocking](../../session_11/testing/unit_testing_mocking.md) và [11.1.2 Widget Testing and Golden Tests](../../session_11/testing/widget_golden_testing.md) cho `bloc_test`, `MockBloc`, `whenListen`; [Session 06: Storage & Persistence](../../session_06/index.md) cho lưu trữ mà `hydrated_bloc` dùng.

## Developer Curiosity Checklist

- Vì sao `BlocBuilder` phải đọc `bloc.state` trong `initState` thay vì chờ stream?
- Hai handler của cùng một Bloc, một `sequential` và một `restartable`: event của handler này có phải chờ handler kia không?
- `restartable` "huỷ" handler đang chạy bằng cơ chế nào, và vì sao request HTTP vẫn chạy tiếp?
- Vì sao `previous` trong `buildWhen` không phải state đã được build lần trước?
- Khi nào `emit(state.copyWith(...))` không phát gì cả?
- Tự tạo bloc thì dùng `BlocProvider(create:)` hay `.value`, và chọn sai thì lỗi lộ ra thế nào?

## Tham khảo

- bloclibrary.dev: [Bloc Concepts](https://bloclibrary.dev/bloc-concepts/), [Flutter Bloc Concepts](https://bloclibrary.dev/flutter-bloc-concepts/), [Architecture](https://bloclibrary.dev/architecture/), [Modeling State](https://bloclibrary.dev/modeling-state/), [Testing](https://bloclibrary.dev/testing/), [FAQs](https://bloclibrary.dev/faqs/) (nguồn: thư mục `docs/src/content/docs/` của repo felangel/bloc).
- Source, repo [felangel/bloc](https://github.com/felangel/bloc) (commit `3a123e2`, 2026-11-25): `packages/bloc/lib/src/bloc.dart`, `bloc_base.dart`, `cubit.dart`, `emitter.dart`, `bloc_observer.dart`; `packages/flutter_bloc/lib/src/bloc_builder.dart`, `bloc_listener.dart`, `bloc_selector.dart`, `bloc_provider.dart`, `repository_provider.dart`; `packages/bloc_concurrency/lib/src/`; `packages/bloc_test/lib/src/bloc_test.dart`; CHANGELOG của từng package.
- Sample trong `felangel/bloc/examples/`: `flutter_counter`, `flutter_weather`, `flutter_timer`, `flutter_infinite_list`, `flutter_login`, `flutter_todos`, `github_search`.
- pub.dev: [bloc](https://pub.dev/packages/bloc), [flutter_bloc](https://pub.dev/packages/flutter_bloc), [bloc_concurrency](https://pub.dev/packages/bloc_concurrency), [bloc_test](https://pub.dev/packages/bloc_test), [hydrated_bloc](https://pub.dev/packages/hydrated_bloc), [equatable](https://pub.dev/packages/equatable), [stream_transform](https://pub.dev/packages/stream_transform).
- Flutter blog: [Build reactive mobile apps in Flutter — companion article](https://medium.com/flutter-io/13950959e381) (ghi công pattern BLoC cho Cong Hui, Paolo Soares, Wenfan Huang và nhắc bài nói DartConf 2018).
- Video DartConf 2018: [Flutter / AngularDart – Code sharing, better together](https://www.youtube.com/watch?v=PLHln7wHgPE).
