---
title: "Prerequisites and Environment Setup"
date: 2026-12-20
weight: 20
chapter: false
pre: " <b> 5.2. </b> "
---

# 5.2. Prerequisites and Environment Setup

Before inspecting and deploying the components of Offboarding Gatekeeper-Lite on AWS, it is necessary to prepare the AWS account, development tools, execution environment, and project source code. Proper preparation helps ensure a consistent configuration, testing, and deployment process while reducing errors caused by missing tools, dependencies, or incorrect environment settings.

This Workshop is performed on the Windows operating system, using Visual Studio Code as the development environment and PowerShell to execute installation, verification, and AWS CLI commands. The project source code is stored locally at `C:\Users\PC\GitHub\offboarding-gatekeeper`.

The AWS services used by the project are deployed in the Asia Pacific (Singapore) Region, identified by the code `ap-southeast-1`. The AWS identity used during deployment must be verified before performing any operations that modify AWS resources.

## 5.2.1. Preparing the AWS Account and Environment

### a. AWS Account Requirements

The user must have an active AWS account with appropriate permissions to inspect, configure, and deploy resources within the project's scope.

In the Offboarding Gatekeeper-Lite environment, the IAM User used for deployment operations is `sam-deployer`. AWS CLI uses a named profile called `offboarding-deployer` to identify the credentials and identity used when interacting with AWS.

The reference environment is summarized below:

| Property | Value |
|---|---|
| Cloud Provider | Amazon Web Services (AWS) |
| AWS Region | Asia Pacific (Singapore) |
| Region Code | `ap-southeast-1` |
| Deployment IAM User | `sam-deployer` |
| AWS CLI Profile | `offboarding-deployer` |
| Development Operating System | Windows |
| Command-line Environment | PowerShell |
| Source Code Editor | Visual Studio Code |

The AWS account must have permissions appropriate to the operations performed during the Workshop. Depending on the deployment scope, the required permissions may include:

- **Amazon DynamoDB:** Permission to view table information, primary keys, Global Secondary Indexes, and records used for verification.
- **Amazon Cognito:** Permission to view User Pools, App Clients, user groups, and test accounts.
- **AWS Lambda:** Permission to view the configuration, status, and execution logs of the Lambda functions.
- **Amazon API Gateway:** Permission to inspect HTTP APIs, Routes, JWT Authorizers, Integrations, and Stages.
- **Amazon SNS:** Permission to inspect Topics, Subscriptions, and email subscription statuses.
- **Amazon EventBridge Scheduler:** Permission to inspect schedules, targets, and schedule states.
- **AWS IAM:** Permission to inspect related IAM Roles, Policies, and Trust Relationships.
- **Amazon CloudWatch:** Permission to view Log Groups, Log Streams, and operational metrics.
- **AWS CloudFormation:** Permission to inspect stacks, resources, and deployment statuses.
- **AWS SAM:** Permission to build and deploy resources within the granted authorization scope.

For AWS CLI sign-in using the `aws login` command, the IAM identity must have the permissions required by this authentication method. According to AWS documentation, the managed policy `SignInLocalDevelopmentAccess` can be used for an IAM user, role, or group, depending on the required access scope.

The project distinguishes between deployment permissions and service execution permissions. The IAM User `sam-deployer` is used by the developer to interact with AWS, while the Lambda Execution Roles and EventBridge Scheduler Execution Role provide permissions for communication and access between system components.

The root account should not be used for routine deployment operations. Similarly, Lambda functions and Scheduler should not be granted unrestricted administrative permissions. Access should be limited to the resources and operations required by each component.

### b. Selecting the AWS Region

The AWS resources used by Offboarding Gatekeeper-Lite are deployed in the **Asia Pacific (Singapore)** Region, identified by:

`ap-southeast-1`

Using a consistent Region ensures that the developer accesses the correct deployed resources and avoids confusion between resources with similar names located in different AWS Regions.

The following steps are used to select the Region:

**Step 1.** Open a web browser and access the AWS Management Console:

https://console.aws.amazon.com/

**Step 2.** Sign in using the AWS account with the required permissions.

**Step 3.** After signing in, locate the Region selector in the upper-right corner of the AWS Management Console.

**Step 4.** Click the currently selected Region to display the available AWS Regions.

**Step 5.** Select **Asia Pacific (Singapore)**.

**Step 6.** Verify that the navigation bar displays the selected Region correctly.

**Step 7.** When accessing services such as DynamoDB, Lambda, API Gateway, SNS, and EventBridge Scheduler, continue checking the Region selector in the upper-right corner to ensure that all operations are performed in the same Region.

**Evidence:**

![AWS Management Console in the Singapore Region](../../../images/AWSManagementConsole.png)

*Figure 5.2.1. AWS Management Console accessed in the Asia Pacific (Singapore) Region.*

**Evidence note:** Capture this screenshot directly from the actual AWS account, showing the Region `ap-southeast-1`. Do not use an illustrative image from the Internet as a replacement for an actual account screenshot.

## 5.2.2. Preparing and Installing Development Tools

### a. List of Required Tools

The following tools are required to develop, test, and deploy Offboarding Gatekeeper-Lite:

| No. | Tool | Role in the Project |
|---|---|---|
| 1 | Python 3.12 | Runtime environment for the Backend code and AWS Lambda functions. |
| 2 | Node.js | JavaScript runtime environment for the React/Vite frontend application. |
| 3 | npm | Manages and installs frontend dependencies. |
| 4 | AWS CLI 2.x | Interacts with and inspects AWS services through the command line. |
| 5 | AWS SAM CLI | Validates templates, builds, and deploys serverless components. |
| 6 | Git | Manages source code, tracks branches, and maintains version history. |
| 7 | Visual Studio Code | Development environment for editing and managing source code. |
| 8 | PowerShell | Executes installation, verification, and deployment commands on Windows. |
| 9 | Docker Desktop | Optional tool for container-based builds or running Lambda functions locally with SAM. |

Python, Node.js, npm, AWS CLI, AWS SAM CLI, and Git must be checked before proceeding with the Workshop. Docker Desktop is not mandatory for the current `sam build` command, which uses PythonPipBuilder in the project environment. Docker is only required when performing operations that depend on a container-based environment.

### b. Installing Python

Python is used to develop the Backend and AWS Lambda functions. The project uses Python 3.12 to match the Runtime configured for its Lambda functions.

The installation steps are as follows:

**Step 1.** Access the official Python download page:

https://www.python.org/downloads/

**Step 2.** Select Python 3.12 for the Windows operating system.

**Step 3.** Download the installer and run the installation file.

**Step 4.** During installation, select **Add Python to PATH** if this option is available in the installer.

**Step 5.** Complete the installation process.

**Step 6.** Open a new PowerShell window and check the Python version:

```powershell
python --version
```

**Step 7.** Check the Python executable paths:

```powershell
where.exe python
```

The project's environment has recorded Python version `3.12.5`. When the virtual environment is activated, the first Python executable path should point to:

```text
C:\Users\PC\GitHub\offboarding-gatekeeper\.venv\Scripts\python.exe
```

This result indicates that Python commands in the current session are using the interpreter located inside the project's virtual environment.

**Evidence:**

![Checking Python version and virtual environment](../../../images/Moitruongpythonvamoitruongao.png)

*Figure 5.2.2. Verifying Python 3.12.5 and the interpreter path on Windows.*

### c. Installing Node.js and npm

Node.js provides the JavaScript runtime environment, while npm is used to manage and install dependencies for the React/Vite application.

The installation steps are as follows:

**Step 1.** Access the official website:

https://nodejs.org/

**Step 2.** Download an LTS version of Node.js compatible with the project.

**Step 3.** Run the Windows installer and complete the installation process according to the instructions.

**Step 4.** Open a new PowerShell window so that the updated environment variables can be recognized.

**Step 5.** Check the Node.js version:

```powershell
node --version
```

**Step 6.** Check the npm version:

```powershell
npm --version
```

If both commands return version information, Node.js and npm are ready for installing the frontend dependencies.

The specific Node.js and npm versions must be recorded from the actual development machine used for the Workshop. Do not specify version numbers without verifying them.

### d. Installing AWS CLI

AWS Command Line Interface (AWS CLI) allows developers to interact with AWS services through command-line commands. It is used in this project to verify identities, inspect resources, and perform deployment operations.

The installation steps are as follows:

**Step 1.** Access the official AWS CLI installation documentation:

https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

**Step 2.** Select the installation instructions for Windows.

**Step 3.** Download the AWS CLI version 2 installer.

**Step 4.** Run the installer and complete the installation.

**Step 5.** Open a new PowerShell window.

**Step 6.** Verify the AWS CLI version:

```powershell
aws --version
```

The result displays the AWS CLI version, its internal Python version, and the operating system information.

To use the `aws login` command in the project environment, AWS CLI version 2.32.0 or later is required. The actual version displayed on the development machine must be recorded.

### e. Installing AWS SAM CLI

AWS Serverless Application Model Command Line Interface (AWS SAM CLI) is used to validate, build, and deploy serverless applications.

In Offboarding Gatekeeper-Lite, AWS SAM is used to validate the template, build the Lambda source code, and deploy the Sweeper component through a separate CloudFormation Stack.

The installation steps are as follows:

**Step 1.** Access the official installation documentation:

https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html

**Step 2.** Select the installation instructions for Windows.

**Step 3.** Download the AWS SAM CLI installer according to the official instructions.

**Step 4.** Run the installer and complete the installation process.

**Step 5.** Open a new PowerShell window.

**Step 6.** Check the installed version:

```powershell
sam --version
```

The project environment has recorded AWS SAM CLI version `1.174.1`. Run the command again when performing the Workshop to ensure that the evidence reflects the version currently installed.

### f. Installing Git and Visual Studio Code

Git is used to manage source code, inspect changes, and track the development history of the project.

Visual Studio Code is used as the development environment for editing Python, JavaScript, YAML, and deployment configuration files.

**Step 1.** Access the Git download page:

https://git-scm.com/downloads

**Step 2.** Select the Windows version and complete the installation.

**Step 3.** Access the Visual Studio Code download page:

https://code.visualstudio.com/

**Step 4.** Download and install Visual Studio Code.

**Step 5.** Open PowerShell and verify the Git version:

```powershell
git --version
```

**Step 6.** Check the Visual Studio Code version if the `code` command has been added to PATH:

```powershell
code --version
```

If the `code --version` command is not recognized, Visual Studio Code can be opened directly from the Start Menu or Windows Search.

## 5.2.3. Verifying Development Tool Versions

After installing or confirming that the required tools are available on the development machine, perform an overall verification to ensure that all programs can be executed from PowerShell.

The steps are as follows:

**Step 1.** Open PowerShell or the Terminal in Visual Studio Code.

**Step 2.** Check Python:

```powershell
python --version
```

**Step 3.** Check Node.js:

```powershell
node --version
```

**Step 4.** Check npm:

```powershell
npm --version
```

**Step 5.** Check AWS CLI:

```powershell
aws --version
```

**Step 6.** Check AWS SAM CLI:

```powershell
sam --version
```

**Step 7.** Check Git:

```powershell
git --version
```

To make it easier to capture evidence, all version-check commands can be executed consecutively in the same PowerShell window. When taking the screenshot, ensure that every command and its corresponding output are clearly visible.

The reference versions recorded during the project preparation are as follows:

| Tool | Reference Version or Status |
|---|---|
| Python | `3.12.5` |
| AWS SAM CLI | `1.174.1` |
| AWS CLI | Must be recorded using `aws --version` at the time of evidence capture. |
| Node.js | Must be recorded using `node --version`. |
| npm | Must be recorded using `npm --version`. |
| Git | Must be recorded using `git --version`. |

**Evidence:**

![Verifying development tool versions](../../../images/tool-versions.png)

*Figure 5.2.3. Verification results for Python, Node.js, npm, AWS CLI, AWS SAM CLI, and Git on Windows.*

## 5.2.4. Preparing the Python Virtual Environment

### a. Purpose of the Virtual Environment

During Backend development with Python, a Virtual Environment is used to isolate project dependencies from Python packages installed system-wide.

Offboarding Gatekeeper-Lite uses the `.venv` directory to store the Python interpreter and dependencies dedicated to the project. Using a virtual environment helps reduce package version conflicts and provides a consistent environment for development and testing.

### b. Creating the Virtual Environment

Open PowerShell in the project root directory:

```powershell
cd C:\Users\PC\GitHub\offboarding-gatekeeper
```

If the `.venv` directory does not already exist, execute:

```powershell
python -m venv .venv
```

This command creates a Python virtual environment in the `.venv` directory.

If the virtual environment already exists and is being used by the project, there is no need to recreate it, as doing so may change the current development environment.

### c. Activating the Virtual Environment

**Step 1.** Execute the following command in PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

**Step 2.** Verify that the virtual environment has been activated.

After successful activation, the environment name usually appears at the beginning of the command prompt:

```text
(.venv) C:\Users\PC\GitHub\offboarding-gatekeeper>
```

If PowerShell blocks the activation script because of its Execution Policy, allow script execution for the current session only:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Then activate the virtual environment again:

```powershell
.\.venv\Scripts\Activate.ps1
```

The `Process` scope applies only to the current PowerShell session and does not permanently change the script execution policy on the computer.

### d. Verifying Python in the Virtual Environment

After activating `.venv`, execute:

```powershell
python --version
```

Then check the Python executable paths:

```powershell
where.exe python
```

The result should show the Python executable inside `.venv` as the first path in the list.

For example:

```text
C:\Users\PC\GitHub\offboarding-gatekeeper\.venv\Scripts\python.exe
C:\Program Files\Python312\python.exe
```

This confirms that Python commands are using the interpreter associated with the project's virtual environment.

### e. Upgrading pip

pip is the package management tool used to install and manage Python dependencies. To ensure that the package manager is up to date, execute:

```powershell
python -m pip install --upgrade pip
```

After the upgrade is complete, check the installed pip version:

```powershell
python -m pip --version
```

During the project's environment preparation, pip was successfully upgraded from version `24.2` to `26.3`.

The installation of project dependencies will be described together with the testing and build procedures in a subsequent Workshop section to avoid duplicating the same instructions.

**Evidence:**

![Activating the virtual environment and upgrading pip](../../../images/python-venv-pip.png)

*Figure 5.2.4. Activating the Python virtual environment and upgrading pip in the Offboarding Gatekeeper-Lite project.*

## 5.2.5. Preparing and Inspecting the Project Source Code

### a. Locating the Project Source Code

The Offboarding Gatekeeper-Lite source code is stored locally at:

```text
C:\Users\PC\GitHub\offboarding-gatekeeper
```

This directory contains the Backend, Frontend, reminder-processing components, test suites, and configuration files used during deployment.

If the source code is already available on the development machine, the existing project directory can be used directly instead of downloading or cloning another copy.

### b. Accessing the Project Directory

Perform the following steps:

**Step 1.** Open PowerShell.

**Step 2.** Navigate to the project root directory:

```powershell
cd C:\Users\PC\GitHub\offboarding-gatekeeper
```

**Step 3.** Verify the current directory:

```powershell
Get-Location
```

**Step 4.** List the files and directories:

```powershell
Get-ChildItem
```

**Step 5.** Open the project in Visual Studio Code:

```powershell
code .
```

**Step 6.** In Visual Studio Code, inspect the main project directories and configuration files.

### c. Inspecting the Source Code Structure

The main project components are organized as follows:

| Directory/File | Description |
|---|---|
| `src/api/` | Contains the source code for API request handling and core business logic. |
| `src/sweeper/` | Contains the source code for automated reminder processing. |
| `frontend/` | Contains the React/Vite frontend source code. |
| `tests/` | Contains the project's automated test suites. |
| `template.yaml` | Defines resources and deployment configurations using AWS SAM/CloudFormation. |
| `samconfig.toml` | Stores configuration used during AWS SAM deployment. |
| `requirements.txt` | Lists Python dependencies required by the project configuration. |

This structure separates API processing, automated reminder handling, the user interface, and test suites, making the project easier to develop and maintain.

### d. Checking the Git Repository Status

Git is used to manage the source code and track changes throughout the development process.

**Step 1.** From the project root directory, execute:

```powershell
git status --short
```

This command displays files that have been added, modified, or deleted but have not yet been committed.

**Step 2.** Check the current branch:

```powershell
git branch --show-current
```

**Step 3.** Check the most recent commit:

```powershell
git log -1 --oneline
```

**Step 4.** Compare the current branch and commit with the source code version used during the Workshop.

**Step 5.** Before deployment, review any uncommitted changes to avoid unintentionally using an incorrect source code version.

These commands help identify the current repository state and make it easier to trace the source code version when verifying testing or deployment results.

**Evidence:**

![Project source code structure in Visual Studio Code](../../../images/project-structure.png)

*Figure 5.2.5. Offboarding Gatekeeper-Lite source code structure in Visual Studio Code.*

![Checking Git repository status](../../../images/git-status.png)

*Figure 5.2.6. Checking the current branch and source code status using Git.*

## 5.2.6. Configuring and Verifying the AWS CLI Profile

### a. Introduction to AWS CLI Profiles

An AWS CLI Profile allows users to store and select the AWS identity used when executing command-line operations.

The deployment profile used by the project is:

```text
offboarding-deployer
```

This profile is associated with the IAM User `sam-deployer`. Using a named profile helps explicitly identify the credentials used to interact with AWS and reduces the risk of unintentionally using credentials from another profile on the same computer.

The project uses the `aws login` command to authenticate AWS CLI through an AWS Management Console sign-in session. This method uses temporary credentials and supports refreshing the credentials during the session's validity period.

### b. Signing In with the IAM User

Before signing in, ensure that the browser is using the correct IAM User account, `sam-deployer`, rather than an existing root account session.

Perform the following steps:

**Step 1.** Open a web browser and check the currently signed-in AWS Management Console session.

**Step 2.** If the browser is using the root account, sign out of the root session.

**Step 3.** Access the AWS Management Console using the IAM User `sam-deployer`.

**Step 4.** Complete the authentication process configured for the account, including MFA if required.

**Step 5.** After signing in, verify the identity displayed in the AWS Console to ensure that the expected IAM User is being used.

Checking the browser session is important because the `aws login` command uses the AWS Console identity selected during authentication. If the browser is still using a root account session, AWS CLI may obtain root credentials instead of the intended IAM User credentials.

### c. Signing In to AWS CLI Using the Named Profile

**Step 1.** Open PowerShell or the Terminal in Visual Studio Code.

**Step 2.** If the `offboarding-deployer` profile contains an outdated session or an incorrect identity, sign out of the stored session:

```powershell
aws logout --profile offboarding-deployer
```

Perform this step only when the existing session needs to be refreshed or replaced.

**Step 3.** Sign in to AWS CLI using the project deployment profile:

```powershell
aws login --profile offboarding-deployer --region ap-southeast-1
```

**Step 4.** Wait for AWS CLI to open a browser for authentication.

**Step 5.** If the browser requests confirmation of the current sign-in session, verify the identity before proceeding. Do not confirm the session if it belongs to the root account or an incorrect AWS account.

**Step 6.** Complete authentication using the IAM User `sam-deployer`.

**Step 7.** Return to PowerShell and verify that the login process completes without errors.

If this is the first time the named profile is being created, AWS CLI may request additional Region information or profile configuration. In that case, use `ap-southeast-1` as the Region.

### d. Verifying the AWS Identity Using STS

After signing in, verify the actual AWS identity being used by AWS CLI. This step is important to avoid performing operations under an unintended account or identity.

**Step 1.** Open PowerShell.

**Step 2.** Execute the following command:

```powershell
aws sts get-caller-identity --profile offboarding-deployer
```

**Step 3.** Review the returned result.

AWS Security Token Service (STS) returns identity information, including:

| Field | Description |
|---|---|
| `UserId` | Identifier of the currently authenticated identity. |
| `Account` | AWS Account ID. |
| `Arn` | Amazon Resource Name of the current identity. |

**Step 4.** Inspect the `Arn` field.

For the project configuration using the IAM User `sam-deployer`, the ARN should identify that IAM user. An example of the expected format is:

```text
arn:aws:iam::<ACCOUNT_ID>:user/sam-deployer
```

Here, `<ACCOUNT_ID>` represents the actual AWS account identifier.

**Step 5.** If the returned ARN ends with `:root`, do not use that result as evidence of the `sam-deployer` IAM User identity. Check the browser sign-in session and authenticate again using the correct IAM User before proceeding with deployment operations.

**Step 6.** After confirming the correct identity, capture a screenshot of the STS result as evidence.

**Evidence:**

![Verifying the IAM User using AWS STS](../../../images/aws-identity.png)

*Figure 5.2.7. Verifying the IAM User identity used to interact with AWS through AWS CLI.*

### e. Verifying the AWS CLI Profile Region

In addition to verifying the identity, check the Region configured for the profile to reduce the risk of performing operations in the wrong AWS Region.

**Step 1.** Open PowerShell.

**Step 2.** Execute:

```powershell
aws configure get region --profile offboarding-deployer
```

**Step 3.** Verify that the returned value is:

```text
ap-southeast-1
```

**Step 4.** If the profile does not have a default Region configured, the Region can be specified directly in AWS CLI commands using:

```powershell
--region ap-southeast-1
```

**Step 5.** Verify the identity and Region using the same profile before performing subsequent operations.

The following two commands can be executed in the same PowerShell session:

```powershell
aws sts get-caller-identity --profile offboarding-deployer

aws configure get region --profile offboarding-deployer
```

The results must confirm the correct IAM User and the Singapore Region.

**Evidence:**

![Verifying AWS CLI identity and Region](../../../images/aws-cli-profile.png)

*Figure 5.2.8. Verifying the IAM User identity and Region of the `offboarding-deployer` AWS CLI Profile.*

## 5.2.7. Verifying the Prerequisites Before Deployment

After preparing the tools, source code, and AWS identity, perform a final verification to ensure that the development environment is ready for the next steps.

The verification checklist is as follows:

| No. | Verification Item | Command/Method | Expected Result |
|---|---|---|---|
| 1 | Python | `python --version` | Python 3.12 is installed. |
| 2 | Node.js | `node --version` | Node.js version is displayed. |
| 3 | npm | `npm --version` | npm version is displayed. |
| 4 | AWS CLI | `aws --version` | AWS CLI version 2 is installed. |
| 5 | AWS SAM CLI | `sam --version` | SAM CLI version is displayed. |
| 6 | Git | `git --version` | Git version is displayed. |
| 7 | Docker | `docker info`, if used | Docker Engine is operational when container-based operations are required. |
| 8 | Python Environment | Check the `(.venv)` prompt and run `where.exe python` | Python is running from the project's virtual environment. |
| 9 | Source Code | `Get-Location`, `Get-ChildItem` | The project directory is accessible. |
| 10 | Git Repository | `git status --short` | The source code repository status can be identified. |
| 11 | AWS CLI Profile | `aws sts get-caller-identity --profile offboarding-deployer` | The IAM User `sam-deployer` is verified. |
| 12 | AWS Region | `aws configure get region --profile offboarding-deployer` | The Region is `ap-southeast-1`. |
| 13 | Access Permissions | Verify actual operations within the granted permission scope | The required permissions are available for the intended inspection and deployment tasks. |

### Verification Results

After completing the preparation steps, the Windows development environment has the necessary tools to work with the Offboarding Gatekeeper-Lite source code and interact with the AWS account.

The project source code is located at `C:\Users\PC\GitHub\offboarding-gatekeeper`. The Python virtual environment is configured in the `.venv` directory, using Python 3.12.5, and pip has been successfully upgraded. AWS SAM CLI version 1.174.1 has also been verified during the project preparation process.

Node.js, npm, AWS CLI, and Git must be checked using their corresponding commands, and the actual results must be captured as evidence before the report is finalized. For AWS CLI, the deployment identity must be verified using STS to ensure that the IAM User `sam-deployer` is being used instead of the root account.

These prerequisites provide the foundation for inspecting AWS resources, preparing the execution environment, running source code tests, building the application with AWS SAM, and deploying the automated reminder component in the following Workshop sections.

### References

- Python Documentation: https://www.python.org/downloads/
- Node.js: https://nodejs.org/
- AWS CLI Installation Guide: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html
- AWS CLI Sign-in with Console Credentials: https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html
- AWS SAM CLI Installation Guide: https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html
- Git: https://git-scm.com/downloads
- Visual Studio Code: https://code.visualstudio.com/