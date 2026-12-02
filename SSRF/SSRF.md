# B. SSRF

---

## 1. Basic SSRF Against the Local Server

* **Lab URL:** https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-localhost

Khi tham số phía máy chủ nhận URL để kiểm tra/tải tài nguyên và thực hiện yêu cầu trực tiếp từ máy chủ ứng dụng, dịch vụ chỉ mở cho loopback (`localhost`) có thể bị truy cập gián tiếp thông qua SSRF.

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

## 2. Basic SSRF Against Another Back-End System

* **Lab URL:** https://portswigger.net/web-security/ssrf/lab-basic-ssrf-against-backend-system

Khi máy chủ có thể gửi yêu cầu tới các địa chỉ trong mạng nội bộ (như dải `192.168.0.0/24`), có thể dò tìm dịch vụ/cổng nội bộ (ví dụ cổng `8080`) và endpoint quản trị nội bộ không lộ ra bên ngoài.

![image12](./images/image12.png)

![image13](./images/image13.png)

![image14](./images/image14.png)

![image15](./images/image15.png)

![image16](./images/image16.png)

![image17](./images/image17.png)

---

## 3. Blind SSRF with Out-of-Band Detection

* **Lab URL:** https://portswigger.net/web-security/ssrf/blind/lab-out-of-band-detection

Khi ứng dụng hoặc trình thu thập phân tích truy xuất URL từ header (như `Referer`) bất đồng bộ và không trả nội dung trực tiếp, có thể phát hiện SSRF qua tương tác ngoài băng tần (OAST/Collaborator).

![image18](./images/image18.png)

![image19](./images/image19.png)

---

## 4. SSRF with Blacklist-Based Input Filter

* **Lab URL:** https://portswigger.net/web-security/ssrf/lab-ssrf-with-blacklist-filter

Bộ lọc danh sách đen (chặn chuỗi/tên miền/địa chỉ quen thuộc) dễ gặp điểm yếu khi có nhiều biểu diễn địa chỉ/tên miền tương đương hoặc khác biệt về thứ tự giải mã/mã hóa ký tự giữa lớp kiểm tra và lớp thực hiện yêu cầu.

![image20](./images/image20.png)

![image21](./images/image21.png)

![image22](./images/image22.png)

![image23](./images/image23.png)

![image24](./images/image24.png)

![image25](./images/image25.png)

![image26](./images/image26.png)

![image27](./images/image27.png)

![image28](./images/image28.png)

---

## 5. SSRF with Filter Bypass via Open Redirection Vulnerability

* **Lab URL:** https://portswigger.net/web-security/ssrf/lab-ssrf-filter-bypass-via-open-redirection

Khi tham số chỉ chấp nhận đường dẫn tương đối trên cùng ứng dụng nhưng tồn tại chức năng chuyển hướng mở (open redirect) trỏ tới đích mong muốn, việc đi theo chuyển hướng phía máy chủ có thể đưa yêu cầu tới tài nguyên nội bộ.

![image29](./images/image29.png)

![image30](./images/image30.png)

![image31](./images/image31.png)

![image32](./images/image32.png)

![image33](./images/image33.png)

![image34](./images/image34.png)
