# Sales Data Cleaning and Quality Assessment



##### **Problem Summary**



The company exported order data from multiple internal systems, resulting in inconsistencies in the raw dataset. The dataset contains issues such as inconsistent text formatting, inconsistent data formats, duplicate records, missing values, invalid discount values, mismatches in sales and profit calculations and order/payment status inconsistencies.



The objective of this project was to clean, validate, and standardized the data set to improve data quality and prepare it for accurate reporting and business analysis.





##### **Dataset Description**



The raw dataset contains order-level customer information, product details, shipping information, sales, cost, profit, discount, payment status and order status.



The cleaned dataset also includes additional validation and calculated fields created during the cleaning process to support business reporting.





##### **Tools Used**



* Microsoft Excel 2019
* Pivot Tables
* Sorting and Filtering



###### **Excel function used**



* TRIM()
* PROPER()
* IF()
* COUNTIF()
* VALUE()
* ISNUMBER()
* ROUND()
* Find and Replace





##### **Cleaning Steps Performed**



The following cleaning activities were completed:



* Standardized text formatting and remove extra spaces.
* Converted text-based dates into a consistent DD-MM-YYYY format.
* Replaced missing Region values with "Unknown"
* Replaced missing Ship Mode values with "Unknown"
* Replaced missing Discount values with 0
* identified and flagged duplicate records.
* Validated Discount values and flagged invalid entries.
* Validated Shipping dates.
* Calculated Shipping Delay Days.
* Created calculated Sales, Profit, and Profit Margin fields.
* Created a validation flag and data quality assessment.



Detailed cleaning activities documented in **Output/Cleaning log.md.**



##### **Business Rules Applied**



The following business rules are implemented:

* Cancelled orders were excluded from completed sales reporting.
* Failed payment orders were excluded from completed sales reporting
* Refunded orders were identified and summarized separately.
* Invalid discount values were flagged.
* Records with Ship Date Earlier than Order Date were flagged for review.





##### **Summary of Data Quality Issues Found**



The primary data quality issues identified include:



* Missing Values
* Duplicate Records
* Duplicate Order IDs
* Invalid Discount Values
* Date inconsistencies
* Text formatting inconsistencies
* Sales and profit calculation mismatches
* Order and Payment status inconsistencies





##### **Summary of final Pivot Reports**



* Sales and Profit by Region
* Sales and Profit by Category and Sub-Category
* Order count by Ship Mode
* Profit Margin by Customer Segment
* Refunded, Cancelled and Failed Orders by Region
* Monthly Sales Trend





##### **Key Business Insights**



The clean dataset enables accurate business reporting by:



* Providing standardized regional sales analysis
* Identified the most profitable product categories and sub-categories.
* Comparing shipping mode usage across orders
* Measuring profitability across customer segments
* Separately tracking refunded, cancelled and failed orders
* Monitoring monthly sales performance trends.





##### **Assumptions and Limitations**



###### **Assumptions**



* Missing Discount values were treated as 0.
* Missing Region values were classified as "Unknown".
* Missing Ship Mode values were classified as "Unknown".
* flagged records were retained for transparency and audit purposes.







###### **Limitations**

###### 

* External systems were not available to validate customer and product information.
* Duplicate detection was limited to the available dataset.
* Business assumptions were applied where source information was missing.





##### **Repository Structure**



part1\_data\_cleaning/

├── data/

│   ├── raw\_orders.xlsx

│   └── cleaned\_orders.xlsx

├── outputs/

│   ├── data\_quality\_report.xlsx

│   ├── pivot\_summary.xlsx

│   └── cleaning\_log.md

├── screenshots/

│   ├── raw\_data\_preview.png

│   ├── cleaned\_data\_preview.png

│   ├── pivot\_summary\_1.png

│   └── pivot\_summary\_2.png

└── README.md





##### **Screenshots Included** 



* Cleaned Dataset
* Data Quality Report
* Pivot Summary Reports
* Key validation flags
* Final business insights





##### **Project Deliverables**



* Clean dataset
* Data Quality Report
* Pivot Summary
* Cleaning Log
* Project README





























































































##### 









































&#x20;









































* 



























