---
id: flutter.session08.overview
title: "Session 08 Overview: Navigation & Architecture"
summary: Tổng quan Session 08 — kết nối toàn bộ các tầng rời rạc từ Sessions 01–07 thành một ứng dụng Flutter hoàn chỉnh có cấu trúc rõ ràng: điều hướng khai báo và bảo vệ tuyến đường với GoRouter/Navigator 2.0, kiến trúc phân tầng chính thức của Flutter (UI / Domain tuỳ chọn / Data), Dependency Injection (provider, Riverpod, get_it) và các Design Patterns thực chiến trong Flutter.
status: reviewing
difficulty: intermediate
depth: overview
estimated_reading_time: 8 phút
tags: [flutter, overview, session-08, navigation, architecture, go-router, di, patterns]
prerequisites: [flutter.session04.overview, flutter.session05.overview, flutter.session06.overview, flutter.session07.overview]
related: [flutter.navigation.go_router_navigator2, flutter.architecture.app_architecture_layers, flutter.architecture.dependency_injection, flutter.architecture.design_patterns_flutter]
downstream: [flutter.navigation.go_router_navigator2]
learning_outcomes:
  - Giải thích được vai trò kết nối của Session 08 trong việc ghép Navigation, State, Networking, Storage và Firebase thành một kiến trúc thống nhất.
  - Phân biệt được ba quyết định thiết kế chính của một ứng dụng Flutter quy mô sản phẩm (chọn cấu trúc điều hướng, chọn ranh giới phân tầng, chọn cơ chế tiêm phụ thuộc).
  - Biết khi nào sử dụng kiến trúc MVVM chuẩn của hướng dẫn Flutter chính thức (`compass_app`) và khi nào bổ sung tầng Domain (`UseCase`) hoặc Service Locator (`get_it`).
  - Áp dụng được tiêu chí hoàn thành để tự đánh giá mức độ sẵn sàng trước khi bước sang Animations (Session 09) và Testing (Session 11).
knowledge_gap: >
  Biết cách viết từng mảnh riêng lẻ (Widget, State, Dio, Drift, Firebase) nhưng thiếu kiến trúc tổng thể khiến cả nhóm đổ hết mọi thứ vào một thư mục phẳng; điều hướng bằng `Navigator.push` thủ công gãy vỡ khi mở deep link hoặc reload trên Web; ViewModel khởi tạo cứng `ApiClient()` bên trong nên không thể test; và bỏ qua các mẫu `Command` / `Result` làm logic trùng lặp khắp các màn hình.
---

# Session 08: Navigation & Architecture

## Giới thiệu

Từ Session 01 đến Session 07, bạn đã có đủ các nguyên liệu: ngôn ngữ Dart, Widget, quản lý state, gọi mạng, lưu trữ cục bộ và Firebase. Session 08 trả lời câu hỏi ghép mọi mảnh đó lại thành một công trình bền vững: **người dùng đi qua các màn hình như thế nào, mã nguồn được chia tầng ra sao, các thành phần nối với nhau qua đâu và những mẫu thiết kế nào giữ codebase gọn nhẹ khi mở rộng?**

Mọi bài trong Session 08 đều bám sát hướng dẫn kiến trúc chính thức của Flutter ([Guide to app architecture](https://docs.flutter.dev/app-architecture/guide)) cùng app mẫu `compass_app` trong [flutter/samples](https://github.com/flutter/samples), đồng thời đối chiếu thẳng với các giải pháp phổ biến ngoài thực tế như Riverpod và `get_it`.

```mermaid
flowchart TB
    Nav["8.1.1 GoRouter & Navigator 2.0<br/>URL, Deep Link, Auth redirect, ShellRoute"] --> UI["8.2.1 UI Layer<br/>View + ViewModel (Command, UDF)"]
    UI --> Dom["8.2.1 Domain Layer (Tùy chọn)<br/>UseCase khi phối hợp nhiều Repository"]
    UI --> Data["8.2.1 Data Layer<br/>Repository (SSOT) + Service (API/DB/Firebase)"]
    Dom --> Data
    DI["8.2.2 Dependency Injection<br/>provider / Riverpod / get_it<br/>(Composition Root)"] -.->|"Tiêm phụ thuộc & Fake"| UI
    DI -.-> Data
    Pat["8.2.3 Design Patterns in Flutter<br/>Command, Result, Repository, Composition, Observer"] -.->|"Chuẩn hóa tương tác"| UI
```

## Nội dung Session

- **8.1 Navigation**:
  - [8.1.1 GoRouter and Navigator 2.0](navigation/go_router_navigator2.md): giới hạn của `Navigator 1.0`, mô hình khai báo của Navigator 2.0 và `go_router`, `context.go()` vs `context.push()`, path/query parameters (và rủi ro của `extra`), bảo vệ tuyến đường với `redirect` + `refreshListenable`, `StatefulShellRoute.indexedStack` cho Bottom Navigation giữ state, và xử lý deep link từ FCM.
- **8.2 Architecture**:
  - [8.2.1 App Architecture and Layers](architecture/app_architecture_layers.md): kiến trúc 3 tầng chính thức của Flutter (UI / Domain tùy chọn / Data), Unidirectional Data Flow (UDF), vai trò View vs ViewModel, Repository làm Single Source of Truth, tổ chức thư mục Feature-first vs Layer-first, và so sánh với Clean Architecture.
  - [8.2.2 Dependency Injection](architecture/dependency_injection.md): Composition Root và hoán đổi `providersRemote` ↔ `providersLocal` khi dev/test; so sánh 3 cách phổ biến (`package:provider`, Riverpod `overrides`, `get_it` + `injectable`) cùng quy tắc tránh Service Locator rải rác.
  - [8.2.3 Design Patterns in Flutter](architecture/design_patterns_flutter.md): các mẫu thiết kế thực chiến trong Flutter (`Command`, `Result`, `Repository` / `Adapter`, `Composition`, `Builder`, `Observer`) kết nối trực tiếp với hệ thống nguyên lý thiết kế hướng đối tượng (SOLID & GRASP).

## Bản đồ từ Android sang Flutter

| Android | Flutter | Học ở |
|---|---|---|
| Navigation Compose (`NavHost`, `NavController`, deep links) | `go_router` (`GoRouter`, `GoRoute`, `StatefulShellRoute`) | 8.1.1 |
| Guide to App Architecture (UI + Domain tùy chọn + Data) | Hướng dẫn **Guide to app architecture** của Flutter (`View`/`ViewModel`, `UseCase`, `Repository`, `Service`) | 8.2.1 |
| Hilt / Koin (DI theo scope & test overrides) | `provider` (`ChangeNotifierProvider`), `riverpod` (`ProviderScope.overrides`), `get_it` + `injectable` | 8.2.2 |
| `Result` / `UiState` / Repository / Adapter / ViewHolder | `sealed class Result<T>`, `Command0`/`Command1`, `Repository`, `ListView.builder` | 8.2.3 |

> [!TIP]
> Nếu bạn chuyển từ Android Clean Architecture (với thói quen luôn tạo `UseCase` cho mọi màn hình dù chỉ gọi một dòng tới Repository), hãy đọc kỹ **8.2.1 App Architecture and Layers**: hướng dẫn chính thức của Flutter chủ động coi tầng Domain (`UseCase`) là **tùy chọn** để tránh boilerplate thừa cho các màn hình CRUD đơn giản.

## Thứ tự học đề xuất

- **Đi tuần tự 8.1.1 → 8.2.1 → 8.2.2 → 8.2.3.** `8.1.1` đặt bộ khung tuyến đường và `redirect` theo auth; `8.2.1` xác định các tầng bên trong từng màn hình; `8.2.2` nối các tầng lại ở Composition Root; và `8.2.3` hệ thống hóa các mẫu thiết kế nằm trong từng tầng đó.

## Tiêu chí hoàn thành

Bạn sẵn sàng chuyển sang Session 09 (Animations) và Session 11 (Testing) khi làm được các việc sau:

- Phân biệt được `context.go()` với `context.push()`, dựng được `StatefulShellRoute.indexedStack` cho app có BottomNavigationBar giữ nguyên state từng tab, và viết được `redirect` + `refreshListenable` bảo vệ route theo trạng thái đăng nhập (8.1.1).
- Thiết kế được một tính năng đi theo luồng dữ liệu một chiều (View → Command → ViewModel → Repository → Service) mà không để Widget chạm trực tiếp vào Dio, Drift hay Firebase (8.2.1).
- Cấu hình được Composition Root tách rời bản chạy thật (`Remote`) và bản test/offline (`Fake`/`Local`) bằng `provider`, Riverpod hoặc `get_it` (8.2.2).
- Triển khai được `Command` và `Result` để loại bỏ tình trạng double-tap, spinner treo và ngoại lệ rò rỉ lên UI (8.2.3).

## Học tiếp

- [11.1.1 Unit Testing and Mocking](../session_11/testing/unit_testing_mocking.md) và [11.1.2 Widget Testing and Golden Tests](../session_11/testing/widget_golden_testing.md): khai thác ranh giới `Repository` và DI vừa dựng ở Session 08 để kiểm thử tự động hoàn toàn không cần mạng.
- [9.1.1 Animation Controller, Curves and Ticker](../session_09/animations/controller_curves_ticker.md) và [9.1.3 Hero and Custom Transitions](../session_09/animations/hero_custom_transitions.md): tùy biến hiệu ứng chuyển trang ngay trên `CustomTransitionPage` của `GoRouter`.

## Tham khảo

- [Guide to app architecture](https://docs.flutter.dev/app-architecture/guide), docs.flutter.dev.
- [Navigation and routing](https://docs.flutter.dev/ui/navigation) & [go_router](https://pub.dev/packages/go_router), pub.dev.
- [compass_app](https://github.com/flutter/samples/tree/main/compass_app), flutter/samples.
