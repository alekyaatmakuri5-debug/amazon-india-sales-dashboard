# amazon-india-sales-dashboard
Student: Atmakuri Alekya | Tool used: Excel

1. Project overview

This project turns 10,000 Amazon India orders from January 2024 to August 2026 into a one-page Excel dashboard. It is made for Ravi, a manager without a technical background, so he can see sales and profit, category and product performance, order status and revenue loss, payment and fulfilment channels, and state-wise performance in one place.

2. Dataset

10,000 rows and 13 columns: Order_ID, Order_Date, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status and Ship_State.
Date range: 1 January 2024 to 30 August 2026 (32 months).
Sections of the brief on the dashboard:
Overall sales and profit (totals, average order value, margin, monthly trend): Section 1.
Category and product performance (sales, profit and units by category, top 10 products): Section 2.
Order status and revenue loss (order counts, return and cancellation rates, returns and cancellations by category): Section 3.
Payment and fulfilment (sales and profit by method): Section 4.
Geographic performance (sales, profit and orders by state): Section 5.

4. Data preparation
Checks done:
No missing values in any of the 13 columns.
No duplicate Order_IDs and no fully duplicate rows.
All 10,000 dates are valid. Order_Date is stored as text, and I kept it that way.
Total_Sales_INR equals Quantity × Unit_Price_INR × (1 − Discount_Pct) on every row, to within ₹1.
No negative profit, and profit is never higher than sales.
Fields I created (Data sheet, columns N and O, as formulas):
Year = VALUE(LEFT(Order_Date, 4))
Month = LEFT(Order_Date, 7)
Cancelled and returned orders: I included them in Total Sales and Total Profit, because the source file records them as orders. The "Sales Lost" KPI shows their sales value (₹1.56 Cr, 10.0% of sales), so the revenue loss is visible. Return and cancellation rates use all orders as the denominator.
5. KPI definitions
Total Sales = SUM of Total_Sales_INR, shown in crore (÷ 10,000,000)
Total Profit = SUM of Profit_INR, shown in crore
Total Orders = COUNT of order rows
Total Units Sold = SUM of Quantity
Average Order Value = Total Sales ÷ Total Orders
Profit Margin % = Total Profit ÷ Total Sales
Return Rate % = Returned orders ÷ Total orders
Cancellation Rate % = Cancelled orders ÷ Total orders
Sales Lost = Sales of Cancelled orders + Sales of Returned orders

Every KPI is a formula (SUMIFS or COUNTIFS on the Data sheet), filtered by the Year and Category selectors on the Dashboard sheet.

5. Dashboard preview
Dashboard
6. Key findings
Sales are flat, not growing. Sales were ₹5.70 Cr in 2024 and ₹5.74 Cr in 2025, and 2026 (January to August) is on a similar pace at ₹4.14 Cr.
Electronics & Mobiles drives the business. It makes up 79.3% of sales (₹12.36 Cr), and its five products are the five best-selling products.
About ₹1.56 Cr (10.0% of sales) is lost to cancellations (5.0% of orders) and returns (4.9%). Electronics has the highest return rate (5.4%), and its returned sales are ₹0.64 Cr, which is 81% of all returned sales.
Merchant (FBM) is the weakest fulfilment channel. Only 78.4% of its orders were delivered, against 81.5% overall, and its profit margin is 20.3%, against 21.3% overall.
Three states give almost half of sales. Maharashtra, Karnataka and Delhi produce 49.0% of sales.
7. Recommendations
Reduce returns on Electronics & Mobiles. Returns there cost ₹0.64 Cr, so cutting the 5.4% return rate protects the most revenue. The dataset has no return reasons, so collect them first and check for patterns such as packaging or wrong items.
Set a delivery standard for Merchant (FBM) sellers, or move high-volume products to Amazon (FBA). FBA orders were delivered at 82.0%, and FBM lost ₹0.20 Cr to cancellations and returns on 980 orders.
Track growth monthly. Since sales have been flat for two years, set a monthly sales target and review the trend chart each month. Kerala and Rajasthan together make up only 8.5% of sales, so they are good places to test targeted promotions.
8. How to use the dashboard
Open dashboard/Amazon_India_Dashboard.xlsx in Excel. The Dashboard sheet opens first.
Year (cell C4): choose All, 2024, 2025 or 2026 from the dropdown.
Category (cell C5): choose All or one of the five categories from the dropdown.
All KPI cards, the order status counts and all charts update when you change either filter.
The Data sheet holds the original dataset with two helper columns. The Calculations sheet holds the summary tables behind the charts. You don't need to edit either sheet.
9. Limitations
The dataset has no return or cancellation reasons, so the dashboard shows how much revenue is lost but not why.
Profit is used as given. There is no cost breakdown, so margin differences cannot be explained by cost.
2026 covers January to August only, so year-on-year comparisons with 2026 are partial.
The geography view covers the 10 states in the file, not all of India.
Margins are between about 20% and 22% in every group, so the dataset shows little difference in profitability between categories, payment methods, fulfilment methods or states.
The category, product, state and payment lists are fixed when the workbook is built, and the formulas cover only the current 10,000 rows. New data will not appear automatically.
