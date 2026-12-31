# Handoff — Văn phong, phân vai QC, gộp về main

Ngày: 2026-12-31 · Nhánh: `main` (đã xoá `claude/jolly-wozniak-v41zu7` trên máy và GitHub)

## Đã làm
- `.claude/novel/van-phong.md`: hướng dẫn nhịp câu, nối ý, cảm xúc; `novel-writer`, `novel-qc` và `/drafting` đã dùng.
- `novel-qc`: thêm mục 7 "Nhịp và mạch câu" (mặc định Nhẹ, tối đa 5 mục/chương).
- `novel-writer`: báo cáo luôn kết thúc bằng `BƯỚC TIẾP: …`.
- `CLAUDE.md`: thêm mục "Quy tắc chung" (làm việc trên `main`, token, dependency, `npm run check`) và "Ai giữ quy trình" (chỉ người điều phối đếm vòng QC và gửi đề xuất).
- `AGENTS.md` mới ở gốc: bảo agent khác (agy, Codex) đọc `CLAUDE.md` trước.
- `collab.md` khôi phục theo bản `main`. `ARCHITECTURE.md` giữ bản `main`, thêm dòng `.claude/` và `CLAUDE.md`/`AGENTS.md`/`collab.md`.

## Đã kiểm
- `npm run lint`, `npm run typecheck`, `npm test` (62 unit test) đều qua trên bản gộp.
- Chưa chạy build và E2E. Chưa thử quy trình viết/QC trên chương thật (máy chưa có `NB_AGENT_TOKEN`).

## Việc còn lại
1. Cài đặt GitHub Pages chỉ cho phép nhánh đã xoá triển khai. Cần đổi sang `main`, nếu không bước `deploy-pages` luôn lỗi.
2. Test E2E cloud `tests/e2e-cloud/cloud.spec.ts:179` từng quá thời gian (nút "Chuyển sang Cloudflare" không hiện) ở lần chạy 26/12. Cần xem có chập chờn không.
3. Chưa biết agy có đọc `AGENTS.md` không. Hỏi thử một câu trong repo.
4. Quyết định chuyển các quy tắc còn lại của `collab.md` sang `CLAUDE.md` (đã chuyển phần chung).

## Lưu ý
- Push lên `main` chạy CI và triển khai Cloudflare nếu `CF_D1_DATABASE_ID` đã đặt. Chỉ push khi tác giả yêu cầu.
- Không đưa `NB_AGENT_TOKEN` vào prompt hay log.
