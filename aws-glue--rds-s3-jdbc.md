1. Create RDS own VPC and subnet and routing tables
2. Open inbound rule 
3. Create S3 bucket keep your pyspark scripts ,jdbc drivers,csv,etc4. Create VPS s3 endpoint for VPS and gateway
5. Configure AWS Glue connection 
6. Test connection  

**Note :**
Now you can customize your own configuration to connect to MySQL 8 and other newer databases from AWS Glue Jobs.
1.	Download the JDBC driver for MySQL 8
2.	Upload to S3
3.	Create a JDBC connection to your database via Glue - Tables - Connections (Note this will not work using the "test connection" since the latest version supported is (currently) 5.7
4.	Edit the Glue Job - Dependent jars path - e.g. s3://yourS3bucket/path/mysql-connector-java-8.0.21.jar
5.	Modify the Glue Job e.g. Python script


- https://aws-dojo.com/ws33/labs/configure-glue/