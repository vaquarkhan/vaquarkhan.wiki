
          String hiveZookeeperLocation = "jdbc:hive2://xx.xx.xx.xx:2181,yy.yy.yy.yy:2181,zz.zz.zz.zz:2181/;serviceDiscoveryMode=zookeeper;zookeeperNameSpace=hiveserver2";

		
		 SparkSession spark = SparkSession.builder()
                             .appName("VaquarKhan-SparkHiveExample")
                             .master("local[*]")
			   // .config("spark.sql.warehouse.dir", hiveZookeeperLocation)
			   .config("hive.metastore.uris", hiveZookeeperLocation)// "thrift://localhost:9083"
			   .config("hive.mapred.supports.subdirectories", "true")
			   .config("spark.driver.allowMultipleContexts", "true")
			   .config("mapreduce.input.fileinputformat.input.dir.recursive", "true")
			   .config("checkpointLocation", "/tmp/hive") // <-- checkpoint
			                       directory
			   .config(" spark.sql.warehouse.dir", "//xx.xx.xx.xx/apps/hive/warehouse")
			   .enableHiveSupport()
			   .getOrCreate();


This setup will help o resolve error when you have no admin access on your machin and cannot run "chmod 777 to C:\tmp\hive"

Error :

    org.apache.spark.sql.AnalysisException: java.lang.RuntimeException: java.lang.RuntimeException: The root scratch dir: 
    /tmp/hive on HDFS should be writable. Current permissions are: rw-rw-rw-;
