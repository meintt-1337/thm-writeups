# Name: Brooklyn Nine Nine 

__Level:__ Easy

_Challenge này có 2 cách để leo thang lên root_

![alt text](assets/image.png)

## Recon

scan with nmap: `nmap -sV -sC -T4 -p- -oN recon_nmap <Target_IP>`

![alt text](assets/image-1.png)

Có 2 điểm đáng chú ý: 

**1,** Port 21 (FTP): Cấu hình lỏng lẻo, cho phép đăng nhập ẩn danh (Anonymous login). Đã phát hiện file note_to_jake.txt nằm sẵn bên trong.

**2**

Tôi thử truy cập vào :80 + View Page Source thì thấy được gợi ý này

![alt text](assets/image-3.png)

![alt text](assets/image-2.png)

## Discovery 

**1,** Tôi đăng nhập ẩn danh vào FTP

![alt text](assets/image-4.png)

get file về máy và đọc note

![alt text](assets/image-5.png)

![alt text](assets/image-6.png)

Tới đây, ta có thể đoán SSH username cho port 22 là Jake. Còn password là một mật khẩu yếu.

**2,** 
Check file ảnh đã tải về 

![alt text](assets/image-8.png)

![alt text](assets/image-7.png)

đây là 1 file JPEG chuẩn, không bị làm giả phần mở rộng (extension).

## Vulnerability Assessment + Exploit

**1,** Brute Force SSH by hydra

vì jake có mật khẩu yếu nên ta dùng hydra và rockyou.txt wordlist để brute force mật khẩu. 

`hydra -l jake -P /usr/share/wordlists/rockyou.txt <Target_IP> ssh`

![alt text](assets/image-9.png)

jake / 987654321

![alt text](assets/image-10.png)

và sau khi đăng nhập vào SSH ta lấy được user flag

![alt text](assets/image-11.png)

**2,** Steganography Brute Force

chạy command `stegcracker brooklyn99.jpg /usr/share/wordlists/rockyou.txt`

![alt text](assets/image-15.png)

nó sẽ xuất ra 1 file `brooklyn99.jpg.out`, bên trong chứa thông điệp ẩn đằng sau tấm hình - chính là mật khẩu SSH của user holt

![alt text](assets/image-16.png)

![alt text](assets/image-17.png)

## Priviledge Escalation

**1, Jake**

Giờ ta cần lên root để lấy được root flag.

Kiểm tra quyền sudo của user jake: `sudo -l`

![alt text](assets/image-12.png)

Điều này có nghĩa là tài khoản jake được quyền chạy công cụ less dưới danh nghĩa quản trị viên cao nhất (root) mà không cần hệ thống hỏi lại mật khẩu.

**Khái niệm:** less là một "pager" (trình phân trang) dùng để đọc các file văn bản dài trong Linux. Tuy nhiên, nhiều pager có một tính năng tích hợp sẵn: cho phép người dùng gọi các lệnh hệ thống (system commands) ngay từ bên trong giao diện đang đọc file.

Trang web **GTFOBins** tổng hợp các cách lợi dụng những phần mềm hệ thống cơ bản (như less, vi, nmap) để leo thang đặc quyền. Truy cập `gtfobins.github.io`, search `less` và ấn vào phần `Sudo` để tìm câu lệnh chính xác nhằm leo quyền root

![alt text](assets/image-13.png)

nhập vào

```bash
sudo less /etc/hosts
!/bin/sh
```
Và lấy được root flag!

![alt text](assets/image-14.png)

**2, Holt**

tương tự, `sudo -l` để check quyền sudo của user holt

![alt text](assets/image-18.png)

Truy cập `gtfobins.github.io`, search `nano` và ấn vào phần `Sudo` để tìm câu lệnh chính xác nhằm leo quyền root

![alt text](assets/image-19.png)

  1, Mở Nano: Gõ `sudo /bin/nano` và nhấn Enter.

  2, Mở chế độ đọc file: Nhấn tổ hợp phím Ctrl + R (phía dưới màn hình sẽ hiện `File to insert [from ./]`).

  3, Chuyển sang chế độ thực thi lệnh: Nhấn tiếp Ctrl + X (dòng dưới cùng sẽ đổi thành `Command to execute`).

  4, Nhập lệnh triệu hồi Shell: Gõ chính xác dòng sau và nhấn Enter:

  ```bash
  reset; sh 1>&0 2>&0
  ```

![alt text](assets/image-20.png)

Giải thích câu lệnh: > * `reset`: Để làm sạch màn hình terminal sau khi thoát ra từ giao diện nano.

`sh`: Gọi ra lớp vỏ dòng lệnh (Shell).

`1>&0 2>&0`: Kỹ thuật chuyển hướng để đảm bảo bạn có thể nhập lệnh và thấy kết quả trả về trong cùng một cửa sổ terminal.