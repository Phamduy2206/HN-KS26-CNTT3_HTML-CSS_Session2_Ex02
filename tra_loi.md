## 1. Dự đoán kết quả mở từng địa chỉ

| Địa chỉ | Ai mở được | Trình duyệt hiện gì | Vì sao |
| --- | --- | --- | --- |
| A | Chỉ máy có tệp ở đúng đường dẫn đó | Nếu tìm thấy tệp thì hiển thị nội dung trang HTML; nếu không tìm thấy tệp thì báo lỗi không tìm thấy tệp (`ERR_FILE_NOT_FOUND`) | Giao thức `file:///` chỉ truy cập trực tiếp tệp cục bộ (local) nằm trên ổ cứng của máy đang mở, không qua mạng internet hay máy chủ |
| B | Bất kỳ ai có kết nối internet và có đường dẫn này | Hiển thị giao diện trang web "Đăng ký phòng tự học" | Địa chỉ dùng giao thức `https://` trỏ tới tệp `index.html` đã được đưa lên máy chủ công khai trên mạng |
| C | Không ai mở được trang đăng ký | Trang báo lỗi không tìm thấy trang (mã lỗi HTTP `404 Not Found`) | Đường dẫn gõ sai tên tệp (`indx.html` thay vì `index.html`), nên máy chủ tìm đúng thư mục nhưng không thấy tệp tồn tại và trả về mã lỗi `404` |

---

## 2. Phân tích 3 phần của địa chỉ B (`https://kytucxa.example/phong-tu-hoc/index.html`)

Địa chỉ B được tách thành 3 phần chính, trình duyệt sử dụng từng phần như sau:

1. **Giao thức (Protocol/Scheme): `https://`**
   * **Trình duyệt dùng để làm gì:** Xác định phương thức và quy tắc truyền tải dữ liệu qua mạng (cụ thể là giao thức truyền tải siêu văn bản có mã hóa bảo mật SSL/TLS) để giao tiếp với máy chủ web.
2. **Tên miền / Máy chủ (Domain/Host): `kytucxa.example`**
   * **Trình duyệt dùng để làm gì:** Dùng hệ thống phân giải tên miền (DNS) để tìm ra địa chỉ IP của máy chủ đang lưu trữ trang web, sau đó gửi yêu cầu kết nối tới đúng máy chủ đó.
3. **Đường dẫn tài nguyên (Path): `/phong-tu-hoc/index.html`**
   * **Trình duyệt dùng để làm gì:** Gửi kèm trong yêu cầu HTTP để chỉ định chính xác vị trí thư mục (`phong-tu-hoc`) và tên tệp tin cụ thể (`index.html`) trên máy chủ mà trình duyệt cần tải về và hiển thị.

---

## 3. Tự kiểm tra thực tế với địa chỉ dạng `file:///`

* **Địa chỉ đã mở thử trên trình duyệt:** `file:///D:/khong-ton-tai/test.html`
* **Kết quả thực tế quan sát được:** Trình duyệt không hiển thị trang web, màn hình báo không thể truy cập tệp của bạn và chép lại chính xác mã lỗi hiển thị là:
  `ERR_FILE_NOT_FOUND` (kèm thông báo *Your file couldn't be accessed - It may have been moved, edited, or deleted*).

---

## 4. Chọn địa chỉ dán lên bảng tin

* **Địa chỉ chọn dán:** `https://kytucxa.example/phong-tu-hoc/index.html` (Địa chỉ B)
* **Giải thích:** Đây là địa chỉ hợp lệ trỏ tới tệp tin đã được đưa lên máy chủ công khai qua giao thức `https://`, giúp tất cả sinh viên trong ký túc xá đều có thể truy cập từ thiết bị cá nhân của mình thông qua internet.
