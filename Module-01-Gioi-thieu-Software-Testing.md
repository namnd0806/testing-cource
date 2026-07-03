# MODULE 1: GIỚI THIỆU VỀ SOFTWARE TESTING

> **Thời lượng**: 3 ngày | **Độ khó**: ⭐ Cơ bản

## 🎯 Mục tiêu Module

Sau khi hoàn thành module này, học viên sẽ:
- ✅ Hiểu được Software Testing là gì và tại sao cần thiết
- ✅ Phân biệt được Quality Assurance, Quality Control và Testing
- ✅ Nắm được 7 nguyên tắc cơ bản của Testing
- ✅ Hiểu vai trò và trách nhiệm của Tester
- ✅ Phân loại được các loại testing cơ bản

---

## 📚 Kiến thức cần học

### 1.1. Software Testing là gì?

#### Định nghĩa

**Software Testing** là quá trình đánh giá và xác minh rằng sản phẩm phần mềm:
- Hoạt động đúng như mong đợi
- Đáp ứng requirements đã đề ra
- Không có lỗi nghiêm trọng (critical defects)
- Phù hợp với nhu cầu người dùng

#### Mục đích của Testing

1. **Phát hiện lỗi sớm (Defect Detection)**
   - Tìm bugs trước khi đến tay người dùng
   - Giảm chi phí fix bugs (sửa sớm rẻ hơn sửa muộn)

2. **Đảm bảo chất lượng sản phẩm (Quality Assurance)**
   - Đảm bảo phần mềm đáp ứng tiêu chuẩn quality
   - Build confidence cho stakeholders

3. **Xác minh (Verification)**
   - "Are we building the product right?"
   - Kiểm tra xem phần mềm được build đúng theo specs không

4. **Xác nhận (Validation)**
   - "Are we building the right product?"
   - Kiểm tra xem phần mềm có đáp ứng nhu cầu user không

5. **Giảm rủi ro (Risk Mitigation)**
   - Giảm risk khi release production
   - Tránh financial loss và reputation damage

6. **Tăng sự tin tưởng (Build Confidence)**
   - Stakeholders tin tưởng vào quality
   - Users hài lòng với product

#### Verification vs Validation

| Tiêu chí | Verification | Validation |
|----------|--------------|------------|
| **Câu hỏi** | Are we building the product right? | Are we building the right product? |
| **Mục đích** | Đảm bảo phần mềm được build đúng specs | Đảm bảo phần mềm đáp ứng nhu cầu user |
| **Thời điểm** | Trước khi code (review docs, design) | Sau khi có working software |
| **Phương pháp** | Reviews, walkthroughs, inspections | Testing, UAT |
| **Ví dụ** | Review requirements document | UAT với actual users |

### 1.2. Phân biệt QA, QC và Testing

**Mối quan hệ giữa QA, QC và Testing**

```mermaid
graph TD
    subgraph "Quality Assurance (QA) - Toàn bộ quy trình"
        A[🎯 QA - Process Oriented<br/>Ngăn ngừa lỗi - Proactive]
        
        subgraph "Quality Control (QC) - Kiểm soát sản phẩm"
            B[🔍 QC - Product Oriented<br/>Phát hiện lỗi - Reactive]
            
            subgraph "Testing - Thực thi test"
                C[🧪 Testing - Execution<br/>Tìm lỗi bằng test cases]
            end
        end
    end
    
    A --> B
    B --> C
    
    style A fill:#e3f2fd,stroke:#1565c0,stroke-width:3px
    style B fill:#fff3e0,stroke:#ef6c00,stroke-width:3px
    style C fill:#e8f5e9,stroke:#2e7d32,stroke-width:3px
```

**Phân biệt chi tiết**:

```mermaid
flowchart LR
    subgraph QA["🎯 Quality Assurance"]
        direction TB
        QA1[Proactive]
        QA2[Process-focused]
        QA3[Ngăn ngừa lỗi]
        QA4[Trong suốt SDLC]
        QA5[Examples:<br/>- Coding standards<br/>- Training<br/>- Process improvement]
    end
    
    subgraph QC["🔍 Quality Control"]
        direction TB
        QC1[Reactive]
        QC2[Product-focused]
        QC3[Phát hiện lỗi]
        QC4[Trước release]
        QC5[Examples:<br/>- Code review<br/>- Inspection<br/>- Walkthroughs]
    end
    
    subgraph TEST["🧪 Testing"]
        direction TB
        T1[Reactive]
        T2[Execution-focused]
        T3[Tìm lỗi]
        T4[Testing phase]
        T5[Examples:<br/>- Run test cases<br/>- Log bugs<br/>- Regression test]
    end
    
    QA --> QC
    QC --> TEST
    
    style QA fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    style QC fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style TEST fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

#### Quality Assurance (QA)

**Định nghĩa**: Quy trình đảm bảo chất lượng - tập hợp các hoạt động để ngăn ngừa lỗi.

**Đặc điểm**:
- 🛡️ **Proactive** (chủ động): Ngăn ngừa lỗi trước khi xảy ra
- 🔄 **Process-oriented**: Tập trung vào quy trình
- 🚫 **Preventive**: Phòng ngừa
- 📅 **Thời điểm**: Trong suốt SDLC

**Ví dụ hoạt động QA**:
- ✓ Thiết lập coding standards
- ✓ Process improvement
- ✓ Training team members
- ✓ Audits và reviews
- ✓ Implementing best practices

#### Quality Control (QC)

**Định nghĩa**: Kiểm soát chất lượng sản phẩm - hoạt động để phát hiện lỗi trong sản phẩm đã tạo ra.

**Đặc điểm**:
- 🔍 **Reactive** (phản ứng): Phát hiện lỗi sau khi xảy ra
- 📦 **Product-oriented**: Tập trung vào sản phẩm
- 🕵️ **Detective**: Phát hiện lỗi
- ⏰ **Thời điểm**: Sau khi có deliverable

**Ví dụ hoạt động QC**:
- ✓ Code review
- ✓ Testing
- ✓ Inspection sản phẩm
- ✓ Walkthroughs
- ✓ Technical reviews

#### Testing

**Định nghĩa**: Thực thi phần mềm để tìm lỗi và verify functionality.

**Đặc điểm**:
- 🔄 **Reactive**: Tìm lỗi đã tồn tại
- ▶️ **Execution-oriented**: Chạy phần mềm thực tế
- 🧩 **Subset của QC**: Testing là một phần của QC
- 🎯 **Thời điểm**: Testing phase

**Ví dụ hoạt động Testing**:
- ✓ Execute test cases
- ✓ Record test results
- ✓ Report bugs
- ✓ Regression testing
- ✓ Performance testing

#### So sánh QA, QC và Testing

| Khía cạnh | Quality Assurance (QA) | Quality Control (QC) | Testing |
|-----------|----------------------|---------------------|---------|
| **Định nghĩa** | Quy trình đảm bảo chất lượng | Kiểm soát chất lượng sản phẩm | Thực thi test để tìm lỗi |
| **Mục đích** | Ngăn ngừa lỗi | Phát hiện lỗi | Tìm lỗi trong sản phẩm |
| **Tiếp cận** | Proactive (chủ động) | Reactive (phản ứng) | Reactive (phản ứng) |
| **Tập trung** | Process | Product | Product execution |
| **Thời điểm** | Trong suốt SDLC | Trước khi release | Giai đoạn Testing |
| **Responsibility** | Toàn bộ team | QC team | Testers |
| **Ví dụ** | Thiết lập standards, training | Review code, inspect | Execute test cases |

**Mối quan hệ**: QA ⊃ QC ⊃ Testing

### 1.3. 7 Nguyên tắc Testing (Testing Principles)

**7 nguyên tắc nền tảng của ISTQB**

```mermaid
mindmap
  root((7 Nguyên tắc<br/>Testing))
    1[1. Testing shows<br/>presence of defects]
    2[2. Exhaustive testing<br/>is impossible]
    3[3. Early testing<br/>saves money]
    4[4. Defects cluster<br/>together]
    5[5. Pesticide<br/>paradox]
    6[6. Testing is<br/>context dependent]
    7[7. Absence of errors<br/>fallacy]
```

**Tóm tắt 7 nguyên tắc**:

```mermaid
graph TD
    P1[1️⃣ Testing shows presence of defects<br/>Tìm thấy bug ≠ Không còn bug] 
    P2[2️⃣ Exhaustive testing is impossible<br/>Không thể test hết mọi trường hợp]
    P3[3️⃣ Early testing saves time & money<br/>Test sớm = Tiết kiệm chi phí]
    P4[4️⃣ Defects cluster together<br/>80% bugs ở 20% modules]
    P5[5️⃣ Pesticide paradox<br/>Test case cũ không tìm bug mới]
    P6[6️⃣ Testing is context dependent<br/>Mỗi app test khác nhau]
    P7[7️⃣ Absence of errors fallacy<br/>Không bug ≠ App tốt]
    
    style P1 fill:#ffcdd2,stroke:#c62828,stroke-width:2px
    style P2 fill:#f8bbd0,stroke:#880e4f,stroke-width:2px
    style P3 fill:#e1bee7,stroke:#6a1b9a,stroke-width:2px
    style P4 fill:#c5cae9,stroke:#283593,stroke-width:2px
    style P5 fill:#bbdefb,stroke:#0d47a1,stroke-width:2px
    style P6 fill:#b2dfdb,stroke:#00695c,stroke-width:2px
    style P7 fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
```

---

Đây là 7 nguyên tắc nền tảng của Software Testing, được ISTQB công nhận:

#### 1. Testing shows presence of defects, not their absence

**Nguyên tắc**: Testing chỉ chứng minh có lỗi, không chứng minh không có lỗi.

**Giải thích**:
- Testing có thể giảm khả năng có lỗi, nhưng không thể đảm bảo 100% không có lỗi
- Không tìm thấy lỗi ≠ Phần mềm không có lỗi
- Testing chỉ có thể show defects tồn tại, không prove defects không tồn tại

**Ví dụ**:
```
Bạn test 1000 test cases và pass hết.
Nhưng test case 1001 (chưa test) có thể fail.
→ Không thể claim "phần mềm hoàn hảo"
```

#### 2. Exhaustive testing is impossible

**Nguyên tắc**: Không thể test tất cả mọi trường hợp.

**Giải thích**:
- Số lượng test cases có thể là vô hạn
- Không đủ time và resources để test hết
- Cần ưu tiên testing dựa trên risk và business value

**Ví dụ**:
```
Form đăng ký có 10 fields.
Mỗi field có 100 giá trị possible.
→ Tổng combinations = 100^10 = rất nhiều!
→ Phải chọn test cases quan trọng nhất
```

**Giải pháp**: Risk-based testing, prioritize critical features

#### 3. Early testing saves time and money

**Nguyên tắc**: Test càng sớm, chi phí sửa lỗi càng thấp.

**Giải thích**:
- Lỗi phát hiện sớm → dễ fix, ít impact
- Lỗi phát hiện muộn → khó fix, nhiều impact
- Shift-left testing approach

**Ví dụ chi phí fix bugs**:
- Requirements phase: $100
- Design phase: $500
- Development phase: $1,000
- Testing phase: $5,000
- Production: $10,000+

#### 4. Defects cluster together

**Nguyên tắc**: Lỗi thường tập trung ở một số module nhất định (Pareto 80/20 rule).

**Giải thích**:
- 80% bugs tập trung ở 20% modules
- Complex modules thường có nhiều bugs hơn
- Cần focus testing vào high-risk areas

**Ví dụ**:
- Payment module thường có nhiều bugs hơn
- Features mới thường có nhiều bugs hơn features cũ
- Code được nhiều người modify thường có nhiều bugs

#### 5. Beware of pesticide paradox

**Nguyên tắc**: Chạy test cases giống nhau nhiều lần sẽ không tìm được lỗi mới.

**Giải thích**:
- Giống như thuốc trừ sâu, sâu sẽ kháng thuốc
- Test cases cần được review và update thường xuyên
- Add new test cases, new test data
- Explore different test scenarios

#### 6. Testing is context dependent

**Nguyên tắc**: Cách test khác nhau tùy theo loại ứng dụng.

**Giải thích**:
- E-commerce khác Banking
- Mobile khác Web
- B2B khác B2C

**Ví dụ**:
- Banking app: Focus security và transaction accuracy
- Gaming app: Focus performance và user experience
- Medical app: Focus safety và compliance

#### 7. Absence-of-errors fallacy

**Nguyên tắc**: Không có lỗi ≠ Phần mềm tốt.

**Giải thích**:
- Phần mềm không bug nhưng không ai dùng → vô dụng
- Phần mềm phải đáp ứng nhu cầu user
- Quality = Meets requirements + User satisfaction

**Ví dụ**:
```
App không có bug technical, nhưng:
- UI/UX quá phức tạp
- Performance chậm
- Thiếu features cần thiết
→ User vẫn không hài lòng
```

---

## 💡 Ví dụ minh họa

### Ví dụ 1: Tại sao cần Testing?

**Case Study: Banking Transfer Feature**

Một ứng dụng banking cho phép chuyển tiền. Nếu không test kỹ:

❌ **Bugs có thể xảy ra**:
- User có thể chuyển số tiền âm
- User có thể chuyển tiền vượt quá số dư
- Tiền bị trừ ở tài khoản A nhưng không cộng vào tài khoản B
- Race condition khi nhiều transactions cùng lúc
- Hacker có thể khai thác lỗi để đánh cắp tiền
- Không log transaction history

✅ **Impact nếu có bugs**:
- Financial loss
- Reputation damage
- Legal issues
- Loss of customers

→ **Kết luận**: Testing là bắt buộc cho critical systems!

### Ví dụ 2: Early Testing saves money

**Cost of Bug Fix tăng theo thời gian**

```mermaid
graph LR
    A[Requirements<br/>$100] --> B[Design<br/>$500]
    B --> C[Development<br/>$1,000]
    C --> D[Testing<br/>$5,000]
    D --> E[Production<br/>$10,000+]
    
    style A fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px
    style B fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style C fill:#ffe0b2,stroke:#ef6c00,stroke-width:2px
    style D fill:#ffccbc,stroke:#d84315,stroke-width:2px
    style E fill:#ffcdd2,stroke:#c62828,stroke-width:3px
```

| Giai đoạn phát hiện lỗi | Chi phí fix | Lý do |
|------------------------|-------------|-------|
| Requirements | $100 | Chỉ cần update document |
| Design | $500 | Update design, review lại |
| Development | $1,000 | Fix code, unit test lại |
| Testing | $5,000 | Fix code, retest, regression |
| Production | $10,000+ | Hotfix, rollback, customer support |

---

## 🔨 Bài thực hành

### Thực hành 1: Phân tích case study thực tế

**Nhiệm vụ**: Tìm 3 trường hợp phần mềm bị lỗi nghiêm trọng (từ tin tức, blog) và phân tích:

1. **Lỗi gì đã xảy ra?**
2. **Hậu quả ra sao?** (financial, reputation, users impacted)
3. **Có thể phòng ngừa bằng cách nào?** (testing techniques, process)

**Gợi ý case studies**:
- NASA Mars Climate Orbiter failure (1999)
- Ariane 5 rocket explosion (1996)
- Knight Capital trading glitch (2012)
- Heartbleed bug (2014)
- Therac-25 radiation therapy incidents

### Thực hành 2: So sánh QA, QC, Testing

**Nhiệm vụ**: Phân loại các hoạt động sau vào QA, QC hoặc Testing:

1. Code review
2. Execute test cases
3. Thiết lập coding standards
4. Inspect sản phẩm trước khi ship
5. Training team về best practices
6. Viết unit tests
7. Process improvement workshop
8. Requirements review
9. Regression testing
10. Audit compliance với ISO standards

**Đáp án**:
- QA: 3, 5, 7, 10
- QC: 1, 4, 8
- Testing: 2, 6, 9

---

## 📝 Bài tập áp dụng

### Bài tập 1: Giải thích cho người không chuyên IT

Viết 1 đoạn văn ngắn (200-300 từ) giải thích "Software Testing là gì và tại sao quan trọng?" cho:
- Bố mẹ bạn (không biết IT)
- Bạn bè (người dùng smartphone thông thường)

**Yêu cầu**:
- Không dùng thuật ngữ kỹ thuật
- Dùng ví dụ thực tế dễ hiểu
- Nhấn mạnh value của Testing

### Bài tập 2: Phân tích Job Description

**Nhiệm vụ**: Tìm 3 JD của vị trí Manual Tester/QA Tester trên ITviec, TopCV hoặc LinkedIn. Với mỗi JD:

1. Liệt kê **Top 5 skills** được yêu cầu
2. Liệt kê **Top 3 responsibilities**
3. So sánh với module 1: Những gì đã học có match không?
4. List những skill còn thiếu

### Bài tập 3: Research Testing Principle

Chọn 1 trong 7 nguyên tắc Testing và:
1. Tìm 1 real-world example minh họa nguyên tắc đó
2. Giải thích tại sao nguyên tắc này quan trọng
3. Suggest cách áp dụng trong thực tế

---

## ✅ Kết quả đầu ra Module 1

Sau khi hoàn thành Module 1, học viên có thể:

- ✓ Giải thích được Software Testing là gì và mục đích
- ✓ Phân biệt Verification vs Validation
- ✓ Phân biệt rõ ràng QA, QC và Testing
- ✓ Nêu và giải thích được cả 7 nguyên tắc Testing
- ✓ Hiểu vai trò và trách nhiệm của Tester
- ✓ Phân loại được testing theo level, technique, type
- ✓ Giải thích tại sao Testing quan trọng với ví dụ thực tế

---

## 📋 Checklist kiến thức

Đánh dấu khi bạn đã nắm vững:

**Concepts cơ bản**:
- [ ] Định nghĩa Software Testing
- [ ] Mục đích của Testing (6 điểm)
- [ ] Phân biệt Verification vs Validation
- [ ] Hiểu khi nào cần Verification, khi nào cần Validation

**QA, QC, Testing**:
- [ ] Định nghĩa QA, QC, Testing
- [ ] Phân biệt 3 concepts này
- [ ] Cho ví dụ activities của mỗi loại
- [ ] Hiểu mối quan hệ: QA ⊃ QC ⊃ Testing

**7 Testing Principles**:
- [ ] Testing shows presence of defects
- [ ] Exhaustive testing is impossible
- [ ] Early testing saves time and money
- [ ] Defects cluster together
- [ ] Pesticide paradox
- [ ] Testing is context dependent
- [ ] Absence-of-errors fallacy

**Practical understanding**:
- [ ] Cho ví dụ thực tế về từng principle
- [ ] Áp dụng principles vào case studies
- [ ] Hiểu tại sao cần follow principles

---

## ⚠️ Những lỗi/hiểu nhầm phổ biến

### 1. "Testing là tìm hết bug" ❌

**Hiểu đúng**:  
Testing là tìm bug nhiều nhất có thể với resources có giới hạn. Không thể tìm hết 100% bugs.


### 2. "QA và Testing là một" ❌

**Hiểu đúng**:  
QA là process (preventive), Testing là activity (detective). Testing là một phần của QC, QC là một phần của QA.

### 3. "Tester chỉ cần click và test" ❌

**Hiểu đúng**:  
Tester cần nhiều kỹ năng:
- Analytical thinking (phân tích requirements)
- Technical skills (hiểu technology)
- Communication (report bugs, work with team)
- Domain knowledge (hiểu business)

### 4. "Automation sẽ thay thế Manual Testing" ❌

**Hiểu đúng**:  
Automation là công cụ, không thay thế Manual Testing. Vẫn cần Manual Testing cho:
- Exploratory testing
- Usability testing
- Ad-hoc testing
- New features (chưa stable để automate)

### 5. "Tester không cần biết code" ❌

**Hiểu đúng**:  
Hiểu code giúp tester:
- Review code tốt hơn
- Debug bugs hiệu quả hơn
- Chuyển sang Automation Testing
- Understand technical architecture

### 6. "Không bug = Quality tốt" ❌

**Hiểu đúng**:  
Quality = Meets requirements + User satisfaction. Phần mềm không bug nhưng không đáp ứng nhu cầu user thì vẫn không quality.

---

## 📚 Tài liệu tham khảo Module 1

### Tài liệu học thêm

**Bài viết tiếng Việt về Software Testing**:
- Search Google: "Giới thiệu về Software Testing"
- Search Google: "Kiểm thử phần mềm là gì"
- Search VIBLO.asia với tag "Software Testing"

**Video tiếng Việt**:
- Search YouTube: "Software Testing là gì"
- Search YouTube: "Giới thiệu kiểm thử phần mềm"
- Search YouTube: "QA Tester là gì"

**Cộng đồng**:
- **Facebook Groups**: Search "Software Testing Vietnam" hoặc "QA Tester Việt Nam"
- Hỏi đáp, chia sẻ kinh nghiệm với testers khác
- Tìm mentor và study buddy

**Tài liệu chuẩn quốc tế**:
- ISTQB Foundation Level Syllabus (download miễn phí tại ISTQB.org)
- Đọc Chapter 1: Fundamentals of Testing

---

## 🔗 Liên hệ với Automation Testing

### Tại sao Module 1 quan trọng cho Automation?

#### 1. Foundation Mindset
Automation engineer vẫn cần tư duy tester để biết:
- **Cái gì cần test?** → Test coverage strategy
- **Cái gì nên automate?** → Automation priority
- **Cái gì không nên automate?** → Manual testing scope

#### 2. Test Design Skills

Automation script tốt bắt đầu từ test case design tốt:
```
Bad automation: Automate bad test cases → Waste of effort
Good automation: Automate well-designed test cases → High value
```

**Ví dụ**:
```java
// Bad - không rõ test gì
@Test
public void test1() {
    driver.get("http://example.com");
    driver.findElement(By.id("btn")).click();
    assert true; // What are we testing?
}

// Good - clear test objective từ test case design
@Test
public void loginWithValidCredentials_ShouldSucceed() {
    // Test case: Verify user can login with valid username and password
    loginPage.enterUsername("validUser");
    loginPage.enterPassword("validPass");
    loginPage.clickLoginButton();
    assertTrue(dashboardPage.isDisplayed());
}
```

#### 3. Communication Skills

Khi automation script fail, cần báo cáo rõ ràng:
- Bug ở đâu? (Application, script, environment)
- Steps to reproduce
- Expected vs Actual result
- Severity và Priority

→ Giống như manual tester report bugs!

#### 4. Understanding Testing Principles

**Principle 2**: Exhaustive testing is impossible  
→ **Automation impact**: Không thể automate tất cả. Phải prioritize!

**Principle 3**: Early testing saves money  
→ **Automation impact**: Automate smoke tests để test sớm trong CI/CD

**Principle 5**: Pesticide paradox  
→ **Automation impact**: Update automation scripts thường xuyên, không chạy mãi test cũ


#### 5. Quality Mindset

**Không phải "automate mọi thứ"** mà là **"automate đúng thứ"**:

✅ **Nên automate**:
- Regression tests (chạy lại nhiều lần)
- Smoke tests (cần chạy nhanh)
- Data-driven tests (nhiều test data)
- API tests (stable, high ROI)

❌ **Không nên automate**:
- Exploratory testing
- Usability testing
- One-time tests
- Unstable features (thay đổi liên tục)

→ **Hiểu testing principles giúp quyết định automation strategy tốt hơn!**

---

## 🎯 Bước tiếp theo

Sau khi hoàn thành Module 1:

1. ✅ **Hoàn thành checklist kiến thức** ở trên
2. ✅ **Làm hết bài tập áp dụng**
3. ✅ **Đọc thêm tài liệu tham khảo** (ít nhất 1 article)
4. ✅ **Tìm 1 case study** về software bug và phân tích
5. ✅ **Join 1 Testing community** (Facebook group, Discord, etc.)

### Tiếp theo: Module 2 - SDLC

Trong Module 2, bạn sẽ học về:
- Software Development Life Cycle (SDLC)
- Các mô hình: Waterfall, V-Model, Agile, DevOps
- Vai trò của Tester trong từng giai đoạn SDLC
- Khi nào dùng mô hình nào

**→ [Module 2: Software Development Life Cycle (SDLC)](./Module-02-SDLC.md)**

---

**Chúc mừng bạn đã hoàn thành Module 1! 🎉**

*Hãy đảm bảo bạn hiểu vững trước khi chuyển sang Module tiếp theo.*
