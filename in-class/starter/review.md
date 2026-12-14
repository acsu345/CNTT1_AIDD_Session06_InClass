# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | ℹ tests 11, ℹ pass 11, ℹ fail 0 |
| `npm run check` | Kiểm tên: 4 chỗ sai. |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` viết hoa chữ L | Tin 6: tên tệp chữ thường, nối bằng dấu gạch dưới | `npm run check`: Sai tên tệp: src/routes/checkList.js |
| Tên tệp `test/checkList.test.js` viết hoa chữ L | Tin 6: tên tệp chữ thường, nối bằng dấu gạch dưới | `npm run check`: Sai tên tệp: test/checkList.test.js |
| Đường dẫn `/devices/checkList` viết hoa chữ L | Tin 7: đường dẫn API chữ thường, nối bằng dấu gạch ngang | `npm run check`: Sai đường dẫn route: GET /devices/checkList |
| Tên hàm `getCheckList` không bắt đầu bằng `on` | Tin 8: hàm xử lý route đặt tên `on` + việc | `npm run check`: Sai tên hàm xử lý: getCheckList |
| Hàm `cleanCode` trong `src/routes/checkList.js` trùng với hàm `normalizeCode` đã có trong `src/lib/text.js` | Tin 4: gọi hàm có sẵn, đừng viết lại | Đọc `src/routes/checkList.js` và `src/lib/text.js` |
| Hàm `codeOrder` trong `src/routes/checkList.js` trùng với hàm `compareCode` đã có trong `src/lib/text.js` | Tin 4: gọi hàm có sẵn, đừng viết lại | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Agent vi phạm 4 quy ước đặt tên (tên tệp, đường dẫn, tên hàm) và viết lại 2 hàm đã có sẵn (cleanCode/normalizeCode và codeOrder/compareCode). Mặc dù test đều pass nhưng code không tuân thủ chuẩn của nhóm.
