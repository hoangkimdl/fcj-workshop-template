---
title: "Giới thiệu Workshop"
date: 2026-12-20T00:00:00+07:00
weight: 10
chapter: false
pre: " <b> 5.1. </b> "
---

# 5.1. Giới thiệu Workshop

## 5.1.1. Bài toán thực tế

Trong một tổ chức, quy trình nghỉ việc của nhân viên thường liên quan đến nhiều bộ phận khác nhau, đặc biệt là bộ phận Nhân sự (Human Resources – HR), bộ phận Công nghệ thông tin (Information Technology – IT) và bộ phận Tài chính (Finance). Mỗi bộ phận đảm nhận những nhiệm vụ riêng và cần phối hợp với nhau để bảo đảm các thủ tục nghỉ việc được thực hiện đầy đủ trước ngày làm việc cuối cùng của nhân viên.

Cụ thể, bộ phận HR chịu trách nhiệm ghi nhận thông tin nhân viên, ngày làm việc cuối cùng và khởi tạo quy trình nghỉ việc. Bộ phận IT thực hiện các công việc liên quan đến tài khoản hệ thống, quyền truy cập và thiết bị được cấp phát. Trong khi đó, bộ phận Finance phụ trách kiểm tra những công việc liên quan đến tài sản, công nợ và các thủ tục tài chính còn tồn đọng.

Trong trường hợp các bộ phận quản lý quy trình thông qua email, bảng tính hoặc các kênh trao đổi riêng lẻ, thông tin về tiến độ xử lý có thể bị phân tán tại nhiều nơi. Người quản lý khó theo dõi trạng thái tổng thể của từng hồ sơ, xác định nhiệm vụ nào chưa hoàn thành và kiểm tra bộ phận chịu trách nhiệm xử lý. Bên cạnh đó, việc lưu trữ lịch sử thao tác và truy xuất thông tin khi cần đối chiếu cũng có thể mất nhiều thời gian.

Một vấn đề khác là hoạt động nhắc nhở hoàn thành nhiệm vụ thường phụ thuộc vào người quản lý hoặc nhân viên phụ trách. Khi số lượng hồ sơ tăng, việc theo dõi thời hạn và gửi thông báo thủ công có thể thiếu nhất quán, dẫn đến nguy cơ nhiệm vụ bị chậm trễ hoặc bỏ sót.

Từ những vấn đề trên, dự án đặt ra yêu cầu xây dựng một hệ thống quản lý tập trung quy trình nghỉ việc, cho phép HR khởi tạo hồ sơ, tự động tạo danh sách nhiệm vụ, phân chia công việc theo bộ phận và theo dõi tiến độ xử lý. Đồng thời, hệ thống cần hỗ trợ lưu trữ lịch sử thao tác và tự động gửi thông báo nhắc nhở khi nhiệm vụ đến hạn hoặc quá hạn.

Đây là cơ sở để xây dựng **Offboarding Gatekeeper-Lite**, một ứng dụng minh họa quy trình quản lý nghỉ việc, kết hợp giao diện web với các dịch vụ AWS nhằm thực hiện xác thực, xử lý nghiệp vụ, lưu trữ dữ liệu và tự động hóa hoạt động nhắc nhở.

## 5.1.2. Mục tiêu và phạm vi

### a. Mục tiêu

Offboarding Gatekeeper-Lite được xây dựng nhằm giải quyết bài toán quản lý quy trình nghỉ việc thông qua một giao diện tập trung và cơ chế phân quyền theo từng bộ phận. Dự án đồng thời là cơ hội thực hành việc kết hợp các dịch vụ điện toán đám mây AWS để triển khai một ứng dụng theo kiến trúc serverless.

Các mục tiêu cụ thể bao gồm:

- **Quản lý hồ sơ nghỉ việc:** Cho phép HR tạo hồ sơ mới, ghi nhận thông tin nhân viên, phòng ban và ngày làm việc cuối cùng.
- **Tự động khởi tạo checklist:** Khi hồ sơ được tạo, hệ thống tự động sinh 8 nhiệm vụ phục vụ quy trình bàn giao và xử lý nghỉ việc.
- **Phân quyền theo bộ phận:** Phân chia người dùng thành ba nhóm HR, IT và Finance; mỗi nhóm được phép thực hiện những chức năng phù hợp với vai trò.
- **Theo dõi tiến độ:** Cho phép người dùng xem trạng thái nhiệm vụ và cập nhật kết quả xử lý theo phạm vi được phân công.
- **Lưu trữ lịch sử thao tác:** Ghi nhận các sự kiện nghiệp vụ quan trọng để hỗ trợ kiểm tra và đối chiếu.
- **Tự động nhắc nhở:** Sử dụng EventBridge Scheduler và Sweeper Lambda để kiểm tra nhiệm vụ đến hạn hoặc quá hạn, sau đó gửi thông báo qua Amazon SNS.
- **Giám sát hoạt động:** Sử dụng Amazon CloudWatch để lưu nhật ký thực thi và hỗ trợ kiểm tra lỗi của các hàm Lambda.

### b. Phạm vi triển khai

Offboarding Gatekeeper-Lite là phiên bản minh họa phục vụ học tập và thực hành các dịch vụ AWS. Hệ thống tập trung vào quản lý workflow nghỉ việc, cơ chế phân quyền và tự động hóa thông báo, không thay thế một hệ thống quản trị nhân sự chính thức.

Phạm vi triển khai hiện tại được xác định như sau:

| Thành phần | Phạm vi triển khai |
|---|---|
| Frontend | Xây dựng bằng React.js và Vite, chạy trên máy tính cá nhân tại môi trường local trong phiên demo. |
| Xác thực người dùng | Sử dụng Amazon Cognito để quản lý tài khoản và ba nhóm người dùng HR, IT, Finance. |
| Backend API | Sử dụng AWS Lambda kết hợp Amazon API Gateway HTTP API để xử lý các nghiệp vụ của hệ thống. |
| Cơ sở dữ liệu | Sử dụng Amazon DynamoDB để lưu trữ hồ sơ nghỉ việc, nhiệm vụ, dữ liệu kiểm soát workflow và lịch sử thao tác. |
| Thông báo | Sử dụng Amazon SNS để phân phối email nhắc nhở đến địa chỉ đã đăng ký. |
| Tự động hóa | Sử dụng Amazon EventBridge Scheduler để kích hoạt Sweeper Lambda theo lịch mỗi giờ. |
| Giám sát | Sử dụng Amazon CloudWatch để lưu nhật ký thực thi và hỗ trợ theo dõi hoạt động của Lambda. |
| Phân quyền dịch vụ | Sử dụng AWS IAM để quản lý quyền triển khai và quyền thực thi giữa các thành phần. |

Để bảo đảm nội dung báo cáo phản ánh đúng sản phẩm, Workshop giới hạn phạm vi theo những điều kiện sau:

- Hệ thống không tích hợp với HRIS hoặc các nền tảng quản lý nhân sự bên ngoài.
- Dữ liệu nhân viên được sử dụng trong quá trình thử nghiệm và trình diễn là dữ liệu giả lập, không phải thông tin nhân sự thực tế.
- Frontend React/Vite được chạy trên môi trường local trong phiên demo, không mô tả là đã triển khai hosting trên Amazon S3 hoặc Amazon CloudFront.
- Các tài nguyên Backend và dịch vụ hỗ trợ được triển khai trên AWS tại Region Asia Pacific (Singapore) – `ap-southeast-1`.
- Thành phần nhắc nhở tự động sử dụng EventBridge Scheduler, Sweeper Lambda và SNS. Cấu hình Target hiện tại chưa có SQS Dead Letter Queue được xác nhận, do đó Workshop không mô tả SQS DLQ là một tài nguyên đã triển khai.
- Phạm vi Workshop tập trung vào những tài nguyên và chức năng đã được triển khai hoặc kiểm chứng trong môi trường dự án, không giả định các chức năng chưa có trong phiên bản hiện tại.

## 5.1.3. Giải pháp đề xuất

Để giải quyết bài toán quản lý quy trình nghỉ việc, Offboarding Gatekeeper-Lite sử dụng giao diện web kết hợp với các dịch vụ AWS. Mỗi dịch vụ đảm nhận một vai trò riêng, tạo thành một quy trình xử lý thống nhất từ xác thực người dùng, tiếp nhận yêu cầu, xử lý dữ liệu đến tự động gửi thông báo.

### a. Các thành phần của hệ thống

| Thành phần | Dịch vụ/công nghệ | Vai trò trong hệ thống |
|---|---|---|
| Giao diện người dùng | React.js, Vite | Cung cấp giao diện để HR, IT và Finance đăng nhập, theo dõi hồ sơ và xử lý nhiệm vụ. |
| Xác thực người dùng | Amazon Cognito | Quản lý tài khoản, xác thực đăng nhập và tổ chức người dùng theo các nhóm `hr`, `it`, `finance`. |
| Tiếp nhận API | Amazon API Gateway – HTTP API | Tiếp nhận các request từ Frontend, xác thực JWT thông qua JWT Authorizer và chuyển request hợp lệ đến Lambda API. |
| Xử lý nghiệp vụ | AWS Lambda API | Thực hiện các nghiệp vụ tạo hồ sơ, truy vấn dữ liệu, hoàn thành nhiệm vụ và miễn thực hiện nhiệm vụ. |
| Lưu trữ dữ liệu | Amazon DynamoDB | Lưu thông tin hồ sơ, checklist, trạng thái nhiệm vụ, audit log và các bản ghi phục vụ kiểm soát workflow. |
| Lập lịch tự động | Amazon EventBridge Scheduler | Kích hoạt Sweeper Lambda định kỳ mỗi giờ mà không cần người dùng thực hiện thao tác thủ công. |
| Xử lý nhắc nhở | AWS Lambda Sweeper | Truy vấn các nhiệm vụ đang mở, xác định cấp độ nhắc nhở, kiểm soát việc gửi thông báo lặp và publish thông báo đến SNS. |
| Phân phối thông báo | Amazon SNS | Gửi email nhắc nhở đến các địa chỉ đã đăng ký nhận thông báo. |
| Giám sát và nhật ký | Amazon CloudWatch | Lưu trữ nhật ký thực thi của Lambda và hỗ trợ kiểm tra trạng thái hoạt động, lỗi phát sinh. |
| Quản lý quyền | AWS IAM | Kiểm soát quyền truy cập của danh tính triển khai, Lambda Execution Role và EventBridge Scheduler Execution Role. |

### b. Vai trò của cơ sở dữ liệu

Amazon DynamoDB được sử dụng theo mô hình Single-table Design, trong đó nhiều loại bản ghi workflow được lưu trữ trong cùng một bảng.

Bảng dữ liệu chính của hệ thống:

`offboarding-gatekeeper-dev`

Các loại bản ghi chính bao gồm:

| Loại bản ghi | Vai trò |
|---|---|
| META | Lưu thông tin tổng quan của hồ sơ nghỉ việc, nhân viên, phòng ban, ngày làm việc cuối cùng và trạng thái workflow. |
| TASK | Lưu thông tin từng nhiệm vụ trong checklist, bộ phận phụ trách, thời hạn và trạng thái xử lý. |
| AUDIT | Lưu lịch sử các thao tác và sự kiện nghiệp vụ quan trọng. |
| Employee Guard | Hỗ trợ kiểm soát việc tạo trùng workflow cho cùng một nhân viên. |

Mỗi hồ sơ nghỉ việc mới được khởi tạo 11 bản ghi ban đầu, bao gồm 1 bản ghi META, 8 bản ghi TASK, 1 bản ghi AUDIT và 1 bản ghi Employee Guard.

Ngoài khóa chính gồm `PK` và `SK`, bảng còn sử dụng Global Secondary Index có tên `OpenTasksDueIndex`. Index này hỗ trợ Sweeper Lambda truy vấn các nhiệm vụ đang mở theo thông tin được lập chỉ mục, phục vụ quá trình kiểm tra thời hạn và xác định nhiệm vụ cần nhắc nhở.

### c. Các API nghiệp vụ chính

Amazon API Gateway cung cấp các HTTP API để Frontend giao tiếp với Backend. Các route hiện tại gồm:

| Phương thức | Endpoint | Chức năng |
|---|---|---|
| POST | `/departures` | Tạo hồ sơ nghỉ việc mới, dành cho HR. |
| GET | `/departures` | Lấy danh sách hồ sơ nghỉ việc, dành riêng cho HR. |
| GET | `/departures/{departureId}` | Truy vấn thông tin chi tiết hồ sơ và các nhiệm vụ liên quan. |
| POST | `/departures/{departureId}/tasks/{taskId}/complete` | Cập nhật nhiệm vụ thành hoàn thành. |
| POST | `/departures/{departureId}/tasks/{taskId}/waive` | Cập nhật nhiệm vụ thành miễn thực hiện theo nghiệp vụ. |

Các route được bảo vệ bằng JWT Authorizer. Sau khi xác thực token, Lambda API tiếp tục kiểm tra vai trò người dùng và áp dụng quy tắc xử lý tương ứng.

Việc xác thực token và phân quyền nghiệp vụ là hai bước khác nhau: JWT Authorizer xác minh token hợp lệ, trong khi Backend kiểm tra vai trò và phạm vi dữ liệu mà người dùng được phép truy cập.

## 5.1.4. Luồng xử lý nghiệp vụ

Hệ thống có hai luồng hoạt động chính: luồng quản lý hồ sơ nghỉ việc và luồng tự động nhắc nhở nhiệm vụ.

### a. Luồng đăng nhập và xử lý hồ sơ nghỉ việc

Quy trình xử lý bắt đầu khi người dùng truy cập Frontend và đăng nhập bằng tài khoản được quản lý bởi Amazon Cognito.

**Bước 1. Xác thực người dùng**

Người dùng truy cập giao diện React/Vite và đăng nhập bằng tài khoản tương ứng với vai trò HR, IT hoặc Finance. Amazon Cognito kiểm tra thông tin xác thực và cấp token JWT sau khi đăng nhập thành công.

**Bước 2. Gửi yêu cầu từ Frontend**

Frontend sử dụng token được cấp để gửi request đến API Gateway. Token được truyền trong header `Authorization` để phục vụ quá trình xác thực.

**Bước 3. Kiểm tra JWT**

Amazon API Gateway sử dụng JWT Authorizer để kiểm tra token dựa trên Cognito User Pool và App Client đã được cấu hình. Những request không có token hoặc có token không hợp lệ sẽ không được chuyển đến Backend để xử lý nghiệp vụ.

**Bước 4. Chuyển request đến Lambda API**

Sau khi xác thực thành công, API Gateway chuyển request đến AWS Lambda API thông qua Integration đã cấu hình.

**Bước 5. Kiểm tra vai trò và xử lý nghiệp vụ**

Lambda API xác định thông tin người dùng từ JWT claims, kiểm tra vai trò và áp dụng quy tắc phân quyền.

Ví dụ:

- HR được phép tạo hồ sơ và xem danh sách hồ sơ nghỉ việc.
- IT chỉ được xem và xử lý các nhiệm vụ được phân công cho bộ phận IT.
- Finance chỉ được xem và xử lý các nhiệm vụ được phân công cho bộ phận Finance.

Đối với API lấy danh sách hồ sơ tổng thể, hệ thống chỉ cho phép người dùng thuộc vai trò HR truy cập.

**Bước 6. Lưu trữ thông tin hồ sơ**

Khi HR tạo một hồ sơ nghỉ việc mới, Lambda API xử lý dữ liệu đầu vào, khởi tạo 8 nhiệm vụ checklist và tạo các bản ghi workflow liên quan trong DynamoDB.

Các bản ghi ban đầu gồm 1 META, 8 TASK, 1 AUDIT và 1 Employee Guard, tổng cộng 11 bản ghi.

**Bước 7. Theo dõi và cập nhật nhiệm vụ**

IT và Finance đăng nhập vào hệ thống để xem các nhiệm vụ được phân công. Người dùng có thể cập nhật trạng thái hoàn thành hoặc miễn thực hiện nhiệm vụ theo quyền được cấp.

Lambda API kiểm tra quyền và cập nhật các bản ghi tương ứng trong DynamoDB. Những thao tác quan trọng được ghi nhận trong Audit Log để hỗ trợ truy xuất lịch sử.

### b. Luồng tự động nhắc nhở

Bên cạnh luồng xử lý trực tiếp từ người dùng, hệ thống triển khai một quy trình nền để kiểm tra các nhiệm vụ đang mở và gửi thông báo nhắc nhở.

**Bước 1. Kích hoạt theo lịch**

Amazon EventBridge Scheduler được cấu hình với biểu thức:

`rate(1 hour)`

Scheduler sử dụng múi giờ UTC và gọi Sweeper Lambda theo chu kỳ mỗi giờ.

**Bước 2. Truy vấn nhiệm vụ**

Sau khi được kích hoạt, Sweeper Lambda kết nối với DynamoDB và truy vấn `OpenTasksDueIndex` để tìm các nhiệm vụ đang mở cần kiểm tra thời hạn.

**Bước 3. Xác định cấp độ nhắc nhở**

Sweeper Lambda so sánh thời điểm hiện tại với thời hạn của từng nhiệm vụ để xác định cấp độ nhắc nhở phù hợp.

Mã nguồn hiện tại sử dụng bốn cấp độ:

| Cấp độ | Điều kiện thời gian |
|---|---|
| Level 0 | Trong vòng 24 giờ trước thời điểm đến hạn. |
| Level 1 | Từ thời điểm đến hạn đến dưới 24 giờ quá hạn. |
| Level 2 | Từ 24 giờ đến dưới 72 giờ quá hạn. |
| Level 3 | Từ 72 giờ quá hạn trở lên. |

**Bước 4. Kiểm soát trạng thái thông báo**

Trước khi gửi thông báo, Sweeper Lambda sử dụng cơ chế claim và cập nhật có điều kiện trên DynamoDB nhằm hạn chế trường hợp nhiều lần chạy gửi lặp cùng một cấp độ nhắc nhở cho một nhiệm vụ.

**Bước 5. Gửi email thông báo**

Đối với nhiệm vụ đủ điều kiện, Sweeper Lambda publish nội dung thông báo đến Amazon SNS Topic. SNS tiếp nhận thông báo và phân phối email đến các địa chỉ đã đăng ký Subscription.

**Bước 6. Ghi nhận và giám sát**

Kết quả thực thi được ghi vào CloudWatch Logs. Những thay đổi liên quan đến trạng thái nhắc nhở và lịch sử workflow được xử lý theo logic của Sweeper và lưu trữ trong DynamoDB.

Cần lưu ý rằng việc publish SNS và cập nhật DynamoDB là các thao tác qua nhiều dịch vụ, do đó cơ chế hiện tại được mô tả là at-least-once có kiểm soát trùng lặp, không khẳng định bảo đảm exactly-once tuyệt đối.

### c. Sơ đồ kiến trúc triển khai

Sơ đồ kiến trúc cần thể hiện đầy đủ các thành phần và mối liên hệ giữa chúng theo hệ thống thực tế.

**Hình 5.1. Sơ đồ kiến trúc triển khai Offboarding Gatekeeper-Lite trên AWS.**

![Kiến trúc triển khai Offboarding Gatekeeper-Lite trên AWS](../../../images/Kientructongquat-architecture-v2.png)

*Hình 5.1. Kiến trúc tổng thể và luồng xử lý của hệ thống Offboarding Gatekeeper-Lite.*

**Ghi chú hoàn thiện sơ đồ trước khi đưa vào báo cáo:**

- Thể hiện Frontend React/Vite chạy trên máy phát triển local, kết nối đến AWS qua HTTPS.
- Thể hiện Amazon Cognito và ba nhóm người dùng `hr`, `it`, `finance`.
- Thể hiện API Gateway HTTP API và đầy đủ 5 API routes.
- Thể hiện JWT Authorizer liên kết với Cognito User Pool và App Client.
- Thể hiện hai AWS Lambda riêng biệt: Lambda API và Lambda Sweeper Worker.
- Thể hiện DynamoDB Table `offboarding-gatekeeper-dev` cùng Global Secondary Index `OpenTasksDueIndex`.
- Thể hiện EventBridge Scheduler sử dụng lịch `rate(1 hour)`, múi giờ UTC và target là Sweeper Lambda.
- Thể hiện SNS Topic và luồng gửi email đến người đăng ký.
- Thể hiện CloudWatch Logs phục vụ giám sát hoạt động của Lambda.
- Thể hiện các IAM Execution Role và quan hệ quyền truy cập ở mức phù hợp.
- Không vẽ SQS Dead Letter Queue hoặc các thành phần chưa được triển khai và xác nhận trong môi trường hiện tại.
- Trạng thái hoàn tất hồ sơ phải sử dụng `COMPLETED`, không sử dụng `CLOSED`.

## 5.1.5. Kết quả mong đợi

Sau khi hoàn thành Workshop, người thực hiện có thể hiểu được kiến trúc và cách phối hợp giữa các dịch vụ AWS trong Offboarding Gatekeeper-Lite, đồng thời thực hiện các thao tác kiểm tra, triển khai và vận hành hệ thống theo đúng phạm vi đã xác định.

Các kết quả mong đợi bao gồm:

- Kiểm tra được cấu hình và trạng thái các tài nguyên AWS đang được sử dụng, gồm Amazon DynamoDB, Amazon Cognito, AWS IAM, AWS Lambda, API Gateway, Amazon SNS và Amazon EventBridge Scheduler.
- Chuẩn bị được môi trường phát triển local, cài đặt các thư viện cần thiết, chạy kiểm thử Backend và thực hiện `sam validate --lint`, `sam build`.
- Triển khai và kiểm tra CloudFormation Stack riêng phục vụ thành phần nhắc nhở tự động bằng AWS SAM.
- Cấu hình được Frontend React/Vite để kết nối với Cognito và API Gateway.
- Thực hiện kiểm thử các chức năng theo ba vai trò HR, IT và Finance, bao gồm tạo hồ sơ, xem nhiệm vụ, cập nhật trạng thái và kiểm tra quyền truy cập.
- Đối chiếu được các bản ghi hồ sơ, nhiệm vụ và Audit Log được lưu trữ trong DynamoDB.
- Xác minh được hoạt động của EventBridge Scheduler, Sweeper Lambda và quá trình gửi email qua Amazon SNS.
- Kiểm tra được nhật ký thực thi của các hàm Lambda thông qua Amazon CloudWatch.
- Ước tính chi phí sử dụng AWS theo một workload giả định có ghi rõ các thông số đầu vào, đồng thời xác định các biện pháp tối ưu phù hợp.
- Thực hiện được quy trình dọn dẹp tài nguyên AWS sau khi hoàn thành demo và lưu trữ đầy đủ các minh chứng cần thiết.

Thông qua Workshop, người thực hiện có thể nắm được quy trình phát triển, triển khai và vận hành một ứng dụng serverless trên AWS, đồng thời hiểu rõ hơn vai trò của từng dịch vụ trong việc xây dựng một hệ thống quản lý workflow có phân quyền và tự động hóa.
