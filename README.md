# Loan Portfolio Analysis Power Bi

An interactive loan portfolio analysis report built in Power BI. It loads a single loan dataset into a data model with 28 DAX measures and turns 38,576 loans into a self-service view of funding, repayment and risk, with every loan classified as Good or Bad.

> **Dataset:** sample loan data covering **38,576 loans** across **50 US states**, issued between **1 January and 12 December 2021**, with **24 source columns** per loan.

---

## 📊 Dashboard Preview

![LoanScope - Portfolio Summary](LoanScope%201.png)
![LoanScope - Applications Overview](LoanScope%202.png)

The report has two pages. **Portfolio Summary** shows the health of the loan book. **Applications Overview** shows who is borrowing and how demand is trending. State, Grade and Loan Status slicers let stakeholders explore the data without touching the underlying tables.

| Component | Type | What it shows |
|---|---|---|
| **Headline KPIs** | Cards | Total applications, funded amount, amount received, average interest rate and average DTI, each with month-to-date (MTD) and month-over-month (MoM) change |
| **Good vs. Bad Loan split** | Donut charts + cards | Share of loans in each category, with applications, funded amount and amount received for each |
| **Loan Status table** | Table | Fully Paid, Current and Charged Off loans with total and MTD funded and received amounts, interest rate and DTI |
| **Applications by Month** | Line chart | Application volume trend over the year |
| **Applications by Purpose** | Bar chart | Why borrowers take loans (debt consolidation, credit card, home improvement and more) |
| **Applications by Term** | Donut chart | 36-month vs. 60-month split |
| **Applications by Employment Length** | Column chart | Borrower employment history, under 1 year to 10+ years |
| **Applications by Home Ownership** | Treemap | Rent, Mortgage and Own |
| **State / Grade / Loan Status** | Slicers | Filter every visual on the page |

---

## 💼 Business Value

Lending teams need quick answers to basic questions: how healthy is the loan book, how much of the money funded is coming back, and which borrowers carry the most risk? When funding, repayment and borrower data sit in separate spreadsheets, each team ends up with its own definition of a "bad loan" and its own numbers. This project shows how one data model and one set of KPI definitions can replace that.

**What the dashboard delivers**

- **One consistent definition of risk.** Every loan is classified once (Fully Paid or Current is Good, Charged Off is Bad), so every page, card and chart uses the same logic.
- **Self-service reporting.** Managers can filter by state, credit grade or loan status in a click, instead of requesting a new report each time.
- **Built-in trend tracking.** Every headline KPI carries MTD and MoM change, so movement is visible without manual comparisons.
- **Funding and repayment side by side.** Amount funded and amount received sit next to each other for the whole book and for each segment, which makes recovery gaps easy to see.
- **Low barrier to adoption.** It runs in Power BI Desktop, which is free, and the model can be pointed at a different data source.

**Decisions it can support**

| Business question | Dashboard view | Example decision |
|---|---|---|
| Is the loan book healthy? | Good vs. Bad donuts and cards | Set risk appetite and provisioning levels |
| Are we getting our money back? | Funded vs. received on cards and the Loan Status table | Focus collections effort where the gap is largest |
| Which credit grades carry the most risk? | Grade slicer + Bad Loan share | Tighten or loosen policy for specific grades |
| Is pricing in line with risk? | Avg. interest rate and DTI with the Grade slicer | Review whether rates keep pace with losses |
| Is demand growing, and from where? | Applications by Month + State slicer | Plan underwriting capacity and regional focus |
| Who are we lending to, and why? | Purpose, Term, Employment Length, Home Ownership | Shape product design and marketing |

### Sample insights from the data

Figures come from the dataset in this repo. Unless marked †, they can be reproduced with the dashboard's cards, charts and slicers.

| Area | Finding |
|---|---|
| **Overall** | **38,576 loans** with **$435.8M funded** and **$473.1M received**, at an average interest rate of 12.1% and an average DTI of 13.3% |
| **Loan quality** | **86.2% Good** (33,243 loans) and **13.8% Bad** (5,333 loans). By status: Fully Paid 83.3%, Charged Off 13.8%, Current 2.8% |
| **Recovery on bad loans** | Charged-off loans received **$37.3M against $65.5M funded**, a net cash shortfall of about **$28.2M**. They represent 15.0% of all funded dollars |
| **Credit grade** | Charge-off rate climbs from **5.7% (Grade A)** to **31.3% (Grade G)**, while average interest rate rises from 7.4% to 21.4%. Grades A to C make up 75.9% of loans |
| **Term** † | **60-month loans charge off at 22.3%** vs. 10.7% for 36-month loans |
| **Geography** | California leads with 17.9% of loans, then New York (9.6%) and Florida (7.2%). The top five states account for 46.3% |
| **Loan purpose** | Debt consolidation accounts for **47.2%** of applications, followed by credit card (13.0%) and other (9.9%) |
| **Term mix** | 36-month loans make up 73.2% of applications and 60-month loans 26.8% |
| **Borrower profile** | Renters make up 47.8% of applications, mortgage holders 44.6% and owners 7.4%. Borrowers with 10+ years of employment are the largest group (23.0%) |
| **Growth** | Monthly applications grew from **2,332 in January to 4,314 in December**, an increase of about 85% |

> † Calculated from the underlying data. The Portfolio Summary page has no term filter, so this one cannot be reproduced there directly. See [Potential Enhancements](#-potential-enhancements).

> **Note:** Issue dates run through 12 December 2021, so December covers only part of the month and its MTD and MoM figures reflect that window. *Current* loans are still open, so the Good-loan share can shift as they mature.

---

## 🧱 Data Model & Workflow

```mermaid
flowchart LR
    A["CSV loan file<br/>38,576 rows · 24 columns"] --> B["Power Query<br/>import + data types"]
    B --> C["financial_loan<br/>+ Good vs Bad Loan column"]
    C --> D["Date Table<br/>DAX CALENDAR on issue_date"]
    C --> E["table_measures<br/>28 DAX measures"]
    D --> E
    E --> F["Visuals<br/>cards · donuts · charts · table"]
    F --> G["2 report pages<br/>Slicers + navigation"]
```

1. **Import & prepare** the loan CSV with Power Query and set data types for text, whole-number, decimal and date columns.
2. **Classify each loan** with a calculated column, `Good vs Bad Loan`: *Charged Off* is Bad, and *Fully Paid* or *Current* is Good.
3. **Add time intelligence** with a `Date Table` built from the earliest and latest loan issue dates, which powers MTD, prior-MTD and MoM calculations.
4. **Define every KPI once** as a DAX measure in a dedicated `table_measures` table, so all visuals share the same logic.
5. **Visualise** the measures across two report pages.
6. **Add interactivity** with State, Grade and Loan Status slicers, page navigation buttons and a custom report theme.

### Report guide

| Page | Purpose |
|---|---|
| `Portfolio Summary` | Headline KPIs, Good vs. Bad loan split and the Loan Status table |
| `Applications Overview` | Applications by month, purpose, term, employment length and home ownership |

### Model guide

| Table | Purpose |
|---|---|
| `financial_loan` | Loan-level fact table loaded from the CSV, plus the `Good vs Bad Loan` calculated column |
| `Date Table` | Calendar from the first to the last loan issue date, used for time intelligence and the monthly trend |
| `table_measures` | Holds all 28 DAX measures |

### Measure families

| Group | Measures |
|---|---|
| **KPI totals** | `total_loan_appl`, `total_funded_amt`, `total_received_amt`, `avg_interest_rate`, `avg_DTI` |
| **Time intelligence** | `MTD_`, `PMTD_` and `MOM_` versions of each KPI (15 measures) |
| **Good loans** | `good_loan_appl`, `good_loan_funded_amt`, `good_loan_received_amt`, `good_loan_per` |
| **Bad loans** | `bad_loan_appl`, `bad_loan_funded_amt`, `bad_loan_received_amt`, `bad_loan_per` |

---

## 🧮 DAX Highlights

Measures are shown as used in the report.

**Loan classification** (calculated column): turns raw loan status into a Good or Bad flag that every measure can filter on.

```dax
Good vs Bad Loan =
SWITCH(
    TRUE(),
    ISBLANK(financial_loan[loan_status]), "(Blank)",
    financial_loan[loan_status] IN { "Charged Off" }, "Bad Loan",
    financial_loan[loan_status] IN { "Current", "Fully Paid" }, "Good Loan",
    financial_loan[loan_status]
)
```

**Core KPIs**

```dax
total_loan_appl    = COUNT( financial_loan[id] )
total_funded_amt   = SUM( financial_loan[loan_amount] )
total_received_amt = SUM( financial_loan[total_payment] )
avg_interest_rate  = AVERAGE( financial_loan[int_rate] )
avg_DTI            = AVERAGE( financial_loan[dti] )
```

**Date table** built from the data, so the calendar always matches the loan period.

```dax
Date Table = CALENDAR( MIN( financial_loan[issue_date] ), MAX( financial_loan[issue_date] ) )
```

**Month-over-month pattern**: compares month-to-date with the same point in the prior month. The same four-measure pattern is applied to applications, funded amount, amount received, interest rate and DTI.

```dax
MTD_funded_amt  = CALCULATE( TOTALMTD( [total_funded_amt], 'Date Table'[Date] ) )

PMTD_funded_amt = CALCULATE( [total_funded_amt],
                      DATESMTD( DATEADD( 'Date Table'[Date], -1, MONTH ) ) )

MOM_funded_amt  = ( [MTD_funded_amt] - [PMTD_funded_amt] ) / [PMTD_funded_amt]
```

**Good vs. Bad loan measures**: `CALCULATE` swaps the filter on the classification column, so any KPI can be split by loan quality.

```dax
bad_loan_funded_amt = CALCULATE( [total_funded_amt], financial_loan[Good vs Bad Loan] = "Bad Loan" )

bad_loan_per = CALCULATE( [total_loan_appl], financial_loan[Good vs Bad Loan] = "Bad Loan" )
               / [total_loan_appl]
```

---

## 🛠️ Skills Demonstrated

| Category | Skills |
|---|---|
| **Data preparation** | Power Query CSV import, data type conversion, source management |
| **Data modelling** | Fact table, date table, dedicated measures table, calculated columns |
| **DAX** | `CALCULATE`, `SWITCH`, `TOTALMTD`, `DATESMTD`, `DATEADD`, `CALENDAR`, time-intelligence patterns |
| **Analysis** | Good vs. Bad loan segmentation, credit grade and state analysis, funded-vs-received recovery analysis, trend analysis |
| **Dashboard design** | KPI cards, donut, bar, column, line and treemap charts, slicers, page navigation, custom theme |
| **Business communication** | Turning raw loan data into KPIs and decision-ready views |

---

## 🚀 Getting Started

**Requirements:** [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).

1. Download **`Loan Analysis.pbix`** from this repository.
2. Open it in Power BI Desktop. The saved data source path points to the author's machine, so re-point it: **Home → Transform data → Data source settings → Change Source…**, then select **`Loan Analysis Raw Data.csv`**.
3. Click **Close & Apply** to refresh the model.
4. Use the page navigation buttons to switch between pages, and the State, Grade and Loan Status slicers to explore the data.

> **Tip:** Slicers are set per page and are not synced, so a selection on one page does not carry over to the other.

---

## 📁 Repository Structure

```text
loan-portfolio-analysis-powerbi/
├── Loan Analysis.pbix            # Final report: data model, DAX measures, visuals
├── Loan Analysis Raw Data.csv    # Source loan data
├── images                        # Dashboard screenshots
    └── Portfolio-summary.png     
    └── Application-overview.png
└── README.md
```

---

## 🔭 Potential Enhancements

- Add a **bad-loan rate by term and by purpose** view, since the data suggests both affect risk.
- **Sync the slicers** across pages so a filter selection carries through the whole report.
- Use fields that are in the data but not yet in the report: **annual income, installment, sub-grade and verification status**.
- Add **delinquency tracking** (30/60/90+ days past due) for earlier warning than charge-offs. This needs days-past-due data, which this dataset does not contain.
- Connect a **live data source** (SQL or similar) with scheduled refresh in Power BI Service, and add **row-level security** for regional or branch views.

---

## 👤 Author

**Riffansari** · [GitHub](https://github.com/riffansari)

<!-- Add your LinkedIn or email here -->

*This project uses sample data for portfolio and learning purposes.*
