---
title: "Amazon DynamoDB"
date: 2026-12-20
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
---

# 5.3.2. Creating and Configuring an Amazon DynamoDB Table

## a. Defining the Table and Primary Keys

In the AWS Console, the table was created in the Singapore Region (`ap-southeast-1`) with the name `offboarding-gatekeeper-dev`. Its primary key consists of a partition key named `PK` with the String data type and a sort key named `SK`, also with the String data type.

![DynamoDB table name and primary keys](../../../../images/dynamodb-create-table.png)

*Figure 5.3.2.1. The `offboarding-gatekeeper-dev` table with partition key `PK` and sort key `SK`, both using the String data type.*

## b. Selecting the Table Class and Capacity Mode

In the Table settings section, the **Customize settings** option was selected. The table class was set to **DynamoDB Standard**, and the capacity mode was configured as **On-demand**.

![DynamoDB Standard table class and On-demand capacity mode](../../../../images/dynamodb-capacity-settings.png)

*Figure 5.3.2.2. Configuration of the DynamoDB Standard table class and On-demand capacity mode during the table creation process.*

The warm throughput configuration screenshot shows that the default values were retained. The values displayed in the wizard were **12,000 read units/second** and **4,000 write units/second**. These are the default warm throughput values while the table uses On-demand capacity mode; they are not provisioned read/write capacity units in Provisioned mode.

![Default warm throughput values](../../../../images/dynamodb-warm-throughput.png)

*Figure 5.3.2.3. The default warm throughput values were retained in the creation wizard.*

![Warm throughput read and write values](../../../../images/dynamodb-warm-throughput-values.png)

*Figure 5.3.2.4. The default warm throughput values displayed behind the Create Index dialog.*

## c. Creating a Global Secondary Index

In the secondary index configuration, one global secondary index was added with the name `OpenTasksDueIndex`. The index uses `gsi1pk` as its partition key with the String data type and `gsi1sk` as its sort key, also with the String data type. The projected attributes were set to **All**. The configuration screenshot does not show any vector index being created.

![Secondary index configuration](../../../../images/dynamodb-secondary-index-setup.png)

*Figure 5.3.2.5. `OpenTasksDueIndex` was configured as a global secondary index with two String-type keys and an All projection.*

After the table was created, the **Indexes** tab displayed one global secondary index in the **Active** state, with exactly two keys: `gsi1pk` and `gsi1sk`. The number of vector indexes was zero.

![Index status after table creation](../../../../images/dynamodb-index-active.png)

*Figure 5.3.2.6. `OpenTasksDueIndex` is in the Active state; no vector index is present.*

## d. Adding Tags and Creating the Table

The following tags were entered in the creation wizard: `Project=Offboarding-Gatekeeper`, `Environment=dev`, and `ManagedBy=AWS-Console`.

![Tags entered in the creation wizard](../../../../images/dynamodb-tags.png)

*Figure 5.3.2.7. The three tags entered before submitting the table creation request.*

The AWS Console confirmed that the table was created successfully. The table list displayed `offboarding-gatekeeper-dev` in the **Active** state, with partition key `PK (S)`, sort key `SK (S)`, one index, no replication Regions, and deletion protection set to **Off**.

![AWS Console confirms successful table creation](../../../../images/dynamodb-created-table.png)

*Figure 5.3.2.8. The table was successfully created and is Active; deletion protection is displayed as Off.*

## e. Table Status and Item Inspection

In the table overview screenshot, `offboarding-gatekeeper-dev` is shown as **Active**, using **On-demand** capacity mode, with `PK` and `SK` as String-type keys. At the time the screenshot was taken, both the item count and table size were zero. Point-in-time recovery (PITR) was **Off**, the resource-based policy was **Not active**, and there were no active alarms. This represents the table state at the time of that screenshot; subsequent query screenshots show items in the table.

![DynamoDB table overview](../../../../images/dynamodb-table-runtime-info.png)

*Figure 5.3.2.9. The table is Active and uses On-demand capacity mode; the screenshot records an item count of zero at the time it was taken.*

A `GetItem` operation using a consistent read with the key `PK=EMP#EMP-TEST-001` and `SK=ACTIVE_DEPARTURE` returned `null`. This result only indicates that the guard item with this key did not exist at the time of the query.

![GetItem does not find the active departure guard item](../../../../images/dynamodb-active-departure-not-found.png)

*Figure 5.3.2.10. The strongly consistent `GetItem` operation returned `null` for the key `EMP#EMP-TEST-001` / `ACTIVE_DEPARTURE`.*

Another `GetItem` operation used the key from `meta-key.json` and a consistent read to retrieve selected attributes. The result displayed `Status=COMPLETED`, `TotalTasks=8`, `OpenCount=0`, and `CompletedAt=2026-12-08T03:58:29Z`.

![GetItem retrieves the completed departure status](../../../../images/dynamodb-getitem-completed-departure.png)

*Figure 5.3.2.11. The retrieved item shows a completed departure with eight tasks and no remaining open tasks.*

## f. Querying Data and Audit Items

In **Explore items**, a query using the partition key `PK=DEP#dep_b1ca8378b201431bb04cbf00eadc269e` returned **14 items**. The result indicated that 14 items were scanned, with 100% efficiency and 2.5 RCU consumed.

![Querying items using the departure partition key](../../../../images/dynamodb-query-departure-items.png)

*Figure 5.3.2.12. A query using the departure partition key returned 14 items with 100% efficiency.*

Another query used the same partition key and the sort key condition **begins with `AUDIT#`** to filter audit items.

![Audit query condition using the sort key prefix](../../../../images/dynamodb-query-audit-prefix.png)

*Figure 5.3.2.13. The query condition uses the `AUDIT#` prefix for the `SK` sort key.*

The result captured at 10:10:20 displayed **4 audit items**, while the screenshot captured at 10:33:13 displayed **5 items**. Both results reported 100% efficiency and 0.5 RCU consumed. The result table displayed the fields `action`, `actorRole`, and `actorSub`. The difference in item counts between the two screenshots is consistent with queries performed at different times.

![Audit query result containing four items](../../../../images/dynamodb-audit-query-four-items.png)

*Figure 5.3.2.14. The audit query performed at 10:10:20 returned four items.*

![Audit query result containing five items](../../../../images/dynamodb-audit-query-five-items.png)

*Figure 5.3.2.15. The audit query performed at 10:33:13 returned five items.*

## g. Results of API Requests Related to Data State

The following terminal screenshots record responses from the application API, rather than direct results from DynamoDB commands. When a duplicate departure creation request was submitted again, the API returned HTTP **409** with the message `A record with one of these keys already exists.`

![API rejects a duplicate departure creation request](../../../../images/dynamodb-api-duplicate-conflict.png)

*Figure 5.3.2.16. A duplicate departure creation request received an HTTP 409 response.*

A request to complete the task `conduct_exit_interview` received HTTP **409** with the message `Only OPEN tasks can be completed.` The screenshot confirms that the API rejected the request; however, this screenshot alone does not reveal the task's current status in the table.

![API response to the task completion request](../../../../images/dynamodb-api-completion-conflict.png)

*Figure 5.3.2.17. The task completion request received HTTP 409; the response states that only OPEN tasks can be completed.*

A request to waive the task `confirm_knowledge_handover` with an empty `reason` received HTTP **400** and the message `reason must not be empty.` The subsequent GET request shown in the screenshot still displayed the departure as `OPEN`, with `openCount=4` and the task status as `OPEN`.

![API rejects a waive request with an empty reason](../../../../images/dynamodb-api-empty-waive-rejected.png)

*Figure 5.3.2.18. The API returned HTTP 400 when the `reason` field was empty.*

![Departure and task state after the rejected waive request](../../../../images/dynamodb-state-after-empty-waive.png)

*Figure 5.3.2.19. After the request was rejected, the GET response still displayed the departure as OPEN, with four open tasks and the inspected task remaining OPEN.*

## h. Summary of Results and Evidence Scope

| Item | Configuration/results shown in the screenshots |
|---|---|
| Table | `offboarding-gatekeeper-dev`, in the **Active** state |
| Primary key | `PK` (String) as the partition key; `SK` (String) as the sort key |
| Table class and capacity mode | DynamoDB Standard; On-demand |
| Warm throughput | Default values retained; 12,000 read units/second and 4,000 write units/second in the wizard |
| Global secondary index | `OpenTasksDueIndex`; `gsi1pk` (String), `gsi1sk` (String); All projection; **Active** after table creation |
| Vector index | None |
| Replication and deletion protection | 0 replication Regions; deletion protection Off |
| Tags entered in the wizard | `Project=Offboarding-Gatekeeper`, `Environment=dev`, `ManagedBy=AWS-Console` |
| Table status in the runtime screenshot | Active, On-demand; item count 0 and PITR Off at the time of capture; subsequent screenshots record items being read and queried |
| Item retrieval/query results | The guard key `EMP#EMP-TEST-001` / `ACTIVE_DEPARTURE` returned `null`; a departure item was retrieved with `COMPLETED`, 8 tasks, and `OpenCount=0`; a query using the partition key returned 14 items |
| Audit items | A query using `SK begins with AUDIT#` returned 4 items in the 10:10:20 screenshot and 5 items in the 10:33:13 screenshot |
| Application request results | A duplicate creation request returned 409; a task completion request was rejected with a message stating that only OPEN tasks can be completed; a waive request with an empty reason returned 400, and the subsequent GET screenshot still showed the OPEN state |

The screenshots show that the table was created, items were retrieved and queried, and audit items appeared in the query results. The HTTP 400 and 409 responses are results returned by the application API. The screenshots do not show an `UpdateItem` command or the specific write conditions used. Therefore, the report does not infer implementation details of DynamoDB writes from these API responses.