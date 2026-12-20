---
title: "Amazon API Gateway"
date: 2026-12-20
weight: 5
chapter: false
pre: " <b> 5.3.5. </b> "
---

# 5.3.5. Creating an HTTP API with Amazon API Gateway

The API was configured in the AWS Console in the Singapore Region (`ap-southeast-1`) to forward HTTP requests to the Lambda function `offboarding-gatekeeper-dev-api`.

## a. Selecting the API Type and Initial Configuration

On the Create API page, **HTTP API** was selected as the API type. The API name entered in the wizard was `offboarding-gatekeeper-dev-http-api`, and the IP address type was set to **IPv4**.

![Selecting the HTTP API type](../../../../images/api-gateway-http-api-type.png)

*Figure 5.3.5.1. Selecting HTTP API from the available API Gateway types.*

![API name and IP address type](../../../../images/api-gateway-config.png)

*Figure 5.3.5.2. The API was named `offboarding-gatekeeper-dev-http-api`, with IPv4 selected as the IP address type.*

## b. Defining Routes and Lambda Integration

Four routes were configured in the wizard, and each route selected `offboarding-gatekeeper-dev-api` as its integration target:

| Method | Resource path | Integration target |
|---|---|---|
| `POST` | `/departures` | `offboarding-gatekeeper-dev-api` |
| `GET` | `/departures/{departureId}` | `offboarding-gatekeeper-dev-api` |
| `POST` | `/departures/{departureId}/tasks/{taskId}/complete` | `offboarding-gatekeeper-dev-api` |
| `POST` | `/departures/{departureId}/tasks/{taskId}/waive` | `offboarding-gatekeeper-dev-api` |

![Four routes in the HTTP API creation wizard](../../../../images/api-gateway-routes-setup.png)

*Figure 5.3.5.3. Four routes were configured to invoke the same Lambda function, `offboarding-gatekeeper-dev-api`.*

## c. Configuring the Stage and Creating the API

In the wizard, the stage was named `dev`, and **Auto-deploy** was enabled. The Review and create page displayed the API name, IPv4 configuration, Lambda integration, four routes, and the `dev` stage. The AWS Console subsequently confirmed that the API was created successfully with API ID `3winvwsc90`.

![Dev stage with Auto-deploy enabled](../../../../images/api-gateway-stage-dev.png)

*Figure 5.3.5.4. The `dev` stage was configured with Auto-deploy enabled in the creation wizard.*

![API configuration review page](../../../../images/api-gateway-review.png)

*Figure 5.3.5.5. The Review and create page displays the Lambda integration, routes, and `dev` stage.*

![AWS Console confirms API creation](../../../../images/api-gateway-created.png)

*Figure 5.3.5.6. The Console confirms the creation of `offboarding-gatekeeper-dev-http-api`, with API ID `3winvwsc90`.*

## d. Creating a JWT Authorizer Linked to Amazon Cognito

An authorizer named `CognitoJwtAuthorizer` was created using the **JWT** authorizer type. The identity source was configured as `$request.header.Authorization`. The following issuer URL was entered:

```text
https://cognito-idp.ap-southeast-1.amazonaws.com/ap-southeast-1_G2P3FBCsJ
```

The audience was set to the app client ID `aush3gbrhr8ms443kjn1ec6c`.

![JWT authorizer configuration](../../../../images/api-gateway-jwt-authorizer-config.png)

*Figure 5.3.5.7. The authorizer retrieves tokens from the Authorization header and validates them against the specified issuer and audience.*

The AWS Console confirmed that the `CognitoJwtAuthorizer` authorizer had been created.

![Authorizer successfully created](../../../../images/api-gateway-authorizer-created.png)

*Figure 5.3.5.8. The Console confirms the successful creation of `CognitoJwtAuthorizer`.*

## e. Authorizer Attachment Status for Routes

After the authorizer was created, the captured Authorization pages showed that **no authorizer had been attached** to the following routes:

- `POST /departures`
- `POST /departures/{departureId}/tasks/{taskId}/complete`
- `POST /departures/{departureId}/tasks/{taskId}/waive`

On these screens, `CognitoJwtAuthorizer` appeared in the list of available options, and the **Attach authorizer** button was still displayed. The screenshots do not show the authorizer status of `GET /departures/{departureId}`. Therefore, it is not possible to conclude that all four routes were protected.

![No authorizer attached to POST departures](../../../../images/api-gateway-post-departures-auth.png)

*Figure 5.3.5.9. The `POST /departures` route displays “No authorizer attached”.*

![No authorizer attached to POST complete](../../../../images/api-gateway-post-complete-auth.png)

*Figure 5.3.5.10. The `POST /departures/{departureId}/tasks/{taskId}/complete` route has no authorizer attached.*

![No authorizer attached to POST waive](../../../../images/api-gateway-post-waive-auth.png)

*Figure 5.3.5.11. The `POST /departures/{departureId}/tasks/{taskId}/waive` route has no authorizer attached.*

## f. Configuring CORS for the HTTP API

One Console screenshot displays an empty CORS configuration: no Allowed Origins, Allowed Headers, or Allowed Methods are configured. Expose Headers is also empty, Max-Age is **0 seconds**, and Allow Credentials is set to **No**.

![Empty CORS configuration in the AWS Console](../../../../images/api-gateway-cors-empty.png)

*Figure 5.3.5.12. The CORS screen displays no configured allowed origins, headers, or methods.*

The CORS configuration form displays the following values:

| CORS property | Displayed value |
|---|---|
| Allowed origin | `http://localhost:5173` |
| Allowed headers | `authorization`, `content-type` |
| Allowed methods | `GET`, `POST`, `OPTIONS` |
| Expose headers | None |
| Max-Age | **300 seconds** |
| Allow credentials | **No** (`false`) |

![CORS configuration form](../../../../images/api-gateway-cors-form.png)

*Figure 5.3.5.13. The CORS form displays the localhost origin, two request headers, three methods, and a Max-Age of 300 seconds.*

Another Console screenshot displays these values in the Configure CORS section. However, the stage dropdown is set to `-`, and the **Deploy** button is still visible. This screenshot records the configuration on the API page but does not show that the CORS settings were deployed to a specific stage.

![CORS values displayed on the API Gateway page](../../../../images/api-gateway-cors-configured-view.png)

*Figure 5.3.5.14. The CORS page displays the origin, headers, methods, and Max-Age of 300 seconds; no stage is selected on this screen.*

The AWS CLI command `apigatewayv2 get-api`, used to retrieve `CorsConfiguration` for API `3winvwsc90` in `ap-southeast-1`, returned the following configuration:

```json
{
  "AllowCredentials": false,
  "AllowHeaders": [
    "authorization",
    "content-type"
  ],
  "AllowMethods": [
    "GET",
    "POST",
    "OPTIONS"
  ],
  "AllowOrigins": [
    "http://localhost:5173"
  ],
  "MaxAge": 300
}
```

![AWS CLI CorsConfiguration query result](../../../../images/api-gateway-cors-cli-result.png)

*Figure 5.3.5.15. AWS CLI returns the API's `AllowOrigins`, `AllowHeaders`, `AllowMethods`, `AllowCredentials`, and `MaxAge` configuration.*

Another Console screenshot displays **No Origins are allowed** under Allowed Origin, while the two headers, three methods, and Max-Age of 300 seconds remain visible. This state differs from the configuration form and the `get-api` result described above. Therefore, these screenshots are recorded as separate Console states rather than being combined into a single configuration.

![Another CORS Console view showing no Allowed Origin](../../../../images/api-gateway-cors-no-origin-view.png)

*Figure 5.3.5.16. One Console state displays no Allowed Origin, although the headers and methods are still listed.*

## g. Summary of Results and Evidence Limitations

| Item | Results shown in the screenshots |
|---|---|
| API type | HTTP API |
| Name and ID | `offboarding-gatekeeper-dev-http-api`; ID `3winvwsc90` |
| IP address type | IPv4 |
| Integration | All four routes point to the Lambda function `offboarding-gatekeeper-dev-api` |
| Stage | `dev`, with Auto-deploy enabled in the creation wizard |
| JWT authorizer | `CognitoJwtAuthorizer`; identity source `$request.header.Authorization`; Cognito issuer and app client audience configured |
| Route authorization status | The three POST routes listed above were captured without an attached authorizer; the authorization status of the GET route is not shown |
| CORS | The CLI `get-api` result displays origin `http://localhost:5173`, headers `authorization` and `content-type`, methods `GET`, `POST`, and `OPTIONS`, Max-Age 300, and Allow Credentials false. However, another Console screenshot displays `No Origins are allowed`. |

The screenshots confirm the creation of the API and authorizer, but they do not include an endpoint invocation result or an API response. Therefore, they do not demonstrate that the API was successfully tested.

For CORS, the CLI confirms the configuration at the API level at the time of the query. The Console screenshot with the stage set to `-` does not confirm that the configuration was deployed to a specific stage. In addition, another Console screenshot displays an origin status that differs from the CLI result.