---
title: "Amazon CloudWatch"
date: 2026-12-20
weight: 6
chapter: false
pre: " <b> 5.3.6. </b> "
---

# 5.3.6. Monitoring AWS Lambda with Amazon CloudWatch

Amazon CloudWatch is used to monitor the logs and metrics of the Lambda Function `offboarding-gatekeeper-dev-api`, as well as to create an alarm when the number of execution errors reaches the configured threshold. The screenshots in this section were captured in the AWS Singapore Region.

## a. Lambda Log Group

In CloudWatch Logs, the log group `/aws/lambda/offboarding-gatekeeper-dev-api` is displayed with the **Standard** log class and a retention period of **2 weeks (14 days)**. The deletion protection column displays **Off** at the time of capture.

![Lambda log group and log retention period](../../../../images/cloudwatch-lambda-log-group.png)

*Figure 5.3.6.1. The `/aws/lambda/offboarding-gatekeeper-dev-api` log group uses the Standard log class with a retention period of 2 weeks.*

## b. Lambda Metrics

CloudWatch Metrics is filtered by the FunctionName `offboarding-gatekeeper-dev-api` and displays five metrics: `ConcurrentExecutions`, `Invocations`, `Errors`, `Duration`, and `Throttles`.

![Lambda Function metrics list](../../../../images/cloudwatch-lambda-metrics.png)

*Figure 5.3.6.2. Five CloudWatch metrics are listed for the `offboarding-gatekeeper-dev-api` Function.*

The charts in the screenshots record the individually selected metrics. The `Errors` chart displays data points at zero throughout the visible time range. This describes only the time range shown in the screenshot and does not establish that the Function never experienced errors at other times.

![Lambda Errors metric chart](../../../../images/cloudwatch-lambda-errors-chart.png)

*Figure 5.3.6.3. The `Errors` chart displays data points at zero within the selected time range.*

The `Invocations` chart displays function invocation data, with the vertical axis scale reaching up to 2 invocations.

![Lambda Invocations metric chart](../../../../images/cloudwatch-lambda-invocations-chart.png)

*Figure 5.3.6.4. The `Invocations` metric chart for the Function within the selected time range.*

The `Duration` chart shows variations in execution time across invocations. The vertical axis uses milliseconds, with an upper limit of approximately 1.2 seconds.

![Lambda Duration metric chart](../../../../images/cloudwatch-lambda-duration-chart.png)

*Figure 5.3.6.5. The `Duration` chart displays variations in execution time.*

The `Throttles` chart displays data points at zero throughout the captured time range.

![Lambda Throttles metric chart](../../../../images/cloudwatch-lambda-throttles-chart.png)

*Figure 5.3.6.6. The `Throttles` chart remains at zero within the selected time range.*

## c. Configuring a CloudWatch Alarm for Lambda Errors

The alarm was named `offboarding-gatekeeper-dev-api-errors`. It monitors the `Errors` metric in the `AWS/Lambda` namespace, using the dimension `FunctionName=offboarding-gatekeeper-dev-api`.

The statistic was set to **Sum**, with a period of **5 minutes**. The condition uses a static threshold of `Errors >= 1`, with **1 out of 1 datapoints** required to transition the alarm into the ALARM state. Missing data is treated as **good (not breaching threshold)**.

![CloudWatch alarm name and description](../../../../images/cloudwatch-alarm-details.png)

*Figure 5.3.6.7. The `offboarding-gatekeeper-dev-api-errors` alarm monitors Lambda execution errors.*

The notification action is configured for the **In alarm** state and sends notifications through the SNS topic `offboarding-gatekeeper-dev-alarm-notifications`. The configuration screenshot does not show any notification actions for the **OK** or **Insufficient data** states.

![Alarm condition and SNS action](../../../../images/cloudwatch-alarm-review.png)

*Figure 5.3.6.8. The alarm condition is `Errors >= 1`, with a 1/1 datapoint configuration and an SNS topic configured to receive notifications when the alarm enters the In alarm state.*

## d. Observed Results

The alarm configuration preview screenshot displayed **No data available**. This is recorded as the data availability shown in the preview screen at the time of capture and is not used to infer the actual number of errors outside the displayed time range.

![Alarm preview screen with no available data](../../../../images/cloudwatch-alarm-preview-no-data.png)

*Figure 5.3.6.9. The preview screen indicates that no data is available for the selected time range.*

The AWS Console confirmed that the alarm was successfully created and its actions were enabled. In the first screenshot taken after creation, the alarm displayed **Insufficient data** at `2026-12-08 14:26:49 UTC`. In the subsequent screenshot, its state was **OK** at `2026-12-08 14:27:33 UTC`.

Therefore, the screenshots confirm that the alarm was created and subsequently reached the OK state. They do not show the alarm entering the **ALARM** state or confirm that a notification email was sent or received.

![Alarm successfully created and in the OK state](../../../../images/cloudwatch-alarm-state.png)

*Figure 5.3.6.10. CloudWatch confirms that the alarm was successfully created; its state at the time of capture was OK, with actions enabled.*