<img width="566" height="316" alt="image" src="https://github.com/user-attachments/assets/ec884bcf-b270-41fc-9e4a-66e07555f5eb" /># LoanScope — Loan Portfolio & Risk Analytics Dashboard

A Power BI report that gives lending teams a consolidated, real-time view of loan portfolio health tracks funding, repayment, and risk (Good vs. Bad loans). 



<img width="565" height="317" alt="LoanScope 1" src="https://github.com/user-attachments/assets/3d2d7b83-4f47-4c61-8e87-e30d1569eeaa" />


<img width="566" height="316" alt="LoanScope 2" src="https://github.com/user-attachments/assets/e7dcac02-e8a1-4eed-9148-ff12b4d710e9" />

## Problem Statement

Lending teams need a single, real-time view of loan portfolio health to identify risk early and guide credit decisions. Without a consolidated view, it's difficult to see how funded amounts, repayment performance, and applicant risk profiles (DTI, interest rate, loan purpose) are trending month over month or to separate healthy ("Good") loans from underperforming ("Bad" / charged-off) ones.

LoanScope solves this by consolidating loan application, funding, and repayment data into two focused views: a portfolio-health summary and an applications/demographics overview — enabling faster, more confident credit decisions.

## Dashboards
### 1. Portfolio Summary

High-level KPIs and risk segmentation for the overall loan book.

KPI cards: Total Loan Applications, Total Funded Amount, Total Amount Received, Avg. Interest Rate, Avg. DTI — each with MoM % and MTD change

Good vs. Bad Loan split: donut charts showing issued %, applications, funded amount, and amount received for each segment

Loan Status table: Fully Paid / Charged Off / Current, broken out by total and MTD funded/received amounts, avg. interest rate, and avg. DTI

### 2. Applications Overview

Trends and borrower characteristics driving the portfolio.

Applications by Month — line chart showing application growth trend

Applications by Purpose — debt consolidation, credit card, home improvement, etc.

Applications by Term — 36 vs. 60 month split

Applications by Employment Length — bar chart, <1 to 10+ years

Applications by Home Ownership — RENT / MORTGAGE / OWN (treemap)


Both pages share slicers for State, Grade, and Good vs. Bad Loan, so any filter selection stays consistent across both views.

### Navigation

In-report navigation buttons let users move between the Portfolio Summary and Applications Overview pages without using the page tabs. 

## Tech Stack
Power BI Desktop

Power Query





(e.g. MIT — update as appropriate)
