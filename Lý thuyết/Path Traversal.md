LINK: https://portswigger.net/web-security/file-path-traversal

# Path traversal

Trong phần này, chúng tôi sẽ giải thích:
* Path traversal là gì.
* Cách thực hiện các cuộc tấn công path traversal và vượt qua các trở ngại phổ biến.
* Cách ngăn chặn các lỗ hổng path traversal.

![image](https://hackmd.io/_uploads/HkjOeviPZl.png)
Firgure 1-1. Path traversal

> Labs
Nếu bạn đã quen với các khái niệm cơ bản về path traversal và muốn thực hành khai thác chúng trên các mục tiêu thực tế được cố tình cấu hình có lỗ hổng, bạn có thể truy cập các lab trong chủ đề này tại liên kết dưới đây.
[View all path traversal labs](https://portswigger.net/web-security/all-labs#path-traversal)

# What is path traversal?

Path traversal còn được gọi là directory traversal. Các lỗ hổng này cho phép kẻ tấn công đọc các tệp tùy ý trên máy chủ đang chạy ứng dụng. Điều này có thể bao gồm:
* Mã nguồn và dữ liệu của ứng dụng.
* Thông tin xác thực cho các hệ thống back-end.
* Các file hệ điều hành nhạy cảm.

Trong một số trường hợp, kẻ tấn công có thể ghi vào các file tùy ý trên máy chủ, cho phép chúng thay đổi dữ liệu hoặc hành vi của ứng dụng, và cuối cùng chiếm toàn quyền kiểm soát máy chủ.
{%preview https://youtu.be/NQwUDLMOrHo %}

# Đọc các file tùy ý thông qua path traversal

Hãy tưởng tượng một ứng dụng mua sắm hiển thị hình ảnh của các mặt hàng được bán. Ứng dụng có thể load một hình ảnh bằng đoạn HTML sau:
```
<img src="/loadImage?filename=218.png">
```
URL `loadImage` nhận tham số `filename` và trả về nội dung của file được chỉ định. Các file hình ảnh được lưu trên đĩa tại vị trí `/var/www/images/`. Để trả về một hình ảnh, ứng dụng nối tên file được yêu cầu vào thư mục cơ sở này và sử dụng một API filesystem để đọc nội dung file. Nói cách khác, ứng dụng đọc từ file path sau:
```
/var/www/images/218.png
```
Ứng dụng này không triển khai bất kỳ biện pháp phòng vệ nào chống lại các cuộc tấn công path traversal. Do đó, kẻ tấn công có thể yêu cầu URL sau để truy xuất file `/etc/passwd` từ filesystem của máy chủ:
```
https://insecure-website.com/loadImage?filename=../../../etc/passwd
```
Điều này khiến ứng dụng đọc từ file path sau:
```
/var/www/images/../../../etc/passwd
```
Chuỗi `../` là hợp lệ trong một file path và có nghĩa là lùi lên một cấp trong cấu trúc thư mục. Ba chuỗi `../` liên tiếp sẽ lùi từ `/var/www/images/` lên đến thư mục gốc (root directory) của filesystem, và vì vậy file thực sự được đọc là:
```
/etc/passwd
```
Trên các hệ điều hành dựa trên Unix, đây là một file tiêu chuẩn chứa thông tin chi tiết về các người dùng đã đăng ký trên máy chủ, nhưng kẻ tấn công có thể truy xuất các file tùy ý khác cũng bằng kỹ thuật này.

Trên Windows, cả `../` và `..\` đều là các chuỗi directory traversal hợp lệ. Sau đây là một ví dụ về cuộc tấn công tương đương nhằm vào máy chủ chạy Windows:
```
https://insecure-website.com/loadImage?filename=..\..\..\windows\win.ini
```

#### LAB APPRENTICE
[File path traversal, simple case](https://portswigger.net/web-security/file-path-traversal/lab-simple)

# Các trở ngại phổ biến khi khai thác lỗ hổng path traversal

Nhiều ứng dụng đặt dữ liệu đầu vào của người dùng vào các file paths có triển khai các biện pháp phòng vệ chống lại các cuộc tấn công path traversal. Tuy nhiên, các biện pháp này thường có thể bị bypass.

Nếu một ứng dụng loại bỏ hoặc chặn các chuỗi directory traversal khỏi filename do người dùng cung cấp, có thể bypass cơ chế phòng vệ bằng nhiều kỹ thuật khác nhau.

Bạn có thể sử dụng một đường dẫn tuyệt đối từ thư mục gốc (root directory) của filesystem, chẳng hạn như `filename=/etc/passwd`, để tham chiếu trực tiếp đến tệp mà không cần sử dụng bất kỳ chuỗi traversal nào.

#### LAB PRACTITIONER
[File path traversal, traversal sequences blocked with absolute path bypass](https://portswigger.net/web-security/file-path-traversal/lab-absolute-path-bypass)

Bạn có thể sử dụng các chuỗi traversal lồng nhau, chẳng hạn như `....//` hoặc `....\/`. Khi chuỗi bên trong bị loại bỏ, chúng sẽ trở lại thành các chuỗi traversal đơn giản.

#### LAB PRACTITIONER
[File path traversal, traversal sequences stripped non-recursively](https://portswigger.net/web-security/file-path-traversal/lab-sequences-stripped-non-recursively)

Trong một số ngữ cảnh, chẳng hạn như trong đường dẫn URL hoặc tham số `filename` của một request `multipart/form-data`, máy chủ web có thể loại bỏ các chuỗi directory traversal trước khi chuyển đầu vào của bạn cho ứng dụng. Đôi khi bạn có thể bypass cơ chế làm sạch này bằng cách **mã hóa URL**, hoặc thậm chí **mã hóa URL hai lần**, các ký tự `../`. Điều này tạo ra `%2e%2e%2f` và `%252e%252e%252f` tương ứng. Các kiểu mã hóa không tiêu chuẩn khác, chẳng hạn như `..%c0%af` hoặc `..%ef%bc%8f`, cũng có thể hoạt động.

Đối với người dùng Burp Suite Professional, Burp Intruder cung cấp danh sách payload được định nghĩa sẵn Fuzzing - path traversal. Danh sách này chứa một số chuỗi path traversal đã được mã hóa mà bạn có thể thử.

#### LAB PRACTITIONER
[File path traversal, traversal sequences stripped with superfluous URL-decode](https://portswigger.net/web-security/file-path-traversal/lab-superfluous-url-decode)

Một ứng dụng có thể yêu cầu filename do người dùng cung cấp phải bắt đầu bằng thư mục cơ sở dự kiến, chẳng hạn như `/var/www/images`. Trong trường hợp này, có thể inject thư mục cơ sở bắt buộc theo sau là các chuỗi traversal phù hợp. Ví dụ:
```
filename=/var/www/images/../../../etc/passwd.
```

#### LAB PRACTITIONER
[File path traversal, validation of start of path](https://portswigger.net/web-security/file-path-traversal/lab-validate-start-of-path)

Một ứng dụng có thể yêu cầu filename do người dùng cung cấp phải kết thúc bằng đuôi file dự kiến, chẳng hạn như `.png`. Trong trường hợp này, có thể sử dụng `null` byte để chấm dứt file path trước đuôi file bắt buộc. Ví dụ:
```
filename=../../../etc/passwd%00.png.
```

#### LAB PRACTITIONER
[File path traversal, validation of file extension with null byte bypass](https://portswigger.net/web-security/file-path-traversal/lab-validate-file-extension-null-byte-bypass)

# Cách ngăn chặn tấn công path traversal

Cách hiệu quả nhất để ngăn chặn lỗ hổng path traversal là tránh hoàn toàn việc truyền đầu vào do người dùng cung cấp vào các API filesystem. Nhiều chức năng của ứng dụng thực hiện điều này có thể được viết lại để cung cấp cùng hành vi theo cách an toàn hơn.
![image](https://hackmd.io/_uploads/BJF2LDsDbl.png)

Nếu bạn không thể tránh việc truyền đầu vào do người dùng cung cấp vào các API filesystem, chúng tôi khuyến nghị sử dụng hai lớp phòng vệ để ngăn chặn tấn công:
* Kiểm tra tính hợp lệ đầu vào của người dùng trước khi xử lý. Lý tưởng nhất, hãy so sánh đầu vào với một danh sách trắng (whitelist) các giá trị được phép. Nếu điều đó không khả thi, hãy xác minh rằng đầu vào chỉ chứa nội dung được phép, chẳng hạn chỉ bao gồm các ký tự chữ và số.
![image](https://hackmd.io/_uploads/Sk8CUvjwWe.png)
* Sau khi kiểm tra tính hợp lệ đầu vào, nối đầu vào vào thư mục cơ sở và sử dụng API filesystem của nền tảng để chuẩn hóa (canonicalize) đường dẫn. Xác minh rằng đường dẫn đã được chuẩn hóa bắt đầu bằng thư mục cơ sở dự kiến.
![image](https://hackmd.io/_uploads/Sk_1vPswWl.png)

Dưới đây là một ví dụ về đoạn mã Java đơn giản để kiểm tra tính hợp lệ đường dẫn chuẩn hóa của một file dựa trên đầu vào người dùng:
```
// 1. Nối thư mục gốc với đầu vào của người dùng
File file = new File(BASE_DIRECTORY, userInput); 

// 2. file.getCanonicalPath() sẽ "giải mã" mọi dấu ../ để ra đường dẫn thực sự
// 3. Sau đó kiểm tra xem đường dẫn "thật" đó có còn nằm trong thư mục gốc không
if (file.getCanonicalPath().startsWith(BASE_DIRECTORY)) {
    // Nếu vẫn bắt đầu bằng BASE_DIRECTORY thì mới xử lý
}
```
![image](https://hackmd.io/_uploads/HyIfDPsv-g.png)
ê nha cái cách chuẩn hóa này thấy trong cve 2019-2296 của anh tô đỉnh nguyên phân tích cái class filepath rồi đó
> Read more
[Find directory traversal vulnerabilities using Burp Suite's web vulnerability scanner](https://portswigger.net/burp/vulnerability-scanner)
