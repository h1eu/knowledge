---
title: "GRASP: Low Coupling & High Cohesion"
slug: "grasp-coupling-cohesion"
summary: "Low Coupling và High Cohesion là hai thước đo nền tảng của mọi quyết định thiết kế OOP: giảm thiểu phụ thuộc giữa các class và giữ trách nhiệm bên trong từng class tập trung vào một mục tiêu gắn kết."
difficulty: "intermediate"
depth: "lesson"
read_time: "18 phút đọc"
tags: ['grasp', 'coupling', 'cohesion', 'design-principles', 'architecture']
domain: "Object-Oriented Design Principles"
module: "Module 03: GRASP Principles"
prerequisites: ['grasp-overview', 'oodp-essence']
related: ['solid-srp', 'solid-dip', 'law-of-demeter']
learning_outcomes:
  - Giải thích được khái niệm Coupling và Cohesion cùng mối quan hệ đánh đổi giữa chúng
  - Phân biệt được các cấp độ Coupling và Cohesion từ kém nhất đến tốt nhất
  - Nhận diện được các biểu hiện Tight Coupling (Control Coupling) và Low Cohesion (class Utils tổng hợp)
  - Áp dụng được Low Coupling và High Cohesion làm tiêu chí cân bằng khi thiết kế module
knowledge_gap: >
  Không dùng Low Coupling và High Cohesion làm thước đo khiến code dễ rơi vào một trong hai thái cực: hoặc một khối Spaghetti Code dính chặt nhau sửa một chỗ vỡ mười nơi, hoặc tách nhỏ cực đoan thành hàng nghìn file rời rạc khó theo dõi.
---

# GRASP: Low Coupling & High Cohesion

## Vấn đề cần giải quyết

Khi một phần mềm phát triển qua nhiều tháng, hai triệu chứng phổ biến nhất xuất hiện là:

- **Sửa một thành phần nhỏ kéo theo lỗi dây chuyền:** Đổi cách kết nối cơ sở dữ liệu hay định dạng API ở một class lại làm gãy hàng chục service gọi nó (dấu hiệu của **Fragility** trong [1.1 Bản chất OOP](../01-foundations/oodp-essence.md)).
- **Một class chứa đủ thứ không liên quan:** Một file `AppUtils.ts` hoặc `SystemManager.ts` dài 1.500 dòng, vừa xử lý định dạng ngày tháng, vừa băm mật khẩu, vừa gửi HTTP request.

Nếu chỉ áp dụng cảm tính mà không có thước đo đánh giá mức độ gắn kết bên trong và mức độ phụ thuộc bên ngoài, việc refactor rất dễ đi sai hướng.

---

## Sau khi học xong

- Giải thích được khái niệm Coupling và Cohesion cùng mối quan hệ đánh đổi giữa chúng
- Phân biệt được các cấp độ Coupling và Cohesion từ kém nhất đến tốt nhất
- Nhận diện được các biểu hiện Tight Coupling (Control Coupling) và Low Cohesion (class Utils tổng hợp)
- Áp dụng được Low Coupling và High Cohesion làm tiêu chí cân bằng khi thiết kế module

---

## Low Coupling & High Cohesion là gì?

**Low Coupling** là nguyên tắc giữ mức độ phụ thuộc và hiểu biết lẫn nhau giữa các class ở ngưỡng tối thiểu cần thiết, còn **High Cohesion** là nguyên tắc giữ các phương thức và dữ liệu bên trong một class cùng phục vụ một mục tiêu tập trung, dễ hiểu.

Hãy hình dung một hệ thống module giống như **các toa tàu nối nhau bằng khớp nối chuẩn**: bên trong mỗi toa, mọi thiết bị đều phục vụ đúng một chức năng như toa ăn hoặc toa ngủ (**High Cohesion**); còn giữa các toa chỉ nối qua một móc khóa thống nhất để có thể tháo lắp một toa mà không phải đóng lại cả đoàn tàu (**Low Coupling**).

> [!IMPORTANT]
> Trong 9 mẫu GRASP, Craig Larman xem **Low Coupling** và **High Cohesion** là hai nguyên tắc **đánh giá (evaluative principles)** đứng sau tất cả các nguyên lý khác từ SOLID đến Clean Architecture.

---

## Cách hoạt động

### 1. Coupling — Mức độ ghép nối giữa các thành phần

Coupling đo mức độ một class bị ảnh hưởng khi một class khác thay đổi. Thang đo kinh điển của Yourdon & Constantine sắp xếp Coupling từ tệ nhất đến tốt nhất:

| Cấp độ Coupling | Mức độ | Đặc điểm | Ví dụ |
|:---|:---|:---|:---|
| **Content Coupling** | Tệ nhất | Can thiệp trực tiếp vào dữ liệu nội bộ hoặc luồng xử lý bên trong class khác | Sửa thẳng thuộc tính `private` qua reflection |
| **Common / Global Coupling** | Rất xấu | Nhiều module cùng đọc và ghi đè lên biến toàn cục dùng chung | Ghi/đọc `global.currentSession` từ mọi nơi |
| **Control Coupling** | Kém | Caller truyền cờ (`boolean`, mode) để điều khiển rẽ nhánh bên trong callee | `render(data, isPdfMode)` |
| **Stamp Coupling** | Trung bình | Truyền cả một object dữ liệu lớn trong khi callee chỉ dùng 1–2 trường | Truyền toàn bộ `UserProfile` chỉ để lấy `email` |
| **Data Coupling** | Tốt nhất | Chỉ trao đổi đúng dữ liệu tối thiểu hoặc tham số bất biến cần thiết | `sendEmail(recipientEmail, subject)` |

```mermaid
graph TD
    subgraph TightCoupling["Tight Coupling (Phụ thuộc trực tiếp vào chi tiết)"]
        Gen1["RevenueReportGenerator"] --> Sql1["PostgresClient"]
        Gen1 --> Pdf1["WkHtmlToPdfEngine"]
        Gen1 --> Mail1["SmtpMailer"]
    end

    subgraph LooseCoupling["Low Coupling (Chỉ phụ thuộc qua Contract tối thiểu)"]
        Gen2["RevenueReportGenerator"] --> DS["SalesDataSource (interface)"]
        Gen2 --> Exp["ReportExporter (interface)"]
        PostgresDS["PostgresSalesSource"] -. implements .-> DS
        PdfExp["PdfExporter"] -. implements .-> Exp
    end
```

#### Ví dụ: khử Control Coupling trong bộ xuất báo cáo

**Bài toán:** Một hàm tạo báo cáo ban đầu nhận cờ `sendByEmail: boolean` để tự quyết định có gửi email sau khi tạo file PDF hay không. Điều này khiến lớp xuất báo cáo bị ghép nối trực tiếp với dịch vụ gửi email (Control Coupling).

**Luồng chạy:**

1. `ReportCoordinator` gọi `PdfReportRenderer.render(metrics)` — lớp render chỉ nhận dữ liệu cần vẽ và trả về file `PdfDocument` (Data Coupling).
2. `ReportCoordinator` tự kiểm tra điều kiện người dùng có chọn gửi email hay không.
3. Nếu cần gửi, `ReportCoordinator` gọi riêng `EmailDispatcher.dispatch(recipient, pdfDoc)`.

```mermaid
sequenceDiagram
    participant Coord as ReportCoordinator
    participant Render as PdfReportRenderer
    participant Mail as EmailDispatcher
    Coord->>Render: (1) render(metrics)
    Render-->>Coord: PdfDocument (chỉ làm đúng việc render)
    Note over Coord: (2) Kiểm tra cấu hình người dùng
    Coord->>Mail: (3) dispatch(recipient, pdfDoc)
```

**Code:**

```typescript
// PdfReportRenderer.ts — Data Coupling: chỉ nhận dữ liệu đầu vào để render PDF
interface SalesMetrics {
  month: string;
  totalRevenue: number;
}

class PdfDocument {
  constructor(public readonly fileName: string, public readonly bytes: Uint8Array) {}
}

class PdfReportRenderer {
  render(metrics: SalesMetrics): PdfDocument {                    // (1) Không biết tới email hay cờ điều khiển
    const content = `Revenue ${metrics.month}: ${metrics.totalRevenue}`;
    return new PdfDocument(`report-${metrics.month}.pdf`, new TextEncoder().encode(content));
  }
}

// ReportCoordinator.ts
interface EmailDispatcher {
  dispatch(recipient: string, doc: PdfDocument): Promise<void>;
}

class ReportCoordinator {
  constructor(
    private readonly renderer: PdfReportRenderer,
    private readonly dispatcher: EmailDispatcher
  ) {}

  async run(metrics: SalesMetrics, recipientEmail: string | null): Promise<PdfDocument> {
    const doc = this.renderer.render(metrics);                   // (1) Render độc lập
    if (recipientEmail) {                                        // (2) Caller tự quyết định luồng tiếp theo
      await this.dispatcher.dispatch(recipientEmail, doc);       // (3) Gửi mail nếu có địa chỉ nhận
    }
    return doc;
  }
}
```

**Kết quả:** `PdfReportRenderer` giờ hoàn toàn độc lập: có thể tái sử dụng để tải file xuống trực tiếp trên web mà không phải mang theo mock của `EmailDispatcher`.

---

### 2. Cohesion — Tính kết dính bên trong một thành phần

Cohesion đo mức độ các phương thức và dữ liệu trong cùng một class thuộc về cùng một trách nhiệm hợp lý. Thang đo Cohesion (Yourdon & Constantine) từ kém nhất đến tốt nhất:

| Cấp độ Cohesion | Mức độ | Mô tả | Ví dụ |
|:---|:---|:---|:---|
| **Coincidental** | Tệ nhất | Các hàm gom chung hoàn toàn ngẫu nhiên, không liên quan nhau | Class `CommonUtils` vừa format ngày vừa băm mật khẩu |
| **Logical** | Kém | Gom theo phân loại kỹ thuật bề ngoài, caller phải chọn nhánh bằng tham số | Class `IoHelper` chứa `readFile`, `sendHttp`, `logConsole` |
| **Temporal** | Trung bình | Các việc chỉ liên quan vì chạy cùng một thời điểm | Class `BootTask` gọi seed DB, xóa cache và mở port |
| **Procedural** | Khá | Các bước được nhóm vì phải chạy nối tiếp theo một trình tự kịch bản | Class `SignupSteps` chỉ gọi tuần tự bước 1, 2, 3 |
| **Communicational** | Tốt | Các method cùng thao tác trên cùng một cấu trúc dữ liệu nghiệp vụ | `ImageBuffer` có `crop()`, `resize()`, `grayscale()` cùng xử lý pixel buffer |
| **Sequential** | Rất tốt | Đầu ra của bước này là đầu vào trực tiếp cho bước kế tiếp trong một xử lý | `CsvStreamPipeline`: `tokenize()` → `parseRow()` → `validateRow()` |
| **Functional** | Tốt nhất | Toàn bộ thành phần bên trong cùng phục vụ một nhiệm vụ duy nhất rõ ràng | `SlugGenerator` chỉ chuyên chuẩn hóa chuỗi thành URL slug |

---

## Ví dụ thực tế

1. **Tách `AppUtils` (Low Cohesion → High Cohesion):** Thay vì một class `AppUtils` ôm 30 hàm tĩnh từ `formatCurrency`, `hashPassword` đến `parseJwt`, tách thành `CurrencyFormatter`, `PasswordHasher` và `JwtVerifier` để mỗi module chỉ import đúng công cụ nó cần (Low Coupling).
2. **Kiểm tra trạng thái kiến trúc tổng hợp:**

| Trạng thái | Hậu quả thực tế | Hướng xử lý |
|:---|:---|:---|
| **Low Cohesion + Tight Coupling** | Spaghetti Code, sửa một chỗ gãy nhiều nơi | Áp dụng [SRP](../02-solid/solid-srp.md) và [Information Expert](grasp-information-expert.md) để gom đúng trách nhiệm |
| **High Cohesion + Tight Coupling** | Class gọn đẹp nhưng bị khóa cứng vào một cài đặt cụ thể | Áp dụng [Indirection](grasp-pure-fabrication-indirection.md) và [DIP](../02-solid/solid-dip.md) |
| **High Cohesion + Low Coupling** | Dễ đọc, dễ kiểm thử cô lập, dễ thay thế thành phần | Duy trì qua review cấu trúc phụ thuộc |

---

## Khi nào nên và không nên dùng

- **Luôn ưu tiên High Cohesion và Low Coupling** đối với phần logic nghiệp vụ cốt lõi và ranh giới giữa các tầng kiến trúc (Domain ↔ Database, UI ↔ Use Case).
- **Chấp nhận High Coupling có chủ đích** bên trong nội bộ một module nhỏ gắn kết chặt (ví dụ các class nội bộ trong cùng một package nhỏ hoặc giữa một Aggregate Root và các Value Object con của nó), vì việc tách interface cho mọi class nội bộ sẽ tạo ra độ phức tạp giả tạo.

---

## Sai lầm thường gặp

### Đẩy Low Coupling hoặc High Cohesion về mức cực đoan

```typescript
// SAI: High Cohesion cực đoan + Zero Coupling — chẻ một phép tính đơn giản thành quá nhiều tầng trung gian
class AdditionInput { constructor(public readonly a: number, public readonly b: number) {} }
interface Adder { add(input: AdditionInput): number; }
class DefaultAdder implements Adder { add(input: AdditionInput): number { return input.a + input.b; } }
```

> [!CAUTION]
> **Coupling = 0 là một hệ thống không làm được gì cả** vì các đối tượng không giao tiếp được với nhau. Tương tự, chẻ mỗi phương thức nhỏ ra một class riêng làm độ phức tạp không biến mất, mà chỉ **dịch chuyển từ bên trong class ra mạng lưới dây nối giữa hàng trăm file**.

**Cách sửa:** Giữ mức Coupling vào các thư viện ổn định (như chuẩn ngôn ngữ, kiểu dữ liệu cơ bản) ở mức bình thường; chỉ tách interface tại những điểm có nguy cơ thay đổi hoặc cần cô lập khi kiểm thử ([DRY, KISS & YAGNI](../01-foundations/dry-kiss-yagni-oop.md)).

---

## Trade-offs

- **Đánh đổi giữa kích thước class và số lượng class:** Tách để đạt High Cohesion giúp từng file ngắn và dễ đọc hơn, nhưng đòi hỏi người đọc phải nhảy qua nhiều file hơn để lần theo toàn bộ một luồng chạy dài.
- **Đánh đổi giữa Coupling thấp và hiệu năng gọi trực tiếp:** Thêm lớp trung gian (`interface` + `Adapter`) làm giảm phụ thuộc, nhưng thêm một bước gián tiếp trong call stack và boilerplate code.

---

## Lịch sử phát triển

Hai khái niệm **Coupling** và **Cohesion** không xuất phát từ OOP mà được **Larry Constantine** đề xuất từ cuối thập niên 1960 và chuẩn hóa cùng **Edward Yourdon** trong cuốn *Structured Design* (1979). Sau này **Craig Larman** đưa cả hai vào hệ thống **GRASP** (*Applying UML and Patterns*, 1997; 3rd ed., 2004) làm hai nguyên tắc trọng tài xuyên suốt mọi quyết định gán trách nhiệm hướng đối tượng.

---

## Kết nối hệ thống

- **Kiến thức nền tảng:** [1.1 Bản chất OOP & Chi phí thay đổi](../01-foundations/oodp-essence.md), [3.1 GRASP: Hệ thống Gán Trách nhiệm](grasp-overview.md).
- **Liên quan trực tiếp:** [1.5 Law of Demeter](../01-foundations/law-of-demeter.md), [2.1 Single Responsibility Principle](../02-solid/solid-srp.md), [2.5 Dependency Inversion Principle](../02-solid/solid-dip.md).
- **Học tiếp theo lộ trình:** [3.6 GRASP: Pure Fabrication & Indirection](grasp-pure-fabrication-indirection.md).

---

## Tham khảo

- Edward Yourdon & Larry Constantine — *Structured Design: Fundamentals of a Discipline of Computer Program and Systems Design* (1979).
- Craig Larman — *Applying UML and Patterns* (3rd ed., 2004), Sections 17.12 (*Low Coupling*) & 17.14 (*High Cohesion*).
