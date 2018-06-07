The **ContactNetworkEdge** module represents an edge in the [ContactNetwork](./Module:-ContactNetwork) module. See the [source code](../blob/master/modules/ContactNetworkEdge.py) to see what is defined by the abstract class.

## List of Implementations
* **[ContactNetworkEdge_NetworkX](../blob/master/modules/ContactNetworkEdge_NetworkX.py)**
    * Implements the ContactNetworkEdge module using the [NetworkX](https://networkx.github.io/) Python package
    * Requirements:
        * [NetworkX](https://networkx.github.io/)
    * Config Parameters:
        * None
* **[ContactNetworkEdge_PANGEA](../blob/master/modules/ContactNetworkEdge_PANGEA.py)**
    * Wrapper for [PANGEA.HIV.sim](https://github.com/olli0601/PANGEA.HIV.sim)
    * This is not supported in the Docker/Singularity images from FAVITES 1.1.11 onward
    * Requirements:
        * None
    * Config Parameters
        * None