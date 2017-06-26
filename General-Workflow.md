Below is a description of the FAVITES workflow as it is implemented in the [Driver_Default](../blob/master/modules/Driver_Default.py) implementation of the [Driver](./Module:-Driver) module. Of course, FAVITES is modular, so if you wish to design your own custom workflow, you have the ability to write your own implementation of the [Driver](./Module:-Driver) module.

<img src="./images/favites_workflow.png">

1. The **[Driver](./Module:-Driver)** module calls the **[ContactNetworkGenerator](./Module:-ContactNetworkGenerator)** module to create an edge list that represents the contact network (either read one from file or randomly generate one)
2. The **[Driver](./Module:-Driver)** module creates an instance of the **[ContactNetwork](./Module:-ContactNetwork)** module, using the edge list returned by the **[ContactNetworkGenerator](./Module:-ContactNetworkGenerator)** module
3. The **[Driver](./Module:-Driver)** module then orchestrates the simulation process:
    1. The **[Driver](./Module:-Driver)** module initializes the Transmission Network:
        * The **[Driver](./Module:-Driver)** calls the **[SeedSelection](./Module:-SeedSelection)** module to choose which nodes in the **[ContactNetwork](./Module:-ContactNetwork)** object to be initially infected
        * Then, for each of these "seed" nodes, the **[Driver](./Module:-Driver)** module calls the **[SeedSequence](./Module:-SeedSequence)** module to generate initial infection sequence(s) and infection time(s) for each seed node
    2. The **[Driver](./Module:-Driver)** module then repeatedly creates transmission events until the ending criteria in the **[EndCriteria](./Module:-EndCriteria)** module are reached:
        * The **[Driver](./Module:-Driver)** module calls the **[TransmissionNodeSample](./Module:-TransmissionNodeSample)** module to choose two nodes to be involved in a transmission event
        * The **[Driver](./Module:-Driver)** module calls the **[TransmissionTimeSample](./Module:-TransmissionTimeSample)** module to choose the time of the transmission event
        * The **[Driver](./Module:-Driver)** module calls the **[NodeEvolution](./Module:-NodeEvolution)** and the **[SequenceEvolution](./Module:-SequenceEvolution)** modules on the source node to ensure the source node is evolved until the transmission time
        * The **[Driver](./Module:-Driver)** module calls the **[SourceSample](./Module:-SourceSample)** module on the source node, passing in the time of transmission, and the
          **[SourceSample](./Module:-SourceSample)** module will choose which edge(s) of the source node's viral phylogenetic tree(s) (and thus which viral sequence(s)) to transmit
    3. Once the transmission iterations have completed, the **[Driver](./Module:-Driver)** module iteratively performs viral sampling (i.e., sequencing) events on each individual of the Contact Network
        * The **[Driver](./Module:-Driver)** module first calls the **[NumTimeSample](./Module:-NumTimeSample)** module to determine how many times the given individual was sampled (i.e., sequenced)
        * The **[Driver](./Module:-Driver)** module then calls the **[TimeSample](./Module:-TimeSample)** module to choose time points at which to sample the given individual
        * The **[Driver](./Module:-Driver)** module then calls the **[NumBranchSample](./Module:-NumBranchSample)** module to determine the number of viral branches in the given individual to sample at the given time
    4. The **[Driver](./Module:-Driver)** module then modifies the full phylogenetic tree(s) based on the viral sampling events and uses the **[TreeUnit](./Module:-TreeUnit)** module to convert each phylogenetic tree from units of time to units of mutation rate
    5. The **[Driver](./Module:-Driver)** module outputs the full Transmission Network, the sampled phylogenetic tree(s), and the sampled sequence data (i.e., the full simulation output)
4. The **[PostValidation](./Module:-PostValidation)** module then takes in the full simulation output provided by the **[Driver](./Module:-Driver)** module and computes a validity score (i.e., how well the output matches what we would expect)  
5. The **[Driver](./Module:-Driver)** module then takes in the full error-free simulation output and introduces real data artifacts:
    1. The **[Driver](./Module:-Driver)** module first calls the **[NodeAvailability](./Module:-NodeAvailability)** module, which further subsamples the nodes in the Transmission Network (to simulate imperfect accessibility to datasets)
    2. The **[Driver](./Module:-Driver)** module then calls the **[Sequencing](./Module:-Sequencing)** module (passing in the output of the **[NodeAvailability](./Module:-NodeAvailability)** module), which simulates sequencing imperfections (sequence subsampling per individual, sequencing error, post-processing, consensus, ambiguity, etc.)

The **[Logging](./Module:-Logging)** module handles all logging functionality.