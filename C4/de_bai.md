## C4. Quay lui mà giữ dòng của mình

- Mức AI: AI-0 (tự dùng git; không nhờ AI)
- Mức: Cơ bản (bắt buộc khi được giao)
- Kiến thức: `git status --short`, `git diff`, `git restore`, commit trước khi giao việc (Lesson 04)

**Bối cảnh.** Nam vừa thêm một dòng in thời điểm cập nhật vào `src/app.js`, chưa commit, rồi giao agent đổi tên trường ngày hạn. Agent làm hỏng: `npm test` còn 2/4 test qua. Nam định gõ `git restore .` cho nhanh. Chị Linh nhắc: dòng của Nam phải còn, phần agent làm phải bỏ, và lần sau có commit để quay về.

**Yêu cầu.** Dựng repo luyện tập, xem agent đã đổi những tệp nào, đưa repo về trạng thái: phần agent sửa bị bỏ, dòng của Nam được giữ và nằm trong **đúng một** commit mới có thông điệp `In thời điểm cập nhật`. Ghi các lệnh đã gõ và kết quả vào `tra_loi.md`.

**Đầu vào.** Trong `C4/starter`, chạy `node tao_repo.js`: được thư mục `C4/todo-c4` (1 commit, 3 tệp đã đổi).

**Đầu ra.** Repo `todo-c4` và `tra_loi.md`. Kết quả mong đợi:

| Lệnh | Thấy |
|---|---|
| `git log --oneline` | 2 dòng, dòng trên cùng là `In thời điểm cập nhật` |
| `git status --short` | không in gì |
| `npm test` | `# tests 4`, `# pass 4` |

**Tự kiểm.** Trong thư mục `C4`, chạy `node kiem_tra.js`. Làm hỏng repo thì dựng lại: `node tao_repo.js --lam-lai`.
