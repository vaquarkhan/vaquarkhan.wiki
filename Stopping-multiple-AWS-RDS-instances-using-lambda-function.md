				import sys
				import botocore
				import boto3
				from botocore.exceptions import ClientError
				def lambda_handler(event, context):
				   rds = boto3.client('rds')
				   lambdaFunc = boto3.client('lambda')
				   print('Trying to get Environment variable')
				   try:
					   funcResponse = lambdaFunc.get_function_configuration(
						   FunctionName='lambdaStopRDS'
					   )
					   DBinstance = funcResponse['Environment']['Variables']['DBInstanceName']
					   print('Stopping RDS service for DBInstance : ' + DBinstance)
				   except ClientError as e:
					   print(e)
				   try:
					   response = rds.stop_db_instance(
						   DBInstanceIdentifier=DBinstance
					   )
					   print('Success :: ')
					   return response
				   except ClientError as e:
					   print(e)
				   return
				   {
					   'message' : "Script execution completed. See Cloudwatch logs for complete output"
				   }




- https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/rds.html#RDS.Client.stop_db_instance

Stop db takes only one db id, not multiple ones. However, you are trying to pass two of them database-1, database-2. So you have to do in a loop
