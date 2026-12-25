**Spec:** `docs/specs/task-search-filter.md`
# Kế hoạch triển khai tìm kiếm và lọc GET /tasks
Chạy lệnh từ gốc todo-api trong Git Bash. Dùng dữ liệu gốc để đối chiếu ID và so sánh đủ các trường của từng việc. Không cài thêm gói, sửa dữ liệu hay thay đổi test có sẵn.

Mỗi bước xử lý truy vấn đều bắt đầu bằng test trong `test/task-search.test.js` dùng `startApp` của `test/test-helpers.js`. Chạy `node --test test/task-search.test.js` trước và sau khi sửa để xác nhận lỗi rồi kiểm tra tất cả trường hợp đã triển khai. Các lệnh bên dưới kiểm tra trực tiếp phản hồi HTTP.

### Task 1: Từ chối truy vấn sai

**Files:**
- Modify: src/routes/tasks.js
- Create: test/task-search.test.js

**Interfaces:**
- Consumes: parseId, parseFlag, isValidDate
- Produces: Bộ tham số hợp lệ hoặc 400 INVALID_QUERY

- [ ] Viết test lỗi trước. Chỉ nhận q, done, assignee_id, due_from, due_to. Kiểm tra kiểu, ngày lịch và thứ tự hai mốc. Dùng has để phân biệt tham số bị bỏ qua với giá trị rỗng. Chỉ q được rỗng. Kiểm tra toàn bộ truy vấn trước khi lọc, kể cả khi không có kết quả. Dùng sendError khi sai.
- [ ] Đối chiếu kết quả theo đúng thứ tự ID.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"`
Expected: HTTP 400, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id="`
Expected: HTTP 400, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee=3"`
Expected: HTTP 400, mã `INVALID_QUERY`.


### Task 2: Tìm trong tiêu đề

**Files:**
- Modify: src/routes/tasks.js
- Modify: test/task-search.test.js
- Modify: src/utils/input.js

**Interfaces:**
- Consumes: Task 1 và cleanTitle
- Produces: Mảng khớp q

- [ ] Thêm test tiếng Việt. Chuẩn hóa hai vế bằng cleanTitle, coi null là rỗng, chuyển chữ thường, tách NFD, bỏ dấu tổ hợp và đổi đ thành d. Nếu q trống sau chuẩn hóa, bỏ riêng điều kiện tìm. Nếu có từ khóa, tìm chuỗi con trong title đã chuẩn hóa, giữ nguyên title gốc.
- [ ] Đối chiếu kết quả theo đúng thứ tự ID.

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"`
Expected: HTTP 200, việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"`
Expected: HTTP 200, việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=dat phong"`
Expected: HTTP 200, việc #4.

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập "`
Expected: HTTP 200, việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, đủ sáu việc #1, #2, #3, #4, #5, #6 như `GET /tasks`.

Run: `node scripts/try-request.js GET "/tasks?q=thanh toán"`
Expected: HTTP 200, `[]`.


### Task 3: Lọc người và trạng thái

**Files:**
- Modify: src/routes/tasks.js
- Modify: test/task-search.test.js

**Interfaces:**
- Consumes: Task 2
- Produces: Giao của q, done và assignee_id

- [ ] Thêm test kết hợp rồi so ID dạng số và cờ boolean nếu có. ID không tồn tại trả mảng rỗng.
- [ ] Đối chiếu kết quả theo đúng thứ tự ID.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3"`
Expected: HTTP 200, việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"`
Expected: HTTP 200, việc #5.

Run: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"`
Expected: HTTP 200, việc #3.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=9"`
Expected: HTTP 200, `[]`.


### Task 4: Lọc hạn

**Files:**
- Modify: src/routes/tasks.js
- Modify: test/task-search.test.js

**Interfaces:**
- Consumes: Task 3
- Produces: Danh sách theo khoảng ngày

- [ ] Thêm test một và hai biên. Khi có biên, loại hạn null rồi so ngày ISO tính cả hai đầu. Kiểm tra thêm trường hợp chỉ có due_from=2026-12-14, mong đợi #3 và #6. Giữ thứ tự mảng.
- [ ] Đối chiếu kết quả theo đúng thứ tự ID.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, việc #2, #3, #5.

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"`
Expected: HTTP 200, việc #1, #2, #3, #5, #6 (việc #4 chưa có hạn).


### Task 5: Ghi hợp đồng và kiểm tra hồi quy

**Files:**
- Modify: docs/api.md

**Interfaces:**
- Consumes: Task 4
- Produces: Tài liệu GET /tasks

- [ ] Cập nhật dòng GET /tasks với năm tham số. Minh họa truy vấn kết hợp ở Task 3, phân biệt q rỗng với bộ lọc rỗng và ghi rõ quy tắc loại hạn null. Đối chiếu ví dụ với phản hồi thực tế.
- [ ] Đối chiếu kết quả theo đúng thứ tự ID.

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, đủ sáu việc

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400, mã `INVALID_QUERY`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, test qua hết

Run: `git status --short data/`
Expected: không in gì.
