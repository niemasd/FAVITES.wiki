The **NodeEvolution** module evolves the phylogenetic trees of the viruses within a specified node until a specified time. See the [source code](../blob/master/modules/NodeEvolution.py) to see what is defined by the abstract class.

## List of Implementations
* **[NodeEvolution_BirthDeath](../blob/master/modules/NodeEvolution_BirthDeath.py)**
    * Evolves viral phylogenetic trees based on a [Birth-Death process](https://en.wikipedia.org/wiki/Birth%E2%80%93death_process) using DendroPy's [birth_death_tree](https://pythonhosted.org/DendroPy/library/birthdeath.html#dendropy.model.birthdeath.birth_death_tree) function
    * Requirements:
        * [DendroPy](http://www.dendropy.org/)
    * Config Parameters:
        * `bd_birth`: The birth rate
        * `bd_birth_sd`: The standard deviation of the normally-distributed mutation added to the birth rate as it is inherited by daughter nodes
            * If 0, birth rate does not evolve on the tree
        * `bd_death`: The death rate
        * `bd_death_sd`: The standard deviation of the normally-distributed mutation added to the death rate as it is inherited by daughter nodes
            * If 0, death rate does not evolve on the tree
* **[NodeEvolution_DualBirth](../blob/master/modules/NodeEvolution_DualBirth.py)**
    * Evolves viral phylogenetic trees based on the [Dual-Birth](https://github.com/niemasd/Dual-Birth-Model) model
    * Requirements:
        * [NumPy](http://www.numpy.org/)
    * Config Parameters:
        * `rate_A`: The Dual-Birth activation rate, *λ*<sub>a</sub>
        * `rate_B`: The Dual-Birth birth rate, *λ*<sub>b</sub>
* **[NodeEvolution_None](../blob/master/modules/NodeEvolution_None.py)**
    * No speciations or deaths (the root simply propagates through time)
        * The result is a phylogenetic tree containing a single leaf
    * Requirements:
        * None
    * Config Parameters:
        * None
* **[NodeEvolution_PANGEA](../blob/master/modules/NodeEvolution_PANGEA.py)**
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
* **[NodeEvolution_Yule](../blob/master/modules/NodeEvolution_Yule.py)**
    * Evolves viral phylogenetic trees based on the [Yule](https://en.wikipedia.org/wiki/Yule%E2%80%93Simon_distribution) model
    * Requirements:
        * [NumPy](http://www.numpy.org/)
    * Config Parameters:
        * `yule_rate`: The Yule rate, *λ*