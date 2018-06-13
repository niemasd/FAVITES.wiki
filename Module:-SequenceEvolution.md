The **SequenceEvolution** module evolves the sequences of the viruses within a specified node until a specified time. See the [source code](../blob/master/modules/SequenceEvolution.py) to see what is defined by the abstract class.

## List of Implementations
* **[SequenceEvolution_EmpiricalCodonModelPyvolve](../blob/master/modules/SequenceEvolution_EmpiricalCodonModelPyvolve.py)**
    * Uses [Pyvolve](http://sjspielman.org/pyvolve/) to simulate sequence evolution on the generated phylogenetic trees under an Empirical Codon Model (ECM)
    * See Section 6.5 of the [Pyvolve user manual](https://github.com/sjspielman/pyvolve/raw/master/user_manual/pyvolve_manual.pdf) for more information
    * Requirements:
        * [Pyvolve](http://sjspielman.org/pyvolve/)
    * Config Parameters:
        * `ecm_type`: Desired ECM type to use (`"restricted"` or `"unrestricted"`)
        * `ecm_alpha`: Desired ECM alpha parameter (or `""` for default)
        * `ecm_beta`: Desired ECM beta parameter (or `""` for default)
        * `ecm_omega`: Desired ECM omega parameter (or `""` for default)
        * `ecm_codon_frequencies_dictionary`: Desired codon frequencies (excluding STOP codons), or an empty dictionary (i.e., `{}`) to use default model parameters
* **[SequenceEvolution_GTRCodonSeqGen](../blob/master/modules/SequenceEvolution_GTRCodonSeqGen.py)**
    * Uses [Seq-Gen](https://github.com/rambaut/Seq-Gen) to simulate sequence evolution on the generated phylogenetic trees using a GTR Codon model
    * Requirements:
        * [Seq-Gen](https://github.com/rambaut/Seq-Gen)
        * [TreeSwift](https://github.com/niemasd/TreeSwift)
    * Config Parameters:
        * `seqgen_path`: The path to your `seq-gen` executable (or simply `"seq-gen"` if it is in your `PATH` variable)
        * `seqgen_a_to_c`: The desired transition rate from A to C (and C to A)
        * `seqgen_a_to_g`: The desired transition rate from A to G (and G to A)
        * `seqgen_a_to_t`: The desired transition rate from A to T (and T to A)
        * `seqgen_c_to_g`: The desired transition rate from C to G (and G to C)
        * `seqgen_c_to_t`: The desired transition rate from C to T (and T to C)
        * `seqgen_g_to_t`: The desired transition rate from G to T (and T to G)
        * `seqgen_freq_a`: The desired frequency of A
        * `seqgen_freq_c`: The desired frequency of C
        * `seqgen_freq_g`: The desired frequency of G
        * `seqgen_freq_t`: The desired frequency of T
        * `seqgen_codon_site1_rate`: The desired rate of heterogeneity for site 1 of a codon
        * `seqgen_codon_site2_rate`: The desired rate of heterogeneity for site 2 of a codon
        * `seqgen_codon_site3_rate`: The desired rate of heterogeneity for site 3 of a codon
* **[SequenceEvolution_GTRGammaSeqGen](../blob/master/modules/SequenceEvolution_GTRGammaSeqGen.py)**
    * Uses [Seq-Gen](https://github.com/rambaut/Seq-Gen) to simulate sequence evolution on the generated phylogenetic trees using the [GTR+Γ model](http://www.phylo.org/sub_sections/raxcomm_guigen.php)
    * Requirements:
        * [Seq-Gen](https://github.com/rambaut/Seq-Gen)
        * [TreeSwift](https://github.com/niemasd/TreeSwift)
    * Config Parameters:
        * `seqgen_path`: The path to your `seq-gen` executable (or simply `"seq-gen"` if it is in your `PATH` variable)
        * `seqgen_a_to_c`: The desired transition rate from A to C (and C to A)
        * `seqgen_a_to_g`: The desired transition rate from A to G (and G to A)
        * `seqgen_a_to_t`: The desired transition rate from A to T (and T to A)
        * `seqgen_c_to_g`: The desired transition rate from C to G (and G to C)
        * `seqgen_c_to_t`: The desired transition rate from C to T (and T to C)
        * `seqgen_g_to_t`: The desired transition rate from G to T (and T to G)
        * `seqgen_freq_a`: The desired frequency of A
        * `seqgen_freq_c`: The desired frequency of C
        * `seqgen_freq_g`: The desired frequency of G
        * `seqgen_freq_t`: The desired frequency of T
        * `seqgen_gamma_shape`: The desired shape parameter of the gamma model of rate heterogeneity
        * `seqgen_num_gamma_rate_categories`: The desired number of rate categories approximating the gamma model of rate heterogeneity (or simply `""` to use the default of continuous)
* **[SequenceEvolution_MechanisticCodonModelPyvolve](../blob/master/modules/SequenceEvolution_MechanisticCodonModelPyvolve.py)**
    * Uses [Pyvolve](http://sjspielman.org/pyvolve/) to simulate sequence evolution on the generated phylogenetic trees under an Mechanistic Codon Model (MCM)
    * See Section 6.3 of the [Pyvolve user manual](https://github.com/sjspielman/pyvolve/raw/master/user_manual/pyvolve_manual.pdf) for more information
    * Requirements:
        * [Pyvolve](http://sjspielman.org/pyvolve/)
    * Config Parameters:
        * `mcm_type`: Desired MCM type to use (`"GY"` or `"MG"`)
        * `mcm_alpha`: Desired MCM alpha parameter (or `""` for default)
        * `mcm_beta`: Desired MCM beta parameter (or `""` for default)
        * `mcm_omega`: Desired MCM omega parameter (or `""` for default)
            * Must specify a non-default value for either `mcm_beta` or `mcm_omega` (or both)
        * `mcm_kappa`: Desired transition-to-transversion ratio (or `""` for default)
        * `mcm_codon_frequencies_dictionary`: Desired codon frequencies (excluding STOP codons), or an empty dictionary (i.e., `{}`) to use default model parameters
        * `mcm_mutation_rates_dictionary`: Desired mutation rates, or an empty dictionary (i.e., `{}`) to use default model 
            * Cannot specify non-default for both `mcm_kappa` and `mcm_mutation_rates_dictionary`parameters
* **[SequenceEvolution_NoMutation](../blob/master/modules/SequenceEvolution_NoMutation.py)**
    * No mutations occur (i.e., each child perfectly inherits its parent's sequence)
    * Requirements:
        * None
    * Config Parameters:
        * None
* **[SequenceEvolution_NoSeqs](../blob/master/modules/SequenceEvolution_NoSeqs.py)**
    * No sequences are generated
    * Requirements:
        * Must use [SeedSequence_NoSeqs](../blob/master/modules/SeedSequence_NoSeqs.py) module
        * Must use [Sequencing_NoSeqs](../blob/master/modules/Sequencing_NoSeqs.py) module
    * Config Parameters:
        * None
* **[SequenceEvolution_NucleotideModelPyvolve](../blob/master/modules/SequenceEvolution_NucleotideModelPyvolve.py)**
    * Uses [Pyvolve](http://sjspielman.org/pyvolve/) to simulate sequence evolution on the generated phylogenetic trees under a Nucleotide Model
    * See Section 6.1 of the [Pyvolve user manual](https://github.com/sjspielman/pyvolve/raw/master/user_manual/pyvolve_manual.pdf) for more information
    * Requirements:
        * [Pyvolve](http://sjspielman.org/pyvolve/)
    * Config Parameters:
        * `nuc_kappa`: Desired transition-to-transversion ratio (or `""` for default)
        * `nuc_frequencies_dictionary`: Desired nucleotide frequencies, or an empty dictionary (i.e., `{}`) to use default model parameters
        * `nuc_mutation_rates_dictionary`: Desired mutation rates, or an empty dictionary (i.e., `{}`) to use default model 
            * Cannot specify non-default for both `nuc_kappa` and `nuc_mutation_rates_dictionary`parameters
* **[SequenceEvolution_PANGEA](../blob/master/modules/SequenceEvolution_PANGEA.py)**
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
* **[SequenceEvolution_Pyvolve](../blob/master/modules/SequenceEvolution_Pyvolve.py)**
    * Uses [Pyvolve](http://sjspielman.org/pyvolve/) to simulate sequence evolution on the generated phylogenetic trees
        * We recommend using one of the other Pyvolve SequenceEvolution module implementations instead of this one. This one exists for advanced users to have full reign over Pyvolve model parameters
    * See the header comment in the [source code](../blob/master/modules/SequenceEvolution_Pyvolve.py) as well as the [Pyvolve user manual](https://github.com/sjspielman/pyvolve/raw/master/user_manual/pyvolve_manual.pdf) for usage information
    * Requirements:
        * [Pyvolve](http://sjspielman.org/pyvolve/)
    * Config Parameters:
        * `pyvolve_model_type`: Desired Pyvolve model type to use (see [Pyvolve manual](https://github.com/sjspielman/pyvolve/raw/master/user_manual/pyvolve_manual.pdf) for valid options)
        * `pyvolve_custom_model_parameters_dictionary`: Custom-parameters dictionary for the selected model, as described in the [Pyvolve manual](https://github.com/sjspielman/pyvolve/raw/master/user_manual/pyvolve_manual.pdf), or an empty dictionary (i.e., `{}`) to use default model parameters
        * `pyvolve_state_frequencies_class`: Desired Pyvolve `StateFrequencies` class to use (see [Pyvolve manual](https://github.com/sjspielman/pyvolve/raw/master/user_manual/pyvolve_manual.pdf) for valid options)
        * `pyvolve_state_frequencies_parameters_dictionary`: Dictionary storing selected `StateFrequency` class's desired parameters, in which the key of a key-value pair is a string representing the parameter's name, and the value is the parameter value (see [Pyvolve manual](https://github.com/sjspielman/pyvolve/raw/master/user_manual/pyvolve_manual.pdf) for information)
* **[SequenceEvolution_SeqGen](../blob/master/modules/SequenceEvolution_SeqGen.py)**
    * Uses [Seq-Gen](https://github.com/rambaut/Seq-Gen) to simulate sequence evolution on the generated phylogenetic trees
    * Requirements:
        * [Seq-Gen](https://github.com/rambaut/Seq-Gen)
        * [TreeSwift](https://github.com/niemasd/TreeSwift)
    * Config Parameters:
        * `seqgen_path`: The path to your `seq-gen` executable (or simply `"seq-gen"` if it is in your `PATH` variable)
        * `seqgen_args`: The command line arguments to `seq-gen`
            * Do not specify `-d`, `-k`, `-l`, `-m`, `-n`, `-o`, `-p`, or `-s`