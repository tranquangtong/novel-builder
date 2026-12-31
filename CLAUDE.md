# Ghi chú cho Claude Code trong repo này

Repo này chứa mã nguồn trang Novel Builder, kèm công cụ để agent làm việc với bộ truyện "The Last Miracle". Bản thảo không nằm trong repo này. Bản thảo lưu trên trang (Cloudflare), đọc và gửi đề xuất qua `.claude/novel/nb.py`.

- Quy tắc agent: `templates/manuscript/AGENTS.md`.
- Bảng kiểm canon: `.claude/novel/canon-checklist.md`.
- Văn phong (nhịp câu, nối ý, cảm xúc): `.claude/novel/van-phong.md`.
- Agent viết: `novel-writer`. Agent QC: `novel-qc`. Lệnh viết chương mới: `/drafting`.

## Quy tắc chung

- Làm việc trên nhánh `main`, không tạo nhánh dài hạn. Worktree tạm của Agents Collab thì gộp về `main` rồi xóa.
- Push lên `main` sẽ chạy CI và triển khai trang thật. Chỉ push khi tác giả yêu cầu.
- Không in `NB_AGENT_TOKEN`, không đưa token vào prompt hay log.
- Không đổi dependency, lockfile, `migrations/`, `wrangler.jsonc` hay CI nếu nhiệm vụ không yêu cầu.
- Sửa code thì `npm run check` phải qua trước khi báo xong.
- `id` của chương không bao giờ đổi. Chữ trên giao diện và văn truyện dùng tiếng Việt.
- Viết nháp trong worktree thì chép về `.drafts/` của repo chính trước khi xóa worktree.
- Phân vai và cách phối hợp nhiều agent: `collab.md`.

## Quy trình QC nội dung truyện (bắt buộc)

Áp dụng cho `/drafting` và **mọi yêu cầu cập nhật nội dung truyện**: viết hay sửa chương, sửa thiết lập, sửa ghi chú Act 0 (outline, canon). Quy trình có đúng **2 vòng QC**:

1. **QC vòng 1.** Gọi `novel-qc`, ghi rõ "vòng 1/2".
2. **Sửa.** Sửa theo báo cáo vòng 1: giao `novel-writer`, hoặc tự sửa nếu là sửa nhỏ.
3. **QC vòng 2.** Gọi `novel-qc`, ghi rõ "vòng 2/2" và kèm danh sách mục vòng 1 cần kiểm.
4. **Sửa.** Sửa theo báo cáo vòng 2. **Không gọi QC vòng 3.** Người điều phối tự kiểm từng chỗ vừa sửa: đọc đoạn quanh chỗ sửa, chạy `python3 .claude/novel/nb.py wc` trên các file đã sửa, chạy grep cơ học.
5. **Báo cáo.** Gửi đề xuất lên trang, rồi báo tác giả. Báo cáo gồm:
   - những gì đã sửa;
   - những gì QC đã bắt;
   - những chỗ sửa sau vòng 2 không được QC lại;
   - các chi tiết cần tác giả quyết.

   Nếu sau bước 4 còn mục **Chặn** chưa sửa được, hoặc có chỗ cần tác giả quyết trước: **không** gửi đề xuất. Báo tác giả trước.

Nếu QC vòng 1 đã ĐẠT và không còn lỗi đáng sửa, bỏ qua bước 2–4 và đi thẳng tới báo cáo.

### Ai giữ quy trình

- **Người điều phối** là agent nhận trọn nhiệm vụ. Chỉ người điều phối đếm vòng QC và gửi đề xuất.
- Agent chỉ được giao một phần (viết, sửa hoặc QC) thì làm đúng phần đó, rồi báo lại bước tiếp theo. Không tự mở thêm vòng QC, không gửi đề xuất.
- Khi một agent khác (Antigravity, Codex) làm lead: nên giao Claude **trọn** nhiệm vụ. Claude khi đó là người điều phối và chạy đủ quy trình; lead không QC hay gửi đề xuất thêm lần nữa.
