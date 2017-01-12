The **NodeSample** module subsamples the nodes in the Contact Network (to simulate imperfect epidemiological efforts). See the [source code](../blob/master/modules/NodeSample.py) to see what is defined by the abstract class.

## List of Implementations
* **[NodeSample_Bernoulli](../blob/master/modules/NodeSample_Bernoulli.py)**
    * For each infected Contact Network node, sample from a Bernoulli trial with a user-specified probability of success, and only sample this individual upon success
    * Requirements:
        * None
    * Config Parameters:
        * `node_sample_prob`: The probability of success, *p*, for the Bernoulli trials
* **[NodeSample_Perfect](../blob/master/modules/NodeSample_Perfect.py)**
    * Perfect sampling of all infected Contact Network nodes
    * Requirements:
        * None
    * Config Parameters:
        * None