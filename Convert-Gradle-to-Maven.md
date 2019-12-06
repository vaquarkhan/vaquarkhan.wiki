To convert Gradle to Maven
Add Maven plugin  the build.gradle file. 

   build.gradle should look like this: 

                    apply plugin: 'java'
                    apply plugin: 'maven'
 
                    group = 'com.bazlur.app'
                   // artifactId is taken by default, from folder name
                   version = '0.1-SNAPSHOT'
 
                  dependencies {
                     compile 'commons-lang:commons-lang:2.3'
                   }

Now run 

                 gradle install

 Directory containing build.gradle will do the job. It will create pom-default.xml in the build/poms subfolder
