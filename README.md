# 🏦 U.S. Bank Loan Analytics Dashboard

### *38,576 loan applications. $435.8M funded. $473.1M received. Which loans are turning bad?*

> An interactive two-page Power BI report that tracks the health of a U.S. loan portfolio: how much was lent, how much has come back, and where the risk sits.

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://app.powerbi.com/reportEmbed?reportId=6c3954d3-ce15-48f1-b903-2f0a7b499dfa&autoAuth=true&ctid=44d1289c-73eb-47ef-8f06-ed782f44c700)
![DAX](https://img.shields.io/badge/DAX-Measures-blue?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-Banking%20%26%20Finance-orange?style=for-the-badge)

🔗 **[Open the report in Power BI](https://app.powerbi.com/reportEmbed?reportId=6c3954d3-ce15-48f1-b903-2f0a7b499dfa&autoAuth=true&ctid=44d1289c-73eb-47ef-8f06-ed782f44c700)** (sign-in with access required)

---

## 📊 Portfolio at a Glance

| 📄 Applications | 💰 Funded | 💵 Received | 📈 Avg Interest | ⚖️ Avg DTI |
|:---:|:---:|:---:|:---:|:---:|
| **38,576** | **$435.8M** | **$473.1M** | **12.05%** | **13.33%** |

| Loan Quality | Share | Applications | Funded | Received |
|---|:---:|:---:|:---:|:---:|
| ✅ Good (Fully Paid or Current) | **86.18%** | 33,243 | $370.2M | $435.8M |
| ❌ Bad (Charged Off) | **13.82%** | 5,333 | $65.5M | $37.3M |

---

## 🖥️ Dashboard Preview

### Summary: portfolio health and loan quality
![Summary page](summary.png)

### Overview: trends and borrower profile
![Overview page](overview.png)

---

## 📌 Business Questions
- How many applications were received, how much was funded, and how much was repaid?
- What share of loans are good versus bad?
- How do interest rate and debt-to-income (DTI) differ by loan status?
- How do applications vary by month, state, term, home ownership and purpose?

---

## 💡 Key Insights
- ⚠️ Charged-off loans returned **$28.2M less** than was funded.
- 📅 Monthly applications rose from **2,332** in January to **4,314** in December.
- 💳 Debt consolidation is the top purpose with **18,214** applications (about 47%).
- ⏱️ **73.2%** of applications are 36-month loans.
- 🗺️ California leads with **6,894** applications, then New York (3,701) and Florida (2,773).

---

## 🛠️ What I Built

| Step | Details |
|---|---|
| 🧹 Data preparation | Cleaned and loaded the Excel data using Power Query, including checks for duplicate IDs and null values |
| 🧩 Data modeling | Added a `Good_Vs_Bad_Loan` conditional column from loan status |
| 🧮 DAX measures | Total applications, funded amount, amount received, average interest rate, average DTI, good and bad loan percentages |
| 📑 Summary page | KPI cards, good vs bad loan donuts, comparisons by loan status |
| 🌎 Overview page | Monthly trend, state map, breakdowns by term, home ownership and purpose |
| 🎛️ Interactivity | Grade and purpose slicers, page navigation, reset filters button |

**Data quality:** all 38,576 loan IDs are unique. The source `EMP_TITLE` column has 1,438 blank values and is not used in the dashboard.

---

## 📂 Repository

| File | Contents |
|---|---|
| `Finance Analytics Dashboard.pbix` | Power BI report (open in Power BI Desktop) |
| `financial_loan_data.zip` | CSV export of the source Excel data (23 columns, loans issued in 2021) |
| `summary.png`, `overview.png` | Dashboard screenshots |

---

## 👤 About Me

**Lourdu Bala Showry Kata**  
M.S. Information Systems (Data Analytics), Central Michigan University | GPA 3.98

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lourdu-bala-showry-k)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/showrybala64-cyber)
[![Portfolio](https://img.shields.io/badge/Portfolio-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)](https://lourdu-bala-showry-k.netlify.app)

---

*Built as a learning project*
