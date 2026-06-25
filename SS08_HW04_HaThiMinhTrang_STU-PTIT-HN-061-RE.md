**Phần phác thảo của bạn về các kịch bản kiểm thử biên cần thiết cho cả 2 class trên:**

### 1. TransactionParser - Các kịch bản kiểm thử biên:

| STT | Kịch bản              | Mô tả                               | Expected                               |
| --- | --------------------- | ----------------------------------- | -------------------------------------- |
| 1   | JSON null             | Input là null                       | Trả về empty list, không ném exception |
| 2   | JSON rỗng             | Input là "" hoặc " "                | Trả về empty list                      |
| 3   | JSON không phải array | Input là object {} thay vì array [] | Trả về empty list, log error           |
| 4   | JSON sai cú pháp      | Thiếu dấu ngoặc, dấu phẩy           | Trả về empty list, không sập           |
| 5   | Giao dịch hợp lệ      | Đủ field, đúng kiểu dữ liệu         | Thêm vào list thành công               |
| 6   | ID rỗng               | id = "" hoặc null                   | Bỏ qua, log warn                       |
| 7   | Amount âm             | amount = -100                       | Bỏ qua, log warn                       |
| 8   | Amount là chuỗi       | amount = "abc"                      | Bỏ qua, log warn, không parse được     |
| 9   | Status không hợp lệ   | status = "PENDING"                  | Bỏ qua, log warn                       |
| 10  | Sai định dạng ngày    | transactionDate = "invalid-date"    | Bỏ qua, log warn                       |
| 11  | Thiếu field           | Thiếu status hoặc amount            | Bỏ qua, log warn                       |
| 12  | Hỗn hợp dữ liệu       | 5 transactions: 2 đúng, 3 sai       | Chỉ trả về 2 đúng                      |

### 2. LedgerBalanceCalculator - Các kịch bản kiểm thử biên:

| STT | Kịch bản           | Mô tả                          | Expected                    |
| --- | ------------------ | ------------------------------ | --------------------------- |
| 1   | List null          | accounts = null                | Trả về 0.0                  |
| 2   | List rỗng          | accounts = []                  | Trả về 0.0                  |
| 3   | Branch null        | branch = null                  | Trả về 0.0                  |
| 4   | Branch rỗng        | branch = ""                    | Trả về 0.0                  |
| 5   | Account null       | Trong list có account null     | Bỏ qua, không ném exception |
| 6   | Balance âm         | account có balance = -500      | Bỏ qua (chỉ tính > 0)       |
| 7   | Balance = 0        | account có balance = 0         | Bỏ qua                      |
| 8   | Status null        | account.getStatus() = null     | Bỏ qua an toàn              |
| 9   | ActiveOnly = true  | Chỉ tính ACTIVE                | Đúng số lượng               |
| 10  | ActiveOnly = false | Tính tất cả status             | Đúng số lượng               |
| 11  | Nhiều branch       | List có nhiều branch khác nhau | Chỉ tính đúng branch        |
| 12  | Tổng hợp           | Kết hợp nhiều điều kiện        | Kết quả chính xác           |

---

**Nội dung Prompt kiểm thử logic:**

```
Vai trò: Bạn là Senior QA Engineer với kinh nghiệm viết unit test cho ứng dụng tài chính ngân hàng bằng JUnit 5 và Mockito.

Ngữ cảnh: SecureBank chuẩn bị đưa phân hệ kiểm soát giao dịch lên UAT. Tech Lead yêu cầu bộ unit test toàn diện cho 2 class: TransactionParser (parser JSON giao dịch) và LedgerBalanceCalculator (tính tổng số dư).

Công nghệ sử dụng:
- JUnit 5 (Jupiter)
- Mockito 4.x
- AssertJ hoặc Assertions thuần

Yêu cầu kiểm thử cho TransactionParser (Bài 1):
1. Sử dụng @BeforeEach để khởi tạo TransactionParser
2. Test với JSON hợp lệ: ít nhất 3 transactions khác nhau
3. Test với JSON null, rỗng, khoảng trắng
4. Test với JSON không phải array (object)
5. Test với JSON bị lỗi cú pháp
6. Test với các lỗi biên: id rỗng, amount âm, amount là chuỗi, status không hợp lệ
7. Test với sai định dạng transactionDate
8. Test với hỗn hợp dữ liệu: 2 đúng + 3 sai
9. Sử dụng @ParameterizedTest cho các test case tương tự
10. Kiểm tra số lượng log.warn được ghi (có thể không cần mock logger)

Yêu cầu kiểm thử cho LedgerBalanceCalculator (Bài 3):
1. Sử dụng @BeforeEach để khởi tạo calculator với dữ liệu mẫu
2. Test với accounts = null
3. Test với accounts = empty list
4. Test với branch = null hoặc rỗng
5. Test với account null trong list
6. Test với balance âm, balance = 0
7. Test với status null, status không ACTIVE
8. Test activeOnly = true: chỉ tính ACTIVE
9. Test activeOnly = false: tính tất cả status
10. Test với branch khác nhau
11. Test kết hợp nhiều điều kiện
12. Test phương thức calculateSafe với Optional
13. Test phương thức calculateBalanceWithThreshold với ngưỡng khác nhau

Ràng buộc kỹ thuật:
- Sử dụng @Mock và @InjectMocks nếu cần mock (cho TransactionParser không cần mock)
- Mỗi test method có @DisplayName mô tả bằng tiếng Việt
- Sử dụng các assertion: assertEquals, assertTrue, assertFalse, assertThrows, assertNotNull, assertIterableEquals
- Đặt tên test method theo format: should[Action]_When[Condition]
- Chú thích chi tiết bằng tiếng Việt cho từng test case
- Không sử dụng System.out.println trong test, sử dụng log hoặc assertions
- Đảm bảo test chạy độc lập, không phụ thuộc thứ tự

Yêu cầu đầu ra:
- 2 file test class: TransactionParserTest.java và LedgerBalanceCalculatorTest.java
- Code sạch, đúng conventions
- Giải thích ngắn gọn cho từng test case

Bắt đầu viết code test.
```

---

**Minh chứng chạy thực tế - Nội dung text log phản hồi của AI:**

---

```
Vai trò: Senior QA Engineer, chuyên viết unit test JUnit 5 và Mockito cho ứng dụng tài chính.

Nhiệm vụ: Viết bộ unit test cho 2 class:
1. TransactionParser (Bài 1) - Parse JSON giao dịch
2. LedgerBalanceCalculator (Bài 3) - Tính tổng số dư

Yêu cầu cụ thể:

A. Cho TransactionParser:
- Test JSON null, rỗng, sai cú pháp
- Test JSON hợp lệ: parse thành công
- Test lỗi biên: id rỗng, amount <= 0, amount là chuỗi "abc", status không hợp lệ, sai định dạng ngày
- Test hỗn hợp: 2 đúng + 3 sai => chỉ giữ 2 đúng

B. Cho LedgerBalanceCalculator:
- Test accounts null, empty list
- Test branch null, rỗng
- Test account null trong list
- Test balance âm, balance = 0 (bỏ qua)
- Test activeOnly=true: chỉ tính ACTIVE
- Test activeOnly=false: tính tất cả status
- Test lọc theo branch đúng

Ràng buộc:
- Dùng JUnit 5
- Không cần mock (2 class này không có dependency)
- @DisplayName tiếng Việt
- Assertions: assertEquals, assertTrue, assertFalse, assertNotNull, assertThrows
- Code sạch, ngắn gọn

Đầu ra: 2 file test class hoàn chỉnh.
```

---

**Minh chứng chạy thực tế - Nội dung phản hồi của AI:**

## 1. TransactionParserTest.java

```java
package com.securebank.parser;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;

import java.time.LocalDateTime;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

@DisplayName("TransactionParser - Unit Test")
class TransactionParserTest {

    private TransactionParser parser;

    @BeforeEach
    void setUp() {
        parser = new TransactionParser();
    }

    @Test
    @DisplayName("Parse JSON hợp lệ thành công")
    void shouldParseValidJson() {
        String json = """
            [
              {"id":"TXN001","amount":1500.50,"status":"SUCCESS","transactionDate":"2025-06-25T10:30:00"},
              {"id":"TXN002","amount":2000.00,"status":"FAILED","transactionDate":"2025-06-25T11:00:00"}
            ]
            """;

        List<TransactionDTO> result = parser.parseTransactions(json);

        assertEquals(2, result.size());
        assertEquals("TXN001", result.get(0).id());
        assertEquals(1500.50, result.get(0).amount());
        assertEquals("SUCCESS", result.get(0).status());
    }

    @ParameterizedTest
    @NullAndEmptySource
    @DisplayName("JSON null hoặc rỗng -> trả về empty list")
    void shouldReturnEmptyListForNullOrEmpty(String input) {
        List<TransactionDTO> result = parser.parseTransactions(input);
        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("JSON sai cú pháp -> trả về empty list")
    void shouldReturnEmptyListForMalformedJson() {
        String json = "{\"id\": \"TXN001\", \"amount\": 1000, "; // Thiếu dấu đóng

        List<TransactionDTO> result = parser.parseTransactions(json);

        assertNotNull(result);
        assertTrue(result.isEmpty());
    }

    @Test
    @DisplayName("Bỏ qua giao dịch có ID rỗng")
    void shouldSkipTransactionWhenIdEmpty() {
        String json = """
            [
              {"id":"","amount":1000,"status":"SUCCESS","transactionDate":"2025-06-25T10:30:00"},
              {"id":"TXN002","amount":2000,"status":"SUCCESS","transactionDate":"2025-06-25T11:00:00"}
            ]
            """;

        List<TransactionDTO> result = parser.parseTransactions(json);

        assertEquals(1, result.size());
        assertEquals("TXN002", result.get(0).id());
    }

    @Test
    @DisplayName("Bỏ qua giao dịch có amount <= 0")
    void shouldSkipTransactionWhenAmountNotPositive() {
        String json = """
            [
              {"id":"TXN001","amount":-500,"status":"SUCCESS","transactionDate":"2025-06-25T10:30:00"},
              {"id":"TXN002","amount":0,"status":"SUCCESS","transactionDate":"2025-06-25T11:00:00"},
              {"id":"TXN003","amount":1000,"status":"SUCCESS","transactionDate":"2025-06-25T12:00:00"}
            ]
            """;

        List<TransactionDTO> result = parser.parseTransactions(json);

        assertEquals(1, result.size());
        assertEquals("TXN003", result.get(0).id());
    }

    @Test
    @DisplayName("Bỏ qua giao dịch có amount là chuỗi không parse được")
    void shouldSkipTransactionWhenAmountIsInvalidString() {
        String json = """
            [
              {"id":"TXN001","amount":"abc","status":"SUCCESS","transactionDate":"2025-06-25T10:30:00"},
              {"id":"TXN002","amount":1000,"status":"SUCCESS","transactionDate":"2025-06-25T11:00:00"}
            ]
            """;

        List<TransactionDTO> result = parser.parseTransactions(json);

        assertEquals(1, result.size());
        assertEquals("TXN002", result.get(0).id());
    }

    @Test
    @DisplayName("Bỏ qua giao dịch có status không hợp lệ")
    void shouldSkipTransactionWhenStatusInvalid() {
        String json = """
            [
              {"id":"TXN001","amount":1000,"status":"PENDING","transactionDate":"2025-06-25T10:30:00"},
              {"id":"TXN002","amount":2000,"status":"SUCCESS","transactionDate":"2025-06-25T11:00:00"}
            ]
            """;

        List<TransactionDTO> result = parser.parseTransactions(json);

        assertEquals(1, result.size());
        assertEquals("TXN002", result.get(0).id());
    }

    @Test
    @DisplayName("Bỏ qua giao dịch có sai định dạng ngày")
    void shouldSkipTransactionWhenDateInvalid() {
        String json = """
            [
              {"id":"TXN001","amount":1000,"status":"SUCCESS","transactionDate":"invalid-date"},
              {"id":"TXN002","amount":2000,"status":"SUCCESS","transactionDate":"2025-06-25T11:00:00"}
            ]
            """;

        List<TransactionDTO> result = parser.parseTransactions(json);

        assertEquals(1, result.size());
        assertEquals("TXN002", result.get(0).id());
    }

    @Test
    @DisplayName("Hỗn hợp dữ liệu: 2 đúng + 3 sai -> chỉ giữ 2 đúng")
    void shouldKeepOnlyValidTransactions() {
        String json = """
            [
              {"id":"TXN001","amount":1500,"status":"SUCCESS","transactionDate":"2025-06-25T10:30:00"},
              {"id":"","amount":1000,"status":"SUCCESS","transactionDate":"2025-06-25T12:00:00"},
              {"id":"TXN003","amount":-500,"status":"FAILED","transactionDate":"2025-06-25T13:00:00"},
              {"id":"TXN004","amount":2000,"status":"PENDING","transactionDate":"2025-06-25T14:00:00"},
              {"id":"TXN005","amount":3000,"status":"FAILED","transactionDate":"2025-06-25T15:00:00"}
            ]
            """;

        List<TransactionDTO> result = parser.parseTransactions(json);

        assertEquals(2, result.size());
        assertEquals("TXN001", result.get(0).id());
        assertEquals("TXN005", result.get(1).id());
    }
}
```

## 2. LedgerBalanceCalculatorTest.java

```java
package com.bank.service;

import com.bank.model.Account;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

@DisplayName("LedgerBalanceCalculator - Unit Test")
class LedgerBalanceCalculatorTest {

    private LedgerBalanceCalculator calculator;
    private List<Account> sampleAccounts;

    @BeforeEach
    void setUp() {
        calculator = new LedgerBalanceCalculator();
        sampleAccounts = Arrays.asList(
            new Account("ACC001", "HCMC", "ACTIVE", 1500.00),
            new Account("ACC002", "HCMC", "INACTIVE", 2000.00),
            new Account("ACC003", "HCMC", "ACTIVE", -500.00),
            new Account("ACC004", "HCMC", "ACTIVE", 0.00),
            new Account("ACC005", "HCMC", "ACTIVE", 2500.00),
            new Account("ACC006", "HCM", "ACTIVE", 3000.00)
        );
    }

    @Test
    @DisplayName("accounts = null -> trả về 0")
    void shouldReturnZeroWhenAccountsNull() {
        double result = calculator.calculateBalanceForBranch(null, "HCMC", true);
        assertEquals(0.0, result);
    }

    @Test
    @DisplayName("accounts empty -> trả về 0")
    void shouldReturnZeroWhenAccountsEmpty() {
        double result = calculator.calculateBalanceForBranch(Collections.emptyList(), "HCMC", true);
        assertEquals(0.0, result);
    }

    @Test
    @DisplayName("branch = null -> trả về 0")
    void shouldReturnZeroWhenBranchNull() {
        double result = calculator.calculateBalanceForBranch(sampleAccounts, null, true);
        assertEquals(0.0, result);
    }

    @Test
    @DisplayName("branch rỗng -> trả về 0")
    void shouldReturnZeroWhenBranchEmpty() {
        double result = calculator.calculateBalanceForBranch(sampleAccounts, "", true);
        assertEquals(0.0, result);
    }

    @Test
    @DisplayName("Bỏ qua account null trong list")
    void shouldSkipNullAccounts() {
        List<Account> accounts = new ArrayList<>(sampleAccounts);
        accounts.add(null);
        accounts.add(null);

        double result = calculator.calculateBalanceForBranch(accounts, "HCMC", true);
        double expected = 1500.00 + 2500.00; // ACC001 + ACC005
        assertEquals(expected, result);
    }

    @Test
    @DisplayName("Bỏ qua account có balance <= 0")
    void shouldSkipNonPositiveBalance() {
        List<Account> accounts = Arrays.asList(
            new Account("ACC001", "HCMC", "ACTIVE", 1000.00),
            new Account("ACC002", "HCMC", "ACTIVE", 0.00),
            new Account("ACC003", "HCMC", "ACTIVE", -500.00)
        );

        double result = calculator.calculateBalanceForBranch(accounts, "HCMC", true);
        assertEquals(1000.00, result);
    }

    @Test
    @DisplayName("activeOnly=true -> chỉ tính ACTIVE")
    void shouldCalculateOnlyActiveAccounts() {
        double result = calculator.calculateBalanceForBranch(sampleAccounts, "HCMC", true);
        double expected = 1500.00 + 2500.00; // ACC001 + ACC005
        assertEquals(expected, result);
    }

    @Test
    @DisplayName("activeOnly=false -> tính tất cả status")
    void shouldCalculateAllAccounts() {
        double result = calculator.calculateBalanceForBranch(sampleAccounts, "HCMC", false);
        double expected = 1500.00 + 2000.00 + 2500.00; // ACC001 + ACC002 + ACC005
        assertEquals(expected, result);
    }

    @Test
    @DisplayName("Lọc đúng branch - chỉ tính account thuộc HCMC")
    void shouldFilterByBranchCorrectly() {
        double result = calculator.calculateBalanceForBranch(sampleAccounts, "HCMC", true);
        assertEquals(4000.00, result); // ACC001 + ACC005
    }

    @Test
    @DisplayName("Branch khác HCMC -> không tính account nào")
    void shouldReturnZeroForNonExistentBranch() {
        double result = calculator.calculateBalanceForBranch(sampleAccounts, "XYZ", true);
        assertEquals(0.0, result);
    }

    @Test
    @DisplayName("Kết hợp nhiều điều kiện lọc")
    void shouldCombineAllFilters() {
        List<Account> accounts = Arrays.asList(
            new Account("ACC001", "HCMC", "ACTIVE", 100.00),
            new Account("ACC002", "HCMC", "INACTIVE", 200.00),
            new Account("ACC003", "HCMC", "ACTIVE", -300.00),
            new Account("ACC004", "HCMC", "ACTIVE", 400.00),
            new Account("ACC005", "HCM", "ACTIVE", 500.00)
        );

        double result = calculator.calculateBalanceForBranch(accounts, "HCMC", true);
        double expected = 100.00 + 400.00; // ACC001 + ACC004
        assertEquals(expected, result);
    }
}
```

```

```
