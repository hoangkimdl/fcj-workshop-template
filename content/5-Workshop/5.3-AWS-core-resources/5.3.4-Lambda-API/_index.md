---
title: "AWS Lambda"
date: 2026-12-20
weight: 4
chapter: false
pre: " <b> 5.3.4. </b> "
---

# 5.3.4. Deploying and Testing AWS Lambda for the API

## a. Creating the Lambda Function

In the AWS Console, in the Singapore Region (`ap-southeast-1`), the Function `offboarding-gatekeeper-dev-api` was created using the **Author from scratch** option. The Console subsequently displayed a notification confirming that the Function had been created successfully.

![Lambda Function creation form](../../../../images/lambda-function-create-form.png)

*Figure 5.3.4.1. The Author from scratch option and the name `offboarding-gatekeeper-dev-api` in the Function creation form.*

![AWS Console confirms successful Function creation](../../../../images/lambda-function-created.png)

*Figure 5.3.4.2. The AWS Console confirms that the `offboarding-gatekeeper-dev-api` Function was successfully created.*

In the Function configuration, the **Custom execution role** section displays `offboarding-gatekeeper-dev-lambda-role` as the selected role. This role is also described in Section 5.3.1 on IAM; the screenshot in this section records its selection in the Lambda configuration.

![Custom execution role selected for the Function](../../../../images/lambda-execution-role-setting.png)

*Figure 5.3.4.3. The `offboarding-gatekeeper-dev-lambda-role` was selected in the Function configuration.*

## b. Updating the Function Code and Configuration

The code update screen shows that the package `offboarding-gatekeeper-lambda.zip` was selected for upload, with a displayed file size of **19.44 MB**. After this step, the AWS Console reported that the Function had been updated successfully.

![ZIP package selected for the Lambda code update](../../../../images/lambda-package-selected.png)

*Figure 5.3.4.4. The `offboarding-gatekeeper-lambda.zip` package (19.44 MB) was selected in the code update dialog.*

![AWS Console confirms successful Function update](../../../../images/lambda-update-success.png)

*Figure 5.3.4.5. The AWS Console confirms that the `offboarding-gatekeeper-dev-api` Function was successfully updated.*

The runtime screen captured after the latest update displays the following configuration:

- Runtime: **Python 3.12**.
- Handler: `src.api.app.lambda_handler`.
- Architecture: **x86_64**.

An earlier runtime screenshot displayed the handler `lambda_function.lambda_handler`. However, the screenshot taken after the runtime update confirms that the currently displayed value is `src.api.app.lambda_handler`. This report uses the value shown in the latest screenshot and does not combine the two handler configurations.

![Runtime, handler, and architecture after the update](../../../../images/lambda-runtime-handler.png)

*Figure 5.3.4.6. The runtime screen after the update displays Python 3.12, handler `src.api.app.lambda_handler`, and architecture `x86_64`.*

The General configuration page displays the description **Handles employee offboarding API requests.**, memory allocation of **256 MB**, ephemeral storage of **512 MB**, a timeout of **15 seconds**, and SnapStart set to **None**.

![Basic Lambda Function configuration](../../../../images/lambda-basic-settings.png)

*Figure 5.3.4.7. The General configuration parameters displayed after the update.*

The Function has one environment variable:

| Key | Value |
|---|---|
| `TABLE_NAME` | `offboarding-gatekeeper-dev` |

![Lambda Function TABLE_NAME environment variable](../../../../images/lambda-table-environment-variable.png)

*Figure 5.3.4.8. The AWS Console displays `TABLE_NAME=offboarding-gatekeeper-dev`.*

On this page, the AWS Console also indicates that environment variables are encrypted at rest using the default Lambda service key.

In the local terminal, the screenshot records a handler check with the result `Lambda handler: OK` and a checklist check with the result `Checklist: OK - 8 tasks`. These are results from the displayed terminal checks; the screenshot does not show the execution of an entire test suite.

![Local handler and checklist validation results](../../../../images/lambda-local-handler-check.png)

*Figure 5.3.4.9. The terminal displays a valid handler and a checklist containing eight tasks.*

## c. Creating and Running a Lambda Test Event

In the Lambda Console, the test event `Offboarding-SmokeTest` was configured with **Synchronous** invocation and **Private** sharing settings. This is a test event created in the Lambda Console and does not provide evidence that API Gateway invoked the Function.

![Lambda test event configuration](../../../../images/lambda-test-event-settings.png)

*Figure 5.3.4.10. The `Offboarding-SmokeTest` test event uses synchronous invocation and Private sharing settings.*

The event JSON uses the API Gateway payload format **2.0**, with the route key `GET /__smoke_test_not_found` and the path `/__smoke_test_not_found`.

![Test event JSON](../../../../images/lambda-test-event-json.png)

*Figure 5.3.4.11. The test payload simulates a GET request to the route named `__smoke_test_not_found`.*

The AWS Console confirmed that the `Offboarding-SmokeTest` event had been saved.

![AWS Console confirms that the test event was saved](../../../../images/lambda-test-event-saved.png)

*Figure 5.3.4.12. The confirmation message indicating that the test event was successfully saved.*

When the event was executed, the Lambda Console displayed **Executing function: succeeded**. However, the handler response was HTTP `404`, with the message `API route not found.` Since the payload called a route named `__smoke_test_not_found`, this result demonstrates that the Function was successfully invoked and returned a response for an undefined route. It **does not** demonstrate that a valid business API request returned a successful `2xx` response.

![Lambda test event execution result](../../../../images/lambda-test-result.png)

*Figure 5.3.4.13. The invocation completed successfully, but the response was HTTP 404 with the message `API route not found.`*

## d. Results and Evidence Limitations

| Item | Results shown in the screenshots |
|---|---|
| Function | `offboarding-gatekeeper-dev-api` was created, and the AWS Console confirmed that the Function was successfully updated. |
| Runtime | Python 3.12, handler `src.api.app.lambda_handler`, and architecture `x86_64` in the screenshot taken after the update. |
| Configuration | 256 MB memory, 512 MB ephemeral storage, a 15-second timeout, and SnapStart set to None. |
| Execution role | The Lambda configuration displays `offboarding-gatekeeper-dev-lambda-role` as the selected role. |
| Environment variable | `TABLE_NAME=offboarding-gatekeeper-dev`; the Console indicates that environment variables are encrypted at rest using the default Lambda service key. |
| Local validation | The terminal displays `Lambda handler: OK` and a checklist containing eight tasks; the screenshot does not show the entire test suite. |
| Lambda test event | The private `Offboarding-SmokeTest` event was saved and executed synchronously. The invocation completed with an HTTP 404 response for a test route that does not exist. |

The screenshots do not demonstrate that API Gateway was integrated with the Function or that a business API route was successfully tested. Therefore, the HTTP `404` result from the test event is recorded as the observed response and is not treated as evidence of a successful API request.