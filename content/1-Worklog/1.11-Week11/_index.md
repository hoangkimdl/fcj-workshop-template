---
title: "Week 11 Worklog"
date: 2026-12-07
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

- Explore Amazon DynamoDB and understand its role as an AWS-managed NoSQL database service, including its main components: Tables, Items, and Attributes.
- Understand how to design Primary Keys, including Partition Keys and Composite Primary Keys, as well as the role of Secondary Indexes in querying data through different attributes.
- Learn about DynamoDB naming rules, data types, Read Consistency options, and the two Read/Write Capacity modes to select appropriate configurations based on application workload characteristics.
- Gain hands-on experience creating tables, inserting, reading, updating, and querying data, and creating Global Secondary Indexes (GSIs) through the AWS Management Console and AWS CloudShell.
- Explore AWS SDK for Python (boto3) and learn how to integrate Python with Amazon DynamoDB to manage tables and data programmatically.
- Gain practical experience using Python SDK to create the Movies table, perform Create, Read, Update, and Delete (CRUD) operations, load sample data, and execute Query and Scan operations.
- Explore Amazon ElastiCache for Valkey and understand its role in in-memory data storage, reducing access latency, and improving application performance.
- Understand the architecture and deployment of ElastiCache for Valkey, including Security Groups, IAM Roles, EC2 Clients, Subnet Groups, Node-based Clusters, and Serverless Cache.
- Understand the differences between Cluster Mode Disabled and Cluster Mode Enabled, as well as the characteristics of Shards, Primary Nodes, Replica Nodes, Multi-AZ, and Automatic Failover.
- Gain hands-on experience creating and configuring ElastiCache Clusters, connecting to Valkey through TLS, using Role-Based Access Control (RBAC) to manage access permissions, and verifying system operations.
- Explore how to monitor ElastiCache through Amazon SNS and CloudWatch Logs, including checking Failover events and monitoring Slow Logs.
- Gain practical experience using AWS SDK for Python (boto3) and the redis-py library to create Users and User Groups, configure Clusters, and perform data read/write operations with Valkey.
- Improve resource management, credential security, and cost control by inspecting and cleaning up AWS resources after completing the hands-on exercises.

### Tasks to be completed this week:

| Day | Tasks | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Monday | - Explore Amazon DynamoDB and understand its role in storing, querying, and managing NoSQL data on AWS.<br>- Learn about the three fundamental DynamoDB components:<br>&nbsp;&nbsp;+ Table: A structure used to store a collection of Items.<br>&nbsp;&nbsp;+ Item: A unit of data stored in a Table, similar to a record in a relational database.<br>&nbsp;&nbsp;+ Attribute: A property describing the data of each Item, similar to a column in a relational database.<br>- Explore Primary Keys and the two types supported by DynamoDB:<br>&nbsp;&nbsp;+ Partition Key: A simple primary key used to uniquely identify an Item in a table.<br>&nbsp;&nbsp;+ Composite Primary Key: A primary key that combines a Partition Key and a Sort Key, allowing multiple Items to share the same Partition Key as long as their Sort Keys are different.<br>- Explore Secondary Indexes and their role in querying data using attributes other than the table's original Primary Key.<br>- Distinguish between Global Secondary Indexes (GSI) and Local Secondary Indexes (LSI), and learn how Indexes support different query patterns.<br>- Explore DynamoDB naming rules and supported data types:<br>&nbsp;&nbsp;+ Scalar Types: Number, String, Binary, Boolean, and Null.<br>&nbsp;&nbsp;+ Document Types: List and Map.<br>&nbsp;&nbsp;+ Set Types: String Set, Number Set, and Binary Set.<br>- Explore DynamoDB Read Consistency options:<br>&nbsp;&nbsp;+ Eventually Consistent Reads: Returned data may not immediately reflect the latest completed write operation.<br>&nbsp;&nbsp;+ Strongly Consistent Reads: Return the latest data from previously successful write operations, although they may involve higher latency and Read Capacity consumption.<br>- Explore the two Read/Write Capacity modes:<br>&nbsp;&nbsp;+ On-Demand Mode: Automatically responds to fluctuations in read and write traffic, with charges based on actual request volume.<br>&nbsp;&nbsp;+ Provisioned Mode: Allows users to specify Read Capacity and Write Capacity in advance and can be combined with Auto Scaling to adjust capacity according to demand.<br>- **Hands-on Practice:** Prepare access permissions and create a DynamoDB Table through the AWS Management Console.<br>&nbsp;&nbsp;+ Access the IAM Console and create an Access Key for the IAM User used in the workshop.<br>&nbsp;&nbsp;+ Securely store the Access Key ID and Secret Access Key for configuring AWS CLI and Python SDK.<br>&nbsp;&nbsp;+ Access the DynamoDB Console and create a Table named `Music`.<br>&nbsp;&nbsp;+ Set the Partition Key to `Artist` and the Sort Key to `SongTitle`.<br>&nbsp;&nbsp;+ Verify the Primary Key configuration and the Table status after creation.<br>- Practice inserting data into the Music table using Explore items and Create item.<br>&nbsp;&nbsp;+ Create an `AlbumTitle` Attribute with the String data type and an `Awards` Attribute with the Number data type.<br>&nbsp;&nbsp;+ Add an Item with Artist set to `No One You Know`, SongTitle set to `Call Me Today`, AlbumTitle set to `Somewhat Famous`, and Awards set to `1`.<br>&nbsp;&nbsp;+ Add an Item with Artist set to `Acme Band`, SongTitle set to `Happy Day`, AlbumTitle set to `Songs About Life`, and Awards set to `10`.<br>&nbsp;&nbsp;+ Add another Item with the same Artist value `Acme Band` but a different SongTitle, `PartiQL Rocks`, AlbumTitle `Another Album Title`, and Awards `8`.<br>- Explore how to read data, update Attributes, retrieve Items through the Primary Key, and verify the results in the DynamoDB Console.<br>- Practice creating a Global Secondary Index for the Music table using `AlbumTitle` as the Partition Key of the `AlbumTitle-index` Index.<br>- Check the Index status after creation and explore how to use it to query data by AlbumTitle instead of the original Primary Key. | 07/12/2026 | 07/12/2026 | [Work with Amazon DynamoDB](https://000060.awsfcaj.com/) |
| Tuesday | - Explore AWS CloudShell and its ability to provide a command-line environment directly within the AWS Management Console, allowing users to manage AWS services without installing AWS CLI on their personal computers.<br>- **Hands-on Practice: Manage DynamoDB using AWS CloudShell.**<br>&nbsp;&nbsp;+ Access AWS CloudShell and check the current AWS Region.<br>&nbsp;&nbsp;+ Use AWS CLI to create a DynamoDB Table named `Music` with `Artist` as the Partition Key and `SongTitle` as the Sort Key.<br>&nbsp;&nbsp;+ Inspect the table information using the corresponding AWS CLI commands.<br>&nbsp;&nbsp;+ Use the `put-item` command to insert data into the Music table.<br>&nbsp;&nbsp;+ Use the `get-item` command to retrieve an Item based on its Primary Key.<br>&nbsp;&nbsp;+ Use the `update-item` command to update an Item's Attributes.<br>&nbsp;&nbsp;+ Use the `query` command to retrieve data by Partition Key and related conditions.<br>- Practice creating a Global Secondary Index for the Music table using the `update-table` command.<br>&nbsp;&nbsp;+ Define the `AlbumTitle` Attribute with the String data type.<br>&nbsp;&nbsp;+ Create an Index named `AlbumTitle-index` and set `AlbumTitle` as its Partition Key.<br>&nbsp;&nbsp;+ Configure the Projection Type as `ALL` so that the Index stores all Item attributes.<br>&nbsp;&nbsp;+ Configure the Index Provisioned Throughput according to the workshop settings.<br>- Use the `query` command with the `--index-name AlbumTitle-index` parameter to retrieve data by AlbumTitle.<br>- Compare the methods of performing DynamoDB operations through the AWS Management Console and AWS CloudShell.<br>- Explore how to configure AWS CLI credentials for integration with AWS SDK.<br>- **Hands-on Practice:** Configure AWS CLI and prepare the Python SDK environment.<br>&nbsp;&nbsp;+ Check the AWS CLI version and current configuration.<br>&nbsp;&nbsp;+ Use `aws configure` to set the Access Key ID, Secret Access Key, AWS Region, and Output Format.<br>&nbsp;&nbsp;+ Verify the Profile configuration to ensure that AWS SDK can use the corresponding credentials.<br>&nbsp;&nbsp;+ Prepare the Python environment and install the required libraries for working with DynamoDB.<br>&nbsp;&nbsp;+ Explore boto3 and learn how to initialize a DynamoDB Resource or Client in Python.<br>- Verify the connection between Python SDK and Amazon DynamoDB before implementing table and data management operations. | 08/12/2026 | 08/12/2026 | [Work with Amazon DynamoDB](https://000060.awsfcaj.com/) |
| Wednesday | - Explore how to integrate Python with Amazon DynamoDB through AWS SDK for Python (boto3).<br>- Learn how to use DynamoDB Resource in Python to interact with Tables and perform data management operations.<br>- **Hands-on Practice: Create a DynamoDB Table using Python SDK.**<br>&nbsp;&nbsp;+ Create the file `MoviesCreateTable.py`.<br>&nbsp;&nbsp;+ Use boto3 to create a Table named `Movies`.<br>&nbsp;&nbsp;+ Set the Partition Key to `year` with the Number data type and the Sort Key to `title` with the String data type.<br>&nbsp;&nbsp;+ Check the Table status after creation.<br>- **Data Insertion Practice:**<br>&nbsp;&nbsp;+ Create the file `MoviesItemOps01.py`.<br>&nbsp;&nbsp;+ Use the `put_item()` method to insert movie data into the Movies table.<br>&nbsp;&nbsp;+ Organize movie information into Attributes such as `year`, `title`, and `info`.<br>&nbsp;&nbsp;+ Explore how to store nested Attributes such as `plot`, `rating`, and other movie-related information.<br>- **Data Retrieval Practice:**<br>&nbsp;&nbsp;+ Create the file `MoviesItemOps02.py`.<br>&nbsp;&nbsp;+ Use the `get_item()` method to retrieve an Item based on `year` and `title`.<br>&nbsp;&nbsp;+ Use `ClientError` to handle errors that may occur during data retrieval.<br>- **Data Update Practice:**<br>&nbsp;&nbsp;+ Create the file `MoviesItemOps03.py`.<br>&nbsp;&nbsp;+ Use the `update_item()` method to update movie information.<br>&nbsp;&nbsp;+ Explore how to update Attributes within nested data structures and modify information based on conditions.<br>- **Data Deletion Practice:**<br>&nbsp;&nbsp;+ Create the file `MoviesItemOps04.py`.<br>&nbsp;&nbsp;+ Use the `delete_item()` method to delete an Item based on its Primary Key.<br>&nbsp;&nbsp;+ Explore how to combine conditions to control data deletion.<br>- **Sample Data Loading Practice:**<br>&nbsp;&nbsp;+ Download the sample movie data from the GitHub repository provided in the workshop.<br>&nbsp;&nbsp;+ Extract `moviedata.json` and place it in the working directory.<br>&nbsp;&nbsp;+ Create the file `MoviesLoadData.py` to read the JSON data and insert records into the Movies table using `put_item()`.<br>&nbsp;&nbsp;+ Use the Decimal data type when handling floating-point values in the sample data to ensure compatibility with DynamoDB through boto3.<br>- Verify the data loading results and confirm that the Items have been stored in the Movies table.<br>- Explore how to use Python SDK to manage data through the Create, Read, Update, and Delete (CRUD) workflow. | 09/12/2026 | 09/12/2026 | [Work with Amazon DynamoDB](https://000060.awsfcaj.com/) |
| Thursday | - Explore and practice advanced data retrieval methods in Amazon DynamoDB using Python SDK.<br>- **Query Practice:**<br>&nbsp;&nbsp;+ Create the file `MoviesQuery01.py`.<br>&nbsp;&nbsp;+ Use the `query()` method to retrieve movies released in 1985.<br>&nbsp;&nbsp;+ Use `KeyConditionExpression` with the `year` Partition Key to specify the query condition.<br>&nbsp;&nbsp;+ Review the returned Items and evaluate the query results.<br>- **Scan Practice:**<br>&nbsp;&nbsp;+ Create the file `MoviesScan.py` according to the workshop instructions.<br>&nbsp;&nbsp;+ Use the `scan()` method to read all data in the Movies table.<br>&nbsp;&nbsp;+ Explore how to use `FilterExpression` to filter records that meet specific conditions after scanning the data.<br>&nbsp;&nbsp;+ Practice filtering movies released during the 1950s from the sample data.<br>&nbsp;&nbsp;+ Compare Query and Scan in terms of data retrieval methods, read scope, and resource efficiency.<br>- Explore how to delete the Movies table using Python SDK through the `delete()` method and check its status after deletion.<br>- Review and delete the Music table created during the earlier exercises through the AWS Management Console or AWS CloudShell.<br>- Explore important considerations when using DynamoDB in applications, particularly Primary Key design, Index selection, query capabilities, and Read/Write Capacity cost management.<br>- Consolidate knowledge of DynamoDB and compare the methods of performing data operations through the Console, CloudShell, and Python SDK.<br>- Review the resources and credentials created during the exercises, revoke unused Access Keys, and ensure that no unintended test data or resources remain. | 10/12/2026 | 10/12/2026 | [Work with Amazon DynamoDB](https://000060.awsfcaj.com/) |
| Friday | - Explore Amazon ElastiCache for Valkey and understand its role in in-memory data storage, reducing data retrieval latency, and improving application performance.<br>- Learn about Valkey, an open-source engine compatible with the Redis OSS protocol and used by Amazon ElastiCache.<br>- Distinguish between Node-based Clusters and Serverless Cache:<br>&nbsp;&nbsp;+ Node-based Cluster: Requires selecting Node Types, the number of Shards, and Replicas; suitable for relatively stable workloads and environments that require detailed configuration control.<br>&nbsp;&nbsp;+ Serverless Cache: Automatically scales based on data volume and request traffic without requiring direct configuration of Node Types, Shards, or Replicas.<br>- **Hands-on Practice:** Prepare the ElastiCache for Valkey deployment environment in the Asia Pacific (Sydney) Region, `ap-southeast-2`, according to the workshop instructions.<br>&nbsp;&nbsp;+ Create the `FCJ-ElastiCache-Client-SG` Security Group for the EC2 Client and the `FCJ-ElastiCache-SG` Security Group for the ElastiCache Cluster.<br>&nbsp;&nbsp;+ Configure the Cluster Security Group to allow TCP Port 6379–6380 connections from the EC2 Client Security Group.<br>&nbsp;&nbsp;+ Create an IAM Role named `FCJ-ElastiCacheClientRole` with EC2 as the Trusted Entity.<br>&nbsp;&nbsp;+ Attach the two IAM Policies specified in the workshop: `AmazonSSMManagedInstanceCore` and `AmazonElastiCacheFullAccess`.<br>&nbsp;&nbsp;+ Create an EC2 Instance named `FCJ-ElastiCache-Client` using Amazon Linux 2023 and attach the prepared IAM Role.<br>&nbsp;&nbsp;+ Connect to the EC2 Instance through AWS Systems Manager Session Manager.<br>&nbsp;&nbsp;+ Prepare the practice environment with `valkey-cli`, Python 3.12, boto3, and the redis-py library.<br>- **SNS and CloudWatch Logs Configuration Practice:**<br>&nbsp;&nbsp;+ Create a Standard SNS Topic named `FCJ-ElastiCache-Events`.<br>&nbsp;&nbsp;+ Create an Email Subscription and confirm it through the registered email address.<br>&nbsp;&nbsp;+ Create a CloudWatch Log Group named `/elasticache/fcj-slow-log` to store ElastiCache Slow Logs.<br>- **Subnet Group Creation Practice:**<br>&nbsp;&nbsp;+ Access the ElastiCache Console and create a Subnet Group named `fcj-subnet-group`.<br>&nbsp;&nbsp;+ Select the Default VPC in the Sydney Region.<br>&nbsp;&nbsp;+ Add three Subnets across the Availability Zones `ap-southeast-2a`, `ap-southeast-2b`, and `ap-southeast-2c`.<br>&nbsp;&nbsp;+ Verify the Subnet Group after creation to prepare for Cluster deployment across multiple Availability Zones.<br>- **Cluster Mode Disabled Deployment Practice:**<br>&nbsp;&nbsp;+ Create a Cluster named `fcj-cluster-disabled` using the Valkey 9.1 engine and Node Type `cache.t4g.micro`.<br>&nbsp;&nbsp;+ Configure one Primary Node and one Replica Node.<br>&nbsp;&nbsp;+ Enable Multi-AZ and Automatic Failover.<br>&nbsp;&nbsp;+ Use the `fcj-subnet-group` Subnet Group and the `FCJ-ElastiCache-SG` Security Group.<br>&nbsp;&nbsp;+ Enable data encryption at rest and in transit (Encryption at Rest and Encryption in Transit/TLS).<br>&nbsp;&nbsp;+ Configure the SNS Topic for event notifications and the CloudWatch Log Group for Slow Log storage.<br>&nbsp;&nbsp;+ Check the Cluster status and Node information after deployment.<br>- Understand Cluster Mode Disabled with a single Shard, in which the Primary Node handles write operations and the Replica Node supports read operations and can be promoted to Primary when a failure occurs. | 11/12/2026 | 11/12/2026 | [Amazon ElastiCache for Valkey](https://000061.awsfcaj.com/) |

### Week 11 Achievements:

- Gained an overall understanding of Amazon DynamoDB and its role in building NoSQL database systems on AWS.

- Understood the three core DynamoDB data components:
  - **Table:** Stores a collection of Items.
  - **Item:** A unit of data or a record within a Table.
  - **Attribute:** A property describing the characteristics and values of each Item.

- Understood how to design Primary Keys in DynamoDB:
  - **Partition Key:** Determines how data is partitioned and is a required component of the primary key.
  - **Composite Primary Key:** Combines a Partition Key and a Sort Key, allowing multiple Items to share the same Partition Key while having different Sort Keys.
  - Recognized the importance of selecting appropriate Primary Keys based on the application's query patterns.

- Understood the role of Secondary Indexes in supporting queries through attributes other than the original Primary Key, including Global Secondary Indexes (GSI) and Local Secondary Indexes (LSI).

- Learned about the data types supported by DynamoDB:
  - **Scalar Types:** Number, String, Binary, Boolean, and Null.
  - **Document Types:** List and Map.
  - **Set Types:** String Set, Number Set, and Binary Set.

- Distinguished between the two DynamoDB Read Consistency options:
  - **Eventually Consistent Reads:** May return data that does not immediately reflect the latest write operation, but generally provide lower latency and consume less read capacity.
  - **Strongly Consistent Reads:** Return the latest data from previously successful write operations, but may involve higher latency and consume twice as much Read Capacity as Eventually Consistent Reads.
  - Understood that Global Secondary Indexes do not support Strongly Consistent Reads.

- Learned about the two DynamoDB Read/Write Capacity modes:
  - **On-Demand Mode:** Automatically responds to changes in read and write traffic without requiring advance capacity planning, with charges based on the actual number of requests.
  - **Provisioned Mode:** Allows users to define the number of read and write requests per second, suitable for predictable workloads and can be combined with Auto Scaling to adjust capacity.

- Gained hands-on experience creating a DynamoDB Table through the AWS Management Console, specifically:
  - Creating the `Music` table.
  - Setting `Artist` as the Partition Key.
  - Setting `SongTitle` as the Sort Key.
  - Creating additional Attributes such as `AlbumTitle` and `Awards`.
  - Verifying the configuration and Table status after creation.

- Gained hands-on experience inserting data into the Music table, including:
  - Creating an Item with Artist `No One You Know` and SongTitle `Call Me Today`.
  - Creating an Item with Artist `Acme Band` and SongTitle `Happy Day`.
  - Creating another Item with the same Artist `Acme Band` but a different SongTitle, `PartiQL Rocks`.
  - Understanding how Composite Primary Keys allow multiple records to share the same Partition Key.

- Learned how to manage data through the DynamoDB Console:
  - Using Explore items to view table data.
  - Creating and inserting new Items.
  - Retrieving data based on the Primary Key.
  - Updating Item Attributes.
  - Querying data by Primary Key.
  - Verifying the results after each operation.

- Gained experience creating a Global Secondary Index named `AlbumTitle-index`, using `AlbumTitle` as the Partition Key, and understood how it supports querying data through different attributes.

- Gained hands-on experience using AWS CloudShell to manage DynamoDB through AWS CLI, including:
  - Creating Tables using the `create-table` command.
  - Inserting Items using the `put-item` command.
  - Retrieving Items using the `get-item` command.
  - Updating Items using the `update-item` command.
  - Querying data using the `query` command.
  - Creating Global Secondary Indexes using the `update-table` command.
  - Querying Indexes using the `--index-name` parameter.

- Understood how to create and query a GSI using AWS CLI, specifically:
  - Creating the `AlbumTitle-index` Index.
  - Setting `AlbumTitle` as the Partition Key.
  - Using the `ALL` Projection Type.
  - Using `aws dynamodb query` to retrieve Items with a specific AlbumTitle, such as `Somewhat Famous`.

- Learned how to configure AWS CLI and integrate it with AWS SDK for Python using the appropriate credentials and AWS Region.

- Gained practical experience using boto3 to manage Amazon DynamoDB through Python, including:
  - Initializing DynamoDB Resource in Python.
  - Creating the Movies table with `year` as the Partition Key and `title` as the Sort Key.
  - Using boto3 methods to perform data operations.
  - Organizing Python source code into separate files based on functionality.

- Gained practical experience performing CRUD operations on the Movies table:
  - **Create:** Used `put_item()` to insert movie data into the table.
  - **Read:** Used `get_item()` to retrieve a record based on `year` and `title`.
  - **Update:** Used `update_item()` to update movie information and related Attributes.
  - **Delete:** Used `delete_item()` to delete a record based on its Primary Key.

- Understood how to handle nested data structures in DynamoDB, such as grouping movie-related Attributes within the `info` Attribute with fields like `plot`, `rating`, and other information.

- Gained experience handling floating-point values through the Decimal data type when working with DynamoDB using boto3 to ensure data type compatibility.

- Gained hands-on experience loading sample data into DynamoDB through Python SDK:
  - Downloading and extracting `moviedata.json`.
  - Creating the `MoviesLoadData.py` program to read JSON data.
  - Using `put_item()` to store records in the Movies table.
  - Verifying the data after the loading process.

- Learned how to use Query to retrieve data based on Partition Key conditions, specifically querying movies released in 1985 through the `query()` method and `KeyConditionExpression`.

- Understood how to use Scan to retrieve data from the entire table and apply `FilterExpression` to filter Items that match specific conditions, such as movies released during the 1950s.

- Distinguished between Query and Scan:
  - **Query:** Retrieves data based on Partition Key values and related conditions, making it suitable for predefined query patterns.
  - **Scan:** Reads data across the entire table before applying filter conditions and may consume more resources when the table contains many Items.

- Gained hands-on experience cleaning up DynamoDB data and tables after completing the exercises, including deleting the Music table through the Console or CloudShell and deleting the Movies table using Python SDK.

- Gained an overall understanding of Amazon ElastiCache for Valkey and its role in in-memory data storage to reduce access latency and improve application performance.

- Understood that Valkey is an open-source engine compatible with the Redis OSS protocol and that the redis-py library can be used to connect to and manipulate data.

- Distinguished between Node-based Clusters and Serverless Cache:
  - **Node-based Cluster:** Allows users to customize Node Types, Shards, and Replicas, making it suitable for relatively stable workloads and environments requiring detailed configuration control.
  - **Serverless Cache:** Automatically scales based on data volume and request traffic without requiring direct management of Node Types, Shards, or Replicas.

- Understood the roles of the components in the ElastiCache architecture:
  - Security Groups control network connections to the Cluster.
  - IAM Roles provide permissions for EC2 Clients to use AWS Systems Manager and call ElastiCache APIs.
  - EC2 Clients provide the environment for running `valkey-cli`, AWS CLI, and Python Scripts.
  - Subnet Groups define the Subnets used by ElastiCache to deploy Nodes.
  - SNS Topics receive notifications about Cluster-related events.
  - CloudWatch Log Groups store Slow Logs for monitoring and analysis.

- Gained hands-on experience creating Security Groups for EC2 Clients and ElastiCache Clusters, configuring connections from the Client Security Group to the Cluster through TCP Ports 6379–6380.

- Gained experience creating the IAM Role `FCJ-ElastiCacheClientRole` and attaching the IAM Policies specified in the workshop, including:
  - `AmazonSSMManagedInstanceCore`.
  - `AmazonElastiCacheFullAccess`.

- Gained hands-on experience deploying the EC2 Client `FCJ-ElastiCache-Client` using Amazon Linux 2023, connecting through AWS Systems Manager Session Manager, and preparing the environment with `valkey-cli`, Python 3.12, boto3, and redis-py.

- Gained hands-on experience creating the SNS Topic `FCJ-ElastiCache-Events`, confirming the Email Subscription, and creating the CloudWatch Log Group `/elasticache/fcj-slow-log` for Cluster monitoring.

- Understood the role of Subnet Groups in distributing ElastiCache Nodes across multiple Availability Zones when using Multi-AZ.

- Learned how to create the `fcj-subnet-group` Subnet Group using three Subnets across the Availability Zones in the Sydney Region, preparing the network infrastructure for Cluster and Serverless Cache deployment.

- Understood the characteristics of Cluster Mode Disabled:
  - Uses a single Shard with one Primary Node and one Replica Node according to the workshop configuration.
  - The Primary Node handles write operations.
  - The Replica Node replicates data to support read operations.
  - Multi-AZ and Automatic Failover improve availability when the Primary Node encounters a failure.
  - Data is encrypted at rest and in transit through TLS.

- Understood the characteristics of Cluster Mode Enabled, in which data is distributed across multiple Shards through 16,384 Hash Slots, allowing storage and processing capacity to scale by adding more Shards.

- Gained knowledge of the Cluster Mode Enabled configuration used in the workshop:
  - Creating the `fcj-cluster-enabled` Cluster.
  - Using Valkey 9.1 and Node Type `cache.t4g.micro`.
  - Configuring two Shards.
  - Configuring one Primary Node and one Replica Node for each Shard.
  - Using Multi-AZ to support resource distribution across multiple Availability Zones.

- Gained practical experience checking and configuring Security Groups for ElastiCache Clusters to ensure that only permitted connection sources can access the corresponding service ports.

- Learned how to connect to ElastiCache using DNS Name Endpoints instead of directly using IP addresses, since Node IP addresses may change during Failover or Node replacement.

- Gained practical experience using AWS CLI to retrieve the Primary Endpoint and Configuration Endpoint of Clusters for connections from the EC2 Client.

- Understood the differences between Cluster Mode Disabled and Cluster Mode Enabled in terms of data distribution, Shard management, and Endpoint selection.

- Gained hands-on experience creating the Serverless Cache `fcj-serverless`, using Valkey and configuring connectivity through the Default VPC and three Subnets across the Availability Zones in the Sydney Region.

- Understood the characteristics of ElastiCache Serverless:
  - Automatically scales based on data volume and request traffic.
  - Operates across multiple Availability Zones.
  - Uses TLS for connections.
  - Charges are based on data storage capacity and ECPUs rather than a fixed fee per Node.

- Learned how to use Amazon SNS to receive ElastiCache event notifications, including events related to Cluster creation, Failover, and maintenance.

- Gained hands-on experience testing Automatic Failover by triggering Failover on the Primary Node of the `fcj-cluster-disabled` Cluster, monitoring the Replica Node promotion process, and checking email notifications from the `FCJ-ElastiCache-Events` SNS Topic.

- Understood the role of Slow Logs in monitoring commands with long execution times, supporting performance analysis, and identifying operations that may negatively affect system response times.

- Understood the role of Role-Based Access Control (RBAC) in managing ElastiCache access permissions, allowing Users to be created, Access Strings to be defined, and Users to be grouped into User Groups that can be associated with Clusters.

- Gained hands-on experience using boto3 to create Users and User Groups:
  - Creating the `fcj-user-group` User Group.
  - Creating the `fcj-default-user` and `fcj-app-user` Users.
  - Configuring Access Strings for each User according to the workshop requirements.
  - Monitoring the User Group status until it changes to Active.
  - Understanding how User Groups manage application access permissions to ElastiCache.

- Gained experience creating the `fcj-cluster-rbac` Cluster using boto3, integrating the created User Group, and enabling data encryption both in transit and at rest.

- Understood how to verify RBAC using `valkey-cli`, including:
  - Checking the connection behavior without authentication.
  - Authenticating with the `fcj-app-user` credentials.
  - Using the `ACL WHOAMI` command to identify the User associated with the current connection session.

- Gained hands-on experience using boto3 and redis-py to connect to an ElastiCache Cluster through TLS and perform data read/write operations with Valkey.

- Gained practical experience working with four common Valkey data types and features:
  - **Strings:** Writing and reading data using `SET` and `GET`, setting expiration time using TTL, checking the remaining time using `TTL`, and updating counters using `INCR`.
  - **Hashes:** Storing multiple Field–Value pairs under a single Key and using `HSET`, `HGETALL`, `HGET`, and `HKEYS` to write, read, and update data.
  - **Publish/Subscribe:** Practicing the Publisher and Subscriber model, in which Publishers send messages to Channels and Subscribers receive messages in real time. Also understood that Pub/Sub messages are not stored for Subscribers to retrieve after connecting later.
  - **Streams:** Writing event data as a stream, creating Consumer Groups and multiple Workers to process messages, and using `XACK` to acknowledge successfully processed records.

- Distinguished between Pub/Sub and Streams, understanding that Pub/Sub is suitable for real-time message delivery, while Streams persist messages for later processing and support Consumer Groups.

- Recognized the importance of securing credentials and access permissions for ElastiCache, particularly avoiding hardcoded passwords in real-world application source code and using AWS Secrets Manager or an appropriate authentication mechanism instead.

- Gained practical knowledge and experience cleaning up ElastiCache resources after completing the workshop, including:
  - Deleting the Replication Groups `fcj-cluster-disabled`, `fcj-cluster-enabled`, and `fcj-cluster-rbac`.
  - Deleting the `fcj-serverless` Serverless Cache.
  - Deleting the `fcj-user-group` User Group and its associated Users.
  - Deleting the `fcj-subnet-group` Subnet Group.
  - Terminating the `FCJ-ElastiCache-Client` EC2 Client.
  - Deleting Security Groups according to their dependency order.
  - Deleting the `FCJ-ElastiCacheClientRole` IAM Role.
  - Deleting the `FCJ-ElastiCache-Events` SNS Topic, its associated Email Subscription, and the CloudWatch Log Group `/elasticache/fcj-slow-log`.

- Recognized the importance of cost management when using ElastiCache, particularly for Node-based Clusters, Serverless Cache, and EC2 Clients, which should be deleted or stopped at the appropriate time after completing the exercises.