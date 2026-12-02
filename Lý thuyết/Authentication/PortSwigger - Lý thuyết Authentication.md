# Authentication vulnerabilities

Về mặt khái niệm, các lỗ hổng xác thực khá dễ hiểu. Tuy nhiên, chúng thường ở mức nghiêm trọng vì mối quan hệ rõ ràng giữa xác thực và bảo mật.

Các lỗ hổng xác thực có thể cho phép kẻ tấn công truy cập vào dữ liệu và chức năng nhạy cảm. Chúng cũng làm lộ ra thêm bề mặt tấn công (attack surface) cho các khai thác tiếp theo. Vì lý do này, việc học cách nhận diện và khai thác các lỗ hổng xác thực, cũng như cách vượt qua các cơ chế bảo vệ phổ biến, là rất quan trọng.

Trong phần này, chúng tôi giải thích:
* Các cơ chế xác thực phổ biến nhất được sử dụng bởi các website.
* Các lỗ hổng tiềm ẩn trong những cơ chế này.
* Các lỗ hổng đặc trưng trong những cơ chế xác thực khác nhau.
* Các lỗ hổng điển hình được tạo ra do việc triển khai không đúng cách.
* Cách bạn có thể xây dựng cơ chế xác thực của riêng mình một cách vững chắc nhất có thể.

![image](https://hackmd.io/_uploads/rk7riUFDbe.png)
Firgure 1-1: Authentication vulnerabilities: password reset poisoning

# Labs

Nếu bạn đã quen với các khái niệm cơ bản về lỗ hổng xác thực và muốn thực hành khai thác chúng trên các mục tiêu thực tế nhưng được thiết kế có chủ đích chứa lỗ hổng, bạn có thể truy cập các phòng lab trong chủ đề này từ liên kết bên dưới.
* [View all authentication labs](https://portswigger.net/web-security/all-labs#authentication)

# Xác thực là gì?

Xác thực là quá trình xác minh danh tính của một người dùng hoặc một client. Các website có thể bị truy cập bởi bất kỳ ai kết nối với internet. Vì vậy, các cơ chế xác thực mạnh mẽ là yếu tố không thể thiếu để đảm bảo an ninh web hiệu quả.

Có ba loại xác thực chính:
* **Thứ bạn biết**, chẳng hạn như mật khẩu hoặc câu trả lời cho câu hỏi bảo mật. Những yếu tố này đôi khi được gọi là **“knowledge factors”** (yếu tố tri thức).
* **Thứ bạn có**, đây là một vật thể vật lý như điện thoại di động hoặc token bảo mật. Những yếu tố này đôi khi được gọi là **“possession factors”** (yếu tố sở hữu).
* **Thứ bạn là hoặc hành vi bạn thực hiện**. Ví dụ như dữ liệu sinh trắc học hoặc các mẫu hành vi. Những yếu tố này đôi khi được gọi là **“inherence factors”** (yếu tố đặc trưng sinh học).

Các cơ chế xác thực dựa vào nhiều công nghệ khác nhau để xác minh một hoặc nhiều yếu tố trong số này.

### Sự khác biệt giữa xác thực và phân quyền là gì?

Xác thực là quá trình xác minh rằng một người dùng đúng là người mà họ tuyên bố. Phân quyền (authorization) liên quan đến việc xác minh xem người dùng đó có được phép thực hiện một hành động nào đó hay không.

Ví dụ, xác thực sẽ xác định liệu một người đang cố gắng truy cập website với tên người dùng `Carlos123` có thực sự là người đã tạo tài khoản đó hay không.

Sau khi `Carlos123` được xác thực, các quyền của họ sẽ xác định họ được phép làm gì. Ví dụ, họ có thể được phép truy cập thông tin cá nhân của những người dùng khác hoặc thực hiện các hành động như xóa tài khoản của người dùng khác.

# Lỗ hổng xác thực phát sinh như thế nào?

Phần lớn các lỗ hổng trong cơ chế xác thực xảy ra theo một trong hai cách:
* Cơ chế xác thực yếu vì không bảo vệ đầy đủ trước các cuộc tấn công brute-force.
* Lỗi logic hoặc mã nguồn kém chất lượng trong quá trình triển khai cho phép kẻ tấn công bỏ qua hoàn toàn cơ chế xác thực. Điều này đôi khi được gọi là “broken authentication” (xác thực bị phá vỡ).

Trong nhiều lĩnh vực phát triển web, lỗi logic có thể khiến website hoạt động không như mong đợi, điều này có thể hoặc không phải là vấn đề bảo mật. Tuy nhiên, vì xác thực đóng vai trò cực kỳ quan trọng đối với bảo mật, nên rất có khả năng logic xác thực bị lỗi sẽ làm lộ ra các vấn đề an ninh cho website.

# Tác động của lỗ hổng xác thực là gì?

Tác động của các lỗ hổng xác thực có thể rất nghiêm trọng. Nếu kẻ tấn công vượt qua được cơ chế xác thực hoặc brute-force để xâm nhập vào tài khoản của người dùng khác, chúng sẽ có quyền truy cập vào toàn bộ dữ liệu và chức năng mà tài khoản bị xâm phạm có. Nếu chúng có thể chiếm được một tài khoản có đặc quyền cao, chẳng hạn như quản trị viên hệ thống, chúng có thể giành quyền kiểm soát hoàn toàn toàn bộ ứng dụng và thậm chí có khả năng truy cập vào hạ tầng nội bộ.

Ngay cả khi chỉ xâm phạm một tài khoản có đặc quyền thấp, kẻ tấn công vẫn có thể truy cập vào những dữ liệu mà lẽ ra chúng không được phép xem, chẳng hạn như thông tin kinh doanh nhạy cảm. Ngay cả khi tài khoản đó không có quyền truy cập vào dữ liệu nhạy cảm nào, nó vẫn có thể cho phép kẻ tấn công truy cập vào các trang bổ sung, từ đó tạo ra thêm bề mặt tấn công. Thông thường, các cuộc tấn công nghiêm trọng không thể thực hiện từ các trang công khai, nhưng có thể thực hiện được từ các trang nội bộ.

# Lỗ hổng trong các cơ chế xác thực

Hệ thống xác thực của một website thường bao gồm nhiều cơ chế riêng biệt, nơi các lỗ hổng có thể xuất hiện. Một số lỗ hổng có thể áp dụng trong mọi bối cảnh này. Những lỗ hổng khác lại đặc thù hơn đối với chức năng cụ thể được cung cấp.

Chúng ta sẽ xem xét kỹ hơn một số lỗ hổng phổ biến nhất trong các lĩnh vực sau:
* [Lỗ hổng trong đăng nhập dựa trên mật khẩu](https://hackmd.io/@null1506/HkLQajtwbx)
* [Lỗ hổng trong xác thực đa yếu tố - multi factor](https://hackmd.io/@null1506/ryeB22FPbe)
* [Lỗ hổng trong các cơ chế xác thực khác](https://hackmd.io/@null1506/B1nCGpYDWl)

Một số lab yêu cầu bạn liệt kê (enumerate) tên người dùng và brute-force mật khẩu. Để hỗ trợ quá trình này, chúng tôi cung cấp một danh sách rút gọn các [usernames](https://portswigger.net/web-security/authentication/auth-lab-usernames) và [passwords](https://portswigger.net/web-security/authentication/auth-lab-passwords) gợi ý mà bạn nên sử dụng để giải các lab.

### Lỗ hổng trong cơ chế xác thực của bên thứ ba

Nếu bạn yêu thích việc khai thác các cơ chế xác thực và đã hoàn thành phần xác thực chính của chúng tôi, bạn có thể muốn thử các lab về xác thực OAuth.

> Read more
[OAuth authentication](https://hackmd.io/@null1506/Hy3eaAFvZe)

# Ngăn chặn tấn công vào cơ chế xác thực của chính bạn

Chúng tôi đã trình bày một số cách mà website có thể trở nên dễ bị tấn công do cách triển khai xác thực. Để giảm thiểu rủi ro các cuộc tấn công như vậy trên chính website của bạn, có một số nguyên tắc mà bạn nên luôn cố gắng tuân theo.

>Read more
[How to secure your authentication mechanisms](https://hackmd.io/@null1506/H1Sma25wbl)
