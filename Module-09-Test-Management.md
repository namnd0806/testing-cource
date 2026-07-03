# MODULE 9: TEST MANAGEMENT

> **Thời lượng**: 5 ngày | **Độ khó**: ⭐⭐⭐ Nâng cao

## 🎯 Mục tiêu

- ✅ Viết Test Plan chuyên nghiệp
- ✅ Quản lý Test Execution
- ✅ Tạo Requirements Traceability Matrix (RTM)
- ✅ Viết Test Summary Report
- ✅ Hiểu Test Metrics và KPIs

---

## 📚 Kiến thức cần học

### 9.1. Test Plan

**Test Management Process**

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'20px', 'fontFamily':'Arial'}}}%%
flowchart TD
    A["📋 LẬP KẾ HOẠCH<br/>Test Planning"] --> B["✍️ PHÁT TRIỂN<br/>TEST CASE<br/>Test Case Dev"]
    B --> C["⚙️ CHUẨN BỊ<br/>MÔI TRƯỜNG<br/>Environment Setup"]
    C --> D["🧪 THỰC THI<br/>TEST<br/>Test Execution"]
    D --> E["📊 THEO DÕI<br/>LỖI<br/>Defect Tracking"]
    E --> F["🔄 TEST LẠI &<br/>REGRESSION<br/>Retest & Regression"]
    F --> G["📈 BÁO CÁO<br/>TEST<br/>Test Reporting"]
    G --> H["✅ KẾT THÚC<br/>TEST<br/>Test Closure"]
    
    style A fill:#d9eeff,stroke:#1565c0,stroke-width:4px,color:#000
    style B fill:#f0dff5,stroke:#6a1b9a,stroke-width:3px,color:#000
    style C fill:#ffe5cc,stroke:#ef6c00,stroke-width:3px,color:#000
    style D fill:#fff8dd,stroke:#f57f17,stroke-width:3px,color:#000
    style E fill:#ffd9cc,stroke:#d84315,stroke-width:3px,color:#000
    style F fill:#ffe5cc,stroke:#ef6c00,stroke-width:3px,color:#000
    style G fill:#d9f3d9,stroke:#2e7d32,stroke-width:3px,color:#000
    style H fill:#b3e6b3,stroke:#2e7d32,stroke-width:4px,color:#000
```

**Definition**: Document mô tả scope, approach, resources, và schedule của testing activities.

**Test Plan Components**:

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'18px', 'fontFamily':'Arial'}}}%%
mindmap
  root((Test Plan))
    Phạm vi
      Mục test
      Tính năng test
      Tính năng KHÔNG test
    Cách tiếp cận
      Manual Testing
      Chiến lược Automation
      Công cụ
    Nguồn lực
      Thành viên
      Phần cứng
      Phần mềm
    Lịch trình
      Timeline
      Milestones
      Dependencies
    Tiêu chí
      Entry Criteria
      Exit Criteria
      Suspension Criteria
    Rủi ro
      Rủi ro kỹ thuật
      Rủi ro nguồn lực
      Kế hoạch giảm thiểu
```

**Test Plan gồm**:
1. 🆔 **Test Plan ID** và Version
2. 📖 **Introduction**: Overview của project
3. 🎯 **Test Items**: Cái gì sẽ được test
4. ✅ **Features to be Tested**: Features nào test
5. ❌ **Features NOT to be Tested**: Features nào skip
6. 🛠️ **Test Approach**: Strategy (manual, automation, tools)
7. 🚪 **Entry Criteria**: Điều kiện để bắt đầu testing
8. 🏁 **Exit Criteria**: Điều kiện để kết thúc testing
9. 📦 **Test Deliverables**: Test cases, reports, bugs
10. 💻 **Test Environment**: Hardware, software, network
11. 📅 **Schedule**: Timeline
12. ⚠️ **Risks and Mitigations**: Risks có thể xảy ra
13. ✍️ **Approvals**: Sign-off từ stakeholders

**Entry & Exit Criteria**:

```mermaid
flowchart LR
    subgraph Entry["🚪 Entry Criteria"]
        E1[✓ Build deployed]
        E2[✓ Test cases ready]
        E3[✓ Test data prepared]
        E4[✓ Environment setup]
    end
    
    subgraph Testing["🧪 Testing Phase"]
        T[Execute Tests]
    end
    
    subgraph Exit["🏁 Exit Criteria"]
        X1[✓ 95% TCs executed]
        X2[✓ 0 Critical bugs]
        X3[✓ Pass rate > 90%]
        X4[✓ All P1/P2 fixed]
    end
    
    Entry --> Testing
    Testing --> Exit
    
    style Entry fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style Testing fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style Exit fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
```

**Example**:
```
Project: E-commerce Website Testing
Test Approach: 70% Manual + 30% Automation
Entry Criteria: 
- Build deployed to test environment
- Test cases reviewed and approved
Exit Criteria:
- 95% test cases executed
- 0 critical bugs
- All high priority bugs fixed
```

---

### 9.2. Test Execution

**Test Execution Workflow**

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'20px', 'fontFamily':'Arial'}}}%%
flowchart TD
    Start(["Bắt đầu Testing"]) --> Review["📖 Review<br/>Test Cases"]
    Review --> Setup["⚙️ Kiểm tra<br/>Môi trường"]
    Setup --> Exec["▶️ Thực thi<br/>Test Cases"]
    
    Exec --> Check{"Kết quả?"}
    Check -->|Pass| Pass["✅ Đánh dấu Pass"]
    Check -->|Fail| Fail["❌ Tạo Bug Report"]
    Check -->|Blocked| Block["⏸️ Đánh dấu Blocked"]
    
    Pass --> Next{"Còn TCs<br/>nữa?"}
    Fail --> Next
    Block --> Next
    
    Next -->|Có| Exec
    Next -->|Không| Summary["📊 Cập nhật<br/>Tổng kết"]
    Summary --> Report["📈 Tạo<br/>Report"]
    
    style Start fill:#d9eeff,stroke:#1565c0,stroke-width:3px,color:#000
    style Exec fill:#fff8dd,stroke:#f57f17,stroke-width:3px,color:#000
    style Pass fill:#d9f3d9,stroke:#2e7d32,stroke-width:3px,color:#000
    style Fail fill:#ffdddd,stroke:#c62828,stroke-width:3px,color:#000
    style Block fill:#ffe5cc,stroke:#ef6c00,stroke-width:3px,color:#000
    style Report fill:#b3e6b3,stroke:#2e7d32,stroke-width:3px,color:#000
```

**Process**:
1. 📖 Review test plan
2. ⚙️ Setup test environment
3. 🎯 Execute test cases theo priority
4. 🐛 Log defects khi fail
5. 📝 Update test execution status
6. 🔄 Retest fixed bugs
7. 🧪 Regression testing

**Test Execution Status**:

```mermaid
pie title Test Execution Status
    "Pass" : 70
    "Fail" : 15
    "Blocked" : 10
    "Not Executed" : 5
```

- ✅ **Pass**: Test case passed
- ❌ **Fail**: Test case failed, bug logged
- ⏸️ **Blocked**: Cannot execute (dependency issue)
- ⏭️ **Skip**: Intentionally not executed
- ⏳ **Not Executed**: Not run yet

---

### 9.3. Requirements Traceability Matrix (RTM)

**Definition**: Document map requirements với test cases để ensure coverage.

**RTM Flow**:

```mermaid
graph LR
    R[Requirements] --> RTM[📊 RTM]
    RTM --> TC[Test Cases]
    TC --> Result[Test Results]
    Result --> Coverage[Coverage Report]
    
    style R fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style RTM fill:#fff9c4,stroke:#f57f17,stroke-width:3px
    style TC fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
    style Result fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style Coverage fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
```

**RTM Template**:

| Requirement ID | Requirement Description | Test Case ID | Test Case Description | Status |
|----------------|------------------------|--------------|---------------------|--------|
| REQ-001 | User login | TC-001 | Valid login | ✅ Pass |
| REQ-001 | User login | TC-002 | Invalid login | ✅ Pass |
| REQ-002 | Search product | TC-003 | Search by keyword | ❌ Fail |

**Benefits**:
- ✓ Ensure all requirements được test
- ✓ Track test coverage
- ✓ Impact analysis khi requirement thay đổi
- ✓ Traceability từ requirement đến results

---

### 9.4. Test Summary Report

**Definition**: Document tổng kết testing activities và results.

**Test Summary Report Structure**:

```mermaid
graph TD
    Report[📊 Test Summary Report] --> Exec[📈 Executive Summary]
    Report --> Obj[🎯 Test Objectives]
    Report --> Scope[📋 Test Scope]
    Report --> Results[✅ Test Results]
    Report --> Defects[🐛 Defects Summary]
    Report --> Metrics[📊 Test Metrics]
    Report --> Lessons[💡 Lessons Learned]
    Report --> Recommend[💭 Recommendations]
    
    style Report fill:#e3f2fd,stroke:#1565c0,stroke-width:3px
    style Results fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style Defects fill:#ffcdd2,stroke:#c62828,stroke-width:2px
```

**Nội dung**:
1. **Executive Summary**: Tóm tắt ngắn gọn
2. **Test Objectives**: Mục tiêu testing
3. **Test Scope**: Cái gì đã test
4. **Test Approach**: Methodology
5. **Test Results**:
   - Total test cases: 100
   - Passed: 85
   - Failed: 10
   - Blocked: 5
   - Pass rate: 85%
6. **Defects Summary**:
   - Critical: 2
   - Major: 5
   - Minor: 8
   - Total: 15
7. **Test Metrics**: Charts, graphs
8. **Lessons Learned**: Cái gì học được
9. **Recommendations**: Đề xuất cho lần sau

### 9.5. Test Metrics

**Common Metrics**:

1. **Test Coverage** = (Requirements tested / Total requirements) × 100%
2. **Test Execution Rate** = (Test cases executed / Total test cases) × 100%
3. **Pass Rate** = (Passed TCs / Executed TCs) × 100%
4. **Defect Density** = Total defects / Size of module
5. **Defect Removal Efficiency** = (Defects found in testing / Total defects) × 100%

---

## 💡 Ví dụ

**Project**: Mobile App Testing

**Test Metrics**:
- Total test cases: 200
- Executed: 180 (90%)
- Passed: 150 (83%)
- Failed: 20 (11%)
- Blocked: 10 (6%)

**Defects**:
- Critical: 5
- Major: 15
- Minor: 30
- Total: 50

**Recommendation**: 
- Fix all critical bugs before release
- Add more regression tests
- Improve test environment stability

---

## 📝 Bài tập

### Bài 1: Viết Test Plan
Viết test plan cho feature "User Registration" của e-commerce website

### Bài 2: Tạo RTM
Tạo RTM cho 5 requirements với 10 test cases

### Bài 3: Calculate Metrics
Cho data:
- Total TCs: 150
- Executed: 120
- Passed: 100
- Failed: 15
- Blocked: 5

Tính: Test Execution Rate, Pass Rate

### Bài 4: Test Summary Report
Viết test summary report cho project đã test (có thể là demo project)

---

## 📚 Tài liệu tham khảo

**Tìm hiểu thêm về Test Management**:
- Search Google: "Test plan template"
- Search Google: "Test summary report mẫu"
- Search YouTube: "Test management tutorial"
- Download template từ Facebook groups

**Tài liệu ISTQB**: Chapter 5 - Test Management

---

## 🔗 Liên hệ với Automation

**Test Management trong Automation**:
```java
// Generate test reports automatically
@AfterSuite
public void generateReport() {
    ExtentReports report = new ExtentReports();
    report.addTestCase("TC001", "Pass");
    report.addTestCase("TC002", "Fail");
    report.flush();
}
```

**CI/CD Integration**:
- Automated test execution
- Automated report generation
- Email notifications
- Dashboard metrics

---

**→ Tiếp theo: [Module 10: Agile Testing và Scrum](./Module-10-Agile-Testing-va-Scrum.md)**
