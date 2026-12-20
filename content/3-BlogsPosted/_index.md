---
title: "Published Blog Articles"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

The following section lists and introduces three blog articles published in the [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj):

### [Blog 1 - Amazon Polly Bidirectional Streaming: Accelerating Speech Synthesis for Conversational AI Applications](3.1-Blog1/)

This article introduces `StartSpeechSynthesisStream` in Amazon Polly, which allows applications to send text generated incrementally by a Large Language Model (LLM) while simultaneously receiving audio chunks through the same bidirectional HTTP/2 session. It also presents the architecture and processing workflow, compares this approach with the `SynthesizeSpeech` API, and analyzes benchmark results under AWS's experimental configuration, along with important implementation limitations to consider.
Evidence: ![Evidence blog 1](../images/Minhchungblog1.pngMinhchungblog1.png
fb: https://www.facebook.com/hoang.kim.304010/

### [Blog 2 - AWS Cost Control and Optimization Strategies with Budget Controls for AWS](3.2-Blog2/)

This article examines how Budget Controls for AWS combines AWS Budgets, AWS Config, and automation services to send notifications or take actions on resources based on the `BudgetControlAction` tag. With default thresholds of 80% and 90%, the solution can send alerts and then trigger the `Inform`, `Stop`, or `Terminate` workflows. The article also demonstrates the deployment process, testing on Amazon EC2, and discusses the supported resource scope, budget update delays, and operational costs.
Evidence:![Evidence blog 2](../images/Minhchungblog2.pngMinhchungblog2.png
fb: https://www.facebook.com/hoang.kim.304010/

### [Blog 3 - Multi-Region Order Processing on AWS: Designing a DNS-Based Failover Mechanism for Event-Driven Applications](3.3-Blog3/)

This article describes an Active-Passive multi-region order processing architecture in which Route 53 monitors endpoint health and directs new DNS queries to the Secondary Region when the Primary Region experiences a failure. Each Region operates its own API Gateway, EventBridge, SQS, and Lambda workflow, while DynamoDB Global Tables replicate data across Regions. The article also analyzes failover and failback procedures, message processing, duplicate order handling, and limitations related to DNS behavior, data consistency, RTO/RPO, and operational costs.
Evidence: ![Evidence blog 3](../images/Minhchungblog3.pngMinhchungblog3.png
fb: https://www.facebook.com/hoang.kim.304010/