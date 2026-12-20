---
title: "Inspection of Core AWS Resources"
date: 2026-12-20
weight: 30
chapter: false
pre: " <b> 5.3. </b> "
---

After preparing the AWS account, development tools, and project source code, the next step is to inspect the AWS resources currently used by Offboarding Gatekeeper-Lite.

The system is built by integrating multiple AWS services, each of which performs a specific responsibility. Amazon DynamoDB stores workflow data; Amazon Cognito manages user identities and authentication; AWS IAM controls access permissions; AWS Lambda processes business logic; Amazon API Gateway receives requests from the frontend; Amazon CloudWatch supports monitoring; Amazon SNS distributes email notifications; AWS CloudFormation manages the Sweeper stack; and Amazon EventBridge Scheduler invokes the Sweeper Lambda on a schedule during testing.

This section provides instructions for inspecting the configuration, status, and relationships between the core AWS resources before proceeding with application operation and business workflow testing.

## 5.3.1. Inspection Scope

The AWS services inspected in this section include:

| No. | AWS Service | Main Resources | Role in the System |
|---|---|---|---|
| 1 | AWS IAM | IAM Users, Policies, and Execution Roles | Manages deployment identities and execution permissions between services. |
| 2 | Amazon DynamoDB | `offboarding-gatekeeper-dev` and `OpenTasksDueIndex` | Stores offboarding records, tasks, and operation history. |
| 3 | Amazon Cognito | User Pool, App Client, and Groups | Authenticates users and manages the three HR, IT, and Finance groups. |
| 4 | AWS Lambda API | `offboarding-gatekeeper-dev-api` | Processes the application's main business operations. |
| 5 | Amazon API Gateway | HTTP API `3winvwsc90` | Receives requests, validates JWTs, and forwards requests to the Lambda API. |
| 6 | Amazon CloudWatch | Log Groups, Log Streams, and Metrics | Stores execution logs and supports Lambda activity monitoring. |
| 7 | Amazon SNS | SNS Topic and Email Subscription | Distributes reminder emails to registered email addresses. |
| 8 | AWS CloudFormation | Stack `offboarding-gatekeeper-dev-sweeper` | Manages the Sweeper Lambda, IAM roles, log group, SNS topic, and Scheduler resources declared in the stack. |
| 9 | Amazon EventBridge Scheduler | Schedule `offboarding-gatekeeper-dev-sweeper-hourly` | Invokes the Sweeper Lambda hourly during testing; the schedule was disabled during cleanup. |

## 5.3.2. Reference Environment Information

The following information is used to identify and verify AWS resources during the Workshop:

| Property | Value |
|---|---|
| AWS Region | Asia Pacific (Singapore) |
| Region Code | `ap-southeast-1` |
| AWS CLI Profile | `offboarding-deployer` |
| Deployment IAM User | `sam-deployer` |
| DynamoDB Table | `offboarding-gatekeeper-dev` |
| DynamoDB GSI | `OpenTasksDueIndex` |
| Cognito User Pool | `ap-southeast-1_G2P3FBCsJ` |
| Cognito App Client | `aushg3brrhr8ms443kjn1ec6c` |
| Lambda API | `offboarding-gatekeeper-dev-api` |
| API Gateway ID | `3winvwsc90` |
| API Gateway Stage | `dev` |

This information serves as a reference for locating the correct resources in the AWS Management Console and executing AWS CLI commands. Before performing any operation, the developer must verify the AWS account, current identity, and selected Region.

## 5.3.3. Implementation Guidelines

The core resources listed above already exist and are being used in the project environment. Therefore, the operations in this section focus on inspecting and verifying their configurations rather than automatically creating new resources.

The following guidelines must be observed:

- Do not create additional DynamoDB tables or User Pools that duplicate existing resources.
- Do not delete or modify workflow records solely for the purpose of capturing evidence.
- Do not change API Routes, JWT Authorizers, or Lambda Integrations without first evaluating the impact on the frontend.
- Do not use the AWS root account for routine deployment operations.
- Do not include passwords, Access Keys, Secret Access Keys, JWTs, or Session Tokens in report screenshots.
- Record IAM Role names, Policy names, SNS Topic names, and other configuration details only after verifying them directly in the AWS account.
- Distinguish between the existing core resources and the resources managed by the separately deployed Sweeper Stack.

## 5.3.4. Inspection Procedure

The services are inspected in the same order as they are organized in the Workshop directory:

1. **AWS IAM:** Verify the deployment identity and access permissions of the system components.
2. **Amazon DynamoDB:** Inspect the database table, primary keys, GSI, and workflow records.
3. **Amazon Cognito:** Inspect the User Pool, App Client, and three user groups.
4. **AWS Lambda API:** Inspect the Backend configuration and business logic implementation.
5. **Amazon API Gateway:** Inspect the HTTP API, Routes, JWT Authorizer, Integration, and Stage.
6. **Amazon CloudWatch:** Inspect execution logs and monitoring information for the Lambda functions.
7. **Amazon SNS:** Inspect the Topic and Email Subscription used for notifications.
8. **AWS CloudFormation:** Review the Sweeper stack, change set, resource list, and deployment events.
9. **Amazon EventBridge:** Distinguish the default event bus from Scheduler; verify the Sweeper schedule, target, and schedule state using the relevant evidence.

For each service, the developer should record the verification results from the AWS Management Console and use AWS CLI commands when additional technical inspection is required.

## 5.3.5. Expected Outcomes

After completing Section 5.3, the developer should be able to identify the core AWS resources used by the system, inspect the status and configuration of each service, and verify the relationships between the system components.

The inspection results provide the foundation for launching the frontend, performing business operations under the HR, IT, and Finance roles, and validating the automated reminder workflow in the following sections.
