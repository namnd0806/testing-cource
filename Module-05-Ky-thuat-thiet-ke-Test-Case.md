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
graph LR
    A[Invalid<br/>< Min] --- B[Min] --- C[Min+1] --- D[...Valid Range...] --- E[Max-1] --- F[Max] --- G[Invalid<br/>> Max]
    
    style A fill:#ffcdd2,stroke:#c62828,stroke-width:2px
    style B fill:#fff9c4,stroke:#f57f17,stroke-width:3px
    style C fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style D fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style E fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style F fill:#fff9c4,stroke:#f57f17,stroke-width:3px
    style G fill:#ffcdd2,stroke:#c62828,stroke-width:2px
```

**Rule**: Test ở Min, Min+1, Max-1, Max

**Ví dụ**: Age field (18-60)

```mermaid
flowchart TD
    subgraph Invalid["❌ Invalid"]
        A[Age = 17<br/>Min - 1]
        B[Age = 61<br/>Max + 1]
    end
    
    subgraph Boundary["⚠️ Boundaries - Test này!"]
        C[Age = 18<br/>Min]
        D[Age = 60<br/>Max]
    end
    
    subgraph Valid["✅ Valid Range"]
        E[Age = 19<br/>Min + 1]
        F[Age = 30<br/>Middle]
        G[Age = 59<br/>Max - 1]
    end
    
    style A fill:#ffcdd2,stroke:#c62828,stroke-width:2px
    style B fill:#ffcdd2,stroke:#c62828,stroke-width:2px
    style C fill:#fff9c4,stroke:#f57f17,stroke-width:3px
    style D fill:#fff9c4,stroke:#f57f17,stroke-width:3px
    style E fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style F fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style G fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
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
graph TD
    Input[Input Range] --> P1[Partition 1<br/>Invalid]
    Input --> P2[Partition 2<br/>Valid]
    Input --> P3[Partition 3<br/>Invalid]
    
    P1 --> T1[Chọn 1 giá trị<br/>đại diện]
    P2 --> T2[Chọn 1 giá trị<br/>đại diện]
    P3 --> T3[Chọn 1 giá trị<br/>đại diện]
    
    style P1 fill:#ffcdd2,stroke:#c62828,stroke-width:2px
    style P2 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style P3 fill:#ffcdd2,stroke:#c62828,stroke-width:2px
```

**Ví dụ**: Discount based on age

```mermaid
flowchart LR
    subgraph P1["Partition 1: 0-17"]
        A[No discount<br/>Chọn: Age = 10]
    end
    
    subgraph P2["Partition 2: 18-60"]
        B[10% discount<br/>Chọn: Age = 30]
    end
    
    subgraph P3["Partition 3: 61+"]
        C[20% discount<br/>Chọn: Age = 65]
    end
    
    P1 --> P2 --> P3
    
    style P1 fill:#ffebee,stroke:#c62828,stroke-width:2px
    style P2 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style P3 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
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
flowchart TD
    Start([User Login]) --> U{Valid<br/>Username?}
    U -->|Yes| P{Valid<br/>Password?}
    U -->|No| R3[❌ Invalid Username]
    P -->|Yes| R1[✅ Login Success]
    P -->|No| R2[❌ Invalid Password]
    
    style Start fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style R1 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style R2 fill:#ffcdd2,stroke:#c62828,stroke-width:2px
    style R3 fill:#ffcdd2,stroke:#c62828,stroke-width:2px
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
