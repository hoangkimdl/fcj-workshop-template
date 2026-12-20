---
title: "Amazon API Gateway"
date: 2026-12-20
weight: 5
chapter: false
pre: " <b> 5.3.5. </b> "
---

# 5.3.5. Tạo HTTP API bằng Amazon API Gateway

API được cấu hình trong AWS Console tại Region Singapore (`ap-southeast-1`) để chuyển các request HTTP đến Lambda `offboarding-gatekeeper-dev-api`.

## a. Chọn loại API và cấu hình ban đầu

Trong trang Create API, loại **HTTP API** được chọn. Tên API nhập trong wizard là `offboarding-gatekeeper-dev-http-api`; IP address type được đặt là **IPv4**.

![Chọn loại HTTP API](../../../../images/api-gateway-http-api-type.png)

*Hình 5.3.5.1. Chọn HTTP API trong các loại API Gateway.*

![Tên API và loại địa chỉ IP](../../../../images/api-gateway-config.png)

*Hình 5.3.5.2. API được đặt tên `offboarding-gatekeeper-dev-http-api` và chọn IPv4.*

## b. Khai báo routes và Lambda integration

Wizard khai báo bốn route; mỗi route đều chọn integration target `offboarding-gatekeeper-dev-api`:

| Method | Resource path | Integration target |
|---|---|---|
| `POST` | `/departures` | `offboarding-gatekeeper-dev-api` |
| `GET` | `/departures/{departureId}` | `offboarding-gatekeeper-dev-api` |
| `POST` | `/departures/{departureId}/tasks/{taskId}/complete` | `offboarding-gatekeeper-dev-api` |
| `POST` | `/departures/{departureId}/tasks/{taskId}/waive` | `offboarding-gatekeeper-dev-api` |

![Bốn route trong wizard tạo HTTP API](../../../../images/api-gateway-routes-setup.png)

*Hình 5.3.5.3. Bốn route được cấu hình để gọi cùng Lambda function `offboarding-gatekeeper-dev-api`.*

## c. Cấu hình stage và tạo API

Trong wizard, stage được đặt tên `dev` và **Auto-deploy** được bật. Trang Review and create lặp lại API name, IPv4, Lambda integration, bốn route và stage `dev`. AWS Console sau đó xác nhận tạo API thành công với API ID `3winvwsc90`.

![Stage dev với Auto-deploy bật](../../../../images/api-gateway-stage-dev.png)

*Hình 5.3.5.4. Stage `dev` được cấu hình bật Auto-deploy trong wizard.*

![Trang rà soát cấu hình API](../../../../images/api-gateway-review.png)

*Hình 5.3.5.5. Trang Review and create hiển thị integration Lambda, routes và stage `dev`.*

![AWS Console xác nhận tạo API](../../../../images/api-gateway-created.png)

*Hình 5.3.5.6. Console xác nhận tạo `offboarding-gatekeeper-dev-http-api`; API ID là `3winvwsc90`.*

## d. Tạo JWT authorizer liên kết với Amazon Cognito

Một authorizer tên `CognitoJwtAuthorizer` được tạo với loại **JWT**. Identity source là `$request.header.Authorization`. Issuer URL được nhập là:

```text
https://cognito-idp.ap-southeast-1.amazonaws.com/ap-southeast-1_G2P3FBCsJ
```

Audience được nhập là app client ID `aushg3brrhr8ms443kjn1ec6c`.

![Cấu hình JWT authorizer](../../../../images/api-gateway-jwt-authorizer-config.png)

*Hình 5.3.5.7. Authorizer nhận token từ header Authorization và kiểm tra issuer cùng audience đã khai báo.*

AWS Console xác nhận đã tạo authorizer `CognitoJwtAuthorizer`.

![Authorizer được tạo thành công](../../../../images/api-gateway-authorizer-created.png)

*Hình 5.3.5.8. Console xác nhận tạo thành công `CognitoJwtAuthorizer`.*

## e. Trạng thái gắn authorizer vào routes

Sau khi tạo authorizer, các trang Authorization được chụp cho thấy **chưa có authorizer được gắn** vào các route sau:

- `POST /departures`
- `POST /departures/{departureId}/tasks/{taskId}/complete`
- `POST /departures/{departureId}/tasks/{taskId}/waive`

Ở các màn hình này, `CognitoJwtAuthorizer` xuất hiện trong danh sách lựa chọn và nút **Attach authorizer** vẫn hiển thị. Ảnh không cho biết trạng thái authorizer của `GET /departures/{departureId}`, nên không thể kết luận cả bốn route đã được bảo vệ.

![POST departures chưa có authorizer gắn vào](../../../../images/api-gateway-post-departures-auth.png)

*Hình 5.3.5.9. `POST /departures` hiển thị “No authorizer attached”.*

![POST complete chưa có authorizer gắn vào](../../../../images/api-gateway-post-complete-auth.png)

*Hình 5.3.5.10. `POST /departures/{departureId}/tasks/{taskId}/complete` chưa có authorizer gắn vào.*

![POST waive chưa có authorizer gắn vào](../../../../images/api-gateway-post-waive-auth.png)

*Hình 5.3.5.11. `POST /departures/{departureId}/tasks/{taskId}/waive` chưa có authorizer gắn vào.*

## f. Cấu hình CORS cho HTTP API

Một ảnh Console hiển thị cấu hình CORS trống: chưa có Allowed Origin, Allowed Headers hoặc Allowed Methods; Expose Headers cũng trống, Max-Age là **0 giây**, và Allow Credentials là **No**.

![Trạng thái CORS trống trong AWS Console](../../../../images/api-gateway-cors-empty.png)

*Hình 5.3.5.12. Màn hình CORS hiển thị chưa có origin, header hoặc method được cho phép.*

Biểu mẫu cấu hình ghi các giá trị:

| Thuộc tính CORS | Giá trị hiển thị |
|---|---|
| Allowed origin | `http://localhost:5173` |
| Allowed headers | `authorization`, `content-type` |
| Allowed methods | `GET`, `POST`, `OPTIONS` |
| Expose headers | Không có |
| Max-Age | **300 giây** |
| Allow credentials | **No** (`false`) |

![Biểu mẫu cấu hình CORS](../../../../images/api-gateway-cors-form.png)

*Hình 5.3.5.13. Biểu mẫu CORS với origin localhost, hai request headers, ba methods và Max-Age 300.*

Một ảnh Console khác hiển thị các giá trị này trong phần Configure CORS, nhưng dropdown stage đang là `-` và nút **Deploy** vẫn có mặt. Ảnh ghi nhận cấu hình trên trang API; nó không cho thấy thao tác deploy CORS lên một stage cụ thể.

![Các giá trị CORS hiển thị trong trang API Gateway](../../../../images/api-gateway-cors-configured-view.png)

*Hình 5.3.5.14. Trang CORS hiển thị origin, headers, methods và Max-Age 300; stage chưa được chọn trong màn hình này.*

Lệnh AWS CLI `apigatewayv2 get-api` truy vấn `CorsConfiguration` cho API `3winvwsc90` tại `ap-southeast-1` trả về cấu hình:

```json
{
  "AllowCredentials": false,
  "AllowHeaders": [
    "authorization",
    "content-type"
  ],
  "AllowMethods": [
    "GET",
    "POST",
    "OPTIONS"
  ],
  "AllowOrigins": [
    "http://localhost:5173"
  ],
  "MaxAge": 300
}
```

![Kết quả AWS CLI truy vấn CorsConfiguration](../../../../images/api-gateway-cors-cli-result.png)

*Hình 5.3.5.15. AWS CLI trả về `AllowOrigins`, `AllowHeaders`, `AllowMethods`, `AllowCredentials` và `MaxAge` của API.*

Trong một ảnh Console khác, mục Allowed Origin lại ghi **No Origins are allowed**, trong khi hai headers, ba methods và Max-Age 300 vẫn hiển thị. Trạng thái này khác với biểu mẫu và kết quả `get-api` ở trên; vì vậy, các ảnh được ghi nhận như những trạng thái Console khác nhau, thay vì gộp chúng thành một cấu hình duy nhất.

![Ảnh Console CORS khác hiển thị không có Allowed Origin](../../../../images/api-gateway-cors-no-origin-view.png)

*Hình 5.3.5.16. Một trạng thái Console hiển thị không có Allowed Origin dù headers và methods vẫn được liệt kê.*

## g. Tổng hợp kết quả và giới hạn minh chứng

| Hạng mục | Kết quả thể hiện trong ảnh |
|---|---|
| Loại API | HTTP API |
| Tên và ID | `offboarding-gatekeeper-dev-http-api`; ID `3winvwsc90` |
| IP address type | IPv4 |
| Integration | Bốn route đều trỏ đến Lambda `offboarding-gatekeeper-dev-api` |
| Stage | `dev`, Auto-deploy bật trong wizard |
| JWT authorizer | `CognitoJwtAuthorizer`; identity source `$request.header.Authorization`; issuer Cognito và audience app client được khai báo |
| Trạng thái bảo vệ route | Ba route POST nêu trên được chụp với trạng thái chưa gắn authorizer; trạng thái route GET không được thể hiện |
| CORS | Kết quả CLI `get-api` hiển thị origin `http://localhost:5173`, headers `authorization` và `content-type`, methods `GET`, `POST`, `OPTIONS`, Max-Age 300, Allow Credentials false; một ảnh Console khác lại ghi `No Origins are allowed` |

Ảnh xác nhận tạo API và authorizer, nhưng không có kết quả gọi endpoint hoặc phản hồi từ API. Vì vậy, chúng chưa chứng minh API đã được kiểm thử thành công. Với CORS, CLI xác nhận cấu hình ở cấp API tại thời điểm truy vấn; ảnh Console có stage `-` không xác nhận thao tác deploy lên một stage cụ thể, và một ảnh Console khác còn hiển thị trạng thái origin khác với kết quả CLI.
