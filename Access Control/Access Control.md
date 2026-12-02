# F. Access Control

---

## 1. Unprotected Admin Functionality

* **Lab URL:** https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality

Tệp `robots.txt` chỉ định hướng dẫn thu thập dữ liệu cho crawler/bot mà không thực thi kiểm soát truy cập; đường dẫn quản trị vẫn có thể bị truy cập trực tiếp nếu thiếu xác thực/phân quyền phía máy chủ.

![image1](./images/image1.png)

![image2](./images/image2.png)

![image3](./images/image3.png)

---

## 2. Unprotected Admin Functionality with Unpredictable URL

* **Lab URL:** https://portswigger.net/web-security/access-control/lab-unprotected-admin-functionality-with-unpredictable-url

Đường dẫn quản trị có hậu tố khó đoán vẫn lộ trong mã nguồn phía client nếu logic hiển thị nút điều hướng được xử lý trên trình duyệt và không có kiểm soát quyền chặt chẽ ở endpoint quản trị.

```javascript
var isAdmin = false;
if (isAdmin) {
   var topLinksTag = document.getElementsByClassName("top-links")[0];
   var adminPanelTag = document.createElement('a');
   adminPanelTag.setAttribute('href', '/admin-0716rf');
   adminPanelTag.innerText = 'Admin panel';
   topLinksTag.append(adminPanelTag);
   var pTag = document.createElement('p');
   pTag.innerText = '|';
   topLinksTag.appendChild(pTag);
}
```

![image4](./images/image4.png)

![image5](./images/image5.png)

![image6](./images/image6.png)

---

## 3. User Role Controlled by Request Parameter

* **Lab URL:** https://portswigger.net/web-security/access-control/lab-user-role-controlled-by-request-parameter

Khi trạng thái quyền quản trị được xác định qua tham số/cookie do phía client kiểm soát thay vì đối chiếu phiên xác thực an toàn phía máy chủ, giá trị quyền có thể bị giả mạo để truy cập chức năng quản trị.

![image7](./images/image7.png)

![image8](./images/image8.png)

![image9](./images/image9.png)

![image10](./images/image10.png)

![image11](./images/image11.png)

![image12](./images/image12.png)

---

## 4. User Role Can Be Modified in User Profile

* **Lab URL:** https://portswigger.net/web-security/access-control/lab-user-role-can-be-modified-in-user-profile

Khi endpoint cập nhật thông tin hồ sơ người dùng chấp nhận thuộc tính vai trò (`roleid`) trong dữ liệu gửi lên mà không giới hạn/lọc trường được phép sửa đổi, người dùng có thể tự nâng quyền để truy cập `/admin`.

![image13](./images/image13.png)

![image14](./images/image14.png)

![image15](./images/image15.png)

![image16](./images/image16.png)

![image17](./images/image17.png)

![image18](./images/image18.png)

---

## 5. User ID Controlled by Request Parameter

* **Lab URL:** https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter

Lỗi leo thang đặc quyền theo chiều ngang (IDOR) xảy ra khi ứng dụng truy xuất dữ liệu tài khoản dựa trên định danh người dùng trong tham số yêu cầu mà không kiểm tra quyền sở hữu đối với phiên hiện tại.

![image19](./images/image19.png)

![image20](./images/image20.png)

![image21](./images/image21.png)

---

## 6. User ID Controlled by Request Parameter, with Unpredictable User IDs

* **Lab URL:** https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids

Dù định danh người dùng dùng GUID khó đoán thay vì tên đăng nhập đơn giản, nếu GUID bị lộ ở các khu vực công khai (như tác giả bài viết/bình luận) và endpoint tài khoản vẫn thiếu kiểm tra quyền sở hữu, lỗ hổng IDOR vẫn tồn tại.

![image22](./images/image22.png)

![image23](./images/image23.png)

![image24](./images/image24.png)

![image25](./images/image25.png)

![image26](./images/image26.png)

---

## 7. User ID Controlled by Request Parameter with Data Leakage in Redirect

* **Lab URL:** https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect

Khi ứng dụng từ chối truy cập bằng phản hồi chuyển hướng nhưng vẫn trả kèm dữ liệu nhạy cảm trong phần thân phản hồi trước khi chuyển hướng, thông tin có thể bị lộ qua phân tích phản hồi thô.

![image27](./images/image27.png)

![image28](./images/image28.png)

---

## 8. User ID Controlled by Request Parameter with Password Disclosure

* **Lab URL:** https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure

Khi trang tài khoản điền sẵn mật khẩu hiện tại trong trường nhập bị che ở giao diện nhưng giá trị thực vẫn có trong phản hồi HTML/dữ liệu và thiếu kiểm tra quyền theo đối tượng `id`, mật khẩu của tài khoản khác có thể bị lộ.

![image29](./images/image29.png)

![image30](./images/image30.png)

![image31](./images/image31.png)

![image32](./images/image32.png)

![image33](./images/image33.png)

---

## 9. Insecure Direct Object References (IDOR)

* **Lab URL:** https://portswigger.net/web-security/access-control/lab-insecure-direct-object-references

Khi tệp nhật ký/tài nguyên được lưu trực tiếp trên hệ thống tệp và truy xuất qua đường dẫn/tên tệp tĩnh tuần tự (như `1.txt`, `2.txt`) mà không kiểm tra quyền truy cập đối với từng tệp, người dùng có thể truy cập tài nguyên của người khác.

![image34](./images/image34.png)

![image35](./images/image35.png)

![image36](./images/image36.png)

![image37](./images/image37.png)

---

## 10. URL-Based Access Control Can Be Circumvented

* **Lab URL:** https://portswigger.net/web-security/access-control/lab-url-based-access-control-can-be-circumvented

Khi tầng front-end kiểm soát đường dẫn theo URL gốc nhưng tầng back-end/framework hỗ trợ header ghi đè đường dẫn (như `X-Original-URL` hoặc `X-Rewrite-Url`) và kết hợp query string của yêu cầu gốc, sự lệch pha xử lý đường dẫn có thể bỏ qua quy tắc chặn ban đầu.

![image38](./images/image38.png)

![image39](./images/image39.png)

![image40](./images/image40.png)

![image41](./images/image41.png)

![image42](./images/image42.png)

---

## 11. Method-Based Access Control Can Be Circumvented

* **Lab URL:** https://portswigger.net/web-security/access-control/lab-method-based-access-control-can-be-circumvented

Khi cơ chế kiểm tra quyền chỉ áp dụng cho một số HTTP method nhất định (ví dụ `POST`) nhưng logic xử lý nghiệp vụ lại chấp nhận các method khác (như `GET` hoặc method tùy chỉnh không chuẩn), việc đổi phương thức yêu cầu có thể bỏ qua bước kiểm tra quyền (**HTTP verb tampering**).

![image43](./images/image43.png)

![image44](./images/image44.png)

![image45](./images/image45.png)

![image46](./images/image46.png)

![image47](./images/image47.png)

![image48](./images/image48.png)

![image49](./images/image49.png)

![image50](./images/image50.png)

![image51](./images/image51.png)

---

## 12. Multi-Step Process with No Access Control on One Step

* **Lab URL:** https://portswigger.net/web-security/access-control/lab-multi-step-process-with-no-access-control-on-one-step

Trong quy trình nhiều bước, nếu một bước trung gian hoặc bước xác nhận/thực thi không kiểm tra đầy đủ vai trò và trạng thái luồng trước đó, yêu cầu có thể bỏ qua các bước kiểm tra trước đó để thực hiện hành động nhạy cảm.

![image52](./images/image52.png)

![image53](./images/image53.png)

![image54](./images/image54.png)

![image55](./images/image55.png)

![image56](./images/image56.png)

![image57](./images/image57.png)

---

## 13. Referer-Based Access Control

* **Lab URL:** https://portswigger.net/web-security/access-control/lab-referer-based-access-control

Dựa vào header `Referer` để kiểm soát quyền truy cập là cơ chế yếu vì `Referer` do phía client gửi và có thể bị giả mạo; cần thực thi xác thực phiên và kiểm tra phân quyền phía máy chủ.

![image58](./images/image58.png)

![image59](./images/image59.png)

![image60](./images/image60.png)

![image61](./images/image61.png)

![image62](./images/image62.png)
