# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | 3cdbad8 | Hỏi trước (Manual) | src/filters.js | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm filterByStatus trong src/filters.js; 3 test phần A và 4 test cũ qua; thử ' Done ' ra ['T3'], không truyền status trả mảng mới 6 việc, done='false' và 1 được tính là chưa xong |
| 2 | B | a359779 | Hỏi trước (Manual) | src/report.js | tests 14, pass 9, fail 5 | Giữ | Diff chỉ thêm thân hàm countOverdueByAssignee trong src/report.js; 2 test phần B, 3 test phần A và 4 test cũ qua; thử 00:30 ngày 08/12 ra { Nam: 2, Linh: 1, 'Chưa giao': 1 }, now không hợp lệ ném đúng lỗi, dữ liệu bẩn (done='false', assignee thừa dấu cách/rỗng) xử lý đúng |
| 3 | C | 2b3619d | Hỏi trước (Manual) | src/tasks.js | tests 14, pass 12, fail 2 | Giữ | Diff chỉ thêm thân hàm renameTask trong src/tasks.js; 3 test phần C, phần A, B và test cũ đều qua (12/14); thử newTitle toàn dấu cách/null/số báo 'Tiêu đề phải là chuỗi khác rỗng', >60 ký tự báo 'Tiêu đề tối đa 60 ký tự', 60 ký tự hợp lệ, danh sách gốc giữ nguyên |
| - | D | cda018c | Không dùng agent | src/tabs.js | tests 14, pass 14, fail 0 | Giữ | Tự viết renderTabs trong src/tabs.js; 14/14 test qua; thử 'ACTIVE' ra 'Tất cả (6) · [Đang làm (5)] · Đã xong (1)', giá trị khác chọn Tất cả |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Trong src/filters.js, hoàn thiện hàm filterByStatus(tasks, status) trả về mảng mới giữ nguyên thứ tự và không làm đổi danh sách hay từng việc truyền vào. Một việc chỉ được tính là đã xong khi done === true; mọi giá trị khác (false, không có trường done, chuỗi 'false', số 1) đều là chưa xong. Chuẩn hóa status bằng cách bỏ khoảng trắng hai đầu và không phân biệt hoa thường ('all' lấy mọi việc, 'active' lấy việc chưa xong, 'done' lấy việc đã xong); mọi giá trị khác (kể cả không truyền, null, số) lấy mọi việc và không báo lỗi. Chỉ sửa src/filters.js.

### Lượt 2
Trong src/report.js, hoàn thiện hàm countOverdueByAssignee(tasks, now) trả về đối tượng đếm số việc quá hạn theo tên người phụ trách (chỉ gồm người có ít nhất 1 việc quá hạn, không ai thì trả {}). Việc quá hạn là việc chưa xong (done !== true) và có due (YYYY-MM-DD) nhỏ hơn ngày hiện tại của now theo giờ máy (không dùng UTC để đúng ở mọi múi giờ). Bỏ qua việc có due trống (null, chuỗi rỗng, không có due). Tên người phụ trách bỏ khoảng trắng hai đầu; nếu trống hoặc không có (null, chuỗi rỗng, không có assignee) thì ghi là 'Chưa giao'. Nếu now không phải Date hợp lệ thì ném Error('Thời điểm không hợp lệ'). Không sửa đổi tasks hay các phần tử bên trong. Chỉ sửa src/report.js.

### Lượt 3
Trong src/tasks.js, hoàn thiện hàm renameTask(list, id, newTitle) trả về mảng mới trong đó việc có mã id mang tiêu đề mới đã bỏ khoảng trắng hai đầu, các trường khác và các việc khác giữ nguyên, không làm đổi danh sách gốc. Kiểm tra lỗi theo đúng thông báo: nếu newTitle không phải chuỗi hoặc rỗng sau khi trim thì ném Error('Tiêu đề phải là chuỗi khác rỗng'); nếu dài hơn 60 ký tự sau khi trim thì ném Error('Tiêu đề tối đa 60 ký tự'); nếu không tìm thấy việc có mã id thì ném Error(`Không có việc ${id}`). Chỉ sửa src/tasks.js.
