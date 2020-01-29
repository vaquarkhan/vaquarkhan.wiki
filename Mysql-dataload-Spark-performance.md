
Direct CSV:

              DataFrameReader df = new DataFrameReader(spark).format("csv").option("header", true);
                Dataset<Row> set=df.load("s3n://"+this.accessId.replace("\"", "")+":"+this.accessToken.replace("\"", 
                  "")+"@"+this.bucketName.replace("\"", "")+"/"+this.filePath.replace("\"", "")+"");

              set.take(500)

With MySQL :

			Sring url ="jdbc:mysql://"+this.hostName+":3306/"+this.dataBaseName+"? 
                                   user="+this.userName+"&password="+this.password;

			SparkSession spark=StartSpark.getSparkSession();

			SQLContext sc = spark.sqlContext();

			DataFrameReader df = new DataFrameReader(spark).format("csv").option("header", true);
			Dataset<Row> set = sc
						.read()
						.option("url", url)
						.option("dbtable", this.tableName)
						.option("driver","com.mysql.jdbc.Driver")
						.format("jdbc")
						.load();
			set.take(500);



In above example reading csv is fast as compare to jdbc call


					Dataset<Row> set = sc
						.read()
						.option("partitionColumn", "foo")
						.option("numPartitions", "3")
						.option("lowerBound", 0)
						.option("upperBound", 30)
						.option("url", url)
						.option("dbtable", this.tableName)
						.option("driver","com.mysql.jdbc.Driver")
						.format("jdbc")
						.load();

       -  Need to create useranges with lowerBound / upperBound for performance enhancement



-----------------------
- https://github.com/awesome-spark/spark-gotchas/blob/master/05_spark_sql_and_dataset_api.md#parallelizing-reads
- https://dzone.com/articles/how-apache-spark-makes-your-slow-mysql-queries-10x
- https://stackoverflow.com/q/32188295
- https://stackoverflow.com/questions/39836279/spark-jdbc-df-limit-what-is-it-doing
- https://stackoverflow.com/questions/30983982/how-to-use-jdbc-source-to-write-and-read-data-in-pyspark
- 