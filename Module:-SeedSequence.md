The **SeedSequence** module generates initial infection sequence(s) and infection time(s) for a given seed node. See the [source code](../blob/master/modules/SeedSequence.py) to see what is defined by the abstract class.

## List of Implementations
* **[SeedSequence_Random](../blob/master/modules/SeedSequence_Random.py)**
    * Seed sequences are randomly generated from the DNA alphabet with equal probability for each nucleotide
    * Requirements:
        * None
    * Config Parameters:
        * `seed_sequence_length`: The desired length of the seed sequences
* **[SeedSequence_User](../blob/master/modules/SeedSequence_User.py)**
    * Seed sequences specified by the user
    * Requirements:
        * None
    * Config Parameters:
        * `num_seeds`: The desired number of seed nodes
        * `seed_seqs`: A list containing the seed sequences (`seed_seqs` must contain exactly `num_seeds` sequences)