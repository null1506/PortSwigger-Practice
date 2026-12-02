
>Lab: Information disclosure in error messages
>URL: https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-error-messages

Khi điền một kí tự ko hợp lệ, nó báo 500 Internal Server Error kèm theo đó là lộ thông tin 
![image](https://hackmd.io/_uploads/Byav6LWPgx.png)
![image](https://hackmd.io/_uploads/Bk9YTUZPgg.png)

>Lab: Information disclosure on debug page
>URL: https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-on-debug-page

This lab contains a debug page that discloses sensitive information about the application. To solve the lab, obtain and submit the SECRET_KEY environment variable

![image](https://hackmd.io/_uploads/rkyrxvZPgx.png)
![image](https://hackmd.io/_uploads/B1a5ewWwgl.png)
![image](https://hackmd.io/_uploads/rySngPZwel.png)

>Lab: Source code disclosure via backup files
>URL: https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-via-backup-files

This lab leaks its source code via backup files in a hidden directory. To solve the lab, identify and submit the database password, which is hard-coded in the leaked source code. 
rò rỉ mã nguồn thông qua các tệp sao lưu trong một thư mục ẩn. Để giải quyết phòng thí nghiệm, hãy xác định và gửi mật khẩu cơ sở dữ liệu, được mã hóa cứng trong mã nguồn bị rò rỉ.

![image](https://hackmd.io/_uploads/B1ESMvWPgg.png)
![image](https://hackmd.io/_uploads/SkhPMDWDxe.png)
`/backup/ProductTemplate.java.bak`
![image](https://hackmd.io/_uploads/rkHymwWDlx.png)
![image](https://hackmd.io/_uploads/BJdgmPbPgg.png)

>Lab: Authentication bypass via information disclosure
>URL:https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-authentication-bypass

+) This lab's administration interface has an authentication bypass vulnerability, but it is impractical to exploit without knowledge of a custom HTTP header used by the front-end.
+) To solve the lab, obtain the header name then use it to bypass the lab's authentication. Access the admin interface and delete the user carlos.
+) You can log in to your own account using the following credentials: wiener:peter 

Phân tích:
+) Trang web có lỗ hổng bypass authentication ở giao diện admin.
+) Tuy nhiên, để bypass được, ta cần biết một custom HTTP header mà front-end sử dụng.
--> Mục tiêu: Tìm ra header đó và dùng nó để bypass authentication, sau đó xóa user carlos.

+) Khi truy cập vào `/admin`
![image](https://hackmd.io/_uploads/S12vv0WDge.png)
Server trả về thông báo rằng admin panel chỉ cho phép truy cập nếu:
Đăng nhập với quyền administrator, HOẶC
Request đến từ local IP (127.0.0.1).
+) Gửi request với method TRACE
![image](https://hackmd.io/_uploads/S1FluRZvxg.png)
Mục đích: `Method TRACE` thường được dùng để debug và trả về thông tin về request đã gửi.
Kết quả: Server trả về request gốc, và ta thấy header X-Custom-IP-Authorization được tự động thêm vào, chứa IP của ta
Ý nghĩa: Server dùng header này để kiểm tra xem request có đến từ localhost không.
Nếu header này chứa 127.0.0.1, server sẽ coi như request đến từ localhost và cho phép truy cập admin.
+) Cấu hình Burp Proxy Match and Replace
![image](https://hackmd.io/_uploads/rJxSFAbvxl.png)
Thêm rule mới:
`Match field: Để trống (áp dụng cho mọi request)`
`Type: Request header`
`Replace field: X-Custom-IP-Authorization: 127.0.0.1`
![image](https://hackmd.io/_uploads/BknKFAZvgl.png)
Quay trở lại Browser, load lại trang web thì ta thấy đã xuất hiện Admin Panel
![image](https://hackmd.io/_uploads/HkR9qR-Pgg.png)
Thực hiện xoá Carlos
Hoặc ta có thể tự thêm dòng  `X-Custom-IP-Authorization` vào phần header
![image](https://hackmd.io/_uploads/r1ZtiAZDxe.png)


>Lab: Information disclosure in version control history
>URL:https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-version-control-history

![image](https://hackmd.io/_uploads/r1QhSDbDxx.png)
![image](https://hackmd.io/_uploads/SkdXOP-Dxe.png)
`73cb460a3cf9147c9936036b4538ad4deecf6f51`là commit_id của commit "Remove admin password from config".
Trong lịch sử commit, có một lần xóa mật khẩu admin khỏi file cấu hình và thay bằng biến môi trường.
Tuy nhiên, mật khẩu cũ vẫn bị lộ trong lịch sử Git (cụ thể là trong diff của commit đó).

Xem chi tiết commit và diff file cấu hình
`git show <commit_id>`
or
`git diff <commit_id>^ <commit_id>`
![image](https://hackmd.io/_uploads/r1pr9DWDgl.png)
```
Author: Carlos Montoya <carlos@carlos-montoya.net>
Date:   Tue Jun 23 14:05:07 2020 +0000

    Remove admin password from config

diff --git a/admin.conf b/admin.conf
index a5f6727..21d23f1 100644
--- a/admin.conf
+++ b/admin.conf
@@ -1 +1 @@
-ADMIN_PASSWORD=momr5hdhckjc9phg44lx
+ADMIN_PASSWORD=env('ADMIN_PASSWORD')
```
commit đã thay thế mật khẩu quản trị viên được mã hóa cứng bằng biến môi trường ADMIN_PASSWORD. Tuy nhiên, mật khẩu được mã hóa cứng vẫn hiển thị rõ ràng trong diff.
![image](https://hackmd.io/_uploads/r1-mnP-wex.png)
Giải thích:
![image](https://hackmd.io/_uploads/SJl5hw-wxg.png)
