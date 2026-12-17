---
title: "Worklog Tuần 12"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12:

- Tiếp tục tìm hiểu Amazon ElastiCache for Valkey, tập trung vào Cluster Mode Enabled, Serverless Cache, cơ chế phân phối dữ liệu trên nhiều Shards và khả năng mở rộng hệ thống.
- Nắm được cách sử dụng AWS SDK for Python (boto3) để tạo User, User Group và ElastiCache Cluster có tích hợp Role-Based Access Control (RBAC).
- Có kinh nghiệm thực hành kết nối đến ElastiCache thông qua TLS, sử dụng redis-py để ghi, đọc và quản lý dữ liệu với các kiểu dữ liệu Strings, Hashes, Publish/Subscribe và Streams.
- Tìm hiểu cách giám sát ElastiCache thông qua Amazon SNS và CloudWatch Logs, bao gồm kiểm tra Automatic Failover, theo dõi sự kiện hệ thống và phân tích Slow Logs.
- Tìm hiểu Amazon CloudFront và vai trò của dịch vụ trong việc phân phối nội dung tĩnh và động thông qua mạng lưới Edge Locations trên toàn cầu, góp phần cải thiện tốc độ truy cập và khả năng sẵn sàng của ứng dụng.
- Có kinh nghiệm thực hành triển khai website tĩnh bằng Amazon S3 và cấu hình CloudFront Distribution sử dụng S3 làm Origin, đồng thời áp dụng Origin Access Control (OAC) để giới hạn quyền truy cập Bucket.
- Nắm được quy trình xây dựng kiến trúc CloudFront với nhiều Origin, bao gồm Amazon S3 và Amazon EC2, đồng thời cấu hình Cache Behaviors để điều hướng các yêu cầu đến Origin phù hợp.
- Tìm hiểu và thực hành các tính năng nâng cao của CloudFront, bao gồm Distribution Invalidation, Custom Error Pages, Origin Groups, Origin Failover và Response Headers Policies.
- Có kinh nghiệm tạo, kiểm thử và triển khai Lambda@Edge để xử lý yêu cầu tại các Edge Locations, truy xuất thông tin từ Viewer Request và tạo nội dung phản hồi động.
- Nắm được quy trình kiểm tra hoạt động của CloudFront Distribution, đánh giá Cache Hit/Miss, kiểm tra Edge Location thông qua Response Headers và theo dõi hoạt động của Lambda@Edge.
- Nâng cao khả năng quản lý, bảo mật và dọn dẹp tài nguyên AWS sau khi thực hành nhằm hạn chế các khoản phí phát sinh ngoài dự kiến.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tiếp tục thực hành Amazon ElastiCache for Valkey, tìm hiểu sâu hơn về Cluster Mode Enabled và cách phân phối dữ liệu trên nhiều Shards.<br>- Tìm hiểu cơ chế Hash Slots trong Valkey, trong đó các Key được phân bổ vào 16.384 Hash Slots và phân phối trên các Shards trong Cluster.<br>- **Thực hành tạo Cluster Mode Enabled:**<br>&nbsp;&nbsp;+ Truy cập ElastiCache Console tại Region Asia Pacific (Sydney) `ap-southeast-2`.<br>&nbsp;&nbsp;+ Tạo Cluster có tên `fcj-cluster-enabled` và chọn engine Valkey phiên bản 9.1.<br>&nbsp;&nbsp;+ Lựa chọn Node-based Cluster và bật Cluster Mode.<br>&nbsp;&nbsp;+ Thiết lập Node Type `cache.t4g.micro`.<br>&nbsp;&nbsp;+ Cấu hình hai Shards, mỗi Shard có một Primary Node và một Replica Node.<br>&nbsp;&nbsp;+ Bật Multi-AZ và sử dụng Subnet Group `fcj-subnet-group` đã tạo trước đó.<br>&nbsp;&nbsp;+ Cấu hình Security Group `FCJ-ElastiCache-SG`, mã hóa dữ liệu khi lưu trữ và khi truyền tải, SNS Topic và CloudWatch Slow Logs.<br>&nbsp;&nbsp;+ Kiểm tra trạng thái Cluster, số lượng Shards và các Node sau khi triển khai.<br>- Tìm hiểu cách phân phối Hash Slots giữa hai Shards, trong đó Shard thứ nhất quản lý các Slots từ 0–8191 và Shard thứ hai quản lý các Slots từ 8192–16383.<br>- **Thực hành kết nối đến Cluster Mode Enabled:**<br>&nbsp;&nbsp;+ Truy xuất Configuration Endpoint của Cluster `fcj-cluster-enabled`.<br>&nbsp;&nbsp;+ Sử dụng `valkey-cli` với tùy chọn `-c` và TLS để kết nối đến Cluster.<br>&nbsp;&nbsp;+ Thực hiện các lệnh `SET` và `GET` để ghi và đọc dữ liệu trên những Key khác nhau.<br>&nbsp;&nbsp;+ Sử dụng `CLUSTER INFO` để kiểm tra trạng thái Cluster, đặc biệt là `cluster_state` và `cluster_size`.<br>&nbsp;&nbsp;+ Thử kết nối không sử dụng tùy chọn Cluster Mode và tìm hiểu lỗi `MOVED` khi yêu cầu được chuyển đến Shard khác.<br>- **Thực hành tạo ElastiCache Serverless:**<br>&nbsp;&nbsp;+ Tạo Cache có tên `fcj-serverless` và lựa chọn engine Valkey phiên bản 9.<br>&nbsp;&nbsp;+ Chọn Serverless làm Deployment Option.<br>&nbsp;&nbsp;+ Sử dụng Default VPC và ba Subnets thuộc các Availability Zones `ap-southeast-2a`, `ap-southeast-2b` và `ap-southeast-2c`.<br>&nbsp;&nbsp;+ Cấu hình Security Group `FCJ-ElastiCache-SG` cho phép EC2 Client kết nối đến Cache.<br>&nbsp;&nbsp;+ Kiểm tra trạng thái Cache sau khi triển khai và truy xuất Endpoint.<br>&nbsp;&nbsp;+ Sử dụng `valkey-cli` với `-c` và `--tls` để kiểm tra kết nối, ghi và đọc dữ liệu.<br>- Tìm hiểu sự khác biệt giữa Node-based Cluster và Serverless Cache về cấu hình Node, Shard, khả năng mở rộng, phạm vi hoạt động và phương thức tính phí.<br>- **Thực hành kiểm tra Automatic Failover và Slow Logs:**<br>&nbsp;&nbsp;+ Truy cập Cluster `fcj-cluster-disabled` và lựa chọn Primary Node trong tab Nodes.<br>&nbsp;&nbsp;+ Sử dụng chức năng Failover primary để mô phỏng tình huống chuyển đổi Primary Node.<br>&nbsp;&nbsp;+ Theo dõi quá trình Replica Node được nâng cấp thành Primary Node.<br>&nbsp;&nbsp;+ Kiểm tra thông báo sự kiện được gửi qua SNS Topic `FCJ-ElastiCache-Events`.<br>&nbsp;&nbsp;+ Sử dụng lệnh `SLOWLOG GET` để kiểm tra các lệnh có thời gian thực thi kéo dài.<br>&nbsp;&nbsp;+ Kiểm tra dữ liệu Slow Log trong CloudWatch Log Group `/elasticache/fcj-slow-log`.<br>- Đánh giá khả năng duy trì kết nối thông qua Primary Endpoint sau khi xảy ra Failover và tìm hiểu cách Endpoint tự trỏ đến Primary Node mới.<br> | 14/12/2026 | 14/12/2026 | [Amazon ElastiCache for Valkey](https://000061.awsfcaj.com/) |
| 3 | - Tìm hiểu Role-Based Access Control (RBAC) trong Amazon ElastiCache và vai trò của cơ chế này trong việc quản lý quyền truy cập của ứng dụng và người dùng đến Cluster.<br>- Tìm hiểu cách tạo ElastiCache User, cấu hình User Name, Password và Access String để xác định quyền truy cập vào Key và các lệnh Valkey.<br>- **Thực hành tạo User và User Group bằng boto3:**<br>&nbsp;&nbsp;+ Truy cập EC2 Client thông qua AWS Systems Manager Session Manager.<br>&nbsp;&nbsp;+ Tạo thư mục làm việc `~/elasticache-lab`.<br>&nbsp;&nbsp;+ Tạo tệp `create_users.py` và sử dụng boto3 để tạo ElastiCache Users.<br>&nbsp;&nbsp;+ Tạo User `fcj-default-user` với User Name `default` và Access String `off -@all`.<br>&nbsp;&nbsp;+ Tạo User `fcj-app-user` với Access String `on ~* +@all` theo cấu hình workshop.<br>&nbsp;&nbsp;+ Tạo User Group `fcj-user-group` và thêm hai User đã tạo vào nhóm.<br>&nbsp;&nbsp;+ Theo dõi trạng thái User Group cho đến khi chuyển sang Active.<br>- **Thực hành tạo Cluster tích hợp RBAC:**<br>&nbsp;&nbsp;+ Truy xuất Security Group ID của `FCJ-ElastiCache-SG` bằng AWS CLI.<br>&nbsp;&nbsp;+ Tạo tệp `create_cluster_rbac.py` để triển khai Cluster bằng boto3.<br>&nbsp;&nbsp;+ Tạo Replication Group `fcj-cluster-rbac` sử dụng Valkey 9.1 và Node Type `cache.t4g.micro`.<br>&nbsp;&nbsp;+ Cấu hình Subnet Group `fcj-subnet-group`, Security Group và User Group `fcj-user-group`.<br>&nbsp;&nbsp;+ Bật Encryption at Rest và Encryption in Transit.<br>&nbsp;&nbsp;+ Sử dụng boto3 Waiter để theo dõi trạng thái Cluster cho đến khi sẵn sàng.<br>- Thực hành kiểm tra RBAC bằng `valkey-cli`:<br>&nbsp;&nbsp;+ Kết nối không cung cấp thông tin xác thực để kiểm tra phản hồi `NOAUTH Authentication required`.<br>&nbsp;&nbsp;+ Sử dụng User `fcj-app-user` để xác thực kết nối.<br>&nbsp;&nbsp;+ Thực hiện lệnh `ACL WHOAMI` để kiểm tra User đang được sử dụng trong phiên kết nối.<br>- **Thực hành tích hợp Python với ElastiCache:**<br>&nbsp;&nbsp;+ Tạo tệp `connect.py` để định nghĩa các hàm kết nối đến Cluster.<br>&nbsp;&nbsp;+ Sử dụng `redis.Redis` để kết nối đến Cluster Mode Disabled có tích hợp RBAC, bật TLS và xác thực bằng `fcj-app-user`.<br>&nbsp;&nbsp;+ Sử dụng `redis.RedisCluster` để kết nối đến Cluster Mode Enabled thông qua Configuration Endpoint.<br>&nbsp;&nbsp;+ Sử dụng AWS CLI để truy xuất Primary Endpoint và Configuration Endpoint của các Cluster.<br>- **Thực hành ghi và đọc dữ liệu dạng String:**<br>&nbsp;&nbsp;+ Tạo tệp `strings.py` để sử dụng redis-py thực hiện các thao tác `SET` và `GET`.<br>&nbsp;&nbsp;+ Ghi dữ liệu vào Key `fcj:greeting` với nội dung `Hello from ElastiCache for Valkey`.<br>&nbsp;&nbsp;+ Thiết lập thời gian hết hạn 600 giây bằng tham số `ex=600`.<br>&nbsp;&nbsp;+ Sử dụng `TTL` để kiểm tra thời gian còn lại và `INCR` để tăng giá trị bộ đếm.<br>- **Thực hành ghi và đọc dữ liệu dạng Hash:**<br>&nbsp;&nbsp;+ Tạo tệp `hash.py` để lưu trữ nhiều cặp Field–Value trong cùng một Key.<br>&nbsp;&nbsp;+ Sử dụng `HSET` để ghi các trường `name`, `city` và `course` vào Key `fcj:user:1001`.<br>&nbsp;&nbsp;+ Sử dụng `HGETALL`, `HGET` và `HKEYS` để đọc dữ liệu.<br>&nbsp;&nbsp;+ Cập nhật giá trị của một Field và kiểm tra kết quả sau khi thay đổi.<br>- **Thực hành Publish/Subscribe:**<br>&nbsp;&nbsp;+ Tạo tệp `pubsub.py` để thực hiện mô hình Publisher và Subscriber.<br>&nbsp;&nbsp;+ Tạo Channel `fcj:news`.<br>&nbsp;&nbsp;+ Sử dụng một Thread chạy Subscriber để lắng nghe thông điệp.<br>&nbsp;&nbsp;+ Sử dụng chương trình chính để gửi ba thông điệp thông qua Publisher.<br>&nbsp;&nbsp;+ Kiểm tra thông điệp được nhận theo thời gian thực và tìm hiểu đặc điểm không lưu trữ thông điệp của Pub/Sub.<br>- **Thực hành Redis Streams:**<br>&nbsp;&nbsp;+ Tạo chương trình ghi sáu đơn hàng vào Stream.<br>&nbsp;&nbsp;+ Tạo Consumer Group `fcj-workers` để quản lý quá trình xử lý thông điệp.<br>&nbsp;&nbsp;+ Tạo hai Worker cùng tham gia xử lý dữ liệu trong Consumer Group.<br>&nbsp;&nbsp;+ Sử dụng `XACK` để xác nhận các thông điệp đã được xử lý thành công.<br>&nbsp;&nbsp;+ So sánh cơ chế lưu trữ và xử lý dữ liệu của Streams với Pub/Sub.<br>- Tổng hợp kiến thức về RBAC, TLS, Python SDK, redis-py và các kiểu dữ liệu thường dùng trong Valkey.<br>- Thực hiện cleanup theo hướng dẫn workshop: xóa các Replication Groups và Serverless Cache trước, sau đó xóa User Group, Users, Subnet Group, EC2 Client, Security Groups, IAM Role, SNS Topic, Email Subscription và CloudWatch Log Group.<br>- Kiểm tra lại Region `ap-southeast-2` và trạng thái tài nguyên để bảo đảm không còn tài nguyên ElastiCache thử nghiệm phát sinh chi phí. | 15/12/2026 | 15/12/2026 | [Amazon ElastiCache for Valkey](https://000061.awsfcaj.com/) |
| 4 | - Tìm hiểu tổng quan về Amazon CloudFront và vai trò của dịch vụ trong việc phân phối nội dung tĩnh thông qua mạng lưới Edge Locations trên toàn cầu.<br>- Tìm hiểu cách CloudFront sử dụng Edge Locations để lưu trữ nội dung trong bộ nhớ đệm, giúp giảm thời gian phản hồi khi người dùng truy cập nội dung đã được Cache.<br>- Tìm hiểu khái niệm Origin, CloudFront Distribution, Origin Access Control (OAC), Edge Locations và Default Root Object.<br>- **Thực hành:** Triển khai website tĩnh bằng Amazon S3 và CloudFront theo workshop 000094.<br>&nbsp;&nbsp;+ Truy cập Amazon S3 Console và lựa chọn Region Singapore `ap-southeast-1`.<br>&nbsp;&nbsp;+ Tạo S3 Bucket với tên mẫu `doc-example-bucket-111`, bổ sung hậu tố phù hợp nếu tên Bucket đã tồn tại vì tên phải duy nhất trên toàn cầu.<br>&nbsp;&nbsp;+ Giữ tùy chọn Block all public access để bảo vệ dữ liệu trong Bucket.<br>&nbsp;&nbsp;+ Bật Bucket Versioning để lưu trữ các phiên bản khác nhau của Object.<br>- **Thực hành tạo website tĩnh:**<br>&nbsp;&nbsp;+ Tạo tệp `index.html` bằng trình soạn thảo văn bản.<br>&nbsp;&nbsp;+ Thêm tiêu đề `THE FIRST CLOUD AI JOURNEY` và nội dung giới thiệu `FCAJ.` vào trang HTML.<br>&nbsp;&nbsp;+ Truy cập S3 Bucket và tải tệp `index.html` lên bằng chức năng Upload.<br>&nbsp;&nbsp;+ Kiểm tra Object sau khi tải lên thành công.<br>&nbsp;&nbsp;+ Mở tệp HTML và kiểm tra thời gian tải trang thông qua Browser Developer Tools và Network tab.<br>- **Thực hành tạo CloudFront Distribution:**<br>&nbsp;&nbsp;+ Truy cập Amazon CloudFront Console và chọn Create distribution.<br>&nbsp;&nbsp;+ Lựa chọn Free Plan theo hướng dẫn workshop.<br>&nbsp;&nbsp;+ Thiết lập Distribution Name là `WS94-Cloudfront` và chọn Single website or app.<br>&nbsp;&nbsp;+ Lựa chọn S3 Bucket đã tạo làm Origin.<br>&nbsp;&nbsp;+ Bật tùy chọn Allow private S3 bucket access to CloudFront để CloudFront có quyền truy cập an toàn vào nội dung của Bucket.<br>&nbsp;&nbsp;+ Hoàn thành quá trình tạo Distribution và cấu hình Default root object là `index.html`.<br>- Chờ Distribution chuyển sang trạng thái Deployed và truy cập website bằng CloudFront Distribution Domain Name.<br>- **Thực hành kiểm tra hiệu suất CloudFront:**<br>&nbsp;&nbsp;+ So sánh thời gian tải tệp `index.html` thông qua S3 Object URL và CloudFront Domain Name.<br>&nbsp;&nbsp;+ Sử dụng Browser Developer Tools và Network tab để kiểm tra thời gian phản hồi.<br>&nbsp;&nbsp;+ Kiểm tra Response Headers, đặc biệt là `X-Amz-Cf-Pop`, để xác định CloudFront Point of Presence phục vụ yêu cầu.<br>&nbsp;&nbsp;+ Tìm hiểu cách CloudFront phục vụ nội dung từ Edge Location và lợi ích của cơ chế Cache đối với tốc độ truy cập.<br>- Tìm hiểu vai trò của OAC trong việc giới hạn quyền đọc S3 Bucket cho CloudFront, giúp duy trì chế độ Private đối với nội dung lưu trữ.<br>- Thực hiện cleanup: Disable CloudFront Distribution, chờ trạng thái Disabled rồi xóa Distribution; sau đó Empty và Delete S3 Bucket theo đúng trình tự. | 16/12/2026 | 16/12/2026 | [CloudFront with S3 Bucket Origin](https://000094.awsfcaj.com/) |
| 5 | - Tìm hiểu kiến trúc CloudFront sử dụng đồng thời Amazon S3 và Amazon EC2 làm Origins để phân phối nội dung tĩnh và xử lý các yêu cầu động.<br>- **Thực hành chuẩn bị môi trường triển khai theo workshop 000130:**<br>&nbsp;&nbsp;+ Tạo VPC `cloudfront-lab` với IPv4 CIDR `10.0.0.0/16`.<br>&nbsp;&nbsp;+ Cấu hình hai Availability Zones, hai Public Subnets và không tạo Private Subnets.<br>&nbsp;&nbsp;+ Không tạo NAT Gateway hoặc VPC Endpoints theo cấu hình workshop.<br>&nbsp;&nbsp;+ Bật DNS Hostnames và DNS Resolution trong VPC.<br>- **Thực hành triển khai EC2 Origin:**<br>&nbsp;&nbsp;+ Tạo EC2 Instance `CloudFront-Server` sử dụng Amazon Linux và Instance Type `t3.micro`.<br>&nbsp;&nbsp;+ Tạo Key Pair `cloudfront-lab` để phục vụ kết nối SSH.<br>&nbsp;&nbsp;+ Lựa chọn một Public Subnet và bật Auto-assign Public IP.<br>&nbsp;&nbsp;+ Tạo Security Group `cloudfront-sg` và cấu hình các quyền truy cập cần thiết cho ứng dụng.<br>&nbsp;&nbsp;+ Sử dụng User Data để tự động cài đặt Node.js 24, npm, PM2 và Express.<br>&nbsp;&nbsp;+ Tạo ứng dụng API mẫu chạy trên TCP Port 80, trả về thông tin thời gian và HTTP Request Headers.<br>&nbsp;&nbsp;+ Sử dụng PM2 để quản lý tiến trình ứng dụng và duy trì ứng dụng sau khi khởi động lại máy chủ.<br>- **Thực hành tạo S3 Origin:**<br>&nbsp;&nbsp;+ Tạo S3 Bucket sử dụng Account Regional Namespace, đặt tên theo tiền tố `cloudfront-lab`.<br>&nbsp;&nbsp;+ Giữ Block all public access để duy trì trạng thái Private cho Bucket.<br>&nbsp;&nbsp;+ Tạo và tải nội dung website tĩnh `index.html` lên S3 Bucket.<br>- **Thực hành tạo CloudFront Distribution:**<br>&nbsp;&nbsp;+ Truy cập CloudFront Console và tạo Distribution sử dụng S3 Bucket làm Origin ban đầu.<br>&nbsp;&nbsp;+ Cấu hình quyền truy cập riêng tư cho S3 thông qua Origin Access Control (OAC).<br>&nbsp;&nbsp;+ Cấu hình Default root object là `index.html`.<br>&nbsp;&nbsp;+ Chờ Distribution hoàn tất triển khai và kiểm tra khả năng truy cập website thông qua Domain Name được cấp.<br>- **Thực hành thêm EC2 Origin:**<br>&nbsp;&nbsp;+ Thêm EC2 Instance làm Origin thứ hai bằng Public DNS Name của Instance.<br>&nbsp;&nbsp;+ Lựa chọn HTTP Only cho kết nối giữa CloudFront và EC2 Origin.<br>&nbsp;&nbsp;+ Thiết lập Keep-alive timeout là 60 giây.<br>- **Thực hành tạo Cache Behavior cho API:**<br>&nbsp;&nbsp;+ Tạo Behavior với Path Pattern `/api*` và lựa chọn EC2 Origin.<br>&nbsp;&nbsp;+ Thiết lập Viewer Protocol Policy là Redirect HTTP to HTTPS.<br>&nbsp;&nbsp;+ Cho phép các HTTP Methods GET, HEAD, OPTIONS, PUT, POST, PATCH và DELETE theo hướng dẫn workshop.<br>&nbsp;&nbsp;+ Chọn Cache Policy là `CachingDisabled` để không lưu Cache đối với nội dung API động.<br>&nbsp;&nbsp;+ Chọn Origin Request Policy là `AllViewer` để chuyển tiếp Headers, Cookies và Query Strings đến Origin.<br>- **Thực hành kiểm tra ứng dụng:**<br>&nbsp;&nbsp;+ Sử dụng MobaXterm kết nối SSH đến EC2 Instance bằng tài khoản `ec2-user` và Private Key `.pem`.<br>&nbsp;&nbsp;+ Sử dụng `nslookup` để kiểm tra khả năng phân giải CloudFront Distribution Domain Name.<br>&nbsp;&nbsp;+ Truy cập CloudFront Domain Name để kiểm tra nội dung website.<br>&nbsp;&nbsp;+ Truy cập đường dẫn `/api` để kiểm tra khả năng chuyển tiếp yêu cầu đến EC2 Origin.<br>&nbsp;&nbsp;+ Kiểm tra các Response Headers như `X-Amz-Cf-Id`, `X-Amz-Cf-Pop`, `Via` và `X-Cache` để xác định luồng xử lý và trạng thái Cache. | 17/12/2026 | 17/12/2026 | [AWS CloudFront Workshop](https://000130.awsfcaj.com/) |
| 6 | - Tìm hiểu và thực hành các tính năng nâng cao của Amazon CloudFront để cải thiện khả năng phân phối nội dung, xử lý lỗi và tăng tính sẵn sàng của ứng dụng.<br>- **Thực hành Distribution Invalidation:**<br>&nbsp;&nbsp;+ Truy cập CloudFront Distribution và mở tab Invalidations.<br>&nbsp;&nbsp;+ Tạo Invalidation cho Object Path `/` để xóa bản sao Cache của Default Root Object `index.html` tại các Edge Locations.<br>&nbsp;&nbsp;+ Truy cập lại website và kiểm tra Response Header `X-Cache` để xác nhận yêu cầu đầu tiên có trạng thái `Miss from cloudfront` và các yêu cầu tiếp theo có thể chuyển sang `Hit from cloudfront`.<br>&nbsp;&nbsp;+ Tìm hiểu trường hợp sử dụng Invalidation khi nội dung tại Origin thay đổi nhưng URL của Object không thay đổi.<br>- **Thực hành Custom Error Pages:**<br>&nbsp;&nbsp;+ Tạo tệp `error.html` và tải lên S3 Bucket.<br>&nbsp;&nbsp;+ Truy cập CloudFront Distribution và cấu hình Custom Error Response cho lỗi HTTP 403.<br>&nbsp;&nbsp;+ Thiết lập Error Caching Minimum TTL là 60 giây, Response Page Path là `/error.html` và HTTP Response Code là 200.<br>&nbsp;&nbsp;+ Tạo thêm cấu hình Custom Error Response cho lỗi HTTP 504 với Error Caching Minimum TTL là 5 giây.<br>&nbsp;&nbsp;+ Kiểm tra website bằng cách truy cập một đường dẫn không tồn tại và xác nhận trang lỗi tùy chỉnh được hiển thị.<br>- **Thực hành Origin Groups và Origin Failover:**<br>&nbsp;&nbsp;+ Tạo S3 Bucket thứ hai tại một Region khác, chẳng hạn US East (N. Virginia) `us-east-1`.<br>&nbsp;&nbsp;+ Tạo tệp `secondary-index.html` và tải lên Secondary S3 Bucket.<br>&nbsp;&nbsp;+ Thêm Secondary Bucket vào CloudFront Distribution như một Origin mới.<br>&nbsp;&nbsp;+ Cấu hình Bucket Policy để cho phép CloudFront truy cập Secondary Bucket thông qua OAC.<br>&nbsp;&nbsp;+ Tạo Origin Group `OriginGroup-CloudFrontLab` với Primary Origin và Secondary Origin.<br>&nbsp;&nbsp;+ Thiết lập Failover Criteria với HTTP Status Codes 403 Forbidden và 404 Not Found.<br>&nbsp;&nbsp;+ Cập nhật Default Cache Behavior để sử dụng Origin Group vừa tạo.<br>&nbsp;&nbsp;+ Kiểm tra khả năng Failover bằng cách yêu cầu tệp chỉ tồn tại trong Secondary Bucket và quan sát nội dung trả về.<br>- **Thực hành Response Headers Policy:**<br>&nbsp;&nbsp;+ Truy cập Default Cache Behavior và chỉnh sửa cấu hình.<br>&nbsp;&nbsp;+ Chọn AWS Managed Response Headers Policy `SecurityHeadersPolicy`.<br>&nbsp;&nbsp;+ Kiểm tra các Security Headers được bổ sung, bao gồm `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection` và `Referrer-Policy`.<br>- **Thực hành tạo Cache Behavior cho Lambda@Edge:**<br>&nbsp;&nbsp;+ Tạo Behavior có Path Pattern `/serverless` và lựa chọn EC2 Origin.<br>&nbsp;&nbsp;+ Cấu hình Cache Policy là `CachingDisabled`.<br>&nbsp;&nbsp;+ Chọn Origin Request Policy là `AllViewer` để chuyển tiếp thông tin Request Headers đến Lambda@Edge.<br>- **Thực hành tạo Lambda@Edge Function:**<br>&nbsp;&nbsp;+ Chuyển AWS Region sang US East (N. Virginia) `us-east-1` trước khi tạo Function.<br>&nbsp;&nbsp;+ Tạo Lambda Event Function tên `LambdaEdgeImmersionDayLabFunction` bằng Node.js Runtime theo hướng dẫn workshop.<br>&nbsp;&nbsp;+ Cấu hình Execution Role và cập nhật Trust Relationship để cho phép cả `lambda.amazonaws.com` và `edgelambda.amazonaws.com` thực hiện Assume Role.<br>&nbsp;&nbsp;+ Tạo Test Event `TestEvent` với dữ liệu mô phỏng CloudFront Request.<br>&nbsp;&nbsp;+ Viết mã nguồn đọc Viewer Request Headers và tạo HTML Response hiển thị thông tin Host và User-Agent.<br>&nbsp;&nbsp;+ Kiểm thử Function và kiểm tra kết quả HTTP 200 cùng nội dung HTML được trả về.<br>&nbsp;&nbsp;+ Thực hành mở rộng nội dung phản hồi thành bảng HTML hiển thị các Request Headers.<br>&nbsp;&nbsp;+ Publish Function thành phiên bản có số thứ tự, ví dụ Version 1, thay vì sử dụng `$LATEST`.<br>- **Thực hành triển khai Lambda@Edge lên CloudFront:**<br>&nbsp;&nbsp;+ Thêm CloudFront Trigger cho Lambda Function.<br>&nbsp;&nbsp;+ Lựa chọn Distribution đã tạo trước đó và Cache Behavior `/serverless`.<br>&nbsp;&nbsp;+ Chọn CloudFront Event là `Origin request` và để tùy chọn Include body không được chọn.<br>&nbsp;&nbsp;+ Kiểm tra quá trình triển khai Function đến các Edge Locations.<br>&nbsp;&nbsp;+ Truy cập đường dẫn `/serverless` thông qua CloudFront Domain Name để kiểm tra nội dung HTML được tạo bởi Lambda@Edge.<br>&nbsp;&nbsp;+ Kiểm tra Function Logs và các thông tin Request Event nhằm phục vụ quá trình phân tích và xử lý lỗi.<br>- **Thực hành dọn dẹp tài nguyên CloudFront:**<br>&nbsp;&nbsp;+ Gỡ liên kết Lambda@Edge khỏi Cache Behavior `/serverless` và chờ Distribution hoàn tất cập nhật.<br>&nbsp;&nbsp;+ Disable CloudFront Distribution, chờ trạng thái cập nhật hoàn tất rồi xóa Distribution.<br>&nbsp;&nbsp;+ Chuyển Region sang `us-east-1` để xóa Lambda@Edge Function sau khi các Edge Replicas đã được gỡ bỏ.<br>&nbsp;&nbsp;+ Xóa IAM Execution Role và CloudWatch Log Groups được tạo trong quá trình thực hành khi không còn sử dụng.<br>&nbsp;&nbsp;+ Empty và Delete Primary S3 Bucket cùng Secondary S3 Bucket.<br>&nbsp;&nbsp;+ Terminate EC2 Instance `CloudFront-Server`.<br>&nbsp;&nbsp;+ Xóa Key Pair `cloudfront-lab` và Security Group `cloudfront-sg` sau khi EC2 Instance đã được Terminate.<br>&nbsp;&nbsp;+ Xóa VPC `cloudfront-lab-vpc` sau khi các tài nguyên phụ thuộc đã được xử lý.<br>- Kiểm tra trạng thái tài nguyên sau khi hoàn thành cleanup, bảo đảm CloudFront Distribution đã bị xóa, các Bucket không còn dữ liệu và các tài nguyên EC2, IAM, Lambda@Edge không còn hoạt động gây phát sinh chi phí. | 18/12/2026 | 18/12/2026 | [AWS CloudFront Workshop](https://000130.awsfcaj.com/) |

### Kết quả đạt được trong tuần 12:

- Tiếp tục củng cố kiến thức về Amazon ElastiCache for Valkey, đặc biệt là Cluster Mode Enabled, Serverless Cache, RBAC và các phương thức tích hợp Python SDK với Valkey.

- Hiểu được cách phân phối dữ liệu trong Cluster Mode Enabled:
  - Dữ liệu được phân bổ trên nhiều Shards.
  - Mỗi Key được ánh xạ vào một trong 16.384 Hash Slots.
  - Các Hash Slots được phân phối trên những Shards trong Cluster.
  - Có thể tăng khả năng lưu trữ và xử lý bằng cách bổ sung Shards thay vì chỉ nâng cấp Node Type.

- Có kinh nghiệm thực hành tạo Cluster `fcj-cluster-enabled`, sử dụng Valkey 9.1 và Node Type `cache.t4g.micro`, với cấu hình:
  - Hai Shards.
  - Mỗi Shard có một Primary Node và một Replica Node.
  - Bật Multi-AZ.
  - Sử dụng Subnet Group `fcj-subnet-group`.
  - Cấu hình Security Group, mã hóa dữ liệu, SNS Notifications và CloudWatch Slow Logs.

- Hiểu được cách phân bổ Hash Slots giữa các Shards, trong đó:
  - Shard thứ nhất quản lý các Slots từ 0 đến 8191.
  - Shard thứ hai quản lý các Slots từ 8192 đến 16383.

- Có kinh nghiệm kết nối đến Cluster Mode Enabled bằng `valkey-cli`, sử dụng Configuration Endpoint, tùy chọn Cluster Mode `-c` và TLS để ghi, đọc dữ liệu.

- Biết cách sử dụng `CLUSTER INFO` để kiểm tra trạng thái Cluster, trong đó `cluster_state:ok` cho biết Cluster đang hoạt động bình thường và `cluster_size` thể hiện số lượng Shards.

- Hiểu được lỗi `MOVED` khi kết nối đến Cluster Mode Enabled bằng Client không hỗ trợ Cluster Mode, từ đó nhận thức được tầm quan trọng của việc sử dụng Client tương thích như `valkey-cli -c` hoặc `RedisCluster` trong redis-py.

- Phân biệt được Node-based Cluster và Serverless Cache:
  - **Node-based Cluster:** Cần lựa chọn Node Type, số lượng Shards và Replicas; khả năng mở rộng được thực hiện bằng cách thêm Node hoặc Shard.
  - **Serverless Cache:** Không cần cấu hình trực tiếp Node Type, Shards hoặc Replicas; tự động điều chỉnh theo dữ liệu và số lượng yêu cầu.
  - Serverless Cache luôn hoạt động trên nhiều Availability Zones và sử dụng TLS.
  - Chi phí Serverless Cache được tính dựa trên dung lượng dữ liệu lưu trữ và ECPUs.

- Có kinh nghiệm thực hành tạo ElastiCache Serverless với tên `fcj-serverless`, sử dụng Valkey và cấu hình ba Subnets thuộc các Availability Zones `ap-southeast-2a`, `ap-southeast-2b` và `ap-southeast-2c`.

- Có kinh nghiệm kết nối và kiểm tra Serverless Cache bằng `valkey-cli` với tùy chọn `-c` và `--tls`, sử dụng `PING`, `SET` và `GET` để xác nhận khả năng hoạt động.

- Hiểu được vai trò của Automatic Failover trong việc duy trì khả năng sẵn sàng của ElastiCache Cluster.

- Có kinh nghiệm thực hành kiểm tra Failover trên Cluster `fcj-cluster-disabled`:
  - Xác định Primary Node trong tab Nodes.
  - Kích hoạt Failover primary.
  - Theo dõi quá trình Replica Node được nâng cấp thành Primary.
  - Kiểm tra sự kiện Failover qua Amazon SNS và ElastiCache Events.
  - Hiểu được rằng Primary Endpoint vẫn giữ nguyên sau Failover và DNS được cập nhật để trỏ đến Primary Node mới.

- Hiểu được vai trò của Slow Logs trong việc giám sát các lệnh Valkey có thời gian thực thi kéo dài và hỗ trợ xác định những thao tác có thể ảnh hưởng đến hiệu suất ứng dụng.

- Có kinh nghiệm sử dụng `SLOWLOG GET` để kiểm tra các lệnh được ghi nhận trong Slow Log và xem dữ liệu chi tiết trong CloudWatch Log Group `/elasticache/fcj-slow-log`.

- Hiểu được cơ chế mặc định của Valkey khi ghi Slow Log, trong đó các lệnh có thời gian thực thi vượt quá 10.000 microseconds (10 milliseconds) được ghi nhận theo cấu hình workshop.

- Nắm được vai trò của Role-Based Access Control (RBAC) trong việc quản lý quyền truy cập ElastiCache, bao gồm:
  - Tạo User với thông tin xác thực riêng.
  - Cấu hình Access String để giới hạn hoặc cho phép truy cập Key và Command.
  - Nhóm các User vào User Group.
  - Liên kết User Group với Cluster để quản lý quyền truy cập tập trung.

- Có kinh nghiệm thực hành tạo User `fcj-default-user`, User `fcj-app-user` và User Group `fcj-user-group` bằng boto3.

- Hiểu được cách tạo Cluster `fcj-cluster-rbac` bằng Python SDK, tích hợp User Group, bật TLS và mã hóa dữ liệu khi lưu trữ.

- Có kinh nghiệm kiểm tra RBAC bằng `valkey-cli`, phân biệt kết quả truy cập khi chưa xác thực và khi đăng nhập bằng User `fcj-app-user`, đồng thời sử dụng `ACL WHOAMI` để xác định danh tính User đang kết nối.

- Có kinh nghiệm tích hợp Python với Amazon ElastiCache thông qua boto3 và redis-py:
  - Sử dụng `redis.Redis` để kết nối đến Cluster Mode Disabled.
  - Sử dụng `redis.RedisCluster` để kết nối đến Cluster Mode Enabled.
  - Sử dụng TLS và thông tin xác thực RBAC khi kết nối.
  - Truy xuất các Endpoint cần thiết thông qua AWS CLI.

- Có kinh nghiệm thực hành các thao tác đọc và ghi dữ liệu với Valkey:
  - **Strings:** Sử dụng `SET`, `GET`, TTL và `INCR` để lưu trữ dữ liệu, thiết lập thời gian hết hạn và quản lý bộ đếm.
  - **Hashes:** Sử dụng `HSET`, `HGETALL`, `HGET` và `HKEYS` để quản lý nhiều cặp Field–Value trong một Key.
  - **Publish/Subscribe:** Hiểu được mô hình Publisher gửi thông điệp đến Channel và Subscriber nhận thông điệp theo thời gian thực.
  - **Streams:** Biết cách ghi dữ liệu dạng sự kiện, tạo Consumer Group, sử dụng nhiều Worker để xử lý thông điệp và dùng `XACK` để xác nhận dữ liệu đã xử lý.

- Phân biệt được Pub/Sub và Streams:
  - Pub/Sub phù hợp với việc truyền thông điệp tức thời và không lưu trữ thông điệp cho Subscriber kết nối sau.
  - Streams lưu trữ thông điệp dưới dạng luồng sự kiện, cho phép xử lý dữ liệu sau và hỗ trợ Consumer Groups.

- Có kinh nghiệm thực hành tạo CloudFront Distribution sử dụng Amazon S3 làm Origin để triển khai website tĩnh.

- Hiểu được cách bảo vệ nội dung S3 thông qua Block all public access và Origin Access Control (OAC), cho phép CloudFront truy cập nội dung trong Bucket mà không cần chuyển Bucket sang chế độ Public.

- Có kinh nghiệm tạo S3 Bucket `doc-example-bucket-111` tại Region Singapore `ap-southeast-1`, bật Bucket Versioning và tải tệp `index.html` lên làm nội dung website tĩnh.

- Nắm được cách tạo CloudFront Distribution theo cấu hình Single website or app, sử dụng S3 Bucket làm Origin và thiết lập Default root object là `index.html`.

- Biết cách kiểm tra website thông qua CloudFront Distribution Domain Name và kiểm tra hiệu suất tải nội dung bằng Browser Developer Tools và Network tab.

- Hiểu được vai trò của CloudFront Edge Locations trong quá trình phân phối nội dung đến người dùng và biết cách sử dụng Response Header `X-Amz-Cf-Pop` để xác định Point of Presence xử lý yêu cầu.

- Có kinh nghiệm so sánh thời gian tải nội dung trực tiếp thông qua S3 Object URL và thông qua CloudFront Domain Name, qua đó hiểu được lợi ích của cơ chế Caching và Edge Delivery đối với trải nghiệm người dùng.

- Nắm được kiến trúc CloudFront sử dụng nhiều Origins để phục vụ cả nội dung tĩnh và nội dung động:
  - Amazon S3 được sử dụng để lưu trữ các tệp website tĩnh.
  - Amazon EC2 được sử dụng làm Custom Origin chạy ứng dụng Node.js và Express.
  - CloudFront Distribution làm đầu mối tiếp nhận yêu cầu và điều phối truy cập đến các Origins tương ứng.

- Có kinh nghiệm thực hành xây dựng VPC `cloudfront-lab` với CIDR `10.0.0.0/16`, hai Availability Zones và hai Public Subnets phục vụ EC2 Origin.

- Có kinh nghiệm triển khai EC2 Instance `CloudFront-Server` sử dụng Amazon Linux, Instance Type `t3.micro`, Key Pair `cloudfront-lab` và Security Group `cloudfront-sg`.

- Hiểu được cách sử dụng User Data để tự động hóa quá trình khởi tạo máy chủ ứng dụng, bao gồm cài đặt Node.js 24, npm, PM2 và Express, đồng thời khởi chạy ứng dụng API trên EC2 Instance.

- Có kinh nghiệm tạo S3 Origin trong trạng thái Private bằng cách giữ Block all public access và cấu hình quyền truy cập qua CloudFront Distribution.

- Có kinh nghiệm tạo CloudFront Distribution sử dụng S3 làm Origin ban đầu, sau đó bổ sung EC2 làm Origin thứ hai thông qua Public DNS Name của EC2 Instance.

- Hiểu được cách tạo Cache Behavior với Path Pattern `/api*`, định tuyến yêu cầu đến EC2 Origin và cấu hình:
  - Viewer Protocol Policy là Redirect HTTP to HTTPS.
  - Allowed HTTP Methods gồm GET, HEAD, OPTIONS, PUT, POST, PATCH và DELETE.
  - Cache Policy là `CachingDisabled`.
  - Origin Request Policy là `AllViewer`.

- Hiểu được lý do không Cache các phản hồi API động, đồng thời nắm được vai trò của Origin Request Policy `AllViewer` trong việc chuyển tiếp Headers, Cookies và Query Strings từ Viewer đến Origin.

- Có kinh nghiệm kiểm tra hoạt động của CloudFront Distribution bằng MobaXterm, SSH, `nslookup` và trình duyệt, đồng thời kiểm tra các Response Headers:
  - `X-Amz-Cf-Id`: Định danh yêu cầu được CloudFront cấp.
  - `X-Amz-Cf-Pop`: Xác định Edge Location phục vụ yêu cầu.
  - `Via`: Cho biết yêu cầu đã đi qua CloudFront.
  - `X-Cache`: Cho biết phản hồi được phục vụ từ Cache hay phải lấy từ Origin.

- Hiểu được sự khác biệt giữa Cache Hit và Cache Miss, trong đó các yêu cầu đến nội dung tĩnh có thể được phục vụ từ Edge Cache, còn yêu cầu `/api` luôn được chuyển tiếp đến EC2 Origin do cấu hình CachingDisabled.

- Có kinh nghiệm thực hành Distribution Invalidation để xóa nội dung đã Cache tại các Edge Locations khi dữ liệu trong Origin được cập nhật nhưng URL không thay đổi.

- Nắm được cách tạo Custom Error Pages trong CloudFront, bao gồm:
  - Tạo tệp `error.html` và tải lên S3 Bucket.
  - Cấu hình Custom Error Response cho HTTP 403 với Error Caching Minimum TTL là 60 giây.
  - Cấu hình Custom Error Response cho HTTP 504 với Error Caching Minimum TTL là 5 giây.
  - Thiết lập Response Page Path là `/error.html` và HTTP Response Code là 200 để hiển thị trang lỗi tùy chỉnh.

- Hiểu được cách hoạt động của Origin Groups và Origin Failover trong CloudFront, trong đó:
  - Primary Origin được ưu tiên phục vụ yêu cầu.
  - Secondary Origin được sử dụng khi Primary Origin trả về các HTTP Status Codes thuộc điều kiện Failover hoặc gặp sự cố kết nối.
  - CloudFront có thể chuyển yêu cầu sang Secondary Origin khi Primary Origin trả về 403 hoặc 404 theo cấu hình workshop.

- Có kinh nghiệm tạo Secondary S3 Bucket ở Region khác, thêm Bucket làm Origin thứ hai, cấu hình Bucket Policy cho OAC và tạo Origin Group `OriginGroup-CloudFrontLab` với điều kiện Failover gồm 403 Forbidden và 404 Not Found.

- Có kinh nghiệm kiểm tra hoạt động của Origin Failover bằng cách truy cập tệp chỉ có trong Secondary S3 Bucket và xác nhận CloudFront có thể chuyển tiếp yêu cầu sang Secondary Origin.

- Hiểu được vai trò của Response Headers Policies trong việc bổ sung Security Headers cho các phản hồi từ CloudFront mà không cần thay đổi mã nguồn tại Origin hoặc viết Function riêng.

- Có kinh nghiệm cấu hình AWS Managed Response Headers Policy `SecurityHeadersPolicy`, qua đó tìm hiểu các Header như `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection` và `Referrer-Policy`.

- Hiểu được cách tạo Cache Behavior với Path Pattern `/serverless`, lựa chọn EC2 Origin, tắt Caching và chuyển tiếp đầy đủ Viewer Headers để phục vụ quá trình tích hợp Lambda@Edge.

- Nắm được vai trò của Lambda@Edge trong việc thực thi mã tại các Edge Locations để xử lý yêu cầu hoặc tạo nội dung phản hồi động.

- Có kinh nghiệm thực hành tạo Lambda Function `LambdaEdgeImmersionDayLabFunction` tại Region US East (N. Virginia) `us-east-1` theo yêu cầu triển khai Lambda@Edge.

- Hiểu được các bước cấu hình Lambda@Edge:
  - Tạo Lambda Function bằng Node.js Runtime.
  - Cấu hình Execution Role.
  - Bổ sung `edgelambda.amazonaws.com` vào Trust Relationship cùng với `lambda.amazonaws.com`.
  - Tạo Test Event mô phỏng CloudFront Request.
  - Đọc Viewer Request Headers như Host và User-Agent.
  - Tạo HTML Response chứa thông tin Request.
  - Kiểm tra kết quả trả về thông qua Function Test.

- Có kinh nghiệm triển khai Function qua CloudFront Trigger, sử dụng Cache Behavior `/serverless` và CloudFront Event `Origin request`.

- Hiểu được yêu cầu Lambda@Edge phải sử dụng phiên bản đã Publish thay vì `$LATEST`, đồng thời nhận thức được rằng thay đổi mã nguồn sau khi Publish cần tạo phiên bản mới để triển khai lên CloudFront.

- Có kinh nghiệm kiểm tra Function Replicas tại các Edge Locations và theo dõi trạng thái triển khai Distribution trước khi kiểm thử đường dẫn `/serverless`.

- Nắm được cách kiểm tra các Function Logs và thông tin CloudFront Request Event để hỗ trợ phân tích hoạt động và xử lý lỗi trong quá trình thực thi Lambda@Edge.

- Nhận thức được tầm quan trọng của việc dọn dẹp tài nguyên AWS sau khi hoàn thành các bài thực hành, đặc biệt là CloudFront Distribution, Lambda@Edge, S3 Buckets, EC2 Instances và các tài nguyên liên quan.

- Có kinh nghiệm thực hành cleanup theo đúng thứ tự phụ thuộc, bao gồm gỡ liên kết Lambda@Edge, Disable Distribution, xóa Distribution, xóa Lambda Function và Execution Role, Empty và Delete S3 Buckets, Terminate EC2 Instance, xóa Key Pair, Security Group và VPC.

- Nắm được rằng Lambda@Edge Replicas cần thời gian để được xóa khỏi các Edge Locations sau khi gỡ liên kết khỏi Distribution; do đó, Function có thể chưa xóa được ngay và cần kiểm tra lại sau khi quá trình đồng bộ hoàn tất.

- Hiểu được tầm quan trọng của việc kiểm tra Region khi quản lý tài nguyên AWS, cụ thể là:
  - Sử dụng `ap-southeast-2` (Sydney) cho workshop Amazon ElastiCache for Valkey.
  - Sử dụng `ap-southeast-1` (Singapore) cho workshop CloudFront with S3 Bucket Origin.
  - Sử dụng `us-east-1` (N. Virginia) để tạo và quản lý Lambda@Edge Function.