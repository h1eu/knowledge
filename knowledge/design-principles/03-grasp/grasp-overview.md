---
title: "GRASP: Hệ thống Gán Trách nhiệm"
slug: "grasp-overview"
summary: "GRASP (General Responsibility Assignment Software Patterns) là bộ 9 mẫu chỉ dẫn của Craig Larman giúp xác định class nào nên nắm giữ dữ liệu hoặc thực hiện hành động nào khi thiết kế hướng đối tượng."
difficulty: "intermediate"
depth: "lesson"
read_time: "15 phút đọc"
tags: ['grasp', 'design-principles', 'oop', 'responsibilities']
domain: "Object-Oriented Design Principles"
module: "Module 03: GRASP Principles"
prerequisites: ['oodp-essence', 'solid-srp']
related: ['grasp-information-expert', 'grasp-coupling-cohesion', 'solid-ocp']
learning_outcomes:
  - Giải thích được khái niệm Responsibility (Doing và Knowing) trong thiết kế hướng đối tượng
  - Phân biệt được vai trò của GRASP và SOLID trong quy trình thiết kế phần mềm
  - Giải thích được mục tiêu và câu hỏi dẫn đường của 9 mẫu GRASP
  - Áp dụng được cách phân rã Use Case thành trách nhiệm để gán vào đúng class
knowledge_gap: >
  Không nắm hệ thống gán trách nhiệm GRASP khiến lập trình viên thường dồn toàn bộ logic vào các class Controller hoặc Service khổng lồ, biến Domain Object thành túi chứa dữ liệu thụ động và làm tăng mạnh chi phí sửa đổi.
---

# GRASP: Hệ thống Gán Trách nhiệm

## Vấn đề cần giải quyết

Khi bắt đầu thiết kế một tính năng mới từ yêu cầu nghiệp vụ (Use Case), câu hỏi khó nhất không phải là đặt tên interface ra sao hay chọn Design Pattern nào, mà là: **một hành động cụ thể hoặc một mảnh dữ liệu nên đặt vào class nào?**

Nếu không có tiêu chí nhất quán để phân bổ trách nhiệm, nhóm phát triển thường gặp ba vấn đề lặp đi lặp lại:

- **Dồn logic vào một chỗ:** Mọi phép tính, kiểm tra điều kiện và lưu trữ bị nhồi vào một class `Manager` hoặc `Service` duy nhất (tạo ra [God Object](../04-code-smells-refactoring/smell-god-object.md)).
- **Đối tượng rỗng tuếch:** Các entity nghiệp vụ chỉ còn getter/setter mà không có hành vi ([Anemic Domain Model](../04-code-smells-refactoring/smell-anemic-domain.md)).
- **Tranh luận cảm tính khi review:** Không có ngôn ngữ chung để giải thích vì sao phương thức `A` nên nằm ở class `X` thay vì class `Y`.

Các nguyên lý như [SOLID](../02-solid/solid-srp.md) giúp đánh giá cấu trúc module khi mã nguồn đã hình thành, nhưng lại thiếu một bản đồ hướng dẫn cách gán từng trách nhiệm ngay từ lúc đặt bút thiết kế.

---

## Sau khi học xong

- Giải thích được khái niệm Responsibility (Doing và Knowing) trong thiết kế hướng đối tượng
- Phân biệt được vai trò của GRASP và SOLID trong quy trình thiết kế phần mềm
- Giải thích được mục tiêu và câu hỏi dẫn đường của 9 mẫu GRASP
- Áp dụng được cách phân rã Use Case thành trách nhiệm để gán vào đúng class

---

## GRASP là gì?

**GRASP (General Responsibility Assignment Software Patterns)** là bộ 9 mẫu chỉ dẫn của Craig Larman giúp trả lời câu hỏi cốt lõi khi thiết kế hướng đối tượng: *"Class nào nên chịu trách nhiệm thực hiện hành động này hoặc nắm giữ thông tin này?"*

Hãy hình dung GRASP giống như **bản phân công công việc trong một phòng ban**: trước khi tối ưu quy trình phối hợp giữa các phòng (vai trò của SOLID), bạn phải biết rõ mỗi nhân sự chịu trách nhiệm làm việc gì (*Doing*) và cần nắm thông tin gì (*Knowing*).

> [!NOTE]
> Dù tên gọi có chữ "Patterns", Craig Larman nhấn mạnh GRASP không phải là những mẫu cấu trúc code cứng nhắc như GoF Design Patterns (Singleton, Observer...), mà là **nguyên lý tư duy nền tảng (mental tools)** để phân bổ trách nhiệm cho các đối tượng.

---

## Cách hoạt động

### 1. Hai loại Trách nhiệm (Responsibilities) trong OOP

Trong phương pháp thiết kế dựa trên trách nhiệm (*Responsibility-Driven Design*), một đối tượng không được định nghĩa trước hết bởi các thuộc tính của nó, mà bởi **nghĩa vụ (contract/obligation)** mà nó gánh vác trong hệ thống. Larman chia trách nhiệm thành hai nhóm:

1. **Doing Responsibility (Trách nhiệm hành động):**
   - Tự thực hiện một xử lý hoặc tính toán nội tại.
   - Khởi tạo các đối tượng khác hoặc điều phối công việc của đối tượng cộng tác.
   - Kiểm soát, điều phối luồng hoạt động của một hệ thống con.
2. **Knowing Responsibility (Trách nhiệm tri thức):**
   - Biết dữ liệu riêng tư (`private`) của chính mình.
   - Biết các đối tượng liên quan (collaborators) cần trao đổi thông điệp.
   - Biết các thông tin có thể suy ra hoặc tính toán từ dữ liệu mình sở hữu.

```mermaid
graph TD
    subgraph ObjectNature["Bản chất Object trong GRASP: Responsibilities"]
        Doing["DOING RESPONSIBILITY<br/>Hành động & Thực thi"]
        Knowing["KNOWING RESPONSIBILITY<br/>Tri thức & Dữ liệu"]
    end

    subgraph DoingTypes["Các loại Doing"]
        D1["Tự thực hiện nghiệp vụ nội tại"]
        D2["Khởi tạo đối tượng con (Creator)"]
        D3["Điều phối sự kiện hệ thống (Controller)"]
    end

    subgraph KnowingTypes["Các loại Knowing"]
        K1["Biết dữ liệu private của chính mình"]
        K2["Biết đối tượng cộng tác (Collaborators)"]
        K3["Biết kết quả suy ra từ dữ liệu sở hữu"]
    end

    Doing --> D1
    Doing --> D2
    Doing --> D3
    Knowing --> K1
    Knowing --> K2
    Knowing --> K3
```

#### Ví dụ: phân rã trách nhiệm khi trả sách thư viện

**Bài toán:** Khi độc giả trả sách tại thư viện, hệ thống cần ghi nhận thời điểm trả thực tế, cập nhật trạng thái bản sao sách thành sẵn sàng cho mượn, và tính số ngày quá hạn (nếu có).

**Luồng chạy:**

1. `LibraryLoan` nhận thông điệp trả sách kèm ngày trả thực tế.
2. `LibraryLoan` kiểm tra hạn trả mà nó đang lưu (**Knowing**) để tính số ngày trễ hạn (**Doing**).
3. `LibraryLoan` đánh dấu chính nó đã hoàn tất và yêu cầu `BookCopy` cộng tác mà nó biết (**Knowing**) tự đổi trạng thái khả dụng (**Doing**).

```mermaid
sequenceDiagram
    participant Desk as ReturnBookController
    participant Loan as LibraryLoan
    participant Copy as BookCopy
    Desk->>Loan: (1) completeReturn(returnedAt)
    Loan->>Loan: (2) Tính ngày quá hạn từ dueDate (Knowing + Doing)
    Loan->>Copy: (3) markAvailable() (Knowing collaborator → Doing)
```

**Code:**

```typescript
// BookCopy.ts
class BookCopy {
  private isAvailable = false; // (Knowing) biết trạng thái bản sao sách

  markAvailable(): void {      // (3) Doing: tự cập nhật trạng thái của mình
    this.isAvailable = true;
  }

  get available(): boolean {
    return this.isAvailable;
  }
}

// LibraryLoan.ts
class LibraryLoan {
  private returnedAt: Date | null = null;

  constructor(
    private readonly bookCopy: BookCopy, // (Knowing) biết đối tượng cộng tác
    private readonly dueDate: Date       // (Knowing) biết hạn trả
  ) {}

  // (1) Tiếp nhận hành động trả sách
  completeReturn(returnedAt: Date): number {
    this.returnedAt = returnedAt;
    const overdueDays = this.calculateOverdueDays(returnedAt); // (2) Doing từ dữ liệu của mình
    this.bookCopy.markAvailable();                             // (3) Ủy thác BookCopy đổi trạng thái
    return overdueDays;
  }

  private calculateOverdueDays(returnedAt: Date): number {
    const diffMs = returnedAt.getTime() - this.dueDate.getTime();
    return Math.max(0, Math.ceil(diffMs / (1000 * 60 * 60 * 24)));
  }
}
```

**Kết quả:** Khi gọi `loan.completeReturn(new Date('2026-11-29'))` với `dueDate` là `2026-11-25`, hàm trả về `4` ngày quá hạn và `bookCopy.available` trở thành `true` mà không cần logic bên ngoài can thiệp vào dữ liệu bên trong.

---

### 2. Bức tranh toàn cảnh 9 mẫu GRASP

Craig Larman sắp xếp 9 mẫu GRASP thành hai nhóm theo mức độ từ cơ bản đến nâng cao. Mỗi mẫu trả lời một câu hỏi thiết kế cụ thể:

**Nhóm 5 mẫu cơ bản (gán trách nhiệm & đo lường chất lượng):**

| # | Mẫu GRASP | Câu hỏi dẫn đường | Học chi tiết tại |
|:---|:---|:---|:---|
| 1 | **Information Expert** | Class nào có đủ thông tin nhất để thực hiện trách nhiệm này? | [3.2 Information Expert](grasp-information-expert.md) |
| 2 | **Creator** | Class nào nên khởi tạo instance của class `A`? | [3.3 Creator](grasp-creator.md) |
| 3 | **Controller** | Class nào tiếp nhận và điều phối sự kiện hệ thống từ tầng giao diện? | [3.4 Controller](grasp-controller.md) |
| 4 | **Low Coupling** | Làm sao giữ sự phụ thuộc giữa các class ở mức thấp nhất? | [3.5 Low Coupling & High Cohesion](grasp-coupling-cohesion.md) |
| 5 | **High Cohesion** | Làm sao giữ các trách nhiệm trong một class gắn kết và tập trung? | [3.5 Low Coupling & High Cohesion](grasp-coupling-cohesion.md) |

**Nhóm 4 mẫu nâng cao (xử lý biến động & cô lập kỹ thuật):**

| # | Mẫu GRASP | Câu hỏi dẫn đường | Học chi tiết tại |
|:---|:---|:---|:---|
| 6 | **Polymorphism** | Làm sao xử lý các biến thể hành vi theo kiểu đối tượng mà không dùng `if-else` / `switch`? | [1.2 Encapsulate What Varies](../01-foundations/encapsulate-what-varies.md), [2.2 OCP](../02-solid/solid-ocp.md) |
| 7 | **Pure Fabrication** | Khi nào nên tạo một class "nhân tạo" không thuộc domain để giữ High Cohesion? | [3.6 Pure Fabrication & Indirection](grasp-pure-fabrication-indirection.md) |
| 8 | **Indirection** | Làm sao tránh ghép nối trực tiếp giữa hai thành phần thông qua một lớp trung gian? | [3.6 Pure Fabrication & Indirection](grasp-pure-fabrication-indirection.md) |
| 9 | **Protected Variations** | Làm sao dựng một giao diện ổn định để bảo vệ hệ thống trước các điểm biến động? | [3.7 Protected Variations](grasp-protected-variations.md) |

> [!TIP]
> Trong giáo trình Knowledge OS, mẫu **#6 Polymorphism** là cầu nối trực tiếp sang đa hình và đóng gói điểm thay đổi, nên cơ chế chi tiết được trình bày kỹ tại [1.2 Encapsulate What Varies](../01-foundations/encapsulate-what-varies.md), [1.4 Program to Interfaces](../01-foundations/program-to-interfaces.md) và [2.2 Open/Closed Principle](../02-solid/solid-ocp.md). Các bài 3.2 đến 3.7 đi sâu vào 8 mẫu còn lại.

---

### 3. Mối quan hệ giữa GRASP và SOLID

GRASP và SOLID không đối lập hay thay thế nhau — chúng phục vụ hai pha liên tiếp của quá trình thiết kế:

```mermaid
graph TD
    subgraph Stage1["Pha 1: Phân bổ Trách nhiệm (GRASP)"]
        G1["Đọc Use Case & xác định yêu cầu"]
        G2["Gán Doing / Knowing cho đúng class<br/>(Information Expert, Creator, Controller)"]
        G1 --> G2
    end

    subgraph Stage2["Pha 2: Kiểm định & Tổ chức Module (SOLID)"]
        S1["Tách ranh giới trách nhiệm & Interface<br/>(SRP, ISP)"]
        S2["Bảo vệ điểm mở rộng & đảo ngược phụ thuộc<br/>(OCP, LSP, DIP)"]
        S1 --> S2
    end

    G2 -- Tạo ra bộ khung đối tượng ban đầu --> S1
```

| Tiêu chí | GRASP | SOLID |
|:---|:---|:---|
| **Mục tiêu cốt lõi** | Gán đúng trách nhiệm cho đúng class | Cấu trúc module và dependency bền vững |
| **Thời điểm dùng nhiều nhất** | Thiết kế ban đầu (từ Use Case → Class) | Tinh chỉnh kiến trúc, review & refactor |
| **Câu hỏi đặc trưng** | *"Ai nên làm việc này?"* | *"Thay đổi ở đây có làm vỡ chỗ khác không?"* |
| **Điểm giao thoa** | Low Coupling, High Cohesion, Protected Variations | SRP, OCP, DIP |

---

## Ví dụ thực tế

Trong thực tế, một tính năng hoàn chỉnh luôn kết hợp nhiều mẫu GRASP cùng lúc:

- **Ứng dụng quản lý tài chính cá nhân:** Khi người dùng bấm "Thêm giao dịch", một `AddTransactionController` (**Controller**) nhận input từ UI, giao cho `Wallet` (**Creator** & **Information Expert**) tạo `TransactionEntry` và cập nhật số dư; còn việc ghi xuống SQLite giao cho `WalletRepository` (**Pure Fabrication** + **Indirection**).
- **Hệ thống đặt lịch phòng họp:** `BookingController` (**Controller**) điều phối yêu cầu đặt phòng; `MeetingRoom` (**Information Expert**) kiểm tra lịch trùng; `CalendarSyncGateway` (**Protected Variations**) che giấu sự khác biệt giữa Google Calendar API và Microsoft Graph API.

---

## Khi nào nên và không nên dùng

- **Nên dùng GRASP làm khung tư duy mặc định** khi thiết kế mới một module OOP, phân rã Use Case thành các class cộng tác, hoặc review PR thấy logic bị đặt sai tầng.
- **Không cần ép áp dụng máy móc cả 9 mẫu** cho các script ngắn, CRUD thuần không có business rule phức tạp, hoặc code xử lý dữ liệu theo phong cách hàm thuần (functional data pipeline).

---

## Sai lầm thường gặp

- **Học thuộc tên 9 mẫu nhưng vẫn viết procedural code:** Định nghĩa xong class `Book` chỉ có getter/setter, rồi viết toàn bộ logic mượn trả trong `LibraryService`. Cách sửa: mỗi khi thêm method vào Service, tự hỏi theo Information Expert xem dữ liệu đang nằm ở class nào.
- **Nhầm lẫn GRASP với GoF Design Patterns:** Cố gắng tìm "file mẫu" của Information Expert hay Pure Fabrication. Thực chất `Repository`, `Factory`, `Adapter` là biểu hiện cụ thể của các nguyên lý GRASP trong mã nguồn.

---

## Trade-offs

- **Phân bổ nhỏ giúp rõ ràng nhưng tăng số lượng class:** Khi tách `Controller`, `Entity` và `Pure Fabrication` (Repository/Mapper), số lượng file và lời gọi giữa các lớp tăng lên so với việc viết gộp một hàm.
- **Hài hòa thay vì tuyệt đối hóa:** Các mẫu GRASP thường kéo ngược chiều nhau (ví dụ: tuân thủ Information Expert quá mức có thể phá vỡ High Cohesion). Người thiết kế phải dùng **Low Coupling & High Cohesion** làm thước đo trọng tài để cân bằng.

---

## Lịch sử phát triển

Craig Larman hệ thống hóa GRASP trong cuốn *Applying UML and Patterns* (ấn bản đầu năm **1997**, phổ biến rộng rãi qua **3rd edition, 2004**) như một bộ công cụ sư phạm để dạy sinh viên và kỹ sư cách chuyển từ phân tích yêu cầu (Use Cases, Domain Model) sang thiết kế hướng đối tượng thực thụ, dựa trên nền tảng *Responsibility-Driven Design* của Rebecca Wirfs-Brock (1989) và *Information Hiding* của David Parnas (1972).

---

## Kết nối hệ thống

- **Kiến thức nền tảng:** [1.1 Bản chất OOP & Chi phí thay đổi](../01-foundations/oodp-essence.md), [2.1 Single Responsibility Principle](../02-solid/solid-srp.md).
- **Mẫu #6 Polymorphism (liên kết chéo):** [1.2 Encapsulate What Varies](../01-foundations/encapsulate-what-varies.md), [1.4 Program to Interfaces](../01-foundations/program-to-interfaces.md), [2.2 Open/Closed Principle](../02-solid/solid-ocp.md).
- **Học tiếp theo lộ trình:** [3.2 Information Expert](grasp-information-expert.md), [3.5 Low Coupling & High Cohesion](grasp-coupling-cohesion.md).

---

## Tham khảo

- Craig Larman — *Applying UML and Patterns: An Introduction to Object-Oriented Analysis and Design and Iterative Development* (3rd ed., 2004), Chapters 17 & 25.
- Rebecca Wirfs-Brock & Brian Wilkerson — *Object-Oriented Design: A Responsibility-Driven Approach* (OOPSLA, 1989).
