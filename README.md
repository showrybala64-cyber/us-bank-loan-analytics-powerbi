# Bank Loan Analytics Dashboard (Power BI)

An interactive two-page Power BI report that tracks the health of a U.S. loan portfolio: how much was lent, how much has come back, and which loans are turning bad.

[Open the report in Power BI](https://app.powerbi.com/reportEmbed?reportId=6c3954d3-ce15-48f1-b903-2f0a7b499dfa&autoAuth=true&ctid=44d1289c-73eb-47ef-8f06-ed782f44c700) (sign-in with access required)

## Dashboard

### Summary
![Summary page](summary.png)

### Overview
![Overview page](overview.png)

## Business questions
- How many applications were received, how much was funded, and how much was repaid?
- What share of loans are good (Fully Paid or Current) versus bad (Charged Off)?
- How do interest rate and debt-to-income (DTI) differ by loan status?
- How do applications vary by month, state, term, home ownership and purpose?

## Data
`financial_loan_data.zip` (CSV export of the source Excel file): 38,576 loan applications issued in 2021, 23 columns (issue date, loan status, grade, purpose, state, term, DTI, interest rate, loan amount, total payment and more).

## What I built
- Cleaned and loaded the Excel data using Power Query, including checks for duplicate IDs and null values
- Data quality: all 38,576 loan IDs are unique; the source file's `EMP_TITLE` column has 1,438 blank values, and it is not used in the dashboard
- Added a conditional column, `Good_vs_Bad_Loan`, from loan status
- Wrote DAX measures for total applications, funded amount, amount received, average interest rate, average DTI, and good and bad loan percentages
- **Summary page:** KPI cards, good vs bad loan donuts, and comparisons by loan status
- **Overview page:** monthly trend, state map, and breakdowns by term, home ownership and purpose
- Added grade and purpose slicers, page navigation and a reset filters button

## Key results

| Metric | Value |
|---|---|
| Loan applications | 38,576 |
| Total funded | $435.8M |
| Total received | $473.1M |
| Average interest rate | 12.05% |
| Average DTI | 13.33% |
| Good loans | 86.18% (33,243) |
| Bad loans | 13.82% (5,333) |

## Insights
- Charged-off loans were funded $65.5M but returned only $37.3M, a gap of about $28.2M.
- Monthly applications rose from 2,332 in January to 4,314 in December.
- Debt consolidation is the largest purpose with 18,214 applications (about 47%).
- 36-month loans make up 73.2% of applications.
- California has the most applications (6,894), followed by New York (3,701) and Florida (2,773).

## How to open
Download `Bank Loan Analytics Dashboard.pbix` and open it in Power BI Desktop.

## Acknowledgment
Built as a guided learning project following a YouTube tutorial.
