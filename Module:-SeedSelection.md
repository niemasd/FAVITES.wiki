The **SeedSelection** module chooses which nodes in the [ContactNetwork](./Module:-ContactNetwork) object to be initially infected. See the [source code](../blob/master/modules/SeedSelection.py) to see what is defined by the abstract class.

## List of Implementations
* **[SeedSelection_EdgeWeighted](../blob/master/modules/SeedSelection_EdgeWeighted.py)**
    * The probability at which a node is chosen is weighted by its degree
    * Requirements:
        * None
    * Config Parameters:
        * `num_seeds`: The desired number of seed nodes
* **[SeedSelection_Random](../blob/master/modules/SeedSelection_Random.py)**
    * Seed nodes are selected from the set of all nodes in the contact network with equal probability
    * Requirements:
        * None
    * Config Parameters:
        * `num_seeds`: The desired number of seed nodes
* **[SeedSelection_TransmissionFile](../blob/master/modules/SeedSelection_TransmissionFile.py)**
    * Transmission network is read from file
    * Requirements:
        * Must use `EndCriteria_TransmissionFile` module
        * Must use `TransmissionNodeSample_TransmissionFile` module
        * Must use `TransmissionTimeSample_TransmissionFile` module
    * Config Parameters:
        * `transmission_network_file`: The desired transmission network, represented in the [FAVITES Transmission Network File Format](./File-Formats#transmission-network-file-format)
        * `seed_file`: The desired seed nodes, represented in the [FAVITES Seed File Format](./File-Formats#seed-file-format)