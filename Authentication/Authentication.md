# E. Authentication

---

## 1. Username Enumeration via Different Responses

* **Lab URL:** https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses

Khác biệt thông báo lỗi giữa tên người dùng hợp lệ và không hợp lệ cho phép xác định tài khoản tồn tại trước khi thử mật khẩu.

* **Candidate Usernames:**
  ```text
  carlos
  root
  admin
  test
  guest
  info
  adm
  mysql
  user
  administrator
  oracle
  ftp
  pi
  puppet
  ansible
  ec2-user
  vagrant
  azureuser
  academico
  acceso
  access
  accounting
  accounts
  acid
  activestat
  ad
  adam
  adkit
  admin
  administracion
  administrador
  administrator
  administrators
  admins
  ads
  adserver
  adsl
  ae
  af
  affiliate
  affiliates
  afiliados
  ag
  agenda
  agent
  ai
  aix
  ajax
  ak
  akamai
  al
  alabama
  alaska
  albuquerque
  alerts
  alpha
  alterwind
  am
  amarillo
  americas
  an
  anaheim
  analyzer
  announce
  announcements
  antivirus
  ao
  ap
  apache
  apollo
  app
  app01
  app1
  apple
  application
  applications
  apps
  appserver
  aq
  ar
  archie
  arcsight
  argentina
  arizona
  arkansas
  arlington
  as
  as400
  asia
  asterix
  at
  athena
  atlanta
  atlas
  att
  au
  auction
  austin
  auth
  auto
  autodiscover
  ```

* **Candidate Passwords:**
  ```text
  123456
  password
  12345678
  qwerty
  123456789
  12345
  1234
  111111
  1234567
  dragon
  123123
  baseball
  abc123
  football
  monkey
  letmein
  shadow
  master
  666666
  qwertyuiop
  123321
  mustang
  1234567890
  michael
  654321
  superman
  1qaz2wsx
  7777777
  121212
  000000
  qazwsx
  123qwe
  killer
  trustno1
  jordan
  jennifer
  zxcvbnm
  asdfgh
  hunter
  buster
  soccer
  harley
  batman
  andrew
  tigger
  sunshine
  iloveyou
  2000
  charlie
  robert
  thomas
  hockey
  ranger
  daniel
  starwars
  klaster
  112233
  george
  computer
  michelle
  jessica
  pepper
  1111
  zxcvbn
  555555
  11111111
  131313
  freedom
  777777
  pass
  maggie
  159753
  aaaaaa
  ginger
  princess
  joshua
  cheese
  amanda
  summer
  love
  ashley
  nicole
  chelsea
  biteme
  matthew
  access
  yankees
  987654321
  dallas
  austin
  thunder
  taylor
  matrix
  mobilemail
  mom
  monitor
  monitoring
  montana
  moon
  moscow
  ```

Kết quả ghi nhận: user hợp lệ `ae`, mật khẩu `shadow`.

![image1](./images/image1.png)

![image2](./images/image2.png)

![image3](./images/image3.png)

![image4](./images/image4.png)

![image5](./images/image5.png)

![image6](./images/image6.png)

![image7](./images/image7.png)

---

## 2. 2FA Simple Bypass

* **Lab URL:** https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass

Tài khoản mẫu: `wiener:peter`, nạn nhân: `carlos:montoya`. Khi bước xác thực hai yếu tố không ràng buộc chặt chẽ với phiên/tài khoản đích (`/my-account?id=...`), truy cập trực tiếp endpoint tài khoản có thể bỏ qua bước 2FA (lỗi kiểm soát truy cập / IDOR).

![image8](./images/image8.png)

![image9](./images/image9.png)

![image10](./images/image10.png)

![image11](./images/image11.png)

---

## 3. Password Reset Broken Logic

* **Lab URL:** https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-broken-logic

Tài khoản mẫu: `wiener:peter`, nạn nhân: `carlos`. Khi quy trình đặt lại mật khẩu không kiểm tra tính hợp lệ hoặc gắn kết token với người dùng được đổi mật khẩu, tham số `username` và token có thể bị thao túng.

![image12](./images/image12.png)

![image13](./images/image13.png)

![image14](./images/image14.png)

![image15](./images/image15.png)

![image16](./images/image16.png)

![image17](./images/image17.png)

![image18](./images/image18.png)

![image19](./images/image19.png)

---

## 4. Password Reset Poisoning via Middleware

* **Lab URL:** https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-poisoning-via-middleware

Khi ứng dụng tạo liên kết đặt lại mật khẩu dựa trên header chuyển tiếp như `X-Forwarded-Host` mà không kiểm soát nguồn gốc, đường dẫn khôi phục có thể trỏ tới máy chủ ngoài và làm lộ token.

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

## 5. Username Enumeration via Subtly Different Responses

* **Lab URL:** https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses

Khác biệt nhỏ trong nội dung phản hồi hoặc mã trạng thái (ví dụ chuyển hướng `302` khi hợp lệ) giúp phân biệt tài khoản tồn tại (`ec2-user`).

![image29](./images/image29.png)

![image30](./images/image30.png)

![image31](./images/image31.png)

![image32](./images/image32.png)

---

## 6. Username Enumeration via Response Timing

* **Lab URL:** https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-response-timing

Thời gian xử lý khác nhau giữa tên người dùng hợp lệ và không hợp lệ tạo kênh suy luận qua độ trễ; việc đánh giá giới hạn tần suất dựa trên header có thể bị ảnh hưởng nếu tin cậy `X-Forwarded-For` không xác thực.

![image33](./images/image33.png)

![image34](./images/image34.png)

![image35](./images/image35.png)

![image36](./images/image36.png)

![image37](./images/image37.png)

![image38](./images/image38.png)

![image39](./images/image39.png)

![image40](./images/image40.png)

![image41](./images/image41.png)

---

## 7. Broken Brute-Force Protection, IP Block

* **Lab URL:** https://portswigger.net/web-security/authentication/password-based/lab-broken-bruteforce-protection-ip-block

Cơ chế khóa tạm thời theo số lần thử sai liên tiếp của một tài khoản có thể bị reset bộ đếm nếu xen kẽ đăng nhập hợp lệ trước ngưỡng khóa. Cần cấu hình giới hạn luồng đồng thời trong Intruder để quan sát chính xác trạng thái phản hồi.

![image42](./images/image42.png)

![image43](./images/image43.png)

![image44](./images/image44.png)

![image45](./images/image45.png)

![image46](./images/image46.png)

![image47](./images/image47.png)

---

## 8. Username Enumeration via Account Lock

* **Lab URL:** https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-account-lock

Khi tài khoản tồn tại bị khóa sau nhiều lần đăng nhập sai, thông báo hoặc độ dài phản hồi (`Content-Length`) thay đổi giúp nhận diện tên người dùng (`arlington`).

![image48](./images/image48.png)

![image49](./images/image49.png)

![image50](./images/image50.png)

![image51](./images/image51.png)

![image52](./images/image52.png)

![image53](./images/image53.png)

![image54](./images/image54.png)

![image55](./images/image55.png)

---

## 9. 2FA Broken Logic

* **Lab URL:** https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-broken-logic

Mã xác thực ngắn không có giới hạn thử lại hoặc ràng buộc chặt chẽ dễ bị tấn công vét cạn nếu thiếu cơ chế rate-limiting và hết hạn nghiêm ngặt.

![image56](./images/image56.png)

![image57](./images/image57.png)

![image58](./images/image58.png)

![image59](./images/image59.png)

![image60](./images/image60.png)

![image61](./images/image61.png)

---

## 10. Brute-Forcing a Stay-Logged-In Cookie

* **Lab URL:** https://portswigger.net/web-security/authentication/other-mechanisms/lab-brute-forcing-a-stay-logged-in-cookie

Cookie duy trì đăng nhập có cấu trúc dự đoán được (như `base64(user:md5(password))`) khiến giá trị cookie có thể bị suy đoán hoặc vét cạn nếu mật khẩu yếu và thiếu entropy.

![image62](./images/image62.png)

![image63](./images/image63.png)

![image64](./images/image64.png)

![image65](./images/image65.png)

![image66](./images/image66.png)

![image67](./images/image67.png)

---

## 11. Offline Password Cracking

* **Lab URL:** https://portswigger.net/web-security/authentication/other-mechanisms/lab-offline-password-cracking

Khi mã băm yếu (như MD5 không salt) hoặc giá trị suy đoán được lộ ra, kẻ tấn công có thể dò mật khẩu ngoại tuyến mà không chịu giới hạn tốc độ từ máy chủ ứng dụng.

![image68](./images/image68.png)

![image69](./images/image69.png)

![image70](./images/image70.png)

![image71](./images/image71.png)

![image72](./images/image72.png)

![image73](./images/image73.png)

---

## 12. Password Brute-Force via Password Change

* **Lab URL:** https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-brute-force-via-password-change

Khi biểu mẫu đổi mật khẩu phân biệt lỗi giữa mật khẩu hiện tại sai và mật khẩu mới không khớp mà không có cơ chế chống vét cạn hiệu quả, endpoint này có thể bị lợi dụng để kiểm tra mật khẩu.

![image74](./images/image74.png)

![image75](./images/image75.png)

![image76](./images/image76.png)

![image77](./images/image77.png)

![image78](./images/image78.png)

---

## 13. Broken Brute-Force Protection, Multiple Credentials per Request

* **Lab URL:** https://portswigger.net/web-security/authentication/password-based/lab-broken-brute-force-protection-multiple-credentials-per-request

Khi endpoint xác thực chấp nhận danh sách nhiều mật khẩu trong một yêu cầu nhưng giới hạn tần suất chỉ tính theo số request, chi phí kiểm thử trên mỗi mật khẩu giảm đáng kể.

![image79](./images/image79.png)

![image80](./images/image80.png)

![image81](./images/image81.png)

---

## 14. 2FA Bypass Using a Brute-Force Attack

* **Lab URL:** https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-bypass-using-a-brute-force-attack

Khi mã 2FA có không gian giá trị nhỏ và thiếu cơ chế khóa/giới hạn tần suất hợp lý, có thể kiểm thử dải mã để xác thực. Trong Burp Suite, khi gặp lỗi liên quan đến TLS/SSL khi tương tác với máy chủ đích, cần kiểm tra cấu hình chứng chỉ/TLS trong cài đặt mạng.

![image82](./images/image82.png)

![image83](./images/image83.png)

![image84](./images/image84.png)

![image85](./images/image85.png)

![image86](./images/image86.png)

![image87](./images/image87.png)

![image88](./images/image88.png)

![image89](./images/image89.png)

![image90](./images/image90.png)

![image91](./images/image91.png)

![image92](./images/image92.png)

---

## 15. Bảng Tóm Tắt Nhanh

| Nhóm lỗ hổng | Dấu hiệu / Điểm yếu cốt lõi | Biện pháp phòng vệ chính |
| :--- | :--- | :--- |
| Username enumeration | Khác biệt thông báo, mã trạng thái, độ dài hoặc thời gian phản hồi | Phản hồi thống nhất, độ trễ đồng đều, chống vét cạn |
| Broken brute-force / 2FA | Thiếu giới hạn tần suất, dễ reset bộ đếm, mã OTP ngắn hoặc gộp nhiều credential/request | Rate limiting theo tài khoản/IP, CAPTCHA/MFA mạnh, mã có thời hạn ngắn |
| Broken logic / Middleware / Cookie | Thiếu kiểm tra token/quyền, tin cậy header chuyển tiếp, cookie lưu phiên yếu | Xác thực token & quyền phía server, không tin cậy header host tùy ý, cookie an toàn & hash mạnh |
