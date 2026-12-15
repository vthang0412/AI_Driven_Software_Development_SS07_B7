# AI Log - Bài 7 (Ex07): Hỏi đáp và spec cho hạn mức giờ đặt phòng

## 1. Bảng hỏi đáp chốt quy tắc nghiệp vụ

| Câu hỏi của agent | Khuyên | Bạn chọn | Lý do |
| --- | --- | --- | --- |
| 1. Hạn mức tối đa mỗi người được đặt trong một tuần là bao nhiêu giờ? | 6 giờ/tuần | 6 giờ | Đủ cho các cuộc họp trong tuần mà tránh giữ phòng quá nhiều |
| 2. Một tuần được tính từ thứ mấy đến thứ mấy? | Thứ Hai đến Chủ Nhật | Thứ Hai đến Thứ Sáu (Thứ Bảy, Chủ Nhật nghỉ) | Phù hợp lịch làm việc thực tế |
| 3. Lịch đã hủy có tính vào tổng số giờ trong tuần không? | Không tính | Không | Đúng với quy ước lịch đã hủy không giữ chỗ |
| 4. Khi đổi giờ làm lịch dài thêm thì kiểm tra hạn mức thế nào? | Tính tổng giờ mới (bỏ giờ cũ, cộng giờ mới); vượt 6 giờ thì báo lỗi và giữ nguyên lịch cũ | Tính tổng giờ mới; vượt 6 giờ thì báo lỗi và giữ nguyên lịch cũ | Đảm bảo tổng giờ thực tế không vượt hạn mức |
| 5. Người đã vượt hạn mức từ trước thì xử lý thế nào? | Giữ nguyên lịch cũ, chặn đặt thêm/đổi dài thêm | Giữ nguyên | Không làm gián đoạn các lịch đã đặt trước đó |
| 6. Tổng giờ bằng đúng 6 giờ có cho phép không, và thông báo lỗi hiện gì? | Cho phép khi `≤ 6` giờ; báo lỗi tiếng Việt kèm số giờ hiện có và hạn mức | Cho phép khi `≤ 6` giờ; báo lỗi rõ số giờ hiện có và hạn mức | Rõ ràng cho người dùng khi bị từ chối |

## 2. Kết quả
- Đã viết `ex07/docs/specs/weekly-quota.md` đủ 5 phần, đối chiếu khớp với 6 câu đã chốt, và tính tay 2 tiêu chí mẫu cho Nam trong tuần 14/12.
- Không viết code trong bài này theo đúng yêu cầu.
