# Knowledge Base

Đây là kho tri thức lâu dài và là nguồn sự thật kỹ thuật cao nhất của dự án. Tất cả các Agent khi tham gia dự án bắt buộc phải đọc và tuân thủ các quy tắc trong tài liệu này.

---

## 1. Quy Trình Làm Việc Của Agent (Agent Workflow)

Mỗi khi được kích hoạt hoặc chuyển giao ca, Agent phải tuân thủ nghiêm ngặt các bước sau:

```text
Bước 1 ──> Đọc knowledge_base.md + session_handover.md (gốc dự án)
Bước 2 ──> Kiểm tra bug_review_log.md để xác định các lỗi cần ưu tiên sửa
Bước 3 ──> Đọc decision_log.md để tránh phá vỡ các quyết định kiến trúc cũ
Bước 4 ──> Thực hiện nhiệm vụ lập trình được giao
Bước 5 ──> Nếu phát hiện lỗi mới ──> Ghi vào bug_review_log.md
Bước 6 ──> Nếu có đề xuất/bất đồng ý kiến ──> Thảo luận tại discussion_panel.md
Bước 7 ──> Nếu có quyết định kiến trúc được duyệt ──> Ghi vào decision_log.md
Bước 8 ──> Cập nhật session_handover.md & handover_log.md trước khi kết thúc ca làm việc
```

---

## 2. Tiêu Chuẩn Lập Trình (Coding Standards)

- **Thân thiện với con người (Human-friendly):** Code phải được viết rõ ràng, mạch lạc, có giải thích ngắn gọn bằng tiếng Việt/tiếng Anh ở các đoạn xử lý phức tạp để Project Owner hoặc các kỹ sư khác dễ bảo trì và nâng cấp.
- **Tối ưu hóa & Không Code rác:** Không để lại các đoạn code thừa, hàm không sử dụng, hoặc comment rác.
- **Rõ ràng > Phức tạp (Clarity > Complexity):** Ưu tiên các giải pháp dễ đọc, dễ hiểu hơn là các giải pháp quá tối giản nhưng khó bảo trì.
- **Có thể đảo ngược (Reversibility):** Thiết kế code theo mô-đun để nếu cần thiết có thể dễ dàng thay đổi hoặc gỡ bỏ tính năng mà không ảnh hưởng đến hệ thống xung quanh.

---

## 3. Tiêu Chuẩn Bảo Mật (Security Standards)

- **Rà soát an ninh cấp 1:** Agent viết code chính phải tự kiểm tra các lỗ hổng bảo mật phổ biến (Injection, XSS, Broken Auth, v.v.) trước khi bàn giao.
- **Bảo vệ ngầm:** Luôn đặt an toàn dữ liệu và phân quyền hệ thống lên hàng đầu.
- **Tính toàn vẹn:** Không tự ý thay đổi các cấu hình bảo mật hệ thống trừ khi có sự phê duyệt rõ ràng từ Project Owner.

---

## 4. Quy Tắc Phân Công & Bàn Giao Tác Vụ (Assignment & Handover Rules)

- **Tự động nhận việc (Bug/Opt thường):** Agent tự điền tên vào mục `Owner` của bug trong `bug_review_log.md` sau khi chốt hướng xử lý hoặc tự nhận việc phù hợp chuyên môn trong ca của mình.
- **Project Owner phân công (Thay đổi lớn):** Đối với thay đổi lớn/kiến trúc, Project Owner chốt hướng giải quyết trên `discussion_panel.md` và chỉ định rõ Agent thực hiện.
- **Tiếp quản dự phòng (Standby Takeover):** Nếu Agent nhận việc bị hết quota/mất kết nối khi đang làm dở, Agent vào ca tiếp theo phải tự động tiếp quản, hoàn thành nốt và cập nhật trạng thái.
- **Đọc/Ghi File chuẩn UTF-8:** Bắt buộc sử dụng mã hóa UTF-8 (`encoding='utf-8'`) cho mọi thao tác đọc/ghi file tài liệu (Markdown, JSON) để tránh lỗi hiển thị ký tự đặc biệt.
- **Quy chuẩn bàn giao ca tối ưu (Token-Saving Handover):**
  * **session_handover.md (gốc dự án):** Giữ lại chi tiết **3 ca gần nhất** ở đầu file để theo dõi ngữ cảnh chi tiết. Tất cả các ca cũ hơn phải được thu gọn thành 1 dòng tóm tắt trong bảng **Lịch Sử Rút Gọn** ở dưới cùng (xóa bỏ mô tả chi tiết của ca cũ).
  * **.elya-stc/handover_log.md (trong shared memory):** Chỉ duy trì duy nhất một bảng tóm tắt **Lịch Sử Rút Gọn** siêu ngắn gọn (mỗi ca đúng 1 dòng tóm tắt kết quả cốt lõi). Tuyệt đối không ghi chi tiết hay chèn lời nhắn rườm rà tại file này để tiết kiệm tối đa Token khi Agent quét thư mục `.elya-stc/`.
  * Schema cấu trúc ca chi tiết trong `session_handover.md` bắt buộc phải súc tích (dưới 15 dòng):
    ```markdown
    ### 📅 [YYYY-MM-DD] — 👤 [Tên Agent] ([Platform])
    - **Nhánh/Trạng thái:** [Trạng thái hiện tại]
    - **🛠️ Công việc đã tiến hành:** [Việc đã làm]
    - **💡 Ý tưởng & Đề xuất:** [Tư duy thiết kế / Hướng xử lý]
    - **💌 Lời nhắn Agent tiếp theo:** [Lưu ý đặc biệt]
    ```
