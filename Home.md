# XTRA 
Xml based Testing for Restful APIs

### Creating and running your test case in 3 easy steps

**Step1** : Write your test case in an XML format 

File name: _example1.xml_

File location : _/home/specs_

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<testSuite id="example1"> 
   <testTask id="testEcho"> 
     <header> 
       <key>accept</key> 
       <value>application/json</value> 
     </header> 
     <resource>http://echo.jsontest.com</resource> 
     <method>get</method> 
     <statusCheck>200</statusCheck> 
   </testTask> 
</testSuite>
```

**Step 2** : 
Run the Xtra engine (View argument list  [here](https://github.com/sharpcodes/xtra/wiki/Configuration))

```
java -jar xtra.jar --spec /home/specs --output /home/results --logs /home/results/logs
```

**Step 3** : 
View the results in the output file 
File name : _suite-example1.xml_ (suite-<testSuiteId>.xml) 
File location : _/home/results_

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
      </httpResponse>
  </value>
  </entry>
 </results>
</testSuite>
```
