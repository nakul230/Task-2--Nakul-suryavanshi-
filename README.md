# Online Retail Dataset – Data Cleaning & Exploratory Data Analysis (EDA)

## Project Overview
This project explores an online retail orders dataset using Microsoft Excel. The workbook contains the source records and an exploratory data analysis report covering sales, products, customers, order status, payment methods, coupons, referral sources, and monthly trends.

## Dataset
- **Records:** 1,200
- **Columns:** 14
- **Date range:** 01 January 2023 to 30 June 2025
- **Unique customers:** 1,189
- **Products:** 7
- **Fields:** OrderID, Date, CustomerID, Product, Quantity, UnitPrice, ShippingAddress, PaymentMethod, OrderStatus, TrackingNumber, ItemsInCart, CouponCode, ReferralSource, TotalPrice.

## Data Preparation & Quality Checks
- Checked the dataset for missing values.
- Checked for exact duplicate rows and duplicate OrderID values.
- Verified data types, including the Date field.
- The dataset contains **309 blank CouponCode values (25.75%)**. These have been preserved as blank rather than guessed or replaced; they may indicate orders where no coupon was used.
- No exact duplicate rows were detected, and OrderID values are unique.
- The original source records are preserved in the `Source Data` worksheet. No records were removed for this EDA report.

## Exploratory Data Analysis Performed
1. **KPI summary:** total orders, revenue, average and median order value, units ordered, customers, and products.
2. **Numeric analysis:** descriptive statistics for Quantity, UnitPrice, ItemsInCart, and TotalPrice.
3. **Category analysis:** frequency and percentage distributions for products, payment methods, order status, coupon codes, and referral sources.
4. **Time analysis:** monthly order counts, revenue, and average order value.
5. **Product analysis:** order count, units sold, revenue, and average order value by product.
6. **Relationship analysis:** correlation matrix for numeric fields.
7. **Data quality:** missing-value summary and duplicate checks.
8. **Visualizations:** monthly revenue line chart and product revenue bar chart.

## Key Findings
- **Total orders:** 1,200
- **Total revenue:** 1,264,761.96
- **Average order value:** 1,053.97
- **Most frequently ordered product:** Printer (181 orders)
- **Highest revenue product:** Chair (195,620.11)
- **Most common order status:** Cancelled (250 orders)
- **Most common referral source:** Instagram (259 orders)

## Workbook Structure
| Worksheet | Description |
|---|---|
| EDA Summary | Main KPIs and key observations |
| Data Quality | Dataset-level validation checks |
| Missing Values | Missing-value count and percentage by column |
| Numeric Analysis | Descriptive statistics |
| Category Analysis | Category counts and percentages |
| Monthly Trends | Monthly orders, revenue, average order value, and chart |
| Product Analysis | Product-level sales summary and chart |
| Order Status | Order-status distribution |
| Payment Analysis | Payment-method distribution |
| Referral Analysis | Referral-source distribution |
| Coupon Analysis | Coupon usage distribution |
| Correlation | Correlation matrix of numeric columns |
| Source Data | Original dataset retained for reference |

## Tools Used
- Microsoft Excel
- Pivot-style grouping and summary tables
- Descriptive statistics
- Charts and correlation analysis

## How to Use
1. Open `Online_Retail_EDA_Report.xlsx` in Microsoft Excel.
2. Start with **EDA Summary** for the main results.
3. Explore the individual analysis worksheets for detailed distributions and trends.
4. Use **Source Data** to inspect the original order-level records.

## Repository Files
Recommended GitHub repository structure:

```text
online-retail-eda/
├── Dataset for Data Analytics.xlsx
├── Online_Retail_EDA_Report.xlsx
└── README.md
```

Keep your original dataset and any separately cleaned dataset as separate files if you want to show the before-and-after data preparation process. Update the filenames in this README to match the exact files you upload.

## Notes & Limitations
- The analysis describes the supplied dataset; it does not establish why a pattern occurred.
- Blank CouponCode values were not imputed.
- Revenue is calculated as the sum of the provided `TotalPrice` field. The workbook does not independently verify the business meaning or calculation of that field.
- Correlation indicates association, not causation.
