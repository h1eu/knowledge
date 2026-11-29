---
title: "GRASP: Controller"
slug: "grasp-controller"
summary: "Mẫu GRASP Controller xác định đối tượng đứng ngay sau tầng giao diện để tiếp nhận và điều phối sự kiện hệ thống vào tầng nghiệp vụ, giúp tách rời UI khỏi Domain Logic."
difficulty: "intermediate"
depth: "lesson"
read_time: "15 phút đọc"
tags: ['grasp', 'controller', 'design-principles', 'oop', 'architecture']
domain: "Object-Oriented Design Principles"
module: "Module 03: GRASP Principles"
prerequisites: ['grasp-overview', 'solid-srp']
related: ['grasp-coupling-cohesion', 'grasp-pure-fabrication-indirection', 'smell-god-object']
learning_outcomes:
  - Giải thích được vai trò của GRASP Controller như cầu nối giữa tầng giao diện và tầng Domain
  - Phân biệt được Facade Controller và Use Case Controller để chọn đúng theo quy mô hệ thống
  - Thiết kế được một Controller gọn nhẹ chỉ làm nhiệm vụ điều phối thay vì ôm nghiệp vụ
  - Nhận diện được triệu chứng Fat Controller và cách tách về Lean Controller
knowledge_gap: >
  Thiếu GRASP Controller đúng chuẩn dẫn đến hai cực đoan: hoặc UI gọi thẳng và nhúng logic nghiệp vụ vào nút bấm/màn hình, hoặc Controller phình to thành Fat Controller chứa cả quy tắc nghiệp vụ lẫn câu lệnh truy vấn dữ liệu.
---

# GRASP: Controller

## Vấn đề cần giải quyết

Khi người dùng bấm nút trên màn hình mobile, gửi một HTTP request, hoặc chạy một lệnh CLI, hệ thống nhận được một **sự kiện hệ thống (system event)**. Câu hỏi đầu tiên ở ranh giới ngoài cùng của ứng dụng là: **đối tượng phi giao diện (non-UI object) đầu tiên nào nên đón nhận sự kiện này?**

Nếu không có một điểm tiếp nhận rõ ràng:

- **Tầng UI tự xử lý nghiệp vụ:** Code nút bấm hoặc màn hình tự tính toán quy tắc, tự gọi database và tự gửi thông báo. Khi đổi giao diện (ví dụ từ Web sang Mobile hoặc API), toàn bộ logic nghiệp vụ phải viết lại.
- **Tầng UI biết quá nhiều về Domain:** Một màn hình phải import trực tiếp hàng loạt service và entity bên trong, làm UI và Domain dính chặt vào nhau.

---

## Sau khi học xong

- Giải thích được vai trò của GRASP Controller như cầu nối giữa tầng giao diện và tầng Domain
- Phân biệt được Facade Controller và Use Case Controller để chọn đúng theo quy mô hệ thống
- Thiết kế được một Controller gọn nhẹ chỉ làm nhiệm vụ điều phối thay vì ôm nghiệp vụ
- Nhận diện được triệu chứng Fat Controller và cách tách về Lean Controller

---

## GRASP Controller là gì?

**GRASP Controller** là đối tượng đầu tiên nằm ngay sau tầng giao diện (UI/API/CLI), chịu trách nhiệm tiếp nhận một sự kiện hệ thống và **điều phối (delegate)** công việc sang các đối tượng thuộc tầng nghiệp vụ (Domain) để xử lý.

Hãy hình dung GRASP Controller giống như **lễ tân tại sảnh bệnh viện**: lễ tân tiếp nhận yêu cầu khám của bệnh nhân, kiểm tra giấy tờ đầu vào và chuyển hồ sơ đến đúng bác sĩ chuyên khoa — lễ tân tuyệt đối **không tự chẩn đoán bệnh hay kê đơn thuốc**.

> [!IMPORTANT]
> Controller là **cơ quan điều phối (coordinator)**, không phải nơi xử lý nghiệp vụ. Bản thân Controller là một đối tượng thuộc tầng ứng dụng (Application / Interface Adapter), đứng bên ngoài lõi Domain.

---

## Cách hoạt động

### 1. Hai biến thể Controller của Craig Larman

Trong *Applying UML and Patterns* (3rd ed., 2004), Craig Larman đưa ra hai lựa chọn chính cho Controller:

1. **Facade Controller:** Một đối tượng đại diện cho toàn bộ hệ thống hoặc một phân hệ lớn (ví dụ `LibrarySystemHandler`, `PosTerminalFacade`). Phù hợp khi hệ thống nhỏ và chỉ có vài sự kiện hệ thống.
2. **Use Case (Session) Controller:** Mỗi Use Case hoặc kịch bản nghiệp vụ có một Controller riêng (ví dụ `ReserveSeatController`, `CancelBookingController`). Phù hợp khi hệ thống lớn, nhiều luồng nghiệp vụ để tránh tạo ra một Facade phình to thành [God Object](../04-code-smells-refactoring/smell-god-object.md).

| Tiêu chí | Facade Controller | Use Case Controller |
|:---|:---|:---|
| **Phạm vi đại diện** | Toàn hệ thống hoặc một subsystem | Một kịch bản sử dụng (Use Case) cụ thể |
| **Số lượng class** | Ít (1 class cho cả nhóm tính năng) | Nhiều hơn (mỗi Use Case 1 class) |
| **Rủi ro lớn nhất** | Dễ phình to khi thêm tính năng mới | Tốn thêm file khi hệ thống quá đơn giản |
| **Khi nào chọn** | Prototype, hệ thống nhỏ (< 10 use cases) | Hệ thống vừa và lớn, nhiều team cùng phát triển |

---

### 2. Luồng điều phối của Use Case Controller

#### Ví dụ: đặt giữ chỗ ghế rạp chiếu phim

**Bài toán:** Khi khách hàng chọn ghế và bấm "Giữ chỗ" trên màn hình đặt vé, hệ thống phải kiểm tra suất chiếu còn ghế trống không, khóa tạm thời ghế trong 10 phút và trả về mã giữ chỗ — mà tầng UI không được phép biết cấu trúc nội bộ của suất chiếu hay dịch vụ khóa ghế.

**Luồng chạy:**

1. Tầng UI/API gọi `ReserveSeatController.handle(request)` với `screeningId`, `seatCode`, `customerId`.
2. Controller ủy thác cho `Screening` (Information Expert của suất chiếu) kiểm tra và đánh dấu ghế đang chọn.
3. Controller yêu cầu `SeatLockService` lưu khóa tạm thời 10 phút và trả kết quả mã giữ chỗ cho tầng giao diện.

```mermaid
sequenceDiagram
    participant UI as Giao diện Chọn ghế
    participant Ctrl as ReserveSeatController
    participant Screen as Screening (Domain)
    participant Lock as SeatLockService
    UI->>Ctrl: (1) handle(screeningId, seatCode, customerId)
    Ctrl->>Screen: (2) assertSeatAvailable(seatCode)
    Ctrl->>Lock: (3) acquireHold(screeningId, seatCode, customerId)
    Lock-->>Ctrl: reservationToken
    Ctrl-->>UI: Trả về mã giữ chỗ
```

**Code:**

```typescript
// ReserveSeatController.ts
interface ReserveSeatRequest {
  screeningId: string;
  seatCode: string;
  customerId: string;
}

class ReserveSeatController {
  constructor(
    private readonly screeningRepo: ScreeningRepository,
    private readonly seatLockService: SeatLockService
  ) {}

  // (1) Chỉ làm điều phối giữa các thành phần — không tự tính giá hay quản lý Map ghế
  async handle(req: ReserveSeatRequest): Promise<{ reservationToken: string }> {
    const screening = await this.screeningRepo.findById(req.screeningId);
    screening.assertSeatAvailable(req.seatCode); // (2) Nghiệp vụ kiểm tra nằm trong Domain Entity

    const token = await this.seatLockService.acquireHold( // (3) Ủy thác tạo khóa giữ chỗ
      req.screeningId,
      req.seatCode,
      req.customerId
    );
    return { reservationToken: token };
  }
}
```

**Kết quả:** Khi gọi `controller.handle({ screeningId: 'SC-101', seatCode: 'G07', customerId: 'U-9' })`, nếu ghế `G07` hợp lệ và còn trống, hệ thống trả về `{ reservationToken: '...' }`; nếu ghế đã bán, `Screening` ném lỗi nghiệp vụ mà Controller không cần chứa bất kỳ câu lệnh `if` kiểm tra trạng thái ghế nào.

---

## Ví dụ thực tế

1. **Web REST API / Backend:** Trong kiến trúc MVC hoặc Clean Architecture, các lớp như `ApproveLeaveController` hay `ResetPasswordUseCase` đóng vai trò **Use Case Controller** — nhận HTTP DTO, chuyển thành đầu vào sạch và gọi Domain xử lý.
2. **Ứng dụng Desktop / Mobile nhỏ:** Một màn hình cài đặt có 4–5 nút thao tác đơn giản có thể dùng chung một `SettingsFacadeController` thay vì tách 5 file controller riêng lẻ.

---

## Khi nào nên và không nên dùng

- **Nên dùng Use Case Controller** ngay khi hệ thống có nhiều nhóm nghiệp vụ khác nhau (đặt vé, thanh toán, hoàn tiền, báo cáo) để giữ [High Cohesion](grasp-coupling-cohesion.md) và tuân thủ [SRP](../02-solid/solid-srp.md).
- **Không nên dùng một Facade Controller duy nhất** khi ứng dụng liên tục phình to — vì mọi thay đổi ở bất kỳ tính năng nào cũng chạm vào cùng một file.
- **Không cần tách Controller phức tạp** cho các ứng dụng pure-CRUD không có quy tắc nghiệp vụ, nơi tầng điều phối chỉ chuyển tiếp thẳng một dòng sang lớp lưu trữ.

---

## Sai lầm thường gặp

### Fat Controller (Bloated Controller)

Sai lầm phổ biến nhất là biến Controller thành nơi **trực tiếp thực thi nghiệp vụ và truy vấn cơ sở dữ liệu** thay vì ủy thác:

```typescript
// SAI: Fat Controller ôm cả validation nghiệp vụ, tính số ngày phép và SQL
class LeaveApprovalController {
  async approve(leaveId: string, managerId: string): Promise<void> {
    const leave = await db.query('SELECT * FROM leaves WHERE id = ?', [leaveId]); // Truy vấn DB trực tiếp
    if (leave.status !== 'PENDING') throw new Error('Invalid state');             // Logic trạng thái ở Controller
    const daysUsed = leave.endDay - leave.startDay + 1;
    await db.query('UPDATE balances SET remaining = remaining - ? WHERE user_id = ?', [daysUsed, leave.userId]);
    await db.query('UPDATE leaves SET status = "APPROVED", approver = ? WHERE id = ?', [managerId, leaveId]);
  }
}
```

**Hậu quả:** Muốn kiểm thử quy tắc trừ ngày phép buộc phải dựng cả database và HTTP context; quy tắc chuyển trạng thái đơn nghỉ phép bị khóa chặt vào một endpoint duy nhất.

**Cách sửa (Lean Controller):** Trả quy tắc chuyển trạng thái và trừ ngày phép về Domain Entity (`LeaveRequest.approve()`), tách lưu trữ sang `LeaveRepository`, để Controller chỉ còn việc điều phối:

```typescript
// ĐÚNG: Lean Controller chỉ điều phối
class LeaveApprovalController {
  constructor(
    private readonly leaveRepo: LeaveRepository,
    private readonly balanceRepo: LeaveBalanceRepository
  ) {}

  async approve(leaveId: string, managerId: string): Promise<void> {
    const leave = await this.leaveRepo.findById(leaveId);
    const balance = await this.balanceRepo.findByEmployee(leave.employeeId);

    leave.approveBy(managerId, balance); // Nghiệp vụ nằm trọn trong Domain

    await this.leaveRepo.save(leave);
    await this.balanceRepo.save(balance);
  }
}
```

---

## Trade-offs

- **Tăng độ rõ ràng nhưng thêm một lớp trung chuyển:** Tách Controller giúp Unit Test tầng Domain độc lập hoàn toàn với UI/HTTP framework, nhưng với các tác vụ đơn giản lại thêm chi phí tạo DTO và mapping dữ liệu qua lại.
- **Giữ Controller mỏng là kỷ luật liên tục:** Nếu đội ngũ không kiểm soát trong code review, Controller rất dễ trượt dần thành Fat Controller theo thời gian.

---

## Lịch sử phát triển

Khái niệm Controller trong GRASP được Craig Larman mô tả trong *Applying UML and Patterns* (1997; 3rd ed., 2004), phát triển từ mô hình **MVC** (Trygve Reenskaug, Smalltalk-79) và **Boundary–Control–Entity** (Ivar Jacobson, 1992). Trong kiến trúc hiện đại (Hexagonal Architecture, Clean Architecture), vai trò của GRASP Use Case Controller tương ứng với **Application Service / Use Case Interactor** đứng ngay sau Web Controller.

---

## Kết nối hệ thống

- **Kiến thức nền tảng:** [3.1 GRASP: Hệ thống Gán Trách nhiệm](grasp-overview.md), [2.1 Single Responsibility Principle](../02-solid/solid-srp.md).
- **Liên quan trực tiếp:** [3.5 GRASP: Low Coupling & High Cohesion](grasp-coupling-cohesion.md), [3.6 GRASP: Pure Fabrication & Indirection](grasp-pure-fabrication-indirection.md), [4.1 The God Object](../04-code-smells-refactoring/smell-god-object.md).
- **Học tiếp theo lộ trình:** [3.5 GRASP: Low Coupling & High Cohesion](grasp-coupling-cohesion.md).

---

## Tham khảo

- Craig Larman — *Applying UML and Patterns* (3rd ed., 2004), Section 17.13: *Controller*.
- Ivar Jacobson — *Object-Oriented Software Engineering: A Use Case Driven Approach* (1992).
