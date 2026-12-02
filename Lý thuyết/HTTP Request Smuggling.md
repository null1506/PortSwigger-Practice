>HTTP Request Smuggling
>---

Nếu chỉ dựng một web server lên thôi --> sẽ ko bị lỗ hổng này. Lỗ hổng này chỉ xảy ra khi có HTTP Proxy và Load Balancer

**I. Remind HTTP Protocol**
**1. HTTP/1.1**
**Một số tính năng hữu ích trong HTTP/1.1:**
- Content Length (Độ dài body)
Nếu khai báo body ít hơn Content-Length -->Nó sẽ đợi
Néu khai báo body nhiều hơn Content-Length --> Nó làm gì ta sẽ ko biết (có thể là ko xử lý hoặc làm gì đó khác)
- Chunked Queries and Responses (Chunked --> cắt từng khối)
- Keep Alive (1 tính năng của HTTP/1.1)
- Pipelined Queries
**2. Content-Length (CL)**
```
POST /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/1.22 (compatible; MSIE 2.0; Windows 95)
Cookie: nam=value
Content-Type: application/x-www-form-urlencoded
Content-Length: 36

name=Hazy&organization=CookieHanhoan\r\n (luôn phải có \r\n ở cuối cùng để thông báo cho Web Server đã kết thúc phần Request)
<---------------------------------->
               36 byte
```
- Web Server sẽ nhận một Content Length để xác định độ dài của Body. Và nó dựa vào `\r\n` để xác định
- Thực hành và quan sát (HTTP Request Content-Length)
Hãy chỉnh sửa lại `client.py` để quan sát các hiện tượng:
**Dữ liệu ít hơn Content-Length**: Hệ thống sẽ bị treo vì nó phải đợi đủ số lượng dữ liệu được khai báo theo Content-Length
**Dữ liệu nhiều hơn Content-Length**: Chỉ xử lý số byte đúng với Content-Length và thông báo phần dữ liệu dư thừa
**Dữ liệu khớp với Content-Legnth**: Trả về dữ liệu đầy đủ và thông báo thành công
**3. Transfer-Encoding (TE)**
```
POST /index.html HTTP/1.1
Host: www.example.com
User-Agent: Mozilla/1.22 (compatible; MSIE 2.0; Windows 95)
Cookie: name=value
Content-Type: application/x-www/form-urlencoded
Transfer-Encoding: chunked

9\r\n          // kích thước của chunk đầu tiên, viết dưới dạng Hex | chunk đầu tiên
name=Hazy\r\n  // 9 byte dữ liệu                                    |
1A\r\n         // 1A = 26 Bytes                   |
organization=CookieHanHoan\r\n                    | chunk thứ hai
0\r\n          //Kết thúc chunk (chunked payload) | chunk ( block thú 3)
```
- Web Server, ngoài định nghĩa Content-Length, chúng ta có thể khai báo là bao nhiêu block, và mỗi block đó được gọi là một chunk --> Transfer-Encoding
- Syntax định nghĩa gửi theo trunk
- Bắt đầu 1 Chunk: Kích thước 1 Chunk
- Dòng tiếp theo sẽ là nội dung của Chunk đó
- Cứ như vậy cho đến khi kết thúc Chunk -> dùng 0 để kết thúc Chunk
- Thực hành & quan sát (HTTP Request Transfer Encoding)
Hãy chỉnh sửa lại `client.py` để quan sát các hiện tượng:
Gửi 1 HTTP Request `Transfer-Encoding:chunked`
**Không hợp lệ, do không có Chunk 0**
**Request hợp lệ, mỗi chunk được khai báo đúng định dạng. Chunk cuối cùng phải có kích thước 0 để đánh dấu kết thúc**
**4. Keep Alive**
- Bản chất HTTP là TCP Connection
- Khi một request được gửi đi, thì nhiệm vụ đầu tiên là cần phải mở TCP Connection. 
- Mở TCP Connection cần bắt tay 3 bước, và khi dùng xong nó sẽ tự động đóng lại
- Giả sử trang web sử dụng phiên bản HTTP/1.0, mà nó có 56365 bức ảnh, tương đương nó sẽ phải mở 56365 TCP Connection, và nó sẽ risk? đến cái tổng số lượng port ở local, dẫn tới việc nó ko thể nào dùng thêm được nữa. Và mỗi lần đóng mở TCP Connection, nó mất quá trình bắt tay 3 bước lúc mở và 4 bước lúc đóng -> Mất thời gian
- Keep Alive là 1 header trên web server, Cho phép ko tự động đóng TCP Connection, Request và Responses được thực hiện tuần tự, ko đồng thời (bởi vì nếu truyền cùng lúc thì sẽ ko biết được Response nào của Request nào)
![image](https://hackmd.io/_uploads/By9p1eVYge.png)

*** Bật Keep-Alive**
Web Server sẽ cho phép nhiều HTTP Request xử lý trên một TCP Connection
```
Access-Control-Allow-Credetials: true
Access-Control-Allow-Methods: POST, GET, OPTIONS, DELETE, PUT
Cache-Control: s-maxage=86400, max-age=3, must-revalidate
Connection: keep-alive, Keep-Alive
Content-Encoding: gzip
Content-Length: 555
Content-Type: text/html; charset=UTF-8
Date: Mon, 04 Nov 2019 11:59:33 GMT
Expires: Thu, 01 Jan 1970 00:00:00 HMT
Keep-Alive: timeout=5, max=100
```
*** Tắt Keep Alive**
- Mỗi HTTP Request sẽ được xử lý trên 1 TCP Connection riêng biệt
- Kết nối TCP này sẽ đóng ngay lập tức khi HTTP Request được xử lý xong

*** HTTP Response sẽ nói cho bạn biết:**
`Keep-Alive: timeout=5, max=100`
- Trong 5s ko có Request nào gửi tới thì sẽ đóng kết nối
- Tối đa 100 Requests/1 TCP Connection
*** So sánh 3 phiên bản HTTP: **
- HTTP/1.0 (là ASCII protocol - có thể nhìn thấy req và res bằng mắt thường)
`Keep-Alive` không được thiết lập mặc định ở HTTP/1.0
Khi muốn sử dụng `Keep-Alive` ở HTTP/1.0, phải sử dụng header `Connection:Keep-Alive` để yêu cầu Server giữ TCP Connection được mở
- HTTP/1.1
`Keep-Alive` được bật mặc định trong HTTP/1.1
- HTTP/2.0 (là Binary)
HTTP/2 sử dụng một kết nối duy nhất để xử lý nhiều luồng song song
![image](https://hackmd.io/_uploads/S1n-teEFxg.png)
**5. Pipelined**
![image](https://hackmd.io/_uploads/SJxWog4tgx.png)
- **Client gửi nhiều HTTP Request liên tiếp** trên một TCP Connection mà **ko cần đợi Responses** phản hồi từ server cho từng Request
- Các HTTP Request được gửi tuần tự và server trả lời cũng tuần tự theo FIFO
- Vấn đề Head-of-line blocking (HoL Blocking):
Do Response cho Client tuần tự theo FIFO của Request. Nếu một trong những Response bị chậm, sẽ làm chậm hoặc gián đoạn toàn bộ luồng xử lý phía sau
Nếu tất cả các request có thời gian xử lý gần giống nhau, thì response sẽ lần lượt trả đúng thứ tự → không sao.
Nhưng nếu 1 request bị chậm (ví dụ /a.jpg nằm trên ổ cứng, mất 2s mới đọc ra), còn /b.jpg và /c.jpg xử lý rất nhanh (0.1s), thì server vẫn phải chờ gửi xong Response 1 mới được gửi Response 2 và 3.
![image](https://hackmd.io/_uploads/HyHMfbVtll.png)

- Trình duyệt hiện đại (như Chrome, Firefox) đã tắt Pipelining vì vấn đề **Head-of-line blocking**

**II. HTTP Proxy & Load Balancer**
- Proxy là thành phần đứng ở giữa làm nhiệm vụ forward nguyên bản thông tin yêu cầu về cho server
- Web server nào cũng có thể cấu hình để trở thành 1 proxy được
![image](https://hackmd.io/_uploads/SJdndbNYee.png)

III. HTTP Request Smuggling
IV. HTTP/2 Downgrading (Hạ cấp xuống phiên bản 1)
V. Tìm kiếm HTTP Request Smuggling
VI. Mức độ ảnh hưởng

