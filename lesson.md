# Bài học

- **Kiểm tra nhánh trước khi làm.** Phiên trước làm việc trên `claude/jolly-wozniak-v41zu7` trong khi `main` đã đi trước 23 commit; phải gộp và xoá sau đó. Đầu phiên chạy `git status -sb` và `git fetch`; chỉ làm trên `main`.
- **Đừng tin `git diff` khi nhánh cũ.** Trước khi xoá một nhánh, kiểm tra nó đã nằm trong `main` (`git merge-base --is-ancestor`), và đọc `collab.md`/`ARCHITECTURE.md` của `main` trước khi ghi đè.
