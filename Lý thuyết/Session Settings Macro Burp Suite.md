LINK: https://portswigger.net/burp/documentation/desktop/settings/sessions#macros

# Sessions settings

Last updated: February 6, 2026
Read time: 6 Minutes

Phần cài đặt **Sessions** cho phép bạn cấu hình chức năng xử lý phiên (session handling) của Burp Suite. Bạn có thể cấu hình các nội dung sau:
* Các quy tắc xử lý phiên (Session handling rules).
* Cookie jar.
* Macros.

# Tổng quan về xử lý phiên

Khi kiểm thử ứng dụng web, bạn có thể gặp phải các thách thức liên quan đến việc xử lý phiên và trạng thái của ứng dụng. Ví dụ:
* Ứng dụng có thể chấm dứt phiên kiểm thử, có thể do cơ chế phòng vệ hoặc vì các lý do khác. Khi đó, các phiên cần được khôi phục trước khi bạn có thể gửi các requests tiếp theo.
* Một số chức năng có thể yêu cầu các token thay đổi trong mỗi request nhằm ngăn chặn các cuộc tấn công giả mạo request (request forgery).
* Một số chức năng có thể yêu cầu bạn thực hiện một chuỗi các request phụ để đưa ứng dụng vào trạng thái phù hợp nhằm chấp nhận request mà bạn cần kiểm thử.

Chức năng xử lý phiên của Burp cho phép bạn cấu hình hệ thống để xử lý các thách thức liên quan đến phiên ở chế độ nền, giúp bạn tiếp tục quá trình kiểm thử mà không bị gián đoạn.

# Session handling rules (Các quy tắc xử lý phiên)

Các quy tắc xử lý phiên của Burp cho phép bạn kiểm soát chi tiết cách Burp xử lý cơ chế phiên của mục tiêu và các chức năng liên quan.

Mỗi quy tắc có hai phần:
* **Scope (phạm vi)** xác định các công cụ, URL và tham số mà quy tắc áp dụng.
* **Actions (hành động)** được thực hiện khi quy tắc được áp dụng cho một request.

Mỗi khi Burp thực hiện một request gửi đi, nó sẽ xác định những quy tắc nào đã được định nghĩa và phù hợp với request đó, sau đó thực hiện tất cả các hành động liên quan theo thứ tự.

> **Note**
Burp Scanner tự động xử lý phiên trong quá trình crawling và crawl-driven auditing. Burp không áp dụng các quy tắc xử lý phiên cho các request được thực hiện bởi các lần quét này, ngoại trừ các quy tắc chỉ chứa action **Set a specific cookie or parameter value** và/hoặc **Invoke a Burp extension**.

Bằng cách tạo nhiều quy tắc, bạn có thể định nghĩa một hệ thống phân cấp hành vi mà Burp sẽ áp dụng cho các ứng dụng và chức năng khác nhau.

Ví dụ, bạn có thể định nghĩa các quy tắc sau cho một bài kiểm thử cụ thể:
* Với tất cả các requests, thêm cookie từ cookie jar của Burp.
* Với các requests tới một domain cụ thể, xác thực rằng phiên hiện tại với ứng dụng đó vẫn còn hoạt động. Nếu phiên không còn hoạt động, chạy một macro để đăng nhập lại vào ứng dụng và cập nhật cookie jar với session token mới.
* Với các requests tới một URL cụ thể chứa tham số `__csrftoken`, chạy một macro để lấy giá trị `__csrftoken` hợp lệ và sử dụng giá trị này khi gửi request.

> **More information**
Để biết thêm chi tiết về cách cấu hình các quy tắc xử lý phiên, xem tài liệu về [Session handling rule editor](https://portswigger.net/burp/documentation/desktop/settings/sessions/session-handling-rules) documentation.

### Session handling tracer

Trình theo dõi xử lý phiên (session handling tracer) có thể hỗ trợ bạn trong việc khắc phục sự cố các cấu hình xử lý phiên (session handling) của mình. Để xem tracer, nhấp vào **Open sessions tracer**.

Tracer hiển thị danh sách mọi request đã được xử lý bởi chức năng xử lý phiên (tức là những request mà ít nhất một quy tắc phiên (session rule) đã được áp dụng). Với mỗi request được xử lý, tracer hiển thị trình tự các quy tắc và hành động đã được thực hiện. Nó cũng hiển thị các thay đổi cụ thể được áp dụng lên request hiện tại tại mỗi bước trong trình tự đó. Thông tin này giúp bạn kiểm tra xem cấu hình quy tắc hiện tại có đạt được kết quả mong muốn hay không.

> **Note**
Session handling tracer sẽ làm tiêu tốn thêm tài nguyên xử lý và lưu trữ đối với tất cả các HTTP request bị ảnh hưởng. Chúng tôi khuyến nghị bạn chỉ nên sử dụng tracer khi cần tìm và khắc phục các lỗi liên quan đến các quy tắc xử lý phiên (session handling rules)."

### Session handling rules trong các công cụ của Burp

Các quy tắc xử lý phiên của Burp tương tác với các chức năng khác của Burp:
* Có một quy tắc xử lý phiên mặc định cập nhật các request do Scanner thực hiện bằng cookie từ cookie jar của Burp. Quy tắc này không áp dụng khi Scanner tự quản lý phiên trong quá trình crawling và crawl-driven auditing. Bạn có thể vô hiệu hóa quy tắc này nếu cần.
* Nếu các quy tắc xử lý phiên sửa đổi một request trước khi nó được gửi đi (ví dụ: để cập nhật cookie hoặc tham số khác), Intruder và Repeater sẽ hiển thị request cuối cùng đã được cập nhật. Tuy nhiên, các yêu cầu được hiển thị trong các vấn đề (issues) do Scanner báo cáo sẽ được hiển thị dưới dạng request gốc (base request). Điều này cho phép bạn so sánh request đã được sửa đổi với request cơ sở. Để xem request cuối cùng của một scan issue, như đã được sửa đổi bởi session handler, hãy gửi request đó tới Burp Repeater và thực hiện lại từ đó. Lưu ý rằng bạn phải có cùng các quy tắc xử lý phiên cho cả Repeater và Scanner để quy trình này hoạt động chính xác.
* Khi Scanner hoặc Intruder thực hiện một request thao túng (tức thay đổi giá trị) cookie hoặc tham số, mà giá trị hay tham số này vốn bị ảnh hưởng bởi một hành động xử lý phiên, hành động xử lý phiên sẽ không được áp dụng cho request đó. Điều này nhằm tránh gây nhiễu cho tiến trình kiểm thử đang được thực hiện. 
Ví dụ, giả sử bạn đang sử dụng Intruder để fuzz tất cả các tham số trong một request và bạn đã cấu hình một quy tắc xử lý phiên để tự động cập nhật cookie `sessid` trong request đó. Trong trường hợp này, cookie `sessid` vẫn sẽ được cập nhật bình thường khi Intruder đang fuzz các tham số khác. Tuy nhiên, khi Intruder tiến hành fuzz chính cái cookie `sessid` đó, quy tắc xử lý phiên sẽ tạm dừng và Burp sẽ gửi chuỗi payload của Intruder làm giá trị cho `sessid` (thay vì ghi đè nó bằng một giá trị session mới).
![image](https://hackmd.io/_uploads/By4LLLiD-l.png)
![image](https://hackmd.io/_uploads/SkWv8IsDZl.png)

Phần cài đặt Session handling rules là cài đặt theo project. Chúng chỉ áp dụng cho project hiện tại.

# Cookie jar

Cookie jar của Burp lưu trữ tất cả các cookie được các website bạn truy cập phát hành. Cookie jar được chia sẻ giữa tất cả các tools của Burp.

Các quy tắc xử lý phiên và macro có thể sử dụng cookie jar để tự động cập nhật các request gửi đi với cookie.

Theo mặc định, cookie jar được cập nhật dựa trên lưu lượng từ Proxy. Tuy nhiên, bạn có thể cấu hình cookie jar để theo dõi bất kỳ công cụ nào sau đây nhằm cập nhật cookie:
* Proxy.
* Intruder.
* Scanner.
* Sequencer.
* Repeater.
* Extensions.

Trong trường hợp của Proxy, Burp cũng kiểm tra các request đến từ trình duyệt. Điều này hữu ích khi một ứng dụng đã thiết lập một cookie lâu dài tồn tại trong trình duyệt của Burp và cookie này cần thiết để xử lý phiên của bạn. Việc để Burp cập nhật cookie jar dựa trên các request đi qua Proxy đảm bảo rằng tất cả các cookie cần thiết được thêm vào cookie jar ngay cả khi ứng dụng không cập nhật giá trị cookie trong quá trình bạn truy cập.

Cookie jar tuân theo phạm vi domain và path của cookie.

> **Note**
Các lần crawl không cập nhật cookie được lưu trong cookie jar.

### Quản lý cookie jar

Để quản lý nội dung của cookie jar, nhấp vào **Open cookie jar**. Bạn có thể chỉnh sửa cookie thủ công, xóa cookie khỏi jar hoặc xóa toàn bộ jar.

Phần cài đặt **Cookie jar** sẽ được cài đặt theo project. Chúng chỉ áp dụng cho project hiện tại.

# Macros

Phần cài đặt Macros cho phép bạn tạo và quản lý các macro mà Burp có thể sử dụng trong quá trình kiểm thử.

Một macro là một chuỗi định nghĩa sẵn gồm một hoặc nhiều request. Bạn có thể sử dụng macro trong các quy tắc xử lý phiên để thực hiện nhiều tác vụ khác nhau, chẳng hạn:
* Truy cập một trang của ứng dụng (chẳng hạn như trang chủ của người dùng) để kiểm tra xem phiên làm việc hiện tại còn hiệu lực hay không.
* Thực hiện đăng nhập để lấy một phiên làm việc hợp lệ mới.
* Lấy mã token hoặc nonce để sử dụng làm tham số trong một request khác.
* Khi bạn quét hoặc fuzz một request trong một quy trình nhiều bước, một macro có thể thực hiện bất kỳ request cần thiết nào để đưa ứng dụng vào trạng thái sẵn sàng chấp nhận request mục tiêu đó.
* Trong một quy trình nhiều bước, một macro có thể hoàn tất các bước còn lại của quy trình sau khi request "tấn công" được gửi đi. Nó có thể xác nhận hành động đã được thực hiện thành công hoặc kết thúc quy trình đó.

Ngoài chuỗi các request, mỗi macro còn chỉ định cách xử lý cookie và tham số trong chuỗi, cũng như các mối phụ thuộc giữa các thành phần.

Bạn có thể thêm macro mới bằng cách nhấp vào **Add** để mở hộp thoại **Macro Editor**.

Bạn cũng có thể chỉnh sửa các macro hiện có hoặc thay đổi vị trí của chúng trong danh sách.

> More information
For more details on recording macros, see the [Macro Editor](https://portswigger.net/burp/documentation/desktop/settings/sessions/macros) help.

Phần cài đặt **Macros** sẽ được cài đặt theo project. Chúng chỉ áp dụng cho project hiện tại.
