---
title: "Kiểm tra các tài nguyên AWS lõi"
date: 2026-12-20
weight: 30
chapter: false
pre: " <b> 5.3. </b> "
---

Sau khi hoàn thành việc chuẩn bị tài khoản AWS, các công cụ phát triển và mã nguồn dự án, bước tiếp theo là kiểm tra những tài nguyên AWS đang được Offboarding Gatekeeper-Lite sử dụng.

Hệ thống được xây dựng bằng cách kết hợp nhiều dịch vụ AWS, trong đó mỗi dịch vụ đảm nhiệm một chức năng riêng. Amazon DynamoDB chịu trách nhiệm lưu trữ dữ liệu workflow; Amazon Cognito quản lý danh tính và xác thực người dùng; AWS IAM kiểm soát quyền truy cập; AWS Lambda xử lý nghiệp vụ; Amazon API Gateway tiếp nhận yêu cầu từ Frontend; Amazon CloudWatch hỗ trợ giám sát; Amazon SNS phân phối thông báo; AWS CloudFormation quản lý stack Sweeper; Amazon EventBridge Scheduler kích hoạt Sweeper Lambda theo lịch trong giai đoạn kiểm thử.

Mục này hướng dẫn kiểm tra cấu hình, trạng thái và mối liên kết giữa các tài nguyên AWS lõi trước khi tiếp tục vận hành ứng dụng và kiểm thử quy trình nghiệp vụ.

## 5.3.1. Phạm vi kiểm tra

Các dịch vụ được kiểm tra trong mục này bao gồm:

| STT | Dịch vụ AWS | Tài nguyên chính | Vai trò trong hệ thống |
|---|---|---|---|
| 1 | AWS IAM | IAM User, Policies và Execution Roles | Quản lý danh tính triển khai và quyền thực thi giữa các dịch vụ. |
| 2 | Amazon DynamoDB | `offboarding-gatekeeper-dev` và `OpenTasksDueIndex` | Lưu trữ hồ sơ nghỉ việc, nhiệm vụ và lịch sử thao tác. |
| 3 | Amazon Cognito | User Pool, App Client và Groups | Xác thực người dùng và quản lý ba nhóm HR, IT, Finance. |
| 4 | AWS Lambda API | `offboarding-gatekeeper-dev-api` | Xử lý các nghiệp vụ chính của hệ thống. |
| 5 | Amazon API Gateway | HTTP API `3winvwsc90` | Tiếp nhận request, xác thực JWT và chuyển request đến Lambda API. |
| 6 | Amazon CloudWatch | Log Groups, Log Streams và Metrics | Lưu nhật ký và hỗ trợ theo dõi hoạt động của Lambda. |
| 7 | Amazon SNS | SNS Topic và Email Subscription | Phân phối email nhắc nhở đến địa chỉ đã đăng ký. |
| 8 | AWS CloudFormation | Stack `offboarding-gatekeeper-dev-sweeper` | Quản lý Lambda Sweeper, IAM roles, log group, SNS topic và lịch chạy Scheduler bằng stack. |
| 9 | Amazon EventBridge Scheduler | Schedule `offboarding-gatekeeper-dev-sweeper-hourly` | Kích hoạt Sweeper Lambda mỗi giờ trong giai đoạn kiểm thử; lịch đã được vô hiệu hóa trong bước dọn dẹp. |

## 5.3.2. Thông tin môi trường tham chiếu

Các thông tin được sử dụng để đối chiếu tài nguyên trong quá trình thực hiện Workshop:

| Thuộc tính | Giá trị |
|---|---|
| AWS Region | Asia Pacific (Singapore) |
| Region Code | `ap-southeast-1` |
| AWS CLI Profile | `offboarding-deployer` |
| IAM User triển khai | `sam-deployer` |
| DynamoDB Table | `offboarding-gatekeeper-dev` |
| DynamoDB GSI | `OpenTasksDueIndex` |
| Cognito User Pool | `ap-southeast-1_G2P3FBCsJ` |
| Cognito App Client | `aushg3brrhr8ms443kjn1ec6c` |
| Lambda API | `offboarding-gatekeeper-dev-api` |
| API Gateway ID | `3winvwsc90` |
| API Gateway Stage | `dev` |
| CloudFormation Stack | `offboarding-gatekeeper-dev-sweeper` |

Các thông tin trên là cơ sở để xác định đúng tài nguyên trong AWS Management Console và thực hiện các lệnh AWS CLI. Trước mỗi thao tác, cần xác nhận tài khoản, danh tính và Region đang sử dụng.

## 5.3.3. Nguyên tắc thực hiện

Các mục về dịch vụ tập trung vào việc kiểm tra và đối chiếu cấu hình tài nguyên đang được sử dụng. Riêng mục 5.3.8 ghi nhận một luồng triển khai stack Sweeper bằng change set CloudFormation; cần phân biệt luồng đó với các bước kiểm tra của những dịch vụ còn lại.

Một số nguyên tắc cần tuân thủ:

- Không tạo thêm bảng DynamoDB hoặc User Pool trùng với tài nguyên đang sử dụng.
- Không xóa hoặc thay đổi dữ liệu workflow chỉ để tạo ảnh minh chứng.
- Không thay đổi API Routes, JWT Authorizer hoặc Lambda Integration khi chưa xác định ảnh hưởng đến Frontend.
- Không sử dụng tài khoản root để thực hiện các thao tác triển khai thường xuyên.
- Không đưa mật khẩu, Access Key, Secret Access Key, JWT hoặc Session Token vào ảnh báo cáo.
- Chỉ ghi nhận tên IAM Role, Policy, SNS Topic và các thông số khác sau khi kiểm tra trực tiếp trên tài khoản AWS.
- Phân biệt tài nguyên lõi đang hoạt động với tài nguyên thuộc stack Sweeper được triển khai riêng.

## 5.3.4. Trình tự kiểm tra

Các dịch vụ được kiểm tra theo thứ tự đã tổ chức trong thư mục Workshop:

1. **AWS IAM:** Xác minh danh tính triển khai và quyền truy cập của các thành phần.
2. **Amazon DynamoDB:** Kiểm tra bảng dữ liệu, khóa chính, GSI và các bản ghi workflow.
3. **Amazon Cognito:** Kiểm tra User Pool, App Client và ba nhóm người dùng.
4. **AWS Lambda API:** Kiểm tra cấu hình Backend và mã nguồn xử lý nghiệp vụ.
5. **Amazon API Gateway:** Kiểm tra HTTP API, Routes, JWT Authorizer, Integration và Stage.
6. **Amazon CloudWatch:** Kiểm tra nhật ký và thông tin giám sát của các Lambda Function.
7. **Amazon SNS:** Kiểm tra Topic và Email Subscription phục vụ thông báo.
8. **AWS CloudFormation:** Đối chiếu stack Sweeper, change set, danh sách tài nguyên và các sự kiện triển khai.
9. **Amazon EventBridge:** Phân biệt Event bus mặc định với Scheduler; đối chiếu lịch Sweeper, target và trạng thái lịch trong các ảnh minh chứng.

Đối với mỗi dịch vụ, người thực hiện cần ghi nhận kết quả từ AWS Console và sử dụng AWS CLI khi cần kiểm tra thêm thông tin kỹ thuật.

## 5.3.5. Kết quả mong đợi

Sau khi hoàn thành mục 5.3, người thực hiện có thể xác định các tài nguyên AWS lõi đang được hệ thống sử dụng, kiểm tra trạng thái và cấu hình của từng dịch vụ, đồng thời đọc change set và sự kiện stack CloudFormation để đối chiếu các tài nguyên Sweeper được khai báo.

Kết quả kiểm tra là cơ sở để tiếp tục khởi chạy Frontend, thực hiện các nghiệp vụ theo ba vai trò HR, IT và Finance, cũng như xác minh quy trình nhắc nhở tự động trong các mục tiếp theo.
