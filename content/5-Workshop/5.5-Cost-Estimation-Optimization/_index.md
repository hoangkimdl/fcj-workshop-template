---
title: "Cost Estimation and Optimization"
date: 2026-12-20
weight: 50
chapter: false
pre: " <b> 5.5. </b> "
---

# 5.5. Cost Estimation and Optimization

This section records the figures displayed in **Billing and Cost Management** at the time the screenshots were captured and proposes cost monitoring approaches for Offboarding Gatekeeper-Lite. Billing Home and the Credits page in the screenshots are set to **Global**, so these figures represent account-level data rather than costs specific to the application. The screenshots do not include filters by service, tag, or stack. Therefore, the displayed totals cannot be used to determine the exact costs of individual Lambda functions, DynamoDB, API Gateway, or other resources.

## 5.5.1. Costs and Forecasts on Billing Home

Billing Home records a **Month-to-date cost** of **$29.00**. The cost for the same period last month was also **$29.00** for the date range **Nov 1–15**, representing a **0%** change compared with the corresponding period. The **Total forecasted cost for current month** is **$54.84**, while **Last month's total cost** is **$29.41**. The Console displays a forecast for the current month that is **86% higher** than last month's total cost.

| Billing Home metric | Value shown | Description |
|---|---:|---|
| Month-to-date cost | $29.00 | Cost recorded in the current month at the time of capture. |
| Cost for the same period last month | $29.00 | The Console explicitly identifies the comparison period as Nov 1–15. |
| Change compared with the same period last month | 0% | The displayed MTD cost is unchanged. |
| Total forecasted cost for current month | $54.84 | Forecast of the current month's total cost; not the final monthly bill. |
| Last month's total cost | $29.41 | Total cost for the previous month as displayed on Billing Home. |
| Forecast change compared with last month | +86% | Percentage increase displayed by Billing Home. |

![Billing Home showing MTD cost, monthly forecast, budget status, and cost anomalies](../../../images/cost-account-summary.png)

*Figure 5.5.1. Billing Home displays an MTD cost of $29.00, a monthly forecast of $54.84, two active budgets in the OK state, and no detected cost anomalies during the displayed MTD period.*

At the time of capture, the **Cost monitor** section displayed **2 active budget(s)** with an **OK** status. The anomaly section displayed **None detected** for the MTD period and **1 monitor(s) active**. These figures represent the monitoring status at the time of capture and do not guarantee that costs will remain unchanged or that no anomalies will occur in subsequent billing periods.

## 5.5.2. Account Credits

The Credits page displays the following figures in its Summary section:

| Credits metric | Displayed value |
|---|---:|
| Total available credit | $137.91 |
| Total amount used | $62.09 |
| Total estimated amount remaining | $108.88 |
| Total estimated amount used | $91.12 |

The AWS Console notes that estimated values are updated approximately every 24 hours, while the total figures are updated when the monthly bill is finalized. Therefore, the values above represent a snapshot at the time of capture and should not be directly added to or subtracted from the forecast to derive the net cost of the application.

![Credits summary showing available and used balances](../../../images/cost-credits-summary.png)

*Figure 5.5.2. The Credits page displays the available credits, amount used, and two estimated values.*

The list records **6 active credits**. One visible entry is named **Explore AWS: Launch an instance using EC2**, with an issued value of **$20.00**, a start date of **10/08/2026**, an expiration date of **10/08/2027**, and an **Active** status. This is one credit entry in the list, not the complete set of six credits.

![An active EC2 credit with its start and expiration dates](../../../images/cost-active-credit-example.png)

*Figure 5.5.3. The EC2 credit entry displays a value of $20.00, an Active status, and its validity period.*

## 5.5.3. Estimating Application-Specific Costs

The two available Billing screenshots do not separate costs by workload. To calculate costs specifically for Offboarding Gatekeeper-Lite, expenses should be categorized by service, tag, or resource scope in Cost Explorer, using the same date range when comparing different billing periods.

Consistent tags, such as `Project=OffboardingGatekeeper` and `Environment=dev`, can be applied to resources that support tagging. The corresponding cost allocation tags should then be activated in Billing. The resulting data should be checked to ensure that it appears in the reports before being used for cost allocation.

When preparing the report, the following items should be clearly distinguished:

- **Incurred costs:** The MTD amount, together with the start and end dates of the comparison period.
- **Forecast:** The current month's forecast, explicitly identified as an estimate that may change.
- **Credits:** The available, used, and estimated credit amounts should be reported separately; credits should not be treated as list prices or service-level costs.
- **Scope:** Account-level total costs should be distinguished from costs successfully filtered for the application.

Based on the available screenshots, the account-level cost and forecast figures described in Section 5.5.1 can be reported. However, the available data is insufficient to calculate the application's total cost or provide a service-by-service cost breakdown.

## 5.5.4. Cost Optimization Recommendations for Offboarding Gatekeeper-Lite

The following items are proposed optimization approaches that should be evaluated. The provided screenshots do not demonstrate that these changes have been implemented or have generated actual savings.

1. **Monitor cost trends and budgets.** Maintain the two active budgets, review the service scope and alert thresholds of each budget, and examine the $54.84 forecast because it is higher than the previous month's total of $29.41, even though the MTD cost is unchanged compared with the same period last month. Use Cost Explorer to identify the services or resource groups contributing to the increase before making adjustments.

2. **Apply tags for cost allocation.** Use consistent project and environment tag conventions for Lambda, DynamoDB, API Gateway, Cognito, SNS, EventBridge Scheduler, and CloudWatch where supported. After activating the cost allocation tags, wait for the data to become available before using them to calculate project-specific costs.

3. **Review the Sweeper schedule.** The `offboarding-gatekeeper-dev-sweeper-hourly` schedule is currently Enabled. Verify that its execution frequency meets the reminder SLA. Reduce the frequency only after evaluating its impact on notification latency and the timely identification of due tasks.

4. **Measure and optimize Lambda using actual metrics.** Monitor duration, billed duration, memory utilization, and invocation count before changing the configuration. Set a timeout that is sufficient for valid scan operations, rather than increasing it beyond what is necessary. Lambda costs should not be inferred solely from the configured memory allocation or timeout.

5. **Reduce unnecessary queries and logs.** Maintain queries that use appropriate keys or indexes for Sweeper operations instead of scanning the entire table when unnecessary. Configure CloudWatch Logs retention according to operational and audit requirements. Retain the logs needed for investigation while avoiding storage of test logs beyond the required retention period.

6. **Clean up development resources after testing.** When demonstrations or verification activities are no longer required, inventory the development resources and clean them up according to the stack or deployment method used. Before deleting resources, check their dependencies and identify any data that must be retained to avoid affecting an environment that is still in use.

## 5.5.5. Conclusion and Data Limitations

The screenshots show an account-level MTD cost of **$29.00**, a current-month forecast of **$54.84**, two budgets in the **OK** state, one active cost anomaly monitor, and separate available and estimated credit balances on the Credits page.

These figures serve as reference data at the time of capture. Since no Cost Explorer report filtered by tag, service, or stack is available, this section does not claim that $29.00 or $54.84 represents the cost of Offboarding Gatekeeper-Lite alone, nor does it present any assumed monetary savings.