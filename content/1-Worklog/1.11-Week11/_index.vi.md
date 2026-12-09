---
title: "Worklog Tuần 11"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11:

- Tìm hiểu tổng quan về Amazon DynamoDB, một dịch vụ cơ sở dữ liệu NoSQL được quản lý bởi AWS, bao gồm các thành phần chính như Table, Item và Attribute.
- Nắm được cách thiết kế Primary Key, bao gồm Partition Key và Composite Primary Key, cũng như vai trò của Secondary Index trong việc truy vấn dữ liệu theo các thuộc tính khác nhau.
- Tìm hiểu các quy tắc đặt tên, kiểu dữ liệu, Read Consistency và hai chế độ Read/Write Capacity của DynamoDB nhằm lựa chọn cấu hình phù hợp với đặc điểm tải của ứng dụng.
- Có kinh nghiệm thực hành tạo bảng, ghi, đọc, cập nhật, truy vấn và tạo Global Secondary Index (GSI) thông qua AWS Management Console và AWS CloudShell.
- Tìm hiểu AWS SDK for Python (boto3) và cách tích hợp Python với Amazon DynamoDB để thực hiện các thao tác quản lý bảng và dữ liệu thông qua mã nguồn.
- Có kinh nghiệm sử dụng Python SDK để tạo bảng Movies, thực hiện các thao tác Create, Read, Update, Delete (CRUD), tải dữ liệu mẫu, Query và Scan dữ liệu.
- Tìm hiểu Amazon ElastiCache for Valkey và vai trò của dịch vụ trong việc lưu trữ dữ liệu trên bộ nhớ, giảm độ trễ truy cập và hỗ trợ cải thiện hiệu suất ứng dụng.
- Nắm được kiến trúc và cách triển khai ElastiCache for Valkey, bao gồm Security Groups, IAM Role, EC2 Client, Subnet Group, Node-based Cluster và Serverless Cache.
- Hiểu sự khác biệt giữa Cluster Mode Disabled và Cluster Mode Enabled, đặc điểm của Shard, Primary Node, Replica Node, Multi-AZ và Automatic Failover.
- Có kinh nghiệm thực hành tạo và cấu hình ElastiCache Cluster, kết nối đến Valkey thông qua TLS, sử dụng Role-Based Access Control (RBAC) để quản lý quyền truy cập và kiểm tra hoạt động của hệ thống.
- Tìm hiểu cách giám sát ElastiCache thông qua Amazon SNS và CloudWatch Logs, bao gồm kiểm tra sự kiện Failover và theo dõi Slow Log.
- Có kinh nghiệm sử dụng AWS SDK for Python (boto3) và thư viện redis-py để tạo User, User Group, Cluster và thực hiện các thao tác đọc/ghi dữ liệu với Valkey.
- Nâng cao khả năng quản lý tài nguyên, bảo mật thông tin xác thực và kiểm soát chi phí thông qua việc kiểm tra, dọn dẹp các tài nguyên AWS sau khi hoàn thành bài thực hành.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm hiểu tổng quan về Amazon DynamoDB và vai trò của dịch vụ trong việc lưu trữ, truy vấn và quản lý dữ liệu NoSQL trên AWS.<br>- Tìm hiểu ba thành phần cơ bản của DynamoDB:<br>&nbsp;&nbsp;+ Table: Bảng dùng để lưu trữ tập hợp các Item.<br>&nbsp;&nbsp;+ Item: Đơn vị dữ liệu được lưu trữ trong Table, tương tự một bản ghi trong cơ sở dữ liệu quan hệ.<br>&nbsp;&nbsp;+ Attribute: Các thuộc tính mô tả dữ liệu của từng Item, tương tự các cột trong cơ sở dữ liệu quan hệ.<br>- Tìm hiểu Primary Key và hai loại khóa chính được DynamoDB hỗ trợ:<br>&nbsp;&nbsp;+ Partition Key: Khóa chính đơn, xác định duy nhất một Item trong bảng.<br>&nbsp;&nbsp;+ Composite Primary Key: Khóa chính kết hợp Partition Key và Sort Key, cho phép nhiều Item có cùng Partition Key nhưng phải có Sort Key khác nhau.<br>- Tìm hiểu Secondary Index và vai trò của Index trong việc truy vấn dữ liệu bằng những thuộc tính khác với Primary Key của bảng.<br>- Phân biệt Global Secondary Index (GSI) và Local Secondary Index (LSI), đồng thời tìm hiểu cách sử dụng Index để hỗ trợ các mẫu truy vấn khác nhau.<br>- Tìm hiểu quy tắc đặt tên và các nhóm kiểu dữ liệu của DynamoDB:<br>&nbsp;&nbsp;+ Scalar Types: Number, String, Binary, Boolean và Null.<br>&nbsp;&nbsp;+ Document Types: List và Map.<br>&nbsp;&nbsp;+ Set Types: String Set, Number Set và Binary Set.<br>- Tìm hiểu Read Consistency của DynamoDB:<br>&nbsp;&nbsp;+ Eventually Consistent Reads: Dữ liệu trả về có thể chưa phản ánh ngay thao tác ghi vừa hoàn thành.<br>&nbsp;&nbsp;+ Strongly Consistent Reads: Trả về dữ liệu mới nhất sau các thao tác ghi thành công trước đó, tuy nhiên có thể có độ trễ và mức tiêu thụ Read Capacity cao hơn.<br>- Tìm hiểu hai chế độ Read/Write Capacity:<br>&nbsp;&nbsp;+ On-Demand Mode: Tự động đáp ứng biến động lưu lượng đọc và ghi, tính phí dựa trên số lượng yêu cầu thực tế.<br>&nbsp;&nbsp;+ Provisioned Mode: Cho phép xác định trước Read Capacity và Write Capacity, có thể kết hợp Auto Scaling để điều chỉnh dung lượng theo nhu cầu.<br>- **Thực hành:** Chuẩn bị quyền truy cập và tạo DynamoDB Table thông qua AWS Management Console.<br>&nbsp;&nbsp;+ Truy cập IAM Console và tạo Access Key cho IAM User được sử dụng trong bài thực hành.<br>&nbsp;&nbsp;+ Lưu trữ thông tin Access Key ID và Secret Access Key an toàn để cấu hình AWS CLI và Python SDK.<br>&nbsp;&nbsp;+ Truy cập DynamoDB Console và tạo Table có tên `Music`.<br>&nbsp;&nbsp;+ Thiết lập Partition Key là `Artist` và Sort Key là `SongTitle`.<br>&nbsp;&nbsp;+ Kiểm tra cấu hình Primary Key và trạng thái Table sau khi khởi tạo.<br>- Thực hành ghi dữ liệu vào bảng Music bằng chức năng Explore items và Create item.<br>&nbsp;&nbsp;+ Tạo Attribute `AlbumTitle` với kiểu String và `Awards` với kiểu Number.<br>&nbsp;&nbsp;+ Thêm Item có Artist là `No One You Know`, SongTitle là `Call Me Today`, AlbumTitle là `Somewhat Famous` và Awards là `1`.<br>&nbsp;&nbsp;+ Thêm Item có Artist là `Acme Band`, SongTitle là `Happy Day`, AlbumTitle là `Songs About Life` và Awards là `10`.<br>&nbsp;&nbsp;+ Thêm một Item khác có cùng Artist `Acme Band` nhưng SongTitle là `PartiQL Rocks`, AlbumTitle là `Another Album Title` và Awards là `8`.<br>- Tìm hiểu cách đọc dữ liệu, cập nhật Attribute, truy vấn Item thông qua Primary Key và kiểm tra kết quả trên giao diện DynamoDB Console.<br>- Thực hành tạo Global Secondary Index cho bảng Music, sử dụng `AlbumTitle` làm Partition Key của Index `AlbumTitle-index`.<br>- Kiểm tra trạng thái Index sau khi tạo và tìm hiểu cách sử dụng Index để truy vấn dữ liệu theo AlbumTitle thay vì Primary Key ban đầu. | 07/12/2026 | 07/12/2026 | [Work with Amazon DynamoDB](https://000060.awsfcaj.com/) |
| 3 | - Tìm hiểu AWS CloudShell và khả năng sử dụng môi trường dòng lệnh trực tiếp trên AWS Management Console để quản lý các dịch vụ AWS mà không cần cài đặt AWS CLI trên máy tính cá nhân.<br>- **Thực hành quản lý DynamoDB bằng AWS CloudShell:**<br>&nbsp;&nbsp;+ Truy cập AWS CloudShell và kiểm tra AWS Region đang được sử dụng.<br>&nbsp;&nbsp;+ Sử dụng AWS CLI để tạo DynamoDB Table có tên `Music` với Partition Key là `Artist` và Sort Key là `SongTitle`.<br>&nbsp;&nbsp;+ Kiểm tra thông tin bảng bằng các lệnh AWS CLI tương ứng.<br>&nbsp;&nbsp;+ Sử dụng lệnh `put-item` để thêm dữ liệu vào bảng Music.<br>&nbsp;&nbsp;+ Sử dụng lệnh `get-item` để đọc Item dựa trên Primary Key.<br>&nbsp;&nbsp;+ Sử dụng lệnh `update-item` để cập nhật Attribute của Item.<br>&nbsp;&nbsp;+ Sử dụng lệnh `query` để truy vấn dữ liệu theo Partition Key và các điều kiện liên quan.<br>- Thực hành tạo Global Secondary Index cho bảng Music bằng lệnh `update-table`.<br>&nbsp;&nbsp;+ Khai báo Attribute `AlbumTitle` với kiểu String.<br>&nbsp;&nbsp;+ Tạo Index có tên `AlbumTitle-index` và thiết lập `AlbumTitle` làm Partition Key.<br>&nbsp;&nbsp;+ Cấu hình Projection Type là `ALL` để Index lưu trữ toàn bộ các thuộc tính của Item.<br>&nbsp;&nbsp;+ Thiết lập Provisioned Throughput cho Index theo cấu hình workshop.<br>- Sử dụng lệnh `query` kết hợp với tham số `--index-name AlbumTitle-index` để truy vấn dữ liệu theo AlbumTitle.<br>- So sánh cách thực hiện các thao tác DynamoDB thông qua AWS Management Console và AWS CloudShell.<br>- Tìm hiểu cách sử dụng AWS CLI để cấu hình thông tin xác thực phục vụ tích hợp với AWS SDK.<br>- **Thực hành:** Cấu hình AWS CLI và chuẩn bị môi trường Python SDK.<br>&nbsp;&nbsp;+ Kiểm tra phiên bản AWS CLI và thông tin cấu hình hiện tại.<br>&nbsp;&nbsp;+ Sử dụng `aws configure` để thiết lập Access Key ID, Secret Access Key, AWS Region và Output Format.<br>&nbsp;&nbsp;+ Kiểm tra cấu hình Profile nhằm bảo đảm AWS SDK có thể sử dụng thông tin xác thực tương ứng.<br>&nbsp;&nbsp;+ Chuẩn bị môi trường Python và cài đặt các thư viện cần thiết để làm việc với DynamoDB.<br>&nbsp;&nbsp;+ Tìm hiểu boto3 và cách khởi tạo DynamoDB Resource hoặc Client trong Python.<br>- Kiểm tra khả năng kết nối giữa Python SDK và dịch vụ Amazon DynamoDB trước khi triển khai các thao tác quản lý bảng và dữ liệu. | 08/12/2026 | 08/12/2026 | [Work with Amazon DynamoDB](https://000060.awsfcaj.com/) |
| 4 | - Tìm hiểu cách tích hợp Python với Amazon DynamoDB thông qua AWS SDK for Python (boto3).<br>- Tìm hiểu cách sử dụng DynamoDB Resource trong Python để tương tác với Table và thực hiện các thao tác quản lý dữ liệu.<br>- **Thực hành tạo DynamoDB Table bằng Python SDK:**<br>&nbsp;&nbsp;+ Tạo tệp `MoviesCreateTable.py`.<br>&nbsp;&nbsp;+ Sử dụng boto3 để tạo Table có tên `Movies`.<br>&nbsp;&nbsp;+ Thiết lập Partition Key là `year` với kiểu Number và Sort Key là `title` với kiểu String.<br>&nbsp;&nbsp;+ Kiểm tra trạng thái Table sau khi tạo.<br>- **Thực hành ghi dữ liệu:**<br>&nbsp;&nbsp;+ Tạo tệp `MoviesItemOps01.py`.<br>&nbsp;&nbsp;+ Sử dụng phương thức `put_item()` để thêm dữ liệu phim vào bảng Movies.<br>&nbsp;&nbsp;+ Tổ chức các thông tin phim thành các Attribute như `year`, `title` và `info`.<br>&nbsp;&nbsp;+ Tìm hiểu cách lưu các thuộc tính lồng nhau như `plot`, `rating` và các thông tin liên quan đến phim.<br>- **Thực hành đọc dữ liệu:**<br>&nbsp;&nbsp;+ Tạo tệp `MoviesItemOps02.py`.<br>&nbsp;&nbsp;+ Sử dụng phương thức `get_item()` để truy xuất một Item dựa trên `year` và `title`.<br>&nbsp;&nbsp;+ Sử dụng `ClientError` để xử lý các lỗi phát sinh trong quá trình truy xuất dữ liệu.<br>- **Thực hành cập nhật dữ liệu:**<br>&nbsp;&nbsp;+ Tạo tệp `MoviesItemOps03.py`.<br>&nbsp;&nbsp;+ Sử dụng phương thức `update_item()` để cập nhật thông tin phim.<br>&nbsp;&nbsp;+ Tìm hiểu cách cập nhật các thuộc tính trong cấu trúc dữ liệu lồng nhau và thay đổi thông tin theo điều kiện.<br>- **Thực hành xóa dữ liệu:**<br>&nbsp;&nbsp;+ Tạo tệp `MoviesItemOps04.py`.<br>&nbsp;&nbsp;+ Sử dụng phương thức `delete_item()` để xóa Item theo Primary Key.<br>&nbsp;&nbsp;+ Tìm hiểu cách kết hợp điều kiện để kiểm soát việc xóa dữ liệu.<br>- **Thực hành tải dữ liệu mẫu:**<br>&nbsp;&nbsp;+ Tải dữ liệu phim mẫu từ GitHub repository được cung cấp trong workshop.<br>&nbsp;&nbsp;+ Giải nén tệp `moviedata.json` và đặt vào thư mục làm việc.<br>&nbsp;&nbsp;+ Tạo tệp `MoviesLoadData.py` để đọc dữ liệu JSON và ghi các bản ghi vào bảng Movies bằng `put_item()`.<br>&nbsp;&nbsp;+ Sử dụng kiểu dữ liệu Decimal khi xử lý các giá trị số thực trong dữ liệu mẫu để tương thích với DynamoDB thông qua boto3.<br>- Kiểm tra kết quả tải dữ liệu và xác nhận các Item đã được lưu trữ trong bảng Movies.<br>- Tìm hiểu cách sử dụng Python SDK để quản lý dữ liệu theo quy trình Create, Read, Update và Delete (CRUD). | 09/12/2026 | 09/12/2026 | [Work with Amazon DynamoDB](https://000060.awsfcaj.com/) |
| 5 | - Tìm hiểu và thực hành các phương thức truy vấn dữ liệu nâng cao trong Amazon DynamoDB bằng Python SDK.<br>- **Thực hành Query:**<br>&nbsp;&nbsp;+ Tạo tệp `MoviesQuery01.py`.<br>&nbsp;&nbsp;+ Sử dụng phương thức `query()` để truy xuất các bộ phim phát hành trong năm 1985.<br>&nbsp;&nbsp;+ Sử dụng `KeyConditionExpression` kết hợp với Partition Key `year` để xác định điều kiện truy vấn.<br>&nbsp;&nbsp;+ Kiểm tra danh sách Item được trả về và đánh giá kết quả truy vấn.<br>- **Thực hành Scan:**<br>&nbsp;&nbsp;+ Tạo tệp `MoviesScan.py` theo hướng dẫn workshop.<br>&nbsp;&nbsp;+ Sử dụng phương thức `scan()` để đọc toàn bộ dữ liệu trong bảng Movies.<br>&nbsp;&nbsp;+ Tìm hiểu cách sử dụng `FilterExpression` nhằm lọc các bản ghi thỏa mãn điều kiện sau khi dữ liệu được quét.<br>&nbsp;&nbsp;+ Thực hành lọc các bộ phim thuộc thập niên 1950 từ dữ liệu mẫu.<br>&nbsp;&nbsp;+ So sánh Query và Scan về cách truy xuất dữ liệu, phạm vi đọc và hiệu quả sử dụng tài nguyên.<br>- Tìm hiểu cách xóa bảng Movies bằng Python SDK thông qua phương thức `delete()` và kiểm tra trạng thái sau khi xóa.<br>- Kiểm tra và xóa bảng Music được tạo trong phần thực hành bằng AWS Management Console hoặc AWS CloudShell.<br>- Tìm hiểu các điểm cần lưu ý khi sử dụng DynamoDB trong ứng dụng, đặc biệt là việc thiết kế Primary Key, lựa chọn Index, khả năng truy vấn và kiểm soát chi phí Read/Write Capacity.<br>- Tổng hợp kiến thức về DynamoDB và đối chiếu các phương thức thực hiện thao tác dữ liệu thông qua Console, CloudShell và Python SDK.<br>- Kiểm tra các tài nguyên và thông tin xác thực được tạo trong quá trình thực hành, thu hồi các Access Key không còn cần thiết và bảo đảm không để lại dữ liệu thử nghiệm ngoài dự kiến. | 10/12/2026 | 10/12/2026 | [Work with Amazon DynamoDB](https://000060.awsfcaj.com/) |
| 6 | - Tìm hiểu tổng quan về Amazon ElastiCache for Valkey và vai trò của dịch vụ trong việc lưu trữ dữ liệu trên bộ nhớ, giúp giảm thời gian truy xuất và cải thiện hiệu suất ứng dụng.<br>- Tìm hiểu Valkey, một engine mã nguồn mở tương thích với giao thức Redis OSS, được sử dụng trong Amazon ElastiCache.<br>- Phân biệt Node-based Cluster và Serverless Cache:<br>&nbsp;&nbsp;+ Node-based Cluster: Cần lựa chọn Node Type, số lượng Shard và Replica; phù hợp với tải tương đối ổn định và nhu cầu kiểm soát cấu hình chi tiết.<br>&nbsp;&nbsp;+ Serverless Cache: Tự động mở rộng theo dữ liệu và số lượng yêu cầu, không cần cấu hình trực tiếp Node Type, Shard hoặc Replica.<br>- **Thực hành:** Chuẩn bị môi trường triển khai ElastiCache for Valkey tại Region Asia Pacific (Sydney) `ap-southeast-2` theo hướng dẫn workshop.<br>&nbsp;&nbsp;+ Tạo Security Group `FCJ-ElastiCache-Client-SG` cho EC2 Client và Security Group `FCJ-ElastiCache-SG` cho ElastiCache Cluster.<br>&nbsp;&nbsp;+ Cấu hình Security Group của Cluster cho phép kết nối TCP Port 6379–6380 từ Security Group của EC2 Client.<br>&nbsp;&nbsp;+ Tạo IAM Role `FCJ-ElastiCacheClientRole` với EC2 là Trusted Entity.<br>&nbsp;&nbsp;+ Gán hai IAM Policies theo hướng dẫn workshop: `AmazonSSMManagedInstanceCore` và `AmazonElastiCacheFullAccess`.<br>&nbsp;&nbsp;+ Tạo EC2 Instance `FCJ-ElastiCache-Client` sử dụng Amazon Linux 2023 và gắn IAM Role đã chuẩn bị.<br>&nbsp;&nbsp;+ Kết nối đến EC2 Instance thông qua AWS Systems Manager Session Manager.<br>&nbsp;&nbsp;+ Chuẩn bị môi trường thực hành với `valkey-cli`, Python 3.12, boto3 và thư viện redis-py.<br>- **Thực hành cấu hình SNS và CloudWatch Logs:**<br>&nbsp;&nbsp;+ Tạo SNS Topic dạng Standard với tên `FCJ-ElastiCache-Events`.<br>&nbsp;&nbsp;+ Tạo Email Subscription và xác nhận Subscription thông qua email đăng ký.<br>&nbsp;&nbsp;+ Tạo CloudWatch Log Group `/elasticache/fcj-slow-log` để lưu trữ Slow Log của ElastiCache.<br>- **Thực hành tạo Subnet Group:**<br>&nbsp;&nbsp;+ Truy cập ElastiCache Console và tạo Subnet Group `fcj-subnet-group`.<br>&nbsp;&nbsp;+ Lựa chọn Default VPC tại Region Sydney.<br>&nbsp;&nbsp;+ Thêm ba Subnets thuộc ba Availability Zones `ap-southeast-2a`, `ap-southeast-2b` và `ap-southeast-2c`.<br>&nbsp;&nbsp;+ Kiểm tra Subnet Group sau khi tạo để chuẩn bị triển khai Cluster trên nhiều Availability Zones.<br>- **Thực hành tạo Cluster Mode Disabled:**<br>&nbsp;&nbsp;+ Tạo Cluster `fcj-cluster-disabled` sử dụng engine Valkey 9.1 và Node Type `cache.t4g.micro`.<br>&nbsp;&nbsp;+ Cấu hình một Primary Node và một Replica Node.<br>&nbsp;&nbsp;+ Bật Multi-AZ và Automatic Failover.<br>&nbsp;&nbsp;+ Sử dụng Subnet Group `fcj-subnet-group` và Security Group `FCJ-ElastiCache-SG`.<br>&nbsp;&nbsp;+ Bật mã hóa dữ liệu tại thời điểm lưu trữ và khi truyền tải (Encryption at Rest và Encryption in Transit/TLS).<br>&nbsp;&nbsp;+ Cấu hình SNS Topic để nhận thông báo sự kiện và CloudWatch Log Group để lưu trữ Slow Log.<br>&nbsp;&nbsp;+ Kiểm tra trạng thái Cluster và thông tin các Node sau khi triển khai.<br>- Tìm hiểu Cluster Mode Disabled với một Shard, trong đó Primary Node xử lý thao tác ghi và Replica Node hỗ trợ phục vụ đọc, đồng thời có thể được nâng cấp thành Primary khi xảy ra sự cố. | 11/12/2026 | 11/12/2026 | [Amazon ElastiCache for Valkey](https://000061.awsfcaj.com/) |

### Kết quả đạt được trong tuần 11:

- Nắm được tổng quan về Amazon DynamoDB và vai trò của dịch vụ trong việc xây dựng hệ thống cơ sở dữ liệu NoSQL trên AWS.

- Hiểu được ba thành phần dữ liệu cốt lõi của DynamoDB:
  - **Table:** Nơi lưu trữ tập hợp các Item.
  - **Item:** Đơn vị dữ liệu hoặc một bản ghi trong bảng.
  - **Attribute:** Các thuộc tính mô tả đặc điểm và giá trị của từng Item.

- Hiểu được cách thiết kế Primary Key trong DynamoDB:
  - **Partition Key:** Xác định cách phân vùng dữ liệu và là thành phần khóa chính bắt buộc.
  - **Composite Primary Key:** Kết hợp Partition Key và Sort Key, cho phép lưu trữ nhiều Item có cùng Partition Key nhưng khác Sort Key.
  - Nhận thức được tầm quan trọng của việc lựa chọn khóa chính phù hợp với các mẫu truy vấn của ứng dụng.

- Nắm được vai trò của Secondary Index trong việc hỗ trợ truy vấn dữ liệu theo những thuộc tính khác với Primary Key ban đầu, bao gồm Global Secondary Index (GSI) và Local Secondary Index (LSI).

- Hiểu được các nhóm kiểu dữ liệu được DynamoDB hỗ trợ:
  - **Scalar Types:** Number, String, Binary, Boolean và Null.
  - **Document Types:** List và Map.
  - **Set Types:** String Set, Number Set và Binary Set.

- Phân biệt được hai hình thức Read Consistency của DynamoDB:
  - **Eventually Consistent Reads:** Có thể trả về dữ liệu chưa phản ánh ngay thao tác ghi mới nhất, nhưng thường đáp ứng nhu cầu đọc với độ trễ và mức tiêu thụ năng lực thấp hơn.
  - **Strongly Consistent Reads:** Trả về dữ liệu mới nhất sau những thao tác ghi thành công trước đó, tuy nhiên có thể có độ trễ cao hơn và tiêu thụ gấp đôi Read Capacity so với Eventually Consistent Reads.
  - Hiểu rằng Global Secondary Index không hỗ trợ Strongly Consistent Reads.

- Nắm được hai chế độ Read/Write Capacity của DynamoDB:
  - **On-Demand Mode:** Tự động đáp ứng sự thay đổi của lưu lượng đọc và ghi, không cần lập kế hoạch dung lượng trước và tính phí dựa trên số lượng yêu cầu thực tế.
  - **Provisioned Mode:** Cho phép xác định số lượng yêu cầu đọc và ghi mỗi giây, phù hợp với tải có thể dự đoán và có thể kết hợp Auto Scaling để điều chỉnh dung lượng.

- Có kinh nghiệm thực hành tạo DynamoDB Table thông qua AWS Management Console, cụ thể:
  - Tạo bảng `Music`.
  - Thiết lập Partition Key là `Artist`.
  - Thiết lập Sort Key là `SongTitle`.
  - Tạo các Attribute bổ sung như `AlbumTitle` và `Awards`.
  - Kiểm tra cấu hình và trạng thái bảng sau khi tạo.

- Có kinh nghiệm thực hành ghi dữ liệu vào bảng Music, bao gồm:
  - Tạo Item có Artist là `No One You Know` và SongTitle là `Call Me Today`.
  - Tạo Item có Artist là `Acme Band` và SongTitle là `Happy Day`.
  - Tạo thêm Item có cùng Artist `Acme Band` nhưng SongTitle khác là `PartiQL Rocks`.
  - Hiểu được cách sử dụng Composite Primary Key để cho phép nhiều bản ghi có cùng Partition Key.

- Nắm được quy trình quản lý dữ liệu trên DynamoDB Console:
  - Sử dụng Explore items để xem dữ liệu trong bảng.
  - Tạo và ghi mới Item.
  - Đọc dữ liệu dựa trên Primary Key.
  - Cập nhật Attribute của Item.
  - Truy vấn dữ liệu theo khóa chính.
  - Kiểm tra kết quả sau mỗi thao tác.

- Có kinh nghiệm tạo Global Secondary Index có tên `AlbumTitle-index`, sử dụng `AlbumTitle` làm Partition Key, qua đó hiểu được cách hỗ trợ truy vấn dữ liệu theo nhiều thuộc tính khác nhau.

- Có kinh nghiệm thực hành sử dụng AWS CloudShell để quản lý DynamoDB thông qua AWS CLI, bao gồm:
  - Tạo Table bằng lệnh `create-table`.
  - Thêm Item bằng lệnh `put-item`.
  - Đọc Item bằng lệnh `get-item`.
  - Cập nhật Item bằng lệnh `update-item`.
  - Truy vấn dữ liệu bằng lệnh `query`.
  - Tạo Global Secondary Index bằng lệnh `update-table`.
  - Truy vấn Index bằng cách sử dụng tham số `--index-name`.

- Hiểu được cách tạo và truy vấn GSI thông qua AWS CLI, cụ thể:
  - Tạo Index `AlbumTitle-index`.
  - Thiết lập `AlbumTitle` làm Partition Key.
  - Sử dụng Projection Type `ALL`.
  - Sử dụng `aws dynamodb query` để tìm các Item có AlbumTitle tương ứng, chẳng hạn `Somewhat Famous`.

- Nắm được cách cấu hình AWS CLI và tích hợp với AWS SDK for Python thông qua các thông tin xác thực và AWS Region tương ứng.

- Có kinh nghiệm thực hành sử dụng boto3 để quản lý Amazon DynamoDB bằng Python, bao gồm:
  - Khởi tạo DynamoDB Resource trong Python.
  - Tạo bảng Movies với Partition Key `year` và Sort Key `title`.
  - Sử dụng các phương thức của boto3 để thực hiện các thao tác dữ liệu.
  - Tạo và tổ chức mã nguồn Python thành các tệp riêng biệt theo từng chức năng.

- Có kinh nghiệm thực hành các thao tác CRUD trên bảng Movies:
  - **Create:** Sử dụng `put_item()` để ghi dữ liệu phim vào bảng.
  - **Read:** Sử dụng `get_item()` để truy xuất một bản ghi theo `year` và `title`.
  - **Update:** Sử dụng `update_item()` để cập nhật thông tin phim và các thuộc tính liên quan.
  - **Delete:** Sử dụng `delete_item()` để xóa một bản ghi theo Primary Key.

- Hiểu được cách xử lý dữ liệu có cấu trúc lồng nhau trong DynamoDB, chẳng hạn nhóm các thuộc tính phim trong Attribute `info` với những trường như `plot`, `rating` và các thông tin khác.

- Có kinh nghiệm xử lý dữ liệu số thực thông qua kiểu Decimal khi làm việc với DynamoDB bằng boto3 nhằm bảo đảm khả năng tương thích kiểu dữ liệu.

- Có kinh nghiệm tải dữ liệu mẫu vào DynamoDB thông qua Python SDK:
  - Tải và giải nén tệp `moviedata.json`.
  - Viết chương trình `MoviesLoadData.py` để đọc dữ liệu JSON.
  - Sử dụng `put_item()` để lưu các bản ghi vào bảng Movies.
  - Kiểm tra dữ liệu sau quá trình tải.

- Nắm được cách sử dụng Query để truy xuất dữ liệu có điều kiện thông qua Partition Key, cụ thể là truy vấn các bộ phim được phát hành trong năm 1985 bằng phương thức `query()` và `KeyConditionExpression`.

- Hiểu được cách sử dụng Scan để đọc dữ liệu trên toàn bộ bảng và áp dụng `FilterExpression` nhằm lọc các Item phù hợp với điều kiện, chẳng hạn các bộ phim phát hành trong thập niên 1950.

- Phân biệt được Query và Scan:
  - **Query:** Truy xuất dữ liệu dựa trên giá trị Partition Key và các điều kiện liên quan, phù hợp với các mẫu truy vấn được thiết kế trước.
  - **Scan:** Quét toàn bộ bảng để đọc dữ liệu trước khi áp dụng điều kiện lọc, có thể tiêu thụ nhiều tài nguyên hơn khi bảng có nhiều Item.

- Có kinh nghiệm thực hành dọn dẹp dữ liệu và bảng DynamoDB sau khi hoàn thành bài học, bao gồm xóa bảng Music thông qua Console hoặc CloudShell và xóa bảng Movies bằng Python SDK.

- Nắm được tổng quan về Amazon ElastiCache for Valkey và vai trò của dịch vụ trong việc lưu trữ dữ liệu trên bộ nhớ nhằm giảm độ trễ truy cập và cải thiện hiệu suất ứng dụng.

- Hiểu được Valkey là engine mã nguồn mở tương thích với giao thức Redis OSS, đồng thời có thể sử dụng thư viện redis-py để kết nối và thao tác với dữ liệu.

- Phân biệt được Node-based Cluster và Serverless Cache:
  - **Node-based Cluster:** Cho phép tùy chỉnh Node Type, Shard và Replica, phù hợp với môi trường có tải tương đối ổn định và cần kiểm soát cấu hình chi tiết.
  - **Serverless Cache:** Tự động mở rộng theo lượng dữ liệu và số lượng yêu cầu, không cần quản lý trực tiếp Node Type, Shard hoặc Replica.

- Hiểu được vai trò của các thành phần trong kiến trúc ElastiCache:
  - Security Groups kiểm soát kết nối mạng đến Cluster.
  - IAM Role cấp quyền cho EC2 Client sử dụng AWS Systems Manager và gọi ElastiCache API.
  - EC2 Client cung cấp môi trường thực thi `valkey-cli`, AWS CLI và các Python Scripts.
  - Subnet Group xác định các Subnets được ElastiCache sử dụng để triển khai các Node.
  - SNS Topic nhận thông báo về các sự kiện liên quan đến Cluster.
  - CloudWatch Log Group lưu trữ Slow Log để phục vụ quá trình theo dõi và phân tích.

- Có kinh nghiệm thực hành tạo Security Groups cho EC2 Client và ElastiCache Cluster, cấu hình cho phép kết nối từ Client Security Group đến Cluster qua TCP Port 6379–6380.

- Có kinh nghiệm tạo IAM Role `FCJ-ElastiCacheClientRole` và gắn các IAM Policies theo hướng dẫn workshop, bao gồm:
  - `AmazonSSMManagedInstanceCore`.
  - `AmazonElastiCacheFullAccess`.

- Có kinh nghiệm triển khai EC2 Client `FCJ-ElastiCache-Client` sử dụng Amazon Linux 2023, kết nối bằng AWS Systems Manager Session Manager và chuẩn bị môi trường với `valkey-cli`, Python 3.12, boto3 và redis-py.

- Có kinh nghiệm tạo SNS Topic `FCJ-ElastiCache-Events`, xác nhận Email Subscription và tạo CloudWatch Log Group `/elasticache/fcj-slow-log` phục vụ giám sát Cluster.

- Hiểu được vai trò của Subnet Group trong việc phân bổ các Node của ElastiCache giữa nhiều Availability Zones khi sử dụng Multi-AZ.

- Nắm được cách tạo Subnet Group `fcj-subnet-group` từ ba Subnets thuộc các Availability Zones của Region Sydney, qua đó chuẩn bị hạ tầng mạng cho Cluster và Serverless Cache.

- Hiểu được đặc điểm của Cluster Mode Disabled:
  - Sử dụng một Shard với một Primary Node và một Replica Node theo cấu hình workshop.
  - Primary Node xử lý thao tác ghi dữ liệu.
  - Replica Node sao chép dữ liệu để hỗ trợ các thao tác đọc.
  - Multi-AZ và Automatic Failover hỗ trợ tăng khả năng sẵn sàng khi Primary Node gặp sự cố.
  - Dữ liệu được mã hóa khi lưu trữ và khi truyền tải thông qua TLS.

- Hiểu được đặc điểm của Cluster Mode Enabled, trong đó dữ liệu được phân bổ trên nhiều Shards thông qua 16.384 Hash Slots, cho phép mở rộng khả năng lưu trữ và xử lý bằng cách bổ sung Shards.

- Có kiến thức về cấu hình Cluster Mode Enabled theo workshop:
  - Tạo Cluster `fcj-cluster-enabled`.
  - Sử dụng Valkey 9.1 và Node Type `cache.t4g.micro`.
  - Cấu hình hai Shards.
  - Mỗi Shard có một Primary Node và một Replica Node.
  - Sử dụng Multi-AZ để hỗ trợ phân bổ tài nguyên trên nhiều Availability Zones.

- Có kinh nghiệm kiểm tra và cấu hình Security Group cho ElastiCache Cluster nhằm bảo đảm chỉ các nguồn kết nối được cho phép mới có thể truy cập các cổng dịch vụ tương ứng.

- Nắm được cách kết nối đến ElastiCache thông qua Endpoint dạng DNS Name thay vì sử dụng địa chỉ IP trực tiếp, do địa chỉ IP của Node có thể thay đổi khi xảy ra Failover hoặc thay thế Node.

- Có kinh nghiệm sử dụng AWS CLI để truy xuất Primary Endpoint và Configuration Endpoint của các Cluster, phục vụ quá trình kết nối từ EC2 Client.

- Hiểu được sự khác biệt giữa Cluster Mode Disabled và Cluster Mode Enabled trong cách phân bổ dữ liệu, quản lý Shard và lựa chọn Endpoint kết nối.

- Có kinh nghiệm thực hành tạo Serverless Cache `fcj-serverless`, sử dụng Valkey và cấu hình kết nối thông qua Default VPC cùng ba Subnets thuộc các Availability Zones của Region Sydney.

- Hiểu được đặc điểm của ElastiCache Serverless:
  - Tự động mở rộng theo dữ liệu và lưu lượng yêu cầu.
  - Hoạt động trên nhiều Availability Zones.
  - Sử dụng TLS cho kết nối.
  - Tính phí dựa trên dung lượng dữ liệu lưu trữ và ECPUs thay vì tính phí cố định theo từng Node.

- Nắm được cách sử dụng Amazon SNS để nhận các thông báo sự kiện của ElastiCache, bao gồm quá trình tạo Cluster, Failover và các sự kiện bảo trì.

- Có kinh nghiệm thực hành kiểm tra Automatic Failover bằng cách kích hoạt Failover trên Primary Node của Cluster `fcj-cluster-disabled`, theo dõi quá trình Replica Node được nâng cấp thành Primary và kiểm tra email thông báo từ SNS Topic `FCJ-ElastiCache-Events`.

- Hiểu được vai trò của Slow Log trong việc theo dõi các lệnh có thời gian thực thi kéo dài, hỗ trợ phân tích hiệu suất và phát hiện những thao tác có khả năng ảnh hưởng đến thời gian phản hồi của hệ thống.

- Hiểu được vai trò của Role-Based Access Control (RBAC) trong quản lý quyền truy cập ElastiCache, cho phép tạo User, xác định Access String và nhóm các User vào User Group để gắn với Cluster.

- Có kinh nghiệm thực hành sử dụng boto3 để tạo User và User Group:
  - Tạo User Group `fcj-user-group`.
  - Tạo User `fcj-default-user` và `fcj-app-user`.
  - Thiết lập Access String cho từng User theo yêu cầu của workshop.
  - Theo dõi trạng thái User Group cho đến khi chuyển sang Active.
  - Hiểu được cách sử dụng User Group để quản lý quyền truy cập của ứng dụng đến ElastiCache.

- Có kinh nghiệm tạo Cluster `fcj-cluster-rbac` bằng boto3, tích hợp User Group đã tạo và bật mã hóa dữ liệu trong quá trình truyền tải cũng như khi lưu trữ.

- Hiểu được cách kiểm tra RBAC thông qua `valkey-cli`, bao gồm:
  - Kiểm tra kết nối khi chưa xác thực.
  - Sử dụng thông tin User `fcj-app-user` để xác thực.
  - Sử dụng lệnh `ACL WHOAMI` nhằm xác định User đang sử dụng cho phiên kết nối.

- Có kinh nghiệm sử dụng boto3 và redis-py để kết nối đến ElastiCache Cluster thông qua TLS và thực hiện các thao tác đọc/ghi dữ liệu với Valkey.

- Có kinh nghiệm thực hành bốn nhóm dữ liệu và chức năng phổ biến của Valkey:
  - **Strings:** Ghi và đọc dữ liệu bằng `SET` và `GET`, thiết lập thời gian hết hạn bằng TTL, kiểm tra thời gian còn lại bằng `TTL` và cập nhật bộ đếm bằng `INCR`.
  - **Hashes:** Lưu trữ nhiều cặp Field–Value trong cùng một Key, sử dụng `HSET`, `HGETALL`, `HGET` và `HKEYS` để ghi, đọc và cập nhật dữ liệu.
  - **Publish/Subscribe:** Thực hành mô hình Publisher gửi thông điệp đến Channel và Subscriber nhận thông điệp theo thời gian thực, đồng thời hiểu rằng thông điệp Pub/Sub không được lưu trữ để các Subscriber truy xuất lại sau khi kết nối muộn.
  - **Streams:** Ghi dữ liệu theo dạng luồng sự kiện, tạo Consumer Group và nhiều Worker để xử lý thông điệp, sử dụng `XACK` để xác nhận các bản ghi đã xử lý.

- Phân biệt được Pub/Sub và Streams, trong đó Pub/Sub phù hợp với mô hình truyền thông điệp tức thời, còn Streams lưu trữ các thông điệp để phục vụ xử lý sau và hỗ trợ Consumer Groups.

- Nhận thức được tầm quan trọng của việc bảo mật thông tin xác thực và quyền truy cập vào ElastiCache, đặc biệt là không lưu mật khẩu trực tiếp trong mã nguồn của ứng dụng thực tế; nên sử dụng AWS Secrets Manager hoặc cơ chế xác thực phù hợp.

- Có kiến thức và kinh nghiệm thực hành dọn dẹp tài nguyên ElastiCache sau khi hoàn thành workshop, bao gồm:
  - Xóa các Replication Groups `fcj-cluster-disabled`, `fcj-cluster-enabled` và `fcj-cluster-rbac`.
  - Xóa Serverless Cache `fcj-serverless`.
  - Xóa User Group `fcj-user-group` và các User liên quan.
  - Xóa Subnet Group `fcj-subnet-group`.
  - Terminate EC2 Client `FCJ-ElastiCache-Client`.
  - Xóa Security Groups theo đúng thứ tự phụ thuộc giữa các nhóm.
  - Xóa IAM Role `FCJ-ElastiCacheClientRole`.
  - Xóa SNS Topic `FCJ-ElastiCache-Events`, Email Subscription liên quan và CloudWatch Log Group `/elasticache/fcj-slow-log`.

- Nhận thức được tầm quan trọng của việc kiểm soát chi phí đối với ElastiCache, đặc biệt là các Node-based Cluster, Serverless Cache và EC2 Client cần được xóa hoặc dừng đúng thời điểm sau khi hoàn thành thực hành.