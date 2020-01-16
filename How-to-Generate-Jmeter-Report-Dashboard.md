In Apache jmeter 3.0 version it has given reportgeneration properties file ,if you open that file it will display all report generation configuration details,simply copy those jmeter.reportgenerator configuration in User Properties file

------------------------
Now run following command :+1


                  jmeter -g C:\vaquarkhan\Software-Testing.csv -o C:\vaquarkhan\Reports


------------------------

- https://github.com/vaquarkhan/web-performance-testing-jmeter
- https://github.com/vaquarkhan/jmeter-ec2
- https://github.com/vaquarkhan/jmeter-example-test-plans
- https://stackoverflow.com/questions/38263768/how-do-i-generate-a-dashboard-report-in-jmeter/38282263
- https://learn-jmeter.blogspot.com/2016/10/how-to-generate-jmeter-report-dashboard.html
- https://www.testingexcellence.com/jmeter-tutorial-testing-rest-web-services/



-----------------------

Go to your jmeter bin folder and run following command , make sure ur csv file should be correct

     jmeter -g C:\vaquarkhan\Software-Testing.csv -o C:\vaquarkhan\Reports
