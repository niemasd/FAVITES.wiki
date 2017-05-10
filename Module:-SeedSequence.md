The **SeedSequence** module generates initial infection sequence(s) and infection time(s) for a given seed node. See the [source code](../blob/master/modules/SeedSequence.py) to see what is defined by the abstract class.

## List of Implementations
* **[SeedSequence_HMMBuildEmit](../blob/master/modules/SeedSequence_HMMBuildEmit.py)**
    * A profile HMM is created from a user-specified multiple sequence alignment using `hmmbuild`, and seed sequences are randomly generated from this profile HMM using the `hmmemit` tool in the [HMMER](http://hmmer.org/) toolkit
    * Requirements:
        * [HMMER](http://hmmer.org/)
    * Config Parameters:
        * `hmmbuild_path`: The path to your `hmmbuild` executable (or simply `hmmbuild` if it is in your `PATH` variable)
        * `hmmemit_path`: The path to your `hmmemit` executable (or simply `hmmemit` if it is in your `PATH` variable)
        * `hmmbuild_msafile`: File containing multiple sequence alignment from which to create a profile HMM
        * `hmmbuild_options`: The command-line options with which to run `hmmbuild_options` (just the options, not `hmmfile_out` nor `msafile`)
        * `hmmemit_options`: The command-line options with which to run `hmmemit` (just the options, not `hmmfile`: you will specify `hmmfile` in the `hmmemit_hmmfile` config parameter)
            * Do not use the `-o` argument, as we use standard output to parse the `hmmemit` output
* **[SeedSequence_HMMEmit](../blob/master/modules/SeedSequence_HMMEmit.py)**
    * Seed sequences are randomly generated from a profile HMM using the `hmmemit` tool in the [HMMER](http://hmmer.org/) toolkit
    * Requirements:
        * [HMMER](http://hmmer.org/)
    * Config Parameters:
        * `hmmemit_path`: The path to your `hmmemit` executable (or simply `hmmemit` if it is in your `PATH` variable)
        * `hmmemit_hmmfile`: File containing profile HMM(s) from which to generate seed sequences
            * If a file is specified containing multiple profile HMMs, a sequence will be generated from each and randomly selected with a uniform distribution
        * `hmmemit_options`: The command-line options with which to run `hmmemit` (just the options, not `hmmfile`: you will specify `hmmfile` in the `hmmemit_hmmfile` config parameter)
            * Do not use the `-o` argument, as we use standard output to parse the `hmmemit` output
* **[SeedSequence_PANGEA](../blob/master/modules/SeedSequence_PANGEA.py)**
    * Wrapper for [PANGEA.HIV.sim](https://github.com/olli0601/PANGEA.HIV.sim)
    * Requirements:
        * [R](https://www.r-project.org/)
        * [PANGEA.HIV.sim](https://github.com/olli0601/PANGEA.HIV.sim)
        * Must use [ContactNetwork_PANGEA](../blob/master/modules/ContactNetwork_PANGEA.py) module
        * Must use [ContactNetworkEdge_PANGEA](../blob/master/modules/ContactNetworkEdge_PANGEA.py) module
        * Must use [ContactNetworkGenerator_PANGEA](../blob/master/modules/ContactNetworkGenerator_PANGEA.py) module
        * Must use [ContactNetworkNode_PANGEA](../blob/master/modules/ContactNetworkNode_PANGEA.py) module
        * Must use [EndCriteria_Instant](../blob/master/modules/EndCriteria_Instant.py) module
        * Must use [NodeEvolution_PANGEA](../blob/master/modules/NodeEvolution_PANGEA.py) module
        * Must use [NodeSample_PANGEA](../blob/master/modules/NodeSample_PANGEA.py) module
        * Must use [PostValidation_Dummy](../blob/master/modules/PostValidation_Dummy.py) module
        * Must use [SeedSelection_PANGEA](../blob/master/modules/SeedSelection_PANGEA.py) module
        * Must use [SeedSequence_PANGEA](../blob/master/modules/SeedSequence_PANGEA.py) module
        * Must use [SequenceEvolution_PANGEA](../blob/master/modules/SequenceEvolution_PANGEA.py) module
        * Must use [SourceSample_PANGEA](../blob/master/modules/SourceSample_PANGEA.py) module
        * Must use [TransmissionNodeSample_PANGEA](../blob/master/modules/TransmissionNodeSample_PANGEA.py) module
        * Must use [TransmissionTimeSample_PANGEA](../blob/master/modules/TransmissionTimeSample_PANGEA.py) module
    * Config Parameters
        * `Rscript_path`: The path to your `Rscript` executable (or simply `Rscript` if it is in your `PATH` variable)
        * `pangea_yr.start`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_yr.end`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_seed`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.INC.recent`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.INC.recent.len`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.PREV.min`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.PREV.max`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.PREV.base`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.INTERVENTION.start`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.INTERVENTION.mul`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.ARCHIVAL.n`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.MODEL`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.PREV.max.n`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.INTERVENTION.prop`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_epi.model`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_epi.acute`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_epi.intervention`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_epi.dt`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_epi.import`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_root.edge.fixed`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_v.N0tau`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_v.r`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_v.T50`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_wher.mu`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_wher.sigma`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_bwerm.mu`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_bwerm.sigma`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_er.gamma`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_er.gtr`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_sp.prop.of.sexactive`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_report.prop.recent`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_dbg.GTRparam`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_dbg.rER`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_index.starttime.mode`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_startseq.mode`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_seqtime.mode`: See PANGEA.HIV.sim help (`""` for default)
* **[SeedSequence_Random](../blob/master/modules/SeedSequence_Random.py)**
    * Seed sequences are randomly generated from the DNA alphabet with equal probability for each nucleotide
    * Requirements:
        * None
    * Config Parameters:
        * `seed_sequence_length`: The desired length of the seed sequences
* **[SeedSequence_RandomCodon](../blob/master/modules/SeedSequence_RandomCodon.py)**
    * Seed sequences are randomly generated from the 61 non-STOP codons with equal probability for each codon
    * Requirements:
        * None
    * Config Parameters:
        * `seed_sequence_codon_length `: The desired number of codons in the seed sequences (i.e., seeds will have 3 times this length)
* **[SeedSequence_RandomWeighted](../blob/master/modules/SeedSequence_RandomWeighted.py)**
    * Seed sequences are randomly generated from the DNA alphabet with user-specified nucleotide frequencies
    * Users specify Pr(A), Pr(C), and Pr(G), and Pr(T) = 1 - Pr(A) - Pr(C) - Pr(G)
    * Requirements:
        * None
    * Config Parameters:
        * `seed_sequence_length`: The desired length of the seed sequences
        * `seed_prob_A`: Probability of A
        * `seed_prob_C`: Probability of C
        * `seed_prob_G`: Probability of G
* **[SeedSequence_User](../blob/master/modules/SeedSequence_User.py)**
    * Seed sequences specified by the user
    * Requirements:
        * None
    * Config Parameters:
        * `num_seeds`: The desired number of seed nodes
        * `seed_seqs`: A list containing the seed sequences (`seed_seqs` must contain exactly `num_seeds` sequences)