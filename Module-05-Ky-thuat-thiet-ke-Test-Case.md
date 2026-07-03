# MODULE 5: KỸ THUẬT THIẾT KẾ TEST CASE

> **Thời lượng**: 7 ngày | **Độ khó**: ⭐⭐⭐ Nâng cao

## 🎯 Mục tiêu Module

- ✅ Áp dụng Boundary Value Analysis (BVA)
- ✅ Áp dụng Equivalence Partitioning (EP)
- ✅ Áp dụng Decision Table Testing
- ✅ Áp dụng State Transition Testing
- ✅ Áp dụng Error Guessing
- ✅ Kết hợp nhiều techniques để tối ưu test cases

---

## 📚 Các kỹ thuật thiết kế

### 5.1. Boundary Value Analysis (BVA)

**Concept**: Test ở các giá trị biên (boundary values) vì bugs thường xảy ra ở đây.

**BVA Visualization**

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'20px', 'fontFamily':'Arial'}}}%%
graph LR
    A["Không hợp lệ<br/>< Min"] --- B["Min<br/>⭐ Biên"] --- C["Min+1"] --- D["...Vùng hợp lệ..."] --- E["Max-1"] --- F["Max<br/>⭐ Biên"] --- G["Không hợp lệ<br/>> Max"]
    
    style A fill:#ffdddd,stroke:#c62828,stroke-width:3px,color:#000
    style B fill:#fff8dd,stroke:#f57f17,stroke-width:4px,color:#000
    style C fill:#d9f3d9,stroke:#2e7d32,stroke-width:2px,color:#000
    style D fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#000
    style E fill:#d9f3d9,stroke:#2e7d32,stroke-width:2px,color:#000
    style F fill:#fff8dd,stroke:#f57f17,stroke-width:4px,color:#000
    style G fill:#ffdddd,stroke:#c62828,stroke-width:3px,color:#000
```

**Rule**: Test ở Min, Min+1, Max-1, Max

**Ví dụ**: Age field (18-60)

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'18px', 'fontFamily':'Arial'}}}%%
flowchart TD
    subgraph Invalid["❌ Không hợp lệ"]
        A["Tuổi = 17<br/>Min - 1"]
        B["Tuổi = 61<br/>Max + 1"]
    end
    
    subgraph Boundary["⚠️ Giá trị biên - Test ở đây!"]
        C["Tuổi = 18<br/>Min"]
        D["Tuổi = 60<br/>Max"]
    end
    
    subgraph Valid["✅ Vùng hợp lệ"]
        E["Tuổi = 19<br/>Min + 1"]
        F["Tuổi = 30<br/>Giữa"]
        G["Tuổi = 59<br/>Max - 1"]
    end
    
    style A fill:#ffdddd,stroke:#c62828,stroke-width:3px,color:#000
    style B fill:#ffdddd,stroke:#c62828,stroke-width:3px,color:#000
    style C fill:#fff8dd,stroke:#f57f17,stroke-width:4px,color:#000
    style D fill:#fff8dd,stroke:#f57f17,stroke-width:4px,color:#000
    style E fill:#d9f3d9,stroke:#2e7d32,stroke-width:2px,color:#000
    style F fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#000
    style G fill:#d9f3d9,stroke:#2e7d32,stroke-width:2px,color:#000
```

**Test cases**:
- TC1: Age = 17 (invalid - Min-1)
- TC2: Age = 18 (valid - Min) ⭐ Boundary
- TC3: Age = 19 (valid - Min+1)
- TC4: Age = 59 (valid - Max-1)
- TC5: Age = 60 (valid - Max) ⭐ Boundary
- TC6: Age = 61 (invalid - Max+1)

---

### 5.2. Equivalence Partitioning (EP)

**Concept**: Chia input thành các partitions có behavior giống nhau.

**EP Visualization**

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'20px', 'fontFamily':'Arial'}}}%%
graph TD
    Input["Vùng giá trị đầu vào"] --> P1["Phân vùng 1<br/>Không hợp lệ"]
    Input --> P2["Phân vùng 2<br/>Hợp lệ"]
    Input --> P3["Phân vùng 3<br/>Không hợp lệ"]
    
    P1 --> T1["Chọn 1 giá trị<br/>đại diện"]
    P2 --> T2["Chọn 1 giá trị<br/>đại diện"]
    P3 --> T3["Chọn 1 giá trị<br/>đại diện"]
    
    style P1 fill:#ffdddd,stroke:#c62828,stroke-width:3px,color:#000
    style P2 fill:#d9f3d9,stroke:#2e7d32,stroke-width:3px,color:#000
    style P3 fill:#ffdddd,stroke:#c62828,stroke-width:3px,color:#000
```

**Ví dụ**: Discount based on age

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'18px', 'fontFamily':'Arial'}}}%%
flowchart LR
    subgraph P1["Phân vùng 1: 0-17 tuổi"]
        A["Không giảm giá<br/>Chọn: Tuổi = 10"]
    end
    
    subgraph P2["Phân vùng 2: 18-60 tuổi"]
        B["Giảm 10%<br/>Chọn: Tuổi = 30"]
    end
    
    subgraph P3["Phân vùng 3: 61+ tuổi"]
        C["Giảm 20%<br/>Chọn: Tuổi = 65"]
    end
    
    P1 --> P2 --> P3
    
    style P1 fill:#ffe8e8,stroke:#c62828,stroke-width:3px
    style P2 fill:#d4f1d4,stroke:#2e7d32,stroke-width:3px
    style P3 fill:#d9eeff,stroke:#1565c0,stroke-width:3px
```

**Test cases** (chọn 1 giá trị đại diện mỗi partition):
- TC1: Age = 10 (partition 1 - No discount)
- TC2: Age = 30 (partition 2 - 10% discount)
- TC3: Age = 65 (partition 3 - 20% discount)

---

### 5.3. Decision Table Testing

**Concept**: Test combinations của conditions.

**Ví dụ**: Login logic

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'20px', 'fontFamily':'Arial'}}}%%
flowchart TD
    Start(["Người dùng Login"]) --> U{"Username<br/>hợp lệ?"}
    U -->|Có| P{"Password<br/>hợp lệ?"}
    U -->|Không| R3["❌ Username<br/>không hợp lệ"]
    P -->|Có| R1["✅ Login<br/>thành công"]
    P -->|Không| R2["❌ Password<br/>không đúng"]
    
    style Start fill:#d9eeff,stroke:#1565c0,stroke-width:3px,color:#000
    style R1 fill:#d9f3d9,stroke:#2e7d32,stroke-width:3px,color:#000
    style R2 fill:#ffdddd,stroke:#c62828,stroke-width:3px,color:#000
    style R3 fill:#ffdddd,stroke:#c62828,stroke-width:3px,color:#000
```

**Decision Table**:

| Condition | TC1 | TC2 | TC3 | TC4 |
|-----------|-----|-----|-----|-----|
| Valid Username | Yes | Yes | No | No |
| Valid Password | Yes | No | Yes | No |
| **Result** | **✅ Login Success** | **❌ Invalid Password** | **❌ Invalid Username** | **❌ Both Invalid** |

---

### 5.4. State Transition Testing

**Concept**: Test các transitions giữa các states.

**Ví dụ**: Order Status

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Pending: Submit
    Pending --> Confirmed: Approve
    Confirmed --> Shipped: Ship
    Shipped --> Delivered: Deliver
    Delivered --> [*]
    
    Pending --> Cancelled: Cancel
    Confirmed --> Cancelled: Cancel
    Cancelled --> [*]
```

**Test cases**:
- ✓ Test valid transitions: New → Pending → Confirmed → Shipped → Delivered
- ✓ Test cancel transitions: Pending → Cancelled
- ✗ Test invalid transitions: New → Shipped (should fail)

---

### 5.5. Error Guessing

**Concept**: Dựa vào experience để guess lỗi có thể xảy ra.

```mermaid
mindmap
  root((Error<br/>Guessing))
    Input Errors
      Empty fields
      Null values
      Special chars
    Boundary Errors
      Very long strings
      Negative numbers
      Zero values
    Security
      SQL injection
      XSS attacks
      Script injection
    Format Errors
      Invalid email
      Wrong date format
      Invalid phone
```

**Common errors**:
- ✗ Empty fields
- ✗ Special characters (!@#$%^&*)
- ✗ Very long strings (> 255 chars)
- ✗ SQL injection attempts (`' OR '1'='1`)
- ✗ XSS attacks (`<script>alert('XSS')</script>`)

---

## 💡 Ví dụ thực tế

**Feature**: Password field (8-20 characters, must have uppercase, lowercase, number)

**BVA**:
- Length: 7, 8, 9, 19, 20, 21

**EP**:
- Valid partition: 8-20 chars với uppercase, lowercase, number
- Invalid partitions: Too short, too long, missing uppercase, missing lowercase, missing number

**Error Guessing**:
- Empty password
- Only spaces
- Special characters (!@#$%)
- Unicode characters
- SQL injection strings

---

## 📝 Bài tập

### Bài 1: BVA Exercise
**Scenario**: Discount coupon field accepts 6-digit codes
- Áp dụng BVA
- List test cases

### Bài 2: EP + BVA Combined
**Scenario**: Shipping cost calculation
- Free shipping: > $100
- $10 shipping: $50-$100
- $20 shipping: < $50
- Design test cases

### Bài 3: Decision Table
**Scenario**: Account creation
- Conditions: Valid email, Valid password, Terms accepted
- Create decision table

### Bài 4: State Transition
**Scenario**: ATM states
- Card inserted → PIN entered → Transaction → Card ejected
- Design test cases for all transitions

---

## 📚 Tài liệu tham khảo

**Tìm hiểu thêm về Test Design Techniques**:
- Search Google: "Boundary Value Analysis là gì"
- Search Google: "Equivalence Partitioning"
- Search YouTube: "Kỹ thuật thiết kế test case"
- Search VIBLO.asia: "Test case design techniques"

**Tài liệu ISTQB**: Chapter 4 - Black-box Test Techniques

---

## 🔗 Liên hệ với Automation

**Data-driven testing**:
```java
@Test(dataProvider = "boundaryValues")
public void testAge(int age, boolean expected) {
    boolean result = validator.isValidAge(age);
    assertEquals(result, expected);
}

@DataProvider
public Object[][] boundaryValues() {
    return new Object[][] {
        {17, false}, // Min - 1
        {18, true},  // Min
        {19, true},  // Min + 1
        {60, true},  // Max
        {61, false}  // Max + 1
    };
}
```

**→ Tiếp theo: [Module 6: Thiết kế Test Scenario và Test Case](./Module-06-Thiet-ke-Test-Scenario-va-Test-Case.md)**
