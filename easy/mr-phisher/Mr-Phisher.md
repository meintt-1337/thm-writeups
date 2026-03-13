# **Name: Mr.Phisher**  
**Level: Easy**

![alt text](assets/image.png)  

challenge này cho chúng ta đường dẫn `/home/ubuntu/mrphisher`
bên trong, có các thư mục như sau: 
![alt text](assets/image-1.png)

Tệp .docm là Microsoft Word Macro-Enabled Document. Trong bảo mật, đây là nơi kẻ tấn công thường nhúng mã độc vì mã sẽ chạy ngay khi người dùng cho phép (Enable Macros). Về bản chất kỹ thuật, các file Office hiện đại (như .docx, .xlsx, .docm) thực chất là một "container" chứa nhiều tệp tin XML và mã nhị phân được đóng gói lại dưới định dạng nén (ZIP).

Ta double click để chạy file .docm

![alt text](assets/image-4.png)

Tất nhiên là không nên dại dột ấn Enable Editing rồi.. 

Vào Tool -> Macro -> Edit Macro. Trong bài lab này, mục tiêu của bạn là trích xuất và phân tích đoạn mã ẩn bên trong file .docm để tìm Flag.

![alt text](assets/image-5.png)

Project -> Modules -> NewMacros -> Format

![alt text](assets/image-7.png)

Nhờ dùng GUI, mảng số a và thuật toán giải mã `Chr(a(i) Xor i)` đã lộ diện.

Trong các bài lab về Malware, quy trình giấu Flag thường tuân theo công thức:
Flag gốc $\rightarrow$ Phép toán (XOR/Cộng/Trừ) $\rightarrow$ Mảng số Array. Giờ ta đã có mảng số Array: 

`a = Array(102, 109, 99, 100, 127, 100, 53, 62, 105, 57, 61, 106, 62, 62, 55, 110, 113, 114, 118, 39, 36, 118, 47, 35, 32, 125, 34, 46, 46, 124, 43, 124, 25, 71, 26, 71, 21, 88)`

Trong mã Macro, ta thấy hacker dùng thuật toán XOR với i = đúng vị trí của từng số trong danh sách. Nên ta viết 1 script `solve.py` để giải mã như sau: 

```python
a = [102, 109, 99, 100, 127, 100, 53, 62, 105, 57, 61, 106, 62, 62, 55, 110, 113, 114, 118, 39, 36, 118, 47, 35, 32, 125, 34, 46, 46, 124, 43, 124, 25, 71, 26, 71, 21, 88]

flag = ""
for i, num in enumerate(a):
    # Chr() chuyển số thành chữ, ^ là phép XOR
    flag += chr(num ^ i)

print("\n" + "*"*20)
print(f"FLAG: {flag}")
print("*"*20 + "\n")
```
và lấy được flag

![alt text](assets/image-8.png)

### Bài học rút ra: 
"Đừng dùng búa tạ để đóng đinh." Trước khi mở trực tiếp file .docm bằng GUI ra soi thì mình ngồi mò bằng hàm strings với phân tích vba bên trong cực quằn... Đôi khi dùng công cụ cấp cao (GUI/Office) lại nhanh hơn forensics thủ công. 