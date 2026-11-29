---
title: "GRASP: Protected Variations"
slug: "grasp-protected-variations"
summary: "Protected Variations là mẫu GRASP tổng quát nhất: xác định các điểm biến động hoặc bất ổn (Variation Points và Evolution Points) và dựng một giao diện ổn định bao quanh chúng để ngăn hiệu ứng lan truyền khi thay đổi."
difficulty: "advanced"
depth: "lesson"
read_time: "18 phút đọc"
tags: ['grasp', 'protected-variations', 'design-principles', 'oop', 'stability']
domain: "Object-Oriented Design Principles"
module: "Module 03: GRASP Principles"
prerequisites: ['grasp-coupling-cohesion', 'solid-ocp']
related: ['encapsulate-what-varies', 'program-to-interfaces', 'dry-kiss-yagni-oop']
learning_outcomes:
  - Giải thích được định nghĩa và cơ chế "khiên bảo vệ" của Protected Variations
  - Phân biệt được Variation Points (biến động hiện hữu) và Evolution Points (biến động dự đoán tương lai)
  - Thiết kế được giao diện ổn định để cô lập sự thay đổi của hạ tầng hoặc quy tắc nghiệp vụ hay biến động
  - Nhận diện được rủi ro over-engineering khi dự đoán sai Evolution Points và cách cân bằng với YAGNI
knowledge_gap: >
  Không phân biệt đúng điểm biến động khiến hệ thống hoặc thiếu lớp bảo vệ ở nơi thực sự hay thay đổi (dẫn đến sửa một chỗ kéo theo toàn bộ code lõi), hoặc bọc interface tràn lan cho những phần không bao giờ thay đổi gây cồng kềnh.
---

# GRASP: Protected Variations

## Vấn đề cần giải quyết

Trong vòng đời sản phẩm, có những quyết định kỹ thuật hoặc nghiệp vụ **chắc chắn hoặc rất dễ thay đổi**: nhà cung cấp lưu trữ file (Local Disk → AWS S3 → Cloudflare R2), công thức tính thuế theo từng quốc gia, hoặc API của đối tác bên ngoài.

Nếu mã nguồn nghiệp vụ cốt lõi gọi thẳng vào các chi tiết dễ biến động đó:

- **Hiệu ứng gợn sóng (Ripple Effect):** Mỗi lần đổi nhà cung cấp hay bổ sung một trường hợp mới, lập trình viên phải lần sửa hàng loạt điều kiện `if-else` ở nhiều service khác nhau.
- **Ngược lại, bọc trừu tượng tràn lan cũng gây hại:** Nếu thấy chỗ nào cũng dựng `interface`, dự án trở nên nặng nề với hàng chục lớp bọc không bao giờ có cài đặt thứ hai.

Thách thức thực sự là: **nhận diện đúng điểm nào bất ổn để dựng lớp bảo vệ, và điểm nào ổn định thì giữ đơn giản.**

---

## Sau khi học xong

- Giải thích được định nghĩa và cơ chế "khiên bảo vệ" của Protected Variations
- Phân biệt được Variation Points (biến động hiện hữu) và Evolution Points (biến động dự đoán tương lai)
- Thiết kế được giao diện ổn định để cô lập sự thay đổi của hạ tầng hoặc quy tắc nghiệp vụ hay biến động
- Nhận diện được rủi ro over-engineering khi dự đoán sai Evolution Points và cách cân bằng với YAGNI

---

## Protected Variations là gì?

**Protected Variations** là nguyên tắc xác định trước các điểm biến động hoặc bất ổn trong hệ thống, rồi gán trách nhiệm tạo ra một **giao diện ổn định (stable interface)** bao quanh chúng để mọi thay đổi phía sau không lan ra phần mã nguồn bên ngoài.

Hãy hình dung Protected Variations giống như **tường chống cháy (firewall) hoặc ổ cắm điện tiêu chuẩn quốc gia**: phía sau ổ cắm có thể là điện mặt trời, thủy điện hay máy phát dự phòng thay đổi liên tục, nhưng mặt ổ cắm giữ nguyên chuẩn để mọi thiết bị cắm vào không bao giờ phải thiết kế lại.

> [!NOTE]
> Trong *Applying UML and Patterns* (3rd ed., 2004), Craig Larman khẳng định Protected Variations là **nguyên lý gốc đứng sau hàng loạt mẫu và nguyên tắc khác**: [Information Hiding](../01-foundations/encapsulate-what-varies.md), [Program to Interfaces](../01-foundations/program-to-interfaces.md), [OCP](../02-solid/solid-ocp.md), Data Encapsulation, Service Lookup và Dependency Injection.

---

## Cách hoạt động

### 1. Hai loại điểm biến động: Variation Points vs Evolution Points

Craig Larman phân biệt hai khái niệm then chốt để giúp kỹ sư không bảo vệ mù quáng:

- **Variation Point (Điểm biến động hiện hữu):** Sự khác biệt về hành vi hoặc cài đặt **đã tồn tại ngay trong yêu cầu hiện tại** (ví dụ: app ngay từ ngày đầu đã phải chạy lưu file ở Local khi dev và lên S3 khi chạy production; hoặc hệ thống đã bán ở 3 nước có 3 mức thuế VAT khác nhau). **Luôn nên đặt khiên bảo vệ.**
- **Evolution Point (Điểm tiến hóa giả định):** Một điểm **chưa có biến thể nào ở hiện tại**, nhưng nhóm dự đoán rằng trong tương lai *có thể* sẽ thay đổi (ví dụ: hôm nay chỉ dùng PostgreSQL nhưng đoán sau này có thể đổi sang MongoDB). **Chỉ đặt khiên khi xác suất thay đổi cao hoặc chi phí chuyển đổi sau này rất đắt** — nếu không, hãy ưu tiên [YAGNI](../01-foundations/dry-kiss-yagni-oop.md).

```mermaid
graph TD
    subgraph ProtectedClient["Mã nguồn lõi được bảo vệ (Client Core)"]
        UploadSvc["AvatarUploadService<br/>Không cần sửa khi đổi nơi lưu tệp"]
    end

    subgraph ProtectiveShield["Khiên bảo vệ: Giao diện ổn định (Stable Interface)"]
        Storage["FileStorage (interface)<br/>+ putObject(key, bytes): Promise&lt;string&gt;<br/>+ deleteObject(key): Promise&lt;void&gt;"]
    end

    subgraph Variations["Vùng biến động phía sau khiên"]
        Local["LocalDiskStorage<br/>(Môi trường dev / test)"]
        S3["S3FileStorage<br/>(Môi trường production)"]
        R2["CloudflareR2Storage<br/>(Mở rộng tương lai)"]
    end

    UploadSvc -- "Gọi qua hợp đồng" --> Storage
    Local -. implements .-> Storage
    S3 -. implements .-> Storage
    R2 -. implements .-> Storage
```

```text
Client ổn định → [Stable Interface / Hợp đồng] → Cài đặt hay biến động
```

#### Ví dụ: bảo vệ dịch vụ tải ảnh đại diện khỏi thay đổi hạ tầng lưu trữ

**Bài toán:** `AvatarUploadService` xử lý việc kiểm tra kích thước ảnh, đặt tên tệp và cập nhật đường dẫn ảnh cho người dùng. Nơi lưu tệp thay đổi theo môi trường: máy lập trình viên lưu vào ổ đĩa cục bộ, bản chạy thật lưu trên AWS S3 (Variation Point đã tồn tại ngay lúc phát triển).

**Luồng chạy:**

1. `AvatarUploadService` kiểm tra kích thước hợp lệ của tệp ảnh và tạo khóa lưu trữ chuẩn (`avatars/<userId>.png`).
2. `AvatarUploadService` gọi `storage.putObject(key, bytes)` thông qua giao diện ổn định `FileStorage` mà không biết bên dưới là ổ đĩa hay đám mây.
3. Tùy cấu hình khởi động, ứng dụng truyền vào `LocalDiskStorage` hoặc `S3FileStorage` để thực thi lưu trữ thực tế và trả về URL truy cập.

```mermaid
sequenceDiagram
    participant Svc as AvatarUploadService
    participant Shield as FileStorage (Interface)
    participant Impl as S3FileStorage / LocalDiskStorage
    Svc->>Svc: (1) Kiểm tra dung lượng & tạo objectKey
    Svc->>Shield: (2) putObject(objectKey, bytes)
    Shield->>Impl: (3) Ghi tệp theo cài đặt cụ thể
    Impl-->>Svc: Trả về publicUrl
```

**Code:**

```typescript
// FileStorage.ts — Khiên bảo vệ ổn định
interface FileStorage {
  putObject(key: string, data: Uint8Array): Promise<string>;
  deleteObject(key: string): Promise<void>;
}

// LocalDiskStorage.ts — Cài đặt cho môi trường phát triển cục bộ
class LocalDiskStorage implements FileStorage {
  private readonly store = new Map<string, Uint8Array>();

  async putObject(key: string, data: Uint8Array): Promise<string> {
    this.store.set(key, data);                                // (3) Ghi tệp theo cài đặt cụ thể
    return `file:///var/data/${key}`;
  }

  async deleteObject(key: string): Promise<void> {
    this.store.delete(key);
  }
}

// S3FileStorage.ts — Cài đặt cho hạ tầng đám mây
class S3FileStorage implements FileStorage {
  constructor(
    private readonly bucket: string,
    private readonly s3Client: { upload(bucket: string, key: string, body: Uint8Array): Promise<void>; remove(bucket: string, key: string): Promise<void> }
  ) {}

  async putObject(key: string, data: Uint8Array): Promise<string> {
    await this.s3Client.upload(this.bucket, key, data);       // (3) Ghi tệp theo cài đặt cụ thể
    return `https://${this.bucket}.s3.amazonaws.com/${key}`;
  }

  async deleteObject(key: string): Promise<void> {
    await this.s3Client.remove(this.bucket, key);
  }
}

// AvatarUploadService.ts — Lõi nghiệp vụ được bảo vệ trước sự thay đổi hạ tầng
class AvatarUploadService {
  private static readonly MAX_BYTES = 2 * 1024 * 1024;

  constructor(private readonly storage: FileStorage) {}

  async upload(userId: string, bytes: Uint8Array): Promise<string> {
    if (bytes.byteLength > AvatarUploadService.MAX_BYTES) {     // (1) Quy tắc nghiệp vụ ổn định
      throw new Error('Ảnh đại diện vượt quá 2MB');
    }
    const objectKey = `avatars/${userId}.png`;
    return this.storage.putObject(objectKey, bytes);            // (2) Gọi qua khiên FileStorage
  }
}
```

**Kết quả:** Khi kiểm thử tự động, ta truyền `LocalDiskStorage` (không cần mạng hay tài khoản AWS). Khi lên production, truyền `S3FileStorage`; nếu sau này chuyển sang Cloudflare R2, chỉ cần viết thêm `R2FileStorage implements FileStorage` mà không sửa một dòng nào trong `AvatarUploadService`.

---

### 2. So sánh Protected Variations và Open/Closed Principle (OCP)

| Tiêu chí | Protected Variations (PV) | Open/Closed Principle (OCP) |
|:---|:---|:---|
| **Nguồn gốc** | GRASP — Craig Larman (1997/2004) | Bertrand Meyer (1988) / Robert C. Martin |
| **Góc nhìn thiết kế** | Xác định *điểm bất ổn* để đặt khiên bảo vệ | Thiết kế *module* sao cho mở rộng không cần sửa mã cũ |
| **Phạm vi cơ chế** | Rộng: bao gồm Interface, Config file, Service Lookup, Spec/Schema | Tập trung vào Polymorphism & Abstraction giữa module |
| **Câu hỏi kiểm tra** | *"Điểm nào hay biến động và có đang làm rò rỉ thay đổi ra ngoài không?"* | *"Thêm biến thể mới có buộc phải sửa class hiện hữu không?"* |

---

## Ví dụ thực tế

1. **Tính thuế đa quốc gia (`TaxPolicy`):** Mỗi quốc gia có quy tắc tính VAT/Sales Tax khác nhau (Variation Point). Đặt interface `TaxPolicy.calculateTax(subtotal)` trước `InvoiceCalculator` cho phép thêm `VietnamVatPolicy` hoặc `UsSalesTaxPolicy` mà không động vào logic lập hóa đơn.
2. **File cấu hình ngoài / Biến môi trường:** Thay vì hard-code chuỗi kết nối hoặc ngưỡng giới hạn trong code (gây biến động mỗi lần deploy môi trường mới), tách chúng ra `EnvironmentConfig` là một dạng áp dụng Protected Variations không cần interface đa hình.

```typescript
// TaxPolicy.ts — Bảo vệ lõi tính hóa đơn trước biến động luật thuế từng quốc gia
interface TaxPolicy {
  calculateTax(subtotal: number): number;
}

class VietnamVatPolicy implements TaxPolicy {
  calculateTax(subtotal: number): number {
    return Math.round(subtotal * 0.08);
  }
}

class UsSalesTaxPolicy implements TaxPolicy {
  constructor(private readonly stateRate: number) {}
  calculateTax(subtotal: number): number {
    return Math.round(subtotal * this.stateRate);
  }
}
```

---

## Khi nào nên và không nên dùng

- **Nên dùng** cho tất cả các **Variation Points** đã hiện hữu (nhiều chiến lược chạy song song, nhiều môi trường, nhiều đối tác tích hợp) và các **Evolution Points** có xác suất đổi cao (luật tính phí, cổng thanh toán, API bên thứ ba).
- **Không nên dùng** cho các chi tiết nội bộ ổn định hoặc những giả định xa vời (*"nhỡ 3 năm nữa ta đổi ngôn ngữ/database thì sao"*). Dự đoán sai Evolution Points tạo ra lớp trừu tượng thừa thãi.

---

## Sai lầm thường gặp

### 1. Phản ví dụ: Nhúng thẳng điều kiện theo biến thể vào mã nguồn lõi

```typescript
// SAI: AvatarUploadService biết tường tận từng loại storage (thiếu khiên bảo vệ)
class BrokenAvatarUploadService {
  constructor(
    private readonly mode: 'local' | 's3',
    private readonly s3Client?: { upload(bucket: string, key: string, body: Uint8Array): Promise<void> }
  ) {}

  async upload(userId: string, bytes: Uint8Array): Promise<string> {
    const key = `avatars/${userId}.png`;
    if (this.mode === 'local') {                                  // Thay đổi ở storage làm vỡ Service
      return `file:///var/data/${key}`;
    } else if (this.mode === 's3' && this.s3Client) {
      await this.s3Client.upload('prod-avatars', key, bytes);
      return `https://prod-avatars.s3.amazonaws.com/${key}`;
    }
    throw new Error('Unsupported storage mode');
  }
}
```

**Hậu quả:** Mỗi khi thêm nhà cung cấp lưu trữ mới (ví dụ Google Cloud Storage) hoặc sửa cấu hình bucket, `BrokenAvatarUploadService` (và mọi service tải file khác trong hệ thống) đều phải mở ra sửa `if-else`, kéo theo rủi ro hồi quy toàn hệ thống. **Cách sửa:** Tách hợp đồng `FileStorage` như ví dụ ở phần Cách hoạt động.

### 2. Dựng khiên bảo vệ cho mọi thứ ("Speculative Generality")

> [!TIP]
> Kết hợp **Protected Variations** với **YAGNI**: chỉ dựng giao diện trừu tượng khi bạn có **bằng chứng thực tế** rằng điểm đó đang biến động hoặc sắp biến động trong roadmap gần. Nếu hiện chỉ có một cài đặt ổn định và chi phí refactor sau này bằng IDE chỉ mất vài phút, chưa cần dựng interface ngay.

---

## Trade-offs

- **Chi phí bảo trì giao diện ổn định:** Đã gọi là "khiên bảo vệ" thì bản thân hợp đồng `FileStorage` phải **thực sự ổn định**. Nếu thiết kế interface quá bám vào chi tiết của S3 (ví dụ lộ tham số `s3Acl` hay `bucketRegion` lên interface), mỗi lần đổi sang nhà cung cấp khác ta vẫn phải sửa interface — làm vô hiệu hóa lớp khiên.
- **Tăng số lượng file và lớp trung chuyển:** So với việc gọi thẳng thư viện ở một nơi, Protected Variations đòi hỏi thêm interface và các lớp adapter đi kèm.

---

## Lịch sử phát triển

Nền tảng lý thuyết của Protected Variations bắt nguồn từ bài báo kinh điển của **David Parnas** năm **1972**: *"On the Criteria To Be Used in Decomposing Systems into Modules"*, trong đó ông đề xuất khái niệm **Information Hiding**: phân rã hệ thống thành các module sao cho mỗi module *che giấu một quyết định thiết kế có khả năng thay đổi*. **Craig Larman** (2001–2004) nâng khái niệm này thành mẫu GRASP thứ 9, đặt tên là **Protected Variations** và liên kết trực tiếp với danh sách Variation/Evolution Points trong phân tích yêu cầu.

---

## Kết nối hệ thống

- **Kiến thức nền tảng:** [1.2 Encapsulate What Varies](../01-foundations/encapsulate-what-varies.md), [1.4 Program to Interfaces](../01-foundations/program-to-interfaces.md), [2.2 Open/Closed Principle](../02-solid/solid-ocp.md).
- **Liên quan trực tiếp:** [1.6 DRY, KISS & YAGNI trong OOP](../01-foundations/dry-kiss-yagni-oop.md), [3.6 GRASP: Pure Fabrication & Indirection](grasp-pure-fabrication-indirection.md).
- **Học tiếp theo lộ trình:** [4.1 The God Object / Blob](../04-code-smells-refactoring/smell-god-object.md).

---

## Tham khảo

- Craig Larman — *Applying UML and Patterns* (3rd ed., 2004), Section 25.4: *Protected Variations* & IEEE Software column *"Protected Variation: The Importance of Being Closed"* (2001).
- David L. Parnas — *On the Criteria To Be Used in Decomposing Systems into Modules*, Communications of the ACM (1972).
