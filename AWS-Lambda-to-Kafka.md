# Push Messages from 


			import json from kafka
			import KafkaClient from kafka
			import SimpleProducer from kafka
			import KafkaProducer

			def lambda_handler(event, context):
				kafka = KafkaClient("XXXX.XXX.XX.XX:XXXX")
				print(kafka)
				producer = SimpleProducer(kafka, async = False)
				
				
				print(producer)
				task_op = {
					"'message": "Calling from AWS Lambda"
				}
				print(json.dumps(task_op))
			        producer.send_messages("topic_update",json.dumps(task_op).encode('utf-8'))
				


				print(producer.send_messages)
				return ("Messages Sent to Kafka Topic")
