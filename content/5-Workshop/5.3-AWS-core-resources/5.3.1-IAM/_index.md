---
title: "AWS Identity and Access Management (IAM)"
date: 2026-12-20
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
---

# 5.3.1. Identity and Access Management with AWS IAM

## a. Objectives and Deployment Identity

AWS Identity and Access Management (IAM) is used to manage users, groups, roles, and access permissions within an AWS account. In the workshop screenshots, the deployment identity is the IAM User `sam-deployer`. The AWS CLI uses the `offboarding-deployer` profile and the `ap-southeast-1` Region.

This section documents only what is shown in the screenshots. The IAM Role screenshot confirms that `offboarding-gatekeeper-dev-lambda-role` was created for Lambda. The screenshot in Section 5.3.4 also shows that this role was selected in the configuration of the `offboarding-gatekeeper-dev-api` function. No screenshot of the EventBridge Scheduler Execution Role configuration is currently available.

## b. Creating the IAM Group and Deployment User

The `OffboardingGatekeeperDeployers` group was created in IAM. Immediately after the group was created, the AWS Console displayed a membership count of zero. This was the state at the time of the screenshot, before a user was added.

![OffboardingGatekeeperDeployers group created](../../../../images/iam-group-created.png)

*Figure 5.3.1.1. The AWS Console confirms that the `OffboardingGatekeeperDeployers` group was successfully created.*

The group's Permissions page displays two AWS managed policies:

- `AdministratorAccess`
- `SignInLocalDevelopmentAccess`

![Two policies attached to the IAM group](../../../../images/iam-group-permissions.png)

*Figure 5.3.1.2. The two policies displayed on the group's Permissions page.*

During the creation of the IAM User `sam-deployer`, the `OffboardingGatekeeperDeployers` group was selected in the **Set permissions** step. The screenshot of this step was taken before the user was created, so the Users column still showed zero members. The subsequent **Review and create** page continued to display the selected group and indicated that the user would be required to change their password at the next sign-in. Finally, the AWS Console confirmed that the user had been created successfully.

![Group selected in the Set permissions step](../../../../images/iam-user-group-assignment.png)

*Figure 5.3.1.3. The `OffboardingGatekeeperDeployers` group was selected for the new user. The group membership count was still zero at the time of the screenshot, before the user creation process was completed.*

![IAM User configuration before creation](../../../../images/iam-user-review.png)

*Figure 5.3.1.4. The review screen before creating `sam-deployer`, showing the requirement to change the password at the next sign-in and the selected permission group.*

![AWS Console confirms successful user creation](../../../../images/iam-user-created.png)

*Figure 5.3.1.5. The AWS Console confirms that the IAM User was successfully created.*

### Group Permission Assessment

`AdministratorAccess` is an AWS managed policy with a very broad administrative permission scope. The screenshot confirms that this policy was attached to the group, but it does not show any additional restrictions at the account or organization level. Therefore, the configuration shown cannot be described as adhering to the **principle of least privilege**.

Before using this configuration for long-term operations, its permissions should be reviewed and restricted according to the services, actions, and resources actually required. The screenshots do not show any custom policy or evidence that the permissions were subsequently narrowed.

## c. Sign-in, MFA, and AWS CLI Verification

The IAM User's security information page displays the notification **Passkey MFA device assigned**. This provides evidence in the AWS Console that a passkey-based MFA device was assigned to the user.

![AWS Console confirms Passkey MFA assignment](../../../../images/iam-mfa-confirmation.png)

*Figure 5.3.1.6. The confirmation message indicating that a Passkey MFA device was successfully assigned.*

The AWS CLI was authenticated using the `offboarding-deployer` profile in the `ap-southeast-1` Region. The `aws sts get-caller-identity` command in the screenshot returned the ARN of the IAM User `sam-deployer`. The command used to retrieve the profile's Region returned `ap-southeast-1`.

```powershell
aws login --profile offboarding-deployer --region ap-southeast-1
aws sts get-caller-identity --profile offboarding-deployer
aws configure get region --profile offboarding-deployer
```

![Verification of STS identity and AWS CLI profile Region](../../../../images/iam-cli-identity-region.png)

*Figure 5.3.1.7. STS returned the `sam-deployer` identity, and the profile was configured to use the `ap-southeast-1` Region.*

## d. IAM Role Created for the Lambda API

The AWS Console displays the role `offboarding-gatekeeper-dev-lambda-role`, with the description **Execution role for Offboarding Gatekeeper API Lambda function**. Its details page records a creation date of **December 7, 2026, at 19:36 (UTC+07:00)**, a maximum session duration of **1 hour**, and an inline policy named `offboarding-gatekeeper-dev-lambda-rolePolicy`.

![IAM Role details and inline policy](../../../../images/iam-lambda-role-details.png)

*Figure 5.3.1.8. Details page of the `offboarding-gatekeeper-dev-lambda-role`. The account number in the ARN has been obscured.*

During the role creation wizard, **AWS service** was selected as the trusted entity type, with **Lambda** selected as the use case. The trust policy shown on the review page specifies `lambda.amazonaws.com` as the service principal.

![Trust policy allowing the Lambda service to assume the role](../../../../images/iam-lambda-trust-policy.png)

*Figure 5.3.1.9. The trust policy on the review page specifies `lambda.amazonaws.com` as the service principal.*

The inline policy permission summary screenshot shows that **2 out of 492 services** are allowed: CloudWatch Logs with **Limited: Write** permissions, and DynamoDB with **Limited: Read, Write** permissions. The Resource column displays **Multiple**, while the Request condition column displays **None**.

![Inline policy permission summary](../../../../images/iam-lambda-permission-summary.png)

*Figure 5.3.1.10. AWS Console summary of the inline policy permissions by service.*

The JSON visible in the screenshot contains a statement named `CreateLambdaLogGroup`, granting `logs:CreateLogGroup` with `Resource: "*"`, and another statement named `WriteLambdaLogs`, granting `logs:CreateLogStream` and `logs:PutLogEvents`. The DynamoDB section displays resource ARNs for the `offboarding-gatekeeper-dev` table and an index resource. The corresponding statements are named `ReadWorkflowTableItems` and `WriteWorkflowTransactions`.

![CloudWatch Logs and DynamoDB statements in the inline policy](../../../../images/iam-lambda-policy-logs-dynamodb.png)

*Figure 5.3.1.11. The visible JSON section shows the CloudWatch Logs statements, including `CreateLogGroup`, which uses a wildcard resource.*

![DynamoDB resource ARNs in the inline policy](../../../../images/iam-lambda-policy-dynamodb-resources.png)

*Figure 5.3.1.12. The list of DynamoDB resources includes the `offboarding-gatekeeper-dev` table and an ARN beginning with the index resource path.*

The final Permissions page displays one customer inline policy and shows that **Permissions boundary (not set)**.

![Inline policy and permissions boundary status](../../../../images/iam-lambda-role-boundary.png)

*Figure 5.3.1.13. The role has one inline policy, and no permissions boundary has been configured.*

These screenshots confirm that the role was created and configured with a trust policy for Lambda. The screenshot in Section 5.3.4 also shows that this role was selected in the configuration of the `offboarding-gatekeeper-dev-api` function.

Although the permission summary indicates that the role's permissions are primarily focused on CloudWatch Logs and DynamoDB, the `logs:CreateLogGroup` statement uses `Resource: "*"`, and the role does not have a permissions boundary. Therefore, the role's name or description alone is insufficient to conclude that the entire policy complies with the principle of least privilege.

An earlier review screenshot displays the draft name `OffboardingGatekeeperLambdaExecutionPolicy`. However, subsequent review screenshots and the final role details page show the final role name as `offboarding-gatekeeper-dev-lambda-role`. The inline policy is displayed separately under the name `offboarding-gatekeeper-dev-lambda-rolePolicy`.

## e. Validation and Initiating Deployment with AWS SAM

The terminal screenshot records the successful completion of two preparation steps:

- `sam validate --lint` reports that the template is a valid SAM Template.
- `sam build` finishes with the status `Build Succeeded`.

![AWS SAM template validation and build results](../../../../images/sam-validate-build.png)

*Figure 5.3.1.14. AWS SAM successfully validates the template and builds the application artifacts.*

The deployment command shown in the screenshot uses the `offboarding-deployer` profile, the `ap-southeast-1` Region, the `offboarding-gatekeeper-dev` stack, and the `CAPABILITY_IAM` capability. The terminal displays **Initiating deployment** and indicates that it is waiting for the CloudFormation change set.

The screenshot ends while the change set information is being displayed. It does not show a final status such as `CREATE_COMPLETE` or `UPDATE_COMPLETE`. Therefore, the available evidence only supports the conclusion that the deployment process was initiated; it does not confirm that the stack was successfully deployed.

![AWS SAM initiating deployment and waiting for the CloudFormation change set](../../../../images/sam-deployment-progress.png)

*Figure 5.3.1.15. The deployment command was initiated using the specified stack and Region. The screenshot does not show the stack's final status.*

## f. Results and Evidence Limitations

| Item | Results shown in the screenshots |
|---|---|
| Deployment IAM User | `sam-deployer` was successfully created. The user creation process required a password change at the next sign-in. |
| Group and policies | The `OffboardingGatekeeperDeployers` group was created. Its Permissions page displays `AdministratorAccess` and `SignInLocalDevelopmentAccess`. |
| MFA | The AWS Console confirms that one passkey-based MFA device was assigned. |
| AWS CLI | The `offboarding-deployer` profile returned the ARN of `sam-deployer` and the `ap-southeast-1` Region. |
| Lambda IAM Role | The `offboarding-gatekeeper-dev-lambda-role` role exists, has a trust policy for Lambda, and contains an inline policy primarily focused on CloudWatch Logs and DynamoDB. |
| SAM validation | Both `sam validate --lint` and `sam build` completed successfully. |
| Deployment | The deployment command was initiated and reached the CloudFormation change set stage. However, the screenshot does not prove that the stack reached a successful completion status. |

The available screenshots do not show the Execution Role of EventBridge Scheduler. In addition, some parts of the policy JSON are obscured or outside the visible screenshot area. Therefore, it is not possible to infer the complete list of actions and resources beyond the statements and permission summary that are actually visible.