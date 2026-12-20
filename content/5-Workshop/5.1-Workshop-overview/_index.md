---
title: "Workshop Introduction"
date: 2026-12-20T00:00:00+07:00
weight: 10
chapter: false
pre: " <b> 5.1. </b> "
---

# 5.1. Workshop Introduction

## 5.1.1. Real-world Problem

In an organization, an employee offboarding process typically involves several departments, particularly Human Resources (HR), Information Technology (IT), and Finance. Each department is responsible for different tasks and must coordinate with the others to ensure that all required offboarding procedures are completed before the employee's last working day.

Specifically, the HR department is responsible for recording employee information, identifying the last working day, and initiating the offboarding process. The IT department handles tasks related to system accounts, access permissions, and assigned equipment. Meanwhile, the Finance department is responsible for reviewing matters related to company assets, outstanding financial obligations, and other remaining financial procedures.

When departments manage the process through emails, spreadsheets, or separate communication channels, progress information can become scattered across multiple locations. Managers may find it difficult to monitor the overall status of each offboarding record, identify incomplete tasks, and determine which department is responsible for handling them. In addition, maintaining an operation history and retrieving information for later verification can be time-consuming.

Another challenge is that task reminders often depend on manual follow-ups from managers or responsible employees. As the number of offboarding records increases, manually tracking deadlines and sending reminders may become inconsistent, increasing the risk of delayed or overlooked tasks.

To address these issues, the project aims to develop a centralized system for managing employee offboarding workflows. The system allows HR to create offboarding records, automatically generate task checklists, assign tasks to relevant departments, and monitor their progress. It also provides an audit trail of important operations and automatically sends reminders when tasks are approaching their deadlines or become overdue.

These requirements provide the foundation for **Offboarding Gatekeeper-Lite**, a demonstration application that manages employee offboarding workflows by combining a web-based interface with AWS services for authentication, business logic processing, data storage, and automated notifications.

## 5.1.2. Objectives and Scope

### a. Objectives

Offboarding Gatekeeper-Lite is developed to address the challenges of managing employee offboarding processes through a centralized interface and role-based access control. The project also provides an opportunity to practice integrating AWS cloud services to build and operate a serverless application.

The specific objectives are as follows:

- **Offboarding record management:** Allow HR users to create new offboarding records containing employee information, department details, and the last working date.
- **Automatic checklist generation:** Automatically generate eight tasks when a new offboarding record is created.
- **Department-based access control:** Organize users into three groups: HR, IT, and Finance. Each group is permitted to perform functions appropriate to its assigned role.
- **Task progress tracking:** Allow users to view task statuses and update task outcomes within their assigned responsibilities.
- **Audit trail management:** Record important business operations and events to support monitoring and verification.
- **Automated reminders:** Use Amazon EventBridge Scheduler and the Sweeper Lambda function to check upcoming or overdue tasks and send notifications through Amazon SNS.
- **Operational monitoring:** Use Amazon CloudWatch to collect execution logs and support the monitoring and troubleshooting of Lambda functions.

### b. Deployment Scope

Offboarding Gatekeeper-Lite is a demonstration application developed for learning purposes and practicing AWS services. The system focuses on offboarding workflow management, role-based access control, and notification automation. It is not intended to replace a full-scale Human Resources Management System (HRMS).

The current deployment scope is defined as follows:

| Component | Deployment Scope |
|---|---|
| Frontend | Developed using React.js and Vite, running locally on the development machine during demonstration sessions. |
| User Authentication | Amazon Cognito manages user accounts and the three user groups: HR, IT, and Finance. |
| Backend API | AWS Lambda and Amazon API Gateway HTTP API handle the application's business operations. |
| Database | Amazon DynamoDB stores offboarding records, task checklists, workflow control data, and audit logs. |
| Notifications | Amazon SNS distributes reminder emails to subscribed email addresses. |
| Automation | Amazon EventBridge Scheduler triggers the Sweeper Lambda function hourly. |
| Monitoring | Amazon CloudWatch stores execution logs and supports monitoring Lambda activities. |
| Service Permissions | AWS IAM manages deployment permissions and execution permissions between system components. |

To ensure that the documentation accurately reflects the implemented system, the following limitations and scope boundaries are applied:

- The system is not integrated with any external HRIS or Human Resources Management System.
- Employee information used during testing and demonstrations consists of simulated data rather than actual employee records.
- The React/Vite frontend runs locally on the development machine during demonstration sessions. It is not described as being hosted on Amazon S3 or Amazon CloudFront.
- Backend resources and supporting services are deployed on AWS in the Asia Pacific (Singapore) Region (`ap-southeast-1`).
- The automated reminder workflow uses EventBridge Scheduler, the Sweeper Lambda function, and Amazon SNS. An SQS Dead Letter Queue has not been confirmed in the current EventBridge Scheduler target configuration; therefore, it is not documented as an implemented resource.
- The Workshop focuses on resources and functions that have been deployed or verified in the project's environment. It does not assume the existence of features that are not included in the current implementation.

## 5.1.3. Proposed Solution

To address the challenges of employee offboarding management, Offboarding Gatekeeper-Lite combines a web-based application with AWS services. Each service performs a specific responsibility, forming a coordinated workflow that covers user authentication, request handling, business logic processing, data storage, and automated notifications.

### a. System Components

| Component | Service/Technology | Role in the System |
|---|---|---|
| User Interface | React.js, Vite | Provides interfaces for HR, IT, and Finance users to sign in, monitor offboarding records, and process assigned tasks. |
| User Authentication | Amazon Cognito | Manages user accounts, authenticates sign-in requests, and organizes users into the `hr`, `it`, and `finance` groups. |
| API Gateway | Amazon API Gateway – HTTP API | Receives requests from the frontend, validates JWTs through a JWT Authorizer, and forwards valid requests to the Lambda API function. |
| Business Logic Processing | AWS Lambda API | Handles business operations such as creating and retrieving offboarding records, completing tasks, and waiving tasks. |
| Data Storage | Amazon DynamoDB | Stores offboarding records, task checklists, audit logs, and records used to query tasks approaching their deadlines. |
| Automated Scheduling | Amazon EventBridge Scheduler | Triggers the Sweeper Lambda function hourly without requiring manual intervention from users. |
| Reminder Processing | AWS Lambda Sweeper | Queries open tasks, determines reminder levels, controls duplicate notifications, and publishes notifications to Amazon SNS. |
| Notification Delivery | Amazon SNS | Sends reminder emails to subscribed email addresses. |
| Monitoring and Logging | Amazon CloudWatch | Stores Lambda execution logs and supports the monitoring and troubleshooting of application activities and errors. |
| Access Management | AWS IAM | Controls deployment permissions and execution permissions for the services and components. |

### b. Database Structure and Responsibilities

Amazon DynamoDB is implemented using the Single-table Design approach, allowing multiple types of workflow records to be stored in a single table.

The main table used by the system is:

`offboarding-gatekeeper-dev`

The primary record types include:

| Record Type | Responsibility |
|---|---|
| META | Stores general information about an offboarding record, including employee details, department, last working date, and workflow status. |
| TASK | Stores individual checklist tasks, responsible departments, deadlines, and processing statuses. |
| AUDIT | Stores operation history and important business events. |
| Employee Guard | Supports the prevention of duplicate workflow creation for the same employee ID. |

Each newly created offboarding record generates 11 initial records, consisting of one META record, eight TASK records, one AUDIT record, and one Employee Guard record.

In addition to the primary keys `PK` and `SK`, the table uses a Global Secondary Index named `OpenTasksDueIndex`. This index allows the Sweeper Lambda function to query open tasks based on indexed attributes, supporting deadline checks and the identification of tasks requiring reminders.

### c. Main Business APIs

Amazon API Gateway provides HTTP APIs that allow the frontend to communicate with the backend. The current implementation includes the following routes:

| Method | Endpoint | Function |
|---|---|---|
| POST | `/departures` | Creates a new offboarding record. This operation is restricted to HR. |
| GET | `/departures` | Retrieves the list of offboarding records. This operation is restricted to HR. |
| GET | `/departures/{departureId}` | Retrieves an offboarding record and its associated tasks. |
| POST | `/departures/{departureId}/tasks/{taskId}/complete` | Marks a task as completed. |
| POST | `/departures/{departureId}/tasks/{taskId}/waive` | Marks a task as waived according to the business rules. |

The API routes are protected by a JWT Authorizer. After token validation, the Lambda API function performs additional role checks and applies the corresponding access control rules.

Authentication and business-level authorization are two separate steps. The JWT Authorizer verifies that the token is valid, while the backend checks the user's role and determines which operations and data the user is permitted to access.

## 5.1.4. Business Process Workflow

The system consists of two main operational workflows: the employee offboarding management workflow and the automated task reminder workflow.

### a. User Authentication and Offboarding Management Workflow

The process begins when a user accesses the frontend and signs in with an account managed by Amazon Cognito.

**Step 1. User Authentication**

Users access the React/Vite interface and sign in using an account associated with the HR, IT, or Finance role. Amazon Cognito verifies the authentication information and issues JWT tokens after successful sign-in.

**Step 2. Request Submission from the Frontend**

The frontend uses the issued token to send requests to Amazon API Gateway. The token is included in the `Authorization` header for authentication purposes.

**Step 3. JWT Validation**

Amazon API Gateway uses a JWT Authorizer to validate the token against the configured Cognito User Pool and App Client. Requests without a token or with an invalid token are rejected before they can reach the backend for business processing.

**Step 4. Request Forwarding to the Lambda API**

After successful authentication, API Gateway forwards the request to the AWS Lambda API function through the configured integration.

**Step 5. Role Validation and Business Logic Processing**

The Lambda API function identifies user information from the JWT claims, checks the user's role, and applies the corresponding authorization rules.

For example:

- HR users are permitted to create offboarding records and retrieve the overall list of records.
- IT users can only access and process tasks assigned to the IT department.
- Finance users can only access and process tasks assigned to the Finance department.

For the API that retrieves the overall list of offboarding records, access is restricted to users with the HR role.

**Step 6. Offboarding Record Storage**

When HR creates a new offboarding record, the Lambda API validates the input data, initializes eight checklist tasks, and creates the related workflow records in DynamoDB.

The initial records consist of one META record, eight TASK records, one AUDIT record, and one Employee Guard record, resulting in a total of 11 records.

**Step 7. Task Monitoring and Updates**

IT and Finance users sign in to the application to view their assigned tasks. They can update task statuses by marking tasks as completed or waiving tasks according to the application's business rules.

The Lambda API validates the user's permissions and updates the corresponding DynamoDB records. Important operations are also recorded in the Audit Log to support activity tracking and historical verification.

### b. Automated Reminder Workflow

In addition to the user-driven workflow, the system implements a background process that periodically checks open tasks and sends reminder notifications.

**Step 1. Scheduled Trigger**

Amazon EventBridge Scheduler is configured with the following schedule expression:

`rate(1 hour)`

The Scheduler uses the UTC timezone and invokes the Sweeper Lambda function every hour.

**Step 2. Task Querying**

After being triggered, the Sweeper Lambda function connects to DynamoDB and queries `OpenTasksDueIndex` to retrieve open tasks whose deadlines need to be evaluated.

**Step 3. Reminder Level Determination**

The Sweeper Lambda function compares the current time with each task's deadline to determine the appropriate reminder level.

The current implementation uses four reminder levels:

| Level | Time Condition |
|---|---|
| Level 0 | Within 24 hours before the task deadline. |
| Level 1 | From the task deadline to less than 24 hours overdue. |
| Level 2 | From 24 hours to less than 72 hours overdue. |
| Level 3 | 72 hours overdue or longer. |

**Step 4. Notification State Control**

Before sending a notification, the Sweeper Lambda function uses conditional claim and update operations in DynamoDB to reduce the possibility of multiple executions sending duplicate reminders for the same task and reminder level.

**Step 5. Email Notification Delivery**

For each eligible task, the Sweeper Lambda function publishes the notification content to an Amazon SNS Topic. SNS then distributes the notification to the email addresses registered through its subscriptions.

**Step 6. Logging and Monitoring**

Execution results are recorded in CloudWatch Logs. Changes related to reminder states and workflow history are processed according to the Sweeper logic and stored in DynamoDB.

It is important to note that publishing a message to SNS and updating DynamoDB involve operations across multiple services. Therefore, the current mechanism is described as an **at-least-once delivery approach with duplicate-notification controls**, rather than an absolute exactly-once delivery guarantee.

### c. Deployment Architecture Diagram

The architecture diagram must represent all system components and their relationships based on the actual deployed environment.

**Figure 5.1. Deployment architecture of Offboarding Gatekeeper-Lite on AWS.**

![Offboarding Gatekeeper-Lite deployment architecture on AWS](../../images/Kientructongquat-architecture-v2.png)

*Figure 5.1. Overall architecture and processing workflow of Offboarding Gatekeeper-Lite.*

**Notes for updating the architecture diagram before including it in the report:**

- Show the React/Vite frontend running locally on the development machine and communicating with AWS over HTTPS.
- Include Amazon Cognito and the three user groups: `hr`, `it`, and `finance`.
- Include API Gateway HTTP API with all five API routes.
- Show the JWT Authorizer integrated with the Cognito User Pool and App Client.
- Show the two separate AWS Lambda functions: Lambda API and Lambda Sweeper Worker.
- Include the DynamoDB table `offboarding-gatekeeper-dev` and its Global Secondary Index `OpenTasksDueIndex`.
- Show EventBridge Scheduler configured with `rate(1 hour)`, the UTC timezone, and the Sweeper Lambda as its target.
- Include the SNS Topic and the email notification delivery flow.
- Include CloudWatch Logs for monitoring Lambda execution.
- Represent IAM execution roles and their access relationships at an appropriate level of detail.
- Do not include an SQS Dead Letter Queue or any components that have not been deployed and verified in the current environment.
- Use `COMPLETED` as the final offboarding record status. Do not use `CLOSED`.

## 5.1.5. Expected Outcomes

After completing the Workshop, participants should be able to understand the architecture and interactions between AWS services in Offboarding Gatekeeper-Lite, as well as perform resource verification, deployment, and system operation within the defined project scope.

The expected outcomes include:

- Verifying the configuration and status of AWS resources used by the application, including Amazon DynamoDB, Amazon Cognito, AWS IAM, AWS Lambda, API Gateway, Amazon SNS, and Amazon EventBridge Scheduler.
- Preparing the local development environment, installing required dependencies, running backend tests, and executing `sam validate --lint` and `sam build`.
- Deploying and verifying the dedicated CloudFormation Stack for the automated reminder component using AWS SAM.
- Configuring the React/Vite frontend to connect to Amazon Cognito and API Gateway.
- Testing the application workflows for HR, IT, and Finance, including record creation, task viewing, status updates, and access control.
- Verifying offboarding records, task records, and Audit Logs stored in DynamoDB.
- Confirming the operation of EventBridge Scheduler, the Sweeper Lambda function, and email delivery through Amazon SNS.
- Reviewing Lambda execution logs through Amazon CloudWatch.
- Estimating AWS costs using a clearly defined workload scenario and identifying appropriate cost optimization measures.
- Performing controlled AWS resource cleanup after completing the demonstration and preserving all necessary evidence.

Through this Workshop, participants gain practical experience in developing, deploying, and operating a serverless application on AWS while understanding the responsibilities of individual services in a role-based workflow management and automation system.
