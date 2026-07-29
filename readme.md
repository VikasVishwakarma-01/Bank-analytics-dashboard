# Bank Loan Analytics Dashboard

## 📊 Project Overview

A Power BI dashboard analyzing **38,576 loan records** to monitor bank portfolio health, identify risk patterns, and track KPIs for lending decisions.

## 📈 Dataset

- **Records:** 38,576 loans
- **Features:** 23 attributes (loan amount, interest rate, grade, DTI, status, etc.)
- **Time Period:** 2021 onwards
- **Source:** Financial_loan_data.xlsx

## 🎯 Key KPIs Tracked

- Total Loan Amount & Amount Received
- Average Interest Rate & Debt-to-Income Ratio
- Loan Status Distribution (Fully Paid, Current, Charged Off)
- Default Rate by Grade, State, and Purpose

## 📊 Dashboard Components

### Dashboard 1: Summary (Executive Overview)

- **KPI Cards:** Total funded amount, received amount, avg interest rate, DTI
- **Loan Status Distribution:** Bar chart showing Fully Paid vs. Current vs. Charged Off
- **Grade Distribution:** Treemap showing risk tier concentration
- **Purpose Analysis:** Top 10 loan purposes by amount
- **Monthly Trends:** Time series for issued vs. received amounts
- **Filters:** Grade, Home Ownership, Verification Status, State, Date Range

### Dashboard 2: Overview (Detailed Analysis)

- **Grade vs. Interest Rate:** Scatter plot showing risk-return relationship
- **Top States:** Geographic distribution of loan concentration
- **Employment Impact:** Employment length vs. loan amount & default %
- **Monthly Issues & Collections:** Trend analysis
- **Home Ownership Risk:** Status breakdown by housing segment
- **Verification Strategy:** Verification status vs. loan performance

## 🛠️ Technical Stack

- **Data Source:** Excel (XLSX)
- **ETL:** Power Query (M Language)
- **Modeling:** Star Schema (Fact + Dimension tables)
- **Analytics:** DAX measures (charged-off %, YoY growth, averages)
- **Visualization:** Power BI Desktop
- **Colors:** Dark theme (#0B0D12, #F5A524 gold accents)

## 💡 Key Findings

✅ **Charge-off concentration:** Grade G (highest risk) has 3x default rate vs. Grade A  
✅ **Loan purpose insight:** Debt Consolidation dominates (~35%); Educational loans lowest default (~2%)  
✅ **Employment correlation:** Borrowers with 5+ years employment show 45% lower default  
✅ **Verification ROI:** Source Verified loans perform 10% better than Not Verified  
✅ **Geographic risk:** [State-specific insights from Dashboard 2 analysis]

## 📁 Files Included

- `Bank_Loan_Analytics_Dashboard.pbix` - Main Power BI file
- `Financial_loan_data.xlsx` - Raw data (38.5K rows)
- `Bank_Loan_Description.pdf` - Data dictionary
- `Problem_Statement.pptx` - Requirements & KPIs
- `README.md` - This file

## 🚀 How to Use

1. Open `Bank_Loan_Analytics_Dashboard.pbix` in Power BI Desktop
2. Data auto-loads from embedded Excel source
3. Use slicers to filter by Grade, State, Verification Status, Date Range
4. Navigate between Dashboard 1 (Summary) and Dashboard 2 (Overview)
5. Click charts to cross-filter other visuals

## 🎓 Design Decisions

- **Star Schema:** Normalized fact table (Loans) + dimension tables for scalability & security
- **Treemap for Grade:** Efficiently shows risk hierarchy; bubble size = loan concentration
- **Stacked Bar for Status:** Displays trend; enables drill-down into specific statuses
- **Dual-Axis Charts:** Compare disbursement vs. collection metrics on same timeline
- **100% Stacked Bar:** Normalizes home ownership segments for fair comparison

## 📊 Data Quality

- Removed null MEMBER_ID records
- Standardized date formats & trimmed whitespace
- Validated TOTAL_PAYMENT ≤ (INSTALLMENT × TERM)
- Cross-checked loan status consistency

## 🔄 Key DAX Measures

```dax
Total Funded Amount = SUM('Loans'[LOAN_AMOUNT])
Charged Off % = DIVIDE(COUNTA(Loans[ID] where Status="Charged Off"), COUNTA(Loans[ID]))
Avg Interest Rate = AVERAGE('Loans'[INT_RATE])
Average DTI = AVERAGE('Loans'[DTI])
```

