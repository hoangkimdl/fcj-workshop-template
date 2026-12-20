---
title: "Resource Cleanup"
date: 2026-12-20
weight: 60
chapter: false
pre: " <b> 5.6. </b> "
---

# 5.6. Resource Cleanup

After completing the testing of Offboarding Gatekeeper-Lite, resources dedicated to the Sweeper function and notification activities were cleaned up to prevent scheduled executions from continuing to invoke Lambda or retain components that were no longer needed. This section documents the states shown in the AWS Console. The evidence screenshots have been cropped to remove the AWS navigation bar at the top and obscure ARNs containing the AWS account number.

## 5.6.1. Disabling the Sweeper Schedule

In Amazon EventBridge Scheduler, the `offboarding-gatekeeper-dev-sweeper-hourly` schedule was changed to the **Disabled** state. This step stopped scheduled executions before the Sweeper stack was removed.

![The Sweeper EventBridge schedule has been disabled](../../../images/cleanup-eventbridge-schedule-disabled.png)

*Figure 5.6.1. EventBridge confirms that the `offboarding-gatekeeper-dev-sweeper-hourly` schedule has been disabled; the target is displayed as the `offboarding-gatekeeper-dev-sweeper-worker` Lambda function.*

## 5.6.2. Initiating the Deletion of the Sweeper CloudFormation Stack

Before deletion, the `offboarding-gatekeeper-dev-sweeper` stack contained six resources. All resources displayed in the screenshot were in the `CREATE_COMPLETE` state, including the `SweeperFunction` Lambda function, an IAM role, a CloudWatch log group, and an SNS topic.

![List of resources in the Sweeper stack before cleanup](../../../images/cleanup-sweeper-stack-resources-before.png)

*Figure 5.6.2. CloudFormation displays six resources belonging to the Sweeper stack before the deletion process begins.*

After inspecting the stack, the deletion operation was confirmed in CloudFormation. The Console displayed **Delete initiated**. At the time of the screenshot, the stack list under the Active filter contained only `aws-sam-cli-managed-default`, while the Sweeper stack was no longer displayed in that list.

![CloudFormation has initiated the Sweeper stack deletion request](../../../images/cleanup-sweeper-stack-delete-initiated.png)

*Figure 5.6.3. CloudFormation confirms that the deletion of the `offboarding-gatekeeper-dev-sweeper` stack has been initiated; this screenshot does not show a `DELETE_COMPLETE` event.*

## 5.6.3. Deleting the Alarm and SNS Topic

The `offboarding-gatekeeper-dev-api-errors` alarm was deleted after the alarm testing activities were completed. The Console confirmed the successful deletion, and the CloudWatch Alarms list showed **0 alarms**.

![CloudWatch confirms that the alarm was deleted and the list contains zero alarms](../../../images/cleanup-cloudwatch-alarm-deleted.png)

*Figure 5.6.4. The `offboarding-gatekeeper-dev-api-errors` alarm has been deleted; CloudWatch displays `Alarms (0)`.*

The SNS topic `offboarding-gatekeeper-dev-alarm-notifications` was also deleted. The Console confirmed that the operation was successful, and the Topics list showed **0 topics**.

![Amazon SNS confirms that the topic was deleted and the list contains zero topics](../../../images/cleanup-sns-topic-deleted.png)

*Figure 5.6.5. The `offboarding-gatekeeper-dev-alarm-notifications` topic has been deleted; Amazon SNS displays `Topics (0)`.*

## 5.6.4. Verifying Resources After Cleanup

The EventBridge Schedules list no longer contains any schedules. The `default` schedule group remains in the `Active` state, but this represents the status of the group itself; the verification screenshot shows that no schedules remain associated with it.

![The default schedule group still exists and is Active](../../../images/cleanup-eventbridge-default-group.png)

*Figure 5.6.6. The `default` schedule group remains available in the Active state.*

![The EventBridge Scheduler list contains no schedules](../../../images/cleanup-eventbridge-schedules-empty.png)

*Figure 5.6.7. Amazon EventBridge displays `Schedules (0)` after the Sweeper schedule was disabled and cleaned up.*

The verification screenshots also show that some API resources remained after the Sweeper cleanup. The `offboarding-gatekeeper-dev-api` Lambda function was still listed under Event Functions, and the `/aws/lambda/offboarding-gatekeeper-dev-api` log group remained available. The log group was configured with a retention period of **2 weeks**.

![The API Lambda remains in the Event Functions list](../../../images/cleanup-api-lambda-remains.png)

*Figure 5.6.8. The `offboarding-gatekeeper-dev-api` Lambda function remains available and uses the Python 3.12 runtime.*

![The API CloudWatch log group remains with a two-week retention period](../../../images/cleanup-api-log-group-remains.png)

*Figure 5.6.9. The `/aws/lambda/offboarding-gatekeeper-dev-api` log group remains available with a retention period of `2 weeks`.*

## 5.6.5. Conclusion

The screenshots confirm that the Sweeper schedule was disabled, CloudFormation initiated the deletion of the Sweeper stack, the CloudWatch alarm and SNS topic were deleted, and the EventBridge Schedules list was reduced to zero.

However, the screenshots do not confirm that the Sweeper stack reached the `DELETE_COMPLETE` state. The API Lambda function and its log group also remain available. Therefore, the documented result represents **the cleanup of Sweeper and notification resources within the scope of the available evidence**.