`			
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


				  
				  
				`