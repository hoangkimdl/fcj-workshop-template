---
title: "Event 1"
date: 2026-10-02
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# EVENT REPORT
## FIRESIDE CHAT WITH DR. WERNER: NAVIGATING THE FUTURE OF CLOUD & AI IN VIETNAM

### 1. Purpose of the Event

The event *Fireside Chat with Dr. Werner Vogels: Navigating the Future of Cloud & AI in Vietnam* was organized to provide students, software developers, technology engineers, and the AWS community in Vietnam with an opportunity to gain practical insights from one of the world's leading technology experts. Through his stories and experiences at Amazon, the event aimed to achieve the following objectives:

- **Sharing experience in building and operating large-scale systems:** Helping participants understand how Amazon addressed challenges related to databases, distributed systems, scalability, and service availability. These real-world experiences provided valuable insights into designing systems capable of handling high traffic volumes while maintaining stability during infrastructure failures.

- **Developing a mindset for the Cloud and AI era:** Updating participants on changes in the technology industry, particularly the development of cloud computing and artificial intelligence. The event emphasized that developers need not only technical skills but also problem-solving abilities, systems thinking, and the ability to select appropriate technologies based on actual requirements.

- **Introducing the Renaissance Developer concept:** Helping software engineers identify the essential capabilities needed for long-term career development, including continuous learning, systems thinking, ownership, cross-disciplinary knowledge, and communication skills.

- **Clarifying the role of humans in the AI era:** Discussing how AI supports software development, from prototyping to code generation. At the same time, the event emphasized that AI does not replace developers' responsibility for their products. Instead, it requires engineers to strengthen their ability to evaluate, verify, and control software quality.

- **Encouraging innovation and professional pride:** Inspiring technology professionals to continuously learn, experiment with new approaches, and develop products that deliver practical value to customers and the community.

### 2. List of Speakers

**Dr. Werner Vogels**
- Position: Vice President (VP) and Chief Technology Officer (CTO) at Amazon.com.
- He is an expert in Distributed Systems and previously conducted research and teaching at Cornell University before joining Amazon.
- With more than two decades of experience building and operating large-scale technology infrastructure, he has made significant contributions to shaping Amazon's engineering culture and technology foundations.
- His presentation focused on Amazon's infrastructure development, distributed system architecture, engineering culture, the future of AI, and the essential capabilities developers need to develop.

**Moderator / Host**
- A representative of the event organizers and the AWS technology community in Vietnam.
- Responsible for connecting the speaker with participants, facilitating discussions, and asking questions related to Cloud Computing, AI, software engineering, and career development.

### 3. Key Highlights of the Event

#### 3.1. The Development of AWS, Dynamo, and Amazon's Engineering Culture

**a. The December 12 Database Incident and Lessons on Scalability**

One of the most remarkable stories shared by Dr. Werner Vogels was a serious incident that occurred at Amazon on December 12, 2004, during the peak Christmas shopping season.

At that time, Amazon was running a free shipping promotion for orders over $25. Since delivery could take approximately two weeks, December 12 became an important deadline for customers who wanted their purchases to arrive before Christmas. The sudden increase in traffic and transactions caused Amazon's Oracle RAC (Real Application Clusters) database cluster to experience serious problems under heavy workloads.

The incident severely disrupted Amazon's business operations for approximately 12 hours, resulting in millions of dollars in losses. When representatives from the software vendor came to discuss the incident, instead of apologizing, they commented that Amazon should have tested its system more thoroughly.

Although this response was disappointing, Werner Vogels acknowledged that the vendor also had a point because Amazon was using commercial technology beyond its original design capacity and intended scale.

The incident highlighted an important lesson: a technology solution that is widely used in the market is not necessarily suitable for every system or workload. When business requirements exceed the capabilities of existing solutions, organizations must reassess their architecture and proactively develop more appropriate alternatives.

**b. Query Pattern Analysis and the Emergence of Dynamo**

Following the incident, Amazon's engineering team analyzed how applications actually interacted with databases. The results indicated that:

- **70%** of database queries primarily involved Key-Value operations, such as retrieving shopping cart information using a Customer ID.
- **20%** involved individual tables without requiring complex relational operations.
- Only approximately **10%** genuinely required relational database capabilities.

Based on these findings, Amazon recognized that using relational databases for every type of data and query was not always the most efficient approach.

The engineering team developed a distributed Key-Value storage system called Dynamo, focusing on scalability, availability, and fault tolerance. In 2007, Amazon published a research paper about Dynamo, explaining the system's fundamental design principles.

On January 18, 2012, AWS officially launched Amazon DynamoDB, a fully managed NoSQL database service developed from the experience and design principles of Dynamo, together with Amazon's experience operating large-scale data systems.

This story demonstrates that database architecture should be selected based on actual data access patterns and application requirements rather than simply following technology trends.

**c. Performance Measurement Discipline with P99.9**

Werner Vogels emphasized the importance of measuring latency in distributed systems.

Instead of focusing only on average latency or median latency, engineering teams should monitor higher percentiles, such as P99.9 (99.9th Percentile).

P99.9 represents the latency value at or below which 99.9% of requests are completed. This metric helps identify extremely slow requests that may remain hidden when examining only average response times.

For example, an application may have excellent average response times while a small group of users regularly experiences significant delays. If the engineering team monitors only average latency, these performance issues may go unnoticed.

Therefore, monitoring latency percentiles allows engineers to evaluate the user experience more comprehensively and identify bottlenecks that require improvement.

**d. Eliminating Single Points of Failure and Practicing GameDays**

An important principle of distributed system architecture is *Everything Fails All the Time* – every component can potentially fail.

Amazon designs its systems with the assumption that one or more Data Centers may become unavailable. Rather than focusing exclusively on preventing every possible failure, engineering teams must build systems capable of continuing to operate when individual components fail.

To verify fault tolerance, Amazon applies GameDays. These are engineering exercises in which teams intentionally introduce failure scenarios, such as disconnecting a Data Center, to test the system's failover capabilities.

Through these exercises, engineering teams can identify processes that still depend on manual intervention, improve automatic failover mechanisms, and prepare data synchronization procedures for when the system recovers.

The key lesson is that high availability does not come solely from implementing redundant infrastructure. It must also be validated through realistic failure scenarios.

**e. The Transformation of the Cloud Computing Business Model**

One of AWS's major contributions was changing how businesses access and use IT infrastructure.

Previously, investing in IT infrastructure often required organizations to purchase servers, networking equipment, software licenses, and sign long-term contracts. This model required significant upfront investment and made it difficult for businesses to adapt when their requirements changed.

AWS promoted the Pay-as-you-go model, allowing customers to use resources according to their needs and pay based on actual consumption or the pricing model of each service.

As a result, businesses can start with small-scale infrastructure, expand when necessary, and reduce the need to invest heavily in resources that may remain unused.

This approach became one of the important foundations behind the widespread adoption of cloud computing, providing greater flexibility and making advanced technology infrastructure more accessible to organizations of different sizes.

#### 3.2. The Renaissance Developer

In addition to discussing system architecture, Dr. Werner Vogels focused on the capabilities software engineers need to develop in the future.

He introduced the concept of **The Renaissance Developer**, describing a developer who is not only highly skilled in one specific area but also possesses broad knowledge, understands the overall system, and can adapt to continuous technological changes.

The essential qualities include:

**a. Continuous Learning**

The technology industry changes rapidly. Programming languages and development tools that were once popular, such as Pascal, COBOL, Assembly, and C/C++, may gradually be replaced by newer technologies and development approaches.

Today, developers may work with Python, Rust, modern development tools, and AI-powered programming platforms. However, no technology is guaranteed to remain important forever.

Therefore, engineers should consider learning a lifelong process, continuously updating their knowledge and being willing to change their working methods whenever better solutions become available.

This perspective is associated with a famous quote commonly attributed to Admiral Grace Hopper: *"The most dangerous phrase in the language is: We've always done it this way."*

The message is that developers should not maintain a particular approach simply because it has been used in the past. Instead, they should continuously evaluate existing practices and seek more effective solutions.

**b. Systems Thinking**

A good developer should not focus exclusively on the code or functionality they are responsible for.

In modern systems, particularly those based on Microservices architecture, each component interacts with and depends on other components.

For example, a user interface feature may depend on the Backend API, database, authentication service, and an external AI system. If one component fails, the entire business workflow may be affected.

Therefore, engineers need to understand how components interact, how data is transferred and processed, and how individual changes can affect the overall system.

**c. Ownership and Responsibility**

One of the key messages is that software developers must take responsibility for the products they build and operate.

Even when part of the source code is generated by AI or an AI Agent, developers must verify its accuracy, security, and suitability.

They cannot shift responsibility to AI when a system experiences failures, data leaks, or problems that affect customers.

Ownership requires developers to monitor and take responsibility for products throughout their entire lifecycle, from design and implementation to testing, deployment, and operation.

**d. Combining Deep Expertise with Cross-Disciplinary Knowledge (T-shaped Expertise)**

The T-shaped Developer model emphasizes the development of two complementary capabilities:

- Deep expertise in a particular field, such as Frontend, Backend, Database, Cloud, or AI.
- Broad knowledge of related fields to understand how the entire system operates.

For example, a Backend Developer does not necessarily need to become a UI design expert, but should understand how the Frontend interacts with APIs, how data is stored, and what users expect from the application.

This mindset helps team members collaborate more effectively, reduces dependencies between departments, and contributes to better overall product quality.

**e. Communication Skills**

Communication is often underestimated, yet it has a significant impact on an engineer's effectiveness.

When customers or business teams submit a request, developers should not immediately choose a technology and begin implementation. Instead, they should first understand the actual problem that needs to be solved.

For example, when a customer requests AI integration, engineers should discuss whether the objective is to automate tasks, classify data, recognize images, or improve the user experience.

Furthermore, communication skills help engineers explain complex technical decisions in understandable language, particularly when discussing trade-offs between infrastructure costs, performance, and availability with business teams.

**f. Small Team Culture and Collaboration**

Amazon also promotes the Two-Pizza Teams model, in which each team is kept small enough to maintain autonomy, direct communication, and fast decision-making.

Instead of distributing responsibilities through multiple management layers, teams should be capable of taking ownership of a product or business area from development through operation.

This model encourages ownership, increases transparency, and reduces communication overhead between departments.

**g. Availability Trade-offs**

A system does not necessarily need to maintain the same availability level for every feature.

During the discussion, Werner Vogels shared his perspective on classifying application features according to their importance to business operations.

For example:

- Core features such as Search, Browse, Checkout, Cart, and Reviews require very high availability, potentially targeting 99.99%.
- Supporting features such as Recommendations may tolerate lower availability levels, depending on their impact on the customer experience.
- Less critical features, such as Bestseller lists, may tolerate temporary interruptions without stopping the entire business operation.

These figures are illustrative examples of service-level requirements, not mandatory standards for every system.

The key lesson is that engineers must evaluate the importance of each feature to recommend an appropriate architecture and avoid spending excessive resources on components that do not require extremely high availability.

#### 3.3. AI, Prototyping, and Engineering Responsibility

**a. AI as a Tool in the Developer's Toolbox**

Dr. Werner Vogels emphasized that AI is not an entirely new concept. Artificial intelligence has existed since the middle of the twentieth century and has continued to evolve through different stages.

The important point is not to use AI in every situation, but to select the right tool for the right problem.

For example, when dealing with an image analysis problem with specific requirements, engineers may consider specialized Computer Vision services such as Amazon Rekognition instead of automatically choosing an expensive Generative AI model whose capabilities may exceed what the problem actually requires.

This demonstrates the importance of selecting technologies based on practical requirements, efficiency, and cost.

**b. AI Transforming the Prototyping Process**

Previously, building a software prototype could take several days or weeks because it involved multiple stages of design, programming, and refinement.

With AI assistance, prototyping time can be significantly reduced, potentially from several weeks to just a few hours in suitable situations.

As a result, individuals and small teams can quickly experiment with ideas, build interface prototypes, validate workflows, and evaluate feasibility before investing greater resources.

However, it is important to distinguish between a prototype and a finished product. A working prototype does not automatically meet production requirements for security, performance, scalability, or reliability.

Customer-focused development approaches such as Working Backwards and PR/FAQ documentation still play an important role in identifying the problems to solve, defining product value, and understanding user expectations.

**c. AI as a Natural Language Compiler**

One interesting comparison discussed during the event was that AI can be viewed as a compiler that accepts natural language as its input.

Developers describe requirements using ordinary language, and AI transforms those instructions into source code or technical solutions.

However, human natural language is not always completely accurate or sufficiently detailed. Therefore, AI-generated results may contain logical errors, security vulnerabilities, missing edge cases, or performance issues.

Engineers must understand that AI assists with code generation but does not replace the need to verify the results.

**d. Code Review and Risk Management for AI-Generated Code**

As AI becomes more widely used in software development, Code Review becomes increasingly important.

Not every piece of code carries the same level of risk. Engineering teams need to evaluate the potential impact if a particular section of code behaves incorrectly.

For components involving:

- Personally Identifiable Information (PII).
- Financial data and transactions.
- Health records and sensitive information.
- Authentication and authorization mechanisms.
- Business-critical functions.

Reviews must be conducted more rigorously, including checks of business logic, access permissions, security, edge cases, and data accuracy.

The key message is that AI can increase code generation speed, but responsibility for ensuring product quality remains with the engineering team.

**e. Professional Pride and the Unique Value of Human Beings**

Another meaningful topic discussed during the event was professional pride among technology professionals.

Many important technological achievements happen behind the interfaces that users interact with every day. Examples include automated warehouse systems, platforms processing enormous volumes of data, and mechanisms for detecting fraudulent activities.

Users may not know how complex the underlying systems are, but these behind-the-scenes engineering efforts help services operate reliably and deliver real value.

According to Werner Vogels, AI can assist humans with many repetitive tasks, but important human capabilities such as Judgment, Insight, Creativity, and Empathy continue to play a special role.

Therefore, developers should not see themselves merely as people who write code. They should become problem-solvers who take responsibility and create meaningful products.

### 4. Key Lessons Learned from the Event

Through the topics discussed, I gained several important lessons about software development, system architecture, and career development.

**4.1. Product Design and Development Mindset**

- **Customer-centric approach:** Technology only creates real value when it solves specific needs. Before selecting a technology, developers should clearly identify users' problems and determine the value the product should deliver.
- **Systems thinking:** A feature should not be evaluated independently. Instead, developers need to consider the interactions between Frontend, Backend, Database, and external services.
- **Ownership:** Developers must take responsibility for their products throughout the entire lifecycle, from design to deployment and operation, even when AI is used to assist with programming.

**4.2. Knowledge of System Architecture and Operations**

- **Understanding the motivation behind NoSQL:** The Dynamo story demonstrates that database selection should be based on actual access patterns and data characteristics. Not every problem requires a relational database.
- **Paying attention to Tail Latency:** Monitoring high percentiles such as P99.9 helps identify performance problems that average latency cannot fully reveal.
- **Designing fault-tolerant systems:** Developers should minimize Single Points of Failure, prepare backup mechanisms, and validate recovery capabilities through simulated failure scenarios.
- **Balancing cost and availability:** Each feature should have an appropriate reliability level based on its importance to business operations.

**4.3. Professional Skills and Career Development**

- **Lifelong learning:** Technologies and development tools are constantly evolving. Therefore, developers should continuously update their knowledge and avoid depending on a single programming language or platform.
- **Developing T-shaped expertise:** Engineers should build deep expertise in their primary field while maintaining sufficient knowledge of related areas.
- **Improving communication skills:** Effective communication with customers, colleagues, and business teams helps identify the right problems and prevents unnecessary feature development.
- **Using AI responsibly:** AI can improve productivity, but its outputs must be reviewed and supervised before being incorporated into real-world products.

### 5. Application to My Work

The knowledge gained from the event can be directly applied to my learning process, software development projects, and career development in Cloud Computing and AI.

**5.1. Applying AI to Software Development**

- Use AI tools to support requirements analysis, interface prototyping, database structure suggestions, and initial code generation.
- Take advantage of rapid prototyping to validate ideas before implementing complete features.
- Avoid relying entirely on AI-generated results. Instead, proactively review business logic, error handling, security, and compatibility with the existing architecture.
- Classify components according to their risk levels to determine appropriate testing and Code Review requirements.

**5.2. Applying AWS Knowledge to the Offboarding Gatekeeper Project**

While developing the Offboarding Gatekeeper project on AWS, the lessons about distributed systems and fault tolerance can be applied to architecture design and implementation.

- Design the architecture to reduce dependencies between components and minimize Single Points of Failure.
- Select appropriate AWS services for each business requirement while considering operating costs and scalability.
- Build an audit logging mechanism to track important activities related to the employee offboarding process.
- Test failure scenarios involving employee record creation, task status updates, and automated task processing.
- Configure CloudWatch Logs and necessary monitoring mechanisms to detect errors during system operation.

In particular, critical business operations such as revoking account access and confirming task handovers must be controlled more strictly than ordinary supporting features.

**5.3. Managing Availability and Optimizing Costs**

From the lesson about Availability Trade-offs, I realized that every feature does not need the same level of infrastructure investment and redundancy.

When designing a system, it is important to identify:

- Features that directly affect core business operations and should receive higher availability priorities.
- Supporting features that can tolerate limited interruptions.
- Less critical services that can be designed with a greater focus on cost efficiency.

This approach helps balance service quality, user experience, and deployment budgets.

**5.4. Developing Personal Capabilities**

In addition to technical knowledge, I will actively improve my ability to read technical documentation in English, explore real-world architectures, strengthen requirements analysis skills, and improve communication within development teams.

At the same time, I will continue learning more about AWS, distributed systems, AI, and modern software development practices to better adapt to changes in the technology industry.

### 6. Event Experience and Personal Reflections

The event gave me a more practical perspective on the role of a software engineer. Previously, when learning about programming, I often focused mainly on programming languages, frameworks, tools, and implementing individual features. However, through Dr. Werner Vogels' insights, I realized that an engineer's capabilities are not measured solely by their ability to write code. They also depend on problem-solving skills, systems thinking, and responsibility for the products they develop.

**First, technology must originate from real-world needs.**

The story about Amazon's database incident helped me understand that no technology solution, regardless of how widely adopted it is, should automatically be considered suitable for every problem. Engineers must analyze data, traffic patterns, business objectives, and operational requirements before selecting a particular architecture.

**Second, a good system must be designed to handle failures.**

Through the discussions about P99.9, GameDays, and fault tolerance, I realized that building an application is not simply about making its features work under normal conditions. More importantly, engineers must prepare for unexpected situations, test recovery capabilities, and ensure that essential functions remain available.

**Third, AI is a supporting tool, not a replacement for developer responsibility.**

AI can significantly reduce programming time and help developers create prototypes quickly. However, engineers must still understand the source code, verify the results, and take responsibility for the final product. This is an especially important lesson as AI tools become increasingly common in the software industry.

**Fourth, soft skills are just as important as technical skills.**

Developers need to listen, ask questions, and communicate with stakeholders to understand the actual problems that need to be solved. The ability to explain complex technical concepts in simple language makes collaboration more effective and helps prevent incorrect decisions.

**Finally, I realized that an engineer's long-term value comes from the ability to continuously learn and create meaningful products.**

Programming languages, platforms, and tools may change over time, but problem-solving abilities, sound judgment, creativity, and a sense of responsibility will always remain essential.

Through this event, I gained additional motivation to improve my technical knowledge, proactively explore new technologies, and develop my professional skills. Most importantly, I now have a clearer understanding that the goal of software development is not merely to complete assigned features, but also to create products that are reliable, secure, and genuinely valuable to users.

**Some photos taken during the event:**
![Ảnh tham gia sư kiện](../../../images/event1_1.jpg)
![Ảnh tham gia sư kiện](../../../images/event1_2.jpg)
![Ảnh tham gia sư kiện](../../../images/event1_3.jpg)
![Ảnh tham gia sư kiện](../../../images/event1_4.jpg)
![Ảnh tham gia sư kiện](../../../images/event1_5.jpg)
![Ảnh tham gia sư kiện](../../../images/event1_6.jpg)
![Ảnh tham gia sư kiện](../../../images/event1_7.jpg)

**Conclusion:**

The *Fireside Chat with Dr. Werner Vogels* event provided not only valuable knowledge about Cloud Computing, AI, and distributed systems but also a deeper understanding of the mindset and qualities required of future software engineers.

The most important message I took away from the event is to keep learning, think from a system-wide perspective, use technology responsibly, and always prioritize the real-world value of the products we build.