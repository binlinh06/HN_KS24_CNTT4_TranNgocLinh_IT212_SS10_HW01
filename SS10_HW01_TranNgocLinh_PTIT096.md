## Đáp án: **Chọn Phương án B (Antigravity + Index toàn bộ dự án)**

### Lý do chọn phương án B

* **Có khả năng phân tích toàn bộ mã nguồn (project-level analysis)**:

  * Antigravity index toàn bộ thư mục `Guai-api`, vì vậy AI hiểu được mối liên kết giữa **Controller → Service → Repository → Security Filter**.
  * Có thể lần theo toàn bộ luồng xử lý của API `/api/v1/checkout` thay vì chỉ nhìn từng đoạn mã riêng lẻ.

* **Giữ được đầy đủ ngữ cảnh (Context Preservation)**:

  * AI không chỉ đọc một file mà còn hiểu cách các class gọi lẫn nhau.
  * Có thể xác định đúng:

    * Pre-conditions
    * Main Flow
    * Exception Flow
    * Security Flow (JWT Filter)
  * Đây chính là yêu cầu của tài liệu **SRS**.

* **Đúng với mục tiêu của Session 10**

  * Session 10 hướng đến việc sử dụng AI để **phân tích dự án quy mô lớn**, không chỉ giải thích từng đoạn code.
  * Antigravity được thiết kế để:

    * Index toàn bộ source code.
    * Hiểu dependency giữa các file.
    * Tổng hợp nghiệp vụ ở mức hệ thống.
    * Sinh tài liệu kỹ thuật (SRS, Use Case, Design Document...) từ toàn bộ project.

* **Tự động tổng hợp tài liệu**

  * Chỉ cần một prompt, AI có thể tạo Use Case hoàn chỉnh.
  * Giảm rất nhiều thời gian đọc code thủ công.

---

# Loại trừ phương án A (VSCode + GitHub Copilot)

### Rủi ro

* Chỉ phân tích **từng file riêng lẻ**.
* Không nhìn được toàn bộ luồng xử lý giữa các lớp.
* Người dùng phải tự ghép thông tin từ nhiều câu trả lời.
* Dễ bỏ sót:

  * bước xác thực JWT,
  * xử lý transaction,
  * exception,
  * repository được gọi ở đâu.

### Context Loss

* Mỗi lần hỏi Copilot thường chỉ tập trung vào phần code đang mở.
* AI không giữ được đầy đủ ngữ cảnh của toàn bộ hệ thống.
* Khi chuyển sang file khác, AI khó liên kết chính xác với những gì đã phân tích trước đó.

### Kết luận

* Phù hợp để **giải thích code**.
* Không tối ưu để **phân tích nghiệp vụ xuyên suốt nhiều tầng kiến trúc**.

---

# Loại trừ phương án C (Copy code vào ChatGPT/Gemini)

### Rủi ro

* Phải chọn thủ công các file liên quan.
* Dễ bỏ sót file quan trọng.
* Nếu thiếu chỉ một file (ví dụ JWT Filter hoặc Service), tài liệu SRS sẽ không đầy đủ.

### Context Loss

* Giới hạn số lượng token.
* Khi project lớn:

  * Không thể dán toàn bộ source code.
  * Phải cắt bớt nội dung.
  * AI chỉ phân tích phần được cung cấp.
* Không thể tự khám phá các dependency còn thiếu trong dự án.

### Các hạn chế khác

* Mất nhiều thời gian copy/paste.
* Khó cập nhật khi mã nguồn thay đổi.
* Không phù hợp với dự án enterprise có hàng trăm hoặc hàng nghìn file.

---

# Kết luận

* **Phương án được chọn:** **B – Antigravity (version 1.23+)**
* **Lý do:** Antigravity có khả năng index toàn bộ dự án, giữ đầy đủ ngữ cảnh giữa các thành phần (Controller, Service, Repository, JWT Security Filter), phân tích luồng nghiệp vụ xuyên suốt và tự động tổng hợp thành tài liệu SRS (Use Case gồm Pre-conditions, Main Flow, Exceptions). Đây là cách tiếp cận phù hợp nhất với mục tiêu của Session 10 là khai thác AI để phân tích và tài liệu hóa các dự án mã nguồn lớn.
* **Loại trừ A:** Chỉ giải thích từng file riêng lẻ, người dùng phải tự tổng hợp, dễ xảy ra thất thoát ngữ cảnh khi phân tích nhiều thành phần.
* **Loại trừ C:** Bị giới hạn bởi việc sao chép thủ công và giới hạn ngữ cảnh (token), dễ thiếu file hoặc bỏ sót dependency nên tài liệu SRS có thể không phản ánh đầy đủ nghiệp vụ của hệ thống.
