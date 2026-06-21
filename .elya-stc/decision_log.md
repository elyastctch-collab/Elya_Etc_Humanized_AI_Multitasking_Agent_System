# Decision Log

Nhật ký ghi nhận các quyết định kiến trúc quan trọng đã được phê duyệt. Ngăn ngừa việc các Agent sau tự ý thay đổi thiết kế hệ thống mà không có sự đồng ý của Project Owner.

---

## Danh Sách Quyết Định Kiến Trúc (Mẫu)

### 📝 Decision ID: 001
- **Tiêu đề:** Áp dụng Mô hình Multi-Agent Shared Project Memory (SPM)
- **Quyết định:** Sử dụng bộ nhớ dùng chung dạng Markdown tại thư mục `.elya-stc/` để làm cầu nối trao đổi thông tin giữa các AI Agent.
- **Lý do quyết định:**
  - Hạn chế tối đa rủi ro mất ngữ cảnh khi đổi Agent.
  - Tiết kiệm Token nhờ cơ chế bàn giao ca có nén lịch sử.
  - Đảm bảo an toàn hệ thống và tính nhất quán của code.
- **Phê duyệt bởi:** Project Owner (Human Developer)
- **Ngày quyết định:** YYYY-MM-DD
- **Trạng thái:** APPROVED (Đang áp dụng) 🟢
