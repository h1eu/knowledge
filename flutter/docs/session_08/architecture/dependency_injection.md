---
id: flutter.architecture.dependency_injection
title: Dependency Injection
summary: Tiêm phụ thuộc (Dependency Injection) trong Flutter để tách rời việc lắp ráp đối tượng ở Composition Root khỏi logic nghiệp vụ, giúp hoán đổi mượt giữa cấu hình chạy thật (`Remote`) và thử nghiệm/test (`Local`/`Fake`). Phân tích đầy đủ ba công cụ phổ biến nhất — `package:provider` (khuyến nghị của `compass_app`, kèm route-scoped ViewModel), Riverpod (`ProviderScope.overrides`), và `get_it` + `injectable` (kèm async dependency và user-session scoping) — cùng đối chiếu vòng đời với Hilt/Koin bên Android.
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 26 phút
tags: [flutter, session-08, architecture, dependency-injection, provider, riverpod, get-it, injectable]
prerequisites: [flutter.architecture.app_architecture_layers, flutter.state.provider, flutter.state.riverpod]
related: [flutter.session08.overview, flutter.navigation.go_router_navigator2, flutter.architecture.design_patterns_flutter]
learning_outcomes:
  - Giải thích được bản chất của Constructor Injection và Composition Root trong việc tách biệt nơi tạo phụ thuộc khỏi ViewModel, UseCase và Repository.
  - Phân biệt được cơ chế và vòng đời của ba lựa chọn DI phổ biến trong Flutter (`package:provider`, Riverpod, và `get_it` + `injectable`) cùng đối chiếu với Hilt/Koin bên Android.
  - Triển khai được Composition Root cho phép hoán đổi `Remote` ↔ `Local`/`Fake`, khởi tạo async dependencies lúc boot app và quản lý scope theo màn hình hoặc phiên đăng nhập.
  - Áp dụng được quy tắc dùng `get_it` đúng cách để không biến Service Locator thành biến toàn cục ẩn danh.
  - Nhận diện được và sửa các lỗi DI thường gặp: gọi `GetIt.I<T>()` trong `build()`, đăng ký ViewModel là singleton, sai thứ tự `MultiProvider`, lạm dụng `Provider.value` và quên reset scope khi đăng xuất.
knowledge_gap: >
  Tự khởi tạo cứng `ApiClient()` hoặc `AppDatabase()` bên trong ViewModel hay Repository khiến toàn bộ cây phụ thuộc bị khóa chặt — không thể thay bằng Fake khi viết Unit Test hoặc chạy bản demo offline; còn dùng `get_it` theo thói quen gọi `GetIt.I<Repo>()` thẳng trong `build()` hoặc đăng ký ViewModel là singleton làm che giấu phụ thuộc, rò rỉ state màn hình cũ và làm lộ dữ liệu người dùng cũ sau khi đăng xuất.
---

# Dependency Injection

## Vấn đề cần giải quyết

Sau khi chia ứng dụng thành View, ViewModel, Repository và Service ở [8.2.1 App Architecture and Layers](app_architecture_layers.md), câu hỏi tiếp theo là: **ai là người tạo ra các đối tượng đó và nối chúng lại với nhau?**

Nếu để mỗi lớp tự `new` các phụ thuộc ngay bên trong mình, mọi lợi ích của kiến trúc phân tầng lập tức bị vô hiệu hóa:

```dart
// Khởi tạo cứng phụ thuộc bên trong lớp: nhìn gọn nhưng khóa chặt toàn bộ cây phụ thuộc.
class ExploreViewModel extends ChangeNotifier {
  final _repo = TripRepositoryRemote(TripApiService(Dio())); // (A) Không thể thay bằng Fake khi test
  final _db = AppDatabase();                                 // (B) Mở kết nối SQLite riêng rẽ
  // (C) Không rõ ai chịu trách nhiệm gọi _db.close() khi không dùng nữa
}
```

Đoạn code trên gây ra bốn hệ quả trực tiếp:

1. **Không thể hoán đổi khi dev offline hoặc chạy test:** Muốn chạy Unit Test với `FakeTripRepository` hoặc chạy bản demo offline (`TripRepositoryLocal`) mà không cần server đều bất khả thi nếu không sửa thẳng code của `ExploreViewModel`.
2. **Trùng lặp tài nguyên đắt đỏ:** Hai màn hình tự tạo hai `AppDatabase()` hoặc hai `Dio()` riêng lẻ làm hỏng connection pool, tốn RAM và gây khóa tệp SQLite.
3. **Không kiểm soát được vòng đời (`dispose` / `close`):** Khi người dùng đóng màn hình hoặc đăng xuất sang tài khoản khác, không có nơi tập trung để hủy các dịch vụ hay xóa cache thuộc phiên cũ.
4. **Phụ thuộc chìm:** Nhìn vào `ExploreViewModel()` không hề biết bên dưới nó đang cần mạng, cần SQLite hay cần token đăng nhập.

Giải pháp là **Constructor Injection** kết hợp gom toàn bộ việc lắp ráp vào một **Composition Root** duy nhất ở điểm vào ứng dụng.

## Sau khi học xong

- Giải thích được bản chất của Constructor Injection và Composition Root trong việc tách biệt nơi tạo phụ thuộc khỏi ViewModel, UseCase và Repository.
- Phân biệt được cơ chế và vòng đời của ba lựa chọn DI phổ biến trong Flutter (`package:provider`, Riverpod, và `get_it` + `injectable`) cùng đối chiếu với Hilt/Koin bên Android.
- Triển khai được Composition Root cho phép hoán đổi `Remote` ↔ `Local`/`Fake`, khởi tạo async dependencies lúc boot app và quản lý scope theo màn hình hoặc phiên đăng nhập.
- Áp dụng được quy tắc dùng `get_it` đúng cách để không biến Service Locator thành biến toàn cục ẩn danh.
- Nhận diện được và sửa các lỗi DI thường gặp: gọi `GetIt.I<T>()` trong `build()`, đăng ký ViewModel là singleton, sai thứ tự `MultiProvider`, lạm dụng `Provider.value` và quên reset scope khi đăng xuất.

## Dependency Injection là gì?

**Dependency Injection (DI)** là kỹ thuật truyền các đối tượng phụ thuộc từ bên ngoài (chủ yếu qua constructor) vào một lớp thay vì để lớp đó tự khởi tạo chúng, đồng thời tập trung toàn bộ việc lắp ráp đối tượng tại một **Composition Root** ở đầu ứng dụng nhằm thực thi [Dependency Inversion Principle](../../../../knowledge/design-principles/02-solid/solid-dip.md).

**Mental model: bảng điện tổng của ngôi nhà.** Thay vì mỗi thiết bị (tủ lạnh, điều hòa) phải tự kéo một đường dây điện riêng ra trạm biến áp ngoài phố, mọi nguồn điện (`Remote` / `Local` / `Fake`) được đấu nối tập trung tại **tủ cầu dao tổng (Composition Root)** ngay cửa vào; khi cần chạy máy phát dự phòng lúc cúp điện (dev offline hoặc test), bạn chỉ gạt cầu dao ở tủ tổng mà không phải đục tường sửa dây bên trong từng thiết bị.

```mermaid
flowchart TB
    Root["Composition Root<br/>(main_dev.dart / main_prod.dart / test)"] -->|"Chọn bộ cấu hình"| Sw{"Môi trường chạy?"}
    Sw -- "Production" --> Remote["Remote Graph:<br/>DioClient + TripRepositoryRemote"]
    Sw -- "Dev Offline / Test" --> Fake["Local / Fake Graph:<br/>LocalSeedService + TripRepositoryLocal"]
    Remote & Fake -->|"Tiêm qua Constructor"| VM["ExploreViewModel(TripRepository)"]
    VM --> UI["ExploreView"]
```

## Cách hoạt động

### 1. Constructor Injection thuần Dart và Composition Root

Điều đầu tiên cần nhớ: **DI là một nguyên lý thiết kế, không phải một thư viện.** Ngay cả khi không cài bất kỳ package nào, bạn vẫn làm DI đầy đủ chỉ bằng **Constructor Injection**:

```dart
// Không cần thư viện DI nào: lớp chỉ khai báo phụ thuộc nó cần qua interface ở constructor
class WeatherViewModel extends ChangeNotifier {
  WeatherViewModel(this._weatherRepo);
  final WeatherRepository _weatherRepo;
}
```

Các thư viện như `provider`, Riverpod hay `get_it` chỉ giải quyết phần **tự động lắp ráp, quản lý vòng đời (scope/dispose) và truyền phụ thuộc đi xa** ở Composition Root mà không phải truyền tay 10 tham số qua 5 tầng Widget trung gian.

### 2. DI gắn cây Widget với `package:provider` (mẫu `compass_app`)

Trong hướng dẫn chính thức của Flutter (`compass_app`), **`package:provider`** là công cụ DI mặc định nhờ sự đơn giản và bám sát vòng đời cây Widget:

- **Tầng gốc (`MultiProvider` ở `main`):** Chứa các thành phần sống suốt vòng đời app (`ApiClient`, `AppDatabase`, `AuthRepository`, các `Repository` dữ liệu). Các `Provider` xếp theo thứ tự từ trên xuống dưới; `Provider` phía dưới đọc phụ thuộc phía trên bằng `context.read<T>()` (hoặc `ProxyProvider` nếu cần cập nhật lại khi phụ thuộc phía trên thay đổi).
- **Tầng màn hình (Route-scoped `ChangeNotifierProvider`):** `ViewModel` không đặt ở root `MultiProvider` mà được tạo ngay trong `GoRoute.builder` (bài [8.1.1 GoRouter and Navigator 2.0](../navigation/go_router_navigator2.md)). Khi màn hình đóng (`pop`), `ChangeNotifierProvider` tự gọi `dispose()` trên `ViewModel` — không bao giờ rò rỉ state màn hình cũ.
- **Tách `providersRemote` và `providersLocal`:** Hai danh sách `List<SingleChildWidget>` cùng đăng ký chung các kiểu interface (`Provider<TripRepository>`), chỉ khác cài đặt bên trong.

#### Ví dụ: Composition Root hoán đổi `Remote` ↔ `Local` và scope `ViewModel` theo `GoRoute`

**Bài toán:** Ứng dụng cần chạy bản `Remote` (đọc từ `ApiClient`) ở production và bản `Local` (đọc dữ liệu mẫu trong máy) khi dev offline, đồng thời đảm bảo `ExploreViewModel` tự động được hủy khi người dùng rời màn hình `/explore`.

**Luồng chạy:**

1. Khai báo interface `TripRepository` và tiêm vào constructor `ExploreViewModel(this._repo)` (Constructor Injection thuần).
2. Trong `dependencies.dart`, tách hai danh sách `providersRemote` và `providersLocal`, đều cung cấp cùng kiểu `Provider<TripRepository>` (kèm hàm `dispose` dọn tài nguyên khi cần).
3. Ở `main_development.dart` hoặc `main_production.dart`, bọc gốc app bằng `MultiProvider(providers: ...)`.
4. Ở `GoRoute(path: '/explore')`, tạo `ChangeNotifierProvider(create: (ctx) => ExploreViewModel(ctx.read<TripRepository>())..load())` để `ViewModel` chỉ sống đúng vòng đời màn hình đó.

```mermaid
sequenceDiagram
    participant Main as main() / MultiProvider
    participant Repo as Provider<TripRepository>
    participant Route as GoRoute('/explore')
    participant VM as ExploreViewModel
    Main->>Repo: (2, 3) Nạp providersRemote hoặc providersLocal
    Route->>Repo: (4) context.read<TripRepository>()
    Route->>VM: (1, 4) Tạo ExploreViewModel(repo) theo vòng đời Route
    Note over Route,VM: Khi pop Route → ChangeNotifierProvider tự gọi VM.dispose()
```

**Code:**

```dart
// lib/config/dependencies.dart — (2) Composition Root chuẩn compass_app
import 'package:provider/provider.dart';
import 'package:provider/single_child_widget.dart';

abstract interface class TripRepository {
  Future<List<String>> fetchTitles();
}

class ApiClient {
  Future<List<String>> getTripTitles() async => ['Đà Lạt (Remote)', 'Huế (Remote)'];
  void close() {}
}

class TripRepositoryRemote implements TripRepository {
  TripRepositoryRemote(this._api);
  final ApiClient _api;
  @override
  Future<List<String>> fetchTitles() => _api.getTripTitles();
}

class TripRepositoryLocal implements TripRepository {
  @override
  Future<List<String>> fetchTitles() async => const ['Đà Lạt (Local)', 'Sa Pa (Local)'];
}

List<SingleChildWidget> get providersRemote => [
  Provider<ApiClient>(
    create: (_) => ApiClient(),
    dispose: (_, client) => client.close(), // Dọn tài nguyên khi Provider unmount
  ),
  Provider<TripRepository>(
    create: (context) => TripRepositoryRemote(context.read<ApiClient>()), // Đọc từ trên xuống
  ),
];

List<SingleChildWidget> get providersLocal => [
  Provider<TripRepository>(create: (_) => TripRepositoryLocal()),
];

// lib/routing/app_router.dart — (4) Scope ViewModel theo từng màn hình (Route)
GoRoute(
  path: '/explore',
  builder: (context, state) => ChangeNotifierProvider(
    create: (ctx) => ExploreViewModel(ctx.read<TripRepository>())..load(),
    child: const ExploreScreen(),
  ),
);
```

**Kết quả:** Chạy `flutter run -t lib/main_development.dart` dùng ngay `providersLocal` không cần server; chạy `main_production.dart` dùng `providersRemote`; mỗi lần đóng màn `/explore`, `ExploreViewModel.dispose()` được gọi tự động.

### 3. DI phản ứng ngoài `BuildContext` với Riverpod

Nếu dự án đã chọn Riverpod cho state management ([4.2.2 Riverpod](../../session_04/state/riverpod.md)), **bản thân Riverpod đã là một hệ thống DI hoàn chỉnh**, không cần cài thêm `provider` hay `get_it`:

- Các phụ thuộc nối với nhau thành **đồ thị có hướng (DAG)** qua `ref.watch(...)` / `ref.read(...)` mà không cần `BuildContext` — gọi được ngay từ tầng Repository, UseCase hay `GoRouter`.
- **An toàn kiểu lúc biên dịch:** Không thể xảy ra `ProviderNotFoundException` lúc runtime vì mỗi provider là một biến Dart toàn cục (chỉ là *khai báo*, trạng thái thực nằm trong `ProviderScope`).
- **Hoán đổi cực gọn bằng `overrides`:** Trong `main_development.dart` hoặc trong test, truyền `overrides: [weatherRepoProvider.overrideWithValue(FakeWeatherRepo())]` vào `ProviderScope` (hoặc `ProviderContainer` cho Unit Test thuần Dart).

#### Ví dụ: đồ thị phụ thuộc và hoán đổi `overrides` trong Riverpod

**Bài toán:** Ứng dụng dự báo thời tiết có `WeatherApiClient` → `WeatherRepository` → `ForecastController`. Cần chạy Unit Test cho `ForecastController` bằng `FakeWeatherRepository` mà không dựng cây Widget.

```dart
// weather_providers.dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

final weatherApiProvider = Provider<WeatherApiClient>((ref) {
  final client = WeatherApiClient();
  ref.onDispose(client.close); // Tự dọn tài nguyên khi container bị dispose
  return client;
});

final weatherRepoProvider = Provider<WeatherRepository>((ref) {
  return WeatherRepositoryRemote(ref.watch(weatherApiProvider));
});

final forecastProvider = FutureProvider.autoDispose.family<Forecast, String>((ref, city) {
  return ref.watch(weatherRepoProvider).getForecast(city);
});

// test/forecast_provider_test.dart — Test thuần Dart bằng ProviderContainer.overrides
void main() {
  test('forecastProvider trả dữ liệu từ FakeWeatherRepository', () async {
    final container = ProviderContainer(
      overrides: [
        weatherRepoProvider.overrideWithValue(FakeWeatherRepository(tempC: 26)),
      ],
    );
    addTearDown(container.dispose);

    final forecast = await container.read(forecastProvider('Hanoi').future);
    expect(forecast.tempC, 26);
  });
}
```

**Kết quả:** Không cần `MaterialApp` hay `BuildContext`; `ProviderContainer` tạo đồ thị cô lập hoàn toàn cho từng bài test và tự dọn sạch bằng `addTearDown(container.dispose)`.

### 4. Service Locator với `get_it` và codegen compile-time với `injectable`

`get_it` là một **Service Locator** cực nhanh (tra cứu kiểu `O(1)` theo `Type`), rất phổ biến ở các dự án dùng **BLoC/Cubit** hoặc team quen với Hilt/Koin bên Android. Các phương thức đăng ký cốt lõi:

| Phương thức `get_it` | Thời điểm tạo | Vòng đời | Dùng cho |
|---|---|---|---|
| `registerSingleton<T>(obj)` | Ngay lúc gọi đăng ký | Sống tới khi reset/popScope | Thứ cần sẵn ngay từ frame đầu (vd `AppConfig`, `Logger`) |
| `registerLazySingleton<T>(() => ...)` | Lần đầu được `getIt<T>()` gọi | Tái sử dụng suốt vòng đời scope | `Dio`, `AppDatabase`, `AuthRepository`, các `Repository` |
| `registerFactory<T>(() => ...)` | **Tạo mới mỗi lần gọi** | Do nơi tạo tự quản lý (`BlocProvider`) | `ViewModel`, `Bloc`, `Cubit`, `UseCase` ngắn hạn |
| `registerSingletonAsync<T>(() async => ...)` | Bất đồng bộ lúc khởi động | Sống sau khi `await getIt.allReady()` | `SharedPreferencesAsync`, `AppDatabase` có migration async |

**Hai tính năng nâng cao làm nên sức mạnh của `get_it` + `injectable`:**

1. **User Session Scope (`pushNewScope` / `popScope`):** Khi người dùng đăng nhập, đẩy một scope mới chứa các Repository/Cache gắn với tài khoản đó; khi người dùng đăng xuất, gọi `await getIt.popScope()` → `get_it` tự động gọi callback `dispose` của mọi singleton trong scope đó và xóa sạch dữ liệu phiên cũ!
2. **Codegen với `injectable`:** `get_it` thuần chỉ kiểm tra đăng ký lúc runtime; thêm package `injectable` + `injectable_generator` giúp gắn annotation (`@lazySingleton`, `@injectable`, `@preResolve`, `@Environment('dev')`) và để `build_runner` sinh tệp `injection.config.dart` — thiếu phụ thuộc hay có vòng lặp phụ thuộc sẽ báo lỗi **ngay lúc sinh code**.

> [!WARNING]
> **Quy tắc sống còn khi dùng `get_it`:** Chỉ gọi `getIt<T>()` ở **Composition Root / Route builder / điểm vào màn hình** để truyền vào constructor (ví dụ `BlocProvider(create: (_) => getIt<ChatBloc>())`). Tuyệt đối không gọi `GetIt.I<AuthRepo>()` rải rác bên trong các hàm nghiệp vụ hay trong `Widget.build()`, nếu không class sẽ bị ẩn phụ thuộc và rất khó test.

#### Ví dụ: khởi tạo async dependency và quản lý scope phiên đăng nhập với `get_it` + `injectable`

**Bài toán:** Ứng dụng nhắn tin cần đợi `SharedPreferencesWithCache` khởi tạo bất đồng bộ trước khi vào app, dùng chung `Dio` toàn app, nhưng `ConversationCacheRepository` chỉ được tồn tại **trong phiên đăng nhập** và phải tự hủy sạch khi người dùng bấm đăng xuất.

**Luồng chạy:**

1. Lúc khởi động (`main()`), `configureCoreDependencies()` đăng ký `SharedPreferencesWithCache` bằng `registerSingletonAsync` và `Dio` bằng `registerLazySingleton`, sau đó `await getIt.allReady()`.
2. Khi người dùng đăng nhập thành công (`userId`), gọi `pushUserSessionScope(userId)` — `get_it` tạo một scope mới đăng ký `ConversationCacheRepository(userId)` có hàm `dispose: (repo) => repo.clearMemory()`.
3. Các màn hình chat lấy `ChatCubit` bằng `getIt<ChatCubit>()` (`registerFactory`, tự tiêm `ConversationCacheRepository` từ scope hiện tại).
4. Khi người dùng đăng xuất, gọi `await popUserSessionScope()` → `get_it` tự gọi `repo.clearMemory()` và gỡ toàn bộ phụ thuộc của user cũ.

```mermaid
sequenceDiagram
    participant Main as main()
    participant DI as GetIt Container
    participant Auth as AuthFlow
    Main->>DI: (1) registerSingletonAsync(Prefs) & registerLazySingleton(Dio)
    Main->>DI: (1) await getIt.allReady()
    Auth->>DI: (2) pushNewScope('user-session') → đăng ký ConversationCacheRepo(userId)
    Note over DI: (3) Màn hình lấy ChatCubit qua registerFactory
    Auth->>DI: (4) popScopesTill('user-session') khi đăng xuất
    DI->>DI: Tự động gọi dispose() xóa sạch cache phiên cũ
```

**Code:**

```dart
// lib/di/service_locator.dart — Dùng get_it thuần (kèm async + session scope)
import 'package:get_it/get_it.dart';

final getIt = GetIt.instance;

Future<void> configureCoreDependencies() async {
  getIt.registerSingletonAsync<AppStorage>(() async {              // (1) Phụ thuộc bất đồng bộ
    final storage = AppStorage();
    await storage.init();
    return storage;
  });

  getIt.registerLazySingleton<ApiClient>(
    () => ApiClient(getIt<AppStorage>()),
    dispose: (client) => client.close(),
  );

  await getIt.allReady();                                         // (1) Đợi mọi async singleton sẵn sàng
}

void pushUserSessionScope(String userId) {
  getIt.pushNewScope(                                             // (2) Scope riêng cho phiên đăng nhập
    scopeName: 'user-session',
    init: (scope) {
      scope.registerLazySingleton<ConversationCacheRepository>(
        () => ConversationCacheRepository(
          userId: userId,
          api: getIt<ApiClient>(),
        ),
        dispose: (repo) => repo.clearMemory(),                    // (4) Tự dọn khi popScope
      );
      scope.registerFactory<ChatCubit>(                           // (3) Mỗi màn hình chat 1 instance mới
        () => ChatCubit(getIt<ConversationCacheRepository>()),
      );
    },
  );
}

Future<void> popUserSessionScope() async {
  if (getIt.hasScope('user-session')) {
    await getIt.popScopesTill('user-session');                    // (4) Hủy sạch phiên cũ
  }
}
```

Và cách viết tương đương khi dùng **`injectable`** để kiểm tra lúc biên dịch:

```dart
// lib/di/register_module.dart — Khai báo thư viện bên thứ ba & async với @module
import 'package:injectable/injectable.dart';

@module
abstract class RegisterModule {
  @preResolve // Tự await trước khi configureDependencies() hoàn tất
  Future<AppStorage> get storage async {
    final s = AppStorage();
    await s.init();
    return s;
  }
}

@Environment('prod')
@LazySingleton(as: TripRepository)
class TripRepositoryRemote implements TripRepository {
  TripRepositoryRemote(this._api);
  final ApiClient _api;
  // ...
}

@Environment('dev')
@LazySingleton(as: TripRepository)
class TripRepositoryLocal implements TripRepository {
  // ...
}

@injectable // Tương đương registerFactory: tạo mới mỗi lần gọi
class ExploreViewModel {
  ExploreViewModel(this._repo);
  final TripRepository _repo;
}
```

**Kết quả:** Chỉ cần gọi `await configureDependencies(environment: 'dev')` hay `'prod'` ở `main()`; nếu quên đăng ký `ApiClient` cho `TripRepositoryRemote`, `dart run build_runner build` sẽ báo lỗi ngay lập tức trước khi chạy app.

### 5. Khởi tạo Async Dependencies lúc boot app

Hầu hết ứng dụng thật đều có phụ thuộc cần `await` trước khi dùng (`SharedPreferencesWithCache`, `AppDatabase`, `Firebase.initializeApp()`). Ba cách xử lý sạch tương ứng với 3 công cụ:

- **Với `provider`:** `await` khởi tạo ngay trong `main()` (sau `WidgetsFlutterBinding.ensureInitialized()`), rồi truyền instance đã sẵn sàng vào `providersRemote(prefs: prefs, db: db)`.
- **Với Riverpod:** Tạo `final sharedPrefsProvider = Provider<SharedPreferencesWithCache>((_) => throw UnimplementedError());`, `await` trong `main()`, rồi truyền `ProviderScope(overrides: [sharedPrefsProvider.overrideWithValue(prefs)])`.
- **Với `get_it` / `injectable`:** Dùng `registerSingletonAsync` + `await getIt.allReady()` (hoặc `@preResolve` của `injectable`).

## Deep Dive: Vòng đời Scope và đối chiếu với Hilt / Koin bên Android

Nếu bạn đã quen Android ([Android 7.1.5.0 Dependency Injection Overview](../../../../knowledge/android/docs/session_07/design_pattern/di/overview.md) và [Android 7.1.5.3 Hilt](../../../../knowledge/android/docs/session_07/design_pattern/di/hilt.md)), ánh xạ dưới đây giúp bạn không chọn nhầm vòng đời trong Flutter:

| Vòng đời (Scope) | Android (Hilt) | `package:provider` | Riverpod | `get_it` |
|---|---|---|---|---|
| **Toàn ứng dụng** | `@Singleton` (`SingletonComponent`) | `Provider` ở root `MultiProvider` | `Provider` không `autoDispose` (hoặc `keepAlive: true`) | `registerLazySingleton` ở root scope |
| **Theo phiên đăng nhập** | Custom Component / Subcomponent | `ProxyProvider` phụ thuộc `AuthRepo` hoặc `KeyedSubtree` theo `userId` | `Provider` `ref.watch(authUserProvider)` (tự tạo lại & dispose khi user đổi) | `pushNewScope('user-session')` / `popScopesTill` |
| **Theo màn hình / Route** | `@ViewModelScoped` | `ChangeNotifierProvider` đặt trong `GoRoute.builder` | `@riverpod` mặc định (`autoDispose` khi không còn widget `watch`) | `registerFactory` + truyền vào `BlocProvider` của màn hình |
| **Mỗi lần gọi tạo mới** | Không gắn scope (Unscoped) | Hàm factory tạo mới | Không dùng provider (hoặc `registerFactory`) | `registerFactory` |

**Bên dưới cơ chế tra cứu khác nhau thế nào?**
- `provider` duyệt ngược lên cây `Element` thông qua bảng băm `InheritedElement` ở `BuildContext` (`O(1)` trên thực tế, nhưng **chỉ nhìn thấy được những gì nằm phía trên widget hiện tại**).
- Riverpod giữ một `Map<ProviderBase, ProviderElement>` trong `ProviderContainer` ở gốc `ProviderScope`, theo dõi đồ thị phụ thuộc reactive để tự hủy (`autoDispose`) khi số listener về 0.
- `get_it` giữ một stack các `Scope`, mỗi scope là một bảng băm ánh xạ `Type` (và `instanceName` nếu có) → factory/instance; khi tra cứu `getIt<T>()`, nó tìm từ scope trên cùng xuống gốc.

## Ví dụ thực tế

### Ví dụ: hai entry point `main_development.dart` và `main_production.dart` dùng chung một codebase

Đây là mẫu chuẩn trong `compass_app` (kết hợp với [12.1.1 Flavors and Environments](../../session_12/release/flavors_environments.md)): cùng một `MainApp`, chỉ khác đúng danh sách provider truyền vào ở điểm khởi chạy:

```dart
// lib/main_development.dart — Chạy offline/local hoàn toàn không cần backend
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'config/dependencies.dart';
import 'main_app.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  runApp(
    MultiProvider(
      providers: providersLocal,
      child: const MainApp(),
    ),
  );
}

// lib/main_production.dart — Chạy với backend thật
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'config/dependencies.dart';
import 'main_app.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final storage = await AppStorage.create(); // Async dependency được await trước runApp
  runApp(
    MultiProvider(
      providers: providersRemote(storage: storage),
      child: const MainApp(),
    ),
  );
}
```

### Ví dụ: hoán đổi Repository trong Widget Test với Riverpod `ProviderScope.overrides`

```dart
// test/explore_screen_test.dart
testWidgets('ExploreScreen hiển thị dữ liệu từ FakeTripRepository', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [
        tripRepositoryProvider.overrideWithValue(FakeTripRepository(items: const ['Huế', 'Hội An'])),
      ],
      child: const MaterialApp(home: ExploreScreen()),
    ),
  );
  await tester.pumpAndSettle();

  expect(find.text('Huế'), findsOneWidget);
  expect(find.text('Hội An'), findsOneWidget);
});
```

## So sánh với các cách tiếp cận khác

| Giải pháp | Cần `BuildContext`? | Kiểm tra compile-time? | Cần `build_runner`? | Tự `dispose` theo màn hình? | Phù hợp nhất với |
|---|---|---|---|---|---|
| **Constructor Injection tay** | Không | Có | Không | Tự quản lý | App nhỏ (3–5 màn hình), thư viện thuần Dart |
| **`package:provider`** | Có (`context.read`) | Không (runtime) | Không | **Có** (theo cây Widget) | App MVVM/`ChangeNotifier` chuẩn `compass_app` |
| **Riverpod** | Không (dùng `ref`) | **Có** | Tùy chọn (`riverpod_generator`) | **Có** (`autoDispose`) | App đã chọn Riverpod làm state management |
| **`get_it` thuần** | Không | Không (runtime) | Không | Phải tự phối hợp `BlocProvider`/scope | App vừa dùng BLoC/Cubit, muốn build nhanh không codegen |
| **`get_it` + `injectable`** | Không | **Có** (lúc sinh code) | Có | Phải tự phối hợp `BlocProvider`/scope | App lớn dùng BLoC/Cubit, nhiều team, quen Hilt/Koin |

## Khi nào nên và không nên dùng

- **Dùng `package:provider`** khi app đi theo kiến trúc chính thức `compass_app` với `ChangeNotifier`/`ValueNotifier` (nhẹ, không cần codegen, quản lý vòng đời theo cây Widget tự nhiên).
- **Dùng Riverpod** khi dự án đã dùng Riverpod cho state management — đừng trộn thêm `get_it` vào cùng một dự án Riverpod trừ khi có lý do hạ tầng đặc biệt.
- **Dùng `get_it` (+ `injectable`)** khi dự án dùng BLoC/Cubit quy mô vừa và lớn, hoặc cần truy cập dependency ở những nơi không có `BuildContext` (background handler, router, isolate).
- **Không cần cài thêm framework DI** cho một package tiện ích thuần Dart hoặc ứng dụng 1–2 màn hình — Constructor Injection tay là đủ.

## Sai lầm thường gặp

### 1. Gọi `GetIt.I<T>()` trực tiếp bên trong `ViewModel` hoặc `Widget.build()`

```dart
// ❌ SAI: che giấu phụ thuộc thật của class — chạy Unit Test không gọi setupGetIt() sẽ crash runtime
class ExploreViewModel extends ChangeNotifier {
  final _repo = GetIt.I<TripRepository>(); // Service Locator anti-pattern!
}

// ✅ ĐÚNG: luôn nhận qua constructor; chỉ gọi getIt<T>() ở nơi lắp ráp (Composition Root / GoRoute)
class ExploreViewModel extends ChangeNotifier {
  ExploreViewModel(this._repo);
  final TripRepository _repo;
}
// Tại GoRoute: ExploreViewModel(getIt<TripRepository>())
```

### 2. Đăng ký `ViewModel` / `Cubit` là `registerLazySingleton`

```dart
// ❌ SAI: state cũ (lỗi validation, ô tìm kiếm cũ, trang cuộn cũ) còn nguyên khi đóng màn rồi mở lại!
getIt.registerLazySingleton<SearchViewModel>(() => SearchViewModel(getIt()));

// ✅ ĐÚNG: ViewModel gắn với từng màn hình phải là registerFactory (tạo mới mỗi lần mở màn)
getIt.registerFactory<SearchViewModel>(() => SearchViewModel(getIt()));
```

### 3. Khai báo sai thứ tự trong `MultiProvider`

```dart
// ❌ SAI: TripRepository đọc context.read<ApiClient>() nhưng ApiClient lại nằm ở dưới → ProviderNotFoundException
MultiProvider(
  providers: [
    Provider<TripRepository>(create: (ctx) => TripRepositoryRemote(ctx.read<ApiClient>())),
    Provider<ApiClient>(create: (_) => ApiClient()),
  ],
  child: const MainApp(),
)

// ✅ ĐÚNG: luôn khai báo phụ thuộc tầng thấp (Service/Client) ở trên, tầng cao (Repository/UseCase) ở dưới
MultiProvider(
  providers: [
    Provider<ApiClient>(create: (_) => ApiClient()),
    Provider<TripRepository>(create: (ctx) => TripRepositoryRemote(ctx.read<ApiClient>())),
  ],
  child: const MainApp(),
)
```

### 4. Dùng `Provider.value` để khởi tạo object mới

```dart
// ❌ SAI: mỗi lần widget cha build lại → tạo TripRepository mới, đồng thời Provider.value KHÔNG gọi dispose()
Provider<TripRepository>.value(
  value: TripRepositoryRemote(api),
  child: const ExploreScreen(),
)

// ✅ ĐÚNG: dùng Provider(create: ...) khi tạo mới; chỉ dùng .value cho instance đã tạo & quản lý vòng đời ở nơi khác
Provider<TripRepository>(
  create: (_) => TripRepositoryRemote(api),
  child: const ExploreScreen(),
)
```

### 5. Quên xóa scope / cache của người dùng cũ khi đăng xuất

```dart
// ❌ SAI: ProfileRepository là lazySingleton giữ _cachedProfile; User A đăng xuất, User B đăng nhập
// → Màn hồ sơ hiện nhầm tên và dữ liệu của User A!

// ✅ ĐÚNG: đặt Repository gắn phiên người dùng vào user-session scope (get_it pushNewScope/popScope),
// hoặc trong Riverpod để profileRepoProvider watch authUserProvider để tự tạo mới & dispose khi user đổi.
```

## Trade-offs

- **Service Locator (`get_it`) vs Compile-time DI (`injectable` / Riverpod):** `get_it` thuần không cần `build_runner` nên vòng lặp sửa-chạy rất nhanh, nhưng thiếu kiểm tra thiếu đăng ký hay phụ thuộc vòng ở lúc biên dịch. Thêm `injectable` khắc phục điểm yếu này nhưng tăng thời gian sinh code khi codebase lớn.
- **DI gắn `BuildContext` (`provider`) vs ngoài `BuildContext` (`get_it` / Riverpod):** `provider` tự động dọn dẹp theo vòng đời Widget cực kỳ tự nhiên, nhưng khi cần truyền dependency cho `GoRouter` hoặc dịch vụ nền trước khi cây Widget dựng lên thì buộc phải truyền tham số thủ công hoặc đẩy `GoRouter` vào bên trong `MultiProvider`.

## Lịch sử phát triển

Giai đoạn 2018–2020, cộng đồng Flutter xoay quanh hai lựa chọn đối lập: **`get_it`** (2018, Thomas Burkhart, mô hình Service Locator) và **`provider`** (2019, Remi Rousselet, bọc `InheritedWidget`). Năm **2020**, Remi ra mắt **Riverpod** nhằm loại bỏ sự phụ thuộc vào `BuildContext` và phát hiện lỗi thiếu provider ngay lúc biên dịch; cùng thời điểm đó **`injectable`** bổ sung codegen kiểu Hilt/Dagger cho `get_it`. Cuối **2024**, trong **[Guide to app architecture](https://docs.flutter.dev/app-architecture/guide)** và **`compass_app`**, đội ngũ Flutter tái khẳng định **`package:provider`** là công cụ DI gọn nhẹ tiêu chuẩn cho kiến trúc MVVM + `ChangeNotifier`, trong khi Riverpod và `get_it` + `injectable` tiếp tục giữ vai trò chủ lực trong hệ sinh thái tương ứng.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [8.2.1 App Architecture and Layers](app_architecture_layers.md), [4.2.1 Provider](../../session_04/state/provider.md), [4.2.2 Riverpod](../../session_04/state/riverpod.md).
- **Liên quan trực tiếp:**
  - [OOP Design Principles — DIP](../../../../knowledge/design-principles/02-solid/solid-dip.md) & [GRASP Indirection](../../../../knowledge/design-principles/03-grasp/grasp-pure-fabrication-indirection.md).
  - [Android 7.1.5.0 Dependency Injection Overview](../../../../knowledge/android/docs/session_07/design_pattern/di/overview.md) & [Android 7.1.5.3 Hilt](../../../../knowledge/android/docs/session_07/design_pattern/di/hilt.md).
  - [11.1.1 Unit Testing and Mocking](../../session_11/testing/unit_testing_mocking.md) & [12.1.1 Flavors and Environments](../../session_12/release/flavors_environments.md).
- **Học tiếp theo lộ trình:** [8.2.3 Design Patterns in Flutter](design_patterns_flutter.md).

## Developer Curiosity Checklist

- Tại sao gọi `GetIt.I<T>()` bên trong `ExploreViewModel` lại được coi là anti-pattern, còn gọi `getIt<T>()` bên trong `GoRoute.builder` để truyền vào constructor lại được chấp nhận?
- Nếu một `ViewModel` bị đăng ký nhầm bằng `registerLazySingleton` thay vì `registerFactory`, lỗi gì sẽ xuất hiện khi người dùng thao tác trên app?
- Làm thế nào để khởi tạo một phụ thuộc bất đồng bộ như `SharedPreferencesWithCache` trước khi app render frame đầu tiên ở cả `provider`, Riverpod và `get_it`?
- Khi User A đăng xuất và User B đăng nhập trên cùng một thiết bị, cơ chế scope nào đảm bảo cache trong RAM của User A bị dọn sạch hoàn toàn?
- Vì sao `Provider.value(value: MyRepo())` dễ gây rò rỉ tài nguyên hơn `Provider(create: (_) => MyRepo())`?

## Tham khảo

- [Guide to app architecture — Dependency Injection](https://docs.flutter.dev/app-architecture/guide), docs.flutter.dev.
- [compass_app dependencies.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/config/dependencies.dart), flutter/samples.
- [provider](https://pub.dev/packages/provider), [flutter_riverpod](https://pub.dev/packages/flutter_riverpod), [get_it](https://pub.dev/packages/get_it), [injectable](https://pub.dev/packages/injectable), pub.dev.
