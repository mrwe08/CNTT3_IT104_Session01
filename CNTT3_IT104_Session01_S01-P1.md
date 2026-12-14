# 1. Bảng phân tích ba địa chỉ
| Địa chỉ | Ai mở được | Trình duyệt hiện gì | Vì sao | 
| :---: | :---: | :---: | :---: |
| A | Chỉ máy có tệp ở đúng đường dẫn đó | Giao diện trang web Đăng ký phòng tự học | Vì Vy đang mở web trực tiếp trong file máy của Vy nên địa chỉ đang hiện là file:///
| B | Bất kỳ ai có kết nối Internet | Giao diện trang web Đăng ký phòng tự học | https:// gửi yêu cầu đúng tên miền máy chủ và đường dẫn tệp tồn tại thực tế.
| C | Bất kỳ ai có kết nối Internet | Báo lỗi | vì đặt sai tên indx.html thay vì index.html|
# 2. Tách địa chỉ thành 3 phần

  

<https://kytucxa.example/phong-tu-hoc/index.html>

  

- https:// -> giao thức truyền dữ liệu bảo mật qua mạng

- kytucxa.example -> tên miền dùng để tra ra địa chỉ IP của máy chủ.

- /phong-tu-hoc/index.html -> đường dẫn thư mục và tên tệp cần lấy trên máy chủ.

# 3. Thông báo lỗi

  

`ERR_FILE_NOT_FOUND_404`

  

# 4. Lựa chọn địa chỉ dán lên bảng tin

  

- Địa chỉ B: <https://kytucxa.example/phong-tu-hoc/index.html>

- Giải thích: Đây là địa chỉ duy nhất trỏ đúng tới tệp trang web đã được lưu trữ trên máy chủ công cộng với tên tệp chính xác, giúp mọi sinh viên trong ký túc xá đều có thể truy cập từ thiết bị cá nhân qua Internet,mọi người có thể truy cập từ thiết bị của mình qua mạng thay vì phụ thuộc vào tệp trên một máy riêng.


