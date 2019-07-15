- https://dzone.com/articles/cloud-foundry-for-developers
- https://docs.cloudfoundry.org/devguide/deploy-apps/start-restart-restage.html

-----------------

### CLI Push Build:

    cf login -a api.sys.xx.yy.pcf.vaquarkhan.com -u  <urPCFLoginID?

    cf help
 
    cf push <Appname>


### bg-restage will not give any downtime .

 - https://plugins.cloudfoundry.org/

### Perform a zero-downtime restage of an application over the top of an old one (highly inspired by autopilot)

           install:
           cf install-plugin -r CF-Community "bg-restage"
           company:Orange
           homepage:https://github.com/orange-cloudfoundry/cf-plugin-bg-restage


-----------------------------------------
 ### Internal route 
   
      random-route: true

### Random route
      no-route: true

### User define route
  - route: appname.app.xx.yy.pcf.vaquarkhan.com

---------------------------------------------------
### manifest.yml

    applications:
       - name: <Appname>
          memory: 2G
          disk_quota: 1G
          instances: 1
          path: target/app-jar-name-1.0.0.jar
          env: 
           SPRING_PROFILES_ACTIVE : "dev"
    
           services:
               - configserver
               - service-registry
               - circuit-breaker-dashboard
              - Appname_cup_service_users

  -----------------------------------------

        cf scale APP_NAME [-i INSTANCES] [-k DISK] [-m MEMORY] [-f]


------------------------------

### Set Log level 

           cf set-env <app_name>  LOGGING_LEVEL_ROOT INFO

-----------------------
     
       cf restart <Appname>
       cf restage <Appname>
       cf bgrestage <Appname>

------------------------

### Cheat Sheet
- https://blog.anynines.com/cloud-foundry-command-line-cheat-sheet/
- https://dzone.com/refcardz/cloud-foundry?chapter=1
- https://github.com/dennyzhang/cheatsheet-bosh-A4

