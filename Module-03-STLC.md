# MODULE 3: SOFTWARE TESTING LIFE CYCLE (STLC)

> **Thời lượng**: 4 ngày | **Độ khó**: ⭐⭐ Trung bình

## 🎯 Mục tiêu Module

- ✅ Hiểu STLC là gì và khác với SDLC như thế nào
- ✅ Nắm vững các giai đoạn của STLC
- ✅ Hiểu Entry Criteria và Exit Criteria
- ✅ Hiểu deliverables của mỗi giai đoạn
- ✅ Áp dụng STLC vào dự án thực tế

---

## 📚 Các giai đoạn STLC

**Software Testing Life Cycle - 6 Giai đoạn**

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'20px', 'fontFamily':'Arial'}}}%%
graph TD
    A["1️⃣ PHÂN TÍCH<br/>YÊU CẦU<br/>📋 Requirement<br/>Analysis"] --> B["2️⃣ LẬP KẾ HOẠCH<br/>TEST<br/>📝 Test Planning"]
    B --> C["3️⃣ THIẾT KẾ<br/>TEST CASE<br/>✍️ Test Case<br/>Development"]
    C --> D["4️⃣ CHUẨN BỊ<br/>MÔI TRƯỜNG<br/>⚙️ Test Environment<br/>Setup"]
    D --> E["5️⃣ THỰC THI<br/>TEST<br/>🧪 Test Execution"]
    E --> F["6️⃣ KẾT THÚC<br/>TEST<br/>📊 Test Closure"]
    
    style A fill:#d9eeff,stroke:#1565c0,stroke-width:4px,color:#000
    style B fill:#f0dff5,stroke:#6a1b9a,stroke-width:4px,color:#000
    style C fill:#ffe5cc,stroke:#ef6c00,stroke-width:4px,color:#000
    style D fill:#d4f1d4,stroke:#2e7d32,stroke-width:4px,color:#000
    style E fill:#fff8dd,stroke:#f57f17,stroke-width:4px,color:#000
    style F fill:#ffe8e8,stroke:#c62828,stroke-width:4px,color:#000
```

**Entry & Exit Criteria Flow**:

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'18px', 'fontFamily':'Arial'}}}%%
flowchart LR
    subgraph Phase1["1️⃣ Phân tích yêu cầu"]
        E1["Điều kiện bắt đầu:<br/>Có tài liệu yêu cầu"] --> A1["Hoạt động:<br/>Đọc & Phân tích"] --> X1["Điều kiện kết thúc:<br/>Tạo xong RTM"]
    end
    
    subgraph Phase2["2️⃣ Lập kế hoạch test"]
        E2["Điều kiện bắt đầu:<br/>Có RTM"] --> A2["Hoạt động:<br/>Lập chiến lược"] --> X2["Điều kiện kết thúc:<br/>Test Plan xong"]
    end
    
    subgraph Phase3["3️⃣ Thiết kế test case"]
        E3["Điều kiện bắt đầu:<br/>Có Test Plan"] --> A3["Hoạt động:<br/>Viết test cases"] --> X3["Điều kiện kết thúc:<br/>Test Cases xong"]
    end
    
    Phase1 --> Phase2
    Phase2 --> Phase3
    
    style E1 fill:#d4f1d4,stroke:#2e7d32,stroke-width:2px,color:#000
    style A1 fill:#fff8dd,stroke:#f57f17,stroke-width:2px,color:#000
    style X1 fill:#ffdddd,stroke:#c62828,stroke-width:2px,color:#000
    style E2 fill:#d4f1d4,stroke:#2e7d32,stroke-width:2px,color:#000
    style A2 fill:#fff8dd,stroke:#f57f17,stroke-width:2px,color:#000
    style X2 fill:#ffdddd,stroke:#c62828,stroke-width:2px,color:#000
    style E3 fill:#d4f1d4,stroke:#2e7d32,stroke-width:2px,color:#000
    style A3 fill:#fff8dd,stroke:#f57f17,stroke-width:2px,color:#000
    style X3 fill:#ffdddd,stroke:#c62828,stroke-width:2px,color:#000
```

---

### Chi tiết từng giai đoạn

### 1. Requirement Analysis

**Mục đích**: Hiểu rõ requirements và xác định cái gì cần test

**Activities**:
- ✓ Review requirements documents (BRD, SRS, User Stories)
- ✓ Identify testable requirements
- ✓ Clarify ambiguities với BA/PO
- ✓ Analyze feasibility of testing

**Entry Criteria**:
- ✅ Requirements document available
- ✅ Acceptance criteria defined

**Exit Criteria**:
- ✅ RTM (Requirements Traceability Matrix) created
- ✅ All requirements clarified

**Deliverable**: 📄 RTM

### 2. Test Planning
- Define test strategy
- Estimate effort
- Resource allocation
- **Deliverable**: Test Plan

### 3. Test Case Development
- Design test scenarios
- Write test cases
- Prepare test data
- **Deliverable**: Test Cases, Test Data

### 4. Test Environment Setup
- Setup hardware/software
- Configure test data
- **Deliverable**: Test Environment ready

### 5. Test Execution
- Execute test cases
- Log defects
- Retest và Regression
- **Deliverable**: Test Results, Bug Reports

### 6. Test Closure
- Test summary report
- Lessons learned
- **Deliverable**: Test Closure Report

---

## 💡 Ví dụ

**Project**: Login Feature Testing

1. **Requirement Analysis**: Review login requirements
2. **Test Planning**: Plan 50 test cases, 3 days
3. **Test Case Development**: Write test cases for valid/invalid login
4. **Environment Setup**: Setup test accounts, browsers
5. **Test Execution**: Execute tests, log 5 bugs
6. **Test Closure**: 90% pass rate, report to stakeholders

---

## 📝 Bài tập

1. Tạo STLC flow diagram
2. Define Entry/Exit criteria cho mỗi phase
3. List deliverables của mỗi phase
4. Compare SDLC vs STLC

---

## 🔗 Liên hệ với Automation

- Test Case Development: Design automation-friendly test cases
- Test Execution: Automate trong CI/CD
- Environment Setup: Infrastructure as Code

**→ Tiếp theo: [Module 4: Phân tích Requirements](./Module-04-Phan-tich-Requirements.md)**
