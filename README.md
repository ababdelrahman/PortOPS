# PortOPS

PortOps Assessment Document and Questions answers
Questions:
Data Warehousing
Explain the practical difference between SCD Type 1 and Type 2. Using examples from this assessment, justify where you applied each.

Answer:  SCD 1 only keep current data of dimension table and neglect the historical ones whiles SCD 2 keep the historical data or the changing behavior with adding new row for new record and deactivate the old ones as I have used scd2 in customer and customer so we can keep historical data of the customer so we can keep analyzing behavior If customer changed his tier does the activity increased or decreased based on the change is upgrade or downgrade also keeping the data in fact tables as the transaction happens then if the customer new data only exist so it can be misleading in historical data.


Why should a fact table reference a dimension via surrogate key rather than natural key? 
ANSWER 
first it support the scd like mentioned in previous example second its datatype int is faster in joining between tables not like natural keys like  customer code can be long strings also if a new customer added with same natural key as old inactive one it can be misleading if we used natural keys while surrogate prevent this misleading or duplication.



Give at least two reasons specific to your dim_customer implementation.
Your dim_date is bounded. What happens if a fact arrives with a date outside that range, and how would you design the pipeline to handle it without failure?
Answer:
date is bounded as if the customer changed I will save the change date in effective to so when I join with fact I get the right customer record during this transaction if transaction date between effective to and effective from and id matches so I will get this record.
if date come out of this range so I will get the max effective to date and match that customer. Create a conditional split if this happens then I will execute a query that assigns custoemrid value.



SSIS
Why is the built-in SSIS SCD Wizard not suitable for a production Type 2 load at scale? Give specific technical reasons.
Answer:
As it works row by row so the updating will take too much time if their a lot of changes
and not flexible during improvement and consumes a lot of memory as it lookup for all the data 



Describe how you would implement automated row-count reconciliation between source, staging, and target — including what should happen when counts disagree.
What is the role of a staging layer in a data warehouse load? What would go wrong if you loaded the Excel file directly into the final fact tables?

I will create variables like sourcecount destinationcount and add a row count in my flow one once data come from source and store the source count variable and another after loading in destination and counting rowsloaded during this etl dat and if there is mismatch I didn’t apply it before but It should raise an warning or error  or we can create a procedure that sends an email once this happen.

Power BI
Why does Power BI allow only one active relationship between two tables? What ambiguity would multiple active relationships create?
as the dax can’t know which table should be used for filter if have several dates like gatein and gateout
Explain the difference between USERELATIONSHIP and CROSSFILTER. When is each the right choice?
Use userelation if I want to keep the data model as it is except only for this measure to active this relation ship while crossfilter is used if I want to change direction of relation ship as I filter of fact and dim table affected
A business user reports that a KPI on the dashboard does not respect the date slicer. List the most likely causes in the order you would investigate them.


Project Steps:

Step1 Staging Warehouse ETL:
1.	I have created a staging data base that loads data from source as its I have converted the files into separated csv files due to an issue on my PC.
2.	I have checked for duplicates in each uploaded table in SSIS and counting rows came from source and loaded to destination created an etl date column for all tables to get the data load date and validate the source and destination rows.
3.	Inserted this into etl table that show source and destination and rows from source and rows from destination and etldate.
4.	Created views for making desired transformations or joins as these will be source of wh_tables as I have loaded all data from source as strings to avoid the formatting of date in localmachine and avoid the errors.


Step2 Warehouse:
1.	Created tables with desired columns and created surrogate keys for dimensions so it can be used in relation ship for performance and avoiding misleading rows if a dim changed like dim_customer 
2.	Created the ssis for loading dimensions first and applied scd2 Type for customerdim,Then loading was loading dimensions first then facts and the source was the views we made transformations on in staging DB.
3.	Checked for duplicates and counted source and destination rows and checked unlogical errors like dates and redirected these to error tables, created etl table like previous step
Step3  Dashboard:
1.	loaded data from warehouse as import query created dim_date in powerbi using calendar dax measure
2.	made relation ships in data model made some columns transformations in powerquery 
3.	added measured columns for one of the tables
4.	created measures used for meeting desired kpis.



 




	
