---
title: "Các bài blogs đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Phần dưới đây liệt kê và giới thiệu ba bài blog đã đăng trên [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj):

### [Blog 1 - Amazon Polly Bidirectional Streaming: Tăng tốc tổng hợp giọng nói cho ứng dụng AI hội thoại](3.1-Blog1/)
Bài viết giới thiệu `StartSpeechSynthesisStream` của Amazon Polly, cho phép ứng dụng gửi văn bản được tạo dần từ mô hình ngôn ngữ lớn (LLM) và đồng thời nhận các đoạn âm thanh trong cùng một phiên HTTP/2 hai chiều. Bài viết cũng trình bày kiến trúc và luồng xử lý, so sánh với API `SynthesizeSpeech`, đồng thời phân tích kết quả benchmark trong cấu hình thử nghiệm của AWS cùng những giới hạn triển khai cần lưu ý.
Minh chứng: ![Minh chứng blog 1](../../../images/Minhchungblog1.png)
fb: https://www.facebook.com/hoang.kim.304010/

### [Blog 2 - Chiến lược kiểm soát và tối ưu chi phí AWS với Budget Controls for AWS](3.2-Blog2/)
Bài viết phân tích cách Budget Controls for AWS kết hợp AWS Budgets, AWS Config và các dịch vụ tự động hóa để cảnh báo hoặc xử lý tài nguyên theo tag `BudgetControlAction`. Với các ngưỡng mặc định 80% và 90%, giải pháp có thể gửi cảnh báo rồi kích hoạt quy trình `Inform`, `Stop` hoặc `Terminate`; bài viết còn minh họa triển khai, kiểm tra trên Amazon EC2 và nêu rõ phạm vi hỗ trợ, độ trễ cập nhật ngân sách cũng như chi phí vận hành.
Minh chứng: ![Minh chứng blog 2](../../../images/Minhchungblog2.png)
fb: https://www.facebook.com/hoang.kim.304010/

### [Blog 3 - Xử lý đơn hàng đa vùng trên AWS: Thiết kế cơ chế chuyển vùng DNS cho ứng dụng hướng sự kiện](3.3-Blog3/)
Bài viết mô tả kiến trúc xử lý đơn hàng đa vùng theo mô hình Active-Passive: Route 53 theo dõi sức khỏe endpoint và chuyển các truy vấn DNS mới sang Secondary Region khi Primary gặp sự cố. Mỗi Region có quy trình API Gateway, EventBridge, SQS và Lambda riêng, còn DynamoDB Global Tables sao chép dữ liệu giữa các Region; bài viết cũng phân tích failover, failback, xử lý thông điệp và đơn hàng trùng lặp, cùng các giới hạn về DNS, tính nhất quán dữ liệu, RTO/RPO và chi phí.
Minh chứng: ![Minh chứng blog 3](../../../images/Minhchungblog3.png)
fb: https://www.facebook.com/hoang.kim.304010/