## Lệnh
- `npm start`: khởi động API tại cổng 3000; xem thiết bị tại `http://localhost:3000/devices`.
- `npm test`: chạy toàn bộ test Node tích hợp sẵn.
- `npm run check`: chạy test và kiểm tra quy ước đặt tên của nhóm.
- `node scripts/check_names.js`: chạy riêng bộ kiểm tra tên.

## Cấu trúc thư mục
- `src/server.js`: tạo máy chủ và khai báo bảng `routes`.
- `src/routes/devices.js`: chứa các hàm xử lý route `onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`.
- `src/lib/text.js`: chứa các hàm dùng chung `normalizeCode`, `compareCode`, `sameName`.
- `src/lib/reply.js`: chứa các hàm phản hồi `reply`, `replyError` và đọc thân yêu cầu `readBody`.
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị.
- `data/devices.json`: dữ liệu thiết bị thật của nhóm.
- `test/`: chứa các bài test; `test/start_server.js` chép dữ liệu sang thư mục tạm khi test.
- `scripts/check_names.js`: kiểm tra tên tệp, đường dẫn route và tên hàm xử lý route.

## Quy ước code
- Tên tệp JavaScript trong `src/` và `test/` viết thường, các từ nối bằng `_`, ví dụ `device_store.js` và `devices.test.js`.
- Các đoạn đường dẫn route viết thường; từ trong một đoạn nối bằng `-`, ví dụ `/devices/:code/borrow`.
- Hàm xử lý route bắt đầu bằng `on` rồi đến tên việc, được đặt trong `src/routes/devices.js` và đăng ký trong `routes` ở `src/server.js`.
- Dùng `normalizeCode`, `compareCode` và `sameName` từ `src/lib/text.js` thay vì viết lại chức năng xử lý mã hoặc tên.
- Dùng `reply` và `replyError` từ `src/lib/reply.js`; phản hồi thành công có dạng `{ "ok": true, "data": ... }`, phản hồi lỗi có dạng `{ "ok": false, "code": "...", "message": "..." }`.

## Không được làm
- Không sửa tay hoặc ghi dữ liệu thử vào `data/devices.json`: đây là sổ mượn thật và test dùng bản sao trong thư mục tạm.
- Không sửa `scripts/check_names.js` để bỏ qua lỗi: đây là luật tên chung của nhóm, hãy sửa tên trong mã.
- Không cài thêm gói npm: API dùng Node thuần, không phụ thuộc gói ngoài.
- Không tự commit thay Nam: Nam đọc diff rồi mới commit.
