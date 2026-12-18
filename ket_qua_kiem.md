# Phiếu ghi kết quả kiểm

Họ tên: ...
Lớp: ...
Ngày kiểm: ...
Trình duyệt và phiên bản: ...

Ghi điều bạn đọc được trên máy của mình, không chép từ tài liệu hướng dẫn.

| Việc kiểm | Kết quả của tôi |
|---|---|
| `python kiem_tra.py`: số mục đạt trên tổng số mục | Chưa chạy script, cần lấy kết quả thực tế |
| Trình kiểm W3C: số lỗi, số cảnh báo | Chưa kiểm tra W3C |
| Gửi thử 1, để trống mọi ô: con trỏ dừng ở ô nào | 	Ô Họ tên |
| Gửi thử 2, mật khẩu gõ 7 ký tự: con trỏ dừng ở ô nào | Ô Mật khẩu |
| Gửi thử 3, điền đủ và đúng: thanh địa chỉ hiện gì sau khi bấm | Gửi POST đến /dat-mua; kết quả phụ thuộc máy chủ |
| Gửi thử 4, đổi tạm `method` thành `get` rồi gửi như lần 3: thanh địa chỉ hiện gì, mật khẩu có nằm trên đó không | URL có các tham số dữ liệu biểu mẫu, bao gồm mat_khau; mật khẩu bị hiển thị trên URL |
| Ngăn Accessibility: số vùng và tên vai trò từng vùng | 	Dự kiến 5 vùng: banner, navigation, main, complementary, contentinfo |
| Ngăn Accessibility: tên của ô mật khẩu | Mật khẩu |
| Chế độ thiết bị 390 px và bề rộng 1280 px: có phải cuộn ngang không | Cần kiểm tra trực tiếp trên trình duyệt |

Một điều tôi phải sửa sau khi kiểm (nếu có):
- Giữ method="post" để không đưa mật khẩu lên thanh địa chỉ.
- Cần kiểm tra giao diện ở màn hình 390px để phát hiện tràn ngang.
- Bổ sung required cho trường Tỉnh thành nếu đề yêu cầu bắt buộc chọn tỉnh thành.
