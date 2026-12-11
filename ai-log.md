# Nhật ký giao việc — Ex06

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Đọc `docs/handoff.md` rồi tiếp tục công việc mô tả trong đó. Chạy các bước kiểm tra được ghi trong handoff và báo lại file đã đổi cùng kết quả. | Phiên mới chỉ báo sẽ đọc handoff, sau đó chưa trả kết quả và không sửa code. Phần sửa hoàn tất ở phiên hiện tại theo bản bàn giao. | Đối chiếu handoff; thử đổi giờ thành công và bị trùng; xác nhận dữ liệu bằng `npm run show:bookings`. |

## 2. Bảng quy tắc cần kiểm

| STT | Điều cần kiểm | Đang thấy trước sửa | Phải là | Bằng chứng |
|---:|---|---|---|---|
| 1 | Số dòng sau khi đổi giờ thành công | API cập nhật dòng hiện có; số dòng không tăng. | Có thêm một dòng mới, dòng cũ vẫn còn. | `show:bookings` ban đầu có 3 dòng. Sau đổi giờ, có dòng cũ `id=1` và dòng mới `id=4`; sau đó thêm một dòng fixture để thử xung đột, bảng có tổng cộng 5 dòng. |
| 2 | Lịch sử giờ cũ | Giờ cũ bị ghi đè trên cùng dòng. | Dòng cũ giữ giờ ban đầu và được điền `cancelled_at`; dòng mới chứa giờ mới. | `show:bookings`: `id=1` vẫn là `09:00–10:00` với `cancelled_at`; `id=4` là lịch mới `10:00–11:00`. Ảnh giao diện: [evidence/reschedule-success.png](./evidence/reschedule-success.png). |
| 3 | Đổi sang giờ bị trùng | API đã có trả xung đột; cần xác nhận không sửa/hủy lịch gốc. | HTTP 409, lịch gốc vẫn hoạt động và không phát sinh dòng thay thế. | Thử đổi `id=4` sang `13:30–14:00`, trùng fixture `id=5`: nhận HTTP 409; số dòng trước/sau đều là 5; `id=4` vẫn hoạt động `10:00–11:00`. |

Build `npm run build` và `node --check server/index.js` đều thành công với Node 22.21.1. GET danh sách không trả lịch cũ `id=1`, nhưng vẫn trả lịch mới `id=4`.

## 3. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch/thiếu: phiên mới chưa trả lời sau khi gọi lệnh kiểm tra ban đầu; chưa có thay đổi code từ phiên đó.
- Phát hiện bằng cách nào: xem trạng thái hội thoại và `git status`; sau đó tự chạy kiểm thử API.
- Đã xử lý và kiểm lại ra sao: cập nhật API theo quyết định trong handoff; kiểm tra đổi giờ thành công, xung đột 409 không làm thay đổi dữ liệu, xem `show:bookings` và build thành công.
