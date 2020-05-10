
- https://docs.databricks.com/data/data-sources/sql-databases.html
       
val sqlContext = new SQLContext(sc)

val dataframe_mysql = sqlContext
    .read.format("jdbc")
    .option("driver", "com.mysql.jdbc.Driver")
    .option("url", url)
    .option("dbtable", "MyTable")
    .option("user", "MyUser").option("password", "MyPwd")
    .load()

        dataframe_mysql.registerTempTable("MyTable")

       val lastNames = dataframe_mysql.sqlContext.sql("select lastName from MyTable")


      // without pushdown predicates
      .option("dbtable", "MyTable")

      // with pushdown predicates
      .option("dbtable", "(select lastName from MyTable) as T")


Example :+1: 

                val jdbcDF = 
                       spark.read.format("jdbc")
                      .options( 
                           Map("url" ->  "jdbc:mysql://192.168.0.31:3306/testdb? 
                                user=root&password=","root"->"convertToNull",
                               "dbtable" -> "cmanalytics.demo_call_stats", 
                               "fetchSize" -> "10000",
                                "partitionColumn" -> "newpartition",
                                "lowerBound" -> "0",
                                "upperBound" -> "4",
                                "numPartitions" -> "4"))
                              .load()

                       jdbcDF.createOrReplaceTempView("call_stats")

                       val sqlDF = sql("select Count(*), classification_id from test_table where campaign_id = 77 group by 
                                   classification_id")

                           sqlDF.show()
--------------------------------------------------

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

 - Every time use the JDBC driver to access a large table  should specify the partitioning strategy
         otherwise it will create a DataFrame/RDD with a single partition and will overload the single JDBC connection.

                   sqlctx.read.jdbc(
                        url = "<URL>",
                        table = "<TABLE>",
                        columnName = "<INTEGRAL_COLUMN_TO_PARTITION>", 
                        lowerBound = minValue,
                        upperBound = maxValue,
                        numPartitions = 20,
                        connectionProperties = new java.util.Properties()
                    )
   
- If you don't have an uniformly distributed integral column you want to create some custom partitions by 
  specifying custom predicates (where statements). 
    For example let's suppose you have a timestamp column and want to partition by date ranges:


                  val predicates = 
                    Array(
                        "2015-06-20" -> "2015-06-30",
                        "2015-07-01" -> "2015-07-10",
                        "2015-07-11" -> "2015-07-20",
                        "2015-07-21" -> "2015-07-31"
                         )
                      .map {
                       case (start, end) => 
                      s"cast(DAT_TME as date) >= date '$start'  AND cast(DAT_TME as date) <= date '$end'"
                      }

                     predicates.foreach(println)



                   sqlctx.read.jdbc(
                          url = "<URL>",
                          table = "<TABLE>",
                          predicates = predicates,
                          connectionProperties = new java.util.Properties()
                          )

                                                                             Example ccreate by :Gianmario Spacagna




                     val predicates = Array[String]("int_id < 500000", "int_id >= 500000 && int_id < 1000000")

                      val jdbcDF = spark.read.jdbc(
                          url = dbUrl,
                          table = table,
                          predicates = predicates,
                          connectionProperties = new Properties(???) // user, pass, db, etc.
                        )
----------------------
![](https://miro.medium.com/max/1400/1*eRxOi2rkxxdNsLIaeB0OGw.png)
-----------------------
- https://www.percona.com/blog/2016/08/17/apache-spark-makes-slow-mysql-queries-10x-faster/
- https://github.com/awesome-spark/spark-gotchas/blob/master/05_spark_sql_and_dataset_api.md#parallelizing-reads
- https://dzone.com/articles/how-apache-spark-makes-your-slow-mysql-queries-10x
- https://stackoverflow.com/q/32188295
- https://stackoverflow.com/questions/39836279/spark-jdbc-df-limit-what-is-it-doing
- https://stackoverflow.com/questions/30983982/how-to-use-jdbc-source-to-write-and-read-data-in-pyspark
- https://medium.com/@thomaspt748/how-to-upsert-data-into-relational-database-using-spark-7d2d92e05bb9
- 