---
title: "Frontend Testing and Execution"
date: 2026-12-20
weight: 40
chapter: false
pre: " <b> 5.4. </b> "
---

# 5.4. Business Workflow and Frontend Testing

After verifying the AWS resources in Section 5.3, this section documents the results of accessing the Offboarding Gatekeeper interface, authenticating users with the three roles HR, IT, and Finance, creating and retrieving departure records, updating task statuses, and comparing the Sweeper execution results in AWS. The screenshots were captured at different points during the testing session; each screenshot reflects the state at the time it was taken.

## 5.4.1. Accessing the Frontend and Authenticating Users

The frontend was accessed through the development origin `http://localhost:5173`, which had been specified in the HTTP API CORS configuration in Section 5.3.5. After signing in through Amazon Cognito, the page confirmed successful authentication and displayed the corresponding role and Cognito group. The three screenshots below have their account identifiers hidden.

![Successful sign-in confirmation with the Human Resources role](../../../images/frontend-auth-hr.png)

*Figure 5.4.1. Amazon Cognito successfully authenticated the user; the application received the Human Resources role and the `hr` group.*

![Successful sign-in confirmation with the IT Operations role](../../../images/frontend-auth-it.png)

*Figure 5.4.2. The application received the IT Operations role and the `it` group.*

![Successful sign-in confirmation with the Finance role](../../../images/frontend-auth-finance.png)

*Figure 5.4.3. The application received the Finance role and the `finance` group.*

## 5.4.2. Creating and Retrieving Departure Records

The HR dashboard contains a **Create New Departure** form with the fields Employee ID, Employee Name, Department, Job Title, and Last Working Date. Required fields are marked with an asterisk (`*`). The **Find Departure** section allows users to retrieve a departure record using its Departure ID. The form screenshot shows the interface in its initial state, awaiting data entry. Therefore, it confirms the available form fields but does not demonstrate a form submission.

![Departure creation form and record lookup section](../../../images/frontend-create-departure.png)

*Figure 5.4.4. The workflow creation form and departure lookup function on the dashboard.*

To prepare test data, the `create_departure` service function was called in the development environment. The result recorded a departure in the `OPEN` state, containing a total of eight tasks, all of which were initially open. The Departure ID was then used to retrieve the record through the frontend.

![Test departure creation response from the service](../../../images/frontend-test-record-created.png)

*Figure 5.4.5. The `create_departure` response shows that the test record was created with eight open tasks.*

The test record used Departure ID `dep_sweeper_test_20261209`, Employee ID `TEST-SWEEPER-20261209`, display name `Sweeper Test Employee`, department `QA`, job title `QA Test`, and last working date `13 Dec 2026`. The initial interface screenshot records the departure in the `OPEN` state, with eight tasks: 8 open, 0 completed, and 0 waived.

![Test departure record retrieved before task updates](../../../images/frontend-departure-initial.png)

*Figure 5.4.6. Departure information and the initial status of all eight tasks displayed on the frontend.*

## 5.4.3. Checking Tasks by Role and Updating Their Statuses

After retrieving the same Departure ID, the interface filtered the task list according to the signed-in user's role. The screenshots record the task scope and selected statuses after the corresponding operations:

| Role | Tasks displayed | Statuses recorded in the screenshots |
|---|---:|---|
| HR | 8 | Initially: 8 open. After the subsequent operations: 5 open, 2 completed, and 1 waived. |
| IT | 3 | 2 open, 1 completed; the **Collect company assets** task is displayed as `DONE`. |
| Finance | 2 | 1 open, 1 completed; the **Calculate final payroll** task is displayed as `DONE`. |

Under the HR role, the user opened the waiver section for the **Conduct exit interview** task, entered the reason `Waived for testing HR approval and audit logging.`, and selected **Confirm Waive**. The subsequent screenshot shows the task in the `WAIVED` state. Tasks completed by IT and Finance are also included in the overall departure status.

![IT role displaying three tasks with one completed](../../../images/frontend-it-after-completion.png)

*Figure 5.4.7. The IT role displays only its three assigned tasks; **Collect company assets** is in the `DONE` state.*

![Finance role displaying two tasks with the payroll task completed](../../../images/frontend-finance-after-completion.png)

*Figure 5.4.8. The Finance role displays two tasks; **Calculate final payroll** is completed, while **Settle outstanding expenses** remains open.*

![Form for entering a waiver reason and confirming the waiver](../../../images/frontend-hr-waive-reason.png)

*Figure 5.4.9. HR enters the waiver reason before confirming the operation.*

![Exit interview task changed to the WAIVED state](../../../images/frontend-hr-after-waiver.png)

*Figure 5.4.10. After the waiver operation, the overall status shows 5 open tasks, 2 completed tasks, and 1 waived task.*

## 5.4.4. Running the Sweeper and Checking Idempotency

In Amazon EventBridge Scheduler in the Singapore Region (`ap-southeast-1`), the schedule `offboarding-gatekeeper-dev-sweeper-hourly` was enabled and configured to target the Lambda function `offboarding-gatekeeper-dev-sweeper-worker`. The screenshot confirms the schedule configuration and target at the time of capture.

![Enabled EventBridge Scheduler schedule targeting the Sweeper Lambda](../../../images/sweeper-schedule-enabled.png)

*Figure 5.4.11. The Sweeper schedule is in the Enabled state and targets the Lambda worker.*

An AWS CLI command invoked the Lambda function using the `RequestResponse` invocation type and returned HTTP status `200`. During the first execution, the response body contained `status: completed`, indicated that one item was queried, identified one eligible item, and published one notification (`published: 1`).

![First Sweeper execution result](../../../images/sweeper-first-run.png)

*Figure 5.4.12. The first invocation completed and published one reminder notification.*

A CloudWatch Logs screenshot records the `START`, `[INFO] Sweeper run completed`, `END`, and `REPORT` lines of a completed Lambda invocation. This screenshot provides separate evidence of the execution log; it does not establish that EventBridge Scheduler automatically triggered the specific invocation called through the CLI.

![CloudWatch Logs recording a completed Sweeper invocation](../../../images/sweeper-cloudwatch-success.png)

*Figure 5.4.13. The Lambda log records the invocation start, completion information, and execution report.*

When the worker was invoked again with the same data, the response still contained `StatusCode: 200` and `status: completed`, but `published: 0` and `alreadyNotified: 1`. This result indicates that the subsequent execution recognized the item as already notified and did not publish a duplicate reminder email in the captured test case.

![Repeated Sweeper invocation without publishing a duplicate notification](../../../images/sweeper-idempotent-run.png)

*Figure 5.4.14. The repeated invocation did not publish another notification and recorded that the item had already been notified.*

## 5.4.5. Cross-checking Tasks and Audit Records in DynamoDB

A DynamoDB query using the departure partition key and the `TASK#` prefix returned eight items corresponding to the eight tasks in the departure record. This provides a comparison between the stored data and the number of tasks displayed under the HR role.

![Eight TASK# items in DynamoDB for the test departure](../../../images/dynamodb-sweeper-tasks.png)

*Figure 5.4.15. DynamoDB returned eight `TASK#` records belonging to the test departure.*

A query using the `AUDIT#` prefix recorded the actions `DEPARTURE_CREATED`, `TASK_REMINDER_SENT`, and `TASK_COMPLETED`, performed by the relevant roles. In the query performed after the task waiver, the number of audit items increased from four to five, with an additional `TASK_WAIVED` event recorded by the HR role.

![Audit items before recording the task waiver](../../../images/dynamodb-sweeper-audit.png)

*Figure 5.4.16. The initial audit query returned four events, including departure creation, a reminder notification, and two task completion actions.*

![Audit items after recording the task waiver](../../../images/dynamodb-sweeper-audit-five-events.png)

*Figure 5.4.17. The subsequent audit query returned five events, with the `TASK_WAIVED` event added to the history.*

## 5.4.6. Testing Results

The screenshots confirm that users associated with the three Cognito roles successfully signed in; HR could create and retrieve a departure record; tasks were filtered according to user roles; the interface reflected task completion and waiver operations; DynamoDB stored all eight tasks and the corresponding audit history; and the Sweeper completed its first invocation without publishing another notification during the subsequent invocation.

The departure record remained in the `OPEN` state in the screenshots because some tasks had not yet been completed or waived. Therefore, these results do not establish that the entire workflow had reached a closed or completed state.