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
graph TD
    A[1️⃣ REQUIREMENT<br/>ANALYSIS<br/>📋 Phân tích yêu cầu] --> B[2️⃣ TEST<br/>PLANNING<br/>📝 Lập kế hoạch test]
    B --> C[3️⃣ TEST CASE<br/>DEVELOPMENT<br/>✍️ Viết test case]
    C --> D[4️⃣ TEST ENVIRONMENT<br/>SETUP<br/>⚙️ Chuẩn bị môi trường]
    D --> E[5️⃣ TEST<br/>EXECUTION<br/>🧪 Thực thi test]
    E --> F[6️⃣ TEST<br/>CLOSURE<br/>📊 Kết thúc test]
    
    style A fill:#e3f2fd,stroke:#1565c0,stroke-width:3px
    style B fill:#f3e5f5,stroke:#6a1b9a,stroke-width:3px
    style C fill:#fff3e0,stroke:#ef6c00,stroke-width:3px
    style D fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
    style E fill:#fff9c4,stroke:#f57f17,stroke-width:3px
    style F fill:#ffebee,stroke:#c62828,stroke-width:3px
```

**Entry & Exit Criteria Flow**:

```mermaid
flowchart LR
    subgraph Phase1["1️⃣ Requirement Analysis"]
        E1[Entry:<br/>Requirements docs] --> A1[Activities:<br/>Review & Analyze] --> X1[Exit:<br/>RTM created]
    end
    
    subgraph Phase2["2️⃣ Test Planning"]
        E2[Entry:<br/>RTM] --> A2[Activities:<br/>Define strategy] --> X2[Exit:<br/>Test Plan]
    end
    
    subgraph Phase3["3️⃣ Test Case Development"]
        E3[Entry:<br/>Test Plan] --> A3[Activities:<br/>Write test cases] --> X3[Exit:<br/>Test Cases]
    end
    
    Phase1 --> Phase2
    Phase2 --> Phase3
    
    style E1 fill:#e8f5e9,stroke:#2e7d32
    style A1 fill:#fff9c4,stroke:#f57f17
    style X1 fill:#ffcdd2,stroke:#c62828
    style E2 fill:#e8f5e9,stroke:#2e7d32
    style A2 fill:#fff9c4,stroke:#f57f17
    style X2 fill:#ffcdd2,stroke:#c62828
    style E3 fill:#e8f5e9,stroke:#2e7d32
    style A3 fill:#fff9c4,stroke:#f57f17
    style X3 fill:#ffcdd2,stroke:#c62828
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
