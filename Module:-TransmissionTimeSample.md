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
        * <img src="./images/gonorrhea_hethcote.png">

            * We assume the MA and FA states are uninfected (i.e., individuals who are infected and transition to abstinence are cured as well)
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
        * Nodes in the contact network must have an attribute of either `MALE` or `FEMALE`
            * See the [Contact Network File Format](./File-Formats#contact-network-file-format) documentation
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `end_time`: The time at which to end the transmission simulation
        * All transition rates (see entry in [FAVITES_ModuleList.json](../blob/master/modules/FAVITES_ModuleList.json) for complete list)
* **[TransmissionTimeSample_HIVARTGranichGEMF](../blob/master/modules/TransmissionTimeSample_HIVARTGranichGEMF.py)**
    * Transmission network is simulated the HIV-ART transmission model as it is described in [this paper](http://www.thelancet.com/journals/lancet/article/PIIS0140-6736(08)61697-9/fulltext) using [GEMF](http://www.ece.k-state.edu/netse/software/index.html)
        * The states are Non-Susceptible (NS), Susceptible (S), four stages of Infected (I1, I2, I3, and I4), four stages of ART (A1, A2, A3, and A4), and Deceased (D)
        * <img src="./images/hiv_art.png">
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `end_time`: The time at which to end the transmission simulation
        * All transition rates (see entry in [FAVITES_ModuleList.json](../blob/master/modules/FAVITES_ModuleList.json) for complete list)
* **[TransmissionTimeSample_HIVPopARTGEMF](../blob/master/modules/TransmissionTimeSample_HIVPopARTGEMF.py)**
    * Transmission network is simulated the HIV HPTN 071 (PopART) transmission model as it is described in [this paper](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0084511) using [GEMF](http://www.ece.k-state.edu/netse/software/index.html)
        * The following states exist in the model:
            * Male Susceptible Uncircumcised (MSU), Pending Circumcision (MSPC), Circumcised and Healing (MSCH), Circumcised (MSC), and Female Susceptible (FS)
            * Male and Female Acute Infection (MIA and FIA), Infected with CD4≥500 (MI1 and FI1), 350≤CD4<500 (MI2 and FI2), 200≤CD4<350 (MI3 and FI3), and CD4<200 (MI4 and FI4)
            * Male and Female Infected with Treatment Pending with CD4≥500 (MJ1 and FJ1), 350≤CD4<500 (MJ2 and FJ2), 200≤CD4<350 (MJ3 and FJ3), and CD4<200 (MJ4 and FJ4)
            * Male and Female Infected with Treatment but Not Virally Suppressed with CD4≥500 (MT1 and FT1), 350≤CD4<500 (MT2 and FT2), 200≤CD4<350 (MT3 and FT3), and CD4<200 (MT4 and FT4)
            * Male and Female Infected with Treatment and Virally Suppressed with CD4≥500 (MA1 and FA1), 350≤CD4<500 (MA2 and FA2), 200≤CD4<350 (MA3 and FA3), and CD4<200 (MA4 and FA4)
            * Deceased (D), to which all other states have an edge
        * <img src="./images/hiv_popart.png">
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `end_time`: The time at which to end the transmission simulation
        * All transition rates (see entry in [FAVITES_ModuleList.json](../blob/master/modules/FAVITES_ModuleList.json) for complete list)
* **[TransmissionTimeSample_Instant](../blob/master/modules/TransmissionTimeSample_Instant.py)**
    * Each transmission occurs at the current global time
    * Requirements:
        * None
    * Config Parameters:
        * None
* **[TransmissionTimeSample_PANGEA](../blob/master/modules/TransmissionTimeSample_PANGEA.py)**
    * Wrapper for [PANGEA.HIV.sim](https://github.com/olli0601/PANGEA.HIV.sim)
    * This is not supported in the Docker/Singularity images from FAVITES 1.1.11 onward
    * Requirements:
        * [R](https://www.r-project.org/)
        * [PANGEA.HIV.sim](https://github.com/olli0601/PANGEA.HIV.sim)
        * Must use [ContactNetwork_PANGEA](../blob/master/modules/ContactNetwork_PANGEA.py) module
        * Must use [ContactNetworkGenerator_PANGEA](../blob/master/modules/ContactNetworkGenerator_PANGEA.py) module
        * Must use [EndCriteria_Instant](../blob/master/modules/EndCriteria_Instant.py) module
        * Must use [NodeEvolution_PANGEA](../blob/master/modules/NodeEvolution_PANGEA.py) module
        * Must use [NodeSample_PANGEA](../blob/master/modules/NodeSample_PANGEA.py) module
        * Must use [NumBranchSample_All](../blob/master/modules/NumBranchSample_All.py) module
        * Must use [NumTimeSample_PANGEA](../blob/master/modules/NumTimeSample_PANGEA.py) module
        * Must use [PostValidation_Dummy](../blob/master/modules/PostValidation_Dummy.py) module
        * Must use [SeedSelection_PANGEA](../blob/master/modules/SeedSelection_PANGEA.py) module
        * Must use [SeedSequence_PANGEA](../blob/master/modules/SeedSequence_PANGEA.py) module
        * Must use [SequenceEvolution_PANGEA](../blob/master/modules/SequenceEvolution_PANGEA.py) module
        * Must use [SourceSample_PANGEA](../blob/master/modules/SourceSample_PANGEA.py) module
        * Must use [TimeSample_PANGEA](../blob/master/modules/TimeSample_PANGEA.py) module
        * Must use [TransmissionNodeSample_PANGEA](../blob/master/modules/TransmissionNodeSample_PANGEA.py) module
        * Must use [TransmissionTimeSample_PANGEA](../blob/master/modules/TransmissionTimeSample_PANGEA.py) module
        * Must use [TreeUnit_Same](../blob/master/modules/TreeUnit_Same.py) module
    * Config Parameters
        * `Rscript_path`: The path to your `Rscript` executable (or simply `"Rscript"` if it is in your `PATH` variable)
        * All `pangea_` parameters, which correspond to PANGEA.HIV.sim parameters (see entry in [FAVITES_ModuleList.json](../blob/master/modules/FAVITES_ModuleList.json) for complete list, and see PANGEA.HIV.sim help for details)
            * Use `""` for default
* **[TransmissionTimeSample_SAISGEMF](../blob/master/modules/TransmissionTimeSample_SAISGEMF.py)**
    * Transmission network is simulated via the [SAIS model](https://arxiv.org/pdf/1107.2464.pdf) using [GEMF](http://www.ece.k-state.edu/netse/software/index.html)
        * <img src="./images/sais.png" height="100">
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `end_time`: The time at which to end the transmission simulation
        * `sais_beta_seed`: The desired susceptible infection rate (S→I) from outside the contact network (i.e., seed infection)
        * `sais_beta_by_i`: The desired susceptible infection rate (S→I) from within the contact network
        * `sais_beta_a_seed`: The desired aware infection rate (A→I) from outside the contact network (i.e., seed infection)
        * `sais_beta_a_by_i`: The desired aware infection rate (A→I) from within the contact network
        * `sais_kappa`: The desired alert rate (S→A)
        * `sais_delta`: The desired recovery rate (I→S)
* **[TransmissionTimeSample_SEIRGEMF](../blob/master/modules/TransmissionTimeSample_SEIRGEMF.py)**
    * Transmission network is simulated via the [SEIR model](http://www.public.asu.edu/~hnesse/classes/seir.html) using [GEMF](http://www.ece.k-state.edu/netse/software/index.html)
        * <img src="./images/seir.png" height="100">
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `end_time`: The time at which to end the transmission simulation
        * `seir_beta_seed`: The desired infection rate (S→E) from outside the contact network (i.e., seed infection)
        * `seir_beta_by_i`: The desired infection rate (S→E) from within the contact network
        * `seir_lambda`: The desired rate of becoming infectious (E→I)
        * `seir_delta`: The desired recovery rate (I→R)
* **[TransmissionTimeSample_SI](../blob/master/modules/TransmissionTimeSample_SI.py)**
    * Transmission network is simulated via the [SI model](http://math.jccc.edu:8180/webMathematica/JSP/mmartin/SImodel.jsp)
        * <img src="./images/si.png" height="100">
    * Requirements:
        * Must use `TransmissionNodeSample_SI` module
    * Config Parameters:
        * `infection_rate`: The rate at which susceptible individuals are infected (per infected and time)
* **[TransmissionTimeSample_SIGEMF](../blob/master/modules/TransmissionTimeSample_SIGEMF.py)**
    * Transmission network is simulated via the [SI model](http://math.jccc.edu:8180/webMathematica/JSP/mmartin/SImodel.jsp) using [GEMF](http://www.ece.k-state.edu/netse/software/index.html)
        * <img src="./images/si.png" height="100">
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `si_beta_seed`: The desired infection rate (S→I) from outside the contact network (i.e., seed infection)
        * `si_beta_by_i`: The desired infection rate (S→I) from within the contact network
        * `end_time`: The time at which to end the transmission simulation
* **[TransmissionTimeSample_SIRGEMF](../blob/master/modules/TransmissionTimeSample_SIRGEMF.py)**
    * Transmission network is simulated via the [SIR model](http://mathworld.wolfram.com/SIRModel.html) using [GEMF](http://www.ece.k-state.edu/netse/software/index.html)
        * <img src="./images/sir.png" height="100">
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `end_time`: The time at which to end the transmission simulation
        * `sir_beta_seed`: The desired infection rate (S→I) from outside the contact network (i.e., seed infection)
        * `sir_beta_by_i`: The desired infection rate (S→I) from within the contact network
        * `sir_delta`: The desired recovery rate (I→R)
* **[TransmissionTimeSample_SISGEMF](../blob/master/modules/TransmissionTimeSample_SISGEMF.py)**
    * Transmission network is simulated via the [SIS model](http://math.jccc.edu:8180/webMathematica/JSP/mmartin/SImodel.jsp) using [GEMF](http://www.ece.k-state.edu/netse/software/index.html)
        * <img src="./images/sis.png" height="100">
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `end_time`: The time at which to end the transmission simulation
        * `sis_beta_seed`: The desired infection rate (S→I) from outside the contact network (i.e., seed infection)
        * `sis_beta_by_i`: The desired infection rate (S→I) from within the contact network
        * `sis_delta`: The desired curing rate (I→S)
* **[TransmissionTimeSample_SVITRGEMF](../blob/master/modules/TransmissionTimeSample_SVITRGEMF.py)**
    * Transmission network is simulated via an extension of the [SIR model](http://mathworld.wolfram.com/SIRModel.html) dubbed "SVITR" (Susceptible, Vaccinated, Infected, Treated, Recovered) using [GEMF](http://www.ece.k-state.edu/netse/software/index.html)
        * <img src="./images/svitr.png" height="100">
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `end_time`: The time at which to end the transmission simulation
        * `svitr_s_to_v`: The desired vaccination rate (S→V)
        * `svitr_beta_seed`: The desired infection rate (S→I) caused by nodes outside the contact network
        * `svitr_beta_by_i`: The desired infection rate (S→I) caused by nodes in state I
        * `svitr_beta_by_t`: The desired infection rate (S→I) caused by nodes in state T
        * `svitr_i_to_t`: The desired treatment rate (I→T)
        * `svitr_delta`: The desired untreated recovery rate (I→R)
        * `svitr_t_to_r`: The desired treated recovery rate (T→R)
* **[TransmissionTimeSample_TransmissionFile](../blob/master/modules/TransmissionTimeSample_TransmissionFile.py)**
    * Transmission network is read from file
    * Requirements:
        * Must use `EndCriteria_TransmissionFile` module
        * Must use `SeedSelection_TransmissionFile` module
        * Must use `TransmissionNodeSample_TransmissionFile` module
    * Config Parameters:
        * `transmission_network_file`: The desired transmission network, represented in the [FAVITES Transmission Network File Format](./File-Formats#transmission-network-file-format)