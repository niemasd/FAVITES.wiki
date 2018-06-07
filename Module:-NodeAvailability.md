The **NodeAvailability** module subsamples the nodes in the Contact Network (to simulate imperfect epidemiological efforts). See the [source code](../blob/master/modules/NodeAvailability.py) to see what is defined by the abstract class.

## List of Implementations
* **[NodeAvailability_Bernoulli](../blob/master/modules/NodeAvailability_Bernoulli.py)**
    * For each infected Contact Network node, sample from a Bernoulli trial with a user-specified probability of success, and only sample this individual upon success
    * Requirements:
        * None
    * Config Parameters:
        * `node_sample_prob`: The probability of success, *p*, for the Bernoulli trials
* **[NodeAvailability_None](../blob/master/modules/NodeAvailability_None.py)**
    * No infected individuals in the Contact Network are available
    * Requirements:
        * Must use [NumTimeSample_None](../blob/master/modules/NumTimeSample_None.py) module
        * Must use [TimeSample_None](../blob/master/modules/TimeSample_None.py) module
    * Config Parameters:
        * None
* **[NodeAvailability_PANGEA](../blob/master/modules/NodeAvailability_PANGEA.py)**
    * Wrapper for [PANGEA.HIV.sim](https://github.com/olli0601/PANGEA.HIV.sim)
    * This is not supported in the Docker/Singularity images from FAVITES 1.1.11 onward
    * Requirements:
        * [R](https://www.r-project.org/)
        * [PANGEA.HIV.sim](https://github.com/olli0601/PANGEA.HIV.sim)
        * Must use [ContactNetwork_PANGEA](../blob/master/modules/ContactNetwork_PANGEA.py) module
        * Must use [ContactNetworkGenerator_PANGEA](../blob/master/modules/ContactNetworkGenerator_PANGEA.py) module
        * Must use [EndCriteria_Instant](../blob/master/modules/EndCriteria_Instant.py) module
        * Must use [NodeAvailability_PANGEA](../blob/master/modules/NodeAvailability_PANGEA.py) module
        * Must use [NodeEvolution_PANGEA](../blob/master/modules/NodeEvolution_PANGEA.py) module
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
* **[NodeAvailability_Perfect](../blob/master/modules/NodeAvailability_Perfect.py)**
    * Perfect sampling of all infected Transmission Network nodes
    * Requirements:
        * None
    * Config Parameters:
        * None
* **[NodeAvailability_TransmissionWeighted](../blob/master/modules/NodeAvailability_TransmissionWeighted.py)**
    * The probability that a given ContactNetwork node is sampled is weighted by the number of transmission events in which the node was involved (either as the infector or the infectee)
    * Requirements:
        * None
    * Config Parameters:
        * `node_sample_fraction`: The fraction of total infected nodes you wish to sample