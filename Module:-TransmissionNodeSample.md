The **TransmissionNodeSample** module chooses two nodes to be involved in a given transmission event. See the [source code](../blob/master/modules/TransmissionNodeSample.py) to see what is defined by the abstract class.

## List of Implementations
* **[TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py)**
    * For use with a GEMF [TransmissionTimeSample](./Module:-TransmissionTimeSample) module
    * Requirements:
        * Must use `EndCriteria_GEMF` module
        * Must use a GEMF [TransmissionTimeSample](./Module:-TransmissionTimeSample) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
* **[TransmissionNodeSample_PANGEA](../blob/master/modules/TransmissionNodeSample_PANGEA.py)**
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
* **[TransmissionNodeSample_RandomMultiInfection](../blob/master/modules/TransmissionNodeSample_RandomMultiInfection.py)**
    * For each transmission, the source node is selected from the set of all infected nodes in the Contact Network with equal probability, and the destination node is selected from the set of all of the source's neighbors with equal probability
        * In other words, multi-infections are allowed
    * Requirements:
        * None
    * Config Parameters:
        * None
* **[TransmissionNodeSample_RandomSingleInfection](../blob/master/modules/TransmissionNodeSample_RandomSingleInfection.py)**
    * For each transmission, the source node is selected from the set of all infected nodes in the Contact Network with equal probability, and the destination node is selected from the set of all of the source's uninfected neighbors with equal probability
    * Requirements:
        * None
    * Config Parameters:
        * None
* **[TransmissionNodeSample_SI](../blob/master/modules/TransmissionNodeSample_SI.py)**
    * Transmission network is simulated via the [SI model](http://math.jccc.edu:8180/webMathematica/JSP/mmartin/SImodel.jsp)
    * Requirements:
        * Must use `TransmissionTimeSample_SI` module
    * Config Parameters:
        * `infection_rate`: The rate at which susceptible individuals are infected (per infected and time)
* **[TransmissionNodeSample_TransmissionFile](../blob/master/modules/TransmissionNodeSample_TransmissionFile.py)**
    * Transmission network is read from file
    * Requirements:
        * Must use `EndCriteria_TransmissionFile` module
        * Must use `SeedSelection_TransmissionFile` module
        * Must use `TransmissionTimeSample_TransmissionFile` module
    * Config Parameters:
        * `transmission_network_file`: The desired transmission network, represented in the [FAVITES Transmission Network File Format](./File-Formats#transmission-network-file-format)