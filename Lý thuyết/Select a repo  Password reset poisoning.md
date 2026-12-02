LINK: https://portswigger.net/web-security/host-header/exploiting/password-reset-poisoning

# Password reset poisoning

Password reset poisoning là một kỹ thuật mà trong đó kẻ tấn công thao túng một trang web có lỗ hổng để tạo ra một liên kết đặt lại mật khẩu trỏ đến một tên miền do chúng kiểm soát. Hành vi này có thể được tận dụng để đánh cắp các token bí mật cần thiết để đặt lại mật khẩu của người dùng bất kỳ và cuối cùng chiếm đoạt tài khoản của họ.

![image](https://hackmd.io/_uploads/SJyAATYDbx.png)
Firgure 1-1. A typical password reset poisoning attack

> **Research**
[Kỹ thuật này lần đầu tiên được ghi nhận vào năm 2013 bởi Giám đốc Nghiên cứu của chúng tôi, James Kettle](https://www.skeletonscribe.net/2013/05/practical-http-host-header-attacks.html)
[Hãy xem trang Research của chúng tôi để đọc đầy đủ các bài phân tích và xem video trình bày về những kỹ thuật sáng tạo hơn được phát hiện bởi James và các thành viên khác trong nhóm.](https://portswigger.net/research)

# Cơ chế đặt lại mật khẩu hoạt động như thế nào?

Hầu như tất cả các trang web yêu cầu đăng nhập đều triển khai chức năng cho phép người dùng đặt lại mật khẩu nếu họ quên. Có nhiều cách để thực hiện điều này, với mức độ bảo mật và tính thực tiễn khác nhau. Một trong những cách phổ biến nhất diễn ra như sau:
1. Người dùng nhập username hoặc địa chỉ email của họ và gửi yêu cầu đặt lại mật khẩu.
2. Trang web kiểm tra xem người dùng này có tồn tại hay không, sau đó tạo một token tạm thời, duy nhất, có entropy cao và liên kết nó với tài khoản của người dùng ở phía back-end.
3. Trang web gửi một email cho người dùng chứa liên kết để đặt lại mật khẩu. Reset token duy nhất của người dùng được bao gồm dưới dạng một tham số truy vấn trong URL tương ứng:
```
https://normal-website.com/reset?token=0a1b2c3d4e5f6g7h8i9j
```
4. Khi người dùng truy cập URL này, trang web kiểm tra xem token được cung cấp có hợp lệ hay không và sử dụng nó để xác định tài khoản nào đang được đặt lại. Nếu mọi thứ đúng như mong đợi, người dùng sẽ được cung cấp tùy chọn nhập mật khẩu mới. Cuối cùng, token sẽ bị hủy.

Quy trình này khá đơn giản và tương đối an toàn so với một số phương pháp khác. Tuy nhiên, tính bảo mật của nó dựa trên nguyên tắc rằng chỉ người dùng dự kiến mới có quyền truy cập vào hộp thư email của họ và do đó vào token duy nhất của họ. Password reset poisoning là một phương pháp đánh cắp token này để thay đổi mật khẩu của người dùng khác.

# Cách xây dựng một cuộc tấn công password reset poisoning

Nếu URL được gửi cho người dùng được tạo động dựa trên đầu vào có thể kiểm soát, chẳng hạn như header `Host`, thì có thể xây dựng một cuộc tấn công password reset poisoning như sau:
1. Kẻ tấn công thu thập địa chỉ email hoặc username của nạn nhân (tùy theo yêu cầu) và gửi yêu cầu đặt lại mật khẩu thay cho nạn nhân. Khi gửi biểu mẫu, chúng chặn HTTP request được tạo ra và sửa đổi header `Host` để nó trỏ đến một tên miền do chúng kiểm soát. Trong ví dụ này, chúng ta sẽ sử dụng `evil-user.net`.
2. Nạn nhân nhận được một email đặt lại mật khẩu hợp lệ trực tiếp từ trang web. Email này dường như chứa một liên kết bình thường để đặt lại mật khẩu và quan trọng là chứa một token đặt lại mật khẩu hợp lệ được liên kết với tài khoản của họ. Tuy nhiên, tên miền trong URL lại trỏ đến máy chủ của kẻ tấn công:
```
https://evil-user.net/reset?token=0a1b2c3d4e5f6g7h8i9j
```
3. Nếu nạn nhân nhấp vào liên kết này (hoặc liên kết được truy xuất theo cách khác, ví dụ bởi trình quét antivirus), token đặt lại mật khẩu sẽ được gửi đến máy chủ của kẻ tấn công.
4. Kẻ tấn công lúc này có thể truy cập URL thật (bằng cách ghép URL gốc với token đã lấy được) của trang web có lỗ hổng và cung cấp token bị đánh cắp của nạn nhân thông qua tham số tương ứng. Sau đó, chúng sẽ có thể đặt lại mật khẩu của người dùng thành bất kỳ giá trị nào chúng muốn và đăng nhập vào tài khoản của họ.

Trong một cuộc tấn công thực tế, kẻ tấn công có thể tìm cách tăng khả năng nạn nhân nhấp vào liên kết bằng cách trước đó gửi cho họ một thông báo giả về việc rò rỉ dữ liệu, chẳng hạn.

Ngay cả khi bạn không thể kiểm soát liên kết đặt lại mật khẩu, đôi khi bạn vẫn có thể sử dụng header `Host` để inject HTML vào các email nhạy cảm. Lưu ý rằng các email clients thường không thực thi JavaScript, nhưng các kỹ thuật inject HTML khác như [dangling markup attacks](https://portswigger.net/web-security/cross-site-scripting/dangling-markup) vẫn có thể áp dụng.

#### LAB APPRENTICE
[Basic password reset poisoning](https://portswigger.net/web-security/host-header/exploiting/password-reset-poisoning/lab-host-header-basic-password-reset-poisoning)
#### LAB PRACTITIONER
[Password reset poisoning via middleware](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-poisoning-via-middleware)
#### LAB EXPERT
[Password reset poisoning via dangling markup](https://portswigger.net/web-security/host-header/exploiting/password-reset-poisoning/lab-host-header-password-reset-poisoning-via-dangling-markup)
