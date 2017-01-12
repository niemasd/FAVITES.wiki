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
    * Config Parameters:
        * `num_cn_nodes`: Desired number of nodes in the contact network
        * `num_cn_edges`: Desired number of edges in the contact network
        * `d_or_u`: "d" if you want directed edges, or "u" if you want undirected edges
        * `out_dir`: The simulation's output directory