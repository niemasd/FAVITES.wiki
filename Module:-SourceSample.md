The **SourceSample** module chooses which edge(s) of the source node's viral phylogenetic tree(s) to transmit in a given transmission event. See the [source code](../blob/master/modules/SourceSample.py) to see what is defined by the abstract class.

## List of Implementations
* **[SourceSample_Random](../blob/master/modules/SourceSample_Random.py)**
    * For each transmission, a virus is chosen at random from the present-day viruses in the source node's viral phylogenetic tree
    * Requirements:
        * None
    * Config Parameters:
        * None