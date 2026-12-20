---
title: "Amazon CloudWatch"
date: 2026-12-20
weight: 6
chapter: false
pre: " <b> 5.3.6. </b> "
---

# 5.3.6. Giám sát AWS Lambda bằng Amazon CloudWatch

CloudWatch được dùng để theo dõi log và các metric của Lambda Function `offboarding-gatekeeper-dev-api`, đồng thời tạo alarm khi số lỗi thực thi tăng đến ngưỡng đã cấu hình. Các màn hình trong phần này được chụp tại AWS Region Singapore.

## a. Log group của Lambda

Trong CloudWatch Logs, log group `/aws/lambda/offboarding-gatekeeper-dev-api` được hiển thị với log class **Standard** và thời gian lưu **2 tuần (14 ngày)**. Cột bảo vệ xóa hiển thị **Off** tại thời điểm chụp.

![Log group Lambda và thời gian lưu log](../../../../images/cloudwatch-lambda-log-group.png)

*Hình 5.3.6.1. Log group `/aws/lambda/offboarding-gatekeeper-dev-api` dùng Standard class và retention 2 tuần.*

## b. Các metric Lambda

CloudWatch Metrics lọc theo FunctionName `offboarding-gatekeeper-dev-api` và hiển thị năm metric: `ConcurrentExecutions`, `Invocations`, `Errors`, `Duration` và `Throttles`.

![Danh sách metric của Lambda Function](../../../../images/cloudwatch-lambda-metrics.png)

*Hình 5.3.6.2. Năm metric CloudWatch được liệt kê cho Function `offboarding-gatekeeper-dev-api`.*

Các biểu đồ trong ảnh ghi lại những metric được chọn riêng. Biểu đồ `Errors` có các điểm dữ liệu ở mức 0 trong phần thời gian đang hiển thị; điều này chỉ mô tả khung biểu đồ được chụp, không khẳng định Function không từng phát sinh lỗi ở thời điểm khác.

![Biểu đồ metric Errors của Lambda](../../../../images/cloudwatch-lambda-errors-chart.png)

*Hình 5.3.6.3. Biểu đồ `Errors` hiển thị các điểm dữ liệu ở mức 0 trong khoảng đang xem.*

Biểu đồ `Invocations` hiển thị các điểm gọi hàm, trong đó thang đo trục tung của ảnh đạt đến 2 lần gọi.

![Biểu đồ metric Invocations của Lambda](../../../../images/cloudwatch-lambda-invocations-chart.png)

*Hình 5.3.6.4. Biểu đồ `Invocations` của Function trong khoảng đang xem.*

Biểu đồ `Duration` thể hiện thời gian chạy có biến động giữa các invocation; trục tung hiển thị đơn vị mili giây và giới hạn phía trên khoảng 1,2 giây.

![Biểu đồ metric Duration của Lambda](../../../../images/cloudwatch-lambda-duration-chart.png)

*Hình 5.3.6.5. Biểu đồ `Duration` có các điểm thời gian chạy biến động.*

Biểu đồ `Throttles` hiển thị các điểm dữ liệu nằm ở mức 0 trong phần thời gian được chụp.

![Biểu đồ metric Throttles của Lambda](../../../../images/cloudwatch-lambda-throttles-chart.png)

*Hình 5.3.6.6. Biểu đồ `Throttles` nằm ở mức 0 trong khoảng đang xem.*

## c. Cấu hình CloudWatch alarm cho lỗi Lambda

Alarm được đặt tên `offboarding-gatekeeper-dev-api-errors`. Alarm theo dõi metric `Errors` trong namespace `AWS/Lambda`, với dimension `FunctionName=offboarding-gatekeeper-dev-api`. Statistic là **Sum**, period là **5 phút**. Điều kiện được cấu hình theo ngưỡng tĩnh: `Errors >= 1`, với **1 datapoint trong 1 datapoint** để chuyển sang trạng thái alarm. Dữ liệu bị thiếu được xử lý là **good (not breaching threshold)**.

![Tên và mô tả của CloudWatch alarm](../../../../images/cloudwatch-alarm-details.png)

*Hình 5.3.6.7. Alarm `offboarding-gatekeeper-dev-api-errors` theo dõi lỗi thực thi của Lambda.*

Hành động thông báo được gắn với trạng thái **In alarm** và gửi qua SNS topic `offboarding-gatekeeper-dev-alarm-notifications`. Ảnh cấu hình không cho thấy có hành động gửi thông báo khi alarm ở trạng thái **OK** hoặc **Insufficient data**.

![Điều kiện và SNS action của alarm](../../../../images/cloudwatch-alarm-review.png)

*Hình 5.3.6.8. Điều kiện `Errors >= 1`, cấu hình 1/1 datapoint và SNS topic nhận thông báo khi alarm vào trạng thái In alarm.*

## d. Kết quả quan sát

Ảnh xem trước cấu hình từng hiển thị **No data available**. Kết quả này được ghi nhận như tình trạng dữ liệu trong màn hình preview tại thời điểm chụp, không được dùng để suy ra số lỗi thực tế ngoài khoảng dữ liệu đang hiển thị.

![Màn hình preview của alarm không có dữ liệu](../../../../images/cloudwatch-alarm-preview-no-data.png)

*Hình 5.3.6.9. Màn hình preview báo chưa có dữ liệu trong khoảng thời gian đang xem.*

AWS Console xác nhận alarm đã được tạo và bật actions. Ở ảnh trạng thái đầu tiên sau khi tạo, alarm hiển thị **Insufficient data** lúc `2026-12-08 14:26:49 UTC`; ở ảnh chụp tiếp theo, trạng thái là **OK** lúc `2026-12-08 14:27:33 UTC`. Vì vậy, các ảnh ghi nhận alarm đã được tạo và sau đó ở trạng thái OK; chúng không cho thấy alarm đã chuyển sang **ALARM** hoặc email thông báo đã được gửi/nhận.

![Alarm đã tạo và đang ở trạng thái OK](../../../../images/cloudwatch-alarm-state.png)

*Hình 5.3.6.10. CloudWatch xác nhận tạo alarm thành công; trạng thái tại lần chụp này là OK và actions đang bật.*
