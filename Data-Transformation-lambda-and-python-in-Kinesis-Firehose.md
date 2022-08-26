In firehose click option transformation lambda and configure following lambda also inside backup choose bucket so your raw data will write in raw bucket using firehose backup and process data transformation lambda will return to firehose so it will write in process bucket.


				import base64
				import json

				import logging

				# Initialize you log configuration using the base class
				logging.basicConfig(level = logging.INFO)

				# Retrieve the logger instance
				logger = logging.getLogger()


				def lambda_handler(event, context):
					try:
						#logger.info("Loging event ...")
						#logger.info(event)
						#print(str(event['records'][0]['data']))
						#logger.info("Loging event ...")
						#
						#decoded_data=[]
						#
						for record in event["records"]:
							decoded_data = base64.b64decode(record['data']).decode("utf-8")
							#print(decoded_data)
							#decoded_data.append(base64.b64decode(record['data']).decode("utf-8"))
						#
						output = []
						test_data = {
							'name': 'vaquar',
							'age':33
						}
						for record in event['records']:
					
							# transform here
							result=base64.b64decode(record['data']).decode("utf-8")
							print(result)
							out_record = {
								'recordId': record['recordId'],
								'result': 'Ok',
								'processData':'YES'
								'data': base64.b64encode(json.dumps(result).encode('utf-8')).decode('utf-8')
							}
							output.append(out_record)
							print(output)
					except ValueError as exp:
					  print ("Error", exp)
					  raise

					return {'records': output}



or 


				import boto3
				import base64
			import json
				

				output = []
				

				def lambda_handler(event, context):
					
					for record in event['records']:
						payload = base64.b64decode(record['data']).decode('utf-8')
						print('payload:', payload)
						
						row_w_newline = payload + "\n"
						print('row_w_newline type:', type(row_w_newline))
						row_w_newline = base64.b64encode(row_w_newline.encode('utf-8'))
						
						output_record = {
							'recordId': record['recordId'],
							'result': 'Ok',
							'data': row_w_newline
						}
						output.append(output_record)
				

					print('Processed {} records.'.format(len(event['records'])))
					
					return {'records': output}
