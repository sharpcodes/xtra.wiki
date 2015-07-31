## Understanding Spec XML elements

Schema definition can be found [here](https://github.com/sharpcodes/xtra/blob/master/schema/schema.xsd)

* **TestSuite** : This element is the root of the spec files. A suite is made of one or more testtask nodes.
  *  Mandatory attribute : id
  * Permitted child elements : TestTask
  * **TestTask** : It's a logical representation of a test case.One can write multiple test tasks in a testsuite.
      *  Mandatory Attribute : id
      * Permitted child elements : Header(zero or more), Resource, Assertion(zero or more), StatusCheck
    * **Header** : Used for setting up headers for http calls.There can be more than one header node within a test task.
      * Mandatory Attribute : NA
      * Permitted Child elements : Key & Value
    * **Resource** : Used for providing the HTTP URL that must be accessed to execute the test task
        * Mandatory Attribute : NA
        * Permitted Child elements : NA
    * **Method** : Defines the HTTP method
        * Allowes Values : get,post,delete,put (case insensitive)
    * **Assertion** : Used for creating assertions
        * Mandatory Attribute : NA
        * Permitted Child Elements : ExpectedValue & ActualValue
    * **StatusCheck** : Used for comparing the http status that the resource responded with the one that is set in this element
       * Mandatory Attribute : NA
       * Permitted Child elements : NA
