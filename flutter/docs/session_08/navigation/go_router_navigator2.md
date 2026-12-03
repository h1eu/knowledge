---
id: flutter.navigation.go_router_navigator2
title: GoRouter and Navigator 2.0
summary: Điều hướng khai báo (declarative routing) trong Flutter bằng Navigator 2.0 (Router API) và package chính thức `go_router`: biến cấu trúc cây URL thành ngăn xếp trang (`List<Page>`), phân biệt `context.go()` với `context.push()`, bảo vệ tuyến đường tập trung bằng `redirect` + `refreshListenable` kèm quay lại đúng đích (`?from=`), giữ trạng thái đa tab với `StatefulShellRoute.indexedStack` + `parentNavigatorKey`, chuyển trang tùy biến (`CustomTransitionPage`), type-safe routes với `go_router_builder`, và cấu hình Deep Linking phía native.
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 28 phút
tags: [flutter, session-08, navigation, go-router, navigator-2, deep-linking, shell-route, go-router-builder]
prerequisites: [flutter.session08.overview, flutter.widgets.stateless_stateful, flutter.state.changenotifier_valuenotifier]
related: [flutter.networking.authentication_tokens, flutter.firebase.push_notifications_fcm, flutter.architecture.app_architecture_layers, flutter.architecture.dependency_injection]
learning_outcomes:
  - Giải thích được cơ chế điều hướng khai báo của Navigator 2.0 (Router API) và cách `go_router` ánh xạ cấu trúc cây URL thành ngăn xếp `List<Page>`.
  - Phân biệt được hành vi của `context.go()`, `context.push()`, `context.pushReplacement()` và chọn đúng cách truyền dữ liệu giữa các màn hình (path/query parameter vs `extra`).
  - Triển khai được cấu hình `GoRouter` có bảo vệ tuyến đường bằng `redirect` + `refreshListenable` (kèm `?from=` quay lại đích cũ), điều hướng đa tab giữ trạng thái với `StatefulShellRoute.indexedStack` và `parentNavigatorKey`.
  - Áp dụng được `CustomTransitionPage`, `go_router_builder` (type-safe routes) và cấu hình Deep Linking phía native (Android App Links / iOS Universal Links).
  - Nhận diện được và sửa các lỗi thường gặp: tạo `GoRouter` trong `build()`, vòng lặp `redirect`, mất `extra` khi reload Web, dùng `push()` cho deep link và gọi `pop()` khi ngăn xếp rỗng.
knowledge_gap: >
  Dùng `Navigator.push` mệnh lệnh cho toàn bộ app lớn khiến người dùng bấm vào deep link `/articles/42` từ thông báo FCM hoặc gõ URL trên trình duyệt không dựng lại được stack cha (bấm Back là thoát app); kiểm tra đăng nhập rải rác từng màn hình tạo kẽ hở bảo mật và làm mất trang đích sau khi login; dùng `ShellRoute` thường thay vì `StatefulShellRoute.indexedStack` làm chuyển tab bị mất vị trí cuộn và reset form; hoặc khởi tạo `GoRouter` ngay trong `build()` khiến mỗi lần bật bàn phím hay xoay màn hình app bị đẩy ngược về trang chủ.
---

# GoRouter and Navigator 2.0

## Vấn đề cần giải quyết

Với một ứng dụng chỉ có 2–3 màn hình tuyến tính, `Navigator.of(context).push(...)` (gọi là **Navigator 1.0**, theo kiểu mệnh lệnh — *imperative*) chạy rất nhanh gọn. Nhưng ngay khi ứng dụng có đăng nhập, BottomNavigationBar nhiều tab, hỗ trợ Web URL hoặc mở từ thông báo đẩy/link ngoài, cách viết mệnh lệnh lập tức bộc lộ giới hạn:

```dart
// Navigator 1.0: chạy được với luồng bấm tay từng bước, nhưng gãy khi vào thẳng từ ngoài.
void onTapArticle(BuildContext context, Article article, AuthState auth) {
  if (!auth.isLoggedIn) {
    Navigator.of(context).push(
      MaterialPageRoute(builder: (_) => const LoginScreen()), // (A) Kiểm tra auth rải rác từng nút
    );
    return;
  }
  Navigator.of(context).push(
    MaterialPageRoute(builder: (_) => ArticleDetailScreen(article: article)), // (B) Truyền object trong RAM
  );
}
```

Đoạn code trên dẫn tới bốn vấn đề cốt lõi ở ứng dụng thực tế:

1. **Deep Link không dựng được ngăn xếp cha:** Khi người dùng bấm vào liên kết `https://example.com/articles/42` từ email hay thông báo FCM ([7.1.4 Push Notifications (FCM)](../../session_07/firebase/push_notifications_fcm.md)), hệ điều hành thả người dùng thẳng vào màn chi tiết `#42`. `Navigator 1.0` không biết rằng bên dưới màn `#42` cần có màn Danh sách `/articles` để nút Back lùi về đúng chỗ — bấm Back là thoát thẳng app.
2. **Bảo vệ màn hình cần đăng nhập rải rác và dễ lọt:** Đặt `if (!auth.isLoggedIn)` ở từng nút bấm hay từng màn hình vừa lặp lại vừa dễ hở khi thêm đường dẫn mới; nếu phiên đăng nhập hết hạn giữa chừng (refresh token thất bại ở [5.1.3 Authentication and Token Handling](../../session_05/networking/authentication_tokens.md)), không có chỗ tập trung để tự đưa người dùng về `/login` và quay lại đúng trang cũ sau khi đăng nhập lại.
3. **Đồng bộ hai chiều với URL thanh địa chỉ và nút Back hệ thống:** Trên Flutter Web/Desktop, người dùng có thể gõ thẳng URL, bấm Back/Forward của trình duyệt hoặc nhấn F5 tải lại trang. Truyền cả object `Article` trong RAM như dòng `(B)` sẽ vỡ hoàn toàn khi reload trang vì không có URL tương ứng.
4. **Mất trạng thái khi chuyển tab trong BottomNavigationBar:** Đẩy mọi màn hình vào một `Navigator` phẳng khiến chuyển tab làm mất ngăn xếp con hoặc unmount cây widget, kéo theo mất vị trí cuộn và dữ liệu form đang nhập.

**Navigator 2.0 (Router API)** giải quyết bài toán trên bằng mô hình **điều hướng khai báo** (*declarative routing*): ngăn xếp màn hình là hàm của trạng thái ứng dụng và URL. Package chính thức **`go_router`** bọc Router API đó thành cú pháp cây URL ngắn gọn.

## Sau khi học xong

- Giải thích được cơ chế điều hướng khai báo của Navigator 2.0 (Router API) và cách `go_router` ánh xạ cấu trúc cây URL thành ngăn xếp `List<Page>`.
- Phân biệt được hành vi của `context.go()`, `context.push()`, `context.pushReplacement()` và chọn đúng cách truyền dữ liệu giữa các màn hình (path/query parameter vs `extra`).
- Triển khai được cấu hình `GoRouter` có bảo vệ tuyến đường bằng `redirect` + `refreshListenable` (kèm `?from=` quay lại đích cũ), điều hướng đa tab giữ trạng thái với `StatefulShellRoute.indexedStack` và `parentNavigatorKey`.
- Áp dụng được `CustomTransitionPage`, `go_router_builder` (type-safe routes) và cấu hình Deep Linking phía native (Android App Links / iOS Universal Links).
- Nhận diện được và sửa các lỗi thường gặp: tạo `GoRouter` trong `build()`, vòng lặp `redirect`, mất `extra` khi reload Web, dùng `push()` cho deep link và gọi `pop()` khi ngăn xếp rỗng.

## GoRouter and Navigator 2.0 là gì?

**Navigator 2.0 (`Router`)** là kiến trúc điều hướng khai báo của Flutter SDK cho phép dựng toàn bộ ngăn xếp trang (`List<Page>`) như một hàm của trạng thái ứng dụng và URL từ hệ điều hành; **`go_router`** là thư viện định tuyến chính thức xây dựng trên Navigator 2.0, ánh xạ trực tiếp cấu trúc cây URL (như `/articles/:articleId`) thành ngăn xếp màn hình, hỗ trợ `redirect` tập trung và `StatefulShellRoute` đa tab.

**Mental model: bản đồ địa chỉ cây thư mục thay vì chỉ đường rẽ trái/rẽ phải.**
- `Navigator 1.0` giống **chỉ đường miệng**: *"đang đứng ở đây thì bước thêm 1 bước tới B, rồi bước tới C"* — nếu ai đó thả bạn xuống ngay điểm C bằng trực thăng (deep link), bạn không biết trước đó mình đi qua A hay B.
- `go_router` giống **hệ thống địa chỉ cây thư mục** (`/explore/trip/42`): chỉ cần đưa địa chỉ `/explore/trip/42`, router tra bản đồ cha-con đã khai báo để tự xếp sẵn ngăn xếp `Explore` → `Trip #42` đúng thứ tự.

```mermaid
flowchart LR
    URL["URL / Deep Link / context.go('/explore/trip/42')"] --> GR["GoRouter<br/>(RouteInformationParser + RouterDelegate)"]
    Auth["AuthRepository (Listenable)"] -->|"refreshListenable"| GR
    GR --> Redir{"redirect()"}
    Redir -- "Chưa đăng nhập" --> Login["'/login?from=/explore/trip/42'"]
    Redir -- "Hợp lệ" --> Tree["Khớp cây GoRoute → List<Page>:<br/>Shell (Tabs) → Explore → TripDetail('42')"]
```

## Cách hoạt động

### 1. Từ Navigator 1.0 sang Navigator 2.0 (Router API)

Trong **Navigator 1.0**, `Navigator` tự giữ một danh sách `Route` ẩn bên trong; lập trình viên thay đổi nó bằng các mệnh lệnh rời rạc (`push`, `pop`, `pushReplacement`, `pushAndRemoveUntil`). Cách này giống như tự thao tác từng node DOM thay vì để UI tự phản chiếu state.

Trong **Navigator 2.0**, `MaterialApp.router(...)` thay thế điều hướng mệnh lệnh bằng widget **`Router`** gồm bốn thành phần phối hợp nhau:

| Thành phần Navigator 2.0 | Trách nhiệm | Trong `go_router` |
|---|---|---|
| **`RouteInformationProvider`** | Lắng nghe URL khởi tạo và URL mới từ hệ điều hành (deep link, thanh địa chỉ Web) | `goRouter.routeInformationProvider` |
| **`RouteInformationParser`** | Phân tích chuỗi `Uri` (vd `/articles/42?tab=comments`) thành cấu trúc tuyến đường nội bộ (`RouteMatchList`) và ngược lại | `goRouter.routeInformationParser` |
| **`RouterDelegate`** | Nhận cấu trúc tuyến đường + trạng thái app, dựng `Navigator(pages: [...])` tương ứng và xử lý lệnh pop từ hệ thống | `goRouter.routerDelegate` |
| **`BackButtonDispatcher`** | Nhận sự kiện nút Back phần cứng Android / cử chỉ vuốt Back và chuyển cho `RouterDelegate` (hoặc router con của tab) | `RootBackButtonDispatcher` (mặc định) |

Điểm cốt lõi của Navigator 2.0 là thuộc tính **`Navigator(pages: List<Page>)`**: bạn không ra lệnh *"hãy push trang B"*, mà khai báo *"hiện tại ngăn xếp phải là `[PageA, PageB]`"*. Flutter tự so sánh danh sách `pages` mới với cũ để quyết định tạo animation push, pop hay giữ nguyên trang ở giữa.

Viết tay cả bốn lớp trên rất dài dòng và dễ lỗi ở các ca như nested router hay async redirect — đó chính là lý do `go_router` ra đời: bạn chỉ truyền `routerConfig: goRouter` vào `MaterialApp.router`, còn toàn bộ bốn thành phần trên được `GoRouter` cung cấp sẵn.

### 2. Cây `GoRoute`, tham số đường dẫn (`path`/`query`) và bẫy `extra`

Trong `go_router`, cấu trúc ngăn xếp được suy trực tiếp từ quan hệ cha-con của `GoRoute`:

- **Route lồng nhau (`routes: [...]`):** Một route con có `path: ':articleId'` (không có dấu `/` ở đầu) đặt bên dưới route cha `path: '/articles'` sẽ khớp URL `/articles/42`. Khi điều hướng bằng `context.go('/articles/42')`, router tự dựng **hai trang** trong ngăn xếp: `ArticlesScreen` ở dưới và `ArticleDetailScreen` ở trên (nút Back trên `AppBar` xuất hiện tự động).
- **Path parameters (`:id`):** Bắt buộc có trong URL để định danh tài nguyên duy nhất (ví dụ `/articles/42`). Đọc qua `state.pathParameters['articleId']`.
- **Query parameters (`?sort=newest&page=2`):** Tùy chọn cho bộ lọc, phân trang, tab con, hoặc URL quay lại. Đọc qua `state.uri.queryParameters['sort']`.
- **`extra` (`Object?`):** Truyền trực tiếp một đối tượng Dart trong RAM (`context.go('/articles/42', extra: article)`). **Chỉ dùng như dữ liệu tạm/gợi ý tối ưu** (như truyền ảnh thumbnail để hiện trước khi tải xong), tuyệt đối không coi là nguồn dữ liệu duy nhất vì `extra` **không được mã hóa lên URL** — reload trang trên Flutter Web hoặc hệ điều hành khôi phục tiến trình sau khi bị kill sẽ làm `state.extra == null`.

#### Ví dụ: đọc danh sách và chi tiết bài viết qua path và query parameters

**Bài toán:** Ứng dụng đọc tin cần URL `/articles?category=flutter` cho danh sách đã lọc theo chuyên mục, và `/articles/42?tab=comments` để mở thẳng tab bình luận của bài viết #42 (kể cả khi mở từ link chia sẻ hoặc nhấn F5 trên trình duyệt).

**Luồng chạy:**

1. Khi nhận URL `/articles/42?tab=comments`, `GoRouter` khớp lần lượt route cha `/articles` và route con `:articleId`.
2. Route cha đọc `state.uri.queryParameters['category']` (mặc định `'all'`).
3. Route con đọc `state.pathParameters['articleId']!` và `state.uri.queryParameters['tab']`, rồi truyền ID (không truyền cả object `Article`) xuống `ArticleDetailScreen` để màn hình tự lấy dữ liệu từ Repository/Cache.

```mermaid
flowchart LR
    U["URL: /articles/42?tab=comments"] --> P["(1) Khớp cây GoRoute"]
    P --> R1["(2) Route cha: /articles<br/>category = query['category'] ?? 'all'"]
    R1 --> R2["(3) Route con: :articleId<br/>id = path['articleId'] ('42')<br/>initialTab = query['tab'] ('comments')"]
    R2 --> Stack["Ngăn xếp Navigator:<br/>[ArticlesPage, ArticleDetailPage('42')]"]
```

**Code:**

```dart
// article_routes.dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';

final articleRoutes = <RouteBase>[
  GoRoute(
    path: '/articles',
    name: 'articles',
    builder: (context, state) {
      final category = state.uri.queryParameters['category'] ?? 'all'; // (2) Query param tùy chọn
      return ArticlesScreen(category: category);
    },
    routes: [
      GoRoute(
        path: ':articleId', // (1) Ghép với cha thành /articles/:articleId
        name: 'article-detail',
        builder: (context, state) {
          final articleId = state.pathParameters['articleId']!;        // (3) Path param bắt buộc
          final initialTab = state.uri.queryParameters['tab'] ?? 'content';
          return ArticleDetailScreen(
            articleId: articleId,
            initialTab: initialTab,
          );
        },
      ),
    ],
  ),
];
```

**Kết quả:** Mở thẳng `/articles/42?tab=comments` (hoặc nhấn F5 trên Web) dựng đúng 2 trang `[ArticlesScreen, ArticleDetailScreen]`; bấm Back quay về `/articles`; màn chi tiết tự nạp bài viết #42 theo `articleId` mà không bao giờ crash vì `extra == null`.

### 3. Phân biệt `context.go()`, `context.push()`, `pushReplacement()` và `pop(result)`

Đây là chỗ lập trình viên mới chuyển từ Navigator 1.0 hay nhầm nhất:

| Phương thức | Thay đổi trên ngăn xếp `Navigator` | Trả `Future<T?>`? | Khi nào nên dùng? |
|---|---|---|---|
| **`context.go(location)`** | **Thay thế toàn bộ ngăn xếp** sao cho khớp đúng cây route cha-con của `location` | Không | Điều hướng chính theo cấu trúc URL, chuyển màn hình giữa các khu vực, xử lý **Deep Link** |
| **`context.push(location)`** | **Đẩy thêm** 1 trang mới lên đỉnh ngăn xếp hiện tại (giữ nguyên mọi trang bên dưới, bất kể cây route) | **Có** (`await context.push<T>(...)`) | Mở trang phụ tạm thời (bộ lọc, chọn địa chỉ, form thêm mới) có thể gọi từ nhiều nơi và cần **trả giá trị về** |
| **`context.pushReplacement(location)`** | Thay thế duy nhất trang trên cùng hiện tại | Có | Chuyển bước trung gian không muốn quay lại (vd nhập OTP → đặt lại mật khẩu) |
| **`context.replace(location)`** | Thay thế trang trên cùng nhưng giữ nguyên `pageKey` (không chạy transition push mới) | Không | Cập nhật URL cùng loại màn hình (vd đổi query filter trên thanh địa chỉ Web) |
| **`context.pop([result])`** | Gỡ trang trên cùng và trả `result` cho lệnh `push` đang `await` | — | Đóng màn hình tạm / form và gửi kết quả về màn gọi |

> [!TIP]
> Quy tắc nhanh: **cần khớp cây URL / nút Back về cha theo thiết kế app → dùng `go()`**; **cần mở đè tạm lên bất kỳ đâu hoặc `await` giá trị trả về → dùng `push()`**.

#### Ví dụ: mở màn hình bộ lọc trả kết quả bằng `push()` vs mở chi tiết bằng `go()`

**Bài toán:** Trong màn hình tìm việc làm (`/jobs`), người dùng bấm "Bộ lọc" để chọn mức lương và hình thức làm việc rồi quay lại áp dụng bộ lọc đó; còn khi bấm vào một tin tuyển dụng, ứng dụng chuyển sang `/jobs/job-99` theo đúng cây URL để có thể chia sẻ link.

**Luồng chạy:**

1. Bấm nút "Bộ lọc", `JobsScreen` gọi `await context.push<JobFilter>('/jobs/filter', extra: currentFilter)` — đẩy trang lọc đè lên trên cùng và chờ kết quả.
2. Tại `JobFilterScreen`, người dùng chọn xong và bấm "Áp dụng" → gọi `context.pop(selectedFilter)`.
3. `JobsScreen` kiểm tra `mounted` và nhận `selectedFilter`, sau đó gọi `context.go(...)` với query parameter mới (hoặc cập nhật state lọc). Khi người dùng bấm một tin cụ thể, gọi `context.go('/jobs/${job.id}')`.

```mermaid
sequenceDiagram
    participant Jobs as JobsScreen (/jobs)
    participant Router as GoRouter
    participant Filter as JobFilterScreen
    Jobs->>Router: (1) await context.push<JobFilter>('/jobs/filter')
    Router->>Filter: Đẩy lên đỉnh stack hiện tại
    Filter->>Router: (2) context.pop(selectedFilter)
    Router-->>Jobs: (3) Trả selectedFilter về Future
    Jobs->>Router: (3) context.go('/jobs?remote=true&minSalary=2000')
```

**Code:**

```dart
// jobs_screen.dart
Future<void> _openFilter(BuildContext context, JobFilter current) async {
  final selected = await context.push<JobFilter>( // (1) Đẩy lên stack & chờ kết quả
    '/jobs/filter',
    extra: current, // Dùng extra làm giá trị khởi tạo tạm; nếu null trang lọc dùng mặc định
  );
  if (!context.mounted || selected == null) return; // (3) Luôn kiểm tra context.mounted sau await
  final uri = Uri(
    path: '/jobs',
    queryParameters: {
      'remote': '${selected.remoteOnly}',
      'minSalary': '${selected.minSalary}',
    },
  );
  context.go(uri.toString()); // (3) Cập nhật URL khớp trạng thái lọc
}

// job_filter_screen.dart
void _applyFilter(BuildContext context, JobFilter draft) {
  context.pop(draft); // (2) Đóng trang lọc và trả kết quả về _openFilter
}
```

**Kết quả:** Bấm "Áp dụng" trên màn lọc đóng trang lọc, truyền `JobFilter` về `JobsScreen` và đồng bộ query lên URL `/jobs?remote=true&minSalary=2000`; bấm Back trên màn lọc trả `null` và không làm thay đổi danh sách.

### 4. Bảo vệ tuyến đường với `redirect`, `refreshListenable` và quay lại trang cũ (`?from=`)

Trong kiến trúc [5.1.3 Authentication and Token Handling](../../session_05/networking/authentication_tokens.md), `AuthRepository` (kế thừa `ChangeNotifier`) là nguồn sự thật duy nhất cho trạng thái đăng nhập. `GoRouter` nối trực tiếp vào nguồn đó qua hai tham số:

- **`refreshListenable`:** Khi `AuthRepository` gọi `notifyListeners()` (lúc đăng nhập thành công, bấm đăng xuất, hoặc `QueuedInterceptor` refresh token thất bại), `GoRouter` **tự động đánh giá lại `redirect`** trên tuyến đường hiện tại — mọi màn hình đều được bảo vệ mà không phải gọi `Navigator.pushAndRemoveUntil` thủ công.
- **`redirect(BuildContext context, GoRouterState state)`:**
  - Trả về `null` → cho phép đi tới `state.uri` bình thường.
  - Trả về chuỗi đường dẫn khác (vd `'/login?from=...'`) → chuyển hướng sang đó.
  - Có hai cấp: **top-level `redirect`** chạy cho mọi lần điều hướng (hợp với auth guard), và **route-level `redirect`** đặt trên từng `GoRoute` cụ thể (hợp với phân quyền riêng như `/admin` hoặc chuyển `/old-path` sang `/new-path`).
- **Quay lại đúng trang đích (`?from=`):** Khi chặn người dùng đang đi tới `/bookings/42`, gắn `?from=${Uri.encodeComponent(state.uri.toString())}` vào `/login`. Sau khi đăng nhập xong, đọc lại `from` và **xác thực nó là đường dẫn nội bộ** (bắt đầu bằng `/` và không bắt đầu bằng `//`) trước khi chuyển hướng để tránh lỗ hổng *open redirect*.

#### Ví dụ: bảo vệ tuyến đường theo `AuthRepository` và quay lại đúng deep link

**Bài toán:** Người dùng chưa đăng nhập bấm vào deep link `/bookings/42`. Ứng dụng phải chuyển sang `/login?from=%2Fbookings%2F42`, và ngay khi người dùng đăng nhập thành công thì tự đưa họ thẳng tới `/bookings/42` thay vì đẩy về trang chủ `/`.

**Luồng chạy:**

1. `GoRouter` đăng ký `refreshListenable: authRepository` để tự chạy lại `redirect` mỗi khi trạng thái đăng nhập đổi.
2. Khi mở `/bookings/42` lúc chưa đăng nhập (`!isAuthenticated` và không đứng ở `/login`), `redirect` mã hóa `state.uri` vào query `?from=` và trả về `/login?from=%2Fbookings%2F42`.
3. Người dùng đăng nhập thành công → `authRepository.signIn()` gọi `notifyListeners()` → `GoRouter` chạy lại `redirect` lúc đang đứng ở `/login?from=%2Fbookings%2F42`.
4. `redirect` thấy `isAuthenticated == true` và đang ở `/login` → đọc `from`, kiểm tra hợp lệ (nội bộ, không trỏ ngược lại `/login`) rồi trả về `'/bookings/42'`.

```mermaid
sequenceDiagram
    participant User as Người dùng
    participant Router as GoRouter
    participant Auth as AuthRepository (ChangeNotifier)
    User->>Router: Mở deep link '/bookings/42'
    Router->>Auth: (2) redirect() kiểm tra isAuthenticated → false
    Router-->>User: Chuyển tới '/login?from=%2Fbookings%2F42'
    User->>Auth: (3) Đăng nhập thành công → notifyListeners()
    Auth-->>Router: (1) refreshListenable kích hoạt lại redirect()
    Router->>Router: (4) Đang ở '/login' & đã đăng nhập → đọc & validate 'from'
    Router-->>User: Đưa thẳng tới '/bookings/42' (stack: ['/', '/bookings/42'])
```

**Code:**

```dart
// auth_redirect.dart — Chuyển thể từ compass_app/app/lib/routing/router.dart
import 'package:flutter/foundation.dart';
import 'package:go_router/go_router.dart';

abstract interface class AuthStateListenable implements Listenable {
  bool get isAuthenticated;
}

String? authRedirect(AuthStateListenable auth, GoRouterState state) {
  final isLoggedIn = auth.isAuthenticated;
  final isGoingToLogin = state.matchedLocation == '/login';

  if (!isLoggedIn) {
    if (isGoingToLogin) return null; // Tránh vòng lặp redirect vô tận
    final from = Uri.encodeComponent(state.uri.toString());
    return '/login?from=$from';      // (2) Lưu đích cũ vào query
  }

  if (isGoingToLogin) {
    final from = state.uri.queryParameters['from'];
    if (_isSafeInternalPath(from)) {
      return from;                   // (4) Quay lại đúng trang đích ban đầu
    }
    return '/';
  }

  return null;
}

bool _isSafeInternalPath(String? path) {
  if (path == null || path.isEmpty) return false;
  // Chỉ chấp nhận đường dẫn nội bộ bắt đầu bằng '/', chặn '//evil.com' và '/login'
  return path.startsWith('/') && !path.startsWith('//') && !path.startsWith('/login');
}
```

**Kết quả:** Chưa đăng nhập mà mở `/bookings/42` → chuyển sang `/login?from=%2Fbookings%2F42`; đăng nhập xong → tự nhảy vào `/bookings/42` mà `LoginScreen` không cần viết một dòng `context.go(...)` nào; bấm đăng xuất ở bất kỳ màn nào → tự về `/login`.

### 5. Điều hướng đa tab giữ trạng thái: `ShellRoute` vs `StatefulShellRoute.indexedStack` và `parentNavigatorKey`

Khi ứng dụng có thanh điều hướng dùng chung (BottomNavigationBar trên mobile hoặc NavigationRail trên tablet/desktop), `go_router` cung cấp hai loại vỏ (*shell*):

| | `ShellRoute` | `StatefulShellRoute.indexedStack` |
|---|---|---|
| Số `Navigator` bên trong | **1** `Navigator` chung cho mọi tab | **Mỗi tab (branch) 1 `Navigator` riêng** |
| Khi chuyển từ Tab A sang Tab B | Widget của Tab A bị **unmount** → mất vị trí cuộn, mất text đang nhập, mất stack con của Tab A | Cả Tab A và Tab B nằm trong `IndexedStack` → **giữ nguyên hoàn toàn** stack con và `State` |
| Khi nào dùng | Vỏ UI chung không cần giữ state giữa các nhánh (ví dụ thanh header chung của luồng onboarding) | **BottomNavigationBar / NavigationRail** của hầu hết ứng dụng mobile |

Một bài toán đi kèm rất phổ biến: **màn hình chi tiết mở từ trong Tab 1 nhưng cần che đi BottomNavigationBar** (ví dụ mở trình phát video toàn màn hình hoặc trang thanh toán). Giải pháp chuẩn là khai báo `final _rootNavigatorKey = GlobalKey<NavigatorState>();` truyền cho `GoRouter(navigatorKey: _rootNavigatorKey)`, sau đó gắn **`parentNavigatorKey: _rootNavigatorKey`** vào `GoRoute` của màn hình muốn đẩy lên trên vỏ tab!

#### Ví dụ: ứng dụng 2 tab giữ vị trí cuộn và mở trang chi tiết che BottomNavigationBar

**Bài toán:** Ứng dụng có 2 tab (*Khám phá* `/explore` và *Hồ sơ* `/profile`). Trang `/explore/category/:slug` hiển thị **bên trong** tab Khám phá (vẫn giữ BottomNavigationBar), còn trang `/explore/trip/:tripId` mở **toàn màn hình đè lên trên** BottomNavigationBar.

**Luồng chạy:**

1. Tạo `_rootNavigatorKey` truyền vào `GoRouter(navigatorKey: _rootNavigatorKey)`.
2. Bọc 2 nhánh tab bằng `StatefulShellRoute.indexedStack`; mỗi `StatefulShellBranch` tự quản lý ngăn xếp độc lập.
3. Route con `category/:slug` không đặt `parentNavigatorKey` nên render bên trong `Navigator` của nhánh `/explore` (thấy thanh tab). Route con `trip/:tripId` đặt `parentNavigatorKey: _rootNavigatorKey` nên render trên `Navigator` gốc (che thanh tab).
4. Khi bấm tab trên `NavigationBar`, gọi `navigationShell.goBranch(index, initialLocation: index == navigationShell.currentIndex)` — bấm tab khác thì giữ nguyên state tab cũ; bấm lại đúng tab đang đứng thì cuộn/lùi về đầu nhánh đó.

```mermaid
flowchart TB
    Root["Root Navigator (_rootNavigatorKey)"]
    Root --> Shell["(2) StatefulShellRoute.indexedStack<br/>Scaffold + NavigationBar"]
    Root --> Full["(3) /explore/trip/:tripId<br/>parentNavigatorKey: _rootNavigatorKey<br/>(Che BottomNavigationBar)"]
    Shell --> B0["Branch 0 Navigator (/explore)"]
    Shell --> B1["Branch 1 Navigator (/profile)"]
    B0 --> Cat["(3) /explore/category/:slug<br/>(Hiện bên trong tab)"]
```

**Code:**

```dart
// shell_router.dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';

final _rootNavigatorKey = GlobalKey<NavigatorState>(debugLabel: 'root'); // (1) Key của Navigator gốc

GoRouter buildShellRouter() {
  return GoRouter(
    navigatorKey: _rootNavigatorKey,
    initialLocation: '/explore',
    routes: [
      StatefulShellRoute.indexedStack( // (2) Mỗi nhánh giữ Navigator & State riêng
        builder: (context, state, navigationShell) {
          return Scaffold(
            body: navigationShell,
            bottomNavigationBar: NavigationBar(
              selectedIndex: navigationShell.currentIndex,
              onDestinationSelected: (index) => navigationShell.goBranch( // (4) Đổi tab giữ state
                index,
                initialLocation: index == navigationShell.currentIndex,
              ),
              destinations: const [
                NavigationDestination(icon: Icon(Icons.explore), label: 'Khám phá'),
                NavigationDestination(icon: Icon(Icons.person), label: 'Hồ sơ'),
              ],
            ),
          );
        },
        branches: [
          StatefulShellBranch(
            routes: [
              GoRoute(
                path: '/explore',
                builder: (_, __) => const ExploreScreen(),
                routes: [
                  GoRoute(
                    path: 'category/:slug', // (3) Không đặt parentNavigatorKey → nằm trong tab
                    builder: (_, state) => CategoryScreen(
                      slug: state.pathParameters['slug']!,
                    ),
                  ),
                  GoRoute(
                    path: 'trip/:tripId',
                    parentNavigatorKey: _rootNavigatorKey, // (3) Đẩy lên Navigator gốc → che BottomNav
                    builder: (_, state) => TripDetailScreen(
                      tripId: state.pathParameters['tripId']!,
                    ),
                  ),
                ],
              ),
            ],
          ),
          StatefulShellBranch(
            routes: [
              GoRoute(
                path: '/profile',
                builder: (_, __) => const ProfileScreen(),
              ),
            ],
          ),
        ],
      ),
    ],
  );
}
```

**Kết quả:** Cuộn sâu ở `/explore/category/beach`, chuyển sang `/profile`, rồi quay lại `Khám phá` → vẫn đứng đúng ở `/explore/category/beach` tại vị trí cuộn cũ; bấm vào một chuyến đi mở `/explore/trip/42` → che gọn `NavigationBar`, bấm Back quay lại đúng `/explore`.

### 6. `CustomTransitionPage`, `errorBuilder` và Type-Safe Routes với `go_router_builder`

1. **`pageBuilder` & `CustomTransitionPage`:** Mặc định `GoRoute.builder` bọc widget trong `MaterialPage` (hoặc `CupertinoPage`). Khi cần tắt hiệu ứng (ví dụ chuyển trang trên Web) dùng `NoTransitionPage`; khi cần hiệu ứng riêng (fade, trượt từ dưới lên cho modal toàn màn hình) dùng `CustomTransitionPage` (chi tiết kỹ thuật animation ở [9.1.3 Hero and Custom Transitions](../../session_09/animations/hero_custom_transitions.md)).
2. **`errorBuilder`:** Bắt mọi URL không khớp cây route (như deep link cũ đã gỡ bỏ hoặc người dùng gõ sai URL trên Web) để hiển thị trang 404 thân thiện kèm nút quay về `/`, thay vì màn hình lỗi đỏ mặc định của `go_router`.
3. **Type-Safe Routes với `go_router_builder`:** Gõ tay chuỗi `context.go('/explore/trip/$id?tab=map')` dễ gõ sai chính tả đường dẫn hoặc quên chuyển đổi kiểu `int`/`enum`. Package `go_router_builder` (chạy qua `build_runner`) cho phép khai báo route bằng class có annotation `@TypedGoRoute`, sinh sẵn phương thức `TripDetailRoute(tripId: 42).go(context)` được trình biên dịch kiểm tra ngay lúc viết code.

#### Ví dụ: chuyển trang fade tùy biến và khai báo tuyến đường an toàn kiểu

**Bài toán:** Màn hình xem ảnh toàn màn hình cần hiệu ứng mờ dần (*fade*) thay vì trượt ngang mặc định; đồng thời dự án muốn loại bỏ lỗi gõ nhầm chuỗi URL khi gọi sang trang chi tiết đơn khám bệnh.

```dart
// custom_transition_route.dart — Dùng pageBuilder khi cần kiểm soát Page & hiệu ứng
GoRoute(
  path: '/photo/:photoId',
  pageBuilder: (context, state) => CustomTransitionPage<void>(
    key: state.pageKey, // Giữ đúng pageKey để Navigator diff chuẩn
    child: PhotoViewerScreen(photoId: state.pathParameters['photoId']!),
    transitionsBuilder: (context, animation, secondaryAnimation, child) {
      return FadeTransition(opacity: animation, child: child);
    },
  ),
);
```

```dart
// appointment_routes.dart — Type-safe route với go_router_builder
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';

part 'appointment_routes.g.dart';

@TypedGoRoute<AppointmentsRoute>(
  path: '/appointments',
  routes: [
    TypedGoRoute<AppointmentDetailRoute>(path: ':appointmentId'),
  ],
)
class AppointmentsRoute extends GoRouteData with $AppointmentsRoute {
  const AppointmentsRoute();
  @override
  Widget build(BuildContext context, GoRouterState state) => const AppointmentsScreen();
}

class AppointmentDetailRoute extends GoRouteData with $AppointmentDetailRoute {
  const AppointmentDetailRoute({required this.appointmentId, this.highlightNotes = false});
  final int appointmentId;      // Tự parse String ↔ int an toàn
  final bool highlightNotes;    // Tự ánh xạ thành query ?highlight-notes=true

  @override
  Widget build(BuildContext context, GoRouterState state) =>
      AppointmentDetailScreen(id: appointmentId, highlightNotes: highlightNotes);
}

// Nơi gọi: không còn chuỗi URL rời rạc, compiler báo lỗi ngay nếu thiếu appointmentId
// const AppointmentDetailRoute(appointmentId: 108, highlightNotes: true).go(context);
```

**Kết quả:** Chạy `dart run build_runner build` sinh ra `$appRoutes` để truyền vào `GoRouter(routes: $appRoutes)`. Đổi tên tham số hoặc kiểu dữ liệu của route sẽ báo lỗi compile ngay tại mọi chỗ gọi.

### 7. Deep Linking phía native (Android App Links & iOS Universal Links)

Một hiểu nhầm phổ biến là nghĩ cài `go_router` xong là bấm link `https://app.example.com/articles/42` trên điện thoại sẽ mở ngay app. Thực tế gồm **hai chặng độc lập**:

1. **Chặng hệ điều hành (Native):** Hệ điều hành kiểm tra app có được xác minh là chủ sở hữu domain `https://app.example.com` hay không, rồi mở app và truyền `Uri` vào Flutter engine.
2. **Chặng Flutter (`go_router`):** `RouteInformationProvider` nhận `Uri` từ engine, chạy `redirect` (nếu cần login) và khớp cây `GoRoute`.

Những thứ bắt buộc phải cấu hình ở chặng Native (từ Flutter 3.19+, deep linking được bật mặc định trên Android nhưng vẫn cần `intent-filter` và xác minh domain):

- **Android (App Links):**
  - Trong `android/app/src/main/AndroidManifest.xml`, thêm `<intent-filter android:autoVerify="true">` cho `VIEW` + `DEFAULT` + `BROWSABLE` với `scheme="https"` và `host="app.example.com"`, cùng `<meta-data android:name="flutter_deeplinking_enabled" android:value="true" />`.
  - Host file `https://app.example.com/.well-known/assetlinks.json` chứa `package_name` và SHA-256 fingerprint của chứng chỉ ký app ([12.1.2 Signing and Versioning](../../session_12/release/signing_versioning.md)).
  - Kiểm thử nhanh qua ADB:
    ```bash
    adb shell am start -a android.intent.action.VIEW -c android.intent.category.BROWSABLE \
      -d "https://app.example.com/articles/42" com.example.myapp
    ```
- **iOS (Universal Links):**
  - Trong Xcode bật capability **Associated Domains** và thêm `applinks:app.example.com`, bật `FlutterDeepLinkingEnabled = true` trong `Info.plist`.
  - Host file `https://app.example.com/.well-known/apple-app-site-association` (JSON, không đuôi `.json`, trả `Content-Type: application/json`) khai báo `appIDs` (`<TeamID>.<BundleID>`) và `components`.
  - Kiểm thử trên iOS Simulator:
    ```bash
    xcrun simctl openurl booted "https://app.example.com/articles/42"
    ```

## Deep Dive: bên trong `Navigator.pages` diffing và `GoRouterDelegate`

Khi bạn gọi `context.go('/explore/trip/42')`, điều gì thực sự diễn ra bên dưới?

1. **`RouteInformationParser` tạo `RouteMatchList`:** `GoRouter` tách URL thành các đoạn, khớp từ gốc xuống lá của cây `routes`, gom mọi `pathParameters` và chạy chuỗi `redirect` (tối đa `redirectLimit` lần, mặc định 5 lần để phát hiện vòng lặp sớm).
2. **`GoRouterDelegate.build()` đổi `RouteMatchList` thành `List<Page>`:** Mỗi `GoRoute` khớp được biến thành một `Page` (như `MaterialPage`) có `key: state.pageKey` (một `ValueKey` gắn với đường dẫn khớp và vị trí trong stack).
3. **`Navigator` so sánh `pages` mới và cũ (diffing theo `Page.key`):**
   - `Page` nào giữ nguyên `key` → Flutter **giữ nguyên `Route` và `State` bên dưới** (không rebuild từ đầu, không chạy animation).
   - `Page` mới xuất hiện ở cuối danh sách → chạy animation **push**.
   - `Page` biến mất khỏi cuối danh sách → chạy animation **pop** và gọi `dispose()` trên `State` của màn hình đó.

```mermaid
flowchart LR
    Old["pages cũ:<br/>[ExplorePage(k1), TripPage(k2, id=42)]"] --> Diff{"Navigator.didUpdateWidget()<br/>So khớp theo Page.key"}
    New["pages mới (go '/explore'):<br/>[ExplorePage(k1)]"] --> Diff
    Diff --> Keep["k1 trùng → Giữ nguyên ExploreState"]
    Diff --> Pop["k2 biến mất → Chạy pop animation & dispose TripState"]
```

Hiểu cơ chế `Page.key` này giải thích ngay hai hành vi quan trọng:
- Nếu bạn đi từ `/explore/trip/42` sang `/explore/trip/99`, `state.pageKey` đổi (hoặc nếu cố tình đặt chung `key: const ValueKey('trip')` thì `TripDetailScreen` sẽ **không tạo `State` mới** mà gọi `didUpdateWidget` — rất hữu ích nếu muốn đổi nội dung tại chỗ mà không chạy animation push mới).
- Nếu bạn dùng `CustomTransitionPage` mà **quên truyền `key: state.pageKey`**, Flutter không nhận ra cùng một trang giữa các lần rebuild và có thể tạo lại `State` ngoài ý muốn.

## Ví dụ thực tế

### Ví dụ: ghép `GoRouter` với FCM Deep Link, Auth Guard và `StatefulShellRoute`

Bài toán hoàn chỉnh trong một ứng dụng sản phẩm: `GoRouter` được tạo **một lần duy nhất** ở tầng khởi động, nhận `AuthRepository` làm `refreshListenable`, có `StatefulShellRoute.indexedStack` cho thanh tab, và nhận callback điều hướng từ `PushNotificationService` ([7.1.4 Push Notifications (FCM)](../../session_07/firebase/push_notifications_fcm.md)).

```dart
// app_router.dart
import 'package:flutter/material.dart';
import 'package:go_router/go_router.dart';

class AuthRepository extends ChangeNotifier {
  bool _authenticated = false;
  bool get isAuthenticated => _authenticated;

  Future<void> signIn() async {
    _authenticated = true;
    notifyListeners();
  }

  Future<void> signOut() async {
    _authenticated = false;
    notifyListeners();
  }
}

final class AppRouter {
  AppRouter(this.authRepository) {
    router = GoRouter(
      navigatorKey: _rootNavigatorKey,
      initialLocation: '/explore',
      refreshListenable: authRepository,
      redirect: (context, state) {
        final loggedIn = authRepository.isAuthenticated;
        final onLogin = state.matchedLocation == '/login';
        if (!loggedIn) {
          if (onLogin) return null;
          final from = Uri.encodeComponent(state.uri.toString());
          return '/login?from=$from';
        }
        if (onLogin) {
          final from = state.uri.queryParameters['from'];
          if (from != null && from.startsWith('/') && !from.startsWith('//') && !from.startsWith('/login')) {
            return from;
          }
          return '/explore';
        }
        return null;
      },
      errorBuilder: (context, state) => Scaffold(
        appBar: AppBar(title: const Text('Không tìm thấy trang')),
        body: Center(
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Text('Đường dẫn không hợp lệ: ${state.uri}'),
              const SizedBox(height: 12),
              FilledButton(
                onPressed: () => context.go('/explore'),
                child: const Text('Về trang chủ'),
              ),
            ],
          ),
        ),
      ),
      routes: [
        GoRoute(
          path: '/login',
          builder: (context, state) => LoginScreen(onSignIn: authRepository.signIn),
        ),
        StatefulShellRoute.indexedStack(
          builder: (context, state, shell) => HomeShellScaffold(navigationShell: shell),
          branches: [
            StatefulShellBranch(routes: [
              GoRoute(
                path: '/explore',
                builder: (_, __) => const ExploreScreen(),
                routes: [
                  GoRoute(
                    path: 'trip/:tripId',
                    parentNavigatorKey: _rootNavigatorKey,
                    builder: (_, state) => TripDetailScreen(
                      tripId: state.pathParameters['tripId']!,
                    ),
                  ),
                ],
              ),
            ]),
            StatefulShellBranch(routes: [
              GoRoute(
                path: '/profile',
                builder: (_, __) => ProfileScreen(onSignOut: authRepository.signOut),
              ),
            ]),
          ],
        ),
      ],
    );
  }

  final AuthRepository authRepository;
  final _rootNavigatorKey = GlobalKey<NavigatorState>(debugLabel: 'root');
  late final GoRouter router;
}

// main_app.dart — Tạo AppRouter 1 lần trong State, nối FCM callback vào router.go
class MainApp extends StatefulWidget {
  const MainApp({super.key, required this.authRepository, required this.pushService});
  final AuthRepository authRepository;
  final PushNotificationService pushService;

  @override
  State<MainApp> createState() => _MainAppState();
}

class _MainAppState extends State<MainApp> {
  late final AppRouter _appRouter;

  @override
  void initState() {
    super.initState();
    _appRouter = AppRouter(widget.authRepository);
    // Khi bấm thông báo FCM có payload {'route': '/explore/trip/42'}, dùng go() để dựng đủ stack cha
    widget.pushService.onNavigateToRoute = (route) => _appRouter.router.go(route);
  }

  @override
  void dispose() {
    _appRouter.router.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return MaterialApp.router(
      routerConfig: _appRouter.router,
    );
  }
}
```

### Ví dụ: kiểm thử `redirect` và deep link bằng Widget Test

Một lợi ích lớn của việc tách `AppRouter(authRepository)` độc lập là bạn có thể kiểm thử toàn bộ luồng bảo vệ tuyến đường và deep link trong vài mili-giây mà không cần thiết bị thật ([11.1.2 Widget Testing and Golden Tests](../../session_11/testing/widget_golden_testing.md)):

```dart
// app_router_test.dart
testWidgets('Chưa đăng nhập mở deep link bị chuyển về /login rồi quay lại đích cũ', (tester) async {
  final auth = AuthRepository();
  final appRouter = AppRouter(auth);

  await tester.pumpWidget(MaterialApp.router(routerConfig: appRouter.router));
  appRouter.router.go('/explore/trip/42');
  await tester.pumpAndSettle();

  expect(find.byType(LoginScreen), findsOneWidget);

  await auth.signIn(); // refreshListenable tự kích hoạt redirect
  await tester.pumpAndSettle();

  expect(find.byType(TripDetailScreen), findsOneWidget);
});
```

## So sánh với các cách tiếp cận khác

| Giải pháp | Cơ chế | Ưu điểm nổi bật | Hạn chế | Phù hợp với |
|---|---|---|---|---|
| **Navigator 1.0** (`Navigator.push`) | Mệnh lệnh | Có sẵn trong SDK, không cần cấu hình, cực dễ cho dialog/sheet | Không đồng bộ Web URL, deep link không tự dựng stack cha | Modal tạm (`showDialog`, `showModalBottomSheet`), mini-app 2–3 màn hình |
| **`go_router`** *(chính thức Flutter)* | Khai báo trên Navigator 2.0 (hướng URL) | Nhẹ, dễ học, hỗ trợ mạnh Web URL, Deep Link, `redirect`, `StatefulShellRoute`, có `go_router_builder` | Khi app rất lớn cần tách route theo feature; ít tuỳ biến hơn `auto_route` ở một số ca guard phức tạp | **Mặc định khuyên dùng** cho phần lớn app Flutter (mobile + web) |
| **`auto_route`** | Khai báo trên Navigator 2.0 (hướng codegen) | Type-safe tuyệt đối từ đầu (mọi tham số đều qua class), `AutoRouteGuard` rõ ràng, hỗ trợ tabs mạnh | Phụ thuộc nặng vào `build_runner`, thời gian codegen tăng khi dự án lớn | Dự án lớn, team thích type-safe hoàn toàn theo phong cách annotation |
| **Navigator 2.0 thuần** | Tự viết `RouterDelegate` + `RouteInformationParser` | Không phụ thuộc package ngoài, kiểm soát 100% | Rất nhiều boilerplate, dễ dính bug với nested navigator và Android Back button | Thư viện/framework tùy biến rất đặc thù |

## Khi nào nên và không nên dùng

- **Nên dùng `go_router`** cho hầu hết ứng dụng Flutter đi vào sản phẩm thật: cần Deep Linking (App Links / Universal Links), hỗ trợ Web URL, auth guard tập trung qua `refreshListenable`, hoặc điều hướng đa tab giữ trạng thái.
- **Giữ `Navigator 1.0` cục bộ** cho hộp thoại/sheet tạm thời (`showDialog`, `showModalBottomSheet`, `showDatePicker`) — các API này hoạt động hoàn toàn bình thường trên cùng `Navigator` mà `go_router` quản lý.
- **Không cần ép `go_router`** cho công cụ nội bộ 1–2 màn hình không có URL và không có deep link.

## Sai lầm thường gặp

### 1. Khởi tạo `GoRouter(...)` ngay bên trong hàm `build()`

```dart
// ❌ SAI: mỗi lần xoay màn hình, bật bàn phím hay Provider cha rebuild → tạo GoRouter mới
// → người dùng bị đẩy ngược về initialLocation, mất sạch màn hình đang xem!
class MyApp extends StatelessWidget {
  const MyApp({super.key});
  @override
  Widget build(BuildContext context) {
    final auth = context.watch<AuthRepository>();
    return MaterialApp.router(
      routerConfig: GoRouter(initialLocation: '/explore', routes: [...]),
    );
  }
}

// ✅ ĐÚNG: tạo GoRouter một lần trong initState() (hoặc trong Provider ổn định) và dùng refreshListenable
class _MyAppState extends State<MyApp> {
  late final GoRouter _router = buildAppRouter(widget.authRepository);

  @override
  void dispose() {
    _router.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => MaterialApp.router(routerConfig: _router);
}
```

### 2. Vòng lặp `redirect` vô tận (redirect loop)

```dart
// ❌ SAI: khi ở '/login', !isLoggedIn vẫn đúng → trả '/login' liên tục cho tới khi vượt redirectLimit và crash
redirect: (context, state) {
  if (!auth.isAuthenticated) return '/login';
  return null;
}

// ✅ ĐÚNG: luôn kiểm tra xem đã đứng ở '/login' (hoặc các route công khai) chưa
redirect: (context, state) {
  final isPublic = state.matchedLocation == '/login' || state.matchedLocation == '/register';
  if (!auth.isAuthenticated && !isPublic) return '/login';
  if (auth.isAuthenticated && isPublic) return '/explore';
  return null;
}
```

### 3. Dùng `context.push()` cho deep link

```dart
// ❌ SAI: mở từ thông báo FCM khi app đang tắt → ngăn xếp chỉ có mỗi [TripDetailScreen]
// Người dùng bấm Back sẽ thoát thẳng app thay vì về /explore
pushService.onNavigateToRoute = (route) => router.push(route);

// ✅ ĐÚNG: dùng go() để router tự dựng đủ stack cha-con [ExploreScreen, TripDetailScreen]
pushService.onNavigateToRoute = (route) => router.go(route);
```

### 4. Phụ thuộc hoàn toàn vào `state.extra` rồi crash khi reload Flutter Web

```dart
// ❌ SAI: ép kiểu state.extra! → bấm F5 trên trình duyệt hoặc OS khôi phục tiến trình sẽ ném TypeError
GoRoute(
  path: 'trip/:tripId',
  builder: (_, state) => TripDetailScreen(trip: state.extra! as Trip),
);

// ✅ ĐÚNG: luôn lấy ID từ pathParameters làm nguồn chính; extra (nếu có) chỉ là dữ liệu xem trước tùy chọn
GoRoute(
  path: 'trip/:tripId',
  builder: (_, state) => TripDetailScreen(
    tripId: state.pathParameters['tripId']!,
    initialPreview: state.extra as Trip?,
  ),
);
```

### 5. Quên `parentNavigatorKey` khi muốn màn con che BottomNavigationBar

```dart
// ❌ SAI: đặt trong nhánh StatefulShellBranch mà không có parentNavigatorKey
// → thanh BottomNavigationBar vẫn hiện lù lù phía dưới màn hình thanh toán toàn màn hình
GoRoute(path: 'checkout', builder: (_, __) => const CheckoutScreen()),

// ✅ ĐÚNG: gắn parentNavigatorKey: _rootNavigatorKey để đẩy lên Navigator gốc
GoRoute(
  path: 'checkout',
  parentNavigatorKey: _rootNavigatorKey,
  builder: (_, __) => const CheckoutScreen(),
),
```

### 6. Gọi `context.pop()` khi không còn trang nào phía dưới

```dart
// ❌ SAI: nếu người dùng vào thẳng trang này bằng context.go('/settings') hoặc deep link,
// gọi context.pop() ném GoError("There is nothing to pop")
IconButton(
  icon: const Icon(Icons.close),
  onPressed: () => context.pop(),
)

// ✅ ĐÚNG: kiểm tra context.canPop() trước, nếu không pop được thì go về trang mặc định
IconButton(
  icon: const Icon(Icons.close),
  onPressed: () => context.canPop() ? context.pop() : context.go('/explore'),
)
```

## Trade-offs

- **Bản đồ route tập trung vs phân tán theo feature:** Khai báo toàn bộ cây route giúp kiểm soát URL và auth guard ở một nơi, nhưng khi dự án vượt 50–100 màn hình, file router đơn lẻ sẽ phình to. Giải pháp cân bằng là mỗi feature tự xuất danh sách `List<RouteBase>` (hoặc dùng `go_router_builder` tách file theo feature) rồi ghép lại ở `app_router.dart`.
- **URL thuần túy (`go`) vs trả kết quả trực tiếp (`push`):** Điều hướng theo URL đảm bảo tính khai báo và hỗ trợ Web/deep link hoàn hảo, nhưng không trả giá trị `Future<T?>` như `push()`. Trong thực tế, dự án kết hợp cả hai: `go()` cho tuyến đường chính và `push()`/`pop(result)` cho các màn hình chọn lựa/bộ lọc ngắn.
- **Chuỗi URL tay vs `go_router_builder`:** Viết chuỗi URL nhanh và không cần chạy `build_runner`, nhưng dễ sai chính tả khi refactor đường dẫn; thêm `go_router_builder` đổi lấy an toàn kiểu lúc biên dịch nhưng tốn thêm bước sinh code.

## Lịch sử phát triển

Flutter ban đầu chỉ có `Navigator 1.0` (2017) theo mô hình ngăn xếp mệnh lệnh. Năm **2020**, đội ngũ Flutter giới thiệu **Navigator 2.0 (`Router`)** để giải quyết Flutter Web URL và deep link phức tạp, nhưng API gốc (`RouterDelegate`, `RouteInformationParser`, `RouteInformationProvider`) quá nhiều boilerplate cho ứng dụng thường. Chris Sells tạo ra **`go_router`** (2021) để bọc Navigator 2.0 thành API hướng URL gọn nhẹ; năm **2022**, đội ngũ Flutter chính thức tiếp nhận bảo trì `go_router` trong `flutter/packages`. Từ bản **v7+ / v14+**, `go_router` bổ sung **`StatefulShellRoute.indexedStack`** làm giải pháp chuẩn cho Bottom Navigation đa nhánh giữ trạng thái, cùng `go_router_builder` cho type-safe routing.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [Session 08 Overview](../index.md), [3.1.1 Stateless and Stateful Widgets](../../session_03/widgets/stateless_stateful.md), [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md).
- **Liên quan trực tiếp:**
  - [5.1.3 Authentication and Token Handling](../../session_05/networking/authentication_tokens.md): dùng `AuthRepository` làm `refreshListenable` cho `redirect`.
  - [7.1.4 Push Notifications (FCM)](../../session_07/firebase/push_notifications_fcm.md): điều hướng deep link bằng `router.go(route)` khi bấm thông báo.
  - [9.1.3 Hero and Custom Transitions](../../session_09/animations/hero_custom_transitions.md): tùy biến hiệu ứng chuyển trang với `CustomTransitionPage`.
- **Học tiếp theo lộ trình:** [8.2.1 App Architecture and Layers](../architecture/app_architecture_layers.md) để tổ chức View/ViewModel bên trong từng route.

## Developer Curiosity Checklist

- Tại sao khi mở deep link `/explore/trip/42` bằng `context.go(...)`, nút Back lại đưa về `/explore`, còn dùng `context.push(...)` thì có thể thoát app?
- Khác biệt cốt lõi về vòng đời `Element`/`State` giữa `ShellRoute` và `StatefulShellRoute.indexedStack` là gì?
- Tại sao `GoRouter` không nên được tạo trong hàm `build()` và `refreshListenable` giúp giải quyết điều gì?
- Trong `CustomTransitionPage`, điều gì xảy ra nếu bạn quên truyền `key: state.pageKey`?
- Vì sao cần kiểm tra `_isSafeInternalPath(from)` trước khi chuyển hướng theo query `?from=` sau khi đăng nhập?
- Nếu người dùng bấm link `https://app.example.com/articles/42` trên Android nhưng link lại mở Chrome thay vì app Flutter, bạn sẽ kiểm tra những gì ở phía native?

## Tham khảo

- [Navigation and routing](https://docs.flutter.dev/ui/navigation) & [Set up app links / universal links](https://docs.flutter.dev/ui/navigation/deep-linking), docs.flutter.dev.
- [go_router](https://pub.dev/packages/go_router) & [go_router_builder](https://pub.dev/packages/go_router_builder), pub.dev.
- [StatefulShellRoute API](https://pub.dev/documentation/go_router/latest/go_router/StatefulShellRoute-class.html), pub.dev.
- [compass_app router.dart](https://github.com/flutter/samples/blob/main/compass_app/app/lib/routing/router.dart), flutter/samples.
