The **TransmissionNodeSample** module chooses two nodes to be involved in a given transmission event. See the [source code](../blob/master/modules/TransmissionNodeSample.py) to see what is defined by the abstract class.

## List of Implementations
* **[TransmissionNodeSample_RandomMultiInfection](../blob/master/modules/TransmissionNodeSample_RandomMultiInfection.py)**
    * For each transmission, the source node is selected from the set of all infected nodes in the Contact Network with equal probability, and the destination node is selected from the set of all nodes in the Contact Network (excluding the source node) with equal probability
        * In other words, multi-infections are allowed
    * Requirements:
        * None
    * Config Parameters:
        * None
* **[TransmissionNodeSample_SI](../blob/master/modules/TransmissionNodeSample_SI.py)**
    * Transmission network is simulated via the [SI model](http://math.jccc.edu:8180/webMathematica/JSP/mmartin/SImodel.jsp)
    * Requirements:
        * Must use `TransmissionTimeSample_SI` module
    * Config Parameters:
        * `infection_rate`: The rate at which susceptible individuals are infected (per infected and time)
* **[TransmissionNodeSample_SIGEMF](../blob/master/modules/TransmissionNodeSample_SIGEMF.py)**
    * Transmission network is simulated via the [SI model](http://math.jccc.edu:8180/webMathematica/JSP/mmartin/SImodel.jsp) using [GEMF](https://arxiv.org/abs/1604.02175)
    * Requirements:
        * Must use `EndCriteria_GEMF` module
        * Must use `TransmissionTimeSample_SIGEMF` module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `si_beta`: The desired infection rate (S to I)
        * `end_time`: The time at which to end the transmission simulation
        * `end_transmissions`: The number of transmissions after which to end the transmission simulation
* **[TransmissionNodeSample_SISGEMF](../blob/master/modules/TransmissionNodeSample_SISGEMF.py)**
    * Transmission network is simulated via the [SIS model](http://math.jccc.edu:8180/webMathematica/JSP/mmartin/SImodel.jsp) using [GEMF](https://arxiv.org/abs/1604.02175)
    * Requirements:
        * Must use `EndCriteria_GEMF` module
        * Must use `TransmissionTimeSample_SISGEMF` module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
        * `sis_beta`: The desired infection rate (S to I)
        * `sis_delta`: The desired curing rate (I to S)
        * `end_time`: The time at which to end the transmission simulation
        * `end_transmissions`: The number of transmissions after which to end the transmission simulation
* **[TransmissionNodeSample_TransmissionFile](../blob/master/modules/TransmissionNodeSample_TransmissionFile.py)**
    * Transmission network is read from file
    * Requirements:
        * Must use `EndCriteria_TransmissionFile` module
        * Must use `SeedSelection_TransmissionFile` module
        * Must use `TransmissionTimeSample_TransmissionFile` module
    * Config Parameters:
        * `transmission_network_file`: The desired transmission network, represented in the [FAVITES Transmission Network File Format](./File-Formats#transmission-network-file-format)