---
title: "Event 2"
date: 2026-10-24
weight: 1
chapter: false
pre: " <b> 4.2. </b> "
---

# Event Report: First Cloud AI Journey – Weekly Meet Up 24/10

## 1. Event Overview

### 1.1. Event Objectives

The **First Cloud AI Journey: Weekly Meet Up 24/10** focused on sharing knowledge, practical implementation experience, and emerging trends in applying Cloud Computing and Artificial Intelligence (AI) in enterprise environments. Rather than simply introducing technologies from a theoretical perspective, the speakers focused on analyzing real-world challenges that engineering teams encounter when building, operating, and securing systems.

The event covered five main topics:

- **Applying Voice AI to Communication and Customer Service:** Exploring how to build AI Voice Bots for recruitment interviews and Contact Center systems, including incoming audio processing, speech recognition, language processing, and outgoing speech synthesis.
- **Managing Resources in AWS Multi-Account Environments:** Learning how to use AWS Resource Access Manager (AWS RAM) to share resources across multiple AWS Accounts, in combination with AWS Organizations and access control mechanisms to manage infrastructure centrally.
- **Automating Security Assessments:** Exploring AWS Security Agent and how AI can be applied to infrastructure design reviews, source code analysis, and application security testing.
- **Building Agentic AI Systems:** Exploring Amazon Bedrock AgentCore, focusing on components such as Runtime, Memory, Gateway, Identity, and Observability, and understanding how to move AI Agents from the experimentation stage into Production environments.
- **Automating Software Development Activities:** Exploring AWS Kiro and demonstrations involving Autonomous Agents, automated Code Reviews, scheduled tasks, and integrations with external tools.

Through these topics, the event aimed to help participants better understand how Cloud and AI technologies can be combined to solve specific enterprise problems, while also identifying the skills that students and young engineers need when participating in real-world technology projects.

### 1.2. List of Speakers

- **Kiet Tran:** Engineer at Reai (RI), a technology partner specializing in Contact Center solutions and Voice AI integration.
- **Long:** Former FCJ (First Cloud Journey) Administrator.
- **Thinh:** Security Engineer at Steel Solution.
- **Nguyen Son An:** Leader of the AWS Student Community Group / AWS Student Hub at HCMUT (Ho Chi Minh City University of Technology), and former FCJ Captain.
- **Hieu Nghi:** Student Public Leader and representative of the FCJ community.
- **Khoa:** Tech Lead at ACB Bank.

## 2. Key Technical Topics

### 2.1. Building AI Voice Bots for Interviews and Contact Centers

*Speaker: Kiet Tran – Reai*

**a. Real-world Problems and Latency Challenges**

Voice AI is a solution that uses artificial intelligence to communicate with people through speech. Unlike text-based chatbots, Voice AI systems must continuously process both incoming and outgoing audio data. Therefore, in addition to understanding content correctly, the system must respond quickly enough to prevent conversations from becoming interrupted or unnatural.

During the presentation, the speaker emphasized that the response time in human-to-human communication can be approximately **200 ms**. This serves as a reference point for understanding the speed requirements of Voice AI. However, a real-world system must process multiple stages, including noise filtering, speech recognition, language model reasoning, and speech synthesis. Consequently, the total response time can be significantly longer.

The technical challenge is to balance three factors:

- **Response Speed:** The system must identify when the user has finished speaking and respond quickly, while minimizing waiting time between conversational turns.
- **Accuracy:** The system must correctly recognize spoken content, especially Vietnamese, regional accents, proper names, numbers, and technical terminology.
- **Conversation Quality:** The generated voice should sound natural, be easy to understand, remain contextually appropriate, and handle situations in which users change topics or interrupt the conversation.

**b. Three Voice AI Architecture Models**

During the presentation, the speaker distinguished three approaches to building Voice AI systems.

**Cascading Model – A Multi-stage Processing Architecture**

This architecture divides the conversation process into three independent components:

1. **ASR/STT (Automatic Speech Recognition/Speech-to-Text):** Receives audio from the user and converts spoken words into text.
2. **LLM (Large Language Model):** Analyzes the text, identifies user intent, processes context, and generates a response.
3. **TTS (Text-to-Speech):** Converts the generated text response into speech for playback to the user.

The general processing flow is:

`Incoming Audio → ASR/STT → LLM → TTS → Outgoing Audio`

The main advantage of this model is its modularity. Development teams can replace or customize individual components without necessarily rebuilding the entire system. For example, if the system does not recognize Southern Vietnamese accents or AWS technical terminology accurately, the team can focus on improving the STT component. Similarly, if the generated voice sounds unnatural or mispronounces monetary values, the TTS component and text normalization process can be adjusted.

However, because the components operate sequentially, their processing times can accumulate. If STT takes time to recognize speech, the LLM takes time to generate a response, and TTS requires additional processing time, users must wait longer before hearing the system's response.

**Speech-to-Speech Model – Direct Speech-to-Speech Processing**

With this approach, the system receives incoming audio and directly generates outgoing audio instead of necessarily passing all content through a separate STT → LLM → TTS processing pipeline as in the Cascading Model.

Its advantage is the potential to reduce latency and preserve characteristics of spoken conversations, such as rhythm, pauses, and expressive nuances.

However, according to the presentation, Vietnamese language processing and handling complex tasks remain important challenges. In enterprise environments, the system must not only respond naturally but also accurately process business requirements, customer information, and questions that involve multiple reasoning steps.

**Full Speech-to-Speech Model – A Speech Model Combined with Reasoning Capabilities**

The third model was described as an approach in which a primary model handles direct audio conversations while a reasoning component operates in the background to process more complex requests.

This approach aims to maintain conversational speed while improving reasoning and task-processing capabilities. However, actual performance still depends on the model, supported languages, tool integration capabilities, and business requirements.

It is important to note that these three names represent the classification presented during the event. They should not be considered the only standardized architectural classification applicable to all Voice AI products.

**c. Real-world Voice AI System Workflow**

The speaker introduced a call-processing workflow consisting of multiple cooperating components:

`Call → SIP Server → Media Server → Noise Canceller → VAD → STT → LLM → TTS → Listener`

The roles of each component are as follows:

- **SIP Server:** Receives and coordinates call establishment, management, and termination activities within the telephone system.
- **Media Server:** Processes audio streams during conversations. According to the architecture introduced, this component uses WebRTC to transmit real-time audio information.
- **Noise Canceller:** Reduces background noise such as traffic, conversations, and other unwanted sounds. Noise reduction improves the quality of the input signal for subsequent recognition stages.
- **VAD (Voice Activity Detection):** Detects speech and pauses in spoken input. This component helps the system determine when users start or finish speaking, supporting audio segmentation and interruption handling.
- **STT:** Converts spoken content into text so that subsequent components can analyze it.
- **LLM:** Receives the text, identifies user intent, analyzes context, and generates an appropriate response for the conversation.
- **TTS:** Converts the AI-generated response into speech and delivers it to the user.

These components must operate together continuously. If VAD incorrectly identifies the end of a user's speech, STT may receive incomplete content. If STT recognizes the speech incorrectly, the LLM may misunderstand the request. If TTS produces unnatural speech or misreads numbers, the overall user experience is also affected.

Therefore, optimizing Voice AI is not simply a matter of choosing an LLM with strong language-processing capabilities. It is also necessary to consider the entire audio-processing pipeline and how its components work together.

**d. Deployment Infrastructure and High Availability**

To support Voice AI systems in enterprise environments, the architecture introduced uses:

- **Multi-zone:** Deploying infrastructure across multiple Availability Zones to improve availability and reduce the risk of the entire system being affected when one infrastructure zone experiences a failure.
- **GPU Instances:** Providing suitable computing capacity for AI processing workloads with high resource requirements.
- **AWS PrivateLink:** Supporting private connectivity between VPCs or supported services without relying on public Internet access.

According to the figures shared during the event, the actual system latency measured in Vietnam was approximately **1.8 seconds** for the entire processing cycle. This figure was recorded as part of the presentation and is not a general performance guarantee for all Voice AI systems. Actual latency may vary depending on the model, infrastructure, network quality, speech length, and number of processing components.

**e. Use Cases in Banking and Recruitment**

Voice AI was introduced with two main application areas:

- **Inbound Calls:** The system automatically receives and answers repetitive customer requests, such as blocking bank cards, locking applications, or looking up information. Automating these tasks helps businesses maintain 24/7 support while reducing the workload of contact center employees.
- **Outbound Calls:** The system proactively calls customers or candidates to introduce services, collect information, and conduct preliminary screening. In recruitment, Voice AI can contact large numbers of candidates, ask scripted questions, and record responses to support HR teams.

According to the figures presented by the speaker:

- The system achieved approximately **90% Intent Accuracy**, referring to its ability to correctly identify the caller's intent in the presented case.
- A recruitment interview use case involved **282 candidates**, with a recorded answer rate of **62%**.

These figures demonstrate the potential of Voice AI in automating communication. However, when evaluating a real-world system, it is necessary to identify the measurement methods, datasets, testing conditions, and success criteria.

**f. Important Considerations When Implementing Voice AI**

The presentation provided several important lessons:

- **Optimizing Vietnamese Language Processing:** English speech-processing configurations and standards should not automatically be assumed to work well for Vietnamese. Regional accents, pronunciation, punctuation, proper names, and specialized terminology must be tested separately.
- **Text Normalization Before TTS:** Abbreviations, symbols, and numbers can cause unnatural pronunciation. For example, instead of sending `500k` directly to TTS, the text can be normalized to "năm trăm nghìn" so that the system can pronounce it correctly.
- **Using Guardrails:** Content generated by the LLM should be checked before being converted into speech. Guardrails help limit inappropriate responses, sensitive information disclosure, and policy-violating content. This is particularly important in banking and recruitment.
- **Controlling End-to-end Latency:** Processing time should be measured at each stage instead of measuring only the final response time. This helps identify bottlenecks and determine appropriate optimization strategies.
- **Evaluating Cost per Call:** According to the event notes, the average operating cost was approximately **3,000 VND per completed call**, including infrastructure, tokens, and hosting. This figure is a reference from the presented use case; actual costs must be recalculated based on call duration, models, processing steps, and infrastructure.

**g. Practical Demonstration: AI Voice Bot for Cloud AWS Engineer Interviews**

During the demonstration, the speaker simulated an AI assistant named Mai from Mais Xanh company, making an initial screening call for a **Cloud AWS Engineer** position.

The system automatically performed the following steps:

1. Greeted the candidate and introduced the purpose of the call.
2. Asked about work experience with AWS services such as S3, EC2, and EKS.
3. Asked technical questions related to VPC architecture, including the candidate's understanding of placing the Load Balancer in a Public Subnet while deploying the Application and Database in Private Subnets.
4. Discussed on-call arrangements and the candidate's ability to meet job requirements.
5. Recorded the candidate's expected salary of 20 million VND.
6. Informed the candidate about the follow-up response schedule.

The demonstration showed that an AI Voice Bot can conduct a structured conversation, ask questions according to a predefined scenario, and record candidate information. This is a useful approach for preliminary recruitment screening, especially when businesses need to process a large number of applications.

During the Q&A session, the speaker also discussed improving regional accent recognition by adding or training on suitable datasets, as well as the roles of WebRTC and VAD in noise filtering and handling user interruptions.

**Key Takeaway from the Voice AI Session:** A good Voice AI system requires more than an intelligent language model. It needs an appropriate audio-processing architecture, accurate recognition, fast responses, content controls, and cost management. In enterprise deployments, the entire process must be evaluated, from the incoming call to the outgoing audio response.

### 2.2. Managing and Sharing AWS Resources with AWS Resource Access Manager (AWS RAM)

*Speaker: Long*

**a. Resource Management Challenges in Multi-Account Environments**

In enterprises, organizing AWS infrastructure across multiple accounts helps separate working environments, limit the impact of failures, and improve access management. For example, a company may maintain separate Infrastructure, Security, Development, Staging, and Production accounts.

However, when multiple accounts need to use shared resources such as VPCs, Subnets, or centralized networking resources, creating and managing separate copies in each account can increase complexity. This may result in inconsistent configurations, difficulties controlling changes, and additional administrative overhead.

**AWS Resource Access Manager (AWS RAM)** was introduced as a solution that allows resource owners to share supported AWS resources with other accounts or organizational units within AWS Organizations without having to create duplicate resources for every account.

**b. Resource-sharing Process Using AWS RAM**

The process presented during the event can be summarized in four steps:

**Step 1 – Enable Sharing**

If the enterprise uses AWS Organizations, resource sharing with the organization should be enabled to make it easier to share resources with member accounts or OUs.

**Step 2 – Attach Resources**

Select resources owned by the current account and supported by AWS RAM for sharing. For example, a central account can select Subnets to share with member accounts.

**Step 3 – Add Permissions**

Configure resource usage permissions through AWS RAM's permission mechanism. Permission selection should be based on the intended use and responsibilities of the receiving account.

**Step 4 – Share**

Specify the intended recipients, such as a specific AWS Account, an Organizational Unit (OU), or the entire AWS Organization, depending on the permitted scope.

After completing these steps, the receiving account can access and use the shared resources according to the permissions granted. However, this does not mean that the receiving account becomes the owner of those resources.

**c. Access Control Based on the Least Privilege Principle**

An important point emphasized during the presentation was that resource sharing alone should not be relied upon to manage all access permissions. Multiple layers of control should be combined:

- **AWS RAM Permissions:** Define the operations that recipients are allowed to perform on shared resources.
- **IAM Policy:** Controls the actions that IAM Users or IAM Roles in the receiving account can perform on the resources.
- **Service Control Policies (SCP):** Establish permission boundaries at the AWS Organizations level to prevent unauthorized actions within the applicable scope.

For example, a company may share a Subnet from its Infrastructure account with a Workload account. However, the Workload account still needs an appropriate IAM Policy to use the resource. At the same time, an SCP can be used to restrict administrative operations that are not permitted under the organization's overall policies.

It is important to distinguish that SCPs primarily establish permission boundaries and do not automatically grant access. Operators must still configure appropriate IAM permissions and resource-sharing permissions.

**d. AZ IDs and Availability Zone Coordination**

Another topic highlighted during the presentation was the **AZ ID (Availability Zone ID)**.

In AWS, Availability Zone names such as `ap-southeast-1a` may be mapped differently across accounts in Regions where Availability Zone mappings are independent. In contrast, an AZ ID is a consistent identifier for the same physical Availability Zone across accounts.

This is particularly important when sharing networking resources such as Subnets through AWS RAM. Accounts need to identify the correct physical Availability Zone rather than relying only on the AZ names displayed in each account.

When building infrastructure with Terraform or other IaC tools, using the appropriate AZ IDs helps coordinate resource placement across accounts and avoid confusion about infrastructure locations.

It is important to note that AZ IDs provide consistent Availability Zone identification, but they do not automatically eliminate all Data Transfer costs. Data transfer charges depend on the architecture, resource types, and actual data-transfer paths.

**e. Distinguishing Reserved Instances and Capacity Reservations When Sharing**

The original notes mention sharing EC2 Reserved Instances through AWS RAM. To use the correct terminology, the following concepts should be distinguished:

- **EC2 Reserved Instances:** Primarily a pricing commitment mechanism that provides discounted rates for eligible usage over a specified term. This is not the type of resource shared through AWS RAM as described in the notes.
- **EC2 Capacity Reservations:** Used to reserve EC2 computing capacity in a specific Availability Zone. AWS supports sharing Capacity Reservations with other accounts through AWS RAM, subject to applicable conditions.

Therefore, when discussing sharing EC2 deployment capacity across accounts through AWS RAM, the correct term is **Capacity Reservations**, rather than using Reserved Instances as a general term.

**f. Practical Use Cases**

**Centralized Networking**

An Infrastructure account acts as the central networking management account, creating VPCs and Subnets according to common standards. The account then shares appropriate Subnets with Workload accounts.

Member accounts can use shared Subnets to deploy resources such as EC2 instances or supported services, while the overall network structure remains centrally managed by the owning account.

This model reduces duplicated networking infrastructure and helps enterprises maintain consistent configurations.

**Hybrid Cloud Hub**

An enterprise can organize a Hub Account as the central point for managing connectivity between its AWS environment and on-premises infrastructure. Member accounts use shared networking resources according to the common design, making centralized connection management and control easier.

**Multi-Account Architecture with AWS Control Tower**

Accounts can be organized into different OUs, such as:

- **Infrastructure OU:** Manages infrastructure and shared resources.
- **Security OU:** Manages security, auditing, and monitoring functions.
- **Workload OU:** Contains accounts used to deploy applications and business services.

AWS RAM can support sharing suitable resources among accounts in these OUs, depending on the applicable policies and supported resource types.

**g. Auditing and Change Management**

To monitor resource-sharing activities, enterprises can combine:

- **AWS CloudTrail:** Records API activities for auditing and change tracking.
- **Amazon EventBridge:** Receives events and triggers subsequent notification or processing workflows.
- **Amazon SNS or an appropriate notification mechanism:** Sends alerts to administrators when activities requiring attention are detected.

These notification workflows must be configured with suitable rules, targets, and permissions. AWS RAM should not be understood as automatically sending email notifications to the Root Account without additional configuration.

The speaker also recommended prioritizing infrastructure management through IaC tools such as Terraform or CloudFormation so that configurations can be version-controlled, reviewed, and deployed consistently.

**h. Usage Costs**

AWS RAM does not charge a separate fee for creating Resource Shares and sharing resources. However, the accounts using the resources remain responsible for charges generated by the underlying services.

For example, sharing a Subnet does not make EC2, EBS, NAT Gateway, or other networking components used in that environment free of charge.

**Key Takeaway from the AWS RAM Session:** AWS RAM helps solve resource-sharing and management challenges in Multi-Account environments. However, secure implementation requires clearly identifying resource owners, receiving accounts, granted permissions, regional scope, and the costs associated with each service. Combining AWS RAM with AWS Organizations, IAM, SCP, CloudTrail, and IaC helps establish centralized governance while maintaining separation of responsibilities.

### 2.3. Infrastructure and Source Code Security Assessments with AWS Security Agent

*Speaker: Thinh – Steel Solution*

**a. Background and the Need for Security Automation**

In modern software development, developers increasingly use AI tools to generate source code, configure infrastructure, and automate tasks. This accelerates development but also introduces new risks.

For example:

- Source code may unintentionally contain API Keys, Access Tokens, or sensitive information.
- Infrastructure configurations may expose unnecessary ports or place Internet-accessible resources in inappropriate locations.
- A Pull Request may introduce access-control issues, unsafe personal data handling, or missing input validation.
- Vulnerabilities that only appear when an application is running may not be detected by source code inspection alone.

**AWS Security Agent** was introduced as an AI-powered solution that supports security assessments across multiple development stages, from design to application testing.

**b. Three Main Functional Areas Introduced**

**Design Review – Architecture Design Assessment**

This function examines infrastructure definition files in Infrastructure as Code formats, such as Terraform and CloudFormation.

Its purpose is to detect design issues before infrastructure is deployed. Examples include:

- Internet-accessible resources placed in inappropriate locations.
- Network configurations that do not meet Public Subnet and Private Subnet separation requirements.
- Resource permissions or security configurations that are broader than necessary.

Reviewing infrastructure during the design stage helps teams identify issues early and prevents insecure configurations from reaching testing or Production environments.

**Security Code Review – Source Code Security Assessment**

This function was introduced with the ability to integrate into GitHub/GitLab Pull Requests or CI/CD pipelines.

When a developer creates a Pull Request, the system can analyze the source code, examine the changes, and search for potential security issues. After the assessment, AI provides comments and remediation suggestions for developers to review before merging the code.

Important scenarios include:

- Exposure of Personally Identifiable Information (PII) or Secrets.
- Insufficient access controls.
- Missing authentication or input validation.
- Changes that may violate internal security standards.

The benefit of this approach is that security reviews become part of daily development workflows rather than being performed only at the final stage.

**Automated PenTest Agent – Automated Penetration Testing**

Unlike approaches that only read source code or inspect IaC files, this function was described as enabling AI to actively interact with a running application to discover vulnerabilities.

The Agent can perform simulated user interactions such as:

1. Accessing the application within an authorized scope.
2. Performing actions through the application interface.
3. Exploring application workflows and interactive features.
4. Testing scenarios that may introduce security risks.
5. Consolidating findings into a report.

The report introduced during the presentation may include a Risk Score, vulnerability descriptions, reproduction steps, and supporting evidence.

This approach helps security teams identify issues that only appear while an application is running, rather than relying solely on static analysis results.

**c. Security Solutions for GitLab Self-hosted Environments**

One scenario discussed was an enterprise using GitLab Self-hosted in a private or isolated network environment.

In this situation, integrating external security tools requires special attention to data transmission paths and the risk of source code exposure.

The speaker discussed private connectivity approaches through mechanisms such as Tunnels, VPNs, or private connections to appropriate AWS resources. The objective is to support security assessments while maintaining control over data flows between internal environments and external services.

For real-world implementation, organizations must clearly define the connection model, access permissions, source code scope, and data protection policies.

**d. The Role of AI Security Agents in the Software Development Lifecycle**

The value of this solution lies in integrating security assessments into multiple development stages:

- **Before Deployment:** Review infrastructure design and IaC configurations.
- **During Development:** Inspect source code and Pull Requests.
- **Before Production Release:** Perform security testing on running applications.

As a result, development teams can identify issues earlier, reduce manual review workloads, and maintain security standards more consistently across teams.

However, AI should not be considered a complete replacement for security professionals. Findings must be reviewed, validated, and assessed according to their impact before changes are made to a system.

**e. Quotas and Pricing Considerations**

The event notes mention the following figures: 200 Design Reviews, 1,000 Security Code Reviews, and 400 task-hours for the Automated PenTest Agent per month.

These figures are retained as information presented by the speaker. However, they should not automatically be considered fixed Free Tier quotas or current free usage conditions. Quotas, Preview availability, pricing policies, and regional availability may change. The official Service Quotas and Pricing pages should be checked at the time of implementation.

**Key Takeaway from the AWS Security Agent Session:** Security must be integrated throughout the software development lifecycle. Reviewing architecture, source code, and running applications helps identify different categories of risks. Combining automation with human review enables businesses to accelerate development while maintaining information security requirements.

### 2.4. Building Agentic AI Systems with Amazon Bedrock AgentCore

*Speaker: Nguyen Son An – HCMUT/FCJ*

**a. Challenges of Bringing AI Agents into Production**

AI Agents are not limited to receiving questions and generating answers. An Agent capable of performing tasks must also maintain state, use tools, manage context, authenticate its identity, and monitor the entire execution process.

When bringing an Agent into a Production environment, engineering teams must address several challenges:

- **State:** Managing the state and progress of tasks.
- **Memory:** Storing conversation information and relevant facts for future interactions.
- **Gateway:** Providing mechanisms to connect to and coordinate the use of tools or services.
- **Security:** Controlling the Agent's identity, permissions, and scope of actions.
- **Protocols:** Supporting communication protocols between Agents, tools, and external systems.
- **Observability:** Monitoring operations, detecting errors, and analyzing how the Agent performs tasks.

If teams build all these components independently, they must handle many infrastructure, security, and operational challenges. This is the context in which Amazon Bedrock AgentCore was introduced.

**b. Overview of Amazon Bedrock AgentCore Components**

According to the presentation, the AgentCore ecosystem includes several components that support the development and operation of AI Agents:

- **Runtime:** Provides the Agent execution environment.
- **Memory:** Manages short-term and long-term information.
- **Gateway:** Helps Agents access and use tools or services.
- **Identity:** Supports Agent identity and access management.
- **Observability:** Monitors system activity and performance.
- **Browser Tool:** Supports browser-related operations.
- **Code Interpreter:** Supports code execution in appropriately configured scenarios.

These components can be combined according to the requirements of each system. It is not necessary to use every component in every application.

**c. AgentCore Runtime – The AI Agent Execution Environment**

AgentCore Runtime was introduced as a managed execution environment for AI Agents.

Instead of deploying and operating all the underlying infrastructure required to run an Agent, developers can package their applications using supported deployment formats and deploy them to Runtime.

According to the event notes, the deployment process can be described as follows:

1. Developers build the Agent's processing logic and required tools.
2. Package the application as a Container Image or source code package using a supported deployment format.
3. Store the Container Image in Amazon ECR or the source code package in Amazon S3.
4. Configure and deploy the Agent Runtime.
5. Use the provided Endpoint to invoke the Agent from an external application or system.

Another topic discussed was the **MicroVM** mechanism. It can be understood as an isolated execution environment associated with a session, helping prevent the state and resources of different sessions from interfering with one another.

Session isolation is important in systems that serve multiple users. For example, two customers may interact with the same AI Agent, but the first customer's conversation information must not appear in the second customer's session.

The presentation also introduced two response mechanisms:

- **Non-streaming:** The Agent processes the request and returns the result after completion.
- **Streaming:** The Agent sends the result in successive parts during processing, allowing the application to display or transmit responses earlier.

It is important to distinguish that MicroVM is a characteristic of AWS-managed execution environments. It should not be assumed that every AgentCore version or execution model necessarily runs on EC2 Spot Instances without supporting technical documentation.

**d. AgentCore Memory – Managing AI Agent Memory**

One of the important challenges for AI Agents is maintaining context across multiple interactions. If an Agent cannot retain necessary information, users may need to provide the same data again during future tasks.

AgentCore Memory was introduced with two main memory categories:

**Short-term Memory**

Stores information related to the current conversation session, such as conversation history and processing state.

Each session should be identified using an appropriate Session ID to ensure that data remains separated across different users or conversations.

For example, a user may ask an Agent for help booking a flight. The Agent needs to maintain previously provided information, such as the departure location, destination, departure date, and number of passengers, within the same processing session.

**Long-term Memory**

Stores information that may be valuable for reuse in future interactions. According to the event notes, four strategies were introduced:

- **Summary:** Summarizes previous conversations to retain important information without including the entire conversation history in the context of every processing request.
- **User Preferences:** Remembers user preferences and communication habits, such as preferred forms of address or frequently selected options.
- **Semantic:** Stores facts, data, and specialized terminology with stable meanings.
- **Episodic:** Remembers experiences or task execution procedures to support similar tasks in the future.

**Memory Branching** was also described by the speaker as being similar to Git branching. For example, a conversation can be divided into multiple processing branches: one branch for flight bookings and another for hotel reservations. Each branch can maintain its own context to reduce the risk of information from different tasks becoming mixed together.

This is a useful approach when designing Agent systems with multiple workflows. However, during implementation, teams must identify which components directly support branching and which capabilities need to be implemented at the application layer.

**e. Protocols and Integration Capabilities**

Agentic AI systems need to connect with tools, services, and other Agents.

The protocol names recorded in the notes include HTTP, MCB, A2A, and A2U. Among these, **MCB may be a transcription error for MCP (Model Context Protocol)**. Current AgentCore Runtime documentation refers to HTTP, MCP, A2A, and AG-UI protocols.

A general explanation of these protocols is as follows:

- **HTTP:** Supports request-and-response communication through APIs.
- **MCP (Model Context Protocol):** Provides a standardized protocol that allows Agents to discover and use tools.
- **A2A (Agent-to-Agent):** Supports communication and collaboration between Agents.
- **AG-UI:** Supports interactive user-interface experiences with Agents.

The important consideration is to choose protocols that fit the integration requirements of the system, rather than focusing solely on the AI model's ability to generate answers.

**f. Practical Significance of AgentCore in Enterprise Systems**

The presentation demonstrated that building Agentic AI systems for Production requires more than a standalone LLM.

An AI Agent serving real business processes needs to be able to:

- Receive and understand user requests.
- Maintain state and context during processing.
- Access authorized tools or services.
- Control identity and the scope of permitted actions.
- Record history and monitor execution results.
- Handle errors and continue tasks according to designed workflows.

AgentCore provides infrastructure components that support these requirements, reducing the amount of infrastructure and operational work that development teams must build and manage independently.

**Key Takeaway from the Agentic AI Session:** Bringing AI Agents into Production requires more than evaluating response quality. A complete architecture must include Runtime, Memory, Gateway, Identity, Security, and Observability. Among these, session management and user data isolation are particularly important requirements.

### 2.5. Automating Code Reviews and Autonomous Agents with AWS Kiro/Kiro Reil

*Speakers: Hieu Nghi and Khoa – ACB*

**a. Background of AI Adoption in Software Development**

As development teams grow and AI-powered coding tools become more widely used, the volume of generated source code and Pull Requests requiring review can increase rapidly.

Tech Leads and Senior Developers must spend considerable time on:

- Reading and evaluating changes in Pull Requests.
- Checking processing logic and potential defects.
- Comparing source code against internal architecture standards.
- Reviewing security-related issues.
- Providing comments and guidance to help developers fix problems.

If all these activities are handled manually, the review process can become a bottleneck, affecting the speed of code merging and deployment.

The presentation introduced ways to use AI Coding Assistants and Autonomous Agents to automate certain development, review, and system operation tasks.

**b. AWS Kiro and the Kiro Reil Demonstration**

In the notes, Kiro was introduced together with the name Kiro Reil. This report retains the name Kiro Reil as recorded during the event. The original presentation or speaker materials should be checked to confirm whether this refers to an Agent, an integrated tool, or a specific name used in the demonstration.

The capabilities presented included:

- AI-powered programming assistance.
- Automatic requirement analysis and source code generation.
- Support for specification-driven development workflows.
- Integration with GitHub and external services.
- Automation of repetitive tasks through schedules or events.
- Context management and access to project standards and documentation.

An important concept associated with Kiro is **Spec-driven Development**. Instead of immediately asking AI to generate a large amount of source code from a short prompt, developers first define requirements, design the solution, and identify specific tasks before implementation.

**c. Automating Tasks with Schedule Jobs**

One capability introduced was scheduling tasks for automatic execution.

Examples include:

- At 3 AM, the Agent automatically scans Pull Requests waiting for review.
- Every five minutes, the Agent checks the health status of designated AWS services.
- At 8 AM, the Agent automatically collects the latest AI news and sends a summary to the team.

This approach moves repetitive checking activities into automated workflows. Employees no longer need to perform each operation manually, while the system can still send notifications when problems are detected.

However, implementation requires appropriate access permissions, clearly defined Agent action scopes, controlled execution frequency, and measures to avoid unnecessary costs.

**d. Security Layer and Sensitive Data Management**

The presentation also emphasized protective mechanisms when using Autonomous Agents:

- Restricting dangerous commands, such as deleting files or infrastructure, when the Agent has not been granted appropriate authorization.
- Masking API Keys and Secrets in chat logs.
- Controlling access to GitHub Repositories and external services.
- Preventing the Agent from independently performing actions that may significantly affect the system.

An important consideration is that an Agent can perform real operations through integrated tools. Therefore, without proper access controls, an incorrect request or unsuitable decision may directly affect source code and infrastructure.

**e. Practical Demonstrations by ACB's Tech Lead**

**Demo 1 – Controlling an Agent Through Telegram**

The speaker connected a Telegram Bot to Kiro Reil. Users could send requests through messages, such as:

"Create an API to list customers with an active Pro plan."

After receiving the request, the Agent performed the following workflow:

1. Received and analyzed the request.
2. Connected to the configured GitHub Repository.
3. Analyzed the project structure and identified the files requiring changes.
4. Generated source code for the requested functionality.
5. Uploaded the changes to a working branch.
6. Created a Pull Request for the development team to review.

The demonstration showed that a chat interface can become a way to control software development workflows. However, Pull Requests still need to be reviewed and approved before changes are merged into the main branch.

**Demo 2 – Real-time Information Retrieval and System Health Monitoring**

The Agent was used to retrieve real-time BTC prices and check the health status of an AWS Database.

The metrics mentioned included:

- **CPU:** Computing resource utilization.
- **Storage:** Storage capacity.
- **Status:** Database operating status.

The demonstration showed that an Agent does more than generate content. It can also invoke external tools or APIs to retrieve data and then summarize the results in an easy-to-understand response.

For secure implementation, read-only permissions should be granted to monitoring tasks unless configuration changes are explicitly required.

**Demo 3 – Automation with Cron Jobs**

The speaker configured the following scheduled tasks:

- Every five minutes, check the health of AWS services and send alerts to a Telegram group.
- At 8 AM, collect the latest AI news and send a summary.

This mechanism automates routine monitoring and information-gathering activities. Instead of performing checks manually, operators receive information from the Agent according to the configured schedule.

**Demo 4 – Custom App: Code Review Automation**

This was one of the demonstrations with direct practical value for software development workflows.

The problem was that the number of Pull Requests increased as developers increasingly used AI to generate source code. Tech Leads had to review many changes within limited time while ensuring that the code complied with internal standards.

The presented solution used a Custom App and configured an Agent to act as a **strict but fair Senior Code Reviewer**.

The configuration process included:

1. Defining a System Role/System Prompt to specify the Agent's responsibilities, review approach, and level of strictness.
2. Attaching internal standards and documentation, such as Security Standards, Logging, and REST API guidelines.
3. Configuring a GitHub Personal Access Token with appropriate permissions so that the Agent could access Repositories and Pull Requests.
4. Establishing a workflow for analyzing Pull Requests and comparing changes against internal standards.
5. Allowing the Agent to provide comments, suggest remediation, and directly reference relevant sections of internal documentation.

For example, when the Agent detects a potential PII leak or missing security controls, it can explain the issue, identify the relevant source code location, and recommend an appropriate solution.

The value of this approach is that it standardizes part of the Code Review process. Internal standards are no longer limited to documentation; they can be actively applied during source code evaluation.

However, AI Code Review should not completely replace human approval. Engineers must still validate important issues involving security, business logic, and architecture.

**Demo 5 – Artifacts Generator**

The final demonstration introduced the ability to automatically collect IT recruitment data from sources such as ITViec and consolidate it into analytical dashboards.

The information discussed included:

- Job positions available in the market.
- Recruitment demand by job category.
- Published salary ranges.
- Data that can be used for comparisons and trend analysis.

This demonstrates how an Agent can combine data collection, information processing, and visual report generation.

In real-world implementation, attention must be paid to data source terms of use, access permissions, data quality, and update frequency to ensure meaningful analytical results.

**f. Context Window Management and Cost Optimization**

An important issue when using AI Agents is the **Context Window**, which refers to the limit on the amount of information a model can receive during a single processing request.

When a project contains large amounts of documentation, conversation history, source code, and internal standards, the context can grow rapidly. Including too much unnecessary information in every request may lead to inefficient token usage and reduce the model's ability to focus on important information.

The speaker introduced several optimization approaches:

- **Auto-compact context:** Automatically reducing context when usage approaches the limit.
- **Memory Cleanup:** Removing old or unnecessary information.
- **Steering File Management:** Retaining only the rules, instructions, and information that are genuinely necessary for the project.
- **Structured Documentation:** Separating standards, requirements, and instructions into different categories so that the Agent can retrieve relevant information more easily.

The 70–90% threshold recorded in the presentation is a reference from the demonstration and should not be considered a fixed threshold for every Kiro version or configuration.

**g. Spec-driven Development Philosophy**

An important message from the presentation was the software development process:

`Plan → Design → Task`

The three stages can be understood as follows:

- **Plan:** Clarify requirements, objectives, scope, and expected outcomes.
- **Design:** Develop the solution design, architecture, and implementation approach.
- **Task:** Divide the implementation process into specific tasks that can be tracked and reviewed.

Instead of providing a vague request and allowing AI to generate the entire application, developers should provide clear specifications, review the design, and track the results of each task.

This approach reduces ambiguity, makes it easier to detect differences between requirements and implementation results, and creates better conditions for evaluating source code quality.

**Key Takeaway from the AWS Kiro/Autonomous Agent Session:** AI can participate deeply in software development, from requirement analysis and code generation to Pull Request reviews and system monitoring. However, its effectiveness depends on specification quality, documentation, access permissions, and action-control mechanisms. Engineers remain responsible for technical decisions and deployment outcomes.

## 3. Key Knowledge and Lessons Learned

### 3.1. System Design Thinking Based on Real-world Needs

**Business-First – Starting with the Business Problem**

A technology solution only delivers real value when it solves a specific business problem. Before choosing AWS services or AI models, it is necessary to identify the users, understand the difficulties in the existing process, and define the expected outcomes.

For example, when building Voice AI for recruitment, the objective is not simply to create a chatbot that can speak. It is to reduce preliminary screening time, process large numbers of candidates, and record information consistently.

**Security-First – Prioritizing Security from the Design Stage**

Security should not be assessed only after a system has been completed. Requirements involving permissions, encryption, sensitive information protection, and monitoring must be considered from the architecture design stage.

Integrating security checks into IaC, Pull Requests, and CI/CD helps identify issues earlier and reduces the need to fix serious vulnerabilities after the system is already running.

**Autonomous and Continuous Learning – Moving Toward Autonomous Systems That Retain Information**

AI is moving beyond its role as a question-and-answer tool toward Agent systems capable of performing tasks through multiple steps and tools.

Building such systems requires attention to state management, memory management, access authentication, activity recording, and result control. Information storage is only valuable when data is properly separated between users, has a clearly defined purpose, and is managed securely.

**Spec-driven Development – Developing Software Based on Specifications**

When using AI Coding Assistants, developers should not focus solely on generating source code as quickly as possible. Requirements must be clarified, the design must be prepared in advance, and work must be divided into verifiable tasks.

The Plan → Design → Task process helps developers maintain control over implementation instead of relying entirely on AI-generated assumptions.

### 3.2. Knowledge of AWS Architecture and Services

- **Voice AI Architecture:** Understanding how ASR/STT, LLM, and TTS work together, as well as recognizing the differences between multi-stage models and direct speech-processing approaches.
- **Call Flow and Audio Processing:** Understanding the roles of SIP Server, Media Server, WebRTC, Noise Canceller, and VAD in an automated voice system.
- **High Availability:** Recognizing the importance of Multi-zone deployment for systems that need to maintain continuous service availability.
- **AWS Multi-Account:** Understanding how multiple AWS accounts are organized within AWS Organizations and how appropriate resources can be shared through AWS RAM.
- **Permissions and Governance:** Understanding the different roles of RAM Permissions, IAM Policies, and SCPs in controlling resource access.
- **Agentic Infrastructure:** Understanding the components required to bring Agents into Production, including Runtime, Memory, Gateway, Identity, and Observability.
- **Infrastructure as Code:** Recognizing the benefits of Terraform and CloudFormation for standardizing, version-controlling, and redeploying infrastructure.

### 3.3. Knowledge of Security and System Administration

- **Security Review:** Understanding the differences between architecture design assessments, source code reviews, and testing running applications.
- **Least Privilege:** Granting permissions according to actual requirements and limiting the scope of actions available to accounts or Agents.
- **Secrets Management:** Avoiding the storage or exposure of API Keys, Access Tokens, and credentials in source code or logs.
- **Audit and Observability:** Using logging, monitoring, and alerting tools to inspect system activities.
- **Human Review:** Maintaining engineer involvement in important decisions involving security, architecture, and business data.

### 3.4. Knowledge of AI and Automation

- **Prompt and System Role:** Creating clear instructions to define an AI Agent's role, responsibilities, limitations, and evaluation standards.
- **Memory Management:** Distinguishing between short-term and long-term memory and understanding the importance of context retention in multi-session conversational systems.
- **Tool Integration:** Understanding how Agents use APIs, GitHub, Telegram, or external services to perform tasks.
- **Scheduled Automation:** Applying scheduled execution to monitoring, data collection, and information summarization tasks.
- **Context Window Optimization:** Managing documentation and conversation history to reduce unnecessary content and use tokens more efficiently.

## 4. Applying the Knowledge to Work and Projects

### 4.1. Applying Voice AI to Customer Service and Recruitment Processes

The Cascading Model can be considered an approach for building Voice Bots because its architecture allows each component to be independently controlled and customized.

During implementation, attention should be given to:

- Testing STT with different regional accents and noisy environments.
- Normalizing text data before sending it to TTS.
- Designing structured conversation scripts and clearly identifying cases that require transfer to a human employee.
- Using Guardrails to validate generated responses.
- Measuring response time, intent recognition accuracy, and cost per call.

### 4.2. Applying AWS RAM to Multi-Account Infrastructure Management

In enterprise environments with multiple stages, such as Dev, Staging, and Production, resources can be organized through AWS Organizations, while AWS RAM can be used to share suitable resources.

For example, the Infrastructure account manages shared VPCs and Subnets, while the Workload account deploys applications into the shared Subnets.

The following aspects must be clearly identified:

- Which resources belong to the owning account.
- Which accounts are permitted to use the resources.
- Which operations are granted to each group.
- Which Regions and Availability Zones are used.
- The costs of associated services.
- Mechanisms for monitoring and auditing changes.

### 4.3. Integrating Security Checks into CI/CD Pipelines

A security control process can be established across multiple stages:

- Review IaC files before deployment.
- Inspect source code when developers create Pull Requests.
- Require responsible reviewers to review and approve changes.
- Perform application security testing in an appropriate environment before Production release.
- Record results and generate alerts when issues are detected.

This approach makes security an integral part of the development process rather than a separate activity performed only at the final stage.

### 4.4. Applying AgentCore When Building AI Agent Systems

When building an AI Agent for real business operations, it is necessary to clearly define the Agent's tasks, the tools it is permitted to use, and the data that must be retained between interactions.

The design can be divided into the following components:

- Runtime is responsible for executing the Agent.
- Memory manages information and context.
- Gateway supports tool connectivity.
- Identity and access control mechanisms govern permissions.
- Observability records execution activities, errors, and performance.

Before moving the system into Production, session isolation, error handling, permissions, and user data protection must be tested.

### 4.5. Applying Kiro and Autonomous Agents to Software Development Workflows

AI Coding Assistants can be used to support requirement analysis, source code generation, test creation, and change reviews.

A suitable workflow includes:

1. Identify requirements and functional scope.
2. Create specification and design documentation.
3. Divide functionality into smaller tasks.
4. Use AI to support the implementation of each task.
5. Review source code and test results.
6. Create Pull Requests and conduct reviews.
7. Merge source code only when it meets project standards.

For monitoring or information summarization tasks, Agents can be configured to run on a schedule. However, actions that may delete data, modify configurations, or affect Production environments must have restricted permissions and appropriate approval mechanisms.

## 5. Event Experience 

### 5.1. Learning from Speakers with Practical Experience

Speakers from Reai, Steel Solution, ACB Bank, the AWS Student Community Group, and the FCJ community shared different perspectives on applying Cloud and AI technologies in enterprise environments.

An important aspect was that the presentations did not simply introduce service names. They went deeper into specific challenges, such as optimizing Voice AI latency, managing resources in Multi-Account environments, controlling security, and automating Code Review workflows.

### 5.2. Observing Practical Technical Demonstrations

Two demonstration areas that made a strong impression were Voice AI and Autonomous Agents.

For Voice AI, observing an AI assistant conduct an interview call helped provide a clearer understanding of how speech recognition, content processing, and speech synthesis components work together.

For Kiro/Kiro Reil, sending requests through Telegram and allowing an Agent to interact with GitHub, create Pull Requests, or perform system checks demonstrated the potential for bringing AI into software development and operational workflows.

These demonstrations helped clarify the difference between an AI tool that only answers questions and an Agent capable of using tools to perform actual tasks.

### 5.3. Exploring Modern Technologies and Emerging Trends

The event provided an opportunity to explore several notable directions in the Cloud and AI ecosystem:

- Voice AI and Contact Center automation.
- AWS Multi-Account infrastructure governance.
- AI-assisted security assessments.
- Agentic AI and memory management.
- Autonomous Agents and automated Code Review.
- Spec-driven Development in software engineering workflows.

Understanding the roles and limitations of these technology groups provides a foundation for selecting appropriate solutions for different problems instead of simply following technology trends.

### 5.4. Networking and Knowledge Exchange

The Meetup also provided an opportunity for students, engineers, and enterprise Tech Leads to exchange knowledge. Participants could gain exposure to practical implementation experience, better understand industry job requirements, and identify the skills they should continue developing.

## 6. Conclusion and Overall Lessons Learned

Through the **First Cloud AI Journey: Weekly Meet Up 24/10**, it became clear that Cloud Computing and AI are increasingly being combined in the development, security, and operation of enterprise systems.

The five main topics provided complementary lessons:

- Voice AI demonstrated that applying AI to real-world communication requires coordination between audio processing, language models, speech synthesis, and infrastructure capable of responding quickly.
- AWS RAM highlighted the importance of centralized resource governance, appropriate resource sharing, and Least Privilege access control in Multi-Account environments.
- AWS Security Agent demonstrated that security must be integrated throughout the software development lifecycle, from infrastructure design to source code reviews and application testing.
- Amazon Bedrock AgentCore provided an overview of the components required to bring AI Agents into Production, particularly Runtime, Memory, Gateway, Identity, and Observability.
- AWS Kiro and Autonomous Agents demonstrated the potential to automate software development, Code Review, system monitoring, and data summarization tasks.

The most important lesson is that **technology should not be selected simply because it is new or offers automation capabilities. Instead, implementation should begin with a real problem, clearly defined system requirements, and a comprehensive evaluation of performance, security, cost, and operational capabilities**.

AI can help engineers handle many complex and repetitive tasks, but system quality still depends on architecture design, data control, access management, and result evaluation. Developers must maintain their analytical capabilities, system-level thinking, and responsibility for technical decisions rather than relying entirely on AI-generated results.

The event was an opportunity to strengthen AWS knowledge, broaden perspectives on Agentic AI trends, and better understand how emerging technologies are applied in enterprise environments. These insights can provide a useful foundation for further learning, personal projects, graduation projects, and career development in Cloud Computing and AI.

## 7. Event Photos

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