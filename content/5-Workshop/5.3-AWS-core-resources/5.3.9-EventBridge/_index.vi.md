---
title: "Amazon EventBridge"
date: 2026-12-20
weight: 9
chapter: false
pre: " <b> 5.3.9. </b> "
---

# 5.3.9. Amazon EventBridge: Event bus và lịch Scheduler

Offboarding Gatekeeper-Lite sử dụng Amazon EventBridge Scheduler để kích hoạt Sweeper Lambda theo lịch trong giai đoạn kiểm thử. Cần phân biệt Scheduler với Event bus: ảnh minh chứng trong mục này đang mở trang **Event buses**, không phải trang **Scheduler > Schedules**.

## a. Event bus mặc định

AWS Console đang ở Region Singapore, mã vùng **ap-southeast-1**. Trang Event buses hiển thị event bus **default**, loại **Classic**, cùng ARN kết thúc bằng **event-bus/default**. Mục Schema discovery có trạng thái **Not Initiated**. Bảng Event buses bên dưới hiển thị **0**, nghĩa là không có custom event bus nào được liệt kê trong ảnh.

![Trang Event buses hiển thị event bus mặc định và không có custom event bus](../../../images/eventbridge-default-event-bus.png)

*Hình 5.3.9.1. AWS Console hiển thị event bus mặc định trong Region Singapore và danh sách custom event bus có số lượng 0.*

Ảnh này xác nhận trạng thái Event bus tại thời điểm chụp. Ảnh không hiển thị tên, trạng thái, tần suất hoặc target của một lịch Scheduler.

## b. Lịch Scheduler của workflow

Trong giai đoạn kiểm thử, lịch **offboarding-gatekeeper-dev-sweeper-hourly** được cấu hình chạy mỗi giờ theo biểu thức **rate(1 hour)** và gọi Lambda **offboarding-gatekeeper-dev-sweeper-worker**. Cấu hình lịch và target được ghi nhận tại mục 5.3.8 và mục 5.4.

Sau kiểm thử, lịch được vô hiệu hóa và danh sách EventBridge Schedules hiển thị 0 trong minh chứng ở mục 5.6. Vì vậy, cấu hình chạy mỗi giờ mô tả giai đoạn kiểm thử; không có nghĩa lịch vẫn đang bật sau khi dọn dẹp.

## c. Kết luận

Minh chứng của mục này xác nhận Event bus mặc định tồn tại và không có custom event bus nào được liệt kê trong ảnh. Thông tin về lịch Sweeper được đối chiếu riêng với các minh chứng Scheduler tại mục 5.3.8, 5.4 và 5.6.
