---
title: "GRASP: Pure Fabrication & Indirection"
slug: "grasp-pure-fabrication-indirection"
summary: "Pure Fabrication tạo ra các class kỹ thuật 'nhân tạo' không có trong miền nghiệp vụ (Repository, Service, Adapter) để bảo vệ High Cohesion; Indirection đặt một thành phần trung gian để cắt đứt ghép nối trực tiếp giữa hai phần tử."
difficulty: "advanced"
depth: "lesson"
read_time: "18 phút đọc"
tags: ['grasp', 'pure-fabrication', 'indirection', 'design-principles', 'oop']
domain: "Object-Oriented Design Principles"
module: "Module 03: GRASP Principles"
prerequisites: ['grasp-coupling-cohesion', 'grasp-information-expert']
related: ['solid-dip', 'solid-srp', 'grasp-protected-variations']
learning_outcomes:
  - Giải thích được khi nào cần phá vỡ Information Expert để tạo ra một Pure Fabrication
  - Nhận diện được các biểu hiện phổ biến của Pure Fabrication như Repository, Mapper, Factory và Adapter
  - Thiết kế được lớp trung gian (Indirection) để tách rời hai thành phần khỏi sự phụ thuộc trực tiếp
  - Phân biệt được mối quan hệ giữa Pure Fabrication, Indirection và Dependency Inversion Principle (DIP)
knowledge_gap: >
  Không hiểu Pure Fabrication và Indirection khiến lập trình viên hoặc cố nhét mã truy vấn DB/API vào Entity làm hỏng Domain Model, hoặc nối thẳng tầng nghiệp vụ vào thư viện bên thứ ba dẫn đến không thể thay thế hay kiểm thử độc lập.
---

# GRASP: Pure Fabrication & Indirection

## Vấn đề cần giải quyết

Khi mô hình hóa phần mềm theo thế giới thực, không phải trách nhiệm nào cũng có một "chủ nhân tự nhiên" trong miền nghiệp vụ (Domain Model). Ví dụ, đối tượng `Appointment` (lịch hẹn khám bệnh) có thể tự kiểm tra xem lịch hẹn có bị hủy trễ hay không — nhưng **ai nên chịu trách nhiệm lưu lịch hẹn xuống PostgreSQL, hay gửi tin nhắn SMS nhắc lịch?**

Nếu ép mọi hành động vào các khái niệm tồn tại trong đời thực:

- **Domain Entity bị ô nhiễm hạ tầng:** `Appointment` phải import driver SQL và SDK nhà mạng, vi phạm nghiêm trọng [High Cohesion](grasp-coupling-cohesion.md) và [SRP](../02-solid/solid-srp.md).
- **Ghép nối trực tiếp không thể tách rời:** Lớp điều phối nghiệp vụ gọi thẳng vào API của một hãng vận chuyển hoặc thư viện ngoài cụ thể; chỉ cần đổi nhà cung cấp là phải sửa thẳng vào lõi nghiệp vụ.

---

## Sau khi học xong

- Giải thích được khi nào cần phá vỡ Information Expert để tạo ra một Pure Fabrication
- Nhận diện được các biểu hiện phổ biến của Pure Fabrication như Repository, Mapper, Factory và Adapter
- Thiết kế được lớp trung gian (Indirection) để tách rời hai thành phần khỏi sự phụ thuộc trực tiếp
- Phân biệt được mối quan hệ giữa Pure Fabrication, Indirection và Dependency Inversion Principle (DIP)

---

## Pure Fabrication & Indirection là gì?

**Pure Fabrication (Chế tạo thuần túy)** là việc chủ động tạo ra một class nhân tạo không đại diện cho bất kỳ khái niệm nào trong thế giới thực để gom nhóm các trách nhiệm kỹ thuật, qua đó giữ cho các Domain Entity luôn gọn và đạt High Cohesion. **Indirection (Gián tiếp hóa)** là việc đặt một thành phần trung gian đứng giữa hai phần tử để chúng không phải phụ thuộc trực tiếp vào nhau.

Hãy hình dung hai khái niệm này qua **bộ chuyển đổi điện (adapter) và ổ cắm trung gian**: ổ cắm chuyển đổi là thứ "nhân tạo" không có trong thiết bị gốc (Pure Fabrication), đồng thời đóng vai trò điểm trung gian (Indirection) để laptop và lưới điện ở các quốc gia khác nhau vẫn kết nối được mà không cần tháo sửa bo mạch của laptop.

> [!NOTE]
> Trong thực tế thiết kế, Pure Fabrication và Indirection thường song hành: hầu hết các lớp trung gian (**Indirection**) đều là những khái niệm nhân tạo (**Pure Fabrication**) như `Repository`, `Adapter`, `EventBus` hay `Gateway`.

---

## Cách hoạt động

### 1. Pure Fabrication — Tạo class nhân tạo để bảo vệ Domain

Theo Craig Larman (*Applying UML and Patterns*, 3rd ed., 2004), khi [Information Expert](grasp-information-expert.md) gợi ý đặt một trách nhiệm vào Domain Entity nhưng làm điều đó sẽ gây ra **Low Cohesion** hoặc **High Coupling**, ta cố ý bỏ qua Information Expert và tạo ra một Pure Fabrication.

Lưu ý quan trọng về **chiều phụ thuộc**: Domain Entity (`Appointment`) **không biết** đến sự tồn tại của `AppointmentRepository` hay `SmsReminderService`. Ngược lại, các lớp Pure Fabrication phụ thuộc vào `Appointment` để đọc dữ liệu cần lưu hoặc cần gửi, còn lớp điều phối (`ScheduleUseCase`) gọi cả ba.

```mermaid
graph TD
    subgraph Application["Tầng Điều phối (Use Case)"]
        UseCase["BookAppointmentUseCase"]
    end

    subgraph DomainCore["Tầng Domain (Không phụ thuộc hạ tầng)"]
        Appt["Appointment<br/>+ reschedule()<br/>+ cancel()<br/>+ canRemind()"]
    end

    subgraph PureFabrications["Pure Fabrications (Lớp nhân tạo kỹ thuật)"]
        Repo["AppointmentRepository<br/>(Lưu trữ bản ghi)"]
        Sms["SmsReminderService<br/>(Gửi tin nhắc lịch)"]
    end

    subgraph Infrastructure["Hạ tầng bên ngoài"]
        DB["PostgreSQL"]
        Telco["Nhà mạng SMS"]
    end

    UseCase --> Appt
    UseCase --> Repo
    UseCase --> Sms
    Repo -- đọc/dựng lại --> Appt
    Sms -- đọc thông tin lịch từ --> Appt
    Repo --> DB
    Sms --> Telco
```

#### Ví dụ: lưu lịch hẹn và gửi SMS nhắc lịch phòng khám

**Bài toán:** Sau khi bệnh nhân đặt hoặc đổi giờ hẹn khám, hệ thống cần lưu đối tượng `Appointment` xuống cơ sở dữ liệu và gửi SMS nhắc lịch, nhưng bản thân `Appointment` không được phép chứa code SQL hay gọi API viễn thông.

**Luồng chạy:**

1. `BookAppointmentUseCase` tạo mới thực thể `Appointment` (chứa quy tắc nghiệp vụ kiểm tra giờ khám hợp lệ).
2. `BookAppointmentUseCase` truyền `Appointment` sang Pure Fabrication thứ nhất là `AppointmentRepository` để lưu xuống DB.
3. `BookAppointmentUseCase` truyền `Appointment` sang Pure Fabrication thứ hai là `SmsReminderService` để định dạng nội dung và gửi tin nhắn.

```mermaid
sequenceDiagram
    participant UC as BookAppointmentUseCase
    participant Domain as Appointment (Domain)
    participant Repo as AppointmentRepository (PF)
    participant SMS as SmsReminderService (PF)
    UC->>Domain: (1) Khởi tạo & kiểm tra quy tắc giờ khám
    UC->>Repo: (2) save(appointment)
    UC->>SMS: (3) sendReminder(appointment)
```

**Code:**

```typescript
// Appointment.ts — Domain Entity thuần túy, chỉ giữ dữ liệu & quy tắc nghiệp vụ
class Appointment {
  constructor(
    public readonly id: string,
    public readonly patientPhone: string,
    public readonly scheduledAt: Date
  ) {
    if (scheduledAt.getTime() <= Date.now()) {
      throw new Error('Giờ hẹn phải ở tương lai');
    }
  }

  formatSummary(): string {
    return `Lịch khám ${this.id} lúc ${this.scheduledAt.toISOString()}`;
  }
}

// AppointmentRepository.ts — Pure Fabrication cho lưu trữ
class AppointmentRepository {
  constructor(private readonly db: { execute(sql: string, params: unknown[]): Promise<void> }) {}

  async save(appointment: Appointment): Promise<void> {
    await this.db.execute(
      'INSERT INTO appointments (id, phone, scheduled_at) VALUES (?, ?, ?)',
      [appointment.id, appointment.patientPhone, appointment.scheduledAt]
    );
  }
}

// SmsReminderService.ts — Pure Fabrication cho thông báo
class SmsReminderService {
  constructor(private readonly smsClient: { send(phone: string, text: string): Promise<void> }) {}

  async sendReminder(appointment: Appointment): Promise<void> {
    await this.smsClient.send(appointment.patientPhone, appointment.formatSummary());
  }
}

// BookAppointmentUseCase.ts — Điều phối
class BookAppointmentUseCase {
  constructor(
    private readonly repo: AppointmentRepository,
    private readonly reminder: SmsReminderService
  ) {}

  async execute(id: string, phone: string, scheduledAt: Date): Promise<void> {
    const appointment = new Appointment(id, phone, scheduledAt); // (1) Nghiệp vụ tạo lịch
    await this.repo.save(appointment);                            // (2) Ủy thác lưu trữ cho Pure Fabrication
    await this.reminder.sendReminder(appointment);                // (3) Ủy thác gửi SMS cho Pure Fabrication
  }
}
```

**Kết quả:** `Appointment` có thể kiểm thử hoàn toàn bằng một dòng `new Appointment(...)` mà không cần giả lập cơ sở dữ liệu hay cổng SMS; đồng thời việc đổi từ SQLite sang PostgreSQL chỉ gói gọn trong `AppointmentRepository`.

---

### 2. Indirection — Đặt thành phần trung gian để cắt ghép nối trực tiếp

Craig Larman định nghĩa Indirection: *"Assign the responsibility of mediation between two elements to an intermediate object to avoid direct coupling between them."*

Khác với Pure Fabrication (nhấn mạnh **tính nhân tạo** của lớp mới tạo để giữ High Cohesion), Indirection nhấn mạnh **vai trò trung gian hòa giải** giữa hai bên (ví dụ: giữa code nghiệp vụ và SDK bên thứ ba có cấu trúc API dị biệt, hoặc giữa hai module không nên biết tên nhau).

#### Ví dụ: Adapter & EventBus tách rời điều phối giao vận

**Bài toán:** Hệ thống cần tạo vận đơn với hãng Giao Hàng Nhanh (GHN). SDK của GHN yêu cầu cấu trúc JSON lồng nhau đặc thù (`to_district_id`, `service_type_id`, mã trạng thái số). Nếu `PackageDispatchService` gọi thẳng SDK của GHN, mọi thay đổi API của đối tác sẽ làm hỏng trực tiếp tầng nghiệp vụ.

**Luồng chạy:**

1. `PackageDispatchService` chỉ làm việc với cổng trung gian `ShippingCarrier` theo dữ liệu chuẩn hóa của hệ thống (`DispatchRequest`).
2. Lớp trung gian `GhnShippingAdapter` (Indirection) dịch dữ liệu chuẩn sang định dạng đặc thù của GHN SDK rồi gọi API thực tế.
3. Sau khi tạo vận đơn thành công, `PackageDispatchService` phát sự kiện qua `DomainEventBus` (Indirection thứ hai) để module thống kê hoặc kế toán tự lắng nghe mà `PackageDispatchService` không cần tham chiếu trực tiếp đến chúng.

```mermaid
sequenceDiagram
    participant Dispatch as PackageDispatchService
    participant Port as ShippingCarrier (Interface)
    participant Adapter as GhnShippingAdapter (Indirection)
    participant SDK as GhnExternalSdk
    participant Bus as DomainEventBus (Indirection)
    Dispatch->>Port: (1) createWaybill(request)
    Port->>Adapter: Thực thi qua hợp đồng
    Adapter->>SDK: (2) postOrder({ to_district_id, ... })
    SDK-->>Adapter: { order_code: "GHN99" }
    Adapter-->>Dispatch: "GHN99"
    Dispatch->>Bus: (3) publish("WaybillCreated", { code: "GHN99" })
```

**Code:**

```typescript
// ShippingCarrier.ts — Hợp đồng trung gian ổn định
interface DispatchRequest {
  trackingId: string;
  districtCode: number;
  weightGrams: number;
}

interface ShippingCarrier {
  createWaybill(request: DispatchRequest): Promise<string>;
}

// GhnShippingAdapter.ts — Indirection chuyển đổi giữa Domain và SDK ngoài
interface GhnExternalSdk {
  postOrder(payload: { client_order_code: string; to_district_id: number; weight: number }): Promise<{ order_code: string }>;
}

class GhnShippingAdapter implements ShippingCarrier {
  constructor(private readonly ghnSdk: GhnExternalSdk) {}

  async createWaybill(request: DispatchRequest): Promise<string> {
    const res = await this.ghnSdk.postOrder({               // (2) Dịch sang schema riêng của GHN
      client_order_code: request.trackingId,
      to_district_id: request.districtCode,
      weight: request.weightGrams,
    });
    return res.order_code;
  }
}

// DomainEventBus.ts — Indirection tách rời bên phát và bên nhận sự kiện
class DomainEventBus {
  private readonly handlers = new Map<string, Array<(payload: unknown) => void>>();

  subscribe(eventName: string, handler: (payload: unknown) => void): void {
    const list = this.handlers.get(eventName) ?? [];
    list.push(handler);
    this.handlers.set(eventName, list);
  }

  publish(eventName: string, payload: unknown): void {
    for (const handler of this.handlers.get(eventName) ?? []) {
      handler(payload);
    }
  }
}

// PackageDispatchService.ts
class PackageDispatchService {
  constructor(
    private readonly carrier: ShippingCarrier,
    private readonly eventBus: DomainEventBus
  ) {}

  async dispatch(request: DispatchRequest): Promise<string> {
    const waybillCode = await this.carrier.createWaybill(request);         // (1) Chỉ biết interface
    this.eventBus.publish('WaybillCreated', { trackingId: request.trackingId, waybillCode }); // (3) Không biết subscriber
    return waybillCode;
  }
}
```

**Kết quả:** Khi bổ sung đối tác ViettelPost hoặc đổi phiên bản API của GHN, `PackageDispatchService` giữ nguyên không sửa dòng nào; đồng thời các module lắng nghe sự kiện `WaybillCreated` có thể thêm hoặc gỡ bỏ tự do.

---

### 3. Mối quan hệ với Dependency Inversion Principle (DIP)

- **Pure Fabrication** trả lời: *"Đặt trách nhiệm kỹ thuật này ở class nào khi Domain Entity không nên chứa nó?"* → Sinh ra `Repository`, `Mapper`, `Adapter`, `DomainService`.
- **Indirection** trả lời: *"Làm sao hai thành phần không phụ thuộc trực tiếp vào nhau?"* → Đặt một lớp hoặc interface trung gian đứng giữa.
- **[DIP](../02-solid/solid-dip.md)** là nguyên lý kiến trúc tổng quát hóa kết quả của hai mẫu trên: cả tầng nghiệp vụ lẫn tầng hạ tầng đều cùng phụ thuộc vào một abstraction nằm ở phía tầng nghiệp vụ.

---

## Ví dụ thực tế

1. **Pure Fabrication phổ biến trong dự án thật:** `Repository` (lưu trữ), `Mapper` (chuyển đổi Entity ↔ DTO), `DataLoader` / `CacheDecorator`, `PdfExportService`.
2. **Indirection phổ biến trong dự án thật:** `Adapter` bọc thư viện bên thứ ba (Stripe, Firebase, AWS S3), `Mediator` / `EventBus` tách giao tiếp giữa các module UI, và `Proxy` / `Gateway` ở ranh giới microservice.

---

## Khi nào nên và không nên dùng

- **Nên dùng Pure Fabrication** khi gán trách nhiệm theo Information Expert làm Domain Entity bị phình to, mất tính tập trung hoặc phải phụ thuộc vào cơ sở dữ liệu/mạng/file system.
- **Nên dùng Indirection** tại ranh giới giao tiếp với hệ thống ngoài (API đối tác, cổng thanh toán, trình duyệt/OS API) hoặc giữa hai module lớn cần tiến hóa độc lập.
- **Không nên dùng Indirection** cho mọi cặp class nội bộ trong cùng một module nhỏ (ví dụ tự tạo `IUserHelper` chỉ có đúng một implementation không bao giờ đổi) — làm code rối mà không mang lại giá trị bảo vệ thực sự.

---

## Sai lầm thường gặp

### 1. Vẽ hoặc thiết kế Domain Entity phụ thuộc ngược vào Repository

Nhiều lập trình viên theo mô hình Active Record nhưng lại cố bọc thành Repository, để `Appointment` tự gọi `this.repo.save(this)`. Điều đó khiến Entity vẫn bị dính chặt vào lớp lưu trữ. **Cách sửa:** Để tầng điều phối (Use Case / Application Service) gọi Repository, giữ Entity hoàn toàn không biết Repository tồn tại.

### 2. Lạm dụng Pure Fabrication thành "Anemic Service"

Tạo ra hàng loạt `AppointmentManager`, `AppointmentValidator`, `AppointmentCalculator` cho mọi logic nhỏ khiến bản thân `Appointment` không còn phương thức nghiệp vụ nào ([Anemic Domain Model](../04-code-smells-refactoring/smell-anemic-domain.md)). Chỉ dùng Pure Fabrication cho phần **kỹ thuật** hoặc nghiệp vụ **vắt ngang nhiều Entity độc lập**, không dùng để cướp logic vốn thuộc về Entity.

---

## Trade-offs

- **Độ phức tạp điều hướng code (Over-indirection):** David Wheeler từng nói câu kinh điển: *"All problems in computer science can be solved by another level of indirection — except for the problem of too many layers of indirection."* Quá nhiều tầng trung gian (`Controller → Service → Facade → Mediator → Port → Adapter`) khiến việc đọc và debug bằng "Go to Definition" trở nên mệt mỏi.
- **Boilerplate code:** Mỗi cặp interface + adapter hoặc event pub/sub đều cần thêm kiểu dữ liệu và mã ánh xạ (mapping).

---

## Lịch sử phát triển

Craig Larman đưa **Pure Fabrication** và **Indirection** vào nhóm nâng cao của GRASP (*Applying UML and Patterns*, 1997; 3rd ed., 2004). Trong lịch sử kỹ thuật phần mềm, Indirection là khái niệm lâu đời bắt nguồn từ nguyên lý của David Wheeler (1951) và được hệ thống hóa lại qua các mẫu GoF như *Adapter*, *Mediator*, *Proxy*, *Facade* (1994), trước khi trở thành xương sống của *Hexagonal Architecture (Ports & Adapters)* của Alistair Cockburn (2005).

---

## Kết nối hệ thống

- **Kiến thức nền tảng:** [3.2 GRASP: Information Expert](grasp-information-expert.md), [3.5 GRASP: Low Coupling & High Cohesion](grasp-coupling-cohesion.md).
- **Liên quan trực tiếp:** [2.5 Dependency Inversion Principle](../02-solid/solid-dip.md), [4.3 Anemic vs Rich Domain Model](../04-code-smells-refactoring/smell-anemic-domain.md).
- **Học tiếp theo lộ trình:** [3.7 GRASP: Protected Variations](grasp-protected-variations.md).

---

## Tham khảo

- Craig Larman — *Applying UML and Patterns* (3rd ed., 2004), Sections 25.2 (*Pure Fabrication*) & 25.3 (*Indirection*).
- Alistair Cockburn — *Hexagonal Architecture (Ports and Adapters)* (2005).
