---
id: flutter.testing.unit_testing_mocking
title: Unit Testing and Mocking
summary: "Unit Test kiểm chứng logic Dart thuần (Domain Model, Repository, ViewModel/BLoC/Notifier) tách khỏi giao diện và mạng trong vài mili-giây; ưu tiên **Fake** thuần Dart khi kiểm thử trạng thái tổng thể và dùng **Mock** (`mocktail` không cần codegen hoặc `mockito` sinh code) khi cần lập trình kịch bản lỗi hoặc xác minh lời gọi cụ thể."
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 24 phút
tags: [flutter, testing, unit-test, mocktail, fake]
prerequisites: [flutter.architecture.dependency_injection, flutter.architecture.design_patterns_flutter, flutter.async.futures_async_await]
related: [flutter.testing.widget_golden_testing, flutter.testing.integration_tdd, flutter.state.bloc_cubit]
learning_outcomes:
  - Giải thích được vai trò của group, setUp, tearDown và Matchers trong thư viện test / flutter_test.
  - Phân biệt được khi nào nên tự viết Fake thuần Dart (hoặc MockClient / in-memory DB) và khi nào dùng thư viện Mock như mocktail hoặc mockito.
  - Triển khai được Unit Test cho hàm async, Stream (emitsInOrder), ViewModel/Command và Riverpod hoặc BLoC mà không cần mạng.
  - Nhận diện được các sai lầm phổ biến như mock quá sâu làm test dễ gãy khi refactor, quên reset mock hoặc thiếu registerFallbackValue.
knowledge_gap: >
  Kiểm thử trực tiếp vào backend thật khiến test chập chờn theo Wi-Fi; ngược lại lạm dụng `mocktail` để mock cả những class đơn giản hoặc kiểm tra cứng từng lời gọi nội bộ (`verify(...).called(1)` cho mọi helper) khiến bộ test vỡ vụn mỗi lần bạn đổi cấu trúc bên trong dù hành vi bên ngoài hoàn toàn đúng.
---

# Unit Testing and Mocking

## Vấn đề cần giải quyết

Giả sử bạn vừa viết xong `ExploreViewModel` nhận `TripRepository` và một `Result`/`Command` ([8.2.3 Design Patterns in Flutter](../../session_08/architecture/design_patterns_flutter.md)). Làm sao bạn kiểm chứng chắc chắn:

1. Khi server trả `500` hoặc mất mạng, `viewModel.loadTrips` chuyển sang trạng thái lỗi an toàn chứ không văng exception?
2. Bạn chạy 100 bài kiểm tra đó **ngay trên máy cá nhân không có Internet trong chưa tới 1 giây** mà không phải mở emulator?

Nhờ tách phụ thuộc qua interface + Constructor Injection ở [8.2.2 Dependency Injection](../../session_08/architecture/dependency_injection.md) và đặc tính **implicit interface** của mọi class trong Dart ([1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md)), bạn có thể tráo phần Data thật bằng **Fake** hoặc **Mock** cực kỳ gọn nhẹ.

## Sau khi học xong

- Giải thích được vai trò của group, setUp, tearDown và Matchers trong thư viện test / flutter_test.
- Phân biệt được khi nào nên tự viết Fake thuần Dart (hoặc MockClient / in-memory DB) và khi nào dùng thư viện Mock như mocktail hoặc mockito.
- Triển khai được Unit Test cho hàm async, Stream (emitsInOrder), ViewModel/Command và Riverpod hoặc BLoC mà không cần mạng.
- Nhận diện được các sai lầm phổ biến như mock quá sâu làm test dễ gãy khi refactor, quên reset mock hoặc thiếu registerFallbackValue.

## Unit Testing and Mocking là gì?

**Unit Test** là bài kiểm tra một đơn vị logic nhỏ (hàm, class, Repository, ViewModel) hoàn toàn cô lập trên Dart VM mà không cần khởi tạo cây Widget hay phần cứng thiết bị. Để cô lập đơn vị đó khỏi I/O (HTTP, SQLite, đồng hồ hệ thống), ta dùng các **Test Double** — phổ biến nhất là **Fake** (cài đặt rút gọn chạy thật bằng RAM) và **Mock** (đối tượng rỗng lập trình sẵn giá trị trả về và ghi lại lịch sử được gọi).

```mermaid
flowchart LR
    SUT["Unit đang test<br/>(ViewModel / UseCase / Repo)"] -->|"Phụ thuộc qua interface"| Choice{"Nên dùng Test Double nào?"}
    Choice -- "Kiểm hành vi + trạng thái ổn định<br/>(FakeRepo, http.MockClient, Drift RAM)" --> Fake["Fake thuần Dart<br/>Ít phụ thuộc thư viện, bền khi refactor"]
    Choice -- "Giả lập tình huống lỗi hiếm /<br/>Cần verify lời gọi chính xác" --> Mock["Mock (mocktail / mockito)<br/>when(...) → thenAnswer(...) → verify(...)"]
```

## Cách hoạt động

### 1. Bộ khung `flutter_test`: `group`, `setUp`, `tearDown` và Matchers

Mọi tệp test nằm trong thư mục `test/` với hậu tố `_test.dart` (theo quy ước Dart tooling):
- **`group('Tên nhóm', () { ... })`:** Gom các ca test cùng một chức năng hoặc class.
- **`setUp(() { ... })` & `tearDown(() { ... })`:** Chạy **trước và sau mỗi `test()`** bên trong `group`, giúp mỗi bài test nhận state sạch hoàn toàn (dù dùng `tearDown` để đóng `StreamController` hay in-memory database).
- **Matchers mạnh thay cho `==` đơn thuần:** `isA<Err<List<Trip>>>()`, `throwsA(isA<FormatException>())`, `containsAll(['A', 'B'])`, và với `Stream`: `expect(stream, emitsInOrder([0, 1, emitsDone]))`.

### 2. Fake vs `mocktail` vs `mockito`: chọn công cụ nào?

| Tiêu chí | **Fake thuần Dart** *(Ưu tiên số 1)* | **`mocktail`** *(Phổ biến nhất hiện nay)* | **`mockito`** |
|---|---|---|---|
| **Cách tạo** | `class FakeTripRepo implements TripRepository` | `class MockTripRepo extends Mock implements TripRepository` | Gắn `@GenerateNiceMocks([...])` + chạy `build_runner` |
| **Codegen** | Không | Không (nhờ null-safety & `any()` linh hoạt) | Có (`*.mocks.dart`) |
| **Độ bền khi refactor** | **Cao nhất** (compiler bắt ngay khi đổi interface) | Trung bình (dễ vỡ nếu test quá nhiều `verify` nội bộ) | Trung bình + phải chạy lại codegen |
| **Dùng khi nào?** | Fake cho `Repository`, `http.testing.MockClient` (bài 5.1.1), `NativeDatabase.memory()` (bài 6.1.2) | Cần giả lập nhanh lỗi mạng, kiểm chứng hàm `analytics.logEvent(...)` đúng tham số | Dự án cũ hoặc yêu cầu generate mock an toàn tuyệt đối theo codegen |

> [!TIP]
> Trong app mẫu `compass_app` của đội ngũ Flutter, các test chủ yếu dùng **Fake thuần Dart** (`FakeItineraryRepository`, `FakeAuthRepository`) nằm trong thư mục `testing/fakes/` dùng chung cho cả Unit Test, Widget Test và bản chạy `main_development.dart`! Chỉ khi test `ApiClient` hay cần đếm lời gọi side-effect mới dùng `mocktail`.

#### Ví dụ: kiểm thử `ExploreViewModel` với `MockTripRepository` (`mocktail`) cho cả ca thành công và lỗi

**Bài toán:** Ta có `ExploreViewModel` nhận `TripRepository` qua constructor và trả về `Result<List<Trip>>`. Hãy viết Unit Test kiểm chứng hai kịch bản cốt lõi: (a) repository trả `Result.ok` → `trips` cập nhật đủ dữ liệu và `errorMessage == null`, (b) repository trả `Result.error` → `errorMessage` được đặt đúng thông báo, và xác minh `repo.getTrips()` chỉ bị gọi đúng 1 lần.

**Luồng chạy:**

1. Trong `setUp()`, tạo `MockTripRepository` (kế thừa `Mock` của `mocktail`) và tiêm vào `ExploreViewModel(mockRepo)` — chuẩn bị dữ liệu giả sạch cho từng test.
2. Trong mỗi `test()`, dùng `when(() => mockRepo.getTrips()).thenAnswer(...)` để lập trình câu trả lời giả (trả `Ok` ở test 1, trả `Err` ở test 2) rồi gọi `await viewModel.loadTrips()`.
3. Dùng `expect(...)` kiểm tra trạng thái cuối (`isLoading == false`, `trips`, `errorMessage`) và `verify(() => mockRepo.getTrips()).called(1)` xác nhận không có lời gọi trùng lặp.

```mermaid
sequenceDiagram
    participant Runner as Test Runner (setUp)
    participant Mock as MockTripRepository (mocktail)
    participant VM as ExploreViewModel

    Runner->>Mock: (1) Khởi tạo mockRepo mới & tiêm vào VM
    Runner->>Mock: (2) when(() => mockRepo.getTrips()).thenAnswer(...)
    Runner->>VM: (2) await viewModel.loadTrips()
    VM->>Mock: getTrips()
    Mock-->>VM: Result.ok(trips) / Result.error(Exception)
    Runner->>VM: (3) expect(vm.trips / vm.errorMessage)
    Runner->>Mock: (3) verify(() => mockRepo.getTrips()).called(1)
```

**Code:**

```dart
// test/ui/explore/explore_viewmodel_test.dart
import 'package:flutter_test/flutter_test.dart';
import 'package:mocktail/mocktail.dart';

class Trip {
  const Trip({required this.id, required this.title});
  final String id;
  final String title;
}

sealed class Result<T> {
  const Result();
}

final class Ok<T> extends Result<T> {
  const Ok(this.value);
  final T value;
}

final class Err<T> extends Result<T> {
  const Err(this.error);
  final Exception error;
}

abstract interface class TripRepository {
  Future<Result<List<Trip>>> getTrips();
}

class ExploreViewModel {
  ExploreViewModel(this._repo);
  final TripRepository _repo;

  bool isLoading = false;
  List<Trip> trips = const [];
  String? errorMessage;

  Future<void> loadTrips() async {
    isLoading = true;
    errorMessage = null;
    final res = await _repo.getTrips();
    switch (res) {
      case Ok<List<Trip>>(:final value):
        trips = value;
      case Err<List<Trip>>():
        errorMessage = 'Không tải được danh sách chuyến đi';
    }
    isLoading = false;
  }
}

class MockTripRepository extends Mock implements TripRepository {}

void main() {
  late MockTripRepository mockRepo;
  late ExploreViewModel viewModel;

  setUp(() {
    mockRepo = MockTripRepository();                             // (1) Cách ly state giữa từng test case
    viewModel = ExploreViewModel(mockRepo);
  });

  group('ExploreViewModel.loadTrips', () {
    test('cập nhật trips và tắt loading khi Repository trả Ok', () async {
      const sample = [Trip(id: 'hn-01', title: 'Hà Nội — Ninh Bình')];
      when(() => mockRepo.getTrips()).thenAnswer(                  // (2) Lập trình kết quả giả trả về
        (_) async => const Ok(sample),
      );

      await viewModel.loadTrips();                                 // (2) Thực thi logic cần test

      expect(viewModel.isLoading, isFalse);                        // (3) Kiểm chứng trạng thái đầu ra
      expect(viewModel.errorMessage, isNull);
      expect(viewModel.trips, hasLength(1));
      verify(() => mockRepo.getTrips()).called(1);                 // (3) Đảm bảo gọi Repository đúng 1 lần
    });

    test('đặt errorMessage khi Repository trả Err', () async {
      when(() => mockRepo.getTrips()).thenAnswer(
        (_) async => Err(Exception('500 Server Error')),
      );

      await viewModel.loadTrips();

      expect(viewModel.isLoading, isFalse);
      expect(viewModel.trips, isEmpty);
      expect(viewModel.errorMessage, isNotNull);
    });
  });
}
```

**Kết quả:** Chạy `flutter test test/ui/explore/explore_viewmodel_test.dart`, cả 2 test case hoàn tất trong vài chục mili-giây không cần mạng hay emulator.

## Ví dụ thực tế

1. **Test Riverpod Provider cô lập với `ProviderContainer(overrides: ...)`:** Dùng `ProviderContainer.test(...)` (Riverpod 3.x tự động `dispose()` container sau test) hoặc `addTearDown(container.dispose)` để không bao giờ rò rỉ state giữa các bài test ([4.2.2 Riverpod](../../session_04/state/riverpod.md)).
2. **Test `Bloc` / `Cubit` bằng `blocTest`:** Gói `bloc_test` cung cấp `build`, `act`, `expect` và tự động `close()` bloc sau mỗi ca kiểm thử ([4.2.3 BLoC and Cubit](../../session_04/state/bloc_cubit.md)).

## Khi nào nên và không nên dùng

- **Luôn viết Unit Test nhiều nhất (60–70% tổng số test)** cho mọi logic tính toán, parser JSON (`fromJson`/`toJson` ở [5.1.2 JSON Serialization and Codegen](../../session_05/networking/json_serialization_codegen.md)), Repository (kèm interceptor/storage) và ViewModel/Bloc/Provider.
- **Không nên viết Unit Test cho getter/setter rỗng** hoặc cố ép kiểm thử mã dựng UI (`Padding`, màu sắc `BoxDecoration`) bằng mock — phần bố cục giao diện thuộc về [11.1.2 Widget Testing and Golden Tests](widget_golden_testing.md).

## Sai lầm thường gặp

1. **Dùng `any()` trong `mocktail` cho custom type mà quên `registerFallbackValue`:** Khi mock hàm `repo.saveTrip(Trip trip)` với `when(() => mockRepo.saveTrip(any()))`, `mocktail` sẽ ném `Bad state: ... registerFallbackValue was not previously called` nếu bạn chưa gọi `setUpAll(() => registerFallbackValue(const FakeTrip()))`.
2. **Kiểm thử tương tác quá chặt (`verify` mọi hàm phụ) thay vì kiểm thử kết quả:** Nếu ViewModel trước đây gọi `getCache()` rồi `fetchRemote()`, sau này bạn gom vào `getTrips()`, bộ test đầy rẫy `verify(() => repo.getCache()).called(1)` sẽ đỏ hàng loạt dù tính năng vẫn chạy đúng! Ưu tiên dùng **Fake** và kiểm tra đầu ra/trạng thái thay vì soi từng bước gọi bên trong.
3. **Không dùng `package:clock` hoặc truyền `DateTime Function() now` khi test logic theo thời gian:** Gọi thẳng `DateTime.now()` bên trong code nghiệp vụ khiến bài test "hết hạn token sau 5 phút" bị phụ thuộc đồng hồ hệ thống; truyền `Clock` hoặc hàm `DateTime Function()` có thể tráo bằng giá trị cố định ngay trong Unit Test.

## Trade-offs

- **Fake tự viết vs thư viện `mocktail`:**
  - *Fake:* Tốn 10–20 dòng tạo class ban đầu, nhưng dùng lại được ở nhiều file test và thậm chí cả môi trường dev offline (`providersLocal`), không bị ràng buộc reflection/stubbing và được Dart analyzer kiểm tra kiểu chặt chẽ.
  - *`mocktail`:* Rất nhanh để giả lập 10 kịch bản lỗi khác nhau (`TimeoutException`, `401`, `503`) chỉ bằng 2 dòng `when().thenAnswer()`, nhưng dễ dẫn tới lạm dụng `verify` làm test cứng nhắc.

## Lịch sử phát triển

Hệ sinh thái test của Dart phát triển từ gói `test` thuần (2015+) kết hợp `mockito`. Khi **Sound Null Safety** ra mắt ở Dart 2.12 (2021), `mockito` buộc phải dùng `build_runner` sinh `*.mocks.dart` để vượt qua trình kiểm tra non-nullable — mở đường cho **`mocktail`** (do Felix Angelov — tác giả `bloc` phát triển) vươn lên làm thư viện mock phổ biến nhất Flutter nhờ không cần bước codegen nào.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [Session 11 Overview](../index.md), [8.2.2 Dependency Injection](../../session_08/architecture/dependency_injection.md), [8.2.3 Design Patterns in Flutter](../../session_08/architecture/design_patterns_flutter.md), [1.2.5 Classes, Mixins and Sealed Types](../../session_01/dart/classes_mixins_sealed.md) (`implements` tạo Fake/Mock).
- **Học tiếp theo lộ trình:**
  - [11.1.2 Widget Testing and Golden Tests](widget_golden_testing.md): đưa `FakeTripRepository` vừa viết vào kiểm thử giao diện và chụp ảnh chuẩn.
  - [11.1.3 Integration Testing and TDD Workflow](integration_tdd.md): ghép vào quy trình Red → Green → Refactor hoàn chỉnh.

## Tham khảo

- [An introduction to unit testing](https://docs.flutter.dev/cookbook/testing/unit/introduction) & [Mock dependencies using Mockito / Fake](https://docs.flutter.dev/cookbook/testing/unit/mocking), docs.flutter.dev.
- Package [`mocktail`](https://pub.dev/packages/mocktail) & [`test`](https://pub.dev/packages/test), pub.dev.
