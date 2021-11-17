package com.AA.bluebill.sendemail.util;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.http.HttpEntity;
import org.springframework.http.HttpHeaders;
import org.springframework.http.HttpMethod;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Component;
import org.springframework.web.client.RestTemplate;

import com.AA.bluebill.sendemail.domain.EmailSend;

@Component("sendEmail")
public class EmailSendHelper {
	private static Logger LOGGER = LoggerFactory.getLogger(EmailSendHelper.class);
	//TODO read from properties file 
	@Value("${ezygen.aws.api.sendemail.url}")
	private String URI;
	//"https://abcd.com/release/sendemaillambdaapi"; 
	// api gateway url to connect email send lambda

	public String sendEmail(EmailSend emailSend) {

		LOGGER.info("API Getway url from properties file =" + URI);

		LOGGER.info("emailSend=" + emailSend);
		RestTemplate restTemplate = new RestTemplate();
		HttpHeaders headers = new HttpHeaders();
		headers.setContentType(MediaType.APPLICATION_JSON);
		HttpEntity<EmailSend> entity = new HttpEntity<EmailSend>(emailSend, headers);

		return restTemplate.exchange(URI, HttpMethod.POST, entity, String.class).getBody();

	}
	
	
	

}

=================

var aws = require('aws-sdk');
//aws.config.update({region: 'us-west-2'});
var ses = new aws.SES();
/*
var ses = new aws.SES({
   region: 'us-west-2'
});
*/

exports.handler = function(event, context) {
    console.log("Incoming: ", event);
    
var emailSubjectTemplate="Email Subject- AA Blue Bill new User onboarded "
var emailBodyTemplate= "Hey! What is AA ";
var toAddresses ="AA@gmail.com";
var fromAddress="AA@gmail.com";

    var eParams = {
        Destination: {
           // ToAddresses: [toAddresses]
           ToAddresses: [event.toAddresses]
        },
        Message: {
            Body: {
                Text: {
                   // Data: emailBodyTemplate
                     Data: event.emailBodyTemplate
                }
            },
            Subject: {
                //Data:emailSubjectTemplate
                Data:event.emailSubjectTemplate
            }
        },
        Source: event.fromAddress
    };

    console.log('===SENDING EMAIL===');
    var email = ses.sendEmail(eParams, function(err, data){
        if(err) console.log(err);
        else {
            console.log("===EMAIL SENT===");
            console.log(data);


            console.log("EMAIL CODE END");
            console.log('EMAIL: ', email);
            context.succeed(event);

        }
    });

};

