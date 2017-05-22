The **NumTimeSample** module chooses the number of times a given individual in the ContactNetwork will be sampled. See the [source code](../blob/master/modules/NumTimeSample.py) to see what is defined by the abstract class.

## List of Implementations
* **[NumTimeSample_Fixed](../blob/master/modules/NumTimeSample_Fixed.py)**
    * Each infected individual in the contact network is sampled a fixed user-specified number of times.
    * Requirements:
        * None
    * Config Parameters:
        * `num_sample_times_per_individual`: The desired number of times to sample each infected individual
* **[NumTimeSample_Once](../blob/master/modules/NumTimeSample_Once.py)**
    * e\Each infected node is sampled exactly once
    * Requirements:
        * None
    * Config Parameters:
        * None