# Chưa nộp quỹ — Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in người chưa nộp đủ quỹ của một tháng để chị Linh nhắn nhắc.

**Architecture:** Tạo `src/dues.js` chứa hàm `unpaidLines(entries, members, month)` trả mảng các dòng cần in. `src/app.js` chỉ đọc đối số, gọi hàm, in và đặt mã thoát.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn.
- Không sửa `data/`; không cài thêm gói npm.
- `npm test` phải qua hết sau mỗi task.
- Không tự commit: xong mỗi task thì dừng để Nam đọc diff.

---

### Task 1: Tạo src/dues.js với hàm unpaidLines

**Files:**
- Create: `src/dues.js`

**Interfaces:**
- Consumes: (không có task trước)
- Produces: `unpaidLines(entries, members, month) -> string[]`

Hàm nhận `entries` (sổ quỹ), `members` (thành viên), `month` (kết quả `parseMonth`). Lọc khoản có `amount > 0` trong tháng bằng `entriesOfMonth`; cộng dồn theo tên dùng `samePerson`; chỉ xét thành viên `active: true`; so với `MONTHLY_DUES`. Nếu không có khoản nộp nào trong tháng: trả `['Tháng ' + monthLabel(month) + ' chưa có khoản nộp nào trong sổ quỹ.']`. Nếu mọi người đủ: trả `['Tháng ' + monthLabel(month) + ': mọi người đã nộp đủ.']`. Nếu có người thiếu: dòng đầu `'Tháng ' + monthLabel(month) + ': N người chưa nộp đủ (mức 100.000 đ)'`, rồi mỗi người `'- tên: còn thiếu X'` dùng `vnd`, theo thứ tự trong `members`.

- [ ] **Step 1:** Tạo `src/dues.js`, viết và export `unpaidLines`.
- [ ] **Step 2:** Kiểm hàm chạy đúng với tháng 11/2026 (có người thiếu).

Run: `node -e "const {unpaidLines}=require('./src/dues');const {loadEntries,loadMembers}=require('./src/ledger');const {parseMonth}=require('./src/month');console.log(unpaidLines(loadEntries(),loadMembers(),parseMonth('2026-11')).join('\n'))"`
Expected:
```
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```
mã thoát 0.

- [ ] **Step 3:** Kiểm hàm với tháng 10/2026 (mọi người đủ).

Run: `node -e "const {unpaidLines}=require('./src/dues');const {loadEntries,loadMembers}=require('./src/ledger');const {parseMonth}=require('./src/month');console.log(unpaidLines(loadEntries(),loadMembers(),parseMonth('2026-10')).join('\n'))"`
Expected:
```
Tháng 10/2026: mọi người đã nộp đủ.
```
mã thoát 0.

---

### Task 2: Nối lệnh unpaid vào src/app.js

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidLines` từ Task 1 (`src/dues.js`)
- Produces: lệnh `node src/app.js unpaid <YYYY-MM>`

Thêm nhánh `command === 'unpaid'` vào `main` trong `src/app.js`. Nếu thiếu `monthText`: `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>')`, trả `1`. Gọi `parseMonth(monthText)`, nếu `null`: `console.error('Tháng không hợp lệ: ' + monthText + ' (cần dạng YYYY-MM, ví dụ 2026-11)')`, trả `1`. Gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng dòng bằng `console.log`, trả `0`. Cập nhật câu lỗi lệnh không tìm thấy: thêm `unpaid` vào danh sách.

- [ ] **Step 1:** Sửa `src/app.js`: thêm nhánh `unpaid`, require `unpaidLines` và `loadMembers`.
- [ ] **Step 2:** Kiểm tháng 11/2026 qua lệnh đầy đủ (tiêu chí 1 của spec).

Run: `node src/app.js unpaid 2026-11`
Expected:
```
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```
mã thoát 0.

- [ ] **Step 3:** Kiểm tháng 10/2026 (tiêu chí 2 của spec — mọi người đủ).

Run: `node src/app.js unpaid 2026-10`
Expected:
```
Tháng 10/2026: mọi người đã nộp đủ.
```
mã thoát 0.

---

### Task 3: Kiểm các trường hợp lỗi và phần cũ không đổi

**Files:** không đổi tệp.

**Interfaces:**
- Consumes: Task 2 — lệnh `unpaid` đã hoạt động
- Produces: mọi tiêu chí còn lại trong spec cho kết quả đúng

- [ ] **Step 1:** Kiểm tháng chưa có khoản nộp (tiêu chí 3 của spec).

Run: `node src/app.js unpaid 2026-12`
Expected:
```
Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.
```
mã thoát 0.

- [ ] **Step 2:** Kiểm thiếu tham số tháng (tiêu chí 4 của spec — mã thoát 1).

Run: `node src/app.js unpaid`
Expected:
```
Cách dùng: node src/app.js unpaid <YYYY-MM>
```
mã thoát 1.

- [ ] **Step 3:** Kiểm tham số tháng sai dạng (tiêu chí 5 của spec — mã thoát 1).

Run: `node src/app.js unpaid abc-12`
Expected:
```
Tháng không hợp lệ: abc-12 (cần dạng YYYY-MM, ví dụ 2026-11)
```
mã thoát 1.

- [ ] **Step 4:** Kiểm lệnh total vẫn đúng và npm test qua hết (tiêu chí 6 của spec).

Run: `node src/app.js total 2026-11`
Expected:
```
Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)
```
mã thoát 0.

Run: `npm test`
Expected: mã thoát 0.

- [ ] **Step 5:** Kiểm sổ quỹ không bị sửa (tiêu chí 7 của spec).

Run: `git diff data/`
Expected:
```
```
mã thoát 0.
