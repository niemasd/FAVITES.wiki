The **ContactNetwork** module stores (and manipulates) the inputted contact network. See the [source code](../blob/master/modules/ContactNetwork.py) to see what is defined by the abstract class.

## List of Implementations
* **[ContactNetwork_NetworkX](../blob/master/modules/ContactNetwork_NetworkX.py)**
    * Implements the ContactNetwork module using the [NetworkX](https://networkx.github.io/) Python package
    * Uses the [ContactNetworkEdge_NetworkX](../blob/master/modules/ContactNetworkEdge_NetworkX.py) implementation of the ContactNetworkEdge module
    * Uses the [ContactNetworkNode_NetworkX](../blob/master/modules/ContactNetworkNode_NetworkX.py) implementation of the ContactNetworkNode module
    * Requirements:
        * [NetworkX](https://networkx.github.io/)
    * Config Parameters:
        * None