The **NodeSample** module subsamples the nodes in the Contact Network (to simulate imperfect epidemiological efforts). See the [source code](../blob/master/modules/NodeSample.py) to see what is defined by the abstract class.

## List of Implementations
* **[NodeSample_Bernoulli](../blob/master/modules/NodeSample_Bernoulli.py)**
    * For each infected Contact Network node, sample from a Bernoulli trial with a user-specified probability of success, and only sample this individual upon success
    * Requirements:
        * None
    * Config Parameters:
        * `node_sample_prob`: The probability of success, *p*, for the Bernoulli trials
* **[NodeSample_PANGEA](../blob/master/modules/NodeSample_PANGEA.py)**
    * Wrapper for [PANGEA.HIV.sim](https://github.com/olli0601/PANGEA.HIV.sim)
    * Requirements:
        * [R](https://www.r-project.org/)
        * [PANGEA.HIV.sim](https://github.com/olli0601/PANGEA.HIV.sim)
        * Must use [ContactNetwork_PANGEA](../blob/master/modules/ContactNetwork_PANGEA.py) module
        * Must use [ContactNetworkEdge_PANGEA](../blob/master/modules/ContactNetworkEdge_PANGEA.py) module
        * Must use [ContactNetworkGenerator_PANGEA](../blob/master/modules/ContactNetworkGenerator_PANGEA.py) module
        * Must use [ContactNetworkNode_PANGEA](../blob/master/modules/ContactNetworkNode_PANGEA.py) module
        * Must use [EndCriteria_Instant](../blob/master/modules/EndCriteria_Instant.py) module
        * Must use [NodeEvolution_PANGEA](../blob/master/modules/NodeEvolution_PANGEA.py) module
        * Must use [NodeSample_PANGEA](../blob/master/modules/NodeSample_PANGEA.py) module
        * Must use [PostValidation_Dummy](../blob/master/modules/PostValidation_Dummy.py) module
        * Must use [SeedSelection_PANGEA](../blob/master/modules/SeedSelection_PANGEA.py) module
        * Must use [SeedSequence_PANGEA](../blob/master/modules/SeedSequence_PANGEA.py) module
        * Must use [SequenceEvolution_PANGEA](../blob/master/modules/SequenceEvolution_PANGEA.py) module
        * Must use [SourceSample_PANGEA](../blob/master/modules/SourceSample_PANGEA.py) module
        * Must use [TransmissionNodeSample_PANGEA](../blob/master/modules/TransmissionNodeSample_PANGEA.py) module
        * Must use [TransmissionTimeSample_PANGEA](../blob/master/modules/TransmissionTimeSample_PANGEA.py) module
    * Config Parameters
        * `Rscript_path`: The path to your `Rscript` executable (or simply `Rscript` if it is in your `PATH` variable)
        * `pangea_yr.start`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_yr.end`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_seed`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.INC.recent`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.INC.recent.len`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.PREV.min`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.PREV.max`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.PREV.base`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.INTERVENTION.start`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.INTERVENTION.mul`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.ARCHIVAL.n`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.MODEL`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.PREV.max.n`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_s.INTERVENTION.prop`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_epi.model`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_epi.acute`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_epi.intervention`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_epi.dt`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_epi.import`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_root.edge.fixed`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_v.N0tau`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_v.r`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_v.T50`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_wher.mu`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_wher.sigma`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_bwerm.mu`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_bwerm.sigma`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_er.gamma`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_er.gtr`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_sp.prop.of.sexactive`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_report.prop.recent`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_dbg.GTRparam`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_dbg.rER`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_index.starttime.mode`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_startseq.mode`: See PANGEA.HIV.sim help (`""` for default)
        * `pangea_seqtime.mode`: See PANGEA.HIV.sim help (`""` for default)
* **[NodeSample_Perfect](../blob/master/modules/NodeSample_Perfect.py)**
    * Perfect sampling of all infected Contact Network nodes
    * Requirements:
        * None
    * Config Parameters:
        * None
* **[NodeSample_TransmissionWeighted](../blob/master/modules/NodeSample_TransmissionWeighted.py)**
    * The probability that a given ContactNetwork node is sampled is weighted by the number of transmission events in which the node was involved (either as the infector or the infectee)
    * Requirements:
        * None
    * Config Parameters:
        * `node_sample_fraction`: The fraction of total infected nodes you wish to sample