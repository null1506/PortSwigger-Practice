LINK: https://portswigger.net/web-security/authentication/password-based

# Lỗ hổng trong đăng nhập dựa trên mật khẩu

Đối với các website áp dụng quy trình đăng nhập dựa trên mật khẩu, người dùng có thể tự đăng ký tài khoản hoặc được quản trị viên cấp tài khoản. Tài khoản này được liên kết với một tên người dùng duy nhất và một mật khẩu bí mật, mà người dùng nhập vào biểu mẫu đăng nhập để tự xác thực.

Trong kịch bản này, việc họ biết mật khẩu bí mật được xem là bằng chứng đủ để chứng minh danh tính của người dùng. Điều này có nghĩa là bảo mật của website sẽ bị xâm phạm nếu kẻ tấn công có thể lấy được hoặc đoán được thông tin đăng nhập của một người dùng khác.

Điều này có thể đạt được theo nhiều cách khác nhau. Các phần sau sẽ chỉ ra cách kẻ tấn công có thể sử dụng các cuộc tấn công brute-force, cũng như một số điểm yếu trong cơ chế bảo vệ chống brute-force. Bạn cũng sẽ tìm hiểu về các lỗ hổng trong cơ chế xác thực HTTP basic (Như basic authentication .

# Brute-force attacks

Tấn công brute-force là khi kẻ tấn công sử dụng phương pháp thử và sai để đoán thông tin xác thực hợp lệ của người dùng. Các cuộc tấn công này thường được tự động hóa bằng cách sử dụng các danh sách từ (wordlist) chứa tên người dùng và mật khẩu. Việc tự động hóa quá trình này, đặc biệt khi sử dụng các công cụ chuyên dụng, có thể cho phép kẻ tấn công thực hiện một số lượng rất lớn các lần thử đăng nhập với tốc độ cao.

Brute-force không phải lúc nào cũng chỉ là đoán hoàn toàn ngẫu nhiên tên người dùng và mật khẩu. Bằng cách sử dụng thêm logic cơ bản hoặc kiến thức công khai, kẻ tấn công có thể tinh chỉnh các cuộc tấn công brute-force để đưa ra những phỏng đoán có cơ sở hơn nhiều. Điều này làm tăng đáng kể hiệu quả của các cuộc tấn công như vậy. Các website chỉ dựa vào đăng nhập bằng mật khẩu làm phương thức xác thực duy nhất có thể rất dễ bị tấn công nếu không triển khai cơ chế bảo vệ chống brute-force đầy đủ.

### Brute-forcing usernames

Tên người dùng đặc biệt dễ đoán nếu chúng tuân theo một mẫu dễ nhận biết, chẳng hạn như địa chỉ email. Ví dụ, rất phổ biến khi thấy thông tin đăng nhập doanh nghiệp ở định dạng `firstname.lastname@somecompany.com`. Tuy nhiên, ngay cả khi không có mẫu rõ ràng, đôi khi ngay cả các tài khoản có đặc quyền cao cũng được tạo với những tên người dùng dễ đoán như admin hoặc administrator.

Trong quá trình kiểm thử, hãy kiểm tra xem website có công khai các tên người dùng tiềm năng hay không. Ví dụ, bạn có thể truy cập hồ sơ người dùng mà không cần đăng nhập không? Ngay cả khi nội dung thực tế của hồ sơ bị ẩn, tên được sử dụng trong hồ sơ đôi khi trùng với tên đăng nhập. Bạn cũng nên kiểm tra các phản hồi HTTP để xem có địa chỉ email nào bị lộ hay không. Đôi khi, phản hồi có thể chứa địa chỉ email của người dùng có đặc quyền cao, chẳng hạn như quản trị viên hoặc bộ phận hỗ trợ IT.

### Brute-forcing passwords

Mật khẩu cũng có thể bị brute-force, với mức độ khó phụ thuộc vào độ mạnh của mật khẩu. Nhiều website áp dụng một dạng chính sách mật khẩu, buộc người dùng tạo mật khẩu có độ entropy cao, về mặt lý thuyết sẽ khó bị bẻ khóa chỉ bằng brute-force. Điều này thường bao gồm việc yêu cầu mật khẩu có:
* Số lượng ký tự tối thiểu
* Sự kết hợp giữa chữ thường và chữ hoa
* Ít nhất một ký tự đặc biệt

Tuy nhiên, mặc dù mật khẩu có entropy cao khó bị máy tính bẻ khóa, chúng ta có thể sử dụng hiểu biết cơ bản về hành vi con người để khai thác các lỗ hổng mà người dùng vô tình tạo ra trong hệ thống này. Thay vì tạo một mật khẩu mạnh với tổ hợp ký tự ngẫu nhiên, người dùng thường chọn một mật khẩu dễ nhớ rồi cố gắng “bẻ” nó cho phù hợp với chính sách mật khẩu. Ví dụ, nếu `mypassword` không được chấp nhận, người dùng có thể thử `Mypassword1!` hoặc `Myp4$$w0rd`.

Trong các trường hợp chính sách yêu cầu người dùng thay đổi mật khẩu định kỳ, người dùng cũng thường chỉ thực hiện những thay đổi nhỏ, dễ đoán đối với mật khẩu ưa thích của họ. Ví dụ, `Mypassword1!` trở thành `Mypassword1?` hoặc `Mypassword2!`.

Kiến thức về các thông tin xác thực có khả năng cao và các mẫu dễ đoán này có nghĩa là các cuộc tấn công brute-force thường có thể tinh vi và hiệu quả hơn nhiều so với việc chỉ thử mọi tổ hợp ký tự có thể.

### Username enumeration

Liệt kê username là khi kẻ tấn công có thể quan sát những thay đổi trong hành vi của website để xác định xem một username nhất định có hợp lệ hay không.

Username enumeration thường xảy ra trên trang đăng nhập, ví dụ khi bạn nhập một username hợp lệ nhưng mật khẩu sai, hoặc trên biểu mẫu đăng ký khi bạn nhập một username đã tồn tại. Điều này giúp giảm đáng kể thời gian và công sức cần thiết để brute-force đăng nhập vì kẻ tấn công có thể nhanh chóng tạo ra một danh sách rút gọn các tên người dùng hợp lệ.

Khi cố gắng brute-force một trang đăng nhập, bạn nên đặc biệt chú ý đến bất kỳ sự khác biệt nào trong:
* **Status codes**: Trong một cuộc tấn công brute-force, mã trạng thái HTTP trả về có khả năng sẽ giống nhau đối với phần lớn các lần đoán vì hầu hết các lần đoán đều sai. Nếu một lần đoán trả về mã trạng thái khác, đó là dấu hiệu mạnh cho thấy tên người dùng là đúng. Thực tiễn tốt nhất là website nên luôn trả về cùng một mã trạng thái bất kể kết quả, nhưng điều này không phải lúc nào cũng được tuân thủ.
* **Error messages**: Đôi khi thông báo lỗi trả về khác nhau tùy thuộc vào việc cả username VÀ password đều sai hay chỉ mật khẩu sai. Thực tiễn tốt nhất là website nên sử dụng thông báo chung giống hệt nhau trong cả hai trường hợp, nhưng đôi khi các lỗi đánh máy nhỏ vẫn xuất hiện. Chỉ một ký tự khác biệt cũng đủ làm cho hai thông báo trở nên khác nhau, ngay cả khi ký tự đó không hiển thị trên trang đã render.
* **Response times**: Nếu phần lớn các yêu cầu được xử lý với thời gian phản hồi tương tự nhau, thì những yêu cầu có độ lệch cho thấy có điều gì đó khác đang xảy ra phía sau. Đây là một dấu hiệu khác cho thấy username được đoán có thể là đúng. Ví dụ, website có thể chỉ kiểm tra mật khẩu nếu tên người dùng hợp lệ. Bước bổ sung này có thể làm tăng nhẹ thời gian phản hồi. Điều này có thể rất tinh vi, nhưng kẻ tấn công có thể làm cho độ trễ trở nên rõ ràng hơn bằng cách nhập một mật khẩu cực dài khiến website mất nhiều thời gian xử lý hơn.

#### LAB APPRENTICE
[Username enumeration via different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)

#### LAB PRACTITIONER
[Username enumeration via subtly different responses](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-subtly-different-responses)

#### LAB PRACTITIONER
[Username enumeration via response timing](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-response-timing)

# Cơ chế bảo vệ brute-force bị lỗi

Rất có khả năng một cuộc tấn công brute-force sẽ bao gồm nhiều lần đoán sai trước khi kẻ tấn công thành công trong việc xâm nhập tài khoản. Về mặt logic, cơ chế bảo vệ brute-force xoay quanh việc làm cho quá trình tự động hóa trở nên khó khăn nhất có thể và làm chậm tốc độ mà kẻ tấn công có thể thử đăng nhập. Hai cách phổ biến nhất để ngăn chặn tấn công brute-force là:
* Khóa tài khoản mà người dùng từ xa đang cố truy cập nếu họ thực hiện quá nhiều lần đăng nhập thất bại
* Chặn địa chỉ IP của người dùng từ xa nếu họ thực hiện quá nhiều lần đăng nhập trong một khoảng thời gian ngắn

Cả hai cách tiếp cận đều cung cấp mức độ bảo vệ nhất định, nhưng không cách nào là bất khả xâm phạm, đặc biệt nếu được triển khai với logic sai sót.

Ví dụ, đôi khi bạn có thể thấy IP của mình bị chặn nếu đăng nhập thất bại quá nhiều lần. Trong một số triển khai, bộ đếm số lần thất bại sẽ được đặt lại nếu chủ sở hữu IP đăng nhập thành công. Điều này có nghĩa là kẻ tấn công chỉ cần đăng nhập vào chính tài khoản của mình sau mỗi vài lần thử để ngăn giới hạn này bị kích hoạt.

Trong trường hợp này, chỉ cần chèn thông tin đăng nhập của chính mình vào danh sách mật khẩu ở các khoảng đều đặn là đủ để khiến cơ chế phòng thủ này gần như vô dụng.

#### LAB PRACTITIONER
[Broken brute-force protection, IP block](https://portswigger.net/web-security/authentication/password-based/lab-broken-bruteforce-protection-ip-block)

### Account locking

Một cách mà website cố gắng ngăn brute-force là hệ thống khóa tài khoản nếu đáp ứng một số tiêu chí đáng ngờ, thường là sau một số lần đăng nhập thất bại nhất định. Tương tự như lỗi đăng nhập thông thường, phản hồi từ máy chủ cho biết tài khoản bị khóa cũng có thể giúp kẻ tấn công liệt kê tên người dùng.

#### LAB PRACTITIONER
[Username enumeration via account lock](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-account-lock)

Khóa tài khoản cung cấp một mức độ bảo vệ nhất định chống lại brute-force nhắm mục tiêu vào một tài khoản cụ thể. Tuy nhiên, cách tiếp cận này không ngăn chặn đầy đủ các cuộc tấn công brute-force mà trong đó kẻ tấn công chỉ đơn giản cố gắng truy cập vào bất kỳ tài khoản ngẫu nhiên nào có thể.

Ví dụ, phương pháp sau có thể được sử dụng để vượt qua loại bảo vệ này:
1. Thiết lập danh sách các username ứng viên có khả năng hợp lệ. Điều này có thể thông qua username enumeration hoặc đơn giản dựa trên danh sách các username phổ biến.
2. Chọn một danh sách rất ngắn các mật khẩu mà bạn cho rằng ít nhất một người dùng có khả năng sử dụng. Điều quan trọng là số lượng mật khẩu bạn chọn không được vượt quá số lần đăng nhập cho phép. Ví dụ, nếu bạn xác định giới hạn là 3 lần thử, bạn cần chọn tối đa 3 mật khẩu để đoán.
3. Sử dụng công cụ như Burp Intruder, thử từng mật khẩu đã chọn với từng tên người dùng ứng viên. Bằng cách này, bạn có thể brute-force mọi tài khoản mà không kích hoạt cơ chế khóa tài khoản. Bạn chỉ cần một người dùng sử dụng một trong ba mật khẩu đó để xâm nhập thành công một tài khoản.

Khóa tài khoản cũng không bảo vệ được trước các cuộc tấn công credential stuffing. Điều này liên quan đến việc sử dụng một từ điển khổng lồ các cặp `username:password`, bao gồm các thông tin đăng nhập thật bị đánh cắp từ các vụ rò rỉ dữ liệu. Credential stuffing dựa trên thực tế rằng nhiều người sử dụng lại cùng một username và password trên nhiều website khác nhau, do đó có khả năng một số thông tin đăng nhập bị lộ trong từ điển cũng hợp lệ trên website mục tiêu. Khóa tài khoản không bảo vệ chống lại credential stuffing vì mỗi username chỉ bị thử một lần. Credential stuffing đặc biệt nguy hiểm vì đôi khi có thể khiến kẻ tấn công xâm nhập được nhiều tài khoản khác nhau chỉ với một cuộc tấn công tự động duy nhất.

### User rate limiting (Giới hạn tốc độ người dùng)

Một cách khác mà website cố gắng ngăn chặn brute-force là thông qua cơ chế giới hạn tốc độ người dùng. Trong trường hợp này, việc gửi quá nhiều yêu cầu đăng nhập trong một khoảng thời gian ngắn sẽ khiến địa chỉ IP của bạn bị chặn. Thông thường, có thể bỏ chặn IP bằng một trong các cách sau:
* Tự động sau khi một khoảng thời gian nhất định trôi qua
* Thủ công bởi quản trị viên
* Thủ công bởi người dùng sau khi hoàn thành thành công một CAPTCHA

Giới hạn tốc độ người dùng đôi khi được ưu tiên hơn khóa tài khoản vì ít bị ảnh hưởng bởi username enumeration và các cuộc tấn công từ chối dịch vụ. Tuy nhiên, nó vẫn không hoàn toàn an toàn. Như chúng ta đã thấy trong một lab trước đó, có nhiều cách để kẻ tấn công thao túng IP hiển thị của mình nhằm vượt qua việc bị chặn.

Vì giới hạn dựa trên tốc độ các HTTP request được gửi từ địa chỉ IP của người dùng, đôi khi cũng có thể vượt qua cơ chế phòng thủ này nếu bạn tìm ra cách đoán nhiều mật khẩu trong một request duy nhất.

#### LAB EXPERT
[Broken brute-force protection, multiple credentials per request](https://portswigger.net/web-security/authentication/password-based/lab-broken-brute-force-protection-multiple-credentials-per-request)

# HTTP basic authentication

Mặc dù khá cũ, nhưng do sự đơn giản và dễ triển khai tương đối, bạn vẫn có thể bắt gặp HTTP basic authentication được sử dụng. Trong HTTP basic authentication, client nhận một token xác thực từ máy chủ, được tạo bằng cách nối tên người dùng và mật khẩu, sau đó mã hóa chúng bằng Base64. Token này được lưu trữ và quản lý bởi trình duyệt, trình duyệt sẽ tự động thêm nó vào header Authorization của mọi request tiếp theo như sau:
```
Authorization: Basic base64(username:password)
```
Vì nhiều lý do, đây thường không được xem là phương thức xác thực an toàn. Thứ nhất, nó liên quan đến việc gửi lặp lại thông tin đăng nhập của người dùng trong mọi request. Trừ khi website cũng triển khai HSTS, thông tin đăng nhập của người dùng có thể bị thu thập trong một cuộc tấn công man-in-the-middle.

Ngoài ra, các triển khai HTTP basic authentication thường không hỗ trợ cơ chế bảo vệ chống brute-force. Vì token chỉ bao gồm các giá trị tĩnh, điều này có thể khiến nó dễ bị brute-force.

HTTP basic authentication cũng đặc biệt dễ bị tổn thương trước các khai thác liên quan đến session, đặc biệt là CSRF, mà bản thân nó không cung cấp cơ chế bảo vệ nào.

Trong một số trường hợp, việc khai thác HTTP basic authentication có lỗ hổng có thể chỉ cho phép kẻ tấn công truy cập vào một trang tưởng chừng không quan trọng. Tuy nhiên, ngoài việc cung cấp thêm bề mặt tấn công, các thông tin đăng nhập bị lộ theo cách này có thể được sử dụng lại trong các bối cảnh khác nhạy cảm hơn.
