---
title: "Blog 3"
date: 2026-12-18
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# MULTI-REGION ORDER PROCESSING ON AWS: DESIGNING DNS-BASED FAILOVER FOR EVENT-DRIVEN APPLICATIONS

An e-commerce platform may receive thousands of order requests throughout the day. Every time a customer selects the **Place Order** button, the application must receive the request, validate the submitted information, publish an event, process the order, and store the relevant results.

If the application operates entirely within one AWS Region, a major incident affecting that Region may interrupt the entire order-processing workflow. Customers may no longer be able to submit new orders, while previously accepted requests may remain unprocessed.

Preparing a secondary AWS Region is one approach to reducing this dependency. However, deploying additional resources in another Region is not sufficient by itself. The application must also detect an unhealthy endpoint, redirect new requests, maintain an independent processing pipeline, and provide access to the data required for recovery.

To address this challenge, this article explores a **Multi-Region Event-Driven Failover** architecture that combines Amazon Route 53, Amazon API Gateway, Amazon EventBridge, Amazon Simple Queue Service (SQS), AWS Lambda, and Amazon DynamoDB Global Tables.

The proposed architecture follows an **Active-Passive** application deployment model. The Primary Region handles normal application traffic, while the Secondary Region maintains an independent environment that can receive new requests when the Primary endpoint becomes unhealthy.

The article uses an illustrative e-commerce scenario to examine how these services work together, how requests are handled during a regional disruption, and what organizations should consider when designing a Disaster Recovery strategy.

## 1. THE CHALLENGE OF SINGLE-REGION APPLICATION DEPLOYMENT

### 1.1. Understanding the Risk of Regional Failure

An AWS Region is a separate geographical area that contains multiple Availability Zones (AZs). Applications can distribute their resources across AZs to improve fault tolerance within the same Region.

However, Multi-AZ and Multi-Region architectures address different levels of availability.

Multi-AZ focuses on maintaining service availability when individual Availability Zones experience infrastructure failures. Multi-Region extends the recovery environment to another geographical area, helping applications continue operating when their primary Region becomes unavailable.

Consider an online store that receives customer orders through an API. Under normal conditions, the application accepts requests, publishes order events, processes them through a background workflow, and records the resulting order information.

If the application depends entirely on one Region, an incident affecting its API endpoint or critical regional components may interrupt these operations.

The business must then consider several questions:

- Which order requests were successfully accepted before the incident?
- Which messages are still waiting in the regional processing queue?
- Which orders have already been recorded in the database?
- Has the latest data reached the Secondary Region?
- How can customers retry unsuccessful requests without creating duplicate orders?

These questions demonstrate that Disaster Recovery involves more than restoring access to an application endpoint. The recovery strategy must also account for event processing, data availability, transaction consistency, and incomplete business operations.

### 1.2. Requirements for a Reliable Recovery Strategy

A Multi-Region architecture should be designed around the business operations that must continue during an incident.

For the proposed order-processing system, four requirements are particularly important.

**Failure detection:** The application needs to monitor the availability of its regional API endpoints. This allows the routing system to identify when the Primary endpoint is no longer suitable for receiving requests.

**Traffic redirection:** New DNS queries should be directed to the Secondary endpoint when the Primary endpoint becomes unhealthy.

**Independent event processing:** The Secondary Region must have its own API Gateway, EventBridge bus, SQS queue, and Lambda function. This prevents the backup environment from depending entirely on processing resources in the Primary Region.

**Data availability:** The application needs access to the order information required for continued operation. Amazon DynamoDB Global Tables provide cross-Region replication so that each configured Region maintains a local data replica.

Together, these requirements form the foundation of the proposed architecture.

## 2. OVERVIEW OF THE MULTI-REGION ARCHITECTURE

### 2.1. Architecture Design

The solution uses two AWS Regions in an Active-Passive application configuration.

During normal operation, the Primary Region receives customer traffic and handles the main order-processing workload. The Secondary Region maintains an independent application stack and a DynamoDB replica so that it can accept requests when failover occurs.

Each Region contains its own event-processing pipeline:

**Amazon API Gateway → Amazon EventBridge → Amazon SQS → AWS Lambda → Amazon DynamoDB**

Amazon Route 53 manages the application's shared domain name through a Failover Routing Policy. Health Checks monitor the API Gateway endpoints in both Regions.

Amazon DynamoDB Global Tables replicate application data between the configured Regions.

**Architecture Diagram:**

![Multi-Region event processing architecture using Amazon EventBridge and Amazon Route 53](../../../images/blog1-multi-region-failover.jpg)

*Figure 1. Multi-Region event-processing architecture using an Active-Passive deployment model. Source: AWS Compute Blog, "Multi-Region event-driven failover architecture with Amazon EventBridge and Route 53", June 1, 2026.*

The architecture can be divided into three functional groups.

**1. DNS routing and health monitoring**

Amazon Route 53 manages two DNS records for the same application domain: Primary and Secondary.

Each record is associated with a Health Check that monitors its corresponding regional API Gateway endpoint. Under normal conditions, Route 53 returns the Primary endpoint. When the Primary endpoint becomes unhealthy and the Secondary endpoint is healthy, Route 53 can return the Secondary record for new DNS queries.

**2. Event ingestion and processing**

Each Region has an independent processing pipeline.

API Gateway receives HTTP requests and publishes events to the regional EventBridge bus. EventBridge evaluates configured rules and forwards matching events to the regional SQS queue. AWS Lambda polls the queue and processes messages in batches.

**3. Data storage and replication**

Lambda writes processed application data to the DynamoDB replica in the Region handling the request.

DynamoDB Global Tables automatically replicate changes to the other configured Region.

An important architectural distinction is that the two processing pipelines are independent regional resources. The EventBridge buses, SQS queues, and Lambda functions in the Secondary Region are not shared with their Primary Region counterparts.

The Lambda Event Source Mapping and its associated SQS queue must also be located in the same AWS Region. Therefore, each Region requires its own queue and Lambda integration. [1][6]

### 2.2. The Role of Each AWS Service

The following table summarizes how the main services contribute to the overall solution.

| AWS Service | Responsibility |
|---|---|
| Amazon Route 53 | Manages DNS Failover and directs new queries to a healthy regional endpoint. |
| Amazon API Gateway | Receives HTTP requests from customers. |
| Amazon EventBridge | Routes application events according to configured event rules. |
| Amazon SQS | Stores messages until they are processed. |
| AWS Lambda | Executes the business logic for incoming events. |
| Amazon DynamoDB | Stores order information and processing results. |
| DynamoDB Global Tables | Replicates database changes across configured Regions. |
| AWS CloudFormation / AWS SAM | Defines and deploys the regional infrastructure. |
| Amazon CloudWatch | Supports monitoring of application resources and replication behavior. |
| AWS Certificate Manager (ACM) | Provides SSL/TLS certificates for regional API custom domains. |

If the same custom domain is used for API Gateway in both Regions, the corresponding custom domain must be configured separately in each Region. An appropriate ACM certificate is also required in each Region.

The architecture therefore provides regional independence at the application-processing layer while maintaining a shared data-replication strategy.

### 2.3. Understanding DNS Routing and Event Processing

Although Route 53 and EventBridge are both involved in the architecture, they perform separate functions.

**DNS routing flow:**

1. A customer accesses the application's shared domain.
2. Route 53 evaluates the health status associated with the Primary and Secondary records.
3. Route 53 returns the appropriate regional endpoint based on the Failover Routing Policy.
4. The customer's application establishes a connection to the endpoint returned through DNS resolution.

**Event-processing flow:**

1. API Gateway receives the customer's request.
2. API Gateway publishes an event to the EventBridge bus in the same Region.
3. EventBridge evaluates the configured event rules.
4. Matching events are delivered to the regional SQS queue.
5. Lambda retrieves and processes the messages.
6. Processed information is written to the local DynamoDB replica.

Route 53 does not directly transfer individual HTTP requests or migrate existing network connections between Regions. Its role is to control DNS responses.

Consequently, DNS Failover does not automatically move an existing connection from the Primary Region to the Secondary Region. DNS caching, connection timeouts, and client retry behavior must be considered as part of the application design.

## 3. HOW THE ORDER-PROCESSING WORKFLOW OPERATES

### 3.1. Receiving a New Order Request

When a customer selects **Place Order**, the application sends an HTTP request to the shared API domain.

Under normal conditions, Route 53 resolves the domain to the API Gateway endpoint in the Primary Region.

The request may contain information such as:

- Order ID.
- Customer ID.
- Product information.
- Quantity.
- Business-level Idempotency Key.

API Gateway receives the request and uses an AWS service integration to publish an event to the regional EventBridge bus through the `PutEvents` operation.

In this example, `OrderCreated` is an application-defined event type representing a new order request.

An important distinction must be made between **event acceptance** and **order processing completion**.

When EventBridge successfully accepts an event, this does not mean that Lambda has finished processing the order or that the business operation has been completed.

The application should distinguish between different processing states.

| Status | Meaning |
|---|---|
| Request Received | The application has received the customer's request. |
| Event Accepted | EventBridge has successfully accepted the event. |
| Processing | The event is waiting in SQS or being processed by Lambda. |
| Order Completed | The required business operations have finished successfully. |
| Processing Failed | The request requires retry or further investigation. |

The customer interface should display a message such as "Your order request has been received" after successful event acceptance.

The message "Order placed successfully" should only appear when the required business conditions have actually been verified.

### 3.2. Validating EventBridge Responses

A successful HTTP response from EventBridge does not always guarantee that every submitted event has been accepted.

When multiple entries are included in a `PutEvents` request, EventBridge may accept some entries while returning errors for others.

The application should inspect the following response information:

- `FailedEntryCount`: The number of entries that were not successfully submitted.
- `Entries`: The individual results corresponding to the submitted entries.
- `ErrorCode` and `ErrorMessage`: Information describing unsuccessful entries.

Failed entries should be handled individually instead of assuming the entire request succeeded. [4]

There is also an important configuration risk: if an event is published to an Event Bus that does not exist, EventBridge may still return HTTP 200 while silently dropping the event without including the failure in `FailedEntryCount`.

Therefore, the Event Bus name and existence must be managed correctly as part of the application's infrastructure configuration. [4]

This is particularly important for order-processing systems because an event that is accepted incorrectly by the application layer but never reaches the processing workflow can create an incomplete order state.

### 3.3. Routing Events to Amazon SQS

After an event is accepted, EventBridge evaluates it against the rules configured on the regional Event Bus.

Each rule defines an event pattern that determines which events should be forwarded to its targets.

For example, an event containing the following attributes may match a rule for new order requests:

| Attribute | Example |
|---|---|
| Event source | `com.example.orders` |
| Event detail type | `OrderCreated` |
| Event bus | Regional order event bus |
| Target | Regional SQS queue |

When the event matches the rule, EventBridge forwards it to the corresponding SQS queue.

Amazon SQS acts as a buffer between request ingestion and business processing.

If many customers submit orders within a short period, messages can remain in the queue until Lambda has sufficient processing capacity.

This separates the rate at which requests are accepted from the rate at which the business logic is executed.

However, a queue does not guarantee immediate processing. Message delivery, processing capacity, retry behavior, and failure handling still need to be considered.

For applications that require reliable event delivery, EventBridge retry policies and Dead-Letter Queues can also be used to manage events that cannot be delivered successfully.

### 3.4. Processing Messages with AWS Lambda

AWS Lambda is connected to the regional SQS queue through an Event Source Mapping.

Lambda polls the queue, receives messages in batches, and invokes the processing function.

When an entire batch is processed successfully, Lambda deletes the corresponding messages from the queue.

If the function fails, messages may become visible again after the Visibility Timeout expires and can be processed again.

By default, when an invocation fails while processing a batch, all messages in that batch can become visible again, including messages that were already processed successfully.

For this reason, Lambda supports **Partial Batch Responses**, allowing the function to identify unsuccessful messages so that successfully processed messages do not need to be retried unnecessarily.

Dead-Letter Queues can also be configured to isolate messages that repeatedly fail processing. [6][7]

In the e-commerce scenario, Lambda may perform several business operations:

1. Validate the submitted order information.
2. Check the required customer and product data.
3. Determine whether the request has already been processed.
4. Record the order information.
5. Update the order-processing status in DynamoDB.

The specific operations depend on the application's business design. The architecture focuses on how requests are accepted, buffered, processed, and stored.

### 3.5. Preventing Duplicate Orders with Idempotency

An important characteristic of Lambda integration with SQS is **at-least-once processing**.

This means that the same message may be delivered and processed more than once. Therefore, the application must be designed to prevent repeated processing from creating unintended business results. [6]

For an order-processing system, a stable business-level **Idempotency Key** should be used.

The key is generated when a customer submits an order and remains unchanged across retries of that same business request.

Two identifiers must be distinguished.

**EventBridge Event ID**

EventBridge assigns a unique event ID when an event is successfully accepted through `PutEvents`.

If the same SQS message is delivered again, the original EventBridge event ID remains inside the message. It can therefore help identify repeated processing of that particular event.

**Business-level Idempotency Key**

This key is generated by the application and identifies the customer's original order request.

If the customer submits the same business request again and the application calls `PutEvents` a second time, EventBridge may assign a new event ID.

Therefore, relying only on the EventBridge event ID is insufficient to recognize all duplicate business requests.

The application should store and check the Idempotency Key consistently throughout the processing workflow.

For example, DynamoDB conditional writes can help prevent an order with an existing identifier from being created again within the same Region.

However, with DynamoDB Global Tables using MREC, a conditional write in one replica does not create a globally atomic lock across all Regions.

If both Regions accept and process the same business request before replication completes, concurrent writes may occur.

For critical transactions, the application should control which Region is authorized to create new orders during failover. A regional ownership mechanism, stable business identifiers, and a reconciliation process may be required.

Idempotency is an application-level responsibility and is not automatically guaranteed by Route 53, SQS, or DynamoDB Global Tables.

### 3.6. Replicating Data Across Regions with DynamoDB Global Tables

After Lambda processes an order, the application writes the relevant data to DynamoDB in the Region handling the request.

DynamoDB Global Tables automatically replicate changes to the configured replica Regions.

In the AWS reference architecture, the Global Table is created without specifying an alternative consistency mode. Therefore, it uses **Multi-Region Eventual Consistency (MREC)** by default. [1][8]

MREC uses asynchronous replication.

AWS documentation states that newly written items are usually propagated to other replicas within approximately one second. However, actual replication latency depends on the selected Regions and workload. AWS does not provide a fixed latency guarantee for this replication process. [8]

The `ReplicationLatency` Amazon CloudWatch metric helps monitor the time required for changes to appear in other replicas.

Another important distinction is the difference between the application's Active-Passive deployment and DynamoDB's multi-active database model.

At the application layer, the Primary Region handles normal traffic while the Secondary Region is prepared for recovery.

However, DynamoDB Global Tables allows every configured replica to accept read and write operations.

If two Regions modify the same item before the changes have been replicated, a write conflict may occur. Under MREC, DynamoDB resolves these conflicts using a last-writer-wins mechanism based on internal write timestamps. [8]

Additionally, DynamoDB transactions in MREC are atomic only within the Region where they are executed. Transactional changes are replicated individually, so another Region may temporarily observe only part of a transaction.

This is particularly important for order-processing applications that update several related records.

The database therefore provides cross-Region data replication, but the application still needs to design appropriate transaction and consistency controls.

## 4. HOW THE SYSTEM HANDLES A FAILOVER

### 4.1. Detecting an Unhealthy API Endpoint

Amazon Route 53 uses Health Checks to monitor the API Gateway endpoints in both Regions.

The AWS reference architecture uses the following configuration:

| Configuration | Value |
|---|---|
| Protocol | HTTPS |
| Endpoint | Regional API Gateway `execute-api` domain |
| Resource path | `/Prod/health` |
| Port | 443 |
| Request interval | 30 seconds |
| Failure threshold | 3 |

Each regional Health Check is associated with its corresponding Failover DNS record. [1]

Under normal conditions, Route 53 considers the Primary endpoint healthy and returns the Primary record.

When the Primary endpoint becomes unhealthy and the Secondary endpoint remains healthy, Route 53 can return the Secondary record for new DNS queries.

For HTTP/HTTPS Health Checks, Route 53 requires a successful connection and an HTTP response within the permitted response time.

An important security detail is that Route 53 HTTPS Health Checks do not validate whether the SSL/TLS certificate is valid or expired. Therefore, these checks should not be considered a certificate-validation mechanism. [2]

A Health Check also evaluates only the endpoint and conditions configured for monitoring.

For example, if `/Prod/health` returns HTTP 200 whenever API Gateway responds, Route 53 may still consider the endpoint healthy even when a downstream dependency such as EventBridge, SQS, Lambda, or DynamoDB is experiencing problems.

The health-check endpoint should therefore be designed according to the application's operational requirements.

It is also important to distinguish an unhealthy API endpoint from a complete AWS Region outage. The architecture makes its routing decision based on the configured Health Check rather than directly detecting the failure of every service in an entire Region.

### 4.2. Understanding Failover Detection Time and DNS TTL

In the AWS reference configuration, the Health Check uses a 30-second interval and a failure threshold of three consecutive failed observations.

A simplified calculation gives:

**30 seconds × 3 failed observations = approximately 90 seconds.**

However, this calculation represents only an approximate failure-detection period. It is not a guaranteed recovery time for the entire application.

Route 53 uses health checkers in multiple locations and aggregates their results to determine endpoint health. DNS TTL, resolver caching, and Secondary Region readiness also influence the overall transition time. [2]

In its reference walkthrough, AWS recommends waiting approximately 2–3 minutes after simulating an unhealthy Primary endpoint before checking whether traffic has moved to the Secondary Region. This is an observation from the example configuration, not a guaranteed failover time for every application. [1]

DNS TTL is another important consideration.

For Failover records associated with Health Checks, AWS recommends using a TTL of 60 seconds or less so that DNS resolvers can respond more quickly to changes in endpoint health. [3]

However, DNS caching behavior may vary among recursive resolvers, browsers, operating systems, and applications.

As a result, not every customer will necessarily reach the Secondary Region at the same moment.

### 4.3. Redirecting New Requests to the Secondary Region

When Route 53 determines that the Primary record is unhealthy and the Secondary record is healthy, new DNS queries can receive the Secondary endpoint.

The customer application then establishes a connection to API Gateway in the Secondary Region.

The new order request follows the Secondary Region's independent processing pipeline:

1. API Gateway receives the HTTP request.
2. API Gateway publishes the event to the regional EventBridge bus through `PutEvents`.
3. EventBridge evaluates the configured rules.
4. Matching events are forwarded to the regional SQS queue.
5. Lambda polls and processes the messages.
6. Lambda writes the resulting data to the local DynamoDB replica.
7. DynamoDB Global Tables replicate changes to the other configured Regions.

The Secondary Region can therefore receive and process new requests without depending on the Primary Region's local API Gateway, EventBridge bus, SQS queue, or Lambda function.

This is the main purpose of the regional independence provided by the architecture.

However, some customers may continue using previously cached DNS responses and may still attempt to connect to the Primary endpoint during the transition.

The client application should therefore support timeouts, DNS re-resolution, and controlled retries.

The same business-level Idempotency Key must remain unchanged across retry attempts to prevent duplicate order creation.

### 4.4. What Happens to Messages Already Waiting in the Primary Queue?

One of the most important limitations of this architecture is that each Region has its own SQS queue.

The Primary Region's queue is not automatically replicated to the Secondary Region's queue.

If an order event has already been accepted and placed in the Primary SQS queue but has not yet been processed, the message does not automatically appear in the Secondary queue after DNS Failover.

The original message remains associated with the Primary Region's queue. Its availability and ability to resume processing depend on the operational status of the original Region and its services.

For an online store, this creates a business-level reconciliation requirement.

The application needs to distinguish among:

- Orders that have already been processed successfully.
- Orders that are still waiting in the Primary queue.
- Requests that have been accepted but have no confirmed processing result.
- Requests that customers have submitted again through the Secondary Region.

A possible approach is to maintain an order status record using a stable business identifier.

After failover, the application can compare available order records, identify incomplete requests, and determine which operations need to be processed again.

An additional cross-Region message-recovery mechanism could also be considered for applications with stricter recovery requirements.

However, this is an extension to the basic architecture. DNS Failover itself does not migrate the contents of an SQS queue between Regions.

### 4.5. Why Some Customers May Still Experience Errors

Even after Route 53 marks the Primary endpoint as unhealthy, some customers may continue using cached DNS results.

Browsers, operating systems, applications, and recursive DNS resolvers may retain information about the old endpoint.

Existing network connections are also not automatically transferred to the Secondary Region.

Consequently, some requests may continue reaching the Primary endpoint and fail during the transition.

Applications should implement suitable timeout handling, DNS re-resolution, and controlled retry behavior.

For e-commerce transactions, maintaining the same Idempotency Key across retries is particularly important because a failed response does not necessarily mean that the original request was never accepted or processed.

## 5. FAILBACK: RETURNING TRAFFIC TO THE PRIMARY REGION

After the Primary API Gateway endpoint becomes operational again, Route 53 continues monitoring its Health Check.

When the Primary endpoint satisfies the required health conditions, Route 53 can consider the Primary record healthy and prioritize it again under the Failover Routing Policy.

In the AWS reference walkthrough, the authors restore the Primary API Gateway stage and base-path mapping. After approximately 2–3 minutes, the Health Check passes and traffic is routed back to the Primary Region. [1]

This timing is specific to the reference configuration and should not be interpreted as a guaranteed failback time for other environments.

DNS caching may cause some customers to continue accessing the Secondary Region for a period after the Primary record becomes healthy again.

Meanwhile, changes written to DynamoDB in the Secondary Region are replicated to the other configured replicas according to the selected consistency mode.

With MREC, replication is asynchronous. The application should therefore monitor replication status and verify the required data before considering the recovery process complete.

The `ReplicationLatency` metric in CloudWatch can help identify whether changes are being propagated to other replicas within the expected operational range. [8]

The business should also review the messages remaining in both regional SQS queues.

For example, the Primary queue may still contain orders accepted before the incident, while the Secondary queue may contain requests submitted during the failover period.

Restoring the Primary endpoint does not automatically reconcile these messages or guarantee that every order has reached a consistent business state.

A reliable failback strategy should consider:

- Whether the Primary API endpoint and critical dependencies are healthy.
- Whether the Primary Health Check has returned to a healthy state.
- Whether the required data has been replicated to the Primary database replica.
- Whether messages remain in either regional SQS queue.
- Whether incomplete orders require reconciliation.
- Whether duplicate business operations have been detected.
- Which Region should handle new write operations after recovery.

These considerations help prevent the application from returning to normal traffic routing while important business operations remain incomplete.

## 6. BENEFITS AND LIMITATIONS OF THE ARCHITECTURE

### 6.1. Key Benefits

**Reduced dependency on a single Region**

The architecture provides an alternative application endpoint when the Primary API Gateway endpoint becomes unhealthy. This helps the application continue receiving new requests through the Secondary Region.

**Independent regional event-processing pipelines**

Each Region maintains its own API Gateway, EventBridge bus, SQS queue, and Lambda function. The Secondary Region can therefore process newly redirected events without depending on the Primary Region's local processing resources.

**Separation of request ingestion and processing**

EventBridge and SQS separate event acceptance from downstream business processing. SQS provides a buffer that allows Lambda to process messages according to available capacity.

**Cross-Region data availability**

DynamoDB Global Tables replicate application data across configured Regions. This allows regional applications to access a local database replica rather than depending on remote database access.

**Automated DNS Failover**

Route 53 Health Checks and Failover Routing can change DNS responses automatically based on endpoint health, reducing the need for manual DNS modification during an incident.

### 6.2. Technical and Operational Limitations

Despite its benefits, the architecture introduces several limitations that must be considered.

**DNS Failover is not instantaneous**

Health Checks require time to detect a failure. DNS TTL and caching may also cause some users to continue accessing the previous endpoint. Existing connections are not automatically transferred.

**Health Checks do not guarantee complete application health**

Monitoring an API endpoint does not necessarily validate all downstream dependencies. The health-check endpoint must reflect the application's actual operational requirements.

**SQS messages are not replicated between Regions**

Messages waiting in the Primary queue are not automatically transferred to the Secondary queue. Applications may need additional reconciliation or message-recovery mechanisms.

**Lambda processing is not exactly-once**

Messages may be processed more than once. The application must implement idempotent processing and configure appropriate failure-handling mechanisms.

**MREC replication is asynchronous**

The Secondary replica may temporarily contain older data than the Primary replica. Concurrent updates to the same item may also introduce write conflicts.

**Cross-Region idempotency requires additional design**

A business-level Idempotency Key is essential, but regional conditional writes alone do not provide a globally atomic duplicate-prevention mechanism under MREC.

**Operational complexity increases**

Two regional application stacks require additional infrastructure management, monitoring, permissions, maintenance, and recovery planning.

The business must also account for the additional cost of running and maintaining resources in multiple Regions.

### 6.3. Understanding RTO and RPO

Two important objectives should be defined before adopting a Disaster Recovery architecture.

**Recovery Time Objective (RTO)** represents the maximum acceptable period between service interruption and restoration.

**Recovery Point Objective (RPO)** represents the maximum acceptable time since the last recoverable data point, defining the amount of data loss a business is prepared to tolerate.

These objectives depend on the importance of the application and the business impact of downtime or data loss. [10]

The approximately 90-second Health Check calculation in the AWS example must not be treated as the RTO of the entire application.

Actual RTO depends on several factors:

- Failure detection.
- DNS resolution and caching.
- Secondary Region readiness.
- Application retry behavior.
- Availability of dependent services.
- Recovery of incomplete business operations.

For DynamoDB Global Tables using MREC, replication is asynchronous. AWS guidance describes MREC RPO as depending on replication delay, which is usually a few seconds depending on the selected Regions. However, there is no fixed replication-latency guarantee. [8][9]

AWS also provides **Multi-Region Strong Consistency (MRSC)** for DynamoDB Global Tables.

MRSC offers stronger consistency across participating Regions and supports an RPO of zero for the DynamoDB Global Table model.

However, MRSC has important architectural requirements:

- It must be deployed across exactly three Regions.
- The configuration can contain three replicas or two replicas and one witness.
- A witness does not support application read or write operations.
- Strongly consistent writes require cross-Region communication, increasing write latency.
- MRSC does not support DynamoDB transaction APIs.
- Its available Region combinations are restricted to specific AWS Region sets. [8][9]

Therefore, MRSC is not a simple replacement for the two-Region MREC architecture discussed in this article.

It also does not automatically guarantee zero data loss across the entire order-processing workflow. Messages waiting in SQS, requests that have not reached EventBridge, and incomplete application operations still require separate recovery mechanisms.

For an e-commerce application, the appropriate consistency mode should be selected based on transaction requirements, acceptable latency, regional availability, and recovery objectives.

### 6.4. Automatic or Manual Failover?

The architecture uses Route 53 Health Checks to identify an unhealthy Primary endpoint and automatically changes DNS responses when the failover conditions are satisfied.

This approach can reduce the need for manual intervention and help the application redirect new requests more quickly.

However, automatic failover should not be adopted without carefully designing the health-check mechanism.

If a Health Check only evaluates a limited API endpoint, it may not reflect the actual operational condition of the entire application.

An incorrect health assessment can therefore trigger an unnecessary Region switch.

For some business-critical applications, manual approval may be more appropriate. The operations team can verify the incident and authorize the failover, while the recovery procedures themselves remain automated.

The decision between automatic and manual failover should be based on the required RTO, RPO, application criticality, Health Check reliability, and operational procedures.

### 6.5. Cost Considerations

A Multi-Region architecture improves recovery options but also introduces additional operating costs.

The main cost areas include:

| Cost Area | Potential Cost Sources |
|---|---|
| DNS and monitoring | Route 53 Health Checks and DNS queries. |
| API processing | API Gateway requests. |
| Event delivery | EventBridge event ingestion and delivery. |
| Message queuing | SQS requests and message retention. |
| Compute | Lambda invocations and execution duration. |
| Database | DynamoDB replica storage and replicated write units. |
| Monitoring | CloudWatch metrics, alarms, and log storage. |
| Network | Other application-related cross-Region transfers and service traffic. |

DynamoDB Global Tables charge for replicated write capacity in each Region containing a replica, together with the applicable storage and request costs.

However, AWS does not charge separate cross-Region data-transfer fees for data replication performed by DynamoDB Global Tables. [11]

The total cost depends on the chosen Regions, workload volume, capacity mode, request frequency, and the resources maintained in the Secondary Region.

Organizations should compare these costs with the potential business impact of service interruption before selecting a Multi-Region deployment.

### 6.6. When Is This Architecture Appropriate?

The proposed architecture is suitable for applications that:

- Need an alternative endpoint when the Primary Region becomes unavailable.
- Use event-driven processing that can be separated into request ingestion, queuing, and background execution.
- Require access to replicated data across Regions.
- Can implement application-level idempotency and business-process reconciliation.
- Have sufficient resources to operate, monitor, and maintain multiple regional environments.

For smaller applications that only require fault tolerance within a single Region, Multi-AZ architecture may be a more appropriate choice.

Multi-Region deployment introduces additional cost and operational complexity. It should be selected according to business continuity requirements rather than simply the availability of additional AWS services.

## 7. CONCLUSION

Multi-Region Event-Driven Failover provides an approach to reducing an application's dependency on a single AWS Region.

By combining Amazon Route 53, Amazon API Gateway, Amazon EventBridge, Amazon SQS, AWS Lambda, and Amazon DynamoDB Global Tables, the architecture allows new DNS requests to be redirected to a Secondary Region when the Primary API endpoint becomes unhealthy.

In the e-commerce scenario, the Secondary Region operates its own event-processing pipeline, allowing it to receive new order requests and process them through regional resources and a local DynamoDB replica.

However, maintaining a second Region does not automatically guarantee uninterrupted service or zero data loss.

DNS Failover involves detection and caching delays. SQS queues in different Regions are independent. Lambda may process messages more than once. DynamoDB Global Tables using MREC replicate data asynchronously, and concurrent writes may introduce conflicts.

A reliable recovery strategy must therefore consider the complete business workflow rather than focusing only on infrastructure availability.

Organizations should define their RTO and RPO, design appropriate Health Checks, maintain stable business-level Idempotency Keys, establish reconciliation procedures for incomplete messages, and regularly review the costs and operational requirements of the recovery environment.

Ultimately, the effectiveness of a Multi-Region architecture depends not only on having a secondary Region, but also on how well the application manages requests, data, and business transactions throughout a disruption and the subsequent recovery process.

## REFERENCES

[1] AWS Compute Blog – *Multi-Region event-driven failover architecture with Amazon EventBridge and Route 53* (June 1, 2026).  
https://aws.amazon.com/blogs/compute/multi-region-event-driven-failover-architecture-with-amazon-eventbridge-and-route-53/

[2] Amazon Route 53 Developer Guide – *How Amazon Route 53 determines whether a health check is healthy*.  
https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-failover-determining-health-of-endpoints.html

[3] Amazon Route 53 Developer Guide – *Values specific for failover records*.  
https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resource-record-sets-values-failover.html

[4] Amazon EventBridge User Guide – *Sending events with PutEvents*.  
https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-putevents.html

[5] Amazon EventBridge User Guide – *Rules in Amazon EventBridge*.  
https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-rules.html

[6] AWS Lambda Developer Guide – *Using Lambda with Amazon SQS*.  
https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html

[7] AWS Lambda Developer Guide – *Handling errors for an SQS event source in Lambda*.  
https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html

[8] Amazon DynamoDB Developer Guide – *Overview of DynamoDB Global Tables*.  
https://docs.aws.amazon.com/prescriptive-guidance/latest/dynamodb-global-tables/overview.html

[9] Amazon DynamoDB Developer Guide – *Global tables: multi-active, multi-Region replication*.  
https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GlobalTables.html

[10] AWS Well-Architected Framework – *Availability and recovery objectives*.  
https://docs.aws.amazon.com/wellarchitected/latest/framework/rel-availability-and-recovery-objectives.html

[11] Amazon DynamoDB Developer Guide – *Understanding Amazon DynamoDB billing for global tables*.  
https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/global-tables-billing.html