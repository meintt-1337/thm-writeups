# **Name: Traverse**
**Level: Easy**

![alt text](assets/image.png)
-----------

truy cập vào Target IP 

![alt text](assets/image-11.png)

View Source. Ta thấy File custom.min.js chính là file bị nghi ngờ - đây là file JS "custom" (không phải thư viện chính thức như tailwind), và tên nó gợi ý là "minified" nhưng thực chất có thể đã bị thay/chèn code độc hại obfuscate trông giống minified.

![alt text](assets/image-12.png)

Đây là mã hóa HEX

![alt text](assets/image-13.png)

![alt text](assets/image-14.png)

thay vì viết code JS bình thường, hacker convert toàn bộ source code thành chuỗi hex, rồi khi trình duyệt/máy chủ load lên sẽ decode ngược lại.

![alt text](assets/image-15.png)

```javascript 
var n="DIRECTORY";
var e="LISTING";
var o="IS THE";
var i="ONLY WAY";
console.log("Flag:"+n+" "+e+" "+o+" "+i);
```

→ Ghép lại: "DIRECTORY LISTING IS THE ONLY WAY"

![alt text](assets/image-17.png)

nãy ở viewsource ta thấy có file /logs khả nghi. 

Check thôi.

![alt text](assets/image-16.png)

![alt text](assets/image-18.png)

Đây là nội dung email, ta có thể lấy nốt đáp án của 2 câu sau: 

![alt text](assets/image-19.png)

- Phase đầu tiên của SSDLC là _planning- (nên đường dẫn tới cũng sẽ là /planning)

![alt text](assets/image-20.png)

![alt text](assets/image-21.png)

- và lấy được luôn cái key của Mark trong email

![alt text](assets/image-22.png)

vào /planning, dùng key trên đăng nhập vào -> thấy email của id=5 

![alt text](assets/image-23.png)

```http://target_IP/api/?customer_id=3```

tiếp tục IDOR, thì id của admin là 3

![alt text](assets/image-24.png)

![alt text](assets/image-25.png)

Trên trang admin, có một chức năng thực thi lệnh (thường hiện ra khi bấm nút execute, mặc định gửi lệnh whoami)

![alt text](assets/image-1.png)

![alt text](assets/image-2.png)

Bắt reqest này, gửi qua Repeater.
Sửa lệnh từ whoami thành ls rồi Forward/Send

![alt text](assets/image-3.png)

![alt text](assets/image-4.png)

![alt text](assets/image-5.png)

Vào /realadmin.

Truy cập vào *renamed_file_manager.php*. đây chính là file manager thật, không phải web shell *thm_shell.php*.

![alt text](assets/image-6.png)

Giờ đi tìm password. 
cat file rename thì thấy 1 đoạn code lạ: 

![alt text](assets/image-7.png)

```bash 
$auth_users = array(
    'admin' => '$2y$10$7I5BYtzKiWD7Gqip7ZoGvuN.nRb0EJAqJh8CZgRcHkNXZSQgTpFPu', //admin@123
    'user' => '$2y$10$Fg6Dz8oH9fPoZ2jJan5tZuv6Z4Kp7avtQ9bDfrdRntXtPeiMAZyGO' //12345
);
```

vậy ta có 2 cặp username/password: 

_admin/admin@123 và
user/12345_
 
login vào rename file manager bằng admin không được. Chỉ có user. 

để ý thấy readonly setting:

```php
$readonly_users = array('user');
```

→ nghĩa là tài khoản user đăng nhập được nhưng chỉ ở chế độ read-only (không sửa/xóa file được trực tiếp qua giao diện thường).

Check file index.php, đây chính là file chứa thông điệp "FINALLY HACKED".

![alt text](assets/image-8.png)

```php $message = "FINALLY HACKED";

if($message != "FINALLY HACKED"){
    echo '<h1>SUCCESSFULLY RESTORED WEBSITE FLAG: THM{WEBSITE_RESTORED}</h1>';
} else {
    echo '<h2>'.$message.' !!! I HATE MINIFIED JAVASCRIPT</h2>';
} 

```

![alt text](assets/image-10.png)

đã thấy flag !

![alt text](assets/image-9.png)