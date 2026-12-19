---
title: "Event 3"
date: 2026-11-14
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Event Report: FCAJ x FPTU: Cloud Mastery 1

## Event Objectives

- **Sharing Knowledge and Practical Experience:** Providing a comprehensive understanding of how to move AI Agent systems from experimental environments (Proof of Concept – PoC) into Production environments that meet demanding enterprise standards for security, performance, and reliability.
- **Mastering Advanced Technologies:** Introducing how to build modern Agentic AI infrastructure using the **Amazon Bedrock AgentCore** ecosystem, including **AgentCore Runtime**, authentication mechanisms such as **Inbound/Outbound Auth and Workload Access Token (WAT)**, connection management through **Bedrock AgentCore Gateway**, and multi-layer context management with **AgentCore Memory**.
- **Professional Development Orientation:** Equipping Cloud Engineers and enterprise AI specialists with standardized architectural design principles (Reference Architecture) and AI Agent testing, monitoring, and evaluation processes (Observability & Evaluation).

## List of Speakers

- **AWS Experts and FCJ (First Cloud Journey) Solution Engineers:** A team of Cloud and AI architecture experts from AWS, together with representatives from the FCJ community, sharing practical implementation experience and solutions to large-scale system challenges such as Khang Duong, Bao Nguyen, Khuong Huynh, Phuong Huyen 

## Key Highlights

### 1. Four Pillars and Challenges of Enterprise AI Implementation (The Four Pillars & Enterprise AI)

**A Comprehensive AI Ecosystem – More than a Model**

- Building a complete enterprise AI system involves more than simply selecting an AI model. The model is only one component of the overall system. To bring AI into real-world operation, six core components must be developed together:
  - **Data Pipeline:** Establishing processes for collecting, processing, standardizing, and providing data to the AI system.
  - **Security:** Protecting data and models while controlling access permissions.
  - **Scalability:** Ensuring that resources can scale as request volumes increase.
  - **Monitoring:** Tracking system activities and performance.
  - **Reliability:** Ensuring stable system operation and the ability to recover from failures.
  - **Cost:** Controlling and optimizing operating expenses.

**Security – Why Security?**

- Security is one of the most important requirements when deploying AI in enterprise environments. The presentation discussed three main layers of protection:
  - **KMS (Data Privacy):** Using AWS Key Management Service to manage encryption keys and help protect customer data and sensitive information.
  - **IAM (Access Control):** Controlling access to resources by clearly defining who is authorized to access them, who can execute tasks, and what actions are permitted.
  - **Guardrails (AI-specific Risk):** Controlling risks specific to AI, particularly Prompt Injection, an attack technique that uses unsafe instructions to manipulate AI systems into generating inappropriate responses or making incorrect decisions.

**Elastic Scalability**

- Enterprise AI systems need to automatically adjust resources according to actual usage demands. Several AWS services were mentioned:
  - **AWS Lambda:** Executing event-driven logic without requiring direct server management. Lambda can be compared to temporary staff who are only assigned work when needed.
  - **Auto Scaling:** Automatically increasing or decreasing the number of computing resources based on system workload.
  - **Load Balancer:** Distributing incoming traffic across processing components to prevent a single component from becoming overloaded.

**Reliability and Cost Efficiency**

- **Reliability:** Ensuring that backup resources and recovery mechanisms are available when failures occur, following the principle illustrated by the speaker: *"One oven breaks, a backup is ready."* The mechanisms discussed include Health Checks, Retry, Failover, and Alarm.
- **Cost Efficiency:** Preventing resource waste when the system has little or no incoming traffic, following the message *"Don't run everything when empty."* The recommended approaches include Pay-per-use, Right-sizing, and Caching.

**AWS Cloud Toolbox**

- **AWS Lambda:** Processes event-driven logic without requiring direct server management, similar to temporary employees who are called in only when work is available.
- **Amazon Bedrock:** Provides access to Foundation Models through APIs, similar to hiring a professional chef to handle AI-related tasks.
- **Amazon Bedrock AgentCore:** Acts as an infrastructure layer for managing and coordinating AI Agents, including Runtime, Memory, and Identity, similar to a restaurant manager overseeing the entire operation.

**Optimizing AI Operating Costs – Use AI Wisely**

- Not every task requires a large and expensive AI model. The model should be selected according to the complexity of each task.
- The speaker used the **Head Chef (Orchestrator)** analogy to describe a large model that is responsible for planning, analyzing, and coordinating tasks.
- Simpler and more specific tasks are then delegated to smaller, less expensive models (Small Models/Cheap Models), similar to the Main Course, Dessert, and Cashier roles in a restaurant.
- In addition, **Caching** can be used to store the results of frequently repeated questions or requests, reducing unnecessary model invocations and processing costs.

### 2. Challenges and Scaling AI Agents Across Enterprise Environments (Scaling Agents Across Enterprise)

**Three Major Challenges of Agentic AI**

- **Security & Scalability:** Which systems and resources is an Agent allowed to access? How much workload can the system handle when demand increases suddenly?
- **Integration & Context:** Can the Agent connect to real-world business systems? Can it maintain context and reuse information over an extended period?
- **Observability & Evaluation:** Can the enterprise monitor what the Agent is doing and accurately evaluate the quality of the results it produces?

**Two Core Challenges When Scaling Systems – Case Study: Cox Automotive**

- **Challenge 1 – Security and Data Access Permissions:**
  - Agents needed to access sensitive customer data across several major brands, including Autotrader, Kelley Blue Book, Manheim, and Dealertrack.
  - However, the organization did not yet have a standardized security model specifically designed for Agents.
  - This created a need to establish access controls based on the **Least Privilege** principle, ensuring that each Agent could only access the data and resources required to perform its assigned tasks.

- **Challenge 2 – Execution Infrastructure and Scalability:**
  - The organization lacked a standardized environment for deploying, executing, and coordinating AI Agents.
  - It did not yet have a Reference Architecture and deployment patterns capable of demonstrating that the system could handle sudden increases in workload.
  - Therefore, it was necessary to build infrastructure that could scale, support centralized management, and maintain stability when Agents were deployed in real-world environments.

- **Enterprise Message:** *"How do we move at the speed of a startup while maintaining the discipline of a large enterprise?"* – Marianne Johnson, EVP & Chief Product Officer, Cox Automotive.

### 3. Hybrid Architecture and Real-world System Integration (Case Study: Mobileye)

**Current Situation and the Problem to Be Solved**

- According to the information shared, highly skilled engineers at Mobileye previously spent up to **66% of their time** switching between multiple backend systems simply to collect information and respond to individual customer support tickets.
- This reduced the time available for higher-value engineering work while making the request-handling process more complex and time-consuming.

**Secure Hybrid Architecture Model**

- The solution introduced a hybrid architecture combining On-premises infrastructure with AWS AgentCore services:

- **On-premises Infrastructure:**
  - Runs a **Local Orchestrator** responsible for retrieving ticket information and sending responses.
  - The **Ticket System** remains within the internal network and does not expose a direct inbound connection from AWS into the On-premises environment.
  - This design helps reduce the risk of unauthorized external access to the organization's internal network.

- **AWS AgentCore:**
  - Deploys a **Support Agent** on **AgentCore Runtime** to process customer support requests.
  - Manages authentication credentials securely through **AWS Secrets Manager**, helping prevent credentials from being exposed during system processing and integration.

- **Mobileye Services:**
  - Uses a **Data Pipeline MCP** to transmit real-time operational information, including Live Status, Logs, and Errors.
  - Connects to an **LLM Gateway** to manage the usage of Claude models according to configured quotas.

**Key Architectural Advantages**

- No direct inbound connection is established from AWS into the internal On-premises network. This helps reduce the attack surface and limits the need to open external access ports.
- Data is retrieved and updated directly at inference time through the MCP protocol, allowing the Agent to use information that reflects the actual state of the system.
- The entire processing workflow can be monitored through Tracing, covering the following stages:

  `Request → MCP Tool Calls → Reply`

- Tracking the complete workflow enables the engineering team to identify the incoming request, the tools invoked by the Agent, and the final response.

### 4. AI Agent Monitoring and Evaluation (Observability & Evaluation)

**Key Principle**

- Unlike traditional software, AI Agents do not always indicate problems through explicit error messages (*Don't throw errors*). An Agent may technically complete its execution process but still provide an incorrect answer, use an inappropriate tool, or perform inaccurate reasoning.
- Therefore, when deploying AI Agents, enterprises need to closely monitor the entire execution process (**Observe**) and automatically evaluate the quality of the results (**Evaluate**) in every execution session.

**Step 1 – Observe**

- **Recording the Entire Interaction Flow:**
  - Monitoring every stage from the moment the Agent receives a request until it completes the task.
  - The general processing flow is:

    `Request → Tool Call → Tool Call → Reply`

- **Detailed Tracing of Each Step:**
  - Recording input data (Inputs).
  - Recording output data (Outputs).
  - Monitoring processing latency.
  - Tracking the number of Tokens consumed during execution.

- **Practical Cases:**
  - **Cox Automotive:** Logs interactions to analyze and debug the Agent's reasoning capabilities.
  - **Mobileye:** Performs detailed Tracing of every tool invocation through the MCP protocol, making it possible to identify how the Agent interacts with external services.

**Step 2 – Evaluate**

After collecting operational data, it is necessary to evaluate whether the Agent has performed the assigned task correctly and produced results that meet the requirements. Three methods were introduced:

- **Code Checks:** Using automated validation rules to verify Schema correctness, data field structures, and predefined business rules.
- **LLM-as-a-Judge:** Using an independent LLM model to evaluate and score the Agent's responses based on an established set of evaluation criteria (Rubric).
- **Red Teaming:** Simulating attack scenarios or unsafe usage situations to test the system's resilience before making the solution available to real users.

**Practical Results Shared**

- **Mobileye:** Set an initial target of 95% accuracy before developing the system and eventually achieved **98%**, according to the presentation.
- **Duolingo:** Applies direct evaluation based on differences between results (Diffs), rather than simply comparing or evaluating plain text.

These examples demonstrate that AI Agent evaluation must consider multiple criteria, including data correctness, tool execution capabilities, response accuracy, and the extent to which business requirements are satisfied.

### 5. AgentCore Runtime Management Framework and Universal Authentication Structure (Runtime & Universal Auth)

**Position and Role of AgentCore**

- **Amazon Bedrock AgentCore** acts as an infrastructure layer that provides Managed Agent Capabilities.
- It sits between the AI model (Model) and the Agent application (Agent Application), supporting secure connections to external business systems such as an Order System.
- Instead of requiring each Agent to independently build all execution, authentication, and tool-connection mechanisms, enterprises can use AgentCore's managed components to standardize their architecture.

**AgentCore Runtime – Agent Execution Environment**

- Provides managed computing infrastructure (Managed Compute) for deploying and operating AI Agents.
- Supports the isolation of individual working sessions (Isolated Sessions), such as Session A and Session B, helping prevent interference and data leakage between sessions.
- Can automatically scale according to the system's processing demands.
- Supports rapid Agent application development through the **Strands Agents SDK**, which helps developers build Agent logic and integrate the necessary tools.

**Universal Five-step Authentication Framework (Universal 5-step Skeleton)**

The presentation introduced a general authentication framework for controlling how AI Agents access enterprise systems and resources.

- **Inbound Auth – Inbound Authentication:**
  - Authenticates users or applications when they access the Agent endpoint.
  - JWT or IAM Authorizer can be used to verify identity and access permissions.
  - The objective is to ensure that only authorized entities can submit requests to the Agent.

- **Outbound Auth – Outbound Authentication:**
  - Manages the Agent's authorization to access external resources and tools.
  - An Agent may perform actions on behalf of a user (Act on Behalf of User), but it must comply with the granted authorization scope.
  - This mechanism helps control how the Agent uses a user's permissions when interacting with business systems.

- **Workload Access Token (WAT) – Workload Access Token:**
  - Provides an identity that combines **Agent Identity** and **User Context**.
  - For example, a Bearer Token may confirm that Agent #A-1 is performing a task on behalf of user Guest RU-77.
  - Combining the Agent's identity with the user's context makes it possible to identify who is performing an action and on whose behalf that action is being executed.
  - The token is stored securely in a **Token Vault** to reduce the risk of exposing authentication credentials.

**Bedrock AgentCore Gateway and Identity**

- **Bedrock AgentCore Gateway** and **Identity** provide components that support connection management, authentication, and AI Agent tool usage.
- The capabilities introduced include:
  - **Tools Creation/Search:** Registering, managing, and discovering tools that Agents can use.
  - **Fine-grained Access Control:** Establishing detailed permission controls for individual Agents, users, or resources.
  - **Private Connectivity:** Supporting private connections to improve security when integrating with external systems.
  - **Token Caching:** Caching tokens to optimize authentication processes and reduce repeated operations.
  - **Amazon Cognito Integration:** Integrating Amazon Cognito as an Identity Provider to support user identity management and authentication.

### 6. Long-term Context Management with Amazon Bedrock AgentCore Memory (Context Window & Memory Architecture)

**Standard Context Window Structure**

- A **Context Window** is the information space that an AI model uses to receive and process a request during a single execution. Context quality directly affects the Agent's ability to understand requests and generate appropriate results.
- According to the presentation, a standard Context Window may include:

  - **System Prompt:** Fundamental instructions defining the AI's role, objectives, and operating principles through Prompt Engineering.
  - **Instructions:** Specific guidelines describing tasks and processing procedures.
  - **Documents:** Documents and knowledge sources provided through RAG/Knowledge Bases to help the Agent retrieve information.
  - **Memory:** A memory component that stores important information from previous interactions. It is essential for delivering personalized experiences but is often overlooked during system design.
  - **Tools:** Tools and action capabilities that the Agent is authorized to use.
  - **Message History:** The current conversation history, helping maintain context throughout interactions with the user.

**Three Core Pillars of AgentCore Memory**

- **Simplified Memory Management:**
  - Supports memory storage and retrieval with only a relatively small amount of code.
  - Automates processes such as Vector Embeddings generation, data storage, and Memory Consolidation.
  - Supports Reflection processes to summarize and extract valuable information from previous interactions.

- **Enterprise-grade Security:**
  - Supports memory partitioning by User, Project, or Business Unit.
  - Data is stored in an encrypted environment to enhance information protection.
  - Ensures that data belonging to different entities remains separated, reducing the risk of retrieving information from another user or project.
  - Supports secure connectivity options within VPC environments according to the configured architecture.

- **Deep Customization:**
  - Supports customization of short-term and long-term memory management across multiple Sessions.
  - Allows memory extraction and storage strategies to be adjusted according to specific business requirements.
  - Aims to improve accuracy, retain relevant information, and enhance the personalization of Agent responses.

**Two-tier Memory Architecture (Short-term & Long-term Memory Architecture)**

- **Short-term Memory:**
  - Synchronizes conversation message data and Session State in real time.
  - Helps the Agent retain information within the current session without requiring users to repeatedly provide previously shared data.
  - For example, when a user asks an Agent to process an order, information such as the order ID, status, and conversation details can be maintained throughout the session to support subsequent steps.

- **Long-term Memory:**
  - Automatically extracts information from Short-term Memory through an asynchronous process to create knowledge that can be reused in future sessions.
  - The memory extraction strategies introduced include:
    - **Summarization:** Summarizing conversation content to retain important information.
    - **User Preferences:** Remembering user preferences and habits.
    - **Episodic:** Recording sequences of events and task execution steps from previous interactions.
    - **Semantic:** Storing knowledge, facts, and information with stable meanings.
    - **Custom Strategy Hydration:** Customizing memory retrieval strategies and injecting relevant memory information into the Agent's context through the Batch API.

## Key Takeaways

### Design Thinking

- **A Comprehensive Ecosystem – More than a Model:** When building enterprise AI Agents, the Model should not be considered the entire system. An AI model is only one component of an overall architecture that includes Data Pipeline, Security, Scalability, Monitoring, Reliability, and Cost.
- **Business-First and Security-First:** Every Agent design should originate from actual business requirements while following the Least Privilege principle, protecting customer data, and preventing risks such as Prompt Injection from the architecture design stage.
- **Appropriate Model Separation – Use AI Wisely:** Apply the "Head Chef" approach, in which a large model acts as the Orchestrator, analyzes requirements, and creates plans, while simpler execution tasks are delegated to smaller, less expensive models to optimize costs and latency.

### Technical Architecture

- **Standardized Agentic Infrastructure (Amazon Bedrock AgentCore):** Understand how AgentCore Runtime manages computing resources and isolates Sessions, how AgentCore Gateway manages Inbound/Outbound authentication and Workload Access Tokens (WAT), and how AgentCore Memory stores and manages context.
- **Secure Hybrid Architecture:** Understand how to design integration workflows between On-premises systems and Cloud Agents through the MCP protocol and AWS Secrets Manager, minimizing the need to open inbound connections into internal networks.
- **Universal Five-step Authentication Framework:** Understand how to use Workload Access Tokens (WAT) by combining Agent identity and User context to manage enterprise resource access in a legitimate, secure, and auditable manner.

### Modernization Strategies and Technologies

- **Automated Testing and Scoring (Observability & Evaluation):** Move from manual testing to a two-step automated process:
  - **Observe:** Monitor and record each Request, Tool Call, processing latency, and Token consumption in detail.
  - **Evaluate:** Assess result quality through Code Checks, LLM-as-a-Judge, and Red Teaming.
- **AI Context Optimization with Two-tier Memory:** Combine Short-term Memory to maintain the current conversation with Long-term Memory to automatically extract long-term knowledge, such as Semantic, Episodic, and User Preferences. This approach helps Agents maintain personalized context, improve response quality, and use processing resources more efficiently.

## Applying the Knowledge to Work

- **Deploying AI Agents for Technical Support and Customer Service:** Apply the Hybrid Architecture presented in the Mobileye case study to connect internal ticketing systems with Cloud Agents through the MCP protocol. Agents can assist with information collection, status analysis, and response suggestions, reducing repetitive workloads for engineering teams.
- **Standardizing Agent Execution Infrastructure on AWS:** Use Amazon Bedrock AgentCore Runtime together with the Strands Agents SDK to build, package, deploy, and scale AI Agents in enterprise environments.
- **Configuring Agent Security and Access Control:** Integrate Bedrock AgentCore Gateway with Workload Access Token (WAT) mechanisms to manage secure authorization when Agents access internal APIs or Databases. Each Agent should be granted only the permissions necessary for its assigned tasks.
- **Building Automated Monitoring and Evaluation Systems:** Establish detailed Tracing processes covering inputs, outputs, latency, and Token consumption. In addition, apply the LLM-as-a-Judge method to evaluate Agent response quality before deploying the system to Production.
- **Integrating Long-term Memory (AgentCore Memory):** Build memory storage and partitioning mechanisms by user or project within an appropriate architecture. Automate long-term knowledge extraction using Semantic and Episodic strategies, enabling Agents to maintain personalized context for each user across subsequent interactions.

## Event Experience

### Learning from Experienced Speakers

- Speakers and solution experts shared practical experience from large-scale projects at Cox Automotive, Mobileye, and Duolingo. These insights helped participants better understand the challenges of security, scalability, system integration, and monitoring when bringing AI Agents into Production environments.
- Real-world examples clarified the differences between building an experimental AI model and deploying an Agentic AI system that meets enterprise operational requirements.

### Exploring Practical Architectures and Technologies

- Gained direct insights into Reference Architectures, particularly Inbound/Outbound Auth flows, the operation of Workload Access Tokens (WAT), and the MCP protocol for connecting and exchanging data between Agents and external systems.
- Developed a clearer understanding of the roles of Runtime, Gateway, and Memory in building AI Agent systems that can operate securely while maintaining context.

### Exploring Modern Tools

- Had the opportunity to explore AWS's AI Agent management ecosystem through **Amazon Bedrock AgentCore**, including Runtime, Gateway, Memory, and Evaluations.
- Gained a better understanding of how these tools can be applied to standardize execution infrastructure, authentication, memory management, and AI Agent quality evaluation.

### Networking and Knowledge Exchange

- The workshop provided an opportunity for Cloud Engineers, security specialists, and AI developers to discuss the challenges of deploying AI Agents in enterprise environments.
- Discussions focused on balancing startup-level innovation speed with the governance, security, and stability requirements of large organizations.

## Lessons Learned

- An AI Agent is not simply a standalone LLM model. It is a complex infrastructure system that requires close integration between the execution environment (**Runtime**), connection and authentication mechanisms (**Gateway/Auth**), context management (**Memory**), and continuous monitoring and evaluation (**Observability & Evaluation**).
- In addition to intelligent processing capabilities, an Agent system must meet requirements for data security, access control, scalability, reliability, and cost optimization.
- Developers need an overall system-design mindset, a clear understanding of AI's limitations, and appropriate control mechanisms before deploying Agents in real-world environments.

## Event Photos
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
