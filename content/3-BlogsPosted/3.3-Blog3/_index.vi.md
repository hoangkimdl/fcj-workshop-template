---
title: "Blog 3"
date: 2026-12-18
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# XỬ LÝ ĐƠN HÀNG ĐA VÙNG TRÊN AWS: THIẾT KẾ CƠ CHẾ CHUYỂN VÙNG DNS CHO ỨNG DỤNG HƯỚNG SỰ KIỆN

Một nền tảng thương mại điện tử có thể tiếp nhận hàng nghìn yêu cầu đặt hàng trong suốt một ngày. Mỗi khi khách hàng chọn nút **Đặt hàng (Place Order)**, hệ thống cần tiếp nhận yêu cầu, kiểm tra thông tin được gửi lên, phát sinh sự kiện, xử lý đơn hàng và lưu trữ kết quả tương ứng.

Nếu toàn bộ ứng dụng chỉ hoạt động trong một AWS Region, một sự cố nghiêm trọng ảnh hưởng đến Region đó có thể làm gián đoạn toàn bộ quy trình xử lý đơn hàng. Khách hàng có thể không tiếp tục gửi được yêu cầu mới, trong khi những yêu cầu đã được tiếp nhận trước đó vẫn có thể đang chờ xử lý trong hàng đợi của hệ thống.

Chuẩn bị thêm một AWS Region dự phòng là một trong những phương án giúp giảm sự phụ thuộc này. Tuy nhiên, việc triển khai thêm tài nguyên tại một Region khác chưa đủ để bảo đảm dịch vụ có thể tiếp tục hoạt động. Hệ thống còn cần phát hiện endpoint không còn khả dụng, chuyển hướng các yêu cầu mới, duy trì một quy trình xử lý độc lập và bảo đảm dữ liệu cần thiết có thể được truy cập trong quá trình khôi phục.

Để giải quyết bài toán này, bài viết tìm hiểu kiến trúc **Multi-Region Event-Driven Failover**, kết hợp các dịch vụ Amazon Route 53, Amazon API Gateway, Amazon EventBridge, Amazon Simple Queue Service (SQS), AWS Lambda và Amazon DynamoDB Global Tables.

Kiến trúc được thiết kế theo mô hình triển khai ứng dụng **Active-Passive**. Primary Region đảm nhiệm lưu lượng hoạt động bình thường, trong khi Secondary Region duy trì một môi trường độc lập để có thể tiếp nhận các yêu cầu mới khi endpoint tại Primary Region bị đánh giá là không khỏe mạnh.

Bài viết sử dụng tình huống thương mại điện tử giả định để phân tích cách các dịch vụ phối hợp, cách xử lý yêu cầu khi xảy ra sự cố và những yếu tố doanh nghiệp cần cân nhắc khi xây dựng chiến lược Disaster Recovery.

## 1. THÁCH THỨC KHI TRIỂN KHAI ỨNG DỤNG TRÊN MỘT AWS REGION

### 1.1. Rủi ro khi phụ thuộc vào một Region duy nhất

AWS Region là một khu vực địa lý riêng biệt trong hạ tầng AWS, bao gồm nhiều Availability Zone (AZ). Ứng dụng có thể phân phối tài nguyên trên nhiều AZ nhằm tăng khả năng chịu lỗi trong cùng một Region.

Tuy nhiên, kiến trúc Multi-AZ và Multi-Region giải quyết những cấp độ khả dụng khác nhau.

Multi-AZ tập trung duy trì khả năng hoạt động khi một Availability Zone gặp sự cố. Trong khi đó, Multi-Region mở rộng môi trường khôi phục sang một khu vực địa lý khác, giúp ứng dụng có khả năng tiếp tục hoạt động khi Region chính không còn khả dụng.

Hãy xem xét một cửa hàng trực tuyến tiếp nhận đơn hàng thông qua API. Trong điều kiện bình thường, hệ thống tiếp nhận yêu cầu, phát sinh sự kiện đặt hàng, xử lý thông qua quy trình nền và ghi nhận thông tin đơn hàng.

Nếu ứng dụng phụ thuộc hoàn toàn vào một Region, sự cố ảnh hưởng đến API endpoint hoặc các thành phần quan trọng tại Region đó có thể làm gián đoạn những hoạt động này.

Khi đó, doanh nghiệp cần xem xét một số vấn đề:

- Những yêu cầu đặt hàng nào đã được tiếp nhận thành công trước khi sự cố xảy ra?
- Những thông điệp nào vẫn đang chờ xử lý trong hàng đợi của Region chính?
- Những đơn hàng nào đã được ghi nhận vào cơ sở dữ liệu?
- Dữ liệu mới nhất đã được đồng bộ sang Secondary Region hay chưa?
- Làm thế nào để khách hàng gửi lại yêu cầu thất bại mà không tạo ra đơn hàng trùng lặp?

Những câu hỏi này cho thấy Disaster Recovery không chỉ là khôi phục khả năng truy cập vào một endpoint ứng dụng. Chiến lược khôi phục còn phải xem xét quy trình xử lý sự kiện, khả năng truy cập dữ liệu, tính nhất quán và các nghiệp vụ chưa hoàn tất.

### 1.2. Những yêu cầu đối với chiến lược khôi phục

Một kiến trúc Multi-Region cần được thiết kế dựa trên những hoạt động nghiệp vụ phải duy trì khi xảy ra sự cố.

Đối với hệ thống xử lý đơn hàng được đề xuất, có bốn yêu cầu quan trọng.

**Phát hiện sự cố:** Hệ thống cần theo dõi khả năng hoạt động của các API endpoint tại từng Region. Điều này giúp cơ chế định tuyến xác định khi nào Primary endpoint không còn phù hợp để tiếp nhận yêu cầu.

**Chuyển hướng lưu lượng:** Các truy vấn DNS mới cần được chuyển đến endpoint của Secondary Region khi Primary endpoint bị đánh giá là không khỏe mạnh.

**Độc lập trong xử lý sự kiện:** Secondary Region cần có API Gateway, EventBridge bus, SQS queue và Lambda function riêng. Điều này giúp môi trường dự phòng không phụ thuộc hoàn toàn vào các tài nguyên xử lý tại Primary Region.

**Khả năng truy cập dữ liệu:** Ứng dụng cần truy cập được dữ liệu đơn hàng cần thiết để tiếp tục hoạt động. Amazon DynamoDB Global Tables cung cấp cơ chế sao chép dữ liệu giữa các Region, giúp mỗi Region được cấu hình duy trì một bản sao dữ liệu cục bộ.

Bốn yêu cầu này tạo thành nền tảng cho kiến trúc được phân tích trong những phần tiếp theo.

## 2. TỔNG QUAN KIẾN TRÚC MULTI-REGION

### 2.1. Thiết kế kiến trúc tổng thể

Giải pháp sử dụng hai AWS Region theo mô hình triển khai ứng dụng Active-Passive.

Trong điều kiện hoạt động bình thường, Primary Region tiếp nhận lưu lượng khách hàng và đảm nhiệm phần lớn khối lượng xử lý đơn hàng. Secondary Region duy trì một bộ tài nguyên ứng dụng độc lập cùng một bản sao DynamoDB để có thể tiếp nhận yêu cầu khi xảy ra Failover.

Mỗi Region có một quy trình xử lý sự kiện riêng:

**Amazon API Gateway → Amazon EventBridge → Amazon SQS → AWS Lambda → Amazon DynamoDB**

Amazon Route 53 quản lý tên miền chung của ứng dụng thông qua Failover Routing Policy. Health Check theo dõi các API Gateway endpoint tại cả hai Region.

Amazon DynamoDB Global Tables đảm nhiệm việc sao chép dữ liệu ứng dụng giữa các Region đã được cấu hình.

**Sơ đồ kiến trúc:**

![Kiến trúc xử lý sự kiện đa vùng sử dụng Amazon EventBridge và Amazon Route 53](../../../images/blog1-multi-region-failover.jpg)

*Hình 1. Kiến trúc xử lý sự kiện đa vùng theo mô hình triển khai Active-Passive. Nguồn: AWS Compute Blog, "Multi-Region event-driven failover architecture with Amazon EventBridge and Route 53", ngày 01/06/2026.*

Có thể chia kiến trúc thành ba nhóm chức năng chính.

**1. Định tuyến DNS và giám sát khả năng hoạt động**

Amazon Route 53 quản lý hai bản ghi DNS cho cùng một tên miền ứng dụng: Primary và Secondary.

Mỗi bản ghi được liên kết với một Health Check để giám sát API Gateway endpoint tương ứng tại từng Region. Trong điều kiện bình thường, Route 53 trả về endpoint Primary. Khi Primary endpoint không khỏe mạnh và Secondary endpoint vẫn hoạt động tốt, Route 53 có thể trả về bản ghi Secondary cho các truy vấn DNS mới.

**2. Tiếp nhận và xử lý sự kiện**

Mỗi Region có một quy trình xử lý riêng.

API Gateway tiếp nhận các yêu cầu HTTP và gửi sự kiện đến EventBridge bus trong cùng Region. EventBridge kiểm tra các quy tắc đã cấu hình và chuyển những sự kiện phù hợp đến SQS queue của Region đó. AWS Lambda đọc các thông điệp từ hàng đợi và xử lý theo từng lô.

**3. Lưu trữ và sao chép dữ liệu**

Lambda ghi dữ liệu ứng dụng đã xử lý vào bản sao DynamoDB tại Region đang tiếp nhận yêu cầu.

DynamoDB Global Tables tự động sao chép các thay đổi đến những Region khác đã được cấu hình.

Một điểm kiến trúc quan trọng là hai quy trình xử lý được triển khai độc lập theo từng Region. EventBridge bus, SQS queue và Lambda function ở Secondary Region là những tài nguyên riêng, không được chia sẻ với các thành phần tương ứng tại Primary Region.

Lambda Event Source Mapping và SQS queue mà nó đọc dữ liệu phải nằm trong cùng một AWS Region. Vì vậy, mỗi Region cần có hàng đợi và cơ chế tích hợp Lambda riêng. [1][6]

### 2.2. Vai trò của các dịch vụ AWS

Bảng dưới đây tóm tắt nhiệm vụ của những dịch vụ chính trong giải pháp.

| Dịch vụ AWS | Vai trò |
|---|---|
| Amazon Route 53 | Quản lý DNS Failover và chuyển các truy vấn mới đến endpoint của Region khỏe mạnh. |
| Amazon API Gateway | Tiếp nhận các yêu cầu HTTP từ khách hàng. |
| Amazon EventBridge | Định tuyến sự kiện ứng dụng theo các quy tắc đã cấu hình. |
| Amazon SQS | Lưu trữ thông điệp trong khi chờ xử lý. |
| AWS Lambda | Thực thi logic nghiệp vụ đối với các sự kiện đầu vào. |
| Amazon DynamoDB | Lưu trữ thông tin đơn hàng và kết quả xử lý. |
| DynamoDB Global Tables | Sao chép dữ liệu cơ sở dữ liệu giữa các Region. |
| AWS CloudFormation / AWS SAM | Định nghĩa và triển khai hạ tầng tại từng Region. |
| Amazon CloudWatch | Hỗ trợ giám sát tài nguyên ứng dụng và quá trình sao chép dữ liệu. |
| AWS Certificate Manager (ACM) | Cung cấp chứng chỉ SSL/TLS cho các tên miền API tùy chỉnh tại từng Region. |

Nếu sử dụng cùng một tên miền tùy chỉnh cho API Gateway tại cả hai Region, tên miền tương ứng cần được cấu hình riêng ở mỗi Region. Mỗi Region cũng cần có chứng chỉ ACM phù hợp.

Như vậy, kiến trúc duy trì tính độc lập của các thành phần xử lý ứng dụng tại từng Region, đồng thời sử dụng chung một chiến lược sao chép dữ liệu.

### 2.3. Phân biệt luồng định tuyến DNS và luồng xử lý sự kiện

Mặc dù Route 53 và EventBridge đều tham gia vào kiến trúc, hai dịch vụ đảm nhiệm những chức năng khác nhau.

**Luồng định tuyến DNS:**

1. Khách hàng truy cập tên miền chung của ứng dụng.
2. Route 53 đánh giá trạng thái Health Check liên kết với các bản ghi Primary và Secondary.
3. Route 53 trả về endpoint phù hợp dựa trên Failover Routing Policy.
4. Ứng dụng của khách hàng thiết lập kết nối đến endpoint nhận được từ quá trình phân giải DNS.

**Luồng xử lý sự kiện:**

1. API Gateway tiếp nhận yêu cầu của khách hàng.
2. API Gateway gửi sự kiện đến EventBridge bus trong cùng Region.
3. EventBridge kiểm tra các quy tắc sự kiện đã cấu hình.
4. Những sự kiện phù hợp được chuyển đến SQS queue của Region.
5. Lambda lấy và xử lý thông điệp.
6. Dữ liệu đã xử lý được ghi vào bản sao DynamoDB cục bộ.

Route 53 không trực tiếp chuyển các gói tin HTTP hoặc di chuyển những kết nối mạng hiện có giữa các Region. Vai trò của dịch vụ là kiểm soát phản hồi DNS.

Do đó, DNS Failover không tự động chuyển một kết nối đang tồn tại từ Primary Region sang Secondary Region. Hành vi lưu cache DNS, thời gian chờ kết nối và cơ chế thử lại của ứng dụng cần được xem xét trong thiết kế hệ thống.

## 3. QUY TRÌNH XỬ LÝ ĐƠN HÀNG TRONG ĐIỀU KIỆN BÌNH THƯỜNG

### 3.1. Tiếp nhận yêu cầu đặt hàng mới

Khi khách hàng chọn **Đặt hàng (Place Order)**, ứng dụng gửi một yêu cầu HTTP đến tên miền API chung.

Trong điều kiện bình thường, Route 53 phân giải tên miền đến API Gateway endpoint tại Primary Region.

Yêu cầu có thể chứa những thông tin như:

- Mã đơn hàng (Order ID).
- Mã khách hàng (Customer ID).
- Thông tin sản phẩm.
- Số lượng.
- Khóa định danh yêu cầu (Idempotency Key).

API Gateway tiếp nhận yêu cầu và sử dụng tích hợp dịch vụ AWS để gửi sự kiện đến EventBridge bus tại Region thông qua thao tác `PutEvents`.

Trong ví dụ này, `OrderCreated` là loại sự kiện do ứng dụng định nghĩa nhằm biểu thị một yêu cầu đặt hàng mới.

Cần phân biệt rõ hai trạng thái **sự kiện được tiếp nhận** và **đơn hàng đã được xử lý hoàn tất**.

Khi EventBridge tiếp nhận thành công một sự kiện, điều đó không có nghĩa Lambda đã hoàn tất việc xử lý hoặc nghiệp vụ đặt hàng đã kết thúc.

Ứng dụng nên phân biệt các trạng thái xử lý khác nhau.

| Trạng thái | Ý nghĩa |
|---|---|
| Request Received | Hệ thống đã tiếp nhận yêu cầu từ khách hàng. |
| Event Accepted | EventBridge đã tiếp nhận thành công sự kiện. |
| Processing | Sự kiện đang chờ trong SQS hoặc được Lambda xử lý. |
| Order Completed | Các nghiệp vụ cần thiết đã được thực hiện thành công. |
| Processing Failed | Yêu cầu cần được thử lại hoặc kiểm tra thêm. |

Giao diện khách hàng nên hiển thị thông báo như "Yêu cầu đặt hàng của bạn đã được tiếp nhận" sau khi sự kiện được xác nhận thành công.

Thông báo "Đặt hàng thành công" chỉ nên xuất hiện khi các điều kiện nghiệp vụ cần thiết thực sự đã được xác minh.

### 3.2. Kiểm tra phản hồi từ EventBridge

Một phản hồi HTTP thành công từ EventBridge không phải lúc nào cũng bảo đảm tất cả sự kiện được gửi lên đều đã được tiếp nhận.

Khi một yêu cầu `PutEvents` chứa nhiều sự kiện, EventBridge có thể tiếp nhận một số sự kiện trong khi trả về lỗi đối với những sự kiện khác.

Ứng dụng cần kiểm tra các thông tin sau trong phản hồi:

- `FailedEntryCount`: Số lượng sự kiện không được gửi thành công.
- `Entries`: Kết quả tương ứng với từng sự kiện được gửi lên.
- `ErrorCode` và `ErrorMessage`: Thông tin mô tả lỗi của những sự kiện không thành công.

Các sự kiện thất bại cần được xử lý riêng thay vì giả định toàn bộ yêu cầu đã thành công. [4]

Ngoài ra còn có một rủi ro cấu hình quan trọng: nếu sự kiện được gửi đến một Event Bus không tồn tại, EventBridge vẫn có thể trả về HTTP 200 nhưng âm thầm loại bỏ sự kiện mà không ghi nhận lỗi trong `FailedEntryCount`.

Vì vậy, tên Event Bus và sự tồn tại của nó cần được quản lý chính xác trong cấu hình hạ tầng. [4]

Điều này đặc biệt quan trọng đối với hệ thống xử lý đơn hàng vì một sự kiện bị mất có thể khiến đơn hàng không được xử lý dù phía ứng dụng đã thông báo tiếp nhận thành công.

### 3.3. Định tuyến sự kiện đến Amazon SQS

Sau khi sự kiện được tiếp nhận, EventBridge kiểm tra sự kiện với những quy tắc đã cấu hình trên Event Bus của Region.

Mỗi quy tắc xác định mẫu sự kiện để lựa chọn những sự kiện cần được chuyển đến các đích xử lý.

Ví dụ, một sự kiện có những thuộc tính sau có thể khớp với quy tắc dành cho yêu cầu đặt hàng mới:

| Thuộc tính | Ví dụ |
|---|---|
| Event source | `com.example.orders` |
| Event detail type | `OrderCreated` |
| Event bus | Event bus xử lý đơn hàng của Region |
| Target | SQS queue của Region |

Khi sự kiện khớp với quy tắc, EventBridge chuyển sự kiện đến SQS queue tương ứng.

Amazon SQS đóng vai trò như một bộ đệm giữa quá trình tiếp nhận yêu cầu và xử lý nghiệp vụ.

Nếu nhiều khách hàng đặt hàng trong cùng một khoảng thời gian ngắn, các thông điệp có thể được lưu lại trong hàng đợi cho đến khi Lambda có đủ năng lực xử lý.

Cơ chế này tách biệt tốc độ tiếp nhận yêu cầu với tốc độ thực thi logic nghiệp vụ.

Tuy nhiên, hàng đợi không bảo đảm mọi thông điệp sẽ được xử lý ngay lập tức. Khả năng phân phối thông điệp, năng lực xử lý, cơ chế thử lại và cách xử lý lỗi vẫn cần được xem xét.

Đối với những ứng dụng cần tăng độ tin cậy khi chuyển giao sự kiện, có thể cấu hình thêm chính sách thử lại của EventBridge và Dead-Letter Queue để quản lý những sự kiện không thể gửi thành công.

### 3.4. Xử lý thông điệp bằng AWS Lambda

AWS Lambda được kết nối với SQS queue trong cùng Region thông qua Event Source Mapping.

Lambda lấy thông điệp từ hàng đợi, tiếp nhận theo từng lô và kích hoạt hàm xử lý.

Khi toàn bộ thông điệp trong một lô được xử lý thành công, Lambda xóa những thông điệp tương ứng khỏi hàng đợi.

Nếu hàm xử lý gặp lỗi, các thông điệp có thể xuất hiện trở lại sau khi Visibility Timeout hết hạn và được xử lý lại.

Theo cơ chế mặc định, khi một lần thực thi thất bại trong quá trình xử lý một lô, toàn bộ thông điệp trong lô đó có thể được đưa trở lại hàng đợi, kể cả những thông điệp đã xử lý thành công.

Để hạn chế việc thử lại không cần thiết, Lambda hỗ trợ **Partial Batch Responses**, cho phép hàm xử lý xác định chính xác những thông điệp thất bại để chỉ các thông điệp đó cần được thử lại.

Ngoài ra, có thể cấu hình Dead-Letter Queue để tách riêng những thông điệp liên tục gặp lỗi xử lý. [6][7]

Trong tình huống thương mại điện tử, Lambda có thể thực hiện một số nghiệp vụ:

1. Kiểm tra thông tin đơn hàng được gửi lên.
2. Xác minh dữ liệu khách hàng và sản phẩm cần thiết.
3. Kiểm tra yêu cầu đã được xử lý trước đó hay chưa.
4. Ghi nhận thông tin đơn hàng.
5. Cập nhật trạng thái xử lý trong DynamoDB.

Các nghiệp vụ cụ thể phụ thuộc vào thiết kế của ứng dụng. Kiến trúc tập trung giải thích mối liên hệ giữa nguồn sự kiện, hàng đợi, hàm xử lý và nơi lưu trữ dữ liệu.

### 3.5. Ngăn chặn đơn hàng trùng lặp bằng Idempotency

Một đặc điểm quan trọng của cơ chế tích hợp Lambda với SQS là **At-least-once processing**, tức thông điệp có thể được phân phối và xử lý nhiều hơn một lần.

Vì vậy, ứng dụng cần được thiết kế để việc xử lý lặp lại không tạo ra những kết quả nghiệp vụ ngoài ý muốn. [6]

Đối với hệ thống xử lý đơn hàng, cần sử dụng một **Idempotency Key** ổn định ở cấp độ nghiệp vụ.

Khóa này được tạo khi khách hàng gửi yêu cầu đặt hàng và cần giữ nguyên trong những lần thử lại của cùng một yêu cầu nghiệp vụ.

Cần phân biệt hai loại định danh.

**EventBridge Event ID**

EventBridge tạo một mã sự kiện khi tiếp nhận thành công thông qua `PutEvents`.

Nếu cùng một thông điệp SQS được phân phối lại, Event ID ban đầu của sự kiện EventBridge vẫn được giữ bên trong thông điệp đó. Vì vậy, mã này có thể hỗ trợ nhận diện việc xử lý lặp lại của chính sự kiện đó.

**Business-level Idempotency Key**

Đây là khóa do ứng dụng tạo ra để định danh yêu cầu đặt hàng ban đầu của khách hàng.

Nếu khách hàng gửi lại cùng một yêu cầu nghiệp vụ và ứng dụng gọi `PutEvents` lần thứ hai, EventBridge có thể tạo một Event ID mới.

Do đó, chỉ dựa vào Event ID của EventBridge là chưa đủ để nhận diện tất cả yêu cầu đặt hàng trùng lặp.

Ứng dụng cần lưu trữ và kiểm tra Idempotency Key một cách nhất quán trong toàn bộ quy trình xử lý.

Ví dụ, có thể sử dụng DynamoDB Conditional Writes để ngăn một đơn hàng có cùng mã định danh bị tạo lại nhiều lần trong cùng một Region.

Tuy nhiên, với DynamoDB Global Tables sử dụng MREC, thao tác ghi có điều kiện tại một bản sao không tạo ra cơ chế khóa nguyên tử trên toàn bộ các Region.

Nếu hai Region cùng tiếp nhận và xử lý một yêu cầu nghiệp vụ trước khi dữ liệu được sao chép, các thao tác ghi đồng thời có thể xảy ra.

Đối với giao dịch quan trọng, ứng dụng cần kiểm soát Region nào được phép tạo đơn hàng mới trong thời gian Failover. Có thể cần thêm cơ chế quản lý quyền sở hữu Region, mã định danh nghiệp vụ ổn định và quy trình đối chiếu dữ liệu sau sự cố.

Idempotency là trách nhiệm ở cấp độ ứng dụng, không phải khả năng được Route 53, SQS hoặc DynamoDB Global Tables tự động bảo đảm.

### 3.6. Sao chép dữ liệu giữa các Region bằng DynamoDB Global Tables

Sau khi Lambda xử lý đơn hàng, ứng dụng ghi dữ liệu liên quan vào DynamoDB tại Region đang tiếp nhận yêu cầu.

DynamoDB Global Tables tự động sao chép các thay đổi đến những Region được cấu hình làm bản sao.

Trong kiến trúc tham khảo của AWS, Global Table được tạo mà không chỉ định một chế độ nhất quán khác. Vì vậy, mặc định bảng sử dụng **Multi-Region Eventual Consistency (MREC)**. [1][8]

MREC sử dụng cơ chế sao chép dữ liệu bất đồng bộ.

Theo tài liệu AWS, dữ liệu mới thường được truyền đến những bản sao ở Region khác trong khoảng một giây. Tuy nhiên, độ trễ thực tế phụ thuộc vào các Region được lựa chọn và khối lượng công việc. AWS không bảo đảm một khoảng thời gian sao chép cố định. [8]

Chỉ số `ReplicationLatency` trong Amazon CloudWatch có thể được sử dụng để theo dõi thời gian dữ liệu được truyền đến những bản sao khác.

Một điểm quan trọng khác là cần phân biệt mô hình triển khai Active-Passive của ứng dụng với khả năng Multi-Active của DynamoDB.

Ở tầng ứng dụng, Primary Region tiếp nhận lưu lượng trong điều kiện bình thường, còn Secondary Region được chuẩn bị cho tình huống khôi phục.

Tuy nhiên, DynamoDB Global Tables cho phép tất cả các bản sao đã cấu hình tiếp nhận các thao tác đọc và ghi.

Nếu hai Region cùng cập nhật một mục dữ liệu trước khi các thay đổi được sao chép, xung đột ghi có thể xảy ra. Với MREC, DynamoDB giải quyết xung đột bằng cơ chế **Last-Writer-Wins**, dựa trên dấu thời gian ghi nội bộ. [8]

Ngoài ra, các giao dịch DynamoDB trong MREC chỉ có tính nguyên tử trong phạm vi Region thực hiện giao dịch. Những thay đổi thuộc giao dịch được sao chép riêng lẻ, do đó Region khác có thể tạm thời chỉ nhìn thấy một phần dữ liệu của giao dịch.

Điều này đặc biệt quan trọng với hệ thống đơn hàng có nhiều bản ghi liên quan cần được cập nhật đồng thời.

Vì vậy, cơ sở dữ liệu hỗ trợ sao chép dữ liệu đa vùng, nhưng ứng dụng vẫn phải thiết kế cơ chế kiểm soát giao dịch và tính nhất quán phù hợp.

## 4. CÁCH HỆ THỐNG XỬ LÝ KHI XẢY RA FAILOVER

### 4.1. Phát hiện API Endpoint không còn khỏe mạnh

Amazon Route 53 sử dụng Health Check để giám sát các API Gateway endpoint tại cả Primary Region và Secondary Region.

Trong kiến trúc tham khảo của AWS, Health Check sử dụng cấu hình sau:

| Cấu hình | Giá trị |
|---|---|
| Giao thức | HTTPS |
| Endpoint | API Gateway `execute-api` domain theo Region |
| Đường dẫn tài nguyên | `/Prod/health` |
| Cổng | 443 |
| Chu kỳ kiểm tra | 30 giây |
| Ngưỡng thất bại | 3 lần |

Mỗi Health Check được liên kết với bản ghi Failover tương ứng. [1]

Trong điều kiện bình thường, Route 53 đánh giá Primary endpoint ở trạng thái khỏe mạnh và trả về bản ghi Primary.

Khi Primary endpoint không khỏe mạnh và Secondary endpoint vẫn hoạt động, Route 53 có thể trả về bản ghi Secondary cho những truy vấn DNS mới.

Đối với Health Check sử dụng HTTP/HTTPS, Route 53 yêu cầu thiết lập kết nối thành công và nhận được phản hồi HTTP trong khoảng thời gian cho phép.

Một chi tiết quan trọng về bảo mật là HTTPS Health Check của Route 53 không xác minh chứng chỉ SSL/TLS có hợp lệ hay đã hết hạn hay không. Vì vậy, không nên xem Health Check là cơ chế kiểm tra tính hợp lệ của chứng chỉ. [2]

Health Check cũng chỉ đánh giá endpoint và các điều kiện được cấu hình để giám sát.

Ví dụ, nếu `/Prod/health` trả về HTTP 200 ngay khi API Gateway phản hồi, Route 53 vẫn có thể đánh giá endpoint là khỏe mạnh mặc dù một dịch vụ phụ thuộc như EventBridge, SQS, Lambda hoặc DynamoDB đang gặp sự cố.

Do đó, endpoint Health Check cần được thiết kế dựa trên yêu cầu vận hành thực tế của ứng dụng.

Cũng cần phân biệt endpoint API không khỏe mạnh với tình trạng toàn bộ AWS Region ngừng hoạt động. Kiến trúc đưa ra quyết định định tuyến dựa trên Health Check đã cấu hình, chứ không trực tiếp phát hiện mọi dịch vụ trong một Region có gặp sự cố hay không.

### 4.2. Tìm hiểu thời gian phát hiện sự cố và DNS TTL

Trong cấu hình tham khảo của AWS, Health Check sử dụng chu kỳ 30 giây và ngưỡng thất bại là ba lần kiểm tra liên tiếp.

Có thể thực hiện phép tính đơn giản:

**30 giây × 3 lần kiểm tra thất bại = khoảng 90 giây.**

Tuy nhiên, đây chỉ là thời gian phát hiện sự cố ước tính theo phép tính đơn giản, không phải thời gian khôi phục được bảo đảm cho toàn bộ ứng dụng.

Route 53 sử dụng các Health Checker tại nhiều vị trí và tổng hợp kết quả để đánh giá trạng thái endpoint. DNS TTL, cơ chế lưu cache của DNS Resolver và mức độ sẵn sàng của Secondary Region cũng ảnh hưởng đến thời gian chuyển đổi tổng thể. [2]

Trong bài hướng dẫn tham khảo, AWS đề xuất chờ khoảng 2–3 phút sau khi mô phỏng Primary endpoint gặp sự cố trước khi kiểm tra kết quả Failover. Đây là kết quả quan sát theo cấu hình ví dụ, không phải cam kết thời gian Failover cho mọi ứng dụng. [1]

DNS TTL cũng là yếu tố cần quan tâm.

Đối với các Failover record có liên kết Health Check, AWS khuyến nghị cấu hình TTL từ 60 giây trở xuống để DNS Resolver có thể phản hồi nhanh hơn trước những thay đổi về trạng thái endpoint. [3]

Tuy nhiên, hành vi lưu cache DNS có thể khác nhau giữa các DNS Resolver đệ quy, trình duyệt, hệ điều hành và ứng dụng.

Vì vậy, không phải tất cả khách hàng đều nhất thiết truy cập được Secondary Region tại cùng một thời điểm.

### 4.3. Chuyển hướng các yêu cầu mới sang Secondary Region

Khi Route 53 xác định bản ghi Primary không khỏe mạnh và bản ghi Secondary vẫn khỏe mạnh, các truy vấn DNS mới có thể nhận được endpoint Secondary.

Ứng dụng của khách hàng sau đó thiết lập kết nối đến API Gateway tại Secondary Region.

Yêu cầu đặt hàng mới được xử lý thông qua quy trình riêng của Secondary Region:

1. API Gateway tiếp nhận yêu cầu HTTP.
2. API Gateway gửi sự kiện đến EventBridge bus trong Region thông qua `PutEvents`.
3. EventBridge đánh giá các quy tắc đã cấu hình.
4. Những sự kiện phù hợp được chuyển đến SQS queue của Region.
5. Lambda lấy và xử lý thông điệp.
6. Lambda ghi kết quả vào bản sao DynamoDB cục bộ.
7. DynamoDB Global Tables sao chép dữ liệu đến các Region khác đã cấu hình.

Nhờ đó, Secondary Region có thể tiếp nhận và xử lý các yêu cầu mới mà không phụ thuộc vào API Gateway, EventBridge bus, SQS queue hoặc Lambda function tại Primary Region.

Đây là mục đích chính của việc duy trì các thành phần xử lý độc lập theo từng Region.

Tuy nhiên, một số khách hàng vẫn có thể sử dụng kết quả DNS đã được lưu cache trước đó và tiếp tục gửi yêu cầu đến Primary endpoint trong thời gian chuyển đổi.

Ứng dụng phía khách hàng cần hỗ trợ xử lý timeout, phân giải lại DNS và cơ chế thử lại có kiểm soát.

Đặc biệt, Business-level Idempotency Key phải được giữ nguyên qua các lần thử lại để tránh tạo đơn hàng trùng lặp.

### 4.4. Điều gì xảy ra với các thông điệp đang chờ trong hàng đợi Primary?

Một trong những giới hạn quan trọng của kiến trúc là mỗi Region có một SQS queue riêng.

SQS queue tại Primary Region không tự động được sao chép sang SQS queue tại Secondary Region.

Nếu một sự kiện đặt hàng đã được tiếp nhận và đưa vào SQS queue tại Primary nhưng chưa được xử lý, thông điệp đó sẽ không tự động xuất hiện trong hàng đợi Secondary sau khi DNS Failover xảy ra.

Thông điệp ban đầu vẫn gắn với SQS queue tại Primary Region. Khả năng truy cập và tiếp tục xử lý phụ thuộc vào trạng thái hoạt động của Region ban đầu và các dịch vụ liên quan.

Đối với cửa hàng trực tuyến, điều này tạo ra yêu cầu cần có quy trình đối chiếu nghiệp vụ.

Ứng dụng cần phân biệt:

- Đơn hàng đã được xử lý thành công.
- Đơn hàng vẫn đang chờ trong hàng đợi Primary.
- Yêu cầu đã được tiếp nhận nhưng chưa có kết quả xử lý cuối cùng.
- Yêu cầu khách hàng đã gửi lại thông qua Secondary Region.

Một phương án là duy trì bản ghi trạng thái đơn hàng bằng một mã định danh nghiệp vụ ổn định.

Sau khi Failover, ứng dụng có thể so sánh các bản ghi đơn hàng hiện có, xác định những yêu cầu chưa hoàn tất và quyết định những nghiệp vụ nào cần được xử lý lại.

Doanh nghiệp cũng có thể xem xét xây dựng thêm cơ chế phục hồi thông điệp giữa các Region nếu ứng dụng có yêu cầu khôi phục nghiêm ngặt hơn.

Tuy nhiên, đây là phần mở rộng của kiến trúc cơ bản. DNS Failover không tự động di chuyển nội dung của SQS queue giữa các Region.

### 4.5. Vì sao một số khách hàng vẫn có thể gặp lỗi trong quá trình chuyển đổi?

Ngay cả khi Route 53 đã đánh dấu Primary endpoint không khỏe mạnh, một số khách hàng vẫn có thể tiếp tục sử dụng kết quả DNS đã được lưu cache.

Trình duyệt, hệ điều hành, ứng dụng hoặc DNS Resolver đệ quy có thể giữ lại thông tin về endpoint cũ.

Các kết nối mạng đang tồn tại cũng không tự động được chuyển sang Secondary Region.

Do đó, một số yêu cầu có thể tiếp tục được gửi đến Primary endpoint và thất bại trong thời gian chuyển đổi.

Ứng dụng cần triển khai cơ chế xử lý timeout phù hợp, phân giải lại DNS và thử lại yêu cầu có kiểm soát.

Đối với giao dịch thương mại điện tử, việc giữ nguyên Idempotency Key qua các lần thử lại đặc biệt quan trọng vì phản hồi thất bại không nhất thiết đồng nghĩa với việc yêu cầu ban đầu chưa từng được tiếp nhận hoặc xử lý.

## 5. FAILBACK: CHUYỂN LƯU LƯỢNG TRỞ LẠI PRIMARY REGION

Sau khi API Gateway endpoint tại Primary Region hoạt động trở lại, Route 53 tiếp tục giám sát Health Check.

Khi Primary endpoint đáp ứng các điều kiện sức khỏe cần thiết, Route 53 có thể đánh giá bản ghi Primary là khỏe mạnh và ưu tiên sử dụng lại theo Failover Routing Policy.

Trong bài hướng dẫn tham khảo của AWS, tác giả khôi phục API Gateway stage và base-path mapping của Primary. Sau khoảng 2–3 phút, Health Check chuyển sang trạng thái khỏe mạnh và lưu lượng được định tuyến trở lại Primary Region. [1]

Khoảng thời gian này chỉ áp dụng cho cấu hình tham khảo, không phải cam kết thời gian Failback cho những môi trường khác.

DNS caching có thể khiến một số khách hàng tiếp tục truy cập Secondary Region trong một khoảng thời gian sau khi bản ghi Primary đã khỏe mạnh trở lại.

Trong thời gian đó, những thay đổi được ghi vào DynamoDB tại Secondary Region tiếp tục được sao chép sang các bản sao khác theo chế độ nhất quán đã chọn.

Với MREC, quá trình sao chép diễn ra bất đồng bộ. Ứng dụng cần theo dõi trạng thái sao chép và xác minh dữ liệu cần thiết trước khi xem quá trình khôi phục là hoàn tất.

Chỉ số `ReplicationLatency` trong CloudWatch hỗ trợ nhận diện liệu dữ liệu có đang được truyền đến các bản sao khác trong phạm vi vận hành mong đợi hay không. [8]

Doanh nghiệp cũng cần kiểm tra những thông điệp còn tồn tại trong SQS queue của cả hai Region.

Ví dụ, hàng đợi Primary có thể vẫn chứa các đơn hàng được tiếp nhận trước khi xảy ra sự cố, trong khi hàng đợi Secondary có thể chứa những yêu cầu được gửi trong thời gian Failover.

Việc khôi phục API endpoint tại Primary không tự động đối chiếu các thông điệp này hoặc bảo đảm mọi đơn hàng đã trở về trạng thái nghiệp vụ nhất quán.

Một chiến lược Failback đáng tin cậy cần xem xét:

- API endpoint và những dịch vụ phụ thuộc quan trọng tại Primary đã hoạt động ổn định hay chưa.
- Primary Health Check đã trở lại trạng thái khỏe mạnh hay chưa.
- Dữ liệu cần thiết đã được sao chép đến bản sao cơ sở dữ liệu tại Primary hay chưa.
- Có còn thông điệp đang chờ trong SQS queue của hai Region hay không.
- Những đơn hàng chưa hoàn tất có cần được đối chiếu và xử lý lại hay không.
- Có phát sinh các thao tác nghiệp vụ trùng lặp hay không.
- Region nào sẽ tiếp tục đảm nhiệm việc ghi dữ liệu mới sau khi khôi phục.

Những yếu tố này giúp tránh tình trạng hệ thống được xem là đã khôi phục hoàn toàn chỉ vì DNS đã chuyển hướng trở lại Primary.

## 6. LỢI ÍCH VÀ NHỮNG HẠN CHẾ CỦA KIẾN TRÚC

### 6.1. Những lợi ích chính

**Giảm sự phụ thuộc vào một Region duy nhất**

Kiến trúc cung cấp endpoint thay thế khi API Gateway tại Primary Region bị đánh giá là không khỏe mạnh. Điều này hỗ trợ ứng dụng tiếp tục tiếp nhận các yêu cầu mới thông qua Secondary Region.

**Độc lập trong quy trình xử lý sự kiện tại từng Region**

Mỗi Region duy trì API Gateway, EventBridge bus, SQS queue và Lambda function riêng. Vì vậy, Secondary Region có thể xử lý các sự kiện mới được chuyển đến mà không phụ thuộc vào tài nguyên xử lý cục bộ tại Primary.

**Tách biệt quá trình tiếp nhận và xử lý nghiệp vụ**

EventBridge và SQS giúp tách biệt việc tiếp nhận sự kiện với quá trình thực thi logic nghiệp vụ phía sau. SQS đóng vai trò bộ đệm, cho phép Lambda xử lý thông điệp dựa trên năng lực thực tế.

**Tăng khả năng truy cập dữ liệu giữa các Region**

DynamoDB Global Tables sao chép dữ liệu ứng dụng đến các Region đã cấu hình. Điều này cho phép ứng dụng truy cập bản sao dữ liệu cục bộ khi cần hoạt động tại Region dự phòng.

**Tự động chuyển hướng DNS**

Route 53 Health Checks và Failover Routing có thể tự động thay đổi phản hồi DNS dựa trên trạng thái endpoint, giảm nhu cầu thay đổi cấu hình DNS thủ công khi xảy ra sự cố.

### 6.2. Những hạn chế kỹ thuật và rủi ro vận hành

Mặc dù mang lại nhiều lợi ích, kiến trúc vẫn tồn tại một số hạn chế cần được cân nhắc.

**DNS Failover không diễn ra tức thời**

Health Check cần thời gian để phát hiện sự cố. TTL và cơ chế lưu cache DNS cũng có thể khiến một số người dùng tiếp tục truy cập endpoint cũ. Các kết nối đang tồn tại không được tự động chuyển sang Region khác.

**Health Check không bảo đảm toàn bộ ứng dụng khỏe mạnh**

Việc giám sát API endpoint không nhất thiết xác minh được mọi dịch vụ phụ thuộc. Endpoint Health Check cần phản ánh đúng yêu cầu vận hành thực tế của ứng dụng.

**SQS không tự động sao chép thông điệp giữa các Region**

Những thông điệp đang chờ trong hàng đợi Primary không tự động được chuyển sang hàng đợi Secondary. Ứng dụng có thể cần cơ chế đối chiếu hoặc phục hồi thông điệp bổ sung.

**Lambda không bảo đảm xử lý chính xác một lần**

Thông điệp có thể được xử lý nhiều hơn một lần. Ứng dụng cần triển khai xử lý có tính Idempotent và cấu hình cơ chế quản lý lỗi phù hợp.

**MREC sao chép dữ liệu bất đồng bộ**

Bản sao Secondary có thể tạm thời chứa dữ liệu cũ hơn Primary. Các thao tác ghi đồng thời cũng có thể tạo ra xung đột dữ liệu.

**Idempotency đa vùng cần thiết kế bổ sung**

Business-level Idempotency Key là yếu tố quan trọng, nhưng các thao tác ghi có điều kiện tại từng Region không tự tạo ra cơ chế ngăn chặn trùng lặp nguyên tử trên toàn bộ hệ thống khi sử dụng MREC.

**Độ phức tạp vận hành tăng lên**

Việc duy trì hai bộ tài nguyên ứng dụng theo Region đòi hỏi thêm công việc quản lý hạ tầng, giám sát, phân quyền, bảo trì và lập kế hoạch khôi phục.

Doanh nghiệp cũng cần tính đến chi phí bổ sung để vận hành và duy trì tài nguyên tại nhiều Region.

### 6.3. Tìm hiểu RTO và RPO

Trước khi áp dụng kiến trúc Disaster Recovery, doanh nghiệp cần xác định hai mục tiêu quan trọng.

**Recovery Time Objective (RTO)** là khoảng thời gian gián đoạn tối đa mà doanh nghiệp có thể chấp nhận trước khi ứng dụng cần được khôi phục.

**Recovery Point Objective (RPO)** là mức dữ liệu tối đa mà doanh nghiệp chấp nhận có thể bị mất, thường được biểu diễn bằng khoảng thời gian tính từ thời điểm dữ liệu có thể khôi phục gần nhất đến thời điểm xảy ra sự cố.

Những mục tiêu này phụ thuộc vào mức độ quan trọng của ứng dụng cũng như ảnh hưởng kinh doanh khi hệ thống ngừng hoạt động hoặc mất dữ liệu. [10]

Thời gian phát hiện sự cố khoảng 90 giây trong cấu hình Health Check của ví dụ không thể được xem là RTO của toàn bộ ứng dụng.

RTO thực tế phụ thuộc vào nhiều yếu tố:

- Thời gian phát hiện sự cố.
- Quá trình phân giải DNS và lưu cache.
- Mức độ sẵn sàng của Secondary Region.
- Cơ chế thử lại của ứng dụng.
- Khả năng hoạt động của những dịch vụ phụ thuộc.
- Việc khôi phục các nghiệp vụ chưa hoàn tất.

Đối với DynamoDB Global Tables sử dụng MREC, quá trình sao chép dữ liệu diễn ra bất đồng bộ. Theo hướng dẫn của AWS, RPO của MREC phụ thuộc vào độ trễ sao chép, thường ở mức vài giây tùy Region và khối lượng công việc. Tuy nhiên, không có cam kết về độ trễ cố định. [8][9]

AWS cũng cung cấp chế độ **Multi-Region Strong Consistency (MRSC)** cho DynamoDB Global Tables.

MRSC cung cấp tính nhất quán mạnh giữa các Region tham gia và hỗ trợ RPO bằng 0 đối với mô hình Global Table của DynamoDB.

Tuy nhiên, MRSC có một số yêu cầu kiến trúc quan trọng:

- Phải được triển khai chính xác trên ba Region.
- Cấu hình có thể gồm ba bản sao hoặc hai bản sao và một Witness.
- Witness không hỗ trợ các thao tác đọc hoặc ghi dữ liệu của ứng dụng.
- Các thao tác ghi và đọc nhất quán mạnh cần giao tiếp liên Region, làm tăng độ trễ.
- MRSC không hỗ trợ các DynamoDB Transaction API.
- Các tổ hợp Region được hỗ trợ bị giới hạn trong những nhóm AWS Region nhất định. [8][9]

Vì vậy, MRSC không phải là phương án có thể thay thế đơn giản cho kiến trúc MREC hai Region được trình bày trong bài viết.

MRSC cũng không tự động bảo đảm không mất dữ liệu cho toàn bộ quy trình xử lý đơn hàng. Những thông điệp đang chờ trong SQS, yêu cầu chưa đến EventBridge và các nghiệp vụ chưa hoàn thành vẫn cần cơ chế khôi phục riêng.

Đối với ứng dụng thương mại điện tử, chế độ nhất quán phù hợp cần được lựa chọn dựa trên yêu cầu giao dịch, độ trễ có thể chấp nhận, khả năng hoạt động của các Region và mục tiêu khôi phục.

### 6.4. Lựa chọn Failover tự động hay thủ công?

Kiến trúc sử dụng Route 53 Health Checks để xác định Primary endpoint không khỏe mạnh và tự động thay đổi phản hồi DNS khi thỏa mãn điều kiện Failover.

Cách tiếp cận này có thể giảm nhu cầu can thiệp thủ công và hỗ trợ ứng dụng chuyển hướng yêu cầu mới nhanh hơn.

Tuy nhiên, không nên áp dụng Failover tự động nếu chưa thiết kế và đánh giá kỹ cơ chế Health Check.

Nếu Health Check chỉ kiểm tra một API endpoint giới hạn, kết quả có thể không phản ánh chính xác tình trạng vận hành của toàn bộ ứng dụng.

Một đánh giá sức khỏe không chính xác có thể dẫn đến việc chuyển Region không cần thiết.

Đối với một số ứng dụng nghiệp vụ quan trọng, cơ chế phê duyệt thủ công có thể phù hợp hơn. Đội ngũ vận hành có thể xác minh sự cố và cho phép Failover, trong khi các bước khôi phục kỹ thuật vẫn được tự động hóa.

Quyết định sử dụng Failover tự động hay thủ công nên dựa trên RTO, RPO, mức độ quan trọng của ứng dụng, độ tin cậy của Health Check và quy trình vận hành.

### 6.5. Chi phí cần cân nhắc

Kiến trúc Multi-Region cải thiện khả năng khôi phục nhưng cũng làm phát sinh thêm chi phí vận hành.

Những nhóm chi phí chính bao gồm:

| Nhóm chi phí | Thành phần có thể phát sinh chi phí |
|---|---|
| DNS và giám sát | Route 53 Health Checks và DNS Queries. |
| Xử lý API | Các yêu cầu Amazon API Gateway. |
| Chuyển giao sự kiện | Tiếp nhận và phân phối sự kiện qua EventBridge. |
| Hàng đợi thông điệp | Các yêu cầu SQS và thời gian lưu trữ thông điệp. |
| Điện toán | Số lần gọi và thời gian thực thi Lambda. |
| Cơ sở dữ liệu | Lưu trữ bản sao và đơn vị ghi được sao chép trong DynamoDB. |
| Giám sát | CloudWatch Metrics, Alarms và Log Storage. |
| Mạng | Các hoạt động truyền dữ liệu liên Region khác và lưu lượng dịch vụ của ứng dụng. |

DynamoDB Global Tables tính phí đối với các đơn vị ghi được sao chép tại mỗi Region có bản sao, cùng với các khoản phí lưu trữ và yêu cầu tương ứng.

Tuy nhiên, AWS không tính riêng phí truyền dữ liệu liên Region đối với hoạt động sao chép dữ liệu được thực hiện bởi DynamoDB Global Tables. [11]

Tổng chi phí phụ thuộc vào các Region được lựa chọn, lưu lượng công việc, chế độ dung lượng, tần suất yêu cầu và số lượng tài nguyên được duy trì tại Secondary Region.

Doanh nghiệp nên so sánh những khoản chi phí này với thiệt hại kinh doanh có thể xảy ra khi dịch vụ bị gián đoạn trước khi lựa chọn triển khai Multi-Region.

### 6.6. Khi nào nên sử dụng kiến trúc này?

Kiến trúc Multi-Region Event-Driven Failover phù hợp để xem xét đối với những ứng dụng:

- Cần một endpoint thay thế khi Primary Region không còn khả năng phục vụ.
- Sử dụng quy trình xử lý hướng sự kiện, có thể tách biệt thành các giai đoạn tiếp nhận, đưa vào hàng đợi và xử lý nền.
- Cần khả năng truy cập dữ liệu được sao chép giữa các Region.
- Có thể triển khai cơ chế Idempotency ở cấp ứng dụng và đối chiếu nghiệp vụ.
- Có đủ nguồn lực để vận hành, giám sát và duy trì nhiều môi trường theo Region.

Đối với những ứng dụng quy mô nhỏ chỉ cần khả năng chịu lỗi trong một Region, kiến trúc Multi-AZ có thể là lựa chọn phù hợp hơn.

Triển khai Multi-Region làm tăng chi phí và độ phức tạp vận hành. Vì vậy, kiến trúc cần được lựa chọn dựa trên yêu cầu duy trì hoạt động kinh doanh thay vì chỉ dựa vào số lượng dịch vụ AWS có thể kết hợp.

## 7. KẾT LUẬN

Multi-Region Event-Driven Failover là một phương án giúp giảm sự phụ thuộc của ứng dụng vào một AWS Region duy nhất.

Thông qua việc kết hợp Amazon Route 53, Amazon API Gateway, Amazon EventBridge, Amazon SQS, AWS Lambda và Amazon DynamoDB Global Tables, kiến trúc cho phép chuyển hướng các truy vấn DNS mới sang Secondary Region khi API endpoint tại Primary Region bị đánh giá là không khỏe mạnh.

Trong tình huống cửa hàng thương mại điện tử, Secondary Region duy trì quy trình xử lý sự kiện riêng, giúp tiếp nhận những yêu cầu đặt hàng mới và xử lý thông qua các tài nguyên cục bộ cùng bản sao DynamoDB tại Region đó.

Tuy nhiên, việc duy trì thêm một Region không tự động bảo đảm dịch vụ hoạt động liên tục hoặc không mất dữ liệu.

DNS Failover có độ trễ phát hiện sự cố và lưu cache. SQS queue giữa các Region hoạt động độc lập. Lambda có thể xử lý thông điệp nhiều hơn một lần. DynamoDB Global Tables sử dụng MREC sao chép dữ liệu bất đồng bộ và có thể phát sinh xung đột khi ghi đồng thời.

Một chiến lược khôi phục đáng tin cậy cần xem xét toàn bộ quy trình nghiệp vụ thay vì chỉ tập trung vào khả năng hoạt động của hạ tầng.

Doanh nghiệp cần xác định RTO và RPO, thiết kế Health Check phù hợp, duy trì Idempotency Key ở cấp nghiệp vụ, xây dựng quy trình đối chiếu những thông điệp chưa hoàn tất và thường xuyên đánh giá chi phí cũng như yêu cầu vận hành của môi trường dự phòng.

Cuối cùng, hiệu quả của kiến trúc Multi-Region không chỉ phụ thuộc vào việc có thêm một Region dự phòng mà còn phụ thuộc vào cách ứng dụng quản lý yêu cầu, dữ liệu và giao dịch nghiệp vụ trong suốt quá trình xảy ra sự cố và khôi phục hệ thống.

## TÀI LIỆU THAM KHẢO

[1] AWS Compute Blog – *Multi-Region event-driven failover architecture with Amazon EventBridge and Route 53* (01/06/2026).  
https://aws.amazon.com/blogs/compute/multi-region-event-driven-failover-architecture-with-amazon-eventbridge-and-route-53/

[2] Amazon Route 53 Developer Guide – *How Amazon Route 53 determines whether a health check is healthy*.  
https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-determining-health-of-endpoints.html

[3] Amazon Route 53 Developer Guide – *Values specific for failover records*.  
https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-values-failover.html

[4] Amazon EventBridge User Guide – *Sending events with PutEvents*.  
https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-putevents.html

[5] Amazon EventBridge User Guide – *Rules in Amazon EventBridge*.  
https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html

[6] AWS Lambda Developer Guide – *Using Lambda with Amazon SQS*.  
https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html

[7] AWS Lambda Developer Guide – *Handling errors for an SQS event source in Lambda*.  
https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html

[8] Amazon DynamoDB Developer Guide – *Overview of DynamoDB Global Tables*.  
https://docs.aws.amazon.com/prescriptive-guidance/latest/dynamodb-global-tables/overview.html

[9] Amazon DynamoDB Developer Guide – *Global tables: multi-active, multi-Region replication*.  
https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html

[10] AWS Well-Architected Framework – *Availability and recovery objectives*.  
https://docs.aws.amazon.com/wellarchitected/latest/framework/rel-availability-and-recovery-objectives.html

[11] Amazon DynamoDB Developer Guide – *Understanding Amazon DynamoDB billing for global tables*.  
https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/global-tables-billing.html