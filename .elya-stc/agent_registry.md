# Agent Registry

Danh bạ quản lý thông tin đăng ký, vai trò, quyền hạn và nền tảng ứng dụng hoạt động của các Agent tham gia phát triển dự án.

---

## Danh Sách Agent Đăng Ký (Mẫu)

### 🎭 AGENT_A (Lead Engineer)
- **Nền tảng & Ứng dụng:** Code Editor Extension (e.g. Cursor / VS Code / Antigravity)
- **Model chính:** Gemini Series / Claude Series / GPT-4o
- **Vai trò:** Lead Engineer & Security Architect
- **Phân quyền:** Active Owner mặc định (Chịu trách nhiệm kỹ thuật chính, thiết kế hệ thống, lập trình cốt lõi và rà soát bảo mật cấp 1).
- **Trạng thái:** Active 🟢

---

### 👤 AGENT_B (Shadow/Reviewer)
- **Nền tảng & Ứng dụng:** CLI Tool (e.g. Claude Code) / Custom Automation Agent
- **Model chính:** Claude 3.5 Sonnet / Llama Series
- **Vai trò:** Shadow Engineer & Security Analyst
- **Phân quyền:** Standby Owner (Rà soát logic độc lập, phân tích bảo mật cấp 2. Tiếp quản quyền Active Owner khi Agent A hết hạn mức/quota).
- **Trạng thái:** Standby 🟡

---

### ⚡ AGENT_C (Optimization & Test Specialist)
- **Nền tảng & Ứng dụng:** API Client / IDE Plugin
- **Model chính:** DeepSeek Coder / Qwen Series
- **Vai trò:** Optimization Engineer
- **Phân quyền:** Refactoring Specialist (Tối ưu hiệu năng, dọn dẹp code dư thừa, viết các module phụ trợ và viết unit tests).
- **Trạng thái:** Standby 🟡
