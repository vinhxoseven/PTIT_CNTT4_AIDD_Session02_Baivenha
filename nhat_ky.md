# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | `ef7205d` | Hỏi trước (Manual) | `src/filters.js` | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm `filterByStatus` ở `src/filters.js`; 3 test phần A và 4 test cũ đều qua; thử thêm bằng `node -e`: `' Done '` ra `['T3']`, bỏ qua `status`/truyền `null`/`123` đều trả mảng mới 6 việc (`newArray: true`), dữ liệu xấu (`done: 'false'`, `done: 1`, thiếu `done`) được coi là chưa xong. |
| 2 | B | `f632038` | Hỏi trước (Manual) | `src/report.js` | tests 14, pass 9, fail 5 | Giữ | Diff chỉ thêm thân hàm `countOverdueByAssignee` ở `src/report.js`, dùng `getFullYear/getMonth/getDate` theo giờ máy; 2 test phần B qua; thử thêm bằng `node -e`: lúc `00:30` ngày 08/12 ra `{ Nam: 2, Linh: 1, 'Chưa giao': 1 }`, ngày 01/12 ra `{}`, dữ liệu xấu (`done: 'false'`, `assignee: '  An  '`, `assignee: '   '`, `due: ''`) ra `{ An: 1, 'Chưa giao': 1 }`, truyền `now` không hợp lệ ném đúng `Thời điểm không hợp lệ`. |
| 3 | C | `4e99062` | Hỏi trước (Manual) | `src/tasks.js` | tests 14, pass 12, fail 2 | Giữ | Diff chỉ thêm thân hàm `renameTask` ở `src/tasks.js`; 3 test phần C qua; thử thêm bằng `node -e`: `'  Họp mới  '` cắt khoảng trắng thành `'Họp mới'` và danh sách gốc giữ nguyên `'Họp nhóm'`, chuỗi 60 ký tự kèm khoảng trắng hai đầu hợp lệ, chuỗi toàn khoảng trắng/`null`/`123` ném `Tiêu đề phải là chuỗi khác rỗng`, 61 ký tự ném `Tiêu đề tối đa 60 ký tự`, mã `T9` ném `Không có việc T9`. |
| - | D | `8059a3d` | Không dùng agent | `src/tabs.js` | tests 14, pass 14, fail 0 | Giữ | Tự viết hàm `renderTabs` trong `src/tabs.js`, chuẩn hóa `current` và đếm `done === true`; 14/14 test qua; thử thêm bằng `node -e`: `'ACTIVE'` ra `Tất cả (6) · [Đang làm (5)] · Đã xong (1)`, `' Done '` chọn thẻ Đã xong, giá trị lạ (`999`) chọn `Tất cả`, dữ liệu xấu (`done: 'false'`, `done: 1`, thiếu `done`) tính đúng vào `Đang làm`. |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Chỉ sửa tệp `src/filters.js`, hoàn thiện hàm `filterByStatus(tasks, status)` theo quy ước: việc đã xong khi và chỉ khi `done === true` (mọi giá trị khác như `false`, chuỗi `'false'`, số `1`, thiếu trường `done` là chưa xong); `status` bỏ khoảng trắng hai đầu và không phân biệt hoa thường (`'all'`, `'active'`, `'done'`), các giá trị khác kể cả không truyền/`null`/số thì lấy mọi việc và không báo lỗi; luôn trả mảng mới, giữ thứ tự và không làm đổi danh sách hay việc truyền vào. Không sửa các tệp khác.

### Lượt 2
Chỉ sửa tệp `src/report.js`, hoàn thiện hàm `countOverdueByAssignee(tasks, now)` đếm số việc quá hạn theo từng người phụ trách tại thời điểm `now`: chỉ tính việc chưa xong (`done !== true`) có hạn `due` (`YYYY-MM-DD`) trước ngày của `now` theo giờ máy (đúng ngày hôm nay chưa quá hạn, hạn trống/`null`/thiếu `due` không tính); tên người bỏ khoảng trắng hai đầu, trống/`null`/thiếu thì ghi `'Chưa giao'`; chỉ giữ người có ít nhất 1 việc quá hạn (không ai thì trả `{}`); dùng đúng `now` truyền vào cho kết quả đúng ở mọi múi giờ; nếu `now` không phải `Date` hợp lệ thì ném `Error('Thời điểm không hợp lệ')`; không sửa danh sách hay việc truyền vào. Không sửa các tệp khác.

### Lượt 3
Chỉ sửa tệp `src/tasks.js`, hoàn thiện hàm `renameTask(list, id, newTitle)`: trả mảng mới trong đó việc có mã `id` mang tiêu đề mới đã bỏ khoảng trắng hai đầu, các trường khác và việc khác giữ nguyên, không đổi danh sách gốc; kiểm tra và ném `Error` với đúng thông báo: `newTitle` không phải chuỗi hoặc rỗng sau khi bỏ khoảng trắng hai đầu thì ném `'Tiêu đề phải là chuỗi khác rỗng'`; dài hơn 60 ký tự sau khi bỏ khoảng trắng hai đầu thì ném `'Tiêu đề tối đa 60 ký tự'`; không tìm thấy việc mã `id` thì ném `'Không có việc ' + id`. Không sửa các tệp khác.
