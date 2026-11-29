---
title: "GRASP: Information Expert"
slug: "grasp-information-expert"
summary: "Information Expert là mẫu GRASP cơ bản nhất, quy định trách nhiệm nên được giao cho class nào đang nắm giữ đủ thông tin cần thiết để thực hiện nó, giúp giữ hành vi đi liền với dữ liệu."
difficulty: "intermediate"
depth: "lesson"
read_time: "15 phút đọc"
tags: ['grasp', 'information-expert', 'design-principles', 'oop']
domain: "Object-Oriented Design Principles"
module: "Module 03: GRASP Principles"
prerequisites: ['grasp-overview']
related: ['solid-srp', 'law-of-demeter', 'smell-anemic-domain', 'smell-feature-envy-shotgun']
learning_outcomes:
  - Giải thích được định nghĩa và câu hỏi dẫn đường của Information Expert
  - Áp dụng được Information Expert để phân rã một phép tính nhiều tầng về đúng các đối tượng sở hữu dữ liệu
  - Phân biệt được cách tiếp cận "Tell, Don't Ask" với cách moi dữ liệu ra xử lý ở Service
  - Nhận diện được giới hạn khi Information Expert xung đột với High Cohesion hoặc Low Coupling
knowledge_gap: >
  Không áp dụng Information Expert khiến nghiệp vụ bị rút ruột khỏi các đối tượng domain để dồn sang Service, làm lộ cấu trúc dữ liệu nội bộ, phát sinh Feature Envy và Anemic Domain Model.
---

# GRASP: Information Expert

## Vấn đề cần giải quyết

Khi cần bổ sung một phép tính hoặc quy tắc nghiệp vụ mới vào hệ thống, lập trình viên rất dễ rơi vào thói quen viết một hàm tiện ích trong lớp `Service` hoặc `Helper`, lấy toàn bộ dữ liệu từ các đối tượng khác qua `getter` rồi tự xử lý bên ngoài.

Cách làm này khiến phần mềm phát sinh ba hệ quả:

- **Vỡ đóng gói (Encapsulation):** Cấu trúc nội bộ của đối tượng bị phơi bày cho nhiều nơi bên ngoài biết.
- **Trùng lặp logic:** Mỗi nơi tự lấy dữ liệu và tính toán lại theo cùng một công thức; khi quy tắc thay đổi, phải đi tìm sửa ở mọi nơi ([Shotgun Surgery](../04-code-smells-refactoring/smell-feature-envy-shotgun.md)).
- **Đối tượng mất khả năng tự bảo vệ:** Dữ liệu nằm một nơi, hành vi kiểm tra tính hợp lệ nằm một nẻo.

---

## Sau khi học xong

- Giải thích được định nghĩa và câu hỏi dẫn đường của Information Expert
- Áp dụng được Information Expert để phân rã một phép tính nhiều tầng về đúng các đối tượng sở hữu dữ liệu
- Phân biệt được cách tiếp cận "Tell, Don't Ask" với cách moi dữ liệu ra xử lý ở Service
- Nhận diện được giới hạn khi Information Expert xung đột với High Cohesion hoặc Low Coupling

---

## Information Expert là gì?

**Information Expert** là mẫu chỉ dẫn gán trách nhiệm cho class đang nắm giữ đầy đủ thông tin (hoặc có thể lấy trực tiếp từ các đối tượng cộng tác) để thực hiện trách nhiệm đó.

Hãy hình dung Information Expert như nguyên tắc **"ai giữ sổ sách thì người đó ký xác nhận"**: thay vì bắt kế toán trưởng đi mượn từng tờ hóa đơn của các bộ phận về tự cộng lại, mỗi bộ phận tự tổng hợp số liệu trên sổ của mình rồi báo cáo lên.

> [!NOTE]
> Trong *Applying UML and Patterns* (3rd ed., 2004), Craig Larman phát biểu: *"Assign a responsibility to the class that has the information needed to fulfill it."* — Đây là nguyên tắc mặc định đầu tiên cần kiểm tra trước mọi mẫu GRASP khác.

---

## Cách hoạt động

### 1. Phân rã trách nhiệm theo nơi nắm giữ dữ liệu

Trong thực tế, hiếm khi một class duy nhất nắm giữ toàn bộ dữ liệu cho một nghiệp vụ lớn. Information Expert không bắt buộc một class phải ôm hết thông tin, mà hoạt động theo dây chuyền **Information Expert cục bộ**:

1. Xác định rõ trách nhiệm cần thực hiện và những dữ liệu nào là bắt buộc.
2. Tìm class sở hữu dữ liệu cốt lõi ở mức tổng thể để gán trách nhiệm chính.
3. Nếu một phần dữ liệu thuộc về đối tượng con bên trong, ủy thác phần tính toán con đó cho chính đối tượng con (vì nó là Expert của phần dữ liệu ấy).

#### Ví dụ: tính tổng giờ làm trong bảng chấm công

**Bài toán:** Một hệ thống tính lương cần tính tổng số giờ công hợp lệ trong tháng từ một bảng chấm công (`Timesheet`). Mỗi bảng chấm công chứa danh sách các ca làm việc (`WorkShift`), và mỗi ca lưu giờ bắt đầu, giờ kết thúc cùng số phút nghỉ trưa.

**Luồng chạy:**

1. `PayrollCalculator` yêu cầu `Timesheet` tính tổng giờ làm (`totalWorkedHours()`), không tự đọc danh sách ca bên trong.
2. `Timesheet` (Expert ở cấp bảng chấm công) duyệt qua các `WorkShift` mà nó nắm giữ và yêu cầu từng ca tính thời lượng thực tế (`durationHours()`).
3. Mỗi `WorkShift` (Expert ở cấp ca làm việc) dùng `startHour`, `endHour`, `breakMinutes` của riêng mình để tính và trả về số giờ hợp lệ.

```mermaid
sequenceDiagram
    participant Payroll as PayrollCalculator
    participant Sheet as Timesheet
    participant Shift as WorkShift
    Payroll->>Sheet: (1) totalWorkedHours()
    loop Với từng ca làm việc
        Sheet->>Shift: (2) durationHours()
        Shift-->>Sheet: (3) Tính từ start, end, breakMinutes
    end
    Sheet-->>Payroll: Tổng số giờ công
```

**Code:**

```typescript
// WorkShift.ts
class WorkShift {
  constructor(
    private readonly startHour: number,
    private readonly endHour: number,
    private readonly breakMinutes: number
  ) {}

  // (3) WorkShift là Information Expert cho thời lượng của một ca
  durationHours(): number {
    const grossHours = this.endHour - this.startHour;
    return Math.max(0, grossHours - this.breakMinutes / 60);
  }
}

// Timesheet.ts
class Timesheet {
  constructor(private readonly shifts: WorkShift[]) {}

  // (2) Timesheet là Information Expert cho tổng giờ trong tháng
  totalWorkedHours(): number {
    return this.shifts.reduce((sum, shift) => sum + shift.durationHours(), 0);
  }
}

// PayrollCalculator.ts
class PayrollCalculator {
  calculateMonthlyWage(timesheet: Timesheet, hourlyRate: number): number {
    return timesheet.totalWorkedHours() * hourlyRate; // (1) Chỉ gọi đúng Expert
  }
}
```

**Kết quả:** Với hai ca `[8 → 17, nghỉ 60 phút]` (8h) và `[9 → 13, nghỉ 0 phút]` (4h), `timesheet.totalWorkedHours()` trả về `12`. Nếu sau này `WorkShift` hỗ trợ làm qua đêm hoặc hệ số ca đêm, chỉ cần sửa bên trong `WorkShift.durationHours()`.

---

### 2. Thực thi nguyên lý "Tell, Don't Ask"

Information Expert là nền tảng trực tiếp của nguyên lý **Tell, Don't Ask** (và gắn chặt với [Law of Demeter](../01-foundations/law-of-demeter.md)):

- **Ask (hỏi dữ liệu ra ngoài):** Gọi `getStartHour()`, `getEndHour()`, `getBreakMinutes()` rồi tự viết công thức trừ ngoài class.
- **Tell (ra lệnh cho Expert):** Yêu cầu đối tượng tự thực hiện `durationHours()` bằng dữ liệu nó đang giữ.

```mermaid
graph LR
    subgraph BadAsk["Vi phạm: Ask (moi dữ liệu ra ngoài)"]
        P1["PayrollCalculator"] -- "1. getShifts()" --> T1["Timesheet"]
        P1 -- "2. getStartHour(), getBreakMinutes()" --> S1["WorkShift"]
        P1 -- "3. Tự tính công thức" --> P1
    end

    subgraph GoodTell["Đúng chuẩn Information Expert: Tell"]
        P2["PayrollCalculator"] -- "1. totalWorkedHours()" --> T2["Timesheet"]
        T2 -- "2. durationHours()" --> S2["WorkShift"]
    end
```

---

## Ví dụ thực tế

1. **Tính phí phạt trả sách trễ hạn (Thư viện):** `LoanRecord` giữ `dueDate` và `returnedDate`, nên `LoanRecord` là Expert cho `overdueDays()`. Tuy nhiên, nếu biểu phí phụ thuộc vào hạng thẻ độc giả hoặc chính sách khuyến mãi toàn hệ thống, `LoanRecord` chỉ cung cấp số ngày trễ và phối hợp với `LateFeePolicy` để tránh phải phụ thuộc trực tiếp vào bảng cấu hình chung.
2. **Kiểm tra hạn mức thẻ tín dụng:** `CreditAccount` nắm giữ `creditLimit` và `currentBalance`, nên phương thức `canAuthorize(amount)` thuộc về `CreditAccount` chứ không phải `PaymentGatewayService`.

```typescript
// LoanRecord.ts — Ví dụ tính số ngày trễ hạn
class LoanRecord {
  constructor(
    private readonly dueDate: Date,
    private readonly returnedAt: Date
  ) {}

  overdueDays(): number {
    const msPerDay = 1000 * 60 * 60 * 24;
    const diff = this.returnedAt.getTime() - this.dueDate.getTime();
    return diff > 0 ? Math.ceil(diff / msPerDay) : 0;
  }
}
```

---

## Khi nào nên và không nên dùng

- **Nên dùng** làm quy tắc mặc định cho mọi nghiệp vụ thuộc về miền bài toán (domain logic): tính toán từ thuộc tính nội tại, kiểm tra trạng thái hợp lệ (invariants), chuyển đổi trạng thái đối tượng.
- **Không nên dùng** khi việc giao trách nhiệm cho class giữ dữ liệu buộc class đó phải phụ thuộc vào **hạ tầng kỹ thuật** (database, HTTP client, email server, file system) hoặc kéo theo **nhiều module không liên quan**. Khi đó hãy ưu tiên [Low Coupling & High Cohesion](grasp-coupling-cohesion.md) và chuyển trách nhiệm sang [Pure Fabrication](grasp-pure-fabrication-indirection.md).

---

## Sai lầm thường gặp

### 1. Rút ruột Entity thành túi chứa dữ liệu (Anemic Service Trap)

Lỗi phổ biến nhất là viết `WorkShift` chỉ toàn `public` field hoặc getter, rồi tính toán ngay trong `PayrollCalculator`:

```typescript
// SAI: PayrollCalculator biết quá sâu vào cấu trúc nội bộ của WorkShift (Feature Envy)
class PayrollCalculator {
  calculateMonthlyWage(shifts: Array<{ startHour: number; endHour: number; breakMinutes: number }>, rate: number): number {
    let total = 0;
    for (const s of shifts) {
      total += (s.endHour - s.startHour) - s.breakMinutes / 60; // Lộ công thức tính ca ra ngoài
    }
    return total * rate;
  }
}
```

**Hậu quả:** Nếu một báo cáo khác (ví dụ báo cáo chuyên cần của HR) cũng cần tính giờ công, logic trừ giờ nghỉ bị copy sang file khác và sớm lệch nhau. **Cách sửa:** Đẩy `durationHours()` về `WorkShift` và `totalWorkedHours()` về `Timesheet` như ví dụ ở phần Cách hoạt động.

### 2. Áp dụng Information Expert mù quáng cho tác vụ hạ tầng

`LoanRecord` biết đầy đủ tên độc giả, email và ngày quá hạn — nhưng **không nên** thêm method `LoanRecord.sendOverdueEmail(smtpClient)`. Gửi email là trách nhiệm hạ tầng; nhét vào `LoanRecord` làm phá vỡ [Single Responsibility Principle](../02-solid/solid-srp.md) và làm Entity phụ thuộc thẳng vào thư viện SMTP.

---

## Trade-offs

- **Ưu điểm:** Tăng tính đóng gói (Encapsulation), giảm phụ thuộc (Low Coupling), tập trung nghiệp vụ vào đúng chỗ (High Cohesion) và dễ viết Unit Test cho domain logic mà không cần mock hạ tầng.
- **Đánh đổi:** Đôi khi dữ liệu cần thiết nằm rải rác ở 3–4 đối tượng không liên quan trực tiếp nhau. Nếu ép một đối tượng phải giữ tham chiếu đến tất cả các đối tượng kia chỉ để "đủ thông tin", ta vô tình làm tăng Coupling toàn cục. Trong trường hợp đó, một Domain Service ([Pure Fabrication](grasp-pure-fabrication-indirection.md)) sẽ sạch hơn.

---

## Lịch sử phát triển

Information Expert được Craig Larman mô tả trong *Applying UML and Patterns* (1997; 3rd ed., 2004) như sự kết tinh của nguyên lý *Encapsulation* trong lập trình hướng đối tượng và phương pháp *Responsibility-Driven Design* (Wirfs-Brock, 1989). Tư tưởng "đặt hành vi cạnh dữ liệu mà nó thao tác" cũng chính là tiền đề để Martin Fowler đặt tên cho mùi code [Feature Envy](../04-code-smells-refactoring/smell-feature-envy-shotgun.md) và cảnh báo phản mẫu [Anemic Domain Model](../04-code-smells-refactoring/smell-anemic-domain.md).

---

## Kết nối hệ thống

- **Kiến thức nền tảng:** [3.1 GRASP: Hệ thống Gán Trách nhiệm](grasp-overview.md).
- **Liên quan trực tiếp:** [1.5 Law of Demeter](../01-foundations/law-of-demeter.md), [2.1 Single Responsibility Principle](../02-solid/solid-srp.md), [4.2 Feature Envy & Shotgun Surgery](../04-code-smells-refactoring/smell-feature-envy-shotgun.md), [4.3 Anemic vs Rich Domain Model](../04-code-smells-refactoring/smell-anemic-domain.md).
- **Học tiếp theo lộ trình:** [3.3 GRASP: Creator](grasp-creator.md), [3.6 GRASP: Pure Fabrication & Indirection](grasp-pure-fabrication-indirection.md).

---

## Tham khảo

- Craig Larman — *Applying UML and Patterns* (3rd ed., 2004), Section 17.11: *Information Expert*.
- Martin Fowler — *AnemicDomainModel* (2003), martinfowler.com.
- Andy Hunt & Dave Thomas — *The Pragmatic Programmer* (Tell, Don't Ask).
