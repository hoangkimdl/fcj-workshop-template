---
title: "Amazon EventBridge"
date: 2026-12-20
weight: 9
chapter: false
pre: " <b> 5.3.9. </b> "
---

# 5.3.9. Amazon EventBridge: Event Bus and Scheduler

Offboarding Gatekeeper-Lite uses Amazon EventBridge Scheduler to invoke the Sweeper Lambda on a schedule during testing. The Scheduler and an Event bus are separate EventBridge features. The evidence image in this section is open to **Event buses**, not **Scheduler > Schedules**.

## a. Default event bus

The AWS Console is set to the Singapore Region, **ap-southeast-1**. The Event buses page displays the **default** event bus with type **Classic** and an ARN ending in **event-bus/default**. Schema discovery is **Not Initiated**. The Event buses table below shows **0**, meaning no custom event buses are listed in the screenshot.

![Event buses page showing the default event bus and no custom event buses](../../../images/eventbridge-default-event-bus.png)

*Figure 5.3.9.1. The AWS Console displays the default event bus in the Singapore Region and zero custom event buses in the list.*

This screenshot confirms the Event bus state at the time of capture. It does not show a Scheduler schedule's name, status, frequency, or target.

## b. Workflow Scheduler

During testing, the **offboarding-gatekeeper-dev-sweeper-hourly** schedule was configured to run every hour using **rate(1 hour)** and invoke the **offboarding-gatekeeper-dev-sweeper-worker** Lambda function. The schedule and target configuration are documented in Sections 5.3.8 and 5.4.

After testing, the schedule was disabled, and the EventBridge Schedules list showed zero schedules in the evidence documented in Section 5.6. Therefore, the hourly configuration describes the testing phase; it does not mean the schedule remains enabled after cleanup.

## c. Conclusion

The evidence in this section confirms that the default Event bus exists and that no custom event buses are listed in the screenshot. The Sweeper schedule information is verified separately against the Scheduler evidence in Sections 5.3.8, 5.4, and 5.6.
