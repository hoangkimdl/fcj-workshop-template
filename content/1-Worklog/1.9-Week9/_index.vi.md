---
title: "Worklog Tuần 9"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

- Tìm hiểu Amazon EC2 Auto Scaling và vai trò của dịch vụ trong việc tự động điều chỉnh số lượng EC2 Instance theo nhu cầu sử dụng, góp phần duy trì tính sẵn sàng, khả năng mở rộng và tối ưu chi phí vận hành ứng dụng.
- Nắm được kiến trúc triển khai ứng dụng FCAJ Management kết hợp Amazon EC2 Auto Scaling Group và Elastic Load Balancing, bao gồm VPC, Public Subnet, Private Subnet, Availability Zones, EC2, Amazon RDS, Launch Template, Target Group và Application Load Balancer.
- Có kiến thức về các phương thức mở rộng tài nguyên trong Auto Scaling Group, bao gồm Manual Scaling, Scheduled Scaling, Dynamic Scaling và Predictive Scaling.
- Có kinh nghiệm thực hành chuẩn bị hạ tầng mạng, triển khai EC2 Instance, cấu hình cơ sở dữ liệu Amazon RDS, triển khai ứng dụng web và tạo Auto Scaling Group kết hợp với Application Load Balancer.
- Tìm hiểu Amazon CloudWatch và vai trò của dịch vụ trong việc giám sát tài nguyên AWS, thu thập metrics, quản lý logs, thiết lập cảnh báo và xây dựng dashboard theo dõi hệ thống.
- Có kinh nghiệm thực hành sử dụng CloudWatch Metrics, CloudWatch Logs, CloudWatch Logs Insights, Metric Filters, CloudWatch Alarms và CloudWatch Dashboards để theo dõi hiệu suất cũng như phát hiện các vấn đề phát sinh trong ứng dụng.
- Hiểu cách kết hợp Amazon CloudWatch với Amazon SNS để gửi thông báo qua email khi hệ thống phát sinh lỗi hoặc vượt quá ngưỡng giám sát đã cấu hình.
- Nắm được quy trình kiểm tra, đánh giá hoạt động của hệ thống sau khi triển khai và dọn dẹp các tài nguyên AWS thử nghiệm nhằm hạn chế chi phí phát sinh ngoài dự kiến.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu tổng quan về Amazon EC2 Auto Scaling và lợi ích của việc tự động điều chỉnh số lượng EC2 Instance theo nhu cầu sử dụng của ứng dụng.<br>- Tìm hiểu các phương thức mở rộng tài nguyên trong Amazon EC2 Auto Scaling:<br>&nbsp;&nbsp;+ Manual Scaling: Điều chỉnh thủ công số lượng EC2 Instance trong Auto Scaling Group.<br>&nbsp;&nbsp;+ Scheduled Scaling: Tự động điều chỉnh số lượng Instance theo lịch trình được thiết lập trước.<br>&nbsp;&nbsp;+ Dynamic Scaling: Tự động điều chỉnh dung lượng dựa trên các chỉ số thực tế được thu thập từ Amazon CloudWatch.<br>&nbsp;&nbsp;+ Predictive Scaling: Phân tích dữ liệu tải trong quá khứ để dự đoán nhu cầu tài nguyên trong tương lai.<br>- Tìm hiểu vai trò của Launch Template trong việc lưu trữ cấu hình cần thiết để khởi chạy EC2 Instance, bao gồm AMI, Instance Type, Key Pair, Network Settings và Security Groups.<br>- Tìm hiểu Elastic Load Balancing và Target Group trong việc phân phối lưu lượng truy cập đến nhiều EC2 Instance, kiểm tra tình trạng hoạt động của các máy chủ và chuyển hướng yêu cầu đến các máy chủ còn hoạt động.<br>- **Thực hành:** Chuẩn bị hạ tầng mạng phục vụ triển khai ứng dụng với Auto Scaling Group.<br>&nbsp;&nbsp;+ Truy cập AWS Management Console và mở dịch vụ Amazon VPC.<br>&nbsp;&nbsp;+ Tạo VPC với tên `AutoScaling-Lab` và dải địa chỉ IPv4 CIDR `10.0.0.0/16`.<br>&nbsp;&nbsp;+ Cấu hình hai Availability Zones, hai Public Subnets và hai Private Subnets.<br>&nbsp;&nbsp;+ Không tạo NAT Gateway trong môi trường thực hành nhằm hạn chế chi phí.<br>&nbsp;&nbsp;+ Bật tùy chọn tự động gán Public IPv4 Address cho Public Subnet.<br>- Khởi chạy EC2 Instance làm máy chủ nền tảng để triển khai ứng dụng và tạo Amazon Machine Image (AMI) phục vụ cấu hình Launch Template.<br>- Kiểm tra lại VPC, Subnets và cấu hình mạng sau khi hoàn thành quá trình khởi tạo. | 23/11/2026 | 23/11/2026 | [Deploying FCAJ Management with Auto Scaling Group](https://000006.awsfcaj.com/) |
| 3 | - Tìm hiểu cách sử dụng Amazon RDS để triển khai cơ sở dữ liệu cho ứng dụng FCAJ Management.<br>- Tìm hiểu vai trò của DB Subnet Group trong việc xác định các Subnet được sử dụng cho RDS Database Instance trong VPC.<br>- **Thực hành:** Tạo DB Subnet Group thông qua dịch vụ Amazon RDS.<br>&nbsp;&nbsp;+ Truy cập Aurora and RDS trên AWS Management Console.<br>&nbsp;&nbsp;+ Tạo DB Subnet Group với tên `fcaj-subnet-group`.<br>&nbsp;&nbsp;+ Lựa chọn VPC `AutoScaling-Lab` đã tạo trước đó.<br>&nbsp;&nbsp;+ Cấu hình hai Availability Zones và lựa chọn hai Private Subnets để triển khai cơ sở dữ liệu.<br>- Thực hành khởi tạo RDS Database Instance và kiểm tra cấu hình kết nối với môi trường ứng dụng.<br>- Sử dụng MobaXterm để kết nối SSH đến EC2 Instance thông qua Public IPv4 Address, tài khoản `ec2-user`, cổng 22 và Private Key tương ứng.<br>- Thực hành thiết lập và chuẩn bị dữ liệu cho cơ sở dữ liệu của ứng dụng thông qua kết nối đến EC2 Instance.<br>- Triển khai Web Server trên EC2 Instance bằng cách:<br>&nbsp;&nbsp;+ Cài đặt Node Version Manager (nvm).<br>&nbsp;&nbsp;+ Thiết lập môi trường sử dụng nvm trong Terminal.<br>&nbsp;&nbsp;+ Cài đặt Node.js phiên bản 24.<br>&nbsp;&nbsp;+ Clone mã nguồn ứng dụng từ repository được cung cấp trong workshop.<br>&nbsp;&nbsp;+ Khởi tạo và chuẩn bị môi trường dự án Node.js bằng npm.<br>- Tìm hiểu yêu cầu dữ liệu lịch sử của Predictive Scaling, trong đó cần có hơn hai ngày dữ liệu để thực hiện dự đoán nhu cầu tải trong những ngày tiếp theo.<br>- Thực hành chuẩn bị dữ liệu metrics bằng script được cung cấp trong workshop nhằm mô phỏng môi trường có dữ liệu lịch sử phục vụ Predictive Scaling. | 24/11/2026 | 24/11/2026 | [Deploying FCAJ Management with Auto Scaling Group](https://000006.awsfcaj.com/) |
| 4 | - Tìm hiểu Amazon Machine Image (AMI) và vai trò của AMI trong việc lưu trữ trạng thái hệ điều hành, ứng dụng và các cấu hình của EC2 Instance.<br>- **Thực hành:** Tạo Launch Template từ AMI của EC2 Instance đã chuẩn bị và triển khai ứng dụng trước đó.<br>&nbsp;&nbsp;+ Truy cập EC2 Console và lựa chọn chức năng tạo Launch Template.<br>&nbsp;&nbsp;+ Cấu hình AMI, Instance Type, Key Pair, Network Settings và Security Groups.<br>&nbsp;&nbsp;+ Kiểm tra cấu hình Launch Template nhằm đảm bảo các EC2 Instance được khởi chạy có môi trường triển khai thống nhất.<br>- Tìm hiểu Elastic Load Balancing và cách sử dụng Application Load Balancer để phân phối lưu lượng truy cập ứng dụng đến nhiều EC2 Instance.<br>- **Thực hành:** Cấu hình Target Group và Application Load Balancer.<br>&nbsp;&nbsp;+ Tạo Target Group để quản lý các EC2 Instance nhận lưu lượng truy cập.<br>&nbsp;&nbsp;+ Cấu hình các thông số Health Check để kiểm tra tình trạng hoạt động của các Target.<br>&nbsp;&nbsp;+ Tạo Application Load Balancer và thiết lập các thông số mạng cần thiết.<br>&nbsp;&nbsp;+ Kiểm tra mối liên kết giữa Load Balancer và Target Group.<br>- Truy cập DNS Name của Application Load Balancer để kiểm tra khả năng truy cập ứng dụng thông qua Load Balancer.<br>- **Thực hành:** Tạo Auto Scaling Group dựa trên Launch Template đã cấu hình.<br>&nbsp;&nbsp;+ Thiết lập Auto Scaling Group và lựa chọn Launch Template tương ứng.<br>&nbsp;&nbsp;+ Cấu hình VPC, các Availability Zones và Subnets sử dụng cho Auto Scaling Group.<br>&nbsp;&nbsp;+ Thiết lập các thông số dung lượng của nhóm Instance, bao gồm Minimum Capacity, Desired Capacity và Maximum Capacity.<br>&nbsp;&nbsp;+ Kết nối Auto Scaling Group với Target Group của Application Load Balancer.<br>&nbsp;&nbsp;+ Kiểm tra trạng thái khởi chạy EC2 Instance và tình trạng đăng ký Instance vào Target Group.<br>- Kiểm tra hoạt động của ứng dụng thông qua Application Load Balancer sau khi hoàn thành cấu hình Auto Scaling Group. | 25/11/2026 | 25/11/2026 | [Deploying FCAJ Management with Auto Scaling Group](https://000006.awsfcaj.com/) |
| 5 | - Tìm hiểu và thực hành kiểm tra các phương thức mở rộng tài nguyên của Amazon EC2 Auto Scaling Group.<br>- **Thực hành Manual Scaling:**<br>&nbsp;&nbsp;+ Điều chỉnh thủ công thông số Desired Capacity của Auto Scaling Group để tăng hoặc giảm số lượng EC2 Instance.<br>&nbsp;&nbsp;+ Sử dụng công cụ kiểm thử tải để tạo lưu lượng truy cập đến ứng dụng thông qua DNS Name của Application Load Balancer.<br>&nbsp;&nbsp;+ Theo dõi các yêu cầu thành công và thất bại, tốc độ xử lý cũng như tỷ lệ lỗi trong quá trình kiểm thử.<br>&nbsp;&nbsp;+ Quan sát các chỉ số CPU Utilization, Network In, Network Out, Network Packets In và Network Packets Out của các EC2 Instance.<br>&nbsp;&nbsp;+ Điều chỉnh dung lượng Auto Scaling Group để quan sát quá trình khởi chạy hoặc chấm dứt Instance.<br>- **Thực hành Scheduled Scaling:**<br>&nbsp;&nbsp;+ Tạo Scheduled Action trong tab Automatic Scaling của Auto Scaling Group.<br>&nbsp;&nbsp;+ Cấu hình Desired Capacity, Minimum Capacity, Maximum Capacity, thời gian thực hiện và múi giờ.<br>&nbsp;&nbsp;+ Theo dõi tab Activity để kiểm tra quá trình thực thi Scheduled Action và khởi chạy Instance theo lịch.<br>&nbsp;&nbsp;+ Quan sát các chỉ số CPU Utilization nhằm đánh giá ảnh hưởng của quá trình mở rộng tài nguyên.<br>- **Thực hành Dynamic Scaling:**<br>&nbsp;&nbsp;+ Tạo Dynamic Scaling Policy theo phương thức Target Tracking Scaling.<br>&nbsp;&nbsp;+ Lựa chọn chỉ số Application Load Balancer Request Count Per Target để theo dõi số lượng yêu cầu trên mỗi Target.<br>&nbsp;&nbsp;+ Thiết lập Target Value là 500 requests và Instance Warmup là 60 giây theo cấu hình workshop.<br>&nbsp;&nbsp;+ Chạy kiểm thử tải và theo dõi các hoạt động Scale Out, Scale In trong tab Activity của Auto Scaling Group.<br>- **Thực hành Predictive Scaling:**<br>&nbsp;&nbsp;+ Tìm hiểu cách tạo Predictive Scaling Policy dựa trên dữ liệu tải và mức sử dụng tài nguyên trong quá khứ.<br>&nbsp;&nbsp;+ Kiểm tra các dữ liệu metrics đã chuẩn bị và đọc các chỉ số dự báo của Predictive Scaling.<br>&nbsp;&nbsp;+ Quan sát khả năng dự đoán nhu cầu tài nguyên và thời điểm cần khởi chạy hoặc chấm dứt EC2 Instance.<br>- So sánh đặc điểm, cách hoạt động và phạm vi áp dụng của Manual Scaling, Scheduled Scaling, Dynamic Scaling và Predictive Scaling.<br>- Kiểm tra các hoạt động mở rộng tài nguyên, trạng thái Instance và khả năng phân phối lưu lượng của Application Load Balancer.<br>- Thực hiện dọn dẹp các tài nguyên thuộc workshop Auto Scaling Group sau khi hoàn thành thực hành để tránh phát sinh chi phí không cần thiết. | 26/11/2026 | 26/11/2026 | [Deploying FCAJ Management with Auto Scaling Group](https://000006.awsfcaj.com/) |
| 6 | - Tìm hiểu tổng quan về Amazon CloudWatch và vai trò của dịch vụ trong việc giám sát, quan sát và theo dõi hoạt động của tài nguyên cũng như ứng dụng trên AWS.<br>- Tìm hiểu các thành phần chính của CloudWatch, bao gồm:<br>&nbsp;&nbsp;+ CloudWatch Metrics: Thu thập và hiển thị các chỉ số hiệu suất của tài nguyên AWS theo thời gian.<br>&nbsp;&nbsp;+ CloudWatch Agent: Thu thập các chỉ số bổ sung như Memory, Disk, Process và các tệp log từ máy chủ.<br>&nbsp;&nbsp;+ CloudWatch Logs: Tập trung lưu trữ và quản lý log từ hệ thống và ứng dụng.<br>&nbsp;&nbsp;+ CloudWatch Logs Insights: Truy vấn, phân tích và tìm kiếm dữ liệu log.<br>&nbsp;&nbsp;+ CloudWatch Alarms: Theo dõi các chỉ số và kích hoạt cảnh báo khi điều kiện được thiết lập thỏa mãn.<br>&nbsp;&nbsp;+ CloudWatch Dashboards: Tổng hợp các biểu đồ và cảnh báo trên cùng một giao diện theo dõi.<br>- **Thực hành:** Chuẩn bị môi trường Amazon CloudWatch bằng AWS CloudFormation.<br>&nbsp;&nbsp;+ Tải CloudFormation Template `fcj-cloudwatch-workshop.yaml` được cung cấp trong workshop.<br>&nbsp;&nbsp;+ Truy cập CloudFormation Console và tạo stack mới bằng cách tải lên template đã chuẩn bị.<br>&nbsp;&nbsp;+ Cấu hình tên stack `FCJ-CloudWatch-Workshop` và kiểm tra các tham số triển khai theo hướng dẫn.<br>&nbsp;&nbsp;+ Khởi tạo môi trường thực hành gồm ba EC2 Instance và CloudWatch Agent để thu thập metrics, logs.<br>- **Thực hành CloudWatch Metrics:**<br>&nbsp;&nbsp;+ Truy cập CloudWatch Console và quan sát các metrics của EC2 Instance.<br>&nbsp;&nbsp;+ Tìm hiểu các chỉ số được thu thập trong namespace `CWAgent`.<br>&nbsp;&nbsp;+ Sử dụng Search Expressions để tìm kiếm và hiển thị nhiều metrics phù hợp trên cùng biểu đồ.<br>&nbsp;&nbsp;+ Sử dụng Math Expressions để tính toán và sắp xếp dữ liệu metrics, chẳng hạn như lựa chọn Top 10 metrics theo tổng giá trị.<br>&nbsp;&nbsp;+ Tìm hiểu Dynamic Labels để tạo nhãn hiển thị dễ đọc hơn cho các chuỗi dữ liệu trên biểu đồ.<br>- **Thực hành CloudWatch Logs:**<br>&nbsp;&nbsp;+ Truy cập Log Management và tìm hiểu Log Groups, Log Streams.<br>&nbsp;&nbsp;+ Kiểm tra các log được thu thập trong log group `/fcj/cloudwatch-workshop/var/log/messages`.<br>&nbsp;&nbsp;+ Khởi chạy ứng dụng mẫu trên EC2 Instance để tạo dữ liệu log phục vụ thực hành.<br>&nbsp;&nbsp;+ Sử dụng CloudWatch Logs Insights để truy vấn, tìm kiếm và phân tích nội dung log.<br>&nbsp;&nbsp;+ Tạo Metric Filter để lọc các dòng log có chứa `python-app` và `ERROR`, sau đó chuyển số lượng sự kiện phù hợp thành CloudWatch Metric.<br>- **Thực hành CloudWatch Alarms và SNS:**<br>&nbsp;&nbsp;+ Tạo CloudWatch Alarm dựa trên metric `PythonAppErrorCount`.<br>&nbsp;&nbsp;+ Thiết lập điều kiện cảnh báo khi ứng dụng phát sinh nhiều hơn năm lỗi trong một phút.<br>&nbsp;&nbsp;+ Cấu hình Amazon SNS để gửi thông báo qua email khi CloudWatch Alarm chuyển sang trạng thái In alarm.<br>&nbsp;&nbsp;+ Kiểm tra hoạt động của Alarm và khả năng nhận thông báo sau khi điều kiện cảnh báo được đáp ứng.<br>- **Thực hành CloudWatch Dashboards:**<br>&nbsp;&nbsp;+ Tạo dashboard mới với tên `FCJ-CloudWatch-Workshop`.<br>&nbsp;&nbsp;+ Thêm CloudWatch Alarm và biểu đồ theo dõi vào dashboard.<br>&nbsp;&nbsp;+ Kiểm tra cách tổng hợp thông tin giám sát trên cùng một giao diện.<br>- Dọn dẹp môi trường thực hành bằng cách xóa Dashboard, Alarm, SNS Topic và CloudFormation Stack theo đúng trình tự hướng dẫn.<br>- Kiểm tra các tài nguyên đã tạo để hạn chế chi phí phát sinh sau khi kết thúc workshop. | 27/11/2026 | 27/11/2026 | [Amazon CloudWatch Workshop](https://000008.awsfcaj.com/) |

### Kết quả đạt được trong tuần 9:

- Nắm được tổng quan về Amazon EC2 Auto Scaling và vai trò của dịch vụ trong việc tự động điều chỉnh số lượng EC2 Instance theo nhu cầu sử dụng của ứng dụng.

- Hiểu được các lợi ích chính của Auto Scaling Group, bao gồm:
  - **High Availability:** Tăng khả năng sẵn sàng của ứng dụng bằng cách duy trì và thay thế các EC2 Instance gặp sự cố theo cấu hình.
  - **Flexible Scalability:** Tự động tăng hoặc giảm số lượng Instance phù hợp với nhu cầu sử dụng.
  - **Efficient Load Distribution:** Kết hợp với Elastic Load Balancing để phân phối lưu lượng truy cập đến nhiều máy chủ.
  - **Cost Optimization:** Điều chỉnh số lượng tài nguyên theo nhu cầu, hạn chế tình trạng sử dụng dư thừa.
  - **Automation:** Giảm thao tác quản lý và điều chỉnh hạ tầng thủ công.

- Nắm được các phương thức mở rộng tài nguyên của Amazon EC2 Auto Scaling:
  - **Manual Scaling:** Điều chỉnh số lượng EC2 Instance thông qua thông số Desired Capacity của Auto Scaling Group.
  - **Scheduled Scaling:** Tự động thay đổi dung lượng theo lịch trình được thiết lập trước, phù hợp với các ứng dụng có lưu lượng truy cập có thể dự đoán theo thời gian.
  - **Dynamic Scaling:** Tự động điều chỉnh số lượng Instance dựa trên các chỉ số thực tế, chẳng hạn như CPU Utilization, Network Traffic hoặc Application Load Balancer Request Count Per Target.
  - **Predictive Scaling:** Phân tích dữ liệu lịch sử để dự đoán nhu cầu tải trong tương lai, hỗ trợ chủ động điều chỉnh tài nguyên trước khi lưu lượng truy cập tăng.

- Hiểu được kiến trúc triển khai ứng dụng FCAJ Management kết hợp các dịch vụ AWS, bao gồm VPC, Public Subnets, Private Subnets, Availability Zones, Amazon EC2, Amazon RDS, Launch Template, Target Group, Application Load Balancer và Auto Scaling Group.

- Có kinh nghiệm thực hành tạo và cấu hình VPC phục vụ triển khai ứng dụng có khả năng mở rộng, bao gồm:
  - Tạo VPC `AutoScaling-Lab` với dải địa chỉ IPv4 CIDR `10.0.0.0/16`.
  - Cấu hình hai Availability Zones.
  - Tạo hai Public Subnets và hai Private Subnets.
  - Không sử dụng NAT Gateway trong môi trường thực hành theo cấu hình workshop.
  - Bật tính năng tự động gán Public IPv4 Address cho Public Subnets.

- Hiểu được vai trò của Amazon RDS và DB Subnet Group trong việc triển khai cơ sở dữ liệu, đặc biệt là cách lựa chọn các Private Subnets thuộc nhiều Availability Zones để tăng khả năng sẵn sàng và hạn chế việc truy cập trực tiếp từ Internet.

- Có kinh nghiệm kết nối đến EC2 Instance thông qua SSH bằng MobaXterm, sử dụng Public IPv4 Address, tài khoản `ec2-user`, cổng 22 và Private Key tương ứng.

- Nắm được quy trình chuẩn bị môi trường ứng dụng Node.js trên EC2 Instance, bao gồm:
  - Cài đặt và cấu hình Node Version Manager (nvm).
  - Cài đặt Node.js phiên bản 24 theo hướng dẫn workshop.
  - Clone mã nguồn ứng dụng từ repository được cung cấp.
  - Chuẩn bị môi trường dự án bằng npm.
  - Triển khai và chuẩn bị ứng dụng web phục vụ quá trình tạo AMI.

- Hiểu được vai trò của dữ liệu lịch sử trong Predictive Scaling và biết cách sử dụng script chuẩn bị dữ liệu metrics để mô phỏng môi trường có đủ dữ liệu phục vụ quá trình dự đoán tải.

- Hiểu được vai trò của Amazon Machine Image (AMI) và Launch Template:
  - AMI lưu trữ trạng thái hệ điều hành, ứng dụng và cấu hình của EC2 Instance.
  - Launch Template lưu trữ các thông số cần thiết để khởi chạy Instance, bao gồm AMI, Instance Type, Key Pair, Network Settings và Security Groups.
  - Việc sử dụng Launch Template giúp các Instance được tạo bởi Auto Scaling Group có cấu hình thống nhất.

- Có kiến thức và kinh nghiệm thực hành cấu hình Elastic Load Balancing, bao gồm:
  - Tạo Target Group để quản lý các EC2 Instance nhận lưu lượng truy cập.
  - Cấu hình Health Check để kiểm tra tình trạng hoạt động của các Target.
  - Tạo Application Load Balancer để phân phối lưu lượng truy cập đến các máy chủ.
  - Sử dụng DNS Name của Load Balancer để truy cập và kiểm tra ứng dụng.

- Có kinh nghiệm tạo Auto Scaling Group từ Launch Template, cấu hình các thông số Minimum Capacity, Desired Capacity và Maximum Capacity, lựa chọn Subnets phù hợp và kết nối với Target Group của Application Load Balancer.

- Có kinh nghiệm kiểm tra hoạt động của Auto Scaling Group thông qua các phương thức mở rộng tài nguyên:
  - Thực hành Manual Scaling bằng cách thay đổi Desired Capacity và quan sát quá trình khởi chạy hoặc chấm dứt EC2 Instance.
  - Thực hành Scheduled Scaling bằng cách tạo Scheduled Action, thiết lập dung lượng mong muốn, thời gian thực hiện và theo dõi hoạt động thông qua tab Activity.
  - Thực hành Dynamic Scaling bằng cách tạo Target Tracking Scaling Policy dựa trên Application Load Balancer Request Count Per Target.
  - Thực hành thiết lập Dynamic Scaling với Target Value là 500 requests và Instance Warmup là 60 giây theo cấu hình workshop.
  - Tìm hiểu Predictive Scaling và đọc các chỉ số dự báo dựa trên dữ liệu lịch sử đã chuẩn bị.

- Biết cách sử dụng công cụ kiểm thử tải để tạo lưu lượng truy cập đến ứng dụng thông qua Application Load Balancer, từ đó quan sát khả năng phân phối yêu cầu và phản ứng mở rộng tài nguyên của Auto Scaling Group.

- Nắm được các chỉ số quan trọng để theo dõi hiệu suất EC2 Instance trong quá trình kiểm thử tải, bao gồm:
  - CPU Utilization.
  - Network In.
  - Network Out.
  - Network Packets In.
  - Network Packets Out.

- Hiểu được vai trò của Amazon CloudWatch trong việc giám sát và quan sát hoạt động của tài nguyên AWS cũng như ứng dụng triển khai trên nền tảng đám mây.

- Nắm được các thành phần chính của CloudWatch:
  - **CloudWatch Metrics:** Theo dõi các chỉ số hiệu suất của tài nguyên AWS theo thời gian.
  - **CloudWatch Agent:** Thu thập thêm các chỉ số như bộ nhớ, dung lượng đĩa, tiến trình và dữ liệu log từ máy chủ.
  - **CloudWatch Logs:** Tập trung lưu trữ, quản lý và theo dõi dữ liệu log.
  - **CloudWatch Logs Insights:** Truy vấn và phân tích dữ liệu log để tìm kiếm thông tin cần thiết.
  - **CloudWatch Alarms:** Theo dõi metrics và kích hoạt cảnh báo khi các điều kiện được cấu hình thỏa mãn.
  - **CloudWatch Dashboards:** Tổng hợp biểu đồ và cảnh báo trên một giao diện giám sát tập trung.

- Có kinh nghiệm triển khai môi trường Amazon CloudWatch bằng AWS CloudFormation thông qua template được cung cấp, tạo CloudFormation Stack và khởi tạo các EC2 Instance phục vụ quá trình thực hành.

- Có kinh nghiệm sử dụng CloudWatch Metrics để theo dõi chỉ số của EC2 Instance, tìm hiểu namespace `CWAgent` và quan sát dữ liệu được CloudWatch Agent thu thập.

- Nắm được cách sử dụng các tính năng phân tích metrics:
  - **Search Expressions:** Tìm kiếm và tổng hợp nhiều metrics đáp ứng điều kiện truy vấn trên cùng biểu đồ.
  - **Math Expressions:** Thực hiện các phép tính trên metrics và sắp xếp dữ liệu theo tiêu chí nhất định.
  - **Dynamic Labels:** Tạo nhãn động giúp biểu đồ và các chuỗi dữ liệu dễ đọc, dễ theo dõi hơn.

- Có kinh nghiệm sử dụng CloudWatch Logs để kiểm tra Log Groups, Log Streams và theo dõi dữ liệu log được thu thập từ các EC2 Instance.

- Nắm được cách sử dụng CloudWatch Logs Insights để truy vấn và phân tích dữ liệu log phát sinh từ ứng dụng mẫu, hỗ trợ xác định các thông tin cần thiết trong quá trình theo dõi và xử lý sự cố.

- Có kinh nghiệm tạo Metric Filter để lọc các sự kiện log phù hợp với mẫu `python-app` và `ERROR`, chuyển số lượng sự kiện được lọc thành CloudWatch Metric phục vụ giám sát.

- Hiểu được cách thiết lập CloudWatch Alarms để theo dõi số lượng lỗi phát sinh trong ứng dụng, cụ thể:
  - Sử dụng metric `PythonAppErrorCount`.
  - Thiết lập điều kiện cảnh báo khi số lượng lỗi vượt quá năm lỗi trong một phút.
  - Kết hợp Amazon SNS để gửi email thông báo khi Alarm chuyển sang trạng thái In alarm.

- Có kinh nghiệm tạo CloudWatch Dashboard với tên `FCJ-CloudWatch-Workshop`, thêm biểu đồ và Alarm để tổng hợp thông tin giám sát trên cùng một giao diện.

- Hiểu được mối liên hệ giữa CloudWatch Logs, Metric Filters, CloudWatch Metrics, CloudWatch Alarms và Amazon SNS trong quy trình theo dõi, phát hiện và thông báo khi ứng dụng phát sinh lỗi.

- Nhận thức được tầm quan trọng của việc quản lý tài nguyên và kiểm soát chi phí trong quá trình thực hành AWS, bao gồm:
  - Dọn dẹp Auto Scaling Group và các tài nguyên liên quan sau khi hoàn thành workshop.
  - Xóa CloudWatch Dashboard, Alarm và SNS Topic được tạo thủ công.
  - Xóa CloudFormation Stack và kiểm tra các tài nguyên còn tồn tại sau khi kết thúc thực hành.
  - Theo dõi các EC2 Instance và những dịch vụ AWS đang hoạt động để hạn chế chi phí phát sinh ngoài dự kiến.