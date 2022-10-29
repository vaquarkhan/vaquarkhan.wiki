			datasink4 = glueContext.write_dynamic_frame.from_options(
			frame = dropnullfields3,
			connection_type = "s3",
			connection_options = {"path": "s3://dataoutput/","partitionKeys": ["year", "month", "day"]}, format = "parquet",
			transformation_ctx = "datasink4")

- https://docs.aws.amazon.com/glue/latest/dg/aws-glue-programming-etl-partitions.html

===========================

Spark 3.0 : Adaptive Query Execution & Dynamic Partition Pruning
- https://www.linkedin.com/pulse/spark-30-adaptive-query-execution-dynamic-partition-pruning-rajak/