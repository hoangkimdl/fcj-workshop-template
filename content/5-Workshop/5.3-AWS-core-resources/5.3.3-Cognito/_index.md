---
title: "Amazon Cognito"
date: 2026-12-20
weight: 3
chapter: false
pre: " <b> 5.3.3. </b> "
---

# 5.3.3. Configuring Amazon Cognito for the Application

All operations shown in the screenshots were performed in the AWS Console in the Singapore Region (`ap-southeast-1`). This section documents the created user pool, app client, email verification settings, and user groups.

## a. Creating the User Pool and SPA Application

In the resource creation wizard, **Single-page application (SPA)** was selected as the application type, and the application was named `offboarding-gatekeeper-dev-web-client`. Email was selected as the sign-in identifier, while phone number and username were not selected. The required attribute during sign-up was `email`.

![Cognito application type and name](../../../../images/cognito-app-create.png)

*Figure 5.3.3.1. Selecting the SPA application type and setting the application name to `offboarding-gatekeeper-dev-web-client`.*

![Sign-up options and required attributes](../../../../images/cognito-signup-options.png)

*Figure 5.3.3.2. Email was configured as a required attribute; the Enable self-registration checkbox was not selected in the user pool creation wizard.*

The AWS Console confirmed that the application had been created together with a user pool displayed under the name `User pool - kvqv6u`. In the Quick setup guide, React was selected as the reference platform.

![AWS Console confirms application and user pool creation](../../../../images/cognito-created.png)

*Figure 5.3.3.3. The Console confirms the creation of the application and user pool; React is selected in the Quick setup guide.*

## b. Configuring Email Verification and Message Delivery

The updated Sign-up page indicates that Cognito automatically sends verification and account confirmation messages. The verified attribute is email. When a user has a pending email address change awaiting verification, the previous email address remains active. The `email` attribute is also listed as required.

![Email verification settings after saving](../../../../images/cognito-signup-verification.png)

*Figure 5.3.3.4. Automatic notification delivery and email verification are enabled, while the existing email address remains active when a new address is pending verification.*

The Authentication methods page shows that email messages are sent using Cognito, with the sender address `no-reply@verificationemail.com` and the SES Region set to Asia Pacific (Singapore). The SMS configuration fields display dashes. The Console also indicates that additional service dependencies must be completed to configure SMS.

![Email configuration and SMS status](../../../../images/cognito-email-sms-settings.png)

*Figure 5.3.3.5. Email delivery uses the Cognito email service in the Singapore Region; the SMS configuration fields have not been populated on this screen.*

## c. Password Policy

The initial Authentication methods screen displays a minimum password length of 8 characters, with requirements for digits, special characters, uppercase letters, and lowercase letters. Temporary passwords set by administrators expire after 7 days. The same screen indicates that passkey verification is set to Preferred.

![Initially displayed password and passkey policy information](../../../../images/cognito-auth-methods-before-edit.png)

*Figure 5.3.3.6. The Authentication methods screen displays an 8-character minimum password length, four character-type requirements, and a 7-day temporary password validity period.*

In the subsequent editing screen, **Custom** mode was selected, and the minimum password length was set to **12** characters. Digits, uppercase letters, and lowercase letters were selected, while the special character requirement was not selected. The temporary password validity period remained at 7 days, and the password reuse limit field was left blank. The Console subsequently reported that the password policy had been updated successfully; however, the confirmation screenshot does not display the saved values again.

![Password policy values in the editing screen](../../../../images/cognito-password-edit.png)

*Figure 5.3.3.7. The editing screen shows a minimum password length of 12 characters, with digits, uppercase letters, and lowercase letters selected; special characters were not selected.*

## d. App Client and Authentication Flows

The app client is named `offboarding-gatekeeper-dev-web-client`. Its details page does not display a client secret (the value is shown as `-`).

In the authentication flows editing screen, the selected options include username/password authentication (`ALLOW_USER_PASSWORD_AUTH`), Secure Remote Password (SRP) authentication (`ALLOW_USER_SRP_AUTH`), and retrieving tokens from an existing authenticated session (`ALLOW_REFRESH_TOKEN_AUTH`). Choice-based sign-in, server-side authentication using administrator credentials, and the custom authentication flow were not selected. The two token exchange options for delegation and impersonation were also not selected in the editing screenshots.

![Authentication flows in the app client editing screen](../../../../images/cognito-app-client-flows.png)

*Figure 5.3.3.8. The app client editing screen shows username/password, SRP, and refresh-token authentication selected.*

The token validity settings displayed in the app client configuration are as follows: authentication flow session **3 minutes**, refresh token **5 days**, access token **60 minutes**, and ID token **60 minutes**. Both **Enable token revocation** and **Prevent user existence errors** were enabled. The AWS Console subsequently reported that the app client had been updated successfully.

![Token validity and app client security settings](../../../../images/cognito-app-client-token-settings.png)

*Figure 5.3.3.9. Session and token validity settings, along with the two enabled security options, in the editing screen.*

![AWS Console confirms successful app client update](../../../../images/cognito-app-client-updated.png)

*Figure 5.3.3.10. The AWS Console confirms that the `offboarding-gatekeeper-dev-web-client` app client was successfully updated.*

![App client information in the AWS Console](../../../../images/cognito-app-client-details.png)

*Figure 5.3.3.11. The app client details page displays its name, token validity settings, and the listed authentication flows.*

The app client details screenshot lists **Choice-based sign-in**, **Secure remote password (SRP)**, and **Get user tokens from existing authenticated sessions**. However, the Choice-based sign-in option does not match the `ALLOW_USER_AUTH` checkbox, which was left unselected in the editing screen. Therefore, this report preserves the information shown on each screen separately and does not draw a conclusion about the final state of this option.

## e. Creating User Groups

The final list displays three user groups:

| Group | Description | Precedence |
|---|---|---|
| `finance` | `Finance users.` | Not set |
| `hr` | `Human Resources users.` | Not set |
| `it` | `Information Technology users.` | Not set |

![List of three Cognito user groups](../../../../images/cognito-groups-final.png)

*Figure 5.3.3.12. The three groups `finance`, `hr`, and `it` are present in the user pool; precedence has not been configured.*

## f. Creating Users in the User Pool

Three accounts were created in the `User pool - kvqv6u` user pool: `test-finance@example.com`, `test-hr@example.com`, and `test-it@example.com`. The user creation screenshots show that each email address was marked as verified.

The **Don't send an invitation** option was selected in the screenshots for creating the Finance and HR users. The IT user creation screenshot does not display the Invitation message section. Temporary password values are omitted from this report.

![Creating the test-finance user](../../../../images/cognito-create-finance-user.png)

*Figure 5.3.3.13. The email `test-finance@example.com` was entered and marked as verified during user creation.*

![Creating the test-hr user](../../../../images/cognito-create-hr-user.png)

*Figure 5.3.3.14. The email `test-hr@example.com` was entered and marked as verified during user creation.*

![Creating the test-it user](../../../../images/cognito-create-it-user.png)

*Figure 5.3.3.15. The email `test-it@example.com` was entered and marked as verified during user creation.*

The user list displayed after creation shows all three users in the **Enabled** state, with Email verified set to **Yes** and Confirmation status set to **Force change password**.

![List of the three Cognito users](../../../../images/cognito-users-final-list.png)

*Figure 5.3.3.16. The final user list displays three enabled users with verified email addresses and a requirement to change their passwords.*

## g. Adding Users to Groups

The success notifications in the AWS Console confirm that each user was added to the corresponding group:

| Email | User ID (`sub`) | Group |
|---|---|---|
| `test-finance@example.com` | `897a05fc-d0b1-7042-37a4-5e290526138f` | `finance` |
| `test-hr@example.com` | `499a35fc-30e1-7025-7118-d59567048e14` | `hr` |
| `test-it@example.com` | `89ea958c-d041-70c1-61b5-d1c1ebe1acec` | `it` |

![Confirmation of adding the Finance user to the group](../../../../images/cognito-finance-user-group-added.png)

*Figure 5.3.3.17. The Console confirms that user `897a05fc-d0b1-7042-37a4-5e290526138f` was successfully added to the `finance` group.*

![Confirmation of adding the HR user to the group](../../../../images/cognito-hr-user-group-added.png)

*Figure 5.3.3.18. The Console confirms that user `499a35fc-30e1-7025-7118-d59567048e14` was successfully added to the `hr` group.*

![Confirmation of adding the IT user to the group](../../../../images/cognito-it-user-group-added.png)

*Figure 5.3.3.19. The Console confirms that user `89ea958c-d041-70c1-61b5-d1c1ebe1acec` was successfully added to the `it` group.*

## h. Summary of Results and Evidence Limitations

| Item | Results shown in the screenshots |
|---|---|
| User pool and application | The Console confirms the creation of the `User pool - kvqv6u` user pool and the `offboarding-gatekeeper-dev-web-client` SPA application; React was selected in the Quick setup guide. |
| Sign-in and registration | Email was selected as the sign-in identifier and required attribute; self-registration was not selected in the user pool creation wizard. |
| Email verification | Cognito automatically sends email verification and confirmation messages; the previous email address remains active while a new address is pending verification. |
| Password policy | The editing screen shows a 12-character minimum, with digits, uppercase letters, and lowercase letters required, while the special character requirement was not selected. The Console confirmed a successful update, but the saved policy was not displayed again after saving. |
| App client | No client secret is displayed; session validity is 3 minutes, refresh token validity is 5 days, and access/ID token validity is 60 minutes. Token revocation and prevention of user existence errors are enabled. |
| Users | `test-finance@example.com`, `test-hr@example.com`, and `test-it@example.com` were created. All three are displayed as Enabled, with verified email addresses and Force change password status. |
| Groups | The `finance`, `hr`, and `it` groups were created without configured precedence. The Console confirms that each user was added to the corresponding group with the same name. |

The screenshots confirm that the users were created and added to their respective groups. However, they do not show that the users completed their first sign-in or changed their passwords, nor do they confirm that the React application was successfully integrated with Cognito.

The Return URL field in the application creation wizard only displays the prefix `https://`; the complete URL is not visible in the screenshot. In addition, the Choice-based sign-in status differs between the app client details page and the editing screen, as described above.