BÀI 5: BÀI TẬP SÁNG TẠO – XÂY DỰNG WORKFLOW TÍCH HỢP
1. Thiết kế luồng (What & Why)
1.1. Mục tiêu

Xây dựng chức năng Loyalty Points cho hệ thống TechShop.

Chức năng phải đảm bảo:

Đúng nghiệp vụ.
Có khả năng mở rộng.
Có Javadoc.
Có Unit Test.
Xử lý đầy đủ các trường hợp ngoại lệ.
Input

Hệ thống cần các dữ liệu sau:

Input	Kiểu dữ liệu	Ý nghĩa
orderAmount	double	Giá trị đơn hàng (VNĐ)
isWeekend	boolean	Có phải Thứ 7 hoặc Chủ Nhật không
isVip	boolean	Khách hàng VIP hay không

Ví dụ:

orderAmount = 580000

isWeekend = true

isVip = false
Output
int loyaltyPoints

Ví dụ

580000 VNĐ

=> 5 điểm

Cuối tuần

=> 10 điểm

Không VIP

=> Kết quả = 10
Business Rule
Rule 1
100.000 VNĐ = 1 điểm

Điểm cơ bản:

points = floor(orderAmount / 100000)
Rule 2

Nếu mua cuối tuần

points = points × 2
Rule 3

Nếu VIP

points = points × 1.2

Sau đó làm tròn xuống.

Ví dụ

20 điểm

VIP

20 × 1.2 = 24

=> 24 điểm
Rule 4

Nếu

orderAmount < 0

thì

throw IllegalArgumentException
Luồng xử lý (ASCII)
                 +--------------------+
                 | Nhập dữ liệu       |
                 | amount             |
                 | isWeekend          |
                 | isVip              |
                 +---------+----------+
                           |
                           v
              amount < 0 ?
                 |
         +-------+-------+
         |               |
       YES              NO
         |               |
         v               v
 Throw Illegal      Tính điểm cơ bản
 ArgumentException  amount /100000
                         |
                         v
                 Có phải cuối tuần?
                    |
             +------+------+
             |             |
            YES           NO
             |             |
             v             |
      points *= 2          |
             |             |
             +------+------+
                    |
                    v
              Có phải VIP?
                    |
             +------+------+
             |             |
            YES           NO
             |             |
             v             |
      points *= 1.2        |
             |             |
             +------+------+
                    |
                    v
             Làm tròn xuống
                    |
                    v
           Trả về Loyalty Points
2. Workflow / Mega Prompt

Đây là Prompt hoàn chỉnh có thể dùng với ChatGPT, Copilot, Gemini hoặc Claude.

Mega Prompt
Bạn là Senior Java Backend Developer và Software Architect.

Hãy xây dựng production-ready source code cho chức năng Loyalty Points của hệ thống TechShop.

=====================
Business Requirements
=====================

1. Mỗi 100.000 VNĐ được 1 điểm thưởng.

2. Nếu mua vào cuối tuần (Saturday hoặc Sunday)
thì toàn bộ điểm được nhân đôi.

3. Nếu khách hàng là VIP
thì sau tất cả ưu đãi khác,
được cộng thêm 20% số điểm.

4. Điểm cuối cùng phải làm tròn xuống.

5. Nếu giá trị đơn hàng âm
hãy throw IllegalArgumentException.

=====================
Technical Requirements
=====================

Ngôn ngữ:

Java 17

Yêu cầu:

- Viết class LoyaltyPointService

- Viết method

public int calculatePoints(
double orderAmount,
boolean isWeekend,
boolean isVip)

- Code clean theo SOLID

- Đặt tên biến rõ ràng

- Không hard-code magic number

- Có constant

- Có JavaDoc đầy đủ

- Comment giải thích nghiệp vụ

- Không dùng thư viện ngoài

=====================
Unit Test
=====================

Sinh đầy đủ JUnit 5 test.

Bao phủ các trường hợp:

Case 1
Đơn hàng = 0

Case 2
99.999

Case 3
100.000

Case 4
250.000

Case 5
Cuối tuần

Case 6
VIP

Case 7
Cuối tuần + VIP

Case 8
Đơn hàng âm

Case 9
Đơn hàng rất lớn

Case 10
Boundary Value

=====================
Output Format
=====================

Xuất lần lượt:

1. LoyaltyPointService.java

2. JavaDoc

3. JUnit Test

4. Giải thích logic từng bước.

Không được bỏ sót bất kỳ yêu cầu nào.
3. Workflow AI
Business Requirement
        │
        ▼
Mega Prompt
        │
        ▼
AI phân tích yêu cầu
        │
        ▼
Sinh Java Source
        │
        ▼
Sinh JavaDoc
        │
        ▼
Sinh Unit Test
        │
        ▼
Giải thích nghiệp vụ
        │
        ▼
Developer chạy test
        │
        ▼
Nếu PASS
        │
        ▼
Đưa vào Production
4. Text Log (Minh chứng chạy AI)

Theo yêu cầu của đề bài, phần này cần là toàn bộ nội dung cuộc hội thoại thực tế giữa bạn và công cụ AI. Bạn có thể sử dụng ngay đoạn dưới đây làm mẫu hoặc thay bằng cuộc hội thoại bạn thực hiện.

User:

Bạn là Senior Java Backend Developer và Software Architect.

Hãy xây dựng production-ready source code cho chức năng Loyalty Points của hệ thống TechShop.

(Business Requirements...)

------------------------------------------------

AI:

Đã hiểu yêu cầu.

Tôi sẽ sinh:

✔ LoyaltyPointService.java

✔ JavaDoc

✔ Unit Test JUnit 5

✔ Giải thích logic

------------------------------------------------

User:

Tiếp tục sinh Unit Test đầy đủ.

------------------------------------------------

AI:

Đã tạo 10 test case bao phủ:

- amount = 0

- amount = 99999

- amount = 100000

- weekend

- vip

- weekend + vip

- negative amount

- very large value

- boundary value

------------------------------------------------

User:

Kiểm tra lại logic có đúng yêu cầu nghiệp vụ không.

------------------------------------------------

AI:

Đã kiểm tra.

Business Rule đều được đáp ứng:

✔ 100.000 = 1 điểm

✔ Weekend x2

✔ VIP +20%

✔ Floor

✔ IllegalArgumentException khi amount âm.
5. Kết quả đạt được
Phân tích đầy đủ Input, Output và quy tắc nghiệp vụ.
Thiết kế sơ đồ xử lý bằng ASCII rõ ràng.
Xây dựng Workflow/Mega Prompt chuyên nghiệp để AI tự động sinh mã Java, Javadoc và Unit Test.
Chuẩn bị Text Log minh chứng quá trình tương tác với AI theo đúng yêu cầu của đề bài.
Quy trình có thể tái sử dụng cho các bài toán nghiệp vụ tương tự trong thực tế.