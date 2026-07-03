# MODULE 4: PHÂN TÍCH REQUIREMENTS

> **Thời lượng**: 5 ngày | **Độ khó**: ⭐⭐⭐ Trung bình - Nâng cao

## 🎯 Mục tiêu Module

- ✅ Hiểu các loại requirements documents
- ✅ Phân tích BRD, SRS, User Story
- ✅ Viết Acceptance Criteria
- ✅ Identify testable requirements
- ✅ Tạo Requirements Traceability Matrix (RTM)

---

## 📚 Kiến thức cần học

### 4.1. Các loại Requirements Documents

**Hierarchy của Requirements Documents**

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'20px', 'fontFamily':'Arial'}}}%%
graph TD
    A["📋 BRD<br/>Yêu cầu nghiệp vụ<br/>Business Requirements"] --> B["📄 FRS/SRS<br/>Đặc tả chức năng<br/>Functional Requirements"]
    B --> C["📝 User Story<br/>Câu chuyện người dùng<br/>Định dạng Agile"]
    C --> D["✅ Acceptance Criteria<br/>Tiêu chí chấp nhận<br/>Điều kiện test"]
    D --> E["🧪 Test Cases<br/>Các ca kiểm thử<br/>Chi tiết từng test"]
    
    style A fill:#d9eeff,stroke:#1565c0,stroke-width:4px,color:#000
    style B fill:#f0dff5,stroke:#6a1b9a,stroke-width:3px,color:#000
    style C fill:#ffe5cc,stroke:#ef6c00,stroke-width:3px,color:#000
    style D fill:#fff8dd,stroke:#f57f17,stroke-width:3px,color:#000
    style E fill:#d4f1d4,stroke:#2e7d32,stroke-width:3px,color:#000
```

**So sánh các loại documents**:

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'18px', 'fontFamily':'Arial'}}}%%
flowchart LR
    subgraph BRD["📋 BRD - Yêu cầu nghiệp vụ"]
        B1["Mục tiêu cấp cao"]
        B2["Nhu cầu stakeholder"]
        B3["Mục tiêu kinh doanh"]
    end
    
    subgraph SRS["📄 SRS/FRS - Đặc tả phần mềm"]
        S1["Chi tiết chức năng"]
        S2["Đặc tả kỹ thuật"]
        S3["Hành vi hệ thống"]
    end
    
    subgraph US["📝 User Story - Agile"]
        U1["Vai trò người dùng..."]
        U2["Tôi muốn..."]
        U3["Để mà..."]
    end
    
    BRD --> SRS
    SRS --> US
    
    style BRD fill:#d9eeff,stroke:#1565c0,stroke-width:3px
    style SRS fill:#f0dff5,stroke:#6a1b9a,stroke-width:3px
    style US fill:#ffe5cc,stroke:#ef6c00,stroke-width:3px
```

#### BRD (Business Requirements Document)
- 🎯 High-level business goals
- 👥 Stakeholder requirements
- 💼 Business objectives

**Example**: "Increase online sales by 30% in Q2"

#### FRS/SRS (Functional/Software Requirements Specification)
- 📝 Detailed functional requirements
- 🔧 Technical specifications
- ⚙️ System behavior

**Example**: "System shall allow users to filter products by price range $0-$10,000"

#### User Story (Agile)

**Format**: 
```
As a [role], 
I want [feature], 
So that [benefit]
```

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'20px', 'fontFamily':'Arial'}}}%%
flowchart TD
    A["👤 Là một<br/>As a<br/>Vai trò"] --> B["🎯 Tôi muốn<br/>I want<br/>Tính năng"]
    B --> C["✨ Để mà<br/>So that<br/>Lợi ích"]
    
    style A fill:#d9eeff,stroke:#1565c0,stroke-width:3px,color:#000
    style B fill:#fff8dd,stroke:#f57f17,stroke-width:3px,color:#000
    style C fill:#d9f3d9,stroke:#2e7d32,stroke-width:3px,color:#000
```

**Example**:
```
As a customer,
I want to search products by category,
So that I can find items quickly
```

---

### 4.2. Acceptance Criteria

**Definition**: Conditions that must be met for feature to be accepted.

**Given-When-Then Format**:

```mermaid
flowchart TD
    A[📌 Given<br/>Initial Context] --> B[⚡ When<br/>Action Performed]
    B --> C[✅ Then<br/>Expected Result]
    
    style A fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style B fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style C fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
```

**Format**:
```
Given: User is on homepage
When: User enters "laptop" in search box
Then: System displays laptops matching the keyword
```

**Acceptance Criteria Flow**:

```mermaid
graph TD
    US[User Story] --> AC1[AC 1: Happy Path]
    US --> AC2[AC 2: Error Cases]
    US --> AC3[AC 3: Edge Cases]
    US --> AC4[AC 4: Validations]
    
    AC1 --> TC[Test Cases]
    AC2 --> TC
    AC3 --> TC
    AC4 --> TC
    
    style US fill:#e3f2fd,stroke:#1565c0,stroke-width:3px
    style AC1 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style AC2 fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style AC3 fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style AC4 fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
    style TC fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

---

### 4.3. Requirements Analysis Techniques

**Requirements Analysis Process**

```mermaid
flowchart TD
    Start([Receive Requirements]) --> Read[📖 Read & Understand]
    Read --> Check{Complete?<br/>Consistent?<br/>Testable?}
    Check -->|No| Question[❓ Ask Questions<br/>Clarify]
    Question --> Read
    Check -->|Yes| Analyze[🔍 Analyze]
    
    Analyze --> Scenarios[📝 Identify<br/>Test Scenarios]
    Scenarios --> RTM[📊 Create RTM<br/>Traceability Matrix]
    RTM --> Review[👥 Review with Team]
    Review --> Done([✅ Ready for<br/>Test Design])
    
    style Start fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Check fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style Question fill:#ffccbc,stroke:#d84315,stroke-width:2px
    style Analyze fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
    style RTM fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style Done fill:#a5d6a7,stroke:#2e7d32,stroke-width:3px
```

**Key Activities**:

1. **Review Requirements**
   - ✓ Check completeness
   - ✓ Check consistency
   - ✓ Check testability

2. **Ask Questions**
   - ❓ What if scenarios
   - ⚠️ Edge cases
   - ❌ Error handling

3. **Create RTM** (Requirements Traceability Matrix)
   - 🔗 Map requirements to test cases
   - 📊 Ensure coverage

**RTM Structure**:

```mermaid
graph LR
    R1[REQ-001] --> TC1[TC-001]
    R1 --> TC2[TC-002]
    R2[REQ-002] --> TC3[TC-003]
    R2 --> TC4[TC-004]
    R3[REQ-003] --> TC5[TC-005]
    
    TC1 --> Status1[✅ Pass]
    TC2 --> Status2[✅ Pass]
    TC3 --> Status3[❌ Fail]
    TC4 --> Status4[⏳ Blocked]
    TC5 --> Status5[✅ Pass]
    
    style R1 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style R2 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style R3 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Status1 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style Status2 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style Status3 fill:#ffcdd2,stroke:#c62828,stroke-width:2px
    style Status4 fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style Status5 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
```

---

## 💡 Ví dụ

**User Story → Test Scenarios Flow**

```mermaid
flowchart TD
    US[📝 User Story:<br/>Login Feature] --> AC[✅ Acceptance Criteria]
    
    AC --> AC1[1. Valid credentials]
    AC --> AC2[2. Invalid credentials]
    AC --> AC3[3. Account locked]
    AC --> AC4[4. Remember me]
    AC --> AC5[5. Forgot password]
    
    AC1 --> TC1[TC001: Valid login]
    AC2 --> TC2[TC002: Invalid email]
    AC2 --> TC3[TC003: Invalid password]
    AC3 --> TC4[TC004: 3 failed attempts]
    AC4 --> TC5[TC005: Remember me]
    AC5 --> TC6[TC006: Forgot password]
    
    style US fill:#e3f2fd,stroke:#1565c0,stroke-width:3px
    style AC fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style TC1 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style TC2 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style TC3 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style TC4 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style TC5 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style TC6 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
```

**User Story**: Login Feature
```
As a registered user,
I want to login with email and password,
So that I can access my account
```

**Acceptance Criteria**:
1. ✅ User can login with valid credentials
2. ❌ Error message shown for invalid credentials
3. 🔒 Account locked after 3 failed attempts
4. 💾 "Remember me" option available
5. 🔑 "Forgot password" link visible

**Test Scenarios** derived:
- TC001: Login with valid email & password
- TC002: Login with invalid email
- TC003: Login with invalid password
- TC004: Login after 3 failed attempts
- TC005: Remember me functionality
- TC006: Forgot password flow

---

## 📝 Bài tập

1. Phân tích 1 User Story thực tế
2. Viết Acceptance Criteria
3. Derive test scenarios
4. Tạo RTM cho 1 feature

**Project thực hành**: E-commerce "Add to Cart" feature

---

## 🔗 Liên hệ với Automation

- Clear acceptance criteria → Clear automation test cases
- RTM helps prioritize automation
- User stories guide BDD (Behavior Driven Development)

## 📚 Tài liệu tham khảo

**Tìm hiểu thêm về phân tích Requirements**:
- Search Google: "Phân tích yêu cầu phần mềm"
- Search Google: "User Story là gì"
- Search YouTube: "Requirements analysis testing"
- Search VIBLO.asia: "BRD SRS FRS"

**Tài liệu ISTQB**: Chapter 4 - Test Analysis and Design


---

**→ Tiếp theo: [Module 5: Kỹ thuật thiết kế Test Case](./Module-05-Ky-thuat-thiet-ke-Test-Case.md)**
