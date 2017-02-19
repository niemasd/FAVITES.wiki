The **ContactNetworkGenerator** module creates an edge list representing the input contact network (either by reading it from file or generating it). See the [source code](../blob/master/modules/ContactNetworkGenerator.py) to see what is defined by the abstract class.

## List of Implementations
* **[ContactNetworkGenerator_BarabasiAlbert](../blob/master/modules/ContactNetworkGenerator_BarabasiAlbert.py)**
    * Implements the ContactNetworkGenerator using the [Barabási-Albert model (BA) model](https://en.wikipedia.org/wiki/Barab%C3%A1si%E2%80%93Albert_model)
        * Under the BA model, a graph of *n* nodes is grown by attaching new nodes each with *m* edges that are preferentially attached to existing nodes with high degree
        * The resulting graphs are undirected
    * The contact network that was generated is written to a file named `contact_network.txt` in the user-specified output directory
    * Requirements:
        * [NetworkX](https://networkx.github.io/)
    * Config Parameters:
        * `num_cn_nodes`: Desired number of nodes in the contact network (*n*)
        * `num_edges_from_new`: The number of edges that are attached from new nodes to existing nodes (*m*)
        * `out_dir`: The simulation's output directory
* **[ContactNetworkGenerator_ErdosRenyi](../blob/master/modules/ContactNetworkGenerator_ErdosRenyi.py)**
    * Implements the ContactNetworkGenerator using the [Erdős–Rényi (ER) model](https://en.wikipedia.org/wiki/Erd%C5%91s%E2%80%93R%C3%A9nyi_model)
        * Under the ER model, each of the possible n(n-1)/2 undirected or n(n-1) directed edges is chosen with a probability *p*
    * The contact network that was generated is written to a file named `contact_network.txt` in the user-specified output directory
    * Requirements:
        * [NetworkX](https://networkx.github.io/)
    * Config Parameters:
        * `num_cn_nodes`: Desired number of nodes in the contact network
        * `er_prob`: The ER model probability *p*
        * `d_or_u`: "d" if you want directed edges, or "u" if you want undirected edges
        * `out_dir`: The simulation's output directory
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