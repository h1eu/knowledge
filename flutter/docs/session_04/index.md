---
id: flutter.session04.overview
title: "Session 04 Overview: State Management and Reactive Programming"
summary: Tổng quan Session 04 — cách một app Flutter giữ, thay đổi và báo thay đổi của state ra UI, đi từ nền tảng có sẵn trong framework (Listenable, ChangeNotifier, ValueNotifier) tới các giải pháp phổ biến (provider, Riverpod, BLoC, RxDart) và các thư viện còn gặp trong code cũ (GetX, Redux, MobX), kèm phân biệt ephemeral state với app state, bảng so sánh và hướng dẫn chọn giải pháp.
status: published
difficulty: intermediate
depth: overview
estimated_reading_time: 8 phút
tags: [flutter, overview, session-04, state-management, reactive-programming, architecture]
prerequisites: [flutter.session03.overview, flutter.widgets.stateless_stateful, flutter.widgets.inherited_widget]
related: [flutter.state.changenotifier_valuenotifier, flutter.state.provider, flutter.state.riverpod, flutter.state.bloc_cubit, flutter.state.rxdart_reactive_streams, flutter.state.alternatives, flutter.async.streams]
learning_outcomes:
  - Phân biệt được ephemeral state với app state theo định nghĩa của docs.flutter.dev, và biết khi nào setState là đủ.
  - Nhận diện được Topic nào trong Session 04 sở hữu từng kiến thức (Listenable, ViewModel, provider, Riverpod, BLoC, RxDart, GetX, Redux, MobX).
  - Phân biệt được các giải pháp state management theo cùng một bộ tiêu chí: mô hình, boilerplate, testability, DI, phạm vi team, mức phổ biến và bảo trì.
  - Biết khi nào chọn ChangeNotifier kèm provider, Riverpod hay BLoC cho dự án mới, và nên làm gì khi nhận một dự án đang dùng GetX, Redux hoặc MobX.
knowledge_gap: >
  Không có bản đồ chung thì người mới hay chọn thư viện theo độ "hot" trên mạng thay vì theo bài toán: kéo cả BLoC vào để giữ trạng thái một tab,
  hoặc ngược lại dồn mọi state dùng chung vào setState ở widget gốc khiến cả cây rebuild. Khi nhận dự án cũ dùng GetX hay Redux,
  họ không đọc được luồng dữ liệu và không biết nên giữ nguyên hay migrate, migrate sang đâu.
---

# Session 04: State Management and Reactive Programming

## Giới thiệu

Session 04 trả lời câu hỏi: **dữ liệu mà UI cần được giữ ở đâu, ai được sửa nó, và UI biết nó đổi bằng cách nào**. Đó là toàn bộ nội dung của state management (quản lý trạng thái). Session 03 đã cho bạn hai công cụ cấp thấp: `setState` để một widget tự build lại ([3.1.1 Stateless and Stateful Widgets](../session_03/widgets/stateless_stateful.md)) và `InheritedWidget` để đưa dữ liệu xuống cây ([3.1.2 InheritedWidget](../session_03/widgets/inherited_widget.md)). Mọi thư viện trong Session này đều xây trên hai thứ đó, hoặc trên `Stream` của Dart ([1.3.2 Streams](../session_01/async/streams.md)).

Ví dụ trong Session chuyển thể từ nguồn chính chủ: [flutter/samples](https://github.com/flutter/samples) (đặc biệt là `compass_app`, app mẫu của hướng dẫn kiến trúc chính thức), `examples/api` trong repo Flutter, và thư mục example của từng thư viện. Mỗi ví dụ ghi nguồn ngay bên dưới.

Session chia hai phần: nền tảng có sẵn trong framework, rồi các giải pháp xây trên nền đó.

```mermaid
flowchart LR
    subgraph F["4.1 Foundations"]
        A["4.1.1 ChangeNotifier and ValueNotifier<br/>Listenable, ViewModel kiểu MVVM"]
    end
    subgraph S["4.2 Solutions"]
        B["4.2.1 Provider<br/>InheritedWidget + DI"]
        C["4.2.2 Riverpod<br/>provider graph, không cần BuildContext"]
        D["4.2.3 BLoC and Cubit<br/>event → state trên Stream"]
        E["4.2.4 RxDart<br/>operator, Subject"]
        G["4.2.5 Alternatives<br/>GetX, Redux, MobX"]
    end
    P["3.1.1 setState<br/>3.1.2 InheritedWidget"] --> A
    Q["1.3.2 Streams"] --> D
    Q --> E
    A --> B
    B --> C
    B --> D
    E --> D
    B --> G
```

## Nội dung Session

- **4.1 Foundations**:
  - [4.1.1 ChangeNotifier and ValueNotifier](state/changenotifier_valuenotifier.md): `Listenable`, cơ chế listener và `notifyListeners`, `dispose`, `ValueNotifier` và bẫy so sánh `==`, `ListenableBuilder`/`ValueListenableBuilder`, ViewModel kiểu MVVM với `Command` theo hướng dẫn kiến trúc chính thức.
- **4.2 Solutions**:
  - [4.2.1 Provider](state/provider.md): `ChangeNotifierProvider` (`create` và `.value`), `MultiProvider`, `ProxyProvider`, `context.watch`/`read`/`select`, cơ chế dựa trên `InheritedWidget`, dùng provider làm DI.
  - [4.2.2 Riverpod](state/riverpod.md): Riverpod 3 với codegen `@riverpod`, `Notifier`/`AsyncNotifier`, `AsyncValue`, đồ thị phụ thuộc và invalidation, autoDispose, override cho test.
  - [4.2.3 BLoC and Cubit](state/bloc_cubit.md): `Cubit` và `Bloc`, state bất biến bằng sealed class, `EventTransformer` và bloc_concurrency, `BlocBuilder`/`BlocListener`, test bằng bloc_test.
  - [4.2.4 RxDart and Reactive Streams](state/rxdart_reactive_streams.md): operator trên `Stream` (`debounceTime`, `switchMap`, `combineLatest`…), Subjects, mẫu BLoC gốc 2018 và vì sao thư viện bloc hiện tại khác.
  - [4.2.5 Alternatives: GetX, Redux, MobX](state/alternatives_getx_redux.md): đủ để đọc code cũ, đánh giá tình trạng bảo trì và migrate.

## Ephemeral state và app state

Trang [Differentiate between ephemeral state and app state](https://docs.flutter.dev/data-and-backend/state-mgmt/ephemeral-vs-app) định nghĩa state hữu ích cho thiết kế là "dữ liệu cần để build lại UI tại bất kỳ thời điểm nào", rồi chia phần state bạn tự quản lý thành hai loại:

- **Ephemeral state** (còn gọi UI state, local state): state gói gọn trong một widget, phần khác của cây hiếm khi cần đọc, không cần lưu lại giữa hai lần mở app. Ví dụ: trang hiện tại của `PageView`, tiến độ một animation, tab đang chọn của thanh điều hướng dưới. Chỉ cần `StatefulWidget` và `setState`.
- **App state** (còn gọi shared state): state nhiều phần của app cùng dùng, hoặc cần giữ giữa các phiên. Ví dụ: thông tin đăng nhập, tuỳ chọn người dùng, thông báo trong mạng xã hội, trạng thái đã đọc/chưa đọc của bài báo. Đây là chỗ cần một giải pháp ở 4.1–4.2.

Ranh giới không cố định. Tab đang chọn là ephemeral cho tới khi bạn cần đổi tab từ một thông báo đẩy, hoặc cần mở lại đúng tab sau khi khởi động lại app; lúc đó nó thành app state và phải chuyển ra khỏi widget. Tài liệu trích lời Dan Abramov (tác giả Redux) làm quy tắc ngón tay cái: chọn cách "ít gượng ép hơn". Đội Flutter cũng dùng `setState` cho toàn bộ state của nhiều sample đơn giản, kể cả app mà `flutter create` sinh ra.

> [!TIP]
> Câu hỏi thực dụng để phân loại: "Nếu widget này bị huỷ và tạo lại, mất giá trị này có sao không? Có widget ở nhánh khác hoặc màn hình khác cần đọc hay sửa nó không?" Hai câu đều "không" thì đó là ephemeral state.

## So sánh các giải pháp

Bảng dưới đặt mọi lựa chọn trên cùng một bộ tiêu chí. Số liệu bảo trì lấy từ pub.dev ngày 2026-11-28; mức phổ biến là nhận xét định tính, vì lượt tải còn tính cả dependency gián tiếp (vd `flutter_bloc` kéo theo `provider`) nên không so trực tiếp được.

| Giải pháp | Mô hình | Boilerplate | Testability | DI | Phạm vi team | Bảo trì (pub.dev) |
|---|---|---|---|---|---|---|
| `setState` | State nằm trong `State` của một widget, gọi `setState` để build lại | Thấp nhất | Chỉ qua widget test, logic dính vào widget | Không có | Ephemeral state ở mọi dự án | Một phần framework |
| `ChangeNotifier` + provider | Class mutable gọi `notifyListeners()`; provider đưa object xuống cây bằng `InheritedWidget` | Thấp | Tốt: ViewModel là class Dart thuần, test không cần widget | provider theo cây widget, thay implementation bằng `MultiProvider` khác nhau | Mọi cỡ team; là hướng dẫn chính thức | provider 6.1.5+1 (2025-08), publisher dash-overflow.net, Flutter Favorite |
| Riverpod | Provider khai báo toàn cục, state sống trong `ProviderContainer`; phụ thuộc giữa provider thành đồ thị, tự tính lại khi nguồn đổi | Thấp với codegen, nhưng cần build_runner | Rất tốt: `ProviderContainer` và override, không cần cây widget | Có sẵn, override từng provider | Team chấp nhận học khái niệm riêng (ref, autoDispose, family) | flutter_riverpod 3.5.0 (2026-11), publisher dash-overflow.net |
| BLoC / Cubit | `Bloc`: event vào, state ra trên `Stream`; `Cubit`: gọi method rồi `emit` | Cao nhất với `Bloc` (event, state, handler), vừa với `Cubit` | Rất tốt: bloc_test kiểm chuỗi state theo event | `BlocProvider`, `RepositoryProvider` (xây trên provider) | Team lớn cần quy ước chặt, log mọi chuyển trạng thái | flutter_bloc 9.1.2 (2026-11), publisher bloclibrary.dev, Flutter Favorite |
| RxDart | Không phải giải pháp state hoàn chỉnh: operator và Subject trên `Stream` | Tuỳ cách dùng | Tốt nếu tách thành class thuần | Không có | Bổ sung cho giải pháp khác khi cần ghép, lọc stream | rxdart 0.28.0 (2024-06), publisher fluttercommunity.dev, Flutter Favorite |
| GetX | `.obs` + `Obx` tự theo dõi, controller lấy qua service locator toàn cục `Get.put`/`Get.find`, gộp cả routing, i18n | Thấp nhất trong các thư viện | Khó hơn: phụ thuộc toàn cục, vòng đời gắn route của GetX | Service locator toàn cục | Code cũ; không khuyến nghị cho dự án mới | get 4.7.3 (2025-11), publisher getx.site; 5.0 còn pre-release từ 2022 (release candidate từ 2023) |
| Redux | Một store, action, reducer thuần, middleware cho side effect | Cao | Rất tốt: reducer là hàm thuần | Không có sẵn | Code cũ, team từ web/React | redux 5.0.0 (2021-02), flutter_redux 0.10.0 (2022-05), cả hai Flutter Favorite |
| MobX | `@observable`, `@action`, `@computed`, `Observer` tự theo dõi; cần codegen | Vừa (annotation + file `.g.dart`) | Tốt: store là class Dart | Không có sẵn (example dùng provider) | Team từ MobX bên JavaScript | mobx 2.7.0 (2026-09), publisher vyuh.tech, Flutter Favorite |

> [!NOTE]
> "Bảo trì" ở đây là bản phát hành gần nhất, không phải chất lượng. Một thư viện nhỏ, ổn định như redux có thể ít phát hành mà vẫn chạy tốt; điều cần kiểm tra là nó còn tương thích Dart 3 và Flutter hiện tại không (pub.dev gắn tag `is:dart3-compatible` cho cả tám package trên). Chi tiết từng thư viện cũ ở [4.2.5](state/alternatives_getx_redux.md).

## Chọn giải pháp thế nào

Sơ đồ dưới là điểm xuất phát cho dự án mới, không phải luật. Đi từ trên xuống, dừng ở câu đầu tiên trả lời "Có".

```mermaid
flowchart TD
    Q1{"State chỉ một widget dùng<br/>và mất khi widget huỷ cũng không sao?"}
    Q1 -->|Có| R1["setState<br/>hoặc ValueNotifier cục bộ"]
    Q1 -->|Không| Q2{"Dự án đang dùng<br/>GetX, Redux hoặc MobX?"}
    Q2 -->|Có| R2["Giữ nguyên cho code đang chạy<br/>migrate dần từng màn hình, xem 4.2.5"]
    Q2 -->|Không| Q3{"Team cần mọi thay đổi đi qua event<br/>có tên, log và test theo chuỗi state?"}
    Q3 -->|Có| R3["BLoC / Cubit"]
    Q3 -->|Không| Q4{"Nhiều nguồn dữ liệu async phụ thuộc nhau,<br/>cần cache và tự tính lại ngoài cây widget?"}
    Q4 -->|Có| R4["Riverpod"]
    Q4 -->|Không| R5["ChangeNotifier ViewModel + provider<br/>theo docs.flutter.dev/app-architecture"]
    R3 -.-> X["Cần debounce, ghép nhiều stream?<br/>thêm operator của RxDart"]
    R5 -.-> X
```

Vài nguyên tắc đi kèm:

- **Không trộn nhiều giải pháp cho cùng một loại state.** Dùng `setState` cho ephemeral state cạnh BLoC cho app state là bình thường; dùng cả provider lẫn Riverpod cho state dùng chung thì người đọc code phải học hai mô hình mà không được gì thêm.
- **Chọn theo người duy trì, không theo người viết.** Một app ba màn hình do một người viết thì giải pháp nào cũng chạy; câu hỏi thật là team một năm sau có đọc được không.
- **Lõi ổn định hơn thư viện.** Repository, model bất biến, ViewModel là class Dart thuần thì đổi tầng state management chỉ ảnh hưởng tầng UI. Đây cũng là lý do hướng dẫn chính thức đặt logic vào ViewModel và repository chứ không vào widget.

## Khuyến nghị chính thức của Flutter

[Architecture recommendations](https://docs.flutter.dev/app-architecture/recommendations) (phản ánh Flutter 3.50) xếp hạng từng thực hành theo ba mức "Strongly recommend", "Recommend", "Conditional". Phần liên quan Session này:

| Khuyến nghị | Mức | Học ở |
|---|---|---|
| Tách UI layer và data layer; dùng ViewModel và View (MVVM) | Strongly recommend | 4.1.1, [8.2.1 App Architecture and Layers](../session_08/architecture/app_architecture_layers.md) |
| Không đặt logic trong widget | Strongly recommend | 4.1.1 |
| Luồng dữ liệu một chiều; model bất biến | Strongly recommend | 4.1.1, 4.2.3 |
| Dùng dependency injection, cụ thể là package provider | Strongly recommend | 4.2.1, [8.2.2 Dependency Injection](../session_08/architecture/dependency_injection.md) |
| Dùng Command để xử lý event từ người dùng | Recommend | 4.1.1 |
| Dùng `ChangeNotifier` và `Listenable` để báo widget cập nhật | **Conditional** | 4.1.1 |

Dòng cuối dễ bị đọc nhầm: Flutter **không** bắt buộc `ChangeNotifier`. Tài liệu ghi rõ có nhiều lựa chọn state management và "quyết định cuối cùng là sở thích cá nhân"; `ChangeNotifier` được chọn cho hướng dẫn vì nó có sẵn trong SDK. Ngược lại, provider cho DI ở mức "Strongly recommend". App mẫu `compass_app` của hướng dẫn dùng đúng cặp đó: ViewModel `extends ChangeNotifier`, `Command` cho hành động async, và provider (`^6.1.2`) để nối repository vào ViewModel. Trang [Approaches to state management](https://docs.flutter.dev/data-and-backend/state-mgmt/options) hiện chỉ liệt kê các cách có sẵn (`setState`, `ValueNotifier` + `InheritedNotifier`, `InheritedWidget`/`InheritedModel`) và trỏ sang topic `#state-management` trên pub.dev cho thư viện cộng đồng, không xếp hạng thư viện nào.

## Bản đồ từ Android sang Flutter

| Android | Flutter | Học ở |
|---|---|---|
| `ViewModel` (Jetpack) | ViewModel là class `ChangeNotifier`; vòng đời do người tạo quyết định (provider `create`/`dispose`), không có `ViewModelStore` sống qua xoay màn hình vì Flutter không huỷ cây khi đổi cấu hình | 4.1.1, 4.2.1 |
| `StateFlow` / `LiveData` | `ValueNotifier`, `Stream`, state của `Cubit` | 4.1.1, 4.2.3 |
| `collectAsState()` trong Compose | `ListenableBuilder`, `context.watch`, `ref.watch`, `BlocBuilder` | 4.1.1–4.2.3 |
| Hilt | provider, Riverpod (DI có sẵn), `RepositoryProvider` | 4.2.1, 4.2.2, 4.2.3 |
| MVI (intent → reducer → state) | `Bloc` (event → handler → state), Redux | 4.2.3, 4.2.5 |
| RxJava operator | RxDart, operator có sẵn của `Stream` | 4.2.4 |

Bài Android tương ứng nếu bạn cần ôn: [Android 6.4 ViewModel](../../../knowledge/android/docs/session_06/viewmodel.md), [Android 7.2.3 MVVM](../../../knowledge/android/docs/session_07/architecture/mvvm.md), [Android 7.2.4 MVI](../../../knowledge/android/docs/session_07/architecture/mvi.md), [Android 7.1.5.3 Hilt](../../../knowledge/android/docs/session_07/design_pattern/di/hilt.md).

## Thứ tự học đề xuất

- **Mọi người đọc 4.1.1 trước.** Provider, Riverpod và BLoC đều cuối cùng gọi tới `Listenable` hoặc `Stream` để rebuild widget; hiểu `notifyListeners` đồng bộ và chi phí của nó thì các bài sau dễ hơn nhiều.
- **Dự án mới theo hướng dẫn chính thức**: 4.1.1 → 4.2.1, rồi đọc 4.2.2 hoặc 4.2.3 theo nhu cầu.
- **Quen MVI/RxJava trên Android**: 4.1.1 → 4.2.4 → 4.2.3; mẫu event → state của BLoC sẽ quen thuộc.
- **Nhận dự án cũ**: đọc 4.2.5 để nhận ra thư viện đang dùng, sau đó đọc bài của giải pháp đích trước khi migrate.

## Tiêu chí hoàn thành

Bạn sẵn sàng sang Session 05 khi làm được các việc sau mà không cần tra cứu:

- Phân loại state của một màn hình bất kỳ thành ephemeral và app state, và giải thích khi nào phải chuyển một giá trị từ loại này sang loại kia.
- Viết một ViewModel `ChangeNotifier` có `Command` cho thao tác tải dữ liệu, và chỉ ra widget nào rebuild khi gọi `notifyListeners()` (4.1.1).
- Nối repository vào ViewModel bằng provider, đổi được implementation cho môi trường dev và test mà không sửa ViewModel (4.2.1).
- Viết một provider Riverpod phụ thuộc provider khác và giải thích vì sao nó tự tính lại khi nguồn đổi (4.2.2).
- Viết một `Bloc` tìm kiếm có debounce bằng `EventTransformer` và test chuỗi state bằng bloc_test (4.2.3).
- Đọc một màn hình GetX, Redux hoặc MobX và mô tả state nằm đâu, ai sửa, UI biết thay đổi bằng cách nào (4.2.5).

## Học tiếp

Session 05 đưa dữ liệu thật vào các ViewModel và Bloc ở đây qua mạng: [5.1.1 REST APIs with http and Dio](../session_05/networking/http_rest_dio.md) và [5.1.2 JSON Serialization and Codegen](../session_05/networking/json_serialization_codegen.md). Kiến trúc tầng UI/data và DI được học đầy đủ ở [8.2.1 App Architecture and Layers](../session_08/architecture/app_architecture_layers.md) và [8.2.2 Dependency Injection](../session_08/architecture/dependency_injection.md); test ViewModel và widget ở [11.1.1 Unit Testing and Mocking](../session_11/testing/unit_testing_mocking.md) và [11.1.2 Widget Testing and Golden Tests](../session_11/testing/widget_golden_testing.md).

## Tham khảo

- [Differentiate between ephemeral state and app state](https://docs.flutter.dev/data-and-backend/state-mgmt/ephemeral-vs-app), docs.flutter.dev (Flutter 3.50).
- [Approaches to state management](https://docs.flutter.dev/data-and-backend/state-mgmt/options), docs.flutter.dev.
- [Guide to app architecture](https://docs.flutter.dev/app-architecture/guide) và [Architecture recommendations and resources](https://docs.flutter.dev/app-architecture/recommendations), docs.flutter.dev.
- [compass_app](https://github.com/flutter/samples/tree/main/compass_app), flutter/samples: `app/pubspec.yaml` (provider `^6.1.2`), `app/lib/ui/home/view_models/home_viewmodel.dart` (`HomeViewModel extends ChangeNotifier`, `Command0`, `Command1`).
- Trang pub.dev (truy cập 2026-11-28): [provider](https://pub.dev/packages/provider), [flutter_riverpod](https://pub.dev/packages/flutter_riverpod), [flutter_bloc](https://pub.dev/packages/flutter_bloc), [rxdart](https://pub.dev/packages/rxdart), [get](https://pub.dev/packages/get), [redux](https://pub.dev/packages/redux), [flutter_redux](https://pub.dev/packages/flutter_redux), [mobx](https://pub.dev/packages/mobx).
