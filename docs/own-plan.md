# Plan: tìm kiếm và lọc danh sách việc (GET /tasks)

**Spec:** `docs/specs/task-search-filter.md`

Đứng ở gốc `todo-api`, chạy bằng Git Bash. Không cài gói npm, không sửa `data/`, `scripts/`, `tools/`, `package.json` và test có sẵn; test mới viết vào `test/task-search.test.js`. Xong mỗi task thì dừng cho Nam đọc diff, chưa sang task sau (AGENTS.md: người giao việc tự commit).

### Task 1: Chặn truy vấn sai trước khi lọc

**Files:**
- Modify: `src/routes/tasks.js`
- Create: `test/task-search.test.js`

**Interfaces:**
- Consumes: `sendError` (`src/utils/http.js`), `parseId`, `parseFlag` (`src/utils/input.js`), `isValidDate` (`src/utils/date.js`) — đang có.
- Produces: `readTaskQuery(query) -> { filter } | { error }`, mỗi tham số đã kiểm xong; `filter = { q, done, assigneeId, dueFrom, dueTo }`.

- [ ] **Step 1: Viết test lỗi trước.** Trong `test/task-search.test.js`, dùng `startApp` của `test/test-helpers.js`, gọi từng truy vấn sai và đòi 400 `INVALID_QUERY`: `assignee_id=abc`, `assignee_id=`, `assignee=3`, `due_from=2026-02-30`, `due_from=2026-12-14&due_to=2026-12-10`, `done=maybe`.
- [ ] **Step 2: Viết `readTaskQuery(query)` trong `src/routes/tasks.js`.** Duyệt `query.keys()`: tên ngoài năm tên `q`, `done`, `assignee_id`, `due_from`, `due_to` là lỗi; `done` qua `parseFlag`, `assignee_id` qua `parseId` (rỗng là lỗi), `due_from`/`due_to` qua `isValidDate`; cuối cùng `due_from` lớn hơn `due_to` là lỗi. Chỉ `q` được rỗng. `handleListTasks` gọi hàm này và `sendError(res, 400, 'INVALID_QUERY', error)`.
- [ ] **Step 3: Kiểm bằng lệnh**

Run: `node --test test/task-search.test.js`

Expected: `# fail 0`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`

Expected: HTTP 400, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id="`

Expected: HTTP 400, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?assignee=3"`

Expected: HTTP 400, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`

Expected: HTTP 400, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"`

Expected: HTTP 400, mã `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`

Expected: HTTP 400, mã `INVALID_QUERY`.

- [ ] **Step 4: Dừng để Nam đọc diff.**

### Task 2: Bỏ dấu khi so tên việc

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: `cleanTitle` (`src/utils/input.js`) — đang có; Task 1.
- Produces: `foldText(text) -> string`: hết khoảng trắng thừa, chữ thường, bỏ dấu, `đ` thành `d`; không phải chuỗi hay rỗng thì `""`.

- [ ] **Step 1: Viết `foldText(text)` ngay dưới `cleanTitle`** trong `src/utils/input.js` để dùng lại chỗ `cleanTitle` đã bỏ khoảng trắng thừa: `cleanTitle` trả `null` thì trả `""`; sau đó `normalize('NFD')`, xóa dấu tổ hợp, thay `đ`/`Đ`, `toLowerCase()`.
- [ ] **Step 2: Đặt tên một chỗ, xuất một chỗ:** thêm `foldText` vào dòng `module.exports` cuối tệp, không tạo tệp mới trong `src/utils/` khi `input.js` đã là chỗ đọc chữ người dùng gửi lên.
- [ ] **Step 3: Kiểm bằng lệnh**

Run: `node -e "const { foldText } = require('./src/utils/input'); console.log(JSON.stringify([foldText('  ĐĂNG   Nhập '), foldText('Đặt phòng họp'), foldText('   '), foldText(null)]))"`

Expected: `["dang nhap","dat phong hop","",""]`

Run: `npm run check`

Expected: `Kiểm tên: 0 lỗi.`, test qua hết

- [ ] **Step 4: Dừng để Nam đọc diff.**

### Task 3: Lọc theo ô tìm

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 1 (`filter.q`), Task 2 (`foldText`).
- Produces: `GET /tasks?q=` trả mảng việc có tên chứa từ khóa sau khi bỏ dấu, giữ nguyên thứ tự và tên gốc.

- [ ] **Step 1: Thêm điều kiện tìm vào `handleListTasks`.** `filter.q` đã qua `foldText`; rỗng thì bỏ điều kiện tìm, khác rỗng thì giữ việc có `foldText(t.title).includes(filter.q)`.
- [ ] **Step 2: Thêm test cho bảy trường hợp của ô tìm** vào `test/task-search.test.js`, so mảng `id` nhận được với mảng mong đợi.
- [ ] **Step 3: Kiểm bằng lệnh**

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

Expected: HTTP 200, đủ sáu việc #1, #2, #3, #4, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?q=thanh toán"`

Expected: HTTP 200, `[]`.

- [ ] **Step 4: Dừng để Nam đọc diff.**

### Task 4: Lọc người phụ trách và trạng thái xong

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 1 (`filter.assigneeId`, `filter.done`), Task 3 (điều kiện tìm đã có).
- Produces: một phép lọc duy nhất giữ việc thỏa mọi điều kiện đang bật; `assignee_id` ngoài danh sách thành viên trả mảng rỗng.

- [ ] **Step 1: Gộp ba điều kiện vào một lần `filter`.** Bỏ nhánh `done` cũ ở đầu `handleListTasks`, thay bằng một `tasks.filter(...)` kiểm `q`, `assigneeId`, `done` trong cùng một chỗ.
- [ ] **Step 2: Thêm test kết hợp** vào `test/task-search.test.js`: `assignee_id=3`, `assignee_id=3&done=false`, `q=bao cao&assignee_id=2&done=false`, `assignee_id=9`.
- [ ] **Step 3: Kiểm bằng lệnh**

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3"`

Expected: HTTP 200, việc #1, #5.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"`

Expected: HTTP 200, việc #5.

Run: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"`

Expected: HTTP 200, việc #3.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=9"`

Expected: HTTP 200, `[]`.

- [ ] **Step 4: Dừng để Nam đọc diff.**

### Task 5: Lọc theo khoảng hạn

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Task 4 (phép lọc đã gộp), `filter.dueFrom`, `filter.dueTo`.
- Produces: điều kiện hạn tính cả hai đầu và bỏ việc `due_date` là `null`.

- [ ] **Step 1: Thêm điều kiện hạn vào phép lọc.** Chỉ bật khi có `dueFrom` hoặc `dueTo`; so chuỗi `YYYY-MM-DD` nên không cần đổi sang `Date`, và việc chưa có hạn bị loại ngay từ điều kiện.
- [ ] **Step 2: Thêm test một biên và hai biên** vào `test/task-search.test.js`, trong đó có `due_from=2026-12-14` một mình.
- [ ] **Step 3: Kiểm bằng lệnh**

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`

Expected: HTTP 200, việc #2, #3, #5.

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"`

Expected: HTTP 200, việc #1, #2, #3, #5, #6 (việc #4 chưa có hạn).

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`

Expected: HTTP 200, việc #3, #6.

- [ ] **Step 4: Dừng để Nam đọc diff.**

### Task 6: Ghi hợp đồng và chạy hồi quy

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: Task 1 đến Task 5 (hành vi `GET /tasks` đã đủ).
- Produces: dòng `GET /tasks` trong `docs/api.md` ghi năm tham số và các trường hợp 400.

- [ ] **Step 1: Sửa dòng `GET /tasks`** trong `docs/api.md`: năm tham số, quy tắc so tên (bỏ dấu, không phân biệt hoa thường, bỏ khoảng trắng thừa), `q` rỗng là không tìm, tham số lọc rỗng là lỗi, lọc hạn bỏ việc chưa có hạn.
- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node scripts/try-request.js GET /tasks`

Expected: HTTP 200, đủ sáu việc #1, #2, #3, #4, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?q=  ĐĂNG   nhap " | grep -E '^HTTP|"id"'`

Expected: `HTTP 200`, `"id": 1,`, `"id": 5,`

Run: `npm run check`

Expected: `Kiểm tên: 0 lỗi.`, test qua hết

Run: `git status --short data/`

Expected: không in gì.

- [ ] **Step 3: Dừng để Nam đọc diff.**
