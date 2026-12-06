---
title: "Event 2"
date: 2026-10-24 
weight: 1
chapter: false
pre: " <b> 4.2. </b> "
---

# Bài thu hoạch: First Cloud AI Journey – Weekly Meet Up 24/10

## 1. Tổng quan về sự kiện

### 1.1. Mục đích tổ chức

Sự kiện **First Cloud AI Journey: Weekly Meet Up 24/10** tập trung chia sẻ kiến thức, kinh nghiệm triển khai và các xu hướng ứng dụng Cloud Computing, Artificial Intelligence (AI) trong môi trường doanh nghiệp. Thay vì chỉ giới thiệu công nghệ ở mức lý thuyết, các diễn giả tập trung phân tích những bài toán thực tế mà đội ngũ kỹ sư đang gặp phải trong quá trình xây dựng, vận hành và bảo vệ hệ thống.

Nội dung sự kiện xoay quanh năm nhóm chủ đề chính:

- **Ứng dụng Voice AI trong giao tiếp và chăm sóc khách hàng:** Tìm hiểu cách xây dựng AI Voice Bot phục vụ phỏng vấn tuyển dụng và hệ thống Contact Center, từ xử lý âm thanh đầu vào, nhận diện lời nói, xử lý ngôn ngữ đến tổng hợp giọng nói đầu ra.
- **Quản lý tài nguyên trong môi trường AWS Multi-Account:** Tìm hiểu cách sử dụng AWS Resource Access Manager (AWS RAM) để chia sẻ tài nguyên giữa nhiều AWS Account, kết hợp AWS Organizations và các cơ chế phân quyền nhằm quản lý hạ tầng tập trung.
- **Tự động hóa kiểm tra an ninh bảo mật:** Tìm hiểu AWS Security Agent và cách ứng dụng AI để rà soát thiết kế hạ tầng, mã nguồn cũng như kiểm thử bảo mật ứng dụng.
- **Xây dựng hệ thống Agentic AI:** Khám phá Amazon Bedrock AgentCore, tập trung vào các thành phần Runtime, Memory, Gateway, Identity và Observability, qua đó tìm hiểu cách đưa AI Agent từ giai đoạn thử nghiệm lên môi trường Production.
- **Tự động hóa hoạt động phát triển phần mềm:** Tìm hiểu AWS Kiro và nội dung demo liên quan đến Autonomous Agent, tự động hóa Code Review, lập lịch công việc và tích hợp các công cụ bên ngoài.

Thông qua các chủ đề trên, sự kiện hướng đến mục tiêu giúp người tham gia hiểu rõ hơn cách kết hợp Cloud và AI để giải quyết các vấn đề cụ thể của doanh nghiệp, đồng thời định hướng kỹ năng cần thiết cho sinh viên và kỹ sư trẻ khi tham gia các dự án công nghệ thực tế.

### 1.2. Danh sách diễn giả

- **Anh Kiệt Trần:** Engineer tại Reai (RI), đơn vị đối tác chuyên xây dựng giải pháp Contact Center và tích hợp Voice AI.
- **Anh Long:** Cựu Admin FCJ (First Cloud Journey).
- **Anh Thịnh:** Kỹ sư bảo mật tại Steel Solution.
- **Anh Nguyễn Sơn An:** Leader AWS Student Community Group / AWS Student Hub tại HCMUT (Đại học Bách khoa TP.HCM), cựu Captain FCJ.
- **Anh Hiếu Nghị:** Leader Student Public, đại diện cộng đồng FCJ.
- **Anh Khoa:** Tech Lead tại Ngân hàng ACB.

## 2. Nội dung chuyên môn nổi bật

### 2.1. Xây dựng AI Voice Bot phỏng vấn và Contact Center
*Diễn giả: Anh Kiệt Trần – Reai*

**a. Bài toán thực tế và thách thức về độ trễ**

Voice AI là giải pháp ứng dụng trí tuệ nhân tạo để giao tiếp với con người thông qua giọng nói. Khác với chatbot văn bản, hệ thống Voice AI phải xử lý liên tục cả dữ liệu âm thanh đầu vào và đầu ra. Vì vậy, ngoài khả năng hiểu đúng nội dung, hệ thống còn phải phản hồi đủ nhanh để cuộc hội thoại không bị gián đoạn hoặc tạo cảm giác thiếu tự nhiên.

Trong phần trình bày, diễn giả nhấn mạnh rằng khoảng thời gian phản hồi trong giao tiếp giữa người với người có thể ở mức khoảng **200 ms**. Đây được xem là một mốc tham chiếu để hình dung yêu cầu về tốc độ của Voice AI. Tuy nhiên, hệ thống triển khai thực tế còn phải xử lý nhiều công đoạn như lọc tiếng ồn, nhận diện giọng nói, suy luận bằng mô hình ngôn ngữ và tổng hợp giọng nói. Do đó, tổng thời gian phản hồi có thể lớn hơn đáng kể.

Bài toán kỹ thuật đặt ra là phải cân bằng giữa ba yếu tố:

- **Tốc độ phản hồi:** Hệ thống cần nhận biết khi người dùng nói xong và phản hồi nhanh, đồng thời hạn chế thời gian chờ giữa các lượt hội thoại.
- **Độ chính xác:** Phải nhận diện đúng nội dung, đặc biệt với tiếng Việt, giọng địa phương, tên riêng, con số và thuật ngữ kỹ thuật.
- **Chất lượng hội thoại:** Giọng nói đầu ra cần dễ nghe, tự nhiên, đúng ngữ cảnh và có khả năng xử lý tình huống người dùng thay đổi chủ đề hoặc ngắt lời.

**b. Ba mô hình kiến trúc Voice AI được giới thiệu**

Trong phần trình bày, diễn giả phân biệt ba cách tiếp cận xây dựng Voice AI:

**Cascading Model – Mô hình xử lý theo từng tầng**

Đây là kiến trúc chia quá trình hội thoại thành ba thành phần độc lập:

1. **ASR/STT (Automatic Speech Recognition/Speech-to-Text):** Tiếp nhận âm thanh từ người dùng và chuyển lời nói thành văn bản.
2. **LLM (Large Language Model):** Phân tích nội dung văn bản, xác định ý định, xử lý ngữ cảnh và tạo câu trả lời.
3. **TTS (Text-to-Speech):** Chuyển câu trả lời dạng văn bản thành giọng nói để phát lại cho người dùng.

Luồng xử lý tổng quát:

`Audio đầu vào → ASR/STT → LLM → TTS → Audio đầu ra`

Ưu điểm lớn nhất của mô hình này là tính mô-đun. Đội ngũ phát triển có thể thay đổi hoặc tinh chỉnh từng thành phần mà không nhất thiết phải xây dựng lại toàn bộ hệ thống. Chẳng hạn, nếu hệ thống nhận diện chưa tốt giọng miền Nam hoặc các thuật ngữ kỹ thuật AWS, đội ngũ có thể tập trung cải thiện thành phần STT. Tương tự, nếu giọng đọc chưa tự nhiên hoặc đọc sai số tiền, có thể điều chỉnh TTS và quy trình chuẩn hóa văn bản.

Tuy nhiên, do các thành phần hoạt động nối tiếp, thời gian xử lý của từng tầng có thể cộng dồn. Nếu STT mất thời gian nhận diện, LLM mất thời gian tạo câu trả lời và TTS tiếp tục xử lý văn bản, người dùng sẽ phải chờ lâu hơn trước khi nghe được phản hồi.

**Speech-to-Speech Model – Mô hình xử lý trực tiếp từ giọng nói sang giọng nói**

Với cách tiếp cận này, hệ thống nhận âm thanh đầu vào và tạo âm thanh đầu ra trực tiếp, thay vì bắt buộc phải chuyển toàn bộ nội dung qua một chuỗi thành phần STT → LLM → TTS độc lập như mô hình Cascading.

Ưu điểm là có tiềm năng giảm độ trễ và duy trì các đặc điểm của hội thoại bằng giọng nói, chẳng hạn nhịp điệu, cách ngắt câu và sắc thái biểu đạt.

Tuy nhiên, theo nội dung được chia sẻ tại sự kiện, khả năng xử lý tiếng Việt và giải quyết các tác vụ phức tạp vẫn là những thách thức cần quan tâm. Khi triển khai trong doanh nghiệp, hệ thống không chỉ cần trả lời tự nhiên mà còn phải xử lý chính xác các yêu cầu nghiệp vụ, thông tin khách hàng và các câu hỏi có nhiều bước suy luận.

**Full Speech-to-Speech Model – Mô hình giọng nói kết hợp khả năng reasoning**

Mô hình thứ ba được diễn giả mô tả theo hướng một mô hình chính đảm nhận hội thoại âm thanh trực tiếp, đồng thời kết hợp với thành phần reasoning hoạt động phía sau để xử lý những yêu cầu phức tạp hơn.

Cách tiếp cận này hướng đến việc vừa duy trì tốc độ hội thoại, vừa nâng cao khả năng suy luận và xử lý tác vụ. Tuy nhiên, chất lượng thực tế còn phụ thuộc vào mô hình, ngôn ngữ được hỗ trợ, khả năng tích hợp công cụ và yêu cầu nghiệp vụ.

Cần lưu ý rằng ba tên gọi trên là cách phân loại được trình bày trong buổi chia sẻ; không nên xem đây là một hệ thống phân loại kiến trúc chuẩn duy nhất áp dụng cho mọi sản phẩm Voice AI.

**c. Luồng vận hành của hệ thống Voice AI thực tế**

Diễn giả giới thiệu một luồng xử lý cuộc gọi gồm nhiều thành phần phối hợp với nhau:

`Cuộc gọi → SIP Server → Media Server → Noise Canceller → VAD → STT → LLM → TTS → Người nghe`

Vai trò của từng thành phần như sau:

- **SIP Server:** Tiếp nhận và điều phối các hoạt động thiết lập, quản lý và kết thúc cuộc gọi trong hệ thống điện thoại.
- **Media Server:** Xử lý luồng âm thanh trong quá trình hội thoại. Theo kiến trúc được giới thiệu, thành phần này sử dụng WebRTC để truyền thông tin âm thanh theo thời gian thực.
- **Noise Canceller:** Giảm tiếng ồn từ môi trường xung quanh như tiếng xe cộ, tiếng người nói chuyện hoặc các âm thanh không mong muốn. Việc giảm nhiễu giúp cải thiện chất lượng tín hiệu đầu vào cho các bước nhận diện.
- **VAD (Voice Activity Detection):** Phát hiện thời điểm có giọng nói và những khoảng ngừng trong lời nói. Thành phần này giúp hệ thống xác định khi nào người dùng bắt đầu hoặc kết thúc một lượt phát biểu, từ đó hỗ trợ việc phân đoạn âm thanh và xử lý ngắt lời.
- **STT:** Chuyển nội dung giọng nói thành văn bản để các thành phần phía sau có thể phân tích.
- **LLM:** Tiếp nhận văn bản, xác định ý định, phân tích ngữ cảnh và tạo phản hồi phù hợp với mục tiêu cuộc hội thoại.
- **TTS:** Chuyển phản hồi của AI thành giọng nói để gửi lại cho người dùng.

Các thành phần trên phải phối hợp liên tục. Nếu VAD xác định sai thời điểm kết thúc câu nói, STT có thể nhận thiếu nội dung. Nếu STT nhận diện sai, LLM có thể hiểu sai yêu cầu. Nếu TTS đọc không tự nhiên hoặc đọc sai con số, trải nghiệm cuối cùng cũng bị ảnh hưởng.

Vì vậy, tối ưu Voice AI không chỉ là lựa chọn một mô hình LLM có khả năng xử lý ngôn ngữ tốt mà còn phải quan tâm đến toàn bộ chuỗi xử lý âm thanh và cách các thành phần phối hợp.

**d. Hạ tầng triển khai và tính sẵn sàng**

Để phục vụ hệ thống Voice AI trong môi trường doanh nghiệp, kiến trúc được giới thiệu sử dụng:

- **Multi-zone:** Triển khai hạ tầng trên nhiều Availability Zone nhằm tăng khả năng sẵn sàng và hạn chế việc toàn bộ hệ thống bị ảnh hưởng khi một khu vực hạ tầng gặp sự cố.
- **GPU Instances:** Cung cấp năng lực tính toán phù hợp cho các tác vụ xử lý AI có yêu cầu tài nguyên lớn.
- **AWS PrivateLink:** Hỗ trợ thiết lập kết nối riêng tư giữa các VPC hoặc dịch vụ được hỗ trợ mà không phải phụ thuộc vào việc truy cập công khai qua Internet.

Theo số liệu được chia sẻ tại sự kiện, độ trễ thực tế của hệ thống tại Việt Nam vào khoảng **1,8 giây** cho toàn bộ chu trình xử lý. Đây là số liệu được ghi nhận trong phần trình bày, không phải mức bảo đảm chung cho tất cả hệ thống Voice AI. Độ trễ thực tế có thể thay đổi theo mô hình sử dụng, hạ tầng, chất lượng đường truyền, độ dài câu nói và số lượng thành phần xử lý.

**e. Các trường hợp ứng dụng trong ngân hàng và tuyển dụng**

Voice AI được giới thiệu với hai nhóm ứng dụng chính:

- **Inbound Calls – Cuộc gọi đến:** Hệ thống tự động tiếp nhận và giải đáp các yêu cầu lặp lại của khách hàng như khóa thẻ, khóa ứng dụng hoặc tra cứu thông tin. Việc tự động hóa các tác vụ này giúp doanh nghiệp duy trì khả năng hỗ trợ 24/7 và giảm tải cho nhân viên tổng đài.
- **Outbound Calls – Cuộc gọi đi:** Hệ thống chủ động gọi cho khách hàng hoặc ứng viên để giới thiệu dịch vụ, thu thập thông tin và thực hiện các bước sơ tuyển ban đầu. Trong tuyển dụng, Voice AI có thể gọi cho số lượng lớn ứng viên, đặt câu hỏi theo kịch bản và ghi nhận câu trả lời để hỗ trợ bộ phận HR.

Theo số liệu được diễn giả trình bày:

- Hệ thống đạt khoảng **90% Intent Accuracy**, tức khả năng nhận diện đúng ý định của người gọi trong trường hợp được giới thiệu.
- Một trường hợp ứng dụng phỏng vấn tuyển dụng có **282 ứng viên**, với tỷ lệ bắt máy được ghi nhận là **62%**.

Các chỉ số này cho thấy tiềm năng ứng dụng Voice AI trong tự động hóa giao tiếp, nhưng khi đánh giá một hệ thống thực tế cần xác định thêm cách đo, tập dữ liệu, điều kiện thử nghiệm và tiêu chí thành công.

**f. Những vấn đề cần lưu ý khi triển khai Voice AI**

Qua phần chia sẻ, một số kinh nghiệm quan trọng được rút ra:

- **Tối ưu khả năng xử lý tiếng Việt:** Không nên mặc định các cấu hình hoặc tiêu chuẩn xử lý giọng nói tiếng Anh sẽ hoạt động tốt với tiếng Việt. Cần kiểm tra riêng khả năng nhận diện giọng vùng miền, cách phát âm, dấu câu, tên riêng và từ ngữ chuyên ngành.
- **Chuẩn hóa văn bản trước khi chuyển sang TTS:** Các dạng viết tắt, ký hiệu hoặc con số có thể khiến hệ thống phát âm không tự nhiên. Ví dụ, thay vì đưa nguyên văn `500k` cho TTS, có thể chuẩn hóa thành "năm trăm nghìn" để hệ thống đọc chính xác hơn.
- **Sử dụng Guardrails:** Nội dung do LLM tạo ra cần được kiểm tra trước khi chuyển thành giọng nói. Guardrails giúp hạn chế phản hồi không phù hợp, thông tin nhạy cảm hoặc nội dung vi phạm chính sách. Việc kiểm tra này đặc biệt quan trọng trong lĩnh vực ngân hàng và tuyển dụng.
- **Kiểm soát độ trễ toàn hệ thống:** Cần đo thời gian xử lý ở từng giai đoạn thay vì chỉ đo thời gian phản hồi cuối cùng. Điều này giúp xác định công đoạn đang gây chậm và có phương án tối ưu phù hợp.
- **Đánh giá chi phí trên mỗi cuộc gọi:** Theo ghi chép tại sự kiện, chi phí vận hành trung bình được nêu vào khoảng **3.000 VNĐ cho một cuộc gọi hoàn chỉnh**, bao gồm hạ tầng, token và hosting. Đây là con số tham khảo từ trường hợp được trình bày; chi phí thực tế cần tính lại theo thời lượng cuộc gọi, mô hình, số lượt xử lý và hạ tầng sử dụng.

**g. Demo thực tế: AI Voice Bot phỏng vấn Cloud AWS Engineer**

Trong phần demo, diễn giả mô phỏng một trợ lý AI tên Mai của công ty Mais Xanh thực hiện cuộc gọi phỏng vấn sơ tuyển cho vị trí **Cloud AWS Engineer**.

Hệ thống tự động thực hiện các bước:

1. Chào hỏi ứng viên và giới thiệu mục đích cuộc gọi.
2. Hỏi về kinh nghiệm làm việc với các dịch vụ AWS như S3, EC2 và EKS.
3. Đặt câu hỏi kỹ thuật liên quan đến kiến trúc VPC, trong đó ứng viên cần hiểu cách bố trí Load Balancer trong Public Subnet và Application, Database trong Private Subnet.
4. Trao đổi về chế độ trực on-call và khả năng đáp ứng yêu cầu công việc.
5. Ghi nhận mức lương mong muốn của ứng viên là 20 triệu đồng.
6. Thông báo về lịch phản hồi tiếp theo.

Phần demo cho thấy AI Voice Bot có thể thực hiện một quy trình trao đổi có cấu trúc, đặt câu hỏi theo kịch bản và ghi nhận thông tin từ ứng viên. Đây là hướng ứng dụng hữu ích đối với các bước sơ tuyển ban đầu, đặc biệt khi doanh nghiệp phải xử lý số lượng hồ sơ lớn.

Trong phần hỏi đáp, diễn giả cũng đề cập đến cách cải thiện khả năng nhận diện giọng địa phương thông qua việc bổ sung hoặc huấn luyện dữ liệu phù hợp, cũng như vai trò của WebRTC và VAD trong xử lý tiếng ồn và tình huống người dùng ngắt lời.

**Bài học rút ra từ chủ đề Voice AI:** Một hệ thống Voice AI tốt không chỉ cần mô hình ngôn ngữ thông minh mà phải có kiến trúc xử lý âm thanh phù hợp, khả năng nhận diện chính xác, phản hồi nhanh, kiểm soát nội dung và chi phí vận hành. Khi triển khai trong doanh nghiệp, cần đánh giá toàn bộ quy trình từ cuộc gọi đầu vào đến phản hồi âm thanh đầu ra.

### 2.2. Quản lý và chia sẻ tài nguyên AWS bằng AWS Resource Access Manager (AWS RAM)
*Diễn giả: Anh Long*

**a. Bài toán quản lý tài nguyên trong môi trường Multi-Account**

Trong doanh nghiệp, việc tổ chức hạ tầng AWS trên nhiều tài khoản giúp phân chia môi trường làm việc, giới hạn phạm vi ảnh hưởng và quản lý quyền truy cập tốt hơn. Chẳng hạn, doanh nghiệp có thể tách riêng tài khoản Infrastructure, Security, Development, Staging và Production.

Tuy nhiên, khi các tài khoản cần sử dụng chung một số tài nguyên như VPC, Subnet hoặc các tài nguyên mạng tập trung, việc tạo và quản lý bản sao ở từng tài khoản có thể làm tăng độ phức tạp. Điều này dẫn đến nguy cơ cấu hình không đồng nhất, khó kiểm soát thay đổi và phát sinh thêm chi phí quản trị.

**AWS Resource Access Manager (AWS RAM)** được giới thiệu như một giải pháp giúp chủ sở hữu chia sẻ những tài nguyên AWS được hỗ trợ với các tài khoản khác hoặc với các đơn vị trong AWS Organizations mà không cần tạo bản sao tài nguyên cho từng tài khoản.

**b. Quy trình chia sẻ tài nguyên bằng AWS RAM**

Quy trình được trình bày tại sự kiện có thể khái quát thành bốn bước:

**Bước 1 – Enable Sharing**

Nếu doanh nghiệp sử dụng AWS Organizations, cần bật chức năng chia sẻ tài nguyên với tổ chức để việc chia sẻ đến các tài khoản thành viên hoặc OU được thuận tiện hơn.

**Bước 2 – Attach Resources**

Chọn các tài nguyên thuộc quyền sở hữu của tài khoản hiện tại và được AWS RAM hỗ trợ chia sẻ. Ví dụ, tài khoản trung tâm có thể lựa chọn Subnet để chia sẻ cho các tài khoản thành viên.

**Bước 3 – Add Permissions**

Thiết lập quyền sử dụng tài nguyên thông qua cơ chế phân quyền của AWS RAM. Việc lựa chọn quyền cần dựa trên mục đích sử dụng và phạm vi trách nhiệm của tài khoản nhận tài nguyên.

**Bước 4 – Share**

Xác định đối tượng được nhận tài nguyên, chẳng hạn một AWS Account cụ thể, một Organizational Unit (OU) hoặc toàn bộ AWS Organization theo phạm vi được phép.

Sau khi hoàn thành, tài khoản nhận có thể truy cập và sử dụng tài nguyên được chia sẻ theo quyền đã cấp, nhưng không đồng nghĩa với việc tài khoản nhận trở thành chủ sở hữu tài nguyên.

**c. Kiểm soát quyền truy cập theo nguyên tắc Least Privilege**

Một nội dung quan trọng được nhấn mạnh là không nên chỉ dựa vào việc chia sẻ tài nguyên để quản lý toàn bộ quyền truy cập. Cần kết hợp nhiều lớp kiểm soát:

- **AWS RAM Permissions:** Xác định phạm vi thao tác mà bên nhận được phép thực hiện trên tài nguyên được chia sẻ.
- **IAM Policy:** Kiểm soát hành động mà IAM User hoặc IAM Role trong tài khoản nhận được thực hiện đối với tài nguyên.
- **Service Control Policies (SCP):** Thiết lập giới hạn quyền ở cấp AWS Organizations, giúp ngăn các hành động không được phép trong phạm vi áp dụng.

Ví dụ, một doanh nghiệp có thể chia sẻ Subnet từ tài khoản Infrastructure sang tài khoản Workload. Tuy nhiên, tài khoản Workload vẫn phải có IAM Policy phù hợp để sử dụng tài nguyên. Đồng thời, SCP có thể được sử dụng để hạn chế những thao tác quản trị không được phép theo chính sách chung của tổ chức.

Cần phân biệt rằng SCP chủ yếu đặt ra giới hạn quyền tối đa trong phạm vi áp dụng, không tự động cấp quyền truy cập. Người vận hành vẫn phải cấu hình IAM và quyền chia sẻ phù hợp.

**d. AZ ID và vấn đề phối hợp Availability Zone**

Một nội dung được lưu ý trong phần trình bày là **AZ ID (Availability Zone ID)**.

Trong AWS, tên Availability Zone như `ap-southeast-1a` có thể được ánh xạ khác nhau giữa các tài khoản ở những Region có cơ chế ánh xạ độc lập. Trong khi đó, AZ ID là mã định danh nhất quán cho cùng một Availability Zone vật lý giữa các tài khoản.

Điều này đặc biệt quan trọng khi chia sẻ tài nguyên mạng như Subnet qua AWS RAM. Các tài khoản cần xác định đúng Availability Zone vật lý thay vì chỉ dựa trên tên AZ hiển thị trong từng tài khoản.

Khi xây dựng hạ tầng bằng Terraform hoặc các công cụ IaC khác, việc sử dụng AZ ID phù hợp giúp phối hợp vị trí triển khai tài nguyên giữa các tài khoản và tránh nhầm lẫn về vùng hạ tầng.

Cần lưu ý: AZ ID giúp xác định vị trí Availability Zone nhất quán, nhưng không thể xem đây là cơ chế tự động loại bỏ mọi chi phí Data Transfer. Chi phí truyền dữ liệu còn phụ thuộc vào kiến trúc, loại tài nguyên và hướng truyền dữ liệu thực tế.

**e. Phân biệt Reserved Instances và Capacity Reservations khi chia sẻ**

Ghi chép ban đầu đề cập đến việc chia sẻ EC2 Reserved Instances qua AWS RAM. Để sử dụng thuật ngữ chính xác, cần phân biệt:

- **EC2 Reserved Instances:** Chủ yếu là cơ chế cam kết sử dụng trong thời hạn nhất định để nhận mức giá ưu đãi theo các thuộc tính sử dụng phù hợp. Đây không phải loại tài nguyên được chia sẻ qua AWS RAM như mô tả trong ghi chép.
- **EC2 Capacity Reservations:** Dùng để đặt trước năng lực tính toán EC2 trong một Availability Zone cụ thể. AWS hỗ trợ chia sẻ Capacity Reservations với các tài khoản khác thông qua AWS RAM theo điều kiện áp dụng.

Do đó, khi đề cập đến việc chia sẻ năng lực triển khai EC2 giữa các tài khoản thông qua AWS RAM, cần sử dụng đúng thuật ngữ **Capacity Reservations**, không gọi chung là Reserved Instances.

**f. Các trường hợp ứng dụng thực tế**

**Centralized Networking – Quản lý mạng tập trung**

Một tài khoản Infrastructure đóng vai trò quản lý hạ tầng mạng trung tâm, tạo VPC và Subnet theo tiêu chuẩn chung. Sau đó, tài khoản này chia sẻ các Subnet phù hợp cho những tài khoản Workload.

Các tài khoản thành viên có thể sử dụng Subnet được chia sẻ để triển khai tài nguyên như EC2 hoặc các dịch vụ được hỗ trợ, trong khi việc quản lý cấu trúc mạng vẫn được tập trung tại tài khoản sở hữu.

Mô hình này giúp giảm việc tạo trùng lặp hạ tầng mạng và hỗ trợ doanh nghiệp duy trì cấu hình nhất quán.

**Hybrid Cloud Hub – Trung tâm kết nối Hybrid Cloud**

Doanh nghiệp có thể tổ chức một Hub Account làm trung tâm quản lý kết nối giữa hệ thống AWS và hạ tầng On-premises. Các tài khoản thành viên sử dụng các tài nguyên mạng được chia sẻ theo thiết kế chung, từ đó giúp việc quản lý kết nối tập trung và dễ kiểm soát hơn.

**Multi-Account theo AWS Control Tower**

Các tài khoản được tổ chức theo những nhóm OU như:

- **Infrastructure OU:** Quản lý hạ tầng và các tài nguyên dùng chung.
- **Security OU:** Quản lý các chức năng bảo mật, kiểm toán và giám sát.
- **Workload OU:** Chứa các tài khoản triển khai ứng dụng và dịch vụ nghiệp vụ.

AWS RAM có thể hỗ trợ chia sẻ các tài nguyên phù hợp giữa những tài khoản thuộc các OU này, tùy theo chính sách và loại tài nguyên được hỗ trợ.

**g. Kiểm toán và quản lý thay đổi**

Để kiểm soát hoạt động chia sẻ tài nguyên, doanh nghiệp có thể kết hợp:

- **AWS CloudTrail:** Ghi nhận hoạt động API phục vụ kiểm toán và truy vết thay đổi.
- **Amazon EventBridge:** Tiếp nhận sự kiện và kích hoạt quy trình thông báo hoặc xử lý tiếp theo.
- **Amazon SNS hoặc cơ chế gửi thông báo phù hợp:** Gửi cảnh báo đến nhóm quản trị khi phát hiện hoạt động cần theo dõi.

Các quy trình thông báo này cần được cấu hình bằng rule, target và quyền phù hợp; không nên hiểu rằng AWS RAM tự động gửi email cho Root Account mà không cần thiết lập thêm.

Ngoài ra, diễn giả khuyến nghị ưu tiên quản lý hạ tầng thông qua IaC như Terraform hoặc CloudFormation để cấu hình có thể được kiểm soát phiên bản, rà soát và triển khai nhất quán.

**h. Chi phí sử dụng**

AWS RAM không thu phí riêng cho hoạt động tạo Resource Share và chia sẻ tài nguyên. Tuy nhiên, tài khoản sử dụng tài nguyên vẫn phải chịu các khoản phí phát sinh từ dịch vụ sở hữu tài nguyên đó.

Ví dụ, việc chia sẻ Subnet không làm cho EC2, EBS, NAT Gateway hoặc các thành phần mạng được sử dụng trong môi trường đó trở thành miễn phí.

**Bài học rút ra từ chủ đề AWS RAM:** AWS RAM giúp giải quyết bài toán chia sẻ và quản lý tài nguyên trong môi trường Multi-Account. Tuy nhiên, để triển khai an toàn, cần xác định rõ tài khoản sở hữu, tài khoản sử dụng, quyền được cấp, phạm vi Region và chi phí của từng dịch vụ liên quan. Việc kết hợp AWS RAM với AWS Organizations, IAM, SCP, CloudTrail và IaC giúp xây dựng mô hình quản trị tập trung nhưng vẫn đảm bảo phân tách trách nhiệm.

### 2.3. Đánh giá an ninh bảo mật hạ tầng và mã nguồn bằng AWS Security Agent
*Diễn giả: Anh Thịnh – Steel Solution*

**a. Bối cảnh và nhu cầu tự động hóa bảo mật**

Trong quy trình phát triển phần mềm hiện đại, lập trình viên ngày càng sử dụng nhiều công cụ AI để tạo mã nguồn, cấu hình hạ tầng và tự động hóa công việc. Điều này giúp tăng tốc độ phát triển nhưng cũng làm xuất hiện những rủi ro mới.

Ví dụ:

- Mã nguồn có thể vô tình chứa API Key, Access Token hoặc thông tin nhạy cảm.
- Cấu hình hạ tầng có thể mở Port không cần thiết hoặc thiết lập tài nguyên có khả năng truy cập Internet không phù hợp.
- Một Pull Request có thể chứa lỗi kiểm soát truy cập, xử lý dữ liệu cá nhân không an toàn hoặc thiếu cơ chế kiểm tra đầu vào.
- Các lỗ hổng chỉ xuất hiện khi ứng dụng thực sự chạy có thể không được phát hiện bằng cách đọc mã nguồn đơn thuần.

**AWS Security Agent** được giới thiệu như một giải pháp ứng dụng AI để hỗ trợ đánh giá an ninh bảo mật trong nhiều giai đoạn phát triển, từ thiết kế đến kiểm thử ứng dụng.

**b. Ba nhóm chức năng được giới thiệu**

**Design Review – Đánh giá thiết kế kiến trúc**

Chức năng này kiểm tra các tệp mô tả hạ tầng dưới dạng Infrastructure as Code, chẳng hạn Terraform hoặc CloudFormation.

Mục tiêu là phát hiện những vấn đề trong thiết kế trước khi hạ tầng được triển khai. Ví dụ:

- Tài nguyên có khả năng truy cập Internet được đặt ở vị trí không phù hợp.
- Cấu hình mạng chưa đáp ứng yêu cầu phân tách Public Subnet và Private Subnet.
- Quyền truy cập hoặc cấu hình bảo mật của tài nguyên có thể rộng hơn nhu cầu thực tế.

Việc kiểm tra từ giai đoạn thiết kế giúp đội ngũ phát hiện vấn đề sớm, tránh đưa cấu hình không an toàn vào môi trường kiểm thử hoặc Production.

**Security Code Review – Rà soát bảo mật mã nguồn**

Chức năng này được giới thiệu với khả năng tích hợp vào GitHub/GitLab Pull Request hoặc CI/CD Pipeline.

Khi lập trình viên tạo Pull Request, hệ thống có thể phân tích mã nguồn, xem xét những thay đổi và tìm kiếm các vấn đề bảo mật. Sau khi đánh giá, AI đưa ra nhận xét và đề xuất cách khắc phục để người phát triển xem xét trước khi hợp nhất mã nguồn.

Các tình huống cần quan tâm gồm:

- Rò rỉ thông tin cá nhân (PII) hoặc Secrets.
- Kiểm soát quyền truy cập chưa chặt chẽ.
- Thiếu xác thực hoặc kiểm tra dữ liệu đầu vào.
- Những thay đổi có thể làm ảnh hưởng đến các tiêu chuẩn bảo mật nội bộ.

Lợi ích của cách làm này là đưa hoạt động kiểm tra bảo mật đến gần với quy trình phát triển hằng ngày, thay vì chỉ thực hiện ở giai đoạn cuối.

**Automated PenTest Agent – Kiểm thử xâm nhập tự động**

Khác với việc chỉ đọc mã nguồn hoặc kiểm tra tệp IaC, chức năng này được mô tả theo hướng AI chủ động tương tác với ứng dụng đang chạy để tìm kiếm lỗ hổng.

Agent có thể thực hiện những thao tác mô phỏng người dùng như:

1. Truy cập ứng dụng trong phạm vi được cấp phép.
2. Thực hiện các thao tác trên giao diện.
3. Khám phá các luồng chức năng và khả năng tương tác.
4. Kiểm tra các tình huống có thể tạo ra rủi ro bảo mật.
5. Tổng hợp phát hiện và đưa ra báo cáo.

Báo cáo được giới thiệu có thể bao gồm Risk Score, mô tả lỗ hổng, các bước tái hiện (Reproduce Steps) và bằng chứng (Evidence).

Cách tiếp cận này giúp đội ngũ bảo mật phát hiện những vấn đề chỉ xuất hiện khi ứng dụng đang hoạt động, thay vì chỉ dựa vào kết quả phân tích tĩnh.

**c. Giải pháp cho môi trường GitLab Self-hosted**

Một tình huống được đề cập là doanh nghiệp sử dụng GitLab Self-hosted trong môi trường mạng riêng hoặc cô lập.

Trong trường hợp này, việc tích hợp công cụ bảo mật bên ngoài cần đặc biệt quan tâm đến đường truyền dữ liệu và nguy cơ lộ mã nguồn.

Diễn giả đề cập đến hướng kết nối riêng tư thông qua các cơ chế như Tunnel, VPN hoặc kết nối riêng với tài nguyên AWS phù hợp. Mục tiêu là hỗ trợ quá trình đánh giá bảo mật mà vẫn kiểm soát được luồng dữ liệu giữa môi trường nội bộ và dịch vụ bên ngoài.

Khi áp dụng thực tế, cần xác định rõ mô hình kết nối, quyền truy cập, phạm vi mã nguồn được phép xử lý và chính sách bảo vệ dữ liệu của doanh nghiệp.

**d. Vai trò của AI Security Agent trong quy trình phát triển phần mềm**

Giá trị của giải pháp nằm ở việc đưa hoạt động đánh giá bảo mật vào nhiều giai đoạn:

- **Trước khi triển khai:** Rà soát thiết kế hạ tầng và cấu hình IaC.
- **Trong quá trình phát triển:** Kiểm tra mã nguồn và Pull Request.
- **Trước khi đưa vào vận hành:** Kiểm thử bảo mật ứng dụng đang chạy.

Nhờ đó, đội ngũ phát triển có thể phát hiện vấn đề sớm hơn, giảm khối lượng công việc rà soát thủ công và tăng khả năng duy trì tiêu chuẩn bảo mật giữa các nhóm.

Tuy nhiên, AI không nên được xem là cơ chế thay thế hoàn toàn chuyên gia bảo mật. Các kết quả cần được kiểm tra, xác nhận và đánh giá theo mức độ ảnh hưởng trước khi thực hiện thay đổi trên hệ thống.

**e. Lưu ý về hạn mức và chi phí**

Ghi chép tại sự kiện nêu các con số gồm 200 lượt Design Review, 1.000 lượt Security Code Review và 400 task-hours cho Automated PenTest Agent mỗi tháng.

Các con số này được giữ lại như nội dung diễn giả đã trình bày. Tuy nhiên, không nên mặc định chúng là hạn mức Free Tier cố định hoặc điều kiện miễn phí hiện hành. Hạn mức, tình trạng Preview, chính sách tính phí và phạm vi Region có thể thay đổi; cần kiểm tra Service Quotas và trang Pricing chính thức tại thời điểm triển khai.

**Bài học rút ra từ chủ đề AWS Security Agent:** Bảo mật cần được tích hợp xuyên suốt vòng đời phát triển phần mềm. Việc kiểm tra thiết kế, mã nguồn và ứng dụng đang chạy giúp phát hiện nhiều loại rủi ro khác nhau. Khi kết hợp tự động hóa với quy trình review của con người, doanh nghiệp có thể tăng tốc độ phát triển mà vẫn duy trì các yêu cầu an toàn thông tin.

### 2.4. Xây dựng hệ thống Agentic AI với Amazon Bedrock AgentCore
*Diễn giả: Anh Nguyễn Sơn An – HCMUT/FCJ*

**a. Thách thức khi đưa AI Agent lên Production**

AI Agent không chỉ dừng lại ở việc nhận câu hỏi và tạo câu trả lời. Một Agent có khả năng thực hiện nhiệm vụ còn phải duy trì trạng thái, sử dụng công cụ, quản lý ngữ cảnh, xác thực danh tính và theo dõi toàn bộ quá trình thực thi.

Khi đưa Agent lên môi trường Production, đội ngũ kỹ sư cần giải quyết các vấn đề:

- **State:** Quản lý trạng thái và tiến trình của nhiệm vụ.
- **Memory:** Lưu trữ thông tin hội thoại và các dữ kiện cần thiết cho những lần tương tác tiếp theo.
- **Gateway:** Tạo cơ chế kết nối và điều phối việc sử dụng công cụ hoặc dịch vụ.
- **Security:** Kiểm soát danh tính, quyền truy cập và phạm vi hành động của Agent.
- **Protocols:** Hỗ trợ các giao thức giao tiếp giữa Agent, công cụ và hệ thống bên ngoài.
- **Observability:** Theo dõi hoạt động, phát hiện lỗi và phân tích quá trình Agent thực hiện nhiệm vụ.

Nếu tự xây dựng toàn bộ các thành phần này, đội ngũ phát triển phải xử lý nhiều vấn đề về hạ tầng, bảo mật và vận hành. Đây là bối cảnh dẫn đến việc giới thiệu Amazon Bedrock AgentCore.

**b. Tổng quan các thành phần của Amazon Bedrock AgentCore**

Theo nội dung trình bày, hệ sinh thái AgentCore bao gồm nhiều thành phần hỗ trợ xây dựng và vận hành AI Agent:

- **Runtime:** Môi trường thực thi Agent.
- **Memory:** Quản lý thông tin ngắn hạn và dài hạn.
- **Gateway:** Hỗ trợ Agent truy cập và sử dụng các công cụ hoặc dịch vụ.
- **Identity:** Hỗ trợ quản lý danh tính và quyền truy cập của Agent.
- **Observability:** Theo dõi quá trình hoạt động và hiệu suất.
- **Browser Tool:** Hỗ trợ thực hiện các thao tác liên quan đến trình duyệt.
- **Code Interpreter:** Hỗ trợ thực thi mã trong những trường hợp được cấu hình phù hợp.

Các thành phần này có thể được kết hợp theo nhu cầu của từng hệ thống, thay vì bắt buộc phải sử dụng tất cả trong mọi ứng dụng.

**c. AgentCore Runtime – Môi trường thực thi AI Agent**

AgentCore Runtime được giới thiệu là thành phần cung cấp môi trường thực thi được quản lý cho AI Agent.

Thay vì tự triển khai và vận hành toàn bộ hạ tầng để chạy Agent, nhà phát triển có thể đóng gói ứng dụng theo hình thức được hỗ trợ và triển khai lên Runtime.

Theo nội dung ghi chép, quy trình triển khai có thể mô tả như sau:

1. Nhà phát triển xây dựng logic xử lý của Agent và các công cụ cần thiết.
2. Đóng gói ứng dụng dưới dạng Container Image hoặc gói mã nguồn theo hình thức triển khai được hỗ trợ.
3. Lưu trữ Container Image trong Amazon ECR hoặc gói mã nguồn trong Amazon S3.
4. Cấu hình Agent Runtime và triển khai.
5. Sử dụng Endpoint được cung cấp để gọi Agent từ ứng dụng hoặc hệ thống bên ngoài.

Một nội dung khác được trình bày là cơ chế **MicroVM**. Có thể hiểu đây là môi trường thực thi được cô lập theo phiên, nhằm hạn chế việc trạng thái và tài nguyên của các phiên làm việc khác nhau bị ảnh hưởng lẫn nhau.

Việc cô lập Session có ý nghĩa quan trọng trong hệ thống có nhiều người dùng. Ví dụ, hai khách hàng cùng tương tác với một AI Agent nhưng thông tin hội thoại của khách hàng thứ nhất không được phép xuất hiện trong phiên làm việc của khách hàng thứ hai.

Phần trình bày cũng đề cập đến hai cơ chế phản hồi:

- **Non-streaming:** Agent xử lý yêu cầu và trả về kết quả sau khi hoàn thành.
- **Streaming:** Agent gửi kết quả theo từng phần trong quá trình xử lý, giúp ứng dụng có thể hiển thị hoặc truyền phản hồi sớm hơn.

Cần phân biệt cơ chế MicroVM là đặc điểm của môi trường thực thi được AWS quản lý; không nên tự khẳng định tất cả phiên bản hoặc mọi mô hình AgentCore đều chạy trên EC2 Spot Instance nếu không có tài liệu kỹ thuật xác nhận.

**d. AgentCore Memory – Quản lý bộ nhớ cho AI Agent**

Một trong những vấn đề quan trọng của AI Agent là duy trì ngữ cảnh giữa nhiều lần tương tác. Nếu Agent không lưu được thông tin cần thiết, người dùng có thể phải cung cấp lại dữ liệu trong những lần làm việc tiếp theo.

AgentCore Memory được giới thiệu với hai nhóm bộ nhớ chính:

**Short-term Memory – Bộ nhớ ngắn hạn**

Lưu trữ thông tin liên quan đến phiên hội thoại hiện tại, chẳng hạn lịch sử trao đổi và trạng thái xử lý.

Mỗi phiên cần được nhận diện bằng Session ID phù hợp để bảo đảm dữ liệu được phân tách giữa các người dùng hoặc cuộc hội thoại khác nhau.

Ví dụ, một người dùng đang yêu cầu Agent hỗ trợ đặt vé máy bay. Agent cần duy trì các thông tin đã trao đổi như điểm đi, điểm đến, ngày khởi hành và số lượng hành khách trong cùng một phiên xử lý.

**Long-term Memory – Bộ nhớ dài hạn**

Lưu trữ thông tin có giá trị để sử dụng lại trong những lần tương tác sau. Theo nội dung ghi chép, bốn chiến lược được giới thiệu gồm:

- **Summary:** Tóm tắt nội dung đã trao đổi, giúp giữ lại thông tin quan trọng mà không cần lưu toàn bộ lịch sử hội thoại vào ngữ cảnh của mỗi lần xử lý.
- **User Preferences:** Ghi nhớ sở thích và thói quen của người dùng, chẳng hạn cách xưng hô hoặc lựa chọn thường xuyên.
- **Semantic:** Lưu trữ các sự thật, dữ kiện và thuật ngữ chuyên ngành có ý nghĩa ổn định.
- **Episodic:** Ghi nhớ những trải nghiệm hoặc trình tự thực hiện nhiệm vụ để hỗ trợ việc xử lý các tác vụ tương tự trong tương lai.

**Memory Branching** cũng được diễn giả mô tả theo cách tương tự cơ chế phân nhánh trong Git. Ví dụ, một cuộc hội thoại có thể được chia thành nhiều nhánh xử lý: một nhánh phục vụ việc đặt vé máy bay, một nhánh phục vụ đặt khách sạn. Mỗi nhánh có thể duy trì ngữ cảnh riêng để hạn chế việc thông tin từ các nhiệm vụ khác nhau bị trộn lẫn.

Đây là cách tiếp cận hữu ích khi thiết kế hệ thống Agent có nhiều luồng công việc. Tuy nhiên, khi triển khai, cần xác định rõ thành phần nào thực sự hỗ trợ trực tiếp chức năng phân nhánh và thành phần nào phải được xây dựng ở tầng ứng dụng.

**e. Các giao thức và khả năng tích hợp**

Agentic AI cần có khả năng kết nối với công cụ, dịch vụ và các Agent khác.

Các thuật ngữ giao thức được ghi nhận trong tài liệu gồm HTTP, MCB, A2A và A2U. Trong đó, **MCB nhiều khả năng là lỗi ghi của MCP (Model Context Protocol)**. Tài liệu AgentCore Runtime hiện hành sử dụng các giao thức HTTP, MCP, A2A và AG-UI.

Có thể hiểu khái quát:

- **HTTP:** Hỗ trợ giao tiếp theo mô hình yêu cầu và phản hồi thông qua API.
- **MCP (Model Context Protocol):** Cung cấp giao thức chuẩn hóa để Agent khám phá và sử dụng các công cụ.
- **A2A (Agent-to-Agent):** Hỗ trợ giao tiếp và phối hợp giữa các Agent.
- **AG-UI:** Hỗ trợ các trải nghiệm giao diện người dùng tương tác với Agent.

Điều quan trọng là lựa chọn giao thức phù hợp với hệ thống cần tích hợp, thay vì chỉ tập trung vào khả năng tạo câu trả lời của mô hình AI.

**f. Ý nghĩa thực tế của AgentCore trong hệ thống doanh nghiệp**

Thông qua nội dung trình bày, có thể thấy việc xây dựng Agentic AI trong môi trường Production cần nhiều thành phần hơn một mô hình LLM đơn lẻ.

Một AI Agent phục vụ nghiệp vụ thực tế cần có khả năng:

- Tiếp nhận và hiểu yêu cầu của người dùng.
- Duy trì trạng thái và ngữ cảnh trong quá trình xử lý.
- Truy cập công cụ hoặc dịch vụ được cấp quyền.
- Kiểm soát danh tính và phạm vi hành động.
- Ghi nhận lịch sử và theo dõi kết quả thực thi.
- Xử lý lỗi và tiếp tục nhiệm vụ theo quy trình được thiết kế.

AgentCore giúp cung cấp các thành phần hạ tầng hỗ trợ những yêu cầu này, từ đó giảm khối lượng công việc mà đội ngũ phải tự xây dựng và quản lý.

**Bài học rút ra từ chủ đề Agentic AI:** Để đưa AI Agent vào môi trường Production, không thể chỉ đánh giá chất lượng câu trả lời. Cần xây dựng một kiến trúc đầy đủ bao gồm Runtime, Memory, Gateway, Identity, Security và Observability. Trong đó, quản lý phiên và phân tách dữ liệu giữa người dùng là những yêu cầu đặc biệt quan trọng.

### 2.5. Tự động hóa Code Review và Autonomous Agent với AWS Kiro/Kiro Reil
*Diễn giả: Anh Hiếu Nghị và Anh Khoa – ACB*

**a. Bối cảnh sử dụng AI trong phát triển phần mềm**

Khi quy mô nhóm phát triển tăng lên và các công cụ AI hỗ trợ lập trình trở nên phổ biến, số lượng mã nguồn được tạo ra và Pull Request cần kiểm tra cũng có thể tăng nhanh.

Tech Lead và Senior Developer phải dành nhiều thời gian để:

- Đọc và đánh giá thay đổi trong Pull Request.
- Kiểm tra logic xử lý và khả năng gây lỗi.
- Đối chiếu mã nguồn với tiêu chuẩn kiến trúc nội bộ.
- Rà soát các vấn đề bảo mật.
- Đưa ra nhận xét và hướng dẫn lập trình viên khắc phục.

Nếu mọi công việc đều được xử lý thủ công, quá trình review có thể trở thành nút thắt cổ chai, khiến tốc độ hợp nhất mã nguồn và triển khai bị ảnh hưởng.

Phần chia sẻ giới thiệu cách sử dụng AI Coding Assistant và Autonomous Agent để tự động hóa một số công việc phát triển, kiểm tra và vận hành hệ thống.

**b. AWS Kiro và nội dung demo Kiro Reil**

Trong ghi chép, Kiro được giới thiệu cùng với tên gọi Kiro Reil. Báo cáo giữ nguyên tên Kiro Reil như nội dung đã được ghi nhận tại buổi chia sẻ; cần đối chiếu slide hoặc tài liệu của diễn giả để xác nhận đây là tên của một Agent, một công cụ tích hợp hay một tên gọi riêng trong phần demo.

Các khả năng được trình bày bao gồm:

- Hỗ trợ lập trình thông qua AI.
- Tự động phân tích yêu cầu và tạo mã nguồn.
- Hỗ trợ các quy trình phát triển dựa trên đặc tả.
- Tích hợp với GitHub và các dịch vụ bên ngoài.
- Tự động hóa các công việc lặp lại thông qua lịch trình hoặc sự kiện.
- Hỗ trợ quản lý ngữ cảnh và tài liệu quy chuẩn của dự án.

Đối với Kiro, một điểm đáng chú ý là tư duy **Spec-driven Development**. Thay vì yêu cầu AI tạo ngay một lượng lớn mã nguồn từ một câu lệnh ngắn, người phát triển xác định yêu cầu, thiết kế và các nhiệm vụ cụ thể trước khi triển khai.

**c. Tự động hóa tác vụ bằng Schedule Jobs**

Một chức năng được giới thiệu là thiết lập lịch thực thi công việc tự động.

Ví dụ:

- Vào 3 giờ sáng, Agent tự động quét các Pull Request đang chờ review.
- Cứ mỗi 5 phút, Agent kiểm tra trạng thái sức khỏe của những dịch vụ AWS được chỉ định.
- Vào 8 giờ sáng, Agent tự động tổng hợp tin tức AI mới nhất và gửi bản tóm tắt đến nhóm.

Cách làm này giúp chuyển những công việc kiểm tra lặp lại sang quy trình tự động. Nhân viên không phải chủ động thực hiện từng thao tác thủ công, trong khi hệ thống vẫn có thể gửi thông báo khi phát hiện vấn đề.

Tuy nhiên, khi triển khai cần thiết lập quyền truy cập phù hợp, giới hạn phạm vi hành động của Agent, kiểm soát tần suất chạy và tránh tạo ra chi phí không cần thiết.

**d. Lớp bảo mật và quản lý dữ liệu nhạy cảm**

Phần trình bày cũng nhấn mạnh những cơ chế bảo vệ trong quá trình sử dụng Autonomous Agent:

- Hạn chế thực hiện những câu lệnh nguy hiểm như xóa tệp hoặc xóa hạ tầng khi chưa được cấp quyền.
- Che giấu (masking) API Key và Secrets trong log trò chuyện.
- Kiểm soát quyền truy cập đến GitHub Repository và các dịch vụ bên ngoài.
- Hạn chế để Agent tự ý thực hiện hành động có ảnh hưởng lớn đến hệ thống.

Điểm cần quan tâm là Agent có thể thực hiện các thao tác thực tế thông qua công cụ được tích hợp. Vì vậy, nếu không có cơ chế kiểm soát quyền, một yêu cầu sai hoặc một quyết định không phù hợp có thể gây ảnh hưởng trực tiếp đến mã nguồn và hạ tầng.

**e. Các demo thực tế của Tech Lead ACB**

**Demo 1 – Điều khiển Agent thông qua Telegram**

Diễn giả kết nối Telegram Bot với Kiro Reil. Người dùng gửi yêu cầu thông qua tin nhắn, chẳng hạn:

"Tạo API danh sách khách hàng có gói Pro và trạng thái active."

Sau khi nhận yêu cầu, Agent thực hiện quy trình:

1. Tiếp nhận và phân tích nội dung yêu cầu.
2. Kết nối với GitHub Repository được cấu hình.
3. Phân tích cấu trúc dự án và xác định vị trí cần thay đổi.
4. Tạo mã nguồn phục vụ chức năng được yêu cầu.
5. Đưa các thay đổi lên nhánh làm việc.
6. Tạo Pull Request để nhóm phát triển xem xét.

Demo cho thấy giao diện trò chuyện có thể trở thành một phương thức điều khiển quy trình phát triển phần mềm. Tuy nhiên, Pull Request vẫn cần được rà soát và phê duyệt trước khi đưa thay đổi vào nhánh chính.

**Demo 2 – Tra cứu Real-time và kiểm tra sức khỏe hệ thống**

Agent được sử dụng để lấy thông tin giá BTC theo thời gian thực, đồng thời kiểm tra tình trạng Database trên AWS.

Các chỉ số được đề cập gồm:

- **CPU:** Mức sử dụng tài nguyên xử lý.
- **Storage:** Dung lượng lưu trữ.
- **Status:** Trạng thái hoạt động của Database.

Qua demo, có thể thấy Agent không chỉ tạo nội dung mà còn có khả năng gọi các công cụ hoặc API bên ngoài để truy xuất dữ liệu, sau đó tổng hợp kết quả dưới dạng phản hồi dễ đọc.

Để triển khai an toàn, cần cấp quyền chỉ đọc cho các tác vụ giám sát nếu không có yêu cầu thực hiện thay đổi cấu hình.

**Demo 3 – Tự động hóa bằng Cron Jobs**

Diễn giả thiết lập các lịch tự động:

- Mỗi 5 phút kiểm tra sức khỏe các dịch vụ AWS và gửi cảnh báo đến nhóm Telegram.
- Vào 8 giờ sáng tổng hợp các tin tức AI mới nhất và gửi bản tóm tắt.

Cơ chế này giúp tự động hóa các công việc giám sát và thu thập thông tin định kỳ. Thay vì phải kiểm tra thủ công, người vận hành nhận được thông tin từ Agent theo lịch đã cấu hình.

**Demo 4 – Custom App: Code Review Automation**

Đây là một trong những demo có giá trị ứng dụng trực tiếp trong quy trình phát triển phần mềm.

Bài toán được đặt ra là số lượng Pull Request tăng nhanh do lập trình viên sử dụng AI để sinh mã nguồn. Tech Lead phải kiểm tra nhiều thay đổi trong thời gian ngắn, trong khi vẫn phải bảo đảm mã nguồn đáp ứng tiêu chuẩn nội bộ.

Giải pháp được trình bày sử dụng Custom App và cấu hình Agent theo vai trò một **Senior Code Reviewer nghiêm khắc nhưng công bằng**.

Quy trình cấu hình gồm:

1. Thiết lập System Role/System Prompt để xác định vai trò, cách đánh giá và mức độ nghiêm ngặt của Agent.
2. Đính kèm các tài liệu quy chuẩn nội bộ như Security Standard, Logging và REST API.
3. Cấu hình GitHub Personal Access Token với quyền phù hợp để Agent có thể truy cập Repository và Pull Request.
4. Thiết lập quy trình phân tích Pull Request và đối chiếu với tài liệu quy chuẩn.
5. Cho phép Agent đưa ra nhận xét, đề xuất cách khắc phục và tham chiếu trực tiếp đến phần liên quan trong tài liệu nội bộ.

Ví dụ, khi phát hiện nguy cơ rò rỉ PII hoặc thiếu kiểm soát bảo mật, Agent có thể giải thích vấn đề, chỉ ra vị trí mã nguồn có liên quan và đề xuất hướng xử lý.

Giá trị của cách tiếp cận này là chuẩn hóa một phần hoạt động Code Review. Các quy chuẩn nội bộ không chỉ nằm trong tài liệu mà còn được sử dụng trực tiếp trong quá trình đánh giá mã nguồn.

Tuy nhiên, AI Code Review không nên thay thế hoàn toàn người phê duyệt. Các vấn đề quan trọng liên quan đến bảo mật, nghiệp vụ và kiến trúc vẫn cần được kỹ sư chịu trách nhiệm xác nhận.

**Demo 5 – Artifacts Generator**

Demo cuối cùng giới thiệu khả năng tự động thu thập dữ liệu tuyển dụng IT từ các nguồn như ITViec, sau đó tổng hợp thành Dashboard phân tích.

Các thông tin được đề cập bao gồm:

- Các vị trí tuyển dụng trên thị trường.
- Nhu cầu tuyển dụng theo nhóm công việc.
- Mức lương được đăng tuyển.
- Các dữ liệu có thể sử dụng để so sánh và phân tích xu hướng.

Qua đó, Agent có thể phối hợp giữa việc thu thập dữ liệu, xử lý thông tin và tạo báo cáo trực quan.

Khi triển khai thực tế, cần chú ý điều khoản sử dụng của nguồn dữ liệu, quyền truy cập, chất lượng dữ liệu và thời điểm cập nhật để bảo đảm kết quả phân tích có ý nghĩa.

**f. Quản lý Context Window và tối ưu hóa chi phí**

Một vấn đề quan trọng khi sử dụng AI Agent là **Context Window**, tức giới hạn lượng thông tin mà mô hình có thể tiếp nhận trong một lần xử lý.

Khi dự án có nhiều tài liệu, lịch sử hội thoại, mã nguồn và quy chuẩn, lượng ngữ cảnh có thể tăng nhanh. Nếu đưa quá nhiều nội dung không cần thiết vào mỗi yêu cầu, hệ thống sẽ sử dụng token kém hiệu quả và có thể làm giảm khả năng tập trung vào thông tin quan trọng.

Diễn giả đề cập đến một số cách tối ưu:

- **Auto-compact context:** Tự động rút gọn ngữ cảnh khi mức sử dụng tiến gần giới hạn.
- **Dọn dẹp Memory:** Loại bỏ thông tin cũ hoặc không còn cần thiết.
- **Quản lý Steering Files:** Chỉ duy trì những quy tắc, hướng dẫn và thông tin thực sự cần thiết cho dự án.
- **Tổ chức tài liệu có cấu trúc:** Tách các quy chuẩn, yêu cầu và hướng dẫn theo từng nhóm nội dung để Agent dễ truy xuất.

Ngưỡng 70–90% được ghi nhận trong phần trình bày là mức tham khảo của demo, không nên xem đây là ngưỡng cố định cho mọi phiên bản hoặc cấu hình Kiro.

**g. Triết lý Spec-driven Development**

Một thông điệp đáng chú ý là phát triển phần mềm theo quy trình:

`Plan → Design → Task`

Có thể hiểu ba bước như sau:

- **Plan:** Làm rõ yêu cầu, mục tiêu, phạm vi và kết quả mong đợi.
- **Design:** Xây dựng thiết kế giải pháp, kiến trúc và cách thức triển khai.
- **Task:** Chia quá trình thực hiện thành những công việc cụ thể, có thể theo dõi và kiểm tra.

Thay vì chỉ đưa một yêu cầu chung chung rồi để AI tự tạo toàn bộ chương trình, lập trình viên cần cung cấp đặc tả rõ ràng, kiểm tra thiết kế và theo dõi kết quả theo từng nhiệm vụ.

Cách tiếp cận này giúp giảm sự mơ hồ, dễ phát hiện sai lệch giữa yêu cầu và kết quả, đồng thời tạo điều kiện để đánh giá chất lượng mã nguồn.

**Bài học rút ra từ chủ đề AWS Kiro/Autonomous Agent:** AI có thể tham gia sâu vào quá trình phát triển phần mềm, từ phân tích yêu cầu, tạo mã nguồn đến kiểm tra Pull Request và giám sát hệ thống. Tuy nhiên, hiệu quả phụ thuộc vào chất lượng đặc tả, tài liệu hướng dẫn, quyền truy cập và cơ chế kiểm soát hành động. Kỹ sư vẫn phải chịu trách nhiệm về quyết định kỹ thuật và kết quả triển khai.

## 3. Những kiến thức và kinh nghiệm quan trọng học được

### 3.1. Tư duy thiết kế hệ thống theo nhu cầu thực tế

**Business-First – Bắt đầu từ bài toán kinh doanh**

Một giải pháp công nghệ chỉ thực sự có giá trị khi giải quyết được vấn đề cụ thể của doanh nghiệp. Trước khi lựa chọn dịch vụ AWS hoặc mô hình AI, cần xác định rõ người dùng là ai, quy trình hiện tại đang gặp khó khăn gì và kết quả mong muốn là gì.

Ví dụ, khi xây dựng Voice AI cho tuyển dụng, mục tiêu không đơn thuần là tạo một chatbot có thể nói chuyện mà là giảm thời gian sơ tuyển, xử lý số lượng ứng viên lớn và ghi nhận thông tin nhất quán.

**Security-First – Đặt bảo mật ngay từ giai đoạn thiết kế**

An ninh bảo mật không nên chỉ được kiểm tra sau khi hệ thống hoàn thành. Các yêu cầu về phân quyền, mã hóa, bảo vệ thông tin nhạy cảm và giám sát cần được xem xét ngay từ giai đoạn thiết kế.

Việc đưa kiểm tra bảo mật vào IaC, Pull Request và CI/CD giúp phát hiện vấn đề sớm hơn, hạn chế việc sửa chữa các lỗi nghiêm trọng sau khi hệ thống đã vận hành.

**Autonomous và Continuous Learning – Hướng đến hệ thống tự động có khả năng tích lũy thông tin**

AI đang chuyển từ vai trò công cụ hỏi đáp sang những hệ thống Agent có khả năng thực hiện nhiệm vụ thông qua nhiều bước và nhiều công cụ.

Để xây dựng những hệ thống như vậy, cần quan tâm đến việc duy trì trạng thái, quản lý bộ nhớ, xác thực quyền truy cập, ghi nhận lịch sử và kiểm soát kết quả. Khả năng lưu trữ thông tin chỉ có giá trị khi dữ liệu được phân tách đúng người dùng, có mục đích sử dụng rõ ràng và được quản lý an toàn.

**Spec-driven Development – Phát triển dựa trên đặc tả**

Khi sử dụng AI Coding Assistant, không nên chỉ tập trung vào việc tạo mã nguồn thật nhanh. Cần làm rõ yêu cầu, thiết kế trước và chia công việc thành những nhiệm vụ có thể kiểm tra.

Quy trình Plan → Design → Task giúp lập trình viên chủ động kiểm soát hướng triển khai thay vì phụ thuộc hoàn toàn vào nội dung AI tự suy luận.

### 3.2. Kiến thức về kiến trúc và dịch vụ AWS

- **Voice AI Architecture:** Hiểu được cách phối hợp giữa ASR/STT, LLM và TTS; nhận biết sự khác nhau giữa mô hình phân tầng và các cách tiếp cận xử lý giọng nói trực tiếp.
- **Call Flow và xử lý âm thanh:** Hiểu vai trò của SIP Server, Media Server, WebRTC, Noise Canceller và VAD trong một hệ thống thoại tự động.
- **High Availability:** Nhận thức được tầm quan trọng của triển khai Multi-zone đối với những hệ thống cần duy trì khả năng phục vụ liên tục.
- **AWS Multi-Account:** Hiểu cách tổ chức nhiều tài khoản AWS trong AWS Organizations và chia sẻ tài nguyên phù hợp bằng AWS RAM.
- **Phân quyền và quản trị:** Nắm được vai trò khác nhau của RAM Permissions, IAM Policy và SCP trong việc kiểm soát quyền sử dụng tài nguyên.
- **Agentic Infrastructure:** Hiểu những thành phần cần thiết để đưa Agent lên Production, bao gồm Runtime, Memory, Gateway, Identity và Observability.
- **Infrastructure as Code:** Nhận thức rõ lợi ích của Terraform và CloudFormation trong việc chuẩn hóa, quản lý phiên bản và tái triển khai hạ tầng.

### 3.3. Kiến thức về bảo mật và quản trị hệ thống

- **Security Review:** Hiểu sự khác biệt giữa đánh giá thiết kế kiến trúc, rà soát mã nguồn và kiểm thử ứng dụng đang chạy.
- **Least Privilege:** Cấp quyền theo đúng nhu cầu và giới hạn phạm vi hành động của tài khoản hoặc Agent.
- **Secrets Management:** Hạn chế lưu trữ hoặc để lộ API Key, Access Token và thông tin xác thực trong mã nguồn hoặc log.
- **Audit và Observability:** Sử dụng công cụ ghi log, theo dõi và cảnh báo để có thể kiểm tra quá trình hoạt động của hệ thống.
- **Human Review:** Duy trì sự tham gia của kỹ sư đối với những quyết định quan trọng liên quan đến bảo mật, kiến trúc và dữ liệu nghiệp vụ.

### 3.4. Kiến thức về AI và tự động hóa

- **Prompt và System Role:** Xây dựng hướng dẫn rõ ràng để xác định vai trò, nhiệm vụ, giới hạn và tiêu chuẩn đánh giá của AI Agent.
- **Memory Management:** Phân biệt bộ nhớ ngắn hạn và dài hạn, hiểu vai trò của việc lưu trữ ngữ cảnh trong các hệ thống hội thoại nhiều phiên.
- **Tool Integration:** Hiểu cách Agent sử dụng API, GitHub, Telegram hoặc các dịch vụ bên ngoài để thực hiện nhiệm vụ.
- **Scheduled Automation:** Ứng dụng lịch chạy tự động cho các tác vụ giám sát, thu thập và tổng hợp thông tin.
- **Context Window Optimization:** Quản lý tài liệu và lịch sử hội thoại để giảm nội dung không cần thiết, sử dụng token hiệu quả hơn.

## 4. Ứng dụng kiến thức vào công việc và dự án

### 4.1. Ứng dụng Voice AI trong quy trình chăm sóc khách hàng và tuyển dụng

Có thể sử dụng mô hình Cascading làm hướng tiếp cận khi xây dựng Voice Bot, bởi kiến trúc này cho phép kiểm soát và tinh chỉnh từng thành phần độc lập.

Trong quá trình triển khai, cần tập trung vào:

- Kiểm thử STT với nhiều giọng địa phương và tình huống có tiếng ồn.
- Chuẩn hóa dữ liệu văn bản trước khi chuyển sang TTS.
- Thiết kế kịch bản hội thoại có cấu trúc và xác định rõ các trường hợp cần chuyển cho nhân viên thật.
- Sử dụng Guardrails để kiểm tra nội dung phản hồi.
- Đo thời gian phản hồi, độ chính xác nhận diện ý định và chi phí trên mỗi cuộc gọi.

### 4.2. Ứng dụng AWS RAM trong quản lý hạ tầng nhiều tài khoản

Trong mô hình doanh nghiệp có nhiều môi trường Dev, Staging và Production, có thể cân nhắc tổ chức tài nguyên theo AWS Organizations và sử dụng AWS RAM để chia sẻ những tài nguyên phù hợp.

Ví dụ, tài khoản Infrastructure quản lý VPC và Subnet dùng chung; tài khoản Workload triển khai ứng dụng trong các Subnet được chia sẻ.

Cần xác định rõ:

- Tài nguyên nào thuộc tài khoản sở hữu.
- Tài khoản nào được phép sử dụng.
- Quyền thao tác được cấp cho từng nhóm.
- Region và Availability Zone được sử dụng.
- Chi phí của các dịch vụ đi kèm.
- Cơ chế theo dõi và kiểm toán các thay đổi.

### 4.3. Tích hợp kiểm tra bảo mật vào CI/CD Pipeline

Có thể xây dựng quy trình kiểm soát bảo mật theo nhiều giai đoạn:

- Rà soát tệp IaC trước khi triển khai.
- Kiểm tra mã nguồn khi lập trình viên tạo Pull Request.
- Yêu cầu người có trách nhiệm review và phê duyệt thay đổi.
- Kiểm thử bảo mật ứng dụng trên môi trường phù hợp trước khi đưa vào Production.
- Ghi nhận kết quả và cảnh báo khi phát hiện vấn đề.

Cách tiếp cận này giúp bảo mật trở thành một phần của quy trình phát triển, thay vì một công việc tách biệt chỉ được thực hiện ở giai đoạn cuối.

### 4.4. Ứng dụng AgentCore khi xây dựng hệ thống AI Agent

Khi xây dựng một AI Agent phục vụ nghiệp vụ thực tế, cần xác định rõ nhiệm vụ của Agent, các công cụ được phép sử dụng và dữ liệu cần duy trì giữa các lần tương tác.

Có thể phân chia thiết kế thành các phần:

- Runtime chịu trách nhiệm thực thi Agent.
- Memory quản lý thông tin và ngữ cảnh.
- Gateway hỗ trợ kết nối công cụ.
- Identity và cơ chế phân quyền kiểm soát quyền truy cập.
- Observability ghi nhận quá trình thực thi, lỗi và hiệu suất.

Trước khi đưa hệ thống lên Production, cần kiểm thử khả năng cô lập Session, xử lý lỗi, phân quyền và bảo vệ dữ liệu giữa các người dùng.

### 4.5. Ứng dụng Kiro và Autonomous Agent trong quy trình phát triển phần mềm

Có thể sử dụng AI Coding Assistant để hỗ trợ phân tích yêu cầu, tạo mã nguồn, viết kiểm thử và rà soát thay đổi.

Một quy trình phù hợp gồm:

1. Xác định yêu cầu và phạm vi chức năng.
2. Xây dựng tài liệu đặc tả và thiết kế.
3. Chia chức năng thành các nhiệm vụ nhỏ.
4. Sử dụng AI để hỗ trợ triển khai từng nhiệm vụ.
5. Kiểm tra mã nguồn và kết quả kiểm thử.
6. Tạo Pull Request và thực hiện review.
7. Chỉ hợp nhất mã nguồn khi đáp ứng tiêu chuẩn của dự án.

Đối với các tác vụ giám sát hoặc tổng hợp thông tin, có thể xây dựng Agent chạy theo lịch. Tuy nhiên, những hành động có khả năng xóa dữ liệu, thay đổi cấu hình hoặc ảnh hưởng đến môi trường Production cần có giới hạn quyền và cơ chế phê duyệt phù hợp.

## 5. Trải nghiệm trong event

### 5.1. Học hỏi từ các diễn giả có kinh nghiệm thực tế

Các diễn giả đến từ Reai, Steel Solution, Ngân hàng ACB, AWS Student Community Group và cộng đồng FCJ đã chia sẻ nhiều góc nhìn về cách ứng dụng Cloud và AI trong doanh nghiệp.

Điểm đáng chú ý là các nội dung không chỉ dừng ở việc giới thiệu tên dịch vụ mà còn đi sâu vào những bài toán cụ thể như tối ưu độ trễ của Voice AI, quản lý tài nguyên trong môi trường Multi-Account, kiểm soát bảo mật và tự động hóa quy trình Code Review.

### 5.2. Quan sát các demo kỹ thuật thực tế

Hai nhóm demo tạo ấn tượng rõ rệt là Voice AI và Autonomous Agent.

Đối với Voice AI, việc quan sát một trợ lý AI thực hiện cuộc gọi phỏng vấn giúp hiểu rõ hơn cách các thành phần nhận diện giọng nói, xử lý nội dung và tổng hợp giọng nói phối hợp với nhau.

Đối với Kiro/Kiro Reil, việc gửi yêu cầu qua Telegram để Agent thao tác với GitHub, tạo Pull Request hoặc thực hiện các tác vụ kiểm tra cho thấy tiềm năng đưa AI vào quy trình phát triển và vận hành phần mềm.

Những demo này giúp hình dung rõ hơn sự khác biệt giữa một công cụ AI chỉ trả lời câu hỏi và một Agent có khả năng sử dụng công cụ để thực hiện công việc.

### 5.3. Tiếp cận các công nghệ và xu hướng mới

Sự kiện tạo cơ hội tìm hiểu những hướng phát triển đáng chú ý trong hệ sinh thái Cloud và AI:

- Voice AI và tự động hóa Contact Center.
- Quản trị hạ tầng AWS Multi-Account.
- AI hỗ trợ kiểm tra bảo mật.
- Agentic AI và quản lý bộ nhớ.
- Autonomous Agent và tự động hóa Code Review.
- Spec-driven Development trong quy trình xây dựng phần mềm.

Việc nắm được vai trò và giới hạn của từng nhóm công nghệ giúp người học có cơ sở lựa chọn giải pháp phù hợp với từng bài toán thay vì chạy theo xu hướng công nghệ.

### 5.4. Kết nối và trao đổi kiến thức

Buổi Meetup còn tạo không gian trao đổi giữa sinh viên, kỹ sư và Tech Lead đến từ doanh nghiệp. Qua đó, người tham gia có cơ hội tiếp cận kinh nghiệm triển khai thực tế, hiểu hơn về yêu cầu công việc trong ngành và định hướng những kỹ năng cần tiếp tục rèn luyện.

## 6. Kết luận và bài học tổng hợp

Qua sự kiện **First Cloud AI Journey: Weekly Meet Up 24/10**, có thể thấy Cloud Computing và AI đang ngày càng được kết hợp sâu trong quá trình xây dựng, bảo vệ và vận hành hệ thống doanh nghiệp.

Năm nhóm chủ đề mang đến những bài học bổ trợ cho nhau:

- Voice AI cho thấy việc ứng dụng AI vào giao tiếp thực tế đòi hỏi sự phối hợp giữa xử lý âm thanh, mô hình ngôn ngữ, tổng hợp giọng nói và hạ tầng có khả năng đáp ứng nhanh.
- AWS RAM cho thấy tầm quan trọng của quản trị tài nguyên tập trung, chia sẻ đúng phạm vi và phân quyền theo nguyên tắc Least Privilege trong môi trường Multi-Account.
- AWS Security Agent cho thấy hoạt động bảo mật cần được tích hợp xuyên suốt vòng đời phát triển phần mềm, từ thiết kế hạ tầng đến rà soát mã nguồn và kiểm thử ứng dụng.
- Amazon Bedrock AgentCore giúp hình dung những thành phần cần thiết để đưa AI Agent lên Production, đặc biệt là Runtime, Memory, Gateway, Identity và Observability.
- AWS Kiro và Autonomous Agent cho thấy tiềm năng tự động hóa các công việc phát triển phần mềm, Code Review, giám sát và tổng hợp dữ liệu.

Bài học quan trọng nhất rút ra là **không nên lựa chọn công nghệ chỉ vì tính mới hoặc khả năng tự động hóa, mà cần bắt đầu từ vấn đề thực tế, xác định yêu cầu hệ thống và đánh giá đầy đủ các yếu tố về hiệu suất, bảo mật, chi phí và khả năng vận hành**.

AI có thể hỗ trợ kỹ sư xử lý nhiều công việc phức tạp và lặp lại, nhưng chất lượng của hệ thống vẫn phụ thuộc vào cách thiết kế kiến trúc, kiểm soát dữ liệu, phân quyền và đánh giá kết quả. Người phát triển cần duy trì khả năng phân tích, tư duy hệ thống và trách nhiệm đối với các quyết định kỹ thuật, thay vì phụ thuộc hoàn toàn vào kết quả do AI tạo ra.

Sự kiện là cơ hội để củng cố kiến thức về AWS, mở rộng góc nhìn về xu hướng Agentic AI và hiểu rõ hơn cách các công nghệ mới được áp dụng trong doanh nghiệp. Những kiến thức này có thể trở thành nền tảng hữu ích cho quá trình học tập, thực hiện dự án cá nhân, đồ án tốt nghiệp và định hướng phát triển nghề nghiệp trong lĩnh vực Cloud Computing và AI.

## 7. Một số hình ảnh khi tham gia sự kiện

![Ảnh tham gia sư kiện](../../../images/event2_1.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_2.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_3.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_4.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_5.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_6.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_7.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_8.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_9.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_10.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_11.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_12.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_13.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_14.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_15.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_16.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_17.jpg)
![Ảnh tham gia sư kiện](../../../images/event2_18.jpg)