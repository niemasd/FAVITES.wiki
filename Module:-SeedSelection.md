The **SeedSelection** module chooses which nodes in the [ContactNetwork](./Module:-ContactNetwork) object to be initially infected. See the [source code](../blob/master/modules/SeedSelection.py) to see what is defined by the abstract class.

## List of Implementations
* **[SeedSelection_Random](../blob/master/modules/SeedSelection_Random.py)**
    * Seed nodes are selected from the set of all nodes in the contact network with equal probability
    * Requirements:
        * None
    * Config Parameters:
        * `num_seeds`: The desired number of seed nodes