# Danh Sách Kiểm Tra Rủi Ro (Risk Checklist)

**Tên bài toán:** Trợ lý RAG Tra Cứu Nhanh Cẩm Nang Xử Lý Sự Cố Trạm BTS  
**Mã use case:** UC-FIELDOPS-001  
**Ngày rà soát:** 2026-06-08  
**Người soạn:** [Nhóm học viên — dữ liệu mô phỏng]

> **Lưu ý quan trọng:** Tất cả ví dụ và kịch bản trong tài liệu này là **dữ liệu mô phỏng** phục vụ mục đích học tập. Không sử dụng tên, số liệu hoặc thông tin thật của bất kỳ cá nhân hay tổ chức nào.

---

## Tổng Quan Rủi Ro

| Mã rủi ro | Tên rủi ro | Mức độ nghiêm trọng | Khả năng xảy ra | Mức độ ưu tiên |
|---|---|---|---|---|
| R-01 | AI suy diễn sai thông số kỹ thuật | Cao | Trung bình | **Ưu tiên 1** |
| R-02 | Rò rỉ tài liệu kỹ thuật độc quyền | Trung bình | Thấp | **Ưu tiên 2** |
| R-03 | Nạp nhầm tài liệu SOP cũ/sai phiên bản | Cao | Trung bình | **Ưu tiên 1** |
| R-04 | Lộ lịch sử tra cứu của kỹ sư (privacy) | Thấp | Thấp | **Ưu tiên 3** |

---

## Phân Tích Chi Tiết Từng Rủi Ro

---

### R-01: AI Suy Diễn Sai Thông Số Kỹ Thuật

**Mô tả rủi ro:**  
Mô hình AI có thể "hallucinate" — tự tạo ra các thông số điện áp, dòng điện hoặc bước xử lý không có trong tài liệu gốc. Kỹ sư hiện trường thực hiện theo hướng dẫn sai có thể gây tai nạn điện hoặc hỏng thiết bị.

**Ví dụ kịch bản mô phỏng:**  
> Kỹ sư hỏi: _"Điện áp kiểm tra module nguồn DC là bao nhiêu?"_  
> AI trả lời sai: _"48V ± 5%"_ — nhưng tài liệu thực tế ghi _"48V ± 2%"_  
> → Rủi ro hỏng thiết bị hoặc nguy hiểm cho người thực hiện

**Mức độ nghiêm trọng:** Cao — có thể gây tai nạn lao động hoặc hỏng thiết bị đắt tiền

**Guardrails (Rào cản an toàn):**

| # | Biện pháp | Mô tả |
|---|---|---|
| G-01 | **Chỉ trích dẫn, không suy diễn** | Hệ thống RAG chỉ được phép trả lời từ đoạn văn bản đã được truy xuất. Nếu không tìm thấy thông số, phải từ chối: _"Không tìm thấy thông tin này trong tài liệu. Vui lòng liên hệ kỹ sư cao cấp."_ |
| G-02 | **Bôi đậm bắt buộc cho thông số phần cứng** | Mọi con số điện áp, dòng điện, nhiệt độ trong câu trả lời phải được **bôi đậm** và kèm nguồn tài liệu |
| G-03 | **Cảnh báo bắt buộc cho tác vụ nguy hiểm** | Câu trả lời liên quan đến điện cao áp, thay thế thiết bị phải kèm nhãn `[CẦN KIỂM DUYỆT KỸ THUẬT TRƯỚC KHI THỰC HIỆN]` |
| G-04 | **Kiểm tra định kỳ câu trả lời ngẫu nhiên** | Hàng tuần, nhóm kỹ thuật lấy mẫu 10 câu trả lời ngẫu nhiên để đối chiếu với tài liệu gốc |

---

### R-02: Rò Rỉ Tài Liệu Kỹ Thuật Độc Quyền

**Mô tả rủi ro:**  
Tài liệu SOP kỹ thuật có thể chứa thông số thiết bị độc quyền, hợp đồng bảo mật với nhà cung cấp, hoặc thông tin cấu hình hạ tầng mạng. Nếu hệ thống AI không được kiểm soát quyền truy cập, thông tin này có thể bị truy cập bởi người không có thẩm quyền.

**Ví dụ kịch bản mô phỏng:**  
> Nhân viên bộ phận khác (không phải kỹ sư hiện trường) truy cập hệ thống và khai thác thông tin cấu hình thiết bị mạng lõi.

**Mức độ nghiêm trọng:** Trung bình — tùy thuộc vào mức độ nhạy cảm của tài liệu SOP

**Guardrails (Rào cản an toàn):**

| # | Biện pháp | Mô tả |
|---|---|---|
| G-05 | **Kiểm soát quyền truy cập theo vai trò (RBAC)** | Chỉ kỹ sư hiện trường và L1/L2 Support mới được truy cập hệ thống RAG. Xác thực bằng tài khoản nội bộ |
| G-06 | **Không lưu trữ tài liệu gốc trên server công khai** | Vector database chỉ lưu embedding, không lưu nội dung PDF gốc ở dạng plaintext có thể tải xuống |
| G-07 | **Rà soát tài liệu trước khi nạp** | Quản trị viên phải loại bỏ mọi thông tin không liên quan đến thao tác kỹ thuật (hợp đồng, giá cả, thông tin nhà cung cấp thật) trước khi nạp |

---

### R-03: Nạp Nhầm Tài Liệu SOP Cũ / Sai Phiên Bản

**Mô tả rủi ro:**  
Kỹ sư có thể thực hiện sai quy trình nếu hệ thống đang dùng tài liệu SOP đã lỗi thời. Ví dụ: quy trình cho thiết bị thế hệ cũ được áp dụng cho thiết bị thế hệ mới có thể gây hỏng module.

**Ví dụ kịch bản mô phỏng:**  
> Tài liệu SOP phiên bản 2.1 đã bị thay thế bởi phiên bản 3.0 nhưng vẫn còn trong hệ thống RAG. AI trả lời dựa trên tài liệu cũ, kỹ sư thực hiện theo và gây sự cố.

**Mức độ nghiêm trọng:** Cao — có thể dẫn đến sự cố thiết bị hoặc mất dịch vụ

**Guardrails (Rào cản an toàn):**

| # | Biện pháp | Mô tả |
|---|---|---|
| G-08 | **Metadata phiên bản bắt buộc** | Mỗi tài liệu nạp vào phải có metadata: tên file, số phiên bản, ngày hiệu lực, ngày hết hiệu lực |
| G-09 | **Hiển thị phiên bản trong câu trả lời** | AI phải hiển thị phiên bản tài liệu trong mọi câu trả lời: _"Nguồn: SOP-Nguon-Dien-v3.0.pdf (hiệu lực từ 2026-01-01), trang 34"_ |
| G-10 | **Cơ chế vô hiệu hóa tài liệu hết hạn** | Quản trị viên có thể đánh dấu tài liệu là "hết hiệu lực" — hệ thống tự loại tài liệu này khỏi kết quả tìm kiếm |
| G-11 | **Kiểm tra định kỳ kho tài liệu** | Mỗi quý, nhóm vận hành rà soát danh sách tài liệu trong hệ thống và cập nhật phiên bản mới nhất |

---

### R-04: Lộ Lịch Sử Tra Cứu Của Kỹ Sư (Privacy Risk)

**Mô tả rủi ro:**  
Log câu hỏi của kỹ sư có thể tiết lộ: loại sự cố thường gặp tại một trạm cụ thể, điểm yếu kỹ thuật của hạ tầng, hoặc gián tiếp xác định danh tính kỹ sư nếu log chứa thông tin định vị.

**Ví dụ kịch bản mô phỏng:**  
> Log ghi: _"14:32 — Kỹ sư [ID-MÔ-PHỎNG] tại trạm [BTS-MÔ-PHỎNG] hỏi về sự cố nguồn DC"_ → tiết lộ vị trí và loại sự cố của trạm.

**Mức độ nghiêm trọng:** Thấp đến Trung bình — phụ thuộc vào mức độ nhạy cảm của thông tin trạm

**Guardrails (Rào cản an toàn):**

| # | Biện pháp | Mô tả |
|---|---|---|
| G-12 | **Ẩn danh hóa log** | Log câu hỏi chỉ lưu ID ẩn danh, không lưu tên kỹ sư thật hay tọa độ GPS thật |
| G-13 | **Giới hạn thời gian lưu log** | Log câu hỏi tự động xóa sau 90 ngày. Chỉ giữ lại thống kê tổng hợp (không có thông tin cá nhân) |
| G-14 | **Phân quyền xem log** | Chỉ quản trị viên hệ thống mới có quyền xem log chi tiết, và chỉ phục vụ mục đích cải thiện hệ thống |

---

## Tóm Tắt Danh Sách Kiểm Tra

Trước khi triển khai thí điểm, cần đảm bảo hoàn thành các hạng mục sau:

- [ ] **R-01** — Đã kiểm tra: AI từ chối trả lời khi không tìm thấy thông số trong tài liệu
- [ ] **R-01** — Đã kiểm tra: Thông số phần cứng trong câu trả lời đều có trích dẫn nguồn
- [ ] **R-02** — Đã thiết lập: Hệ thống xác thực người dùng theo vai trò (RBAC)
- [ ] **R-02** — Đã rà soát: Tài liệu nạp vào không chứa thông tin hợp đồng, giá cả hoặc PII
- [ ] **R-03** — Đã thiết lập: Tất cả tài liệu có metadata phiên bản và ngày hiệu lực
- [ ] **R-03** — Đã kiểm tra: Câu trả lời của AI luôn hiển thị phiên bản tài liệu nguồn
- [ ] **R-04** — Đã thiết lập: Log câu hỏi được ẩn danh hóa, có chính sách xóa tự động
- [ ] **HITL** — Đã xác nhận: Có điểm dừng kiểm duyệt thủ công cho tác vụ nguy hiểm

---

*Tài liệu này cần được rà soát lại sau mỗi buổi học và cập nhật khi phạm vi bài toán thay đổi.*
