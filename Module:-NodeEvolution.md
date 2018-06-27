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
    * Evolves viral phylogenetic trees based on the [Dual-Birth](https://doi.org/10.1093/sysbio/syx088) model
    * Requirements:
        * [Dual-Birth Simulator](https://github.com/niemasd/Dual-Birth-Simulator)
        * [TreeSwift](https://github.com/niemasd/TreeSwift)
    * Config Parameters:
        * `dualbirth_path`: The path to your `dualbirth` executable (or simply `"dualbirth"` if it is in your `PATH` variable)
        * `rate_A`: The Dual-Birth activation rate, *λ*<sub>a</sub>
        * `rate_B`: The Dual-Birth birth rate, *λ*<sub>b</sub>
* **[NodeEvolution_File](../blob/master/modules/NodeEvolution_File.py)**
    * The phylogenetic tree(s) is/are loaded from file
    * Requirements:
        * None
    * Config Parameters:
        * `tree_file`: The Newick tree file in unit of time
* **[NodeEvolution_None](../blob/master/modules/NodeEvolution_None.py)**
    * Speciations only occur at transmission events
    * Requirements:
        * None
    * Config Parameters:
        * None
* **[NodeEvolution_PANGEA](../blob/master/modules/NodeEvolution_PANGEA.py)**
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
* **[NodeEvolution_VirusTreeSimulator](../blob/master/modules/NodeEvolution_VirusTreeSimulator.py)**
    * Evolves viral phylogenetic trees under a coalescent model with various effective population growth models:
        * Constant effective population growth (i.e., viral populations remain constant over time)
        * Exponential effective population growth (i.e., viral populations experience exponential growth after infection)
        * Logistic effective population growth (i.e., viral populations experience logistic growth after infection)
    * Requirements:
        * [Java](https://www.java.com/en/)
        * [TreeSwift](https://github.com/niemasd/TreeSwift)
    * Config Parameters:
        * `java_path `: The path to your `java` executable (or simply `"java"` if it is in your `PATH` variable)
        * `vts_model`: The desired viral population growth model to use
            * Options are `constant`, `exponential`, and `logistic`
        * `vts_n0`: The desired effective population size at time zero (used in all models)
            * It makes sense to use a value of 1 for viruses if you assume a single viral family was transmitted
        * `vts_growthRate`: The desired effective population size growth rate (used in exponential and logistic models)
        * `vts_t50`: The time point, relative to the time of infection in backwards time, at which the population is equal to half its final asymptotic value, in the logistic model
        * `vts_max_attempts`: The maximum number of attempts to coalesce a single tree (e.g. 100) before FAVITES kills `VirusTreeSimulator` (otherwise it can run infinitely)
* **[NodeEvolution_Yule](../blob/master/modules/NodeEvolution_Yule.py)**
    * Evolves viral phylogenetic trees based on the [Yule](https://en.wikipedia.org/wiki/Yule%E2%80%93Simon_distribution) model
    * Requirements:
        * [Dual-Birth Simulator](https://github.com/niemasd/Dual-Birth-Simulator)
        * [TreeSwift](https://github.com/niemasd/TreeSwift)
    * Config Parameters:
        * `dualbirth_path`: The path to your `dualbirth` executable (or simply `"dualbirth"` if it is in your `PATH` variable)
        * `yule_rate`: The Yule rate, *λ*