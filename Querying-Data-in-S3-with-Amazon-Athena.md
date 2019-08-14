Learning Objectives
check_circle
Create a Table from S3 Bucket Metadata
keyboard_arrow_up
Navigate to Amazon Athena
Under Database > Tables, select Create Table > from S3 bucket data.
Step 1: Name and Location:
Database: aws_service_logs
Table: cf_access_optimized
Location: s3://Name of the generated S3 bucket/ (including trailing slash)
Step 2: Data Format
Select Parquet
Step 3: Columns
Bulk add columns using this data:
time timestamp, location string, bytes bigint, requestip string, method string, host string, uri string, status int, referrer string, useragent string, querystring string, cookie string, resulttype string, requestid string, hostheader string, requestprotocol string, requestbytes bigint, timetaken double, xforwardedfor string, sslprotocol string, sslcipher string, responseresulttype string, httpversion string
Step 4: Partitions
Column Name: year, Column Type: string
Column Name: month, Column Type: string
Column Name: day, Column Type: string
Click Create table
Click Run query on the generated SQL statement. Ensure the S3 bucket location in the query matches the one generated in your lab environment.
check_circle
Add Partition Metadata
keyboard_arrow_up
Open a new query tab
Run the following query: MSCK REPAIR TABLE aws_service_logs.cf_access_optimized
Verify the partitions were created with the following query: SELECT count(*) AS rowcount FROM aws_service_logs.cf_access_optimized. You should see 207535 rows present in the table.
Run the following query: SELECT * FROM aws_service_logs.cf_access_optimized LIMIT 10
check_circle
Query the Total Bytes Served in a Date Range
keyboard_arrow_up
Perform the following query:
SELECT SUM(bytes) AS total_bytes
FROM aws_service_logs.cf_access_optimized
WHERE time BETWEEN TIMESTAMP '2018-11-02' AND TIMESTAMP '2018-11-03'
Observe the value for total_bytes equals 87310409