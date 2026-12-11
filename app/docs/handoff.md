# Bàn giao: đổi giờ lịch đặt phòng

## Mục tiêu

Đổi giờ một lịch đặt phòng mà vẫn giữ được lịch sử ban đầu trong bảng `bookings`.

## Đã xong

- Giao diện `Lịch của tôi` đã có thao tác đổi giờ và gửi `PATCH /api/bookings/:id/reschedule`.
- API đã kiểm tra giờ hợp lệ và khung giờ bị trùng trước khi cập nhật.
- Schema `bookings` đã có `cancelled_at`; danh sách và kiểm tra trùng giờ bỏ qua lịch đã hủy.
- Hiện tại API đổi giờ vẫn `UPDATE` giờ trên dòng cũ. Hành vi này làm mất lịch sử và cần được thay thế.

## Còn lại

- Sửa API đổi giờ để hủy mềm dòng cũ và tạo một dòng lịch mới thay vì cập nhật dòng cũ.
- Đảm bảo giao diện nhận lịch mới trả về từ API và vẫn hiển thị đúng.
- Kiểm tra đổi giờ thành công và trường hợp giờ mới bị trùng; với trường hợp trùng, lịch gốc phải còn nguyên và không được tạo dòng thay thế.

## Quyết định đã chốt

Chị Linh chốt: đổi giờ **không sửa dòng cũ**. Khi đổi giờ thành công, ghi thời điểm vào `cancelled_at` của lịch hiện tại rồi tạo lịch mới. Lịch mới giữ nguyên phòng, chủ lịch, nội dung, ngày và dùng giờ bắt đầu/kết thúc vừa chọn. Hai thao tác phải nguyên tử để lỗi không làm mất lịch đang hoạt động.

Nếu giờ mới bị trùng với một lịch đang hoạt động khác trong cùng phòng và ngày, trả lỗi xung đột; không hủy lịch gốc và không tạo lịch mới.

## Bước tiếp theo

1. Đọc bản bàn giao này.
2. Sửa endpoint `PATCH /api/bookings/:id/reschedule` và cập nhật phản hồi nếu cần để giao diện thay lịch cũ bằng lịch mới.
3. Chạy kiểm tra đổi giờ thành công, đổi sang giờ bị trùng, rồi xem toàn bộ dữ liệu.

## Cách kiểm

1. Chạy `npm run show:bookings` để ghi nhận số dòng và dữ liệu trước khi đổi giờ.
2. Đổi lịch `id=1` từ `09:00–10:00` sang một khung giờ trống cùng ngày/phòng.
3. Chạy `npm run show:bookings` lần nữa: dòng cũ vẫn còn với giờ ban đầu và `cancelled_at` có thời điểm; có thêm đúng một dòng mới với giờ mới.
4. Thử đổi một lịch sang giờ đang có lịch khác trong cùng phòng/ngày: nhận HTTP `409`; dòng cũ vẫn hoạt động và số dòng không tăng.
5. Chạy `npm run build` để kiểm tra giao diện.
