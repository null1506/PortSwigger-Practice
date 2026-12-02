# D. Path Traversal

---

## 1. File Path Traversal, Simple Case

* **Lab URL:** https://portswigger.net/web-security/file-path-traversal/lab-simple

Tham số tệp được ghép trực tiếp vào đường dẫn đọc tài nguyên phía máy chủ mà không chuẩn hóa/giới hạn thư mục gốc, cho phép trỏ ra ngoài thư mục dự kiến.

![image1](./images/image1.png)

---

## 2. File Path Traversal, Traversal Sequences Blocked with Absolute Path Bypass

* **Lab URL:** https://portswigger.net/web-security/file-path-traversal/lab-absolute-path-bypass

Khi chuỗi leo thư mục tương đối bị chặn nhưng đường dẫn tuyệt đối hoặc cách phân giải đường dẫn trên máy chủ không bị kiểm soát chặt, tài nguyên ngoài thư mục gốc có thể bị truy cập.

![image2](./images/image2.png)

---

## 3. File Path Traversal, Traversal Sequences Stripped Non-Recursively

* **Lab URL:** https://portswigger.net/web-security/file-path-traversal/lab-sequences-stripped-non-recursively

Bộ lọc loại bỏ chuỗi điều hướng chỉ chạy một lượt (không đệ quy) có thể để sót chuỗi điều hướng mới hình thành sau khi xóa ký tự khớp mẫu.

![image3](./images/image3.png)

---

## 4. File Path Traversal, Traversal Sequences Stripped with Superfluous URL-Decode

* **Lab URL:** https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode

Khi kiểm tra/lọc diễn ra trước bước giải mã URL bổ sung hoặc giải mã nhiều lần, ký tự được mã hóa có thể vượt qua lớp lọc ban đầu rồi mới được giải mã thành đường dẫn thực tế.

![image4](./images/image4.png)

![image5](./images/image5.png)

![image6](./images/image6.png)

![image7](./images/image7.png)

---

## 5. File Path Traversal, Validation of Start of Path

* **Lab URL:** https://portswigger.net/web-security/file-path-traversal/lab-validate-start-of-path

Kiểm tra tiền tố đường dẫn (ví dụ bắt đầu bằng thư mục cơ sở như `/var/www/images/`) mà không chuẩn hóa đường dẫn sau khi ghép chuỗi vẫn cho phép điều hướng ra ngoài thư mục đích.

![image8](./images/image8.png)

---

## 6. File Path Traversal, Validation of File Extension with Null Byte Bypass

* **Lab URL:** https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass

**Null byte injection** xảy ra khi kiểm tra phần mở rộng khớp đuôi tệp mong đợi (ví dụ `.jpg`), nhưng tầng xử lý chuỗi/hệ thống dừng ở ký tự null (`%00` mã hóa URL cho byte `0x00`), làm phần tên/đường dẫn đứng trước được sử dụng thực tế.

![image9](./images/image9.png)

![image10](./images/image10.png)
