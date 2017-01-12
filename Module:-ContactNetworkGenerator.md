The **ContactNetworkGenerator** module creates an edge list representing the input contact network (either by reading it from file or generating it). See the [source code](../blob/master/modules/ContactNetworkGenerator.py) to see what is defined by the abstract class.

## List of Implementations
* **[ContactNetworkGenerator_File](../blob/master/modules/ContactNetworkGenerator_File.py)**
    * Implements the ContactNetworkGenerator module such that the contact network edge list is read from file
    * Requirements:
        * None
    * Config Parameters:
        * `contact_network_file`: Full path to the file storing the contact network, represented in the [FAVITES Contact Network File Format](./File-Formats#contact-network-file-format).
* **[ContactNetworkGenerator_RandomNumsNodeEdge](../blob/master/modules/ContactNetworkGenerator_RandomNumsNodeEdge.py)**
    * Implements the ContactNetworkGenerator by creating a user-specified number of nodes and then randomly placing a user-specified number of edges on the graph (via the uniform distribution)
    * The contact network that was generated is written to a file named `contact_network.txt` in the user-specified output directory
    * Requirements:
        * None