 # Cheat Sheet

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


---------------------

#### WIRING APPS TOGETHER

 A user-provided service instance can be used to connect to any legacy system within your CF.

    # hook an app to another
    cf create-user-provided-service user_provided_service_name \
    -p uri
    # uri will wait for the app url,
    # e.g.: http://uri_to_reach_your_app

    # now bind the app you want to to this user-provided service
    cf bind-service app_to_hook_name user_provided_service_name

    cf restart app_to_hook_name



#### REBUILD APP DROPLET
Application droplets need to be rebuilt when there are new dependencies to pull in:

    cf restage app_name


#### REVERSE-ENGINEER A MANIFEST FROM A RUNNING APP
You can create/save an app manifest for an app that has been pushed successfully:

    cf create-app-manifest app_name \
    [-p ./path_to_manifest/manifest.yml]


### SECURITY GROUPS

#### CREATE A LOG DRAIN
PCF does not persist logs. For long term storage of logs for log analysis, use 3rd party tools via CF's capability to drain app logs to some destination.

    cf create-user-provided-service app_name-log-drain \
    -l syslog://3rd_party_syslog_endpoint
    # `3rd_party_syslog_endpoint = host:port`
    # of external 3rd party syslog service,
    # like Papertrail or Splunk

    cf bind-service app_name app_name-log-drain

    cf restart app_name


#### VIEW ALL ROUTES IN YOUR ORG AND SPACE
    cf routes

#### BLUE-GREEN DEPLOYMENTS 
##### push your new app version:

    # scale out your app to multiple instances
    cf scale app_name -i 2

    # record the subdomain (host) for your app
    cf routes

    # push the new app version by declaring
    # your production route as `subdomain-temp`
    cf push app_name-v2 \
    -p ./app-v2.jar \
    -m 768M \
    --hostname initial_app_hostname-temp \
    --no-start



##### Bind app to service and map routes:

    # bind the new version app to
    # any dependency apps the old app has
    cf bind-service app_name-v2 app_name

    cf start app_name-v2

    # map production route to the new app v2
    cf map-route app_name-v2 \
    initial_app_domain \
    --hostname initial_app_hostname \
    [--port public_facing_port_to_the_app]


#### AUTOSCALING AND PERFORMANCE TESTING

##### PROVISION AN AUTOSCALER SERVICE INSTANCE
Automatic app scaler service can be found on the marketplace. They will look at your app metrics and scale the app up or down on your behalf during periods of higher and lower traffic.

    cf create-service app-autoscaler \
    market_service_plan_name \
    service_name

    # bind the created service to the app you want
    cf bind-service app_name service_name

    # restart your app
    cf restart app_name

#### GENERATE LOAD ON YOUR APP
for performance testing and to see the autoscaler work:
     cf m -s loadimpact

#### MONITOR YOUR APP

##### CHECK APP STATUS/HEALTH
    cf app app_name

##### TROUBLESHOOT APP INSTANCES
Or how to view app events:

    cf events app_name


#### VIEW APP LOGS
    # view most recent logs
    cf logs app_name --recent

    # tail the logs = view logs in real-time
    cf logs app_name

    # filters logs containing API (Cloud Controller logs)
    # and CELL (Diego Cell logs);
    # observe this when you scale up & down/out your app
    cf logs app_name | grep "API\|CELL"
    # on Windows:
    cf logs app_name | findstr "API CELL"

    # filter logs excluding Router logs
    cf logs app_name | grep -v RTR

#### MONITOR APP STATE
A better way for monitoring the state of your app, including your app instances and their CPU usage is via CF CLI plugin:

    # head over to CF plugins catalog:
    # https://plugins.cloudfoundry.org/
    cf top


#### MONITOR APP PERFORMANCE
PCF integrates well with application performance monitoring solutions like NewRelic or AppDynamics.

    # these solutions add overhead to your app
    # so you need to scale up your app in terms of memory
    cf scale app_name -m 1G -i 1


#### BUILDPACKS

EXPLORE SYSTEM BUILDPACKS
Buildpacks produce the droplet needed to run our app.

    cf buildpacks


SPECIFY A CUSTOM BUILDPACK
    # deploy an app with the latest custom buildpack
    cf push app_name -p artifact_path \
    -b custom_buildpack_git_repo


CONFIGURE THE JAVA RUNTIME THAT THE JAVA BUILDPACK PROVISIONS FOR YOUR APP
The system provided Java buildpack is offline, with a limited set of dependencies. For both the online and offline packages, unless the Java version is specified, the app is run with the latest Java version available to the buildpack.

    # set env variables that you want your app to read
    cf set-end app_name JBP_CONFIG_OPEN_JDK_JRE \
    "{jre: { version: your_desired_version}}"
    # where e.g. your_desired_version = 1.8.0_45

    # the droplet needs to be rebuilt
    cf restage app_name


#### SERVICE BROKERS
CREATE A SERVICE BROKER
Managed services can easily be plugged in in CF's extensible platform and made available in the service marketplace via the space-scoped service brokers feature. After pushing the service broker app to PCF, set the following env variables:

    cf set-env service_app_name SERVICE_ID service_broker_id
    cf set-env service_app_name SERVICE_NAME service_name
    cf set-env service_app_name PLAN_ID service_plan_id

    cf start service_app_name

    cf create-service-broker service_broker_name \
    username password \
    service_app_name_url \
    --space-scoped



    cf create-user-provided-service newrelic_service_name \
    -p newrelic_license_key
    # ! newrelic_service_name must be `newrelic`
    # OR use the newrelic marketplace service:
    cf create-service newrelic standard newrelic_service_name

    cf bind-service app_to_hook_name newrelic_service_name

    # restage app so that droplet can be rebuilt
    # to include the agent
    cf restage app_name


If you have created say a MongoDB service broker, and you have provisioned say a MongoDB AWS instance, you have to setup the connectivity to that by defining the MONGODB_HOST env variable for your service broker (the hostname or IP address of that AWS instance):

    cf set-env service_broker_name \
    MONGODB_HOST mongodb_aws_instance_ip_address

    cf set-env service_broker_name \
    MONGODB_PASSWORD mongodb_aws_instance_password

    cf restart service_broker_name


LIST SERVICE BROKERS
    cf service-brokers

    # see service broker access level
    cf service-access

DELETE A SERVICE BROKER
    # the service created to bind
    # your app to the service-broker
    cf delete-service service_name

    cf delete-service-broker service_broker_name

    cf delete service_app_name


### ROUTE SERVICES
CREATE A USER-PROVIDED ROUTE SERVICE
    cf create-user-provided-service route_service_name \
    -r https://uri_to_reach_your_route_service_app

BIND THE USER-PROVIDED ROUTE SERVICE TO THE INTERCEPTED APP
    # capture the domain for your route-service and the
    # hostname of the app you are going to intercept
    cf routes

    # bind it
    cf bind-route-service route_service_domain \
    route_service_name \
    --hostname app_intercepting_hostname

CLEANUP
    cf unbind-route-service route_service_domain \
    route_service_name \
    --hostname app_intercepting_hostname


#### ENVIRONMENT VARIABLES (VCAP_SERVICES)


VIEW YOUR APP'S ENV VARIABLES
    cf env app_name

SET AN ENV VARIABLE
    cf set-env app_name env_name env_value1,env_value2[,...]

    # make sure to restart your app
    # for the env variables to take effect
    cf restart app_name


WIRING A SERVICE TO AN APP

PROVISION A ROUTE SERVICE INTANCE
    cf create-service market_service_name \
    market_service_plan_name service_name


BIND A ROUTE SERVICE TO YOUR APP
    cf bind-service app_name service_name

    # you will need to restart your app
    # so that the app can have access to the env variables
    cf restart app_name


VIEW CREATED SERVICES
    cf services


WIRING APPS TOGETHER
A user-provided service instance can be used to connect to any legacy system within your CF.

    # hook an app to another
    cf create-user-provided-service user_provided_service_name \
    -p uri
    # uri will wait for the app url,
    # e.g.: http://uri_to_reach_your_app

    # now bind the app you want to to this user-provided service
    cf bind-service app_to_hook_name user_provided_service_name

    cf restart app_to_hook_name


REBUILD APP DROPLET
Application droplets need to be rebuilt when there are new dependencies to pull in:

    cf restage app_name

-----------------------
#### Script for cup service 

### Unix 

         #!/bin/sh-x
             echo"Vaquarkhan_usersCUP-start"
        
     #cf cups VkhanService_users -p '{"service_uri":"https://vkhanroute.app.dev.xx.pcf.vkhan.com/path","app_username":"Test;Test1","app_password":"password1;password2"}'
       
      cf uups VkhanService_users  -p '{"service_uri":"https://vkhanroute.app.dev.xx.pcf.vkhan.com/path","app_username":"Test;Test1","app_password":"password1;password2"}'
        echo"Vaquarkhan_usersCUP-end" 



#### Window CLI

       cf uups VkhanService_users  -p 
 '{\"service_uri\":\"https://vkhanroute.app.dev.xx.pcf.vkhan.com/path\",\"app_username\":\"Test;Test1\",\"app_password\":\"password1;password2\"}'

Note you neeed to add skip char

------------------------

### Cheat Sheet
- https://blog.anynines.com/cloud-foundry-command-line-cheat-sheet/
- https://dzone.com/refcardz/cloud-foundry?chapter=1
- https://github.com/dennyzhang/cheatsheet-bosh-A4
- https://adinabna.github.io/cf-cli-cheatsheet/
- https://dzone.com/articles/cloud-foundry-for-developers
- https://docs.cloudfoundry.org/devguide/deploy-apps/start-restart-restage.html