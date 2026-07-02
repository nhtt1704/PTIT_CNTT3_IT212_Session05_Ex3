
# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Quy trình Cải tiến đầu ra - Robustness & Maintainability)

### 1. Phân tích các lỗ hổng nghiêm trọng của mã nguồn ban đầu

Đoạn mã gốc gặp phải 4 lỗ hổng chí mạng khi triển khai trên môi trường Production (nhất là với hệ thống tài chính):

* **Vấn đề Transaction (Tính nguyên tử - Atomicity):** Không có cơ chế quản lý giao dịch (như `@Transactional`). Nếu lệnh `accountRepository.save(from)` thành công nhưng lệnh `save(to)` thất bại (do rớt mạng, lỗi DB), tiền trong tài khoản gửi sẽ bị trừ nhưng tài khoản nhận không được cộng. Dữ liệu bị bất đồng bộ nghiêm trọng.
* **Thiếu Validation dữ liệu đầu vào:** * Không kiểm tra số tiền chuyển (`amount`): Kẻ gian có thể truyền số tiền âm (`-1000`) để "hack" tiền (tài khoản gửi được cộng, tài khoản nhận bị trừ).
    * Không kiểm tra số dư: Tài khoản gửi có thể bị trừ xuống số âm.
    * Không kiểm tra chuyển tiền cho chính mình (`fromAccountId == toAccountId`).
* **Lỗi NullPointerException (Bắt Exception kém):** Hàm `findById().orElse(null)` trả về `null` nếu không tìm thấy tài khoản. Ngay dòng tiếp theo gọi `from.getBalance()` sẽ lập tức gây ra lỗi sập hệ thống (NPE) thay vì ném ra một ngoại lệ nghiệp vụ có ý nghĩa.
* **Thiếu Logging (Audit Trail):** Giao dịch tài chính bắt buộc phải có log (nhật ký) ghi lại ai chuyển cho ai, bao nhiêu tiền, lúc nào, thành công hay thất bại để truy vết và đối soát. Đoạn code này hoàn toàn mù mờ về trạng thái.

---

### 2. Chuỗi 3 Prompt Cải tiến đầu ra (Iterative Prompting)

**Vòng 1 (Robustness - Xử lý tính mạnh mẽ):**
> **Prompt 1:** "Tôi có đoạn code Java chuyển tiền `AccountService`. Hãy đóng vai trò là Senior Java Developer. Hãy sửa lại hàm `transfer` này để đảm bảo tính an toàn (Robustness). Yêu cầu:
> 1. Kiểm tra tài khoản null (nếu null ném `AccountNotFoundException`).
> 2. Kiểm tra `amount` <= 0 (ném `InvalidAmountException`).
> 3. Kiểm tra số dư tài khoản gửi có đủ để chuyển không (ném `InsufficientBalanceException`).
> 4. Kiểm tra tài khoản gửi và nhận không được trùng nhau."

**Vòng 2 (Maintainability/Clean Code - Tính bảo trì):**
> **Prompt 2:** "Rất tốt. Bây giờ hãy nâng cấp đoạn code trên lên chuẩn Clean Code và Production-ready trong Spring Boot:
> 1. Thêm annotation `@Transactional` vào phương thức để đảm bảo tính ACID (nếu lỗi ở bất kỳ đâu thì rollback toàn bộ).
> 2. Tích hợp thư viện Lombok bằng cách dùng `@Slf4j` để log thông tin chi tiết: log info khi bắt đầu giao dịch, khi giao dịch thành công và log error/warn nếu có lỗi xảy ra. 
> 3. Tối ưu Dependency Injection bằng constructor injection (dùng `@RequiredArgsConstructor`)."

**Vòng 3 (Context-specific Tuning - Tinh chỉnh ngữ cảnh & Kiểm thử):**
> **Prompt 3:** "Tuyệt vời. Cuối cùng, hãy thực hiện 2 việc sau để hoàn thiện:
> 1. Đổi kiểu trả về của hàm `transfer` từ `void` sang một class `TransactionResult` (chứa thuộc tính `boolean success`, `String message`, `String transactionId`).
> 2. Viết một lớp Unit Test bằng JUnit 5 và Mockito (`AccountServiceTest`) chỉ để test riêng cho kịch bản: 'Chuyển tiền thất bại do tài khoản gửi không đủ số dư' (mong đợi ném ra `InsufficientBalanceException` và không gọi hàm save)."

---

### 3. Mã nguồn Java và Test Case đã tối ưu do AI sinh ra

Dưới đây là kết quả mã nguồn hoàn thiện và lớp kiểm thử sau khi chạy qua 3 vòng cải tiến:

#### Mã nguồn `AccountService.java` và `TransactionResult.java`

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.UUID;

@Service
@RequiredArgsConstructor
@Slf4j
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public TransactionResult transfer(Long fromAccountId, Long toAccountId, double amount) {
        String txId = UUID.randomUUID().toString();
        log.info("[TxID: {}] Bắt đầu giao dịch chuyển {} từ tài khoản {} sang tài khoản {}", txId, amount, fromAccountId, toAccountId);

        // 1. Validation cơ bản
        if (amount <= 0) {
            log.warn("[TxID: {}] Số tiền chuyển không hợp lệ: {}", txId, amount);
            throw new InvalidAmountException("Số tiền chuyển phải lớn hơn 0");
        }
        if (fromAccountId.equals(toAccountId)) {
            log.warn("[TxID: {}] Tài khoản gửi và nhận trùng nhau: {}", txId, fromAccountId);
            throw new InvalidAmountException("Không thể tự chuyển tiền cho chính mình");
        }

        // 2. Fetch data và kiểm tra tồn tại
        Account from = accountRepository.findById(fromAccountId)
                .orElseThrow(() -> {
                    log.error("[TxID: {}] Không tìm thấy tài khoản gửi: {}", txId, fromAccountId);
                    return new AccountNotFoundException("Tài khoản gửi không tồn tại");
                });

        Account to = accountRepository.findById(toAccountId)
                .orElseThrow(() -> {
                    log.error("[TxID: {}] Không tìm thấy tài khoản nhận: {}", txId, toAccountId);
                    return new AccountNotFoundException("Tài khoản nhận không tồn tại");
                });

        // 3. Kiểm tra số dư
        if (from.getBalance() < amount) {
            log.warn("[TxID: {}] Số dư không đủ. Số dư hiện tại: {}, Yêu cầu: {}", txId, from.getBalance(), amount);
            throw new InsufficientBalanceException("Tài khoản không đủ số dư để thực hiện giao dịch");
        }

        // 4. Thực hiện trừ/cộng tiền
        from.setBalance(from.getBalance() - amount);
        to.setBalance(to.getBalance() + amount);

        accountRepository.save(from);
        accountRepository.save(to);

        log.info("[TxID: {}] Giao dịch thành công", txId);
        return new TransactionResult(true, "Chuyển tiền thành công", txId);
    }
}

// --- DTO & Exceptions (Mô phỏng) ---

@lombok.Data
@lombok.AllArgsConstructor
class TransactionResult {
    private boolean success;
    private String message;
    private String transactionId;
}

class AccountNotFoundException extends RuntimeException { public AccountNotFoundException(String msg) { super(msg); } }
class InvalidAmountException extends RuntimeException { public InvalidAmountException(String msg) { super(msg); } }
class InsufficientBalanceException extends RuntimeException { public InsufficientBalanceException(String msg) { super(msg); } }