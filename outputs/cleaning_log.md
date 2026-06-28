# Data Cleaning Log



##### List of Issues Found



The following data quality issues were identified during the data cleaning process.



* Inconsistent date formats in Order Date and Ship Date Fields.
* Exact Duplicate Records. 
* Duplicate Order IDs.
* Missing Value in Region.
* Missing Value in Ship Mode.
* Missing Value in Discount.
* Leading and trailing spaces in text fields.
* Inconsistent capitalization and formatting in Customer Name, Region, Category, Sub-Category, Payment Status and Order Status fields.
* Invalid discount values, including negative discounts.
* Ship date occurring before order dates.
* Business status records requiring special handling (Cancelled, Failed Payments, Refunded).



##### Cleaning Actions Performed



###### Text Standarization

###### 

* Applied TRIM() to remove leading and trailing spaces.
* Applied PROPER() to Standardised text capitalisation.
* Used Find and Replace to correct inconsistent values and formatting.
* Standardise customer name Values to remove spacing and inconsistencies.
* Standardised Region Values

  * east  to East
  * EAST to East
  * south to South



* Standardised Category Values:

  * OFFICE SUPPLIES to Office Supplies



* Standardised Sub-Category Values:

  * MACHINES to Machines

* Standardised status Values:

  * failed to Failed
  * PENDING to pending
  
* Reviewed and standardised Customer Name, City, State, Segment, Category, Sub-Category, Region, Ship mode, Payment status, and Order Status fields.
* Converted text values stored as text into a valid date format.
* Standardise the Order Date and Ship Date columns to a consistent DD-MM-YYYY format for accurate analysis and Reporting.
* Blank Region Records were standardised by assigning the value "Unknown" to maintain reporting consistency.





###### Duplicate Handling 

###### 

* Exact duplicate rows were identified and flagged.
* Duplicate order IDs were identified and flagged.
* Duplicate records were retained for transparency and review rather than deleted.





###### Validation Checks



* Created a discount flag to identify:

  * Negative Discount
  * Discount above Range
  * Missing discount filled as 0
  * Valid discount



* Created a date issue flag to identify:

  * Ship Date Earlier Than The Order Date.
  * Valid Date Records.
* Calculated Shipping Delay Days for operational analysis.



###### Business Rule Processing



* Created an order Payment Flag to classify:

  * Cancelled Orders
  * Failed Payments
  * Refunded Orders
  * Valid Orders
* Columns Created

  * Region Clean
  * Ship Mode Clean
  * Cleaned Discount
  * Discount Flag
  * Date Issue Flag
  * Shipping Delay Days
  * Order Payment Flag
  * Calculated Sales
  * Calculated Profit
  * Profit Margin
  * Order Month
  * Order Year
  * Data Quality Flag





###### Excel Functions and Tools Used



* Text Cleaning and Standardisation

  * TRIM()
  * PROPER()
  * Find and Replace
* Missing Value Handling

  * IF
  * COUNTIF()
* Duplicate Detection

  * COUNTIF()
* Date Validation and Quality Checks

  * IF()
  * ISNUMBER()
  * VALUE()
  * ROUND()
* Reporting and Analysis

  * Pivot Tables
  * Sorting and Filtering





###### Business Rules Applied



* Cancelled orders should not contribute to completed sales summaries.
* Failed payment orders should not be included in completed sales summaries.
* Refunded orders must be summarised separately.
* Missing Region values were classified as "Unknown"
* Missing Ship Mode  values were classified as "Unknown"
* Missing Discount values were treated as 0
* Negative discount and excessive discount values were flagged for review.
* Records for Ship Date earlier than Order Date were flagged.





###### Assumptions Made



* Blank discount values indicate no discount and were replaced with 0
* Missing Region values were classified as "Unknown"
* Missing Ship Mode  values were classified as "Unknown"
* Existing sales and profit values were validated using calculated fields.
* Flagged records were retained in the dataset for transparency and auditability.





###### Records Removed



* No records were permanently removed from the dataset. We just cleaned and formatted the data.



###### Records Flagged



* Exact Duplicate rows 40
* Duplicate order IDs flagged for review
* Invalid discount records
* date issue records
* cancelled orders
* Failed payment orders
* Refunded Orders





###### Limitations of the Cleaning Process



* Duplicate detection was limited to available dataset fields.
* Business assumptions were applied where source data was missing.
* Flagged records were not manually verified against the operational system.
* Customer, product and geographic information could not be validated against external data sources.
* The cleaning process focused on data quality, reporting and analytical requirements.





























































* 
* 
* 
* 

































