---
title: "Event 3"
date: 2026-11-14
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch: FCAJ x FPTU: Cloud Mastery 1

## Mục đích của sự kiện

- **Chia sẻ kiến thức và kinh nghiệm thực tế:** Cung cấp cái nhìn toàn diện về quá trình đưa các hệ thống AI Agent từ môi trường thử nghiệm (Proof of Concept – PoC) lên môi trường vận hành thực tế (Production), đáp ứng những tiêu chuẩn khắt khe về bảo mật, hiệu suất và độ tin cậy trong doanh nghiệp.
- **Làm chủ các công nghệ tiên tiến:** Giới thiệu cách xây dựng hạ tầng Agentic AI hiện đại với hệ sinh thái **Amazon Bedrock AgentCore**, bao gồm **AgentCore Runtime**, các cơ chế xác thực **Inbound/Outbound Auth và Workload Access Token (WAT)**, quản lý cổng kết nối thông qua **Bedrock AgentCore Gateway**, cũng như quản lý ngữ cảnh nhiều tầng bằng **AgentCore Memory**.
- **Định hướng phát triển nghề nghiệp:** Trang bị tư duy thiết kế kiến trúc tham chiếu (Reference Architecture) và quy trình kiểm thử, giám sát, đánh giá AI Agent (Observability & Evaluation) dành cho kỹ sư Cloud và chuyên gia AI trong môi trường doanh nghiệp.

## Danh sách diễn giả

- **Các chuyên gia AWS và kỹ sư giải pháp FCJ (First Cloud Journey):** Đội ngũ chuyên gia về kiến trúc Cloud và AI đến từ AWS cùng các đại diện cộng đồng FCJ, chia sẻ kinh nghiệm triển khai thực tế và giải quyết những bài toán hệ thống ở quy mô lớn như chị Phúc Khang, anh Bảo Nguyễn, anh Khương Huỳnh, chị Phương Huyền


## Nội dung nổi bật

### 1. Bốn trụ cột và những thách thức khi triển khai AI trong doanh nghiệp (The Four Pillars & Enterprise AI)

**Hệ sinh thái AI toàn diện – More than a Model**

- Xây dựng một hệ thống AI hoàn chỉnh trong doanh nghiệp không chỉ dừng lại ở việc lựa chọn một mô hình AI (Model). Mô hình chỉ là một thành phần trong toàn bộ hệ thống. Để đưa AI vào vận hành thực tế, cần phát triển đồng bộ sáu thành phần cốt lõi:
  - **Data Pipeline:** Xây dựng quy trình thu thập, xử lý, chuẩn hóa và cung cấp dữ liệu cho hệ thống AI.
  - **Security:** Bảo vệ dữ liệu, mô hình và kiểm soát quyền truy cập.
  - **Scalability:** Đảm bảo khả năng mở rộng tài nguyên khi khối lượng yêu cầu tăng lên.
  - **Monitoring:** Theo dõi hoạt động và hiệu suất của hệ thống.
  - **Reliability:** Đảm bảo hệ thống hoạt động ổn định và có khả năng phục hồi khi xảy ra sự cố.
  - **Cost:** Kiểm soát và tối ưu chi phí vận hành.

**An ninh bảo mật – Why Security?**

- Bảo mật là một trong những yêu cầu quan trọng nhất khi triển khai AI trong doanh nghiệp. Nội dung trình bày đề cập đến ba lớp bảo vệ chính:
  - **KMS (Data Privacy):** Sử dụng AWS Key Management Service để quản lý khóa mã hóa, hỗ trợ bảo vệ dữ liệu khách hàng và thông tin nhạy cảm.
  - **IAM (Access Control):** Kiểm soát quyền truy cập vào tài nguyên, xác định rõ ai được phép truy cập, ai được thực thi tác vụ và phạm vi hành động được cấp.
  - **Guardrails (AI-specific Risk):** Kiểm soát những rủi ro đặc thù của AI, đặc biệt là Prompt Injection – hình thức tấn công sử dụng các chỉ dẫn không an toàn nhằm thao túng AI và khiến hệ thống đưa ra phản hồi hoặc quyết định không phù hợp.

**Khả năng mở rộng linh hoạt – Elastic Scalability**

- Hệ thống AI trong doanh nghiệp cần có khả năng tự điều chỉnh tài nguyên theo nhu cầu sử dụng thực tế. Một số dịch vụ AWS được đề cập gồm:
  - **AWS Lambda:** Thực thi logic theo sự kiện mà không cần quản lý máy chủ trực tiếp. Có thể hình dung Lambda như nhân sự thời vụ, chỉ thực hiện công việc khi được yêu cầu.
  - **Auto Scaling:** Tự động tăng hoặc giảm số lượng tài nguyên tính toán dựa trên mức tải của hệ thống.
  - **Load Balancer:** Phân phối lưu lượng truy cập đến các thành phần xử lý nhằm hạn chế tình trạng quá tải tại một điểm.

**Độ tin cậy và tối ưu chi phí – Reliability & Cost**

- **Reliability (Độ tin cậy):** Đảm bảo hệ thống có phương án dự phòng khi xảy ra sự cố, theo nguyên tắc được diễn giả minh họa bằng câu nói *"One oven breaks, a backup is ready"*. Các cơ chế được đề cập gồm Health Check, Retry, Failover và Alarm.
- **Cost Efficiency (Hiệu quả chi phí):** Hạn chế lãng phí tài nguyên khi hệ thống không có lưu lượng truy cập, theo thông điệp *"Don't run everything when empty"*. Các phương pháp được giới thiệu gồm Pay-per-use, Right-sizing và Caching.

**Bộ công cụ đám mây AWS – AWS Toolbox**

- **AWS Lambda:** Xử lý logic theo sự kiện mà không cần trực tiếp quản lý máy chủ, tương tự như nhân viên thời vụ chỉ được huy động khi có công việc.
- **Amazon Bedrock:** Cung cấp khả năng gọi các mô hình nền tảng (Foundation Models) thông qua API, tương tự việc thuê một đầu bếp chuyên nghiệp để xử lý các yêu cầu về AI.
- **Amazon Bedrock AgentCore:** Đóng vai trò là lớp hạ tầng quản lý và điều phối các AI Agent, bao gồm Runtime, Memory và Identity, tương tự như người quản lý điều hành toàn bộ hoạt động của nhà hàng.

**Tối ưu chi phí vận hành AI – Use AI Wisely**

- Không phải tác vụ nào cũng cần sử dụng một mô hình AI lớn và có chi phí cao. Cần lựa chọn mô hình phù hợp với độ phức tạp của từng công việc.
- Diễn giả sử dụng hình ảnh ví von **Head Chef (Orchestrator)** để mô tả mô hình lớn đảm nhận vai trò lập kế hoạch, phân tích và điều phối các công việc.
- Sau đó, những tác vụ cụ thể và đơn giản hơn được chuyển cho các mô hình nhỏ, có chi phí thấp hơn (Small Model/Cheap Model), tương tự các vị trí Main Course, Dessert hoặc Cashier trong nhà hàng.
- Ngoài ra, **Caching** có thể được áp dụng để lưu lại kết quả của những câu hỏi hoặc yêu cầu thường xuyên lặp lại, giúp hạn chế việc gọi lại mô hình AI và giảm chi phí xử lý.

### 2. Những thách thức và bài toán mở rộng AI Agent ở quy mô doanh nghiệp (Scaling Agents Across Enterprise)

**Ba thách thức lớn của Agentic AI**

- **Security & Scalability:** Agent được phép truy cập vào những hệ thống và tài nguyên nào? Hệ thống có thể đáp ứng khối lượng yêu cầu tăng đột biến đến mức nào?
- **Integration & Context:** Agent có thể kết nối với các hệ thống nghiệp vụ thực tế hay không? Có khả năng duy trì ngữ cảnh và sử dụng thông tin trong thời gian dài hay không?
- **Observability & Evaluation:** Doanh nghiệp có thể theo dõi Agent đang thực hiện những hành động gì và đánh giá chính xác chất lượng kết quả mà Agent tạo ra hay không?

**Hai bài toán cốt lõi khi mở rộng hệ thống – Case Study: Cox Automotive**

- **Bài toán 1 – Bảo mật và phân quyền truy cập dữ liệu:**
  - Agent cần truy cập dữ liệu nhạy cảm của khách hàng trên nhiều thương hiệu lớn như Autotrader, Kelley Blue Book, Manheim và Dealertrack.
  - Tuy nhiên, doanh nghiệp chưa có một mô hình bảo mật được chuẩn hóa dành riêng cho Agent.
  - Điều này đặt ra yêu cầu phải thiết lập cơ chế phân quyền theo nguyên tắc **Least Privilege**, trong đó mỗi Agent chỉ được phép truy cập đúng những dữ liệu và tài nguyên cần thiết cho nhiệm vụ của mình.

- **Bài toán 2 – Hạ tầng thực thi và khả năng mở rộng:**
  - Doanh nghiệp thiếu một môi trường tiêu chuẩn để triển khai, thực thi và điều phối các AI Agent.
  - Chưa có kiến trúc tham chiếu (Reference Architecture) và các mô hình triển khai đủ khả năng chứng minh hệ thống có thể chịu tải khi khối lượng công việc tăng đột biến.
  - Vì vậy, cần xây dựng hạ tầng có khả năng mở rộng, quản lý tập trung và đảm bảo tính ổn định khi đưa Agent vào vận hành thực tế.

- **Thông điệp dành cho doanh nghiệp:** *"Làm thế nào để di chuyển với tốc độ của một startup nhưng vẫn duy trì được tính kỷ luật của một doanh nghiệp lớn?"* – Marianne Johnson, EVP & Chief Product Officer, Cox Automotive.

### 3. Kiến trúc Hybrid và tích hợp hệ thống thực tế (Case Study: Mobileye)

**Thực trạng và vấn đề cần giải quyết**

- Theo nội dung được chia sẻ, các kỹ sư có trình độ chuyên môn cao tại Mobileye từng phải dành tới **66% thời gian** chỉ để chuyển đổi qua lại giữa nhiều hệ thống backend nhằm thu thập thông tin và trả lời từng ticket hỗ trợ khách hàng.
- Điều này làm giảm thời gian dành cho những công việc kỹ thuật có giá trị cao hơn, đồng thời khiến quy trình xử lý yêu cầu trở nên phức tạp và mất nhiều thời gian.

**Mô hình kiến trúc Hybrid tích hợp an toàn**

Giải pháp được giới thiệu sử dụng kiến trúc kết hợp giữa hạ tầng On-premises và các dịch vụ AWS AgentCore:

- **On-premises (Hạ tầng nội bộ):**
  - Vận hành một thành phần **Local Orchestrator** có nhiệm vụ lấy thông tin ticket và gửi phản hồi.
  - Hệ thống **Ticket System** được duy trì trong mạng nội bộ và không mở cổng kết nối inbound trực tiếp từ AWS vào hệ thống On-premises.
  - Cách thiết kế này giúp hạn chế nguy cơ truy cập trái phép từ bên ngoài vào mạng nội bộ của doanh nghiệp.

- **AWS AgentCore:**
  - Triển khai **Support Agent** trên **AgentCore Runtime** để xử lý các yêu cầu hỗ trợ khách hàng.
  - Quản lý thông tin chứng thực một cách an toàn thông qua **AWS Secrets Manager**, hạn chế việc để lộ credentials trong quá trình xử lý và tích hợp hệ thống.

- **Mobileye Services:**
  - Sử dụng **Data Pipeline MCP** để truyền các thông tin về trạng thái hoạt động theo thời gian thực (Live Status), Logs và Errors.
  - Kết nối với **LLM Gateway** để quản lý việc sử dụng các mô hình Claude theo hạn mức (Quota) được cấu hình.

**Những điểm nổi bật của kiến trúc**

- Không thiết lập luồng kết nối inbound trực tiếp từ AWS vào mạng nội bộ On-premises. Điều này giúp giảm bề mặt tấn công và hạn chế việc phải mở các cổng truy cập từ bên ngoài.
- Dữ liệu được truy xuất và cập nhật trực tiếp tại thời điểm mô hình xử lý yêu cầu (Inference Time) thông qua giao thức MCP, giúp Agent sử dụng thông tin phù hợp với trạng thái thực tế của hệ thống.
- Toàn bộ quá trình xử lý có thể được theo dõi thông qua cơ chế Tracing, bao gồm các bước:

  `Request → MCP Tool Calls → Reply`

- Việc theo dõi toàn bộ luồng giúp đội ngũ kỹ thuật xác định được yêu cầu đầu vào, các công cụ Agent đã gọi và kết quả phản hồi cuối cùng.

### 4. Giám sát và đánh giá AI Agent (Observability & Evaluation)

**Nguyên lý quan trọng**

- Khác với phần mềm truyền thống, AI Agent không phải lúc nào cũng thể hiện lỗi bằng những thông báo lỗi rõ ràng (Don't throw errors). Một Agent vẫn có thể hoàn thành quá trình xử lý về mặt kỹ thuật nhưng lại đưa ra câu trả lời sai, sử dụng công cụ không phù hợp hoặc suy luận không chính xác.
- Vì vậy, khi triển khai AI Agent, doanh nghiệp cần theo dõi sát sao toàn bộ quá trình hoạt động (**Observe**) và tự động đánh giá chất lượng kết quả (**Evaluate**) trong từng phiên thực thi.

**Bước 1 – Observe (Theo dõi hoạt động)**

- **Ghi nhận toàn bộ luồng tương tác:**
  - Theo dõi các bước từ khi Agent tiếp nhận yêu cầu đến khi hoàn thành nhiệm vụ.
  - Luồng xử lý tổng quát:

    `Request → Tool Call → Tool Call → Reply`

- **Tracing chi tiết từng bước:**
  - Ghi nhận dữ liệu đầu vào (Inputs).
  - Ghi nhận dữ liệu đầu ra (Outputs).
  - Theo dõi độ trễ xử lý (Latency).
  - Theo dõi lượng Token được tiêu thụ trong quá trình thực thi.

- **Các trường hợp thực tế:**
  - **Cox Automotive:** Ghi log các tương tác để phân tích và gỡ lỗi khả năng suy luận (Reasoning) của Agent.
  - **Mobileye:** Thực hiện Tracing chi tiết từng lần gọi công cụ thông qua giao thức MCP, giúp xác định quá trình Agent tương tác với các dịch vụ bên ngoài.

**Bước 2 – Evaluate (Đánh giá chất lượng)**

Sau khi thu thập dữ liệu hoạt động, cần đánh giá xem Agent có thực hiện đúng nhiệm vụ và tạo ra kết quả đáp ứng yêu cầu hay không. Ba phương pháp được giới thiệu gồm:

- **Code Checks:** Sử dụng các quy tắc kiểm tra tự động để xác nhận tính hợp lệ của Schema, cấu trúc các trường dữ liệu và những quy tắc nghiệp vụ được định nghĩa trước.
- **LLM-as-a-Judge:** Sử dụng một mô hình LLM độc lập để đánh giá và chấm điểm câu trả lời của Agent dựa trên bộ tiêu chí (Rubric) đã được thiết lập.
- **Red Teaming:** Giả lập các kịch bản tấn công hoặc tình huống sử dụng không an toàn để kiểm tra khả năng chống chịu của hệ thống trước khi cung cấp cho người dùng thực tế.

**Kết quả thực tế được chia sẻ**

- **Mobileye:** Đặt mục tiêu đạt độ chính xác 95% trước khi xây dựng hệ thống và kết quả thực tế đạt tới **98%** theo nội dung trình bày.
- **Duolingo:** Áp dụng cách đánh giá trực tiếp dựa trên sự khác biệt giữa các kết quả (Diffs), thay vì chỉ so sánh hoặc đánh giá văn bản thuần túy.

Những ví dụ này cho thấy việc đánh giá AI Agent cần được thực hiện theo nhiều tiêu chí, bao gồm tính đúng đắn của dữ liệu, khả năng thực hiện công cụ, độ chính xác của phản hồi và mức độ đáp ứng yêu cầu nghiệp vụ.

### 5. Bộ khung quản lý vận hành AgentCore Runtime và cấu trúc xác thực (Runtime & Universal Auth)

**Vị trí và vai trò của AgentCore**

- **Amazon Bedrock AgentCore** đóng vai trò là lớp hạ tầng cung cấp các năng lực quản lý Agent (Managed Agent Capabilities).
- Thành phần này nằm giữa mô hình AI (Model) và ứng dụng Agent (Agent Application), hỗ trợ kết nối an toàn với các hệ thống nghiệp vụ bên ngoài như Order System.
- Thay vì để từng Agent tự xây dựng toàn bộ cơ chế thực thi, xác thực và kết nối công cụ, doanh nghiệp có thể sử dụng các thành phần được quản lý của AgentCore để chuẩn hóa kiến trúc.

**AgentCore Runtime – Môi trường thực thi Agent**

- Cung cấp hạ tầng tính toán được quản lý (Managed Compute) để triển khai và vận hành AI Agent.
- Hỗ trợ cô lập các phiên làm việc riêng biệt (Isolated Sessions), chẳng hạn Session A và Session B, nhằm hạn chế sự ảnh hưởng và rò rỉ dữ liệu giữa các phiên.
- Có khả năng tự động mở rộng theo nhu cầu xử lý của hệ thống.
- Hỗ trợ phát triển ứng dụng Agent nhanh chóng thông qua **Strands Agents SDK**, giúp xây dựng logic Agent và tích hợp các công cụ cần thiết.

**Khung xác thực năm bước (Universal 5-step Skeleton)**

Phần trình bày giới thiệu một khung xác thực tổng quát nhằm kiểm soát hoạt động của AI Agent khi truy cập vào các hệ thống và tài nguyên doanh nghiệp.

- **Inbound Auth – Xác thực đầu vào:**
  - Xác thực người dùng hoặc ứng dụng khi truy cập vào cổng Agent.
  - Có thể sử dụng JWT hoặc IAM Authorizer để xác minh danh tính và quyền truy cập.
  - Mục tiêu là bảo đảm chỉ những đối tượng hợp lệ mới có thể gửi yêu cầu đến Agent.

- **Outbound Auth – Xác thực đầu ra:**
  - Quản lý việc Agent được phép truy cập các tài nguyên và công cụ bên ngoài.
  - Agent có thể thực hiện hành động thay mặt người dùng (Act on Behalf of User), nhưng phải tuân theo phạm vi ủy quyền được cấp.
  - Cơ chế này giúp kiểm soát việc Agent sử dụng quyền của người dùng khi tương tác với các hệ thống nghiệp vụ.

- **Workload Access Token (WAT) – Mã truy cập của tiến trình làm việc:**
  - Cung cấp định danh kết hợp giữa **Agent Identity** và **User Context**.
  - Ví dụ, một Bearer Token có thể xác nhận rằng Agent #A-1 đang thực hiện một tác vụ thay mặt cho người dùng Guest RU-77.
  - Việc kết hợp danh tính Agent và ngữ cảnh người dùng giúp xác định rõ ai đang thực hiện hành động và hành động đó được thực hiện cho đối tượng nào.
  - Token được lưu trữ trong **Token Vault** an toàn nhằm hạn chế việc lộ thông tin xác thực.

**Bedrock AgentCore Gateway và Identity**

- **Bedrock AgentCore Gateway** và **Identity** cung cấp các thành phần hỗ trợ quản lý hoạt động kết nối, xác thực và sử dụng công cụ của AI Agent.
- Các khả năng được giới thiệu bao gồm:
  - **Tools Creation/Search:** Đăng ký, quản lý và tìm kiếm các công cụ mà Agent có thể sử dụng.
  - **Fine-grained Access Control:** Thiết lập cơ chế phân quyền chi tiết cho từng Agent, người dùng hoặc tài nguyên.
  - **Private Connectivity:** Hỗ trợ kết nối riêng tư nhằm tăng cường bảo mật khi tích hợp với hệ thống bên ngoài.
  - **Token Caching:** Bộ nhớ đệm Token nhằm tối ưu quá trình xác thực và hạn chế các thao tác xử lý lặp lại.
  - **Amazon Cognito Integration:** Tích hợp Amazon Cognito làm Identity Provider để hỗ trợ quản lý danh tính và xác thực người dùng.

### 6. Quản lý ngữ cảnh dài hạn với Amazon Bedrock AgentCore Memory (Context Window & Memory Architecture)

**Cấu trúc Context Window tiêu chuẩn**

- **Context Window** là vùng thông tin mà mô hình AI sử dụng để tiếp nhận và xử lý yêu cầu trong một lần thực thi. Chất lượng của ngữ cảnh có ảnh hưởng trực tiếp đến khả năng hiểu yêu cầu và tạo ra kết quả phù hợp của Agent.
- Theo nội dung trình bày, một Context Window tiêu chuẩn có thể bao gồm:

  - **System Prompt:** Các chỉ dẫn nền tảng xác định vai trò, mục tiêu và nguyên tắc hoạt động của AI thông qua Prompt Engineering.
  - **Instructions:** Những hướng dẫn cụ thể về nhiệm vụ và quy trình xử lý.
  - **Documents:** Tài liệu và nguồn kiến thức được cung cấp thông qua RAG/Knowledge Bases để hỗ trợ Agent truy xuất thông tin.
  - **Memory:** Bộ nhớ lưu trữ các thông tin quan trọng từ những lần tương tác trước. Đây là thành phần cốt lõi giúp tạo ra trải nghiệm cá nhân hóa nhưng thường dễ bị bỏ qua khi thiết kế hệ thống.
  - **Tools:** Các công cụ và khả năng hành động mà Agent được phép sử dụng.
  - **Message History:** Lịch sử hội thoại hiện tại, giúp duy trì ngữ cảnh trong quá trình trao đổi với người dùng.

**Ba trụ cột cốt lõi của AgentCore Memory**

- **Simplified Memory Management – Đơn giản hóa quản lý bộ nhớ:**
  - Hỗ trợ lưu trữ và truy xuất bộ nhớ chỉ với một lượng mã nguồn tương đối nhỏ.
  - Tự động hóa các công đoạn như tạo Vector Embeddings, lưu trữ dữ liệu và hợp nhất bộ nhớ (Memory Consolidation).
  - Hỗ trợ quá trình Reflection để tổng hợp và rút trích thông tin có giá trị từ các lần tương tác trước.

- **Enterprise-grade Security – Bảo mật cấp doanh nghiệp:**
  - Hỗ trợ phân vùng bộ nhớ theo User, Project hoặc Business Unit.
  - Dữ liệu được lưu trữ trong môi trường có mã hóa nhằm tăng cường bảo vệ thông tin.
  - Đảm bảo dữ liệu giữa các đối tượng được phân tách, hạn chế việc truy xuất nhầm dữ liệu của người dùng hoặc dự án khác.
  - Hỗ trợ các phương án kết nối an toàn trong môi trường VPC theo kiến trúc được cấu hình.

- **Deep Customization – Khả năng tùy chỉnh chuyên sâu:**
  - Hỗ trợ tùy chỉnh cách quản lý bộ nhớ ngắn hạn và dài hạn xuyên suốt nhiều Session.
  - Cho phép điều chỉnh các chiến lược trích xuất và lưu trữ bộ nhớ để phù hợp với từng bài toán nghiệp vụ.
  - Mục tiêu là nâng cao độ chính xác, duy trì thông tin liên quan và cải thiện khả năng cá nhân hóa phản hồi của Agent.

**Kiến trúc bộ nhớ hai tầng (Short-term & Long-term Memory Architecture)**

- **Short-term Memory – Bộ nhớ ngắn hạn:**
  - Đồng bộ hóa dữ liệu tin nhắn hội thoại và trạng thái phiên làm việc (Session State) theo thời gian thực.
  - Giúp Agent duy trì thông tin trong phiên hiện tại mà không cần người dùng liên tục cung cấp lại dữ liệu đã trao đổi.
  - Ví dụ, khi người dùng yêu cầu Agent xử lý một đơn hàng, các thông tin về mã đơn, trạng thái và nội dung trao đổi trong phiên được duy trì để phục vụ những bước tiếp theo.

- **Long-term Memory – Bộ nhớ dài hạn:**
  - Tự động trích xuất thông tin theo cơ chế bất đồng bộ từ Short-term Memory để hình thành tri thức có thể tái sử dụng trong các phiên sau.
  - Các chiến lược trích xuất bộ nhớ được giới thiệu bao gồm:
    - **Summarization:** Tóm tắt nội dung hội thoại nhằm giữ lại những thông tin quan trọng.
    - **User Preferences:** Ghi nhớ sở thích và thói quen của người dùng.
    - **Episodic:** Ghi nhận chuỗi sự kiện và các bước thực hiện nhiệm vụ trong những lần tương tác.
    - **Semantic:** Lưu trữ tri thức, sự thật và các thông tin có ý nghĩa ổn định.
    - **Custom Strategy Hydration:** Tùy chỉnh chiến lược truy xuất và đưa thông tin bộ nhớ vào ngữ cảnh của Agent thông qua Batch API.

## Những kiến thức và kinh nghiệm học được

### Tư duy thiết kế

- **Hệ sinh thái toàn diện – More than a Model:** Khi xây dựng AI Agent cho doanh nghiệp, không nên xem Model là toàn bộ hệ thống. Mô hình AI chỉ là một thành phần trong kiến trúc tổng thể, bao gồm Data Pipeline, Security, Scalability, Monitoring, Reliability và Cost.
- **Business-First và Security-First:** Mọi thiết kế Agent cần xuất phát từ nhu cầu nghiệp vụ thực tế, đồng thời tuân thủ nguyên tắc phân quyền tối thiểu (Least Privilege), bảo vệ dữ liệu khách hàng và ngăn ngừa các rủi ro như Prompt Injection ngay từ giai đoạn thiết kế.
- **Phân tách mô hình hợp lý – Use AI Wisely:** Áp dụng tư duy "Head Chef", trong đó mô hình lớn đóng vai trò điều phối (Orchestrator), phân tích yêu cầu và lập kế hoạch; các tác vụ thực thi đơn giản hơn được chuyển cho những mô hình nhỏ, có chi phí thấp hơn nhằm tối ưu chi phí và độ trễ.

### Kiến trúc kỹ thuật

- **Hạ tầng Agentic chuẩn hóa (Amazon Bedrock AgentCore):** Hiểu được cơ chế hoạt động của AgentCore Runtime trong việc quản lý tài nguyên tính toán và cô lập Session; AgentCore Gateway trong việc quản lý xác thực Inbound/Outbound và Workload Access Token (WAT); cùng AgentCore Memory trong việc lưu trữ và quản lý ngữ cảnh.
- **Kiến trúc Hybrid an toàn:** Nắm được cách thiết kế luồng tích hợp giữa hệ thống On-premises và Cloud Agent thông qua giao thức MCP và AWS Secrets Manager, hạn chế việc phải mở cổng kết nối inbound vào mạng nội bộ.
- **Quy trình xác thực năm bước (Universal Auth Skeleton):** Hiểu cách sử dụng Workload Access Token (WAT) kết hợp định danh Agent và ngữ cảnh User để quản lý việc truy cập tài nguyên doanh nghiệp một cách hợp lệ, an toàn và có thể kiểm toán.

### Chiến lược và công nghệ hiện đại hóa

- **Tự động hóa kiểm thử và chấm điểm (Observability & Evaluation):** Chuyển từ phương pháp kiểm thử thủ công sang quy trình tự động gồm hai bước:
  - **Observe:** Theo dõi và ghi nhận chi tiết từng Request, Tool Call, độ trễ và lượng Token tiêu thụ.
  - **Evaluate:** Đánh giá chất lượng kết quả thông qua Code Checks, LLM-as-a-Judge và Red Teaming.
- **Tối ưu ngữ cảnh AI với kiến trúc Memory hai tầng:** Kết hợp Short-term Memory để duy trì hội thoại hiện tại và Long-term Memory để tự động trích xuất tri thức dài hạn như Semantic, Episodic và User Preferences. Cách tiếp cận này giúp Agent duy trì ngữ cảnh cá nhân hóa, nâng cao chất lượng phản hồi và sử dụng tài nguyên xử lý hiệu quả hơn.

### Ứng dụng kiến thức vào công việc

- **Triển khai AI Agent hỗ trợ kỹ thuật và chăm sóc khách hàng:** Có thể áp dụng mô hình kiến trúc Hybrid được giới thiệu trong trường hợp Mobileye để kết nối hệ thống Ticket nội bộ với Cloud Agent thông qua giao thức MCP. Agent có thể hỗ trợ thu thập thông tin, phân tích trạng thái và đề xuất phản hồi, qua đó giảm tải những công việc lặp lại cho đội ngũ kỹ thuật.
- **Chuẩn hóa hạ tầng chạy Agent trên AWS:** Sử dụng Amazon Bedrock AgentCore Runtime kết hợp với Strands Agents SDK để xây dựng, đóng gói, triển khai và mở rộng các AI Agent trong môi trường doanh nghiệp.
- **Cấu hình bảo mật và phân quyền cho Agent:** Tích hợp Bedrock AgentCore Gateway cùng cơ chế Workload Access Token (WAT) để quản lý hoạt động ủy quyền an toàn khi Agent truy cập API hoặc Database nội bộ. Cần đảm bảo mỗi Agent chỉ được cấp đúng quyền cần thiết cho nhiệm vụ được giao.
- **Xây dựng hệ thống giám sát và đánh giá tự động:** Thiết lập quy trình Tracing chi tiết các thông tin đầu vào, đầu ra, độ trễ và lượng Token tiêu thụ. Đồng thời, ứng dụng phương pháp LLM-as-a-Judge để đánh giá chất lượng câu trả lời của Agent trước khi đưa hệ thống vào Production.
- **Tích hợp bộ nhớ dài hạn (AgentCore Memory):** Xây dựng cơ chế lưu trữ và phân vùng bộ nhớ theo người dùng hoặc dự án trong kiến trúc phù hợp. Tự động hóa quá trình trích xuất tri thức dài hạn theo chiến lược Semantic và Episodic, giúp Agent duy trì ngữ cảnh cá nhân hóa cho từng người dùng trong những lần tương tác tiếp theo.

## Trải nghiệm khi tham gia sự kiện

### Học hỏi từ các diễn giả có chuyên môn cao

- Các diễn giả và chuyên gia giải pháp đã chia sẻ nhiều kinh nghiệm thực tế từ những dự án quy mô lớn tại Cox Automotive, Mobileye và Duolingo. Qua đó, người tham gia có cơ hội hiểu rõ hơn các vấn đề về bảo mật, khả năng mở rộng, tích hợp hệ thống và giám sát khi đưa AI Agent vào môi trường Production.
- Những ví dụ thực tế giúp làm rõ sự khác biệt giữa việc xây dựng một mô hình AI thử nghiệm và triển khai một hệ thống Agentic AI đáp ứng các yêu cầu vận hành của doanh nghiệp.

### Trải nghiệm kiến trúc và công nghệ thực tế

- Trực tiếp tìm hiểu các mô hình kiến trúc tham chiếu (Reference Architecture), đặc biệt là luồng xác thực Inbound/Outbound Auth, cơ chế hoạt động của Workload Access Token (WAT) và giao thức MCP trong việc kết nối, trao đổi dữ liệu giữa Agent với các hệ thống bên ngoài.
- Hiểu rõ hơn vai trò của Runtime, Gateway và Memory trong việc xây dựng một hệ thống Agent có khả năng vận hành an toàn và duy trì ngữ cảnh.

### Tiếp cận các công cụ hiện đại

- Có cơ hội tìm hiểu và tiếp cận hệ sinh thái quản lý AI Agent của AWS thông qua **Amazon Bedrock AgentCore**, bao gồm các thành phần Runtime, Gateway, Memory và Evaluations.
- Nhận thức rõ hơn về khả năng ứng dụng các công cụ này trong việc chuẩn hóa hạ tầng thực thi, xác thực, quản lý bộ nhớ và đánh giá chất lượng AI Agent.

### Kết nối và trao đổi kiến thức

- Buổi workshop tạo ra không gian trao đổi giữa các kỹ sư Cloud, chuyên gia bảo mật và nhà phát triển AI về những thách thức khi triển khai AI Agent trong môi trường doanh nghiệp.
- Các nội dung thảo luận tập trung vào việc cân bằng giữa tốc độ đổi mới của startup và yêu cầu quản trị, bảo mật, tính ổn định của các tổ chức lớn.

## Bài học rút ra

- AI Agent không đơn thuần là một mô hình LLM hoạt động độc lập mà là một hệ thống hạ tầng phức tạp. Để vận hành hiệu quả trong môi trường doanh nghiệp, cần có sự kết hợp chặt chẽ giữa môi trường thực thi (**Runtime**), cơ chế kết nối và xác thực (**Gateway/Auth**), quản lý ngữ cảnh (**Memory**) và hoạt động giám sát, đánh giá liên tục (**Observability & Evaluation**).
- Bên cạnh khả năng xử lý thông minh, một hệ thống Agent cần đảm bảo các yêu cầu về bảo mật dữ liệu, phân quyền truy cập, khả năng mở rộng, độ tin cậy và tối ưu chi phí.
- Người phát triển cần có tư duy thiết kế hệ thống tổng thể, hiểu rõ giới hạn của AI và xây dựng cơ chế kiểm soát phù hợp trước khi đưa Agent vào vận hành thực tế.

## Một số hình ảnh khi tham gia sự kiện
![Ảnh tham gia sư kiện](../../../images/event3_1.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_2.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_3.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_18.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_19.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_20.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_21.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_22.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_23.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_23.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_24.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_25.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_26.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_27.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_28.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_29.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_30.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_31.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_32.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_33.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_34.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_35.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_36.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_37.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_38.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_39.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_40.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_41.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_42.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_43.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_44.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_45.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_46.jpg)
![Ảnh tham gia sư kiện](../../../images/event3_47.jpg)