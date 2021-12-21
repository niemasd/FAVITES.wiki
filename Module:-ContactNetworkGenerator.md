The **ContactNetworkGenerator** module creates an edge list representing the input contact network (either by reading it from file or generating it). See the [source code](../blob/master/modules/ContactNetworkGenerator.py) to see what is defined by the abstract class.

## List of Implementations
### **[ContactNetworkGenerator_BarabasiAlbert](../blob/master/modules/ContactNetworkGenerator_BarabasiAlbert.py)**
* Implements the ContactNetworkGenerator using the [Barabási-Albert (BA) model](https://en.wikipedia.org/wiki/Barab%C3%A1si%E2%80%93Albert_model)
    * Under the BA model, a graph of *n* nodes is grown by attaching new nodes each with *m* edges that are preferentially attached to existing nodes with high degree
    * The resulting graphs are undirected
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NetworkX](https://networkx.github.io/)
* Config Parameters:
    * `num_cn_nodes`: Desired number of nodes in the contact network (*n*)
    * `num_edges_from_new`: The number of edges that are attached from new nodes to existing nodes (*m*)
        * This number is roughly half the average node degree

### **[ContactNetworkGenerator_BarabasiAlbertExtended](../blob/master/modules/ContactNetworkGenerator_BarabasiAlbertExtended.py)**
* Implements the ContactNetworkGenerator using the [Extended Barabási-Albert (BA) model](https://doi.org/10.1103/PhysRevLett.85.5234)
    * With *p* probability, *m* new edges are added to the graph, starting from randomly chosen existing nodes and attached preferentially at the other end
    * With *q* probability, *m* existing edges are rewired by randomly choosing an edge and rewiring one end to a preferentially chosen node
    * With (1−*p*−*q*) probability, *m* new nodes are added to the graph with edges attached preferentially
    * When *p* = *q* = 0, the model behaves just like the Barabási–Albert model
    * The resulting graphs are undirected
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NetworkX](https://networkx.github.io/)
* Config Parameters:
    * `num_cn_nodes`: Desired number of nodes in the contact network (*n*)
    * `num_edges_from_new`: The number of edges that are attached from new nodes to existing nodes (*m*)
    * `bae_p`: The probability value for adding an edge between existing nodes (*p*)
    * `bae_q`: The probability value of rewiring of existing edges (*q*)
        * `bae_p` + `bae_q` < 1

### **[ContactNetworkGenerator_Barbell](../blob/master/modules/ContactNetworkGenerator_Barbell.py)**
* Implements the ContactNetworkGenerator using the [Barbell Graph](https://en.wikipedia.org/wiki/Barbell_graph)
    * Two identical complete graphs *K*{*m1*} form the left and right bells and are connected by a path *P*{*m2*}.
    * The resulting graphs are undirected
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NetworkX](https://networkx.github.io/)
* Config Parameters:
    * `barbell_m1`: The *m1* parameter of the Barbell Graph
    * `barbell_m2`: The *m2* parameter of the Barbell Graph

### **[ContactNetworkGenerator_Caveman](../blob/master/modules/ContactNetworkGenerator_Caveman.py)**
* Implements the ContactNetworkGenerator using the [Caveman Graph](http://mathworld.wolfram.com/CavemanGraph.html)
    * The resulting graphs are undirected
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NetworkX](https://networkx.github.io/)
* Config Parameters:
    * `cave_num_cliques`: Number of cliques
    * `cave_clique_size`: Number of nodes in each clique

### **[ContactNetworkGenerator_CavemanConnected](../blob/master/modules/ContactNetworkGenerator_CavemanConnected.py)**
* Implements the ContactNetworkGenerator using the [Connected Caveman Graph](http://mathworld.wolfram.com/CavemanGraph.html)
    * The resulting graphs are undirected
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NetworkX](https://networkx.github.io/)
* Config Parameters:
    * `cave_num_cliques`: Number of cliques
    * `cave_clique_size`: Number of nodes in each clique

### **[ContactNetworkGenerator_CavemanRelaxed](../blob/master/modules/ContactNetworkGenerator_CavemanRelaxed.py)**
* Implements the ContactNetworkGenerator using the [Relaxed Caveman Graph](https://networkx.github.io/documentation/networkx-1.10/reference/generated/networkx.generators.community.relaxed_caveman_graph.html)
    * The resulting graphs are undirected
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NetworkX](https://networkx.github.io/)
* Config Parameters:
    * `cave_num_cliques`: Number of cliques
    * `cave_clique_size`: Number of nodes in each clique
    * `cave_prob`: Probability of rewiring each edge

### **[ContactNetworkGenerator_CCMnetPy](../blob/master/modules/ContactNetworkGenerator_CCMnetPy.py)**
* Implements the ContactNetworkGenerator using [CCMnet_py](https://github.com/ravigoyalgit/CCMnet_py) ([Goyal *et al*., 2014](https://doi.org/10.1017/nws.2014.2))
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NetworkX](https://networkx.github.io/)
    * [NumPy](https://numpy.org/)
    * [pandas](https://pandas.pydata.org/)
* Config Parameters:
    * `num_cn_nodes`: Desired number of nodes in the contact network (*n*)
    * `network_stats`: List of network properties to include in the model. Options:
        * `"Degree"`: Degree distribution
        * `"Mixing"`: Mixing distribution
        * `"Density"`: Network density (NOT IMPLEMENTED YET)
        * `"DegMixing"`: Degree mixing matrix (NOT IMPLEMENTED YET)
        * `"Triangles"`: Number of 3-cycles (NOT IMPLEMENTED YET)
    * `prob_dists`: List of distributions associated with each network property listed in `network_stats`. Options:
        * `"MultinomialPoisson"`: Multinomial Poisson distribution
        * `"Normal"`: Normal distribution (NOT IMPLEMENTED YET)
    * `prob_dist_params`: TODO CONTINUE HERE

### **[ContactNetworkGenerator_Communities](../blob/master/modules/ContactNetworkGenerator_Communities.py)**
* Implements the ContactNetworkGenerator such that each community in the graph is generated from a user-specified existing ContactNetworkGenerator implementation, and random edges are placed between the communities with some probability
    * The edges that connect individuals across communities are undirected
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NumPy](http://www.numpy.org/)
    * Any requirements for any of the chosen ContactNetworkGenerator module implementations
* Config Parameters:
    * `cn_generators`: A list of dictionaries such that each `i`-th dictionary corresponds to the `i`-th community
        * One key in the `i`-th dictionary must be `"ContactNetworkGenerator"`, and its value must be one of the existing ContactNetworkGenerator implementations (including this one)
        * The remaining keys must be the config parameters and values for the chosen ContactNetworkGenerator implementation for the `i`-th community
        * For example, `[{"ContactNetworkGenerator":"Complete","num_cn_nodes":10},{"ContactNetworkGenerator":"Complete","num_cn_nodes":20}]` will create two communities (one with 10 individuals and the other with 20), each using **[ContactNetworkGenerator_Complete](../blob/master/modules/ContactNetworkGenerator_Complete.py)**
    * `cn_p_across`: The probability that a given possible inter-community edge will be created

### **[ContactNetworkGenerator_Complete](../blob/master/modules/ContactNetworkGenerator_Complete.py)**
* Implements the ContactNetworkGenerator using the [Complete Graph](https://en.wikipedia.org/wiki/Complete_graph)
    * The resulting graphs are undirected
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NetworkX](https://networkx.github.io/)
* Config Parameters:
    * `num_cn_nodes`: Desired number of nodes in the contact network

### **[ContactNetworkGenerator_DegreeDistribution](../blob/master/modules/ContactNetworkGenerator_DegreeDistribution.py)**
* Implements the ContactNetworkGenerator by generating a random graph with a user-given degree distribution
    * The resulting graphs are undirected
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NetworkX](https://networkx.github.io/)
* Config Parameters:
    * `cn_degree_distribution`: Desired degree distribution as a dictionary in which keys are degrees (positive integers) and values are counts (positive integers) denoting the number of individuals with a given degree
    * `cn_tries`: The number of tries to generate the graph
        * This function is not guaranteed to succeed. See the [NetworkX documentation](https://networkx.github.io/documentation/latest/reference/generated/networkx.generators.degree_seq.random_degree_sequence_graph.html) for more information

### **[ContactNetworkGenerator_ErdosRenyi](../blob/master/modules/ContactNetworkGenerator_ErdosRenyi.py)**
* Implements the ContactNetworkGenerator using the [Erdős–Rényi (ER) model](https://en.wikipedia.org/wiki/Erd%C5%91s%E2%80%93R%C3%A9nyi_model)
    * Under the ER model, each of the possible n(n-1)/2 undirected or n(n-1) directed edges is chosen with a probability *p*
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NetworkX](https://networkx.github.io/)
* Config Parameters:
    * `num_cn_nodes`: Desired number of nodes in the contact network
    * `er_prob`: The ER model probability *p*
    * `d_or_u`: "d" if you want directed edges, or "u" if you want undirected edges

### **[ContactNetworkGenerator_File](../blob/master/modules/ContactNetworkGenerator_File.py)**
* Implements the ContactNetworkGenerator module such that the contact network edge list is read from file
* Requirements:
    * None
* Config Parameters:
    * `contact_network_file`: Full path to the file storing the contact network, represented in the [FAVITES Contact Network File Format](./File-Formats#contact-network-file-format).

### **[ContactNetworkGenerator_NewmanWattsStrogatz](../blob/master/modules/ContactNetworkGenerator_NewmanWattsStrogatz.py)**
* Implements the ContactNetworkGenerator using the [Newman-Watts-Strogatz model](https://doi.org/10.1016/S0375-9601(99)00757-4)
    * The algorithm behind the WS model is as follows:
        1. Create a ring over *n* nodes
        2. Each node in the ring is connected with its *k* nearest neighbors (*k*-1 neighbors if *k* is odd)
        3. Shortcuts are created by replacing some edges as follows:
            * For each edge (*u*,*v*) in the underlying "*n*-ring with *k* nearest neighbors":
                * With probability *p*, add a new edge (*u*,*w*) with a uniformly random choice of existing node *w*
    * The resulting graphs are undirected
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NetworkX](https://networkx.github.io/)
* Config Parameters:
    * `num_cn_nodes`: Desired number of nodes in the contact network (*n*)
    * `nws_k`: Each node is connected to *k* nearest neighbors in ring topology
    * `nws_prob`: The probability of rewiring each edge (*p*)

### **[ContactNetworkGenerator_PANGEA](../blob/master/modules/ContactNetworkGenerator_PANGEA.py)**
* Wrapper for [PANGEA.HIV.sim](https://github.com/olli0601/PANGEA.HIV.sim)
* This is not supported in the Docker/Singularity images from FAVITES 1.1.11 onward
* Requirements:
    * [R](https://www.r-project.org/)
    * [PANGEA.HIV.sim](https://github.com/olli0601/PANGEA.HIV.sim)
    * Must use [ContactNetwork_PANGEA](../blob/master/modules/ContactNetwork_PANGEA.py) module
    * Must use [ContactNetworkGenerator_PANGEA](../blob/master/modules/ContactNetworkGenerator_PANGEA.py) module
    * Must use [EndCriteria_Instant](../blob/master/modules/EndCriteria_Instant.py) module
    * Must use [NodeEvolution_PANGEA](../blob/master/modules/NodeEvolution_PANGEA.py) module
    * Must use [NodeSample_PANGEA](../blob/master/modules/NodeSample_PANGEA.py) module
    * Must use [NumBranchSample_All](../blob/master/modules/NumBranchSample_All.py) module
    * Must use [NumTimeSample_PANGEA](../blob/master/modules/NumTimeSample_PANGEA.py) module
    * Must use [PostValidation_Dummy](../blob/master/modules/PostValidation_Dummy.py) module
    * Must use [SeedSelection_PANGEA](../blob/master/modules/SeedSelection_PANGEA.py) module
    * Must use [SeedSequence_PANGEA](../blob/master/modules/SeedSequence_PANGEA.py) module
    * Must use [SequenceEvolution_PANGEA](../blob/master/modules/SequenceEvolution_PANGEA.py) module
    * Must use [SourceSample_PANGEA](../blob/master/modules/SourceSample_PANGEA.py) module
    * Must use [TimeSample_PANGEA](../blob/master/modules/TimeSample_PANGEA.py) module
    * Must use [TransmissionNodeSample_PANGEA](../blob/master/modules/TransmissionNodeSample_PANGEA.py) module
    * Must use [TransmissionTimeSample_PANGEA](../blob/master/modules/TransmissionTimeSample_PANGEA.py) module
    * Must use [TreeUnit_Same](../blob/master/modules/TreeUnit_Same.py) module
* Config Parameters
    * `Rscript_path`: The path to your `Rscript` executable (or simply `"Rscript"` if it is in your `PATH` variable)
    * All `pangea_` parameters, which correspond to PANGEA.HIV.sim parameters (see entry in [FAVITES_ModuleList.json](../blob/master/modules/FAVITES_ModuleList.json) for complete list, and see PANGEA.HIV.sim help for details)
        * Use `""` for default

### **[ContactNetworkGenerator_PowerlawClusterGraph](../blob/master/modules/ContactNetworkGenerator_PowerlawClusterGraph.py)**
* Implements the ContactNetworkGenerator using the [Powerlaw Cluster Graph model](https://arxiv.org/ct?url=http%3A%2F%2Fdx.doi.org%2F10%252E1103%2FPhysRevE%252E65%252E026107&v=754924bd)
    * The resulting graphs are undirected
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NetworkX](https://networkx.github.io/)
* Config Parameters:
    * `num_cn_nodes`: Desired number of nodes in the contact network (*n*)
    * `pcg_m`: The number of random edges to add for each new node (*m*)
    * `pcg_p`: The probability of adding a triangle after adding a random edge (*p*)

### **[ContactNetworkGenerator_RandomPartitionGraph](../blob/master/modules/ContactNetworkGenerator_RandomPartitionGraph.py)**
* Implements the ContactNetworkGenerator using the [Random Partition Graph](https://networkx.github.io/documentation/stable/reference/generated/networkx.generators.community.random_partition_graph.html)
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NetworkX](https://networkx.github.io/)
* Config Parameters:
    * `rpg_sizes`: Sizes of groups (`list` of `int`)
    * `rpg_p_in`: Probability of edges within groups
    * `rpg_p_out`: Probability of edges between groups
    * `d_or_u`: "d" if you want directed edges, or "u" if you want undirected edges

### **[ContactNetworkGenerator_RegularGraph](../blob/master/modules/ContactNetworkGenerator_RegularGraph.py)**
* Implements the ContactNetworkGenerator using the [*k*-Regular Graph model](https://en.wikipedia.org/wiki/Regular_graph)
    * The resulting graphs are undirected
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NetworkX](https://networkx.github.io/)
* Config Parameters:
    * `num_cn_nodes`: Desired number of nodes in the contact network (*n*)
    * `cn_degree`: The desired degree of each node in the contact network (*k*)

### **[ContactNetworkGenerator_WattsStrogatz](../blob/master/modules/ContactNetworkGenerator_WattsStrogatz.py)**
* Implements the ContactNetworkGenerator using the [Watts-Strogatz (WS) model](https://en.wikipedia.org/wiki/Watts_and_Strogatz_model)
    * The algorithm behind the WS model is as follows:
        a. Create a ring over *n* nodes
        b. Each node in the ring is connected with its *k* nearest neighbors (*k*-1 neighbors if *k* is odd)
        c. Shortcuts are created by replacing some edges as follows:
            * For each edge (*u*,*v*) in the underlying "*n*-ring with *k* nearest neighbors":
                * With probability *p*, replace it with a new edge (*u*,*w*) with a uniformly random choice of existing node *w*
    * The resulting graphs are undirected
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NetworkX](https://networkx.github.io/)
* Config Parameters:
    * `num_cn_nodes`: Desired number of nodes in the contact network (*n*)
    * `ws_k`: Each node is connected to *k* nearest neighbors in ring topology
    * `ws_prob`: The probability of rewiring each edge (*p*)

### **[ContactNetworkGenerator_WattsStrogatzConnected](../blob/master/modules/ContactNetworkGenerator_WattsStrogatzConnected.py)**
* Implements the ContactNetworkGenerator using the [Watts-Strogatz model](https://en.wikipedia.org/wiki/Watts_and_Strogatz_model), but guaranteed that the resulting graph is connected
    * The algorithm behind the WS model is as follows:
        1. Create a ring over *n* nodes
        2. Each node in the ring is connected with its *k* nearest neighbors (*k*-1 neighbors if *k* is odd)
        3. Shortcuts are created by replacing some edges as follows:
            * For each edge (*u*,*v*) in the underlying "*n*-ring with *k* nearest neighbors":
                * With probability *p*, add a new edge (*u*,*w*) with a uniformly random choice of existing node *w*
        4. The entire process is repeated until a connected graph results
    * The resulting graphs are undirected
* The contact network that was generated is written to a file named `contact_network.txt.gz` in the user-specified output directory
* Requirements:
    * [NetworkX](https://networkx.github.io/)
* Config Parameters:
    * `num_cn_nodes`: Desired number of nodes in the contact network (*n*)
    * `wsc_k`: Each node is connected to *k* nearest neighbors in ring topology
    * `wsc_prob`: The probability of rewiring each edge (*p*)
    * `wsc_tries`: The number of tries to generate the graph