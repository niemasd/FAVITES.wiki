The **ContactNetworkGenerator** module creates an edge list representing the input contact network (either by reading it from file or generating it). See the [source code](../blob/master/modules/ContactNetworkGenerator.py) to see what is defined by the abstract class.

## List of Implementations
* **[ContactNetworkGenerator_File](../blob/master/modules/ContactNetworkGenerator_File.py)**
    * Implements the ContactNetworkGenerator module such that the contact network edge list is read from file
    * Requirements:
        * None