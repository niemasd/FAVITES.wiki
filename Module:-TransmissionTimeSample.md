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
* **[TransmissionTimeSample_Instant](../blob/master/modules/TransmissionTimeSample_Instant.py)**
    * Each transmission occurs at the current global time
    * Requirements:
        * None
    * Config Parameters:
        * None
* **[TransmissionTimeSample_SAISGEMF](../blob/master/modules/TransmissionTimeSample_SAISGEMF.py)**
    * Transmission network is simulated via the [SAIS model](https://arxiv.org/pdf/1107.2464.pdf) using [GEMF](https://arxiv.org/abs/1604.02175)
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `sais_beta`: The desired susceptible infection rate (S to I)
        * `sais_beta_a`: The desired aware infection rate (A to I)
        * `sais_kappa`: The desired alert rate (S to A)
        * `sir_delta`: The desired recovery rate (I to S)
        * `end_time`: The time at which to end the transmission simulation
        * `end_events`: The number of events (S to I, S to A, A to I, or I to S) after which to end the transmission simulation
* **[TransmissionTimeSample_SEIRGEMF](../blob/master/modules/TransmissionTimeSample_SEIRGEMF.py)**
    * Transmission network is simulated via the [SEIR model](http://www.public.asu.edu/~hnesse/classes/seir.html) using [GEMF](https://arxiv.org/abs/1604.02175)
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `sir_beta`: The desired infection rate (S to E)
        * `sir_lambda`: The desired rate of becoming infectious (E to I)
        * `sir_delta`: The desired recovery rate (I to R)
        * `end_time`: The time at which to end the transmission simulation
        * `end_events`: The number of events (S to E, E to I, or I to R) after which to end the transmission simulation
* **[TransmissionTimeSample_SI](../blob/master/modules/TransmissionTimeSample_SI.py)**
    * Transmission network is simulated via the [SI model](http://math.jccc.edu:8180/webMathematica/JSP/mmartin/SImodel.jsp)
    * Requirements:
        * Must use `TransmissionNodeSample_SI` module
    * Config Parameters:
        * `infection_rate`: The rate at which susceptible individuals are infected (per infected and time)
* **[TransmissionTimeSample_SIGEMF](../blob/master/modules/TransmissionTimeSample_SIGEMF.py)**
    * Transmission network is simulated via the [SI model](http://math.jccc.edu:8180/webMathematica/JSP/mmartin/SImodel.jsp) using [GEMF](https://arxiv.org/abs/1604.02175)
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `si_beta`: The desired infection rate (S to I)
        * `end_time`: The time at which to end the transmission simulation
        * `end_events`: The number of events (S to I) after which to end the transmission simulation
* **[TransmissionTimeSample_SIRGEMF](../blob/master/modules/TransmissionTimeSample_SIRGEMF.py)**
    * Transmission network is simulated via the [SIR model](http://mathworld.wolfram.com/SIRModel.html) using [GEMF](https://arxiv.org/abs/1604.02175)
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `sir_beta`: The desired infection rate (S to I)
        * `sir_delta`: The desired recovery rate (I to R)
        * `end_time`: The time at which to end the transmission simulation
        * `end_events`: The number of events (S to I or I to R) after which to end the transmission simulation
* **[TransmissionTimeSample_SISGEMF](../blob/master/modules/TransmissionTimeSample_SISGEMF.py)**
    * Transmission network is simulated via the [SIS model](http://math.jccc.edu:8180/webMathematica/JSP/mmartin/SImodel.jsp) using [GEMF](https://arxiv.org/abs/1604.02175)
    * Requirements:
        * Must use [EndCriteria_GEMF](../blob/master/modules/EndCriteria_GEMF.py) module
        * Must use [TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `sis_beta`: The desired infection rate (S to I)
        * `sis_delta`: The desired curing rate (I to S)
        * `end_time`: The time at which to end the transmission simulation
        * `end_events`: The number of events (S to I or I to S) after which to end the transmission simulation
* **[TransmissionTimeSample_TransmissionFile](../blob/master/modules/TransmissionTimeSample_TransmissionFile.py)**
    * Transmission network is read from file
    * Requirements:
        * Must use `EndCriteria_TransmissionFile` module
        * Must use `SeedSelection_TransmissionFile` module
        * Must use `TransmissionNodeSample_TransmissionFile` module
    * Config Parameters:
        * `transmission_network_file`: The desired transmission network, represented in the [FAVITES Transmission Network File Format](./File-Formats#transmission-network-file-format)