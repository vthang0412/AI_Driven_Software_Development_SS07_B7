# Spec: Hạn mức giờ đặt phòng theo tuần

## Vấn đề
Một số người đặt giữ phòng quá nhiều giờ trong tuần, làm người khác khó đặt phòng họp.

## Phạm vi
- Làm: kiểm tra tổng số giờ đặt phòng của mỗi người (`owner`) trong một tuần (tính từ Thứ Hai đến Thứ Sáu; Thứ Bảy và Chủ Nhật nghỉ) khi đặt lịch mới hoặc đổi giờ lịch hiện có; hạn mức tối đa **6 giờ/tuần**.
- Không làm: tự động hủy các lịch đã vượt hạn mức từ trước; đổi hạn mức theo từng người; màn hình thống kê tổng giờ đã dùng.

## Hành vi
- Khi người dùng đặt lịch mới (`POST /api/bookings`) hoặc đổi giờ (`PATCH /api/bookings/:id/reschedule`), hệ thống tính tổng số giờ các lịch **chưa hủy** (`cancelled_at IS NULL`) của người đó trong tuần chứa ngày đặt (Thứ Hai đến Thứ Sáu).
- Nếu tổng số giờ sau khi đặt/đổi **≤ 6 giờ**: cho phép thực hiện.
- Nếu tổng số giờ sau khi đặt/đổi **> 6 giờ**: từ chối, giữ nguyên dữ liệu cũ và báo lỗi rõ bằng tiếng Việt kèm số giờ hiện có và hạn mức (ví dụ: `"Bạn đã dùng 5/6 giờ trong tuần này, không thể đặt thêm 1.5 giờ."`).

## Trường hợp biên
- **Tuần làm việc**: tính từ Thứ Hai đến Thứ Sáu.
- **Lịch đã hủy**: lịch có `cancelled_at` khác `null` không tính vào tổng giờ trong tuần.
- **Đổi giờ làm dài thêm**: bỏ số giờ của lịch cũ, cộng số giờ của lịch mới. Nếu tổng mới `> 6` giờ thì báo lỗi và giữ nguyên lịch cũ.
- **Đặt/đổi đúng biên 6 giờ**: tổng giờ sau thao tác bằng đúng `6` giờ vẫn hợp lệ và được phép.
- **Người đã vượt hạn mức từ trước**: giữ nguyên các lịch đã đặt từ trước (không tự động hủy), nhưng chặn đặt thêm lịch mới hoặc đổi giờ dài thêm khi tổng giờ vẫn `≥ 6` giờ.

## Tiêu chí nghiệm thu

| STT | Cho trước | Khi | Thì | Kết quả thử |
| --- | --- | --- | --- | --- |
| 1 | Tuần 14/12 (Thứ Hai 14/12 – Thứ Sáu 18/12), Nam đang có 2 lịch chưa hủy: 14/12 (09:00–10:00, 1 giờ) và 15/12 (14:00–15:30, 1.5 giờ) → tổng **2.5 giờ** | Nam đặt thêm lịch ngày 16/12 (09:00–12:30, **3.5 giờ**) | Tổng giờ thành **6.0 giờ** (≤ 6 giờ), đặt phòng thành công, lịch mới xuất hiện trong "Lịch của tôi" | Chưa thử |
| 2 | Nam đang có **2.5 giờ** trong tuần 14/12 (như trên) | Nam đặt thêm lịch ngày 16/12 (09:00–13:00, **4 giờ**) | Tổng giờ sẽ là **6.5 giờ** (> 6 giờ), hệ thống từ chối, giữ nguyên lịch cũ, báo lỗi `"Bạn đã dùng 2.5/6 giờ trong tuần này, không thể đặt thêm 4 giờ."` | Chưa thử |
| 3 | Nam đang có **6 giờ** trong tuần 14/12, trong đó có 1 lịch 1 giờ vừa được **hủy** (còn 5 giờ chưa hủy) | Nam đặt thêm lịch 1 giờ trong tuần 14/12 | Tổng giờ tính là 5 + 1 = **6 giờ** (không tính lịch đã hủy), đặt phòng thành công | Chưa thử |
| 4 | Nam đang có **5.5 giờ** trong tuần 14/12 (gồm lịch A dài 1 giờ) | Nam đổi giờ lịch A thành 2 giờ | Tổng giờ mới là 5.5 - 1 + 2 = **6.5 giờ** (> 6 giờ), hệ thống từ chối và giữ nguyên lịch A là 1 giờ | Chưa thử |
| 5 | Nam đã có sẵn **7 giờ** trong tuần 14/12 từ trước khi áp dụng quy định | Nam mở "Lịch của tôi" và thử đặt thêm lịch 0.5 giờ trong tuần 14/12 | Các lịch 7 giờ cũ vẫn giữ nguyên, nhưng yêu cầu đặt thêm bị từ chối với thông báo vượt hạn mức | Chưa thử |
