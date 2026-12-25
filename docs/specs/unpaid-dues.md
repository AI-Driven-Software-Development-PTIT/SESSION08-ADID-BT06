# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người duyệt: Trần Nguyễn Hữu Khánh · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn chạy lệnh in ra những thành viên đang trong nhóm chưa nộp đủ quỹ của một tháng kèm số tiền còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, dữ liệu là `data/ledger.json` và `data/members.json` hiện có. Mỗi tiêu chí: lệnh → các dòng in ra đúng từng chữ → mã thoát.
1. Tháng có người nộp thiếu và chưa nộp (chỉ tính người đang trong nhóm, cộng dồn nhiều lần nộp, so tên không phân biệt hoa thường hay khoảng trắng thừa, bỏ khoản chi số âm, bỏ An đã rời nhóm): `node src/app.js unpaid 2026-11` → in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ`, mã thoát 0.
2. Tháng mọi người đang trong nhóm đã nộp đủ: `node src/app.js unpaid 2026-10` → in `Tháng 10/2026: mọi người đã nộp đủ.`, mã thoát 0.
3. Tháng chưa có khoản nộp nào trong sổ quỹ (tránh nhắn nhầm cả nhóm khi chưa ghi sổ): `node src/app.js unpaid 2026-12` → in `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`, mã thoát 0.
4. Tháng gõ sai dạng: `node src/app.js unpaid 2026-13` → in ra stderr `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`, mã thoát 1.
5. Thiếu đối số tháng: `node src/app.js unpaid` → in ra stderr `Cách dùng: node src/app.js unpaid <YYYY-MM>`, mã thoát 1.
6. Phần cũ và sổ quỹ không đổi: `npm test` → 6/6 test qua (`# pass 6`, `# fail 0`), mã thoát 0; `node src/app.js total 2026-11` → in `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`, mã thoát 0; `git status --short data/` → không in gì, mã thoát 0.

## Ngoài phạm vi
- Gửi tin nhắn nhắc tự động.
- Ghi hay sửa sổ quỹ trong `data/`.
- Chuyển tiền nộp dư (như khoản dư 50.000 đ của Linh tháng 11/2026) sang tháng sau.
- Tính thành viên theo ngày vào hoặc ngày rời nhóm (chỉ xét trường `active` tại thời điểm chạy lệnh).
- Giao diện web.

## Ràng buộc (từ AGENTS.md)
CommonJS; lệnh mới tính toán trong một tệp riêng ở `src/`, `src/app.js` chỉ nối lệnh; gọi lại `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `MONTHLY_DUES`, `entriesOfMonth` có sẵn; lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm; không tự commit.

## Các cách đã cân nhắc
- Chọn: lệnh riêng `unpaid <YYYY-MM>` in ra màn hình. Nhỏ gọn, đúng nhu cầu nhắn nhắc từng người.
- Bỏ: thêm vào lệnh `total`. Lệnh `total` phục vụ báo cáo thu chi, gộp vào sẽ dài thêm mà vẫn phải nhập tháng.
- Bỏ: tự gửi tin nhắn nhắc. Cần tài khoản nhắn tin ngoài phạm vi của nhóm.

## Để người làm tự chọn
Tên tệp và tên hàm tính toán mới trong `src/`.
