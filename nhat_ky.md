# Nhật ký giao việc: màn hình việc theo trạng thái

Mỗi lượt gửi yêu cầu cho agent (phần A, B, C) ghi một dòng; cột Lượt đánh số 1, 2, 3... theo thứ tự gửi. Phần D tự làm: ghi một dòng, cột Lượt ghi `-`, cột Chế độ ghi `Không dùng agent`.

| Lượt | Phần | Commit trước khi giao | Chế độ | Tệp agent đổi | Kết quả npm test | Quyết định | Lý do và bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | A | 3cdbad8 | Hỏi trước (Manual) | src/filters.js | tests 14, pass 7, fail 7 | Giữ | Diff chỉ thêm thân hàm filterByStatus trong src/filters.js; 3 test phần A và 4 test cũ qua; thử ' Done ' ra ['T3'], không truyền status trả mảng mới 6 việc, done='false' và 1 được tính là chưa xong |

## Yêu cầu đã gửi

Chép nguyên văn từng yêu cầu đã gửi cho agent, mỗi lượt một mục `### Lượt n`.

### Lượt 1
Trong src/filters.js, hoàn thiện hàm filterByStatus(tasks, status) trả về mảng mới giữ nguyên thứ tự và không làm đổi danh sách hay từng việc truyền vào. Một việc chỉ được tính là đã xong khi done === true; mọi giá trị khác (false, không có trường done, chuỗi 'false', số 1) đều là chưa xong. Chuẩn hóa status bằng cách bỏ khoảng trắng hai đầu và không phân biệt hoa thường ('all' lấy mọi việc, 'active' lấy việc chưa xong, 'done' lấy việc đã xong); mọi giá trị khác (kể cả không truyền, null, số) lấy mọi việc và không báo lỗi. Chỉ sửa src/filters.js.
