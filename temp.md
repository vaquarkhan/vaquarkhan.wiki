package com.ezygentechnology.bluebill.sendemail.constant;

public enum EmailConstantsEnum {
	
	SUBJECT_1("Reset your EZYGen  portal password"),
	
	BODY_1("HI <NAME>,\r\n" + 
			"\r\n" + 
			"Please click here or go to http://www.ezygentechnology.com/ on your browser to xyz .....................\r\n" + 
			"\r\n" + 
			"Best wishes,\r\n" + 
			"EZYGen "),
	
	SUBJECT_2("Welcome to the EZYGen  portal\r\n" ),
	
	BODY_2("Hi <NAME>,\r\n" + 
			"\r\n" + 
			"Welcome to the EZYGen  portal. Portal Administrator has added you as a member of EZYGen .\r\n" +
			"Please click here or go tohttp://www.ezygentechnology.com/ on your browser. You can login by entering your email address and your temporary password <PASSWORD>.\r\n" +
			"\r\n" + 
			"Best wishes, \r\n" + 
			"Admin, EZYGen  Management Portal \r\n" + 
			"adress line 1. \r\n" + 
			"CIty, ON \r\n" + 
			"mobiel  info@ezygentechnology.com"),
	
   SUBJECT_3("Ezygentechnology Blue Bill new User onboarded\n" + " \r\n" ),
	
	BODY_3("Hi Ezygentechnology Team,\r\n" + 
			"\r\n" + 
			"We have new store added on EZYGen POS  .\r\n" +
			"\r\n" + 
			"\r\n" + 
			"\r\n" + 
 
			"User name   = <USER_NAME>\r\n" +
			"Store Name  = <STORE_NAME>\r\n"+
			"Mobile      = <MOBILE_NO> \r\n"+
			"Email       = <EMAIL>\r\n" +
			"Address     = <ADDRESS>\r\n" +
			"City        = <CITY>\r\n" +
			"PinCode     = <PINCODE>\r\n" +
			"Country     = <COUNTRY>\r\n" +

			"\r\n" + 
			"\r\n" + 
			"\r\n" + 
			"Best wishes, \r\n" + 
			"Admin, EZYGen \r\n" + 
			"mobiel  info@ezygentechnology.com"),
	
	
   SUBJECT_4("EzyGen technology Blue Bill stores are waiting for review and enable !\n" + " \r\n" ),
	
	BODY_4("Hi EzyGen technology Team,\r\n" + 
			"\r\n" + 
			"We have new store and waiting for approval on EZYGen POS  .\r\n" +
			"\r\n" + 
			"\r\n" + 
			"\r\n" + 
 			"<REPLACE_RESULTS>"+
			"\r\n" + 
			"\r\n" + 
			"\r\n" + 
			"Best wishes, \r\n" + 
			"Admin, EZYGen \r\n" + 
			"mobiel  info@ezygentechnology.com"),
	
	
	
   SUBJECT_5(" EzyGen Blue Bill Application - Thank You for registration ! " ),
	
	BODY_5("Dear Merchant,\r\n" + 
			"\r\n" + 
			"\r\n" + 
			"Thank you for registering with Blue Bill Application. We are happy to help you to setup and grow your business online.\n" + 
			"\r\n" +
			"Below are the some of the features of Blue Bill Applications –\n" + 
			"       -          You can do billing using Blue Bill Application"+
			"       -          You can add products, taxes, discounts, categories and brands\n" + 
			"       -          You can accept orders online from BB Customer Application\n" + 
			"       -          Click on the ‘Backup’ button to publish products to BB Customer App\n" + 
			"       -          Print your bills or send it by WhatsApp, SMS or Email\n" + 
			"       -          View Daily, Weekly and Monthly reports\n" + 
			"       -          Product upload using our webiste \n "+
			"\r\n" + 
			"\r\n" + 
			"Please suggest your customers to download the BB Customer application from Playstore, search for your shop and order online to grow your business.\n" + 
			"\r\n" + 
			"BB Customer App : https://play.google.com/store/apps/details?id=com.ezygen.bbcustomer\n" + 
			"\r\n" + 
			"Please reach out to us if you face any issue. Our support Team will help you to resolve your issues.\n" + 
			"\r\n" + 
			"Phone/WhatsApp: 🇮🇳 +91 87934 21983\n" + 
			"Email: contactus@ezygentechnology.com\n" + 
			"\r\n" + 
			"Please see below tutorials to get familiarize with the application usage.\n" + 
			"Tutorial : https://www.youtube.com/channel/UCRq-I2CdVy3-VJzns_7OlLA?reload=9\n" + 
			"\r\n" +
			"Please check below link for bulk upload products into your store .\n" + 
			"website :http://www.ezygentechnology.in\n" + 
			"\r\n" +
			"Please visit our website for more details.\n" + 
			"Site:      http://www.ezygentechnology.com/contact.html\n" + 
			"\r\n" + 
			"\r\n" + 
			"Thanks & Regards,\n" + 
			"Support Team  EzyGen Technology"),  
	
	

	INVITATION_SUBJECT("Activate login into EZYGen  portal "),
	
	
	INVITATION_BODY("HI <NAME>,\r\n" +
			"\r\n" + 
			" " +
			"EZYGen  has invited you to contribute to Blubill POS t\n" +
			"1. Please click here or go to <DOMAIN>/signup/<CC_REF_NUM> on your browser \n"+
			"2. Select a user name to login in \n" +
			"3. Select an appropriate password \n" +
			"Finally submit to complete the sign-up process. \r\n " +
			"\r\n" + 
			"Best wishes,\r\n" + 
			"EZYGen "),
	

	FROM_EMAIL("<FROM_EMAIL>");

	private String value;

	private EmailConstantsEnum(String value) {
		this.value = value;
	}

	public String getValue() {
		return value;
	}
}

