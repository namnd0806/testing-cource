# MODULE 10: AGILE TESTING VÀ SCRUM

> **Thời lượng**: 5 ngày | **Độ khó**: ⭐⭐⭐ Nâng cao

## 🎯 Mục tiêu

- ✅ Hiểu Agile Testing principles
- ✅ Hiểu Scrum framework
- ✅ Vai trò của Tester trong Agile/Scrum
- ✅ Sprint Testing workflow
- ✅ Definition of Done (DoD)

---

## 📚 Kiến thức cần học

### 10.1. Agile Testing Principles

**Agile Manifesto Values**:

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'18px', 'fontFamily':'Arial'}}}%%
mindmap
  root((Agile<br/>Manifesto))
    1[Con người & Tương tác<br/>> Quy trình & Công cụ]
    2[Phần mềm chạy được<br/>> Tài liệu đầy đủ]
    3[Hợp tác với khách hàng<br/>> Đàm phán hợp đồng]
    4[Thích ứng với thay đổi<br/>> Theo kế hoạch cứng nhắc]
```

**Agile Testing Principles**:

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'20px', 'fontFamily':'Arial'}}}%%
graph TD
    A["🤝 Trách nhiệm<br/>chung của cả team"] --> Center["Agile<br/>Testing"]
    B["⏪ Test sớm<br/>Shift-Left"] --> Center
    C["🔄 Phản hồi<br/>liên tục"] --> Center
    D["🎯 Chấp nhận<br/>thay đổi"] --> Center
    E["💬 Hợp tác<br/>> Tài liệu"] --> Center
    
    style Center fill:#d9eeff,stroke:#1565c0,stroke-width:4px,color:#000
    style A fill:#d9f3d9,stroke:#2e7d32,stroke-width:3px,color:#000
    style B fill:#fff8dd,stroke:#f57f17,stroke-width:3px,color:#000
    style C fill:#f0dff5,stroke:#6a1b9a,stroke-width:3px,color:#000
    style D fill:#ffe5cc,stroke:#ef6c00,stroke-width:3px,color:#000
    style E fill:#ffd9cc,stroke:#d84315,stroke-width:3px,color:#000
```

**Agile Testing Quadrants** (Brian Marick):

```mermaid
quadrantChart
    title Agile Testing Quadrants
    x-axis Technology-facing --> Business-facing
    y-axis Manual/Exploratory --> Automated
    quadrant-1 Q3: Manual Exploratory
    quadrant-2 Q4: Performance/Security
    quadrant-3 Q1: Automated Functional
    quadrant-4 Q2: Unit/Integration Tests
    Usability: [0.7, 0.8]
    Exploratory: [0.8, 0.7]
    Unit Tests: [0.2, 0.2]
    API Tests: [0.3, 0.3]
    E2E Tests: [0.3, 0.4]
    Performance: [0.7, 0.2]
    Security: [0.8, 0.3]
```

- **Q1**: Automated functional tests (Automation)
- **Q2**: Automated unit/integration tests (Developers + QA)
- **Q3**: Manual exploratory/usability tests (QA)
- **Q4**: Non-functional tests - performance, security (QA + Tools)

---

### 10.2. Scrum Framework

**Scrum Overview**:

```mermaid
graph TD
    PB[📚 Product Backlog] --> SP[📅 Sprint Planning]
    SP --> SB[📋 Sprint Backlog]
    SB --> Sprint[🏃 Sprint<br/>2-4 weeks]
    
    Sprint --> DS[☀️ Daily Standup<br/>15 min]
    DS --> Sprint
    
    Sprint --> Inc[📦 Increment<br/>Working Software]
    Inc --> SR[👥 Sprint Review]
    SR --> Retro[🔄 Sprint Retrospective]
    
    Retro --> PB
    SR --> PB
    
    style PB fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Sprint fill:#fff9c4,stroke:#f57f17,stroke-width:3px
    style DS fill:#ffe0b2,stroke:#ef6c00,stroke-width:2px
    style Inc fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style SR fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
    style Retro fill:#ffccbc,stroke:#d84315,stroke-width:2px
```

#### Scrum Roles

```mermaid
graph LR
    PO[👔 Product Owner<br/>What to build] --> Team[Scrum Team]
    SM[🎯 Scrum Master<br/>How to work] --> Team
    DT[👥 Development Team<br/>Dev + QA + Design<br/>Build it] --> Team
    
    style PO fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style SM fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style DT fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
```

1. **Product Owner (PO)**
   - 📚 Quản lý Product Backlog
   - 🎯 Define priorities
   - ✅ Accept/Reject features

2. **Scrum Master (SM)**
   - 🎭 Facilitate Scrum process
   - 🚧 Remove impediments
   - 📚 Coach team

3. **Development Team** (include Testers!)
   - 💻 Dev + QA + designers
   - 🔄 Cross-functional
   - 🤝 Self-organizing

---

#### Scrum Artifacts

```mermaid
graph TD
    A[📚 Product Backlog<br/>All features] --> B[📋 Sprint Backlog<br/>Sprint items]
    B --> C[⚙️ Development<br/>& Testing]
    C --> D[📦 Increment<br/>Working software]
    D --> E{Meets DoD?}
    E -->|Yes| F[✅ Potentially<br/>Shippable]
    E -->|No| C
    
    style A fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style B fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style C fill:#ffe0b2,stroke:#ef6c00,stroke-width:2px
    style D fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
    style F fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px
```

1. **Product Backlog**
   - List tất cả features cần làm
   - Prioritized by PO
   - User Stories format

2. **Sprint Backlog**
   - Items selected cho Sprint hiện tại
   - Tasks breakdown

3. **Increment**
   - Working software sau mỗi Sprint
   - Potentially shippable

---

#### Scrum Ceremonies

**Sprint Cycle (2 weeks)**:

```mermaid
gantt
    title Sprint Timeline (2 weeks)
    dateFormat YYYY-MM-DD
    section Sprint
    Sprint Planning           :a1, 2024-01-01, 1d
    Development & Testing     :a2, 2024-01-02, 8d
    Sprint Review            :a3, 2024-01-10, 1d
    Sprint Retrospective     :a4, 2024-01-10, 1d
    section Daily
    Daily Standup (Daily)    :crit, a5, 2024-01-02, 9d
```

**4 Ceremonies**:

```mermaid
flowchart LR
    A[📅 Sprint Planning<br/>Day 1] --> B[☀️ Daily Standup<br/>Daily 15 min]
    B --> C[👥 Sprint Review<br/>Last Day]
    C --> D[🔄 Retrospective<br/>Last Day]
    D --> E[Next Sprint]
    E --> A
    
    style A fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style B fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style C fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style D fill:#ffe0b2,stroke:#ef6c00,stroke-width:2px
```

1. **Sprint Planning** (Đầu sprint)
   - Select user stories cho sprint
   - Break down thành tasks
   - Tester review acceptance criteria

2. **Daily Standup** (Mỗi ngày, 15 phút)
   - What I did yesterday
   - What I'll do today
   - Any blockers

3. **Sprint Review** (Cuối sprint)
   - Demo features completed
   - Stakeholders feedback
   - Tester present test results

4. **Sprint Retrospective** (Cuối sprint)
   - What went well
   - What didn't go well
   - Action items for improvement

---

### 10.3. Tester trong Agile/Scrum

**Tester Role in Sprint**:

```mermaid
flowchart TD
    Start([Sprint Start]) --> Plan[📅 Sprint Planning<br/>Review Stories & AC]
    Plan --> Dev[💻 Development Phase]
    
    Dev --> Daily[☀️ Daily Standup<br/>Update status]
    Daily --> Test[🧪 Test Features<br/>As they complete]
    Test --> Bug{Found<br/>bugs?}
    Bug -->|Yes| Log[🐛 Log bugs]
    Bug -->|No| Pass[✅ Mark Pass]
    Log --> Retest[🔄 Retest after fix]
    Retest --> Bug
    Pass --> More{More<br/>features?}
    More -->|Yes| Daily
    More -->|No| Review[👥 Sprint Review<br/>Demo & Report]
    Review --> Retro[🔄 Retrospective<br/>Improve process]
    Retro --> End([Sprint End])
    
    style Start fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Plan fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style Test fill:#ffe0b2,stroke:#ef6c00,stroke-width:2px
    style Pass fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style Log fill:#ffcdd2,stroke:#c62828,stroke-width:2px
    style Review fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
```

**Responsibilities**:

**Sprint Planning**:
- ✓ Review user stories
- ✓ Clarify acceptance criteria
- ✓ Estimate testing effort
- ✓ Identify testable scenarios

**During Sprint**:
- ✓ Collaborate với developers
- ✓ Test features khi ready
- ✓ Exploratory testing
- ✓ Automation test cases
- ✓ Log bugs và retest
- ✓ Update task board

**Sprint Review**:
- ✓ Demo tested features
- ✓ Report test results
- ✓ Metrics: Pass rate, bugs found

**Sprint Retrospective**:
- ✓ Share testing challenges
- ✓ Suggest improvements
- ✓ Action items

---

### 10.4. Sprint Testing Workflow

**Day-to-day Testing**:

```mermaid
timeline
    title Daily Testing Activities
    09:00 : Daily Standup
          : Update status
          : Report blockers
    09:30 : Smoke Test
          : New build
    10:00 : Feature Testing
          : Test completed stories
    12:00 : Lunch Break
    13:00 : Bug Retesting
          : Verify fixes
    14:00 : Exploratory Testing
          : Find edge cases
    15:00 : Automation
          : Update scripts
    16:00 : Test Documentation
          : Update test cases
    17:00 : Status Update
          : Update Jira
```

1. **Daily Standup** (9:00 AM)
   - Update testing status
   - Report blockers

2. **Test Execution** (9:30 AM - 5:00 PM)
   - Smoke test new build
   - Test new features
   - Regression testing
   - Log bugs in Jira
   - Retest fixed bugs

3. **Collaboration**
   - Clarify requirements với BA/PO
   - Review code với dev
   - Pair testing

4. **End of Day**
   - Update test cases status
   - Update Jira board
   - Prepare for tomorrow

**Example Timeline**:
```
Sprint 2-week:

Week 1:
- Dev develops features
- QA prepares test cases
- QA tests completed features

Week 2:
- Dev fixes bugs
- QA regression testing
- QA finalize test results
- Sprint Review
```

### 10.5. Definition of Done (DoD)

**Definition**: Criteria để consider một user story "Done".

**Example DoD**:
✅ Code completed và peer reviewed  
✅ Unit tests written và pass  
✅ Integrated vào main branch  
✅ Tested by QA (functional + regression)  
✅ All critical/major bugs fixed  
✅ Documentation updated  
✅ Acceptance criteria met  
✅ Approved by Product Owner

**Nếu không meet DoD** → Story không done, move sang sprint tiếp

---

## 💡 Ví dụ

**User Story**:
```
As a customer,
I want to filter products by price range,
So that I can find affordable items.

Acceptance Criteria:
- User can set min/max price
- Products filtered correctly
- "No results" message nếu không có sản phẩm
- Filter persists khi navigate
```

**Tester Tasks**:
1. Review AC với PO
2. Viết test scenarios
3. Prepare test data
4. Test feature khi ready
5. Log bugs nếu có
6. Retest sau khi fix
7. Regression test
8. Update DoD checklist

---

## 📝 Bài tập

### Bài 1: Phân tích User Story
Cho user story về "Add to Cart", identify:
- Acceptance criteria
- Test scenarios
- Testable conditions

### Bài 2: Sprint Planning
Cho 5 user stories, estimate testing effort cho mỗi story

### Bài 3: DoD Checklist
Tạo Definition of Done checklist cho team của bạn

### Bài 4: Daily Standup
Viết daily standup update của tester:
- Yesterday: ...
- Today: ...
- Blockers: ...

---

## 📚 Tài liệu tham khảo

**Tìm hiểu thêm về Agile và Scrum**:
- Search Google: "Agile testing là gì"
- Search Google: "Scrum framework tiếng việt"
- Search YouTube: "Agile Scrum tutorial"
- Download Scrum Guide (miễn phí)

**Recommended**: Đọc "Scrum Guide" - official document về Scrum

---

## 🔗 Liên hệ với Automation

**Agile cần Automation vì**:
- Fast feedback trong sprint
- Regression testing nhanh
- CI/CD integration
- Free up time cho exploratory testing

**Automation trong Sprint**:
```
Day 1-3: Dev codes, QA writes automation tests
Day 4-8: Dev + QA collaborate, automate smoke tests
Day 9-10: Regression suite runs automatically
```

---

## ✅ Kết thúc Module 10

Chúc mừng! Bạn đã hoàn thành 10 modules về Manual Testing!

**Bước tiếp theo**: 
→ **[Capstone Project](./Capstone-Project.md)** - Áp dụng tất cả kiến thức vào project thực tế!
