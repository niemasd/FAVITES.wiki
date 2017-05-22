The **SeedSelection** module chooses which nodes in the [ContactNetwork](./Module:-ContactNetwork) object to be initially infected. See the [source code](../blob/master/modules/SeedSelection.py) to see what is defined by the abstract class.

## List of Implementations
* **[SeedSelection_EdgeWeighted](../blob/master/modules/SeedSelection_EdgeWeighted.py)**
    * The probability at which a node is chosen is weighted by its degree
    * Requirements:
        * None
    * Config Parameters:
        * `num_seeds`: The desired number of seed nodes
* **[SeedSelection_PANGEA](../blob/master/modules/SeedSelection_PANGEA.py)**
    * Wrapper for [PANGEA.HIV.sim](https://github.com/olli0601/PANGEA.HIV.sim)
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
    * Config Parameters
        * `Rscript_path`: The path to your `Rscript` executable (or simply `"Rscript"` if it is in your `PATH` variable)
        * All `pangea_` parameters, which correspond to PANGEA.HIV.sim parameters (see entry in [FAVITES_ModuleList.json](../blob/master/modules/FAVITES_ModuleList.json) for complete list, and see PANGEA.HIV.sim help for details)
            * Use `""` for default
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