---
title: "Amazon SNS"
date: 2026-12-20
weight: 7
chapter: false
pre: " <b> 5.3.7. </b> "
---

# 5.3.7. Sending Test Notifications with Amazon SNS

The Amazon SNS topic `offboarding-gatekeeper-dev-alarm-notifications` is used as the notification destination for the CloudWatch alarm described in Section 5.3.6. The screenshots were captured in the AWS Singapore Region (`ap-southeast-1`).

## a. Topic and Email Subscription

The AWS Console displays the topic `offboarding-gatekeeper-dev-alarm-notifications` with the **Standard** type. The topic details page shows one subscription using the **EMAIL** protocol with a **Confirmed** status. The endpoint address is hidden in the report screenshots.

![SNS Standard topic in the topic list](../../../../images/sns-topic-list.png)

*Figure 5.3.7.1. The `offboarding-gatekeeper-dev-alarm-notifications` topic is displayed with the Standard type.*

![Confirmed email subscription](../../../../images/sns-subscription-confirmed.png)

*Figure 5.3.7.2. The topic has one EMAIL protocol subscription with a Confirmed status; the endpoint address is hidden.*

## b. Manually Publishing a Test Message

In the **Publish message** screen, the subject was set to `SNS Test - Offboarding Gatekeeper`. The message structure was configured as **Identical payload for all delivery protocols**, meaning that the same message content would be sent to subscribed endpoints regardless of their receiving protocol.

![SNS test message subject](../../../../images/sns-message-subject.png)

*Figure 5.3.7.3. The subject `SNS Test - Offboarding Gatekeeper` in the message publishing form.*

The message content explicitly states that this is a manually published test notification and does not represent a Lambda error or a CloudWatch alarm event:

```text
OFFBOARDING GATEKEEPER - SNS TEST

This is a test notification from Amazon SNS.

Project: Offboarding Gatekeeper
AWS Region: ap-southeast-1
SNS Topic: offboarding-gatekeeper-dev-alarm-notifications

Purpose: Verify that the SNS topic can successfully deliver email notifications to the subscribed email endpoint.

This is a manual test message. It does not indicate an actual Lambda error or CloudWatch alarm event.

Status: TEST
```

![Test payload entered in the AWS Console](../../../../images/sns-test-payload.png)

*Figure 5.3.7.4. The payload describes the purpose of the SNS test and explicitly identifies its status as TEST.*

After publishing, the AWS Console displayed the confirmation message **Message published to topic offboarding-gatekeeper-dev-alarm-notifications successfully**.

![AWS Console confirms successful message publishing](../../../../images/sns-publish-success.png)

*Figure 5.3.7.5. The AWS Console confirms that the message was successfully published to the SNS topic.*

## c. Referencing the Topic in the Lambda Configuration

The `template.yaml` source code screenshot shows that the Lambda resource `SweeperFunction` is configured with the environment variable `SNS_TOPIC_ARN`, whose value is assigned through the reference `!Ref SweeperNotificationTopic`.

This provides evidence of how the template passes a topic reference to the Lambda function. However, the screenshot does not display the resolved topic name or the ARN of the resource. Therefore, this section documents the `SweeperNotificationTopic` configuration separately from the `offboarding-gatekeeper-dev-alarm-notifications` topic inspected in the SNS Console.

![Lambda SweeperFunction referencing the SNS topic through an environment variable](../../../../images/sns-sweeper-topic-reference.png)

*Figure 5.3.7.6. The `SNS_TOPIC_ARN` environment variable of `SweeperFunction` is assigned from the `SweeperNotificationTopic` logical resource in the template.*

## d. Results and Scope of Verification

The screenshots confirm that the Standard topic existed, had one email subscription in the Confirmed state, and that the manually published test message was reported as successful by the AWS Console.

The message payload also explicitly states that it does not represent a Lambda error or a CloudWatch alarm event. The screenshots do not show that the email was delivered to the recipient's inbox. Therefore, the result is recorded as a successful message publication to the topic, without claiming that the email was observed in the recipient's mailbox.