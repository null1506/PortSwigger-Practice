LINK: https://portswigger.net/web-security/authentication/securing

# Cách bảo mật các cơ chế xác thực của bạn

Trong phần này, chúng ta sẽ nói về cách bạn có thể ngăn chặn một số lỗ hổng mà chúng ta đã thảo luận không xảy ra trong các cơ chế xác thực của mình.

Xác thực là một chủ đề phức tạp và, như chúng ta đã chứng minh, thật không may là các điểm yếu và sai sót rất dễ len lỏi vào. Việc liệt kê mọi biện pháp có thể áp dụng để bảo vệ website của riêng bạn rõ ràng là điều không thể. Tuy nhiên, có một số nguyên tắc chung mà bạn nên luôn tuân theo.

# Cẩn trọng với thông tin xác thực của người dùng

Ngay cả những cơ chế xác thực mạnh mẽ nhất cũng trở nên vô hiệu nếu bạn vô tình làm lộ một bộ thông tin đăng nhập hợp lệ cho kẻ tấn công. Điều hiển nhiên là bạn không bao giờ nên gửi bất kỳ dữ liệu đăng nhập nào qua các kết nối không được mã hóa. Mặc dù bạn có thể đã triển khai HTTPS cho các yêu cầu đăng nhập, hãy đảm bảo rằng bạn thực thi điều này bằng cách chuyển hướng mọi yêu cầu HTTP sang HTTPS.

Bạn cũng nên kiểm tra website của mình để đảm bảo rằng không có tên người dùng hoặc địa chỉ email nào bị tiết lộ thông qua các hồ sơ công khai hoặc bị phản hồi lại trong các phản hồi HTTP, chẳng hạn.

# Đừng trông cậy vào người dùng cho vấn đề bảo mật

Các biện pháp xác thực nghiêm ngặt thường yêu cầu người dùng phải thực hiện thêm một số thao tác. Bản chất con người khiến việc một số người dùng tìm cách giảm bớt công sức này gần như là điều không thể tránh khỏi. Vì vậy, bạn cần cưỡng chế hành vi an toàn ở bất cứ nơi nào có thể.

Ví dụ rõ ràng nhất là triển khai một chính sách mật khẩu hiệu quả. Một số chính sách truyền thống thất bại vì người dùng cố gắng nhét các mật khẩu dễ đoán của riêng họ vào khuôn khổ chính sách đó. Thay vào đó, có thể hiệu quả hơn nếu triển khai một công cụ kiểm tra mật khẩu đơn giản, cho phép người dùng thử nghiệm mật khẩu và cung cấp phản hồi về độ mạnh của chúng theo thời gian thực. Một ví dụ phổ biến là thư viện JavaScript zxcvbn, được phát triển bởi Dropbox. Bằng cách chỉ cho phép các mật khẩu được đánh giá cao bởi công cụ kiểm tra, bạn có thể thực thi việc sử dụng mật khẩu an toàn hiệu quả hơn so với các chính sách truyền thống.

# Ngăn chặn việc liệt kê tên người dùng (username enumeration)

Kẻ tấn công sẽ dễ dàng phá vỡ cơ chế xác thực của bạn hơn đáng kể nếu bạn tiết lộ rằng một người dùng tồn tại trong hệ thống. Thậm chí trong một số tình huống nhất định, do tính chất của website, việc biết rằng một cá nhân cụ thể có tài khoản cũng có thể là thông tin nhạy cảm.

Bất kể tên người dùng được thử có hợp lệ hay không, điều quan trọng là sử dụng các thông báo lỗi chung giống hệt nhau, và đảm bảo rằng chúng thực sự giống hệt nhau. Bạn nên luôn trả về cùng một mã trạng thái HTTP cho mỗi yêu cầu đăng nhập và cuối cùng, làm cho thời gian phản hồi trong các tình huống khác nhau khó phân biệt nhất có thể.

# Triển khai cơ chế chống brute-force mạnh mẽ

Với việc xây dựng một cuộc tấn công brute-force đơn giản đến mức nào, điều tối quan trọng là bạn phải thực hiện các bước để ngăn chặn, hoặc ít nhất là làm gián đoạn, mọi nỗ lực brute-force đăng nhập.

Một trong những phương pháp hiệu quả hơn là triển khai giới hạn tốc độ người dùng nghiêm ngặt dựa trên địa chỉ IP. Điều này nên bao gồm các biện pháp để ngăn chặn kẻ tấn công thao túng địa chỉ IP hiển thị của chúng. Lý tưởng nhất, bạn nên yêu cầu người dùng hoàn thành một bài kiểm tra CAPTCHA với mỗi lần đăng nhập sau khi vượt quá một ngưỡng nhất định.

Hãy nhớ rằng điều này không đảm bảo loại bỏ hoàn toàn mối đe dọa brute-force. Tuy nhiên, việc khiến quá trình này trở nên tốn công và mang tính thủ công nhất có thể sẽ làm tăng khả năng bất kỳ kẻ tấn công nào cũng bỏ cuộc và đi tìm mục tiêu dễ dàng hơn.

# Triple-check logic xác minh của bạn

Như đã được minh họa trong các lab của chúng tôi, các lỗi logic đơn giản rất dễ xuất hiện trong mã nguồn và trong trường hợp xác thực, chúng có thể dẫn đến việc xâm phạm hoàn toàn website và người dùng của bạn. Việc rà soát kỹ lưỡng mọi logic xác minh hoặc xác thực để loại bỏ sai sót là chìa khóa tuyệt đối cho một cơ chế xác thực vững chắc. Một cơ chế kiểm tra có thể bị vượt qua thì rốt cuộc cũng không khá hơn là không có kiểm tra.

# Đừng quên các chức năng bổ trợ

Đừng chỉ tập trung vào các trang đăng nhập chính mà bỏ qua các chức năng bổ sung liên quan đến xác thực. Điều này đặc biệt quan trọng trong những trường hợp kẻ tấn công có thể tự do đăng ký tài khoản của riêng mình và khám phá các chức năng này. Hãy nhớ rằng chức năng đặt lại hoặc thay đổi mật khẩu cũng là một bề mặt tấn công hợp lệ giống như cơ chế đăng nhập chính và do đó, phải được bảo vệ vững chắc tương đương.

# Triển khai xác thực đa yếu tố đúng cách

Mặc dù xác thực đa yếu tố có thể không thực tế đối với mọi website, nhưng nếu được triển khai đúng cách, nó an toàn hơn nhiều so với chỉ sử dụng mật khẩu. Hãy nhớ rằng việc xác minh nhiều lần cùng một yếu tố không phải là xác thực đa yếu tố thực sự. Gửi mã xác minh qua email về cơ bản chỉ là một hình thức xác thực một yếu tố kéo dài hơn.

2FA dựa trên SMS về mặt kỹ thuật xác minh hai yếu tố (thứ bạn biết và thứ bạn có). Tuy nhiên, khả năng bị lạm dụng thông qua các hình thức như hoán đổi SIM (SIM swapping), chẳng hạn, khiến hệ thống này có thể không đáng tin cậy.

Lý tưởng nhất, 2FA nên được triển khai bằng một thiết bị hoặc ứng dụng chuyên dụng tạo mã xác minh trực tiếp. Vì được xây dựng chuyên biệt cho mục đích bảo mật, chúng thường an toàn hơn.

Cuối cùng, cũng như với logic xác thực chính, hãy đảm bảo rằng logic trong các bước kiểm tra 2FA của bạn là chặt chẽ để không thể bị vượt qua một cách dễ dàng.
