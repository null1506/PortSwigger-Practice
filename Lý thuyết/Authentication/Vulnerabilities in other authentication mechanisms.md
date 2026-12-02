LINK: https://portswigger.net/web-security/authentication/other-mechanisms

# Lỗ hổng trong các cơ chế xác thực khác

Ngoài chức năng đăng nhập cơ bản, hầu hết các trang web còn cung cấp các chức năng bổ sung để người dùng quản lý tài khoản của mình. Ví dụ, người dùng thường có thể thay đổi mật khẩu hoặc đặt lại mật khẩu khi họ quên. Những cơ chế này cũng có thể phát sinh các lỗ hổng mà kẻ tấn công có thể khai thác.

Các trang web thường chú ý tránh những lỗ hổng phổ biến trên trang đăng nhập của mình. Tuy nhiên, rất dễ bỏ qua việc cần thực hiện các biện pháp tương tự để đảm bảo rằng các chức năng liên quan cũng vững chắc không kém. Điều này đặc biệt quan trọng trong các trường hợp kẻ tấn công có thể tự tạo tài khoản và do đó có quyền truy cập dễ dàng để nghiên cứu các trang bổ sung này.

# Duy trì trạng thái đăng nhập cho người dùng

Một tính năng phổ biến là tùy chọn duy trì đăng nhập ngay cả sau khi đóng phiên trình duyệt. Tính năng này thường là một ô chọn có nhãn như “Remember me” hoặc “Keep me logged in”.

Chức năng này thường được triển khai bằng cách tạo một loại token “remember me”, sau đó được lưu trữ trong một cookie tồn tại lâu dài (persistent cookie). Vì việc sở hữu cookie này thực chất cho phép bạn bỏ qua toàn bộ quá trình đăng nhập, nên thông lệ tốt nhất là cookie này phải rất khó để đoán được. Tuy nhiên, một số trang web tạo cookie này dựa trên sự ghép nối có thể dự đoán được của các giá trị tĩnh, chẳng hạn như username và timestamp. Một số thậm chí còn sử dụng mật khẩu như một phần của cookie. Cách tiếp cận này đặc biệt nguy hiểm nếu kẻ tấn công có thể tạo tài khoản riêng của họ vì họ có thể nghiên cứu cookie của chính mình và có khả năng suy ra cách nó được tạo ra. Sau khi tìm ra công thức, họ có thể thử brute-force cookie của những người dùng khác để giành quyền truy cập vào tài khoản của họ.

Một số trang web cho rằng nếu cookie được mã hóa theo cách nào đó thì sẽ không thể đoán được ngay cả khi nó sử dụng các giá trị tĩnh. Điều này có thể đúng nếu được thực hiện đúng cách, nhưng việc “mã hóa” cookie một cách ngây thơ bằng một phương thức mã hóa hai chiều đơn giản như Base64 hoàn toàn không mang lại bất kỳ sự bảo vệ nào. Ngay cả khi sử dụng mã hóa đúng cách với hàm băm một chiều, điều đó cũng không hoàn toàn an toàn tuyệt đối. Nếu kẻ tấn công có thể dễ dàng xác định thuật toán băm và không sử dụng salt, họ có thể brute-force cookie bằng cách đơn giản là băm các wordlist của mình. Phương pháp này có thể được sử dụng để vượt qua giới hạn số lần thử đăng nhập nếu không có giới hạn tương tự được áp dụng cho việc đoán cookie.

#### LAB PRACTITIONER
[Brute-forcing a stay-logged-in cookie](https://portswigger.net/web-security/authentication/other-mechanisms/lab-brute-forcing-a-stay-logged-in-cookie)

Ngay cả khi kẻ tấn công không thể tạo tài khoản riêng của mình, họ vẫn có thể khai thác lỗ hổng này. Sử dụng các kỹ thuật thông thường, chẳng hạn như XSS, kẻ tấn công có thể đánh cắp cookie “remember me” của người dùng khác và từ đó suy ra cách cookie được cấu trúc. Nếu trang web được xây dựng bằng một framework mã nguồn mở, các chi tiết quan trọng về cách tạo cookie thậm chí có thể được công bố công khai.

Trong một số trường hợp hiếm hoi, có thể lấy được mật khẩu thực tế của người dùng ở dạng rõ (cleartext) từ cookie, ngay cả khi nó đã được băm. Các phiên bản băm của những danh sách mật khẩu phổ biến có sẵn trên mạng, vì vậy nếu mật khẩu của người dùng xuất hiện trong một trong những danh sách này, việc giải mã hash đôi khi có thể đơn giản như chỉ cần dán giá trị hash vào công cụ tìm kiếm. Điều này cho thấy tầm quan trọng của việc sử dụng salt trong mã hóa hiệu quả.

#### LAB PRACTITIONER
[Offline password cracking](https://portswigger.net/web-security/authentication/other-mechanisms/lab-offline-password-cracking)

# Resetting user passwords

Trên thực tế, một số người dùng sẽ quên mật khẩu của họ, vì vậy việc cung cấp cách để họ đặt lại mật khẩu là điều phổ biến. Vì xác thực dựa trên mật khẩu thông thường rõ ràng là không thể trong tình huống này, các trang web phải dựa vào các phương pháp thay thế để đảm bảo rằng chính người dùng thật đang đặt lại mật khẩu của họ. Vì lý do này, chức năng đặt lại mật khẩu vốn dĩ tiềm ẩn nhiều rủi ro và cần được triển khai một cách an toàn.

Có một số cách phổ biến để triển khai tính năng này, với mức độ lỗ hổng khác nhau.

### Gửi mật khẩu qua email

Không cần phải nói cũng biết rằng việc gửi cho người dùng mật khẩu hiện tại của họ sẽ không bao giờ khả thi nếu một trang web xử lý mật khẩu một cách an toàn ngay từ đầu. Thay vào đó, một số trang web tạo một mật khẩu mới và gửi mật khẩu này cho người dùng qua email.

Nói chung, việc gửi persistent passwords qua các kênh không an toàn là điều nên tránh. Trong trường hợp này, tính bảo mật phụ thuộc vào việc mật khẩu được tạo ra sẽ hết hạn trong thời gian rất ngắn, hoặc người dùng thay đổi lại mật khẩu ngay lập tức. Nếu không, cách tiếp cận này rất dễ bị tấn công man-in-the-middle.

Email cũng thường không được coi là an toàn vì hộp thư vừa có tính lưu trữ lâu dài, vừa không thực sự được thiết kế để lưu trữ an toàn thông tin bí mật. Nhiều người dùng cũng tự động đồng bộ hộp thư của họ giữa nhiều thiết bị qua các kênh không an toàn.

### Đặt lại mật khẩu bằng URL

Một phương pháp vững chắc hơn để đặt lại mật khẩu là gửi cho người dùng một URL duy nhất dẫn họ đến trang đặt lại mật khẩu. Các cách triển khai kém an toàn của phương pháp này sử dụng URL với một tham số dễ đoán để xác định tài khoản đang được đặt lại, ví dụ:
```
http://vulnerable-website.com/reset-password?user=victim-user
```
Trong ví dụ này, kẻ tấn công có thể thay đổi tham số `user` để trỏ đến bất kỳ tên người dùng nào mà họ đã xác định được. Sau đó, họ sẽ được đưa thẳng đến trang nơi họ có thể đặt mật khẩu mới cho người dùng tùy ý này.

Một cách triển khai tốt hơn của quy trình này là tạo một token có entropy cao, khó đoán và tạo URL reset password dựa trên token đó. Trong trường hợp tốt nhất, URL này không nên cung cấp bất kỳ gợi ý nào về việc mật khẩu của người dùng nào đang được đặt lại.
```
http://vulnerable-website.com/reset-password?token=a0ba0d1cb3b63d13822572fcff1a241895d893f659164d4cc550b421ebdd48a8
```
Khi người dùng truy cập URL này, hệ thống nên kiểm tra xem token này có tồn tại ở phía back-end hay không và, nếu có, mật khẩu của người dùng nào cần được đặt lại. Token này nên hết hạn sau một khoảng thời gian ngắn và bị hủy ngay sau khi mật khẩu đã được đặt lại.

Tuy nhiên, một số trang web không xác thực lại token khi biểu mẫu đặt lại được gửi đi. Trong trường hợp này, kẻ tấn công có thể chỉ cần truy cập biểu mẫu đặt lại từ tài khoản của riêng họ, xóa token và lợi dụng trang này để đặt lại mật khẩu của người dùng bất kỳ.

#### LAB APPRENTICE
[Password reset broken logic](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-broken-logic)

Nếu URL trong reset email được tạo động, nó cũng có thể dễ bị tấn công password reset poisoning. Trong trường hợp này, kẻ tấn công có thể đánh cắp token của người dùng khác và sử dụng nó để thay đổi mật khẩu của họ.

#### LAB PRACTITIONER
[Password reset poisoning via middleware](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-poisoning-via-middleware)

>Read more
[Password reset poisoning](https://hackmd.io/@null1506/SyPzRpKwbg)

# Đổi mật khẩu người dùng

Thông thường, việc thay đổi mật khẩu yêu cầu nhập mật khẩu hiện tại và sau đó nhập mật khẩu mới hai lần. Các trang này về cơ bản dựa vào cùng một quy trình kiểm tra sự khớp giữa tên người dùng và mật khẩu hiện tại như trang đăng nhập thông thường. Do đó, các trang này có thể dễ bị tổn thương trước những kỹ thuật tương tự.

Chức năng đổi mật khẩu có thể đặc biệt nguy hiểm nếu nó cho phép kẻ tấn công truy cập trực tiếp mà không cần đăng nhập với tư cách người dùng nạn nhân. Ví dụ, nếu tên người dùng được cung cấp trong một trường ẩn (hidden field), kẻ tấn công có thể chỉnh sửa giá trị này trong request để nhắm mục tiêu đến người dùng tùy ý. Điều này có thể bị khai thác để liệt kê tên người dùng và brute-force mật khẩu.

#### LAB PRACTITIONER
[Password brute-force via password change](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-brute-force-via-password-change)
