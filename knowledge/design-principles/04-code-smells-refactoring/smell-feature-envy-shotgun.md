---
title: "Feature Envy & Shotgun Surgery"
slug: "smell-feature-envy-shotgun"
summary: "Feature Envy là mùi code khi một phương thức quan tâm đến dữ liệu của class khác nhiều hơn chính class chứa nó; Shotgun Surgery xảy ra khi một thay đổi nhỏ buộc phải sửa hàng loạt file rải rác vì tri thức nghiệp vụ bị phân mảnh."
difficulty: "intermediate"
depth: "lesson"
read_time: "18 phút đọc"
tags: ['code-smell', 'feature-envy', 'shotgun-surgery', 'refactoring']
domain: "Object-Oriented Design Principles"
module: "Module 04: Code Smells & Refactoring"
prerequisites: ['solid-srp', 'grasp-information-expert']
related: ['smell-god-object', 'refactoring-clean-oop', 'dry-kiss-yagni-oop']
learning_outcomes:
  - Nhận diện được Feature Envy thông qua mức độ lệ thuộc vào getter của đối tượng khác
  - Áp dụng được Move Method để trả hành vi có Feature Envy về đúng Information Expert
  - Nhận diện được Shotgun Surgery và phân biệt rõ với cặp đối xứng Divergent Change
  - Thiết kế được nơi lưu trữ Single Source of Truth để gom quy tắc nghiệp vụ phân mảnh mà không đổi hành vi biên
knowledge_gap: >
  Bỏ qua Feature Envy và Shotgun Surgery khiến logic nghiệp vụ bị đặt sai chỗ và nhân bản khắp nhiều tầng; mỗi lần sửa một quy tắc nhỏ dễ bỏ sót một vài file dẫn đến sai lệch dữ liệu giữa giao diện, hóa đơn và báo cáo.
---

# Feature Envy & Shotgun Surgery

## Vấn đề cần giải quyết

Hai vấn đề phổ biến nhất cho thấy **trách nhiệm đang bị đặt sai chỗ hoặc phân tán sai cách** trong mã nguồn hướng đối tượng là:

- **Hàm nằm ở class `A` nhưng chỉ thao tác trên dữ liệu của class `B`:** Lớp `A` phải gọi hàng loạt getter của `B`, tự tính toán rồi trả kết quả. Khi `B` thêm hoặc đổi một thuộc tính, `A` bị gãy theo.
- **Sửa một quy tắc nghiệp vụ nhỏ phải mở 5–10 file khác nhau:** Ngưỡng tính phí, điều kiện hợp lệ hoặc định dạng dữ liệu bị sao chép rải rác ở Controller, View, Service và Báo cáo; bỏ sót một chỗ là hệ thống cho kết quả mâu thuẫn nhau.

---

## Sau khi học xong

- Nhận diện được Feature Envy thông qua mức độ lệ thuộc vào getter của đối tượng khác
- Áp dụng được Move Method để trả hành vi có Feature Envy về đúng Information Expert
- Nhận diện được Shotgun Surgery và phân biệt rõ với cặp đối xứng Divergent Change
- Thiết kế được nơi lưu trữ Single Source of Truth để gom quy tắc nghiệp vụ phân mảnh mà không đổi hành vi biên

---

## Feature Envy & Shotgun Surgery là gì?

**Feature Envy** là code smell xảy ra khi một phương thức tương tác với dữ liệu và phương thức của một class khác nhiều hơn chính class đang chứa nó. **Shotgun Surgery** là code smell xảy ra khi một thay đổi logic đơn lẻ buộc lập trình viên phải thực hiện nhiều sửa đổi nhỏ rải rác trên nhiều class khác nhau.

Hãy hình dung hai mùi code này qua **bộ phận vận hành của một cửa hàng**: **Feature Envy** giống như nhân viên kho cứ chạy sang bàn thu ngân hỏi giá từng món để tự cộng hóa đơn giúp thu ngân; còn **Shotgun Surgery** giống như việc đổi giờ đóng cửa nhưng quy định cũ lại dán rời ở cửa ra vào, tờ rơi, website và hóa đơn — sửa thiếu một tờ là khách hàng nhận thông tin sai.

---

## Cách hoạt động

### 1. Feature Envy — Di chuyển phương thức về Information Expert

Theo Martin Fowler (*Refactoring*, 1999; 2nd ed., 2018), dấu hiệu kinh điển của Feature Envy là một hàm gọi **liên tiếp 3–5 getter** từ cùng một đối tượng khác rồi thực hiện công thức ngay tại chỗ. Cách chữa mặc định là **Move Method** (và đôi khi **Extract Method** trước nếu chỉ một phần của hàm bị "ghen tị") để đưa logic về đúng [Information Expert](../03-grasp/grasp-information-expert.md).

#### Ví dụ: chuyển logic tính cước bưu kiện từ `ShipmentFeeEstimator` về `Parcel`

**Bài toán:** Hệ thống giao nhận cần tính cước vận chuyển cho một bưu kiện (`Parcel`) dựa trên trọng lượng, có phải hàng dễ vỡ không và có nằm trong nhóm thành viên ưu đãi không. Hiện tại toàn bộ công thức đang nằm ở `ShipmentFeeEstimator`, buộc class này phải moi cả 3 thuộc tính từ `Parcel`.

**Luồng chạy:**

1. Kiểm tra `ShipmentFeeEstimator.estimate(parcel)`: toàn bộ biến đầu vào (`weightKg`, `isFragile`, `isPriorityTier`) đều lấy từ `Parcel`.
2. Di chuyển công thức tính cước vào `Parcel.calculateShippingFee()` (Move Method), nơi dữ liệu nằm ngay trong `this`.
3. `ShipmentFeeEstimator` không còn giữ chi tiết tính cước nội bộ của bưu kiện mà chỉ điều phối hoặc cộng thêm phí tuyến đường bên ngoài nếu có.

```mermaid
sequenceDiagram
    participant Est as ShipmentFeeEstimator
    participant Parcel as Parcel (Information Expert)
    Note over Est,Parcel: Trước Refactor: Estimator gọi 3 getter của Parcel rồi tự nhân chia
    Est->>Parcel: (1) Đánh dấu logic phụ thuộc hoàn toàn dữ liệu Parcel
    Est->>Parcel: (2) Move Method → calculateShippingFee()
    Note over Parcel: (3) Parcel tự tính cước bằng weightKg, isFragile, isPriorityTier
```

**Code trước khi refactor (Feature Envy):**

```typescript
// Parcel.ts & ShipmentFeeEstimator.ts — Trước khi refactor
class LegacyParcel {
  constructor(
    private readonly weightKg: number,
    private readonly fragile: boolean,
    private readonly priorityTier: boolean
  ) {}

  getWeightKg(): number { return this.weightKg; }
  isFragile(): boolean { return this.fragile; }
  isPriorityTier(): boolean { return this.priorityTier; }
}

class LegacyShipmentFeeEstimator {
  // (1) Mọi dữ liệu đều moi từ LegacyParcel — dấu hiệu rõ của Feature Envy
  estimate(parcel: LegacyParcel): number {
    const baseFee = parcel.getWeightKg() * 15_000;
    const discount = parcel.isPriorityTier() ? 0.9 : 1;
    const fragileSurcharge = parcel.isFragile() ? 20_000 : 0;
    return Math.round(baseFee * discount + fragileSurcharge);
  }
}
```

**Code sau khi Move Method:**

```typescript
// Parcel.ts — Sau khi Move Method về đúng Information Expert
class Parcel {
  constructor(
    private readonly weightKg: number,
    private readonly fragile: boolean,
    private readonly priorityTier: boolean
  ) {}

  // (2) Phương thức nằm cạnh dữ liệu nó thao tác
  calculateShippingFee(): number {
    const baseFee = this.weightKg * 15_000;                   // (3) Đọc trực tiếp private state
    const discount = this.priorityTier ? 0.9 : 1;
    const fragileSurcharge = this.fragile ? 20_000 : 0;
    return Math.round(baseFee * discount + fragileSurcharge);
  }
}
```

**Kết quả:** Với bưu kiện nặng `2 kg`, dễ vỡ (`true`), không ưu đãi (`false`), cả code cũ và `parcel.calculateShippingFee()` đều trả về đúng `50_000` — nhưng giờ không còn chỗ nào bên ngoài phải biết cấu trúc thuộc tính của `Parcel`.

---

### 2. Shotgun Surgery — Gom quy tắc phân mảnh về Single Source of Truth

Shotgun Surgery xuất hiện khi **cùng một tri thức nghiệp vụ** (ngưỡng điều kiện, công thức định dạng, hoặc một trường dữ liệu hay thay đổi) bị nhân bản ở nhiều tầng khác nhau.

> [!IMPORTANT]
> Khi refactor Shotgun Surgery, phải giữ **nguyên vẹn điều kiện biên** của hành vi cũ (ví dụ `>` giữ nguyên `>`, không vô tình đổi thành `>=`). Đổi điều kiện biên là thay đổi nghiệp vụ, không còn là refactoring.

```mermaid
graph TD
    subgraph FeatureEnvyZone["Feature Envy: Trách nhiệm đặt nhầm chỗ"]
        Calc["ShipmentFeeEstimator"] -- "Gọi hàng loạt getter" --> Target["Parcel (Information Expert)"]
        Sol1["Giải pháp: Move Method về Parcel"]
        Calc -. "Refactor" .-> Sol1
    end

    subgraph ShotgunSurgeryZone["Shotgun Surgery: 1 thay đổi chạm nhiều class"]
        RuleChange["Đổi ngưỡng gói Team (> 10 thành viên)"]
        RuleChange --> C1["WorkspaceController"]
        RuleChange --> C2["BillingBannerView"]
        RuleChange --> C3["PlanUpgradeService"]
        Sol2["Giải pháp: Gom về SubscriptionPolicy (Single Source of Truth)"]
        C1 -. "Gọi chung" .-> Sol2
        C2 -. "Gọi chung" .-> Sol2
        C3 -. "Gọi chung" .-> Sol2
    end
```

#### Ví dụ: gom quy tắc nâng hạng gói thuê bao về `SubscriptionPolicy`

**Bài toán:** Quy tắc *"Workspace có trên 10 thành viên hoạt động (`activeMembers > 10`) bắt buộc nâng lên gói Team"* đang bị copy ở `WorkspaceController`, `BillingBannerView` và `PlanUpgradeService`. Nếu công ty đổi ngưỡng từ `10` thành `15` hoặc thay đổi theo gói hợp đồng doanh nghiệp, ta phải tìm sửa khắp mọi nơi.

```typescript
// Trước Refactor: Điều kiện > 10 bị phân tán ở nhiều tầng
// WorkspaceController.ts: if (workspace.activeMembers > 10) requireTeamPlan();
// BillingBannerView.ts:   if (workspace.activeMembers > 10) showUpgradeWarning();
// PlanUpgradeService.ts:  if (workspace.activeMembers > 10) chargeTeamTier();

// Sau Refactor: Gom về SubscriptionPolicy (có thể inject cấu hình ngưỡng theo từng tenant)
class SubscriptionPolicy {
  constructor(private readonly maxFreeMembers: number = 10) {}

  requiresTeamPlan(activeMembers: number): boolean {
    return activeMembers > this.maxFreeMembers; // Giữ nguyên tuyệt đối điều kiện biên `>`
  }
}

// Mọi nơi đều gọi qua một hợp đồng duy nhất
const defaultPolicy = new SubscriptionPolicy(10);
const needsUpgrade = defaultPolicy.requiresTeamPlan(11); // true; với 10 vẫn là false
```

**Kết quả:** Với `10` thành viên, `requiresTeamPlan(10)` vẫn trả về `false` đúng như điều kiện `>` ban đầu; khi công ty nâng ngưỡng lên `15`, chỉ cần đổi đúng một giá trị truyền vào `SubscriptionPolicy` là cả Controller, View và Service đều đồng bộ.

---

### 3. Phân biệt Shotgun Surgery và Divergent Change

Martin Fowler đặt hai smell này thành **một cặp đối xứng** — nhầm lẫn hai smell sẽ dẫn đến chọn sai kỹ thuật refactor:

| Tiêu chí | Shotgun Surgery | Divergent Change |
|:---|:---|:---|
| **Biểu hiện** | **1 thay đổi** buộc sửa **N class** khác nhau | **N loại thay đổi** khác nhau cùng sửa **1 class** |
| **Nguyên nhân gốc** | Tri thức bị phân mảnh, sao chép nhiều nơi | Class ôm nhiều trách nhiệm (vi phạm [SRP](../02-solid/solid-srp.md)) |
| **Kỹ thuật chữa** | **Move Method / Move Field** (gom về một chỗ) | **Extract Class** (tách thành nhiều class) |

---

## Ví dụ thực tế

1. **Feature Envy hợp lệ (Strategy / Visitor):** Một `TaxCalculator` hoặc `JsonExporter` đôi khi cần đọc nhiều thuộc tính của `Employee` để xuất báo cáo hoặc tính thuế theo quốc gia — trường hợp này giữ ngoài Entity là có chủ đích để Entity không phụ thuộc vào định dạng JSON hay luật thuế nhiều nước.
2. **Shotgun Surgery ở dữ liệu đầu vào:** Khi thêm một trường `provinceCode` vào địa chỉ khách hàng mà phải mở sửa 6 hàm validate và 4 lớp DTO map tay ở khắp dự án, giải pháp là đóng gói thành Value Object `ShippingAddress` và gom logic kiểm tra vào đúng constructor của Value Object đó.

---

## Khi nào nên và không nên dùng

- **Nên sửa Feature Envy ngay** khi một class dịch vụ chỉ tồn tại để tính toán trên getter của một Entity duy nhất.
- **Nên chấp nhận Feature Envy có kiểm soát** khi tách lớp định dạng/hiển thị (Presenter, ViewModel, Mapper) hoặc tách Strategy biến động để bảo vệ [High Cohesion](../03-grasp/grasp-coupling-cohesion.md) của Entity gốc.
- **Nên sửa Shotgun Surgery** ngay khi thấy mình phải dùng "Find in Files" để cập nhật cùng một quy tắc ở từ 3 nơi trở lên.

---

## Sai lầm thường gặp

### 1. Sửa Shotgun Surgery bằng biến hằng toàn cục tĩnh cứng nhắc

```typescript
// SAI: Gom thành static constant vẫn làm logic so sánh (> hay >=) bị copy ở 4 nơi
class Constants {
  static readonly MAX_FREE_MEMBERS = 10;
}
// Nơi A vẫn viết: count > Constants.MAX_FREE_MEMBERS
// Nơi B viết nhầm: count >= Constants.MAX_FREE_MEMBERS → Lệch nghiệp vụ!
```

**Cách sửa:** Đóng gói **cả quy tắc/hành vi** (`requiresTeamPlan(activeMembers)`) vào Policy/Domain Object, không chỉ gom mỗi con số hằng.

### 2. Chuyển hết mọi hàm có tham số ngoài vào Entity gây phình to Entity

Đẩy cả code format HTML, gửi email hoặc truy vấn DB vào `Parcel` chỉ vì các hàm đó đọc nhiều getter của `Parcel` sẽ tạo ra [God Object](smell-god-object.md). Chỉ di chuyển **nghiệp vụ miền (domain logic)** về Entity; phần hạ tầng và trình bày giữ ở [Pure Fabrication](../03-grasp/grasp-pure-fabrication-indirection.md).

---

## Trade-offs

- **Feature Envy vs Tách tầng:** Di chuyển method vào Entity giúp giảm coupling và tăng đóng gói, nhưng nếu đẩy quá nhiều phép tính phụ thuộc hạ tầng vào Entity sẽ làm Entity phình to.
- **Gom về Single Source of Truth:** Giảm triệt để rủi ro sửa sót khi có thay đổi, nhưng tạo ra một điểm phụ thuộc chung mà nhiều module cùng gọi — đòi hỏi giao diện của Policy đó phải ổn định ([Protected Variations](../03-grasp/grasp-protected-variations.md)).

---

## Lịch sử phát triển

**Feature Envy**, **Shotgun Surgery** và **Divergent Change** được **Kent Beck** và **Martin Fowler** đặt tên trong danh mục 22 Code Smells kinh điển của cuốn *Refactoring: Improving the Design of Existing Code* (1999; bản cập nhật dùng TypeScript/JavaScript năm **2018**). Tư tưởng phía sau Feature Envy gắn trực tiếp với nguyên lý *Tell, Don't Ask* và mẫu [Information Expert](../03-grasp/grasp-information-expert.md) của Craig Larman.

---

## Kết nối hệ thống

- **Kiến thức nền tảng:** [2.1 Single Responsibility Principle](../02-solid/solid-srp.md), [3.2 GRASP: Information Expert](../03-grasp/grasp-information-expert.md).
- **Liên quan trực tiếp:** [1.6 DRY, KISS & YAGNI trong OOP](../01-foundations/dry-kiss-yagni-oop.md), [4.1 The God Object](smell-god-object.md), [4.3 Anemic Domain Model vs Rich Domain Model](smell-anemic-domain.md).
- **Học tiếp theo lộ trình:** [4.3 Anemic Domain Model vs Rich Domain Model](smell-anemic-domain.md), [4.4 Refactoring to Clean OOP](refactoring-clean-oop.md).

---

## Tham khảo

- Martin Fowler — *Refactoring: Improving the Design of Existing Code* (1999; 2nd ed., 2018), Chapter 3: *Feature Envy*, *Shotgun Surgery*, *Divergent Change*.
- Craig Larman — *Applying UML and Patterns* (3rd ed., 2004), *Information Expert*.
