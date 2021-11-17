
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.List;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.scheduling.annotation.EnableScheduling;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

@Component
@EnableScheduling
public class Scheduler {

	private static Logger LOGGER = LoggerFactory.getLogger(Scheduler.class);

	@Autowired
	EmailSendHelper sendEmail;
	
	@Autowired
	private IClientSearchService clientSearchService;
	
	@Value("${api.sendemail.env}")
	private String ENV;


	@Autowired
	private IStoreMangementService storeMangementService;

	 @Scheduled(cron = "0 0 0 * * * ",zone = "Indian/Maldives")//every night 12 am
	//@Scheduled(fixedRate = 1000)

	public void cronJobSch() {
		SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss.SSS");
		Date now = new Date();
		String strDate = sdf.format(now);
		LOGGER.info("Cron job trigger for new store:: " + strDate+"ENV="+ENV);
		//
		try {
		sendInvitationEmail();
		}catch(Exception e) {
			LOGGER.error("Email send erro " + e.getLocalizedMessage());
			e.printStackTrace();
		}
		//Create global product table for search
		try {
		clientSearchService.testMethod();
		}catch(Exception e) {
			LOGGER.error("Global Product table crateion error " + e.getLocalizedMessage());
			e.printStackTrace();
		}
		
	}

	private void sendInvitationEmail() {// TODO pass object to get value to replace template
		String subject = ENV+":"+EmailConstantsEnum.SUBJECT_4.getValue();
		String body = EmailConstantsEnum.BODY_4.getValue();
		//
		List<Store> storeList = storeMangementService.getNewStore();
		
		StringBuilder sb = new StringBuilder();
		EmailSend emailSend = new EmailSend();
		
if (null !=storeList && !storeList.isEmpty()) {
	
	    for (Store store : storeList) {
	       sb.append("*")
	        .append("CustomerId    :").append(store.getCustomerId())
	    	.append("\r\n");
	       
	    	if(null !=store.getMobileNumber()) {
	    		sb.append("Mobile Number :").append(store.getMobileNumber())
	    		.append("\r\n");
	    	}
	    	if(null !=store.getEmail()) {
	    	sb.append("Email         :").append(store.getEmail())
	    	.append("\r\n");
	    	}
	    	if(null !=store.getStoreName()) {
	    	sb.append("StoreName     :").append(store.getStoreName())
	    	.append("\r\n");
	    	}
	    	if(null !=store.getAddress()) {
	    	sb.append("Address       :").append(store.getAddress())
	    	.append("\r\n");
	    	}
	    	if(null !=store.getCity()) {
	    	sb.append("City          :").append(store.getCity())
	    	.append("\r\n");
	    	}
	    	if(null !=store.getCountry()) {
	    	sb.append("Country       :").append(store.getCountry())
	    	.append("\r\n");
	    	}
	    	
	    	 sb.append("_______________________________________________")
	    	.append("\r\n")
	    	.append("\r\n");
	    }
       }else {
    	   sb.append("*")
	        .append("No new store available for activation ");
   	    LOGGER.info("No new store available for activation");

       }
	    LOGGER.info("Email sent to Team " + sb.toString());

	    String results=sb.toString();
	    results= results.replace("$", "");
		body = body.replaceAll("<REPLACE_RESULTS>", results);
		emailSend.setEmailSubjectTemplate(subject);
		emailSend.setEmailBodyTemplate(body);
		emailSend.setToAddresses("AA@gmail.com");// Object.email
		emailSend.setFromAddress("AA@gmail.com");//

		// send
		sendEmail.sendEmail(emailSend);

	}
}
