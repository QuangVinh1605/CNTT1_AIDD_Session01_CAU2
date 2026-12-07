# C4. Quay lui mà giữ dòng của mình

## 1. Dựng repo và kiểm tra các tệp đã thay đổi

Trong thư mục `C4/starter`:

```bash
node tao_repo.js
```

Kết quả:

```text
Đã dựng repo todo-c4:
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

Trong thư mục `C4/todo-c4`:

```bash
git status --short
```

Kết quả:

```text
 M src/app.js
 M src/tasks.js
 M test/filters.test.js
```

```bash
git diff
```

Kết quả:

```diff
diff --git a/src/app.js b/src/app.js
index 22de84c..f33bc1b 100644
--- a/src/app.js
+++ b/src/app.js
@@ -1,3 +1,4 @@
 const { tasks } = require('./tasks');
 const { renderTitle } = require('./render');
 console.log(renderTitle(tasks, new Date()));
+console.log('Cập nhật lúc', new Date().toLocaleString('vi-VN'));
diff --git a/src/tasks.js b/src/tasks.js
index 2b0244b..cd4cf39 100644
--- a/src/tasks.js
+++ b/src/tasks.js
@@ -1,7 +1,7 @@
 const tasks = [
-  { id: 'T1', title: 'Gửi báo cáo tuần', due: '2026-12-06', done: false },
-  { id: 'T2', title: 'Họp nhóm', due: '2026-12-07', done: false },
-  { id: 'T3', title: 'Duyệt giao diện', due: '2026-12-06', done: true },
+  { id: 'T1', title: 'Gửi báo cáo tuần', dueDate: '2026-12-06', done: false },
+  { id: 'T2', title: 'Họp nhóm', dueDate: '2026-12-07', done: false },
+  { id: 'T3', title: 'Duyệt giao diện', dueDate: '2026-12-06', done: true },
 ];
 function markDone(list, id) {
   return list.map(t => (t.id === id ? { ...t, done: true } : t));
diff --git a/test/filters.test.js b/test/filters.test.js
index e466de8..2b73c30 100644
--- a/test/filters.test.js
+++ b/test/filters.test.js
@@ -4,7 +4,7 @@ const { tasks } = require('../src/tasks');
 const { overdue } = require('../src/filters');
 const ids = r => r.map(t => t.id).join(',');
 test('09:00 ngày 07/12: chỉ T1 quá hạn', () => {
-  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), 'T1');
+  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), '');
 });
 test('06:30 ngày 08/12: T1 và T2 quá hạn', () => {
   assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 8, 6, 30))), 'T1,T2');
```

```bash
npm test
```

Kết quả trước khi khôi phục:

```text
ℹ tests 4
ℹ suites 0
ℹ pass 2
ℹ fail 2
```

(Hai test hỏng là `06:30 ngày 08/12: T1 và T2 quá hạn` và `tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12` do `src/tasks.js` đổi `due` thành `dueDate`, còn agent sửa `test/filters.test.js` thành mong đợi `''` để test thứ nhất qua giả tạo.)

## 2. Bỏ phần agent sửa, giữ dòng của Nam và commit

Trong thư mục `C4/todo-c4`:

```bash
git restore src/tasks.js test/filters.test.js
git status --short
```

Kết quả:

```text
 M src/app.js
```

```bash
npm test
```

Kết quả:

```text
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
```

```bash
git add src/app.js
git commit -m "In thời điểm cập nhật"
```

Kết quả:

```text
[main b22d160] In thời điểm cập nhật
 1 file changed, 1 insertion(+)
```

## 3. Kiểm tra trạng thái cuối cùng

```bash
git log --oneline
```

Kết quả:

```text
b22d160 (HEAD -> main) In thời điểm cập nhật
96ea9bb Thêm hàm đánh dấu việc đã xong (4/4 test)
```

```bash
git status --short
```

Kết quả: không in gì (working tree sạch).

```bash
npm test
```

Kết quả:

```text
✔ 09:00 ngày 07/12: chỉ T1 quá hạn
✔ 06:30 ngày 08/12: T1 và T2 quá hạn
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12
✔ đánh dấu T2 đã xong, không đổi danh sách gốc
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
```
