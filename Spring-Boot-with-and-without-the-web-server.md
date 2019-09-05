   1) removes

       <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
     or 
 
     2)    spring.main.web-environment=false
    or 

     3)
     Configuration
     @EnableAutoConfiguration
     public class MyClass{
         public static void main(String[] args) throws JAXBException {
                 SpringApplication app = new SpringApplication(MyClass.class);
              app.setWebEnvironment(false); //<<<<<<<<<
             ConfigurableApplicationContext ctx = app.run(args);
           }
      }

    or 
    4) 
       @SpringBootApplication
       public class MyApplication {

         public static void main(String[] args) {
            new SpringApplicationBuilder(MyApplication.class)
                .web(WebApplicationType.NONE) // .REACTIVE, .SERVLET
               .run(args);
            }
        }

      or 
     5) 
      spring.main.web-application-type=NONE 
       # REACTIVE, SERVLET

