---
title: "Kiểm thử và chạy giao diện Frontend"
date: 2026-12-20
weight: 40
chapter: false
pre: " <b> 5.4. </b> "
---

# 5.4. Kiểm thử nghiệp vụ và giao diện Frontend

Sau khi kiểm tra các tài nguyên AWS ở mục 5.3, mục này ghi nhận kết quả mở giao diện Offboarding Gatekeeper, xác thực theo ba vai trò HR, IT và Finance, tạo và tra cứu hồ sơ nghỉ việc, cập nhật trạng thái task, rồi đối chiếu kết quả của Sweeper trong AWS. Ảnh được chụp ở các thời điểm khác nhau trong phiên kiểm thử; trạng thái trên mỗi ảnh phản ánh đúng thời điểm chụp.

## 5.4.1. Mở giao diện và xác thực người dùng

Frontend được mở tại origin phát triển `http://localhost:5173`, đã khai báo trong cấu hình CORS của HTTP API ở mục 5.3.5. Sau khi đăng nhập qua Amazon Cognito, trang xác nhận xác thực thành công và hiển thị role cùng Cognito group tương ứng. Ba ảnh dưới đây đã ẩn mã định danh tài khoản.

![Trang xác nhận đăng nhập thành công với role Human Resources](../../../images/frontend-auth-hr.png)

*Hình 5.4.1. Amazon Cognito xác thực thành công; ứng dụng nhận role Human Resources và group `hr`.*

![Trang xác nhận đăng nhập thành công với role IT Operations](../../../images/frontend-auth-it.png)

*Hình 5.4.2. Ứng dụng nhận role IT Operations và group `it`.*

![Trang xác nhận đăng nhập thành công với role Finance](../../../images/frontend-auth-finance.png)

*Hình 5.4.3. Ứng dụng nhận role Finance và group `finance`.*

## 5.4.2. Tạo và tra cứu hồ sơ nghỉ việc

Dashboard của HR có biểu mẫu **Create New Departure** gồm các trường Employee ID, Employee Name, Department, Job Title và Last Working Date; các trường bắt buộc được đánh dấu `*`. Khu vực **Find Departure** cho phép tra cứu hồ sơ bằng Departure ID. Ảnh biểu mẫu đang ở trạng thái chờ nhập dữ liệu nên xác nhận được các trường của giao diện, nhưng không thể hiện thao tác gửi biểu mẫu.

![Biểu mẫu tạo hồ sơ và khu vực tra cứu Departure](../../../images/frontend-create-departure.png)

*Hình 5.4.4. Biểu mẫu khởi tạo workflow và chức năng tìm hồ sơ trên dashboard.*

Để chuẩn bị dữ liệu kiểm thử, hàm service `create_departure` được gọi trong môi trường dev. Kết quả ghi nhận departure ở trạng thái `OPEN`, có tổng cộng 8 task và cả 8 đều đang mở. Sau đó, Departure ID được tra cứu trên Frontend.

![Phản hồi tạo departure kiểm thử từ service](../../../images/frontend-test-record-created.png)

*Hình 5.4.5. Phản hồi của `create_departure` cho thấy hồ sơ kiểm thử được tạo với 8 task đang mở.*

Hồ sơ dùng để kiểm thử có Departure ID `dep_sweeper_test_20261209`, Employee ID `TEST-SWEEPER-20261209`, tên hiển thị `Sweeper Test Employee`, phòng ban `QA`, chức danh `QA Test` và ngày làm việc cuối cùng `13 Dec 2026`. Ảnh giao diện ban đầu ghi nhận hồ sơ ở trạng thái `OPEN`, có 8 task: 8 đang mở, 0 hoàn tất và 0 được miễn.

![Hồ sơ kiểm thử sau khi được tra cứu, trước khi cập nhật task](../../../images/frontend-departure-initial.png)

*Hình 5.4.6. Thông tin hồ sơ và trạng thái ban đầu của 8 task trên màn hình Frontend.*

## 5.4.3. Kiểm tra task theo role và cập nhật trạng thái

Sau khi tra cứu cùng một Departure ID, giao diện lọc danh sách task theo role đã đăng nhập. Các ảnh ghi nhận phạm vi task và một số trạng thái sau khi thao tác:

| Role | Task hiển thị | Trạng thái được ghi nhận trong ảnh |
|---|---:|---|
| HR | 8 | Ở ảnh ban đầu: 8 mở. Ở ảnh sau các thao tác: 5 mở, 2 hoàn tất, 1 được miễn. |
| IT | 3 | 2 mở, 1 hoàn tất; task **Collect company assets** hiển thị `DONE`. |
| Finance | 2 | 1 mở, 1 hoàn tất; task **Calculate final payroll** hiển thị `DONE`. |

Trong role HR, người dùng mở phần miễn task **Conduct exit interview**, nhập lý do `Waived for testing HR approval and audit logging.` rồi chọn **Confirm Waive**. Ảnh kế tiếp hiển thị task ở trạng thái `WAIVED`; các task đã hoàn tất bởi IT và Finance cũng được tính trong tổng trạng thái hồ sơ.

![Role IT nhìn thấy ba task và một task đã hoàn tất](../../../images/frontend-it-after-completion.png)

*Hình 5.4.7. Role IT chỉ hiển thị ba task được giao; **Collect company assets** đã ở trạng thái `DONE`.*

![Role Finance nhìn thấy hai task và task tính lương đã hoàn tất](../../../images/frontend-finance-after-completion.png)

*Hình 5.4.8. Role Finance hiển thị hai task; **Calculate final payroll** đã hoàn tất, còn **Settle outstanding expenses** đang mở.*

![Biểu mẫu nhập lý do và xác nhận miễn task](../../../images/frontend-hr-waive-reason.png)

*Hình 5.4.9. HR nhập lý do miễn task trước khi xác nhận thao tác.*

![Task exit interview chuyển sang trạng thái WAIVED](../../../images/frontend-hr-after-waiver.png)

*Hình 5.4.10. Sau thao tác miễn, tổng trạng thái ghi nhận 5 task mở, 2 hoàn tất và 1 được miễn.*

## 5.4.4. Chạy Sweeper và kiểm tra tính lặp an toàn

Trong Amazon EventBridge Scheduler tại Region Singapore (`ap-southeast-1`), lịch `offboarding-gatekeeper-dev-sweeper-hourly` được bật và trỏ đến Lambda `offboarding-gatekeeper-dev-sweeper-worker`. Ảnh xác nhận cấu hình lịch và target tại thời điểm chụp.

![Lịch EventBridge Scheduler đang bật và trỏ đến Lambda Sweeper](../../../images/sweeper-schedule-enabled.png)

*Hình 5.4.11. Schedule của Sweeper có trạng thái Enabled và target là Lambda worker.*

Lệnh AWS CLI gọi Lambda theo kiểu `RequestResponse` trả về HTTP status `200`. Ở lần chạy đầu, response body có `status: completed`, truy vấn 1 item, xác định 1 item đủ điều kiện và xuất bản 1 thông báo (`published: 1`).

![Kết quả lần chạy Sweeper đầu tiên](../../../images/sweeper-first-run.png)

*Hình 5.4.12. Lần gọi đầu hoàn tất và xuất bản một thông báo nhắc việc.*

Một ảnh CloudWatch Logs ghi nhận các dòng `START`, `[INFO] Sweeper run completed`, `END` và `REPORT` của một invocation Lambda đã kết thúc. Ảnh này là bằng chứng log riêng, không khẳng định lịch Scheduler đã tự kích hoạt đúng invocation được gọi bằng CLI.

![CloudWatch Logs ghi nhận invocation Sweeper hoàn tất](../../../images/sweeper-cloudwatch-success.png)

*Hình 5.4.13. Log của Lambda ghi nhận thời điểm bắt đầu, thông tin hoàn tất và báo cáo invocation.*

Khi gọi lại worker với cùng dữ liệu, response vẫn có `StatusCode: 200` và `status: completed`, nhưng `published: 0` và `alreadyNotified: 1`. Kết quả này cho thấy lần chạy sau nhận diện item đã được thông báo và không phát hành email nhắc trùng trong trường hợp kiểm thử được chụp.

![Kết quả lần gọi lại Sweeper không gửi lặp thông báo](../../../images/sweeper-idempotent-run.png)

*Hình 5.4.14. Lần gọi lại không xuất bản thêm thông báo và ghi nhận item đã được thông báo.*

## 5.4.5. Đối chiếu task và audit trong DynamoDB

Truy vấn DynamoDB theo khóa của departure và tiền tố `TASK#` trả về 8 item tương ứng với 8 task trong hồ sơ. Đây là đối chiếu giữa dữ liệu lưu trữ và số task hiển thị trong role HR.

![Tám item TASK# trong DynamoDB của hồ sơ kiểm thử](../../../images/dynamodb-sweeper-tasks.png)

*Hình 5.4.15. DynamoDB trả về tám khóa `TASK#` thuộc departure kiểm thử.*

Truy vấn theo tiền tố `AUDIT#` ghi nhận các hành động `DEPARTURE_CREATED`, `TASK_REMINDER_SENT` và `TASK_COMPLETED` do các role liên quan thực hiện. Ở truy vấn sau thao tác miễn task, số audit item tăng từ 4 lên 5 và xuất hiện thêm `TASK_WAIVED` do role HR ghi nhận.

![Các audit item trước khi ghi nhận thao tác miễn task](../../../images/dynamodb-sweeper-audit.png)

*Hình 5.4.16. Kết quả truy vấn audit ban đầu có bốn sự kiện, gồm tạo departure, gửi nhắc việc và hai lần hoàn tất task.*

![Audit item sau khi ghi nhận thao tác miễn task](../../../images/dynamodb-sweeper-audit-five-events.png)

*Hình 5.4.17. Kết quả truy vấn sau đó có năm sự kiện; sự kiện `TASK_WAIVED` được thêm vào lịch sử.*

## 5.4.6. Kết quả kiểm thử

Các ảnh xác nhận ba role Cognito đăng nhập thành công; HR có thể tạo và tra cứu departure; task được lọc theo vai trò; giao diện phản ánh thao tác hoàn tất và miễn task; DynamoDB lưu đủ tám task cùng lịch sử audit; Sweeper hoàn tất lần gọi đầu và không xuất bản lại thông báo ở lần gọi sau. Hồ sơ vẫn hiển thị `OPEN` trong các ảnh vì còn task chưa hoàn tất hoặc chưa được miễn; do đó, kết quả này không khẳng định toàn bộ workflow đã đóng.
