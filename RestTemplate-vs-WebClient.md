#### Blocking vs. Non-Blocking Client

NOTE: As of 5.0, the non-blocking, reactive org.springframework.web.reactive.client.WebClient offers a modern alternative to the RestTemplate with efficient support for both sync and async, as well as streaming scenarios. The RestTemplate will be deprecated in a future version and will not have major new features added going forward.

-----------------------------------
![Alt Text](https://res.cloudinary.com/practicaldev/image/fetch/s--VHl9cexS--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/sh7w6d8vc5cj05yhjw2h.png )



- https://dzone.com/articles/raw-performance-numbers-spring-boot-2-webflux-vs-s
- https://www.baeldung.com/spring-webclient-resttemplate


### RestTemplate Example :-


    package com.khan.vaquar.service;

     import java.io.PrintWriter;
     import java.io.StringWriter;
     import java.util.Base64;
     import org.slf4j.Logger;
     import org.slf4j.LoggerFactory;
     import org.springframework.beans.factory.annotation.Value;
     import org.springframework.context.annotation.Bean;
     import org.springframework.http.HttpEntity;
     import org.springframework.http.HttpHeaders;
     import org.springframework.http.HttpMethod;
     import org.springframework.http.MediaType;
     import org.springframework.http.ResponseEntity;
     import org.springframework.http.client.SimpleClientHttpRequestFactory;
     import org.springframework.stereotype.Component;
     import org.springframework.web.client.RestTemplate;
     import com.fasterxml.jackson.core.JsonProcessingException;
     import com.fasterxml.jackson.databind.ObjectMapper;


       @Component
       public class RestTemplateDemo {
	private static final Logger log = LoggerFactory.getLogger(RestTemplateDemo.class);
	@Value("${external.api.uri}") //any external apl want to call read from properties file
	private String externalUrl;
	@Value("${external.api.username}")//read from properties file
	private String externalApiUsername;
	@Value("${external.api.password}")//read from properties file
	private String externalApiPassword;
	@Value("${external.api.connection.timeout}")//read from properties file
	private String externalApiConnectionTimeOut;
	@Value("${external.api.read.timeout}")//read from properties file
	private String externalApiReadTimeOut;

        /**
        * this public method call from outside any controller ,service ,etc
        */
	public String retrieveData(String id, String name) {
		
		HttpHeaders headers =createHeader();
		String requestJson = "{\"name\":\"" + name + "\"}";
		HttpEntity<String> request = new HttpEntity<String>(requestJson, headers);
		// external call time
		long startTime = System.currentTimeMillis();
		ResponseEntity<String> response = customRestTemplate().exchange(externalUrl, HttpMethod.POST, request,	 
                String.class);
		long endTime = System.currentTimeMillis();
		long duration = (endTime - startTime); // divide by 1000000 to get milliseconds.
		log.info("{\"RestTemplateDemo\":{\"id\":\"" + id + "\",\"external call duration\":" + duration + "}}");
		ObjectMapper mapper = new ObjectMapper();
		return response.getBody();
	}
	
           @Bean
             public RestTemplate customRestTemplate() {
               SimpleClientHttpRequestFactory httpRequestFactory = createRequestFactory();
               RestTemplate  restTemplate= new RestTemplate(httpRequestFactory);
             return restTemplate;
            }
	/**
	 * connection time out
	 * @return
	 */
	private SimpleClientHttpRequestFactory createRequestFactory() {
		SimpleClientHttpRequestFactory _requestFactory = new SimpleClientHttpRequestFactory();
		_requestFactory.setConnectTimeout(Integer.valueOf(connectionTimeOut));
		_requestFactory.setReadTimeout(Integer.valueOf(readTimeOut));
		return _requestFactory;
	}
	
	/**
	 * Create header
	 * @return
	 */
	private HttpHeaders createHeader() {
		HttpHeaders headers = new HttpHeaders();
		String userPass = externalApiUsername + ":" + externalApiPassword;
		String authHeaderValue = "Basic " + Base64.getEncoder().encodeToString(userPass.getBytes());
		headers.set(HttpHeaders.AUTHORIZATION, authHeaderValue);
		headers.setContentType(MediaType.APPLICATION_JSON);
		return headers;
		
	}
	/**
	 * Method using to print stack trace in logs
	 * @param e
	 * @return
	 */
	private String pringtStackTrace(Exception exception) {
		if(null ==exception) {
			return "";
		}
		StringWriter sw = new StringWriter();
		PrintWriter pw = new PrintWriter(sw);
		exception.printStackTrace(pw);
		String sStackTrace = sw.toString(); 
		return sStackTrace;
	}
	
--------------------------------

### Webclient Example:

- https://howtoprogram.xyz/2017/10/28/reactive-http-client-spring-5-webclient/




--------------------------------

### Junit Test for Rest client and Webflux

 - https://stackoverflow.com/questions/45301220/how-to-mock-spring-webclient-in-unit-test
 - https://stackoverflow.com/questions/45301220/how-to-mock-spring-webclient-in-unit-test?rq=1
 - https://docs.spring.io/spring-boot/docs/1.5.2.RELEASE/reference/html/boot-features-testing.html

--------------------------------

### Mono-vs-Flux

  Flux is a stream which can emit 0..N elements:Flux, which will emit zero or multiple, possibly infinite, results and then completes.
  - Flux<String> fl = Flux.just("a", "b", "c");
 
  Mono is a stream of 0..1 elements: Mono, which will complete after emitting a single result
   - Mono<String> mn = Mono.just("hello");


Note : there's no particular order when processing these items. It could be that the first number has already been printed on the console, while the third item is hasn't been multiplied by two yet.

So, If you have a Mono<ServerResponse>, which means that as soon as the ServerResponse is available, the WebFlux framework can utilize it. When there is only one ServerResponse expected, it's a Mono and not a Flux.

- https://dzone.com/articles/reactor-core-tutorial
- https://ordina-jworks.github.io/reactive/2016/12/12/Reactive-Programming-Spring-Reactor.html
- https://howtodoinjava.com/spring-webflux/spring-webflux-tutorial/

### Mono vs Completablefuture

- https://stackoverflow.com/questions/54866391/mono-vs-completablefuture

--------------------------------

### KafkaTemplate Example
 - https://docs.spring.io/spring-kafka/reference/html/
 - https://www.baeldung.com/spring-kafka
- https://memorynotfound.com/spring-kafka-consume-producer-example/

