---
title: "Dọn dẹp tài nguyên"
date: 2026-12-20
weight: 60
chapter: false
pre: " <b> 5.6. </b> "
---

# 5.6. Dọn dẹp tài nguyên

Sau khi hoàn tất kiểm thử Offboarding Gatekeeper-Lite, các tài nguyên dùng riêng cho Sweeper và hoạt động cảnh báo được dọn để tránh lịch chạy tiếp tục gọi Lambda hoặc giữ lại thành phần không còn dùng. Phần này ghi lại đúng trạng thái thể hiện trong AWS Console. Các ảnh minh chứng đã cắt thanh điều hướng AWS phía trên và che ARN có chứa mã tài khoản.

## 5.6.1. Tắt lịch chạy Sweeper

Trong Amazon EventBridge Scheduler, lịch `offboarding-gatekeeper-dev-sweeper-hourly` được chuyển sang trạng thái **Disabled**. Đây là bước dừng các lần chạy định kỳ trước khi gỡ stack Sweeper.

![Lịch EventBridge của Sweeper đã được vô hiệu hóa](../../../images/cleanup-eventbridge-schedule-disabled.png)

*Hình 5.6.1. EventBridge xác nhận lịch `offboarding-gatekeeper-dev-sweeper-hourly` đã được disabled; target hiển thị là Lambda `offboarding-gatekeeper-dev-sweeper-worker`.*

## 5.6.2. Khởi tạo xóa CloudFormation stack của Sweeper

Trước khi xóa, stack `offboarding-gatekeeper-dev-sweeper` có sáu tài nguyên. Các tài nguyên hiển thị trong ảnh đều ở trạng thái `CREATE_COMPLETE`, gồm Lambda `SweeperFunction`, IAM role, CloudWatch log group và SNS topic.

![Danh sách tài nguyên trong stack Sweeper trước khi dọn dẹp](../../../images/cleanup-sweeper-stack-resources-before.png)

*Hình 5.6.2. CloudFormation hiển thị sáu tài nguyên thuộc stack Sweeper trước khi bắt đầu xóa.*

Sau khi kiểm tra stack, thao tác xóa được xác nhận trong CloudFormation. Console báo **Delete initiated**; tại thời điểm chụp, danh sách stack ở bộ lọc Active chỉ còn `aws-sam-cli-managed-default`, còn stack Sweeper không còn hiển thị trong danh sách này.

![CloudFormation đã khởi tạo yêu cầu xóa stack Sweeper](../../../images/cleanup-sweeper-stack-delete-initiated.png)

*Hình 5.6.3. CloudFormation xác nhận đã khởi tạo việc xóa stack `offboarding-gatekeeper-dev-sweeper`; ảnh này không phải sự kiện `DELETE_COMPLETE`.*

## 5.6.3. Xóa alarm và SNS topic

Alarm `offboarding-gatekeeper-dev-api-errors` được xóa sau khi kết thúc kiểm thử cảnh báo. Console xác nhận xóa thành công và danh sách CloudWatch Alarms còn **0 alarm**.

![CloudWatch xác nhận alarm đã bị xóa và danh sách còn 0 alarm](../../../images/cleanup-cloudwatch-alarm-deleted.png)

*Hình 5.6.4. Alarm `offboarding-gatekeeper-dev-api-errors` đã được xóa; CloudWatch hiển thị `Alarms (0)`.*

SNS topic `offboarding-gatekeeper-dev-alarm-notifications` cũng được xóa. Console xác nhận thao tác thành công và danh sách Topics còn **0 topic**.

![Amazon SNS xác nhận topic đã bị xóa và danh sách còn 0 topic](../../../images/cleanup-sns-topic-deleted.png)

*Hình 5.6.5. Topic `offboarding-gatekeeper-dev-alarm-notifications` đã được xóa; Amazon SNS hiển thị `Topics (0)`.*

## 5.6.4. Kiểm tra tài nguyên sau khi dọn

Danh sách EventBridge Schedules không còn lịch nào. Schedule group `default` vẫn ở trạng thái `Active`, nhưng đây là trạng thái của nhóm; ảnh kiểm tra cho thấy nhóm không còn schedule gắn với nó.

![Schedule group mặc định vẫn tồn tại và đang Active](../../../images/cleanup-eventbridge-default-group.png)

*Hình 5.6.6. Schedule group `default` vẫn tồn tại ở trạng thái Active.*

![Danh sách EventBridge Scheduler không còn schedule](../../../images/cleanup-eventbridge-schedules-empty.png)

*Hình 5.6.7. Amazon EventBridge hiển thị `Schedules (0)` sau khi lịch Sweeper được tắt và dọn.*

Các ảnh kiểm tra cũng cho thấy một số tài nguyên API vẫn còn sau thao tác dọn Sweeper: Lambda `offboarding-gatekeeper-dev-api` vẫn xuất hiện trong danh sách Event Functions và log group `/aws/lambda/offboarding-gatekeeper-dev-api` vẫn tồn tại. Log group đang đặt thời gian lưu là **2 weeks**.

![Lambda API vẫn còn trong danh sách Event Functions](../../../images/cleanup-api-lambda-remains.png)

*Hình 5.6.8. Lambda `offboarding-gatekeeper-dev-api` vẫn còn và đang dùng runtime Python 3.12.*

![CloudWatch log group của API vẫn còn và có retention hai tuần](../../../images/cleanup-api-log-group-remains.png)

*Hình 5.6.9. Log group `/aws/lambda/offboarding-gatekeeper-dev-api` vẫn còn với retention `2 weeks`.*

## 5.6.5. Kết luận

Các ảnh xác nhận lịch Sweeper đã bị vô hiệu hóa, CloudFormation đã khởi tạo thao tác xóa stack Sweeper, CloudWatch alarm và SNS topic đã bị xóa, đồng thời danh sách EventBridge Schedules đã về 0. Tuy nhiên, các ảnh chưa xác nhận stack Sweeper đạt trạng thái `DELETE_COMPLETE`; Lambda API và log group API vẫn còn. Vì vậy, kết quả này thể hiện **đã dọn các tài nguyên Sweeper và cảnh báo trong phạm vi minh chứng**, chưa chứng minh toàn bộ tài nguyên của môi trường dev đã được xóa. Nếu cần kết thúc toàn bộ môi trường, cần xác định stack sở hữu Lambda API và dọn tài nguyên đó sau khi xác nhận không còn phụ thuộc.

Không đưa ra con số tiết kiệm chi phí vì ảnh không có dữ liệu Billing sau khi dọn dẹp.
