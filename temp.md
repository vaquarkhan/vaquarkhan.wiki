spring:
  datasource:
    url: ${MYSQL_URL}
    username: ${MYSQL_USERNAME}
    password: ${MYSQL_PASSWORD}
    driver-class-name: ${MYSQL_DRIVER}
    maximumPoolSize : 500
    idleTimeout: 120000
    connectionTimeout: 300000
    leakDetectionThreshold: 300000
  servlet:
    multipart:
      max-file-size: 126MB

      max-request-size: 126MB


============================
		<start-class>com.ezygentechnology.bluebill.EzyGenBlueBillApplication</start-class>

===========================
<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-actuator</artifactId>
		</dependency>

<dependency>
			<groupId>org.springframework.data</groupId>
			<artifactId>spring-data-rest-hal-browser</artifactId>
			<!-- <version>3.1.3.RELEASE</version> -->
		</dependency>

<dependency>
    			<groupId>com.amazonaws</groupId>
    			<artifactId>aws-java-sdk</artifactId>
    			<version>1.11.163</version>
		</dependency>