## Injecting Properties into Test Cases

If property files were supplied to the xtra engine during execution, then they are accessible in the test case XML files as follows
 
Sample property 

File : **/home/props/test.properties**

```
homeUrl=https://github.com/sharpcodes/xtra
```

SpecXml : **/home/specs/example1.xml**

```xml
<testSuite id="example1">
    <testTask id="testEcho">
         <header>
             <key>accept</key>
             <value>application/json</value>
         </header>
<!--Access properties from property files using keys -->
          <resource>${props:homeUrl}</resource>
            <method>get</method>
            <statusCheck>200</statusCheck>
        </testTask>
</testSuite>
```

Running the job
```
java -jar xtra.jar --spec /home/specs --output /home/results --log /home/results/logs --props /home/props/test.properties
```

## Accessing values from other test case
