The **TransmissionNodeSample** module chooses two nodes to be involved in a given transmission event. See the [source code](../blob/master/modules/TransmissionNodeSample.py) to see what is defined by the abstract class.

## List of Implementations
* **[TransmissionNodeSample_Random](../blob/master/modules/TransmissionNodeSample_Random.py)**
    * For each transmission, the source node is selected from the set of all infected nodes in the Contact Network with equal probability, and the destination node is selected from the set of all nodes in the Contact Network (excluding the source node) with equal probability
    * Requirements:
        * None
    * Config Parameters:
        * None