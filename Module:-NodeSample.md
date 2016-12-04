The **NodeSample** module subsamples the nodes in the Transmission Network (to simulate imperfect epidemiological efforts). See the [source code](../blob/master/modules/NodeSample.py) to see what is defined by the abstract class.

## List of Implementations
* **[NodeSample_Perfect](../blob/master/modules/NodeSample_Perfect.py)**
    * Returns the complete transmission network (i.e., assumes perfect epidemiological efforts in sampling the transmission network)
    * Requirements:
        * None