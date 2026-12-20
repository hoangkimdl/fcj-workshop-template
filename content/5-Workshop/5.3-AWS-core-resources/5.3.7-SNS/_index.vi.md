---
title: "Amazon SNS"
date: 2026-12-20
weight: 7
chapter: false
pre: " <b> 5.3.7. </b> "
---

# 5.3.7. Gửi thông báo thử nghiệm bằng Amazon SNS

Amazon SNS topic `offboarding-gatekeeper-dev-alarm-notifications` được dùng làm đích nhận thông báo cho CloudWatch alarm ở mục 5.3.6. Các ảnh được chụp trong AWS Region Singapore (`ap-southeast-1`).

## a. Topic và email subscription

AWS Console hiển thị topic `offboarding-gatekeeper-dev-alarm-notifications` với loại **Standard**. Trang chi tiết của topic có một subscription dùng giao thức **EMAIL** và trạng thái **Confirmed**. Địa chỉ endpoint được che trong ảnh báo cáo.

![Topic SNS Standard trong danh sách](../../../../images/sns-topic-list.png)

*Hình 5.3.7.1. Topic `offboarding-gatekeeper-dev-alarm-notifications` được hiển thị với loại Standard.*

![Email subscription đã được xác nhận](../../../../images/sns-subscription-confirmed.png)

*Hình 5.3.7.2. Topic có một subscription giao thức EMAIL với trạng thái Confirmed; địa chỉ endpoint đã được ẩn.*

## b. Gửi tin nhắn kiểm tra thủ công

Trong màn hình **Publish message**, subject được đặt là `SNS Test - Offboarding Gatekeeper`. Message structure được chọn là **Identical payload for all delivery protocols**, tức cùng một nội dung được gửi tới các endpoint đăng ký bất kể giao thức nhận.

![Subject của tin nhắn kiểm tra SNS](../../../../images/sns-message-subject.png)

*Hình 5.3.7.3. Subject `SNS Test - Offboarding Gatekeeper` trong biểu mẫu gửi tin nhắn.*

Nội dung tin nhắn ghi rõ đây là một lần gửi thử thủ công và không đại diện cho lỗi Lambda hoặc sự kiện CloudWatch alarm:

```text
OFFBOARDING GATEKEEPER - SNS TEST

This is a test notification from Amazon SNS.

Project: Offboarding Gatekeeper
AWS Region: ap-southeast-1
SNS Topic: offboarding-gatekeeper-dev-alarm-notifications

Purpose: Verify that the SNS topic can successfully deliver email notifications to the subscribed email endpoint.

This is a manual test message. It does not indicate an actual Lambda error or CloudWatch alarm event.

Status: TEST
```

![Payload kiểm tra được nhập trong AWS Console](../../../../images/sns-test-payload.png)

*Hình 5.3.7.4. Payload nêu mục đích kiểm tra SNS và đánh dấu rõ trạng thái TEST.*

Sau khi publish, AWS Console hiển thị thông báo **Message published to topic offboarding-gatekeeper-dev-alarm-notifications successfully**.

![AWS Console xác nhận publish thành công](../../../../images/sns-publish-success.png)

*Hình 5.3.7.5. AWS Console xác nhận tin nhắn đã được publish thành công lên topic SNS.*

## c. Tham chiếu topic trong cấu hình Lambda

Ảnh mã nguồn `template.yaml` cho thấy Lambda resource `SweeperFunction` được cấu hình biến môi trường `SNS_TOPIC_ARN` bằng tham chiếu `!Ref SweeperNotificationTopic`. Đây là bằng chứng về cách template truyền tham chiếu topic vào Lambda; ảnh không hiển thị tên topic sau khi resolve hoặc ARN của resource. Vì vậy, phần này ghi cấu hình `SweeperNotificationTopic` riêng với topic `offboarding-gatekeeper-dev-alarm-notifications` đã kiểm tra trong SNS Console.

![Lambda SweeperFunction tham chiếu SNS topic qua biến môi trường](../../../../images/sns-sweeper-topic-reference.png)

*Hình 5.3.7.6. `SNS_TOPIC_ARN` của `SweeperFunction` được gán từ logical resource `SweeperNotificationTopic` trong template.*

## d. Kết quả và phạm vi xác nhận

Các ảnh xác nhận topic Standard tồn tại, có một email subscription ở trạng thái Confirmed và lần publish thử thủ công được AWS Console báo thành công. Nội dung payload cũng ghi rõ đây không phải sự kiện lỗi Lambda hoặc CloudWatch alarm. Ảnh không cho thấy email đã đến hộp thư người nhận; vì vậy, kết quả được ghi nhận là publish thành công lên topic, không khẳng định đã quan sát được email nhận tại hộp thư.
