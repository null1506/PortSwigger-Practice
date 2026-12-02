# C. OS Command Injection

---

## 1. OS Command Injection, Simple Case

* **Lab URL:** https://portswigger.net/web-security/os-command-injection/lab-simple

Khi tham số đầu vào được ghép trực tiếp vào câu lệnh hệ điều hành phía máy chủ mà không tách biệt dữ liệu và lệnh hoặc kiểm soát đầu vào, toán tử nối lệnh (`;`, `&&`, `||`, `|`) có thể thực thi thêm lệnh trên hệ thống.

![image1](./images/image1.png)

---

## 2. Blind OS Command Injection with Time Delays

* **Lab URL:** https://portswigger.net/web-security/os-command-injection/lab-blind-time-delays

Khi kết quả thực thi lệnh không hiển thị trực tiếp trong phản hồi, độ trễ thời gian (như lệnh tạm dừng hoặc kiểm tra mạng có thời gian chờ) giúp suy luận xem lệnh bổ sung có được thực thi hay không.

![image2](./images/image2.png)

![image3](./images/image3.png)

---

## 3. Blind OS Command Injection with Output Redirection

* **Lab URL:** https://portswigger.net/web-security/os-command-injection/lab-blind-output-redirection

Khi không có đầu ra trực tiếp trên giao diện nhưng có thể ghi kết quả ra tệp trong thư mục có thể truy cập qua web (hoặc kết hợp điều kiện thực thi/ngắt phần nối tiếp), có thể quan sát kết quả thông qua tệp đầu ra được tạo.

![image4](./images/image4.png)

![image5](./images/image5.png)

![image6](./images/image6.png)

![image7](./images/image7.png)

![image8](./images/image8.png)

---

## 4. Blind OS Command Injection with Out-of-Band Interaction

* **Lab URL:** https://portswigger.net/web-security/os-command-injection/lab-blind-out-of-band

Khi ứng dụng không phản hồi trực tiếp lẫn không ghi ra tệp hiển thị được, kích hoạt truy vấn ra tên miền ngoài (ví dụ DNS lookup tới Collaborator/OAST) giúp xác nhận thực thi lệnh ngoài băng tần.

---

## 5. Blind OS Command Injection with Out-of-Band Data Exfiltration

* **Lab URL:** https://portswigger.net/web-security/os-command-injection/lab-blind-out-of-band-data-exfiltration

Khi có kênh tương tác ngoài băng tần tới tên miền do người kiểm thử kiểm soát, kết quả của lệnh hệ thống có thể được đính kèm vào truy vấn gửi ra ngoài (ví dụ phần tên miền con/tham số) để thu nhận qua nhật ký tương tác.

![image9](./images/image9.png)

![image10](./images/image10.png)
