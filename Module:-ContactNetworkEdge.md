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
    * Config Parameters
        * `Rscript_path`: The path to your `Rscript` executable (or simply `Rscript` if it is in your `PATH` variable)
        * `pangea_yr.start`: See PANGEA documentation
        * `pangea_yr.end`: See PANGEA documentation
        * `pangea_seed`: See PANGEA documentation
        * `pangea_s.INC.recent`: See PANGEA documentation
        * `pangea_s.INC.recent.len`: See PANGEA documentation
        * `pangea_s.PREV.min`: See PANGEA documentation
        * `pangea_s.PREV.max`: See PANGEA documentation
        * `pangea_s.PREV.base`: See PANGEA documentation
        * `pangea_s.INTERVENTION.start`: See PANGEA documentation
        * `pangea_s.INTERVENTION.mul`: See PANGEA documentation
        * `pangea_s.ARCHIVAL.n`: See PANGEA documentation
        * `pangea_s.MODEL`: See PANGEA documentation
        * `pangea_s.PREV.max.n`: See PANGEA documentation
        * `pangea_s.INTERVENTION.prop`: See PANGEA documentation
        * `pangea_epi.model`: See PANGEA documentation
        * `pangea_epi.acute`: See PANGEA documentation
        * `pangea_epi.intervention`: See PANGEA documentation
        * `pangea_epi.dt`: See PANGEA documentation
        * `pangea_epi.import`: See PANGEA documentation
        * `pangea_root.edge.fixed`: See PANGEA documentation
        * `pangea_v.N0tau`: See PANGEA documentation
        * `pangea_v.r`: See PANGEA documentation
        * `pangea_v.T50`: See PANGEA documentation
        * `pangea_wher.mu`: See PANGEA documentation
        * `pangea_wher.sigma`: See PANGEA documentation
        * `pangea_bwerm.mu`: See PANGEA documentation
        * `pangea_bwerm.sigma`: See PANGEA documentation
        * `pangea_er.gamma`: See PANGEA documentation
        * `pangea_er.gtr`: See PANGEA documentation
        * `pangea_sp.prop.of.sexactive`: See PANGEA documentation
        * `pangea_report.prop.recent`: See PANGEA documentation
        * `pangea_dbg.GTRparam`: See PANGEA documentation
        * `pangea_dbg.rER`: See PANGEA documentation
        * `pangea_index.starttime.mode`: See PANGEA documentation
        * `pangea_startseq.mode`: See PANGEA documentation
        * `pangea_seqtime.mode`: See PANGEA documentation