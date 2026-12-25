# So sánh plan tự viết và plan của agent

Mức AI: AI-0 (tự viết, không nhờ AI). Phần Nâng cao.

Lấy số bằng lệnh `node check.mjs compare-plans <repo>` (đứng ở thư mục chứa `check.mjs`), chép đúng số vào bảng.

## 1. Bảng số liệu

| Tiêu chí | Plan tự viết | Plan của agent |
|---|---|---|
| Số task | 6 | 5 |
| Task có lệnh kiểm và kết quả mong đợi | 6 | 5 |
| Task kiểm mơ hồ hoặc không có lệnh kiểm | 0 | 0 |
| Tham chiếu tới task chưa làm (sai thứ tự) | 0 | 0 |
| Tiêu chí của spec có lệnh kiểm trong plan | 19/19 | 19/19 |
| Số dòng của plan | 203 | 140 |

## 2. Từng điểm khác nhau

| Điểm khác (tiêu chí, tự viết, agent) | Task cụ thể | Giải thích |
|---|---|---|
| Số task: tự viết 6, agent 5 | Task 5 "Lọc theo khoảng hạn" (tự viết) so với Task 3 "Lọc danh sách việc" (agent) | Agent gộp lọc người, trạng thái và khoảng hạn vào một task; mình tách lọc hạn ra riêng vì đây là chỗ dễ sai nhất (việc #4 `due_date` là `null`, tính cả hai đầu). Tách ra thì đọc diff thấy ngay chỗ hỏng. |
| Tệp mới: tự viết 0, agent 2 | Task 2 "Bỏ dấu khi so tên việc" (tự viết) so với Task 1 "Chuẩn hóa chữ để tìm" (agent) | Agent tạo `src/utils/text.js` và `src/utils/task-filter.js`; mình thêm `foldText` vào `src/utils/input.js` đang có và để `readTaskQuery` trong `src/routes/tasks.js`. Ít tệp hơn nhưng hàm lọc nằm trong route nên không test đơn vị riêng được như agent. |
| Cách kiểm: tự viết qua HTTP, agent qua `node -e` | Task 1 và Task 3 (tự viết) so với Task 2 và Task 3 (agent) | Agent kiểm hàm bằng `node -e` gọi thẳng `parseTaskFilter`/`filterTasks`; mình kiểm bằng `node scripts/try-request.js GET ...` và `node --test test/task-search.test.js` để thấy đúng mã HTTP, đúng dạng lỗi mà app của Hà nhận. |
| Ranh giới task: tự viết tách tài liệu, agent gộp | Task 6 "Ghi hợp đồng và chạy hồi quy" (tự viết) so với Task 4 "Nối vào GET /tasks và cập nhật docs/api.md" (agent) | Agent để sửa `src/routes/tasks.js` và `docs/api.md` trong cùng một task; mình để Task 6 chỉ sửa `docs/api.md`, nhờ vậy Task 1 đến Task 5 đều là thay đổi mã và mỗi lần dừng đọc diff chỉ có một loại thay đổi. |
| Thứ tự ưu tiên kiểm lỗi: tự viết Task 1 chặn truy vấn sai trước, agent kiểm chữ trước | Task 1 "Chặn truy vấn sai trước khi lọc" (tự viết) so với Task 1 "Chuẩn hóa chữ để tìm" (agent) | Mình làm phần từ chối 400 trước để 5 tiêu chí lỗi (14 đến 18) có đường kiểm ngay từ task đầu; agent làm phần bỏ dấu trước nên các tiêu chí lỗi chỉ được kiểm ở Task 2 và Task 4. |

## 3. Kết luận

- Plan tự viết có 6 task so với 5 task của agent, và dài 203 dòng so với 140 dòng: chia nhỏ hơn thì mỗi lần dừng đọc diff ít thay đổi hơn, nhưng tốn công hơn khi làm.
- Cả hai plan đều phủ 19/19 tiêu chí của spec và không có task nào kiểm mơ hồ, nên khác biệt không nằm ở độ phủ mà ở chỗ đặt ranh giới task.
- Agent tách phần đọc tham số và phần lọc ra 2 tệp trong `src/utils/` nên test đơn vị được bằng `node -e`; mình để cả hai trong `src/routes/tasks.js` nên chỉ kiểm được qua HTTP.
- Việc tách lọc hạn thành Task 5 của mình đáng giữ: 1 task chỉ có 1 điều kiện, sai ở đâu thấy ngay ở đó thay vì lẫn trong một task ba điều kiện của agent.
- Lần sau mình sẽ làm khác đi: chia task theo hàm chứ không theo route, tức là đặt phần đọc tham số và phần lọc ra `src/utils/` như agent để có ít nhất 3 lệnh `node -e` kiểm hàm riêng, thay vì 6 task mà 0 hàm nào test được độc lập.
