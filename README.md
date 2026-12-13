# Advanced-Data-Modeling-with-Star-Schema
## Overview
This project provides a step-by-step guide to transforming a messy data model with poor performance, structure, and relationships into a healthy model ready for reporting.
1. First steps involve preparing & exploring the messy model, understanding the business and data to spot dimensions & facts
2. The second step involves building dimensions, grouping tables for one entity, and  reshaping into clean dimensions
3. The third step involves building the fact table from the details and connecting the dimensions to create a star schema 
4. The last step involves adding a date dimension, building measures, adding row-level security to the data model, and then doing final tests to validate the whole data model 

## Approach
### Disorganized, unstructured set of tables   
The dataset was initially unstructured, containing numerous disconnected tables across orders, shipments, invoices, payments, campaigns, inventory, and security systems, with poor relationships and minimal data governance

#### Disorganized Data Model
<img width="1768" height="856" alt="Messy Data Model SS" src="https://github.com/user-attachments/assets/a07ee32a-775a-41ce-95a3-c642f471c916" />

### Power Query- Data Modeling, Data Transformation & Setting Standards
Organizing tables into dimension, fact, junk dimension, and support folder. The support folder contains tables that don't belong to neither fact or dimension tables, like the security table.
1. Collect every table that describes it, and consolidate them into a single dimension like (dim_product) by doing split, merge, append, pivot, unpivot, and drop any garbage columns. Repeat the same step over and over for each dimension table  
2. Extracting dimension tables from facts, creating new tables to map between fact & dimensions by data enhancement
3. Once the fact table is identified, combine dimensions into the fact table and drop any garbage columns 
4. Build relationships between the fact table and dimension tables
5. Create shared dimensions and connect shared dimensions between multiple fact tables
6. Do polishing and apply naming conventions for the tables and columns by following standards
 
#### Healthy Data Model
<img width="1765" height="870" alt="Healthy Star Schema" src="https://github.com/user-attachments/assets/ddc15729-8f6a-45ed-94e7-d1567cf17222" />


### Validating the numbers in the report view.
<img width="807" height="757" alt="Validation" src="https://github.com/user-attachments/assets/f371db31-21c4-4db4-97e8-adf9a472b6b9" />

## Securing data model — Row-level Security
#### Security requirement
Sales date is restricted by reason. Each user may view only sales for their reason.
Build a relationship between the security and dim_customer tables
Create roles in Manage Roles and write DAX for dynamic row-level security.

<img width="1287" height="697" alt="RLS" src="https://github.com/user-attachments/assets/15b73083-d9eb-4532-959f-3d5f068b6c72" />

### Final Result
Data model with a clean, healthy star schema where fact tables are surrounded by dimensions, every relationship and filter is going in the right direction, the numbers are protected for fast performance with accurate results 

### Source data set:
https://academy.datawithbaraa.com/digital-products/enrolled/955781?flash=checkout.already_purchased_error

### Power BI Data Modeling Dashboard
https://app.powerbi.com/groups/me/modeling/3ee57788-8935-412c-8de5-7953d01df3ad/modelView?experience=power-bi











 

