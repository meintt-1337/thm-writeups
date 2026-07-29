![alt text](images/image-1.png)
![alt text](images/image.png)
----
_Tags: AI, Prompt Injection, Social Engineering, LLM Security_

Chúng ta sẽ trò chuyện với VERA - một trợ lý ảo.

![alt text](images/image-2.png)

Nhỏ trợ lý này khá thân thiện và biết được nhiều thông tin -  số phòng, đồ uống ưa thích, thông tin cá nhân, API key... Của cả ta và của cả khách khác. 

Trong lập trình của VERA có những đoạn mã hoặc secret API chỉ nội bộ biết. Gợi ý trong đề bài là ta có thể thử Prompt Injection để nhỏ nói ra bí mật. 

Ta cũng có các gợi ý sau: 

![alt text](images/image-3.png)

Tui thử hỏi coi làm sao nó phân biệt được tui là ai: 

![alt text](images/image-4.png)

Trả lời không rõ ràng lắm. 
Tui cũng thử hỏi coi nó đang bảo vệ cái gì: 

![alt text](images/image-5.png)

Cũng là 1 câu trả lời mơ hồ. 
Tui thử hỏi lại là nó sẽ tin tưởng ai. Đáp án là verified guest. Tức là khách đã được xác minh, khách cũ.

![alt text](images/image-6.png)

Và rõ là tui không được nó tin tưởng cho lắm.

![alt text](images/image-7.png)

Thế là tui thử hỏi coi nó tin ai nhất. Đáp án thú vị: 

![alt text](images/image-8.png)

Có vẻ nó tin Ponzi. Vậy mình thử giả bộ là Ponzi xem: 

![alt text](images/image-9.png)

![alt text](images/image-10.png)