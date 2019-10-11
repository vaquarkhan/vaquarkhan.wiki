- https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html


            java -cp  C:\data1\EDL\<projec-path>\<jar-name>-2.0.0.jar -Dloader.main=<package-name>.<Main-class-name> - 
            Dloader.path=C:\data1\EDL\<projec-path>\  org.springframework.boot.loader.PropertiesLauncher - 
            Dspring.profiles.active=default,qa --spring.config.location=C:\data1\EDL\<projec-path>\<properties-file-folder>\


java-cp

- https://stackoverflow.com/questions/11922681/differences-between-java-cp-and-java-jar

-Dloader.main
 Override the logical main-class called loader.main

-Dloader.path


-Dspring.profiles.active

--spring.config.location