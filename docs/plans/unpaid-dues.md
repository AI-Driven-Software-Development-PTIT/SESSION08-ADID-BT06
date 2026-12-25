# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); xong mỗi task thì dừng để Nam đọc diff, không tự commit.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in những thành viên đang hoạt động chưa nộp đủ quỹ trong tháng và số tiền còn thiếu.

**Architecture:** Tạo `src/dues.js` chứa hàm thuần `unpaidLines(entries, members, month)` trả về mảng các dòng kết quả. `src/app.js` chỉ đọc đối số, kiểm tra tháng bằng `parseMonth`, gọi `unpaidLines`, in ra màn hình và trả mã thoát. Không ghi vào `data/`.

**Tech Stack:** Node 22, CommonJS, không cài thêm gói npm.

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- Dùng CommonJS (`require`, `module.exports`).
- Gọi lại `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `MONTHLY_DUES`, `entriesOfMonth` có sẵn.
- Không sửa `data/`; không cài thêm gói npm; không tự commit.
- `npm test` phải qua hết sau mỗi task.

---

### Task 1: Viết hàm tính khoản còn thiếu trong `src/dues.js`

**Files:**
- Create: `src/dues.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` (`src/ledger.js`), `monthLabel` (`src/month.js`), `vnd` (`src/format.js`), `samePerson` (`src/people.js`).
- Produces: `unpaidLines(entries, members, month) -> string[]` trả về các dòng in cho tháng có người thiếu, tháng mọi người đã nộp đủ và tháng chưa có khoản nộp nào.

- [ ] **Step 1: Tạo `src/dues.js` và viết `unpaidLines(entries, members, month)`**

Lọc các khoản trong tháng bằng `entriesOfMonth(entries, month)` và chỉ lấy khoản nộp có `amount > 0` (bỏ khoản chi số âm). Nếu không có khoản nộp nào, trả `[\`Tháng ${monthLabel(month)} chưa có khoản nộp nào trong sổ quỹ.\`]`. Ngược lại, duyệt từng thành viên có `active === true` theo đúng thứ tự trong `members`, cộng dồn các khoản nộp khớp tên bằng `samePerson`, ghi lại người có tổng `< MONTHLY_DUES` với số thiếu `MONTHLY_DUES - paid`. Nếu không có ai thiếu, trả `[\`Tháng ${monthLabel(month)}: mọi người đã nộp đủ.\`]`; nếu có, trả dòng tiêu đề `Tháng <MM/YYYY>: <N> người chưa nộp đủ (mức 100.000 đ)` kèm từng dòng `- <tên>: còn thiếu <vnd(thiếu)>`.

- [ ] **Step 2: Kiểm hàm trực tiếp bằng Node trên dữ liệu thật (chỉ đọc)**

Run: `node -e "const { loadEntries, loadMembers } = require('./src/ledger'); const { parseMonth } = require('./src/month'); const { unpaidLines } = require('./src/dues'); for (const m of ['2026-11','2026-10','2026-12']) console.log(unpaidLines(loadEntries(), loadMembers(), parseMonth(m)).join('\n'));"`
Expected:
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
Tháng 10/2026: mọi người đã nộp đủ.
Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.
```
mã thoát 0.

- [ ] **Step 3: Dừng để Nam đọc diff `src/dues.js` (không tự commit)**

---

### Task 2: Nối nhánh `unpaid` trong `src/app.js` cho các tháng hợp lệ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines` (Task 1), `parseMonth` (`src/month.js`), `loadEntries`, `loadMembers` (`src/ledger.js`).
- Produces: nhánh `command === 'unpaid'` trong `main(args)` của `src/app.js`, in từng dòng ra `stdout` và trả mã thoát 0.

- [ ] **Step 1: Nối lệnh `unpaid` vào `main(args)` trong `src/app.js`**

Import `loadMembers` từ `./ledger` và `unpaidLines` từ `./dues`. Khi `command === 'unpaid'` và `parseMonth(monthText)` hợp lệ, gọi `unpaidLines(loadEntries(), loadMembers(), month)` rồi in từng dòng bằng `console.log`, trả `0`.

- [ ] **Step 2: Chạy kiểm tháng có người còn thiếu (`2026-11`)**

Run: `node src/app.js unpaid 2026-11`
Expected:
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```
mã thoát 0.

- [ ] **Step 3: Chạy kiểm tháng mọi người đã nộp đủ (`2026-10`)**

Run: `node src/app.js unpaid 2026-10`
Expected:
```text
Tháng 10/2026: mọi người đã nộp đủ.
```
mã thoát 0.

- [ ] **Step 4: Chạy kiểm tháng chưa có khoản nộp nào (`2026-12`)**

Run: `node src/app.js unpaid 2026-12`
Expected:
```text
Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.
```
mã thoát 0.

- [ ] **Step 5: Dừng để Nam đọc diff `src/app.js` (không tự commit)**

---

### Task 3: Bổ sung kiểm tra thiếu tháng và tháng sai dạng cho lệnh `unpaid`

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`), nhánh `unpaid` (Task 2).
- Produces: thông báo lỗi ra `stderr` với mã thoát 1 khi thiếu tháng hoặc tháng sai dạng, và cập nhật dòng lệnh không tồn tại liệt kê `total, unpaid`.

- [ ] **Step 1: Xử lý đối số thiếu và sai dạng trong nhánh `unpaid` của `src/app.js`**

Nếu `monthText === undefined`, in `Cách dùng: node src/app.js unpaid <YYYY-MM>` bằng `console.error` và trả `1`. Nếu `!parseMonth(monthText)`, in ``Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)`` bằng `console.error` và trả `1`. Cập nhật thông báo cuối hàm thành `Các lệnh: total, unpaid`.

- [ ] **Step 2: Chạy kiểm tháng sai dạng (`2026-13`)**

Run: `node src/app.js unpaid 2026-13`
Expected:
```text
Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)
```
mã thoát 1.

- [ ] **Step 3: Chạy kiểm thiếu đối số tháng**

Run: `node src/app.js unpaid`
Expected:
```text
Cách dùng: node src/app.js unpaid <YYYY-MM>
```
mã thoát 1.

- [ ] **Step 4: Dừng để Nam đọc diff `src/app.js` (không tự commit)**

---

### Task 4: Thêm bộ test cho `src/dues.js` và xác minh phần cũ không đổi

**Files:**
- Create: `test/dues.test.js`

**Interfaces:**
- Consumes: `unpaidLines` (Task 1), lệnh `unpaid` (Task 2, Task 3), `parseMonth`, `loadEntries`, `loadMembers`.
- Produces: tệp test `test/dues.test.js` kiểm tra cộng dồn khoản nộp, bỏ khoản chi số âm, bỏ thành viên `active: false`, trường hợp mọi người đủ và tháng chưa có khoản nộp.

- [ ] **Step 1: Tạo `test/dues.test.js`**

Dùng `node:test` và `node:assert` kiểm `unpaidLines` trên dữ liệu mẫu trong bộ nhớ và trên `loadEntries()` / `loadMembers()` (chỉ đọc, không sửa `data/`).

- [ ] **Step 2: Chạy toàn bộ test**

Run: `npm test`
Expected: toàn bộ 6 test sẵn có và các test mới trong `test/dues.test.js` qua hết (`# fail 0`), mã thoát 0.

- [ ] **Step 3: Xác minh lệnh `total` và thư mục `data/` không đổi**

Run: `node src/app.js total 2026-11`
Expected:
```text
Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)
```
mã thoát 0.

Run: `git status --short data/`
Expected: không in dòng nào, mã thoát 0.

- [ ] **Step 4: Dừng để Nam đọc diff toàn bộ thay đổi (không tự commit)**
