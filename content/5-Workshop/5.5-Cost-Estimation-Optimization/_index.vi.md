---
title: "Cost Estimation and Optimization"
date: 2026-12-20
weight: 50
chapter: false
pre: " <b> 5.5. </b> "
---

# 5.5. Ước tính và tối ưu chi phí (Cost Estimation and Optimization)

Mục này ghi nhận số liệu trên **Billing and Cost Management** tại thời điểm chụp ảnh và đề xuất cách theo dõi chi phí cho Offboarding Gatekeeper-Lite. Billing Home và trang Credits trong ảnh đang ở chế độ **Global**, nên đây là số liệu cấp tài khoản, không phải chi phí riêng của ứng dụng. Ảnh không có bộ lọc theo service, tag hay stack; vì vậy không thể dùng các số tổng này để kết luận chi phí chính xác của từng Lambda, DynamoDB, API Gateway hoặc tài nguyên khác.

## 5.5.1. Chi phí và dự báo trên Billing Home

Billing Home ghi nhận **Month-to-date cost** là **$29.00**. Chi phí cùng kỳ tháng trước cũng là **$29.00** cho khoảng ngày **Nov 1–15**, tương ứng thay đổi **0%** so với cùng kỳ. **Total forecasted cost for current month** là **$54.84**; **Last month's total cost** là **$29.41**. Console hiển thị dự báo tháng hiện tại cao hơn **86%** so với tổng chi phí tháng trước.

| Chỉ số trên Billing Home | Giá trị trong ảnh | Diễn giải |
|---|---:|---|
| Month-to-date cost | $29.00 | Chi phí đã ghi nhận trong tháng hiện tại tại thời điểm chụp. |
| Chi phí cùng kỳ tháng trước | $29.00 | Console ghi rõ khoảng so sánh là Nov 1–15. |
| So với cùng kỳ tháng trước | 0% | Mức MTD được hiển thị là tương đương. |
| Total forecasted cost for current month | $54.84 | Dự báo tổng chi phí tháng hiện tại; chưa phải hóa đơn cuối tháng. |
| Last month's total cost | $29.41 | Tổng chi phí tháng trước theo Billing Home. |
| Mức dự báo so với tháng trước | +86% | Tỷ lệ tăng do Billing Home hiển thị. |

![Billing Home hiển thị chi phí MTD, dự báo tháng, trạng thái budget và cost anomaly](../../../images/cost-account-summary.png)

*Hình 5.5.1. Billing Home hiển thị MTD $29.00, dự báo tháng $54.84, hai budget đang hoạt động ở trạng thái OK và không phát hiện cost anomaly trong MTD.*

Tại thời điểm chụp, **Cost monitor** hiển thị **2 active budget(s)** với trạng thái **OK**. Phần anomaly hiển thị **None detected** trong MTD và **1 monitor(s) active**. Đây là trạng thái giám sát tại thời điểm chụp, không phải cam kết rằng chi phí các kỳ sau sẽ giữ nguyên hoặc sẽ không phát sinh anomaly.

## 5.5.2. Credits trong tài khoản

Trang Credits hiển thị các số sau trong phần Summary:

| Chỉ số Credits | Giá trị hiển thị |
|---|---:|
| Total available credit | $137.91 |
| Total amount used | $62.09 |
| Total estimated amount remaining | $108.88 |
| Total estimated amount used | $91.12 |

AWS Console ghi chú các giá trị ước tính được cập nhật xấp xỉ mỗi 24 giờ; số tổng được cập nhật khi hóa đơn tháng được hoàn tất. Do đó, các số trên là snapshot tại lúc chụp và không nên cộng hoặc trừ trực tiếp với forecast để suy ra chi phí ròng của riêng ứng dụng.

![Tóm tắt credits với số dư và số đã sử dụng](../../../images/cost-credits-summary.png)

*Hình 5.5.2. Trang Credits hiển thị credit khả dụng, số đã dùng và hai giá trị ước tính.*

Danh sách ghi nhận **6 active credits**. Một hàng đang hiển thị có tên **Explore AWS: Launch an instance using EC2**, giá trị phát hành **$20.00**, ngày bắt đầu **10/08/2026**, ngày hết hạn **10/08/2027** và trạng thái **Active**. Đây là một credit trong danh sách, không phải toàn bộ sáu credit.

![Một credit EC2 đang hoạt động cùng ngày bắt đầu và ngày hết hạn](../../../images/cost-active-credit-example.png)

*Hình 5.5.3. Hàng credit EC2 hiển thị giá trị $20.00, trạng thái Active và thời hạn sử dụng.*

## 5.5.3. Ước tính chi phí riêng cho ứng dụng

Hai ảnh Billing hiện tại không tách chi phí theo workload. Để lập con số riêng cho Offboarding Gatekeeper-Lite, cần phân loại chi phí theo service, tag hoặc phạm vi tài nguyên trong Cost Explorer, rồi giữ cùng một khoảng ngày khi so sánh các kỳ. Có thể gắn tag nhất quán như `Project=OffboardingGatekeeper` và `Environment=dev` cho các tài nguyên hỗ trợ tagging, kích hoạt các cost allocation tag tương ứng trong Billing, sau đó kiểm tra dữ liệu đã xuất hiện trong báo cáo trước khi dùng để phân bổ chi phí.

Khi lập báo cáo, nên tách rõ:

- **Chi phí đã phát sinh:** số MTD, kèm ngày bắt đầu và kết thúc của kỳ đang so sánh.
- **Dự báo:** forecast của tháng hiện tại, ghi rõ đây là giá trị ước tính có thể thay đổi.
- **Credits:** ghi riêng số khả dụng, đã dùng và ước tính; không coi credits là giá niêm yết hay chi phí theo service.
- **Phạm vi:** phân biệt tổng chi phí tài khoản với phần chi phí đã lọc được cho ứng dụng.

Với ảnh hiện có, có thể báo cáo mức chi phí tài khoản và forecast nêu ở mục 5.5.1, nhưng chưa đủ dữ liệu để đưa ra tổng chi phí riêng của ứng dụng hoặc bảng chi phí từng dịch vụ.

## 5.5.4. Đề xuất tối ưu cho Offboarding Gatekeeper-Lite

Các mục dưới đây là hướng tối ưu cần đánh giá; ảnh được cung cấp không chứng minh các thay đổi này đã được thực hiện hoặc đã tạo ra khoản tiết kiệm.

1. **Theo dõi xu hướng và budget.** Giữ hai budget đang hoạt động, kiểm tra phạm vi dịch vụ và ngưỡng cảnh báo của từng budget, đồng thời xem lại forecast $54.84 vì con số này cao hơn tổng tháng trước $29.41 dù MTD đang ngang cùng kỳ. Dùng Cost Explorer để xác định dịch vụ hoặc nhóm tài nguyên tạo ra phần tăng trước khi điều chỉnh.
2. **Gắn tag để phân bổ chi phí.** Dùng cùng quy ước tag dự án và môi trường cho Lambda, DynamoDB, API Gateway, Cognito, SNS, EventBridge Scheduler và CloudWatch nếu dịch vụ hỗ trợ. Sau khi kích hoạt cost allocation tags, chờ dữ liệu được ghi nhận rồi mới dùng chúng để tính chi phí theo dự án.
3. **Rà soát lịch Sweeper.** Lịch `offboarding-gatekeeper-dev-sweeper-hourly` đang Enabled. Xác nhận tần suất hiện tại đáp ứng SLA nhắc việc; chỉ giảm tần suất sau khi kiểm tra ảnh hưởng đến độ trễ thông báo và việc quét task đến hạn.
4. **Đo và điều chỉnh Lambda theo số liệu thực tế.** Theo dõi duration, billed duration, memory sử dụng và số invocation trước khi thay đổi cấu hình. Dùng timeout đủ cho các lần quét hợp lệ, tránh chỉ đặt timeout dài hơn mức cần thiết; không suy ra chi phí Lambda chỉ từ cấu hình memory hoặc timeout.
5. **Giảm truy vấn và log không cần thiết.** Duy trì truy vấn có khóa hoặc index phù hợp cho tác vụ Sweeper thay vì quét toàn bảng khi không cần. Đặt thời hạn lưu CloudWatch Logs theo yêu cầu vận hành và audit; giữ đủ log cần tra cứu, đồng thời tránh lưu log thử nghiệm lâu hơn chính sách yêu cầu.
6. **Dọn tài nguyên môi trường dev sau kiểm thử.** Khi không còn cần chạy demo hoặc xác minh, kiểm kê tài nguyên dev và dọn theo stack/deployment đã dùng. Trước khi xóa, kiểm tra dependency và dữ liệu cần giữ để tránh ảnh hưởng môi trường đang được sử dụng.

## 5.5.5. Kết luận và giới hạn của số liệu

Ảnh chụp cho thấy chi phí MTD cấp tài khoản là **$29.00**, forecast tháng hiện tại là **$54.84**, hai budget ở trạng thái **OK**, một cost anomaly monitor đang hoạt động và trang Credits có các khoản khả dụng/ước tính riêng. Đây là dữ liệu tham chiếu tại thời điểm chụp. Do chưa có Cost Explorer được lọc theo tag, service hoặc stack, mục này không khẳng định $29.00 hay $54.84 là chi phí của riêng Offboarding Gatekeeper-Lite và không đưa ra số tiền tiết kiệm giả định.
