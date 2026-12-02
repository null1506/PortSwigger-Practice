# HTTP Host Header Attacks

---

## 1. Basic Password Reset Poisoning

Khi ứng dụng tạo liên kết đặt lại mật khẩu dựa trên `Host` header mà không xác thực, có thể trỏ `Host` tới exploit server để nhận đường dẫn khôi phục kèm token khi nạn nhân mở liên kết:

1. Chuyển `Host` header của request đặt lại mật khẩu sang domain của exploit server.
2. Theo dõi **Access Log** trên exploit server để lấy tham số `temp-forgot-password-token` khi liên kết được truy cập.
3. Thay domain exploit server bằng domain gốc của ứng dụng mục tiêu cùng token thu được để đặt lại mật khẩu tài khoản nạn nhân (`carlos`).

![image1](./images/image1.png)

![image2](./images/image2.png)

![image3](./images/image3.png)

![image4](./images/image4.png)

![image5](./images/image5.png)

![image6](./images/image6.png)

![image7](./images/image7.png)

![image8](./images/image8.png)

![image9](./images/image9.png)

![image10](./images/image10.png)

![image11](./images/image11.png)

---

## 2. Host Header Authentication Bypass

* **Lab URL:** https://portswigger.net/web-security/host-header/exploiting/lab-host-header-authentication-bypass

Khi logic phân quyền/xác thực tin cậy sai `Host` header (khác với header định danh IP/nguồn như `X-Custom-IP-Authorization` nếu có), việc điều chỉnh `Host` có thể giúp truy cập khu vực quản trị bị hạn chế.

![image12](./images/image12.png)

![image13](./images/image13.png)

![image14](./images/image14.png)

![image15](./images/image15.png)

---

## 3. Routing-Based SSRF

* **Lab URL:** https://portswigger.net/web-security/host-header/exploiting/lab-host-header-routing-based-ssrf

Khi reverse proxy/middleware định tuyến request dựa trên `Host` header, thay đổi `Host` sang dải địa chỉ nội bộ (ví dụ `192.168.0.0/24`) cho phép truy cập dịch vụ/bảng quản trị nội bộ và thực hiện thao tác quản trị (như xóa người dùng `carlos`).

![image16](./images/image16.png)

![image17](./images/image17.png)

![image18](./images/image18.png)

![image19](./images/image19.png)

![image20](./images/image20.png)

![image21](./images/image21.png)

![image22](./images/image22.png)

![image23](./images/image23.png)

![image24](./images/image24.png)

---

## 4. SSRF via Flawed Request Parsing

* **Lab URL:** https://portswigger.net/web-security/host-header/exploiting/lab-host-header-ssrf-via-flawed-request-parsing

Khi lớp trung gian (**middleware** — phần mềm trung gian nằm giữa client và server, có thể xếp thành nhiều lớp xử lý request/response) kiểm tra/phân tích `Host` header khác với cách định tuyến absolute URL trên request line, dùng absolute URL có thể bỏ qua kiểm tra `Host` thông thường và dẫn tới SSRF nội bộ (`192.168.0.0/24`):

1. So sánh phản hồi khi gửi request thông thường và khi dùng **absolute URL** với `Host` header thay đổi.
2. Kiểm chứng kết nối ra ngoài bằng Collaborator/OAST nếu cần.
3. Dùng Intruder dò dải IP nội bộ (`192.168.0.1` - `192.168.0.254`) trên `Host` header để tìm giao diện quản trị và xóa `carlos`.

![image25](./images/image25.png)

![image26](./images/image26.png)

![image27](./images/image27.png)

![image28](./images/image28.png)

![image29](./images/image29.png)

![image30](./images/image30.png)

![image31](./images/image31.png)

![image32](./images/image32.png)

![image33](./images/image33.png)

![image34](./images/image34.png)

![image35](./images/image35.png)

![image36](./images/image36.png)

![image37](./images/image37.png)

![image38](./images/image38.png)

![image39](./images/image39.png)

![image40](./images/image40.png)

![image41](./images/image41.png)

![image42](./images/image42.png)

![image43](./images/image43.png)
