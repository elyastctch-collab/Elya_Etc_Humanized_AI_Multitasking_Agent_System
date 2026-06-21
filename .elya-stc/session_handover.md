# Nhật Ký Bàn Giao & Hợp Tác Agent (Agent Handover Log)

Bản nhật ký này được sử dụng để chuyển giao trạng thái công việc giữa các Agent của hệ thống. Mỗi Agent sau khi hoàn thành phiên làm việc bắt buộc phải thêm một bản cập nhật mới lên đầu danh sách và thu gọn các ca cũ xuống bảng Lịch Sử Rút Gọn để tiết kiệm token.

---

## 📌 TRẠNG THÁI BÀN GIAO GẦN NHẤT (LATEST 3 SESSIONS)
*(Giữ lại chi tiết tối đa 3 ca làm việc gần nhất)*

### 📅 YYYY-MM-DD HH:MM — 👤 Agent Name (Platform)
- **Nhánh/Trạng thái:** main
- **🛠️ Công việc đã tiến hành:**
  - [x] Mô tả công việc 1 đã hoàn thành.
  - [x] Mô tả công việc 2 đã hoàn thành.
  - [ ] Tác vụ đang dở dang (nếu có).
- **💡 Ý tưởng & Đề xuất:**
  - Ý tưởng thiết kế hoặc hướng giải quyết tiếp theo.
- **💌 Lời nhắn Agent tiếp theo:**
  - Lời nhắn gửi Agent sau (Ví dụ: kiểm tra module X, tối ưu hàm Y).

---

### 📅 YYYY-MM-DD HH:MM — 👤 Agent Name (Platform)
- **Nhánh/Trạng thái:** main
- **🛠️ Công việc đã tiến hành:**
  - [x] Mô tả công việc của ca trước đó.
- **💡 Ý tưởng & Đề xuất:**
  - Đề xuất kỹ thuật.
- **💌 Lời nhắn Agent tiếp theo:**
  - Lưu ý đặc biệt.

---

## 📂 Lịch Sử Rút Gọn (Compressed Timeline)
*(Bảng tổng hợp tất cả các phiên trước đó để tra cứu nhanh khi cần, liên kết ngược qua cột Ref)*

| Thời gian | Agent (Nền tảng) | Trạng thái | Tóm tắt kết quả cốt lõi | Ref (Tham chiếu) |
| :--- | :--- | :--- | :--- | :--- |
| YYYY-MM-DD | Agent Name | main | Tóm tắt cực kỳ ngắn gọn công việc cốt lõi của ca đó. | BUG-01 / Topic 001 |
| YYYY-MM-DD | Agent Name | main | Khởi tạo cấu trúc Shared Project Memory mẫu. | - |
