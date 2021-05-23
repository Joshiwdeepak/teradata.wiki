# Performance 
1. **Teradata is a ANSI SQL compliant relational database platform and data modeling is very important. For analytic use cases, either Star schema or Snowflake schema normalized structure is preferred** Please remember the following while creating structures on Teradata or any relational database 
   * All columns that have metrics should be numeric so data can be summarized. 
   * Primary index is NOT same as Primary key. On Teradata, the Primary Index will influence the data distribution and can be multi-column. 
   * Partitioned Primary Index will further sort the data within the Primary Index and help with data selectivity 
   * AMP local row hash index are best and it reduces data movement. 4 table join can result in 4! permutations 
   * Antipattern - Not a good practice to create table with Sparse data in columns. For example, having a table with 500 columns and depending on values in one column, we decide which columns have data. This type of "unnormalized" data will be NON performant  
   * Antipattern - Don't use case statement or scalar functions in join conditions
   * **Data Modelling is important** -  [Example Datamodel]![](https://github.nwie.net/Nationwide/snowflake/blob/master/DataModel.JPG)
   * Run explain to analyze path optimizer will take. Steps with low confidence indicate that estimates are off. Run `diagnostics helpstats on for session` to determine what will help the optimizer
   * Incorrect statistics or NO statistics could badly influence Teradata optimizer to take incorrect path 
   * SET vs MULTISET table definitions 
   * Large inlist vs join to a table  
   * Product joins will increase number of resulting rows and should be avoided if possible.  
   * Columnar tables on Teradata are good when data has low cardinality 
   * Secondary Indexes can help on range queries when selectivity is good. Number of qualifying rows per block help decide whether secondary index will be used or not. If selectivity will result in reading more than 20% data in a block, optimizer will decide to use Full table scan. With 1% selectivity, optimizer will decide on NUSI and about .1 % selectivity dynamic bit map index  

2. It is recommended that we don’t have NULLs in the data. Please provide default values instead, so joins are efficient.  
3. Q tables

4. For large data loads or exports, it is recommended that engineers use utilities which work at block level. For streaming data source, TPT streams is recommended 
5. Processing 
   a) Before you run delete, run a select statement to confirm how many rows will be impacted. Change ‘delete from’ to select star from
   b) To check data in the table as of previous day, run the following sql. 

6. Data type 
Terdata also has special data types for JSON and XML data types 

### More details
•	Denormalization
•	Surrogate keys
•	Indexing
•	Partitioning
•	Views
•	Dimensionality
 
Class word standard 
| Data Types | Description |
| --- | ----------- |
|Numeric Data Types	|NUMBER	|Default precision and scale are (38,0).
|Numeric Data Types	|DECIMAL |	Synonymous with NUMBER.
|Numeric Data Types	|NUMERIC |	Synonymous with NUMBER.
|Numeric Data Types	|INT, INTEGER, BIGINT, SMALLINT|	Synonymous with NUMBER except precision and scale cannot be specified.
|Numeric Data Types	|FLOAT, FLOAT4, FLOAT8 [1]	
|Numeric Data Types	|DOUBLE [1]	|Synonymous with FLOAT.
|Numeric Data Types	|DOUBLE PRECISION [1]	|Synonymous with FLOAT.
|Numeric Data Types	|REAL [1]	|Synonymous with FLOAT.
|String & Binary Data Types	|VARCHAR	|Default (and maximum) is 16,777,216 bytes.
|String & Binary Data Types	|CHAR, CHARACTER	|Synonymous with VARCHAR except default length is VARCHAR(1).
|String & Binary Data Types	|STRING	|Synonymous with VARCHAR.
|String & Binary Data Types	|TEXT	|Synonymous with VARCHAR.
|String & Binary Data Types	|BINARY	
|String & Binary Data Types	|VARBINARY|	Synonymous with BINARY.
|Logical Data Types	|BOOLEAN	|Currently only supported for accounts provisioned after January 25, 2016.
|Date & Time Data Types	|DATE	|
|Date & Time Data Types	|DATETIME|	Alias for TIMESTAMP_NTZ
|Date & Time Data Types	|TIME	|
|Date & Time Data Types	|TIMESTAMP|	Alias for one of the TIMESTAMP variations (TIMESTAMP_NTZ by default).
|Date & Time Data Types	|TIMESTAMP_LTZ|	TIMESTAMP with local time zone; time zone, if provided, is not stored.
|Date & Time Data Types	|TIMESTAMP_NTZ|	TIMESTAMP with no time zone; time zone, if provided, is not stored.
|Date & Time Data Types	|TIMESTAMP_TZ	| TIMESTAMP with time zone.
|Semi-structured Data Types	|VARIANT	
|Semi-structured Data Types	|OBJECT	
|Semi-structured Data Types	|ARRAY	
|Geospatial Data Types	|GEOGRAPHY	

That is so funny! :joy:
## Connectivity Best practices 