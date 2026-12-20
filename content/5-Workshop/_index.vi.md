---
title: "Workshop"
date: 2026-12-20
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Offboarding Gatekeeper-Lite

## Tổng quan

Offboarding Gatekeeper-Lite là ứng dụng minh họa quy trình quản lý nhân viên nghỉ việc. Hệ thống tập trung thông tin departure, tạo checklist công việc cho các bộ phận HR, IT và Finance, theo dõi tiến độ xử lý và hỗ trợ gửi email nhắc việc tự động.

Frontend được xây dựng bằng React và Vite, chạy trên máy local trong phiên demo. Backend cùng các dịch vụ hỗ trợ được triển khai trên AWS tại Region Singapore (`ap-southeast-1`). Dữ liệu nhân viên trong phần kiểm thử là dữ liệu giả lập.

## 1. Problem Statement

Quy trình nghỉ việc cần sự phối hợp giữa nhiều bộ phận. HR ghi nhận thông tin nhân viên và ngày làm việc cuối cùng; IT xử lý tài khoản, quyền truy cập và tài sản được cấp; Finance kiểm tra lương cuối cùng cùng các khoản chi phí còn tồn đọng.

Khi các công việc này được theo dõi qua email hoặc bảng tính riêng lẻ, tiến độ tổng thể có thể khó nắm bắt. Nhiệm vụ có nguy cơ bị bỏ sót hoặc trễ hạn, còn lịch sử xử lý phải được tổng hợp thủ công khi cần kiểm tra. Việc nhắc các bộ phận về thời hạn cũng có thể thiếu nhất quán.

Dự án hướng đến một workflow tập trung, trong đó từng nhiệm vụ được gán cho bộ phận phụ trách, có trạng thái theo dõi và có thể lưu lại lịch sử thao tác.

## 2. Proposed Solution

Ứng dụng sử dụng kiến trúc serverless trên AWS:

| Thành phần | Dịch vụ hoặc công nghệ | Vai trò |
|---|---|---|
| Frontend | React, Vite | Cung cấp giao diện tạo, tra cứu departure và xử lý task; chạy local trong phiên demo. |
| Xác thực | Amazon Cognito | Quản lý đăng nhập và các nhóm người dùng `hr`, `it`, `finance`. |
| API | Amazon API Gateway HTTP API | Tiếp nhận request và kiểm tra JWT bằng Cognito JWT Authorizer. |
| Xử lý nghiệp vụ | AWS Lambda API | Kiểm tra quyền theo role, tạo departure và xử lý cập nhật task. |
| Lưu trữ | Amazon DynamoDB | Lưu metadata, task, trạng thái workflow và audit events. |
| Nhắc việc định kỳ | Amazon EventBridge Scheduler và Sweeper Lambda | Kiểm tra task đang mở theo lịch mỗi giờ trong giai đoạn kiểm thử. |
| Gửi thông báo | Amazon SNS | Phân phối email nhắc việc đến các địa chỉ đã đăng ký. |
| Nhật ký | Amazon CloudWatch Logs | Lưu log thực thi Lambda để hỗ trợ kiểm tra hoạt động. |
| Phân quyền dịch vụ | AWS IAM | Quản lý quyền triển khai và quyền thực thi giữa các thành phần. |

Khi HR tạo một departure, hệ thống khởi tạo checklist gồm tám task. Người dùng chỉ xem và xử lý task thuộc phạm vi role được phân công. HR có thể hoàn tất hoặc miễn một task và nhập lý do miễn.

## 3. End-to-End Workflow

### Luồng tạo và xử lý departure

1. Người dùng đăng nhập vào Frontend bằng tài khoản Amazon Cognito thuộc nhóm HR, IT hoặc Finance.
2. HR nhập thông tin departure, bao gồm Employee ID, tên nhân viên, phòng ban, chức danh và ngày làm việc cuối cùng.
3. Frontend gửi request đến API Gateway cùng JWT trong header `Authorization`.
4. API Gateway xác thực JWT rồi chuyển request hợp lệ đến Lambda API.
5. Lambda API xác định role, kiểm tra quyền và xử lý nghiệp vụ. Khi tạo departure, Lambda khởi tạo tám task và ghi dữ liệu workflow vào DynamoDB.
6. IT và Finance xem các task thuộc bộ phận của mình rồi cập nhật trạng thái. HR có thể hoàn tất hoặc miễn task; thao tác quan trọng được ghi vào audit history.

### Luồng nhắc việc tự động

1. Trong giai đoạn kiểm thử, EventBridge Scheduler được cấu hình chạy mỗi giờ để gọi Sweeper Lambda.
2. Sweeper Lambda truy vấn `OpenTasksDueIndex` để tìm các task đang mở cần kiểm tra.
3. Worker phân loại mức nhắc việc theo thời hạn: trong vòng 24 giờ trước hạn, mới đến hạn hoặc quá hạn theo các khoảng dưới 24 giờ, 24–72 giờ và từ 72 giờ trở lên.
4. Worker sử dụng cập nhật có điều kiện trong DynamoDB để giảm việc gửi lặp cùng cấp độ nhắc việc.
5. Với task đủ điều kiện, worker gửi thông báo qua SNS. Kết quả thực thi được ghi vào CloudWatch Logs.

Luồng nhắc việc sử dụng cơ chế at-least-once có kiểm soát trùng lặp; báo cáo không khẳng định việc gửi qua nhiều dịch vụ đạt exactly-once tuyệt đối.

## 4. Additional (Optional)

Các mục sau là hướng phát triển thêm, chưa được xác nhận là đã triển khai trong phạm vi hiện tại:

- Hosting Frontend trên Amazon S3 và Amazon CloudFront; phiên demo hiện chạy Frontend local.
- Tích hợp với hệ thống HRIS bên ngoài; hiện chưa có tích hợp này.
- Thu hẹp IAM permissions theo nguyên tắc quyền tối thiểu sau khi rà soát các quyền thực sự cần thiết.
- Bổ sung dashboard hoặc cảnh báo CloudWatch cho lỗi API và hoạt động của Sweeper.
- Bổ sung cơ chế phục hồi hoặc xử lý thông báo lỗi nếu yêu cầu vận hành cần đến.

## 5. Cost

Các ảnh Billing được dùng trong báo cáo hiển thị số liệu cấp tài khoản. Chúng chưa có bộ lọc theo project, service, tag hoặc stack nên không thể dùng để kết luận chi phí riêng của Offboarding Gatekeeper-Lite.

| Chỉ số Billing | Giá trị trên ảnh |
|---|---:|
| Month-to-date cost | $29.00 |
| Chi phí cùng kỳ tháng trước | $29.00 |
| Thay đổi so với cùng kỳ | 0% |
| Forecast tháng hiện tại | $54.84 |
| Tổng chi phí tháng trước | $29.41 |
| Budget đang hoạt động | 2, trạng thái OK |
| Cost anomaly trong MTD | Không phát hiện |

Trang Credits hiển thị $137.91 credit khả dụng, $62.09 đã dùng, $108.88 ước tính còn lại và $91.12 ước tính đã dùng. Đây cũng là số liệu cấp tài khoản; không nên xem các số này là chi phí của riêng ứng dụng.

Để ước tính chi phí riêng cho dự án, cần dùng cùng một khoảng thời gian khi đối chiếu và lọc theo service hoặc tag dự án, chẳng hạn `Project=OffboardingGatekeeper` và `Environment=dev`, sau khi các tag được hỗ trợ đã được kích hoạt làm cost allocation tags.

Sau kiểm thử, ảnh dọn dẹp xác nhận lịch Sweeper đã bị vô hiệu hóa, alarm CloudWatch và SNS topic cảnh báo đã bị xóa, đồng thời thao tác xóa CloudFormation stack Sweeper đã được khởi tạo. Ảnh chưa xác nhận stack đạt `DELETE_COMPLETE`; Lambda API và log group của API vẫn còn tại thời điểm chụp.

## Nội dung Workshop

1. [Giới thiệu Workshop](5.1-Workshop-overview/)
2. [Điều kiện tiên quyết và chuẩn bị môi trường](5.2-Prerequiste/)
3. [Kiểm tra các tài nguyên AWS lõi](5.3-AWS-core-resources/)
4. [Kiểm thử và chạy giao diện Frontend](5.4-Testing-and-Frontend/)
5. [Ước tính và tối ưu chi phí](5.5-Cost-Estimation-Optimization/)
6. [Dọn dẹp tài nguyên](5.6-Cleanup/)