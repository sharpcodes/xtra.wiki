## Accessing Properties inside the TestCase XML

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

## Populating Request body
It's simple to validate APIs that need request body 

```xml
<testSuite id="example1">
    <testTask id="testEcho">
         <header>
             <key>accept</key>
             <value>application/json</value>
         </header>
<!--Access properties from property files using keys -->
          <resource>${props:postUrl}</resource>
            <method>post</method>
            <body>{name:"blah blah",address:"blah blah"}</body>
           <!--validate if the post was successful -->
            <statusCheck>200</statusCheck>
        </testTask>
</testSuite>
```

## Traversing Json Nodes from response object
 Consider a scenario where you would like to call a http resource and validate the accuracy of the response object

ex : Calling an Address API that needs a userId and verify that the correct values are returned. 
For this example, we are assuming that a test user is already set up with a known test address. We will discuss later as to how this example can be extended to add and validate address without relying on a pre-populated test test data.

**Test Data**

* UserId : 110011
* Address Response expected from the API : 
```
{"userId":110011,addresses:[{addressId:101,street:"testStreet",city:"testCity",zipCode:"0000",Country:"testCountry"}]} 
```

```xml
<testSuite id="example1">
    <testTask id="testAddress">
         <header>
             <key>accept</key>
             <value>application/json</value>
         </header>
<!--Access properties from property files using keys -->
          <resource>${props:addressUrl}?userId=110011</resource>
            <method>get</method>
            <statusCheck>200</statusCheck>
            <assertion>
                <expected>testStreet</expected>
               <!----Within a testsuite, the json response object from a resource invocation can be accessed as follows ${context:<testTaskId>.<jsonPath>}---->
                <actual>${context:testAddress.addresses[0].testStreet}</actual>
        </testTask>
</testSuite>
```
 

## Accessing values from other test case

 ![](https://github.com/sharpcodes/resources/blob/master/images/testsuite-task.jpg)

A testsuite represents a logical grouping of related test cases. Imagine a scenario where a response from one API call is needed to execute a testcase for another API call. 

Ex : Login API followed by  Add to Cart in a retail webservice catalogue. 
To faciliate such cases, the framework allows for accessing the response object of another testCase based on it's testCaseId.

```xml
<testSuite id="cartFlow">
    <testTask id="login">
         <header>
             <key>accept</key>
             <value>application/json</value>
         </header>
<!--Access properties from property files using keys -->
          <resource>${props:loginUrl}</resource>
            <method>get</method>
            <statusCheck>200</statusCheck>
        </testTask>
    <testTask id="addToCart">
         <header>
             <key>accept</key>
             <value>application/json</value>
         </header>
         <header>
             <key>loginToken</key>
            <!--${context:<testCaseId>.<jsonNode>} -->
             <value>${context:login.authToken}</value>
         </header>
<!--Access properties from property files using keys -->
          <resource>${props:addToCartUrl}</resource>
            <method>post</method>
            <body>
           <!-- Add the request body json here-->
            </body>
            <statusCheck>200</statusCheck>
        </testTask>
</testSuite>
```