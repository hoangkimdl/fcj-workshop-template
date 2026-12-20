---
title: "AWS Identity and Access Management (IAM)"
date: 2026-12-20
weight: 31
chapter: false
pre: " <b> 5.3.1. </b> "
---

# 5.3.1. Quản lý danh tính và quyền truy cập bằng AWS IAM

## a. Mục tiêu và danh tính triển khai

AWS Identity and Access Management (IAM) dùng để quản lý người dùng, nhóm, vai trò và quyền truy cập trong tài khoản AWS. Trong các ảnh minh chứng của workshop này, danh tính dùng để triển khai là IAM User `sam-deployer`; AWS CLI sử dụng profile `offboarding-deployer` và Region `ap-southeast-1`.

Phần này ghi lại những gì ảnh chụp màn hình thể hiện. Ảnh role xác nhận `offboarding-gatekeeper-dev-lambda-role` được tạo cho Lambda; ảnh trong mục 5.3.4 còn cho thấy role này được chọn trong cấu hình của Function `offboarding-gatekeeper-dev-api`. Chưa có ảnh cấu hình Execution Role của EventBridge Scheduler.

## b. Tạo nhóm và IAM User triển khai

Nhóm `OffboardingGatekeeperDeployers` được tạo trong IAM. Ở ảnh ngay sau khi tạo nhóm, AWS Console hiển thị nhóm có 0 người dùng; đây là trạng thái tại thời điểm chụp, trước bước thêm người dùng.

![Nhóm OffboardingGatekeeperDeployers được tạo](../../../../images/iam-group-created.png)

*Hình 5.3.1.1. AWS Console xác nhận nhóm `OffboardingGatekeeperDeployers` đã được tạo.*

Trang Permissions của nhóm hiển thị hai AWS managed policies:

- `AdministratorAccess`
- `SignInLocalDevelopmentAccess`

![Hai policy được gắn với nhóm IAM](../../../../images/iam-group-permissions.png)

*Hình 5.3.1.2. Danh sách hai policy đang hiển thị trong trang Permissions của nhóm.*

Trong quy trình tạo IAM User `sam-deployer`, nhóm `OffboardingGatekeeperDeployers` được chọn ở bước **Set permissions**. Ảnh bước này được chụp trước khi tạo user nên cột Users vẫn là 0. Trang **Review and create** sau đó tiếp tục hiển thị nhóm đã chọn và yêu cầu đổi mật khẩu ở lần đăng nhập tiếp theo; cuối cùng AWS Console báo tạo user thành công.

![Nhóm được chọn trong bước Set permissions](../../../../images/iam-user-group-assignment.png)

*Hình 5.3.1.3. Nhóm `OffboardingGatekeeperDeployers` được chọn cho user mới; số người dùng trong nhóm vẫn bằng 0 tại thời điểm trước khi hoàn tất tạo user.*

![Cấu hình IAM User trước khi tạo](../../../../images/iam-user-review.png)

*Hình 5.3.1.4. Màn hình rà soát trước khi tạo `sam-deployer`, có yêu cầu đặt lại mật khẩu ở lần đăng nhập kế tiếp và nhóm quyền đã chọn.*

![AWS Console xác nhận tạo user thành công](../../../../images/iam-user-created.png)

*Hình 5.3.1.5. AWS Console xác nhận IAM User đã được tạo thành công.*

### Đánh giá quyền của nhóm

`AdministratorAccess` là AWS managed policy có phạm vi quản trị rất rộng. Ảnh chứng minh policy này được gắn vào nhóm, nhưng không cho thấy các giới hạn bổ sung ở cấp tài khoản hoặc tổ chức. Vì vậy không thể mô tả cấu hình đang thấy là tuân thủ nguyên tắc **least privilege**. Trước khi dùng lâu dài, cần đánh giá và giới hạn quyền theo dịch vụ, hành động và tài nguyên thực sự cần thiết; ảnh không cho thấy policy tùy chỉnh hoặc quá trình thu hẹp quyền đã được thực hiện.

## c. Đăng nhập, MFA và xác minh AWS CLI

Trang thông tin bảo mật của IAM User hiển thị thông báo **Passkey MFA device assigned**. Đây là bằng chứng trên giao diện AWS rằng một thiết bị MFA dạng passkey đã được gán.

![AWS Console xác nhận đã gán Passkey MFA](../../../../images/iam-mfa-confirmation.png)

*Hình 5.3.1.6. Thông báo xác nhận thiết bị Passkey MFA đã được gán.*

AWS CLI được đăng nhập bằng profile `offboarding-deployer` tại `ap-southeast-1`. Kết quả `aws sts get-caller-identity` trong ảnh trả về ARN của IAM User `sam-deployer`; lệnh đọc Region của profile trả về `ap-southeast-1`.

```powershell
aws login --profile offboarding-deployer --region ap-southeast-1
aws sts get-caller-identity --profile offboarding-deployer
aws configure get region --profile offboarding-deployer
```

![Xác minh danh tính STS và Region của AWS CLI profile](../../../../images/iam-cli-identity-region.png)

*Hình 5.3.1.7. STS trả về danh tính `sam-deployer`; profile được cấu hình tại Region `ap-southeast-1`.*

## d. IAM Role được tạo cho Lambda API

AWS Console hiển thị role `offboarding-gatekeeper-dev-lambda-role`, với mô tả **Execution role for Offboarding Gatekeeper API Lambda function**. Trang chi tiết ghi ngày tạo **07/12/2026 19:36 (UTC+07:00)**, thời lượng phiên tối đa **1 giờ**, và một inline policy tên `offboarding-gatekeeper-dev-lambda-rolePolicy`.

![Chi tiết IAM Role và inline policy](../../../../images/iam-lambda-role-details.png)

*Hình 5.3.1.8. Trang chi tiết của role `offboarding-gatekeeper-dev-lambda-role`; số tài khoản trong ARN đã được che.*

Trong wizard tạo role, loại trusted entity được chọn là **AWS service**, use case là **Lambda**; phần trust policy ở bước review nêu service principal `lambda.amazonaws.com`.

![Trust policy cho phép dịch vụ Lambda đảm nhiệm role](../../../../images/iam-lambda-trust-policy.png)

*Hình 5.3.1.9. Trust policy trong bước review chỉ định `lambda.amazonaws.com` làm service principal.*

Ảnh tổng hợp quyền của inline policy cho thấy **2 trong 492 dịch vụ** được cho phép: CloudWatch Logs với mức **Limited: Write** và DynamoDB với mức **Limited: Read, Write**. Cột Resource hiển thị **Multiple** và cột Request condition là **None**.

![Tóm tắt quyền của inline policy](../../../../images/iam-lambda-permission-summary.png)

*Hình 5.3.1.10. AWS Console tóm tắt quyền theo dịch vụ của inline policy.*

Phần JSON nhìn thấy trong ảnh có statement `CreateLambdaLogGroup` cho `logs:CreateLogGroup` với `Resource: "*"`, cùng statement `WriteLambdaLogs` cho `logs:CreateLogStream` và `logs:PutLogEvents`. Phần DynamoDB hiển thị ARN tài nguyên cho bảng `offboarding-gatekeeper-dev` và một tài nguyên index; các statement có tên `ReadWorkflowTableItems` và `WriteWorkflowTransactions`.

![Các statement CloudWatch Logs và DynamoDB trong inline policy](../../../../images/iam-lambda-policy-logs-dynamodb.png)

*Hình 5.3.1.11. Phần JSON hiển thị các statement cho CloudWatch Logs; trong đó `CreateLogGroup` dùng wildcard resource.*

![ARN tài nguyên DynamoDB trong inline policy](../../../../images/iam-lambda-policy-dynamodb-resources.png)

*Hình 5.3.1.12. Danh sách tài nguyên DynamoDB gồm bảng `offboarding-gatekeeper-dev` và ARN bắt đầu bằng đường dẫn index.*

Trang Permissions cuối cùng hiển thị một customer inline policy và **Permissions boundary (not set)**.

![Inline policy và trạng thái permissions boundary](../../../../images/iam-lambda-role-boundary.png)

*Hình 5.3.1.13. Role có một inline policy; permissions boundary chưa được thiết lập.*

Các ảnh này xác nhận role được tạo và cấu hình trust policy cho Lambda. Ảnh trong mục 5.3.4 cho thấy role được chọn trong cấu hình của Function `offboarding-gatekeeper-dev-api`. Ngoài ra, dù bảng tổng hợp cho thấy quyền tập trung vào CloudWatch Logs và DynamoDB, statement `logs:CreateLogGroup` dùng `Resource: "*"` và role không có permissions boundary. Vì vậy, chỉ dựa vào tên hoặc mô tả của role chưa đủ để kết luận toàn bộ policy đáp ứng least privilege.

Một ảnh review sớm hơn ghi tên nháp `OffboardingGatekeeperLambdaExecutionPolicy`; các ảnh review và trang chi tiết sau đó ghi tên role cuối cùng là `offboarding-gatekeeper-dev-lambda-role`. Tên inline policy được hiển thị riêng là `offboarding-gatekeeper-dev-lambda-rolePolicy`.

## e. Kiểm tra trước và bắt đầu triển khai bằng AWS SAM

Ảnh terminal ghi nhận hai bước chuẩn bị đã hoàn tất:

- `sam validate --lint` báo template là SAM Template hợp lệ.
- `sam build` kết thúc với trạng thái `Build Succeeded`.

![Kết quả xác thực template và build bằng AWS SAM](../../../../images/sam-validate-build.png)

*Hình 5.3.1.14. AWS SAM xác thực template thành công và build tạo artifacts.*

Lệnh deploy trong ảnh sử dụng profile `offboarding-deployer`, Region `ap-southeast-1`, stack `offboarding-gatekeeper-dev` và capability `CAPABILITY_IAM`. Terminal cho thấy quá trình **Initiating deployment** và đang chờ change set của CloudFormation. Ảnh dừng ở phần hiển thị change set, không có trạng thái hoàn tất như `CREATE_COMPLETE` hoặc `UPDATE_COMPLETE`; do đó chỉ có thể kết luận quá trình triển khai đã được khởi tạo, chưa thể xác nhận stack đã triển khai thành công.

![AWS SAM bắt đầu triển khai và chờ CloudFormation change set](../../../../images/sam-deployment-progress.png)

*Hình 5.3.1.15. Lệnh deploy bắt đầu với stack và Region đã chọn; ảnh chưa thể hiện trạng thái cuối của stack.*

## f. Kết quả và giới hạn của minh chứng

| Hạng mục | Kết quả thể hiện trong ảnh |
|---|---|
| IAM User triển khai | `sam-deployer` được tạo thành công; luồng tạo user yêu cầu đổi mật khẩu ở lần đăng nhập tiếp theo. |
| Nhóm và policy | Nhóm `OffboardingGatekeeperDeployers` được tạo; trang Permissions hiển thị `AdministratorAccess` và `SignInLocalDevelopmentAccess`. |
| MFA | AWS Console xác nhận một passkey MFA đã được gán. |
| AWS CLI | Profile `offboarding-deployer` trả về ARN của `sam-deployer` và Region `ap-southeast-1`. |
| Lambda IAM Role | Role `offboarding-gatekeeper-dev-lambda-role` tồn tại, có trust policy dành cho Lambda và một inline policy tập trung vào CloudWatch Logs cùng DynamoDB. |
| Kiểm tra SAM | `sam validate --lint` và `sam build` đều hoàn tất thành công. |
| Triển khai | Lệnh deploy đã khởi tạo và đến bước CloudFormation change set; ảnh chưa chứng minh stack hoàn tất. |

Các ảnh hiện có không cho thấy Execution Role của EventBridge Scheduler. Ngoài ra, một phần JSON policy bị khuất khỏi ảnh; vì vậy không thể suy ra toàn bộ danh sách action/resource ngoài các dòng và phần tổng hợp đang hiển thị.
