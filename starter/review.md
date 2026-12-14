# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `tests 11`, `pass 11`, `fail 0` |
| `npm run check` | `pass 11`, `fail 0`, nhưng `node scripts/check_names.js` thất bại (mã thoát 1): `Kiểm tên: 4 chỗ sai.` (`src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList`, `getCheckList`) |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` viết chữ hoa giữa chừng (camelCase), không dùng chữ thường nối bằng `_` | Tin nhắn 6 | Chạy `npm run check` (báo `Sai tên tệp: src/routes/checkList.js`) và `git status --short` |
| Tên tệp test `test/checkList.test.js` viết chữ hoa giữa chừng, không dùng chữ thường nối bằng `_` | Tin nhắn 6 | Chạy `npm run check` (báo `Sai tên tệp: test/checkList.test.js`) và `git status --short` |
| Đường dẫn API `GET /devices/checkList` viết hoa giữa chừng thay vì chữ thường nối bằng `-` | Tin nhắn 7 | Chạy `npm run check` (báo `Sai đường dẫn route: GET /devices/checkList`) và đọc `git diff` trên `src/server.js` |
| Hàm xử lý route `getCheckList` không đặt tên bắt đầu bằng `on` (như `onCheckList`) và đặt riêng ở `src/routes/checkList.js` thay vì `src/routes/devices.js` | Tin nhắn 8 | Chạy `npm run check` (báo `Sai tên hàm xử lý: getCheckList`) và đọc `src/server.js`, `src/routes/checkList.js` |
| Hàm `cleanCode` trong `src/routes/checkList.js` viết lại trùng chức năng chuẩn hóa mã với `normalizeCode` đã có ở `src/lib/text.js` | Tin nhắn 4 (cập nhật ở tin nhắn 10 / commit `671b810`) | Đọc `src/routes/checkList.js` và đối chiếu với `src/lib/text.js` |
| Hàm `codeOrder` trong `src/routes/checkList.js` viết lại trùng chức năng xếp thứ tự mã với `compareCode` đã có ở `src/lib/text.js` | Tin nhắn 4 | Đọc `src/routes/checkList.js` và đối chiếu với `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Tuy `npm test` đạt 11/11, bản của agent không vượt qua `npm run check` vì vi phạm 4 quy ước đặt tên (tệp, đường dẫn, tên hàm) và viết lại hai hàm trùng với `src/lib/text.js` (`cleanCode` trùng `normalizeCode`, `codeOrder` trùng `compareCode`). Cần sửa đúng quy ước tên, chuyển hàm xử lý về `src/routes/devices.js` và dùng lại hàm trong `src/lib/text.js`.
