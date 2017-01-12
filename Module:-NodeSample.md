The **NodeSample** module subsamples the nodes in the Transmission Network (to simulate imperfect epidemiological efforts). See the [source code](../blob/master/modules/NodeSample.py) to see what is defined by the abstract class.

## List of Implementations
* **[NodeSample_Bernoulli](../blob/master/modules/NodeSample_Bernoulli.py)**
    * For each Contact Network node that was the source of any transmissions, sample from a Bernoulli trial with a user-specified probability of success. Upon success, *all* transmissions from this node are outputted; upon failure, *no* transmissions from this node are outputted
    * Requirements:
        * None
    * Config Parameters:
        * `node_sample_prob`: The probability of success, *p*, for the Bernoulli trials
* **[NodeSample_Perfect](../blob/master/modules/NodeSample_Perfect.py)**
    * Returns the complete transmission network (i.e., assumes perfect epidemiological efforts in sampling the transmission network)
    * Requirements:
        * None
    * Config Parameters:
        * None