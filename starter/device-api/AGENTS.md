# Quy ước repo device-api

## Lệnh
- Chạy API: `npm start` (mở http://localhost:3000/devices)
- Chạy toàn bộ test: `npm test`
- Chạy kiểm tra đầy đủ (test và kiểm tên): `npm run check`
- Chạy riêng script kiểm quy ước đặt tên: `node scripts/check_names.js`

## Cấu trúc thư mục
- `src/server.js`: khởi tạo HTTP server và khai báo bảng `routes`
- `src/routes/devices.js`: chứa các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`)
- `src/lib/text.js`: hàm xử lý chữ dùng chung (`normalizeCode`, `compareCode`, `sameName`)
- `src/lib/reply.js`: hàm trả JSON dùng chung (`reply`, `replyError`, `readBody`)
- `src/store/device_store.js`: đọc/ghi tệp dữ liệu (`readDevices`, `writeDevices`)
- `data/devices.json`: dữ liệu mượn thiết bị thật của nhóm
- `scripts/check_names.js`: script kiểm tra tên tệp, đường dẫn route và tên hàm xử lý
- `test/`: các tệp test và `test/start_server.js` (chép dữ liệu ra thư mục tạm để chạy test)

## Quy ước code
- Tên tệp trong `src/` và `test/` viết chữ thường, nối bằng `_` (ví dụ `device_store.js`, `devices.test.js`), không dùng camelCase hay dấu `-`.
- Đường dẫn API trong bảng `routes` viết chữ thường, nối bằng `-` (ví dụ `/devices/:code/borrow`), không viết hoa giữa chừng.
- Hàm xử lý route đặt tên bắt đầu bằng `on` + hành động (ví dụ `onListDevices`), đặt trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`.
- Chuẩn hóa mã, xếp thứ tự mã và so sánh tên người phải gọi lại `normalizeCode`, `compareCode`, `sameName` từ `src/lib/text.js`, không viết lại hàm trùng chức năng.
- Trả kết quả thành công dùng `reply` (`{ "ok": true, "data": ... }`) và trả lỗi dùng `replyError` (`{ "ok": false, "code", "message" }`) từ `src/lib/reply.js`.

## Không được làm
- Không sửa tay hoặc ghi trực tiếp vào `data/devices.json` khi thử nghiệm (vì đây là sổ mượn thiết bị thật của nhóm; test đã tự chép ra thư mục tạm).
- Không sửa `scripts/check_names.js` để lách lỗi đặt tên (vì đây là luật chung của nhóm, sai tên phải sửa lại mã nguồn).
- Không cài thêm gói npm ngoài (vì dự án chỉ dùng Node thuần `node:http` và thư viện chuẩn).
- Không tự `git commit` thay người dùng (vì Nam cần tự đọc diff kiểm tra trước khi commit).
