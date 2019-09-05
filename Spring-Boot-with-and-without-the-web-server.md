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
