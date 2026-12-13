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
3. Once the fact table is identified, then combine dimensions into the fact table and drop any garbage columns 
4. Build relationships between the fact table and dimension tables
5. Finally, do polishing and apply naming conventions for the tables and the columns by following standards









 

