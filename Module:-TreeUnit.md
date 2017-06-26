The **TreeUnit** module converts a phylogenetic tree from units of time to units of mutation rate. See the [source code](../blob/master/modules/TreeUnit.py) to see what is defined by the abstract class.

## List of Implementations
* **[TreeUnit_ConstantRate](../blob/master/modules/TreeUnit_ConstantRate.py)**
    * The rate of mutations per time is constant across the entirety of all trees
        * Basically, multiply all branches by a single scaling factor
    * Requirements:
        * None
    * Config Parameters:
        * `tree_mutation_rate`: The desired scaling factor (mutation rate per time)
* **[TreeUnit_Same](../blob/master/modules/TreeUnit_Same.py)**
    * No changes are made to the input tree
    * Requirements:
        * None
    * Config Parameters:
        * None