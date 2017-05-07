The **TransmissionTimeSample** module chooses the time at which a given transmission event will occur. See the [source code](../blob/master/modules/TransmissionTimeSample.py) to see what is defined by the abstract class.

## List of Implementations
* **[TransmissionTimeSample_Exponential](../blob/master/modules/TransmissionTimeSample_Exponential.py)**
    * Each transmission event occurs after some time delta after the previous transmission event, where delta is sampled from an exponential distribution with a user-specified rate
    * Requirements:
        * [NumPy](http://www.numpy.org/)
    * Config Parameters:
        * `time_sample_rate`: Rate of the exponential distribution from which to sample time deltas
* **[TransmissionTimeSample_Fixed](../blob/master/modules/TransmissionTimeSample_Fixed.py)**
    * Each transmission event occurs a fixed time delta after the previous transmission event
    * Requirements:
        * None
    * Config Parameters:
        * `fixed_transmission_time_delta`: Fixed time delta between consecutive transmission events
* **[TransmissionTimeSample_GonorrheaHethcoteYorkeGEMF](../blob/master/modules/TransmissionTimeSample_GonorrheaHethcoteYorkeGEMF.py)**
    * Transmission network is simulated the transmission model developed by Hethcote and Yorke as it is described in [this paper](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1692556/) using [GEMF](http://www.ece.k-state.edu/netse/software/index.html)
        * The states are Male and Female Abstinent (MA and FA), Male and Female Susceptible (MS and FS), Male and Female Symptomatic Infected (MIS and FIS), and Male and Female Asymptomatic Infected (MIA and FIA)
        * Susceptible individuals can be infected symptomatically (MS→MIS and FS→FIS) or asymptomatically (MS→MIA and FS→FIA)
        * Infected individuals can be cured (MIA→MS, MIS→MS, FIA→FS, and FIS→FS)
        * Any non-abstinent individual can become abstinent (MS→MA, MIS→MA, MIA→MA, FS→FA, FIS→FA, and FIA→FA)
            * We assume the MA and FA states are uninfected (i.e., individuals who are infected and transition to abstinence are cured as well)
        * Abstinent individuals can become sexually active and thus susceptible (MA→MS and FA→FS)
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
        * Nodes in the contact network must have an attribute of either `MALE` or `FEMALE`
            * See the [Contact Network File Format](./File-Formats#contact-network-file-format) documentation
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `gon_ma_to_ms`: The desired rate at which abstinent males become sexually active (MA→MS)
        * `gon_fa_to_fs`: The desired rate at which abstinent females become sexually active (FA→FS)
        * `gon_ms_to_ma`: The desired rate at which susceptible males become abstinent (MS→MA)
        * `gon_fs_to_fa`: The desired rate at which susceptible females become abstinent (FS→FA)
        * `gon_ms_to_mis`: The desired rate at which susceptible males become symptomatically infected (MS→MIS)
        * `gon_fs_to_fis`: The desired rate at which susceptible females become symptomatically infected (FS→FIS)
        * `gon_ms_to_mia`: The desired rate at which susceptible males become asymptomatically infected (MS→MIA)
        * `gon_fs_to_fia`: The desired rate at which susceptible females become asymptomatically infected (FS→FIA)
        * `gon_mis_to_ma`: The desired rate at which symptomatically infected males become abstinent (MIS→MA)
        * `gon_fis_to_fa`: The desired rate at which symptomatically infected females become abstinent (FIS→FA)
        * `gon_mis_to_ms`: The desired rate at which symptomatically infected males become cured (MIS→MS)
        * `gon_fis_to_fs`: The desired rate at which symptomatically infected females become cured (FIS→FS)
        * `gon_mia_to_ma`: The desired rate at which asymptomatically infected males become abstinent (MIA→MA)
        * `gon_fia_to_fa`: The desired rate at which asymptomatically infected females become abstinent (FIA→FA)
        * `gon_mia_to_ms`: The desired rate at which asymptomatically infected males become cured (MIA→MS)
        * `gon_fia_to_fs`: The desired rate at which asymptomatically infected females become cured (FIA→FS)
        * `end_time`: The time at which to end the transmission simulation
        * `end_events`: The number of events (any state change) after which to end the transmission simulation
* **[TransmissionTimeSample_HIVARTGranichGEMF](../blob/master/modules/TransmissionTimeSample_HIVARTGranichGEMF.py)**
    * Transmission network is simulated the HIV-ART transmission model as it is described in [this paper](http://www.thelancet.com/journals/lancet/article/PIIS0140-6736(08)61697-9/fulltext) using [GEMF](http://www.ece.k-state.edu/netse/software/index.html)
        * The states are Non-Susceptible (NS), Susceptible (S), four stages of Infected (I1, I2, I3, and I4), four stages of ART Treated (A1, A2, A3, and A4), and Deceased (D)
        * Non-susceptible individuals can become susceptible (NS→S) or die (NS→D)
        * Susceptible individuals can become infected (S→I1) or die (S→D)
        * Individuals in stage 1 of infection can go to stage 2 (I1→I2), begin ART (I1→A1), or die (I1→D)
        * Individuals in stage 1 ART can go to stage 2 (A1→A2), end ART (A1→I1) or die (A1→D)
        * Individuals in stage 2 of infection can go to stage 3 (I2→I3), begin ART (I2→A2), or die (I2→D)
        * Individuals in stage 2 ART can go to stage 3 (A2→A3), end ART (A2→I2) or die (A2→D)
        * Individuals in stage 3 of infection can go to stage 4 (I3→I4), begin ART (I3→A3), or die (I3→D)
        * Individuals in stage 3 ART can go to stage 4 (A3→A4), end ART (A3→I3) or die (A3→D)
        * Individuals in stage 4 of infection can begin ART (I4→A4), or die (I4→D)
        * Individuals in stage 4 ART can end ART (A4→I4) or die (A4→D)
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `hiv_ns_to_s`: The desired rate at which non-susceptible individuals become susceptible (NS→S)
        * `hiv_ns_to_d`: The desired rate at which non-susceptible individuals die (NS→D)
        * `hiv_s_to_i1`: The desired rate at which susceptible individuals enter the first stage of infection (S→I1)
        * `hiv_s_to_d`: The desired rate at which susceptible individuals die (S→D)
        * `hiv_i1_to_i2`: The desired rate at which individuals in the first stage of infection enter the second stage (I1→I2)
        * `hiv_i1_to_a1`: The desired rate at which individuals in the first stage of infection begin ART (I1→A1)
        * `hiv_i1_to_d`: The desired rate at which individuals in the first stage of infection die (I1→D)
        * `hiv_i2_to_i3`: The desired rate at which individuals in the second stage of infection enter the third stage (I2→I3)
        * `hiv_i2_to_a2`: The desired rate at which individuals in the second stage of infection begin ART (I2→A2)
        * `hiv_i2_to_d`: The desired rate at which individuals in the second stage of infection die (I2→D)
        * `hiv_i3_to_i4`: The desired rate at which individuals in the third stage of infection enter the fourth stage (I3→I4)
        * `hiv_i3_to_a3`: The desired rate at which individuals in the third stage of infection begin ART (I3→A3)
        * `hiv_i3_to_d`: The desired rate at which individuals in the third stage of infection die (I3→D)
        * `hiv_i4_to_a4`: The desired rate at which individuals in the fourth stage of infection begin ART (I4→A4)
        * `hiv_i4_to_d`: The desired rate at which individuals in the fourth stage of infection die (I4→D)
        * `hiv_a1_to_i1`: The desired rate at which individuals in the first stage of ART stop ART (A1→I1)
        * `hiv_a1_to_a2`: The desired rate at which individuals in the first stage of ART enter the second stage (A1→A2)
        * `hiv_a1_to_d`: The desired rate at which individuals in the first stage of ART die (A1→D)
        * `hiv_a2_to_i2`: The desired rate at which individuals in the second stage of ART stop ART (A2→I2)
        * `hiv_a2_to_a3`: The desired rate at which individuals in the second stage of ART enter the third stage (A2→A3)
        * `hiv_a2_to_d`: The desired rate at which individuals in the second stage of ART die (A2→D)
        * `hiv_a3_to_i3`: The desired rate at which individuals in the third stage of ART stop ART (A3→I3)
        * `hiv_a3_to_a4`: The desired rate at which individuals in the third stage of ART enter the fourth stage (A3→A4)
        * `hiv_a3_to_d`: The desired rate at which individuals in the third stage of ART die (A3→D)
        * `hiv_a4_to_i4`: The desired rate at which individuals in the fourth stage of ART stop ART (A4→I4)
        * `hiv_a4_to_d`: The desired rate at which individuals in the fourth stage of ART die (A4→D)
        * `end_time`: The time at which to end the transmission simulation
        * `end_events`: The number of events (any state change) after which to end the transmission simulation
* **[TransmissionTimeSample_Instant](../blob/master/modules/TransmissionTimeSample_Instant.py)**
    * Each transmission occurs at the current global time
    * Requirements:
        * None
    * Config Parameters:
        * None
* **[TransmissionTimeSample_PANGEA](../blob/master/modules/TransmissionTimeSample_PANGEA.py)**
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
* **[TransmissionTimeSample_SAISGEMF](../blob/master/modules/TransmissionTimeSample_SAISGEMF.py)**
    * Transmission network is simulated via the [SAIS model](https://arxiv.org/pdf/1107.2464.pdf) using [GEMF](http://www.ece.k-state.edu/netse/software/index.html)
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `sais_beta`: The desired susceptible infection rate (S→I)
        * `sais_beta_a`: The desired aware infection rate (A→I)
        * `sais_kappa`: The desired alert rate (S→A)
        * `sir_delta`: The desired recovery rate (I→S)
        * `end_time`: The time at which to end the transmission simulation
        * `end_events`: The number of events (S→I, S→A, A→I, or I→S) after which to end the transmission simulation
* **[TransmissionTimeSample_SEIRGEMF](../blob/master/modules/TransmissionTimeSample_SEIRGEMF.py)**
    * Transmission network is simulated via the [SEIR model](http://www.public.asu.edu/~hnesse/classes/seir.html) using [GEMF](http://www.ece.k-state.edu/netse/software/index.html)
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `sir_beta`: The desired infection rate (S→E)
        * `sir_lambda`: The desired rate of becoming infectious (E→I)
        * `sir_delta`: The desired recovery rate (I→R)
        * `end_time`: The time at which to end the transmission simulation
        * `end_events`: The number of events (S→E, E→I, or I→R) after which to end the transmission simulation
* **[TransmissionTimeSample_SI](../blob/master/modules/TransmissionTimeSample_SI.py)**
    * Transmission network is simulated via the [SI model](http://math.jccc.edu:8180/webMathematica/JSP/mmartin/SImodel.jsp)
    * Requirements:
        * Must use `TransmissionNodeSample_SI` module
    * Config Parameters:
        * `infection_rate`: The rate at which susceptible individuals are infected (per infected and time)
* **[TransmissionTimeSample_SIGEMF](../blob/master/modules/TransmissionTimeSample_SIGEMF.py)**
    * Transmission network is simulated via the [SI model](http://math.jccc.edu:8180/webMathematica/JSP/mmartin/SImodel.jsp) using [GEMF](http://www.ece.k-state.edu/netse/software/index.html)
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `si_beta`: The desired infection rate (S→I)
        * `end_time`: The time at which to end the transmission simulation
        * `end_events`: The number of events (S→I) after which to end the transmission simulation
* **[TransmissionTimeSample_SIRGEMF](../blob/master/modules/TransmissionTimeSample_SIRGEMF.py)**
    * Transmission network is simulated via the [SIR model](http://mathworld.wolfram.com/SIRModel.html) using [GEMF](http://www.ece.k-state.edu/netse/software/index.html)
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `sir_beta`: The desired infection rate (S→I)
        * `sir_delta`: The desired recovery rate (I→R)
        * `end_time`: The time at which to end the transmission simulation
        * `end_events`: The number of events (S→I or I→R) after which to end the transmission simulation
* **[TransmissionTimeSample_SISGEMF](../blob/master/modules/TransmissionTimeSample_SISGEMF.py)**
    * Transmission network is simulated via the [SIS model](http://math.jccc.edu:8180/webMathematica/JSP/mmartin/SImodel.jsp) using [GEMF](http://www.ece.k-state.edu/netse/software/index.html)
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `sis_beta`: The desired infection rate (S→I)
        * `sis_delta`: The desired curing rate (I→S)
        * `end_time`: The time at which to end the transmission simulation
        * `end_events`: The number of events (S→I or I→S) after which to end the transmission simulation
* **[TransmissionTimeSample_SVITRGEMF](../blob/master/modules/TransmissionTimeSample_SVITRGEMF.py)**
    * Transmission network is simulated via an extension of the [SIR model](http://mathworld.wolfram.com/SIRModel.html) dubbed "SVITR" (Susceptible, Vaccinated, Infected, Treated, Recovered) using [GEMF](http://www.ece.k-state.edu/netse/software/index.html)
        * Susceptible individuals can be vaccinated (S→V) or infected (S→I)
        * Infected individuals can be treated (I→T) or can recover (I→R)
        * Treated individuals can recover (T→R)
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `svitr_s_to_v`: The desired vaccination rate (S→V)
        * `svitr_beta`: The desired infection rate (S→I)
        * `svitr_i_to_t`: The desired treatment rate (I→T)
        * `svitr_delta`: The desired untreated recovery rate (I→R)
        * `svitr_t_to_r`: The desired treated recovery rate (T→R)
        * `end_time`: The time at which to end the transmission simulation
        * `end_events`: The number of events (S→V, S→I, I→T, I→R, or T→R) after which to end the transmission simulation
* **[TransmissionTimeSample_TransmissionFile](../blob/master/modules/TransmissionTimeSample_TransmissionFile.py)**
    * Transmission network is read from file
    * Requirements:
        * Must use `EndCriteria_TransmissionFile` module
        * Must use `SeedSelection_TransmissionFile` module
        * Must use `TransmissionNodeSample_TransmissionFile` module
    * Config Parameters:
        * `transmission_network_file`: The desired transmission network, represented in the [FAVITES Transmission Network File Format](./File-Formats#transmission-network-file-format)