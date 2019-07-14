This module adds Spring Security configuration and functionality to the Spring Boot projects it's added to.

Connect to the appropriate CUP service in your application and ensure the appropriate files are defined in the cloud config
file for your application to connect to the appropriate instance of Gemfire:

#User authentication
application.usernames = ${vcap.services.application_users.credentials.usernames}
application.passwords = ${vcap.services.application_users.credentials.passwords}

Add the following properties to your application's properties file to set the configuration variables required for your use case:

vk.security.paths - the paths to apply interceptors and security to, e.g. /posauthentication/**
vk.security.resources - the resources to add resource handlers to, e.g. swagger-ui.html, /webjars/**
vk.security.resource-locations - the resource paths to add resource handlers to, e.g. classpath:/META-INF/resources/, classpath:/META-INF/resources/webjars/
vk.security.valid-single-query-parameters - the list of query parameters that are valid to appear once, e.g. id,message
vk.security.valid-repeated-query-parameters - the list of query parameters that are valid to appear multiple times, e.g. id, users 
vk.security.realm-name - the realm name for this service, e.g. name of Service