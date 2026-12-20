---
title: "AWS CloudFormation"
date: 2026-12-20
weight: 8
chapter: false
pre: " <b> 5.3.8. </b> "
---

# 5.3.8. Deploying the Sweeper Stack with AWS CloudFormation

AWS CloudFormation was used to manage the `offboarding-gatekeeper-dev-sweeper` stack in the Singapore Region (`ap-southeast-1`). The stack groups the resources required for the Sweeper task, including a Lambda Function, IAM roles, a log group, an SNS topic, and a schedule managed by EventBridge Scheduler. The following screenshots document the change set review, execution, and verification steps in the AWS Console.

## a. Stack and Managed Resources

In the stack list screenshot, `offboarding-gatekeeper-dev-sweeper` is displayed with the status `REVIEW_IN_PROGRESS` and the creation timestamp `2026-12-09 15:36:15 UTC+0700`. This was the status at the time of the screenshot during the review stage; the Events screenshot captured later displays the result `CREATE_COMPLETE`. The `aws-sam-cli-managed-default` stack also appears in the list, but it is a separate default management stack maintained by AWS SAM CLI.

![CloudFormation stack list during the review stage](../../../../images/cloudformation-stack-review.png)

*Figure 5.3.8.1. The Sweeper stack displays `REVIEW_IN_PROGRESS` at the time of capture; the default SAM CLI management stack is listed separately.*

In the resource list screenshot taken after deployment, CloudFormation displays six logical resources, all with the status `CREATE_COMPLETE`:

| Logical ID | Resource type | Displayed Physical ID |
|---|---|---|
| `SweeperFunction` | `AWS::Lambda::Function` | `offboarding-gatekeeper-dev-sweeper-worker` |
| `SweeperFunctionRole` | `AWS::IAM::Role` | IAM role created by CloudFormation; the full name is not required for functional identification |
| `SweeperLogGroup` | `AWS::Logs::LogGroup` | `/aws/lambda/offboarding-gatekeeper-dev-sweeper-worker` |
| `SweeperNotificationTopic` | `AWS::SNS::Topic` | `offboarding-gatekeeper-dev-sweeper-task-notifications` (the ARN is hidden in the report screenshot) |
| `SweeperSchedule` | `AWS::Scheduler::Schedule` | `offboarding-gatekeeper-dev-sweeper-hourly` |
| `SweeperSchedulerInvokeRole` | `AWS::IAM::Role` | IAM role created by CloudFormation; the full name is not required for functional identification |

The SNS topic belonging to this stack is `offboarding-gatekeeper-dev-sweeper-task-notifications`, which is different from `offboarding-gatekeeper-dev-alarm-notifications`, the topic used for the CloudWatch alarm in Section 5.3.7.

![Six Sweeper stack resources in CREATE_COMPLETE state](../../../../images/cloudformation-resources-complete.png)

*Figure 5.3.8.2. The stack resource list shows all six resources in the `CREATE_COMPLETE` state. The SNS topic ARN is hidden.*

## b. Reviewing Changes with a Change Set

The first change set screenshot records `samcli-deploy1796805376` in the `CREATE_COMPLETE` state, created at `2026-12-09 15:36:15 UTC+0700`. The **Resource changes** section shows that all six resources listed above have the **Add** action. This represents the preview of the changes before they are applied to the stack.

![The initial change set was successfully created](../../../../images/cloudformation-initial-changeset.png)

*Figure 5.3.8.3. The `samcli-deploy1796805376` change set is in the `CREATE_COMPLETE` state.*

![List of resources added in the initial change set](../../../../images/cloudformation-initial-resource-diff.png)

*Figure 5.3.8.4. The initial change set proposes adding six Sweeper resources.*

In the change set execution dialog, the configuration displays **Roll back all stack resources** when provisioning fails and **Delete all newly created resources** during rollback. These are the rollback settings displayed at the time of execution, not evidence that a rollback actually occurred.

![Rollback settings when executing the change set](../../../../images/cloudformation-change-set-rollback.png)

*Figure 5.3.8.5. The execution dialog displays the options to roll back all stack resources and delete newly created resources if a rollback occurs.*

Another screenshot displays the notification **Delete initiated** for the stack. This screenshot only confirms that the deletion operation was initiated. It does not include a `DELETE_COMPLETE` status or the final state of the deletion operation. Therefore, it is not possible to conclude from this screenshot alone that the stack was successfully deleted.

![Stack deletion initiated notification; ARN hidden](../../../../images/cloudformation-stack-delete-notice.png)

*Figure 5.3.8.6. The AWS Console indicates that the stack deletion operation was initiated; the ARN is hidden, and the screenshot does not show the final result.*

## c. Executing the Change Set and Verifying Events

Another change set, `samcli-deploy1796807095`, was created at `2026-12-09 16:04:54 UTC+0700`. It also displays six **Add** actions corresponding to the Lambda IAM role, Lambda Function, log group, SNS topic, scheduler invocation role, and schedule. A banner in the AWS Console confirms that this change set was executed.

![List of six resources added in the subsequent change set](../../../../images/cloudformation-final-resource-diff.png)

*Figure 5.3.8.7. The `samcli-deploy1796807095` change set proposes adding six resources to the Sweeper stack.*

In the **Events** tab, the event for the `offboarding-gatekeeper-dev-sweeper` stack displays `CREATE_COMPLETE` at `2026-12-09 16:15:39 UTC+0700`. The screenshot also displays the `CREATE_COMPLETE` event for `SweeperSchedule` at an earlier time. The resource list in Figure 5.3.8.2 also shows all six resources in the completed creation state.

![CloudFormation event showing the stack reached CREATE_COMPLETE](../../../../images/cloudformation-stack-events-final.png)

*Figure 5.3.8.8. The root stack event displays `CREATE_COMPLETE` at `2026-12-09 16:15:39 UTC+0700`.*

## d. Results and Verification Limitations

The screenshots confirm that a change set listed six resources to be added, the AWS Console reported that the `samcli-deploy1796807095` change set had been executed, the stack event reached `CREATE_COMPLETE`, and the resource list displayed all six resources in the `CREATE_COMPLETE` state.

The **Delete initiated** notification screenshot is recorded separately because it does not include a final deletion status. Therefore, this report does not treat the deletion initiation notification as evidence that the stack was successfully deleted, nor does it combine these screenshots into a single final state.