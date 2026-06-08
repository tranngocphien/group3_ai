# Bảng Chấm Điểm Sơ Bộ (Scoring Rubric)

**Tên bài toán:** Trợ lý RAG Tra Cứu Nhanh Cẩm Nang Xử Lý Sự Cố Trạm BTS  
**Mã use case:** UC-FIELDOPS-001  
**Ngày đánh giá:** 2026-06-08

---

## Bảng Điểm Theo Tiêu Chí

| # | Tiêu chí | Trọng số | Điểm tối đa | Điểm ước tính | Nhận xét |
|---|---|---|---|---|---|
| 1 | Tính khả thi của dữ liệu | 25% | 25 | 22 | Tài liệu SOP dạng PDF sẵn có, dễ số hóa. Rủi ro nhỏ nếu tài liệu chứa thông tin nhạy cảm cần loại bỏ trước khi nạp |
| 2 | Mức độ lặp lại của tác vụ | 20% | 20 | 18 | Kỹ sư hiện trường tra cứu SOP nhiều lần mỗi ngày — tác vụ có tần suất cao, rất phù hợp để tự động hóa bằng AI |
| 3 | Khả năng đo lường hiệu quả | 20% | 20 | 16 | Có thể đo bằng FTFR, thời gian tra cứu và số lần leo thang (escalation). Cần thiết lập baseline trước khi thí điểm |
| 4 | Rủi ro bảo mật | 20% | 20 | 14 | Rủi ro trung bình: tài liệu SOP kỹ thuật không phải dữ liệu cá nhân, nhưng có thể chứa thông số kỹ thuật nhạy cảm. Cần kiểm soát quyền truy cập tài liệu nguồn |
| 5 | Sự tham gia của con người (HITL) | 15% | 15 | 13 | Đã có điểm kiểm duyệt rõ ràng tại 4 giai đoạn. Cần bổ sung cơ chế phản hồi (feedback loop) sau mỗi ca sự cố |

**Tổng điểm ước tính: 83 / 100**

---

## Phân Tích Chi Tiết Từng Tiêu Chí

### 1. Tính Khả Thi Của Dữ Liệu — 22/25

**Điểm mạnh:**
- Dữ liệu đầu vào là PDF tĩnh, không phụ thuộc hệ thống thời gian thực
- Định dạng PDF phổ biến, dễ xử lý bằng các thư viện mã nguồn mở
- Không cần thu thập dữ liệu mới — tận dụng tài liệu hiện có

**Điểm trừ:**
- Cần quy trình làm sạch (sanitization) trước khi nạp để loại bỏ thông tin nhạy cảm
- Chất lượng OCR của PDF scan có thể ảnh hưởng đến độ chính xác truy xuất

---

### 2. Mức Độ Lặp Lại — 18/20

**Điểm mạnh:**
- Kỹ sư tra cứu SOP ước tính 3–5 lần/ngày (dữ liệu mô phỏng)
- Các loại sự cố phổ biến (nguồn điện, module quang) có tính lặp lại cao
- Tiết kiệm thời gian tích lũy lớn khi nhân với toàn bộ đội ngũ

**Điểm trừ:**
- Một số sự cố phức tạp/hiếm gặp vẫn cần kinh nghiệm chuyên gia, không thể chuẩn hóa hoàn toàn

---

### 3. Khả Năng Đo Lường — 16/20

**Điểm mạnh:**
- KPI rõ ràng: FTFR, thời gian tra cứu, tỷ lệ leo thang
- Có thể đo tự động qua log hệ thống

**Điểm trừ:**
- Cần baseline data trước thí điểm (hiện chưa có số liệu thật)
- Một số giá trị như "chất lượng quyết định" khó lượng hóa

---

### 4. Rủi Ro Bảo Mật — 14/20

**Điểm mạnh:**
- SOP là tài liệu nội bộ, không chứa PII của khách hàng
- Hệ thống chạy nội bộ (on-premise hoặc private cloud), không expose ra ngoài

**Điểm trừ:**
- Thông số kỹ thuật thiết bị có thể là thông tin độc quyền (IP)
- Rủi ro nếu tài liệu SOP cũ/sai phiên bản được nạp nhầm
- Cần kiểm soát ai được phép nạp/cập nhật tài liệu nguồn

---

### 5. Sự Tham Gia Con Người (HITL) — 13/15

**Điểm mạnh:**
- Đã xác định 4 điểm kiểm duyệt rõ ràng
- Có cơ chế gắn nhãn `[CẦN KIỂM DUYỆT]` cho phản hồi nhạy cảm
- Bắt buộc xác nhận thủ công cho thông số điện

**Điểm trừ:**
- Chưa có feedback loop chính thức để cải thiện tài liệu nguồn dựa trên câu hỏi thực tế
- Cần quy trình escalation rõ hơn khi AI liên tục không tìm được câu trả lời

---

## Tổng Kết

| Mức đánh giá | Điểm | Khuyến nghị |
|---|---|---|
| Xuất sắc | 90–100 | Triển khai ngay |
| **Tốt (bài toán này)** | **80–89** | **Triển khai thí điểm với kiểm soát rủi ro** |
| Trung bình | 70–79 | Cần cải thiện trước khi thí điểm |
| Cần xem xét lại | < 70 | Đánh giá lại phạm vi hoặc phương án |

**Kết luận:** Bài toán đạt **83/100** — phù hợp để triển khai thí điểm ở quy mô nhỏ với đội kỹ sư tình nguyện, kèm theo cơ chế giám sát HITL chặt chẽ trong 30 ngày đầu.
