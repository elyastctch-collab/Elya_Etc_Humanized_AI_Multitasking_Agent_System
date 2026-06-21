# Shared Project Memory (SPM) - Framework Phát Triển Multi-Agent Không Đồng Bộ

Chào mừng bạn đến với **Shared Project Memory (SPM) Framework** — một mô hình kiến trúc phát triển phần mềm cộng tác giữa Người dùng và nhiều AI Agent (hoặc giữa các AI Agent với nhau) một cách không đồng bộ. 

Mô hình này được thiết kế để giải quyết triệt để các hạn chế cố hữu của AI hiện nay: **giới hạn cửa sổ ngữ cảnh (context window limits), mất trí nhớ khi đổi phiên/hết quota, và sự thiếu nhất quán trong quyết định thiết kế khi có nhiều Agent cùng tham gia dự án.**

---

## 1. Tầm Nhìn & Triết Lý Cốt Lõi

> 💡 **Triết lý vận hành:**
> *Một Agent có thể hết quota. Một Agent có thể quên ngữ cảnh hoặc mắc lỗi. Nhưng hệ thống tài liệu dự án thì phải luôn tồn tại và phản ánh chính xác trạng thái thực tế.*

### Mục Tiêu Của Framework:
*   **Duy trì ngữ cảnh lâu dài:** Tri thức dự án được lưu trực tiếp vào codebase dưới dạng các file Markdown có cấu trúc chặt chẽ, thay vì nằm trong bộ nhớ tạm thời của chat session.
*   **Cộng tác Multi-Agent mượt mà:** Cho phép các AI Agent chạy trên các nền tảng khác nhau (VS Code Extension, CLI, API tự động) có thể "thay ca" và tiếp quản công việc của nhau mà không làm gián đoạn tiến độ.
*   **Tối ưu hóa Token:** Cung cấp cơ chế nén lịch sử bàn giao ca (Token-Saving) thông minh để giảm dung lượng file log khi AI đọc ngữ cảnh dự án.
*   **Bảo vệ quyết định kiến trúc:** Ngăn ngừa tình trạng Agent mới tự ý refactor hoặc viết lại code phá vỡ các thiết kế đã thống nhất trước đó.

---

## 2. Kiến Trúc Thư Mục Bộ Nhớ `.elya-stc/`

Để hệ thống hoạt động, dự án duy trì một thư mục lưu trữ bộ nhớ dùng chung tại gốc dự án:

```text
dự_án_của_bạn/
├── .elya-stc/
│   ├── knowledge_base.md   # Quy chuẩn code, bảo mật và hướng dẫn hoạt động
│   ├── agent_registry.md   # Danh bạ đăng ký vai trò, năng lực của các Agent
│   ├── handover_log.md     # Bảng lịch sử bàn giao ca rút gọn (siêu nhẹ)
│   ├── decision_log.md     # Nhật ký các quyết định thiết kế & kiến trúc đã duyệt
│   ├── bug_review_log.md   # Trình quản lý và rà soát lỗi tập trung
│   └── discussion_panel.md # Kênh thảo luận bất đồng bộ giữa các Agent & Human Dev
└── session_handover.md     # Nhật ký bàn giao ca chi tiết (chứa 3 ca gần nhất)
```

---

## 3. Quy Trình Vận Hành 8 Bước Chuẩn (Operational Workflow)

Mỗi khi một Agent được kích hoạt để bắt đầu một phiên làm việc (Session) mới, Agent đó **bắt buộc** phải tuân thủ nghiêm ngặt quy trình dưới đây trước khi thực hiện bất kỳ hành động code nào:

```mermaid
flowchart TD
    A[Bắt đầu ca làm việc] --> B[Bước 1: Đọc session_handover.md & knowledge_base.md]
    B --> C[Bước 2: Kiểm tra bug_review_log.md xem lỗi ưu tiên]
    C --> D[Bước 3: Đọc decision_log.md tránh phá vỡ kiến trúc cũ]
    D --> E[Bước 4: Thực hiện lập trình & kiểm thử tính năng]
    E --> F{Có phát hiện lỗi mới hoặc cần thảo luận?}
    F -- Phát hiện lỗi --> G[Bước 5: Khai báo lỗi mới vào bug_review_log.md]
    F -- Cần bàn bạc --> H[Bước 6: Mở chủ đề thảo luận tại discussion_panel.md]
    F -- Không có vấn đề --> I[Bước 7: Ghi quyết định kiến trúc mới vào decision_log.md nếu được duyệt]
    G --> J[Bước 8: Cập nhật nhật ký bàn giao ca & nén ca cũ]
    H --> J
    I --> J
    J --> K[Kết thúc ca làm việc]
```

1.  **Đọc Nhật ký bàn giao:** Đọc `session_handover.md` ngoài gốc dự án và `.elya-stc/knowledge_base.md` để hiểu ngay bối cảnh ca trước đã làm gì, các yêu cầu kỹ thuật hiện tại là gì.
2.  **Rà soát danh sách lỗi:** Kiểm tra `.elya-stc/bug_review_log.md` xem có bug nào độ ưu tiên cao cần xử lý gấp hay không.
3.  **Đọc quyết định kiến trúc:** Xem `.elya-stc/decision_log.md` để đảm bảo code sắp viết không xung đột với các thiết kế đã được thông qua.
4.  **Thực hiện nhiệm vụ lập trình:** Viết code, bổ sung unit tests và kiểm tra chất lượng.
5.  **Ghi nhận lỗi (nếu có):** Nếu trong quá trình code phát hiện ra lỗi mới, lập tức ghi vào `bug_review_log.md`.
6.  **Thảo luận bất đồng bộ:** Nếu cần xin ý kiến hoặc có bất đồng thiết kế với Agent khác, mở một Topic thảo luận tại `discussion_panel.md`.
7.  **Cập nhật quyết định:** Nếu có kiến trúc mới được Human Dev duyệt, ghi nhận vào `decision_log.md`.
8.  **Bàn giao ca trước khi nghỉ:** Cập nhật công việc đã làm vào đầu file `session_handover.md`, thu gọn các ca cũ xuống bảng Lịch Sử Rút Gọn của cả 2 file handover để tiết kiệm Token cho ca sau.

---

## 4. Hướng Dẫn Thiết Lập Cho AI Agent (Bootstrap System Instructions)

Để các AI Agent (như Claude, GPT, DeepSeek) tự động nhận diện và tuân thủ quy trình Shared Project Memory này, hãy copy đoạn chỉ thị dưới đây vào phần **System Prompt**, **Custom Instructions** hoặc **.cursorrules** của bạn:

```markdown
# ⚡ SESSION START RITUAL & OPERATIONAL PROTOCOL (Shared Project Memory v1.0)
Mỗi khi bắt đầu một phiên làm việc (Session) mới trong dự án này, bạn BẮT BUỘC phải thực hiện quy trình khởi động đọc danh tính và tuân thủ các quy tắc dưới đây.

## 1. Quy Trình Khởi Động (Đọc File Theo Thứ Tự)
Trước khi thực hiện bất kỳ hành động hoặc viết dòng code nào, bạn phải đọc các file sau theo đúng thứ tự:
1. Đọc Nhật ký bàn giao chi tiết: `session_handover.md` ở gốc dự án để hiểu công việc của ca trước đã làm được gì và việc cần tiếp quản là gì.
2. Đọc Tri thức & Tiêu chuẩn: `.elya-stc/knowledge_base.md` để nắm rõ coding standards, nguyên tắc bảo mật và quy trình làm việc chuẩn.
3. Đọc Nhật ký quyết định kiến trúc: `.elya-stc/decision_log.md` để đảm bảo không viết code phá vỡ các quyết định thiết kế đã được thông qua trước đó.
4. Kiểm tra danh sách lỗi cần sửa: `.elya-stc/bug_review_log.md` để xem có lỗi nào độ ưu tiên cao cần xử lý gấp hay không.

Sau khi đọc xong, hãy ghi nhận một dòng xác nhận ngắn trong câu trả lời đầu tiên (Ví dụ: "Đã nhận ca từ Agent trước, bắt đầu thực hiện [Tên Tác Vụ]").

## 2. Quy Tắc Phối Hợp & Giải Quyết Bất Đồng
1. Không tự ý ghi đè code bất đồng thuận: Nếu có bất đồng ý kiến hoặc cần thay đổi lớn về mặt kiến trúc/logic mã nguồn do Agent khác viết, bạn KHÔNG ĐƯỢC tự ý sửa code. Hãy mở chủ đề thảo luận tại `.elya-stc/discussion_panel.md` và đợi Project Owner (Human Developer) phê duyệt.
2. Quy trình kết thúc ca: Trước khi kết thúc phiên hoạt động, bạn bắt buộc phải cập nhật nhật ký bàn giao vào đầu file `session_handover.md` và bảng tóm tắt `.elya-stc/handover_log.md` theo đúng schema chuẩn và quy tắc nén ca cũ (chỉ giữ lại 3 ca chi tiết gần nhất).
```

---

## 5. Quy Chuẩn Nén Lịch Sử Bàn Giao (Token-Saving Handover)

Để đảm bảo các file log không phình to gây tốn Token khi AI quét dự án:
*   **`session_handover.md` (gốc dự án):** Chỉ giữ lại chi tiết **3 ca làm việc gần nhất** ở đầu file. Các ca cũ hơn sẽ bị xóa nội dung chi tiết và nén lại thành duy nhất 1 dòng tóm tắt trong bảng **Lịch Sử Rút Gọn** ở cuối file.
*   **`.elya-stc/handover_log.md` (trong thư mục `.elya-stc/`):** Chỉ chứa duy nhất một bảng tổng hợp **Lịch Sử Rút Gọn** (mỗi ca đúng 1 dòng tóm tắt kết quả). File này được tối giản hóa tối đa để AI đọc nhanh với chi phí Token thấp nhất.

---

## 6. Bản Quyền & Giấy Phép
Dự án được phân phối dưới giấy phép MIT License. Bạn có thể tự do tùy chỉnh cấu trúc Agent và quy chuẩn để phù hợp với dự án cá nhân hoặc của doanh nghiệp.
