PRDA-04 CUSTOMER DATA ANALYSIS – SUBMISSION GUIDE

FILES:
1. PRDA_04_Customer_Data_Analysis_Report.pdf – final analysis report.
2. PRDA_04_Customer_Data_Analysis_Presentation.pptx – PPT submission.
3. Charts/ – PNG charts/screenshots.
4. cleaned_customer_data.csv – cleaned data with Revenue and Age_Group.
5. README_and_PowerBI_Guide.txt – Power BI/Tableau dashboard setup and interview notes.

POWER BI:
Import cleaned_customer_data.csv.
Calculated column:
Revenue = quantity * price

Recommended KPI cards:
Total Revenue = SUM(Revenue)
Units Sold = SUM(quantity)
Transactions = DISTINCTCOUNT(invoice_no)
Customers = DISTINCTCOUNT(customer_id)

Slicers:
Gender, Age_Group, Category, Payment_Method, Shopping_Mall, invoice_date.

Recommended visuals:
Revenue by Category; Units by Gender; Revenue by Gender; Revenue by Age_Group;
Payment Method; Revenue by Shopping Mall; Category vs Gender; Category vs Age_Group;
Monthly Revenue trend.

INTERVIEW EXPLANATION:
“I analyzed customer shopping data from Istanbul malls using Python and Power BI/Tableau. I calculated revenue from quantity and price, created age groups, compared gender, age, category and payment behaviour, and built visual dashboards. The main findings were that female customers generated the highest revenue, Clothing was the top category, the 21–30 age group led sales, and Cash was the most common payment method. I also tested payment-method relationships and found no meaningful dependence on the main customer dimensions.”
