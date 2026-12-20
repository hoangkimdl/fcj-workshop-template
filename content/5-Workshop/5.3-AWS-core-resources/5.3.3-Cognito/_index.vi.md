---
title: "Amazon Cognito"
date: 2026-12-20
weight: 3
chapter: false
pre: " <b> 5.3.3. </b> "
---

# 5.3.3. Cấu hình Amazon Cognito cho ứng dụng

Các thao tác trong ảnh được thực hiện trên AWS Console tại Region Singapore (`ap-southeast-1`). Phần này ghi nhận user pool, app client, xác minh email và các user group đã tạo.

## a. Tạo user pool và ứng dụng SPA

Trong wizard tạo tài nguyên, loại ứng dụng **Single-page application (SPA)** được chọn và tên ứng dụng là `offboarding-gatekeeper-dev-web-client`. Email được chọn làm sign-in identifier; số điện thoại và username không được chọn. Thuộc tính bắt buộc khi đăng ký là `email`.

![Loại ứng dụng và tên ứng dụng Cognito](../../../../images/cognito-app-create.png)

*Hình 5.3.3.1. Chọn loại ứng dụng SPA và đặt tên `offboarding-gatekeeper-dev-web-client`.*

![Tùy chọn đăng ký và thuộc tính bắt buộc](../../../../images/cognito-signup-options.png)

*Hình 5.3.3.2. Email là thuộc tính bắt buộc; checkbox Enable self-registration không được chọn trong wizard tạo user pool.*

AWS Console xác nhận đã tạo ứng dụng cùng user pool hiển thị tên `User pool - kvqv6u`. Ở Quick setup guide, React được chọn làm nền tảng tham khảo.

![AWS Console xác nhận tạo ứng dụng và user pool](../../../../images/cognito-created.png)

*Hình 5.3.3.3. Console xác nhận tạo ứng dụng và user pool; React đang được chọn trong Quick setup guide.*

## b. Cấu hình xác minh email và phương thức gửi thư

Trang Sign-up sau khi cập nhật cho biết Cognito tự động gửi thông báo xác minh và xác nhận tài khoản; thuộc tính được xác minh là email. Khi người dùng đang chờ xác minh thay đổi email, địa chỉ email cũ vẫn được giữ hoạt động. `email` cũng được liệt kê là thuộc tính bắt buộc.

![Tùy chọn xác minh email sau khi lưu](../../../../images/cognito-signup-verification.png)

*Hình 5.3.3.4. Tự động gửi thông báo, xác minh email và giữ email hiện tại hoạt động khi thay đổi email đang chờ xác minh.*

Trang Authentication methods hiển thị email được gửi bằng Cognito, địa chỉ gửi `no-reply@verificationemail.com` và SES Region Asia Pacific (Singapore). Các trường cấu hình SMS hiển thị dấu gạch ngang; Console cũng nhắc cần hoàn tất các phụ thuộc dịch vụ để thiết lập SMS.

![Cấu hình email và trạng thái SMS](../../../../images/cognito-email-sms-settings.png)

*Hình 5.3.3.5. Email dùng dịch vụ gửi của Cognito tại Singapore; cấu hình SMS chưa được điền trong màn hình này.*

## c. Chính sách mật khẩu

Màn hình Authentication methods ban đầu hiển thị độ dài tối thiểu 8 ký tự, yêu cầu có chữ số, ký tự đặc biệt, chữ hoa và chữ thường; mật khẩu tạm do quản trị viên đặt hết hạn sau 7 ngày. Cùng màn hình cho biết xác minh passkey ở trạng thái Preferred.

![Thông tin chính sách mật khẩu và passkey hiển thị ban đầu](../../../../images/cognito-auth-methods-before-edit.png)

*Hình 5.3.3.6. Màn hình Authentication methods hiển thị chính sách 8 ký tự, bốn loại ký tự và thời hạn mật khẩu tạm 7 ngày.*

Trong màn hình chỉnh sửa tiếp theo, chế độ **Custom** được chọn, độ dài tối thiểu đặt là **12** ký tự; chữ số, chữ hoa và chữ thường được chọn, còn yêu cầu ký tự đặc biệt không được chọn. Thời hạn mật khẩu tạm vẫn là 7 ngày; ô giới hạn số lần dùng lại mật khẩu để trống. Console sau đó báo cập nhật password policy thành công, nhưng ảnh xác nhận này không hiển thị lại các giá trị đã lưu.

![Các giá trị trong màn hình chỉnh sửa password policy](../../../../images/cognito-password-edit.png)

*Hình 5.3.3.7. Màn hình chỉnh sửa chọn độ dài 12 ký tự, chữ số, chữ hoa và chữ thường; không chọn ký tự đặc biệt.*

## d. App client và luồng xác thực

App client có tên `offboarding-gatekeeper-dev-web-client`. Màn hình chi tiết không hiển thị client secret (giá trị là `-`). Trong màn hình chỉnh sửa authentication flows, các lựa chọn được đánh dấu gồm username/password (`ALLOW_USER_PASSWORD_AUTH`), SRP (`ALLOW_USER_SRP_AUTH`) và lấy token từ phiên đã xác thực (`ALLOW_REFRESH_TOKEN_AUTH`). Choice-based sign-in, xác thực bằng thông tin quản trị phía server và custom auth flow không được chọn; hai lựa chọn token exchange cho delegation và impersonation cũng không được chọn trong các ảnh chỉnh sửa.

![Các authentication flow trong màn hình chỉnh sửa app client](../../../../images/cognito-app-client-flows.png)

*Hình 5.3.3.8. Màn hình chỉnh sửa app client đánh dấu username/password, SRP và refresh-token authentication.*

Các giá trị thời hạn hiển thị trong cấu hình app client là: authentication flow session **3 phút**, refresh token **5 ngày**, access token **60 phút** và ID token **60 phút**. Hai tùy chọn **Enable token revocation** và **Prevent user existence errors** được bật. AWS Console sau đó báo app client đã được cập nhật thành công.

![Thời hạn token và các cấu hình bảo mật của app client](../../../../images/cognito-app-client-token-settings.png)

*Hình 5.3.3.9. Thời hạn session/token và hai tùy chọn bảo mật được bật trong màn hình chỉnh sửa.*

![AWS Console xác nhận app client được cập nhật](../../../../images/cognito-app-client-updated.png)

*Hình 5.3.3.10. AWS Console xác nhận cập nhật app client `offboarding-gatekeeper-dev-web-client` thành công.*

![Thông tin app client trên AWS Console](../../../../images/cognito-app-client-details.png)

*Hình 5.3.3.11. Trang chi tiết app client hiển thị tên, thời hạn token và các authentication flow được liệt kê.*

Ảnh trang chi tiết app client liệt kê **Choice-based sign-in**, **Secure remote password (SRP)** và **Get user tokens from existing authenticated sessions**. Riêng lựa chọn Choice-based sign-in không khớp với checkbox `ALLOW_USER_AUTH` đang bỏ chọn trong màn hình chỉnh sửa. Vì vậy, báo cáo giữ nguyên nội dung theo từng màn hình và không kết luận trạng thái cuối của lựa chọn này.

## e. Tạo các user group

Danh sách cuối cùng hiển thị ba group:

| Group | Description | Precedence |
|---|---|---|
| `finance` | `Finance users.` | Chưa đặt |
| `hr` | `Human Resources users.` | Chưa đặt |
| `it` | `Information Technology users.` | Chưa đặt |

![Danh sách ba Cognito user group](../../../../images/cognito-groups-final.png)

*Hình 5.3.3.12. Ba group `finance`, `hr` và `it` đã xuất hiện trong user pool; precedence chưa được đặt.*

## f. Tạo người dùng trong user pool

Ba tài khoản được tạo trong user pool `User pool - kvqv6u`: `test-finance@example.com`, `test-hr@example.com` và `test-it@example.com`. Các ảnh tạo user cho thấy email được đánh dấu là đã xác minh. Tùy chọn **Don't send an invitation** được chọn trong ảnh tạo user finance và HR; ảnh tạo user IT không hiển thị phần Invitation message. Giá trị mật khẩu tạm không được đưa vào báo cáo.

![Tạo người dùng test-finance](../../../../images/cognito-create-finance-user.png)

*Hình 5.3.3.13. Email `test-finance@example.com` được nhập và đánh dấu đã xác minh khi tạo user.*

![Tạo người dùng test-hr](../../../../images/cognito-create-hr-user.png)

*Hình 5.3.3.14. Email `test-hr@example.com` được nhập và đánh dấu đã xác minh khi tạo user.*

![Tạo người dùng test-it](../../../../images/cognito-create-it-user.png)

*Hình 5.3.3.15. Email `test-it@example.com` được nhập và đánh dấu đã xác minh khi tạo user.*

Danh sách sau khi tạo hiển thị cả ba user ở trạng thái **Enabled**, email verified là **Yes**, và confirmation status là **Force change password**.

![Danh sách ba user Cognito](../../../../images/cognito-users-final-list.png)

*Hình 5.3.3.16. Danh sách cuối hiển thị ba user đã bật, email đã xác minh và trạng thái yêu cầu đổi mật khẩu.*

## g. Thêm user vào group

Các thông báo thành công trong AWS Console xác nhận từng user được thêm vào group tương ứng:

| Email | User ID (`sub`) | Group |
|---|---|---|
| `test-finance@example.com` | `897a05fc-d0b1-7042-37a4-5e290526138f` | `finance` |
| `test-hr@example.com` | `499a35fc-30e1-7025-7118-d59567048e14` | `hr` |
| `test-it@example.com` | `89ea958c-d041-70c1-61b5-d1c1ebe1acec` | `it` |

![Xác nhận thêm user finance vào group](../../../../images/cognito-finance-user-group-added.png)

*Hình 5.3.3.17. Console xác nhận user `897a05fc-d0b1-7042-37a4-5e290526138f` đã được thêm vào group `finance`.*

![Xác nhận thêm user HR vào group](../../../../images/cognito-hr-user-group-added.png)

*Hình 5.3.3.18. Console xác nhận user `499a35fc-30e1-7025-7118-d59567048e14` đã được thêm vào group `hr`.*

![Xác nhận thêm user IT vào group](../../../../images/cognito-it-user-group-added.png)

*Hình 5.3.3.19. Console xác nhận user `89ea958c-d041-70c1-61b5-d1c1ebe1acec` đã được thêm vào group `it`.*

## h. Tổng hợp kết quả và giới hạn minh chứng

| Hạng mục | Kết quả thể hiện trong ảnh |
|---|---|
| User pool và ứng dụng | Console xác nhận tạo user pool `User pool - kvqv6u` và ứng dụng SPA `offboarding-gatekeeper-dev-web-client`; React được chọn trong Quick setup guide |
| Định danh/đăng ký | Email là sign-in identifier và required attribute; self-registration không được chọn trong wizard tạo pool |
| Xác minh email | Cognito tự gửi email xác minh/xác nhận; email cũ vẫn hoạt động khi thay đổi email đang chờ xác minh |
| Password policy | Màn hình chỉnh sửa đặt 12 ký tự, chữ số, chữ hoa, chữ thường và bỏ yêu cầu ký tự đặc biệt; ảnh báo cập nhật thành công nhưng không đọc lại chính sách sau khi lưu |
| App client | Không hiển thị client secret; session 3 phút, refresh token 5 ngày, access/ID token 60 phút; token revocation và prevent user existence errors được bật |
| Users | Có `test-finance@example.com`, `test-hr@example.com`, `test-it@example.com`; cả ba hiển thị Enabled, email verified và Force change password |
| Groups | Có `finance`, `hr`, `it`; chưa đặt precedence. Console xác nhận từng user được thêm vào group cùng tên tương ứng |

Các ảnh xác nhận tạo user và thêm họ vào group, nhưng không cho thấy người dùng hoàn tất lần đăng nhập hoặc đổi mật khẩu đầu tiên, hay ứng dụng React đã tích hợp thành công. Ô Return URL trong wizard tạo ứng dụng chỉ hiện tiền tố `https://`, chưa có URL hoàn chỉnh trong ảnh. Trạng thái Choice-based sign-in cũng khác nhau giữa trang chi tiết và màn hình chỉnh sửa như đã nêu ở trên.

