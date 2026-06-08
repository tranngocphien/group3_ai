# Phiếu Mô Tả Trường Hợp Sử Dụng (One-Pager)

**Tên bài toán:** Trợ lý RAG Tra Cứu Nhanh Cẩm Nang Xử Lý Sự Cố Trạm BTS  
**Mã use case:** UC-FIELDOPS-001  
**Phiên bản:** 1.0 — Buổi 1 (Phác thảo ban đầu)  
**Ngày:** 2026-06-08

---

## 1. Bối Cảnh & Vấn Đề

Kỹ sư hiện trường tại các trạm BTS phải tra cứu Quy trình Vận hành Chuẩn (SOP) dày hàng trăm trang trên thiết bị di động khi đang xử lý sự cố. Việc này dẫn đến:

- Thời gian tra cứu kéo dài (ước tính 10–20 phút/lần tìm thủ công)
- Dễ bỏ sót bước xử lý quan trọng
- Tỷ lệ giải quyết sự cố ngay lần đầu (First Time Fix Rate) thấp (~60% theo giả định mô phỏng)

---

## 2. Người Dùng Chính (Primary User)

| Vai trò | Mô tả |
|---|---|
| Kỹ sư hiện trường (Field Engineer) | Người trực tiếp xử lý sự cố tại trạm BTS, cần tra cứu SOP nhanh trên điện thoại/tablet |
| Chuyên viên hỗ trợ tuyến đầu (L1 Support) | Hỗ trợ từ xa, cần xác nhận quy trình trước khi hướng dẫn kỹ sư hiện trường |

---

## 3. Đầu Vào Dự Kiến (Input)

| Loại đầu vào | Ví dụ (dữ liệu mô phỏng) |
|---|---|
| Câu hỏi tự nhiên bằng tiếng Việt | _"Trạm BTS mất nguồn điện DC48V, kiểm tra gì trước tiên?"_ |
| Mô tả mã lỗi (error code) | _"Lỗi ALM-0023 trên module quang, xử lý thế nào?"_ |
| Tên thiết bị + triệu chứng | _"Module RRU model [MÔ PHỎNG-RRU-X] báo đỏ đèn VSWR"_ |
| Tài liệu SOP PDF (do quản trị viên nạp vào) | 3–5 file PDF hướng dẫn xử lý sự cố (mô phỏng, không dùng tài liệu thật) |

---

## 4. Đầu Ra Mong Muốn (Output)

- Câu trả lời ngắn gọn, tối đa 5 bước hành động
- Trích dẫn rõ ràng: **tên tài liệu nguồn + số trang** (ví dụ: _Nguồn: SOP-Nguon-Dien-v1.pdf, trang 34_)
- Cảnh báo rõ nếu câu hỏi **nằm ngoài phạm vi tài liệu** → AI từ chối trả lời, không tự suy diễn
- Gắn nhãn mức độ an toàn: `[AN TOÀN ĐỂ THỰC HIỆN]` hoặc `[CẦN KIỂM DUYỆT KỸ THUẬT]`

---

## 5. Giá Trị Kỳ Vọng

| Chỉ số | Trước khi có AI (mô phỏng) | Sau khi có AI (kỳ vọng) |
|---|---|---|
| Thời gian tra cứu SOP | ~15 phút/lần | < 2 phút/lần |
| First Time Fix Rate | ~60% | ~85% |
| Số bước sai do tra cứu nhầm | Cao (không đo được) | Gần 0 (có trích dẫn nguồn) |
| Thời gian đào tạo kỹ sư mới | Dài | Giảm nhờ trợ lý AI hỗ trợ on-the-job |

> **Lưu ý:** Tất cả số liệu trên là **dữ liệu mô phỏng** phục vụ mục đích học tập. Không phản ánh số liệu thực tế của bất kỳ đơn vị nào.

---

## 6. Phạm Vi MVP (Sản Phẩm Khả Dụng Tối Thiểu)

### Trong phạm vi MVP

- Nạp 3 file PDF SOP mô phỏng (sự cố nguồn điện, module quang, cáp kết nối)
- Trả lời câu hỏi dựa **chỉ** trên nội dung tài liệu đã nạp
- Trích dẫn tên file + số trang cụ thể
- Từ chối trả lời nếu thông tin không có trong tài liệu

### Ngoài phạm vi MVP (để đảm bảo an toàn)

- Không kết nối dữ liệu vận hành thời gian thực
- Không tự cập nhật SOP mới (cần quản trị viên phê duyệt trước)
- Không đưa ra quyết định thay thiết bị tự động
- Không xử lý thông tin cá nhân (tên kỹ sư, ID nhân viên, vị trí GPS thật)
- Không hỗ trợ tiếng Anh hoặc ngôn ngữ khác trong MVP

---

## 7. Điểm Dừng Kiểm Duyệt Con Người (HITL — Human-in-the-Loop)

| Điểm kiểm duyệt | Ai kiểm duyệt | Hành động |
|---|---|---|
| **Trước khi nạp tài liệu SOP** | Quản lý kỹ thuật / chuyên gia nội dung | Xác nhận tài liệu đúng phiên bản, không chứa thông tin nhạy cảm |
| **Khi AI trả lời có gắn nhãn `[CẦN KIỂM DUYỆT]`** | Kỹ sư cao cấp / L2 Support | Xem xét câu trả lời trước khi kỹ sư hiện trường thực hiện |
| **Khi câu hỏi liên quan đến thông số điện/cao áp** | Bắt buộc có giám sát | AI hiển thị cảnh báo, yêu cầu xác nhận bằng tay trước khi tiếp tục |
| **Định kỳ hàng tháng** | Nhóm vận hành | Rà soát log câu hỏi/trả lời để phát hiện suy diễn sai |

---

## 8. Lộ Trình Phát Triển Tiếp

| Buổi | Nội dung |
|---|---|
| Buổi 2 | Thiết kế luồng hỏi-đáp, xử lý câu hỏi ngoài phạm vi, tích hợp HITL |
| Buổi 3 | Dựng tác nhân AI với chuẩn đầu ra, self-check và refusal rule |
| Buổi 4 | Phân mảnh tài liệu (chunking), dựng RAG pipeline và trích dẫn nguồn |
| Buổi 5 | Tạo công cụ tra cứu local (CLI hoặc giao diện đơn giản) |
| Buổi 6 | Kiểm thử bằng câu hỏi "bẫy", đánh giá độ chính xác và đóng gói |
