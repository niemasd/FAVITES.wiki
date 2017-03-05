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
* **[NodeEvolution_Yule](../blob/master/modules/NodeEvolution_Yule.py)**
    * Evolves viral phylogenetic trees based on the [Yule](https://en.wikipedia.org/wiki/Yule%E2%80%93Simon_distribution) model
    * Requirements:
        * [NumPy](http://www.numpy.org/)
    * Config Parameters:
        * `yule_rate`: The Yule rate, *λ*