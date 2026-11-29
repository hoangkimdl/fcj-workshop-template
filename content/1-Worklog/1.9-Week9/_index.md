---
title: "Week 9 Worklog"
date: 2026-11-23
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:

- Explore Amazon EC2 Auto Scaling and understand its role in automatically adjusting the number of EC2 Instances based on application demand, helping maintain availability, scalability, and cost efficiency.
- Understand the architecture for deploying the FCAJ Management application using Amazon EC2 Auto Scaling Group and Elastic Load Balancing, including VPC, Public Subnets, Private Subnets, Availability Zones, EC2, Amazon RDS, Launch Template, Target Group, and Application Load Balancer.
- Learn about the scaling methods available in Auto Scaling Groups, including Manual Scaling, Scheduled Scaling, Dynamic Scaling, and Predictive Scaling.
- Gain hands-on experience in preparing network infrastructure, deploying EC2 Instances, configuring Amazon RDS databases, deploying a web application, and creating an Auto Scaling Group integrated with an Application Load Balancer.
- Explore Amazon CloudWatch and understand its role in monitoring AWS resources, collecting metrics, managing logs, configuring alarms, and building dashboards for system monitoring.
- Gain practical experience using CloudWatch Metrics, CloudWatch Logs, CloudWatch Logs Insights, Metric Filters, CloudWatch Alarms, and CloudWatch Dashboards to monitor performance and detect application issues.
- Understand how to integrate Amazon CloudWatch with Amazon SNS to send email notifications when system errors occur or monitoring thresholds are exceeded.
- Understand the procedures for checking and evaluating system performance after deployment, as well as cleaning up AWS resources created for practice to avoid unexpected charges.

### Tasks to be completed this week:

| Day | Tasks | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Monday | - Explore Amazon EC2 Auto Scaling and understand the benefits of automatically adjusting the number of EC2 Instances based on application demand.<br>- Learn about the scaling methods available in Amazon EC2 Auto Scaling:<br>&nbsp;&nbsp;+ Manual Scaling: Manually adjust the number of EC2 Instances in an Auto Scaling Group.<br>&nbsp;&nbsp;+ Scheduled Scaling: Automatically adjust the number of Instances according to a predefined schedule.<br>&nbsp;&nbsp;+ Dynamic Scaling: Automatically adjust capacity based on real-time metrics collected by Amazon CloudWatch.<br>&nbsp;&nbsp;+ Predictive Scaling: Analyze historical load data to forecast future resource requirements.<br>- Learn about the role of Launch Templates in storing the configuration required to launch EC2 Instances, including AMI, Instance Type, Key Pair, Network Settings, and Security Groups.<br>- Explore Elastic Load Balancing and Target Groups, including how they distribute incoming traffic across multiple EC2 Instances, perform health checks, and route requests to healthy instances.<br>- **Hands-on Practice:** Prepare the network infrastructure for deploying an application with an Auto Scaling Group.<br>&nbsp;&nbsp;+ Access the AWS Management Console and open the Amazon VPC service.<br>&nbsp;&nbsp;+ Create a VPC named `AutoScaling-Lab` with the IPv4 CIDR block `10.0.0.0/16`.<br>&nbsp;&nbsp;+ Configure two Availability Zones, two Public Subnets, and two Private Subnets.<br>&nbsp;&nbsp;+ Do not create a NAT Gateway in the practice environment to minimize costs.<br>&nbsp;&nbsp;+ Enable automatic Public IPv4 Address assignment for the Public Subnets.<br>- Launch an EC2 Instance as the base environment for deploying the application and create an Amazon Machine Image (AMI) to be used in the Launch Template configuration.<br>- Review the VPC, Subnets, and network configuration after completing the setup. | 23/11/2026 | 23/11/2026 | [Deploying FCAJ Management with Auto Scaling Group](https://000006.awsfcaj.com/) |
| Tuesday | - Explore how to use Amazon RDS to deploy the database for the FCAJ Management application.<br>- Understand the role of a DB Subnet Group in specifying the Subnets used by an RDS Database Instance within a VPC.<br>- **Hands-on Practice:** Create a DB Subnet Group through the Amazon RDS service.<br>&nbsp;&nbsp;+ Access Aurora and RDS through the AWS Management Console.<br>&nbsp;&nbsp;+ Create a DB Subnet Group named `fcaj-subnet-group`.<br>&nbsp;&nbsp;+ Select the previously created `AutoScaling-Lab` VPC.<br>&nbsp;&nbsp;+ Configure two Availability Zones and select two Private Subnets for database deployment.<br>- Practice creating an RDS Database Instance and checking its connection configuration with the application environment.<br>- Use MobaXterm to establish an SSH connection to the EC2 Instance through its Public IPv4 Address, using the `ec2-user` account, port 22, and the corresponding Private Key.<br>- Practice preparing and setting up the application's database through a connection to the EC2 Instance.<br>- Deploy the Web Server on the EC2 Instance by:<br>&nbsp;&nbsp;+ Installing Node Version Manager (nvm).<br>&nbsp;&nbsp;+ Configuring the nvm environment in the Terminal.<br>&nbsp;&nbsp;+ Installing Node.js version 24.<br>&nbsp;&nbsp;+ Cloning the application source code from the repository provided in the workshop.<br>&nbsp;&nbsp;+ Initializing and preparing the Node.js project environment using npm.<br>- Explore the historical data requirements for Predictive Scaling, including the need for more than two days of data to forecast resource demand for upcoming days.<br>- Practice preparing metrics data using the script provided in the workshop to simulate an environment with historical data for Predictive Scaling. | 24/11/2026 | 24/11/2026 | [Deploying FCAJ Management with Auto Scaling Group](https://000006.awsfcaj.com/) |
| Wednesday | - Explore Amazon Machine Images (AMIs) and understand their role in storing the operating system, application, and configuration state of an EC2 Instance.<br>- **Hands-on Practice:** Create a Launch Template using the AMI of the EC2 Instance that was previously prepared with the application deployed.<br>&nbsp;&nbsp;+ Access the EC2 Console and select the option to create a Launch Template.<br>&nbsp;&nbsp;+ Configure the AMI, Instance Type, Key Pair, Network Settings, and Security Groups.<br>&nbsp;&nbsp;+ Review the Launch Template configuration to ensure that EC2 Instances launched by the Auto Scaling Group have a consistent environment.<br>- Explore Elastic Load Balancing and how to use an Application Load Balancer to distribute application traffic across multiple EC2 Instances.<br>- **Hands-on Practice:** Configure a Target Group and an Application Load Balancer.<br>&nbsp;&nbsp;+ Create a Target Group to manage the EC2 Instances receiving incoming traffic.<br>&nbsp;&nbsp;+ Configure Health Check settings to monitor the status of the Targets.<br>&nbsp;&nbsp;+ Create an Application Load Balancer and configure the required network settings.<br>&nbsp;&nbsp;+ Verify the connection between the Load Balancer and the Target Group.<br>- Access the Application Load Balancer's DNS Name to verify that the application is accessible through the Load Balancer.<br>- **Hands-on Practice:** Create an Auto Scaling Group based on the configured Launch Template.<br>&nbsp;&nbsp;+ Set up the Auto Scaling Group and select the corresponding Launch Template.<br>&nbsp;&nbsp;+ Configure the VPC, Availability Zones, and Subnets used by the Auto Scaling Group.<br>&nbsp;&nbsp;+ Set the group's capacity parameters, including Minimum Capacity, Desired Capacity, and Maximum Capacity.<br>&nbsp;&nbsp;+ Connect the Auto Scaling Group to the Application Load Balancer's Target Group.<br>&nbsp;&nbsp;+ Verify the EC2 Instance launch status and confirm that the Instances are registered with the Target Group.<br>- Test the application through the Application Load Balancer after completing the Auto Scaling Group configuration. | 25/11/2026 | 25/11/2026 | [Deploying FCAJ Management with Auto Scaling Group](https://000006.awsfcaj.com/) |
| Thursday | - Explore and practice the resource scaling methods available in Amazon EC2 Auto Scaling Groups.<br>- **Manual Scaling Practice:**<br>&nbsp;&nbsp;+ Manually adjust the Desired Capacity of the Auto Scaling Group to increase or decrease the number of EC2 Instances.<br>&nbsp;&nbsp;+ Use a load-testing tool to generate traffic to the application through the Application Load Balancer's DNS Name.<br>&nbsp;&nbsp;+ Monitor successful and failed requests, processing speed, and error rates during load testing.<br>&nbsp;&nbsp;+ Observe the CPU Utilization, Network In, Network Out, Network Packets In, and Network Packets Out metrics of EC2 Instances.<br>&nbsp;&nbsp;+ Adjust the Auto Scaling Group capacity to observe the Instance launch and termination processes.<br>- **Scheduled Scaling Practice:**<br>&nbsp;&nbsp;+ Create a Scheduled Action in the Automatic Scaling tab of the Auto Scaling Group.<br>&nbsp;&nbsp;+ Configure Desired Capacity, Minimum Capacity, Maximum Capacity, execution time, and time zone.<br>&nbsp;&nbsp;+ Monitor the Activity tab to verify Scheduled Action execution and Instance launches according to the configured schedule.<br>&nbsp;&nbsp;+ Observe CPU Utilization metrics to evaluate the impact of resource scaling.<br>- **Dynamic Scaling Practice:**<br>&nbsp;&nbsp;+ Create a Dynamic Scaling Policy using the Target Tracking Scaling method.<br>&nbsp;&nbsp;+ Select the Application Load Balancer Request Count Per Target metric to monitor the number of requests handled by each Target.<br>&nbsp;&nbsp;+ Set the Target Value to 500 requests and Instance Warmup to 60 seconds, following the workshop configuration.<br>&nbsp;&nbsp;+ Run load tests and monitor Scale Out and Scale In activities in the Auto Scaling Group's Activity tab.<br>- **Predictive Scaling Practice:**<br>&nbsp;&nbsp;+ Explore how to create a Predictive Scaling Policy based on historical load and resource utilization data.<br>&nbsp;&nbsp;+ Review the prepared metrics data and examine Predictive Scaling forecast metrics.<br>&nbsp;&nbsp;+ Observe how the system forecasts resource demand and determines when EC2 Instances should be launched or terminated.<br>- Compare the characteristics, operating mechanisms, and use cases of Manual Scaling, Scheduled Scaling, Dynamic Scaling, and Predictive Scaling.<br>- Review resource scaling activities, Instance statuses, and the Application Load Balancer's traffic distribution.<br>- Clean up the Auto Scaling Group workshop resources after completing the exercises to avoid unnecessary charges. | 26/11/2026 | 26/11/2026 | [Deploying FCAJ Management with Auto Scaling Group](https://000006.awsfcaj.com/) |
| Friday | - Explore Amazon CloudWatch and understand its role in monitoring, observing, and tracking the activities of AWS resources and applications.<br>- Learn about the main CloudWatch components, including:<br>&nbsp;&nbsp;+ CloudWatch Metrics: Collects and displays performance metrics of AWS resources over time.<br>&nbsp;&nbsp;+ CloudWatch Agent: Collects additional metrics such as Memory, Disk, Process, and log files from servers.<br>&nbsp;&nbsp;+ CloudWatch Logs: Centralizes the storage and management of system and application logs.<br>&nbsp;&nbsp;+ CloudWatch Logs Insights: Queries, analyzes, and searches log data.<br>&nbsp;&nbsp;+ CloudWatch Alarms: Monitors metrics and triggers alerts when configured conditions are met.<br>&nbsp;&nbsp;+ CloudWatch Dashboards: Combines charts and alarms into a centralized monitoring interface.<br>- **Hands-on Practice:** Prepare the Amazon CloudWatch environment using AWS CloudFormation.<br>&nbsp;&nbsp;+ Download the CloudFormation Template `fcj-cloudwatch-workshop.yaml` provided in the workshop.<br>&nbsp;&nbsp;+ Access the CloudFormation Console and create a new stack by uploading the prepared template.<br>&nbsp;&nbsp;+ Configure the stack name as `FCJ-CloudWatch-Workshop` and review the deployment parameters according to the instructions.<br>&nbsp;&nbsp;+ Initialize the practice environment, which includes three EC2 Instances and the CloudWatch Agent for collecting metrics and logs.<br>- **CloudWatch Metrics Practice:**<br>&nbsp;&nbsp;+ Access the CloudWatch Console and observe EC2 Instance metrics.<br>&nbsp;&nbsp;+ Explore the metrics collected under the `CWAgent` namespace.<br>&nbsp;&nbsp;+ Use Search Expressions to find and display multiple relevant metrics on the same chart.<br>&nbsp;&nbsp;+ Use Math Expressions to calculate and organize metrics data, such as selecting the Top 10 metrics based on their total values.<br>&nbsp;&nbsp;+ Explore Dynamic Labels to create more readable labels for data series in charts.<br>- **CloudWatch Logs Practice:**<br>&nbsp;&nbsp;+ Access Log Management and explore Log Groups and Log Streams.<br>&nbsp;&nbsp;+ Review the collected logs in the log group `/fcj/cloudwatch-workshop/var/log/messages`.<br>&nbsp;&nbsp;+ Run the sample application on an EC2 Instance to generate log data for the exercises.<br>&nbsp;&nbsp;+ Use CloudWatch Logs Insights to query, search, and analyze log contents.<br>&nbsp;&nbsp;+ Create a Metric Filter to filter log entries containing `python-app` and `ERROR`, then convert the matching event count into a CloudWatch Metric.<br>- **CloudWatch Alarms and SNS Practice:**<br>&nbsp;&nbsp;+ Create a CloudWatch Alarm based on the `PythonAppErrorCount` metric.<br>&nbsp;&nbsp;+ Configure the alarm condition to trigger when the application generates more than five errors within one minute.<br>&nbsp;&nbsp;+ Configure Amazon SNS to send email notifications when the CloudWatch Alarm enters the In alarm state.<br>&nbsp;&nbsp;+ Verify the Alarm operation and email notification delivery when the configured alarm condition is met.<br>- **CloudWatch Dashboards Practice:**<br>&nbsp;&nbsp;+ Create a new dashboard named `FCJ-CloudWatch-Workshop`.<br>&nbsp;&nbsp;+ Add CloudWatch Alarms and monitoring charts to the dashboard.<br>&nbsp;&nbsp;+ Review how monitoring information can be consolidated into a single interface.<br>- Clean up the practice environment by deleting the Dashboard, Alarm, SNS Topic, and CloudFormation Stack according to the recommended sequence.<br>- Verify the created resources to minimize additional costs after completing the workshop. | 27/11/2026 | 27/11/2026 | [Amazon CloudWatch Workshop](https://000008.awsfcaj.com/) |

### Week 9 Achievements:

- Gained an overall understanding of Amazon EC2 Auto Scaling and its role in automatically adjusting the number of EC2 Instances according to application demand.

- Understood the main benefits of Auto Scaling Groups, including:
  - **High Availability:** Improves application availability by maintaining the required number of EC2 Instances and replacing failed instances according to the configured settings.
  - **Flexible Scalability:** Automatically increases or decreases the number of Instances to match resource demand.
  - **Efficient Load Distribution:** Integrates with Elastic Load Balancing to distribute incoming traffic across multiple servers.
  - **Cost Optimization:** Adjusts the number of resources according to demand, helping reduce unnecessary resource usage.
  - **Automation:** Reduces manual infrastructure management and scaling operations.

- Understood the resource scaling methods available in Amazon EC2 Auto Scaling:
  - **Manual Scaling:** Manually adjusts the number of EC2 Instances by changing the Desired Capacity of an Auto Scaling Group.
  - **Scheduled Scaling:** Automatically changes capacity according to a predefined schedule, making it suitable for applications with predictable traffic patterns.
  - **Dynamic Scaling:** Automatically adjusts the number of Instances based on real-time metrics, such as CPU Utilization, Network Traffic, or Application Load Balancer Request Count Per Target.
  - **Predictive Scaling:** Analyzes historical data to forecast future demand and helps proactively adjust resources before traffic increases.

- Understood the architecture for deploying the FCAJ Management application using AWS services, including VPC, Public Subnets, Private Subnets, Availability Zones, Amazon EC2, Amazon RDS, Launch Template, Target Group, Application Load Balancer, and Auto Scaling Group.

- Gained hands-on experience in creating and configuring a VPC for scalable application deployment, including:
  - Creating a VPC named `AutoScaling-Lab` with the IPv4 CIDR block `10.0.0.0/16`.
  - Configuring two Availability Zones.
  - Creating two Public Subnets and two Private Subnets.
  - Not using a NAT Gateway in the practice environment, following the workshop configuration.
  - Enabling automatic Public IPv4 Address assignment for the Public Subnets.

- Understood the role of Amazon RDS and DB Subnet Groups in database deployment, particularly how to select Private Subnets across multiple Availability Zones to improve availability and restrict direct access from the Internet.

- Gained practical experience connecting to EC2 Instances through SSH using MobaXterm, with a Public IPv4 Address, the `ec2-user` account, port 22, and the corresponding Private Key.

- Understood the process of preparing a Node.js application environment on an EC2 Instance, including:
  - Installing and configuring Node Version Manager (nvm).
  - Installing Node.js version 24 according to the workshop instructions.
  - Cloning the application source code from the provided repository.
  - Preparing the project environment using npm.
  - Deploying and preparing the web application for AMI creation.

- Understood the importance of historical data for Predictive Scaling and learned how to use the provided metrics preparation script to simulate an environment with sufficient data for load forecasting.

- Understood the roles of Amazon Machine Images (AMIs) and Launch Templates:
  - An AMI stores the operating system, application, and configuration state of an EC2 Instance.
  - A Launch Template stores the parameters required to launch an Instance, including AMI, Instance Type, Key Pair, Network Settings, and Security Groups.
  - Using a Launch Template helps ensure that Instances created by an Auto Scaling Group have consistent configurations.

- Gained practical knowledge and experience configuring Elastic Load Balancing, including:
  - Creating a Target Group to manage EC2 Instances receiving incoming traffic.
  - Configuring Health Checks to monitor the status of Targets.
  - Creating an Application Load Balancer to distribute incoming traffic across application servers.
  - Using the Load Balancer's DNS Name to access and test the application.

- Gained hands-on experience creating an Auto Scaling Group from a Launch Template, configuring Minimum Capacity, Desired Capacity, and Maximum Capacity, selecting the appropriate Subnets, and connecting the group to the Application Load Balancer's Target Group.

- Gained practical experience testing Auto Scaling Group operations through different resource scaling methods:
  - Practiced Manual Scaling by changing Desired Capacity and observing EC2 Instance launch and termination activities.
  - Practiced Scheduled Scaling by creating Scheduled Actions, configuring desired capacity and execution schedules, and monitoring activities through the Activity tab.
  - Practiced Dynamic Scaling by creating a Target Tracking Scaling Policy based on Application Load Balancer Request Count Per Target.
  - Practiced Dynamic Scaling with a Target Value of 500 requests and an Instance Warmup period of 60 seconds, following the workshop configuration.
  - Explored Predictive Scaling and reviewed forecast metrics based on the prepared historical data.

- Learned how to use a load-testing tool to generate traffic to an application through an Application Load Balancer, allowing observation of traffic distribution and Auto Scaling Group responses to changes in workload.

- Understood the key metrics used to monitor EC2 Instance performance during load testing, including:
  - CPU Utilization.
  - Network In.
  - Network Out.
  - Network Packets In.
  - Network Packets Out.

- Understood the role of Amazon CloudWatch in monitoring and observing AWS resource activities and applications deployed on the cloud platform.

- Learned about the main CloudWatch components:
  - **CloudWatch Metrics:** Monitors the performance metrics of AWS resources over time.
  - **CloudWatch Agent:** Collects additional metrics such as memory, disk usage, processes, and log data from servers.
  - **CloudWatch Logs:** Centralizes log storage, management, and monitoring.
  - **CloudWatch Logs Insights:** Queries and analyzes log data to identify relevant information.
  - **CloudWatch Alarms:** Monitors metrics and triggers alerts when configured conditions are met.
  - **CloudWatch Dashboards:** Combines charts and alarms into a centralized monitoring interface.

- Gained practical experience deploying an Amazon CloudWatch environment using AWS CloudFormation and the provided template, creating a CloudFormation Stack and initializing EC2 Instances for the hands-on exercises.

- Gained practical experience using CloudWatch Metrics to monitor EC2 Instance metrics, explore the `CWAgent` namespace, and observe the data collected by the CloudWatch Agent.

- Understood how to use CloudWatch metric analysis features:
  - **Search Expressions:** Search and aggregate multiple metrics that match query conditions on the same chart.
  - **Math Expressions:** Perform calculations on metrics and organize data according to specified criteria.
  - **Dynamic Labels:** Create dynamic labels to make charts and data series easier to read and monitor.

- Gained practical experience using CloudWatch Logs to review Log Groups, Log Streams, and log data collected from EC2 Instances.

- Learned how to use CloudWatch Logs Insights to query and analyze log data generated by a sample application, helping identify relevant information during monitoring and troubleshooting.

- Gained practical experience creating a Metric Filter to filter log events matching the `python-app` and `ERROR` patterns and convert the number of matching events into a CloudWatch Metric for monitoring.

- Understood how to configure CloudWatch Alarms to monitor the number of errors generated by an application, including:
  - Using the `PythonAppErrorCount` metric.
  - Configuring an alarm condition to trigger when the number of errors exceeds five within one minute.
  - Integrating Amazon SNS to send email notifications when the Alarm enters the In alarm state.

- Gained practical experience creating a CloudWatch Dashboard named `FCJ-CloudWatch-Workshop` and adding charts and Alarms to consolidate monitoring information in a single interface.

- Understood the relationship between CloudWatch Logs, Metric Filters, CloudWatch Metrics, CloudWatch Alarms, and Amazon SNS in the process of monitoring, detecting, and notifying users about application errors.

- Recognized the importance of resource management and cost control during AWS hands-on practice, including:
  - Cleaning up Auto Scaling Groups and related resources after completing the workshop.
  - Deleting manually created CloudWatch Dashboards, Alarms, and SNS Topics.
  - Deleting the CloudFormation Stack and checking for any remaining resources after completing the exercises.
  - Monitoring active EC2 Instances and other AWS services to minimize unexpected charges.