---
id: flutter.architecture.app_architecture_layers
title: App Architecture and Layers
summary: Kiến trúc phân tầng chính thức của Flutter (Guide to app architecture & `compass_app`): tách ứng dụng thành UI Layer (View thụ động + ViewModel 1-1 theo Unidirectional Data Flow), Domain Layer tùy chọn (UseCase khi phối hợp nhiều Repository), và Data Layer (Repository làm Single Source of Truth + Service bọc API/DB/SDK), kèm tách Model theo ranh giới tầng, đồng bộ nhiều màn hình qua Repository Stream và tổ chức thư mục Feature-first vs Layer-first.
status: reviewing
difficulty: intermediate
depth: deep-dive
estimated_reading_time: 28 phút
tags: [flutter, session-08, architecture, mvvm, udf, repository, layers, feature-first, clean-architecture]
prerequisites: [flutter.session08.overview, flutter.state.changenotifier_valuenotifier, flutter.networking.http_rest_dio, flutter.storage.sqlite_drift_hive]
related: [flutter.navigation.go_router_navigator2, flutter.architecture.dependency_injection, flutter.architecture.design_patterns_flutter]
learning_outcomes:
  - Giải thích được vai trò, chiều phụ thuộc và ranh giới của ba tầng trong hướng dẫn kiến trúc chính thức của Flutter (UI Layer, Domain Layer tùy chọn, Data Layer).
  - Phân biệt được trách nhiệm của View, ViewModel, UseCase, Repository và Service để không đặt nhầm logic nghiệp vụ vào Widget hoặc state nghiệp vụ vào Service.
  - Triển khai được luồng dữ liệu một chiều (Unidirectional Data Flow) đầy đủ từ View qua ViewModel xuống Repository (kết hợp Local DB + Remote API làm Single Source of Truth) và kiểm thử ViewModel không cần mạng.
  - Biết khi nào cần thêm Domain Layer (`UseCase`), khi nào nên tách Model theo tầng, và cách tổ chức thư mục Feature-first vs Layer-first tránh phụ thuộc chéo.
  - Nhận diện được và sửa các lỗi kiến trúc phổ biến: pass-through UseCase thừa, đưa `BuildContext` vào ViewModel, dùng chung model API/UI và ghép chéo hai ViewModel trực tiếp.
knowledge_gap: >
  Không phân tầng rõ ràng khiến Widget vừa dựng UI vừa gọi `Dio`/`FirebaseFirestore`, dữ liệu lệch nhau giữa màn Danh sách và màn Chi tiết, và không thể viết Unit Test nếu không dựng cả cây Widget; ngược lại áp dụng máy móc Clean Architecture với hàng loạt UseCase bọc 1-1 cho từng hàm Repository đơn giản làm codebase phình gấp đôi file boilerplate mà không tăng giá trị bảo trì.
---

# App Architecture and Layers

## Vấn đề cần giải quyết

Khi một dự án Flutter còn nhỏ (2–3 màn hình), viết mọi thứ trong một `StatefulWidget` rất nhanh. Nhưng khi dự án vượt mốc 10–15 màn hình và có nhiều lập trình viên cùng sửa, cách viết không phân tầng nhanh chóng tạo ra "God Widget":

```dart
// Một StatefulWidget ôm trọn gọi mạng, parse JSON, cache tạm và vẽ UI.
class _BookmarkListScreenState extends State<BookmarkListScreen> {
  bool _loading = true;
  List<Map<String, dynamic>> _items = [];

  @override
  void initState() {
    super.initState();
    _load();
  }

  Future<void> _load() async {
    final res = await Dio().get('https://api.example.com/bookmarks'); // (A) UI gọi thẳng mạng
    setState(() {
      _items = List<Map<String, dynamic>>.from(res.data['records']);  // (B) UI phụ thuộc schema JSON
      _loading = false;
    });
  }
  // ... build() đọc trực tiếp _items[i]['display_title']
}
```

Cách tổ chức trên dẫn tới bốn vấn đề dai dẳng:

1. **Thay đổi backend kéo sập UI:** Đổi tên trường JSON `display_title` thành `title` buộc phải mở từng file Widget ra dò sửa.
2. **Dữ liệu lệch nhau giữa các màn hình:** Màn Danh sách và màn Chi tiết cùng tự gọi API và tự giữ danh sách riêng; người dùng bỏ đánh dấu ở màn Chi tiết rồi bấm Back về Danh sách vẫn thấy mục đó còn nguyên.
3. **Không thể viết Unit Test nhanh:** Logic tải dữ liệu dính chặt vào `State`, `BuildContext` và `Dio()` khởi tạo cứng bên trong nên không test được nếu không dựng Widget tree và gọi mạng thật.
4. **Thái cực ngược lại — Over-engineering:** Cố ép mọi màn hình CRUD đơn giản phải đi qua đủ 5 lớp `Controller → UseCase → RepositoryImpl → RemoteDataSource → ApiClient` khiến thêm một trường dữ liệu phải mở 6 file ([Shotgun Surgery](../../../../knowledge/design-principles/04-code-smells-refactoring/smell-feature-envy-shotgun.md)).

Hướng dẫn kiến trúc chính thức của đội ngũ Flutter (**Guide to app architecture**, minh họa bằng `compass_app`) đưa ra một mô hình thực dụng dựa trên **MVVM + Repository (Single Source of Truth) + Unidirectional Data Flow (UDF)**.

## Sau khi học xong

- Giải thích được vai trò, chiều phụ thuộc và ranh giới của ba tầng trong hướng dẫn kiến trúc chính thức của Flutter (UI Layer, Domain Layer tùy chọn, Data Layer).
- Phân biệt được trách nhiệm của View, ViewModel, UseCase, Repository và Service để không đặt nhầm logic nghiệp vụ vào Widget hoặc state nghiệp vụ vào Service.
- Triển khai được luồng dữ liệu một chiều (Unidirectional Data Flow) đầy đủ từ View qua ViewModel xuống Repository (kết hợp Local DB + Remote API làm Single Source of Truth) và kiểm thử ViewModel không cần mạng.
- Biết khi nào cần thêm Domain Layer (`UseCase`), khi nào nên tách Model theo tầng, và cách tổ chức thư mục Feature-first vs Layer-first tránh phụ thuộc chéo.
- Nhận diện được và sửa các lỗi kiến trúc phổ biến: pass-through UseCase thừa, đưa `BuildContext` vào ViewModel, dùng chung model API/UI và ghép chéo hai ViewModel trực tiếp.

## App Architecture and Layers là gì?

**App Architecture trong Flutter** là cách chia ứng dụng thành các tầng có ranh giới trách nhiệm và chiều phụ thuộc một chiều rõ ràng: **UI Layer** (`View` + `ViewModel`), **Domain Layer (tùy chọn)** (`UseCase`), và **Data Layer** (`Repository` + `Service`), trong đó dữ liệu chảy từ Data lên UI còn sự kiện người dùng chảy từ UI xuống Data (**Unidirectional Data Flow**).

**Mental model: nhà hàng ba khu vực — sảnh phục vụ, bếp trưởng phối hợp (khi món phức tạp) và kho nguyên liệu.**
- **View (Widget):** Người phục vụ bưng đúng món đã bày sẵn (UI State) ra bàn và chuyển yêu cầu của khách (tap/input) vào quầy (**ViewModel**).
- **ViewModel:** Người quản lý đơn hàng của bàn ăn đó — biết món đang nấu, nấu xong hay báo hết nguyên liệu.
- **Repository (Data Layer):** **Kho trung tâm (Single Source of Truth)** — giữ tồn kho thật, quyết định lấy đồ tươi từ nhà cung cấp (**Remote Service**) hay lấy đồ dự trữ trong tủ lạnh (**Local Service**) và sơ chế mọi nguyên liệu thô thành món chuẩn (Domain Model).
- **UseCase (Domain Layer — chỉ có khi cần):** Bếp trưởng chỉ xuất hiện khi một món đặc biệt phải phối hợp cùng lúc 2–3 kho khác nhau và nhiều bàn cùng đặt quy trình đó.

```mermaid
flowchart TB
    subgraph UI["UI Layer"]
        V["View (Widget)<br/>Chỉ render UI State & gọi hành động"] <-->|"State xuống / Event lên"| VM["ViewModel (ChangeNotifier / Cubit / Notifier)<br/>1-1 với View, biến Domain Model → UI State"]
    end
    subgraph Domain["Domain Layer (Tùy chọn — chỉ thêm khi cần)"]
        UC["UseCase<br/>Phối hợp nhiều Repository hoặc tái sử dụng quy trình"]
    end
    subgraph Data["Data Layer"]
        Repo["Repository (Single Source of Truth)<br/>Cache, Sync, Retry, Map DTO → Domain Model"]
        Svc["Service (ApiClient / DriftDao / AuthService)<br/>Bọc SDK ngoài, không giữ state nghiệp vụ"]
        Repo --> Svc
    end
    VM -->|"Màn hình đơn giản"| Repo
    VM -.->|"Nghiệp vụ phức tạp"| UC
    UC -.-> Repo
```

## Cách hoạt động

### 1. Ranh giới trách nhiệm và quy tắc phụ thuộc giữa 3 tầng

Quy tắc vàng của kiến trúc phân tầng là **chiều phụ thuộc chỉ đi một chiều từ trên xuống dưới** (`UI → Domain (tùy chọn) → Data`):

- Tầng **Data** không bao giờ import `package:flutter/material.dart` hay biết sự tồn tại của `ViewModel` và `Widget`.
- Tầng **UI** không bao giờ gọi trực tiếp `Service` (`Dio`, `Drift`, `FirebaseFirestore`) mà luôn đi qua `Repository` (hoặc `UseCase`).
- Hai `ViewModel` không gọi trực tiếp sang nhau; nếu hai màn hình cần chia sẻ dữ liệu, cả hai cùng đọc từ chung một `Repository`.

| Thành phần | Tầng | Trách nhiệm chính | Tuyệt đối KHÔNG làm |
|---|---|---|---|
| **View** (`StatelessWidget` / `StatefulWidget`) | UI | Dựng cây Widget từ state của ViewModel; kích hoạt hành động (`viewModel.toggleDone(id)`); xử lý `SnackBar` / điều hướng theo tín hiệu | Gọi HTTP/SQLite/Firebase, tính toán nghiệp vụ, giữ business state dài hạn |
| **ViewModel** | UI | Quan hệ **1-1 với một màn hình**; giữ UI State (loading, danh sách đã lọc, thông báo lỗi); quản lý hành động bất đồng bộ | Import `material.dart`, giữ `BuildContext`, gọi `Navigator`/`GoRouter` trực tiếp |
| **UseCase** *(tùy chọn)* | Domain | Phối hợp **≥ 2 Repository** hoặc đóng gói quy trình nghiệp vụ tái sử dụng ở nhiều ViewModel | Bọc rỗng 1-1 một hàm của Repository (`return repo.getItems();`) |
| **Repository** | Data | **Single Source of Truth** cho một loại dữ liệu (`Task`, `Booking`, `User`); cache, đồng bộ offline-first, retry; chuyển đổi API/DB Model → Domain Model | Giữ cờ spinner của UI hay biết màn hình nào đang mở |
| **Service** | Data | Lớp bọc mỏng nhất quanh nguồn ngoài (`Dio`, `DriftDao`, `FirebaseAuth`, `SharedPreferencesAsync`); trả dữ liệu thô hoặc DTO | Giữ cache state nghiệp vụ dùng chung hay gọi ngược lên Repository |

### 2. UI Layer: `View` thụ động, `ViewModel` 1-1 và Unidirectional Data Flow (UDF)

Trong **Unidirectional Data Flow (UDF)**, vòng lặp tương tác luôn khép kín theo một chiều duy nhất:
1. **Event đi lên:** Người dùng bấm nút → `View` gọi phương thức trên `ViewModel`.
2. **State đổi ở một nơi:** `ViewModel` gọi `Repository`, cập nhật state của mình rồi gọi `notifyListeners()` (hoặc `emit()` trong Cubit/BLoC, `state = ...` trong Riverpod).
3. **State chảy xuống:** `View` lắng nghe qua `ListenableBuilder` (hoặc `BlocBuilder` / `ref.watch`) và vẽ lại đúng phần giao diện phụ thuộc vào state đó.

Điểm dễ sai ở tầng UI là **tác vụ chạy một lần (one-off UI side-effects)** như hiện `SnackBar` báo lỗi hay đóng màn hình sau khi lưu thành công. Không truyền `BuildContext` vào `ViewModel`; thay vào đó `View` gắn listener trong `initState()` (và cập nhật ở `didUpdateWidget()`, gỡ ở `dispose()`) để phản ứng khi `ViewModel` báo lỗi hoặc hoàn tất.

#### Ví dụ: màn hình quản lý công việc (`TaskListView` + `TaskListViewModel`) theo UDF

**Bài toán:** Màn hình danh sách công việc cần tải danh sách từ `TaskRepository`, cho phép đánh dấu hoàn thành một mục, và hiện `SnackBar` nếu thao tác lưu thất bại mà không truyền `BuildContext` vào `TaskListViewModel`.

**Luồng chạy:**

1. `TaskListView` gắn listener vào `widget.viewModel` trong `initState()` để bắt lỗi một lần (`errorMessage`), đồng thời dùng `ListenableBuilder` để vẽ danh sách.
2. Khi người dùng chạm vào checkbox của một công việc, `TaskListView` gọi `viewModel.toggleTask(task.id)`.
3. `TaskListViewModel` gọi `_repository.toggleCompleted(id)`; nếu thành công thì cập nhật danh sách, nếu lỗi thì đặt `errorMessage` và gọi `notifyListeners()`.
4. Listener trong `TaskListView` nhận `errorMessage != null`, hiển thị `SnackBar` rồi gọi `viewModel.clearError()` để không hiện lại thông báo cũ khi widget rebuild.

```mermaid
sequenceDiagram
    participant View as TaskListView (Widget)
    participant VM as TaskListViewModel
    participant Repo as TaskRepository (Data)
    View->>VM: (2) toggleTask(task.id)
    VM->>Repo: (3) toggleCompleted(task.id)
    alt Thành công
        Repo-->>VM: Danh sách Task mới
        VM->>VM: Cập nhật tasks → notifyListeners()
        VM-->>View: (1) ListenableBuilder vẽ lại danh sách
    else Lỗi mạng/DB
        Repo-->>VM: Ném Exception
        VM->>VM: errorMessage = 'Không lưu được' → notifyListeners()
        VM-->>View: (4) Listener hiện SnackBar & gọi clearError()
    end
```

**Code:**

```dart
// task_list_viewmodel.dart — UI Layer (không import package:flutter/material.dart)
import 'package:flutter/foundation.dart';

class TaskItem {
  const TaskItem({required this.id, required this.title, required this.completed});
  final String id;
  final String title;
  final bool completed;
}

abstract interface class TaskRepository {
  Future<List<TaskItem>> fetchTasks();
  Future<List<TaskItem>> toggleCompleted(String id);
}

class TaskListViewModel extends ChangeNotifier {
  TaskListViewModel(this._repository);
  final TaskRepository _repository;

  bool isLoading = false;
  List<TaskItem> tasks = const [];
  String? errorMessage;

  Future<void> load() async {
    isLoading = true;
    notifyListeners();
    try {
      tasks = await _repository.fetchTasks();
    } catch (_) {
      errorMessage = 'Không tải được danh sách công việc';
    } finally {
      isLoading = false;
      notifyListeners();
    }
  }

  Future<void> toggleTask(String id) async { // (2) Nhận event từ View
    try {
      tasks = await _repository.toggleCompleted(id); // (3) Ủy quyền xuống Data Layer
    } catch (_) {
      errorMessage = 'Không cập nhật được trạng thái công việc';
    }
    notifyListeners();
  }

  void clearError() { // (4) Xóa cờ lỗi sau khi View đã hiện SnackBar
    errorMessage = null;
  }
}

// task_list_view.dart — View thụ động chỉ render state & phản ứng side-effect
import 'package:flutter/material.dart';

class TaskListView extends StatefulWidget {
  const TaskListView({super.key, required this.viewModel});
  final TaskListViewModel viewModel;

  @override
  State<TaskListView> createState() => _TaskListViewState();
}

class _TaskListViewState extends State<TaskListView> {
  @override
  void initState() {
    super.initState();
    widget.viewModel.addListener(_onViewModelChanged); // (1) Lắng nghe one-off event
  }

  @override
  void didUpdateWidget(covariant TaskListView oldWidget) {
    super.didUpdateWidget(oldWidget);
    if (oldWidget.viewModel != widget.viewModel) {
      oldWidget.viewModel.removeListener(_onViewModelChanged);
      widget.viewModel.addListener(_onViewModelChanged);
    }
  }

  @override
  void dispose() {
    widget.viewModel.removeListener(_onViewModelChanged);
    super.dispose();
  }

  void _onViewModelChanged() {
    final msg = widget.viewModel.errorMessage;
    if (msg != null && mounted) { // (4) Hiện SnackBar ngay tại View có BuildContext hợp lệ
      ScaffoldMessenger.of(context).showSnackBar(SnackBar(content: Text(msg)));
      widget.viewModel.clearError();
    }
  }

  @override
  Widget build(BuildContext context) {
    return ListenableBuilder( // (1) Chỉ rebuild phần thân khi state đổi
      listenable: widget.viewModel,
      builder: (context, _) {
        if (widget.viewModel.isLoading) {
          return const Center(child: CircularProgressIndicator());
        }
        return ListView.builder(
          itemCount: widget.viewModel.tasks.length,
          itemBuilder: (_, index) {
            final task = widget.viewModel.tasks[index];
            return CheckboxListTile(
              title: Text(task.title),
              value: task.completed,
              onChanged: (_) => widget.viewModel.toggleTask(task.id), // (2) Đẩy event lên VM
            );
          },
        );
      },
    );
  }
}
```

**Kết quả:** `TaskListViewModel` không phụ thuộc một ký tự nào vào `material.dart` hay `BuildContext`, dễ dàng chạy Unit Test thuần Dart; `TaskListView` luôn đồng bộ với state mới nhất và không bao giờ dính lỗi *"Don't use BuildContext across async gaps"*. *(Ở bài [8.2.3 Design Patterns in Flutter](design_patterns_flutter.md), các cờ `isLoading` và `errorMessage` lặp lại này sẽ được đóng gói gọn hơn nữa bằng cặp `Command` + `Result`.)*

### 3. Data Layer: `Service` mỏng và `Repository` làm Single Source of Truth (SSOT)

Một sai lầm phổ biến là gộp `Repository` và `Service` làm một, hoặc biến `Repository` thành lớp gọi thẳng API không hơn không kém. Thực tế hai thành phần này có vai trò tách biệt rõ ràng:

- **`Service` (Remote hoặc Local):** Chỉ nói chuyện với đúng một nguồn bên ngoài (`Dio` HTTP client, Drift DAO ở [6.1.2 SQLite, Drift and Hive](../../session_06/storage/sqlite_drift_hive.md), `FirebaseAuth`). Nó không biết cache là gì và không giữ dữ liệu dùng chung.
- **`Repository`:** Là **nguồn sự thật duy nhất (Single Source of Truth)** cho một thực thể nghiệp vụ. Nó kết hợp nhiều `Service` (ví dụ Local DB + Remote API), quyết định chiến lược đọc/ghi (cache-then-network, offline-first, retry), và phát ra dữ liệu sạch dạng **Domain Model**.

#### Ví dụ: `NoteRepository` kết hợp Local DB và Remote API (Cache-then-Network)

**Bài toán:** Ứng dụng ghi chú cần mở ra thấy ngay danh sách ghi chú lưu trong máy (kể cả khi mất mạng), đồng thời âm thầm gọi API kéo bản mới nhất về lưu vào Local DB để giao diện tự cập nhật mà `ViewModel` không cần biết dữ liệu đến từ SQLite hay server.

**Luồng chạy:**

1. `ViewModel` đăng ký lắng nghe `noteRepository.watchNotes()` — thực chất là `Stream<List<Note>>` đọc từ `NoteLocalService` (Drift/SQLite), đã map sang Domain Model `Note`.
2. Khi mở màn hình hoặc kéo làm mới, `ViewModel` gọi `noteRepository.refreshNotes()`.
3. `NoteRepository` gọi `NoteApiService.fetchNotes()` lấy danh sách `NoteApiDto`, chuyển đổi thành bản ghi lưu vào `NoteLocalService.upsertAll(...)`.
4. Ngay khi Local DB được ghi mới, `watchNotes()` tự phát danh sách cập nhật lên mọi `ViewModel` đang lắng nghe.

```mermaid
sequenceDiagram
    participant VM as NotesViewModel
    participant Repo as NoteRepositoryImpl (SSOT)
    participant Local as NoteLocalService (SQLite/Drift)
    participant Remote as NoteApiService (Dio)
    VM->>Repo: (1) watchNotes()
    Repo->>Local: (1) watchAll() → Stream<List<Note>>
    Local-->>VM: Hiện ngay dữ liệu cache trên máy
    VM->>Repo: (2) refreshNotes()
    Repo->>Remote: (3) fetchNotes() → List<NoteApiDto>
    Remote-->>Repo: List<NoteApiDto>
    Repo->>Local: (3) upsertAll(dtos)
    Local-->>VM: (4) Stream tự phát danh sách mới nhất
```

**Code:**

```dart
// note_repository.dart — Data Layer: Repository làm SSOT, phối hợp Local + Remote Service
class Note {
  const Note({required this.id, required this.title, required this.updatedAt});
  final String id;
  final String title;
  final DateTime updatedAt;
}

class NoteApiDto {
  const NoteApiDto({required this.noteId, required this.heading, required this.updatedEpochMs});
  final String noteId;
  final String heading;
  final int updatedEpochMs;
}

abstract interface class NoteLocalService {
  Stream<List<Note>> watchAll();
  Future<void> upsertAll(List<Note> notes);
}

abstract interface class NoteApiService {
  Future<List<NoteApiDto>> fetchNotes();
}

abstract interface class NoteRepository {
  Stream<List<Note>> watchNotes();
  Future<void> refreshNotes();
}

class NoteRepositoryImpl implements NoteRepository {
  NoteRepositoryImpl({required NoteLocalService local, required NoteApiService remote})
      : _local = local,
        _remote = remote;

  final NoteLocalService _local;
  final NoteApiService _remote;

  @override
  Stream<List<Note>> watchNotes() => _local.watchAll(); // (1) Local DB là nguồn sự thật cho UI

  @override
  Future<void> refreshNotes() async { // (2) Làm mới từ server rồi đổ vào Local DB
    final dtos = await _remote.fetchNotes(); // (3) Chỉ Service gọi API ngoài
    final domainNotes = dtos
        .map((dto) => Note(
              id: dto.noteId,
              title: dto.heading,
              updatedAt: DateTime.fromMillisecondsSinceEpoch(dto.updatedEpochMs),
            ))
        .toList(growable: false);
    await _local.upsertAll(domainNotes); // (4) Ghi DB → watchNotes() tự phát cho mọi màn hình
  }
}
```

**Kết quả:** Bật chế độ máy bay rồi mở app → màn hình vẫn hiện ngay ghi chú cũ từ Local DB; có mạng lại và kéo làm mới → server trả dữ liệu mới, `NoteRepositoryImpl` cập nhật DB và mọi màn hình đang nghe `watchNotes()` tự đồng bộ.

### 4. Tách Model theo ranh giới tầng (API Model vs DB Model vs Domain Model)

Một nguyên tắc quan trọng của `compass_app` là **không để API Model rò rỉ lên tầng UI**:

- **API Model (`DestinationApiModel` / DTO):** Phản chiếu sát JSON của backend (thường sinh bằng `json_serializable` ở [5.1.2 JSON Serialization and Codegen](../../session_05/networking/json_serialization_codegen.md)), có thể chứa field `nullable`, chuỗi ngày ISO, mã trạng thái số nguyên `0/1/2`.
- **DB Model / Table Row:** Phản chiếu cấu trúc bảng SQLite/Drift (khóa ngoại, cột `int` cho boolean).
- **Domain Model (`Destination`, `Note`):** Lớp Dart thuần, bất biến (`final` fields), kiểu dữ liệu sạch (`DateTime`, `enum`, không nullable thừa), **không chứa annotation JSON hay DB**.

Nếu ngày mai backend đổi field JSON `heading` thành `title` hoặc đổi `updatedEpochMs` sang chuỗi ISO-8601, bạn chỉ sửa đúng chỗ mapping trong `Repository` — toàn bộ `ViewModel` và `View` không phải sửa một dòng nào ([Protected Variations](../../../../knowledge/design-principles/03-grasp/grasp-protected-variations.md)).

### 5. Domain Layer (tùy chọn): Khi nào tạo `UseCase` và khi nào bỏ qua

Đây là điểm khác biệt thực dụng nhất của hướng dẫn Flutter chính thức so với Clean Architecture truyền thống:

- **Bỏ qua Domain Layer (`ViewModel` gọi thẳng `Repository`)** khi màn hình chỉ thao tác trên **1 Repository** với logic đơn giản (lấy danh sách, xem chi tiết, đánh dấu yêu thích, sửa hồ sơ). Không tạo `GetTripsUseCase` chỉ để viết một dòng `return _repo.getTrips();`.
- **Thêm `UseCase`** khi một quy trình nghiệp vụ thỏa một trong hai điều kiện:
  1. **Phối hợp từ 2 Repository trở lên** (ví dụ tạo đơn đặt chuyến cần đọc cấu hình hành trình từ `ItineraryConfigRepository`, tải danh sách hoạt động từ `ActivityRepository`, rồi lưu vào `BookingRepository`).
  2. **Quy tắc nghiệp vụ phức tạp được dùng lại ở nhiều `ViewModel`** (ví dụ tính giá sau mã giảm giá + thuế + phí vận chuyển ở cả màn Giỏ hàng lẫn màn Thanh toán).

#### Ví dụ: `BookingCreateUseCase` phối hợp nhiều Repository trong `compass_app`

**Bài toán:** Khi người dùng xác nhận đặt chuyến đi trong `compass_app`, hệ thống phải lấy cấu hình hành trình đang chọn (`ItineraryConfigRepository`), tra thông tin chi tiết điểm đến (`DestinationRepository`) và danh sách hoạt động (`ActivityRepository`), ghép thành đối tượng `Booking` hợp lệ rồi lưu qua `BookingRepository`. Nếu đặt toàn bộ quy trình này vào `BookingViewModel`, ViewModel sẽ phải phụ thuộc 4 Repository và khó tái sử dụng.

**Luồng chạy:**

1. `BookingViewModel` gọi `bookingCreateUseCase.createFromCurrentConfig()`.
2. `BookingCreateUseCase` đọc cấu hình hiện tại từ `ItineraryConfigRepository` (kiểm tra đủ ngày đi/về và `destinationId`).
3. UseCase gọi song song `DestinationRepository` và `ActivityRepository` bằng `Future.wait` để lấy chi tiết điểm đến và các hoạt động đã chọn.
4. UseCase lắp ráp thành `Booking` rồi lưu qua `BookingRepository.createBooking(booking)` và trả kết quả về cho ViewModel.

```mermaid
sequenceDiagram
    participant VM as BookingViewModel
    participant UC as BookingCreateUseCase (Domain)
    participant Cfg as ItineraryConfigRepo
    participant Dest as DestinationRepo & ActivityRepo
    participant Book as BookingRepo
    VM->>UC: (1) createFromCurrentConfig()
    UC->>Cfg: (2) getItineraryConfig()
    Cfg-->>UC: ItineraryConfig
    UC->>Dest: (3) Future.wait([getDestination, getActivities])
    Dest-->>UC: Destination + List<Activity>
    UC->>Book: (4) createBooking(booking)
    Book-->>UC: Booking đã lưu
    UC-->>VM: Trả Booking
```

**Code:**

```dart
// booking_create_use_case.dart — Chuyển thể từ compass_app/app/lib/domain/use_cases/booking/
class BookingCreateUseCase {
  BookingCreateUseCase({
    required ItineraryConfigRepository configRepo,
    required DestinationRepository destinationRepo,
    required ActivityRepository activityRepo,
    required BookingRepository bookingRepo,
  })  : _configRepo = configRepo,
        _destinationRepo = destinationRepo,
        _activityRepo = activityRepo,
        _bookingRepo = bookingRepo;

  final ItineraryConfigRepository _configRepo;
  final DestinationRepository _destinationRepo;
  final ActivityRepository _activityRepo;
  final BookingRepository _bookingRepo;

  Future<Booking> createFromCurrentConfig() async {
    final config = await _configRepo.getItineraryConfig();           // (2) Đọc cấu hình hiện tại
    final destinationId = config.destinationId;
    if (destinationId == null || config.startDate == null || config.endDate == null) {
      throw StateError('Chưa chọn đủ điểm đến và ngày đi');
    }

    final (destination, activities) = await (                        // (3) Tải song song 2 repo
      _destinationRepo.getById(destinationId),
      _activityRepo.getByIds(config.activityIds),
    ).wait;

    final booking = Booking(
      destination: destination,
      activities: activities,
      startDate: config.startDate!,
      endDate: config.endDate!,
    );
    return _bookingRepo.createBooking(booking);                      // (4) Lưu vào BookingRepository
  }
}
```

**Kết quả:** `BookingViewModel` chỉ cần phụ thuộc duy nhất `BookingCreateUseCase`, còn logic phối hợp 4 Repository được kiểm thử độc lập trong `booking_create_use_case_test.dart`.

### 6. Tổ chức thư mục: Feature-first vs Layer-first và quy tắc import

Hai cách chia thư mục phổ biến nhất trong Flutter đều dùng chung 3 tầng kiến trúc phía trên, chỉ khác cách gom file:

```text
# Cách 1: Layer-first (như compass_app — hợp dự án nhỏ/vừa < 15 tính năng)
lib/
├── config/                  # Composition Root (dependencies.dart)
├── routing/                 # GoRouter
├── domain/
│   ├── models/              # Domain models dùng chung
│   └── use_cases/           # Chỉ thêm khi cần
├── data/
│   ├── repositories/        # Interface + Remote/Local implementation
│   └── services/            # ApiClient, LocalDb, SharedPreferences
└── ui/
    ├── core/                # Theme, widget dùng chung
    ├── home/                # HomeScreen + HomeViewModel
    └── booking/             # BookingScreen + BookingViewModel
```

```text
# Cách 2: Feature-first (hợp dự án vừa/lớn > 15 tính năng, nhiều team song song)
lib/
├── app/                     # App widget, router, DI root
├── core/                    # Hạ tầng chung: network, theme, result/command, error
└── features/
    ├── auth/
    │   ├── data/            # auth_api_service.dart, auth_repository.dart
    │   └── ui/              # login_screen.dart, login_viewmodel.dart
    └── booking/
        ├── data/            # booking_service.dart, booking_repository.dart
        ├── domain/          # booking.dart, booking_create_use_case.dart
        └── ui/              # booking_screen.dart, booking_viewmodel.dart
```

> [!IMPORTANT]
> Khi dùng **Feature-first**, luôn giữ quy tắc: **Feature A không import trực tiếp `data/` hay `ui/` nội bộ của Feature B.** Nếu nhiều feature cùng cần một thực thể (như `User` hay `AuthRepository`), đưa interface/model đó ra `core/` hoặc một package/thư mục `shared/` có hợp đồng rõ ràng.

## Deep Dive: đồng bộ state giữa nhiều màn hình bằng `Repository` Stream (SSOT)

Một câu hỏi thường gặp khi chuyển sang MVVM: *"Màn hình A hiển thị danh sách sản phẩm yêu thích, người dùng mở màn hình B (Chi tiết) rồi bấm bỏ tim. Làm sao màn hình A cập nhật ngay mà không phải truyền callback qua `Navigator.pop` hay cho `DetailViewModel` gọi thẳng vào `ListViewModel`?"*

Câu trả lời nằm ở **Repository làm Single Source of Truth**:

```mermaid
flowchart TB
    Repo["FavoritesRepository (Single Source of Truth)<br/>Giữ Set<String> favoriteIds & phát Stream<Set<String>>"]
    Repo -->|"Stream<Set<String>>"| VMA["ListViewModel (Màn Danh sách)"]
    Repo -->|"Stream<Set<String>>"| VMB["DetailViewModel (Màn Chi tiết)"]
    VMB -->|"toggleFavorite(id)"| Repo
    VMA --> ViewA["ListView tự bỏ tim"]
    VMB --> ViewB["DetailView tự đổi icon tim"]
```

Khi `DetailViewModel` gọi `favoritesRepository.toggleFavorite(id)`:
1. `FavoritesRepository` cập nhật nguồn sự thật duy nhất (Local DB hoặc `StreamController.broadcast` / `ValueNotifier` bên trong Repository) và đồng bộ lên server.
2. Cả `ListViewModel` lẫn `DetailViewModel` đều lắng nghe `favoritesRepository.watchFavoriteIds()` nên **cả hai tự động cập nhật đồng bộ** mà không hề biết sự tồn tại của nhau.
3. Khi màn Chi tiết bị đóng (`DetailViewModel.dispose()` hủy `StreamSubscription`), không có rò rỉ bộ nhớ và không để lại callback treo nào.

## Ví dụ thực tế

### Ví dụ: kiểm thử `TaskListViewModel` thuần Dart không cần mạng hay Widget tree

Nhờ tách ranh giới `TaskRepository` (interface) ra khỏi `TaskListViewModel`, bạn viết được Unit Test kiểm chứng cả ca thành công lẫn ca lỗi trong vài mili-giây:

```dart
// test/task_list_viewmodel_test.dart
import 'package:flutter_test/flutter_test.dart';

class FakeTaskRepository implements TaskRepository {
  FakeTaskRepository({this.shouldFail = false});
  bool shouldFail;
  final List<TaskItem> _store = [
    const TaskItem(id: '1', title: 'Đọc Guide to app architecture', completed: false),
  ];

  @override
  Future<List<TaskItem>> fetchTasks() async {
    if (shouldFail) throw Exception('Mất kết nối');
    return List.unmodifiable(_store);
  }

  @override
  Future<List<TaskItem>> toggleCompleted(String id) async {
    if (shouldFail) throw Exception('Lỗi ghi dữ liệu');
    final i = _store.indexWhere((t) => t.id == id);
    final old = _store[i];
    _store[i] = TaskItem(id: old.id, title: old.title, completed: !old.completed);
    return List.unmodifiable(_store);
  }
}

void main() {
  test('toggleTask cập nhật trạng thái hoàn thành và không báo lỗi', () async {
    final vm = TaskListViewModel(FakeTaskRepository());
    await vm.load();
    await vm.toggleTask('1');

    expect(vm.tasks.single.completed, isTrue);
    expect(vm.errorMessage, isNull);
  });

  test('toggleTask khi Repository lỗi đặt errorMessage cho View hiển thị', () async {
    final repo = FakeTaskRepository();
    final vm = TaskListViewModel(repo);
    await vm.load();

    repo.shouldFail = true;
    await vm.toggleTask('1');

    expect(vm.errorMessage, isNotNull);
    expect(vm.tasks.single.completed, isFalse);
  });
}
```

### Ví dụ: tái cấu trúc dự án cũ theo từng màn hình (Strangler Fig)

Khi tiếp quản một dự án Flutter cũ toàn "God Widget", **không nên dừng phát triển 2 tháng để viết lại toàn bộ app**. Áp dụng kiến trúc mới từng lát cắt nhỏ:
1. Bắt đầu từ **1 màn hình mới** hoặc màn hình hay sinh bug nhất.
2. Tách phần gọi `Dio`/DB của màn hình đó ra `Service` + `Repository` trước (giữ nguyên UI).
3. Rút state và logic ra `ViewModel`, nối lại `View` bằng `ListenableBuilder`, rồi viết Unit Test cho `ViewModel`.
4. Dần dần các màn hình khác dùng chung `Repository` đó sẽ tự được hưởng lợi SSOT.

## So sánh với các cách tiếp cận khác

| Kiến trúc | Cấu trúc tầng | Ưu điểm | Nhược điểm | Phù hợp với |
|---|---|---|---|---|
| **Flutter Official MVVM (`compass_app`)** | UI (`View` + `ViewModel`) → Domain *(tùy chọn)* → Data (`Repository` + `Service`) | Chính thống từ đội Flutter, ít boilerplate, dễ học, dùng được với `ChangeNotifier`, Riverpod hoặc Cubit | Đòi hỏi kỷ luật để không nhét logic phức tạp nhiều repo vào ViewModel | **Mặc định khuyên dùng** cho phần lớn dự án Flutter |
| **Clean Architecture (4 tầng cổ điển)** | Presentation → Domain (`Entity` + `UseCase` + `Repo Interface`) → Data (`RepoImpl` + `DataSource`) | Tách biệt cực chặt, quen thuộc với team Android/Java lớn | Nhiều file pass-through cho màn CRUD đơn giản; tốn chi phí mapping giữa các tầng | Dự án enterprise rất lớn, nghiệp vụ phức tạp, nhiều team song song |
| **Riverpod Architecture (Feature-first)** | Presentation (`Widget` + `Controller/Notifier`) → Application (`Service/UseCase`) → Domain → Data (`Repository`) | Khớp mượt với Riverpod `AsyncNotifier`, `ref.watch`, `autoDispose` | Gắn chặt với hệ sinh thái Riverpod | Dự án chuẩn hóa toàn bộ trên Riverpod ([4.2.2 Riverpod](../../session_04/state/riverpod.md)) |
| **BLoC Architecture** | Presentation (`UI` + `Bloc`/`Cubit`) → Domain *(tùy chọn)* → Data (`Repository` + `DataProvider`) | Kiểm soát chuyển trạng thái chặt theo Event → State, dễ trace log | Nhiều boilerplate hơn `ChangeNotifier` với form/màn hình nhỏ | App có luồng trạng thái phức tạp (máy trạng thái hữu hạn, chat, realtime) |

## Khi nào nên và không nên dùng

- **Nên áp dụng bộ khung View → ViewModel → Repository → Service** cho mọi dự án Flutter đi vào sản phẩm thật (từ vài màn hình trở lên hoặc có > 1 người phát triển).
- **Chỉ thêm tầng Domain (`UseCase`)** khi nghiệp vụ phối hợp từ **2 Repository trở lên** hoặc cần tái sử dụng logic phức tạp ở nhiều `ViewModel`.
- **Không cần phân tầng nặng nề** cho prototype dùng 1–2 ngày, công cụ nội bộ 1–2 màn hình hoặc màn hình tĩnh chỉ hiển thị thông tin cố định.

## Sai lầm thường gặp

### 1. Tạo `UseCase` bọc rỗng 1-1 cho mọi hàm của `Repository`

```dart
// ❌ SAI: UseCase không thêm bất kỳ quy tắc hay phối hợp nào, chỉ tăng gấp đôi số file cần bảo trì
class GetTasksUseCase {
  GetTasksUseCase(this._repo);
  final TaskRepository _repo;
  Future<List<TaskItem>> call() => _repo.fetchTasks();
}

// ✅ ĐÚNG: ViewModel gọi thẳng TaskRepository; chỉ tạo UseCase khi phối hợp >= 2 Repository hoặc logic phức tạp
class TaskListViewModel extends ChangeNotifier {
  TaskListViewModel(this._repo);
  final TaskRepository _repo;
  Future<void> load() async => tasks = await _repo.fetchTasks();
}
```

### 2. Đưa `BuildContext` hoặc `GoRouter` vào `ViewModel`

```dart
// ❌ SAI: dính chặt vào vòng đời Widget, không chạy được Unit Test thuần Dart,
// dễ dính lỗi "Don't use BuildContext across async gaps" nếu user thoát màn hình giữa lúc gọi mạng
class CheckoutViewModel extends ChangeNotifier {
  Future<void> submit(BuildContext context) async {
    await _repo.placeOrder();
    Navigator.of(context).pop(); // Crash nếu màn hình đã bị unmount!
  }
}

// ✅ ĐÚNG: ViewModel chỉ phát state (hoặc cờ hoàn tất); View lắng nghe và gọi context.pop() sau khi kiểm tra mounted
class CheckoutViewModel extends ChangeNotifier {
  bool isSubmitted = false;
  Future<void> submit() async {
    await _repo.placeOrder();
    isSubmitted = true;
    notifyListeners();
  }
}
```

### 3. Dùng chung một class cho JSON API, bảng DB và UI

```dart
// ❌ SAI: gắn annotation JSON + DB trực tiếp lên class hiển thị ở UI
// → Đổi tên cột DB hoặc key JSON từ server kéo lỗi xuyên lên tận Widget
@JsonSerializable()
class User {
  @JsonKey(name: 'full_name_vn')
  final String? fullNameVn; // UI phải tự kiểm tra null khắp nơi
  User({this.fullNameVn});
}

// ✅ ĐÚNG: tách UserApiDto ở tầng Data và map sang Domain Model sạch (non-null) tại Repository
class User {
  const User({required this.id, required this.displayName});
  final String id;
  final String displayName;
}
```

### 4. Để `Service` tự giữ state dùng chung hoặc gọi chéo sang `Service` khác

```dart
// ❌ SAI: ApiService tự giữ biến cache và gọi ngược sang LocalDbService → logic đồng bộ rải rác ở tầng thấp
class NoteApiService {
  List<Note>? cached;
  final NoteLocalService local;
  NoteApiService(this.local);
}

// ✅ ĐÚNG: Service hoàn toàn stateless, chỉ bọc I/O; mọi cache và phối hợp Local/Remote nằm ở Repository
```

### 5. Cho hai `ViewModel` giữ tham chiếu và gọi trực tiếp lẫn nhau

```dart
// ❌ SAI: DetailViewModel gọi thẳng listViewModel.reload() → ghép cứng hai màn hình,
// không mở được màn Chi tiết từ deep link khi ListViewModel chưa tồn tại!
class DetailViewModel {
  DetailViewModel(this.listViewModel);
  final ListViewModel listViewModel;
}

// ✅ ĐÚNG: cả hai cùng nhận chung 1 Repository (SSOT); DetailViewModel ghi qua Repository,
// ListViewModel tự nhận thay đổi qua Stream/Listenable của Repository.
```

## Trade-offs

- **Tách Model theo tầng tốn thêm code mapping:** Phải viết hàm chuyển `Dto → Domain` ở `Repository`, nhưng đổi lại tầng UI và bài test được cách ly hoàn toàn khỏi biến động của API/DB bên ngoài.
- **Tầng Domain tùy chọn vs Clean Architecture cứng nhắc:** Bỏ qua `UseCase` cho màn CRUD giúp giảm 30–40% boilerplate và tăng tốc phát triển, nhưng đòi hỏi team review kỹ để khi một tính năng phình to (chạm tới 2–3 Repository) thì kịp thời rút `UseCase` ra khỏi `ViewModel`.
- **Feature-first vs Layer-first:** Feature-first mở rộng tốt cho team đông người nhưng dễ phát sinh phụ thuộc chéo giữa các feature nếu thiếu quy tắc kiểm soát import; Layer-first dễ nhìn ranh giới tầng ở dự án nhỏ nhưng khó tìm đủ file của một tính năng khi dự án có 40+ màn hình.

## Lịch sử phát triển

Giai đoạn 2018–2023, cộng đồng Flutter không có một tài liệu kiến trúc chuẩn từ đội ngũ phát triển SDK nên hình thành nhiều trường phái khác nhau (BLoC architecture, Riverpod feature-first, Clean Architecture port từ Android/Uncle Bob). Cuối năm **2024**, đội ngũ Flutter chính thức công bố bộ tài liệu **[Guide to app architecture](https://docs.flutter.dev/app-architecture/guide)** kèm ứng dụng tham chiếu **`compass_app`**, chốt rõ mô hình **MVVM + Repository (SSOT) + Unidirectional Data Flow**, nhấn mạnh tách tầng UI/Data và coi tầng Domain (`UseCase`) là tùy chọn.

## Kết nối hệ thống

- **Kiến thức nền tảng:** [Session 08 Overview](../index.md), [4.1.1 ChangeNotifier and ValueNotifier](../../session_04/state/changenotifier_valuenotifier.md), [5.1.1 REST APIs with http and Dio](../../session_05/networking/http_rest_dio.md), [6.1.2 SQLite, Drift and Hive](../../session_06/storage/sqlite_drift_hive.md).
- **Liên quan trực tiếp:**
  - [8.1.1 GoRouter and Navigator 2.0](../navigation/go_router_navigator2.md): nhận `AuthRepository` làm `refreshListenable`.
  - [OOP Design Principles — GRASP Controller](../../../../knowledge/design-principles/03-grasp/grasp-controller.md) & [SRP](../../../../knowledge/design-principles/02-solid/solid-srp.md): nền tảng tư duy phân tách trách nhiệm.
  - [11.1.1 Unit Testing and Mocking](../../session_11/testing/unit_testing_mocking.md): khai thác ranh giới `Repository` để test `ViewModel` và `UseCase` bằng Fake.
- **Học tiếp theo lộ trình:** [8.2.2 Dependency Injection](dependency_injection.md) (lắp ráp các tầng ở Composition Root) và [8.2.3 Design Patterns in Flutter](design_patterns_flutter.md).

## Developer Curiosity Checklist

- Sự khác nhau cốt lõi về trách nhiệm giữa `Service` và `Repository` trong tầng Data là gì?
- Tại sao hướng dẫn kiến trúc chính thức của Flutter coi tầng Domain (`UseCase`) là tùy chọn thay vì bắt buộc cho mọi màn hình?
- Khi màn hình Chi tiết cập nhật một bản ghi, làm thế nào để màn hình Danh sách bên dưới tự đồng bộ mà hai `ViewModel` không cần gọi trực tiếp lẫn nhau?
- Tại sao `ViewModel` không được giữ `BuildContext`, và `View` nên xử lý tác vụ một lần (như hiện `SnackBar`) theo cơ chế nào?
- Khi nào một dự án nên chuyển từ tổ chức thư mục Layer-first sang Feature-first, và quy tắc import nào cần giữ để tránh spaghetti giữa các feature?

## Tham khảo

- [Guide to app architecture](https://docs.flutter.dev/app-architecture/guide) & [App architecture case study](https://docs.flutter.dev/app-architecture/case-study), docs.flutter.dev.
- [compass_app](https://github.com/flutter/samples/tree/main/compass_app), flutter/samples (`app/lib/ui/`, `app/lib/data/`, `app/lib/domain/`).
- [Android Clean Architecture](../../../../knowledge/android/docs/session_07/architecture/clean_architecture.md) (đối chiếu tương đồng giữa Android và Flutter).
