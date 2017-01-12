The **PostValidation** module takes in the full simulation output provided by the [Driver](./Module:-Driver) module and computes a validity score (i.e., how well the output matches what we would expect). See the [source code](../blob/master/modules/PostValidation.py) to see what is defined by the abstract class.

## List of Implementations
* **[PostValidation_Dummy](../blob/master/modules/PostValidation_Dummy.py)**
    * Simply returns a score of "DUMMY" for everything
    * Requirements:
        * None
    * Config Parameters:
        * None