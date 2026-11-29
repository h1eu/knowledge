---
title: "GRASP: Creator"
slug: "grasp-creator"
summary: "Mẫu GRASP Creator hướng dẫn chọn class chịu trách nhiệm khởi tạo đối tượng mới dựa trên 4 điều kiện sở hữu và sử dụng (Contains, Records, Closely uses, Has initializing data), tránh tạo phụ thuộc thừa từ bên ngoài."
difficulty: "intermediate"
depth: "lesson"
read_time: "15 phút đọc"
tags: ['grasp', 'creator', 'design-principles', 'oop', 'factory']
domain: "Object-Oriented Design Principles"
module: "Module 03: GRASP Principles"
prerequisites: ['grasp-overview', 'grasp-information-expert']
related: ['grasp-coupling-cohesion', 'grasp-pure-fabrication-indirection']
learning_outcomes:
  - Giải thích được mục đích của mẫu GRASP Creator trong việc kiểm soát phụ thuộc khởi tạo
  - Phân biệt được 4 điều kiện để class B là Creator hợp lệ của class A
  - Áp dụng được Creator để đóng gói việc khởi tạo đối tượng con bên trong lớp chứa
  - Biết khi nào cần chuyển từ Creator sang Factory hoặc Builder
knowledge_gap: >
  Không nắm Creator khiến việc gọi `new` bị rải rác ở tầng UI hoặc Controller, làm các tầng trên phải phụ thuộc trực tiếp vào chi tiết cấu tạo của mọi lớp con và phá vỡ tính đóng gói vòng đời đối tượng.
---

# GRASP: Creator

## Vấn đề cần giải quyết

Trong một hệ thống hướng đối tượng, đối tượng liên tục tạo ra đối tượng khác thông qua toán tử `new`. Câu hỏi thực tế là: **đoạn `new TrackEntry(...)` hay `new InvoiceLine(...)` nên đặt ở class nào?**

Nếu đặt lệnh khởi tạo tùy tiện ở tầng giao diện (UI) hoặc `Controller` bên ngoài, mã nguồn sẽ gặp hai vấn đề:

- **Tăng Coupling không cần thiết:** Lớp điều phối bên ngoài vừa phải biết cấu trúc khởi tạo của đối tượng con, vừa phải biết lớp cha chứa nó.
- **Lộ quy tắc hợp lệ (Invariant):** Nếu đối tượng con chỉ có ý nghĩa khi gắn với đối tượng cha (ví dụ không thể tạo trùng vị trí trong một danh sách), việc để bên ngoài tự `new` rất dễ làm dữ liệu rơi vào trạng thái sai.

---

## Sau khi học xong

- Giải thích được mục đích của mẫu GRASP Creator trong việc kiểm soát phụ thuộc khởi tạo
- Phân biệt được 4 điều kiện để class B là Creator hợp lệ của class A
- Áp dụng được Creator để đóng gói việc khởi tạo đối tượng con bên trong lớp chứa
- Biết khi nào cần chuyển từ Creator sang Factory hoặc Builder

---

## Creator là gì?

**Creator** là mẫu GRASP chỉ dẫn giao trách nhiệm khởi tạo instance của class `A` cho class `B` nếu `B` có mối quan hệ tự nhiên về sở hữu, ghi nhận, sử dụng mật thiết hoặc nắm giữ sẵn dữ liệu khởi tạo của `A`.

Hãy hình dung Creator như **quyền quản lý kho nội bộ của một danh sách phát nhạc**: thay vì để người nghe tự đóng gói một thẻ bài hát có sẵn số thứ tự rồi nhét vào danh sách, chính `Playlist` là nơi tiếp nhận ID bài hát và tự tạo ra mục `TrackEntry` với vị trí hợp lệ tiếp theo.

> [!NOTE]
> Nguyên tắc cốt lõi của Creator là giữ sự phụ thuộc khởi tạo nằm trong mối quan hệ **đã tồn tại sẵn** giữa `B` và `A`, nhờ đó không tạo thêm đường coupling mới cho toàn hệ thống.

---

## Cách hoạt động

### 1. Bốn điều kiện Creator của Craig Larman

Trong *Applying UML and Patterns* (3rd ed., 2004), class **B** là ứng viên Creator hợp lệ của class **A** khi thỏa mãn **một hoặc nhiều** điều kiện sau (ưu tiên từ trên xuống):

1. **B chứa hoặc gộp thành phần của A (*B contains or compositely aggregates A*):** `A` là bộ phận cấu thành vòng đời của `B` (ví dụ `Playlist` chứa `TrackEntry`, `Document` chứa `Paragraph`).
2. **B ghi nhận A (*B records A*):** `B` lưu giữ các bản ghi về sự kiện hoặc đối tượng `A` (ví dụ `AuditTrail` ghi nhận `AuditLogEntry`).
3. **B sử dụng mật thiết A (*B closely uses A*):** `B` thường xuyên làm việc trực tiếp với `A` ngay sau khi sinh ra.
4. **B nắm giữ sẵn dữ liệu khởi tạo cho A (*B has the initializing data for A*):** `B` đã có sẵn các tham số cần truyền vào constructor của `A` (đây chính là phiên bản của [Information Expert](grasp-information-expert.md) áp dụng cho việc khởi tạo).

```mermaid
graph TD
    subgraph BadCreation["Vi phạm Creator: Controller bên ngoài tự khởi tạo"]
        C1["PlaylistController"] -- "1. new TrackEntry(songId, title, position)" --> T1["TrackEntry"]
        C1 -- "2. addEntry(entry)" --> P1["Playlist"]
        C1 -. "Phụ thuộc thừa vào cấu tạo TrackEntry" .-> T1
    end

    subgraph GoodCreation["Đúng chuẩn Creator: Lớp chứa tự khởi tạo"]
        C2["PlaylistController"] -- "1. addTrack(songId, title)" --> P2["Playlist (Creator)"]
        P2 -- "2. Tự tính position & new TrackEntry(...)" --> T2["TrackEntry"]
    end
```

#### Ví dụ: thêm bài hát vào danh sách phát (Playlist & TrackEntry)

**Bài toán:** Khi người dùng thêm một bài hát vào `Playlist`, mỗi mục `TrackEntry` cần lưu thứ tự phát (`position`) nối tiếp nhau và không được phép trùng số thứ tự. Nếu để `PlaylistController` bên ngoài tự tạo `TrackEntry`, Controller phải biết cả cách đếm `position` hiện tại của `Playlist`.

**Luồng chạy:**

1. `PlaylistController` nhận yêu cầu từ người dùng và chỉ truyền dữ liệu đầu vào (`songId`, `title`) vào `Playlist.addTrack()`.
2. `Playlist` kiểm tra kích thước danh sách hiện tại để tính `nextPosition` (dữ liệu nội tại mà chỉ `Playlist` sở hữu).
3. `Playlist` tự gọi `new TrackEntry(...)` và lưu vào danh sách `entries` của chính mình.

```mermaid
sequenceDiagram
    participant Ctrl as PlaylistController
    participant List as Playlist
    participant Entry as TrackEntry
    Ctrl->>List: (1) addTrack(songId, title)
    List->>List: (2) Tính nextPosition = entries.length + 1
    List->>Entry: (3) new TrackEntry(songId, title, nextPosition)
    List-->>Ctrl: Trả về TrackEntry vừa thêm
```

**Code:**

```typescript
// TrackEntry.ts
class TrackEntry {
  constructor(
    public readonly songId: string,
    public readonly title: string,
    public readonly position: number
  ) {}
}

// Playlist.ts
class Playlist {
  private readonly entries: TrackEntry[] = [];

  constructor(public readonly name: string) {}

  // Playlist thỏa điều kiện 1 (contains), 3 (closely uses) và tự giữ position (điều kiện 4)
  addTrack(songId: string, title: string): TrackEntry {
    const nextPosition = this.entries.length + 1;                   // (2) Tính dữ liệu khởi tạo nội bộ
    const entry = new TrackEntry(songId, title, nextPosition);      // (3) Creator tự khởi tạo TrackEntry
    this.entries.push(entry);
    return entry;
  }

  getTracks(): readonly TrackEntry[] {
    return this.entries;
  }
}

// PlaylistController.ts
class PlaylistController {
  constructor(private readonly playlist: Playlist) {}

  handleAddSong(songId: string, title: string): TrackEntry {
    return this.playlist.addTrack(songId, title); // (1) Controller không biết tới new TrackEntry
  }
}
```

**Kết quả:** Gọi `controller.handleAddSong('s-01', 'Nắng Ấm')` rồi `controller.handleAddSong('s-02', 'Đêm Đông')` sẽ tạo ra hai `TrackEntry` có `position` lần lượt là `1` và `2`. Lớp `PlaylistController` hoàn toàn không phụ thuộc vào chữ ký constructor của `TrackEntry`.

---

### 2. Khi nào Creator không đủ và phải chuyển sang Factory?

Creator là lựa chọn mặc định khi việc khởi tạo đơn giản. Tuy nhiên, nếu `B` thỏa điều kiện **Contains/Uses** `A` nhưng **không nắm giữ dữ liệu khởi tạo** (dữ liệu phải tra cứu từ dịch vụ ngoài, cấu hình hệ thống, hoặc quy tắc phức tạp), việc nhét logic khởi tạo vào `B` sẽ làm `B` bị phụ thuộc vào hạ tầng và vi phạm [High Cohesion](grasp-coupling-cohesion.md).

Khi đó, ta tách trách nhiệm khởi tạo sang một **Factory** hoặc **Builder** ([Pure Fabrication](grasp-pure-fabrication-indirection.md)):

- Việc khởi tạo cần gọi service ngoài (ví dụ lấy tỷ giá, tính giá vé động theo hạng ghế và khuyến mãi).
- Có nhiều lớp con/biến thể cài đặt (`class A1`, `class A2` cùng implement một interface) cần chọn động theo runtime.
- Cần tái sử dụng object từ pool/cache hoặc quản lý phụ thuộc qua DI Container.

---

## Ví dụ thực tế

1. **Tài liệu văn bản (`Document` tạo `DocumentSection`):** `Document` chứa các `DocumentSection`, quản lý thứ tự chương mục và đánh số trang, nên `Document.appendSection(heading)` tự khởi tạo `DocumentSection`.
2. **Xuất vé tàu/xe có giá vé động (`TicketFactory` thay cho `Booking`):** Khi tạo `TransitTicket`, cần tra cứu biểu giá từ `FareCalculator` và áp mã giảm giá từ `DiscountPolicy`. `Booking` không sở hữu sẵn bảng giá toàn tuyến, nên ta giao cho `TicketFactory` khởi tạo.

```typescript
// TicketFactory.ts — Chuyển sang Factory khi cần dữ liệu từ service ngoài
interface FareCalculator {
  computeFare(routeCode: string, seatClass: string): number;
}

class TransitTicket {
  constructor(
    public readonly routeCode: string,
    public readonly seatClass: string,
    public readonly finalFare: number
  ) {}
}

class TicketFactory {
  constructor(private readonly fareCalculator: FareCalculator) {}

  issueTicket(routeCode: string, seatClass: string): TransitTicket {
    const fare = this.fareCalculator.computeFare(routeCode, seatClass); // Lấy dữ liệu từ service ngoài
    return new TransitTicket(routeCode, seatClass, fare);
  }
}
```

---

## Khi nào nên và không nên dùng

- **Nên dùng Creator** cho quan hệ **Whole–Part / Aggregate** trong domain (như `Playlist` – `TrackEntry`, `Board` – `Square`), nơi vòng đời lớp con gắn chặt với lớp cha và phép `new` chỉ cần tham số đơn giản.
- **Không nên dùng Creator** khi:
  - Class cha phải inject thêm nhiều service hạ tầng chỉ để dựng class con.
  - Class cần tạo là một **implementation đa hình** (ví dụ `PaymentGateway` có `StripeGateway`, `VnpayGateway`) — để một class nghiệp vụ tự `new` concrete class sẽ vi phạm [Protected Variations](grasp-protected-variations.md) và [DIP](../02-solid/solid-dip.md).

---

## Sai lầm thường gặp

### 1. Truyền dữ liệu từ ngoài vào rồi tưởng nhầm thỏa điều kiện 4

Nếu `ClassB.createA(x, y, z)` chỉ nhận cả `x, y, z` từ tham số bên ngoài mà bản thân `ClassB` không chứa, không ghi nhận và không dùng `A`, thì `ClassB` **không thực sự thỏa điều kiện 4** ("Has initializing data"). Gán cho `ClassB` chỉ làm nó biến thành wrapper vô nghĩa.

### 2. Dùng `new` concrete class phá vỡ khả năng test và mở rộng

```typescript
// SAI: NotificationManager tự new SmtpEmailSender bên trong (vi phạm DIP & Creator cho đa hình)
class NotificationManager {
  notify(userEmail: string, message: string): void {
    const sender = new SmtpEmailSender('smtp.example.com', 587); // Khóa cứng implementation!
    sender.send(userEmail, message);
  }
}
```

**Hậu quả:** Không thể thay bằng `MockSender` khi chạy Unit Test, cũng không thể đổi sang nhà cung cấp khác mà không sửa `NotificationManager`. **Cách sửa:** Inject interface `EmailSender` qua constructor (Dependency Injection) hoặc dùng Factory nhận cấu hình từ bên ngoài.

---

## Trade-offs

- **Ưu điểm:** Không làm phát sinh phụ thuộc mới từ lớp gọi bên ngoài vào các lớp con chi tiết; giữ được ranh giới đóng gói của Aggregate.
- **Đánh đổi:** Khi logic khởi tạo phình to (nhiều điều kiện rẽ nhánh, nhiều dependency ngoài), giữ Creator tại lớp cha sẽ làm lớp cha nặng nề và giảm tính tái sử dụng — lúc đó chi phí tách thêm một `Factory` là hoàn toàn xứng đáng.

---

## Lịch sử phát triển

Creator được Craig Larman định nghĩa trong *Applying UML and Patterns* (1997; 3rd ed., 2004). Trong kiến trúc hướng miền hiện đại (Domain-Driven Design của Eric Evans, 2003), mẫu GRASP Creator chính là nguyên lý đứng sau quy tắc **Aggregate Root quản lý việc tạo và bảo toàn tính nhất quán cho các Entity/Value Object con bên trong nó**, còn khi việc tạo phức tạp vượt quá phạm vi một Aggregate thì tách ra thành **Domain Factory**.

---

## Kết nối hệ thống

- **Kiến thức nền tảng:** [3.1 GRASP: Hệ thống Gán Trách nhiệm](grasp-overview.md), [3.2 GRASP: Information Expert](grasp-information-expert.md).
- **Liên quan trực tiếp:** [2.5 Dependency Inversion Principle](../02-solid/solid-dip.md), [3.5 Low Coupling & High Cohesion](grasp-coupling-cohesion.md).
- **Học tiếp theo lộ trình:** [3.4 GRASP: Controller](grasp-controller.md), [3.6 GRASP: Pure Fabrication & Indirection](grasp-pure-fabrication-indirection.md).

---

## Tham khảo

- Craig Larman — *Applying UML and Patterns* (3rd ed., 2004), Section 17.10: *Creator*.
- Eric Evans — *Domain-Driven Design: Tackling Complexity in the Heart of Software* (2003), Chapter 6: *Aggregates & Factories*.
