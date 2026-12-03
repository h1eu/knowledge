---
id: flutter.architecture.design_patterns_flutter
title: Design Patterns in Flutter
summary: Các mẫu thiết kế (Design Patterns) thực chiến trong ứng dụng Flutter hiện đại và ngay bên trong Flutter SDK — trọng tâm là cặp `Result<T>` (Dart 3 sealed class) + `Command` (`Command0`/`Command1` chống double-tap, `clearResult()`, nối `ListenableBuilder` + side-effect listener) chuẩn `compass_app`, cùng Composition, Observer (`Listenable`), Builder (`LayoutBuilder`/`ListView.builder`), Adapter/Repository và cách các mẫu GoF cổ điển biến đổi trong Dart 3.
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 26 phút
tags: [flutter, session-08, architecture, design-patterns, command, result, composition, observer, builder]
prerequisites: [flutter.architecture.app_architecture_layers, flutter.dart.classes_mixins_sealed, flutter.state.changenotifier_valuenotifier]
related: [flutter.session08.overview, flutter.architecture.dependency_injection, flutter.widgets.stateless_stateful, flutter.networking.http_rest_dio]
learning_outcomes:
  - Giải thích được vai trò của cặp mẫu `Result<T>` và `Command` trong việc loại bỏ cờ trạng thái lặp lại, chống bấm đúp và ngăn ngoại lệ rò rỉ lên UI.
  - Triển khai được `Result<T>` (Dart 3 `sealed class`) và `Command0`/`Command1` (kèm `clearResult()` và vòng đời `dispose`) nối với `View` qua `ListenableBuilder` và listener xử lý tác vụ một lần.
  - Nhận diện được cách các mẫu thiết kế tích hợp sẵn trong Flutter SDK hoạt động: Composition over Inheritance, Observer (`Listenable`/`ValueNotifier`), Builder (`LayoutBuilder`/`ListView.builder`) và Adapter/Repository.
  - Áp dụng được tư duy chọn mẫu thiết kế thực dụng trong Dart 3 (biết khi nào dùng hàm bậc nhất, named parameters, `sealed class` + `switch` và DI thay cho các mẫu GoF cồng kềnh).
  - Nhận diện được và sửa các sai lầm thường gặp: quên `clearResult()` làm lặp `SnackBar`, quên `dispose()` `Command`, nuốt `Error` trong `catch`, lạm dụng `Singleton` toàn cục và tách hàm `_buildWidget()` thay vì Composition.
knowledge_gap: >
  Học thuộc lòng 23 mẫu GoF từ sách Java cũ rồi cố nhét `Singleton` toàn cục, cây kế thừa Widget sâu hoặc các lớp `Factory`/`Strategy` cồng kềnh vào Dart dẫn đến over-engineering; ngược lại bỏ qua hai mẫu `Command` và `Result` khiến mỗi màn hình lại tự viết lặp đi lặp lại cờ `_isLoading`, quên chặn người dùng bấm nút Lưu hai lần liên tiếp, để `SnackBar` lỗi hiện lặp lại mỗi khi rebuild và để exception bay thẳng vào UI.
---

# Design Patterns in Flutter

## Vấn đề cần giải quyết

Khi mang kiến thức Design Patterns vào dự án Flutter thật, lập trình viên rất dễ rơi vào một trong hai thái cực:

1. **Lặp lại hàng loạt cờ trạng thái bất đồng bộ và lỗi double-tap ở mọi màn hình:** Ở mỗi nút *Lưu*, *Xác nhận*, *Xóa*, *Gửi OTP*, lập trình viên lại tự viết lại cùng một bộ khung:

```dart
// Lặp lại ở hàng chục ViewModel: dễ quên chặn bấm đúp, dễ kẹt spinner khi có exception!
class ProfileViewModel extends ChangeNotifier {
  bool isSaving = false;
  String? saveError;
  bool isDeleting = false;
  String? deleteError;

  Future<void> save(Profile p) async {
    // Quên `if (isSaving) return;` → user bấm 2 lần gửi 2 request PUT song song!
    isSaving = true;
    notifyListeners();
    await _repo.save(p); // Nếu ném Exception ở đây → isSaving kẹt mãi ở true, nút bị khóa vĩnh viễn!
    isSaving = false;
    notifyListeners();
  }
}
```

2. **Bê máy móc mẫu thiết kế kiểu Java/C++ cũ vào Dart/Flutter:** Tạo cây kế thừa `BasePage → BaseAuthPage → CheckoutPage` (đi ngược triết lý *Composition* của Flutter), viết `class ApiManager { static final instance = ApiManager._(); }` khiến không thể viết Unit Test, hoặc tạo 5 file interface chỉ để làm mẫu `Strategy` hay `Builder` trong khi Dart 3 đã có sẵn closure, named parameters và `sealed class`.

Hiểu đúng **những mẫu nào giải quyết đúng nỗi đau của Flutter** (`Result`, `Command`, `Repository`/`Adapter`) và **nhận ra mẫu nào đã nằm sẵn trong Flutter SDK & Dart 3** giúp codebase vừa ngắn gọn vừa bền vững.

## Sau khi học xong

- Giải thích được vai trò của cặp mẫu `Result<T>` và `Command` trong việc loại bỏ cờ trạng thái lặp lại, chống bấm đúp và ngăn ngoại lệ rò rỉ lên UI.
- Triển khai được `Result<T>` (Dart 3 `sealed class`) và `Command0`/`Command1` (kèm `clearResult()` và vòng đời `dispose`) nối với `View` qua `ListenableBuilder` và listener xử lý tác vụ một lần.
- Nhận diện được cách các mẫu thiết kế tích hợp sẵn trong Flutter SDK hoạt động: Composition over Inheritance, Observer (`Listenable`/`ValueNotifier`), Builder (`LayoutBuilder`/`ListView.builder`) và Adapter/Repository.
- Áp dụng được tư duy chọn mẫu thiết kế thực dụng trong Dart 3 (biết khi nào dùng hàm bậc nhất, named parameters, `sealed class` + `switch` và DI thay cho các mẫu GoF cồng kềnh).
- Nhận diện được và sửa các sai lầm thường gặp: quên `clearResult()` làm lặp `SnackBar`, quên `dispose()` `Command`, nuốt `Error` trong `catch`, lạm dụng `Singleton` toàn cục và tách hàm `_buildWidget()` thay vì Composition.

## Design Patterns in Flutter là gì?

**Design Patterns trong Flutter** là tập hợp các giải pháp kiến trúc tái sử dụng cho các bài toán lặp lại của ứng dụng giao diện phản ứng — gồm các mẫu ở tầng ứng dụng như **`Result<T>`**, **`Command`**, **`Repository` / `Adapter`**, cùng các mẫu nền tảng được tích hợp trực tiếp trong Flutter SDK như **Composition**, **Observer** và **Builder**.

**Mental model: hộp số tự động thay cho tự sang số bằng tay.** Thay vì ở mỗi màn hình bạn phải tự gài tay từng bánh răng `isLoading`, `hasError`, `preventDoubleTap`, `try/finally` (chỉ cần quên một bước là kẹt số), cặp **`Command` + `Result`** đóng gói hành động bất đồng bộ thành một hộp số khép kín: UI chỉ nhấn bàn đạp `execute()` và đọc trạng thái hiện tại trên bảng đồng hồ (`running` / `completed` / `error`).

```mermaid
flowchart LR
    UI["Widget (Nút bấm)"] -->|"execute(arg)"| Cmd["Command (ChangeNotifier)<br/>Chặn bấm đúp (if running return)<br/>Giữ running / result / clearResult()"]
    Cmd -->|"Gọi action async"| Repo["Repository / Adapter<br/>(Protected Variations)"]
    Repo -->|"Trả về"| Res["Result<T> (Sealed Class)<br/>Ok(value) | Err(exception)"]
    Res -->|"notifyListeners()"| UI
```

## Cách hoạt động

### 1. Mẫu `Result<T>` (Sealed Union trong Dart 3)

Trong Dart, mọi ngoại lệ đều là *unchecked* — chữ ký hàm `Future<User> fetchUser()` không hề cho người gọi biết hàm này có thể ném lỗi mạng, lỗi parse JSON hay lỗi 401. Người gọi rất dễ quên `try/catch` và làm crash app.

**`Result<T>`** tận dụng `sealed class` của Dart 3 ([1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md)) để biến lỗi thành **giá trị trả về tường minh** gồm đúng hai nhánh `Ok<T>` và `Err<T>`:

- Trình biên dịch ép người gọi phải xử lý đủ cả hai nhánh trong `switch (result)`.
- **Nguyên tắc phân biệt `Exception` vs `Error`:** Chỉ gói **`Exception`** (lỗi dự kiến từ mạng, ổ đĩa, dữ liệu server) vào `Result.error(e)`. Không nuốt **`Error`** (như `TypeError`, `RangeError`, `AssertionError`) vì đó là bug lập trình cần nổ sớm lúc test hoặc gửi về Crashlytics ([7.1.5 Crashlytics and Analytics](../../session_07/firebase/crashlytics_analytics.md)).

#### Ví dụ: đọc cấu hình JSON và xử lý đủ nhánh bằng `Result<T>`

**Bài toán:** Hàm đọc file cấu hình cục bộ có thể gặp lỗi file không tồn tại hoặc JSON hỏng. Cần buộc nơi gọi phải xử lý rõ cả trường hợp đọc thành công lẫn lỗi thay vì để ngoại lệ văng ngầm.

```dart
// lib/core/result.dart — Chuẩn hóa từ compass_app/app/lib/utils/result.dart
sealed class Result<T> {
  const Result();
  const factory Result.ok(T value) = Ok<T>;
  const factory Result.error(Exception error) = Err<T>;
}

final class Ok<T> extends Result<T> {
  const Ok(this.value);
  final T value;
}

final class Err<T> extends Result<T> {
  const Err(this.error);
  final Exception error;
}

// config_loader.dart
Future<Result<int>> readTimeoutSeconds(Future<String> Function() readRaw) async {
  try {
    final raw = await readRaw();
    final value = int.parse(raw.trim());
    return Result.ok(value);
  } on Exception catch (e) { // Chỉ bắt Exception (FormatException, IOException...), không nuốt Error
    return Result.error(e);
  }
}

// Nơi gọi: Dart 3 bắt buộc xử lý đủ Ok và Err
Future<int> resolveTimeout(Future<String> Function() readRaw) async {
  return switch (await readTimeoutSeconds(readRaw)) {
    Ok(:final value) => value,
    Err() => 30, // Giá trị mặc định an toàn khi đọc file lỗi
  };
}
```

**Kết quả:** Nếu quên nhánh `Err()`, Dart analyzer báo lỗi biên dịch ngay lập tức (*The type 'Result<int>' is not exhaustively matched*).

### 2. Mẫu `Command` (`Command0`, `Command1`, chống double-tap và `clearResult()`)

Trong `compass_app`, **`Command`** (kế thừa `ChangeNotifier`) bọc một hành động bất đồng bộ trả về `Future<Result<T>>`:

- **`Command0<T>`:** Cho hành động không tham số (ví dụ `loadTrips`, `refresh`, `signOut`).
- **`Command1<T, A>`:** Cho hành động nhận 1 tham số (ví dụ `deleteBooking(int id)`, `submitOrder(OrderDraft draft)`).
- **Trạng thái tự quản lý:** `running` (đang chạy), `completed` (`_result is Ok<T>`), `error` (`_result is Err<T>`), `result` (`Result<T>?`).
- **Chống bấm đúp tự động:** Ngay dòng đầu `execute()`, `if (_running) return;` chặn mọi lần bấm tiếp theo cho tới khi tác vụ xong.
- **`clearResult()`:** Sau khi `View` đã hiện `SnackBar` lỗi hoặc điều hướng thành công, `View` **phải gọi `command.clearResult()`** — nếu không, mỗi lần widget rebuild hay có thay đổi khác, `command.error` vẫn là `true` và `SnackBar` sẽ bật lên lại!

#### Ví dụ: `Command0` và `Command1` kết nối với `View` (`ListenableBuilder` + listener)

**Bài toán:** Người dùng bấm nút "Xác nhận đặt phòng" khi mạng chậm. Nếu bấm liên tiếp 3 lần trong 1 giây, hệ thống chỉ được gửi 1 request; nút hiện vòng xoay khi đang gửi; nếu lỗi thì hiện `SnackBar` đúng 1 lần rồi mở khóa nút.

**Luồng chạy:**

1. `BookingView` vừa dùng `ListenableBuilder` trên `viewModel.submitBooking` để vẽ trạng thái nút (khóa nút + hiện spinner), vừa đăng ký `addListener(_onSubmitResult)` trong `initState()` để bắt kết quả một lần.
2. Người dùng bấm nút lần 1 → gọi `viewModel.submitBooking.execute(tripId)`. `Command1` thấy `_running == false`, đặt `_running = true`, xóa `_result` cũ, gọi `notifyListeners()` (nút khóa lại). Bấm lần 2 trong lúc đang chạy bị bỏ qua ngay.
3. Khi `_action(tripId)` trả về `Result<void>`, khối `finally` đặt `_running = false` và gọi `notifyListeners()`.
4. `_onSubmitResult` chạy: nếu `submitBooking.error` là `true`, hiện `SnackBar` lỗi rồi gọi `submitBooking.clearResult()` để không lặp lại thông báo; nếu `completed`, chuyển màn hình và gọi `clearResult()`.

```mermaid
sequenceDiagram
    participant View as BookingView
    participant Cmd as Command1<void, String>
    participant Repo as BookingRepository
    View->>Cmd: (2) execute('trip-42') — Bấm lần 1
    Cmd->>Cmd: (2) _running = true, _result = null → notifyListeners()
    View->>Cmd: Bấm lần 2 lúc đang chạy → bị bỏ qua (if _running return)
    Cmd->>Repo: Gọi _action('trip-42')
    Repo-->>Cmd: (3) Result.error(Exception('Hết phòng'))
    Cmd->>Cmd: (3) _running = false, _result = Err → notifyListeners()
    Cmd-->>View: (1) ListenableBuilder mở khóa nút
    Cmd-->>View: (4) Listener hiện SnackBar & gọi clearResult()
```

**Code:**

```dart
// lib/core/command.dart — Chuẩn hóa từ compass_app/app/lib/utils/command.dart
import 'package:flutter/foundation.dart';
import 'result.dart';

typedef CommandAction0<T> = Future<Result<T>> Function();
typedef CommandAction1<T, A> = Future<Result<T>> Function(A);

abstract class Command<T> extends ChangeNotifier {
  bool _running = false;
  bool _disposed = false;
  Result<T>? _result;

  bool get running => _running;
  bool get completed => _result is Ok<T>;
  bool get error => _result is Err<T>;
  Result<T>? get result => _result;

  void clearResult() { // (4) Xóa kết quả sau khi View đã xử lý side-effect (SnackBar/Navigation)
    _result = null;
    _safeNotify();
  }

  Future<void> _execute(CommandAction0<T> action) async {
    if (_running) return; // (2) Chặn double-tap ngay lập tức
    _running = true;
    _result = null;
    _safeNotify();

    try {
      _result = await action();
    } on Exception catch (e) {
      _result = Result.error(e);
    } finally {
      _running = false; // (3) Luôn trả _running về false dù thành công hay lỗi
      _safeNotify();
    }
  }

  void _safeNotify() {
    if (!_disposed) notifyListeners();
  }

  @override
  void dispose() {
    _disposed = true;
    super.dispose();
  }
}

final class Command0<T> extends Command<T> {
  Command0(this._action);
  final CommandAction0<T> _action;
  Future<void> execute() => _execute(_action);
}

final class Command1<T, A> extends Command<T> {
  Command1(this._action);
  final CommandAction1<T, A> _action;
  Future<void> execute(A argument) => _execute(() => _action(argument));
}
```

```dart
// booking_submit_button.dart — Nối View với Command1: tách render state và one-off side-effect
import 'package:flutter/material.dart';

class BookingSubmitButton extends StatefulWidget {
  const BookingSubmitButton({
    super.key,
    required this.submitCommand,
    required this.tripId,
    required this.onSuccess,
  });

  final Command1<void, String> submitCommand;
  final String tripId;
  final VoidCallback onSuccess;

  @override
  State<BookingSubmitButton> createState() => _BookingSubmitButtonState();
}

class _BookingSubmitButtonState extends State<BookingSubmitButton> {
  @override
  void initState() {
    super.initState();
    widget.submitCommand.addListener(_onResult); // (1) Bắt one-off event (SnackBar / điều hướng)
  }

  @override
  void didUpdateWidget(covariant BookingSubmitButton oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (oldWidget.submitCommand != widget.submitCommand) {
      oldWidget.submitCommand.removeListener(_onResult);
      widget.submitCommand.addListener(_onResult);
    }
  }

  @override
  void dispose() {
    widget.submitCommand.removeListener(_onResult);
    super.dispose();
  }

  void _onResult() {
    if (!mounted) return;
    if (widget.submitCommand.completed) {
      widget.submitCommand.clearResult(); // (4) Xóa kết quả để không kích hoạt lại
      widget.onSuccess();
    } else if (widget.submitCommand.error) {
      widget.submitCommand.clearResult(); // (4) Xóa lỗi trước khi hiện SnackBar
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Đặt phòng thất bại, vui lòng thử lại')),
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    return ListenableBuilder( // (1) Chỉ rebuild đúng nút bấm khi running đổi
      listenable: widget.submitCommand,
      builder: (context, _) {
        final isRunning = widget.submitCommand.running;
        return FilledButton(
          onPressed: isRunning ? null : () => widget.submitCommand.execute(widget.tripId), // (2)
          child: isRunning
              ? const SizedBox(width: 18, height: 18, child: CircularProgressIndicator(strokeWidth: 2))
              : const Text('Xác nhận đặt phòng'),
        );
      },
    );
  }
}
```

**Kết quả:** Nút tự khóa và hiện vòng xoay khi đang gửi, bấm đúp bị bỏ qua hoàn toàn, lỗi chỉ hiện `SnackBar` đúng một lần, và toàn bộ `ViewModel` không cần một biến `_isLoading` hay `_errorMessage` nào.

### 3. Composition over Inheritance trong cây Widget

Flutter được thiết kế triệt để theo nguyên lý **[Composition over Inheritance](../../../../knowledge/design-principles/01-foundations/composition-over-inheritance.md)**: thay vì tạo các lớp con thừa kế sâu (`BaseButton → RoundedButton → LoadingRoundedButton`), mọi Widget phức tạp đều được ghép từ nhiều Widget nhỏ, mỗi Widget làm đúng một việc (`Padding`, `DecoratedBox`, `InkWell`, `Row`).

Điểm quan trọng cần phân biệt trong Flutter: **Composition bằng `StatelessWidget` riêng** khác hẳn với **tách hàm helper `Widget _buildHeader()`**:
- Một `StatelessWidget` riêng tạo ra một **`Element` độc lập** trong cây, có thể đánh dấu `const` để Flutter bỏ qua rebuild ([10.2.2 Build Cost Optimization and Const](../../session_10/performance/build_optimization_const.md)) và hiển thị rõ tên trong Widget Inspector.
- Hàm `_buildHeader()` chỉ gộp mọi thứ vào cùng `build()` của widget cha — mỗi lần cha rebuild thì toàn bộ cây con chạy lại.

#### Ví dụ: khung thẻ cảnh báo dùng Composition (`child` slot) thay vì kế thừa

**Bài toán:** Ứng dụng cần nhiều biến thể thẻ thông báo (cảnh báo mất mạng có nút Thử lại, thông báo cập nhật phiên bản có thanh tiến trình). Thay vì tạo `abstract class BaseBanner extends StatelessWidget`, dùng một `StatusBanner` nhận `icon`, `tone` và `child`/`action` qua Composition.

```dart
// status_banner.dart — Composition linh hoạt, hỗ trợ const và tách Element độc lập
import 'package:flutter/material.dart';

class StatusBanner extends StatelessWidget {
  const StatusBanner({
    super.key,
    required this.icon,
    required this.backgroundColor,
    required this.content,
    this.action,
  });

  final Widget icon;
  final Color backgroundColor;
  final Widget content;
  final Widget? action;

  @override
  Widget build(BuildContext context) {
    return DecoratedBox(
      decoration: BoxDecoration(
        color: backgroundColor,
        borderRadius: BorderRadius.circular(12),
      ),
      child: Padding(
        padding: const EdgeInsets.symmetric(horizontal: 16, vertical: 12),
        child: Row(
          children: [
            icon,
            const SizedBox(width: 12),
            Expanded(child: content),
            if (action != null) action!,
          ],
        ),
      ),
    );
  }
}
```

**Kết quả:** Bất kỳ màn hình nào cũng có thể ghép `StatusBanner` với text, progress bar hoặc nút hành động tùy ý mà không phải tạo thêm lớp kế thừa.

### 4. Observer và Builder trong chính Flutter SDK

Nhiều mẫu kinh điển của sách GoF thực chất là xương sống của chính Flutter SDK:

- **Observer (`Listenable`, `ChangeNotifier`, `ValueNotifier`, `Stream`):** Chủ thể (*Subject*) giữ danh sách listener và gọi `notifyListeners()` khi dữ liệu đổi; các widget quan sát (`ListenableBuilder`, `ValueListenableBuilder`, `StreamBuilder`) tự đăng ký/hủy đăng ký trong `initState`/`dispose` và chỉ rebuild đúng nhánh con của chúng.
- **Builder (Lazy & Contextual):**
  - `ListView.builder(itemBuilder: ...)` — chỉ dựng các phần tử đang nằm trong vùng nhìn thấy (lazy instantiation).
  - `LayoutBuilder(builder: (context, constraints) => ...)` — trì hoãn quyết định dựng layout tới khi biết kích thước thực mà widget cha cấp xuống ([3.1.3 Responsive and Adaptive Layout](../../session_03/widgets/responsive_adaptive_layout.md)).
  - `Builder(builder: (innerContext) => ...)` — cung cấp `BuildContext` mới nằm *bên dưới* một `InheritedWidget` (như `Scaffold` hay `Theme`) vừa khai báo ngay trong cùng hàm `build()`.

#### Ví dụ: `ValueNotifier` (Observer) kết hợp `LayoutBuilder` (Builder) cho thanh tiến trình phát âm thanh

**Bài toán:** Màn hình nghe podcast cập nhật thời gian phát 10 lần mỗi giây. Không muốn gọi `setState` làm rebuild cả màn hình chi tiết tập podcast, đồng thời bố cục thanh điều khiển phải tự chuyển từ dạng dọc sang ngang khi màn hình rộng >= 600px.

```dart
// audio_progress_bar.dart — Observer cục bộ (ValueListenableBuilder) + LayoutBuilder
import 'package:flutter/material.dart';

class AudioProgressBar extends StatelessWidget {
  const AudioProgressBar({
    super.key,
    required this.positionSeconds, // ValueNotifier<double> chỉ cập nhật thanh trượt
    required this.durationSeconds,
    required this.onSeek,
  });

  final ValueNotifier<double> positionSeconds;
  final double durationSeconds;
  final ValueChanged<double> onSeek;

  @override
  Widget build(BuildContext context) {
    return LayoutBuilder( // Builder: đọc kích thước khả dụng từ cha để đổi bố cục
      builder: (context, constraints) {
        final isWide = constraints.maxWidth >= 600;
        final slider = ValueListenableBuilder<double>( // Observer: chỉ rebuild đúng Slider
          valueListenable: positionSeconds,
          builder: (context, pos, _) => Slider(
            value: pos.clamp(0, durationSeconds),
            max: durationSeconds,
            onChanged: onSeek,
          ),
        );

        return isWide
            ? Row(children: [const Text('Đang phát'), Expanded(child: slider)])
            : Column(mainAxisSize: MainAxisSize.min, children: [slider]);
      },
    );
  }
}
```

**Kết quả:** Khi `positionSeconds.value` thay đổi liên tục mỗi 100ms, chỉ duy nhất widget `Slider` rebuild — phần còn lại của màn hình podcast hoàn toàn đứng yên.

### 5. `Repository` & `Adapter` (Protected Variations)

Mọi SDK bên thứ ba (Firebase Analytics, cổng thanh toán, thư viện bản đồ, HTTP client) đều có API riêng và có thể thay đổi breaking ở bản nâng cấp mới. Áp dụng mẫu **Adapter** (thông qua `abstract interface class` ở tầng Data/Core) giúp toàn bộ app chỉ phụ thuộc vào hợp đồng của riêng bạn:

```dart
// analytics_service.dart — Adapter bảo vệ toàn app khỏi biến động của SDK phân tích
abstract interface class AnalyticsTracker {
  Future<void> logScreenView(String screenName);
}

class FirebaseAnalyticsAdapter implements AnalyticsTracker {
  FirebaseAnalyticsAdapter(this._firebaseAnalytics);
  final FirebaseAnalytics _firebaseAnalytics;

  @override
  Future<void> logScreenView(String screenName) =>
      _firebaseAnalytics.logScreenView(screenName: screenName);
}
```

Khi cần đổi từ Firebase sang Mixpanel hoặc ghi log ra console lúc dev, bạn chỉ thêm một lớp Adapter mới ở Composition Root ([8.2.2 Dependency Injection](dependency_injection.md)) mà không sửa một dòng nào ở các màn hình.

### 6. Những mẫu GoF cổ điển nào biến đổi hoặc trở nên thừa trong Dart 3?

Đừng bê nguyên thiết kế Java 1994 vào Dart 3. Nhiều mẫu GoF đã được thay bằng tính năng có sẵn của ngôn ngữ:

| Mẫu GoF cổ điển | Trong Dart 3 & Flutter hiện đại | Lý do |
|---|---|---|
| **Strategy** (interface + N class con) | Truyền trực tiếp hàm (`int Function(Item)`) hoặc `sealed class` + `switch` | Dart có first-class function và pattern matching; chỉ tạo interface khi Strategy có state hoặc nhiều phương thức |
| **Builder** (tạo object nhiều tham số) | Named parameters (`const Order(id: ..., note: ...)`) + cascade (`..`) + `copyWith` | Dart không cần chuỗi `.setA().setB().build()` rườm rà |
| **Visitor** | Exhaustive `switch` trên `sealed class` | Trình biên dịch tự kiểm tra đủ mọi nhánh con mà không cần double-dispatch |
| **Singleton** (`static final instance`) | **Dependency Injection** (`Provider` / `registerLazySingleton`) | Singleton toàn cục làm rò rỉ state giữa các bài test và che giấu phụ thuộc |
| **Factory Method** | `factory` constructor có sẵn trong Dart | Cú pháp gốc cho phép trả về subclass hoặc instance từ cache |

## Deep Dive: Vòng đời `Command`, ngăn crash `notifyListeners()` sau `dispose()` và tính an toàn khi double-tap

Xét tình huống thực tế rất hay gây crash âm thầm trên production:
1. Người dùng mở màn hình thanh toán, bấm nút "Thanh toán" (`submitCommand.execute()`). Request HTTP mất 4 giây.
2. Ở giây thứ 1, người dùng bấm Back thoát màn hình → `ChangeNotifierProvider` gọi `ViewModel.dispose()` → gọi `submitCommand.dispose()`.
3. Ở giây thứ 4, request HTTP hoàn tất, hàm `_execute()` đi tiếp vào khối `finally` và gọi `notifyListeners()`.

Nếu `Command` không có cờ `_disposed` (như hàm `_safeNotify()` ở phần 2), Flutter sẽ ném `FlutterError: A Command1 was used after being disposed` ngay trên callback bất đồng bộ!

Ngoài ra, hãy chú ý thứ tự trong `_execute()`:
- Đặt `_running = true` **đồng bộ trước dòng `await` đầu tiên**. Vì Dart chạy đơn luồng theo event loop ([1.3.1 Futures and Async/Await](../../session_01/async/futures_async_await.md)), không thể có race condition giữa kiểm tra `if (_running) return;` và gán `_running = true` — mọi cú chạm thứ hai từ hàng đợi sự kiện chắc chắn nhìn thấy `_running == true` và bị chặn tuyệt đối.
- Luôn đặt `_running = false` trong `finally` để kể cả khi `_action` ném `Error` ngoài dự kiến, trạng thái `_running` vẫn không bị khóa chết.

## Ví dụ thực tế

### Ví dụ: `ViewModel` có nhiều `Command` độc lập kèm Unit Test chống double-tap

Trong một màn hình quản lý danh sách ghi chú có cả nút *Tải lại* (`Command0`) và nút *Xóa từng mục* (`Command1`), mỗi hành động có `Command` riêng nên spinner của nút Xóa không làm khóa cả nút Tải lại:

```dart
// notes_viewmodel.dart
import 'package:flutter/foundation.dart';
import 'command.dart';
import 'result.dart';

class NotesViewModel extends ChangeNotifier {
  NotesViewModel(this._repo) {
    loadNotes = Command0<List<String>>(_load)..execute();
    deleteNote = Command1<void, String>(_delete);
  }

  final NotesRepository _repo;
  List<String> _notes = const [];
  List<String> get notes => _notes;

  late final Command0<List<String>> loadNotes;
  late final Command1<void, String> deleteNote;

  Future<Result<List<String>>> _load() async {
    final result = await _repo.fetchNotes();
    if (result case Ok(:final value)) {
      _notes = value;
      notifyListeners();
    }
    return result;
  }

  Future<Result<void>> _delete(String id) async {
    final result = await _repo.deleteNote(id);
    if (result is Ok<void>) {
      _notes = _notes.where((n) => n != id).toList(growable: false);
      notifyListeners();
    }
    return result;
  }

  @override
  void dispose() {
    loadNotes.dispose();  // Luôn dọn mọi Command con khi ViewModel bị hủy
    deleteNote.dispose();
    super.dispose();
  }
}

// test/command_double_tap_test.dart — Kiểm chứng double-tap chỉ gọi Repository đúng 1 lần
test('Command1 chặn double-tap khi tác vụ đầu tiên chưa hoàn tất', () async {
  var callCount = 0;
  final completer = Completer<Result<void>>();
  final cmd = Command1<void, String>((id) {
    callCount++;
    return completer.future;
  });

  final first = cmd.execute('note-1');
  final second = cmd.execute('note-1'); // Bấm đúp khi đang chạy

  expect(cmd.running, isTrue);
  expect(callCount, 1);

  completer.complete(const Result.ok(null));
  await Future.wait([first, second]);

  expect(cmd.running, isFalse);
  expect(cmd.completed, isTrue);
  cmd.dispose();
});
```

### Ví dụ: `Strategy` gọn nhẹ bằng `sealed class` + `switch` trong Dart 3

Thay vì tạo `interface ShippingStrategy` + 3 file class con khi biểu diễn chính sách tính phí thuần hàm, dùng `sealed class` + pattern matching ngắn gọn và được compiler kiểm tra đủ nhánh:

```dart
// shipping_fee.dart — Strategy gọn gàng theo phong cách Dart 3
sealed class DeliverySpeed {
  const DeliverySpeed();
}
final class StandardDelivery extends DeliverySpeed {
  const StandardDelivery();
}
final class ExpressDelivery extends DeliverySpeed {
  const ExpressDelivery(this.extraFeePerKg);
  final int extraFeePerKg;
}

int calculateFee(DeliverySpeed speed, int weightKg) => switch (speed) {
  StandardDelivery() => weightKg * 15000,
  ExpressDelivery(:final extraFeePerKg) => weightKg * (15000 + extraFeePerKg),
};
```

## So sánh với các cách tiếp cận khác

| Cách quản lý hành động & lỗi | Chống double-tap | Ép xử lý lỗi compile-time | Hợp với kiến trúc nào |
|---|---|---|---|
| **`Command` + `Result<T>`** *(chuẩn `compass_app`)* | Có sẵn trong `Command` | Có (`sealed class Result`) | MVVM với `ChangeNotifier` / `provider` |
| **Riverpod `AsyncNotifier` + `AsyncValue`** | Tự kiểm tra `state.isLoading` | `AsyncValue.when` / `switch` | Riverpod (vẫn nên dùng `Result` ở ranh giới Repository) |
| **BLoC (`Event` + `droppable()` transformer)** | Có sẵn qua `bloc_concurrency` (`droppable`) | Qua `sealed class` State | BLoC cho luồng trạng thái phức tạp |
| **`try/catch` + cờ `_isLoading` viết tay** | Dễ quên ở từng màn | Không | Chỉ tạm chấp nhận ở prototype nhỏ |

## Khi nào nên và không nên dùng

- **Nên dùng `Result<T>`** ở ranh giới `Repository` → `ViewModel` / `Bloc` cho mọi thao tác có thể thất bại do mạng, ổ đĩa hoặc nghiệp vụ.
- **Nên dùng `Command0` / `Command1`** khi dùng MVVM/`ChangeNotifier` cho các thao tác người dùng kích hoạt (gửi form, tải lại, xóa bản ghi, thanh toán). *(Nếu app đã dùng Riverpod `AsyncNotifier` hoặc BLoC với `droppable()`, trạng thái loading và chống bấm đúp đã có cơ chế bản địa tương ứng.)*
- **Không nên dùng `Singleton` toàn cục (`static final instance`)** cho bất kỳ Service/Repository nào có state hoặc chạm mạng/DB — hãy quản lý bằng [8.2.2 Dependency Injection](dependency_injection.md).
- **Không nên tạo lớp kế thừa sâu cho Widget** (`BaseStatefulPage`) — luôn ưu tiên Composition.

## Sai lầm thường gặp

### 1. Quên gọi `clearResult()` sau khi hiện `SnackBar`

```dart
// ❌ SAI: submitCommand.error vẫn là true → lần sau notifyListeners() chạy lại, SnackBar lỗi cũ lại bật lên!
void _onResult() {
  if (widget.submitCommand.error) {
    ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('Lỗi!')));
  }
}

// ✅ ĐÚNG: luôn gọi clearResult() ngay khi đã tiêu thụ xong kết quả một lần
void _onResult() {
  if (widget.submitCommand.error) {
    widget.submitCommand.clearResult();
    ScaffoldMessenger.of(context).showSnackBar(const SnackBar(content: Text('Lỗi!')));
  }
}
```

### 2. Quên `dispose()` các `Command` con bên trong `ViewModel.dispose()`

```dart
// ❌ SAI: ViewModel.dispose() không giải phóng loadNotes và deleteNote → rò rỉ listener
@override
void dispose() {
  super.dispose();
}

// ✅ ĐÚNG: luôn dispose mọi Command/ChangeNotifier con mà ViewModel sở hữu
@override
void dispose() {
  loadNotes.dispose();
  deleteNote.dispose();
  super.dispose();
}
```

### 3. Bắt `catch (e)` nuốt luôn `Error` lập trình

```dart
// ❌ SAI: nuốt cả TypeError, RangeError, AssertionError thành thông báo "Lỗi mạng" làm ẩn bug thật
try {
  return Result.ok(await action());
} catch (e) {
  return Result.error(Exception(e.toString()));
}

// ✅ ĐÚNG: chỉ bắt `on Exception` để các `Error` lập trình nổ sớm lúc dev/test hoặc báo về Crashlytics
try {
  return Result.ok(await action());
} on Exception catch (e) {
  return Result.error(e);
}
```

### 4. Dùng `Singleton` toàn cục cho `ApiClient` / `AuthRepository`

```dart
// ❌ SAI: test A đăng nhập rồi test B chạy nối tiếp vẫn thấy token của test A → flaky tests
class AuthRepository {
  AuthRepository._();
  static final AuthRepository instance = AuthRepository._();
  String? token;
}

// ✅ ĐÚNG: constructor thường + tiêm qua DI (provider / Riverpod / get_it) để mỗi bài test tạo instance độc lập
class AuthRepository {
  AuthRepository(this._apiClient);
  final ApiClient _apiClient;
}
```

### 5. Tách hàm `Widget _buildItem()` thay vì Composition bằng `StatelessWidget`

```dart
// ❌ SAI: không tạo Element riêng, không dùng được const, rebuild cha là chạy lại toàn bộ
Widget _buildHeader(String title) => Padding(
  padding: const EdgeInsets.all(16),
  child: Text(title),
);

// ✅ ĐÚNG: tách thành StatelessWidget riêng có const constructor
class SectionHeader extends StatelessWidget {
  const SectionHeader({super.key, required this.title});
  final String title;
  @override
  Widget build(BuildContext context) => Padding(
    padding: const EdgeInsets.all(16),
    child: Text(title),
  );
}
```

## Trade-offs

- **Boilerplate của `Result<T>` vs `try/catch`:** Phải kiểm tra `switch (res)` ở nơi gọi làm code dài hơn 2–3 dòng, nhưng đổi lại loại bỏ hoàn toàn các lỗi crash do quên bắt ngoại lệ từ tầng dưới.
- **`Command` tách biệt từng hành động vs State Machine gom chung (BLoC):** `Command` cực kỳ gọn cho màn hình có nhiều nút độc lập (nút *Tải lại*, nút *Lưu*, nút *Xóa* có spinner riêng); ngược lại khi nhiều sự kiện tương tác chéo lên cùng một máy trạng thái hữu hạn (như bộ đếm thời gian hay quy trình thanh toán nhiều bước) thì BLoC kiểm soát chuyển trạng thái chặt chẽ hơn.

## Lịch sử phát triển

Trước **Dart 3 (2023)**, để dùng mẫu `Result` / `Either` trong Flutter, lập trình viên thường phải cài thư viện lập trình hàm (`dartz`, `fpdart`) hoặc sinh code bằng `freezed` vì ngôn ngữ chưa có `sealed class` và pattern matching. Từ **Dart 3.0**, `sealed class` và *exhaustive `switch`* cho phép viết `Result<T>` chỉ trong hơn 10 dòng Dart thuần không phụ thuộc package ngoài. Cuối năm **2024**, tài liệu chính thức **[Guide to app architecture — Design patterns](https://docs.flutter.dev/app-architecture/design-patterns)** và **`compass_app`** chuẩn hóa bộ đôi **`Command` + `Result`** thành mẫu tham chiếu chính thức cho ứng dụng Flutter.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [8.2.1 App Architecture and Layers](app_architecture_layers.md), [8.2.2 Dependency Injection](dependency_injection.md), [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md).
- **Liên quan trực tiếp (OOP Design Principles):**
  - [1.3 Composition over Inheritance](../../../../knowledge/design-principles/01-foundations/composition-over-inheritance.md).
  - [3.5 Low Coupling & High Cohesion](../../../../knowledge/design-principles/03-grasp/grasp-coupling-cohesion.md) & [3.7 Protected Variations](../../../../knowledge/design-principles/03-grasp/grasp-protected-variations.md).
- **Học tiếp theo lộ trình:** [11.1.1 Unit Testing and Mocking](../../session_11/testing/unit_testing_mocking.md) để kiểm thử `Command`, `Result` và `Repository`.

## Developer Curiosity Checklist

- Tại sao trong `Command._execute()`, chỉ bắt `on Exception` thay vì `catch (e)` chung cho cả `Error`?
- Chuyện gì xảy ra trên UI nếu `View` hiển thị `SnackBar` khi `command.error == true` nhưng quên gọi `command.clearResult()`?
- Vì sao đặt `_running = true` trước dòng `await` đầu tiên đảm bảo chặn được double-tap mà không cần cơ chế khóa (mutex) trong Dart?
- Nếu người dùng thoát màn hình giữa lúc `Command1.execute()` đang chờ HTTP response, điều gì xảy ra khi response trả về nếu `Command` không kiểm tra `_disposed`?
- Trong Dart 3, những tính năng ngôn ngữ nào giúp thay thế các mẫu GoF cổ điển như Strategy, Builder (tạo object) và Visitor?

## Tham khảo

- [App architecture design patterns (`Command`, `Result`, `Repository`)](https://docs.flutter.dev/app-architecture/design-patterns), docs.flutter.dev.
- [compass_app utils (`command.dart`, `result.dart`)](https://github.com/flutter/samples/blob/main/compass_app/app/lib/utils), flutter/samples.
- [Flutter architectural overview — Composition](https://docs.flutter.dev/resources/architectural-overview), docs.flutter.dev.
