---
title: "Workshop"
date: 2026-12-20
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Offboarding Gatekeeper-Lite

## Overview

Offboarding Gatekeeper-Lite is an application that demonstrates an employee offboarding management workflow. The system centralizes departure information, generates task checklists for the HR, IT, and Finance departments, tracks task progress, and supports automated email reminders.

The frontend is developed using React and Vite and runs locally on the machine during the demonstration session. The backend and supporting services are deployed on AWS in the Singapore Region (`ap-southeast-1`). The employee data used during testing is simulated data.

## 1. Problem Statement

The employee offboarding process requires coordination among multiple departments. HR records employee information and the last working date; IT handles accounts, access permissions, and assigned company assets; Finance reviews the final payroll and any outstanding expenses.

When these tasks are tracked through separate emails or spreadsheets, it can be difficult to monitor overall progress. Tasks may be missed or become overdue, while processing history must be manually consolidated when a review is required. Reminding departments about upcoming deadlines can also be inconsistent.

This project aims to provide a centralized workflow in which each task is assigned to the responsible department, has a trackable status, and maintains a record of important actions.

## 2. Proposed Solution

The application uses a serverless architecture on AWS:

| Component | Service or Technology | Role |
|---|---|---|
| Frontend | React, Vite | Provides the interface for creating and retrieving departures and processing tasks; runs locally during the demonstration. |
| Authentication | Amazon Cognito | Manages user sign-in and the `hr`, `it`, and `finance` user groups. |
| API | Amazon API Gateway HTTP API | Receives requests and validates JWTs using the Cognito JWT Authorizer. |
| Business logic | AWS Lambda API | Checks role-based permissions, creates departures, and processes task updates. |
| Storage | Amazon DynamoDB | Stores metadata, tasks, workflow statuses, and audit events. |
| Scheduled reminders | Amazon EventBridge Scheduler and Sweeper Lambda | Checks open tasks on an hourly schedule during the testing phase. |
| Notifications | Amazon SNS | Distributes reminder emails to subscribed email addresses. |
| Logging | Amazon CloudWatch Logs | Stores Lambda execution logs to support operational monitoring and verification. |
| Service permissions | AWS IAM | Manages deployment permissions and execution permissions between components. |

When HR creates a departure, the system initializes a checklist containing eight tasks. Users can only view and process tasks within the scope of their assigned roles. HR can complete or waive a task and provide a reason for the waiver.

## 3. End-to-End Workflow

### Departure Creation and Processing Workflow

1. Users sign in to the frontend using Amazon Cognito accounts belonging to the HR, IT, or Finance groups.
2. HR enters departure information, including Employee ID, employee name, department, job title, and last working date.
3. The frontend sends a request to API Gateway with a JWT in the `Authorization` header.
4. API Gateway validates the JWT and forwards valid requests to the Lambda API.
5. The Lambda API identifies the user's role, checks permissions, and processes the business logic. When creating a departure, Lambda initializes eight tasks and writes the workflow data to DynamoDB.
6. IT and Finance view tasks assigned to their respective departments and update their statuses. HR can complete or waive tasks, while important actions are recorded in the audit history.

### Automated Reminder Workflow

1. During the testing phase, EventBridge Scheduler was configured to invoke the Sweeper Lambda once every hour.
2. The Sweeper Lambda queries `OpenTasksDueIndex` to identify open tasks that require deadline checks.
3. The worker classifies reminder levels according to task deadlines: within 24 hours before the due date, newly due or overdue by less than 24 hours, overdue by 24–72 hours, and overdue by 72 hours or more.
4. The worker uses conditional updates in DynamoDB to reduce duplicate notifications at the same reminder level.
5. For eligible tasks, the worker publishes notifications through SNS. Execution results are recorded in CloudWatch Logs.

The reminder workflow uses controlled at-least-once processing with duplicate handling. The report does not claim absolute exactly-once delivery across multiple services.

## 4. Additional (Optional)

The following items are potential future enhancements and have not been confirmed as implemented within the current project scope:

- Hosting the frontend on Amazon S3 and Amazon CloudFront; the frontend currently runs locally during the demonstration.
- Integrating with an external HRIS; no such integration is currently available.
- Restricting IAM permissions according to the principle of least privilege after reviewing the permissions actually required.
- Adding CloudWatch dashboards or alarms for API errors and Sweeper activities.
- Adding recovery mechanisms or notification failure-handling processes if required by operational needs.

## 5. Cost

The Billing screenshots used in this report display account-level figures. They do not include filters by project, service, tag, or stack, so they cannot be used to determine the costs specific to Offboarding Gatekeeper-Lite.

| Billing Metric | Value Shown in the Screenshot |
|---|---:|
| Month-to-date cost | $29.00 |
| Cost for the same period last month | $29.00 |
| Change compared with the same period | 0% |
| Current-month forecast | $54.84 |
| Previous month's total cost | $29.41 |
| Active budgets | 2, status OK |
| Cost anomalies during MTD | None detected |

The Credits page displays $137.91 in available credits, $62.09 used, $108.88 estimated remaining, and $91.12 estimated used. These are also account-level figures and should not be treated as costs specific to the application.

To estimate project-specific costs, the same date range should be used for comparisons, and expenses should be filtered by service or project tags, such as `Project=OffboardingGatekeeper` and `Environment=dev`, after the supported tags have been activated as cost allocation tags.

After testing, the cleanup screenshots confirm that the Sweeper schedule was disabled, the CloudWatch alarm and SNS notification topic were deleted, and the deletion of the Sweeper CloudFormation stack was initiated. The screenshots do not confirm that the stack reached `DELETE_COMPLETE`. The API Lambda function and its log group were still present at the time of capture.

## Workshop Contents

1. [Workshop Overview](5.1-Workshop-overview/)
2. [Prerequisites and Environment Setup](5.2-Prerequiste/)
3. [Verification of Core AWS Resources](5.3-AWS-core-resources/)
4. [Business Testing and Frontend Execution](5.4-Testing-and-Frontend/)
5. [Cost Estimation and Optimization](5.5-Cost-Estimation-Optimization/)
6. [Resource Cleanup](5.6-Cleanup/)