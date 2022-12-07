`

				import sys
				from awsglue.transforms import *
				from awsglue.utils import getResolvedOptions
				from pyspark.context import SparkContext
				from awsglue.context import GlueContext
				from awsglue.job import Job

				## @params: [JOB_NAME]
				#args = getResolvedOptions(sys.argv, ['JOB_NAME'])
				args = getResolvedOptions(sys.argv, ['JOB_NAME', 'source','bucket_name','folder_name','file_name'])

				sc = SparkContext()
				glueContext = GlueContext(sc)
				#
				spark = glueContext.spark_session

				job = Job(glueContext)

				job.init(args['JOB_NAME'])

				# set custom logging on
				logger = glueContext.get_logger()

				#write into the log file with:
				logger.info("JOb started:")

				logger.info("spark.sql.storeAssignmentPolicy=>"+spark.conf.get("spark.sql.storeAssignmentPolicy")) 

				logger.info("spark.sql.legacy.timeParserPolicy"+spark.conf.get("spark.sql.legacy.timeParserPolicy")) 

				logger.info("spark.sql.adaptive.fetchShuffleBlocksInBatch=>"+spark.conf.get("spark.sql.adaptive.fetchShuffleBlocksInBatch")) 

				logger.info("spark.sql.legacy.parquet.int96RebaseModeInWrite=>"+spark.conf.get("spark.sql.legacy.parquet.int96RebaseModeInWrite")) 
				#
				logger.info(args['JOB_NAME'])
				logger.info("source=>"+args['source'])
				logger.info("bucket_name=>"+args['bucket_name'])
				logger.info("folder_name=>"+args['folder_name'])
				logger.info("file_name=>"+args['file_name'])
				#
				#
				job.commit()



`

Lambda:
			import json
			import boto3

			def lambda_handler(event, context):
				# TODO implement
				client = boto3.client('glue')
				print("Job is going to start")
				arguments = {
					'--source': 'abc',
					'--bucket_name': 'test',
					'--folder_name': 'abc-2',
					'--file_name': 'fileName',
				}
				response = client.start_job_run(JobName = 'Argu_test_job', Arguments=arguments)
				return {
					'statusCode': 200,
					'body': json.dumps('Glue Trigger Lambda!' )
				}

