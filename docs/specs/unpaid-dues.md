# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn in danh sách người chưa nộp đủ quỹ của một tháng, kèm số còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, dữ liệu là `data/ledger.json` và `data/members.json` hiện có. Mỗi tiêu chí: lệnh → kết quả in ra đúng từng chữ → mã thoát.

1. Tháng 11/2026 có người active chưa nộp đủ (Nam chưa nộp; Hà nộp 50K; Bình nộp `bình ` 50K + `Bình` 50K = 100K đủ nhờ `samePerson`; Linh 150K đủ; An `active: false` không tính): `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` → `- Nam: còn thiếu 100.000 đ` → `- Hà: còn thiếu 50.000 đ` → mã thoát 0.

2. Tháng 10/2026 mọi người active đã nộp đủ (Linh, Nam, Bình, Hà mỗi người 100K; An `active: false` lúc chạy lệnh nên không tính): `node src/app.js unpaid 2026-10` → `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.

3. Tháng chưa có khoản nộp nào trong sổ — in một dòng báo, không in cả nhóm để tránh nhắn nhầm (quyết định 8): `node src/app.js unpaid 2026-12` → `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.

4. Thiếu tham số tháng — báo lỗi ra stderr như lệnh `total`, câu cách dùng đổi `total` thành `unpaid` (quyết định 7): `node src/app.js unpaid` → `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.

5. Tham số tháng sai dạng — báo lỗi ra stderr như lệnh `total` (quyết định 7): `node src/app.js unpaid abc-12` → `Tháng không hợp lệ: abc-12 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.

6. Lệnh `total` vẫn chạy đúng như trước và `npm test` vẫn qua hết sau khi thêm lệnh `unpaid`: `node src/app.js total 2026-11` → `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0; `npm test` → mã thoát 0.

7. Sổ quỹ không bị sửa sau khi chạy lệnh — lệnh chỉ đọc, không ghi `data/`: `git diff data/` → (không in gì) → mã thoát 0.

## Ngoài phạm vi
- Gửi tin nhắn nhắc tự động cho từng người.
- Ghi hay sửa sổ quỹ `data/`.
- Chuyển tiền nộp dư sang tháng sau.
- Tính theo ngày vào nhóm hay ngày rời nhóm (chỉ xét `active` lúc chạy lệnh).
- Giao diện web.

## Ràng buộc (từ AGENTS.md)
CommonJS; lệnh mới tính trong tệp riêng ở `src/`; `src/app.js` chỉ nối lệnh; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn; lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm.

## Các cách đã cân nhắc
- Chọn: lệnh riêng `unpaid` in ra màn hình. Nhỏ nhất, đúng việc nhắn nhắc.
- Bỏ: thêm vào lệnh `total`. Báo cáo thu chi dài thêm mà vẫn phải chọn tháng.
- Bỏ: tự gửi tin nhắn nhắc. Cần tài khoản nhắn tin, chị Linh không cần.
