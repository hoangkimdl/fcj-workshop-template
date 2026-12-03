---
title: "Week 10 Worklog"
date: 2026-11-30
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

- Explore the Hybrid DNS architecture and understand the role of Amazon Route 53 Resolver in integrating an on-premises DNS system with DNS services on AWS.
- Understand the functions of the three main components of Route 53 Resolver, including Outbound Endpoints, Inbound Endpoints, and Resolver Rules, and how they support DNS query forwarding and resolution between the two environments.
- Gain theoretical knowledge and practical experience in building AWS network infrastructure using AWS CloudFormation, deploying AWS Managed Microsoft Active Directory, and configuring a Remote Desktop Gateway to simulate an on-premises DNS environment.
- Gain hands-on experience creating and configuring Route 53 Outbound Endpoints, Inbound Endpoints, and Resolver Rules to establish two-way DNS communication between the AWS environment and the Active Directory system.
- Explore the AWS Command Line Interface (AWS CLI), its role, and its capabilities for interacting with AWS services through command-line operations instead of relying solely on the AWS Management Console.
- Understand the installation and configuration process of AWS CLI, credential management, Default Profile configuration, and Named Profiles for accessing different AWS accounts or environments.
- Gain practical experience using AWS CLI to inspect and manage AWS resources and perform operations with Amazon S3, Amazon SNS, IAM, Amazon VPC, and Amazon EC2.
- Understand how to create and configure network infrastructure using AWS CLI, including VPCs, Subnets, Internet Gateways, and Route Tables, as well as how to deploy EC2 Instances through corresponding commands.
- Improve the ability to verify command execution results, troubleshoot common errors, and clean up resources created during hands-on practice to minimize unexpected charges.

### Tasks to be completed this week:

| Day | Tasks | Start Date | Completion Date | Reference Materials |
| --- | --- | --- | --- | --- |
| Monday | - Explore the Hybrid DNS architecture and understand the need to integrate an organization's existing on-premises DNS system with the DNS services provided by Amazon Route 53 on AWS.<br>- Explore Amazon Route 53 and its related capabilities, including public DNS domain management, Private Hosted Zones, domain name resolution, and hybrid DNS architecture.<br>- Learn about the three main components of Route 53 Resolver:<br>&nbsp;&nbsp;+ Outbound Endpoints: Allow Route 53 Resolver to forward DNS queries from AWS to external DNS systems, such as on-premises DNS servers.<br>&nbsp;&nbsp;+ Inbound Endpoints: Receive DNS queries from on-premises systems so that Route 53 Resolver can resolve domain names hosted or managed on AWS.<br>&nbsp;&nbsp;+ Route 53 Resolver Rules: Define how DNS queries for specific domains are handled and forwarded to designated DNS servers.<br>- Explore AWS Quick Start and understand the role of predefined architecture templates in deploying infrastructure on AWS.<br>- Explore AWS CloudFormation and its ability to deploy infrastructure using the Infrastructure as Code (IaC) approach through YAML or JSON templates.<br>- **Hands-on Practice:** Prepare the environment for Hybrid DNS deployment.<br>&nbsp;&nbsp;+ Access the AWS Management Console and check the AWS Region being used. Select Singapore (`ap-southeast-1`) according to the workshop instructions.<br>&nbsp;&nbsp;+ Create an EC2 Key Pair using the RSA key type and `.pem` Private Key format for authentication when connecting to Windows EC2 Instances.<br>&nbsp;&nbsp;+ Download the CloudFormation Template from the GitHub repository provided in the workshop or clone the repository to the local computer.<br>&nbsp;&nbsp;+ Access AWS CloudFormation and create a Stack by uploading the prepared template.<br>&nbsp;&nbsp;+ Review the deployment configuration and monitor the Stack creation status.<br>&nbsp;&nbsp;+ Inspect the automatically created network architecture, including the VPC, Subnets, Security Groups, and related resources.<br>- Explore how to configure Security Groups for resources in the Hybrid DNS architecture to control network traffic and allow the connections required by the workshop.<br>- Verify the status of the network resources after the CloudFormation Stack has been successfully created. | 30/11/2026 | 30/11/2026 | [Set up Hybrid DNS with Route 53 Resolver](https://000010.awsfcaj.com/) |
| Tuesday | - Explore Remote Desktop Gateway (RDGW) and understand its role in providing remote access to Windows servers in an AWS environment.<br>- **Hands-on Practice:** Connect to the RDGW Server through Remote Desktop Protocol (RDP).<br>&nbsp;&nbsp;+ Access the Amazon EC2 Console and identify the RDGW Instance deployed by CloudFormation.<br>&nbsp;&nbsp;+ Select the Instance and open the Connect function.<br>&nbsp;&nbsp;+ Select RDP Client and download the Remote Desktop File.<br>&nbsp;&nbsp;+ Use the Get Password function, select the previously created `.pem` Private Key, and decrypt the Windows password.<br>&nbsp;&nbsp;+ Use Remote Desktop to connect to the RDGW Server and verify remote access.<br>- Explore AWS Directory Service and understand the role of AWS Managed Microsoft Active Directory in deploying and managing an Active Directory environment on AWS.<br>- Learn how to simulate an on-premises DNS environment by deploying AWS Managed Microsoft AD in the Private Subnets within the previously created VPC.<br>- **Hands-on Practice:** Deploy AWS Managed Microsoft Active Directory.<br>&nbsp;&nbsp;+ Access AWS Directory Service and select Set up directory.<br>&nbsp;&nbsp;+ Select AWS Managed Microsoft AD as the directory type and create a new Managed AD Domain.<br>&nbsp;&nbsp;+ Select Standard Edition.<br>&nbsp;&nbsp;+ Set the Directory DNS Name to `onprem.example.com` and the Directory NetBIOS Name to `onprem`, following the workshop instructions.<br>&nbsp;&nbsp;+ Configure the Directory description and set an administrator password that meets the security requirements.<br>&nbsp;&nbsp;+ Select the VPC created by CloudFormation and two Private Subnets across two Availability Zones.<br>&nbsp;&nbsp;+ Review the configuration and create the Directory.<br>- Monitor the AWS Managed Microsoft AD deployment process until the Directory status changes to Active.<br>- Check the Directory ID and the DNS addresses provided for the subsequent Route 53 Resolver configuration steps.<br>- Understand the relationship between RDGW, AWS Managed Microsoft AD, and the simulated on-premises DNS environment used in the practice environment. | 01/12/2026 | 01/12/2026 | [Set up Hybrid DNS with Route 53 Resolver](https://000010.awsfcaj.com/) |
| Wednesday | - Explore how to establish a Hybrid DNS architecture using Amazon Route 53 Resolver to enable DNS queries to be forwarded between AWS and the deployed Active Directory system.<br>- **Hands-on Practice:** Create a Route 53 Outbound Endpoint.<br>&nbsp;&nbsp;+ Access the Amazon Route 53 Console and open Outbound Endpoints.<br>&nbsp;&nbsp;+ Create an Outbound Endpoint named `R53-OutboundEndpoint`.<br>&nbsp;&nbsp;+ Select the VPC created by CloudFormation and the Security Group associated with AWS Managed Microsoft AD.<br>&nbsp;&nbsp;+ Select IPv4 as the Endpoint Type and Do53 as the Protocol, following the workshop instructions.<br>&nbsp;&nbsp;+ Configure two IP addresses across two Availability Zones, using the corresponding Private Subnets.<br>&nbsp;&nbsp;+ Complete the Endpoint creation process and check its operational status.<br>- Explore Route 53 Resolver Rules and the two main Rule types:<br>&nbsp;&nbsp;+ Forward Rule: Forwards DNS queries to an external DNS Resolver, such as an on-premises DNS server.<br>&nbsp;&nbsp;+ System Rule: Allows Route 53 to handle queries based on internal DNS zones, VPC DNS, and Public DNS.<br>- **Hands-on Practice:** Create a Route 53 Resolver Rule.<br>&nbsp;&nbsp;+ Access the Rules section in the Route 53 Console and select Create Rule.<br>&nbsp;&nbsp;+ Set the Rule name to `ForwardToOnPremAD`.<br>&nbsp;&nbsp;+ Select Forward as the Rule Type.<br>&nbsp;&nbsp;+ Set the Domain Name to `onprem.example.com`.<br>&nbsp;&nbsp;+ Select the VPC associated with the Rule and configure the Target IP Addresses corresponding to the AWS Managed Microsoft AD DNS servers.<br>&nbsp;&nbsp;+ Review the configuration and create the Resolver Rule.<br>- **Hands-on Practice:** Create a Route 53 Inbound Endpoint.<br>&nbsp;&nbsp;+ Access Inbound Endpoints and select Create Inbound Endpoint.<br>&nbsp;&nbsp;+ Set the Endpoint name to `R53-InboundEndpoint`.<br>&nbsp;&nbsp;+ Select the appropriate VPC and Security Group for the deployed environment.<br>&nbsp;&nbsp;+ Select IPv4 as the Endpoint Type and configure IP addresses across two Availability Zones using Private Subnets.<br>&nbsp;&nbsp;+ Complete the creation process and verify the Inbound Endpoint status.<br>- Test the Hybrid DNS system from the RDGW Server using Command Prompt and PowerShell.<br>&nbsp;&nbsp;+ Use the command `nslookup onprem.example.com` to check domain name resolution.<br>&nbsp;&nbsp;+ Use the command `Resolve-DnsName onprem.example.com` to verify DNS query results through PowerShell.<br>- Evaluate the DNS query forwarding functionality between Route 53 Resolver and AWS Managed Microsoft AD.<br>- Clean up the Hybrid DNS resources after completing the tests, including deleting the Inbound Endpoint, disassociating and deleting the Resolver Rule, deleting the Outbound Endpoint, deleting AWS Managed Microsoft AD, and deleting the CloudFormation Stack according to the workshop instructions.<br>- Check for any remaining resources after cleanup to avoid unexpected charges. | 02/12/2026 | 02/12/2026 | [Set up Hybrid DNS with Route 53 Resolver](https://000010.awsfcaj.com/) |
| Thursday | - Explore the AWS Command Line Interface (AWS CLI) and understand its role in interacting with and managing AWS services through command-line operations.<br>- Understand the differences between the AWS Management Console and AWS CLI, particularly how AWS CLI provides the ability to perform many equivalent management operations through AWS API calls.<br>- Explore the environments supported by AWS CLI, including Linux, macOS, Windows, and the ability to execute commands from EC2 Instances through SSH or remote management tools.<br>- Learn about AWS CLI Profiles and how to use Default Profiles or Named Profiles to manage configuration and credentials for multiple AWS environments.<br>- **Hands-on Practice:** Prepare the account and environment for using AWS CLI.<br>&nbsp;&nbsp;+ Access IAM and explore how to create an IAM User Group to manage access permissions.<br>&nbsp;&nbsp;+ Create an IAM User according to the workshop instructions and add the User to the corresponding permission group.<br>&nbsp;&nbsp;+ Learn how to create an Access Key for AWS CLI or SDK usage.<br>&nbsp;&nbsp;+ Create additional IAM Users for practicing Named Profiles.<br>&nbsp;&nbsp;+ Launch an EC2 Instance named `aws-cli-instance` and prepare an SSH connection for performing AWS CLI management operations.<br>- Explore and practice installing AWS CLI version 2 on a Linux environment through MobaXterm.<br>- Verify the installed AWS CLI version using the command `aws --version`.<br>- Configure AWS CLI using the command `aws configure`, including Access Key ID, Secret Access Key, AWS Region, and Output Format.<br>- Explore how to configure the Default Profile and use the `--profile` parameter to select a Named Profile when executing commands.<br>- **Hands-on Practice with AWS Resource Management using AWS CLI:**<br>&nbsp;&nbsp;+ Inspect EC2 Instances using the command `aws ec2 describe-instances --profile devops`.<br>&nbsp;&nbsp;+ List S3 Buckets using the command `aws s3 ls --profile devops`.<br>&nbsp;&nbsp;+ Explore AWS CLI Auto Prompt to assist with entering and discovering command parameters.<br>- **Amazon S3 Practice:**<br>&nbsp;&nbsp;+ Create an S3 Bucket using AWS CLI and ensure that the Bucket name is globally unique.<br>&nbsp;&nbsp;+ List existing Buckets using the command `aws s3 ls`.<br>&nbsp;&nbsp;+ Create a text file and upload it to an S3 Bucket using the command `aws s3 cp`.<br>&nbsp;&nbsp;+ Check the list of Objects in the Bucket using the command `aws s3 ls s3://bucket-name`.<br>- **Amazon SNS Practice:**<br>&nbsp;&nbsp;+ Create an SNS Topic named `aws-cli` using AWS CLI.<br>&nbsp;&nbsp;+ Copy the Topic ARN for subsequent operations.<br>&nbsp;&nbsp;+ Create an Email Subscription using the command `aws sns subscribe`.<br>&nbsp;&nbsp;+ Confirm the Subscription through the registered email address.<br>&nbsp;&nbsp;+ Send a test message using the command `aws sns publish` and verify that the email is received.<br>- Explore how to use AWS CLI to create IAM Groups and IAM Users, add Users to Groups, inspect Group and User information, create Access Keys, and delete Access Keys when they are no longer needed. | 03/12/2026 | 03/12/2026 | [Getting Started with the AWS CLI](https://000011.awsfcaj.com/) |
| Friday | - Explore how to use AWS CLI to deploy and manage network infrastructure within Amazon VPC.<br>- **Hands-on Practice: Create a VPC using AWS CLI.**<br>&nbsp;&nbsp;+ Use the command `aws ec2 create-vpc` to create a VPC with the IPv4 CIDR block `10.0.0.0/16`.<br>&nbsp;&nbsp;+ Save the returned VPC ID for subsequent operations.<br>&nbsp;&nbsp;+ Use the command `aws ec2 describe-vpcs` to inspect the existing VPCs.<br>- **Subnet Creation Practice:**<br>&nbsp;&nbsp;+ Use the command `aws ec2 create-subnet` to create Subnets within the newly created VPC.<br>&nbsp;&nbsp;+ Create the first Subnet with CIDR `10.0.1.0/24` and the second Subnet with CIDR `10.0.2.0/24`, following the workshop instructions.<br>&nbsp;&nbsp;+ Check the Subnet IDs and ensure that the CIDR ranges do not overlap.<br>- **Internet Gateway Creation Practice:**<br>&nbsp;&nbsp;+ Use the command `aws ec2 create-internet-gateway` to create an Internet Gateway.<br>&nbsp;&nbsp;+ Check the Internet Gateway ID after creation.<br>&nbsp;&nbsp;+ Explore how to attach the Internet Gateway to the VPC to allow resources within the VPC to communicate with the Internet according to the network configuration.<br>- **Route Table Creation and Configuration Practice:**<br>&nbsp;&nbsp;+ Use the command `aws ec2 create-route-table` to create a Route Table for the VPC.<br>&nbsp;&nbsp;+ Create a Default Route with Destination CIDR `0.0.0.0/0` and the corresponding Internet Gateway ID.<br>&nbsp;&nbsp;+ Use the command `aws ec2 describe-route-tables` to inspect the routing configuration.<br>&nbsp;&nbsp;+ Use the command `aws ec2 associate-route-table` to associate the Route Table with the corresponding Subnet.<br>- **EC2 Deployment Practice using AWS CLI:**<br>&nbsp;&nbsp;+ Create an EC2 Key Pair named `MyKeyPair` and save the Private Key in the file `MyKeyPair.pem`.<br>&nbsp;&nbsp;+ Set the appropriate permissions for the Private Key using the command `chmod 400 MyKeyPair.pem`.<br>&nbsp;&nbsp;+ Create a Security Group named `SSHAccess` within the previously created VPC.<br>&nbsp;&nbsp;+ Configure an Inbound Rule to allow SSH connections through TCP Port 22 as required by the exercise, while noting the importance of restricting the Source IP in a real-world environment.<br>&nbsp;&nbsp;+ Explore how to identify the AMI ID of Amazon Linux 2023 from the EC2 AMI Catalog.<br>&nbsp;&nbsp;+ Use the command `aws ec2 run-instances` to launch an EC2 Instance with Amazon Linux 2023, Instance Type `t2.micro`, the Key Pair, Security Group, and corresponding Subnet.<br>&nbsp;&nbsp;+ Verify the Instance status and resource information through the AWS Management Console or AWS CLI.<br>- Explore common errors encountered when using AWS CLI, including credential configuration, Profile settings, AWS Region, IAM permissions, command parameters, and resource identifiers.<br>- Learn the resource cleanup process using AWS CLI after completing the hands-on exercises.<br>&nbsp;&nbsp;+ Delete the Security Group after ensuring that no dependent connections remain.<br>&nbsp;&nbsp;+ Delete the created Subnets and Route Tables.<br>&nbsp;&nbsp;+ Detach and delete the Internet Gateway from the VPC.<br>&nbsp;&nbsp;+ Delete the VPC after all dependent resources have been handled.<br>&nbsp;&nbsp;+ Terminate the `aws-cli-instance` EC2 Instance after completing the exercises.<br>&nbsp;&nbsp;+ Delete unused test IAM Access Keys and inspect the S3 and SNS resources created during the workshop.<br>- Verify the resource status after cleanup to ensure that no remaining test resources generate unnecessary charges. | 04/12/2026 | 04/12/2026 | [Getting Started with the AWS CLI](https://000011.awsfcaj.com/) |

### Week 10 Achievements:

- Gained an overall understanding of the Hybrid DNS architecture and the need to integrate an on-premises DNS system with Amazon Route 53 DNS services on AWS.

- Understood the role of Amazon Route 53 Resolver in resolving and forwarding DNS queries between environments, including:
  - **Outbound Endpoint:** Allows Route 53 Resolver to forward DNS queries from AWS to external DNS systems, such as on-premises DNS servers.
  - **Inbound Endpoint:** Receives DNS queries from on-premises systems so that Route 53 Resolver can resolve domain names hosted or managed on AWS.
  - **Route 53 Resolver Rules:** Define how DNS queries are handled and forwarded to the appropriate DNS servers.

- Distinguished between the functions of Outbound Endpoints and Inbound Endpoints in a Hybrid DNS architecture:
  - Outbound Endpoints handle queries forwarded from AWS to external DNS systems.
  - Inbound Endpoints handle queries sent from external DNS systems to Route 53 Resolver on AWS.
  - Resolver Rules determine which DNS queries should be forwarded to designated DNS systems.

- Understood the role of AWS Quick Start and AWS CloudFormation in deploying network infrastructure using the Infrastructure as Code (IaC) approach, in which CloudFormation uses YAML or JSON templates to automatically create AWS resources based on a defined architecture.

- Gained hands-on experience preparing Hybrid DNS infrastructure using AWS CloudFormation, including:
  - Creating an EC2 Key Pair using RSA and the `.pem` format.
  - Downloading a CloudFormation Template from the provided GitHub repository.
  - Creating a CloudFormation Stack to deploy the network architecture.
  - Checking the Stack status and automatically created resources.
  - Understanding the role of Security Groups in controlling network traffic between system components.

- Learned the procedure for connecting to a Remote Desktop Gateway (RDGW) through Remote Desktop Protocol (RDP), including:
  - Identifying the RDGW EC2 Instance deployed in the AWS environment.
  - Downloading the Remote Desktop File.
  - Using the previously created Private Key to decrypt the Windows password.
  - Connecting to the RDGW Server and verifying remote access.

- Understood the role of AWS Directory Service and AWS Managed Microsoft Active Directory in deploying an identity management system and simulating an on-premises Active Directory environment on AWS.

- Gained hands-on experience deploying AWS Managed Microsoft AD, including:
  - Selecting Standard Edition.
  - Setting the Directory DNS Name to `onprem.example.com`.
  - Setting the Directory NetBIOS Name to `onprem`.
  - Configuring the administrator password and required Directory information.
  - Selecting the VPC and two Private Subnets across two Availability Zones.
  - Monitoring the Directory creation process until its status changes to Active.
  - Checking the Directory ID and the DNS addresses provided after deployment.

- Understood how to create and configure an Amazon Route 53 Outbound Endpoint, including:
  - Creating an Endpoint named `R53-OutboundEndpoint`.
  - Selecting the appropriate VPC and Security Group.
  - Using IPv4 and the Do53 protocol.
  - Configuring IP addresses across two Availability Zones through Private Subnets.
  - Checking the Endpoint status after creation.

- Understood the functions of Route 53 Resolver Rules and the differences between the two Rule types:
  - **Forward Rule:** Forwards DNS queries to an external DNS Resolver based on the specified domain name.
  - **System Rule:** Allows Route 53 to handle queries based on internal DNS zones, VPC DNS, and Public DNS.

- Gained hands-on experience creating a Route 53 Resolver Rule named `ForwardToOnPremAD`, using the Forward Rule type and the domain name `onprem.example.com` to forward DNS queries to the AWS Managed Microsoft AD system.

- Learned how to create a Route 53 Inbound Endpoint named `R53-InboundEndpoint` and configure its VPC, Security Group, IPv4 settings, and IP addresses across the corresponding Availability Zones.

- Understood the relationship between Outbound Endpoints, Inbound Endpoints, and Resolver Rules in a Hybrid DNS architecture, including how they establish two-way DNS query communication between AWS and an on-premises environment.

- Gained practical experience testing Hybrid DNS functionality through command-line tools:
  - Used `nslookup onprem.example.com` in Command Prompt to verify domain name resolution.
  - Used `Resolve-DnsName onprem.example.com` in PowerShell to verify DNS query results.
  - Evaluated the ability to query and resolve domain names in the deployed environment.

- Understood the procedure for cleaning up Hybrid DNS resources, including:
  - Deleting the Inbound Endpoint.
  - Disassociating the VPC from the Resolver Rule before deleting the Rule.
  - Deleting the Outbound Endpoint.
  - Deleting AWS Managed Microsoft Active Directory.
  - Deleting the CloudFormation Stack and checking the resources created by the Stack.

- Gained an overall understanding of AWS Command Line Interface (AWS CLI), including its role in interacting with AWS services through commands and its ability to perform many management operations available through the AWS Management Console.

- Understood the environments supported by AWS CLI, including Linux, Windows, and macOS, as well as the ability to execute commands through remote connection tools such as SSH or MobaXterm.

- Understood the differences between AWS CLI version 1 and version 2, and learned the installation procedure for AWS CLI version 2 on a Linux environment for hands-on practice.

- Gained practical experience installing and configuring AWS CLI, including:
  - Installing AWS CLI version 2 on Linux through MobaXterm.
  - Verifying the installed version using the command `aws --version`.
  - Configuring the default settings through the command `aws configure`.
  - Setting the Access Key ID, Secret Access Key, AWS Region, and Output Format.
  - Using the Default Profile and Named Profiles when performing AWS management operations.

- Understood the role of AWS CLI Profiles in managing configuration and credentials for different AWS environments, and learned how to select a Profile using the `--profile` parameter.

- Gained hands-on experience inspecting AWS resources through AWS CLI, including:
  - Checking EC2 Instances using the command `aws ec2 describe-instances`.
  - Checking S3 Bucket lists using the command `aws s3 ls`.
  - Using Named Profiles to specify the AWS environment in which commands are executed.
  - Exploring the command assistance and parameter discovery capabilities of AWS CLI Auto Prompt.

- Learned how to manage Amazon S3 using AWS CLI, including:
  - Creating an S3 Bucket using the command `aws s3 mb`.
  - Checking the Bucket list using the command `aws s3 ls`.
  - Creating and uploading text files to an S3 Bucket using the command `aws s3 cp`.
  - Checking the list of Objects stored in a Bucket.
  - Understanding the requirement for globally unique Bucket names.

- Gained practical experience managing Amazon SNS through AWS CLI, including:
  - Creating an SNS Topic using the command `aws sns create-topic`.
  - Retrieving the Topic ARN for subsequent operations.
  - Subscribing an email address using the command `aws sns subscribe`.
  - Confirming the Subscription through email.
  - Sending test messages using the command `aws sns publish`.
  - Verifying email notification delivery after successfully confirming the Subscription.

- Learned how to manage IAM through AWS CLI, including:
  - Creating IAM Groups using the command `aws iam create-group`.
  - Creating IAM Users using the command `aws iam create-user`.
  - Adding Users to Groups using the command `aws iam add-user-to-group`.
  - Checking Group and User information using the command `aws iam get-group`.
  - Creating Access Keys using the command `aws iam create-access-key`.
  - Deleting unused test Access Keys using the command `aws iam delete-access-key`.

- Understood the importance of protecting Access Key IDs and Secret Access Keys, avoiding credential sharing, and storing credentials securely. Also recognized that IAM Roles and the principle of least privilege should be prioritized in real-world deployments.

- Gained hands-on experience deploying network infrastructure using AWS CLI instead of configuring everything through the AWS Management Console, including:
  - Creating a VPC with CIDR `10.0.0.0/16`.
  - Creating two Subnets with CIDR ranges `10.0.1.0/24` and `10.0.2.0/24`.
  - Creating an Internet Gateway and learning how to attach it to a VPC.
  - Creating a Route Table for the VPC.
  - Configuring a Default Route with Destination CIDR `0.0.0.0/0` and the corresponding Internet Gateway.
  - Inspecting routing configurations using the command `aws ec2 describe-route-tables`.
  - Associating a Route Table with a Subnet using the command `aws ec2 associate-route-table`.

- Gained practical experience creating and managing EC2 Instances through AWS CLI, including:
  - Creating an EC2 Key Pair and saving the Private Key as a `.pem` file.
  - Setting Private Key permissions using the command `chmod 400`.
  - Creating a Security Group to control SSH connections.
  - Configuring an Inbound Rule for TCP Port 22.
  - Identifying the AMI ID of Amazon Linux 2023.
  - Launching an EC2 Instance with Instance Type `t2.micro` using the command `aws ec2 run-instances`.
  - Checking the Instance status and resource information after deployment.

- Understood how to use AWS CLI to investigate and identify common operational errors, including incorrect Profile configuration, invalid credentials, incorrect AWS Region, insufficient IAM permissions, invalid command parameters, and resource identification issues.

- Gained practical experience cleaning up AWS resources through AWS CLI after completing the workshop, including:
  - Deleting Security Groups after handling dependent connections.
  - Deleting unused Subnets and Route Tables.
  - Detaching the Internet Gateway from the VPC.
  - Deleting the created Internet Gateway and VPC.
  - Terminating the `aws-cli-instance` EC2 Instance.
  - Deleting unused test Access Keys and checking the S3 and SNS resources created during practice.

- Recognized the importance of AWS resource management, credential protection, and cost control during hands-on practice, especially for resources that may generate charges while active, such as AWS Managed Microsoft AD, Route 53 Resolver Endpoints, and EC2 Instances.

- Understood that resource deletion operations must follow the correct dependency order. Related resources should be checked before deletion, and their final status should be verified to prevent errors or leftover resources from generating additional charges.