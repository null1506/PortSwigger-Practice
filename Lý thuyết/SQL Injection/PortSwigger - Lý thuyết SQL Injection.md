# SQL injection

Trong phần này, chúng tôi giải thích:
* SQL injection (SQLi) là gì.
* Cách tìm và khai thác các loại lỗ hổng SQLi khác nhau.
* Cách phòng chống SQLi.

![image](https://hackmd.io/_uploads/HyFKw-dP-l.png)

> Labs
Nếu bạn đã quen thuộc với các khái niệm cơ bản đằng sau lỗ hổng SQLi và muốn thực hành khai thác chúng trên các mục tiêu thực tế nhưng được thiết kế có chủ đích để tồn tại lỗ hổng, bạn có thể truy cập các lab trong chủ đề này trong liên kết bên dưới.
[View all SQL injection labs](https://portswigger.net/web-security/all-labs#sql-injection)

# SQL injection (SQLi) là gì?

SQL injection (SQLi) là một lỗ hổng bảo mật web cho phép kẻ tấn công can thiệp vào các truy vấn mà ứng dụng gửi tới cơ sở dữ liệu. Điều này có thể cho phép kẻ tấn công xem các dữ liệu mà thông thường họ không thể truy cập. Những dữ liệu này có thể bao gồm dữ liệu thuộc về người dùng khác, hoặc bất kỳ dữ liệu nào khác mà ứng dụng có thể truy cập. Trong nhiều trường hợp, kẻ tấn công có thể sửa đổi hoặc xóa các dữ liệu này, gây ra những thay đổi lâu dài đối với nội dung hoặc hành vi của ứng dụng.

Trong một số tình huống, kẻ tấn công có thể leo thang một cuộc tấn công SQL injection để xâm phạm máy chủ nền tảng hoặc các hạ tầng back-end khác. Nó cũng có thể cho phép họ thực hiện các cuộc tấn công từ chối dịch vụ (denial-of-service).

# Tác động của một cuộc tấn công SQL injection thành công là gì?

Một cuộc tấn công SQL injection thành công có thể dẫn đến việc truy cập trái phép vào các dữ liệu nhạy cảm, chẳng hạn như:
* Mật khẩu.
* Thông tin thẻ tín dụng.
* Thông tin cá nhân của người dùng.

Các cuộc tấn công SQL injection đã được sử dụng trong nhiều vụ rò rỉ dữ liệu lớn trong nhiều năm qua. Những vụ việc này đã gây tổn hại đến uy tín và dẫn đến các khoản phạt từ cơ quan quản lý. Trong một số trường hợp, kẻ tấn công có thể có được một backdoor tồn tại lâu dài trong hệ thống của tổ chức, dẫn đến sự xâm phạm kéo dài mà có thể không bị phát hiện trong một thời gian dài.

# Cách phát hiện lỗ hổng SQL injection

Bạn có thể phát hiện SQL injection một cách thủ công bằng cách sử dụng một tập các phép thử có hệ thống đối với mọi điểm nhập liệu (entry point) trong ứng dụng. Để làm điều này, bạn thường sẽ gửi:

* Ký tự nháy đơn `'` và tìm kiếm các lỗi hoặc những bất thường khác.
* Một số cú pháp đặc thù của SQL mà khi đánh giá sẽ cho ra giá trị cơ sở (ban đầu) của điểm nhập liệu, và một cú pháp khác cho ra giá trị khác, sau đó tìm kiếm sự khác biệt có hệ thống trong phản hồi của ứng dụng.
VD: 
**Điểm nhập liệu gốc**: `category=Gifts`
**Thử nghiệm 1 (Nối chuỗi)**: `category=Gif' 'ts` (Nếu kết quả vẫn hiện ra sản phẩm `Gifts`, nghĩa là SQL đã thực hiện lệnh nối chuỗi). => Một số cú pháp đặc thù của SQL mà khi đánh giá sẽ cho ra giá trị cơ sở (ban đầu) của điểm nhập liệu
**Thử nghiệm 2 (Toán học)**: Nếu tham số là ID: `?id=10-1`. Nếu trang web hiển thị nội dung của `id=9`, nghĩa là ứng dụng đang bị lỗi Injection. => một cú pháp khác cho ra giá trị khác
* Các điều kiện Boolean như `OR 1=1` và `OR 1=2`, và tìm sự khác biệt trong phản hồi của ứng dụng.
* Các payload được thiết kế để kích hoạt độ trễ thời gian khi được thực thi trong một truy vấn SQL, và quan sát sự khác biệt về thời gian phản hồi.
* Các payload OAST được thiết kế để kích hoạt một tương tác mạng out-of-band khi được thực thi trong một truy vấn SQL, và theo dõi các tương tác phát sinh.

Ngoài ra, bạn có thể tìm thấy phần lớn các lỗ hổng SQL injection một cách nhanh chóng và đáng tin cậy bằng cách sử dụng Burp Scanner.

# SQL injection trong các phần khác nhau của câu truy vấn

Phần lớn các lỗ hổng SQL injection xảy ra trong mệnh đề `WHERE` của một truy vấn `SELECT`. Hầu hết các tester có kinh nghiệm đều quen thuộc với loại SQL injection này.

Tuy nhiên, lỗ hổng SQL injection có thể xảy ra ở bất kỳ vị trí nào trong truy vấn, và trong các loại truy vấn khác nhau. Một số vị trí phổ biến khác nơi SQL injection phát sinh bao gồm:
* Trong các câu lệnh `UPDATE`: bên trong các giá trị được cập nhật hoặc trong mệnh đề `WHERE`.
VD: `UPDATE users SET email = '[email_nhap_vao]' WHERE user_id = 'clark';`
**Payload tấn công (vào ô email)**: `hacker@example.com', display_name = 'HACKED'--`
**Câu lệnh sau khi bị inject**: `UPDATE users SET email = 'hacker@example.com', display_name = 'HACKED'--' WHERE user_id = 'clark';`
* Trong các câu lệnh `INSERT`: bên trong các giá trị được chèn.
VD: `INSERT INTO feedback (name, comment) VALUES ('Clark', '[comment_nhap_vao]');`
**Payload tấn công (vào ô comment)**: `' + (SELECT user() ) + '`
**Câu lệnh sau khi bị inject**: `INSERT INTO feedback (name, comment) VALUES ('Clark', '' + (SELECT user() ) + '');`
* Trong các câu lệnh `SELECT`, bên trong tên bảng hoặc tên cột.
VD: `SELECT [ten_cot_chon] FROM products WHERE id = 123;`
**Payload tấn công (vào tham số chọn cột)**: `password FROM users--`
**Câu lệnh sau khi bị inject**: `SELECT password FROM users-- FROM products WHERE id = 123;`
* Trong các câu lệnh `SELECT`, bên trong mệnh đề `ORDER BY`.
VD: `SELECT name, price FROM products ORDER BY [tham_so_sort];`
**Payload tấn công (vào tham số sort)**: `(CASE WHEN (1=1) THEN name ELSE price END)`
**Mục tiêu**: Đây thường là Blind SQLi.
Nếu bạn thay `1=1` (đúng), danh sách sắp xếp theo `name`.
Nếu bạn thay `1=2` (sai), danh sách sắp xếp theo `price`.
**Kết quả**: Bằng cách quan sát sự thay đổi của thứ tự danh sách hiển thị, kẻ tấn công có thể "hỏi" cơ sở dữ liệu từng ký tự một (ví dụ: Ký tự đầu tiên của mật khẩu admin có phải là 'A' không? Nếu đúng thì sắp xếp theo tên, nếu sai thì sắp xếp theo giá).
# Ví dụ về SQL injection

Có rất nhiều lỗ hổng, cuộc tấn công và kỹ thuật SQL injection xảy ra trong các tình huống khác nhau. Một số ví dụ SQL injection phổ biến bao gồm:
1. [Truy xuất dữ liệu bị ẩn](https://hackmd.io/lXisuYQVTL61yiyJTv-SSg?both#1-Truy-xu%E1%BA%A5t-d%E1%BB%AF-li%E1%BB%87u-b%E1%BB%8B-%E1%BA%A9n), nơi bạn có thể sửa đổi một truy vấn SQL để trả về thêm các kết quả.
2. [Phá vỡ logic của ứng dụng](https://hackmd.io/lXisuYQVTL61yiyJTv-SSg?both#2-Ph%C3%A1-v%E1%BB%A1-logic-c%E1%BB%A7a-%E1%BB%A9ng-d%E1%BB%A5ng), nơi bạn có thể thay đổi một truy vấn để can thiệp vào logic của ứng dụng.
3. [Tấn công UNION](https://hackmd.io/@null1506/r1R_Imdvbe), nơi bạn có thể truy xuất dữ liệu từ các bảng cơ sở dữ liệu khác nhau.
4. [Blind SQL injection](https://hackmd.io/@null1506/H16d4HOvbx), nơi kết quả của truy vấn do bạn kiểm soát không được trả về trong phản hồi của ứng dụng.

## 1. Truy xuất dữ liệu bị ẩn

Hãy tưởng tượng một ứng dụng mua sắm hiển thị các sản phẩm theo các danh mục khác nhau. Khi người dùng nhấp vào danh mục Gifts, trình duyệt của họ gửi yêu cầu tới URL:
```
https://insecure-website.com/products?category=Gifts
```
Điều này khiến ứng dụng thực hiện một truy vấn SQL để lấy thông tin chi tiết của các sản phẩm tương ứng từ cơ sở dữ liệu:
```
SELECT * FROM products WHERE category = 'Gifts' AND released = 1
```
Truy vấn SQL này yêu cầu cơ sở dữ liệu trả về:
* tất cả các bản ghi (`*`)
* từ bảng `products`
* nơi mà `category` là `Gifts`
* và `released` là `1`.

Điều kiện `released = 1` được sử dụng để ẩn các sản phẩm chưa được phát hành (tức chỉ hiển thị những sản phẩm đã phát hành rồi). Ta có thể giả định rằng đối với các sản phẩm chưa phát hành, `released = 0`.

Ứng dụng không triển khai bất kỳ biện pháp phòng vệ nào chống lại các cuộc tấn công SQL injection. Điều này có nghĩa là kẻ tấn công có thể xây dựng một cuộc tấn công như sau, ví dụ:
```
https://insecure-website.com/products?category=Gifts'--
```
Điều này dẫn đến truy vấn SQL:
```
SELECT * FROM products WHERE category = 'Gifts'--' AND released = 1
```

Điều quan trọng cần lưu ý là `--` là ký hiệu chú thích (comment) trong SQL. Điều này có nghĩa là phần còn lại của truy vấn sẽ được hiểu là một chú thích và về cơ bản bị loại bỏ. Trong ví dụ này, điều đó có nghĩa là truy vấn không còn bao gồm `AND released = 1`. Kết quả là tất cả các sản phẩm đều được hiển thị, bao gồm cả những sản phẩm chưa được phát hành.

Bạn có thể sử dụng một cuộc tấn công tương tự để khiến ứng dụng hiển thị tất cả các sản phẩm trong bất kỳ danh mục nào, bao gồm cả các category mà ứng dụng không hề biết đến:
```
https://insecure-website.com/products?category=Gifts'+OR+1=1--
```
Điều này dẫn đến truy vấn SQL:
```
SELECT * FROM products WHERE category = 'Gifts' OR 1=1--' AND released = 1
```
Truy vấn đã bị sửa đổi sẽ trả về tất cả các mục mà, hoặc là `category` là `Gifts`, hoặc là `1` bằng `1`. Vì `1=1` luôn đúng, truy vấn sẽ trả về tất cả các mục.

> Warning
Hãy cẩn thận khi chèn điều kiện OR 1=1 vào một truy vấn SQL. Ngay cả khi nó có vẻ vô hại trong ngữ cảnh mà bạn đang chèn vào, thì việc ứng dụng sử dụng dữ liệu từ một yêu cầu duy nhất trong nhiều truy vấn khác nhau là rất phổ biến (tức là với nhiều câu truy vấn khác nhau nhưng lại dùng 1 điều kiện duy nhất để truy vấn, như `or 1=1` nên dùng cho `select` thôi chứ không dùng cho `update` hoặc `delete`). Ví dụ, nếu điều kiện của bạn lan tới một câu lệnh UPDATE hoặc DELETE, nó có thể dẫn đến việc mất dữ liệu ngoài ý muốn.

#### LAB APPRENTICE
[SQL injection vulnerability in WHERE clause allowing retrieval of hidden data ->](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data)

## 2. Phá vỡ logic của ứng dụng

Hãy tưởng tượng một ứng dụng cho phép người dùng đăng nhập bằng tên người dùng và mật khẩu. Nếu một người dùng gửi tên người dùng `wiener` và mật khẩu `bluecheese`, ứng dụng sẽ kiểm tra thông tin đăng nhập bằng cách thực hiện truy vấn SQL sau:
```
SELECT * FROM users WHERE username = 'wiener' AND password = 'bluecheese'
```
Nếu truy vấn trả về thông tin của một người dùng, thì việc đăng nhập sẽ thành công. Nếu không, nó sẽ bị từ chối.

Trong trường hợp này, kẻ tấn công có thể đăng nhập với tư cách là bất kỳ người dùng nào mà không cần mật khẩu. Họ có thể làm điều này bằng cách sử dụng chuỗi comment SQL `--` để loại bỏ việc kiểm tra mật khẩu khỏi mệnh đề `WHERE` của truy vấn. Ví dụ, khi gửi tên người dùng `administrator'--` và một mật khẩu rỗng, sẽ tạo ra truy vấn sau:
```
SELECT * FROM users WHERE username = 'administrator'--' AND password = ''
```
Truy vấn này trả về người dùng có tên administrator và kẻ tấn công đăng nhập thành công với tư cách là người dùng đó.

#### LAB APPRENTICE
[SQL injection vulnerability allowing login bypass ->](https://portswigger.net/web-security/sql-injection/lab-login-bypass)

## 3. Truy xuất dữ liệu từ các bảng cơ sở dữ liệu khác

Trong các trường hợp mà ứng dụng phản hồi bằng kết quả của một truy vấn SQL, kẻ tấn công có thể sử dụng lỗ hổng SQL injection để truy xuất dữ liệu từ các bảng khác trong cơ sở dữ liệu. Bạn có thể sử dụng từ khóa `UNION` để thực thi một truy vấn `SELECT` bổ sung và nối kết quả của nó vào truy vấn ban đầu.

Ví dụ, nếu một ứng dụng thực thi truy vấn sau với dữ liệu đầu vào `Gifts`:
```
SELECT name, description FROM products WHERE category = 'Gifts'
```
Kẻ tấn công có thể gửi dữ liệu đầu vào:
```
' UNION SELECT username, password FROM users--
```
Điều này khiến ứng dụng trả về tất cả các tên người dùng và mật khẩu cùng với tên và mô tả của các sản phẩm.

> Read more
[SQL injection UNION attacks](https://hackmd.io/@null1506/r1R_Imdvbe)

## 4. Lỗ hổng Blind SQL injection

Nhiều trường hợp SQL injection là các lỗ hổng blind. Điều này có nghĩa là ứng dụng không trả về kết quả của truy vấn SQL hoặc chi tiết của bất kỳ lỗi cơ sở dữ liệu nào trong phản hồi của nó. Các lỗ hổng blind vẫn có thể bị khai thác để truy cập dữ liệu trái phép, nhưng các kỹ thuật liên quan thường phức tạp hơn và khó thực hiện hơn.

Các kỹ thuật sau có thể được sử dụng để khai thác lỗ hổng blind SQL injection, tùy thuộc vào bản chất của lỗ hổng và cơ sở dữ liệu liên quan:
* Bạn có thể thay đổi logic của truy vấn để kích hoạt một sự khác biệt có thể phát hiện được trong phản hồi của ứng dụng, tùy thuộc vào tính đúng/sai của một điều kiện đơn lẻ. Điều này có thể bao gồm việc chèn một điều kiện mới vào logic Boolean, hoặc kích hoạt có điều kiện một lỗi như chia cho 0.
* Bạn có thể kích hoạt có điều kiện một độ trễ thời gian trong quá trình xử lý truy vấn. Điều này cho phép bạn suy ra tính đúng/sai của điều kiện dựa trên thời gian mà ứng dụng phản hồi.
* Bạn có thể kích hoạt một tương tác mạng out-of-band, sử dụng các kỹ thuật OAST. Kỹ thuật này cực kỳ mạnh mẽ và hoạt động trong những tình huống mà các kỹ thuật khác không hiệu quả. Thông thường, bạn có thể trực tiếp trích xuất dữ liệu thông qua kênh out-of-band. Ví dụ, bạn có thể đặt dữ liệu vào một truy vấn DNS cho một tên miền do bạn kiểm soát.

> Read more
[Blind SQL injection](https://hackmd.io/@null1506/H16d4HOvbx)

# Second-order SQL injection

SQL injection bậc một (first-order SQL injection) xảy ra khi ứng dụng xử lý dữ liệu đầu vào của người dùng từ một HTTP request và đưa dữ liệu đó vào một truy vấn SQL theo cách không an toàn.

SQL injection bậc hai (second-order SQL injection) xảy ra khi ứng dụng lấy dữ liệu đầu vào của người dùng từ một HTTP request và lưu trữ nó để sử dụng trong tương lai. Điều này thường được thực hiện bằng cách lưu dữ liệu vào cơ sở dữ liệu, nhưng không có lỗ hổng nào xảy ra tại thời điểm dữ liệu được lưu. Sau đó, khi xử lý một HTTP request khác, ứng dụng sẽ truy xuất dữ liệu đã được lưu trữ và đưa nó vào một truy vấn SQL theo cách không an toàn. Vì lý do này, second-order SQL injection còn được gọi là stored SQL injection.
![image](https://hackmd.io/_uploads/BJ6ehWuDbe.png)

Second-order SQL injection thường xảy ra trong các tình huống mà lập trình viên đã nhận thức được các lỗ hổng SQL injection, và do đó xử lý an toàn việc lưu trữ dữ liệu ban đầu vào cơ sở dữ liệu. Khi dữ liệu sau này được xử lý, nó được coi là an toàn, vì trước đó nó đã được đưa vào cơ sở dữ liệu một cách an toàn. Tại thời điểm này, dữ liệu lại bị xử lý theo cách không an toàn, bởi vì lập trình viên đã nhầm tưởng rằng dữ liệu đó là đáng tin cậy.

# Kiểm tra database

Một số tính năng cốt lõi của ngôn ngữ SQL được triển khai theo cùng một cách trên các nền tảng cơ sở dữ liệu phổ biến, do đó nhiều cách phát hiện và khai thác lỗ hổng SQL injection hoạt động giống hệt nhau trên các loại cơ sở dữ liệu khác nhau.

Tuy nhiên, cũng có nhiều khác biệt giữa các cơ sở dữ liệu phổ biến. Những khác biệt này khiến cho một số kỹ thuật phát hiện và khai thác SQL injection hoạt động khác nhau trên các nền tảng khác nhau. Ví dụ:
* Cú pháp nối chuỗi.
* Comments.
* Batched (or stacked) queries.
* API đặc thù theo nền tảng.
* Error messages.

> Read more
[SQL injection cheat sheet](https://hackmd.io/@null1506/rkzbBquP-g)

Sau khi bạn xác định được một lỗ hổng SQL injection, việc thu thập thông tin về cơ sở dữ liệu thường rất hữu ích. Thông tin này có thể giúp bạn khai thác lỗ hổng.

Bạn có thể truy vấn thông tin phiên bản của cơ sở dữ liệu. Các phương pháp khác nhau sẽ áp dụng cho các loại cơ sở dữ liệu khác nhau. Điều này có nghĩa là nếu bạn tìm được một phương pháp cụ thể hoạt động, bạn có thể suy ra loại cơ sở dữ liệu. Ví dụ, trên Oracle bạn có thể thực thi:
```
SELECT * FROM v$version
```
Bạn cũng có thể xác định những bảng cơ sở dữ liệu nào tồn tại, và các cột mà chúng chứa. Ví dụ, trên hầu hết các cơ sở dữ liệu bạn có thể thực thi truy vấn sau để liệt kê các bảng:
```
SELECT * FROM information_schema.tables
```
> Read more
[Examining the database in SQL injection attacks](https://hackmd.io/@null1506/ryNoTtOPbe)
[SQL injection cheat sheet](https://hackmd.io/@null1506/rkzbBquP-g)

# SQL injection trong các ngữ cảnh khác nhau

Trong các lab trước, bạn đã sử dụng query string để chèn payload SQL độc hại. Tuy nhiên, bạn có thể thực hiện các cuộc tấn công SQL injection bằng bất kỳ dữ liệu đầu vào nào có thể kiểm soát được và được ứng dụng xử lý như một truy vấn SQL. Ví dụ, một số website nhận dữ liệu đầu vào ở định dạng JSON hoặc XML và sử dụng nó để truy vấn cơ sở dữ liệu.

Những định dạng khác nhau này có thể cung cấp cho bạn các cách khác nhau để [obfuscate (làm rối) attacks](https://portswigger.net/web-security/essential-skills/obfuscating-attacks-using-encodings#obfuscation-via-xml-encoding) vốn có thể bị chặn bởi WAF và các cơ chế phòng vệ khác. Các triển khai yếu thường tìm kiếm các từ khóa SQL injection phổ biến trong request, vì vậy bạn có thể vượt qua các bộ lọc này bằng cách mã hóa hoặc escape các ký tự trong những từ khóa bị cấm. Ví dụ, SQL injection dựa trên XML sau đây sử dụng một chuỗi escape XML để mã hóa ký tự `S` trong `SELECT`:
```
<stockCheck>
    <productId>123</productId>
    <storeId>999 &#x53;ELECT * FROM information_schema.tables</storeId>
</stockCheck>
This will be decoded server-side before being passed to the SQL interpreter.
```

#### LAB PRACTITIONER
[SQL injection with filter bypass via XML encoding ->](https://portswigger.net/web-security/sql-injection/lab-sql-injection-with-filter-bypass-via-xml-encoding)

# Cách phòng chống SQL injection

Bạn có thể ngăn chặn hầu hết các trường hợp SQL injection bằng cách sử dụng các truy vấn tham số hóa (parameterized queries) thay vì nối chuỗi trực tiếp trong truy vấn. Các truy vấn tham số hóa này còn được gọi là “prepared statements”.

Đoạn mã sau dễ bị SQL injection vì dữ liệu đầu vào của người dùng được nối trực tiếp vào truy vấn:
```
String query = "SELECT * FROM products WHERE category = '"+ input + "'";
Statement statement = connection.createStatement();
ResultSet resultSet = statement.executeQuery(query);
```
Bạn có thể viết lại đoạn mã này theo cách ngăn không cho dữ liệu đầu vào của người dùng can thiệp vào cấu trúc truy vấn:
```
PreparedStatement statement = connection.prepareStatement("SELECT * FROM products WHERE category = ?");
statement.setString(1, input);
ResultSet resultSet = statement.executeQuery();
```
![image](https://hackmd.io/_uploads/Sk_UGXOvZe.png)
![image](https://hackmd.io/_uploads/H1Q0Qmuwbg.png)
![image](https://hackmd.io/_uploads/H1AgE7_vWe.png)

Bạn có thể sử dụng các truy vấn tham số hóa cho bất kỳ tình huống nào mà dữ liệu không đáng tin cậy xuất hiện như dữ liệu trong truy vấn, bao gồm mệnh đề `WHERE` và các giá trị trong câu lệnh `INSERT` hoặc `UPDATE`. Nhưng cách làm này không thể được sử dụng để xử lý dữ liệu không đáng tin cậy ở các phần khác của truy vấn, chẳng hạn như tên bảng hoặc tên cột, hoặc mệnh đề `ORDER BY`. Chức năng của ứng dụng đưa dữ liệu không đáng tin cậy vào các phần này của truy vấn cần phải áp dụng một cách tiếp cận khác, chẳng hạn như:
* Whitelist các giá trị đầu vào được phép.
* Sử dụng logic khác để cung cấp hành vi mong muốn.

Để một truy vấn tham số hóa có hiệu quả trong việc ngăn chặn SQL injection, chuỗi được sử dụng trong truy vấn phải luôn là một hằng số được hard-code. Nó không bao giờ được chứa bất kỳ dữ liệu biến nào từ bất kỳ nguồn nào. Đừng bị cám dỗ bởi việc quyết định theo từng trường hợp rằng một dữ liệu nào đó là đáng tin cậy, rồi tiếp tục sử dụng nối chuỗi trong truy vấn cho các trường hợp được coi là an toàn. Rất dễ mắc sai lầm về nguồn gốc có thể có của dữ liệu, hoặc để những thay đổi trong các đoạn mã khác làm “nhiễm bẩn” dữ liệu từng được coi là đáng tin cậy.
> Read more
[Find SQL injection vulnerabilities using Burp Suite's web vulnerability scanner](https://portswigger.net/burp/vulnerability-scanner)
