---
title: "Event 1"
date: 2026-10-02
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# BÀI THU HOẠCH SỰ KIỆN
## FIRESIDE CHAT WITH DR. WERNER: NAVIGATING THE FUTURE OF CLOUD & AI IN VIETNAM

### 1. Mục đích của sự kiện

Sự kiện *Fireside Chat with Dr. Werner Vogels: Navigating the Future of Cloud & AI in Vietnam* được tổ chức nhằm tạo cơ hội để sinh viên, lập trình viên, kỹ sư công nghệ và cộng đồng AWS tại Việt Nam tiếp cận những chia sẻ thực tiễn từ một trong những chuyên gia công nghệ hàng đầu thế giới. Thông qua những câu chuyện và kinh nghiệm làm việc tại Amazon, sự kiện hướng đến các mục tiêu chính sau:

- **Chia sẻ kinh nghiệm xây dựng và vận hành hệ thống quy mô lớn:** Giúp người tham dự hiểu rõ quá trình Amazon giải quyết những thách thức về cơ sở dữ liệu, hệ thống phân tán, khả năng mở rộng và tính sẵn sàng của dịch vụ. Qua đó, người nghe có thêm góc nhìn thực tế về cách thiết kế những hệ thống có khả năng hoạt động ổn định trước lưu lượng truy cập lớn và các sự cố hạ tầng.

- **Định hướng tư duy phát triển trong kỷ nguyên Cloud và AI:** Cập nhật những thay đổi trong ngành công nghệ, đặc biệt là sự phát triển của điện toán đám mây và trí tuệ nhân tạo. Sự kiện nhấn mạnh rằng lập trình viên không chỉ cần thành thạo công cụ mà còn phải hiểu vấn đề, có tư duy hệ thống và biết lựa chọn công nghệ phù hợp với nhu cầu thực tế.

- **Giới thiệu hình mẫu Renaissance Developer:** Giúp các kỹ sư phần mềm nhận diện những năng lực cần thiết để phát triển lâu dài trong ngành công nghệ, bao gồm khả năng tự học, tư duy tổng thể, tinh thần trách nhiệm, chuyên môn đa lĩnh vực và kỹ năng giao tiếp.

- **Làm rõ vai trò của con người trong thời đại AI:** Thảo luận về cách AI hỗ trợ quá trình phát triển phần mềm, từ xây dựng bản mẫu đến sinh mã nguồn. Đồng thời, nhấn mạnh rằng AI không thay thế trách nhiệm của kỹ sư đối với sản phẩm mà còn đòi hỏi con người phải nâng cao khả năng đánh giá, kiểm chứng và kiểm soát chất lượng.

- **Khơi dậy tinh thần đổi mới và niềm tự hào nghề nghiệp:** Truyền cảm hứng để những người làm công nghệ chủ động học hỏi, thử nghiệm những phương pháp mới và tạo ra các sản phẩm có giá trị thực tế cho khách hàng và cộng đồng.

### 2. Danh sách diễn giả

**Dr. Werner Vogels**
- Chức vụ: Phó Chủ tịch (Vice President) và Giám đốc Công nghệ (Chief Technology Officer – CTO) tại Amazon.com.
- Ông là chuyên gia trong lĩnh vực hệ thống phân tán (Distributed Systems), từng tham gia nghiên cứu và giảng dạy tại Đại học Cornell trước khi gia nhập Amazon.
- Với hơn hai thập kỷ kinh nghiệm xây dựng và vận hành hạ tầng công nghệ quy mô lớn, ông có nhiều đóng góp quan trọng trong việc định hình văn hóa kỹ thuật và nền tảng công nghệ của Amazon.
- Nội dung chia sẻ tập trung vào lịch sử phát triển hạ tầng Amazon, kiến trúc hệ thống phân tán, văn hóa kỹ thuật, tương lai của AI và những năng lực mà lập trình viên cần phát triển.

**Người dẫn chương trình / Moderator**
- Đại diện ban tổ chức và cộng đồng công nghệ AWS tại Việt Nam.
- Đóng vai trò kết nối diễn giả với người tham dự, điều phối nội dung trao đổi và đặt ra những câu hỏi liên quan đến Cloud Computing, AI, kỹ thuật phần mềm cũng như định hướng nghề nghiệp.

### 3. Nội dung nổi bật

#### 3.1. Lịch sử phát triển AWS, Dynamo và văn hóa kỹ thuật Amazon

**a. Sự cố cơ sở dữ liệu ngày 12/12 và bài học về khả năng mở rộng**

Một trong những câu chuyện đáng chú ý nhất mà Dr. Werner Vogels chia sẻ là sự cố nghiêm trọng xảy ra tại Amazon vào ngày 12/12/2004, trong giai đoạn cao điểm mua sắm trước Giáng sinh.

Thời điểm đó, Amazon triển khai chương trình miễn phí vận chuyển cho đơn hàng từ 25 USD. Do thời gian giao hàng có thể kéo dài khoảng hai tuần, ngày 12/12 trở thành hạn cuối quan trọng để khách hàng đặt hàng và kịp nhận sản phẩm trước Giáng sinh. Lượng truy cập và giao dịch tăng đột biến đã khiến cụm cơ sở dữ liệu Oracle RAC (Real Application Clusters) gặp lỗi ở quy mô tải lớn.

Sự cố khiến hệ thống kinh doanh của Amazon bị gián đoạn nghiêm trọng trong khoảng 12 giờ, gây thiệt hại hàng triệu USD. Khi đại diện nhà cung cấp phần mềm đến làm việc, thay vì đưa ra lời xin lỗi, họ nhận xét rằng Amazon đáng lẽ phải kiểm thử hệ thống tốt hơn.

Mặc dù phản hồi này gây thất vọng, Werner Vogels thừa nhận rằng nhà cung cấp cũng có lý do, bởi Amazon đang sử dụng công nghệ thương mại vượt xa quy mô và giới hạn thiết kế ban đầu của nó.

Sự cố đã đặt ra một bài học quan trọng: không thể mặc định rằng một giải pháp công nghệ phổ biến trên thị trường sẽ luôn phù hợp với mọi quy mô hệ thống. Khi nhu cầu phát triển vượt quá khả năng của các giải pháp hiện có, doanh nghiệp cần đánh giá lại kiến trúc và chủ động xây dựng những giải pháp phù hợp hơn.

**b. Phân tích mô hình truy vấn và sự hình thành Dynamo**

Sau sự cố, đội ngũ kỹ thuật Amazon tiến hành phân tích cách các ứng dụng thực sự sử dụng cơ sở dữ liệu. Kết quả cho thấy:

- **70%** khối lượng truy vấn chủ yếu là thao tác Key-Value, chẳng hạn lấy thông tin giỏ hàng dựa trên Customer ID.
- **20%** liên quan đến các bảng đơn lẻ, không cần thực hiện những thao tác quan hệ phức tạp.
- Chỉ khoảng **10%** thực sự cần các tính năng của cơ sở dữ liệu quan hệ.

Từ kết quả này, Amazon nhận ra rằng việc sử dụng cơ sở dữ liệu quan hệ cho tất cả các loại dữ liệu và truy vấn không phải lúc nào cũng là lựa chọn tối ưu.

Đội ngũ đã phát triển hệ thống lưu trữ Key-Value phân tán có tên Dynamo, tập trung vào khả năng mở rộng, tính sẵn sàng và khả năng chịu lỗi. Năm 2007, Amazon công bố tài liệu nghiên cứu về Dynamo, trình bày những nguyên tắc thiết kế hệ thống này.

Đến ngày 18/01/2012, AWS chính thức ra mắt Amazon DynamoDB – dịch vụ cơ sở dữ liệu NoSQL được quản lý hoàn toàn (Fully Managed), phát triển dựa trên những kinh nghiệm và nguyên tắc thiết kế từ Dynamo cùng quá trình vận hành các hệ thống dữ liệu quy mô lớn.

Câu chuyện này cho thấy việc lựa chọn kiến trúc cơ sở dữ liệu cần xuất phát từ đặc điểm truy cập dữ liệu và yêu cầu thực tế của ứng dụng, thay vì chỉ lựa chọn công nghệ theo xu hướng.

**c. Kỷ luật đo lường hiệu năng với P99.9**

Werner Vogels nhấn mạnh tầm quan trọng của việc đo lường độ trễ (Latency) trong hệ thống phân tán.

Thay vì chỉ quan tâm đến độ trễ trung bình hoặc Median Latency, đội ngũ kỹ thuật cần quan sát các phân vị cao như P99.9 (99.9th Percentile).

P99.9 thể hiện mức độ trễ mà 99.9% yêu cầu có thời gian phản hồi bằng hoặc thấp hơn giá trị đó. Chỉ số này giúp phát hiện những yêu cầu có thời gian xử lý rất chậm, vốn có thể bị che khuất khi chỉ nhìn vào giá trị trung bình.

Ví dụ, một ứng dụng có thời gian phản hồi trung bình rất tốt nhưng vẫn có một nhóm nhỏ người dùng thường xuyên phải chờ đợi lâu. Nếu chỉ theo dõi mức trung bình, đội ngũ kỹ thuật có thể không nhận diện được vấn đề.

Do đó, việc theo dõi các phân vị độ trễ giúp kỹ sư đánh giá trải nghiệm người dùng toàn diện hơn và xác định những điểm nghẽn cần cải thiện.

**d. Loại bỏ điểm lỗi đơn và thực hành GameDays**

Một nguyên tắc quan trọng trong kiến trúc hệ thống phân tán là *Everything Fails All the Time* – mọi thành phần đều có thể gặp sự cố.

Amazon xây dựng hệ thống với giả định rằng một hoặc nhiều Data Center có thể ngừng hoạt động. Thay vì chỉ tập trung vào việc ngăn chặn mọi sự cố, đội ngũ kỹ thuật cần thiết kế hệ thống có khả năng tiếp tục hoạt động khi một thành phần bị lỗi.

Để kiểm chứng khả năng chịu lỗi, Amazon áp dụng hoạt động GameDays. Đây là những buổi diễn tập kỹ thuật trong đó đội ngũ chủ động tạo ra các tình huống lỗi, chẳng hạn như ngắt kết nối một Data Center, nhằm kiểm tra khả năng chuyển đổi dự phòng (Failover).

Thông qua các bài kiểm tra này, nhóm kỹ thuật có thể phát hiện những quy trình vẫn còn phụ thuộc vào thao tác thủ công, cải thiện khả năng tự động chuyển đổi và chuẩn bị phương án đồng bộ dữ liệu khi hệ thống phục hồi.

Bài học rút ra là tính sẵn sàng cao không chỉ đến từ việc xây dựng kiến trúc dự phòng mà còn phải được kiểm chứng bằng những tình huống sự cố thực tế.

**e. Sự thay đổi mô hình kinh doanh của điện toán đám mây**

Một đóng góp quan trọng của AWS là thay đổi cách doanh nghiệp tiếp cận và sử dụng hạ tầng công nghệ.

Trước đây, việc đầu tư hạ tầng CNTT thường đòi hỏi doanh nghiệp phải mua sắm máy chủ, thiết bị mạng, phần mềm bản quyền và ký những hợp đồng có thời hạn dài. Mô hình này khiến doanh nghiệp phải đầu tư khoản chi phí ban đầu lớn và khó linh hoạt khi nhu cầu thay đổi.

AWS thúc đẩy mô hình Pay-as-you-go, cho phép khách hàng sử dụng tài nguyên theo nhu cầu và thanh toán dựa trên mức sử dụng hoặc hình thức định giá của dịch vụ.

Nhờ đó, doanh nghiệp có thể bắt đầu với quy mô nhỏ, mở rộng khi cần thiết và hạn chế việc phải đầu tư trước quá nhiều tài nguyên chưa sử dụng.

Đây cũng là một trong những nền tảng quan trọng giúp điện toán đám mây trở nên phổ biến, mang lại sự linh hoạt và khả năng tiếp cận hạ tầng công nghệ cho nhiều tổ chức hơn.

#### 3.2. Chân dung lập trình viên thời đại Phục hưng – The Renaissance Developer

Bên cạnh những câu chuyện về kiến trúc hệ thống, Dr. Werner Vogels dành nhiều sự quan tâm đến việc định hình năng lực của kỹ sư phần mềm trong tương lai.

Ông đề cập đến hình mẫu **The Renaissance Developer**, tức một lập trình viên không chỉ giỏi chuyên môn trong một lĩnh vực mà còn sở hữu kiến thức rộng, có khả năng nhìn nhận bài toán tổng thể và thích nghi với những thay đổi liên tục của công nghệ.

Những phẩm chất quan trọng bao gồm:

**a. Học hỏi liên tục (Continuous Learning)**

Ngành công nghệ thay đổi rất nhanh. Những ngôn ngữ lập trình và công cụ từng phổ biến như Pascal, COBOL, Assembly, C/C++ hay các IDE truyền thống có thể dần được thay thế bởi những công nghệ và phương pháp phát triển mới.

Ngày nay, lập trình viên có thể làm việc với Python, Rust, các công cụ hiện đại và những nền tảng hỗ trợ lập trình bằng AI. Tuy nhiên, không có công nghệ nào đảm bảo sẽ giữ vị trí quan trọng mãi mãi.

Vì vậy, kỹ sư cần xem việc học tập là một quá trình lâu dài, chủ động cập nhật kiến thức và sẵn sàng thay đổi cách làm việc khi xuất hiện những giải pháp tốt hơn.

Quan điểm này gắn liền với câu nói nổi tiếng thường được nhắc đến của Đề đốc Grace Hopper: *“The most dangerous phrase in the language is: We've always done it this way.”*

Thông điệp ở đây là không nên duy trì một phương pháp chỉ vì nó đã được sử dụng trong quá khứ, mà cần liên tục đánh giá để tìm ra cách làm hiệu quả hơn.

**b. Tư duy hệ thống (Systems Thinking)**

Một lập trình viên giỏi không nên chỉ tập trung vào đoạn code hoặc chức năng mà mình đang phụ trách.

Trong một hệ thống hiện đại, đặc biệt là kiến trúc Microservices, mỗi thành phần đều có mối liên hệ và phụ thuộc với những thành phần khác.

Ví dụ, một chức năng trên giao diện có thể phụ thuộc vào Backend API, cơ sở dữ liệu, dịch vụ xác thực và một hệ thống AI bên ngoài. Nếu một thành phần gặp sự cố, toàn bộ luồng nghiệp vụ có thể bị ảnh hưởng.

Do đó, kỹ sư cần hiểu cách các thành phần tương tác, dữ liệu được truyền và xử lý như thế nào, cũng như ảnh hưởng của từng thay đổi đối với toàn hệ thống.

**c. Tinh thần sở hữu và trách nhiệm (Ownership)**

Một trong những thông điệp quan trọng là người phát triển phần mềm phải chịu trách nhiệm đối với sản phẩm mà mình xây dựng và vận hành.

Ngay cả khi một phần mã nguồn được tạo ra bởi AI hoặc AI Agent, người sử dụng vẫn phải kiểm tra tính chính xác, bảo mật và mức độ phù hợp của kết quả.

Không thể đổ trách nhiệm cho AI khi hệ thống xảy ra lỗi, rò rỉ dữ liệu hoặc gây ảnh hưởng đến khách hàng.

Tinh thần Ownership đòi hỏi lập trình viên phải theo dõi sản phẩm xuyên suốt vòng đời phát triển, từ thiết kế, lập trình, kiểm thử đến triển khai và vận hành.

**d. Chuyên môn sâu kết hợp kiến thức đa lĩnh vực (T-shaped Expertise)**

Mô hình T-shaped Developer đề cao việc phát triển đồng thời hai nhóm năng lực:

- Chuyên môn sâu trong một lĩnh vực nhất định, chẳng hạn Frontend, Backend, Database, Cloud hoặc AI.
- Kiến thức rộng về những lĩnh vực có liên quan để hiểu cách toàn bộ hệ thống vận hành.

Ví dụ, một Backend Developer không nhất thiết phải trở thành chuyên gia thiết kế giao diện, nhưng cần hiểu cách Frontend tương tác với API, cách dữ liệu được lưu trữ và những yêu cầu từ phía người dùng.

Tư duy này giúp các thành viên phối hợp tốt hơn, giảm sự phụ thuộc giữa các bộ phận và tạo ra sản phẩm có chất lượng tổng thể cao hơn.

**e. Kỹ năng giao tiếp (Communication)**

Giao tiếp là một năng lực thường bị đánh giá thấp nhưng có ảnh hưởng rất lớn đến hiệu quả công việc của kỹ sư.

Khi khách hàng hoặc bộ phận kinh doanh đưa ra yêu cầu, lập trình viên không nên lập tức lựa chọn công nghệ để triển khai mà cần tìm hiểu vấn đề thực sự cần giải quyết.

Ví dụ, khi khách hàng đề xuất tích hợp AI, kỹ sư cần trao đổi để xác định mục tiêu là tự động hóa công việc, phân loại dữ liệu, nhận diện hình ảnh hay cải thiện trải nghiệm người dùng.

Ngoài ra, kỹ năng giao tiếp còn giúp kỹ sư giải thích các quyết định kỹ thuật bằng ngôn ngữ dễ hiểu, đặc biệt khi thảo luận về sự đánh đổi giữa chi phí, hiệu năng và độ sẵn sàng với bộ phận kinh doanh.

**f. Văn hóa nhóm nhỏ và khả năng phối hợp**

Amazon còn đề cao mô hình Two-Pizza Teams, trong đó mỗi nhóm được tổ chức đủ nhỏ để duy trì khả năng tự chủ, giao tiếp trực tiếp và ra quyết định nhanh chóng.

Thay vì phân chia công việc qua quá nhiều cấp quản lý, nhóm cần có khả năng chịu trách nhiệm đối với một phần sản phẩm hoặc nghiệp vụ từ lúc xây dựng đến khi vận hành.

Mô hình này khuyến khích tinh thần Ownership, tăng tính minh bạch và giảm thời gian trao đổi giữa các bộ phận.

**g. Tư duy đánh đổi giữa chi phí và độ sẵn sàng (Availability Trade-offs)**

Một hệ thống không nhất thiết phải có cùng một mức độ sẵn sàng cho tất cả chức năng.

Trong phần trao đổi, Werner Vogels đưa ra góc nhìn về việc phân loại các tính năng theo mức độ quan trọng đối với hoạt động kinh doanh.

Chẳng hạn:

- Các chức năng cốt lõi như Search, Browse, Checkout, Cart và Reviews cần độ sẵn sàng rất cao, có thể hướng đến mức 99.99%.
- Các chức năng hỗ trợ như Recommendations có thể chấp nhận mức độ sẵn sàng thấp hơn, tùy thuộc vào tác động đối với trải nghiệm khách hàng.
- Những chức năng ít ảnh hưởng trực tiếp đến giao dịch, chẳng hạn danh sách Bestseller, có thể chấp nhận gián đoạn trong một khoảng thời gian nhất định mà không làm ngừng toàn bộ hoạt động kinh doanh.

Những con số này là ví dụ minh họa cho quá trình đánh giá yêu cầu dịch vụ, không phải tiêu chuẩn bắt buộc áp dụng cho mọi hệ thống.

Thông qua đó, kỹ sư cần biết phân tích mức độ quan trọng của từng chức năng để tư vấn kiến trúc phù hợp, tránh đầu tư quá nhiều chi phí cho những thành phần không thực sự cần độ sẵn sàng cao.

#### 3.3. Định hướng AI, Prototyping và trách nhiệm kỹ thuật

**a. AI là một công cụ trong hộp công cụ của lập trình viên**

Dr. Werner Vogels nhấn mạnh rằng AI không phải là một khái niệm hoàn toàn mới. Lĩnh vực trí tuệ nhân tạo đã được hình thành từ giữa thế kỷ XX và tiếp tục phát triển qua nhiều giai đoạn.

Điều quan trọng không phải là sử dụng AI trong mọi tình huống, mà là lựa chọn đúng công cụ cho đúng vấn đề.

Ví dụ, đối với một bài toán phân tích hình ảnh có yêu cầu cụ thể, kỹ sư có thể cân nhắc sử dụng các dịch vụ Computer Vision chuyên dụng như Amazon Rekognition thay vì mặc định sử dụng một mô hình Generative AI có chi phí và năng lực xử lý không cần thiết cho bài toán.

Điều này thể hiện tư duy lựa chọn công nghệ dựa trên yêu cầu thực tế, hiệu quả và chi phí.

**b. AI thay đổi quy trình xây dựng Prototype**

Trước đây, việc xây dựng một bản mẫu phần mềm có thể mất nhiều ngày hoặc nhiều tuần do phải thực hiện nhiều công đoạn thiết kế, lập trình và hoàn thiện.

Với sự hỗ trợ của AI, thời gian tạo Prototype có thể được rút ngắn đáng kể, từ vài tuần xuống còn vài giờ trong những trường hợp phù hợp.

Nhờ đó, một cá nhân hoặc nhóm nhỏ có thể nhanh chóng thử nghiệm ý tưởng, xây dựng giao diện, kiểm chứng luồng hoạt động và đánh giá tính khả thi trước khi đầu tư nguồn lực lớn hơn.

Tuy nhiên, cần phân biệt rõ Prototype và sản phẩm hoàn chỉnh. Một bản mẫu hoạt động được chưa đồng nghĩa với việc nó đã đáp ứng các yêu cầu về bảo mật, hiệu năng, khả năng mở rộng và độ ổn định khi đưa vào thực tế.

Các phương pháp phát triển hướng đến khách hàng như Working Backwards và tài liệu PR/FAQ vẫn có vai trò quan trọng trong việc xác định vấn đề cần giải quyết, giá trị sản phẩm và trải nghiệm người dùng.

**c. AI như một trình biên dịch ngôn ngữ tự nhiên**

Một cách so sánh đáng chú ý trong buổi trao đổi là AI có thể được xem như một trình biên dịch nhận đầu vào là ngôn ngữ tự nhiên.

Lập trình viên mô tả yêu cầu bằng ngôn ngữ thông thường, sau đó AI chuyển đổi yêu cầu đó thành mã nguồn hoặc giải pháp kỹ thuật.

Tuy nhiên, ngôn ngữ tự nhiên của con người thường không hoàn toàn chính xác hoặc đầy đủ. Do đó, kết quả do AI tạo ra vẫn có thể chứa lỗi logic, lỗi bảo mật, thiếu các trường hợp ngoại lệ hoặc chưa tối ưu về hiệu năng.

Kỹ sư cần hiểu rằng AI hỗ trợ quá trình tạo ra mã nguồn nhưng không thay thế được việc kiểm chứng kết quả.

**d. Code Review và kiểm soát rủi ro từ mã nguồn AI**

Khi ứng dụng AI vào phát triển phần mềm, hoạt động Code Review càng trở nên quan trọng.

Không phải đoạn code nào cũng có mức độ rủi ro giống nhau. Đội ngũ kỹ thuật cần đánh giá mức độ ảnh hưởng nếu một đoạn code hoạt động sai.

Đối với những thành phần liên quan đến:
- Thông tin nhận dạng cá nhân (PII).
- Dữ liệu tài chính và giao dịch.
- Hồ sơ sức khỏe và dữ liệu nhạy cảm.
- Cơ chế xác thực và phân quyền.
- Những chức năng quan trọng trong hoạt động kinh doanh.

Việc kiểm tra cần được thực hiện nghiêm ngặt hơn, bao gồm kiểm tra logic, quyền truy cập, khả năng bảo mật, các trường hợp ngoại lệ và tính chính xác của dữ liệu.

Thông điệp quan trọng là tốc độ tạo mã nguồn có thể tăng lên nhờ AI, nhưng trách nhiệm bảo đảm chất lượng sản phẩm vẫn thuộc về đội ngũ kỹ thuật.

**e. Niềm tự hào nghề nghiệp và những giá trị độc bản của con người**

Một nội dung có ý nghĩa sâu sắc trong buổi trao đổi là niềm tự hào của những người làm kỹ thuật.

Rất nhiều thành tựu công nghệ quan trọng diễn ra phía sau những giao diện mà người dùng nhìn thấy mỗi ngày. Đó có thể là hệ thống tự động hóa kho hàng, các nền tảng xử lý lượng dữ liệu khổng lồ hoặc những cơ chế phát hiện hoạt động gian lận.

Người dùng có thể không biết hệ thống phía sau được xây dựng phức tạp như thế nào, nhưng chính những công việc thầm lặng đó giúp dịch vụ hoạt động ổn định và tạo ra giá trị thực tế.

Theo Werner Vogels, AI có thể hỗ trợ con người thực hiện nhiều công việc lặp đi lặp lại, nhưng những năng lực quan trọng như khả năng đánh giá (Judgment), sự thấu hiểu (Insight), tính sáng tạo (Creativity) và sự đồng cảm (Empathy) vẫn giữ vai trò đặc biệt.

Vì vậy, lập trình viên không nên chỉ xem bản thân là người viết code mà cần trở thành người giải quyết vấn đề, chịu trách nhiệm và tạo ra những sản phẩm có ý nghĩa.

### 4. Những gì học được từ sự kiện

Qua những nội dung được chia sẻ, em rút ra một số kiến thức và bài học quan trọng về tư duy phát triển phần mềm, kiến trúc hệ thống và định hướng nghề nghiệp.

**4.1. Tư duy thiết kế và phát triển sản phẩm**

- **Lấy khách hàng làm trung tâm (Customer-centric):** Công nghệ chỉ thực sự có giá trị khi giải quyết được nhu cầu cụ thể. Trước khi lựa chọn công nghệ, cần xác định rõ người dùng đang gặp vấn đề gì và sản phẩm cần mang lại giá trị nào.
- **Tư duy hệ thống:** Không nên đánh giá một chức năng một cách độc lập mà cần xem xét sự tương tác giữa Frontend, Backend, Database và những dịch vụ bên ngoài.
- **Tinh thần Ownership:** Người phát triển phải chịu trách nhiệm xuyên suốt đối với sản phẩm, từ thiết kế đến triển khai và vận hành, kể cả khi có sử dụng AI để hỗ trợ lập trình.

**4.2. Kiến thức về kiến trúc và vận hành hệ thống**

- **Hiểu rõ cơ sở hình thành NoSQL:** Câu chuyện Dynamo cho thấy việc lựa chọn loại cơ sở dữ liệu cần dựa trên mô hình truy cập và đặc điểm dữ liệu thực tế. Không phải bài toán nào cũng cần sử dụng cơ sở dữ liệu quan hệ.
- **Quan tâm đến Tail Latency:** Theo dõi những phân vị cao như P99.9 giúp phát hiện những vấn đề hiệu năng mà chỉ số trung bình không thể hiện đầy đủ.
- **Thiết kế hệ thống có khả năng chịu lỗi:** Cần hạn chế các điểm lỗi đơn (Single Point of Failure), chuẩn bị phương án dự phòng và kiểm tra khả năng phục hồi thông qua những tình huống giả lập sự cố.
- **Cân bằng chi phí và độ sẵn sàng:** Mỗi chức năng cần có mức độ tin cậy phù hợp với tầm quan trọng của nó đối với hoạt động kinh doanh.

**4.3. Năng lực và định hướng phát triển nghề nghiệp**

- **Học tập suốt đời:** Kiến thức và công cụ công nghệ luôn thay đổi, vì vậy cần liên tục cập nhật và không phụ thuộc vào một ngôn ngữ hoặc nền tảng duy nhất.
- **Phát triển tư duy T-shaped:** Cần có chuyên môn sâu trong lĩnh vực chính, đồng thời hiểu biết đủ rộng về những thành phần liên quan.
- **Nâng cao kỹ năng giao tiếp:** Khả năng trao đổi với khách hàng, đồng nghiệp và bộ phận kinh doanh giúp xác định đúng vấn đề và hạn chế việc phát triển những chức năng không cần thiết.
- **Sử dụng AI có trách nhiệm:** AI giúp tăng tốc công việc nhưng cần được kiểm tra và giám sát trước khi kết quả được đưa vào sản phẩm thực tế.

### 5. Ứng dụng vào công việc

Những kiến thức từ sự kiện có thể được áp dụng trực tiếp vào quá trình học tập, phát triển dự án phần mềm và định hướng công việc trong lĩnh vực Cloud Computing và AI.

**5.1. Áp dụng AI trong quá trình phát triển phần mềm**

- Sử dụng các công cụ AI để hỗ trợ phân tích yêu cầu, xây dựng giao diện mẫu, đề xuất cấu trúc dữ liệu và tạo những đoạn code ban đầu.
- Tận dụng khả năng Prototyping nhanh để kiểm chứng ý tưởng trước khi triển khai các chức năng hoàn chỉnh.
- Không phụ thuộc hoàn toàn vào kết quả AI tạo ra; cần chủ động kiểm tra logic, xử lý lỗi, bảo mật và khả năng tương thích với kiến trúc hiện tại.
- Phân loại mức độ rủi ro của từng thành phần để xác định mức độ kiểm thử và Code Review phù hợp.

**5.2. Áp dụng kiến thức AWS vào dự án Offboarding Gatekeeper**

Trong quá trình xây dựng dự án Offboarding Gatekeeper trên nền tảng AWS, những bài học về hệ thống phân tán và khả năng chịu lỗi có thể được áp dụng vào thiết kế và triển khai.

- Thiết kế kiến trúc theo hướng giảm sự phụ thuộc giữa các thành phần và hạn chế Single Point of Failure.
- Sử dụng các dịch vụ AWS phù hợp với từng nghiệp vụ, đồng thời cân nhắc chi phí vận hành và khả năng mở rộng.
- Xây dựng cơ chế ghi nhận lịch sử hoạt động (Audit Log) để theo dõi các thao tác quan trọng liên quan đến quy trình nghỉ việc.
- Kiểm tra các tình huống lỗi khi tạo hồ sơ nhân viên, cập nhật trạng thái nhiệm vụ và xử lý các tác vụ tự động.
- Thiết lập CloudWatch Logs và các cơ chế giám sát cần thiết để phát hiện lỗi trong quá trình vận hành.

Đặc biệt, những nghiệp vụ quan trọng như thu hồi quyền truy cập tài khoản và xác nhận hoàn tất bàn giao cần được kiểm soát chặt chẽ hơn những chức năng hỗ trợ thông thường.

**5.3. Phân bổ độ sẵn sàng và tối ưu chi phí**

Từ bài học về Availability Trade-offs, em nhận thấy không nên đầu tư cùng một mức độ tài nguyên và khả năng dự phòng cho tất cả chức năng.

Khi thiết kế hệ thống, cần xác định:
- Những chức năng ảnh hưởng trực tiếp đến nghiệp vụ chính cần được ưu tiên về độ sẵn sàng.
- Những chức năng hỗ trợ có thể chấp nhận gián đoạn trong giới hạn cho phép.
- Những dịch vụ ít quan trọng có thể được thiết kế theo hướng tiết kiệm chi phí hơn.

Cách tiếp cận này giúp cân bằng giữa chất lượng dịch vụ, trải nghiệm người dùng và ngân sách triển khai.

**5.4. Phát triển năng lực cá nhân**

Bên cạnh kiến thức chuyên môn, em sẽ chủ động rèn luyện khả năng đọc tài liệu kỹ thuật bằng tiếng Anh, tìm hiểu các kiến trúc thực tế, nâng cao kỹ năng phân tích yêu cầu và giao tiếp trong nhóm.

Đồng thời, em sẽ tiếp tục tìm hiểu sâu hơn về AWS, hệ thống phân tán, AI và các phương pháp phát triển phần mềm hiện đại để có khả năng thích ứng với những thay đổi của ngành công nghệ.

### 6. Trải nghiệm và bài học rút ra trong sự kiện

Sự kiện mang lại cho em một góc nhìn thực tế hơn về công việc của một kỹ sư phần mềm. Trước đây, khi tìm hiểu về lập trình, em thường tập trung nhiều vào ngôn ngữ, framework, công cụ và cách triển khai chức năng. Tuy nhiên, qua những chia sẻ của Dr. Werner Vogels, em nhận ra rằng năng lực của một kỹ sư không chỉ được đánh giá qua khả năng viết code mà còn nằm ở cách giải quyết vấn đề, tư duy hệ thống và trách nhiệm đối với sản phẩm.

**Thứ nhất, công nghệ phải xuất phát từ nhu cầu thực tế.**

Câu chuyện về sự cố cơ sở dữ liệu của Amazon giúp em hiểu rằng một giải pháp công nghệ dù phổ biến đến đâu cũng không thể được xem là phù hợp cho mọi bài toán. Kỹ sư cần phân tích dữ liệu, lưu lượng truy cập, mục tiêu kinh doanh và yêu cầu vận hành trước khi quyết định sử dụng một kiến trúc cụ thể.

**Thứ hai, một hệ thống tốt phải được thiết kế để đối mặt với sự cố.**

Qua những nội dung về P99.9, GameDays và khả năng chịu lỗi, em nhận thấy việc xây dựng một ứng dụng không chỉ dừng lại ở việc làm cho các chức năng hoạt động bình thường. Điều quan trọng hơn là phải chuẩn bị cho những tình huống không mong muốn, kiểm tra khả năng phục hồi và đảm bảo hệ thống vẫn duy trì được những chức năng thiết yếu.

**Thứ ba, AI là công cụ hỗ trợ chứ không thay thế trách nhiệm của người phát triển.**

AI có thể giúp rút ngắn thời gian lập trình và tạo ra những bản mẫu nhanh chóng, nhưng người kỹ sư vẫn phải hiểu mã nguồn, kiểm tra kết quả và chịu trách nhiệm về sản phẩm. Đây là bài học đặc biệt quan trọng trong bối cảnh các công cụ AI ngày càng được sử dụng rộng rãi trong ngành phần mềm.

**Thứ tư, kỹ năng mềm có vai trò quan trọng không kém kỹ năng kỹ thuật.**

Một lập trình viên cần biết lắng nghe, đặt câu hỏi và trao đổi với các bên liên quan để hiểu đúng vấn đề. Khả năng diễn giải những khái niệm kỹ thuật phức tạp thành những nội dung dễ hiểu sẽ giúp quá trình làm việc hiệu quả hơn và hạn chế những quyết định sai lệch.

**Cuối cùng, em nhận thấy giá trị lâu dài của một kỹ sư nằm ở khả năng không ngừng học hỏi và tạo ra sản phẩm có ý nghĩa.**

Các ngôn ngữ lập trình, nền tảng và công cụ có thể thay đổi theo thời gian, nhưng tư duy giải quyết vấn đề, khả năng đánh giá, sự sáng tạo và tinh thần trách nhiệm vẫn luôn cần thiết.

Thông qua sự kiện, em có thêm động lực để tiếp tục trau dồi chuyên môn, chủ động tìm hiểu các công nghệ mới và hoàn thiện kỹ năng làm việc. Đặc biệt, em nhận thức rõ hơn rằng mục tiêu của việc phát triển phần mềm không chỉ là hoàn thành những chức năng được giao mà còn phải tạo ra những sản phẩm ổn định, an toàn và thực sự mang lại giá trị cho người sử dụng.

**Một số hình ảnh khi tham gia sự kiện:**
![Ảnh tham gia sư kiện](../../../images/event1_1.jpg)
![Ảnh tham gia sư kiện](../../../images/event1_2.jpg)
![Ảnh tham gia sư kiện](../../../images/event1_3.jpg)
![Ảnh tham gia sư kiện](../../../images/event1_4.jpg)
![Ảnh tham gia sư kiện](../../../images/event1_5.jpg)
![Ảnh tham gia sư kiện](../../../images/event1_6.jpg)
![Ảnh tham gia sư kiện](../../../images/event1_7.jpg)

**Tổng kết:** Sự kiện *Fireside Chat with Dr. Werner Vogels* không chỉ mang đến những kiến thức về Cloud Computing, AI và hệ thống phân tán mà còn giúp em hiểu rõ hơn về tư duy và phẩm chất cần có của một kỹ sư phần mềm trong tương lai. Thông điệp quan trọng nhất mà em rút ra là: hãy liên tục học hỏi, suy nghĩ ở góc độ toàn hệ thống, sử dụng công nghệ một cách có trách nhiệm và luôn đặt giá trị thực tế của sản phẩm lên hàng đầu.
