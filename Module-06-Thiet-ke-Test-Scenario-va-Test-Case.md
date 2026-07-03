# MODULE 6: THIẾT KẾ TEST SCENARIO VÀ TEST CASE

> **Thời lượng**: 5 ngày | **Độ khó**: ⭐⭐⭐ Nâng cao

## 🎯 Mục tiêu

- ✅ Phân biệt Test Scenario vs Test Case
- ✅ Viết Test Scenario từ requirements
- ✅ Viết Test Case chi tiết và chuyên nghiệp
- ✅ Chuẩn bị Test Data
- ✅ Tạo Test Suite hoàn chỉnh

---

## 📚 Kiến thức

### 6.1. Test Scenario

**Definition**: High-level functionality to be tested.

**Example**:
- TS001: Verify login functionality
- TS002: Verify search functionality
- TS003: Verify checkout process

### 6.2. Test Case

**Definition**: Detailed steps to test a specific scenario.

**Template**:
```
Test Case ID: TC001
Test Scenario: Login functionality
Test Case Title: Verify login with valid credentials
Priority: High
Preconditions: User is registered

Test Steps:
1. Navigate to login page
2. Enter valid email
3. Enter valid password
4. Click Login button

Expected Result:
- User is logged in successfully
- Dashboard page is displayed
- Welcome message shown

Test Data:
Email: test@example.com
Password: Test@123

Status: Pass/Fail
Comments: 
```

### 6.3. Best Practices

✅ **DO**:
- Clear và concise steps
- Specific expected results
- Include test data
- One objective per test case

❌ **DON'T**:
- Vague steps
- Assume preconditions
- Skip expected results
- Too many objectives in one TC

---

## 💡 Ví dụ: E-commerce Add to Cart

**Test Scenarios**:
1. Add single product to cart
2. Add multiple products to cart
3. Update product quantity
4. Remove product from cart
5. Cart persistence after logout

**Test Case Example**:
```
TC_CART_001: Add product to empty cart

Steps:
1. Login to application
2. Search for "iPhone 15"
3. Click on first product
4. Click "Add to Cart" button
5. Navigate to cart page

Expected:
- Product added to cart
- Cart shows 1 item
- Product name, price, quantity displayed correctly
- Total price calculated correctly

Test Data:
Product: iPhone 15 Pro
Price: $999
Quantity: 1
```

---

## 📝 Bài tập

1. Viết 10 test scenarios cho Login feature
2. Viết 5 detailed test cases
3. Prepare test data
4. Create test suite cho Registration feature

---

## 🔗 Liên hệ với Automation

- Well-written test cases → Easy to automate
- Test Case ID maps to automation test method
- Test Data → Data-driven framework

```java
// Test Case TC_LOGIN_001 → Automation
@Test
public void TC_LOGIN_001_ValidCredentials() {
    loginPage.enterEmail("test@example.com");
    loginPage.enterPassword("Test@123");
    loginPage.clickLogin();
    assertTrue(dashboardPage.isDisplayed());
}
```

**→ Tiếp theo: [Module 7: Các loại Testing](./Module-07-Cac-loai-Testing.md)**
