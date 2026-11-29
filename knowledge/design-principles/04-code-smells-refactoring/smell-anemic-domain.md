---
title: "Anemic Domain Model vs Rich Domain Model"
slug: "smell-anemic-domain"
summary: "Anemic Domain Model là anti-pattern biến các đối tượng nghiệp vụ thành túi chứa dữ liệu chỉ có getter/setter còn toàn bộ logic bị đẩy sang Service; Rich Domain Model đặt hành vi bảo vệ bất biến (invariants) ngay bên trong Entity."
difficulty: "advanced"
depth: "lesson"
read_time: "18 phút đọc"
tags: ['ddd', 'anemic-domain-model', 'rich-domain-model', 'oop', 'design-principles']
domain: "Object-Oriented Design Principles"
module: "Module 04: Code Smells & Refactoring"
prerequisites: ['oodp-essence', 'grasp-information-expert']
related: ['smell-god-object', 'smell-feature-envy-shotgun', 'refactoring-clean-oop']
learning_outcomes:
  - Phân biệt được Anemic Domain Model và Rich Domain Model dựa trên vị trí đặt hành vi và cách bảo vệ invariants
  - Thiết kế được một Rich Entity có khả năng tự kiểm tra trạng thái hợp lệ và nạp lại từ cơ sở dữ liệu qua reconstitute
  - Áp dụng được sự kết hợp giữa Rich Entity và Domain Service cho nghiệp vụ liên quan nhiều đối tượng
  - Biết khi nào mô hình Anemic hoặc DTO đơn giản là lựa chọn hợp lý cho bài toán CRUD hoặc báo cáo
knowledge_gap: >
  Thiết kế hệ thống nghiệp vụ phức tạp theo kiểu Anemic Domain Model khiến các quy tắc bất biến (invariants) không được bảo vệ tập trung; bất kỳ đoạn code nào cũng có thể gán trực tiếp dữ liệu sai lệch lên đối tượng và gây lỗi logic khó lần vết.
---

# Anemic Domain Model vs Rich Domain Model

## Vấn đề cần giải quyết

Trong nhiều dự án dùng OOP kết hợp với ORM (Hibernate, TypeORM, Prisma, Room...), các class mô hình miền (như `BankAccount`, `Contract`, `Reservation`) thường chỉ gồm các trường dữ liệu `public` hoặc cặp `getter/setter` rỗng, còn toàn bộ quy tắc kiểm tra số dư, khóa tài khoản, chuyển trạng thái lại nằm hết trong các lớp `...Service`.

Thoạt nhìn kiến trúc này có vẻ gọn gàng theo tầng, nhưng khi miền nghiệp vụ phức tạp lên:

- **Không ai bảo vệ tính hợp lệ (Invariants):** Bất kỳ chỗ nào trong code cũng có thể gán thẳng `account.balance = -500_000` hoặc đổi trạng thái từ `CLOSED` về `ACTIVE` mà đối tượng không hề hay biết.
- **Lập trình thủ tục đội lốt OOP:** Dữ liệu và hành vi bị tách rời hoàn toàn; Service biến thành tập hợp các hàm thủ tục thao tác lên struct thụ động.

---

## Sau khi học xong

- Phân biệt được Anemic Domain Model và Rich Domain Model dựa trên vị trí đặt hành vi và cách bảo vệ invariants
- Thiết kế được một Rich Entity có khả năng tự kiểm tra trạng thái hợp lệ và nạp lại từ cơ sở dữ liệu qua reconstitute
- Áp dụng được sự kết hợp giữa Rich Entity và Domain Service cho nghiệp vụ liên quan nhiều đối tượng
- Biết khi nào mô hình Anemic hoặc DTO đơn giản là lựa chọn hợp lý cho bài toán CRUD hoặc báo cáo

---

## Anemic Domain Model & Rich Domain Model là gì?

**Anemic Domain Model** là mô hình thiết kế trong đó các đối tượng domain chỉ chứa dữ liệu thuần túy (getter/setter) và hoàn toàn thiếu hành vi nghiệp vụ; ngược lại, **Rich Domain Model** gom cả dữ liệu riêng tư (`private`) lẫn các phương thức nghiệp vụ vào cùng một đối tượng để nó tự bảo vệ tính toàn vẹn của chính mình.

Hãy hình dung sự khác biệt này như **túi hồ sơ mở nắp so với két sắt có khóa quy trình**: với mô hình Anemic (túi mở), ai cầm tới đều có thể tự ý rút tiền hoặc sửa số dư trên giấy; còn với mô hình Rich (két sắt), bên ngoài chỉ có thể yêu cầu thao tác hợp lệ (`withdraw`, `lock`), và chính chiếc két tự kiểm tra mật khẩu lẫn hạn mức trước khi cho phép thay đổi bên trong.

> [!NOTE]
> Trong bài viết nổi tiếng năm 2003, Martin Fowler gọi Anemic Domain Model là phản mẫu *"đi ngược lại ý tưởng cơ bản nhất của thiết kế hướng đối tượng: kết hợp dữ liệu và xử lý lại với nhau"*.

---

## Cách hoạt động

### 1. Từ Anemic sang Rich Domain Model

```mermaid
graph TD
    subgraph AnemicAntiPattern["Anemic Model (Thủ tục đội lốt OOP)"]
        Service1["BankAccountService<br/>(Ôm toàn bộ validation & thay đổi trạng thái)"]
        Entity1["BankAccount (Struct thụ động)<br/>public balance, public locked<br/>(Không có hành vi tự bảo vệ)"]
        Service1 -- "Sửa trực tiếp state" --> Entity1
    end

    subgraph RichDomainModel["Rich Domain Model (Đóng gói & Bảo vệ Invariants)"]
        Service2["BankAccountApplicationService<br/>(Chỉ điều phối Use Case)"]
        Entity2["BankAccount (Rich Entity)<br/>- balance (private)<br/>+ static open()<br/>+ withdraw()<br/>+ lock(reason)"]
        Repo2["BankAccountRepository<br/>(Nạp & lưu trạng thái)"]

        Service2 -- "1. load / save" --> Repo2
        Service2 -- "2. Tell: withdraw()" --> Entity2
    end
```

#### Ví dụ: bảo vệ số dư và trạng thái khóa của `BankAccount`

**Bài toán:** Tài khoản ngân hàng cần đảm bảo các quy tắc bất biến (invariants): số dư không bao giờ được âm khi mở mới hay rút tiền, tài khoản đang bị khóa (`lockReason !== null`) không được phép rút tiền, và không thể sửa trực tiếp số dư từ bên ngoài.

**Luồng chạy:**

1. Khi tạo tài khoản mới qua `BankAccount.open()`, Entity tự kiểm tra tiền gửi ban đầu không âm trước khi cấp instance hợp lệ.
2. Khi rút tiền, `ApplicationService` nạp đối tượng từ Repository và gọi `account.withdraw(amount)` — chính `BankAccount` tự kiểm tra trạng thái khóa và số dư trước khi trừ tiền.
3. Khi cần dựng lại đối tượng từ dữ liệu đã lưu trong DB mà không kích hoạt lại quy tắc mở tài khoản mới, Repository gọi hàm tĩnh `BankAccount.reconstitute(...)`.

```mermaid
sequenceDiagram
    participant App as BankAccountAppService
    participant Repo as BankAccountRepository
    participant Acc as BankAccount (Rich Entity)
    App->>Repo: (1) findById(accountId)
    Repo->>Acc: (3) BankAccount.reconstitute(snapshot)
    Repo-->>App: account
    App->>Acc: (2) withdraw(amount)
    Acc->>Acc: Tự kiểm tra lockReason, amount > 0, balance >= amount
    App->>Repo: save(account)
```

**Code Anemic (Dễ bị sửa sai trạng thái):**

```typescript
// SAI (Anemic): Ai cũng có thể gán thẳng account.balance = -100 từ bên ngoài
class AnemicBankAccount {
  constructor(
    public readonly id: string,
    public balance: number,
    public isLocked: boolean = false
  ) {}
}

class AnemicBankAccountService {
  withdraw(account: AnemicBankAccount, amount: number): void {
    if (account.isLocked) throw new Error('Tài khoản đang bị khóa');
    if (amount <= 0) throw new Error('Số tiền rút phải dương');
    if (account.balance < amount) throw new Error('Số dư không đủ');
    account.balance -= amount; // Bỏ qua Service là mất hết kiểm soát
  }
}
```

**Code Rich Domain Model (Tự bảo vệ + hỗ trợ nạp từ DB):**

```typescript
// BankAccount.ts — Rich Entity với private state & factory methods
interface BankAccountSnapshot {
  id: string;
  balance: number;
  lockReason: string | null;
}

class BankAccount {
  private constructor(
    public readonly id: string,
    private balance: number,
    private lockReason: string | null = null
  ) {}

  // (1) Factory tạo tài khoản mới: bắt buộc thỏa quy tắc nghiệp vụ khởi tạo
  static open(id: string, initialDeposit: number): BankAccount {
    if (initialDeposit < 0) throw new Error('Số dư khởi tạo không được âm');
    return new BankAccount(id, initialDeposit, null);
  }

  // (3) Factory dựng lại Entity từ dữ liệu DB (bỏ qua luật tạo mới nhưng giữ constructor private)
  static reconstitute(snapshot: BankAccountSnapshot): BankAccount {
    return new BankAccount(snapshot.id, snapshot.balance, snapshot.lockReason);
  }

  // (2) Hành vi nghiệp vụ tự bảo vệ Invariants
  withdraw(amount: number): void {
    if (this.lockReason !== null) throw new Error(`Tài khoản đang khóa: ${this.lockReason}`);
    if (amount <= 0) throw new Error('Số tiền rút phải lớn hơn 0');
    if (this.balance < amount) throw new Error('Số dư không đủ');
    this.balance -= amount;
  }

  deposit(amount: number): void {
    if (this.lockReason !== null) throw new Error(`Tài khoản đang khóa: ${this.lockReason}`);
    if (amount <= 0) throw new Error('Số tiền nạp phải lớn hơn 0');
    this.balance += amount;
  }

  lock(reason: string): void {
    if (!reason.trim()) throw new Error('Cần ghi rõ lý do khóa tài khoản');
    this.lockReason = reason;
  }

  toSnapshot(): BankAccountSnapshot {
    return { id: this.id, balance: this.balance, lockReason: this.lockReason };
  }
}
```

**Kết quả:** Không một đoạn code nào ngoài `BankAccount` có thể làm `balance < 0` hay bỏ qua kiểm tra `lockReason`; đồng thời Repository vẫn dựng lại được Entity từ database sạch sẽ qua `reconstitute()` và lưu ra qua `toSnapshot()`.

---

### 2. Nghiệp vụ liên quan nhiều Entity đặt ở đâu?

Một câu hỏi thực tế rất hay gặp: khi chuyển tiền từ tài khoản `A` sang tài khoản `B`, logic `transfer` nên nằm ở `BankAccount` hay ở Service?

- Mỗi `BankAccount` chỉ chịu trách nhiệm cho phần bất biến của riêng nó (`withdraw` ở tài khoản nguồn, `deposit` ở tài khoản đích).
- Một **Domain Service** nhỏ gọn (`MoneyTransferService`) điều phối sự tương tác giữa hai đối tượng cùng cấp mà không biến các Entity thành thụ động:

```typescript
// MoneyTransferService.ts — Điều phối nghiệp vụ liên Entity
class MoneyTransferService {
  transfer(source: BankAccount, target: BankAccount, amount: number): void {
    if (source.id === target.id) throw new Error('Không thể chuyển cho chính cùng một tài khoản');
    source.withdraw(amount); // Quy tắc rút tiền vẫn do Entity nguồn tự kiểm soát
    target.deposit(amount);  // Quy tắc nạp tiền vẫn do Entity đích tự kiểm soát
  }
}
```

---

## Ví dụ thực tế

1. **Hệ thống đặt phòng khách sạn (Rich Domain Model):** `HotelReservation` giữ `private status: 'HOLD' | 'CONFIRMED' | 'CHECKED_IN' | 'CANCELLED'` và tự chặn thao tác `cancel()` khi khách đã nhận phòng hoặc quá hạn hủy miễn phí — không cho phép bất kỳ endpoint nào gán thẳng `reservation.status = 'CANCELLED'`.
2. **API báo cáo doanh thu cuối ngày (Anemic DTO / Read Model):** Truy vấn SQL tổng hợp dữ liệu từ nhiều bảng và trả thẳng về `DailyRevenueDto { date, totalAmount, bookingCount }`. Vì chỉ để hiển thị và không có biến đổi trạng thái, việc dùng DTO thuần giúp đơn giản và hiệu năng cao hơn Rich Entity.

---

## So sánh với các cách tiếp cận khác

| Tiêu chí | Anemic Domain Model | Rich Domain Model |
|:---|:---|:---|
| **Vị trí logic nghiệp vụ** | Rải rác trong các lớp `*Service` | Đóng gói ngay trong Domain Entity / Value Object |
| **Bảo vệ Invariants** | Yếu — mọi nơi có thể sửa field trực tiếp | Chặt chẽ — chỉ đổi trạng thái qua method hợp lệ |
| **Khả năng Unit Test** | Cần khởi tạo Service và mock Repository | Test trực tiếp `BankAccount.open(...)` bằng pure JS/TS |
| **Chi phí mapping ORM** | Rất thấp (Entity gần trùng bảng DB) | Cần mapper giữa ORM record và Rich Entity |

---

## Khi nào nên và không nên dùng

> [!TIP]
> **Anemic Model không phải lúc nào cũng là sai lầm.** Giá trị của Rich Domain Model chỉ bộc lộ rõ khi hệ thống có quy tắc nghiệp vụ phức tạp và trạng thái chuyển đổi chặt chẽ.

- **Nên dùng Rich Domain Model** cho các lõi nghiệp vụ có nhiều bất biến và vòng đời phức tạp: ngân hàng/ví điện tử, đặt vé/giữ chỗ, quản lý hợp đồng, quy trình phê duyệt nhiều bước.
- **Nên dùng Anemic Model / DTO đơn giản** cho các màn hình CRUD thuần túy (thêm/sửa danh mục), API thống kê/báo cáo chỉ đọc (Read Model trong CQRS), nơi không có quy tắc bảo vệ trạng thái phức tạp.

---

## Sai lầm thường gặp

### 1. Biến Rich Entity thành God Object bằng cách nhét Repository vào trong

Thấy Rich Model cho phép chứa hành vi, nhiều người đưa luôn `await db.save(this)` hoặc gọi API bên ngoài vào trong `BankAccount.withdraw()`. Điều này làm Entity mất tính thuần túy và vi phạm [Pure Fabrication](../03-grasp/grasp-pure-fabrication-indirection.md). Entity chỉ giữ **trạng thái và quy tắc miền thuần túy**, không biết tới I/O.

### 2. Dùng chung một class làm cả ORM Entity, API DTO và Domain Entity

Khi một class vừa gắn decorator bảng DB (`@Column`), vừa gắn validation JSON của HTTP request, vừa cố chứa logic nghiệp vụ, bất kỳ thay đổi nào ở schema DB hay API response đều làm xáo trộn tầng Domain. Giải pháp sạch là tách DTO/ORM Model và ánh xạ qua `reconstitute()` / `toSnapshot()`.

---

## Trade-offs

- **Rich Domain Model tăng chi phí ánh xạ (Mapping):** Khi ORM không map thẳng vào thuộc tính `private` hoặc constructor `private`, đội ngũ phải viết thêm bước chuyển đổi giữa bản ghi DB và Rich Entity.
- **Đường cong học tập cao hơn:** Yêu cầu lập trình viên phân biệt rõ đâu là Domain Entity, Value Object, Domain Service và Application Service.

---

## Lịch sử phát triển

Thuật ngữ **Anemic Domain Model** được **Martin Fowler** đặt tên trong bài viết cùng tên (martinfowler.com, **2003**), song hành với sự ra đời của cuốn *Domain-Driven Design* của **Eric Evans** (**2003**). Evans và Fowler đều nhấn mạnh rằng các đối tượng trong miền nghiệp vụ phức tạp cần kết hợp dữ liệu với hành vi (*Rich Domain Model*) thay vì đẩy toàn bộ logic ra các lớp *Transaction Script* ở tầng Service.

---

## Kết nối hệ thống

- **Kiến thức nền tảng:** [1.1 Bản chất OOP & Chi phí thay đổi](../01-foundations/oodp-essence.md), [3.2 GRASP: Information Expert](../03-grasp/grasp-information-expert.md).
- **Liên quan trực tiếp:** [3.6 GRASP: Pure Fabrication & Indirection](../03-grasp/grasp-pure-fabrication-indirection.md), [4.1 The God Object](smell-god-object.md), [4.2 Feature Envy & Shotgun Surgery](smell-feature-envy-shotgun.md).
- **Học tiếp theo lộ trình:** [4.4 Refactoring to Clean OOP](refactoring-clean-oop.md).

---

## Tham khảo

- Martin Fowler — *AnemicDomainModel* (2003), martinfowler.com.
- Eric Evans — *Domain-Driven Design: Tackling Complexity in the Heart of Software* (2003), Chapters 5–6.
- Scott Wlaschin — *Domain Modeling Made Functional* (2018).
- Vladimir Khorikov — *Enterprise Craftsmanship: Anemic Domain Model vs Rich Domain Model* & *Unit Testing Principles, Practices, and Patterns* (2020).
