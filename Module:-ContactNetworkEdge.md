The **ContactNetworkEdge** module represents an edge in the [ContactNetwork](./Module:-ContactNetwork) module. See the [source code](../blob/master/modules/ContactNetworkEdge.py) to see what is defined by the abstract class.

## List of Implementations
* **[ContactNetworkEdge_NetworkX](../blob/master/modules/ContactNetworkEdge_NetworkX.py)**
    * Implements the ContactNetworkEdge module using the [NetworkX](https://networkx.github.io/) Python package
    * Requirements:
        * [NetworkX](https://networkx.github.io/)
    * Config Parameters:
        * None
* **[ContactNetworkEdge_PANGEA](../blob/master/modules/ContactNetworkEdge_PANGEA.py)**
    * Wrapper for [PANGEA.HIV.sim](https://github.com/olli0601/PANGEA.HIV.sim)
    * Requirements:
        * [PANGEA.HIV.sim](https://github.com/olli0601/PANGEA.HIV.sim)
        * Must use [ContactNetworkEdge_PANGEA](../blob/master/modules/ContactNetworkEdge_PANGEA.py) module
        * Must use [ContactNetworkGenerator_PANGEA](../blob/master/modules/ContactNetworkGenerator_PANGEA.py) module
        * Must use [ContactNetworkNode_PANGEA](../blob/master/modules/ContactNetworkNode_PANGEA.py) module
        * Must use [ContactNetwork_PANGEA](../blob/master/modules/ContactNetwork_PANGEA.py) module
        * Must use [NodeEvolution_PANGEA](../blob/master/modules/NodeEvolution_PANGEA.py) module
        * Must use [NodeSample_PANGEA](../blob/master/modules/NodeSample_PANGEA.py) module
        * Must use [SeedSelection_PANGEA](../blob/master/modules/SeedSelection_PANGEA.py) module
        * Must use [SeedSequence_PANGEA](../blob/master/modules/SeedSequence_PANGEA.py) module
        * Must use [SequenceEvolution_PANGEA](../blob/master/modules/SequenceEvolution_PANGEA.py) module
        * Must use [SourceSample_PANGEA](../blob/master/modules/SourceSample_PANGEA.py) module
        * Must use [TransmissionNodeSample_PANGEA](../blob/master/modules/TransmissionNodeSample_PANGEA.py) module
        * Must use [TransmissionTimeSample_PANGEA](../blob/master/modules/TransmissionTimeSample_PANGEA.py) module