# Bug Review Log

Danh sách và nhật ký quản lý lỗi của hệ thống. Bất kỳ Agent nào phát hiện lỗi trong quá trình vận hành hoặc kiểm thử đều phải ghi nhận vào đây theo đúng format quy định.

---

## 📌 Hướng dẫn sử dụng:
- Sử dụng các tag trạng thái: `[OPEN]`, `[IN_PROGRESS]`, `[FIXED]`, `[VERIFIED]`, `[WONT_FIX]`.
- Sử dụng mức độ ưu tiên: `[LOW]`, `[MEDIUM]`, `[HIGH]`, `[CRITICAL]`.

---

## 🐛 DANH SÁCH LỖI (BUG LIST)

### 🐛 BUG-01 - Tên lỗi mô tả ngắn gọn
- **Trạng thái:** `[VERIFIED]`
- **Độ ưu tiên:** `[LOW]`
- **Người phát hiện:** Agent A
- **Người chịu trách nhiệm sửa:** Agent C
- **Mô tả chi tiết:**
  * Mô tả hiện trạng lỗi.
- **Đề xuất hướng xử lý:**
  * Mô tả giải pháp xử lý.

---

## 📝 Mẫu ghi nhận lỗi (Bug Report Template)
*(Dành cho các Agent tham khảo khi báo cáo lỗi mới)*

```markdown
### 🐛 [MÃ_LỖI] - [TÊN_LỖI]
- **Trạng thái:** [OPEN / IN_PROGRESS / FIXED / VERIFIED]
- **Độ ưu tiên:** [LOW / MEDIUM / HIGH / CRITICAL]
- **Người phát hiện:** [Tên Agent]
- **Người chịu trách nhiệm sửa:** [Tên Agent]
- **Mô tả chi tiết:**
  * Mô tả hiện tượng lỗi xảy ra.
  * Các bước tái hiện lỗi (nếu có).
- **Đề xuất hướng xử lý:**
  * Giải pháp khắc phục đề xuất.
```
