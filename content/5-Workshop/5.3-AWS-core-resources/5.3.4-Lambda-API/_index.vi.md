---
title: "AWS Lambda"
date: 2026-12-20
weight: 4
chapter: false
pre: " <b> 5.3.4. </b> "
---

# 5.3.4. Triển khai và kiểm thử AWS Lambda cho API

## a. Tạo Lambda Function

Trong AWS Console tại Region Singapore (`ap-southeast-1`), Function `offboarding-gatekeeper-dev-api` được tạo theo lựa chọn **Author from scratch**. Console sau đó hiển thị thông báo tạo Function thành công.

![Biểu mẫu tạo Lambda Function từ đầu](../../../../images/lambda-function-create-form.png)

*Hình 5.3.4.1. Tùy chọn tạo Function từ đầu và tên `offboarding-gatekeeper-dev-api` trong biểu mẫu.*

![AWS Console xác nhận Function đã được tạo](../../../../images/lambda-function-created.png)

*Hình 5.3.4.2. AWS Console xác nhận tạo thành công Function `offboarding-gatekeeper-dev-api`.*

Trong cấu hình Function, mục **Custom execution role** hiển thị role `offboarding-gatekeeper-dev-lambda-role` được chọn. Role này cũng được mô tả trong mục IAM 5.3.1; ảnh ở đây ghi nhận lựa chọn role trên cấu hình Lambda.

![Custom execution role được chọn cho Function](../../../../images/lambda-execution-role-setting.png)

*Hình 5.3.4.3. Role `offboarding-gatekeeper-dev-lambda-role` được chọn trong cấu hình Function.*

## b. Cập nhật mã và cấu hình Function

Màn hình cập nhật mã cho thấy gói `offboarding-gatekeeper-lambda.zip` đã được chọn để tải lên; dung lượng hiển thị là **19.44 MB**. Sau bước này, AWS Console báo cập nhật Function thành công.

![Gói ZIP được chọn để cập nhật mã Lambda](../../../../images/lambda-package-selected.png)

*Hình 5.3.4.4. Gói `offboarding-gatekeeper-lambda.zip` (19.44 MB) được chọn trong hộp thoại cập nhật mã.*

![AWS Console xác nhận cập nhật Function thành công](../../../../images/lambda-update-success.png)

*Hình 5.3.4.5. AWS Console xác nhận cập nhật Function `offboarding-gatekeeper-dev-api` thành công.*

Ảnh runtime sau lần cập nhật sau cùng hiển thị:

- Runtime: **Python 3.12**.
- Handler: `src.api.app.lambda_handler`.
- Architecture: **x86_64**.

Một ảnh runtime trước đó còn hiển thị handler `lambda_function.lambda_handler`; ảnh sau khi cập nhật runtime xác nhận giá trị đang hiển thị là `src.api.app.lambda_handler`. Báo cáo dùng giá trị trong ảnh sau cùng, không gộp hai trạng thái handler.

![Runtime, handler và architecture sau cập nhật](../../../../images/lambda-runtime-handler.png)

*Hình 5.3.4.6. Màn hình runtime sau cập nhật ghi Python 3.12, handler `src.api.app.lambda_handler` và architecture `x86_64`.*

Trang General configuration hiển thị mô tả **Handles employee offboarding API requests.**, bộ nhớ **256 MB**, ephemeral storage **512 MB**, timeout **15 giây** và SnapStart **None**.

![Cấu hình cơ bản của Lambda Function](../../../../images/lambda-basic-settings.png)

*Hình 5.3.4.7. Các thông số General configuration hiển thị sau khi cập nhật.*

Function có một biến môi trường:

| Key | Value |
|---|---|
| `TABLE_NAME` | `offboarding-gatekeeper-dev` |

![Biến môi trường TABLE_NAME của Function](../../../../images/lambda-table-environment-variable.png)

*Hình 5.3.4.8. AWS Console hiển thị `TABLE_NAME=offboarding-gatekeeper-dev`.*

Trong trang này, AWS Console cũng ghi các environment variables được mã hóa khi lưu bằng Lambda service key mặc định.

Trong terminal cục bộ, ảnh ghi nhận kiểm tra handler cho kết quả `Lambda handler: OK` và kiểm tra checklist cho kết quả `Checklist: OK - 8 tasks`. Đây là kết quả của lệnh kiểm tra được hiển thị trong terminal; ảnh không thể hiện toàn bộ một lần chạy test suite.

![Kết quả kiểm tra handler và checklist tại máy cục bộ](../../../../images/lambda-local-handler-check.png)

*Hình 5.3.4.9. Terminal hiển thị handler hợp lệ và checklist có 8 task.*

## c. Tạo và chạy Lambda test event

Trong Lambda Console, test event `Offboarding-SmokeTest` được cấu hình là **Synchronous** và **Private**. Đây là event thử nghiệm trong Lambda Console, không phải bằng chứng cho thấy API Gateway đã được gọi.

![Cấu hình Lambda test event](../../../../images/lambda-test-event-settings.png)

*Hình 5.3.4.10. Test event `Offboarding-SmokeTest` dùng invocation đồng bộ và phạm vi chia sẻ Private.*

Event JSON dùng định dạng API Gateway payload **2.0**, với route key `GET /__smoke_test_not_found` và path `/__smoke_test_not_found`.

![JSON của test event](../../../../images/lambda-test-event-json.png)

*Hình 5.3.4.11. Payload thử nghiệm mô phỏng một yêu cầu GET tới route có tên `__smoke_test_not_found`.*

AWS Console xác nhận event `Offboarding-SmokeTest` đã được lưu.

![AWS Console xác nhận đã lưu test event](../../../../images/lambda-test-event-saved.png)

*Hình 5.3.4.12. Thông báo xác nhận test event đã được lưu.*

Khi chạy event, Lambda Console báo **Executing function: succeeded**. Tuy nhiên, response của handler là HTTP `404` với nội dung `API route not found.` Vì payload gọi route có tên `__smoke_test_not_found`, kết quả này chứng minh Function đã được invoke và trả về phản hồi cho route không tìm thấy; nó **không** chứng minh một API nghiệp vụ hợp lệ đã trả về thành công `2xx`.

![Kết quả chạy test event](../../../../images/lambda-test-result.png)

*Hình 5.3.4.13. Invocation hoàn tất nhưng response là HTTP 404 `API route not found.`*

## d. Kết quả và giới hạn của minh chứng

| Hạng mục | Kết quả thể hiện trong ảnh |
|---|---|
| Function | `offboarding-gatekeeper-dev-api` được tạo và AWS Console xác nhận cập nhật thành công. |
| Runtime | Python 3.12, handler `src.api.app.lambda_handler`, architecture `x86_64` trên ảnh sau cập nhật. |
| Cấu hình | 256 MB memory, 512 MB ephemeral storage, timeout 15 giây, SnapStart None. |
| Execution role | Cấu hình Lambda hiển thị role `offboarding-gatekeeper-dev-lambda-role` được chọn. |
| Biến môi trường | `TABLE_NAME=offboarding-gatekeeper-dev`; Console ghi environment variables được mã hóa khi lưu bằng Lambda service key mặc định. |
| Kiểm tra cục bộ | Terminal ghi `Lambda handler: OK` và checklist có 8 task; ảnh không cho thấy toàn bộ test suite. |
| Lambda test event | Event riêng tư `Offboarding-SmokeTest` được lưu và chạy đồng bộ; invocation hoàn tất với response HTTP 404 cho route thử nghiệm không tồn tại. |

Các ảnh chưa chứng minh API Gateway đã được nối với Function hoặc một route nghiệp vụ đã được kiểm thử thành công. Do đó, kết quả `404` trong test event được ghi đúng như response quan sát được, không xem là bằng chứng cho một yêu cầu API thành công.
