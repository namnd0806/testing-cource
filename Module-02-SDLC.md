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
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'20px', 'fontFamily':'Arial'}}}%%
graph TD
    A["🎯 LẬP KẾ HOẠCH<br/>Planning"] --> B["📋 PHÂN TÍCH<br/>YÊU CẦU<br/>Requirements"]
    B --> C["🎨 THIẾT KẾ<br/>Design"]
    C --> D["💻 PHÁT TRIỂN<br/>Development"]
    D --> E["🧪 KIỂM THỬ<br/>Testing"]
    E --> F["🚀 TRIỂN KHAI<br/>Deployment"]
    F --> G["🔧 BẢO TRÌ<br/>Maintenance"]
    
    style A fill:#d9eeff,stroke:#01579b,stroke-width:3px,color:#000
    style B fill:#ffe5cc,stroke:#e65100,stroke-width:3px,color:#000
    style C fill:#f0dff5,stroke:#4a148c,stroke-width:3px,color:#000
    style D fill:#d4f1d4,stroke:#1b5e20,stroke-width:3px,color:#000
    style E fill:#fff8dd,stroke:#f57f17,stroke-width:3px,color:#000
    style F fill:#ffd9ee,stroke:#880e4f,stroke-width:3px,color:#000
    style G fill:#d0f4f2,stroke:#004d40,stroke-width:3px,color:#000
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
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'20px', 'fontFamily':'Arial'}}}%%
graph TD
    A["📋 YÊU CẦU<br/>Requirements<br/>Phân tích yêu cầu"] ==> B["🎨 THIẾT KẾ<br/>Design<br/>Thiết kế hệ thống"]
    B ==> C["💻 PHÁT TRIỂN<br/>Development<br/>Viết code"]
    C ==> D["🧪 KIỂM THỬ<br/>Testing<br/>Test toàn bộ"]
    D ==> E["🚀 TRIỂN KHAI<br/>Deployment<br/>Đưa vào sử dụng"]
    E ==> F["🔧 BẢO TRÌ<br/>Maintenance<br/>Hỗ trợ & sửa lỗi"]
    
    style A fill:#ffe8e8,stroke:#c62828,stroke-width:4px,color:#000
    style B fill:#d9eeff,stroke:#1565c0,stroke-width:4px,color:#000
    style C fill:#d4f1d4,stroke:#2e7d32,stroke-width:4px,color:#000
    style D fill:#ffe5cc,stroke:#ef6c00,stroke-width:4px,color:#000
    style E fill:#f0dff5,stroke:#6a1b9a,stroke-width:4px,color:#000
    style F fill:#d0f4f2,stroke:#00695c,stroke-width:4px,color:#000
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
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'20px', 'fontFamily':'Arial'}}}%%
graph TD
    subgraph "Giai đoạn phát triển"
    A["📋 Phân tích<br/>yêu cầu"] --> B["🎯 Thiết kế<br/>hệ thống"]
    B --> C["🏗️ Thiết kế<br/>kiến trúc"]
    C --> D["📦 Thiết kế<br/>module"]
    D --> E["💻 VIẾT CODE"]
    end
    
    subgraph "Giai đoạn kiểm thử"
    E --> F["🧩 Unit Test<br/>Test từng module"]
    F --> G["🔗 Integration Test<br/>Test tích hợp"]
    G --> H["🖥️ System Test<br/>Test toàn hệ thống"]
    H --> I["✅ UAT<br/>Người dùng thử"]
    end
    
    A -.Kiểm tra yêu cầu.-> I
    B -.Kiểm tra thiết kế.-> H
    C -.Kiểm tra kiến trúc.-> G
    D -.Kiểm tra module.-> F
    
    style A fill:#d9eeff,stroke:#1565c0,stroke-width:3px,color:#000
    style B fill:#dde3f7,stroke:#3949ab,stroke-width:3px,color:#000
    style C fill:#f0dff5,stroke:#6a1b9a,stroke-width:3px,color:#000
    style D fill:#ffd9ee,stroke:#c2185b,stroke-width:3px,color:#000
    style E fill:#fff8dd,stroke:#f57f17,stroke-width:4px,color:#000
    style F fill:#ffe8e8,stroke:#c62828,stroke-width:3px,color:#000
    style G fill:#ffe5cc,stroke:#ef6c00,stroke-width:3px,color:#000
    style H fill:#d4f1d4,stroke:#2e7d32,stroke-width:3px,color:#000
    style I fill:#d0f4f2,stroke:#00695c,stroke-width:3px,color:#000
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
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'20px', 'fontFamily':'Arial'}}}%%
graph LR
    subgraph "Sprint 1 (2-4 tuần)"
    A1["📋 Lập<br/>kế hoạch"] --> B1["🎨 Thiết kế"]
    B1 --> C1["💻 Phát triển"]
    C1 --> D1["🧪 Kiểm thử"]
    D1 --> E1["📊 Đánh giá"]
    end
    
    E1 --> |v1.0| F["🚀"]
    
    subgraph "Sprint 2"
    A2["📋 Lập<br/>kế hoạch"] --> B2["🎨 Thiết kế"]
    B2 --> C2["💻 Phát triển"]
    C2 --> D2["🧪 Kiểm thử"]
    D2 --> E2["📊 Đánh giá"]
    end
    
    F --> A2
    E2 --> |v1.1| G["🚀"]
    
    subgraph "Sprint 3"
    A3["📋 Lập<br/>kế hoạch"] --> B3["🎨 Thiết kế"]
    B3 --> C3["💻 Phát triển"]
    C3 --> D3["🧪 Kiểm thử"]
    D3 --> E3["📊 Đánh giá"]
    end
    
    G --> A3
    E3 --> |v1.2| H["🚀 Phát hành"]
    
    style A1 fill:#d9eeff,stroke:#1565c0,stroke-width:3px,color:#000
    style B1 fill:#f0dff5,stroke:#6a1b9a,stroke-width:3px,color:#000
    style C1 fill:#d4f1d4,stroke:#2e7d32,stroke-width:3px,color:#000
    style D1 fill:#ffe5cc,stroke:#ef6c00,stroke-width:3px,color:#000
    style E1 fill:#fff8dd,stroke:#f57f17,stroke-width:3px,color:#000
    
    style A2 fill:#d9eeff,stroke:#1565c0,stroke-width:3px,color:#000
    style B2 fill:#f0dff5,stroke:#6a1b9a,stroke-width:3px,color:#000
    style C2 fill:#d4f1d4,stroke:#2e7d32,stroke-width:3px,color:#000
    style D2 fill:#ffe5cc,stroke:#ef6c00,stroke-width:3px,color:#000
    style E2 fill:#fff8dd,stroke:#f57f17,stroke-width:3px,color:#000
    
    style A3 fill:#d9eeff,stroke:#1565c0,stroke-width:3px,color:#000
    style B3 fill:#f0dff5,stroke:#6a1b9a,stroke-width:3px,color:#000
    style C3 fill:#d4f1d4,stroke:#2e7d32,stroke-width:3px,color:#000
    style D3 fill:#ffe5cc,stroke:#ef6c00,stroke-width:3px,color:#000
    style E3 fill:#fff8dd,stroke:#f57f17,stroke-width:3px,color:#000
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
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'20px', 'fontFamily':'Arial'}}}%%
graph LR
    A["💻 VIẾT CODE<br/>Code<br/>Develop"] --> B["🔨 BUILD<br/>Biên dịch"]
    B --> C["🧪 TEST<br/>Tự động test"]
    C --> D["🚀 DEPLOY<br/>Triển khai"]
    D --> E["⚙️ VẬN HÀNH<br/>Operate<br/>Chạy hệ thống"]
    E --> F["📊 GIÁM SÁT<br/>Monitor<br/>Theo dõi"]
    F --> |Phản hồi| A
    
    style A fill:#d9eeff,stroke:#1565c0,stroke-width:4px,color:#000
    style B fill:#ffe5cc,stroke:#ef6c00,stroke-width:4px,color:#000
    style C fill:#d4f1d4,stroke:#2e7d32,stroke-width:4px,color:#000
    style D fill:#f0dff5,stroke:#6a1b9a,stroke-width:4px,color:#000
    style E fill:#fff8dd,stroke:#f57f17,stroke-width:4px,color:#000
    style F fill:#ffe8e8,stroke:#c62828,stroke-width:4px,color:#000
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
