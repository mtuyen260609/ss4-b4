# BÀI 4: Phân tích & Lựa chọn 

## Đáp án

**Lựa chọn: Phương án B.**

---

# Giải thích

Phương án **B** là lựa chọn tối ưu nhất vì đây là một Prompt lặp (Iterative Prompting) có tính cụ thể và đầy đủ về yêu cầu kỹ thuật. Prompt không chỉ nêu vấn đề mà còn chỉ rõ nguyên nhân khiến chương trình chạy chậm, thuật toán cần sử dụng để tối ưu và các ràng buộc phải tuân thủ.

Cụ thể, Prompt B cung cấp đầy đủ các thông tin sau:

* Chỉ rõ thuật toán hiện tại là **đệ quy (Recursive Fibonacci)**.
* Chỉ ra độ phức tạp hiện tại là **O(2ⁿ)** nên gây treo chương trình khi `n = 50`.
* Yêu cầu sử dụng **Dynamic Programming (Tabulation hoặc Memoization)**.
* Đặt mục tiêu đưa độ phức tạp thời gian xuống **O(N)**.
* Quy định độ phức tạp bộ nhớ mong muốn là **O(1)** hoặc **O(N)**.
* Giữ nguyên kiểu trả về **long** để không làm thay đổi giao diện của hàm.

Nhờ các ràng buộc rõ ràng này, AI sẽ hiểu chính xác mục tiêu cần đạt được và ít có khả năng sinh ra lời giải không phù hợp.

---

# Phân tích theo các tiêu chí của Prompt

## 1. Mục tiêu (Task)

Prompt yêu cầu rõ:

> Tối ưu lại hàm `fib()` bằng kỹ thuật Dynamic Programming.

AI biết chính xác phải thay đổi thuật toán chứ không chỉ chỉnh sửa cú pháp.

---

## 2. Ngữ cảnh (Context)

Prompt nêu rõ:

* Hàm hiện tại sử dụng đệ quy.
* Độ phức tạp quá lớn.
* Chương trình bị treo khi tính `fib(50)`.

Điều này giúp AI hiểu lý do cần tối ưu.

---

## 3. Ràng buộc (Constraints)

Prompt quy định đầy đủ:

* Sử dụng Dynamic Programming.
* Có thể dùng Tabulation hoặc Memoization.
* Độ phức tạp thời gian phải đạt **O(N)**.
* Độ phức tạp bộ nhớ **O(1)** hoặc **O(N)**.
* Không thay đổi kiểu trả về `long`.

Đây là các ràng buộc kỹ thuật rất quan trọng để đảm bảo lời giải đáp ứng đúng yêu cầu.

---

## 4. Thông số thuật toán

Prompt chỉ rõ các thông số cần đạt:

* Thuật toán cũ: **O(2ⁿ)**.
* Thuật toán mới: **O(N)**.
* Không gian: **O(1)** hoặc **O(N)**.

Việc nêu rõ các chỉ tiêu về độ phức tạp giúp AI lựa chọn giải pháp tối ưu thay vì chỉ đưa ra một cách viết khác.

---

# Phân tích nhược điểm của các phương án còn lại

## Phương án A

> "Code chạy chậm quá, viết lại bằng thuật toán khác tối ưu hơn giúp tôi."

### Ưu điểm

* Có đề cập đến việc tối ưu.

### Nhược điểm

* Không chỉ rõ nguyên nhân chương trình chạy chậm.
* Không nêu thuật toán cần sử dụng.
* Không yêu cầu Dynamic Programming.
* Không đưa ra mục tiêu về độ phức tạp thời gian.
* Không có ràng buộc về bộ nhớ.
* Không yêu cầu giữ nguyên kiểu trả về.

### Nguy cơ

AI có thể:

* Chỉ viết lại theo kiểu lặp thông thường.
* Dùng thuật toán khác không đúng mong muốn.
* Thay đổi kiểu dữ liệu.
* Không đạt được mức tối ưu cần thiết.

Prompt quá chung chung nên kết quả không ổn định.

---

## Phương án C

> "Hãy viết lại code tính Fibonacci bằng cách sử dụng Java Stream API để code chạy song song (parallel) cho nhanh hơn."

### Nhược điểm

Phương án này không phù hợp với bản chất của bài toán.

Java Stream API được thiết kế để xử lý tập hợp dữ liệu (Collection) và các thao tác trên luồng dữ liệu, không phải để tối ưu thuật toán Fibonacci.

Việc sử dụng Parallel Stream không giải quyết nguyên nhân cốt lõi là thuật toán đệ quy có độ phức tạp **O(2ⁿ)**. Chương trình vẫn phải thực hiện rất nhiều phép tính lặp lại, nên hiệu năng không được cải thiện đáng kể.

Ngoài ra, việc tạo và quản lý nhiều luồng còn phát sinh chi phí (overhead), có thể khiến chương trình chậm hơn đối với bài toán này.

---

# Kết luận

Trong ba phương án, **Phương án B** là lựa chọn tối ưu nhất vì:

* Xác định rõ nguyên nhân gây chậm.
* Chỉ rõ thuật toán cần sử dụng là **Dynamic Programming**.
* Đưa ra các ràng buộc kỹ thuật cụ thể về độ phức tạp thời gian và bộ nhớ.
* Giữ nguyên kiểu trả về của hàm.
* Thể hiện đúng kỹ thuật **Iterative Prompting**, tức là phản hồi lại kết quả ban đầu của AI bằng những yêu cầu cụ thể để AI tạo ra lời giải tối ưu hơn.

Do đó, **đáp án đúng là B**.
