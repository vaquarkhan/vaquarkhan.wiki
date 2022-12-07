`			
                        import boto3

			from botocore.exceptions import ClientError

			#from awsglue.utils import getResolvedOptions

			def lambda_handler(event, context):

			   glue_client = boto3.client('glue')
			   job_name = 'GlueTestJob'
			   
			   try:
				  print('Attempting to start glue job:', job_name)
				  
				  #job_run_id = glue_client.start_job_run(JobName=job_name)
				  job_run_id=glue_client.start_job_run(
						 JobName=job_name,
						 Arguments={
							'--S3InputFileLocation':  'test1',
							'--S3OutputFileLocation': 'test2'
							
						 })
				  
				  print('Running Glue job, id:', job_run_id)
				  return job_run_id
			   except ClientError as e:
				  print('>>>>>error 1:', e)
				  raise Exception( "boto3 client error in run_glue_job: " + e.__str__())
			   except Exception as e:
				  print('>>>>>error 2:', e)
				  raise Exception( "Unexpected error in run_glue_job: " + e.__str__())
				  
				  
				`