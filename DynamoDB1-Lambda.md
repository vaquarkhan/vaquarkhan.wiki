                
`			
                        
                        import logging
			import os
			import json
			import boto3
			from datetime import datetime


			logging.basicConfig(level=logging.DEBUG)
			logger=logging.getLogger(__name__)

			dynamodb = boto3.resource('dynamodb')


			#json.stringify(context)
			#requestId=reqjson.stringify(process.env)   
			#counter=1

			def lambda_handler(event, context):
			  
					 
			  try:
				  #Read logevent stream id 
				  #aws_request_id – The identifier of the invocation request.
				  #log_group_name – The log group for the function.
				  #log_stream_name – The log stream for the function instance.
				  #print("context.aws_request_id="+context.aws_request_id)
				  #print("context.log_group_name="+context.log_group_name)
				  print("context.log_stream_name="+context.log_stream_name)
				  logStreamFullName=context.log_stream_name
				  logStreamName=logStreamFullName.rsplit(']',1)[1]
				  print("logStreamName="+logStreamName)
				  #
				  #Lambda function name
				  function_name=context.function_name
				  print("function_name="+function_name)
				  #
				  #
				  aws_request_id=context.aws_request_id
				  print('aws_request_id='+aws_request_id)
				  #
				  #Current Timestamp
				  # ct stores current time
				  ct =  datetime.now()
				  print("current time:-", ct)
					 
				  # ts store timestamp of current time
				  cts= ct.timestamp()
				  currentTimestamp=fixedTimeStampForDDB(ct)
				  print("currentTimestamp:-", currentTimestamp)
				 
				  #
				  #
				  print(event)
				  #read file name from S3 event trigger 
				  #fileName ="test.csv"
				  fileName="test1.csv"
				  
				  logger.info("event="+str(event))

				  print(event['somethin'])
				  
				  #global counter
				  #print("Start Lambda========================") 
				  '''
				  context.callbackWaitsForEmptyEventLoop = False
				  lastReqId=""
				  if (lastReqId == context.aws_request_id ): 
					print("Lambda auto retry detected.")
					print("lastReqId="+str(context.aws_request_id))
					counter=counter+1
				  else: 
					print("new context")
					lastReqId = context.aws_request_id;
					print("lastReqId="+lastReqId)
				  
				  print("counter="+str(counter))
				  logger.info("counter="+str(counter))
				  logger.debug("counter="+str(counter))
				  '''
				  
				  x = -1
				  #json.stringify(context)
				  #requestId=reqjson.stringify(process.env)     

				  #if x < 0:
				  #  raise Exception("Sorry, no numbers below zero")
			  except:
				  #print("inside exception")
				  logger.error("This is a sample ERROR message.... !!")
				  #insert into dynamodb before raised exception
				  insertData(logStreamName,fileName,aws_request_id,function_name,currentTimestamp)
				  #raise exception
				  raise

			####################################################
			# This method return timeDiff between two timestamp
			####################################################    
			def calculateTimeDiff(ts1,ts2):
				#currentTime=str(ct).rsplit('.',1)[0]
				#print("currentTime==="+currentTime)

				#  =15 min logic for stream id
				#tstamp1 = datetime.strptime('2022-06-03 18:44:31', fmt)
				#tstamp2 = datetime.strptime('2022-06-03 19:09:58', fmt)
				
				if tstamp1 > tstamp2:
					td = tstamp1 - tstamp2
				else:
					td = tstamp2 - tstamp1
				td_mins = int(round(td.total_seconds() / 60))
				
				#print('The difference is approx. %s minutes' % td_mins)
				return td_mins

			####################################################
			# This method return proper timestamp for instert into Dynamodb
			####################################################
			def fixedTimeStampForDDB(currentTimestamp):
				currentTime=str(currentTimestamp).rsplit('.',1)[0]
				#print("currentTime==="+currentTime)
				return currentTime
				

			####################################################
			# Insert records into dynamodb
			####################################################    
			def insertData(logStreamName,fileName,awsRequestId,functionName,currentTimestamp):
				  # Insert into dynamodb table
				table = dynamodb.Table('Lambda_events_tracker')
				response = table.put_item(
				Item = { 
					"logStreamId":logStreamName,
					"fileName":fileName,
					"awsRequestId":awsRequestId,
					"functionName":functionName,
					"currentTimestamp":currentTimestamp
					}
				)
				print(response)
				
			####################################################
			# fetch records into dynamodb
			####################################################     
			def getData(json):
			   # boto3 ddb query
				response = table.query(KeyConditionExpression=Key('Name').eq('Kelvin Galabuzi'))
				
				print("The query returned the following items:")
				for item in response['Items']:
					print(item)
					
			#unused code        
			#string='LogStream:- 2022/06/03/[$LATEST]53f25708fa1c40d1a11283cc8cd3ddd6'
			#str11=string.rsplit(']',1)[1]
			#print("str="+str11)
			#logger.setLevel(logging.DEBUG)
			#logger.debug("This is a sample DEBUG message.. !!")
			#logger.error("This is a sample ERROR message.... !!")
			#logger.info("This is a sample INFO message.. !!")
			#logger.critical("This is a sample 5xx error message.. !!")
			#logger.error('context:', JSON.stringify(context));
			#logger.error('process.env:', JSON.stringify(process.env));
			#print('context:', json.stringify(context));
			#print('process.env:', json.stringify(process.env));
			#requestId= json.stringify(process.env)
			#print("requestId="+requestId)
			#
			#request = event["Context"]
			#request_id = request["requestId"]
			#print("request_id"+str(request_id))
			#
`