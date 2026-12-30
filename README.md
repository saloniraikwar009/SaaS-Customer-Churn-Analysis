# SaaS Customer Churn Analysis

An interactive Power BI dashboard exploring customer churn, subscription patterns, engagement, and payment behavior.

## Project overview

The report summarizes 1,500 customers and highlights segments with higher observed churn rates. It contains two pages:

- **Executive Overview** — customer KPIs, churn by contract and subscription plan, churned monthly fees, and customer status distribution.
- **Churn Drivers** — churn rates by tenure, login activity, payment failures, and support tickets, with baseline insights and suggested actions.

## Dashboard preview

### Executive Overview

![Executive Overview](Executive_Overview.png)

### Churn Drivers

![Churn Drivers](Churn_Drivers.png)

## Key findings

- 122 of 1,500 customers churned, for an overall churn rate of **8.13%**.
- Churn was **25.84%** among customers with low login activity.
- Customers in the 0–6 month tenure group had **15.89%** churn.
- Churned monthly fees totaled **$6,482.74**.
- Support-ticket groups with 5 and 7 tickets had zero observed churn, with only 8 and 1 customers respectively. Interpret these small groups cautiously.

These are descriptive findings from the report's full customer population. The insights panel uses the all-customer baseline and does not change with slicers. The charts and KPIs respond to filters.

## Suggested actions

- Improve early customer onboarding.
- Re-engage customers with low login activity.
- Review payment recovery processes.

## Tools and report features

- Power BI Desktop
- DAX measures and calculated columns
- Interactive contract and subscription slicers
- KPI cards, bar charts, and a customer-status donut chart

## Open the report

1. Install Power BI Desktop on Windows.
2. Open `Customer_Churn_Dashboard_Verified.pbix`.
3. Start on **Executive Overview**, then open **Churn Drivers**.
4. Select a contract or subscription plan to explore filtered results. Use **Clear all slicers** to reset the page. In Desktop edit mode, Ctrl+click the button to run its action.

The report includes the imported data. Refreshing may require access to the original data source and updating its connection in Power BI Desktop.
