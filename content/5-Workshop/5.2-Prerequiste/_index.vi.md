---
title: "Điều kiện tiên quyết và chuẩn bị môi trường"
date: 2026-12-20
weight: 20
chapter: false
pre: " <b> 5.2. </b> "
---

# 5.2. Điều kiện tiên quyết và chuẩn bị môi trường

Trước khi tiến hành kiểm tra và triển khai các thành phần của Offboarding Gatekeeper-Lite trên AWS, cần chuẩn bị tài khoản AWS, các công cụ phát triển, môi trường thực thi và mã nguồn dự án. Việc chuẩn bị đầy đủ các điều kiện này giúp quá trình cấu hình, kiểm thử và triển khai được thực hiện thống nhất, hạn chế các lỗi phát sinh do thiếu công cụ, thư viện hoặc cấu hình môi trường không phù hợp.

Workshop được thực hiện trên hệ điều hành Windows, sử dụng Visual Studio Code làm môi trường phát triển và PowerShell để thực hiện các thao tác kiểm tra, cài đặt và tương tác với AWS thông qua AWS CLI. Mã nguồn dự án được lưu trữ trên máy tính cá nhân tại thư mục `C:\Users\PC\GitHub\offboarding-gatekeeper`.

Các dịch vụ AWS được sử dụng trong dự án triển khai tại Region Asia Pacific (Singapore), có mã `ap-southeast-1`. Danh tính AWS được sử dụng trong quá trình triển khai cần được xác minh trước khi thực hiện các thao tác thay đổi tài nguyên.

## 5.2.1. Chuẩn bị tài khoản và môi trường AWS

### a. Yêu cầu đối với tài khoản AWS

Người thực hiện cần có một tài khoản AWS đang hoạt động và được cấp quyền phù hợp để kiểm tra, cấu hình và triển khai các tài nguyên thuộc phạm vi dự án.

Trong môi trường Offboarding Gatekeeper-Lite, IAM User được sử dụng cho các thao tác triển khai là `sam-deployer`. AWS CLI sử dụng named profile có tên `offboarding-deployer` để xác định danh tính khi thực hiện các lệnh tương tác với AWS.

Thông tin môi trường tham chiếu:

| Thuộc tính | Giá trị |
|---|---|
| Cloud Provider | Amazon Web Services (AWS) |
| AWS Region | Asia Pacific (Singapore) |
| Region Code | `ap-southeast-1` |
| IAM User sử dụng triển khai | `sam-deployer` |
| AWS CLI Profile | `offboarding-deployer` |
| Hệ điều hành phát triển | Windows |
| Công cụ dòng lệnh | PowerShell |
| Môi trường chỉnh sửa mã nguồn | Visual Studio Code |

Tài khoản AWS cần có quyền phù hợp với các thao tác được thực hiện trong Workshop. Tùy theo phạm vi triển khai, các quyền cần thiết bao gồm:

- **Amazon DynamoDB:** Cho phép xem thông tin bảng, khóa chính, Global Secondary Index và các bản ghi phục vụ kiểm tra.
- **Amazon Cognito:** Cho phép xem User Pool, App Client, nhóm người dùng và tài khoản thử nghiệm.
- **AWS Lambda:** Cho phép xem cấu hình, trạng thái và nhật ký hoạt động của các Lambda Function.
- **Amazon API Gateway:** Cho phép kiểm tra HTTP API, Routes, JWT Authorizer, Integration và Stage.
- **Amazon SNS:** Cho phép kiểm tra Topic, Subscription và trạng thái đăng ký nhận email.
- **Amazon EventBridge Scheduler:** Cho phép kiểm tra lịch chạy, Target và trạng thái Schedule.
- **AWS IAM:** Cho phép xem các IAM Role, Policy và Trust relationships liên quan.
- **Amazon CloudWatch:** Cho phép xem Log Groups, Log Streams và các chỉ số hoạt động.
- **AWS CloudFormation:** Cho phép kiểm tra Stack, tài nguyên và trạng thái triển khai.
- **AWS SAM:** Cho phép thực hiện các thao tác build và triển khai trong phạm vi quyền được cấp.

Đối với các thao tác đăng nhập AWS CLI bằng lệnh `aws login`, danh tính IAM cần được cấp quyền phù hợp cho phương thức đăng nhập này. Theo hướng dẫn AWS, có thể sử dụng policy quản lý `SignInLocalDevelopmentAccess` cho IAM user, role hoặc group theo phạm vi cần thiết.

Trong dự án, cần phân biệt quyền của danh tính triển khai với quyền thực thi của các dịch vụ. IAM User `sam-deployer` được sử dụng bởi người thực hiện để thao tác với AWS, trong khi Lambda Execution Role và EventBridge Scheduler Execution Role đảm nhiệm quyền truy cập giữa các thành phần trong hệ thống.

Không nên sử dụng tài khoản root cho các thao tác triển khai thường xuyên hoặc cấp quyền quản trị toàn bộ tài khoản cho các Lambda Function và Scheduler. Các quyền cần được giới hạn theo tài nguyên và chức năng thực tế.

### b. Chọn AWS Region

Các tài nguyên AWS của Offboarding Gatekeeper-Lite được triển khai tại Region **Asia Pacific (Singapore)** với mã:

`ap-southeast-1`

Việc sử dụng thống nhất Region giúp người thực hiện truy cập đúng các tài nguyên đã triển khai, tránh nhầm lẫn giữa những tài nguyên có tên tương tự nhưng thuộc các khu vực AWS khác nhau.

Các bước thực hiện:

**Bước 1.** Mở trình duyệt và truy cập AWS Management Console:

https://console.aws.amazon.com/

**Bước 2.** Đăng nhập bằng tài khoản AWS được cấp quyền.

**Bước 3.** Sau khi đăng nhập thành công, quan sát khu vực lựa chọn Region ở góc trên bên phải giao diện AWS Console.

**Bước 4.** Nhấn vào tên Region hiện tại để mở danh sách các khu vực AWS.

**Bước 5.** Chọn **Asia Pacific (Singapore)**.

**Bước 6.** Kiểm tra thanh điều hướng hiển thị đúng Region vừa lựa chọn.

**Bước 7.** Khi truy cập các dịch vụ như DynamoDB, Lambda, API Gateway, SNS và EventBridge Scheduler, tiếp tục kiểm tra Region ở góc trên bên phải để bảo đảm đang thao tác trong cùng khu vực.

**Ảnh minh chứng:**

![AWS Management Console tại Region Singapore](../../../images/AWSManagementConsole.png)

*Hình 5.2.1. AWS Management Console được truy cập tại Region Asia Pacific (Singapore).*

## 5.2.2. Chuẩn bị và cài đặt các công cụ phát triển

### a. Danh sách công cụ sử dụng

Để phát triển, kiểm thử và triển khai Offboarding Gatekeeper-Lite, cần chuẩn bị các công cụ sau:

| STT | Công cụ | Vai trò trong dự án |
|---|---|---|
| 1 | Python 3.12 | Môi trường thực thi mã Backend và các hàm AWS Lambda. |
| 2 | Node.js | Môi trường thực thi ứng dụng Frontend React/Vite. |
| 3 | npm | Quản lý và cài đặt thư viện phụ thuộc của Frontend. |
| 4 | AWS CLI 2.x | Tương tác và kiểm tra các dịch vụ AWS thông qua dòng lệnh. |
| 5 | AWS SAM CLI | Kiểm tra template, build và triển khai các thành phần serverless. |
| 6 | Git | Quản lý mã nguồn, theo dõi nhánh và lịch sử thay đổi. |
| 7 | Visual Studio Code | Môi trường chỉnh sửa và quản lý mã nguồn. |
| 8 | PowerShell | Thực hiện các lệnh cài đặt, kiểm tra và triển khai trên Windows. |
| 9 | Docker Desktop | Công cụ hỗ trợ tùy chọn khi cần build bằng container hoặc chạy thử Lambda bằng SAM local. |

Trong đó, Python, Node.js, npm, AWS CLI, AWS SAM CLI và Git là các công cụ cần được kiểm tra trước khi tiếp tục thực hiện Workshop. Docker Desktop không phải điều kiện bắt buộc đối với lệnh `sam build` đang sử dụng PythonPipBuilder trong môi trường dự án; công cụ này chỉ cần thiết khi thực hiện những thao tác yêu cầu môi trường container.

### b. Cài đặt Python

Python được sử dụng để phát triển Backend và các hàm AWS Lambda của hệ thống. Dự án sử dụng Python 3.12 để đồng bộ với Runtime được cấu hình cho các Lambda Function.

Các bước thực hiện:

**Bước 1.** Truy cập trang tải Python chính thức:

https://www.python.org/downloads/

**Bước 2.** Chọn phiên bản Python 3.12 phù hợp với hệ điều hành Windows.

**Bước 3.** Tải bộ cài đặt và khởi chạy tệp cài đặt.

**Bước 4.** Trong quá trình cài đặt, đánh dấu tùy chọn **Add Python to PATH** nếu trình cài đặt cung cấp tùy chọn này.

**Bước 5.** Hoàn thành quá trình cài đặt.

**Bước 6.** Mở PowerShell mới và kiểm tra phiên bản Python:

```powershell
python --version
```

**Bước 7.** Kiểm tra đường dẫn Python đang được sử dụng:

```powershell
where.exe python
```

Kết quả kiểm tra của môi trường dự án đã ghi nhận Python phiên bản `3.12.5`. Khi môi trường ảo được kích hoạt, đường dẫn Python đầu tiên cần trỏ đến:

```text
C:\Users\PC\GitHub\offboarding-gatekeeper\.venv\Scripts\python.exe
```

Kết quả này cho thấy các lệnh Python trong phiên làm việc đang sử dụng trình thông dịch bên trong môi trường ảo của dự án.

**Ảnh minh chứng:**

![Kiểm tra phiên bản Python và môi trường ảo](../../../images/Moitruongpythonvamoitruongao.png)

*Hình 5.2.2. Kiểm tra phiên bản Python 3.12.5 và đường dẫn trình thông dịch trên Windows.*

### c. Cài đặt Node.js và npm

Node.js cung cấp môi trường thực thi JavaScript, trong khi npm được sử dụng để quản lý và cài đặt các thư viện phụ thuộc của ứng dụng React/Vite.

Các bước thực hiện:

**Bước 1.** Truy cập trang chính thức:

https://nodejs.org/

**Bước 2.** Tải phiên bản Node.js LTS tương thích với dự án.

**Bước 3.** Chạy bộ cài đặt trên Windows và hoàn thành các bước theo hướng dẫn.

**Bước 4.** Mở một cửa sổ PowerShell mới để hệ thống nhận các biến môi trường sau khi cài đặt.

**Bước 5.** Kiểm tra phiên bản Node.js:

```powershell
node --version
```

**Bước 6.** Kiểm tra phiên bản npm:

```powershell
npm --version
```

Nếu cả hai lệnh đều trả về phiên bản, môi trường Node.js và npm đã sẵn sàng cho quá trình cài đặt thư viện Frontend.

Phiên bản cụ thể của Node.js và npm cần được ghi nhận theo kết quả thực tế trên máy tính sử dụng để thực hiện Workshop, không tự điền phiên bản khi chưa kiểm tra.

### d. Cài đặt AWS CLI

AWS Command Line Interface (AWS CLI) cho phép người thực hiện tương tác với các dịch vụ AWS thông qua dòng lệnh. Công cụ được sử dụng để xác minh danh tính, kiểm tra tài nguyên và thực hiện các thao tác triển khai trong dự án.

Các bước thực hiện:

**Bước 1.** Truy cập tài liệu cài đặt AWS CLI chính thức:

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

**Bước 2.** Chọn hướng dẫn cài đặt dành cho hệ điều hành Windows.

**Bước 3.** Tải bộ cài AWS CLI phiên bản 2.

**Bước 4.** Chạy bộ cài đặt và hoàn tất quá trình cài đặt.

**Bước 5.** Mở PowerShell mới.

**Bước 6.** Kiểm tra phiên bản AWS CLI:

```powershell
aws --version
```

Kết quả sẽ hiển thị phiên bản AWS CLI, phiên bản Python nội bộ và hệ điều hành tương ứng.

Để sử dụng lệnh `aws login` trong môi trường dự án, AWS CLI cần có phiên bản từ 2.32.0 trở lên. Sau khi kiểm tra, cần ghi nhận phiên bản thực tế hiển thị trên máy tính.

### e. Cài đặt AWS SAM CLI

AWS Serverless Application Model Command Line Interface (AWS SAM CLI) được sử dụng để kiểm tra, xây dựng và triển khai ứng dụng serverless.

Trong Offboarding Gatekeeper-Lite, AWS SAM được sử dụng để kiểm tra template, build mã nguồn Lambda và triển khai thành phần Sweeper thông qua CloudFormation Stack riêng.

Các bước thực hiện:

**Bước 1.** Truy cập tài liệu cài đặt chính thức:

https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html

**Bước 2.** Chọn hướng dẫn cài đặt cho hệ điều hành Windows.

**Bước 3.** Tải bộ cài AWS SAM CLI theo hướng dẫn chính thức.

**Bước 4.** Chạy bộ cài đặt và hoàn thành quá trình cài đặt.

**Bước 5.** Mở PowerShell mới.

**Bước 6.** Kiểm tra phiên bản:

```powershell
sam --version
```

Môi trường dự án đã ghi nhận AWS SAM CLI phiên bản `1.174.1`. Cần kiểm tra lại bằng lệnh trên khi thực hiện Workshop để bảo đảm ảnh minh chứng phản ánh đúng phiên bản đang sử dụng.

### f. Cài đặt Git và Visual Studio Code

Git được sử dụng để quản lý mã nguồn, kiểm tra trạng thái thay đổi và theo dõi lịch sử phát triển của dự án.

Visual Studio Code được sử dụng làm môi trường chỉnh sửa mã Python, JavaScript, YAML và các tệp cấu hình triển khai.

**Bước 1.** Truy cập trang tải Git:

https://git-scm.com/downloads

**Bước 2.** Chọn phiên bản dành cho Windows và hoàn tất cài đặt.

**Bước 3.** Truy cập trang tải Visual Studio Code:

https://code.visualstudio.com/

**Bước 4.** Tải và cài đặt Visual Studio Code.

**Bước 5.** Mở PowerShell và kiểm tra phiên bản Git:

```powershell
git --version
```

**Bước 6.** Kiểm tra VS Code nếu lệnh đã được thêm vào PATH:

```powershell
code --version
```

Nếu lệnh `code --version` chưa được nhận diện, có thể mở Visual Studio Code trực tiếp từ Start Menu hoặc Windows Search.

## 5.2.3. Kiểm tra phiên bản các công cụ phát triển

Sau khi cài đặt hoặc xác nhận các công cụ đã có trên máy tính, cần thực hiện kiểm tra tổng thể để bảo đảm các chương trình có thể được gọi từ PowerShell.

Các bước thực hiện:

**Bước 1.** Mở PowerShell hoặc Terminal trong Visual Studio Code.

**Bước 2.** Kiểm tra Python:

```powershell
python --version
```

**Bước 3.** Kiểm tra Node.js:

```powershell
node --version
```

**Bước 4.** Kiểm tra npm:

```powershell
npm --version
```

**Bước 5.** Kiểm tra AWS CLI:

```powershell
aws --version
```

**Bước 6.** Kiểm tra AWS SAM CLI:

```powershell
sam --version
```

**Bước 7.** Kiểm tra Git:

```powershell
git --version
```


Để thuận tiện cho việc chụp ảnh minh chứng, có thể thực hiện các lệnh kiểm tra phiên bản liên tiếp trong cùng một cửa sổ PowerShell. Khi chụp, cần bảo đảm tất cả lệnh và kết quả đều hiển thị rõ ràng.

Các phiên bản tham chiếu đã được ghi nhận trong quá trình chuẩn bị dự án:

| Công cụ | Phiên bản hoặc trạng thái tham chiếu |
|---|---|
| Python | `3.12.5` |
| AWS SAM CLI | `1.174.1` |
| AWS CLI | Cần ghi nhận bằng `aws --version` tại thời điểm chụp ảnh. |
| Node.js | Cần ghi nhận bằng `node --version`. |
| npm | Cần ghi nhận bằng `npm --version`. |
| Git | Cần ghi nhận bằng `git --version`. |

**Ảnh minh chứng:**

![Kiểm tra phiên bản các công cụ phát triển](../../../images/tool-versions.png)

*Hình 5.2.3. Kết quả kiểm tra phiên bản Python, Node.js, npm, AWS CLI, AWS SAM CLI và Git trên Windows.*

## 5.2.4. Chuẩn bị môi trường ảo Python

### a. Mục đích sử dụng môi trường ảo

Trong quá trình phát triển Backend bằng Python, môi trường ảo (Virtual Environment) được sử dụng để tách biệt các thư viện của dự án với các thư viện Python được cài đặt trên hệ thống.

Offboarding Gatekeeper-Lite sử dụng thư mục `.venv` để lưu trữ trình thông dịch và các thư viện phụ thuộc dành riêng cho dự án. Việc sử dụng môi trường ảo giúp hạn chế xung đột phiên bản giữa các thư viện và hỗ trợ quá trình phát triển, kiểm thử nhất quán.

### b. Tạo môi trường ảo

Mở PowerShell tại thư mục gốc dự án:

```powershell
cd C:\Users\PC\GitHub\offboarding-gatekeeper
```

Nếu thư mục `.venv` chưa tồn tại, thực hiện:

```powershell
python -m venv .venv
```

Lệnh trên tạo môi trường ảo Python tại thư mục `.venv`.

Nếu môi trường ảo đã tồn tại và đang được sử dụng, không cần tạo lại để tránh thay đổi môi trường hiện tại.

### c. Kích hoạt môi trường ảo

**Bước 1.** Tại PowerShell, chạy:

```powershell
.\.venv\Scripts\Activate.ps1
```

**Bước 2.** Kiểm tra dấu hiệu kích hoạt môi trường ảo.

Sau khi kích hoạt thành công, tên môi trường thường xuất hiện ở đầu dòng lệnh:

```text
(.venv) C:\Users\PC\GitHub\offboarding-gatekeeper>
```

Nếu PowerShell từ chối chạy script do Execution Policy, có thể cho phép script trong phạm vi phiên hiện tại:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Sau đó kích hoạt lại môi trường:

```powershell
.\.venv\Scripts\Activate.ps1
```

Thiết lập `Process` chỉ áp dụng cho phiên PowerShell hiện tại, không thay đổi chính sách thực thi script vĩnh viễn trên máy tính.

### d. Kiểm tra Python trong môi trường ảo

Sau khi kích hoạt `.venv`, thực hiện:

```powershell
python --version
```

Tiếp tục kiểm tra đường dẫn:

```powershell
where.exe python
```

Kết quả cần thể hiện đường dẫn Python trong `.venv` nằm đầu tiên trong danh sách.

Ví dụ:

```text
C:\Users\PC\GitHub\offboarding-gatekeeper\.venv\Scripts\python.exe
C:\Program Files\Python312\python.exe
```

Điều này xác nhận các lệnh Python đang sử dụng trình thông dịch của môi trường ảo dự án.

### e. Cập nhật pip

pip là công cụ quản lý các gói thư viện Python. Để bảo đảm công cụ quản lý thư viện hoạt động với phiên bản phù hợp, thực hiện:

```powershell
python -m pip install --upgrade pip
```

Sau khi hoàn tất, kiểm tra phiên bản pip:

```powershell
python -m pip --version
```

Trong quá trình chuẩn bị môi trường đã ghi nhận pip được nâng cấp thành công từ phiên bản `24.2` lên `26.3`.

Việc cài đặt các thư viện phụ thuộc của dự án sẽ được trình bày cùng các bước kiểm thử và build ở mục tiếp theo, tránh lặp lại nội dung giữa các phần Workshop.

**Ảnh minh chứng:**

![Kích hoạt môi trường ảo và nâng cấp pip](../../../images/python-venv-pip.png)

*Hình 5.2.4. Kích hoạt môi trường ảo Python và nâng cấp pip trong dự án Offboarding Gatekeeper-Lite.*

## 5.2.5. Chuẩn bị và kiểm tra mã nguồn dự án

### a. Xác định thư mục mã nguồn

Mã nguồn Offboarding Gatekeeper-Lite được lưu trữ trên máy tính cá nhân tại:

```text
C:\Users\PC\GitHub\offboarding-gatekeeper
```

Thư mục này chứa mã nguồn Backend, Frontend, các thành phần xử lý nhắc nhở, bộ kiểm thử và các tệp cấu hình sử dụng trong quá trình triển khai.

Trong trường hợp mã nguồn đã có sẵn trên máy tính, người thực hiện có thể sử dụng trực tiếp thư mục hiện tại thay vì tải hoặc clone thêm một bản khác.

### b. Truy cập thư mục dự án

Thực hiện các bước sau:

**Bước 1.** Mở PowerShell.

**Bước 2.** Chuyển đến thư mục gốc dự án:

```powershell
cd C:\Users\PC\GitHub\offboarding-gatekeeper
```

**Bước 3.** Kiểm tra đường dẫn hiện tại:

```powershell
Get-Location
```

**Bước 4.** Liệt kê các tệp và thư mục:

```powershell
Get-ChildItem
```

**Bước 5.** Mở dự án bằng Visual Studio Code:

```powershell
code .
```

**Bước 6.** Trong Visual Studio Code, kiểm tra các thư mục và tệp chính của dự án.

### c. Kiểm tra cấu trúc mã nguồn

Các thành phần chính của dự án được tổ chức như sau:

| Thư mục/tệp | Chức năng |
|---|---|
| `src/api/` | Chứa mã nguồn xử lý các yêu cầu API và nghiệp vụ chính. |
| `src/sweeper/` | Chứa mã nguồn xử lý các nhiệm vụ nhắc nhở tự động. |
| `frontend/` | Chứa mã nguồn giao diện React/Vite. |
| `tests/` | Chứa các bộ kiểm thử của dự án. |
| `template.yaml` | Định nghĩa các tài nguyên và cấu hình triển khai bằng AWS SAM/CloudFormation. |
| `samconfig.toml` | Lưu cấu hình phục vụ quá trình triển khai AWS SAM. |
| `requirements.txt` | Danh sách thư viện Python cần thiết theo cấu hình dự án. |

Cách tổ chức này giúp tách biệt phần xử lý API, phần tự động hóa nhắc nhở, giao diện người dùng và các bộ kiểm thử, hỗ trợ quá trình phát triển cũng như bảo trì hệ thống.

### d. Kiểm tra trạng thái mã nguồn bằng Git

Git được sử dụng để quản lý mã nguồn và theo dõi các thay đổi trong quá trình phát triển.

**Bước 1.** Tại thư mục gốc dự án, chạy:

```powershell
git status --short
```

Lệnh này hiển thị những tệp đang được thêm, chỉnh sửa hoặc xóa nhưng chưa được commit.

**Bước 2.** Kiểm tra nhánh hiện tại:

```powershell
git branch --show-current
```

**Bước 3.** Kiểm tra commit gần nhất:

```powershell
git log -1 --oneline
```

**Bước 4.** Đối chiếu nhánh và commit với phiên bản mã nguồn được sử dụng trong quá trình thực hiện Workshop.

**Bước 5.** Trước khi triển khai, kiểm tra các thay đổi chưa được lưu để tránh vô tình sử dụng nhầm phiên bản mã nguồn.

Các lệnh trên giúp xác định trạng thái hiện tại của repository và hỗ trợ truy xuất phiên bản mã nguồn khi cần đối chiếu kết quả kiểm thử hoặc triển khai.

**Ảnh minh chứng:**

![Cấu trúc mã nguồn trong Visual Studio Code](../../../images/project-structure.png)

*Hình 5.2.5. Cấu trúc mã nguồn Offboarding Gatekeeper-Lite trong Visual Studio Code.*

![Kiểm tra trạng thái Git](../../../images/git-status.png)

*Hình 5.2.6. Kiểm tra nhánh và trạng thái mã nguồn bằng Git.*

## 5.2.6. Cấu hình và xác minh AWS CLI Profile

### a. Giới thiệu AWS CLI Profile

AWS CLI Profile cho phép lưu và lựa chọn danh tính AWS được sử dụng khi thực hiện các thao tác từ dòng lệnh.

Trong dự án, profile sử dụng để triển khai là:

```text
offboarding-deployer
```

Profile này được liên kết với danh tính IAM User `sam-deployer`. Việc sử dụng named profile giúp xác định rõ danh tính thực hiện các thao tác với AWS, hạn chế việc sử dụng nhầm thông tin xác thực từ một profile khác trên cùng máy tính.

Dự án sử dụng lệnh `aws login` để đăng nhập AWS CLI bằng phiên đăng nhập AWS Management Console. Phương thức này sử dụng thông tin xác thực tạm thời và hỗ trợ làm mới thông tin xác thực trong thời hạn phiên đăng nhập.

### b. Đăng nhập bằng IAM User

Trước khi đăng nhập, cần bảo đảm trình duyệt sử dụng đúng tài khoản IAM User `sam-deployer`, không sử dụng phiên đăng nhập root đang còn hiệu lực.

Các bước thực hiện:

**Bước 1.** Mở trình duyệt và kiểm tra phiên AWS Management Console đang đăng nhập.

**Bước 2.** Nếu trình duyệt đang sử dụng root user, thực hiện đăng xuất khỏi phiên root.

**Bước 3.** Truy cập AWS Management Console bằng tài khoản IAM User `sam-deployer`.

**Bước 4.** Hoàn thành phương thức xác thực được cấu hình cho tài khoản, bao gồm MFA nếu hệ thống yêu cầu.

**Bước 5.** Sau khi đăng nhập, kiểm tra danh tính trong AWS Console để bảo đảm đang sử dụng IAM User dự kiến.

Việc kiểm tra phiên đăng nhập trong trình duyệt là cần thiết vì lệnh `aws login` sử dụng danh tính AWS Console được lựa chọn trong quá trình xác thực. Nếu trình duyệt đang sử dụng phiên root, AWS CLI có thể nhận thông tin xác thực của root thay vì IAM User.

### c. Đăng nhập AWS CLI bằng named profile

**Bước 1.** Mở PowerShell hoặc Terminal trong Visual Studio Code.

**Bước 2.** Nếu profile `offboarding-deployer` đang lưu phiên đăng nhập cũ hoặc sai danh tính, đăng xuất phiên đó:

```powershell
aws logout --profile offboarding-deployer
```

Chỉ thực hiện bước này khi cần làm mới hoặc thay thế phiên đăng nhập đã lưu.

**Bước 3.** Đăng nhập AWS CLI bằng profile dành cho dự án:

```powershell
aws login --profile offboarding-deployer --region ap-southeast-1
```

**Bước 4.** Chờ AWS CLI mở trình duyệt để thực hiện xác thực.

**Bước 5.** Nếu trình duyệt yêu cầu xác nhận phiên đăng nhập hiện tại, kiểm tra danh tính trước khi tiếp tục. Không xác nhận nếu phiên đăng nhập đang thuộc root hoặc tài khoản AWS không đúng.

**Bước 6.** Hoàn tất quá trình đăng nhập bằng IAM User `sam-deployer`.

**Bước 7.** Quay lại PowerShell và kiểm tra lệnh hoàn tất mà không có lỗi.

Nếu đây là lần đầu tạo named profile, AWS CLI có thể yêu cầu cung cấp thêm thông tin Region hoặc tạo cấu hình cho profile. Trong trường hợp đó, sử dụng Region `ap-southeast-1`.

### d. Xác minh danh tính bằng AWS STS

Sau khi đăng nhập, cần kiểm tra danh tính thực tế mà AWS CLI đang sử dụng. Đây là bước quan trọng nhằm tránh thao tác trên tài khoản hoặc quyền truy cập không mong muốn.

**Bước 1.** Mở PowerShell.

**Bước 2.** Chạy lệnh:

```powershell
aws sts get-caller-identity --profile offboarding-deployer
```

**Bước 3.** Quan sát kết quả trả về.

AWS Security Token Service (STS) trả về thông tin nhận diện danh tính hiện tại, bao gồm:

| Trường | Ý nghĩa |
|---|---|
| `UserId` | Mã định danh của danh tính đang sử dụng. |
| `Account` | AWS Account ID. |
| `Arn` | Amazon Resource Name của danh tính hiện tại. |

**Bước 4.** Kiểm tra trường `Arn`.

Với cấu hình sử dụng IAM User `sam-deployer`, ARN cần thể hiện đúng người dùng IAM này. Ví dụ về định dạng:

```text
arn:aws:iam::<ACCOUNT_ID>:user/sam-deployer
```

Trong đó, `<ACCOUNT_ID>` là mã tài khoản AWS thực tế.

**Bước 5.** Nếu kết quả hiển thị ARN kết thúc bằng `:root`, không sử dụng kết quả đó làm minh chứng cho IAM User `sam-deployer`. Cần kiểm tra lại phiên đăng nhập trong trình duyệt và thực hiện xác thực bằng đúng IAM User trước khi tiếp tục các thao tác triển khai.

**Bước 6.** Sau khi xác nhận đúng danh tính, chụp ảnh kết quả STS để lưu làm minh chứng.

**Ảnh minh chứng:**

![AWS STS xác minh IAM User](../../../images/aws-identity.png)

*Hình 5.2.7. Xác minh danh tính IAM User sử dụng để tương tác với AWS thông qua AWS CLI.*

### e. Kiểm tra Region của AWS CLI Profile

Ngoài việc xác minh danh tính, cần kiểm tra Region được cấu hình cho profile để hạn chế tình trạng thao tác nhầm khu vực.

**Bước 1.** Mở PowerShell.

**Bước 2.** Chạy lệnh:

```powershell
aws configure get region --profile offboarding-deployer
```

**Bước 3.** Kiểm tra kết quả trả về:

```text
ap-southeast-1
```

**Bước 4.** Nếu profile chưa có Region mặc định, có thể chỉ định Region trực tiếp trong các lệnh AWS CLI bằng tham số:

```powershell
--region ap-southeast-1
```

**Bước 5.** Kiểm tra lại danh tính và Region theo cùng một profile trước khi thực hiện các thao tác tiếp theo.

Có thể kết hợp hai lệnh sau trong cùng phiên PowerShell:

```powershell
aws sts get-caller-identity --profile offboarding-deployer

aws configure get region --profile offboarding-deployer
```

Kết quả cần xác nhận đúng IAM User và Region Singapore.

**Ảnh minh chứng:**

![AWS CLI xác minh danh tính và Region](../../../images/aws-cli-profile.png)

*Hình 5.2.8. Xác minh danh tính IAM User và Region của AWS CLI Profile `offboarding-deployer`.*

## 5.2.7. Kiểm tra các điều kiện trước khi triển khai

Sau khi chuẩn bị các công cụ, mã nguồn và danh tính AWS, cần thực hiện kiểm tra tổng thể để bảo đảm môi trường đã sẵn sàng cho các bước tiếp theo.

Danh sách kiểm tra:

| STT | Nội dung kiểm tra | Lệnh/cách kiểm tra | Kết quả cần đạt |
|---|---|---|---|
| 1 | Python | `python --version` | Python 3.12 được cài đặt. |
| 2 | Node.js | `node --version` | Hiển thị phiên bản Node.js. |
| 3 | npm | `npm --version` | Hiển thị phiên bản npm. |
| 4 | AWS CLI | `aws --version` | AWS CLI phiên bản 2 được cài đặt. |
| 5 | AWS SAM CLI | `sam --version` | Hiển thị phiên bản SAM CLI. |
| 6 | Git | `git --version` | Hiển thị phiên bản Git. |
| 7 | Docker | `docker info` nếu có sử dụng | Docker Engine hoạt động khi cần dùng container. |
| 8 | Môi trường Python | Kiểm tra dấu nhắc `(.venv)` và `where.exe python` | Python đang sử dụng thuộc môi trường ảo dự án. |
| 9 | Mã nguồn | `Get-Location`, `Get-ChildItem` | Truy cập được thư mục dự án. |
| 10 | Git repository | `git status --short` | Xác định được trạng thái mã nguồn. |
| 11 | AWS CLI Profile | `aws sts get-caller-identity --profile offboarding-deployer` | Xác minh đúng IAM User `sam-deployer`. |
| 12 | AWS Region | `aws configure get region --profile offboarding-deployer` | Region là `ap-southeast-1`. |
| 13 | Quyền truy cập | Kiểm tra các thao tác thực tế theo quyền được cấp | Có đủ quyền trong phạm vi kiểm tra và triển khai. |

### Kết quả kiểm tra

Sau khi hoàn thành các bước chuẩn bị, môi trường phát triển trên Windows có các công cụ cần thiết để thao tác với mã nguồn Offboarding Gatekeeper-Lite và tương tác với tài khoản AWS.

Mã nguồn dự án được xác định tại thư mục `C:\Users\PC\GitHub\offboarding-gatekeeper`. Môi trường Python ảo được thiết lập tại thư mục `.venv`, sử dụng Python 3.12.5 và pip đã được nâng cấp thành công. AWS SAM CLI phiên bản 1.174.1 đã được kiểm tra trong quá trình chuẩn bị dự án.

Các công cụ Node.js, npm, AWS CLI và Git cần được kiểm tra bằng các lệnh tương ứng và lưu ảnh kết quả thực tế trước khi hoàn thiện báo cáo. Đối với AWS CLI, danh tính triển khai phải được xác minh bằng STS để bảo đảm sử dụng đúng IAM User `sam-deployer`, thay vì tài khoản root.

Các điều kiện này là cơ sở để tiếp tục kiểm tra cấu hình các tài nguyên AWS, chuẩn bị thư viện phụ thuộc, chạy kiểm thử mã nguồn, build bằng AWS SAM và triển khai thành phần nhắc nhở tự động trong những mục tiếp theo.

### Tài liệu tham khảo

- Python Documentation: https://www.python.org/downloads/
- Node.js: https://nodejs.org/
- AWS CLI Installation Guide: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
- AWS CLI Sign-in with Console Credentials: https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html
- AWS SAM CLI Installation Guide: https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html
- Git: https://git-scm.com/downloads
- Visual Studio Code: https://code.visualstudio.com/