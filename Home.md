Welcome to the xtra wiki!

XTRA - Xml based Testing for Restful APIs

Step1 : Write your test case in an XML format 

File name : example1.xml
File location : /home/specs

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<testSuite id="example1"> 
   <testTask id="testEcho"> 
     <header> 
       <key>accept</key> 
       <value>application/json</value> 
     </header> 
     <resource>http://echo.jsontest.com/resource> 
     <method>get</method> 
     <statusCheck>200</statusCheck> 
   </testTask> 
</testSuite>
```
Step 2 : 
Run the Xtra engine 

java -jar xtra.jar --spec /home/specs --output /home/results --logs /home/results/logs

Step 3 : 
View the results in the output file 
File name : suite-example1.xml (suite-<testSuiteId>.xml) 

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<testSuite id="example1">
  <testTask id="testId1">
   <resource>http://echo.jsontest.com/</resource>
   <method>get</method>
   <statusCheck>200</statusCheck>
   <assertion>
     <actual>200</actual>
     <expected>200</expected>
     <name>http status code</name>
     <passed>true</passed>
   </assertion>
   <header>
    <key>accept</key>
    <value>application/json</value>
    </header>
    <passed>true</passed>
 </testTask>
 <errorCount>0</errorCount>
 <failureCount>0</failureCount>
 <results>
 <entry>
     <key>101</key>
 <value>
     <httpStatus>200</httpStatus>
     <httpResponse>
               ---HTML response dump from http://echo.jsontest.com/ -
</value>
 </entry>
 </results>
</testSuite>
```