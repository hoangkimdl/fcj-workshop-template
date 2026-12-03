---
title: "Worklog Tuần 10"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

- Tìm hiểu kiến trúc Hybrid DNS và vai trò của Amazon Route 53 Resolver trong việc tích hợp hệ thống DNS on-premises với dịch vụ DNS trên AWS.
- Nắm được chức năng của ba thành phần chính trong Route 53 Resolver, bao gồm Outbound Endpoints, Inbound Endpoints và Resolver Rules, cũng như cách chúng hỗ trợ chuyển tiếp và phân giải truy vấn DNS giữa hai môi trường.
- Có kiến thức và kinh nghiệm thực hành xây dựng hạ tầng mạng trên AWS bằng AWS CloudFormation, triển khai AWS Managed Microsoft Active Directory và cấu hình Remote Desktop Gateway để mô phỏng hệ thống DNS on-premises.
- Có kinh nghiệm thực hành tạo và cấu hình Route 53 Outbound Endpoint, Inbound Endpoint và Resolver Rules nhằm thiết lập kết nối DNS hai chiều giữa môi trường AWS và hệ thống Active Directory.
- Tìm hiểu AWS Command Line Interface (AWS CLI), vai trò và khả năng tương tác với các dịch vụ AWS thông qua dòng lệnh thay vì chỉ sử dụng AWS Management Console.
- Nắm được quy trình cài đặt, cấu hình AWS CLI, quản lý thông tin xác thực, thiết lập Default Profile và Named Profiles để truy cập các tài khoản hoặc môi trường AWS khác nhau.
- Có kinh nghiệm sử dụng AWS CLI để kiểm tra và quản lý tài nguyên AWS, thực hiện các thao tác với Amazon S3, Amazon SNS, IAM, Amazon VPC và Amazon EC2.
- Nắm được quy trình tạo và cấu hình hạ tầng mạng bằng AWS CLI, bao gồm VPC, Subnet, Internet Gateway và Route Table, đồng thời triển khai EC2 Instance thông qua các câu lệnh tương ứng.
- Rèn luyện khả năng kiểm tra kết quả thực thi lệnh, xử lý một số lỗi thường gặp và dọn dẹp tài nguyên được tạo trong quá trình thực hành nhằm hạn chế chi phí phát sinh ngoài dự kiến.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu tổng quan về kiến trúc Hybrid DNS và nhu cầu tích hợp hệ thống DNS hiện có tại doanh nghiệp (on-premises) với dịch vụ DNS của Amazon Route 53 trên AWS.<br>- Tìm hiểu Amazon Route 53 và các chức năng liên quan đến đăng ký tên miền DNS công khai, tạo Private Hosted Zones, phân giải tên miền và xây dựng hệ thống DNS hybrid.<br>- Tìm hiểu ba thành phần chính của Route 53 Resolver:<br>&nbsp;&nbsp;+ Outbound Endpoints: Cho phép Route 53 Resolver chuyển tiếp truy vấn DNS từ AWS đến hệ thống DNS bên ngoài, chẳng hạn như DNS server on-premises.<br>&nbsp;&nbsp;+ Inbound Endpoints: Tiếp nhận các truy vấn DNS từ hệ thống on-premises để phân giải các tên miền được lưu trữ hoặc quản lý trên AWS.<br>&nbsp;&nbsp;+ Route 53 Resolver Rules: Xác định cách xử lý và chuyển tiếp các truy vấn DNS thuộc những tên miền cụ thể đến DNS server được chỉ định.<br>- Tìm hiểu AWS Quick Start và vai trò của các mẫu kiến trúc được xây dựng sẵn trong quá trình triển khai hạ tầng trên AWS.<br>- Tìm hiểu AWS CloudFormation và khả năng triển khai hạ tầng theo mô hình Infrastructure as Code (IaC) thông qua các template YAML hoặc JSON.<br>- **Thực hành:** Chuẩn bị môi trường triển khai Hybrid DNS.<br>&nbsp;&nbsp;+ Truy cập AWS Management Console và kiểm tra AWS Region đang sử dụng, lựa chọn khu vực Singapore `ap-southeast-1` theo hướng dẫn workshop.<br>&nbsp;&nbsp;+ Tạo EC2 Key Pair với loại khóa RSA và định dạng Private Key `.pem` để phục vụ xác thực khi kết nối đến các EC2 Instance Windows.<br>&nbsp;&nbsp;+ Tải CloudFormation Template từ GitHub repository được cung cấp trong workshop hoặc clone repository về máy tính.<br>&nbsp;&nbsp;+ Truy cập AWS CloudFormation và tạo Stack bằng cách tải lên template đã chuẩn bị.<br>&nbsp;&nbsp;+ Kiểm tra cấu hình triển khai và theo dõi trạng thái tạo Stack.<br>&nbsp;&nbsp;+ Kiểm tra kiến trúc mạng được tạo tự động, bao gồm VPC, các Subnets, Security Groups và những tài nguyên liên quan.<br>- Tìm hiểu cách cấu hình Security Group cho các tài nguyên trong kiến trúc Hybrid DNS nhằm kiểm soát lưu lượng mạng và cho phép các kết nối cần thiết theo hướng dẫn workshop.<br>- Kiểm tra trạng thái các tài nguyên mạng sau khi CloudFormation Stack được tạo thành công. | 30/11/2026 | 30/11/2026 | [Set up Hybrid DNS with Route 53 Resolver](https://000010.awsfcaj.com/) |
| 3 | - Tìm hiểu Remote Desktop Gateway (RDGW) và vai trò của dịch vụ trong việc cung cấp phương thức truy cập từ xa đến các máy chủ Windows trong môi trường AWS.<br>- **Thực hành:** Kết nối đến RDGW Server thông qua Remote Desktop Protocol (RDP).<br>&nbsp;&nbsp;+ Truy cập Amazon EC2 Console và xác định RDGW Instance được triển khai bởi CloudFormation.<br>&nbsp;&nbsp;+ Lựa chọn Instance và truy cập chức năng Connect.<br>&nbsp;&nbsp;+ Chọn RDP Client và tải Remote Desktop File.<br>&nbsp;&nbsp;+ Sử dụng chức năng Get Password, lựa chọn Private Key `.pem` đã tạo trước đó và giải mã mật khẩu Windows.<br>&nbsp;&nbsp;+ Sử dụng Remote Desktop để kết nối đến RDGW Server và kiểm tra khả năng truy cập.<br>- Tìm hiểu AWS Directory Service và vai trò của AWS Managed Microsoft Active Directory trong việc triển khai và quản lý môi trường Active Directory trên AWS.<br>- Tìm hiểu cách mô phỏng hệ thống DNS on-premises bằng cách triển khai AWS Managed Microsoft AD trong các Private Subnets thuộc VPC đã được tạo trước đó.<br>- **Thực hành:** Triển khai AWS Managed Microsoft Active Directory.<br>&nbsp;&nbsp;+ Truy cập AWS Directory Service và lựa chọn Set up directory.<br>&nbsp;&nbsp;+ Chọn loại dịch vụ AWS Managed Microsoft AD và tạo một Managed AD Domain mới.<br>&nbsp;&nbsp;+ Lựa chọn Standard Edition.<br>&nbsp;&nbsp;+ Thiết lập Directory DNS Name là `onprem.example.com` và Directory NetBIOS Name là `onprem` theo hướng dẫn workshop.<br>&nbsp;&nbsp;+ Cấu hình mô tả Directory và thiết lập mật khẩu quản trị đáp ứng yêu cầu bảo mật.<br>&nbsp;&nbsp;+ Lựa chọn VPC được tạo bởi CloudFormation và hai Private Subnets thuộc hai Availability Zones.<br>&nbsp;&nbsp;+ Kiểm tra các thông số và tạo Directory.<br>- Theo dõi quá trình triển khai AWS Managed Microsoft AD cho đến khi trạng thái Directory chuyển sang Active.<br>- Kiểm tra thông tin Directory ID và các địa chỉ DNS được cung cấp để phục vụ cấu hình Route 53 Resolver ở các bước tiếp theo.<br>- Nắm được mối liên hệ giữa RDGW, AWS Managed Microsoft AD và hệ thống DNS on-premises được mô phỏng trong môi trường thực hành. | 01/12/2026 | 01/12/2026 | [Set up Hybrid DNS with Route 53 Resolver](https://000010.awsfcaj.com/) |
| 4 | - Tìm hiểu cách thiết lập hệ thống DNS hybrid bằng Amazon Route 53 Resolver nhằm cho phép truy vấn DNS được chuyển tiếp giữa AWS và hệ thống Active Directory đã triển khai.<br>- **Thực hành:** Tạo Route 53 Outbound Endpoint.<br>&nbsp;&nbsp;+ Truy cập Amazon Route 53 Console và mở mục Outbound Endpoints.<br>&nbsp;&nbsp;+ Tạo Outbound Endpoint với tên `R53-OutboundEndpoint`.<br>&nbsp;&nbsp;+ Lựa chọn VPC được tạo bởi CloudFormation và Security Group liên quan đến AWS Managed Microsoft AD.<br>&nbsp;&nbsp;+ Lựa chọn Endpoint Type là IPv4 và Protocol là Do53 theo hướng dẫn workshop.<br>&nbsp;&nbsp;+ Cấu hình hai địa chỉ IP thuộc hai Availability Zones, sử dụng các Private Subnets tương ứng.<br>&nbsp;&nbsp;+ Hoàn tất quá trình tạo Endpoint và kiểm tra trạng thái hoạt động.<br>- Tìm hiểu Route 53 Resolver Rules và hai loại Rule chính:<br>&nbsp;&nbsp;+ Forward Rule: Chuyển tiếp truy vấn DNS đến DNS Resolver bên ngoài, chẳng hạn như DNS server on-premises.<br>&nbsp;&nbsp;+ System Rule: Cho phép Route 53 tự xử lý truy vấn dựa trên các vùng DNS nội bộ, VPC DNS và Public DNS.<br>- **Thực hành:** Tạo Route 53 Resolver Rule.<br>&nbsp;&nbsp;+ Truy cập mục Rules trong Route 53 Console và lựa chọn Create Rule.<br>&nbsp;&nbsp;+ Đặt tên Rule là `ForwardToOnPremAD`.<br>&nbsp;&nbsp;+ Lựa chọn Rule Type là Forward.<br>&nbsp;&nbsp;+ Thiết lập Domain Name là `onprem.example.com`.<br>&nbsp;&nbsp;+ Lựa chọn VPC sử dụng Rule và cấu hình các Target IP Address tương ứng với DNS server của AWS Managed Microsoft AD.<br>&nbsp;&nbsp;+ Kiểm tra cấu hình và tạo Resolver Rule.<br>- **Thực hành:** Tạo Route 53 Inbound Endpoint.<br>&nbsp;&nbsp;+ Truy cập mục Inbound Endpoints và lựa chọn Create Inbound Endpoint.<br>&nbsp;&nbsp;+ Đặt tên Endpoint là `R53-InboundEndpoint`.<br>&nbsp;&nbsp;+ Lựa chọn VPC và Security Group phù hợp với môi trường đã triển khai.<br>&nbsp;&nbsp;+ Lựa chọn Endpoint Type là IPv4 và cấu hình các địa chỉ IP trên hai Availability Zones thông qua Private Subnets.<br>&nbsp;&nbsp;+ Hoàn tất quá trình tạo và kiểm tra trạng thái Inbound Endpoint.<br>- Kiểm tra hoạt động của hệ thống DNS hybrid từ RDGW Server bằng Command Prompt và PowerShell.<br>&nbsp;&nbsp;+ Sử dụng lệnh `nslookup onprem.example.com` để kiểm tra khả năng phân giải tên miền.<br>&nbsp;&nbsp;+ Sử dụng lệnh `Resolve-DnsName onprem.example.com` để kiểm tra kết quả truy vấn DNS bằng PowerShell.<br>- Đánh giá khả năng chuyển tiếp truy vấn DNS giữa Route 53 Resolver và AWS Managed Microsoft AD.<br>- Thực hiện dọn dẹp tài nguyên Hybrid DNS sau khi kiểm tra hoàn tất, bao gồm xóa Inbound Endpoint, ngắt liên kết và xóa Resolver Rule, xóa Outbound Endpoint, xóa AWS Managed Microsoft AD và xóa CloudFormation Stack theo hướng dẫn workshop.<br>- Kiểm tra các tài nguyên còn tồn tại sau khi hoàn thành quá trình dọn dẹp để tránh chi phí phát sinh ngoài dự kiến. | 02/12/2026 | 02/12/2026 | [Set up Hybrid DNS with Route 53 Resolver](https://000010.awsfcaj.com/) |
| 5 | - Tìm hiểu tổng quan về AWS Command Line Interface (AWS CLI) và vai trò của công cụ trong việc tương tác, quản lý các dịch vụ AWS thông qua dòng lệnh.<br>- Tìm hiểu sự khác biệt giữa AWS Management Console và AWS CLI, trong đó AWS CLI cung cấp khả năng thực hiện nhiều thao tác quản lý tương đương thông qua các lệnh gọi AWS API.<br>- Tìm hiểu các môi trường hỗ trợ AWS CLI, bao gồm Linux, macOS, Windows và khả năng thực thi lệnh từ các EC2 Instance thông qua SSH hoặc các công cụ quản lý từ xa.<br>- Tìm hiểu AWS CLI Profiles và cách sử dụng Default Profile hoặc Named Profiles để quản lý thông tin cấu hình và thông tin xác thực cho nhiều môi trường AWS.<br>- **Thực hành:** Chuẩn bị tài khoản và môi trường sử dụng AWS CLI.<br>&nbsp;&nbsp;+ Truy cập IAM và tìm hiểu cách tạo IAM User Group để quản lý quyền truy cập.<br>&nbsp;&nbsp;+ Tạo IAM User theo hướng dẫn workshop và thêm User vào nhóm quyền tương ứng.<br>&nbsp;&nbsp;+ Tìm hiểu cách tạo Access Key cho phép sử dụng AWS CLI hoặc SDK.<br>&nbsp;&nbsp;+ Tạo thêm các IAM User phục vụ thực hành Named Profiles.<br>&nbsp;&nbsp;+ Khởi chạy EC2 Instance với tên `aws-cli-instance` và chuẩn bị kết nối SSH để thực hiện các thao tác quản lý bằng AWS CLI.<br>- Tìm hiểu và thực hành cài đặt AWS CLI phiên bản 2 trên môi trường Linux thông qua MobaXterm.<br>- Kiểm tra phiên bản AWS CLI sau khi cài đặt bằng lệnh `aws --version`.<br>- Cấu hình AWS CLI bằng lệnh `aws configure`, bao gồm Access Key ID, Secret Access Key, AWS Region và Output Format.<br>- Tìm hiểu cách thiết lập Default Profile và sử dụng tham số `--profile` để lựa chọn Named Profile khi thực hiện lệnh.<br>- **Thực hành quản lý tài nguyên bằng AWS CLI:**<br>&nbsp;&nbsp;+ Kiểm tra EC2 Instance bằng lệnh `aws ec2 describe-instances --profile devops`.<br>&nbsp;&nbsp;+ Kiểm tra danh sách S3 Bucket bằng lệnh `aws s3 ls --profile devops`.<br>&nbsp;&nbsp;+ Tìm hiểu AWS CLI Auto Prompt nhằm hỗ trợ nhập và khám phá các tham số lệnh.<br>- **Thực hành với Amazon S3:**<br>&nbsp;&nbsp;+ Tạo S3 Bucket bằng lệnh AWS CLI và đảm bảo tên Bucket có tính duy nhất trên toàn cầu.<br>&nbsp;&nbsp;+ Liệt kê các Bucket đang tồn tại bằng lệnh `aws s3 ls`.<br>&nbsp;&nbsp;+ Tạo tệp văn bản và tải tệp lên S3 Bucket bằng lệnh `aws s3 cp`.<br>&nbsp;&nbsp;+ Kiểm tra danh sách Object trong Bucket bằng lệnh `aws s3 ls s3://bucket-name`.<br>- **Thực hành với Amazon SNS:**<br>&nbsp;&nbsp;+ Tạo SNS Topic có tên `aws-cli` bằng AWS CLI.<br>&nbsp;&nbsp;+ Sao chép Topic ARN để sử dụng trong các thao tác tiếp theo.<br>&nbsp;&nbsp;+ Tạo Email Subscription bằng lệnh `aws sns subscribe`.<br>&nbsp;&nbsp;+ Xác nhận Subscription thông qua email đăng ký.<br>&nbsp;&nbsp;+ Gửi thông điệp kiểm thử bằng lệnh `aws sns publish` và kiểm tra email nhận được.<br>- Tìm hiểu cách sử dụng AWS CLI để tạo IAM Group, IAM User, thêm User vào Group, kiểm tra thông tin Group và User, tạo Access Key và xóa Access Key khi không còn sử dụng. | 03/12/2026 | 03/12/2026 | [Getting Started with the AWS CLI](https://000011.awsfcaj.com/) |
| 6 | - Tìm hiểu cách sử dụng AWS CLI để triển khai và quản lý hạ tầng mạng trong Amazon VPC.<br>- **Thực hành tạo VPC bằng AWS CLI:**<br>&nbsp;&nbsp;+ Sử dụng lệnh `aws ec2 create-vpc` để tạo VPC với dải địa chỉ IPv4 CIDR `10.0.0.0/16`.<br>&nbsp;&nbsp;+ Lưu VPC ID được trả về để sử dụng trong các thao tác tiếp theo.<br>&nbsp;&nbsp;+ Sử dụng lệnh `aws ec2 describe-vpcs` để kiểm tra các VPC đang tồn tại.<br>- **Thực hành tạo Subnet:**<br>&nbsp;&nbsp;+ Sử dụng lệnh `aws ec2 create-subnet` để tạo Subnet thuộc VPC đã khởi tạo.<br>&nbsp;&nbsp;+ Tạo Subnet thứ nhất với CIDR `10.0.1.0/24` và Subnet thứ hai với CIDR `10.0.2.0/24` theo hướng dẫn workshop.<br>&nbsp;&nbsp;+ Kiểm tra Subnet ID và đảm bảo các dải CIDR không bị trùng lặp.<br>- **Thực hành tạo Internet Gateway:**<br>&nbsp;&nbsp;+ Sử dụng lệnh `aws ec2 create-internet-gateway` để tạo Internet Gateway.<br>&nbsp;&nbsp;+ Kiểm tra Internet Gateway ID sau khi khởi tạo.<br>&nbsp;&nbsp;+ Tìm hiểu cách kết nối Internet Gateway với VPC để cho phép tài nguyên trong VPC giao tiếp với Internet theo cấu hình mạng phù hợp.<br>- **Thực hành tạo và cấu hình Route Table:**<br>&nbsp;&nbsp;+ Sử dụng lệnh `aws ec2 create-route-table` để tạo Route Table cho VPC.<br>&nbsp;&nbsp;+ Tạo Default Route với Destination CIDR `0.0.0.0/0` và Gateway ID tương ứng của Internet Gateway.<br>&nbsp;&nbsp;+ Sử dụng lệnh `aws ec2 describe-route-tables` để kiểm tra cấu hình định tuyến.<br>&nbsp;&nbsp;+ Sử dụng lệnh `aws ec2 associate-route-table` để liên kết Route Table với Subnet tương ứng.<br>- **Thực hành triển khai EC2 bằng AWS CLI:**<br>&nbsp;&nbsp;+ Tạo EC2 Key Pair có tên `MyKeyPair` và lưu Private Key vào tệp `MyKeyPair.pem`.<br>&nbsp;&nbsp;+ Thiết lập quyền truy cập phù hợp cho Private Key bằng lệnh `chmod 400 MyKeyPair.pem`.<br>&nbsp;&nbsp;+ Tạo Security Group có tên `SSHAccess` trong VPC đã tạo.<br>&nbsp;&nbsp;+ Cấu hình Inbound Rule cho phép kết nối SSH thông qua TCP Port 22 theo yêu cầu thực hành, đồng thời lưu ý giới hạn Source IP trong môi trường sử dụng thực tế.<br>&nbsp;&nbsp;+ Tìm hiểu cách xác định AMI ID của Amazon Linux 2023 từ EC2 AMI Catalog.<br>&nbsp;&nbsp;+ Sử dụng lệnh `aws ec2 run-instances` để khởi chạy EC2 Instance với Amazon Linux 2023, Instance Type `t2.micro`, Key Pair, Security Group và Subnet tương ứng.<br>&nbsp;&nbsp;+ Kiểm tra trạng thái Instance và thông tin tài nguyên được tạo trên AWS Management Console hoặc thông qua AWS CLI.<br>- Tìm hiểu các lỗi thường gặp trong quá trình sử dụng AWS CLI, bao gồm lỗi thông tin xác thực, cấu hình Profile, AWS Region, quyền IAM, tham số lệnh và thông tin định danh tài nguyên.<br>- Tìm hiểu quy trình dọn dẹp tài nguyên bằng AWS CLI sau khi hoàn thành bài thực hành.<br>&nbsp;&nbsp;+ Xóa Security Group sau khi bảo đảm không còn kết nối phụ thuộc.<br>&nbsp;&nbsp;+ Xóa các Subnets và Route Tables đã tạo.<br>&nbsp;&nbsp;+ Detach và xóa Internet Gateway khỏi VPC.<br>&nbsp;&nbsp;+ Xóa VPC sau khi các tài nguyên phụ thuộc đã được xử lý.<br>&nbsp;&nbsp;+ Terminate EC2 Instance `aws-cli-instance` sau khi hoàn thành thực hành.<br>&nbsp;&nbsp;+ Xóa các IAM Access Key thử nghiệm không còn sử dụng và kiểm tra các tài nguyên S3, SNS được tạo trong workshop.<br>- Kiểm tra lại trạng thái tài nguyên sau khi dọn dẹp nhằm đảm bảo không còn các tài nguyên thử nghiệm gây phát sinh chi phí không cần thiết. | 04/12/2026 | 04/12/2026 | [Getting Started with the AWS CLI](https://000011.awsfcaj.com/) |

### Kết quả đạt được trong tuần 10:

- Nắm được tổng quan về kiến trúc Hybrid DNS và nhu cầu tích hợp hệ thống DNS on-premises với dịch vụ DNS của Amazon Route 53 trên AWS.

- Hiểu được vai trò của Amazon Route 53 Resolver trong quá trình phân giải và chuyển tiếp truy vấn DNS giữa các môi trường, bao gồm:
  - **Outbound Endpoint:** Cho phép Route 53 Resolver chuyển tiếp các truy vấn DNS từ AWS đến hệ thống DNS bên ngoài, chẳng hạn như DNS server on-premises.
  - **Inbound Endpoint:** Tiếp nhận các truy vấn DNS từ hệ thống on-premises để phân giải tên miền được lưu trữ hoặc quản lý trên AWS.
  - **Route 53 Resolver Rules:** Xác định cách xử lý truy vấn DNS và chuyển tiếp truy vấn của các tên miền cụ thể đến DNS server tương ứng.

- Phân biệt được chức năng của Outbound Endpoint và Inbound Endpoint trong kiến trúc Hybrid DNS:
  - Outbound Endpoint xử lý các truy vấn được chuyển từ AWS đến hệ thống DNS bên ngoài.
  - Inbound Endpoint xử lý các truy vấn được gửi từ hệ thống DNS bên ngoài đến Route 53 Resolver trên AWS.
  - Resolver Rules xác định những truy vấn DNS cần được chuyển tiếp đến hệ thống DNS được chỉ định.

- Hiểu được vai trò của AWS Quick Start và AWS CloudFormation trong việc triển khai hạ tầng mạng theo mô hình Infrastructure as Code (IaC), trong đó CloudFormation sử dụng template YAML hoặc JSON để tự động tạo các tài nguyên AWS theo kiến trúc đã định nghĩa.

- Có kinh nghiệm thực hành chuẩn bị hạ tầng Hybrid DNS bằng AWS CloudFormation, bao gồm:
  - Tạo EC2 Key Pair với loại RSA và định dạng `.pem`.
  - Tải CloudFormation Template từ GitHub repository được cung cấp.
  - Tạo CloudFormation Stack để triển khai kiến trúc mạng.
  - Kiểm tra trạng thái Stack và các tài nguyên được tạo tự động.
  - Tìm hiểu vai trò của Security Groups trong việc kiểm soát lưu lượng mạng giữa các thành phần của hệ thống.

- Nắm được quy trình kết nối Remote Desktop Gateway (RDGW) thông qua Remote Desktop Protocol (RDP), bao gồm:
  - Xác định RDGW EC2 Instance được triển khai trong môi trường AWS.
  - Tải Remote Desktop File.
  - Sử dụng Private Key đã tạo để giải mã mật khẩu Windows.
  - Kết nối đến RDGW Server và kiểm tra khả năng truy cập từ xa.

- Hiểu được vai trò của AWS Directory Service và AWS Managed Microsoft Active Directory trong việc triển khai hệ thống quản lý danh tính và mô phỏng môi trường Active Directory on-premises trên AWS.

- Có kinh nghiệm thực hành triển khai AWS Managed Microsoft AD, bao gồm:
  - Lựa chọn Standard Edition.
  - Thiết lập Directory DNS Name là `onprem.example.com`.
  - Thiết lập Directory NetBIOS Name là `onprem`.
  - Cấu hình mật khẩu quản trị và các thông tin Directory cần thiết.
  - Lựa chọn VPC và hai Private Subnets thuộc hai Availability Zones.
  - Theo dõi quá trình khởi tạo Directory cho đến khi trạng thái chuyển sang Active.
  - Kiểm tra Directory ID và các địa chỉ DNS được cung cấp sau khi triển khai.

- Nắm được cách tạo và cấu hình Amazon Route 53 Outbound Endpoint, bao gồm:
  - Tạo Endpoint với tên `R53-OutboundEndpoint`.
  - Lựa chọn VPC và Security Group phù hợp.
  - Sử dụng IPv4 và giao thức Do53.
  - Cấu hình các địa chỉ IP thuộc hai Availability Zones thông qua Private Subnets.
  - Kiểm tra trạng thái Endpoint sau khi tạo.

- Hiểu được chức năng của Route 53 Resolver Rules và phân biệt được hai loại Rule:
  - **Forward Rule:** Chuyển tiếp truy vấn DNS đến DNS Resolver bên ngoài theo tên miền được chỉ định.
  - **System Rule:** Cho phép Route 53 xử lý truy vấn dựa trên các vùng DNS nội bộ, VPC DNS và Public DNS.

- Có kinh nghiệm tạo Route 53 Resolver Rule với tên `ForwardToOnPremAD`, sử dụng loại Forward và tên miền `onprem.example.com` để chuyển tiếp truy vấn DNS đến hệ thống AWS Managed Microsoft AD.

- Nắm được cách tạo Route 53 Inbound Endpoint với tên `R53-InboundEndpoint`, cấu hình VPC, Security Group, IPv4 và các địa chỉ IP trong những Availability Zones tương ứng.

- Hiểu được mối quan hệ giữa Outbound Endpoint, Inbound Endpoint và Resolver Rules trong kiến trúc Hybrid DNS, qua đó nắm được cách thiết lập luồng truy vấn DNS hai chiều giữa AWS và môi trường on-premises.

- Có kinh nghiệm kiểm tra hoạt động của hệ thống DNS hybrid thông qua các công cụ dòng lệnh:
  - Sử dụng `nslookup onprem.example.com` trên Command Prompt để kiểm tra khả năng phân giải DNS.
  - Sử dụng `Resolve-DnsName onprem.example.com` trên PowerShell để kiểm tra kết quả truy vấn DNS.
  - Đánh giá khả năng truy vấn và phân giải tên miền trong môi trường được triển khai.

- Nắm được quy trình dọn dẹp các tài nguyên Hybrid DNS, bao gồm:
  - Xóa Inbound Endpoint.
  - Ngắt liên kết VPC khỏi Resolver Rule trước khi xóa Rule.
  - Xóa Outbound Endpoint.
  - Xóa AWS Managed Microsoft Active Directory.
  - Xóa CloudFormation Stack và kiểm tra các tài nguyên được tạo bởi Stack.

- Gained an overall understanding of AWS Command Line Interface (AWS CLI), including its role in interacting with AWS services through commands and its ability to perform many management operations available through the AWS Management Console.

- Nắm được các môi trường hỗ trợ AWS CLI, bao gồm Linux, Windows, macOS và khả năng thực thi lệnh thông qua các công cụ kết nối từ xa như SSH hoặc MobaXterm.

- Hiểu được sự khác biệt giữa AWS CLI v1 và AWS CLI v2, đồng thời nắm được quy trình cài đặt AWS CLI v2 trên môi trường Linux phục vụ thực hành.

- Có kinh nghiệm thực hành cài đặt và cấu hình AWS CLI, bao gồm:
  - Cài đặt AWS CLI v2 trên Linux thông qua MobaXterm.
  - Kiểm tra phiên bản cài đặt bằng lệnh `aws --version`.
  - Thiết lập cấu hình mặc định thông qua lệnh `aws configure`.
  - Cấu hình Access Key ID, Secret Access Key, AWS Region và Output Format.
  - Sử dụng Default Profile và Named Profiles khi thực hiện các thao tác quản lý AWS.

- Hiểu được vai trò của AWS CLI Profiles trong việc quản lý thông tin cấu hình và thông tin xác thực của nhiều môi trường AWS khác nhau, đồng thời biết cách lựa chọn Profile thông qua tham số `--profile`.

- Có kinh nghiệm kiểm tra tài nguyên AWS thông qua AWS CLI, bao gồm:
  - Kiểm tra EC2 Instances bằng lệnh `aws ec2 describe-instances`.
  - Kiểm tra danh sách S3 Buckets bằng lệnh `aws s3 ls`.
  - Sử dụng Named Profile để xác định môi trường AWS thực hiện lệnh.
  - Tìm hiểu khả năng hỗ trợ nhập lệnh và khám phá tham số thông qua AWS CLI Auto Prompt.

- Nắm được cách sử dụng AWS CLI để quản lý Amazon S3, bao gồm:
  - Tạo S3 Bucket bằng lệnh `aws s3 mb`.
  - Kiểm tra danh sách Bucket bằng lệnh `aws s3 ls`.
  - Tạo và tải tệp văn bản lên S3 Bucket bằng lệnh `aws s3 cp`.
  - Kiểm tra danh sách Object trong Bucket.
  - Hiểu được yêu cầu về tên Bucket duy nhất trên toàn cầu.

- Có kinh nghiệm sử dụng AWS CLI để quản lý Amazon SNS, bao gồm:
  - Tạo SNS Topic bằng lệnh `aws sns create-topic`.
  - Lấy Topic ARN để thực hiện các thao tác tiếp theo.
  - Đăng ký Email Subscription bằng lệnh `aws sns subscribe`.
  - Xác nhận Subscription thông qua email.
  - Gửi thông điệp kiểm thử bằng lệnh `aws sns publish`.
  - Kiểm tra khả năng nhận thông báo qua email sau khi xác nhận đăng ký thành công.

- Nắm được cách quản lý IAM thông qua AWS CLI, bao gồm:
  - Tạo IAM Group bằng lệnh `aws iam create-group`.
  - Tạo IAM User bằng lệnh `aws iam create-user`.
  - Thêm User vào Group bằng lệnh `aws iam add-user-to-group`.
  - Kiểm tra thông tin Group và User bằng lệnh `aws iam get-group`.
  - Tạo Access Key bằng lệnh `aws iam create-access-key`.
  - Xóa Access Key thử nghiệm bằng lệnh `aws iam delete-access-key` khi không còn sử dụng.

- Hiểu được tầm quan trọng của việc bảo vệ Access Key ID và Secret Access Key, không chia sẻ thông tin xác thực và lưu trữ chúng an toàn. Đồng thời nhận thức được rằng nên ưu tiên IAM Roles và áp dụng nguyên tắc quyền tối thiểu trong môi trường triển khai thực tế.

- Có kinh nghiệm triển khai hạ tầng mạng bằng AWS CLI thay vì cấu hình hoàn toàn thông qua AWS Management Console, bao gồm:
  - Tạo VPC với CIDR `10.0.0.0/16`.
  - Tạo hai Subnets với CIDR `10.0.1.0/24` và `10.0.2.0/24`.
  - Tạo Internet Gateway và tìm hiểu cách kết nối Gateway với VPC.
  - Tạo Route Table cho VPC.
  - Cấu hình Default Route với Destination CIDR `0.0.0.0/0` và Internet Gateway tương ứng.
  - Kiểm tra cấu hình định tuyến bằng lệnh `aws ec2 describe-route-tables`.
  - Liên kết Route Table với Subnet bằng lệnh `aws ec2 associate-route-table`.

- Có kinh nghiệm thực hành tạo và quản lý EC2 Instance bằng AWS CLI, bao gồm:
  - Tạo EC2 Key Pair và lưu Private Key dưới dạng tệp `.pem`.
  - Thiết lập quyền truy cập cho Private Key bằng lệnh `chmod 400`.
  - Tạo Security Group để kiểm soát kết nối SSH.
  - Cấu hình Inbound Rule cho TCP Port 22 theo yêu cầu thực hành.
  - Xác định AMI ID của Amazon Linux 2023.
  - Khởi chạy EC2 Instance với Instance Type `t2.micro` thông qua lệnh `aws ec2 run-instances`.
  - Kiểm tra trạng thái Instance và các thông tin tài nguyên sau khi triển khai.

- Hiểu được cách sử dụng AWS CLI để kiểm tra và xác định những lỗi thường gặp trong quá trình thao tác, bao gồm lỗi cấu hình Profile, thông tin xác thực, AWS Region, quyền IAM, tham số lệnh và thông tin định danh tài nguyên.

- Có kinh nghiệm thực hành dọn dẹp tài nguyên AWS bằng AWS CLI sau khi hoàn thành workshop, bao gồm:
  - Xóa Security Group sau khi xử lý các kết nối phụ thuộc.
  - Xóa Subnets và Route Tables không còn sử dụng.
  - Detach Internet Gateway khỏi VPC.
  - Xóa Internet Gateway và VPC đã tạo trong quá trình thực hành.
  - Terminate EC2 Instance `aws-cli-instance`.
  - Xóa các Access Key thử nghiệm không còn sử dụng và kiểm tra các tài nguyên S3, SNS đã tạo.

- Nhận thức được tầm quan trọng của việc quản lý tài nguyên AWS, bảo vệ thông tin xác thực và kiểm soát chi phí trong quá trình thực hành, đặc biệt đối với các tài nguyên có thể phát sinh chi phí trong thời gian tồn tại như AWS Managed Microsoft AD, Route 53 Resolver Endpoints và EC2 Instances.

- Hiểu được rằng việc thực hiện các thao tác xóa tài nguyên phải tuân theo đúng thứ tự phụ thuộc giữa các dịch vụ, kiểm tra tài nguyên liên quan trước khi xóa và xác nhận trạng thái sau khi hoàn thành nhằm tránh lỗi hoặc để sót tài nguyên gây phát sinh chi phí.