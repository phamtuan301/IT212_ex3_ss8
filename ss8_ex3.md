1. Phân tích các điểm vi phạm Clean Code của đoạn mã ban đầu

Đoạn mã gốc tuy hoạt động đúng chức năng nhưng vi phạm nhiều nguyên tắc Clean Code và chưa phù hợp với môi trường Production.

1. Biến đặt tên không rõ nghĩa
   double total

Tên biến quá ngắn, nên đổi thành:

double totalBalance
List<Account> list

Tên list không thể hiện nội dung.

Nên đổi thành

accounts
Account a

Đặt tên quá ngắn.

Nên đổi thành

account
2. Quá nhiều if lồng nhau

Đoạn code có tới 5 cấp lồng nhau.

if(list != null){

    if(a != null){

        if(branch){

            if(activeOnly){

                if(balance > 0){

                }

            }

        }

    }

}

Đây là dấu hiệu điển hình của code khó đọc, khó bảo trì.

Nên dùng:

Guard Clauses
Return Early
3. Hàm làm quá nhiều việc

calc() đồng thời:

kiểm tra null
lọc chi nhánh
lọc trạng thái
kiểm tra số dư
cộng tổng

Vi phạm nguyên tắc Single Responsibility.

4. So sánh String không an toàn
   a.getBranch().equals(branch)

Nếu getBranch() trả về null sẽ phát sinh NullPointerException.

Nên viết

branch.equals(account.getBranch())

hoặc

Objects.equals(branch, account.getBranch())
5. Hard-code String
   "ACTIVE"

Nên thay bằng:

Enum
Constant
6. Không dùng Stream API

Java 17 khuyến khích dùng Stream để:

filter
map
reduce

Code ngắn hơn và dễ đọc hơn.

7. Không có Logging

Nếu xảy ra lỗi hoặc cần theo dõi quá trình tính toán thì hoàn toàn không có log.

8. Không có @Transactional

Nếu đây là Service trong Spring Boot thì nên dùng

@Transactional(readOnly = true)

để tối ưu transaction.

9. Không xử lý danh sách null

Hiện tại

if(list != null)

làm tăng mức lồng nhau.

Nên

if(accounts == null){
return 0;
}
10. Thiếu comment

Không có mô tả mục đích của phương thức.

2. Chuỗi Prompt Refinement Chain
   Vòng 1 – Robustness & Clean Code
   Writing

Bạn là Senior Java Developer.

Hãy refactor đoạn code Java sau theo tiêu chuẩn Clean Code.

Yêu cầu:

Không thay đổi nghiệp vụ.
Loại bỏ toàn bộ if-else lồng nhau bằng Guard Clauses hoặc Return Early.
Đổi tên toàn bộ biến cho có ý nghĩa:
list → accounts
a → account
total → totalBalance
Viết code dễ đọc.
Không sử dụng Stream API ở vòng này.
Giữ Java 17 compatible.
Giải thích ngắn gọn các thay đổi trước khi xuất code.
Vòng 2 – Maintainability & OOP
Writing

Tiếp tục cải tiến đoạn code đã refactor ở vòng trước.

Yêu cầu:

Chuyển toàn bộ vòng lặp sang Java 17 Stream API.
Giảm số dòng code tối đa.
Tăng khả năng bảo trì.
Nếu class thuộc Spring Boot Service thì bổ sung:
@Transactional(readOnly = true)
Giữ nguyên nghiệp vụ.
Giải thích các điểm cải tiến trước khi sinh code.
Vòng 3 – Logging & Context Tuning
Writing

Tiếp tục tối ưu đoạn code ở vòng trước.

Yêu cầu:

Tích hợp Lombok @Slf4j.
Ghi log.info:
số lượng Account được duyệt.
tổng Balance tính được.
Không thay đổi logic nghiệp vụ.
Code phải đạt Production-ready.
Tuân thủ Clean Code.
Java 17 compatible.
Xuất phiên bản hoàn chỉnh cuối cùng.
3. Minh chứng chạy thực tế (phản hồi AI ở vòng cuối)

Phân tích cải tiến

Đoạn mã đã được tối ưu theo các tiêu chí:

Loại bỏ hoàn toàn if lồng nhau bằng Guard Clauses.
Đổi tên biến rõ nghĩa.
Chuyển sang Java Stream API.
Bổ sung @Transactional(readOnly = true) cho môi trường Spring Boot.
Tích hợp Lombok @Slf4j để ghi log số lượng tài khoản được xử lý và tổng số dư tính được.
Mã nguồn ngắn gọn, dễ đọc và dễ bảo trì hơn.
Mã nguồn Java hoàn chỉnh
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Objects;

@Slf4j
@Service
public class LedgerBalanceCalculator {

    @Transactional(readOnly = true)
    public double calculateTotalBalance(List<Account> accounts,
                                        String branch,
                                        boolean activeOnly) {

        if (accounts == null || accounts.isEmpty()) {
            log.info("No accounts found. Total balance = 0");
            return 0;
        }

        long processedAccounts = accounts.stream()
                .filter(Objects::nonNull)
                .count();

        double totalBalance = accounts.stream()
                .filter(Objects::nonNull)
                .filter(account -> Objects.equals(branch, account.getBranch()))
                .filter(account -> !activeOnly || "ACTIVE".equals(account.getStatus()))
                .filter(account -> account.getBalance() > 0)
                .mapToDouble(Account::getBalance)
                .sum();

        log.info("Processed accounts: {}", processedAccounts);
        log.info("Total balance: {}", totalBalance);

        return totalBalance;
    }
}
Kết quả sau khi tối ưu
Áp dụng Guard Clauses để giảm mức lồng nhau của điều kiện.
Tên phương thức và biến được đặt rõ ràng (calculateTotalBalance, accounts, account, totalBalance).
Sử dụng Java Stream API giúp mã nguồn ngắn gọn và dễ bảo trì.
Thêm @Transactional(readOnly = true) để tối ưu truy vấn trong Spring Boot.
Tích hợp @Slf4j với log.info để theo dõi số lượng tài khoản được xử lý và tổng số dư tính được.
Mã nguồn đáp ứng tiêu chí Clean Code và sẵn sàng sử dụng trong môi trường production.