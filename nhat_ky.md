# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `ef7205d` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` ở `src/filters.js`; 3 test phần A và 4 test cũ đều qua; thử thêm bằng `node -e`: `' Done '` ra `['T3']`, bỏ qua `status`/truyền `null`/`123` đều trả mảng mới 6 việc (`newArray: true`), dữ liệu xấu (`done: 'false'`, `done: 1`, thiếu `done`) được coi là chưa xong. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Chỉ sửa tệp `src/filters.js`, hoàn thiện hàm `filterByStatus(tasks, status)` theo quy ước: việc đã xong khi và chỉ khi `done === true` (mọi giá trị khác như `false`, chuỗi `'false'`, số `1`, thiếu trường `done` là chưa xong); `status` bỏ khoảng trắng hai đầu và không phân biệt hoa thường (`'all'`, `'active'`, `'done'`), các giá trị khác kể cả không truyền/`null`/số thì lấy mọi việc và không báo lỗi; luôn trả mảng mới, giữ thứ tự và không làm đổi danh sách hay việc truyền vào. Không sửa các tệp khác.
