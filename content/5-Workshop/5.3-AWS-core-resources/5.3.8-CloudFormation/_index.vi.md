---
title: "AWS CloudFormation"
date: 2026-12-20
weight: 8
chapter: false
pre: " <b> 5.3.8. </b> "
---

# 5.3.8. Triển khai stack Sweeper bằng AWS CloudFormation

AWS CloudFormation được sử dụng để quản lý stack `offboarding-gatekeeper-dev-sweeper` trong Region Singapore (`ap-southeast-1`). Stack gom các tài nguyên cần cho tác vụ Sweeper, gồm Lambda Function, IAM roles, log group, SNS topic và lịch chạy bằng EventBridge Scheduler. Các ảnh dưới đây ghi nhận những bước xem change set, thực thi và đối chiếu kết quả trong AWS Console.

## a. Stack và các tài nguyên được quản lý

Trong ảnh danh sách stack, `offboarding-gatekeeper-dev-sweeper` hiển thị trạng thái `REVIEW_IN_PROGRESS` với thời điểm tạo `2026-12-09 15:36:15 UTC+0700`. Đây là trạng thái tại ảnh chụp ở giai đoạn review; phần Events được chụp sau đó hiển thị kết quả `CREATE_COMPLETE`. Stack `aws-sam-cli-managed-default` cũng xuất hiện trong danh sách, nhưng là stack quản lý mặc định riêng của AWS SAM CLI.

![Danh sách stack CloudFormation trong giai đoạn review](../../../../images/cloudformation-stack-review.png)

*Hình 5.3.8.1. Stack Sweeper hiển thị `REVIEW_IN_PROGRESS` tại thời điểm chụp; stack quản lý mặc định của SAM CLI được liệt kê riêng.*

Ở ảnh danh sách tài nguyên sau triển khai, CloudFormation hiển thị sáu logical resource với trạng thái `CREATE_COMPLETE`:

| Logical ID | Loại tài nguyên | Physical ID hiển thị |
|---|---|---|
| `SweeperFunction` | `AWS::Lambda::Function` | `offboarding-gatekeeper-dev-sweeper-worker` |
| `SweeperFunctionRole` | `AWS::IAM::Role` | IAM role do CloudFormation tạo; tên đầy đủ không cần thiết cho đối chiếu chức năng |
| `SweeperLogGroup` | `AWS::Logs::LogGroup` | `/aws/lambda/offboarding-gatekeeper-dev-sweeper-worker` |
| `SweeperNotificationTopic` | `AWS::SNS::Topic` | `offboarding-gatekeeper-dev-sweeper-task-notifications` (ARN được ẩn trong ảnh báo cáo) |
| `SweeperSchedule` | `AWS::Scheduler::Schedule` | `offboarding-gatekeeper-dev-sweeper-hourly` |
| `SweeperSchedulerInvokeRole` | `AWS::IAM::Role` | IAM role do CloudFormation tạo; tên đầy đủ không cần thiết cho đối chiếu chức năng |

SNS topic thuộc stack này là `offboarding-gatekeeper-dev-sweeper-task-notifications`, khác với topic `offboarding-gatekeeper-dev-alarm-notifications` dùng cho CloudWatch alarm ở mục 5.3.7.

![Sáu tài nguyên của stack Sweeper ở trạng thái CREATE_COMPLETE](../../../../images/cloudformation-resources-complete.png)

*Hình 5.3.8.2. Danh sách tài nguyên của stack; cả sáu resource đều có trạng thái `CREATE_COMPLETE`. ARN của SNS topic đã được ẩn.*

## b. Xem trước các thay đổi bằng change set

Ảnh change set đầu tiên ghi nhận `samcli-deploy1796805376` ở trạng thái `CREATE_COMPLETE`, được tạo lúc `2026-12-09 15:36:15 UTC+0700`. Phần **Resource changes** cho thấy sáu tài nguyên nêu trên đều có hành động **Add**. Đây là phần xem trước thay đổi trước khi áp dụng vào stack.

![Change set đầu tiên đã được tạo](../../../../images/cloudformation-initial-changeset.png)

*Hình 5.3.8.3. Change set `samcli-deploy1796805376` ở trạng thái `CREATE_COMPLETE`.*

![Danh sách tài nguyên được thêm trong change set đầu tiên](../../../../images/cloudformation-initial-resource-diff.png)

*Hình 5.3.8.4. Change set đầu tiên dự kiến thêm sáu resource của Sweeper.*

Trong hộp thoại thực thi change set, cấu hình hiển thị chọn **Roll back all stack resources** khi provisioning thất bại và **Delete all newly created resources** trong quá trình rollback. Đây là thiết lập rollback được hiển thị tại thời điểm thực thi, không phải bằng chứng rằng rollback đã xảy ra.

![Thiết lập rollback khi thực thi change set](../../../../images/cloudformation-change-set-rollback.png)

*Hình 5.3.8.5. Hộp thoại thực thi hiển thị lựa chọn rollback toàn bộ stack resources và xóa các resource mới tạo nếu rollback.*

Một ảnh khác hiển thị thông báo **Delete initiated** cho stack. Ảnh chỉ xác nhận thao tác xóa đã được khởi tạo; không có ảnh `DELETE_COMPLETE` hoặc trạng thái cuối của thao tác xóa, nên không thể kết luận stack đã xóa xong.

![Thông báo khởi tạo thao tác xóa stack; ARN đã được ẩn](../../../../images/cloudformation-stack-delete-notice.png)

*Hình 5.3.8.6. AWS Console thông báo thao tác xóa stack đã được khởi tạo; ARN được ẩn và ảnh không thể hiện kết quả cuối.*

## c. Thực thi change set và đối chiếu sự kiện

Một change set khác, `samcli-deploy1796807095`, được tạo lúc `2026-12-09 16:04:54 UTC+0700` và cũng hiển thị sáu hành động **Add** tương ứng với IAM role của Lambda, Lambda Function, log group, SNS topic, scheduler invoke role và schedule. Banner trong AWS Console xác nhận change set này đã được thực thi.

![Danh sách sáu resource được thêm trong change set sau](../../../../images/cloudformation-final-resource-diff.png)

*Hình 5.3.8.7. Change set `samcli-deploy1796807095` dự kiến thêm sáu resource của stack Sweeper.*

Trong tab **Events**, sự kiện của stack `offboarding-gatekeeper-dev-sweeper` hiển thị `CREATE_COMPLETE` tại `2026-12-09 16:15:39 UTC+0700`. Ảnh cũng hiển thị sự kiện `CREATE_COMPLETE` của `SweeperSchedule` ở thời điểm ngay trước đó. Danh sách resource trong hình 5.3.8.2 cũng cho thấy cả sáu tài nguyên ở trạng thái hoàn tất tạo.

![Sự kiện CloudFormation cho thấy stack đạt CREATE_COMPLETE](../../../../images/cloudformation-stack-events-final.png)

*Hình 5.3.8.8. Sự kiện gốc của stack hiển thị `CREATE_COMPLETE` lúc `2026-12-09 16:15:39 UTC+0700`.*

## d. Kết quả và giới hạn xác nhận

Các ảnh xác nhận có change set liệt kê sáu resource cần thêm, AWS Console báo change set `samcli-deploy1796807095` đã được thực thi, sự kiện stack đạt `CREATE_COMPLETE`, và danh sách tài nguyên hiển thị cả sáu resource ở trạng thái `CREATE_COMPLETE`. Ảnh thông báo **Delete initiated** được ghi nhận riêng vì không kèm trạng thái hoàn tất xóa. Do đó, báo cáo không xem thông báo khởi tạo xóa là bằng chứng stack đã bị xóa, cũng không gộp các ảnh này thành một trạng thái cuối duy nhất.
