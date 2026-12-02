LINK: https://portswigger.net/web-security/sql-injection/union-attacks

# Tấn công SQL injection bằng UNION

Khi một ứng dụng tồn tại lỗ hổng SQL injection và kết quả của truy vấn được trả về trong phản hồi của ứng dụng, bạn có thể sử dụng từ khóa `UNION` để truy xuất dữ liệu từ các bảng khác trong cơ sở dữ liệu. Kỹ thuật này thường được gọi là **tấn công SQL injection bằng UNION**.

Từ khóa `UNION` cho phép bạn thực thi một hoặc nhiều truy vấn `SELECT` bổ sung và nối kết quả của chúng vào truy vấn ban đầu. Ví dụ:
```
SELECT a, b FROM table1 UNION SELECT c, d FROM table2
```
Truy vấn SQL này trả về một tập kết quả duy nhất với hai cột, chứa các giá trị từ cột `a` và `b` trong bảng `table1`, và các cột `c` và `d` trong bảng `table2`.

Để một truy vấn `UNION` hoạt động, hai yêu cầu quan trọng sau phải được đáp ứng:
* Các truy vấn riêng lẻ phải trả về cùng một số lượng cột.
* Kiểu dữ liệu trong mỗi cột phải tương thích giữa các truy vấn riêng lẻ.

Để thực hiện một cuộc tấn công SQL injection bằng `UNION`, hãy đảm bảo rằng payload tấn công của bạn đáp ứng được hai yêu cầu này. Thông thường, điều này bao gồm việc xác định:
* 1. Có bao nhiêu cột đang được trả về từ truy vấn ban đầu.
* 2. Những cột nào được trả về từ truy vấn ban đầu có kiểu dữ liệu phù hợp để chứa kết quả từ truy vấn được chèn vào sau đó.

# 1. Xác định số lượng cột cần thiết

Khi bạn thực hiện một cuộc tấn công SQL injection bằng UNION, có hai phương pháp hiệu quả để xác định số lượng cột đang được trả về từ truy vấn ban đầu.

### Phương pháp 1: Sử dụng ORDER BY

Một phương pháp là chèn một loạt các mệnh đề `ORDER BY` và tăng dần chỉ số cột được chỉ định cho đến khi xảy ra lỗi. Ví dụ, nếu điểm inject nằm trong một chuỗi được đặt trong dấu nháy đơn bên trong mệnh đề `WHERE` của truy vấn ban đầu, bạn sẽ gửi:
```
' ORDER BY 1--
' ORDER BY 2--
' ORDER BY 3--
etc.
```
Chuỗi payload này sửa đổi truy vấn ban đầu để sắp xếp kết quả theo các cột khác nhau trong tập kết quả. Cột trong mệnh đề `ORDER BY` có thể được chỉ định bằng chỉ số của nó, do đó bạn không cần biết tên của bất kỳ cột nào. Khi chỉ số cột được chỉ định vượt quá số lượng cột thực tế trong tập kết quả, cơ sở dữ liệu sẽ trả về một lỗi, chẳng hạn như:
```
The ORDER BY position number 3 is out of range of the number of items in the select list.
```
Ứng dụng có thể thực sự trả về lỗi cơ sở dữ liệu trong HTTP response của nó, nhưng cũng có thể chỉ trả về một thông báo lỗi chung. Trong những trường hợp khác, nó có thể đơn giản là không trả về kết quả nào cả. Dù bằng cách nào, miễn là bạn có thể phát hiện được một sự khác biệt nào đó trong phản hồi, bạn có thể suy ra được có bao nhiêu cột đang được truy vấn trả về.

### Phương pháp 2: Sử dụng UNION SELECT với NULL

Phương pháp thứ hai là gửi một loạt các payload `UNION SELECT` với số lượng giá trị `NULL` khác nhau:
```
' UNION SELECT NULL--
' UNION SELECT NULL,NULL--
' UNION SELECT NULL,NULL,NULL--
etc.
```
Nếu số lượng `NULL` không khớp với số lượng cột, cơ sở dữ liệu sẽ trả về một lỗi, chẳng hạn như:
```
All queries combined using a UNION, INTERSECT or EXCEPT operator must have an equal number of expressions in their target lists.
```
Chúng ta sử dụng `NULL` làm giá trị trả về từ truy vấn `SELECT` được chèn vào vì kiểu dữ liệu trong mỗi cột phải tương thích giữa truy vấn ban đầu và truy vấn được chèn. `NULL` có thể chuyển đổi sang mọi kiểu dữ liệu phổ biến, do đó nó tối đa hóa khả năng payload thành công khi số lượng cột là chính xác.

Cũng giống như kỹ thuật `ORDER BY`, ứng dụng có thể trả về lỗi cơ sở dữ liệu trong HTTP response, nhưng cũng có thể trả về lỗi chung hoặc đơn giản là không trả về kết quả nào. Khi số lượng `NULL` khớp với số lượng cột, cơ sở dữ liệu sẽ trả về một dòng bổ sung trong tập kết quả, chứa các giá trị `NULL` ở mỗi cột. Tác động của điều này lên HTTP response phụ thuộc vào mã nguồn của ứng dụng. Nếu bạn may mắn, bạn sẽ thấy một số nội dung bổ sung trong phản hồi, chẳng hạn như một dòng mới trong bảng HTML. Nếu không, các giá trị `NULL` có thể kích hoạt một lỗi khác, ví dụ như `NullPointerException`. Trong trường hợp xấu nhất, phản hồi có thể trông giống hệt phản hồi do số lượng `NULL` không chính xác gây ra. Điều này sẽ khiến phương pháp này không hiệu quả.

#### LAB PRACTITIONER
[SQL injection UNION attack, determining the number of columns returned by the query ->](https://portswigger.net/web-security/sql-injection/union-attacks/lab-determine-number-of-columns)

# 2. Cú pháp của cơ sở dữ liệu cụ thể

Trên Oracle, mọi truy vấn `SELECT` đều phải sử dụng từ khóa `FROM` và chỉ định một bảng hợp lệ. Oracle có một bảng dựng sẵn (built-in) gọi là `dual` có thể được sử dụng cho mục đích này. Vì vậy, các truy vấn được chèn vào trên Oracle cần có dạng:
```
' UNION SELECT NULL FROM DUAL--
```
Các payload được mô tả sử dụng chuỗi comment hai dấu gạch ngang `--` để comment phần còn lại của truy vấn ban đầu sau điểm chèn. Trên MySQL, chuỗi hai dấu gạch ngang này phải được theo sau bởi một dấu cách. Ngoài ra, ký tự `#` cũng có thể được sử dụng để xác định comment.

Để biết thêm chi tiết về cú pháp phụ thuộc vào từng cơ sở dữ liệu, hãy xem SQL injection cheat sheet.

# 3. Tìm các cột có kiểu dữ liệu hữu ích

Một cuộc tấn công SQL injection bằng `UNION` cho phép bạn truy xuất kết quả từ truy vấn được inject vào. Dữ liệu “thú vị” mà bạn muốn lấy thường ở dạng chuỗi (string). Điều này có nghĩa là bạn cần tìm một hoặc nhiều cột trong kết quả truy vấn ban đầu có kiểu dữ liệu là chuỗi, hoặc tương thích với dữ liệu chuỗi.

Sau khi xác định được số lượng cột cần thiết, bạn có thể kiểm tra từng cột để xem nó có thể chứa dữ liệu chuỗi hay không. Bạn có thể gửi một loạt các payload UNION SELECT đặt một giá trị chuỗi vào từng cột theo thứ tự. Ví dụ, nếu truy vấn trả về bốn cột, bạn sẽ gửi:
```
' UNION SELECT 'a',NULL,NULL,NULL--
' UNION SELECT NULL,'a',NULL,NULL--
' UNION SELECT NULL,NULL,'a',NULL--
' UNION SELECT NULL,NULL,NULL,'a'--
```
Nếu kiểu dữ liệu của cột không tương thích với dữ liệu chuỗi trả về, truy vấn được chèn vào sẽ gây ra lỗi cơ sở dữ liệu, chẳng hạn như:
```
Conversion failed when converting the varchar value 'a' to data type int.
```
Nếu không xảy ra lỗi, và phản hồi của ứng dụng chứa một số nội dung bổ sung bao gồm giá trị chuỗi được inject vào, thì cột tương ứng đó phù hợp để truy xuất dữ liệu dạng chuỗi.

#### LAB PRACTITIONER
[SQL injection UNION attack, finding a column containing text](https://portswigger.net/web-security/sql-injection/union-attacks/lab-find-column-containing-text)

# 4. Sử dụng SQL injection UNION attack để truy xuất dữ liệu quan trọng

Khi bạn đã xác định được số lượng cột được trả về bởi truy vấn ban đầu và tìm ra những cột có thể chứa dữ liệu kiểu chuỗi, bạn đã sẵn sàng để truy xuất dữ liệu quan trọng.

Giả sử rằng:
* Truy vấn ban đầu trả về hai cột, và cả hai đều có thể chứa dữ liệu chuỗi.
* Điểm inject là một chuỗi được đặt trong dấu nháy đơn bên trong mệnh đề `WHERE`.
* Cơ sở dữ liệu chứa một bảng có tên là `users` với các cột `username` và `password`.

Trong ví dụ này, bạn có thể truy xuất nội dung của bảng `users` bằng cách gửi dữ liệu đầu vào:
```
' UNION SELECT username, password FROM users--
```
Để thực hiện cuộc tấn công này, bạn cần biết rằng tồn tại một bảng tên là `users` với hai cột `username` và `password`. Nếu không có thông tin này, bạn sẽ phải đoán tên các bảng và cột. Tất cả các cơ sở dữ liệu hiện đại đều cung cấp các cách để kiểm tra cấu trúc cơ sở dữ liệu và xác định những bảng và cột mà chúng chứa.

#### LAB PRACTITIONER
[SQL injection UNION attack, retrieving data from other tables](https://portswigger.net/web-security/sql-injection/union-attacks/lab-retrieve-data-from-other-tables)

> Read more
[Examining the database in SQL injection attacks](https://hackmd.io/@null1506/ryNoTtOPbe)

### Truy xuất nhiều giá trị trong một cột duy nhất

Trong một số trường hợp, truy vấn trong ví dụ trước chỉ trả về một cột duy nhất.

Bạn có thể truy xuất nhiều giá trị cùng lúc trong một cột duy nhất bằng cách nối (concatenate) các giá trị lại với nhau. Bạn có thể thêm một ký tự phân cách để dễ dàng phân biệt các giá trị được kết hợp. Ví dụ, trên Oracle bạn có thể gửi dữ liệu đầu vào:
```
' UNION SELECT username || '~' || password FROM users--
```
Câu lệnh này sử dụng chuỗi hai dấu gạch dọc `||`, là toán tử nối chuỗi trên Oracle. Truy vấn được chèn sẽ nối các giá trị của trường `username` và `password` lại với nhau, được phân tách bởi ký tự `~`.

Kết quả trả về từ truy vấn sẽ chứa tất cả các tên người dùng và mật khẩu, ví dụ:
```
...
administrator~s3cure
wiener~peter
carlos~montoya
...
```
Các cơ sở dữ liệu khác nhau sử dụng các cú pháp khác nhau để thực hiện nối chuỗi. Để biết thêm chi tiết, hãy xem [SQL injection cheat sheet](https://hackmd.io/@null1506/rkzbBquP-g).
