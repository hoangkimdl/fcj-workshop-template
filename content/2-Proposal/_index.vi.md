---
title: "Workshop - Offboarding Gatekeeper Lite"
date: 2026-11-30
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Offboarding Gatekeeper Lite
## Ứng dụng serverless điều phối checklist nghỉ việc và theo dõi tuân thủ

### 1. Tóm tắt workshop
Workshop giới thiệu Offboarding Gatekeeper Lite, ứng dụng nội bộ hỗ trợ HR, IT và Finance phối hợp thực hiện checklist khi một nhân viên nghỉ việc. Người tham dự sẽ theo dõi luồng tạo hồ sơ nghỉ việc, giao việc theo vai trò, cập nhật trạng thái, ghi nhận lịch sử và nhắc các nhiệm vụ gần đến hạn hoặc quá hạn.

Nội dung bám theo mã nguồn trong đồ án: API Python chạy trên AWS Lambda, Amazon API Gateway và Amazon DynamoDB; Amazon Cognito xác thực và phân nhóm người dùng; một Lambda worker được gọi theo lịch EventBridge Scheduler để kiểm tra hạn và gửi thông báo qua Amazon SNS. Giao diện dùng React/Vite và thư viện AWS Amplify. Mẫu checklist hiện có gồm 8 nhiệm vụ cho HR, IT và Finance.

Phạm vi cần trình bày chính xác: ứng dụng ghi nhận và điều phối công việc. Dù checklist có các việc như vô hiệu hóa tài khoản hay thu hồi quyền, ứng dụng không tự thực hiện những thao tác đó. Workshop trình bày lộ trình triển khai, sơ đồ kiến trúc và dự toán ngân sách theo kịch bản sử dụng dự kiến.

### 2. Vấn đề và giải pháp
*Vấn đề*  
Quy trình nghỉ việc thường liên quan nhiều bộ phận và nhiều đầu việc có hạn hoàn thành khác nhau. Khi theo dõi bằng trao đổi rời rạc hoặc bảng tính, HR khó nắm tình trạng tổng thể; IT và Finance khó biết việc nào thuộc trách nhiệm của mình; lịch sử xử lý và lý do bỏ qua nhiệm vụ cũng khó được tập trung.

*Giải pháp trong đồ án*  
HR tạo hồ sơ nghỉ việc. Hệ thống tạo các nhiệm vụ theo checklist, gán mỗi nhiệm vụ cho HR, IT hoặc Finance và lưu thời hạn. Thành viên có đúng vai trò có thể hoàn thành nhiệm vụ của mình; HR xem toàn bộ hồ sơ và có thể miễn trừ một nhiệm vụ đang mở kèm lý do. Các thay đổi trạng thái được ghi vào bản ghi audit. Worker định kỳ tìm nhiệm vụ đến hạn hoặc quá hạn và phát thông báo qua SNS.

*Giá trị kỳ vọng*  
Một nơi tập trung để theo dõi tiến độ, quyền xử lý theo vai trò, dấu vết thay đổi và nhắc hạn giúp các nhóm phối hợp nhất quán hơn. Workshop không đưa ra con số tiết kiệm thời gian, ROI hoặc chi phí đã xác nhận vì repo chưa có số liệu triển khai thực tế.

### 3. Kiến trúc giải pháp
Ứng dụng được chia thành giao diện web, API nghiệp vụ và worker nhắc hạn. Dữ liệu nhân viên trong demo phải là dữ liệu giả.

*Dịch vụ và thành phần*  
- *Amazon Cognito*: xác thực người dùng và cung cấp nhóm `hr`, `it`, `finance` trong JWT.
- *Amazon API Gateway HTTP API*: kiểm tra JWT bằng authorizer trước khi chuyển yêu cầu đến API.
- *AWS Lambda (API)*: xử lý tạo, liệt kê và xem hồ sơ nghỉ việc; hoàn thành hoặc miễn trừ nhiệm vụ; kiểm tra quyền ở tầng nghiệp vụ.
- *Amazon DynamoDB*: lưu hồ sơ, nhiệm vụ và audit trong một bảng; Global Secondary Index `OpenTasksDueIndex` hỗ trợ worker tìm nhiệm vụ đang mở theo hạn.
- *Amazon EventBridge Scheduler*: gọi Lambda worker theo lịch một giờ. Trong template hiện tại, lịch ở trạng thái `DISABLED` mặc định.
- *Amazon SNS*: nhận thông báo do worker phát. Kênh nhận thực tế cần được cấu hình subscription.
- *CloudWatch Logs*: lưu log cho API và worker theo cấu hình template.
- *React, Vite và AWS Amplify JS*: giao diện web và tích hợp xác thực. Hosting giao diện chưa được tạo trong `template.yaml`, nên cần triển khai/cấu hình riêng.
- *AWS SAM/CloudFormation*: mô tả và triển khai các tài nguyên backend. Tài nguyên lõi được bảo vệ bằng tham số `DeployCoreResources`, mặc định là `false`.

*Luồng dữ liệu*  
1. Người dùng đăng nhập; API Gateway xác thực JWT Cognito.
2. Lambda lấy danh tính và nhóm từ claim đã xác thực rồi kiểm tra quyền cho từng thao tác.
3. Khi HR tạo hồ sơ, API ghi metadata, các nhiệm vụ checklist, audit ban đầu và khóa ngăn tạo trùng hồ sơ đang hoạt động trong DynamoDB.
4. Khi nhiệm vụ được hoàn thành hoặc miễn trừ, giao dịch DynamoDB cập nhật trạng thái, số nhiệm vụ còn mở và bản ghi audit một cách nguyên tử.
5. Worker truy vấn chỉ mục nhiệm vụ đến hạn, dùng điều kiện cập nhật để chiếm quyền xử lý nhắc hạn, rồi phát thông báo lên SNS và lưu kết quả/audit.

### 4. Nội dung và triển khai workshop
*Các phần thực hành dự kiến*  
1. **Đọc kiến trúc và phạm vi**: lần theo luồng từ giao diện đến API và DynamoDB; phân biệt theo dõi nhiệm vụ với tự động thao tác trên tài khoản nhân viên.
2. **Danh tính và phân quyền**: xem Cognito groups, JWT authorizer, quyền HR/IT/Finance và cách API chỉ trả các nhiệm vụ mà vai trò được phép xem.
3. **Vòng đời hồ sơ và nhiệm vụ**: tạo hồ sơ bằng checklist 8 việc, xem hạn, hoàn thành nhiệm vụ đúng vai trò và miễn trừ có lý do bằng tài khoản HR.
4. **Tính toàn vẹn và audit**: xem cách giao dịch DynamoDB giữ nhất quán trạng thái nhiệm vụ, số việc còn mở và lịch sử; thảo luận tình huống hai người cập nhật cùng lúc.
5. **Nhắc hạn và quan sát hệ thống**: giải thích các mốc trước hạn, đến hạn, quá hạn 24 giờ và 72 giờ; xem EventBridge Scheduler, SNS, log và giới hạn giao nhận at-least-once.
6. **Triển khai và bằng chứng**: nếu có môi trường AWS dev phù hợp, triển khai theo template SAM, kiểm tra đầu ra và ghi lại bằng chứng đã che thông tin nhạy cảm. Không bật lịch nhắc hoặc tạo tài nguyên lõi nếu chưa xác nhận cấu hình và chi phí của môi trường.

*Yêu cầu kỹ thuật*  
- Python 3.12, AWS SAM CLI và cấu hình AWS CLI phù hợp để làm việc với backend.
- Node.js và npm để chạy giao diện React/Vite.
- Tài khoản/môi trường AWS dev với quyền giới hạn cần thiết nếu thực hiện triển khai; dùng dữ liệu giả trong toàn bộ demo.
- Hiểu cơ bản về REST API, JSON, Lambda, DynamoDB và xác thực JWT là hữu ích.

### 5. Lộ trình và mốc hoàn thành
*Lộ trình dự kiến*  
- **Trước thực tập, tháng 0** dành 1 tháng khảo sát quy trình nghỉ việc, xác định phạm vi và xây dựng checklist cho HR, IT, Finance.
- **Thực tập, tháng 1–3** dự kiến kéo dài 3 tháng.
  - **Tháng 1** thiết kế kiến trúc serverless, mô hình dữ liệu DynamoDB, API và giao diện. Mốc hoàn thành là sơ đồ kiến trúc và checklist.
  - **Tháng 2** phát triển API Lambda, giao diện React/Vite và worker nhắc hạn qua SNS. Mốc hoàn thành là luồng tạo hồ sơ, cập nhật nhiệm vụ và nhắc hạn.
  - **Tháng 3** kiểm tra luồng nghiệp vụ bằng dữ liệu giả, triển khai môi trường phát triển và hoàn thiện bản demo, tài liệu, dự toán chi phí.
- **Sau triển khai** dự kiến theo dõi hoạt động, bảo trì và điều chỉnh checklist theo nhu cầu sử dụng.

### 6. Ước tính ngân sách
#### Chi phí hạ tầng dự kiến
Kịch bản dự kiến dùng khu vực Singapore, `ap-southeast-1`, với 6 người dùng, 100 hồ sơ nghỉ việc và 10.000 lượt gọi API mỗi tháng 30 ngày. Giao diện React/Vite chạy trên máy tính. Worker được giả định chạy mỗi giờ, tương đương 720 lần mỗi tháng.

Các mức ước tính dùng đơn giá tham khảo ngày 18/12/2026. Hạn mức miễn phí chưa được trừ, ngoại trừ Cognito với giả định còn đủ hạn mức phù hợp.

- AWS Lambda ước tính **0,01348 USD/tháng** cho 10.720 lượt gọi và 680 GB-giây. API dùng 256 MB trong 0,2 giây/lượt, worker dùng 256 MB trong 1 giây/lượt.
- Amazon API Gateway ước tính **0,01250 USD/tháng** cho 10.000 lượt HTTP API.
- Amazon DynamoDB ước tính **0,05695 USD/tháng** cho 100.000 đơn vị đọc, 20.000 đơn vị ghi và 0,1 GB lưu trữ. Số đơn vị đã tính phần giao dịch và chỉ mục.
- CloudWatch Logs ước tính **0,07150 USD/tháng** cho 0,1 GB log nhập và 0,05 GB-tháng lưu trữ.
- EventBridge Scheduler ước tính **0,00072 USD/tháng** cho 720 lần gọi.
- Amazon SNS ước tính **0,02050 USD/tháng** cho 1.000 lượt phát và 1.000 lượt gửi email khi có subscription phù hợp.
- Amazon S3 ước tính **0,00340 USD/tháng** cho 0,1 GB gói triển khai SAM, 100 lượt PUT và 1.000 lượt GET.
- Truyền dữ liệu ra Internet ước tính **0,12000 USD/tháng** cho 1 GB.
- Amazon Cognito ước tính **0,00 USD/tháng** cho 6 người dùng đăng nhập trực tiếp, với giả định còn hạn mức miễn phí phù hợp.

**Tổng dự toán khoảng 0,30 USD/tháng**, tương đương **3,59 USD cho 12 tháng** nếu lặp lại kịch bản 30 ngày. Tổng năm dùng số chưa làm tròn. Chưa tính hosting giao diện trên AWS, sao lưu tùy chọn, thuế và lưu lượng ngoài giả định.

#### Chi phí phần cứng dự kiến
**0 USD** cho phần cứng bổ sung nếu sử dụng máy tính sẵn có để phát triển và chạy giao diện.

Có thể nhập các giả định vào [AWS Pricing Calculator](https://calculator.aws/) để lập bản dự toán riêng. Đơn giá tham khảo từ AWS cho [Lambda](https://aws.amazon.com/lambda/pricing/), [API Gateway](https://aws.amazon.com/api-gateway/pricing/), [DynamoDB](https://aws.amazon.com/dynamodb/pricing/), [CloudWatch](https://aws.amazon.com/cloudwatch/pricing/), [EventBridge](https://aws.amazon.com/eventbridge/pricing/), [SNS](https://aws.amazon.com/sns/pricing/), [S3](https://aws.amazon.com/s3/pricing/), [Cognito](https://aws.amazon.com/cognito/pricing/) và [truyền dữ liệu](https://aws.amazon.com/ec2/pricing/on-demand/).

Có thể đối chiếu mức giá Singapore qua các bảng khu vực của [Lambda](https://tools.getfinops.cloud/lambda-cost-calculator/), [HTTP API](https://clowdey.ai/aws-bill/api-gateway/apigatewayhttprequest/), [DynamoDB](https://instances.usage.ai/dynamodb?region=ap-southeast-1) và [CloudWatch Logs](https://clowdey.ai/aws-bill/cloudwatch/cloudwatch-dataprocessing-bytes/).

### 7. Rủi ro và biện pháp giảm thiểu
*Dữ liệu nhân sự nhạy cảm*: chỉ dùng hồ sơ giả; không đưa tên, email, mã nhân viên, JWT, access key hoặc thông tin tài khoản thật vào ảnh và video.

*Cấp quyền quá rộng hoặc sai vai trò*: kiểm tra nhóm Cognito và quyền ở backend; dùng IAM tối thiểu cần thiết; demo cả trường hợp bị từ chối truy cập.

*Thông báo lặp*: gửi SNS và cập nhật DynamoDB không nằm trong cùng một giao dịch. Worker giảm nguy cơ xử lý đồng thời bằng claim có thời hạn, nhưng một lần gửi lặp vẫn có thể xảy ra nếu tiến trình dừng sau khi SNS nhận tin mà trước khi DynamoDB ghi nhận hoàn tất.

*Cấu hình triển khai gây phát sinh tài nguyên*: tài nguyên lõi mặc định không được tạo và lịch worker mặc định bị tắt. Đọc changeset, xác nhận region/tài khoản, estimate và cấu hình trước khi triển khai hoặc bật lịch.

*Gián đoạn dịch vụ hoặc mạng*: thông báo tự động có thể chậm; nhóm vận hành cần tiếp tục theo dõi thủ công quy trình nghỉ việc khi hệ thống không khả dụng.

### 8. Kết quả kỳ vọng
- Người tham dự mô tả được luồng nghiệp vụ và kiến trúc đang có trong repo.
- Demo bằng dữ liệu giả cho thấy phân quyền theo HR/IT/Finance, xử lý nhiệm vụ, miễn trừ có lý do và audit.
- Giải thích được worker tìm việc đến hạn, gửi SNS và các giới hạn giao nhận.
- Hoàn thiện sơ đồ kiến trúc, checklist bằng chứng triển khai và dự toán chi phí theo giả định sử dụng.

Kết quả của đồ án là công cụ điều phối và ghi nhận checklist nghỉ việc. Các hành động như khóa tài khoản, thu hồi quyền, thu hồi thiết bị hoặc tính lương vẫn do bộ phận phụ trách thực hiện và xác nhận trong quy trình.
