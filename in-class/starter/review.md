# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | 11 tests passed, 0 failed; exit code 0. |
| `npm run check` | 11 tests passed; kiểm tên báo 4 chỗ sai (2 tên tệp, 1 route, 1 hàm); exit code 1. |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| `src/routes/checkList.js` đặt tên tệp camelCase. | 6 | `npm run check` báo sai tên tệp. |
| `test/checkList.test.js` đặt tên tệp camelCase. | 6 | `npm run check` báo sai tên tệp. |
| Route `GET /devices/checkList` viết hoa giữa đường dẫn. | 7 | `npm run check` báo sai đường dẫn route. |
| Hàm `getCheckList` không bắt đầu bằng `on` và được viết trong `src/routes/checkList.js`, không phải `src/routes/devices.js`. | 8 | `npm run check` báo sai tên hàm; đọc `src/routes/checkList.js` và `src/server.js`. |
| Hàm mới `cleanCode` lặp chức năng chuẩn hóa mã của `normalizeCode`. | 4 | Đọc `src/routes/checkList.js` và `src/lib/text.js`. |
| Hàm mới `codeOrder` lặp chức năng xếp mã của `compareCode`. | 4 | Đọc `src/routes/checkList.js` và `src/lib/text.js`. |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): `npm test` xanh nhưng `npm run check` phát hiện bốn lỗi đặt tên, đồng thời hai hàm mới trùng chức năng với helper dùng chung của nhóm. Cần sửa các điểm này rồi chạy lại kiểm tra đầy đủ.
