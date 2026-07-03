# MODULE 2: SOFTWARE DEVELOPMENT LIFE CYCLE (SDLC)

> **Thời lượng**: 4 ngày | **Độ khó**: ⭐⭐ Cơ bản - Trung bình

## 🎯 Mục tiêu Module

Sau khi hoàn thành module này, học viên sẽ:
- ✅ Hiểu được SDLC là gì và tại sao Tester cần nắm SDLC
- ✅ Phân biệt các mô hình SDLC: Waterfall, V-Model, Agile, DevOps
- ✅ Xác định được vai trò của Testing trong từng giai đoạn SDLC
- ✅ Hiểu khi nào nên dùng mô hình nào
- ✅ Hiểu sự khác biệt giữa Sequential và Iterative models

---

## 📚 Nội dung chi tiết

### 2.1. SDLC là gì?

**Software Development Life Cycle (SDLC)** là quy trình có cấu trúc để phát triển phần mềm từ lúc lên ý tưởng đến khi maintain và retire.

**Các giai đoạn chính**:

```mermaid
graph TD
    A[🎯 PLANNING<br/>Lập kế hoạch] --> B[📋 REQUIREMENTS<br/>ANALYSIS<br/>Phân tích yêu cầu]
    B --> C[🎨 DESIGN<br/>Thiết kế]
    C --> D[💻 DEVELOPMENT<br/>Phát triển]
    D --> E[🧪 TESTING<br/>Kiểm thử]
    E --> F[🚀 DEPLOYMENT<br/>Triển khai]
    F --> G[🔧 MAINTENANCE<br/>Bảo trì]
    
    style A fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    style B fill:#fff3e0,stroke:#e65100,stroke-width:2px
    style C fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style D fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
    style E fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style F fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    style G fill:#e0f2f1,stroke:#004d40,stroke-width:2px
```

**Chi tiết từng giai đoạn**:

| Giai đoạn | Mô tả | Deliverables |
|-----------|-------|--------------|
| 🎯 **Planning** | Xác định mục tiêu, scope, resources, timeline | Project Plan, Feasibility Study |
| 📋 **Requirements Analysis** | Thu thập và phân tích yêu cầu từ stakeholders | BRD, SRS, Use Cases |
| 🎨 **Design** | Thiết kế kiến trúc hệ thống và database | HLD, LLD, Database Schema |
| 💻 **Development** | Developers viết code theo design | Source Code, Unit Tests |
| 🧪 **Testing** | QA thực hiện testing để tìm bugs | Test Cases, Bug Reports |
| 🚀 **Deployment** | Release sản phẩm lên Production | Deployment Guide, Release Notes |
| 🔧 **Maintenance** | Support, fix bugs, cập nhật features | Patches, Updates |

### 2.2. Các mô hình SDLC

#### A. Waterfall Model

**Mô hình thác nước - Tuần tự từ trên xuống**

```mermaid
graph TD
    A[📋 Requirements<br/>Phân tích yêu cầu] ==> B[🎨 Design<br/>Thiết kế]
    B ==> C[💻 Development<br/>Phát triển]
    C ==> D[🧪 Testing<br/>Kiểm thử]
    D ==> E[🚀 Deployment<br/>Triển khai]
    E ==> F[🔧 Maintenance<br/>Bảo trì]
    
    style A fill:#ffebee,stroke:#c62828,stroke-width:3px
    style B fill:#e3f2fd,stroke:#1565c0,stroke-width:3px
    style C fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
    style D fill:#fff3e0,stroke:#ef6c00,stroke-width:3px
    style E fill:#f3e5f5,stroke:#6a1b9a,stroke-width:3px
    style F fill:#e0f2f1,stroke:#00695c,stroke-width:3px
```

> ⚠️ **Lưu ý**: Không thể quay lại giai đoạn trước! Mỗi phase phải hoàn thành 100% mới chuyển tiếp.

**Đặc điểm**:
- ✅ Sequential (tuần tự): hoàn thành giai đoạn này mới sang giai đoạn khác
- ✅ Không quay lại giai đoạn trước
- ✅ Requirements phải rõ ràng từ đầu
- ✅ Document-driven

**Ưu điểm**:
- ✓ Dễ hiểu và quản lý
- ✓ Phù hợp khi requirements rõ ràng và ít thay đổi
- ✓ Có documentation đầy đủ
- ✓ Milestone rõ ràng

**Nhược điểm**:
- ✗ Không linh hoạt với thay đổi
- ✗ Testing muộn (cuối dự án)
- ✗ Risk cao nếu có lỗi ở giai đoạn đầu
- ✗ Khách hàng thấy sản phẩm rất muộn

**Khi nào dùng Waterfall?**
- 📌 Dự án nhỏ, requirements ổn định
- 📌 Regulated industries (y tế, hàng không)
- 📌 Dự án có deadline và budget cố định

---

#### B. V-Model (Verification & Validation Model)

**Mô hình chữ V - Testing song song với Development**

```mermaid
graph TD
    subgraph "Development Phase"
    A[📋 Requirements<br/>Analysis] --> B[🎯 System<br/>Design]
    B --> C[🏗️ Architecture<br/>Design]
    C --> D[📦 Module<br/>Design]
    D --> E[💻 CODING]
    end
    
    subgraph "Testing Phase"
    E --> F[🧩 Unit<br/>Testing]
    F --> G[🔗 Integration<br/>Testing]
    G --> H[🖥️ System<br/>Testing]
    H --> I[✅ UAT]
    end
    
    A -.Validates.-> I
    B -.Validates.-> H
    C -.Validates.-> G
    D -.Validates.-> F
    
    style A fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style B fill:#e8eaf6,stroke:#3949ab,stroke-width:2px
    style C fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
    style D fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style E fill:#fff9c4,stroke:#f57f17,stroke-width:3px
    style F fill:#ffebee,stroke:#c62828,stroke-width:2px
    style G fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style H fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style I fill:#e0f2f1,stroke:#00695c,stroke-width:2px
```

**Mapping giữa Development và Testing**:

| Development Phase | ↔ | Testing Phase |
|-------------------|---|---------------|
| Requirements Analysis | ✓ | User Acceptance Testing (UAT) |
| System Design | ✓ | System Testing |
| Architecture Design | ✓ | Integration Testing |
| Module Design | ✓ | Unit Testing |

**Đặc điểm**:
- ✅ Extension của Waterfall
- ✅ Mỗi development phase có testing phase tương ứng
- ✅ Testing activities bắt đầu sớm (từ requirements)

**Các cặp phase**:
- Requirements ↔ UAT (User Acceptance Testing)
- System Design ↔ System Testing  
- Architecture Design ↔ Integration Testing
- Module Design ↔ Unit Testing

**Ưu điểm**:
- ✓ Testing được plan sớm
- ✓ Defects được phát hiện sớm
- ✓ Suitable cho critical systems
- ✓ Clear traceability

**Nhược điểm**:
- ✗ Vẫn không linh hoạt như Waterfall
- ✗ Tốn kém khi có thay đổi
- ✗ Không phù hợp dự án lớn và phức tạp

---

#### C. Agile Model

**Mô hình Agile - Lặp đi lặp lại, linh hoạt**

```mermaid
graph LR
    subgraph "Sprint 1 (2-4 weeks)"
    A1[📋 Plan] --> B1[🎨 Design]
    B1 --> C1[💻 Dev]
    C1 --> D1[🧪 Test]
    D1 --> E1[📊 Review]
    end
    
    E1 --> |v1.0| F[🚀]
    
    subgraph "Sprint 2"
    A2[📋 Plan] --> B2[🎨 Design]
    B2 --> C2[💻 Dev]
    C2 --> D2[🧪 Test]
    D2 --> E2[📊 Review]
    end
    
    F --> A2
    E2 --> |v1.1| G[🚀]
    
    subgraph "Sprint 3"
    A3[📋 Plan] --> B3[🎨 Design]
    B3 --> C3[💻 Dev]
    C3 --> D3[🧪 Test]
    D3 --> E3[📊 Review]
    end
    
    G --> A3
    E3 --> |v1.2| H[🚀 Release]
    
    style A1 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style B1 fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
    style C1 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style D1 fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style E1 fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    
    style A2 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style B2 fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
    style C2 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style D2 fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style E2 fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    
    style A3 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style B3 fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
    style C3 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style D3 fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style E3 fill:#fff9c4,stroke:#f57f17,stroke-width:2px
```

> ✨ **Key Point**: Mỗi Sprint deliver working software có thể dùng được!  
> 🔄 Continuous feedback và improvement sau mỗi sprint

**Đặc điểm**:
- ✅ Iterative và Incremental
- ✅ Chia dự án thành các Sprint (1-4 tuần)
- ✅ Liên tục deliver working software
- ✅ Welcome changing requirements

**Agile Manifesto Values**:
1. 👥 Individuals and interactions > Processes and tools
2. 💻 Working software > Comprehensive documentation
3. 🤝 Customer collaboration > Contract negotiation
4. 🔄 Responding to change > Following a plan

**Ưu điểm**:
- ✓ Linh hoạt với thay đổi
- ✓ Continuous feedback từ customer
- ✓ Risk thấp vì test và deploy thường xuyên
- ✓ Team collaboration cao
- ✓ Deliver value sớm

**Nhược điểm**:
- ✗ Cần team có kinh nghiệm
- ✗ Khó estimate time và cost
- ✗ Ít documentation
- ✗ Cần customer involvement cao

**Scrum Framework** (một implementation của Agile):
- **Roles**: Product Owner, Scrum Master, Development Team
- **Ceremonies**: Sprint Planning, Daily Standup, Sprint Review, Retrospective
- **Artifacts**: Product Backlog, Sprint Backlog, Increment

---

#### D. DevOps

**DevOps - Phát triển và vận hành liên tục**

```mermaid
graph LR
    A[💻 CODE<br/>Develop] --> B[🔨 BUILD<br/>Compile]
    B --> C[🧪 TEST<br/>Automated Tests]
    C --> D[🚀 DEPLOY<br/>to Production]
    D --> E[⚙️ OPERATE<br/>Run & Manage]
    E --> F[📊 MONITOR<br/>Logs & Metrics]
    F --> |Feedback| A
    
    style A fill:#e3f2fd,stroke:#1565c0,stroke-width:3px
    style B fill:#fff3e0,stroke:#ef6c00,stroke-width:3px
    style C fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
    style D fill:#f3e5f5,stroke:#6a1b9a,stroke-width:3px
    style E fill:#fff9c4,stroke:#f57f17,stroke-width:3px
    style F fill:#ffebee,stroke:#c62828,stroke-width:3px
```

**CI/CD Pipeline Flow**:

```mermaid
flowchart TD
    Start([👨‍💻 Developer<br/>Push Code]) --> Git[📦 Git Commit]
    Git --> CI{CI Server<br/>Jenkins/GitLab}
    CI --> Build[🔨 Build]
    Build --> UnitTest[🧪 Unit Tests]
    UnitTest --> IntTest[🔗 Integration Tests]
    IntTest --> |Pass| Deploy[🚀 Deploy to Staging]
    IntTest --> |Fail| Notify1[❌ Notify Team]
    Deploy --> AutoTest[🤖 Automation Tests]
    AutoTest --> |Pass| Prod[✅ Deploy to Production]
    AutoTest --> |Fail| Notify2[❌ Notify Team]
    Prod --> Monitor[📊 Monitoring]
    Monitor --> |Issues Found| Start
    
    style Start fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style Git fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style Build fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style UnitTest fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
    style Deploy fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style Prod fill:#c8e6c9,stroke:#2e7d32,stroke-width:3px
    style Notify1 fill:#ffcdd2,stroke:#c62828,stroke-width:2px
    style Notify2 fill:#ffcdd2,stroke:#c62828,stroke-width:2px
```

**Đặc điểm**:
- ✅ Kết hợp Development và Operations
- ✅ Continuous Integration/Continuous Deployment (CI/CD)
- ✅ Automation là core
- ✅ Collaboration giữa Dev, QA và Ops

**Testing trong DevOps**:
- 🔧 Shift-left testing (test sớm)
- 🤖 Test automation ở mọi level
- 🔄 Continuous testing trong CI/CD pipeline
- 📊 Monitoring và feedback liên tục

### 2.3. So sánh các mô hình

| Tiêu chí | Waterfall | V-Model | Agile | DevOps |
|----------|-----------|---------|-------|--------|
| Approach | Sequential | V-shape | Iterative | Continuous |
| Flexibility | Thấp | Thấp | Cao | Rất cao |
| Testing | Cuối project | Parallel | Mỗi sprint | Continuous |

---

## 💡 Ví dụ minh họa

**Ví dụ: E-commerce Project**

**Waterfall**:
- Tháng 1-2: Requirements
- Tháng 3-4: Design
- Tháng 5-8: Development
- Tháng 9-10: Testing (phát hiện nhiều bugs!)
- Tháng 11: Deployment

**Agile**:
- Sprint 1 (2 tuần): User registration + test
- Sprint 2 (2 tuần): Product catalog + test
- Sprint 3 (2 tuần): Shopping cart + test
- ...continuous delivery

---

## 📝 Bài tập

1. So sánh 4 mô hình SDLC
2. Chọn mô hình phù hợp cho các scenarios
3. Research về Scrum framework
4. Vẽ diagram cho mỗi mô hình

---

## 📚 Tài liệu tham khảo

**Tìm hiểu thêm về SDLC**:
- Search Google: "Quy trình phát triển phần mềm"
- Search Google: "Mô hình Waterfall Agile Scrum"
- Search YouTube: "SDLC là gì"
- Search YouTube: "Agile vs Waterfall tiếng việt"

**Tài liệu ISTQB**: Chapter 2 - Testing Throughout the SDLC

---

## 🔗 Liên hệ với Automation

- CI/CD trong DevOps cần automation
- Agile testing cần fast feedback → automation
- Understanding SDLC giúp design automation strategy

**→ Tiếp theo: [Module 3: STLC](./Module-03-STLC.md)**
