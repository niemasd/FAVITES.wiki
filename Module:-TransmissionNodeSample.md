The **TransmissionNodeSample** module chooses two nodes to be involved in a given transmission event. See the [source code](../blob/master/modules/TransmissionNodeSample.py) to see what is defined by the abstract class.

## List of Implementations
* **[TransmissionNodeSample_RandomMultiInfection](../blob/master/modules/TransmissionNodeSample_RandomMultiInfection.py)**
    * For each transmission, the source node is selected from the set of all infected nodes in the Contact Network with equal probability, and the destination node is selected from the set of all of the source's neighbors with equal probability
        * In other words, multi-infections are allowed
    * Requirements:
        * None
    * Config Parameters:
        * None
* **[TransmissionNodeSample_RandomSingleInfection](../blob/master/modules/TransmissionNodeSample_RandomSingleInfection.py)**
    * For each transmission, the source node is selected from the set of all infected nodes in the Contact Network with equal probability, and the destination node is selected from the set of all of the source's uninfected neighbors with equal probability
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
* **[TransmissionNodeSample_GEMF](../blob/master/modules/TransmissionNodeSample_GEMF.py)**
    * For use with a GEMF [TransmissionTimeSample](./Module:-TransmissionTimeSample) module
    * Requirements:
        * Must use `EndCriteria_GEMF` module
        * Must use a GEMF [TransmissionTimeSample](./Module:-TransmissionTimeSample) module
    * Config Parameters:
        * `gemf_path`: The path to your `GEMF` executable (or simply `"GEMF"` if it is in your `PATH` variable)
* **[TransmissionNodeSample_TransmissionFile](../blob/master/modules/TransmissionNodeSample_TransmissionFile.py)**
    * Transmission network is read from file
    * Requirements:
        * Must use `EndCriteria_TransmissionFile` module
        * Must use `SeedSelection_TransmissionFile` module
        * Must use `TransmissionTimeSample_TransmissionFile` module
    * Config Parameters:
        * `transmission_network_file`: The desired transmission network, represented in the [FAVITES Transmission Network File Format](./File-Formats#transmission-network-file-format)