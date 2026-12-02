LINK: https://portswigger.net/web-security/oauth

# Lỗ hổng xác thực OAuth 2.0

Khi duyệt web, gần như chắc chắn bạn đã từng gặp các trang cho phép đăng nhập bằng tài khoản mạng xã hội. Rất có thể tính năng này được xây dựng dựa trên framework OAuth 2.0 phổ biến. OAuth 2.0 đặc biệt hấp dẫn đối với kẻ tấn công vì nó vừa cực kỳ phổ biến vừa vốn dễ mắc lỗi trong quá trình triển khai. Điều này có thể dẫn đến nhiều lỗ hổng, cho phép kẻ tấn công lấy được dữ liệu nhạy cảm của người dùng và thậm chí có thể bỏ qua cơ chế xác thực hoàn toàn.

Trong phần này, chúng tôi sẽ hướng dẫn bạn cách xác định và khai thác một số [lỗ hổng phổ biến trong cơ chế xác thực OAuth 2.0](https://portswigger.net/web-security/oauth#exploiting-oauth-authentication-vulnerabilities). Đừng lo nếu bạn chưa quá quen thuộc với xác thực OAuth — chúng tôi đã cung cấp đầy đủ thông tin nền tảng để giúp bạn hiểu các khái niệm quan trọng cần thiết. Chúng tôi cũng sẽ khám phá một số [lỗ hổng trong OpenID Connect extension của OAuth](https://portswigger.net/web-security/oauth/openid#openid-connect-vulnerabilities). Cuối cùng, chúng tôi cung cấp hướng dẫn về cách bảo vệ ứng dụng của bạn trước các loại tấn công này.

Chủ đề này được biên soạn với sự hợp tác của PortSwigger Research, cùng với bài nghiên cứu [Hidden OAuth Attack Vectors](https://portswigger.net/research/hidden-oauth-attack-vectors).

![image](https://hackmd.io/_uploads/SJEKaRKPWx.png)
Firgure. 1-1. OAuth infographic

>**Labs**
Nếu bạn đã quen với các khái niệm cơ bản về lỗ hổng OAuth và chỉ muốn thực hành khai thác trên các mục tiêu thực tế được thiết kế có chủ đích để dễ bị tấn công, bạn có thể truy cập tất cả các lab trong chủ đề này tại liên kết dưới đây.
[View all OAuth labs](https://portswigger.net/web-security/all-labs#oauth-authentication)

# OAuth là gì?

OAuth là một framework ủy quyền (authorization) được sử dụng rộng rãi, cho phép website và ứng dụng web yêu cầu quyền truy cập hạn chế vào tài khoản của người dùng trên một ứng dụng khác. Quan trọng là OAuth cho phép người dùng cấp quyền truy cập này mà không cần tiết lộ thông tin đăng nhập của họ cho ứng dụng yêu cầu. Điều này có nghĩa là người dùng có thể tinh chỉnh dữ liệu họ muốn chia sẻ thay vì phải trao toàn quyền kiểm soát tài khoản của mình cho bên thứ ba.

Quy trình OAuth cơ bản được sử dụng rộng rãi để tích hợp các chức năng của bên thứ ba (như Google, Facebook), mà các chức năng này vốn yêu cầu quyền truy cập vào một số dữ liệu nhất định từ tài khoản của người dùng. Ví dụ: một ứng dụng có thể sử dụng OAuth để yêu cầu quyền truy cập vào danh sách danh bạ email của bạn nhằm gợi ý những người để kết nối. Tuy nhiên, cơ chế tương tự này cũng được sử dụng để cung cấp các dịch vụ xác thực bên thứ ba, cho phép người dùng đăng nhập bằng tài khoản mà họ đã có ở một trang web khác. 
(Cơ chế OAuth vốn dĩ sinh ra để Ủy quyền (Bạn cho phép ứng dụng Tinder truy cập vào danh sách bạn bè trên Facebook của bạn.). Nhưng vì nó quá tiện lợi, người ta đã "mượn" chính cơ chế đó để làm việc Xác thực (Bạn nhấn nút "Đăng nhập bằng Facebook" trên trang Pinterest. Thay vì Pinterest hỏi mật khẩu của bạn, nó hỏi Facebook: "Người này là ai?" -  tức nó truy cập vào thông tin của bạn trên facebook).)

![image](https://hackmd.io/_uploads/ryW9UWcwWe.png)

>**Note**
Mặc dù OAuth 2.0 là tiêu chuẩn hiện tại, một số website vẫn sử dụng phiên bản cũ 1a. OAuth 2.0 được viết lại hoàn toàn thay vì phát triển trực tiếp từ OAuth 1.0, do đó hai phiên bản rất khác nhau. Trong tài liệu này, thuật ngữ “OAuth” chỉ đề cập đến OAuth 2.0.

# OAuth 2.0 hoạt động như thế nào?

OAuth 2.0 ban đầu được phát triển như một cách chia sẻ quyền truy cập vào dữ liệu cụ thể giữa các ứng dụng. Nó hoạt động bằng cách xác định một chuỗi tương tác giữa ba bên riêng biệt: ứng dụng khách (client application), chủ sở hữu tài nguyên (resource owner) và nhà cung cấp dịch vụ OAuth (OAuth service provider).
* **Client application** - Website hoặc ứng dụng web muốn truy cập dữ liệu của người dùng.
* **Resource owner** - Người dùng có dữ liệu mà ứng dụng khách muốn truy cập.
* **OAuth service provider** - Website hoặc ứng dụng kiểm soát dữ liệu của người dùng và quyền truy cập vào dữ liệu đó. Chúng hỗ trợ OAuth bằng cách cung cấp API để tương tác với authorization server và resource server

Có nhiều cách khác nhau để triển khai quy trình OAuth thực tế. Chúng được gọi là các “flow” hoặc “grant type”. Trong chủ đề này, chúng tôi tập trung vào “authorization code” và “implicit” vì đây là hai loại phổ biến nhất. Nhìn chung, cả hai đều bao gồm các bước sau:
1. **Yêu cầu quyền truy cập**: Ứng dụng khách yêu cầu quyền truy cập vào một phần dữ liệu của người dùng, chỉ định loại grant và phạm vi truy cập (loại quyền truy cập) mong muốn.
2. **Sự đồng ý của người dùng**: Người dùng được yêu cầu đăng nhập vào dịch vụ OAuth và đồng ý cấp quyền truy cập.
3. **Cấp Access Token:** Ứng dụng khách nhận được một access token duy nhất chứng minh rằng họ được người dùng cho phép truy cập dữ liệu yêu cầu. Cách thức nhận token phụ thuộc vào grant type.
4. **Truy cập dữ liệu**: Ứng dụng khách sử dụng access token này để gọi API và lấy dữ liệu từ resource server.

Trước khi tìm hiểu cách OAuth được dùng cho xác thực, bạn cần hiểu rõ quy trình cơ bản này. Nếu bạn hoàn toàn mới với OAuth, chúng tôi khuyên bạn nên tìm hiểu chi tiết về cả hai grant type trước khi đọc tiếp.

> Read more
[OAuth grant types](https://portswigger.net/web-security/oauth/grant-types)

### Xác thực OAuth

Mặc dù ban đầu không được thiết kế cho mục đích này, OAuth đã phát triển thành một phương thức xác thực người dùng. Ví dụ, bạn có thể quen thuộc với tùy chọn đăng nhập bằng tài khoản mạng xã hội thay vì đăng ký tài khoản mới. Khi thấy tùy chọn này, nhiều khả năng nó được xây dựng trên OAuth 2.0.

Đối với cơ chế xác thực OAuth, flow cơ bản gần như giữ nguyên; khác biệt chính là cách ứng dụng khách sử dụng dữ liệu nhận được. Từ góc nhìn người dùng cuối, kết quả tương tự cơ chế SSO dựa trên SAML. Trong tài liệu này, chúng tôi chỉ tập trung vào các lỗ hổng trong kịch bản SSO này.

Xác thực OAuth thường được triển khai như sau:
1. Người dùng chọn đăng nhập bằng tài khoản mạng xã hội. Ứng dụng khách dùng dịch vụ OAuth của mạng xã hội để yêu cầu truy cập một số dữ liệu định danh người dùng, ví dụ địa chỉ email.
2. Sau khi nhận access token, ứng dụng khách yêu cầu dữ liệu từ resource server, thường qua endpoint `/userinfo`.
3. Khi nhận được dữ liệu, ứng dụng khách sử dụng nó thay cho username để đăng nhập người dùng. Access token thường được dùng thay cho mật khẩu truyền thống.

Bạn có thể xem ví dụ trong lab sau bằng cách chọn “Log in with social media” và phân tích lưu lượng qua Burp. Có thể đăng nhập bằng `wiener:peter`. Lưu ý: triển khai này cố ý có lỗ hổng - we'll teach you how to exploit this later.

#### LAB APPRENTICE
[Authentication bypass via OAuth implicit flow](https://portswigger.net/web-security/oauth/lab-oauth-authentication-bypass-via-oauth-implicit-flow)

# Lỗ hổng OAuth authentication phát sinh như thế nào?

Lỗ hổng xác thực OAuth phát sinh một phần do đặc tả OAuth tương đối mơ hồ và linh hoạt ngay từ thiết kế. Mặc dù có một số thành phần bắt buộc để đảm bảo chức năng cơ bản của từng grant type, nhưng phần lớn việc triển khai là hoàn toàn tùy chọn. Điều này bao gồm nhiều thiết lập cấu hình cần thiết để bảo vệ dữ liệu người dùng. Nói ngắn gọn, có rất nhiều cơ hội để những thực hành kém an toàn len lỏi vào.

Một vấn đề quan trọng khác của OAuth là việc thiếu các cơ chế bảo mật tích hợp sẵn. Tính bảo mật gần như phụ thuộc hoàn toàn vào việc nhà phát triển sử dụng đúng tổ hợp các tùy chọn cấu hình và tự triển khai thêm các biện pháp bảo mật bổ sung, chẳng hạn như kiểm tra đầu vào chặt chẽ. Như bạn có thể thấy, có rất nhiều yếu tố cần nắm và việc triển khai sai là điều khá dễ xảy ra nếu bạn chưa có nhiều kinh nghiệm với OAuth.

Tùy thuộc vào grant type được sử dụng, dữ liệu cực kỳ nhạy cảm cũng có thể được gửi qua trình duyệt, điều này tạo ra nhiều cơ hội để kẻ tấn công chặn bắt.

# Nhận diện OAuth authentication

Việc nhận biết một ứng dụng có đang sử dụng xác thực OAuth hay không tương đối đơn giản. Nếu bạn thấy tùy chọn đăng nhập bằng tài khoản từ một website khác, đây là dấu hiệu mạnh cho thấy OAuth đang được sử dụng.

Cách đáng tin cậy nhất để xác định xác thực OAuth là chuyển lưu lượng truy cập của bạn qua Burp và kiểm tra các thông điệp HTTP tương ứng khi sử dụng tùy chọn đăng nhập này. Bất kể đang sử dụng loại grant OAuth nào, request đầu tiên của flow luôn là một request tới endpoint `/authorization`, chứa một số tham số truy vấn được sử dụng riêng cho OAuth. Đặc biệt, hãy chú ý đến các tham số `client_id`, `redirect_uri` và `response_type`. Ví dụ, một request ủy quyền thường trông như sau:
```
GET /authorization?client_id=12345&redirect_uri=https://client-app.com/callback&response_type=token&scope=openid%20profile&state=ae13d489bd00e3c24 HTTP/1.1
Host: oauth-authorization-server.com
```

# Recon

Thực hiện một số bước trinh sát cơ bản đối với dịch vụ OAuth đang được sử dụng có thể giúp bạn đi đúng hướng khi xác định lỗ hổng.

Không cần phải nói, bạn nên nghiên cứu các tương tác HTTP khác nhau tạo thành OAuth flow — chúng ta sẽ đề cập đến một số điểm cụ thể cần chú ý sau. Nếu sử dụng dịch vụ OAuth bên ngoài, bạn có thể xác định nhà cung cấp cụ thể dựa trên hostname mà request ủy quyền được gửi đến. Vì các dịch vụ này cung cấp API công khai, thường sẽ có tài liệu chi tiết, cung cấp nhiều thông tin hữu ích như tên chính xác của các endpoint và các tùy chọn cấu hình đang được sử dụng.

Khi đã biết hostname của authorization server, bạn nên luôn thử gửi request GET đến các endpoint tiêu chuẩn sau:
* `/.well-known/oauth-authorization-server`
* `/.well-known/openid-configuration`

Các endpoint này thường trả về một file cấu hình JSON chứa thông tin quan trọng, chẳng hạn như chi tiết về các tính năng bổ sung có thể được hỗ trợ. Đôi khi, điều này có thể tiết lộ bề mặt tấn công rộng hơn và các tính năng được hỗ trợ nhưng không được đề cập trong tài liệu.

# Khai thác lỗ hổng OAuth authentication

Lỗ hổng có thể phát sinh cả trong cách triển khai OAuth của ứng dụng client lẫn trong cấu hình của chính dịch vụ OAuth. Trong phần này, chúng tôi sẽ chỉ ra cách khai thác một số lỗ hổng phổ biến nhất trong cả hai bối cảnh này.
* Lỗ hổng trong ứng dụng client
    * [Triển khai không đúng implicit grant type](https://portswigger.net/web-security/oauth#improper-implementation-of-the-implicit-grant-type)
    * [Bảo vệ CSRF kém](https://portswigger.net/web-security/oauth#flawed-csrf-protection)
* Lỗ hổng trong dịch vụ OAuth
    * [Rò rỉ authorization code và access token](https://portswigger.net/web-security/oauth#leaking-authorization-codes-and-access-tokens)
    * [Kiểm tra scope không chặt chẽ](https://portswigger.net/web-security/oauth#flawed-scope-validation)
    * [Đăng ký tài khoản chưa xác minh (người dùng có thể tạo tài khoản mà không cần phải xác minh quyền sở hữu đối với thông tin họ cung cấp)](https://portswigger.net/web-security/oauth#unverified-user-registration)

### Lỗ hổng trong ứng dụng client OAuth

Các ứng dụng client thường sử dụng một dịch vụ OAuth uy tín, đã được kiểm chứng và bảo vệ tốt trước các khai thác phổ biến. Tuy nhiên, phần triển khai phía client của họ có thể kém an toàn hơn.

Như chúng tôi đã đề cập, đặc tả OAuth được định nghĩa một cách tương đối lỏng lẻo. Điều này đặc biệt đúng đối với việc triển khai phía ứng dụng khách (client application). Có rất nhiều thành phần phức tạp cùng tham gia trong một quy trình OAuth, đi kèm với vô số các tham số tùy chọn và cài đặt cấu hình trong mỗi loại cấp phép (grant type). Điều này đồng nghĩa với việc có rất nhiều kẽ hở dẫn đến các lỗi cấu hình (misconfigurations).

#### Triển khai không đúng implicit grant type

Do những rủi ro khi gửi access token qua trình duyệt, [implicit grant type](https://portswigger.net/web-security/oauth/grant-types#implicit-grant-type) chủ yếu được khuyến nghị cho các ứng dụng single-page. Tuy nhiên, nó cũng thường được sử dụng trong các ứng dụng web client-server truyền thống vì tương đối đơn giản.

Trong flow này, access token được gửi từ dịch vụ OAuth đến ứng dụng client thông qua trình duyệt của người dùng dưới dạng URL fragment (`https://app-cua-ban.com/#access_token=HACKER_TOKEN`). Sau đó, ứng dụng client sử dụng JavaScript để truy cập token. Vấn đề là nếu ứng dụng muốn duy trì phiên sau khi người dùng đóng trang, nó cần lưu trữ dữ liệu người dùng hiện tại (thường là user ID và access token) ở đâu đó.

Để giải quyết vấn đề này, ứng dụng client thường gửi dữ liệu này lên server thông qua một request POST, sau đó gán cho người dùng một session cookie, về cơ bản là đăng nhập họ vào hệ thống. Request này tương tự như request gửi form trong cơ chế đăng nhập bằng mật khẩu truyền thống. Tuy nhiên, trong trường hợp này, server không có bất kỳ secret hay mật khẩu nào để so sánh với dữ liệu được gửi lên, điều đó có nghĩa là nó mặc nhiên tin tưởng dữ liệu này.
![image](https://hackmd.io/_uploads/SJwmsiqwWe.png)
![image](https://hackmd.io/_uploads/Hk8Hsj9D-e.png)
![image](https://hackmd.io/_uploads/H1ivjscD-l.png)
![image](https://hackmd.io/_uploads/S1Z9jo9Dbl.png)
![image](https://hackmd.io/_uploads/BkxBns5Pbx.png)
![image](https://hackmd.io/_uploads/SkZm6o9P-g.png)
![image](https://hackmd.io/_uploads/rkZvTs9DWx.png)
![image](https://hackmd.io/_uploads/Sk8jpo5D-g.png)

Trong implicit flow, request POST này bị lộ ra cho attacker thông qua trình duyệt của họ. Do đó, hành vi này có thể dẫn đến lỗ hổng nghiêm trọng nếu ứng dụng client không kiểm tra đúng cách rằng access token có khớp với các dữ liệu khác trong request hay không. Trong trường hợp này, attacker chỉ cần thay đổi các tham số gửi đến server để mạo danh bất kỳ người dùng nào.

#### LAB APPRENTICE
[Authentication bypass via OAuth implicit flow](https://portswigger.net/web-security/oauth/lab-oauth-authentication-bypass-via-oauth-implicit-flow)

#### Bảo vệ CSRF kém

Mặc dù nhiều thành phần trong OAuth flow là tùy chọn, một số thành phần được khuyến nghị mạnh mẽ trừ khi có lý do đặc biệt để không sử dụng. Một ví dụ là tham số `state`.

Tham số `state` lý tưởng nên chứa một giá trị không thể đoán được, chẳng hạn như giá trị băm của một thứ gì đó, mà thứ này gắn với session của người dùng tại thời điểm họ khởi tạo OAuth flow. Giá trị băm này sau đó được truyền qua lại giữa ứng dụng client và dịch vụ OAuth như một dạng CSRF token cho ứng dụng client. Vì vậy, nếu bạn nhận thấy request ủy quyền không gửi tham số `state`, điều này rất đáng chú ý từ góc nhìn của attacker. Điều đó có thể có nghĩa là attacker có thể tự khởi tạo một OAuth flow trước, sau đó lừa trình duyệt của nạn nhân hoàn tất flow này, tương tự như một cuộc tấn công CSRF truyền thống. Tùy thuộc vào cách OAuth được ứng dụng client sử dụng, hậu quả có thể rất nghiêm trọng.

Hãy xem xét một website cho phép người dùng đăng nhập bằng cơ chế mật khẩu truyền thống hoặc liên kết tài khoản của họ với hồ sơ mạng xã hội qua OAuth. Trong trường hợp này, nếu ứng dụng không sử dụng tham số `state`, attacker có thể chiếm đoạt tài khoản của nạn nhân trên ứng dụng client bằng cách liên kết nó với tài khoản mạng xã hội của chính attacker.

#### LAB PRACTITIONER
[Forced OAuth profile linking](https://portswigger.net/web-security/oauth/lab-oauth-forced-oauth-profile-linking)

Lưu ý rằng nếu website chỉ cho phép đăng nhập độc quyền qua OAuth, tham số `state` có thể ít quan trọng hơn. Tuy nhiên, việc không sử dụng `state` vẫn có thể cho phép attacker thực hiện login CSRF, khiến người dùng bị lừa đăng nhập vào tài khoản của attacker.

### Rò rỉ authorization code và access token

Có lẽ lỗ hổng nổi tiếng nhất liên quan đến OAuth là khi cấu hình của chính dịch vụ OAuth cho phép attacker đánh cắp authorization code hoặc access token liên quan đến tài khoản của người dùng khác. Bằng cách đánh cắp code hoặc token hợp lệ, attacker có thể truy cập dữ liệu của nạn nhân. Cuối cùng, điều này có thể dẫn đến việc xâm phạm hoàn toàn tài khoản của họ — attacker thậm chí có thể đăng nhập với tư cách nạn nhân trên bất kỳ ứng dụng client nào đã đăng ký với dịch vụ OAuth này.

Tùy thuộc vào grant type, code hoặc token sẽ được gửi thông qua trình duyệt của nạn nhân đến endpoint `/callback` được chỉ định trong tham số `redirect_uri` của request ủy quyền. Nếu dịch vụ OAuth không kiểm tra URI này một cách chặt chẽ, attacker có thể tạo một cuộc tấn công giống CSRF, lừa trình duyệt của nạn nhân khởi tạo một OAuth flow gửi code hoặc token đến một `redirect_uri` do attacker kiểm soát.

Trong authorization code flow, attacker có thể đánh cắp code của nạn nhân trước khi nó được sử dụng. Sau đó, họ có thể gửi code này đến endpoint `/callback` hợp lệ của ứng dụng client (`redirect_uri` ban đầu) để truy cập vào tài khoản của người dùng. Trong kịch bản này, attacker thậm chí không cần biết client secret hoặc access token kết quả. Miễn là nạn nhân có phiên hợp lệ với dịch vụ OAuth, ứng dụng client sẽ hoàn tất quá trình trao đổi code/token thay cho attacker trước khi đăng nhập họ vào tài khoản của nạn nhân.

Lưu ý rằng việc bảo vệ `state` hoặc `nonce` không nhất thiết ngăn chặn được các cuộc tấn công này vì attacker có thể tạo giá trị mới từ chính trình duyệt của họ.
#### LAB PRACTITIONER
[OAuth account hijacking via redirect_uri](https://portswigger.net/web-security/oauth/lab-oauth-account-hijacking-via-redirect-uri)

Các authorization server an toàn hơn sẽ yêu cầu gửi tham số `redirect_uri` khi trao đổi code. Sau đó server có thể kiểm tra xem nó có khớp với URI đã nhận trong request ủy quyền ban đầu hay không và từ chối nếu không khớp. Vì việc này diễn ra thông qua giao tiếp server-to-server an toàn (back-channel), attacker không thể kiểm soát tham số `redirect_uri` thứ hai này.

#### Kiểm tra redirect_uri không chặt chẽ

Do các dạng tấn công như đã thấy ở trên, thông lệ tốt nhất là ứng dụng client cung cấp danh sách whitelist các callback URI hợp lệ khi đăng ký với dịch vụ OAuth. Khi dịch vụ OAuth nhận request mới, nó có thể kiểm tra tham số `redirect_uri` đối chiếu với whitelist này. Trong trường hợp này, việc cung cấp URI bên ngoài thường sẽ gây lỗi. Tuy nhiên, vẫn có thể có cách để vượt qua việc kiểm tra này.

Khi kiểm thử một OAuth flow, bạn nên thử nghiệm với tham số `redirect_uri` để hiểu cách nó được xác thực. Ví dụ:
* Một số triển khai chỉ kiểm tra tiền tố chuỗi có bắt đầu bằng domain hợp lệ hay không. Bạn nên thử thêm hoặc bớt đường dẫn, tham số truy vấn và fragment tùy ý để xem có thể thay đổi những gì mà không gây lỗi.
* Nếu bạn có thể thêm giá trị bổ sung vào tham số `redirect_uri` mặc định, bạn có thể khai thác sự khác biệt trong cách **các thành phần khác nhau của dịch vụ OAuth** thực hiện phân tích URI (tức mỗi thành phần khác nhau của dịch vụ OAuth sẽ phân tích URI theo một cách khác nhau). Ví dụ:
```
https://default-host.com &@foo.evil-user.net#@bar.evil-user.net/
```
Nếu bạn chưa quen với các kỹ thuật này, chúng tôi khuyến nghị bạn đọc nội dung của chúng tôi về [cách vượt qua các cơ chế phòng thủ SSRF phổ biến](https://portswigger.net/web-security/ssrf#circumventing-common-ssrf-defenses) và [CORS](https://portswigger.net/web-security/cors#errors-parsing-origin-headers).
* Thỉnh thoảng bạn có thể gặp lỗ hổng server-side parameter pollution (ô nhiễm tham số phía máy chủ). Để phòng trường hợp này, bạn nên thử gửi các tham số `redirect_uri` trùng lặp như sau:
```
https://oauth-authorization-server.com/?client_id=123&redirect_uri=client-app.com/callback&redirect_uri=evil-user.net
```
* Một số máy chủ cũng xử lý đặc biệt các URI bắt đầu bằng `localhost` vì chúng thường được sử dụng trong quá trình phát triển. Trong một số trường hợp, bất kỳ redirect URI nào bắt đầu bằng `localhost` có thể vô tình được cho phép trong môi trường production. Điều này có thể cho phép bạn vượt qua cơ chế kiểm tra bằng cách đăng ký một tên miền như `localhost.evil-user.net`.

Điều quan trọng cần lưu ý là bạn không nên chỉ giới hạn việc kiểm thử ở riêng tham số `redirect_uri`. Trong thực tế, bạn thường cần thử nghiệm nhiều tổ hợp thay đổi khác nhau trên nhiều tham số. Đôi khi việc thay đổi một tham số có thể ảnh hưởng đến cách các tham số khác được xác thực. Ví dụ, thay đổi `response_mode` từ `query` sang `fragment` đôi khi có thể làm thay đổi hoàn toàn cách phân tích `redirect_uri`, cho phép bạn gửi các URI vốn bị chặn. Tương tự, nếu bạn nhận thấy chế độ phản hồi `web_message` được hỗ trợ, điều này thường cho phép phạm vi subdomain rộng hơn trong `redirect_uri`.

#### Đánh cắp code và access token thông qua một trang proxy

Đối với các mục tiêu được bảo vệ tốt hơn, bạn có thể nhận thấy rằng dù thử cách nào đi nữa, bạn vẫn không thể gửi thành công một domain bên ngoài làm `redirect_uri`. Tuy nhiên, điều đó không có nghĩa là đã đến lúc bỏ cuộc.

Ở giai đoạn này, bạn nên có hiểu biết tương đối rõ về những phần nào của URI mà bạn có thể chỉnh sửa. Mấu chốt bây giờ là sử dụng kiến thức này để cố gắng tiếp cận bề mặt tấn công rộng hơn bên trong chính ứng dụng client. Nói cách khác, hãy tìm cách xem liệu bạn có thể thay đổi tham số `redirect_uri` để trỏ đến các trang khác trong một domain đã được whitelist hay không.

Hãy thử tìm cách truy cập thành công các subdomain hoặc đường dẫn khác nhau. Ví dụ, URI mặc định thường nằm trên một đường dẫn dành riêng cho OAuth như `/oauth/callback`, vốn ít khả năng có các thư mục con thú vị. Tuy nhiên, bạn có thể sử dụng kỹ thuật directory traversal để cung cấp bất kỳ đường dẫn tùy ý nào trên domain. Ví dụ:
```
https://client-app.com/oauth/callback/../../example/path
```
Có thể được diễn giải ở phía back-end thành:
```
https://client-app.com/example/path
```
Khi bạn xác định được những trang khác có thể được đặt làm redirect URI, bạn nên kiểm tra chúng để tìm thêm các lỗ hổng có thể khai thác nhằm làm rò rỉ code hoặc token. Đối với [authorization code flow](https://portswigger.net/web-security/oauth/grant-types#authorization-code-grant-type), bạn cần tìm một lỗ hổng cho phép truy cập các tham số truy vấn (query parameters), trong khi đối với [implicit grant type](https://portswigger.net/web-security/oauth/grant-types#implicit-grant-type), bạn cần trích xuất URL fragment.

Một trong những lỗ hổng hữu ích nhất cho mục đích này là open redirect. Bạn có thể sử dụng nó như một proxy để chuyển hướng nạn nhân, cùng với code hoặc token của họ, sang một domain do attacker kiểm soát, nơi bạn có thể lưu trữ bất kỳ script độc hại nào.

Lưu ý rằng với implicit grant type, việc đánh cắp access token không chỉ cho phép bạn đăng nhập vào tài khoản của nạn nhân trên ứng dụng client. Vì toàn bộ implicit flow diễn ra thông qua trình duyệt, bạn cũng có thể sử dụng token để tự thực hiện các API call đến resource server của dịch vụ OAuth. Điều này có thể cho phép bạn truy xuất dữ liệu nhạy cảm của người dùng mà thông thường bạn không thể truy cập thông qua giao diện web của ứng dụng client.

#### LAB PRACTITIONER
[Stealing OAuth access tokens via an open redirect](https://portswigger.net/web-security/oauth/lab-oauth-stealing-oauth-access-tokens-via-an-open-redirect)

Ngoài open redirect, bạn cũng nên tìm các lỗ hổng khác cho phép trích xuất code hoặc token và gửi chúng đến một domain bên ngoài. Một số ví dụ điển hình bao gồm:
* **JavaScript nguy hiểm xử lý tham số truy vấn (query parameter) và URL fragment**
Ví dụ, các script web messaging không an toàn có thể rất hữu ích cho mục đích này. Trong một số tình huống, bạn có thể phải xác định một chuỗi gadget dài hơn cho phép truyền token qua nhiều script trước khi cuối cùng làm rò rỉ nó sang domain bên ngoài của bạn.
* **Lỗ hổng XSS**
Mặc dù XSS tự thân đã có tác động lớn, thường chỉ có một khoảng thời gian ngắn mà attacker có thể truy cập vào phiên của người dùng trước khi họ đóng tab hoặc điều hướng sang nơi khác. Do thuộc tính HTTPOnly thường được sử dụng cho session cookie, attacker thường không thể truy cập trực tiếp các cookie này bằng XSS. Tuy nhiên, bằng cách đánh cắp OAuth code hoặc token, attacker có thể truy cập vào tài khoản của người dùng trên chính trình duyệt của họ. Điều này cho họ nhiều thời gian hơn để khám phá dữ liệu và thực hiện các hành động gây hại, làm tăng đáng kể mức độ nghiêm trọng của lỗ hổng XSS.
* **Lỗ hổng HTML injection**
Trong những trường hợp bạn không thể chèn JavaScript (ví dụ do ràng buộc CSP hoặc bộ lọc nghiêm ngặt), bạn vẫn có thể sử dụng HTML injection đơn giản để đánh cắp authorization code. Nếu bạn có thể trỏ tham số `redirect_uri` đến một trang nơi bạn có thể inject nội dung HTML của riêng mình, bạn có thể làm rò rỉ code thông qua header `Referer`. Ví dụ, hãy xem xét `img element` sau: `<img src="evil-user.net">`. Khi trình duyệt cố gắng tải hình ảnh này, một số trình duyệt (chẳng hạn như Firefox) sẽ gửi toàn bộ URL trong header `Referer` của request đến máy chủ của kẻ tấn công (tức địa chỉ nằm trong thuộc tính `src`), bao gồm cả chuỗi truy vấn.

#### LAB EXPERT
[Stealing OAuth access tokens via a proxy page](https://portswigger.net/web-security/oauth/lab-oauth-stealing-oauth-access-tokens-via-a-proxy-page)

### Kiểm tra scope không chặt chẽ

Trong bất kỳ OAuth flow nào, người dùng phải phê duyệt quyền truy cập dựa trên scope được định nghĩa trong request ủy quyền. Token được tạo ra sẽ chỉ cho phép ứng dụng client truy cập vào phạm vi đã được người dùng chấp thuận. Tuy nhiên, trong một số trường hợp, attacker có thể “nâng cấp” một access token (bị đánh cắp hoặc lấy được thông qua ứng dụng client độc hại) với các quyền bổ sung do dịch vụ OAuth kiểm tra không chặt chẽ. Quy trình thực hiện điều này phụ thuộc vào loại grant.

#### Scope upgrade: authorization code flow

Với [authorization code grant type](https://portswigger.net/web-security/oauth/grant-types#authorization-code-grant-type), the user's data is dữ liệu người dùng được yêu cầu và gửi thông qua giao tiếp server-to-server an toàn, mà attacker bên thứ ba thường không thể thao túng trực tiếp. Tuy nhiên, vẫn có thể đạt được kết quả tương tự bằng cách đăng ký ứng dụng client riêng với dịch vụ OAuth.

Ví dụ, giả sử ứng dụng client độc hại của attacker ban đầu yêu cầu quyền truy cập email của người dùng bằng scope `openid email`. Sau khi người dùng phê duyệt, ứng dụng nhận được authorization code. Vì attacker kiểm soát ứng dụng client của mình, họ có thể thêm một tham số scope khác vào cái request trao đổi code/token, bao gồm scope `profile` bổ sung:
```
POST /token
Host: oauth-authorization-server.com
...
client_id=12345&client_secret=SECRET&redirect_uri=https://client-app.com/callback&grant_type=authorization_code&code=a1b2c3d4e5f6g7h8&scope=openid%20 email%20profile
```
Nếu server không xác thực scope này so với scope trong request ủy quyền ban đầu, đôi khi nó sẽ tạo một access token với scope mới và gửi về cho ứng dụng client của attacker:
```
{
    "access_token": "z0y9x8w7v6u5",
    "token_type": "Bearer",
    "expires_in": 3600,
    "scope": "openid email profile",
    ...
}
```
Sau đó, attacker có thể sử dụng ứng dụng của mình để thực hiện các API call cần thiết nhằm truy cập dữ liệu hồ sơ của người dùng.

#### Scope upgrade: implicit flow
Đối với [implicit grant type](https://portswigger.net/web-security/oauth/grant-types#implicit-grant-type), access token được gửi qua trình duyệt, nghĩa là attacker có thể đánh cắp token liên quan đến các ứng dụng client hợp pháp và sử dụng trực tiếp. Sau khi đánh cắp access token, họ có thể gửi một request thông thường qua trình duyệt đến endpoint `/userinfo` của dịch vụ OAuth, đồng thời tự thêm một tham số scope mới.

Lý tưởng nhất, dịch vụ OAuth nên xác thực giá trị scope này so với scope đã được sử dụng khi tạo token, nhưng điều này không phải lúc nào cũng được thực hiện. Miễn là quyền được điều chỉnh không vượt quá mức truy cập đã được cấp trước đó cho ứng dụng client này, attacker có thể truy cập thêm dữ liệu mà không cần sự chấp thuận thêm từ người dùng.

### Đăng ký tài khoản chưa xác minh

Khi xác thực người dùng thông qua OAuth, ứng dụng client ngầm giả định rằng thông tin do OAuth provider lưu trữ là chính xác. Đây có thể là một giả định nguy hiểm.

Một số website cung cấp dịch vụ OAuth cho phép người dùng đăng ký tài khoản mà không xác minh đầy đủ tất cả thông tin của họ, bao gồm cả địa chỉ email trong một số trường hợp. Attacker có thể khai thác điều này bằng cách đăng ký một tài khoản với OAuth provider sử dụng cùng thông tin với người dùng mục tiêu, chẳng hạn như một địa chỉ email đã biết. Sau đó, ứng dụng client có thể cho phép attacker đăng nhập với tư cách nạn nhân thông qua tài khoản gian lận này.

# Mở rộng OAuth với OpenID Connect

Khi được sử dụng cho mục đích xác thực, OAuth thường được mở rộng bằng một layer OpenID Connect, cung cấp thêm các tính năng liên quan đến việc nhận diện và xác thực người dùng. Để biết mô tả chi tiết về các tính năng này cũng như các lab liên quan đến các lỗ hổng mà chúng có thể gây ra, hãy xem chủ đề OpenID Connect.

> Read more
[OpenID Connect](https://portswigger.net/web-security/oauth/openid)

# Phòng tránh lỗ hổng xác thực OAuth

Đối với nhà phát triển, chúng tôi đã cung cấp một số hướng dẫn về cách tránh đưa các lỗ hổng này vào website và ứng dụng của riêng bạn.

> Read more
[How to prevent OAuth authentication vulnerabilities](https://portswigger.net/web-security/oauth/preventing)
