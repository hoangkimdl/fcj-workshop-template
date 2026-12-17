---
title: "Week 12 Worklog"
date: 2026-12-14
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Week 12 Objectives:

- Continue exploring Amazon ElastiCache for Valkey, focusing on Cluster Mode Enabled, Serverless Cache, data distribution across multiple Shards, and system scalability.
- Understand how to use AWS SDK for Python (boto3) to create Users, User Groups, and ElastiCache Clusters integrated with Role-Based Access Control (RBAC).
- Gain hands-on experience connecting to ElastiCache through TLS and using redis-py to write, read, and manage data with Strings, Hashes, Publish/Subscribe, and Streams.
- Explore how to monitor ElastiCache through Amazon SNS and CloudWatch Logs, including checking Automatic Failover, monitoring system events, and analyzing Slow Logs.
- Explore Amazon CloudFront and understand its role in distributing static and dynamic content through a global network of Edge Locations, helping improve access speed and application availability.
- Gain hands-on experience deploying a static website using Amazon S3 and configuring a CloudFront Distribution with S3 as the Origin, while applying Origin Access Control (OAC) to restrict direct Bucket access.
- Understand how to build a CloudFront architecture with multiple Origins, including Amazon S3 and Amazon EC2, and configure Cache Behaviors to route requests to the appropriate Origin.
- Explore and practice advanced CloudFront features, including Distribution Invalidation, Custom Error Pages, Origin Groups, Origin Failover, and Response Headers Policies.
- Gain practical experience creating, testing, and deploying Lambda@Edge Functions to process requests at Edge Locations, retrieve information from Viewer Requests, and generate dynamic responses.
- Understand how to verify CloudFront Distribution operations, evaluate Cache Hit/Miss results, identify Edge Locations through Response Headers, and monitor Lambda@Edge execution.
- Improve AWS resource management, security, and cleanup procedures after completing the hands-on exercises to minimize unexpected charges.

### Tasks to be completed this week:

| Day | Tasks | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Monday | - Continue practicing Amazon ElastiCache for Valkey and explore Cluster Mode Enabled in greater detail, including how data is distributed across multiple Shards.<br>- Understand the Hash Slot mechanism in Valkey, in which Keys are mapped to 16,384 Hash Slots and distributed across the Shards in a Cluster.<br>- **Cluster Mode Enabled Deployment Practice:**<br>&nbsp;&nbsp;+ Access the ElastiCache Console in the Asia Pacific (Sydney) Region, `ap-southeast-2`.<br>&nbsp;&nbsp;+ Create a Cluster named `fcj-cluster-enabled` and select Valkey engine version 9.1.<br>&nbsp;&nbsp;+ Select Node-based Cluster and enable Cluster Mode.<br>&nbsp;&nbsp;+ Set the Node Type to `cache.t4g.micro`.<br>&nbsp;&nbsp;+ Configure two Shards, each containing one Primary Node and one Replica Node.<br>&nbsp;&nbsp;+ Enable Multi-AZ and use the previously created Subnet Group `fcj-subnet-group`.<br>&nbsp;&nbsp;+ Configure the `FCJ-ElastiCache-SG` Security Group, data encryption at rest and in transit, SNS Topic, and CloudWatch Slow Logs.<br>&nbsp;&nbsp;+ Check the Cluster status, number of Shards, and Node information after deployment.<br>- Explore how Hash Slots are distributed between the two Shards, with the first Shard managing Slots 0–8191 and the second Shard managing Slots 8192–16383.<br>- **Connecting to Cluster Mode Enabled:**<br>&nbsp;&nbsp;+ Retrieve the Configuration Endpoint of the `fcj-cluster-enabled` Cluster.<br>&nbsp;&nbsp;+ Use `valkey-cli` with the `-c` and TLS options to connect to the Cluster.<br>&nbsp;&nbsp;+ Execute `SET` and `GET` commands to write and retrieve data using different Keys.<br>&nbsp;&nbsp;+ Use `CLUSTER INFO` to check the Cluster status, especially `cluster_state` and `cluster_size`.<br>&nbsp;&nbsp;+ Try connecting without the Cluster Mode option and explore the `MOVED` error that occurs when a request is redirected to another Shard.<br>- **Serverless ElastiCache Deployment Practice:**<br>&nbsp;&nbsp;+ Create a Cache named `fcj-serverless` and select Valkey engine version 9.<br>&nbsp;&nbsp;+ Select Serverless as the Deployment Option.<br>&nbsp;&nbsp;+ Use the Default VPC and three Subnets across the Availability Zones `ap-southeast-2a`, `ap-southeast-2b`, and `ap-southeast-2c`.<br>&nbsp;&nbsp;+ Configure the `FCJ-ElastiCache-SG` Security Group to allow the EC2 Client to connect to the Cache.<br>&nbsp;&nbsp;+ Check the Cache status after deployment and retrieve its Endpoint.<br>&nbsp;&nbsp;+ Use `valkey-cli` with the `-c` and `--tls` options to verify the connection and test data read/write operations.<br>- Explore the differences between Node-based Clusters and Serverless Cache in terms of Node configuration, Shards, scalability, availability, and pricing models.<br>- **Automatic Failover and Slow Logs Testing:**<br>&nbsp;&nbsp;+ Access the `fcj-cluster-disabled` Cluster and select the Primary Node in the Nodes tab.<br>&nbsp;&nbsp;+ Use the Failover primary function to simulate a Primary Node failover scenario.<br>&nbsp;&nbsp;+ Monitor the process in which the Replica Node is promoted to become the new Primary Node.<br>&nbsp;&nbsp;+ Check the event notification sent through the `FCJ-ElastiCache-Events` SNS Topic.<br>&nbsp;&nbsp;+ Use the `SLOWLOG GET` command to inspect commands with long execution times.<br>&nbsp;&nbsp;+ Check the Slow Log data in the CloudWatch Log Group `/elasticache/fcj-slow-log`.<br>- Evaluate the ability to maintain connections through the Primary Endpoint after Failover and understand how the Endpoint is updated to point to the new Primary Node.<br> | 14/12/2026 | 14/12/2026 | [Amazon ElastiCache for Valkey](https://000061.awsfcaj.com/) |
| Tuesday | - Explore Role-Based Access Control (RBAC) in Amazon ElastiCache and understand its role in managing application and user access permissions to Clusters.<br>- Learn how to create ElastiCache Users and configure User Names, Passwords, and Access Strings to define permissions for Valkey Keys and Commands.<br>- **Creating Users and User Groups using boto3:**<br>&nbsp;&nbsp;+ Connect to the EC2 Client through AWS Systems Manager Session Manager.<br>&nbsp;&nbsp;+ Create the working directory `~/elasticache-lab`.<br>&nbsp;&nbsp;+ Create the file `create_users.py` and use boto3 to create ElastiCache Users.<br>&nbsp;&nbsp;+ Create the User `fcj-default-user` with User Name `default` and Access String `off -@all`.<br>&nbsp;&nbsp;+ Create the User `fcj-app-user` with Access String `on ~* +@all`, following the workshop configuration.<br>&nbsp;&nbsp;+ Create the User Group `fcj-user-group` and add the two previously created Users to the group.<br>&nbsp;&nbsp;+ Monitor the User Group status until it changes to Active.<br>- **Creating a Cluster Integrated with RBAC:**<br>&nbsp;&nbsp;+ Retrieve the Security Group ID of `FCJ-ElastiCache-SG` using AWS CLI.<br>&nbsp;&nbsp;+ Create the file `create_cluster_rbac.py` to deploy the Cluster using boto3.<br>&nbsp;&nbsp;+ Create a Replication Group named `fcj-cluster-rbac` using Valkey 9.1 and Node Type `cache.t4g.micro`.<br>&nbsp;&nbsp;+ Configure the `fcj-subnet-group` Subnet Group, Security Group, and `fcj-user-group` User Group.<br>&nbsp;&nbsp;+ Enable Encryption at Rest and Encryption in Transit.<br>&nbsp;&nbsp;+ Use a boto3 Waiter to monitor the Cluster status until it becomes available.<br>- Practice verifying RBAC using `valkey-cli`:<br>&nbsp;&nbsp;+ Connect without providing credentials to verify the `NOAUTH Authentication required` response.<br>&nbsp;&nbsp;+ Authenticate using the `fcj-app-user` credentials.<br>&nbsp;&nbsp;+ Execute the `ACL WHOAMI` command to identify the User associated with the current connection session.<br>- **Python Integration with ElastiCache:**<br>&nbsp;&nbsp;+ Create the file `connect.py` to define functions for connecting to Clusters.<br>&nbsp;&nbsp;+ Use `redis.Redis` to connect to the Cluster Mode Disabled environment integrated with RBAC, enabling TLS and authenticating with `fcj-app-user`.<br>&nbsp;&nbsp;+ Use `redis.RedisCluster` to connect to the Cluster Mode Enabled environment through its Configuration Endpoint.<br>&nbsp;&nbsp;+ Use AWS CLI to retrieve the Primary Endpoint and Configuration Endpoint of the Clusters.<br>- **String Data Read/Write Practice:**<br>&nbsp;&nbsp;+ Create the file `strings.py` to perform `SET` and `GET` operations using redis-py.<br>&nbsp;&nbsp;+ Store the value `Hello from ElastiCache for Valkey` under the Key `fcj:greeting`.<br>&nbsp;&nbsp;+ Set an expiration time of 600 seconds using the `ex=600` parameter.<br>&nbsp;&nbsp;+ Use `TTL` to check the remaining expiration time and `INCR` to increment a counter.<br>- **Hash Data Read/Write Practice:**<br>&nbsp;&nbsp;+ Create the file `hash.py` to store multiple Field–Value pairs under the same Key.<br>&nbsp;&nbsp;+ Use `HSET` to store the fields `name`, `city`, and `course` under the Key `fcj:user:1001`.<br>&nbsp;&nbsp;+ Use `HGETALL`, `HGET`, and `HKEYS` to retrieve data.<br>&nbsp;&nbsp;+ Update a Field value and verify the result after the modification.<br>- **Publish/Subscribe Practice:**<br>&nbsp;&nbsp;+ Create the file `pubsub.py` to implement the Publisher and Subscriber model.<br>&nbsp;&nbsp;+ Create the Channel `fcj:news`.<br>&nbsp;&nbsp;+ Use a Thread to run a Subscriber that listens for incoming messages.<br>&nbsp;&nbsp;+ Use the main program to send three messages through the Publisher.<br>&nbsp;&nbsp;+ Verify that messages are received in real time and explore the non-persistent nature of Pub/Sub messages.<br>- **Redis Streams Practice:**<br>&nbsp;&nbsp;+ Create a program to write six orders into a Stream.<br>&nbsp;&nbsp;+ Create the Consumer Group `fcj-workers` to manage message processing.<br>&nbsp;&nbsp;+ Create two Workers that participate in processing data within the Consumer Group.<br>&nbsp;&nbsp;+ Use `XACK` to acknowledge successfully processed messages.<br>&nbsp;&nbsp;+ Compare the data storage and processing mechanisms of Streams and Pub/Sub.<br>- Consolidate knowledge of RBAC, TLS, Python SDK, redis-py, and commonly used Valkey data types.<br>- Perform cleanup according to the workshop instructions: delete Replication Groups and Serverless Cache first, followed by the User Group, Users, Subnet Group, EC2 Client, Security Groups, IAM Role, SNS Topic, Email Subscription, and CloudWatch Log Group.<br>- Recheck Region `ap-southeast-2` and resource statuses to ensure that no ElastiCache practice resources remain active and generate charges. | 15/12/2026 | 15/12/2026 | [Amazon ElastiCache for Valkey](https://000061.awsfcaj.com/) |
| Wednesday | - Explore Amazon CloudFront and understand its role in distributing static content through a global network of Edge Locations.<br>- Learn how CloudFront uses Edge Locations to cache content, reducing response times when users access cached resources.<br>- Explore the concepts of Origin, CloudFront Distribution, Origin Access Control (OAC), Edge Locations, and Default Root Object.<br>- **Hands-on Practice:** Deploy a static website using Amazon S3 and CloudFront according to Workshop 000094.<br>&nbsp;&nbsp;+ Access the Amazon S3 Console and select the Singapore Region, `ap-southeast-1`.<br>&nbsp;&nbsp;+ Create an S3 Bucket with the sample name `doc-example-bucket-111`, adding an appropriate suffix if the name is already taken because Bucket names must be globally unique.<br>&nbsp;&nbsp;+ Keep the Block all public access option enabled to protect the data stored in the Bucket.<br>&nbsp;&nbsp;+ Enable Bucket Versioning to retain different versions of Objects.<br>- **Static Website Creation Practice:**<br>&nbsp;&nbsp;+ Create an `index.html` file using a text editor.<br>&nbsp;&nbsp;+ Add the heading `THE FIRST CLOUD AI JOURNEY` and the introductory content `FCAJ.` to the HTML page.<br>&nbsp;&nbsp;+ Access the S3 Bucket and upload the `index.html` file using the Upload function.<br>&nbsp;&nbsp;+ Verify the Object after the upload completes successfully.<br>&nbsp;&nbsp;+ Open the HTML file and inspect page loading time using Browser Developer Tools and the Network tab.<br>- **CloudFront Distribution Creation Practice:**<br>&nbsp;&nbsp;+ Access the Amazon CloudFront Console and select Create distribution.<br>&nbsp;&nbsp;+ Select the Free Plan according to the workshop instructions.<br>&nbsp;&nbsp;+ Set the Distribution Name to `WS94-Cloudfront` and select Single website or app.<br>&nbsp;&nbsp;+ Select the previously created S3 Bucket as the Origin.<br>&nbsp;&nbsp;+ Enable Allow private S3 bucket access to CloudFront so that CloudFront can securely access the Bucket content.<br>&nbsp;&nbsp;+ Complete the Distribution creation process and configure the Default root object as `index.html`.<br>- Wait until the Distribution status changes to Deployed and access the website through the CloudFront Distribution Domain Name.<br>- **CloudFront Performance Testing:**<br>&nbsp;&nbsp;+ Compare the loading time of `index.html` through the S3 Object URL and the CloudFront Domain Name.<br>&nbsp;&nbsp;+ Use Browser Developer Tools and the Network tab to inspect response times.<br>&nbsp;&nbsp;+ Check Response Headers, especially `X-Amz-Cf-Pop`, to identify the CloudFront Point of Presence serving the request.<br>&nbsp;&nbsp;+ Explore how CloudFront serves content from Edge Locations and the benefits of caching for access performance.<br>- Understand the role of OAC in restricting S3 Bucket read access to CloudFront, allowing the stored content to remain private.<br>- Perform cleanup: Disable the CloudFront Distribution, wait until its status becomes Disabled, and then delete the Distribution; afterward, Empty and Delete the S3 Bucket in the correct order. | 16/12/2026 | 16/12/2026 | [CloudFront with S3 Bucket Origin](https://000094.awsfcaj.com/) |
| Thursday | - Explore the CloudFront architecture that uses both Amazon S3 and Amazon EC2 as Origins to distribute static content and process dynamic requests.<br>- **Environment Preparation Practice according to Workshop 000130:**<br>&nbsp;&nbsp;+ Create a VPC named `cloudfront-lab` with the IPv4 CIDR block `10.0.0.0/16`.<br>&nbsp;&nbsp;+ Configure two Availability Zones and two Public Subnets without creating Private Subnets.<br>&nbsp;&nbsp;+ Do not create NAT Gateways or VPC Endpoints, following the workshop configuration.<br>&nbsp;&nbsp;+ Enable DNS Hostnames and DNS Resolution in the VPC.<br>- **EC2 Origin Deployment Practice:**<br>&nbsp;&nbsp;+ Create an EC2 Instance named `CloudFront-Server` using Amazon Linux and Instance Type `t3.micro`.<br>&nbsp;&nbsp;+ Create a Key Pair named `cloudfront-lab` for SSH access.<br>&nbsp;&nbsp;+ Select a Public Subnet and enable Auto-assign Public IP.<br>&nbsp;&nbsp;+ Create a Security Group named `cloudfront-sg` and configure the required application access permissions.<br>&nbsp;&nbsp;+ Use User Data to automatically install Node.js 24, npm, PM2, and Express.<br>&nbsp;&nbsp;+ Create a sample API application running on TCP Port 80 that returns timestamp information and HTTP Request Headers.<br>&nbsp;&nbsp;+ Use PM2 to manage the application process and keep it running after the server restarts.<br>- **S3 Origin Creation Practice:**<br>&nbsp;&nbsp;+ Create an S3 Bucket using Account Regional Namespace and a name with the `cloudfront-lab` prefix.<br>&nbsp;&nbsp;+ Keep Block all public access enabled to maintain the Bucket's private status.<br>&nbsp;&nbsp;+ Create and upload the static website content `index.html` to the S3 Bucket.<br>- **CloudFront Distribution Creation Practice:**<br>&nbsp;&nbsp;+ Access the CloudFront Console and create a Distribution using the S3 Bucket as the initial Origin.<br>&nbsp;&nbsp;+ Configure private access to S3 through Origin Access Control (OAC).<br>&nbsp;&nbsp;+ Set the Default root object to `index.html`.<br>&nbsp;&nbsp;+ Wait for the Distribution deployment to complete and verify website accessibility through the assigned Domain Name.<br>- **Adding an EC2 Origin:**<br>&nbsp;&nbsp;+ Add the EC2 Instance as the second Origin using the Instance's Public DNS Name.<br>&nbsp;&nbsp;+ Select HTTP Only for the connection between CloudFront and the EC2 Origin.<br>&nbsp;&nbsp;+ Set the Keep-alive timeout to 60 seconds.<br>- **Creating a Cache Behavior for the API:**<br>&nbsp;&nbsp;+ Create a Behavior with the Path Pattern `/api*` and select the EC2 Origin.<br>&nbsp;&nbsp;+ Set Viewer Protocol Policy to Redirect HTTP to HTTPS.<br>&nbsp;&nbsp;+ Allow the HTTP Methods GET, HEAD, OPTIONS, PUT, POST, PATCH, and DELETE according to the workshop instructions.<br>&nbsp;&nbsp;+ Select `CachingDisabled` as the Cache Policy to prevent dynamic API content from being cached.<br>&nbsp;&nbsp;+ Select `AllViewer` as the Origin Request Policy to forward Headers, Cookies, and Query Strings to the Origin.<br>- **Application Testing Practice:**<br>&nbsp;&nbsp;+ Use MobaXterm to establish an SSH connection to the EC2 Instance with the `ec2-user` account and `.pem` Private Key.<br>&nbsp;&nbsp;+ Use `nslookup` to check DNS resolution for the CloudFront Distribution Domain Name.<br>&nbsp;&nbsp;+ Access the CloudFront Domain Name to verify the website content.<br>&nbsp;&nbsp;+ Access the `/api` path to check whether requests are forwarded to the EC2 Origin.<br>&nbsp;&nbsp;+ Inspect Response Headers such as `X-Amz-Cf-Id`, `X-Amz-Cf-Pop`, `Via`, and `X-Cache` to identify request routing and caching status. | 17/12/2026 | 17/12/2026 | [AWS CloudFront Workshop](https://000130.awsfcaj.com/) |
| Friday | - Explore and practice advanced Amazon CloudFront features to improve content delivery, error handling, and application availability.<br>- **Distribution Invalidation Practice:**<br>&nbsp;&nbsp;+ Access the CloudFront Distribution and open the Invalidations tab.<br>&nbsp;&nbsp;+ Create an Invalidation for the Object Path `/` to remove the cached copy of the Default Root Object `index.html` from Edge Locations.<br>&nbsp;&nbsp;+ Revisit the website and inspect the `X-Cache` Response Header to verify that the first request returns `Miss from cloudfront` and subsequent requests may return `Hit from cloudfront`.<br>&nbsp;&nbsp;+ Explore use cases for Invalidation when Origin content changes but the Object URL remains the same.<br>- **Custom Error Pages Practice:**<br>&nbsp;&nbsp;+ Create an `error.html` file and upload it to the S3 Bucket.<br>&nbsp;&nbsp;+ Access the CloudFront Distribution and configure a Custom Error Response for HTTP 403 errors.<br>&nbsp;&nbsp;+ Set the Error Caching Minimum TTL to 60 seconds, Response Page Path to `/error.html`, and HTTP Response Code to 200.<br>&nbsp;&nbsp;+ Create an additional Custom Error Response configuration for HTTP 504 with an Error Caching Minimum TTL of 5 seconds.<br>&nbsp;&nbsp;+ Test the website by accessing a non-existent path and verify that the custom error page is displayed.<br>- **Origin Groups and Origin Failover Practice:**<br>&nbsp;&nbsp;+ Create a second S3 Bucket in another Region, such as US East (N. Virginia), `us-east-1`.<br>&nbsp;&nbsp;+ Create a file named `secondary-index.html` and upload it to the Secondary S3 Bucket.<br>&nbsp;&nbsp;+ Add the Secondary Bucket to the CloudFront Distribution as a new Origin.<br>&nbsp;&nbsp;+ Configure the Bucket Policy to allow CloudFront to access the Secondary Bucket through OAC.<br>&nbsp;&nbsp;+ Create an Origin Group named `OriginGroup-CloudFrontLab` with a Primary Origin and a Secondary Origin.<br>&nbsp;&nbsp;+ Configure the Failover Criteria with HTTP Status Codes 403 Forbidden and 404 Not Found.<br>&nbsp;&nbsp;+ Update the Default Cache Behavior to use the newly created Origin Group.<br>&nbsp;&nbsp;+ Test Failover by requesting a file that exists only in the Secondary Bucket and observing the returned content.<br>- **Response Headers Policy Practice:**<br>&nbsp;&nbsp;+ Access the Default Cache Behavior and edit its configuration.<br>&nbsp;&nbsp;+ Select the AWS Managed Response Headers Policy `SecurityHeadersPolicy`.<br>&nbsp;&nbsp;+ Inspect the added Security Headers, including `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection`, and `Referrer-Policy`.<br>- **Creating a Cache Behavior for Lambda@Edge:**<br>&nbsp;&nbsp;+ Create a Behavior with the Path Pattern `/serverless` and select the EC2 Origin.<br>&nbsp;&nbsp;+ Configure the Cache Policy as `CachingDisabled`.<br>&nbsp;&nbsp;+ Select `AllViewer` as the Origin Request Policy to forward Request Headers to Lambda@Edge.<br>- **Lambda@Edge Function Creation Practice:**<br>&nbsp;&nbsp;+ Switch the AWS Region to US East (N. Virginia), `us-east-1`, before creating the Function.<br>&nbsp;&nbsp;+ Create a Lambda Event Function named `LambdaEdgeImmersionDayLabFunction` using the Node.js Runtime according to the workshop instructions.<br>&nbsp;&nbsp;+ Configure the Execution Role and update its Trust Relationship to allow both `lambda.amazonaws.com` and `edgelambda.amazonaws.com` to assume the Role.<br>&nbsp;&nbsp;+ Create a Test Event named `TestEvent` with simulated CloudFront Request data.<br>&nbsp;&nbsp;+ Write code to read Viewer Request Headers and generate an HTML Response displaying the Host and User-Agent information.<br>&nbsp;&nbsp;+ Test the Function and verify the HTTP 200 result and returned HTML content.<br>&nbsp;&nbsp;+ Extend the response content to generate an HTML table displaying the Request Headers.<br>&nbsp;&nbsp;+ Publish the Function as a numbered version, such as Version 1, instead of using `$LATEST`.<br>- **Deploying Lambda@Edge to CloudFront:**<br>&nbsp;&nbsp;+ Add a CloudFront Trigger to the Lambda Function.<br>&nbsp;&nbsp;+ Select the previously created Distribution and the `/serverless` Cache Behavior.<br>&nbsp;&nbsp;+ Select `Origin request` as the CloudFront Event and leave Include body unchecked.<br>&nbsp;&nbsp;+ Monitor the deployment process as the Function is replicated to Edge Locations.<br>&nbsp;&nbsp;+ Access the `/serverless` path through the CloudFront Domain Name to verify the HTML content generated by Lambda@Edge.<br>&nbsp;&nbsp;+ Inspect Function Logs and Request Event information to support analysis and troubleshooting.<br>- **CloudFront Resource Cleanup Practice:**<br>&nbsp;&nbsp;+ Remove the Lambda@Edge association from the `/serverless` Cache Behavior and wait for the Distribution update to complete.<br>&nbsp;&nbsp;+ Disable the CloudFront Distribution, wait until the update process completes, and then delete the Distribution.<br>&nbsp;&nbsp;+ Switch the Region to `us-east-1` to delete the Lambda@Edge Function after its Edge Replicas have been removed.<br>&nbsp;&nbsp;+ Delete the IAM Execution Role and CloudWatch Log Groups created during the exercises when they are no longer needed.<br>&nbsp;&nbsp;+ Empty and Delete the Primary S3 Bucket and Secondary S3 Bucket.<br>&nbsp;&nbsp;+ Terminate the `CloudFront-Server` EC2 Instance.<br>&nbsp;&nbsp;+ Delete the `cloudfront-lab` Key Pair and `cloudfront-sg` Security Group after the EC2 Instance has been terminated.<br>&nbsp;&nbsp;+ Delete the `cloudfront-lab-vpc` VPC after all dependent resources have been handled.<br>- Verify the resource status after cleanup to ensure that the CloudFront Distribution has been deleted, the Buckets no longer contain data, and EC2, IAM, and Lambda@Edge resources are no longer active or generating unnecessary charges. | 18/12/2026 | 18/12/2026 | [AWS CloudFront Workshop](https://000130.awsfcaj.com/) |

### Week 12 Achievements:

- Continued strengthening knowledge of Amazon ElastiCache for Valkey, particularly Cluster Mode Enabled, Serverless Cache, RBAC, and Python SDK integration with Valkey.

- Understood how data is distributed in Cluster Mode Enabled:
  - Data is distributed across multiple Shards.
  - Each Key is mapped to one of 16,384 Hash Slots.
  - Hash Slots are distributed across the Shards in the Cluster.
  - Storage and processing capacity can be increased by adding Shards instead of only upgrading Node Types.

- Gained hands-on experience creating the `fcj-cluster-enabled` Cluster using Valkey 9.1 and Node Type `cache.t4g.micro`, with the following configuration:
  - Two Shards.
  - One Primary Node and one Replica Node per Shard.
  - Multi-AZ enabled.
  - `fcj-subnet-group` Subnet Group.
  - Security Group, data encryption, SNS Notifications, and CloudWatch Slow Logs configured.

- Understood how Hash Slots are distributed across Shards:
  - The first Shard manages Slots 0 to 8191.
  - The second Shard manages Slots 8192 to 16383.

- Gained practical experience connecting to Cluster Mode Enabled through `valkey-cli`, using the Configuration Endpoint, the Cluster Mode `-c` option, and TLS to write and retrieve data.

- Learned how to use `CLUSTER INFO` to check the Cluster status, where `cluster_state:ok` indicates that the Cluster is operating normally and `cluster_size` represents the number of Shards.

- Understood the `MOVED` error that occurs when connecting to Cluster Mode Enabled through a Client that does not support Cluster Mode, recognizing the importance of using compatible Clients such as `valkey-cli -c` or `RedisCluster` in redis-py.

- Distinguished between Node-based Clusters and Serverless Cache:
  - **Node-based Cluster:** Requires selecting Node Types, the number of Shards, and Replicas; scalability is achieved by adding Nodes or Shards.
  - **Serverless Cache:** Does not require direct configuration of Node Types, Shards, or Replicas; it automatically adjusts according to data volume and request traffic.
  - Serverless Cache operates across multiple Availability Zones and uses TLS.
  - Serverless Cache pricing is based on data storage capacity and ECPUs.

- Gained hands-on experience creating ElastiCache Serverless named `fcj-serverless`, using Valkey and configuring three Subnets across the Availability Zones `ap-southeast-2a`, `ap-southeast-2b`, and `ap-southeast-2c`.

- Gained practical experience connecting to and testing Serverless Cache using `valkey-cli` with the `-c` and `--tls` options, and using `PING`, `SET`, and `GET` to verify connectivity and functionality.

- Understood the role of Automatic Failover in maintaining ElastiCache Cluster availability.

- Gained hands-on experience testing Failover on the `fcj-cluster-disabled` Cluster:
  - Identifying the Primary Node in the Nodes tab.
  - Triggering Failover primary.
  - Monitoring the process in which the Replica Node is promoted to become the new Primary.
  - Checking Failover events through Amazon SNS and ElastiCache Events.
  - Understanding that the Primary Endpoint remains unchanged after Failover while DNS is updated to point to the new Primary Node.

- Understood the role of Slow Logs in monitoring Valkey commands with long execution times and identifying operations that may affect application performance.

- Gained practical experience using `SLOWLOG GET` to inspect recorded commands and reviewing detailed log data in the CloudWatch Log Group `/elasticache/fcj-slow-log`.

- Understood the default Valkey Slow Log behavior in which commands exceeding 10,000 microseconds (10 milliseconds) are recorded according to the workshop configuration.

- Learned the role of Role-Based Access Control (RBAC) in managing ElastiCache access permissions, including:
  - Creating Users with separate credentials.
  - Configuring Access Strings to restrict or allow access to Keys and Commands.
  - Grouping Users into User Groups.
  - Associating User Groups with Clusters for centralized access management.

- Gained hands-on experience creating the `fcj-default-user` User, the `fcj-app-user` User, and the `fcj-user-group` User Group using boto3.

- Understood how to create the `fcj-cluster-rbac` Cluster using Python SDK, integrate the User Group, enable TLS, and encrypt data at rest.

- Gained practical experience verifying RBAC using `valkey-cli`, distinguishing access behavior before authentication and after logging in with `fcj-app-user`, and using `ACL WHOAMI` to identify the connected User.

- Gained hands-on experience integrating Python with Amazon ElastiCache through boto3 and redis-py:
  - Used `redis.Redis` to connect to Cluster Mode Disabled.
  - Used `redis.RedisCluster` to connect to Cluster Mode Enabled.
  - Used TLS and RBAC credentials when connecting.
  - Retrieved the required Endpoints through AWS CLI.

- Gained practical experience performing data read and write operations with Valkey:
  - **Strings:** Used `SET`, `GET`, TTL, and `INCR` to store data, configure expiration times, and manage counters.
  - **Hashes:** Used `HSET`, `HGETALL`, `HGET`, and `HKEYS` to manage multiple Field–Value pairs within a single Key.
  - **Publish/Subscribe:** Understood the Publisher model, in which messages are sent to a Channel and received by Subscribers in real time.
  - **Streams:** Learned how to write event data, create Consumer Groups, use multiple Workers to process messages, and use `XACK` to acknowledge processed data.

- Distinguished between Pub/Sub and Streams:
  - Pub/Sub is suitable for real-time message delivery and does not retain messages for Subscribers who connect later.
  - Streams persist messages as event records, allowing data to be processed later and supporting Consumer Groups.

- Gained hands-on experience creating a CloudFront Distribution using Amazon S3 as the Origin to deploy a static website.

- Understood how to protect S3 content through Block all public access and Origin Access Control (OAC), allowing CloudFront to access Bucket content without making the Bucket public.

- Gained practical experience creating the S3 Bucket `doc-example-bucket-111` in the Singapore Region, `ap-southeast-1`, enabling Bucket Versioning, and uploading the `index.html` file as static website content.

- Learned how to create a CloudFront Distribution using the Single website or app configuration, selecting an S3 Bucket as the Origin and setting the Default root object to `index.html`.

- Learned how to test the website through the CloudFront Distribution Domain Name and inspect content loading performance using Browser Developer Tools and the Network tab.

- Understood the role of CloudFront Edge Locations in distributing content to users and learned how to use the `X-Amz-Cf-Pop` Response Header to identify the Point of Presence handling a request.

- Gained experience comparing content loading times through the S3 Object URL and CloudFront Domain Name, understanding the benefits of Caching and Edge Delivery for user experience.

- Understood the CloudFront architecture using multiple Origins to serve both static and dynamic content:
  - Amazon S3 is used to store static website files.
  - Amazon EC2 is used as a Custom Origin running a Node.js and Express application.
  - CloudFront Distribution acts as the entry point for incoming requests and routes them to the appropriate Origins.

- Gained hands-on experience building the `cloudfront-lab` VPC with CIDR `10.0.0.0/16`, two Availability Zones, and two Public Subnets for the EC2 Origin.

- Gained experience deploying the `CloudFront-Server` EC2 Instance using Amazon Linux, Instance Type `t3.micro`, Key Pair `cloudfront-lab`, and Security Group `cloudfront-sg`.

- Understood how to use User Data to automate the application server initialization process, including installing Node.js 24, npm, PM2, and Express, and launching an API application on the EC2 Instance.

- Gained experience creating an S3 Origin in a private state by keeping Block all public access enabled and configuring CloudFront access through the Distribution.

- Gained practical experience creating a CloudFront Distribution using S3 as the initial Origin and subsequently adding EC2 as a second Origin through the EC2 Instance's Public DNS Name.

- Understood how to create a Cache Behavior with the Path Pattern `/api*`, route requests to the EC2 Origin, and configure:
  - Viewer Protocol Policy as Redirect HTTP to HTTPS.
  - Allowed HTTP Methods as GET, HEAD, OPTIONS, PUT, POST, PATCH, and DELETE.
  - Cache Policy as `CachingDisabled`.
  - Origin Request Policy as `AllViewer`.

- Understood why dynamic API responses should not be cached and learned the role of the `AllViewer` Origin Request Policy in forwarding Headers, Cookies, and Query Strings from the Viewer to the Origin.

- Gained practical experience testing CloudFront Distribution operations using MobaXterm, SSH, `nslookup`, and a web browser, while inspecting the following Response Headers:
  - `X-Amz-Cf-Id`: Identifies a request assigned by CloudFront.
  - `X-Amz-Cf-Pop`: Identifies the Edge Location serving the request.
  - `Via`: Indicates that the request passed through CloudFront.
  - `X-Cache`: Indicates whether the response was served from Cache or retrieved from the Origin.

- Understood the differences between Cache Hit and Cache Miss, in which static content requests can be served from Edge Cache, while `/api` requests are always forwarded to the EC2 Origin because of the CachingDisabled configuration.

- Gained practical experience using Distribution Invalidation to remove cached content from Edge Locations when Origin data changes but the URL remains unchanged.

- Learned how to configure Custom Error Pages in CloudFront, including:
  - Creating the `error.html` file and uploading it to the S3 Bucket.
  - Configuring a Custom Error Response for HTTP 403 with an Error Caching Minimum TTL of 60 seconds.
  - Configuring a Custom Error Response for HTTP 504 with an Error Caching Minimum TTL of 5 seconds.
  - Setting the Response Page Path to `/error.html` and the HTTP Response Code to 200 to display a custom error page.

- Understood how Origin Groups and Origin Failover work in CloudFront, including:
  - The Primary Origin is prioritized when serving requests.
  - The Secondary Origin is used when the Primary Origin returns HTTP Status Codes that match the configured Failover Criteria or encounters a connection failure.
  - CloudFront can forward requests to the Secondary Origin when the Primary Origin returns 403 or 404 according to the workshop configuration.

- Gained practical experience creating a Secondary S3 Bucket in another Region, adding it as the second Origin, configuring its Bucket Policy for OAC, and creating the `OriginGroup-CloudFrontLab` Origin Group with 403 Forbidden and 404 Not Found as the Failover Criteria.

- Gained practical experience testing Origin Failover by requesting a file that exists only in the Secondary S3 Bucket and verifying that CloudFront can forward the request to the Secondary Origin.

- Understood the role of Response Headers Policies in adding Security Headers to CloudFront responses without modifying Origin source code or writing custom Functions.

- Gained practical experience configuring the AWS Managed Response Headers Policy `SecurityHeadersPolicy` and exploring Headers such as `Strict-Transport-Security`, `X-Content-Type-Options`, `X-Frame-Options`, `X-XSS-Protection`, and `Referrer-Policy`.

- Understood how to create a Cache Behavior with the Path Pattern `/serverless`, select the EC2 Origin, disable caching, and forward all Viewer Headers to support Lambda@Edge integration.

- Understood the role of Lambda@Edge in executing code at Edge Locations to process requests or generate dynamic responses.

- Gained hands-on experience creating the Lambda Function `LambdaEdgeImmersionDayLabFunction` in the US East (N. Virginia) Region, `us-east-1`, according to the Lambda@Edge deployment requirements.

- Understood the Lambda@Edge configuration process:
  - Creating a Lambda Function using the Node.js Runtime.
  - Configuring the Execution Role.
  - Adding `edgelambda.amazonaws.com` to the Trust Relationship alongside `lambda.amazonaws.com`.
  - Creating a Test Event that simulates a CloudFront Request.
  - Reading Viewer Request Headers such as Host and User-Agent.
  - Generating an HTML Response containing Request information.
  - Verifying the returned result through Function testing.

- Gained practical experience deploying a Function through a CloudFront Trigger, using the `/serverless` Cache Behavior and the `Origin request` CloudFront Event.

- Understood that Lambda@Edge must use a published version instead of `$LATEST`, and recognized that source code changes after publishing require a new version to be created for deployment to CloudFront.

- Gained practical experience checking Function Replicas across Edge Locations and monitoring the Distribution deployment status before testing the `/serverless` path.

- Learned how to inspect Function Logs and CloudFront Request Event information to support activity analysis and troubleshooting during Lambda@Edge execution.

- Recognized the importance of cleaning up AWS resources after completing hands-on exercises, particularly CloudFront Distributions, Lambda@Edge, S3 Buckets, EC2 Instances, and related resources.

- Gained practical experience performing resource cleanup in the correct dependency order, including removing Lambda@Edge associations, disabling Distributions, deleting Distributions, deleting Lambda Functions and Execution Roles, emptying and deleting S3 Buckets, terminating EC2 Instances, and deleting Key Pairs, Security Groups, and VPCs.

- Understood that Lambda@Edge Replicas require time to be removed from Edge Locations after being disassociated from a Distribution. Therefore, a Function may not be immediately deletable, and its status should be checked again after the replication cleanup process has completed.

- Understood the importance of checking AWS Regions when managing resources, specifically:
  - Using `ap-southeast-2` (Sydney) for the Amazon ElastiCache for Valkey workshop.
  - Using `ap-southeast-1` (Singapore) for the CloudFront with S3 Bucket Origin workshop.
  - Using `us-east-1` (N. Virginia) to create and manage Lambda@Edge Functions.