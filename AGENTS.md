# Quy tắc cho mọi agent trong repo này

Đọc `CLAUDE.md` trước khi làm. Quy tắc trong đó áp dụng cho mọi agent (Antigravity, Codex, Claude), không riêng Claude.

Khi nhiệm vụ đụng tới **nội dung truyện** (viết hay sửa chương, thiết lập, outline, canon):

- Quy trình bắt buộc có đúng 2 vòng QC, ghi trong `CLAUDE.md`.
- Nếu bạn là lead và gọi được Claude: giao Claude trọn nhiệm vụ. Viết chương mới thì giao chạy `/drafting <chương>`. Ghi trong lời giao: "Làm theo CLAUDE.md, bạn là người điều phối, chạy đủ quy trình 2 vòng QC."
- Đã giao trọn thì không tự viết lại, không QC thêm và không gửi đề xuất lần nữa. Chuyển báo cáo của Claude cho tác giả.
- Nếu không gọi được Claude: tự làm người điều phối theo `CLAUDE.md`. Hướng dẫn viết và QC nằm trong `.claude/agents/novel-writer.md` và `.claude/agents/novel-qc.md`.

File này dành cho agent làm việc trong repo mã nguồn. Quy tắc cho bản thảo trên trang nằm ở `templates/manuscript/AGENTS.md`.
