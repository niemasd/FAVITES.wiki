The **NodeEvolution** module evolves the phylogenetic trees of the viruses within a specified node until a specified time. See the [source code](../blob/master/modules/NodeEvolution.py) to see what is defined by the abstract class.

## List of Implementations
* **[NodeEvolution_DualBirth](../blob/master/modules/NodeEvolution_DualBirth.py)**
    * Evolves viral phylogenetic trees based on the [Dual-Birth](https://github.com/niemasd/Dual-Birth-Model) model
    * Requirements:
        * [NumPy](http://www.numpy.org/)
    * Config Parameters:
        * `rate_A`: The Dual-Birth activation rate, *λ<sub>a</sub>*
        * `rate_B`: The Dual-Birth birth rate, *λ<sub>b</sub>*
* **[NodeEvolution_Yule](../blob/master/modules/NodeEvolution_Yule.py)**
    * Evolves viral phylogenetic trees based on the [Yule](https://en.wikipedia.org/wiki/Yule%E2%80%93Simon_distribution) model
    * Requirements:
        * [NumPy](http://www.numpy.org/)
    * Config Parameters:
        * `yule_rate`: The Yule rate, *λ*