>Automated Discovery of Deserialization Gadget Chains

**A. What is a Desearialization Vulnerability?**
Trong ngôn ngữ lập trình hướng đối tượng (OOP) như Java:

Data (dữ liệu) được đóng gói bên trong các lớp (class) thông qua thuộc tính/biến (fields, attributes).

Code (mã lệnh) nằm trong class dưới dạng phương thức (methods).

Tức: Class = Dữ liệu (thuộc tính) + Hành vi (phương thức).
VD:
```
class User {
    String name; // dữ liệu (data)
    int age;     // dữ liệu (data)

    void sayHello() { // code
        System.out.println("Hello, my name is " + name);
    }
}

```
Controlling Data Types => Controlling Code!
Trong OOP, loại (type) của object xác định được bộ code (methods) mà nó có thể gọi (VD type của Object là User, thì ta chỉ có thể gọi những method của Object User thôi)
```
@POST
public String renderUser{
    HttpServletRequest (request) {
        ObjectInputStream ois = new ObjectInputStream(request.getInputStream());
        User user = (User) ois.readObject();
        return user.render();
    }
}
```
```
publuc class User {
    private String name;
    public String render(){
        return name;
    }
}
```
```
public class ThumbnailUser extends User{
    private File thumbnail;
    public String render(){
        return Files.read(thumbnail);
    }
}
```
