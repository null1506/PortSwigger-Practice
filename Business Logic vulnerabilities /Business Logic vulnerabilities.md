# Business Logic Vulnerabilities

---

## 1. Excessive Trust in Client-Side Controls

* **Lab URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-excessive-trust-in-client-side-controls

Khi ứng dụng tin tưởng dữ liệu gửi từ phía client (như tham số `price` trong request thêm vào giỏ hàng) mà không kiểm tra lại giá trị gốc phía server, người dùng có thể sửa giá trị để mua sản phẩm với mức giá thấp hơn thực tế (ví dụ `price=1` tương ứng `$0.01`). Lưu ý kiểm tra trường hợp số âm nếu hệ thống chặn giá trị âm trực tiếp.

![image1](./images/image1.png)

![image2](./images/image2.png)

![image3](./images/image3.png)

![image4](./images/image4.png)

![image5](./images/image5.png)

![image6](./images/image6.png)

![image7](./images/image7.png)

![image8](./images/image8.png)

![image9](./images/image9.png)

---

## 2. High-Level Logic Vulnerability

* **Lab URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-high-level

Hệ thống có thể chặn tổng giỏ hàng âm (`cart total price` < 0), nhưng nếu áp dụng giảm giá/điều chỉnh làm tổng phụ của một mục âm mà tổng cuối cùng của giỏ hàng vẫn lớn hơn 0 (khi kết hợp thêm sản phẩm khác), tổng tiền thanh toán vẫn có thể thấp hơn giá trị thực tế của món hàng mục tiêu.

![image10](./images/image10.png)

![image11](./images/image11.png)

![image12](./images/image12.png)

![image13](./images/image13.png)

---

## 3. Inconsistent Security Controls

* **Lab URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-security-controls

Quy trình kiểm soát truy cập/phân quyền không nhất quán giữa các bước hoặc chức năng (ví dụ kiểm tra email công ty lúc đăng ký nhưng cho phép cập nhật email sau khi đăng nhập mà không xác thực lại), cho phép người dùng thường thỏa mãn điều kiện truy cập chức năng quản trị.

![image14](./images/image14.png)

![image15](./images/image15.png)

![image16](./images/image16.png)

![image17](./images/image17.png)

![image18](./images/image18.png)

![image19](./images/image19.png)

![image20](./images/image20.png)

![image21](./images/image21.png)

---

## 4. Flawed Enforcement of Business Rules

* **Lab URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-flawed-enforcement-of-business-rules

Quy tắc nghiệp vụ (ví dụ ngăn áp dụng trùng lặp mã giảm giá liên tiếp) có thể bị lách nếu thay đổi trình tự thao tác hoặc áp dụng xen kẽ các mã khác nhau trước khi lặp lại mã cũ.

![image22](./images/image22.png)

![image23](./images/image23.png)

![image24](./images/image24.png)

![image25](./images/image25.png)

![image26](./images/image26.png)

![image27](./images/image27.png)

![image28](./images/image28.png)

![image29](./images/image29.png)

![image30](./images/image30.png)

![image31](./images/image31.png)

![image32](./images/image32.png)

![image33](./images/image33.png)

![image34](./images/image34.png)

---

## 5. Low-Level Logic Flaw

* **Lab URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-low-level

Khi xử lý số lượng hoặc giá trị số ở tầng thấp (như tràn số nguyên / giới hạn kiểu dữ liệu hoặc logic tính tổng theo số lượng), giá trị tính toán có thể bị sai lệch so với kỳ vọng nghiệp vụ.

![image35](./images/image35.png)

![image36](./images/image36.png)

![image37](./images/image37.png)

---

## 6. Insufficient Workflow Validation

* **Lab URL:** https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-insufficient-workflow-validation

Ứng dụng giả định người dùng đi qua đầy đủ các bước theo đúng thứ tự của luồng mua hàng nhưng không kiểm tra trạng thái/thứ tự bước phía máy chủ, cho phép gọi trực tiếp bước xác nhận đơn hàng sau khi cập nhật giỏ hàng:

```http
GET /cart/order-confirmation?order-confirmed=true
```

![image38](./images/image38.png)
