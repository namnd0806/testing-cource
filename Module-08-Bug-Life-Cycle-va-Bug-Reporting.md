# MODULE 8: BUG LIFE CYCLE VÀ BUG REPORTING

> **Thời lượng**: 5 ngày | **Độ khó**: ⭐⭐⭐ Trung bình - Nâng cao

## 🎯 Mục tiêu

- ✅ Hiểu Bug Life Cycle
- ✅ Phân biệt Severity vs Priority
- ✅ Viết Bug Report chuyên nghiệp
- ✅ Sử dụng Bug Tracking Tools (Jira, Bugzilla)
- ✅ Effective communication với Dev team

---

## 📚 Kiến thức

### 8.1. Bug Life Cycle

**Vòng đời của một Bug từ lúc phát hiện đến khi đóng**

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'18px', 'fontFamily':'Arial'}}}%%
stateDiagram-v2
    [*] --> New: QA phát hiện bug
    New --> Assigned: Giao cho Dev
    Assigned --> Open: Dev bắt đầu fix
    Open --> Fixed: Dev fix xong
    Fixed --> Retest: QA test lại
    
    Retest --> Closed: Bug đã fix
    Retest --> Reopened: Bug vẫn còn
    Reopened --> Open: Dev fix lại
    
    Assigned --> Rejected: Không phải bug
    Assigned --> Duplicate: Đã report rồi
    Assigned --> Deferred: Fix version sau
    
    Closed --> [*]
    Rejected --> [*]
    Duplicate --> [*]
    
    note right of New
        QA tạo bug report
    end note
    
    note right of Fixed
        Dev cập nhật trạng thái
    end note
    
    note right of Closed
        Bug đã giải quyết!
    end note
```

**Chi tiết các trạng thái**:

| Status | Mô tả | Người thực hiện |
|--------|-------|-----------------|
| 🆕 **New** | Bug mới được phát hiện và log | QA Tester |
| 📋 **Assigned** | Bug được assign cho developer | Test Lead/PM |
| 🔓 **Open** | Developer đang analyze và fix | Developer |
| ✅ **Fixed** | Developer đã fix xong | Developer |
| 🔄 **Retest** | QA đang test lại bug đã fix | QA Tester |
| ✔️ **Closed** | Bug đã được fix và verify thành công | QA Tester |
| ❌ **Rejected** | Không phải là bug (by design) | Developer/PM |
| 📑 **Duplicate** | Bug đã được report trước đó | QA/Test Lead |
| ⏸️ **Deferred** | Bug sẽ fix ở version sau | PM/Product Owner |
| 🔁 **Reopened** | Bug vẫn tồn tại sau khi fix | QA Tester |

### 8.2. Severity vs Priority

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'fontSize':'20px', 'fontFamily':'Arial'}}}%%
graph TD
    subgraph "Severity - Mức độ nghiêm trọng về kỹ thuật"
        S1["🔴 Critical<br/>App crash, mất dữ liệu"]
        S2["🟠 Major<br/>Chức năng chính lỗi"]
        S3["🟡 Minor<br/>Lỗi nhỏ"]
        S4["🔵 Trivial<br/>Lỗi rất nhỏ, typo"]
    end
    
    subgraph "Priority - Mức độ ưu tiên về nghiệp vụ"
        P1["⚡ P1 - Immediate<br/>Fix ngay lập tức"]
        P2["🔥 P2 - High<br/>Fix trong sprint"]
        P3["📋 P3 - Medium<br/>Fix sprint sau"]
        P4["📌 P4 - Low<br/>Fix khi có time"]
    end
    
    style S1 fill:#ffdddd,stroke:#c62828,stroke-width:4px,color:#000
    style S2 fill:#ffe5cc,stroke:#ef6c00,stroke-width:3px,color:#000
    style S3 fill:#fff8dd,stroke:#f57f17,stroke-width:3px,color:#000
    style S4 fill:#d9eeff,stroke:#1565c0,stroke-width:3px,color:#000
    
    style P1 fill:#ffdddd,stroke:#c62828,stroke-width:4px,color:#000
    style P2 fill:#ffe5cc,stroke:#ef6c00,stroke-width:3px,color:#000
    style P3 fill:#fff8dd,stroke:#f57f17,stroke-width:3px,color:#000
    style P4 fill:#d9eeff,stroke:#1565c0,stroke-width:3px,color:#000
```

#### Severity (Technical Impact)
**Mức độ nghiêm trọng về mặt kỹ thuật**

| Level | Mô tả | Ví dụ |
|-------|-------|-------|
| 🔴 **Critical** | Toàn bộ app không dùng được | App crash khi mở, Database bị xóa |
| 🟠 **Major** | Chức năng chính bị lỗi | Không thể login, Payment fail |
| 🟡 **Minor** | Chức năng phụ có vấn đề | Filter không hoạt động đúng |
| 🔵 **Trivial** | Lỗi nhỏ, không ảnh hưởng | Typo, màu button sai |

#### Priority (Business Impact)  
**Mức độ ưu tiên fix từ góc độ business**

| Level | Mô tả | Timeline |
|-------|-------|----------|
| ⚡ **P1 - Immediate** | Fix ngay lập tức | Trong 24h |
| 🔥 **P2 - High** | Fix càng sớm càng tốt | Trong sprint hiện tại |
| 📋 **P3 - Medium** | Fix trong thời gian hợp lý | Sprint tiếp theo |
| 📌 **P4 - Low** | Fix khi có thời gian | Khi rảnh |

#### Ma trận Severity vs Priority

```mermaid
graph LR
    subgraph Examples
        A["🔴 Critical + ⚡ P1<br/>Payment fails<br/>→ Fix ngay!"]
        B["🔴 Critical + 📌 P4<br/>Admin tool crashes<br/>→ Fix sau"]
        C["🔵 Trivial + ⚡ P1<br/>CEO name typo<br/>→ Fix ngay!"]
        D["🔵 Trivial + 📌 P4<br/>Tooltip text<br/>→ Fix khi rảnh"]
    end
    
    style A fill:#ffcdd2,stroke:#c62828,stroke-width:3px
    style B fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    style C fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style D fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
```

| Severity | Priority | Example | Action |
|----------|----------|---------|--------|
| 🔴 Critical | ⚡ P1 | Payment processing fails | Fix immediately! |
| 🔴 Critical | 📌 P4 | Crash in rarely-used admin feature | Fix later |
| 🔵 Trivial | ⚡ P1 | CEO's name typo on homepage | Fix ASAP! |
| 🔵 Trivial | 📌 P4 | Tooltip text alignment | Fix when free |

> 💡 **Key Point**: Severity = Technical impact, Priority = Business impact. Một bug có thể có Severity thấp nhưng Priority cao (và ngược lại)!
- **Trivial**: UI issues, typos

#### Priority (Business Impact)  
**Mức độ ưu tiên fix**

- **P1 - Immediate**: Fix ngay lập tức
- **P2 - High**: Fix trong sprint hiện tại
- **P3 - Medium**: Fix trong sprint tới
- **P4 - Low**: Fix when possible

#### So sánh

| Severity | Priority | Example |
|----------|----------|---------|
| Critical | High | Payment processing fails |
| Critical | Low | Crash in rarely used admin feature |
| Minor | High | CEO's name typo on homepage |
| Minor | Low | Tooltip text alignment |

### 8.3. Bug Report Template

```
Bug ID: BUG-001
Title: Login fails with valid credentials
Reported By: Tester Name
Date: 2026-07-03
Environment: Chrome 120, Windows 11

Severity: Major
Priority: P1 - High
Status: New

Description:
User cannot login even with correct email and password.
Error message "Invalid credentials" is displayed.

Steps to Reproduce:
1. Navigate to https://app.example.com/login
2. Enter email: test@example.com
3. Enter password: Test@123
4. Click "Login" button

Expected Result:
- User should be logged in successfully
- Dashboard page should be displayed

Actual Result:
- Error message "Invalid credentials" appears
- User remains on login page

Attachments:
- screenshot_error.png
- console_log.txt
- network_request.har

Additional Info:
- Issue occurs on all browsers
- Started after deployment v2.1.0
- Backend API returns 401 error
```

### 8.4. Good Bug Report Characteristics

✅ **DO**:
- Clear, concise title
- Detailed steps to reproduce
- Include environment details
- Attach screenshots/videos
- Specify expected vs actual
- Assign correct severity & priority

❌ **DON'T**:
- Vague description
- Missing steps
- No screenshots
- Blame developers
- Report multiple bugs in one ticket

---

## 💡 Ví dụ

### Example 1: Good vs Bad Bug Report

**❌ Bad**:
```
Title: Login not working
Description: I can't login
```

**✅ Good**:
```
Title: Login fails with "Session expired" for valid credentials
Description: 
When user tries to login with valid email/password,
system shows "Session expired" error even though
no previous session exists.

Steps: [detailed steps]
Environment: Chrome 120, Windows 11
Severity: Major | Priority: P1
Screenshots attached
```

---

## 📝 Bài tập

### Bài 1: Bug Life Cycle
Draw bug life cycle flowchart với tất cả states

### Bài 2: Severity vs Priority
Classify các bugs sau:
1. Homepage doesn't load
2. Typo in About Us page
3. CEO photo wrong on homepage
4. Export to Excel fails
5. App crashes on device rotation

### Bài 3: Write Bug Reports
Tìm 5 bugs trong website thực tế và viết bug reports

### Bài 4: Jira Practice
- Tạo Jira account (free)
- Create project
- Log 10 sample bugs
- Practice workflow

---

## 📚 Tài liệu tham khảo

**Tìm hiểu thêm về Bug Management**:
- Search Google: "Bug life cycle"
- Search Google: "Phân biệt Severity và Priority"
- Search YouTube: "Cách viết bug report"
- Search Google: "Jira tutorial tiếng việt"

**Practice**: Tạo tài khoản Jira miễn phí để thực hành log bugs

**Bug Report Template**: Tìm trong các Facebook groups Testing Vietnam

---

## 🔗 Liên hệ với Automation

**Integration with CI/CD**:
```java
@Test
public void testLogin() {
    try {
        loginPage.login("user", "pass");
        assertTrue(dashboardPage.isDisplayed());
    } catch (AssertionError e) {
        // Auto-create bug in Jira
        jiraAPI.createBug(
            "Login failed in automation",
            e.getMessage(),
            "Critical",
            "P1"
        );
        throw e;
    }
}
```

**Auto-attach**:
- Screenshots on failure
- Logs
- Test execution reports

**→ Tiếp theo: [Module 9: Test Management](./Module-09-Test-Management.md)**
