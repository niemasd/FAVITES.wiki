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
* **[SeedSequence_Random](../blob/master/modules/SeedSequence_Random.py)**
    * Seed sequences are randomly generated from the DNA alphabet with equal probability for each nucleotide
    * Requirements:
        * None
    * Config Parameters:
        * `seed_sequence_length`: The desired length of the seed sequences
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