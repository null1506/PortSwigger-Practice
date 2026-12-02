LINK: https://portswigger.net/web-security/authentication/multi-factor

# Lỗ hổng trong xác thực đa yếu tố

Trong phần này, chúng ta sẽ xem xét một số lỗ hổng có thể xảy ra trong cơ chế xác thực đa yếu tố. Chúng tôi cũng cung cấp một số lab tương tác để minh họa cách bạn có thể khai thác các lỗ hổng này trong cơ chế xác thực đa yếu tố.

Nhiều website chỉ dựa hoàn toàn vào xác thực một yếu tố bằng mật khẩu để xác thực người dùng. Tuy nhiên, một số website yêu cầu người dùng chứng minh danh tính bằng nhiều yếu tố xác thực.

Việc xác minh các yếu tố sinh trắc học là không thực tế đối với hầu hết các website. Tuy nhiên, ngày càng phổ biến việc sử dụng xác thực hai yếu tố (2FA) bắt buộc hoặc tùy chọn dựa trên “thứ bạn biết” và “thứ bạn có”. Điều này thường yêu cầu người dùng nhập cả mật khẩu truyền thống và một mã xác minh tạm thời từ một thiết bị vật lý ngoài băng (out-of-band) mà họ sở hữu.

Mặc dù đôi khi kẻ tấn công có thể lấy được một yếu tố dựa trên kiến thức, chẳng hạn như mật khẩu, nhưng việc đồng thời lấy được một yếu tố khác từ nguồn ngoài băng là ít có khả năng hơn đáng kể. Vì lý do này, xác thực hai yếu tố chứng minh là an toàn hơn so với xác thực một yếu tố. Tuy nhiên, giống như bất kỳ biện pháp bảo mật nào, mức độ an toàn của nó phụ thuộc hoàn toàn vào cách triển khai. Nếu được triển khai kém, xác thực hai yếu tố có thể bị đánh bại, hoặc thậm chí bị bỏ qua hoàn toàn, giống như xác thực một yếu tố.

Cũng cần lưu ý rằng lợi ích đầy đủ của xác thực đa yếu tố chỉ đạt được khi xác minh nhiều yếu tố khác nhau. Việc xác minh cùng một yếu tố theo hai cách khác nhau không phải là xác thực hai yếu tố thực sự. 2FA dựa trên email là một ví dụ như vậy. Mặc dù người dùng phải cung cấp mật khẩu và mã xác minh, việc truy cập mã này chỉ phụ thuộc vào việc họ biết thông tin đăng nhập của tài khoản email. Do đó, yếu tố “knowledge authentication” chỉ đơn giản là được xác minh hai lần.

# Two-factor authentication tokens

Mã xác minh thường được người dùng đọc từ một thiết bị vật lý nào đó. Nhiều website có mức độ bảo mật cao hiện nay cung cấp cho người dùng một thiết bị chuyên dụng cho mục đích này, chẳng hạn như token RSA hoặc thiết bị bàn phím nhỏ mà bạn có thể sử dụng để truy cập ngân hàng trực tuyến hoặc máy tính làm việc. Ngoài việc được thiết kế chuyên biệt cho bảo mật, các thiết bị chuyên dụng này còn có lợi thế là tự tạo mã xác minh trực tiếp. Cũng phổ biến việc website sử dụng ứng dụng di động chuyên dụng, chẳng hạn như Google Authenticator, vì lý do tương tự.

Mặt khác, một số website gửi mã xác minh đến điện thoại di động của người dùng qua tin nhắn văn bản (SMS). Mặc dù về mặt kỹ thuật vẫn xác minh yếu tố “thứ bạn có”, cách này có thể bị lạm dụng. Thứ nhất, mã được truyền qua SMS thay vì được tạo trực tiếp bởi thiết bị. Điều này tạo ra khả năng mã bị chặn bắt. Ngoài ra còn có rủi ro bị hoán đổi SIM (SIM swapping), trong đó kẻ tấn công gian lận để lấy được thẻ SIM mang số điện thoại của nạn nhân. Khi đó, kẻ tấn công sẽ nhận được tất cả tin nhắn SMS gửi đến nạn nhân, bao gồm cả tin nhắn chứa mã xác minh.

# Bypassing two-factor authentication

Đôi khi, việc triển khai xác thực hai yếu tố có sai sót đến mức có thể bị bỏ qua hoàn toàn.

Nếu người dùng trước tiên được yêu cầu nhập mật khẩu, sau đó được yêu cầu nhập mã xác minh trên một trang riêng biệt, thì trên thực tế người dùng đã ở trạng thái “đã đăng nhập” trước khi nhập mã xác minh. Trong trường hợp này, đáng để kiểm tra xem bạn có thể truy cập trực tiếp vào các trang “chỉ dành cho người đã đăng nhập” sau khi hoàn thành bước xác thực đầu tiên hay không. Đôi khi, bạn sẽ phát hiện rằng website thực sự không kiểm tra xem bạn đã hoàn thành bước thứ hai hay chưa trước khi tải trang.

#### LAB APPRENTICE
[2FA simple bypass](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)

# Logic xác minh hai yếu tố bị lỗi

Đôi khi, logic sai sót trong xác thực hai yếu tố khiến sau khi người dùng hoàn thành bước đăng nhập ban đầu, website không xác minh đầy đủ rằng chính cùng một người dùng đang thực hiện bước thứ hai.

Ví dụ, người dùng đăng nhập bằng thông tin đăng nhập thông thường của họ ở bước đầu như sau:
```
POST /login-steps/first HTTP/1.1
Host: vulnerable-website.com
...
username=carlos&password=qwerty
```
Sau đó, họ được gán một cookie liên quan đến tài khoản của mình trước khi được chuyển đến bước thứ hai của quy trình đăng nhập:
```
HTTP/1.1 200 OK
Set-Cookie: account=carlos

GET /login-steps/second HTTP/1.1
Cookie: account=carlos
```
Khi gửi mã xác minh, request sử dụng cookie này để xác định tài khoản mà người dùng đang cố truy cập:
```
POST /login-steps/second HTTP/1.1
Host: vulnerable-website.com
Cookie: account=carlos
...
verification-code=123456
```
Trong trường hợp này, kẻ tấn công có thể đăng nhập bằng thông tin đăng nhập của chính mình nhưng sau đó thay đổi giá trị của cookie `account` thành bất kỳ tên người dùng tùy ý nào khi gửi mã xác minh.
```
POST /login-steps/second HTTP/1.1
Host: vulnerable-website.com
Cookie: account=victim-user
...
verification-code=123456
```
Điều này cực kỳ nguy hiểm nếu kẻ tấn công sau đó có thể brute-force mã xác minh vì nó cho phép họ đăng nhập vào tài khoản của bất kỳ người dùng nào chỉ dựa trên tên người dùng. Họ thậm chí không cần biết mật khẩu của người dùng đó.

#### LAB PRACTITIONER
[2FA broken logic](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-broken-logic)

# Brute-force mã xác minh 2FA

Giống như mật khẩu, website cần thực hiện các biện pháp để ngăn chặn việc brute-force mã xác minh 2FA. Điều này đặc biệt quan trọng vì mã thường chỉ là một số gồm 4 hoặc 6 chữ số. Nếu không có cơ chế bảo vệ brute-force đầy đủ, việc bẻ khóa mã như vậy là điều dễ dàng.

Một số website cố gắng ngăn chặn điều này bằng cách tự động đăng xuất người dùng nếu họ nhập sai mã xác minh quá số lần nhất định. Trên thực tế, cách này không hiệu quả vì một kẻ tấn công có kinh nghiệm vẫn có thể tự động hóa quy trình nhiều bước này bằng cách [tạo macro](https://hackmd.io/TunLzFnuR26bazQajXbaeg?view#Macros) cho Burp Intruder. Tiện ích mở rộng [Turbo Intruder](https://portswigger.net/bappstore/9abaa233088242e8be252cd4ff534988) cũng có thể được sử dụng cho mục đích này.

#### LAB EXPERT
[2FA bypass using a brute-force attack](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-bypass-using-a-brute-force-attack)
