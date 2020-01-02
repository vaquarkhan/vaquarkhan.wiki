A source needs to send a message to a specific telephone number, so the caller execute a POST request (/delivermessage) with the following payload to the API Gateway endpoing


           {
               "target": "554542121245",
               "type": "sms",
               "message": "Hello World!",
               "region": "us-east-1"
             }

The API Gateway validates the API to grant access and send the received payload to the Lambda function.
The Lambda function validates the received payload and execute the following:

- Creates a SNS topic.
- Creates a subscription using the received telephone number.
- Subscribes it to the topic.
- Publishes the message through that subscription.
- Removes subscription.
- Removes topic.
- Returns back a success response to the caller:
    
          {
           "status": 200,
            "message": "The message has been sent!"
           }


- The API Gateway evaluates the response and send back the response to the caller.
- The API Gateway has intelligence to check what kind of response was sent from the Lambda function.
      - For response starts with 412 means Precondition Failed.
      - For response starts with 500 means Internal server error.
  


					var AWS = require('aws-sdk');

					/**
					 * Entry function for this
					 * Lambda.
					 * 
					 * This function delivers a message 
					 * to a specific number.
					 * 
					 * First approach will only handle 
					 * delivery type sms.
					 */
					exports.handler = (event, context, callback) => {
						console.log(JSON.stringify(event));

						if (event.type === undefined || event.type === null || event.type === '' || event.type.trim() === '') {
							callback(get_response_message('Type of delivery is required.'), 412);
							return;
						}

						if (event.type.trim() !== 'sms') {
							callback(get_response_message('The available delivery type is \'sms\'.', 412));
							return;
						}

						if (event.type.trim() === 'sms' && (event.target === '' || isNaN(event.target))) {
							callback(get_response_message('The target must be a number.', 412));
							return;
						}

						deliver(event.target, event.message, event.region, callback);
					};

					/**
					 * This function delivers a
					 * message to a specific number.
					 * 
					 * The function will create a topic
					 * from scratch to avoid any
					 * clash among subscriptions.
					 * 
					 * @param number in context.
					 * @param message that will be sent.
					 * @param region in context.
					 * @param cb a callback function to 
					 *           return a response to the 
					 *           caller of this service.
					 */
					var deliver = (number, message, region, cb) => {
					   var sns = new AWS.SNS({region: region});
					   console.log(`${number} - ${region} - ${Date.now()}`);
					   var params = { Name: `${number}_${region}_${Date.now()}` };

					   sns.createTopic(params, function(err, tdata) {
						 if (err) {
							 console.log(err, err.stack);
							 cb(get_response_message(err, 500));
						 } else {
							 console.log(tdata.TopicArn);
							 sns.subscribe({
							   Protocol: 'sms',
							   TopicArn: tdata.TopicArn,
							   Endpoint: number
						   }, function(error, data) {
								if (error) {
									//Rollback to the previous created services.
									console.log(error, error.stack);
									params = { TopicArn: tdata.TopicArn};
									sns.deleteTopic(params, function() { cb(get_response_message(error, 500)); });

									return;
								}

								console.log('subscribe data', data);
								var SubscriptionArn = data.SubscriptionArn;

								params = { TargetArn: tdata.TopicArn, Message: message, Subject: 'dummy' };
								sns.publish(params, function(err_publish, data) {
								   if (err_publish) {
										console.log(err_publish, err_publish.stack);
										//Rollback to the previous created services.
										params = { TopicArn: tdata.TopicArn};
										sns.deleteTopic(params, function() {
											params = {SubscriptionArn: SubscriptionArn};
											sns.unsubscribe(params, function() { cb(get_response_message(err_publish, 500)); });
										});

										return;
								   } else console.log('Sent message:', data.MessageId);

								   params = { SubscriptionArn: SubscriptionArn };
								   sns.unsubscribe(params, function(err, data) {
									  if (err) console.log('err when unsubscribe', err);

									  params = { TopicArn: tdata.TopicArn };
									  sns.deleteTopic(params, function(rterr, rtdata) {
										 if (rterr) {
											console.log(rterr, rterr.stack);
											cb(get_response_message(rterr, 500));
										 } else {
											console.log(rtdata);
											cb(null, get_response_message('Message has been sent!', 200));
										 }
									  });
								   });
							   });
							 });
						  }
					   });
					};

					/**
					 * This function returns the response
					 * message that will be sent to the 
					 * caller of this service.
					 */
					var get_response_message = (msg, status) => {
					   if (status == 200) {
						  return `{'status': ${status}, 'message': ${msg}}`;
					   } else {
						  return `${status} - ${msg}`;
					   }
					};



-----------


Limitations sending SMS messages to Indian mobile devices SMS messages entering into India are categorized as “Transactional” or “Promotional”. By default, all SMS messages sent from Twilio phone numbers are categorized as “Promotional” and are subject to the following limitations:

They cannot be sent to any phone number in India’s Do Not Call Registry
If you’ve been having trouble sending SMS messages to an Indian number, see if that number is registered on the National Do Not Call Registry.

If the owner of the phone number wishes to start receiving SMS messages from Twilio, they can update the DNC settings by following the instructions on this website.

The sender IDs are changed to the format “XX-NNNNNN”
The sender IDs are altered before SMS messages are delivered to end users. End users are very likely to see a sender ID composed of 2 letters followed by 6 numbers instead of the Sender ID you specified. Due to the sender ID change, SMS recipients are unable to send a reply back to your Twilio phone number.

They are only delivered between the hours of 9 A.M. and 9 P.M. local Indian time
If you’ve been seeing delivery delays when sending to Indian numbers, make sure you are making the requests during the operational hours of 9 A.M. to 9 P.M., as overnight messages are likely to be cached until the next day.

No more than one message every 20 minutes from the same Sender ID to the same destination number with the same message body
This is to to avoid potential SMS flooding. If you have a need to send identical messages more frequently than this rate, consider getting more Twilio numbers.

Please note that the above limitations are regulations set up by Indian government. If the above still doesn’t explain the issue you’re running into when sending SMS to India, please write to us, we would love to help
- https://stackoverflow.com/questions/48194394/is-there-a-best-approach-to-deploy-an-architecture-to-send-sms-using-a-microserv

- https://medium.com/think-serverless/building-a-serverless-sms-sender-in-10-minutes-44e1c9ce326e