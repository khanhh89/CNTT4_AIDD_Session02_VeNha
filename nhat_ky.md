# Nhật ký giao việc — Todo Sprint

## Bảng theo dõi các lượt giao việc

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | A | `2069843` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | `git status --short` chỉ hiện `M src/filters.js`; `git diff` chỉ thêm thân hàm `filterByStatus`, giữ nguyên `todayLocal` và `overdue`; `npm test` đạt 7 pass (3 test phần A và 4 test cũ qua); thử thêm dữ liệu xấu `done: 'false'`, `done: 1` với `'  ACTIVE '` trả đúng `['1', '2']` và `status = null` trả về mảng mới đủ phần tử. |
| 2 | B | `7d88fe8` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | `git status --short` chỉ hiện `M src/report.js`; `git diff` chỉ thêm thân hàm `countOverdueByAssignee`, không dùng thư viện ngoài; `npm test` đạt 9 pass (2 test phần B qua); thử thêm `assignee: ' An '`, `done: 'false'`, `due: '2026-12-07'` và hạn trùng ngày `2026-12-08` lúc 23:59 trả đúng `{ An: 1 }`. |
| 3 | C | `890eba0` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | `git status --short` chỉ hiện `M src/tasks.js`; `git diff` chỉ thêm thân hàm `renameTask`, giữ nguyên mảng `tasks` và `markDone`; `npm test` đạt 12 pass (3 test phần C qua); thử thêm chuỗi 60 ký tự kèm khoảng trắng hai đầu ra độ dài 60, chuỗi 61 ký tự và `null` ném đúng thông báo lỗi, danh sách gốc giữ nguyên. |
| - | D | `4f69b06` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Tự viết hàm `renderTabs` trong `src/tabs.js` theo đúng quy ước `done === true`; `npm test` đạt 14/14 pass; thử thêm `'  ACTIVE '` ra `Tất cả (6) · [Đang làm (5)] · Đã xong (1)` và dữ liệu xấu `done: 'false'`, `done: 1` với `current = null` đếm đúng `Đang làm (2)`. |
---

## Yêu cầu đã gửi

### Phần A (Lượt 1)
> Chỉ sửa duy nhất tệp `src/filters.js`, giữ nguyên các hàm `todayLocal`, `overdue` và `module.exports`. Hoàn thiện hàm `filterByStatus(tasks, status)`:
> 1. Một việc đã xong khi và chỉ khi `task.done === true`; mọi giá trị khác (`false`, thiếu trường `done`, chuỗi `'false'`, số `1`...) đều tính là chưa xong.
> 2. Chuẩn hóa `status`: nếu là chuỗi thì bỏ khoảng trắng hai đầu và chuyển về chữ thường (ví dụ `' Done '` thành `'done'`).
> 3. Nếu `status` sau chuẩn hóa là `'active'` trả về mảng các việc chưa xong; `'done'` trả về mảng các việc đã xong; `'all'` hoặc bất kỳ giá trị nào khác (không truyền, `null`, `undefined`, số, chuỗi lạ...) thì trả về mảng chứa toàn bộ việc mà không báo lỗi.
> 4. Luôn trả về một mảng mới, giữ nguyên thứ tự gốc và không làm thay đổi mảng `tasks` truyền vào.

### Phần B (Lượt 2)
> Chỉ sửa duy nhất tệp `src/report.js`, giữ nguyên `module.exports = { countOverdueByAssignee };` và không dùng thư viện ngoài. Hoàn thiện hàm `countOverdueByAssignee(tasks, now)`:
> 1. Kiểm tra `now`: phải là đối tượng `Date` hợp lệ (`now instanceof Date && !Number.isNaN(now.getTime())`). Nếu không hợp lệ, ném lỗi `new Error('Thời điểm không hợp lệ')`.
> 2. Tính chuỗi ngày hôm nay theo giờ máy địa phương dạng `YYYY-MM-DD` (dùng `getFullYear()`, `getMonth() + 1`, `getDate()`).
> 3. Một việc quá hạn khi: `task.done !== true` VÀ `task.due` là chuỗi khớp định dạng `^\d{4}-\d{2}-\d{2}$` (và là ngày lịch hợp lệ), đồng thời `task.due < todayLocalString` (hạn trùng ngày hôm nay chưa quá hạn; hạn trống, `null`, thiếu `due` thì bỏ qua).
> 4. Tên người phụ trách lấy từ `task.assignee`: nếu là chuỗi thì `.trim()`; nếu sau trim rỗng hoặc không phải chuỗi (`null`, `undefined`...) thì dùng `'Chưa giao'`.
> 5. Trả về object `{ [tên]: số_lượng }` chỉ gồm những người có ít nhất 1 việc quá hạn (không có ai trả về `{}`). Không làm biến đổi mảng `tasks` gốc.

### Phần C (Lượt 3)
> Chỉ sửa duy nhất tệp `src/tasks.js`, giữ nguyên mảng `tasks`, hàm `markDone` và `module.exports`. Hoàn thiện hàm `renameTask(list, id, newTitle)`:
> 1. Kiểm tra `newTitle`: nếu `typeof newTitle !== 'string'` hoặc `newTitle.trim().length === 0`, ném `new Error('Tiêu đề phải là chuỗi khác rỗng')`.
> 2. Gọi `trimmed = newTitle.trim()`. Nếu `trimmed.length > 60`, ném `new Error('Tiêu đề tối đa 60 ký tự')`.
> 3. Kiểm tra `list` có phần tử nào thỏa `t.id === id` không. Nếu không có, ném `new Error(\`Không có việc ${id}\`)`.
> 4. Trả về mảng mới giữ nguyên thứ tự, trong đó phần tử có `t.id === id` được tạo object mới `{ ...t, title: trimmed }`, các phần tử khác giữ nguyên. Không làm thay đổi mảng `list` hay object gốc.