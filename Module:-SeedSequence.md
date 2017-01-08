The **SeedSequence** module generates initial infection sequence(s) and infection time(s) for a given seed node. See the [source code](../blob/master/modules/SeedSequence.py) to see what is defined by the abstract class.

## List of Implementations
* **[SeedSequence_Random](../blob/master/modules/SeedSequence_Random.py)**
    * Seed sequences are randomly generated from the DNA alphabet with equal probability for each nucleotide
    * Requirements:
        * None
* **[SeedSequence_User](../blob/master/modules/SeedSequence_User.py)**
    * Seed sequences specified by the user
    * Requirements:
        * None