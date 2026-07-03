# MODULE 7: CÁC LOẠI TESTING

> **Thời lượng**: 7 ngày | **Độ khó**: ⭐⭐⭐ Nâng cao

## 🎯 Mục tiêu

- ✅ Hiểu và phân biệt các loại testing
- ✅ Biết khi nào áp dụng loại testing nào
- ✅ Thực hiện Smoke, Sanity, Regression Testing
- ✅ Hiểu Functional vs Non-Functional Testing
- ✅ Thực hành Exploratory Testing

---

## 📚 Các loại Testing

**Tổng quan phân loại Testing**

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'18px', 'fontFamily':'Arial'}}}%%
mindmap
  root((Kiểm thử<br/>phần mềm<br/>Software Testing))
    Functional
      Smoke Testing
      Sanity Testing
      Regression Testing
      Integration Testing
      System Testing
      UAT
    Non-Functional
      Performance
        Load
        Stress
        Endurance
      Security
      Usability
      Compatibility
    Khác
      Exploratory
      Ad-hoc
      Re-testing
```

---

### 7.1. Functional Testing

**Functional Testing Flow**

```mermaid
flowchart TD
    Start([New Build]) --> Smoke{Smoke Test<br/>Critical features work?}
    Smoke -->|Pass| Sanity{Sanity Test<br/>Bug fixes work?}
    Smoke -->|Fail| Reject[❌ Reject Build]
    Sanity -->|Pass| Full[🧪 Full Testing<br/>Integration + System]
    Sanity -->|Fail| Reject
    Full --> UAT[👥 UAT<br/>User Acceptance]
    UAT -->|Pass| Release[✅ Ready to Release]
    UAT -->|Fail| Fix[🔧 Fix Issues]
    Fix --> Regression[🔄 Regression Testing]
    Regression --> UAT
    
    style Start fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Smoke fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style Sanity fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style Full fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style UAT fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
    style Release fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px
    style Reject fill:#ffcdd2,stroke:#c62828,stroke-width:2px
```

#### Smoke Testing

**Purpose**: Verify critical functionalities work (Build acceptance test)

```mermaid
graph LR
    A[🔥 Smoke Test] --> B[Can launch app?]
    A --> C[Can login?]
    A --> D[Can access main features?]
    A --> E[Can navigate?]
    
    B --> F{All Pass?}
    C --> F
    D --> F
    E --> F
    
    F -->|Yes| G[✅ Accept Build]
    F -->|No| H[❌ Reject Build]
    
    style A fill:#fff3e0,stroke:#ef6c00,stroke-width:3px
    style G fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style H fill:#ffcdd2,stroke:#c62828,stroke-width:2px
```

**When**: After new build deployed

**Example**: 
- ✓ Can user launch app?
- ✓ Can user login?
- ✓ Can user navigate main features?

**Time**: ⏱️ 15-30 phút

---

#### Sanity Testing
**Purpose**: Quick check after bug fix

**When**: After bug fix or minor changes

**Example**: Bug fixed in checkout → Test only checkout flow

---

#### Regression Testing
**Purpose**: Ensure new changes don't break existing features

```mermaid
flowchart LR
    A[Code Changes<br/>New features/Bug fixes] --> B[Run Regression<br/>Test Suite]
    B --> C{Any test<br/>failed?}
    C -->|Yes| D[❌ New bugs introduced<br/>Fix them!]
    C -->|No| E[✅ No side effects<br/>Safe to proceed]
    
    style A fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style B fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style D fill:#ffcdd2,stroke:#c62828,stroke-width:2px
    style E fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
```

**When**: After any code changes

**Coverage**: All or selected test cases

**Best Practice**: 🤖 Automate regression suite!

---

#### Integration Testing
**Purpose**: Test interaction between modules

**Approaches**:

```mermaid
graph TD
    subgraph "Top-Down"
        A1[Main Module] --> B1[Sub Module 1]
        A1 --> B2[Sub Module 2]
        B1 --> C1[Module 1.1]
    end
    
    subgraph "Bottom-Up"
        C2[Low Level Module] --> B3[Mid Module]
        C3[Low Level Module] --> B3
        B3 --> A2[Main Module]
    end
    
    subgraph "Sandwich"
        A3[Top] --> B4[Middle]
        C4[Bottom] --> B4
    end
    
    style A1 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style A2 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style A3 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
```

---

#### System Testing
**Purpose**: Test complete system end-to-end

🔲 Black box testing của toàn bộ system

---

#### UAT (User Acceptance Testing)
**Purpose**: Validate with actual users

**Performed by**: 👥 End users or stakeholders

**Pass criteria**: Meets business requirements

---

### 7.2. Non-Functional Testing

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'18px', 'fontFamily':'Arial'}}}%%
mindmap
  root((Non-Functional<br/>Testing<br/>Kiểm thử<br/>phi chức năng))
    Performance - Hiệu năng
      Load Testing
      Stress Testing
      Endurance
      Spike Testing
    Security - Bảo mật
      Penetration
      Vulnerability Scan
      Authentication
    Usability - Dễ dùng
      User-friendly
      Navigation
      UI/UX
    Compatibility - Tương thích
      Browser
      OS
      Device
```

#### Performance Testing

```mermaid
graph TD
    A[Performance Testing] --> B[Load Testing<br/>Normal load]
    A --> C[Stress Testing<br/>Beyond capacity]
    A --> D[Endurance Testing<br/>Long duration]
    A --> E[Spike Testing<br/>Sudden increase]
    
    style A fill:#e3f2fd,stroke:#1565c0,stroke-width:3px
    style B fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style C fill:#ffe0b2,stroke:#ef6c00,stroke-width:2px
    style D fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style E fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
```

- **Load Testing**: Behavior under normal load
- **Stress Testing**: Behavior beyond capacity
- **Endurance Testing**: Performance over time
- **Spike Testing**: Sudden traffic increase

#### Security Testing
- 🔒 Penetration testing
- 🛡️ Vulnerability scanning
- 🔐 Authentication testing

#### Usability Testing
- 👤 User-friendliness
- 🧭 Navigation
- 🎨 Look and feel

#### Compatibility Testing
- 🌐 Browser compatibility
- 💻 OS compatibility
- 📱 Device compatibility

---

### 7.3. Other Important Types

#### Exploratory Testing
**Definition**: Simultaneous learning, test design, and execution

**When**: 
- New features (chưa có test cases)
- Find edge cases
- Supplement scripted testing

**Approach**:
- Free-form exploration
- Session-based
- Charter-driven

#### Ad-hoc Testing
**Informal testing without planning**

#### Re-testing
**Test exactly what was failed**

---

## 💡 So sánh

### Smoke vs Sanity vs Regression

| Aspect | Smoke | Sanity | Regression |
|--------|-------|--------|------------|
| Purpose | Build verification | Quick check after fix | Ensure no side effects |
| Coverage | Critical paths | Specific area | Broad |
| Time | 15-30 min | 30-60 min | Hours-Days |
| When | Every build | After bug fix | Major changes |
| Who | Dev/QA | QA | QA |

### Functional vs Non-Functional

| Functional | Non-Functional |
|------------|----------------|
| What system does | How system performs |
| Features, functionality | Performance, security, usability |
| Black box | Both black & gray box |
| Example: Login works | Example: Login in < 2 sec |

---

## 📝 Bài tập

### Bài 1: Identify Testing Type
Cho scenarios sau, xác định loại testing:
1. New build deployed, test major features
2. Payment bug fixed, retest payment
3. New feature added, test all features
4. App crashes with 1000 concurrent users

### Bài 2: Create Smoke Test Suite
Tạo smoke test suite cho e-commerce app (10-15 test cases)

### Bài 3: Exploratory Testing Session
Thực hiện 30-phút exploratory testing session trên website thực tế

---

## 🔗 Liên hệ với Automation

**Automate**:
- ✅ Smoke tests (chạy mỗi build)
- ✅ Regression tests (stable test cases)
- ✅ Sanity tests (critical paths)
- ✅ API tests

**Manual**:
- ❌ Exploratory testing
- ❌ Usability testing  
- ❌ Ad-hoc testing
- ❌ One-time tests

## 📚 Tài liệu tham khảo

**Tìm hiểu thêm về các loại Testing**:
- Search Google: "Phân biệt Smoke Sanity Regression testing"
- Search Google: "Các loại kiểm thử phần mềm"
- Search YouTube: "Types of testing in software"
- Search VIBLO.asia: "Functional testing vs Non-functional"

**Tài liệu ISTQB**: Chapter 2 - Test Levels and Test Types


---

**→ Tiếp theo: [Module 8: Bug Life Cycle và Bug Reporting](./Module-08-Bug-Life-Cycle-va-Bug-Reporting.md)**
