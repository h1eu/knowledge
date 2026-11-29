---
title: "Chiến Lược Refactoring Sang Chuẩn OOP"
slug: "refactoring-clean-oop"
summary: "Refactoring là quá trình cải thiện cấu trúc nội tại của mã nguồn thông qua từng bước nhỏ (micro-steps) có lưới test bảo vệ, giúp đưa code đầy code smell về thiết kế OOP sạch mà không làm thay đổi hành vi bên ngoài."
difficulty: "advanced"
depth: "lesson"
read_time: "18 phút đọc"
tags: ['refactoring', 'clean-code', 'oop', 'design-principles', 'tdd']
domain: "Object-Oriented Design Principles"
module: "Module 04: Code Smells & Refactoring"
prerequisites: ['smell-god-object', 'smell-feature-envy-shotgun', 'smell-anemic-domain']
related: ['solid-srp', 'solid-ocp', 'grasp-coupling-cohesion']
learning_outcomes:
  - Giải thích được định nghĩa chuẩn của Refactoring và nguyên tắc bất biến hành vi bên ngoài
  - Thiết kế được lưới an toàn bằng Characterization Tests trước khi chạm vào legacy code
  - Áp dụng được chuỗi micro-refactoring (Extract Method, Replace Conditional with Polymorphism) theo từng bước kiểm chứng được
  - Biết khi nào nên dừng refactoring và ưu tiên đúng thứ tự xử lý code smell trong production
knowledge_gap: >
  Tái cấu trúc không có lưới test và không đi từng bước nhỏ dễ biến refactoring thành một cuộc viết lại mù quáng (big bang rewrite), vừa phá vỡ hành vi đang chạy ổn định vừa làm Pull Request quá lớn không thể review.
---

# Chiến Lược Refactoring Sang Chuẩn OOP

## Vấn đề cần giải quyết

Khi đối mặt với một đoạn mã cũ vừa dài, vừa rẽ nhánh chằng chịt, lại đang chạy trên môi trường thật, lập trình viên thường mắc phải một trong hai sai lầm:

- **Sợ không dám sửa:** Để mặc code smell phình to thêm vì hễ chạm vào là sợ gãy tính năng đang hoạt động.
- **Đập đi viết lại toàn bộ (Big Bang Rewrite):** Sửa hàng chục file cùng lúc, vừa đổi cấu trúc vừa thêm tính năng mới, không có test bảo vệ — kết quả là mất kiểm soát lỗi hồi quy và phải bỏ dở nhánh code.

Để biến mã nguồn rối thành thiết kế hướng đối tượng sạch mà vẫn giữ hệ thống chạy ổn định mỗi ngày, cần một **chiến lược refactoring kỷ luật**.

---

## Sau khi học xong

- Giải thích được định nghĩa chuẩn của Refactoring và nguyên tắc bất biến hành vi bên ngoài
- Thiết kế được lưới an toàn bằng Characterization Tests trước khi chạm vào legacy code
- Áp dụng được chuỗi micro-refactoring (Extract Method, Replace Conditional with Polymorphism) theo từng bước kiểm chứng được
- Biết khi nào nên dừng refactoring và ưu tiên đúng thứ tự xử lý code smell trong production

---

## Refactoring là gì?

**Refactoring** là quá trình thay đổi cấu trúc bên trong của phần mềm để làm mã nguồn dễ hiểu và rẻ hơn khi sửa đổi, **mà không làm thay đổi hành vi quan sát được từ bên ngoài**.

Hãy hình dung Refactoring giống như **thay hệ thống dây điện âm tường trong một tòa nhà đang vận hành theo từng tầng một**: trước khi đổi bất kỳ đoạn dây nào, kỹ sư đo điện áp đầu ra để đối chiếu; sửa xong một nhánh nhỏ lại kiểm tra đèn vẫn sáng y hệt ban đầu rồi mới khóa chốt và đi tiếp — tuyệt đối không cắt điện toàn tòa nhà để đi lại từ đầu.

> [!IMPORTANT]
> Nếu bạn vừa tái cấu trúc code vừa thêm tính năng mới hoặc sửa một lỗi nghiệp vụ, bạn không còn làm thuần túy Refactoring nữa. Hãy tách **hai việc thành hai commit riêng biệt** ("Two Hats" — Kent Beck).

---

## Cách hoạt động

### 1. Vòng lặp Micro-Refactoring với Safety Net

Mọi đợt refactoring an toàn đều đi theo vòng lặp khép kín gồm lưới test bảo vệ và các bước thay đổi cực nhỏ:

1. **Thiết lập Safety Net (Characterization Tests):** Nếu hệ thống cũ chưa có Unit Test, viết test ghi nhận chính xác output hiện tại của hệ thống đối với các đầu vào điển hình (kể cả khi output đó chưa đẹp).
2. **Thực hiện một micro-step duy nhất:** Đổi tên biến cho rõ nghĩa, tách một đoạn code thành hàm (*Extract Method*), hoặc thay một nhánh `switch` bằng đa hình.
3. **Chạy lại toàn bộ test suite ngay lập tức:** Nếu xanh → commit bước nhỏ; nếu đỏ → hoàn tác (`git checkout` / Ctrl+Z) ngay lập tức thay vì ngồi gỡ rối dây chuyền.

```mermaid
graph TD
    subgraph SafetyNetPhase["Pha 1: Thiết lập Lưới an toàn (Safety Net)"]
        Legacy["Legacy Code cần cải thiện"]
        CharTests["Viết Characterization Tests<br/>(Đóng băng hành vi hiện tại)"]
        AllGreen["Test Suite PASS 100%"]
        Legacy --> CharTests --> AllGreen
    end

    subgraph MicroRefactorLoop["Pha 2: Vòng lặp Micro-Refactoring"]
        SmallStep["1 bước cực nhỏ<br/>(Extract Method / Move / Polymorphism)"]
        RunTest["Chạy lại Test Suite"]
        SmallStep --> RunTest
    end

    subgraph VerificationGate["Cổng kiểm chứng"]
        Pass["Test xanh: Lưu checkpoint & đi tiếp"]
        Fail["Test đỏ: Hoàn tác ngay lập tức"]
    end

    AllGreen --> SmallStep
    RunTest -- "Pass" --> Pass
    RunTest -- "Fail" --> Fail
    Fail -. "Quay về trạng thái xanh gần nhất" .-> SmallStep
    Pass -. "Bước tiếp theo" .-> SmallStep
```

#### Ví dụ: chuỗi micro-refactoring bộ tính hóa đơn thuê xe (`RentalBilling`)

**Bài toán:** Hàm `calculateRentalFee(vehicleType, days, distanceKm)` ban đầu là một hàm dài vừa kiểm tra đầu vào, vừa rẽ nhánh `switch` theo từng loại xe (`SEDAN`, `ELECTRIC`, `VAN`) để tính tiền ngày và phụ phí vượt quãng đường. Ta muốn đưa nó về thiết kế OOP mở rộng được theo [OCP](../02-solid/solid-ocp.md) mà kết quả tính tiền không sai một đồng.

**Luồng chạy (3 bước liên tiếp):**

1. **Bước 1 (Safety Net):** Viết Characterization Test cố định đầu ra cho 3 loại xe (`SEDAN`, `ELECTRIC`, `VAN`) trước khi sửa code.
2. **Bước 2 (Extract Method):** Tách phần kiểm tra đầu vào hợp lệ ra hàm riêng để làm sạch luồng chính của hàm tính tiền.
3. **Bước 3 (Replace Conditional with Polymorphism):** Thay khối `switch (vehicleType)` bằng giao diện `VehiclePricingStrategy` và các lớp chiến lược tương ứng cho từng loại xe, giúp thêm loại xe mới không cần sửa hàm tính hóa đơn.

```mermaid
sequenceDiagram
    participant Test as Characterization Test
    participant Bill as RentalBilling
    participant Strat as VehiclePricingStrategy
    Test->>Bill: (1) Khóa hành vi đầu ra cho SEDAN, ELECTRIC, VAN
    Bill->>Bill: (2) Extract Method: assertValidInput(days, distanceKm)
    Bill->>Strat: (3) Ủy thác tính tiền: strategy.computeFee(days, distanceKm)
    Strat-->>Test: Kết quả khớp 100% trước và sau refactor
```

**Code trước khi refactor (Hàm dài + `switch` cứng):**

```typescript
// LegacyRentalBilling.ts — Rẽ nhánh cứng theo loại xe, khó thêm loại mới
type VehicleType = 'SEDAN' | 'ELECTRIC' | 'VAN';

function calculateLegacyRentalFee(type: VehicleType, days: number, distanceKm: number): number {
  if (days <= 0 || distanceKm < 0) throw new Error('Thông số thuê xe không hợp lệ');

  switch (type) {
    case 'SEDAN': {
      const base = days * 800_000;
      const extraKm = Math.max(0, distanceKm - days * 150) * 5_000;
      return base + extraKm;
    }
    case 'ELECTRIC': {
      const base = days * 950_000;
      const chargingFlatFee = 50_000;
      return base + chargingFlatFee;
    }
    case 'VAN': {
      const base = days * 1_200_000;
      const cargoInsurance = days * 100_000;
      return base + cargoInsurance;
    }
  }
}
```

**Code sau chuỗi micro-refactoring:**

```typescript
// RentalBilling.ts — Bước 1: giữ test cố định hành vi cũ; Bước 2 & 3: tách validate + đa hình hóa chiến lược giá
interface VehiclePricingStrategy {
  computeFee(days: number, distanceKm: number): number;
}

class SedanPricing implements VehiclePricingStrategy {
  computeFee(days: number, distanceKm: number): number {
    const base = days * 800_000;
    const extraKm = Math.max(0, distanceKm - days * 150) * 5_000;
    return base + extraKm;
  }
}

class ElectricPricing implements VehiclePricingStrategy {
  computeFee(days: number): number {
    return days * 950_000 + 50_000;
  }
}

class VanPricing implements VehiclePricingStrategy {
  computeFee(days: number): number {
    return days * 1_200_000 + days * 100_000;
  }
}

class RentalBilling {
  constructor(private readonly strategies: Record<VehicleType, VehiclePricingStrategy>) {}

  calculateFee(type: VehicleType, days: number, distanceKm: number): number {
    this.assertValidInput(days, distanceKm);                   // (2) Extract Method tách phần validate
    const strategy = this.strategies[type];
    return strategy.computeFee(days, distanceKm);              // (3) Đa hình thay cho switch
  }

  private assertValidInput(days: number, distanceKm: number): void {
    if (days <= 0 || distanceKm < 0) throw new Error('Thông số thuê xe không hợp lệ');
  }
}

// (1) Characterization Test cố định hành vi trước và sau khi refactor
const billing = new RentalBilling({
  SEDAN: new SedanPricing(),
  ELECTRIC: new ElectricPricing(),
  VAN: new VanPricing(),
});
console.assert(billing.calculateFee('SEDAN', 2, 350) === calculateLegacyRentalFee('SEDAN', 2, 350));
```

**Kết quả:** Chạy test so sánh `calculateLegacyRentalFee('SEDAN', 2, 350)` và `billing.calculateFee('SEDAN', 2, 350)` đều trả về `1_850_000`; với `'ELECTRIC', 2, 100` đều trả về `1_950_000`. Khi thêm loại xe `'SUV'`, ta chỉ viết thêm `SuvPricing implements VehiclePricingStrategy` mà không sửa hàm `calculateFee`.

---

### 2. Thứ tự ưu tiên xử lý Code Smell trong thực tế

Không phải code smell nào cũng đáng bỏ thời gian refactor ngay. Ưu tiên theo **tần suất thay đổi (churn)** và **mức độ lan truyền rủi ro**:

| Mức ưu tiên | Code Smell | Kỹ thuật ưu tiên | Lý do |
|:---|:---|:---|:---|
| **1 — Khẩn cấp** | [God Object](smell-god-object.md) đang bị mọi team sửa chung | Extract Class + Delegation `@deprecated` | Giảm xung đột & tách luồng phát triển song song |
| **2 — Cao** | [Shotgun Surgery](smell-feature-envy-shotgun.md) trên quy tắc hay thay đổi | Gom về Policy / Single Source of Truth | Tránh sửa thiếu chỗ gây lệch dữ liệu |
| **3 — Trung bình** | [Feature Envy](smell-feature-envy-shotgun.md) & `switch` lặp lại nhiều nơi | Move Method / Replace Conditional with Polymorphism | Đưa hành vi về đúng Information Expert |
| **4 — Thấp** | Long Method ở vùng code ổn định ít khi đụng tới | Extract Method khi có task mới đi ngang qua | Áp dụng "Boy Scout Rule" — chỉ dọn nơi mình chạm vào |

---

## Ví dụ thực tế

1. **Quy tắc Hướng đạo sinh (Boy Scout Rule):** Khi nhận một ticket thêm tùy chọn giảm giá cho xe điện, chỉ refactor hàm `calculateRentalFee` liên quan trực tiếp thay vì dừng sprint để refactor toàn bộ module thanh toán không liên quan.
2. **Strangler Fig Pattern ở cấp kiến trúc:** Khi thay thế một module legacy quá lớn, đặt lớp điều hướng mới phía trước và chuyển dần từng đường API từ module cũ sang module mới trong nhiều tuần thay vì cắt đứt một lần.

---

## Khi nào nên và không nên dùng

- **Nên refactor** ngay trước khi thêm tính năng mới vào một đoạn code rối (*"Make the change easy, then make the easy change"* — Kent Beck), hoặc ngay sau khi tính năng vừa chạy xanh test.
- **Không nên refactor** vào đoạn code sắp bị xóa/thay thế hoàn toàn trong vài tuần tới, hoặc vào đoạn code đang ổn định không ai cần sửa mà lại chưa có bất kỳ lưới test nào nếu chi phí viết test cao hơn lợi ích mang lại.

---

## Sai lầm thường gặp

> [!WARNING]
> 1. **Đội hai chiếc mũ cùng lúc:** Vừa tách class vừa âm thầm "sửa luôn cho đúng" một điều kiện biên (`>` thành `>=`) làm Characterization Test báo sai lệch không rõ nguyên nhân.
> 2. **Refactor không có test:** Tự tin *"chỉ dời hàm đi chỗ khác thôi mà"* nhưng lại làm rớt một tác dụng phụ ngầm (side effect) bên trong hàm cũ.
> 3. **Over-refactoring:** Áp dụng mọi pattern (Factory, Strategy, Observer) cho một đoạn code chỉ có 20 dòng ổn định, làm hệ thống khó đọc hơn bản gốc ([YAGNI](../01-foundations/dry-kiss-yagni-oop.md)).

---

## Trade-offs

- **Chi phí ngắn hạn cho tốc độ dài hạn:** Viết Characterization Test và chia nhỏ commit khiến task hiện tại chậm hơn một chút, nhưng giúp mọi thay đổi tiếp theo ở vùng code đó nhanh và ít bug hơn rõ rệt.
- **Ranh giới "đủ sạch":** Refactoring là quá trình tiệm cận chứ không phải tìm sự hoàn hảo tuyệt đối — dừng lại ngay khi đoạn code đã đủ rõ ràng cho task hiện tại.

---

## Lịch sử phát triển

Thuật ngữ **Refactoring** được **William Opdyke** nghiên cứu trong luận án tiến sĩ năm **1992** và được **Martin Fowler** cùng **Kent Beck** hệ thống hóa thành danh mục các kỹ thuật vi bước trong cuốn *Refactoring: Improving the Design of Existing Code* (**1999**; bản **2nd ed., 2018** chuyển toàn bộ ví dụ từ Java sang JavaScript). Đến năm **2004**, **Michael Feathers** bổ sung bộ công cụ thực chiến cho hệ thống thiếu test trong *Working Effectively with Legacy Code*.

---

## Kết nối hệ thống

- **Kiến thức nền tảng:** [4.1 The God Object](smell-god-object.md), [4.2 Feature Envy & Shotgun Surgery](smell-feature-envy-shotgun.md), [4.3 Anemic Domain Model vs Rich Domain Model](smell-anemic-domain.md).
- **Liên quan trực tiếp:** [2.1 Single Responsibility Principle](../02-solid/solid-srp.md), [2.2 Open/Closed Principle](../02-solid/solid-ocp.md), [3.5 GRASP: Low Coupling & High Cohesion](../03-grasp/grasp-coupling-cohesion.md).
- **Tổng quan toàn bộ lộ trình:** [1.1 Bản chất OOP & Chi phí thay đổi](../01-foundations/oodp-essence.md).

---

## Tham khảo

- Martin Fowler — *Refactoring: Improving the Design of Existing Code* (1999; 2nd ed., 2018).
- Michael C. Feathers — *Working Effectively with Legacy Code* (2004), *Characterization Tests*.
- Joshua Kerievsky — *Refactoring to Patterns* (2004).
