The **TimeSample** module chooses times at which a given individual in the ContactNetwork was sampled (i.e., sequenced). See the [source code](../blob/master/modules/TimeSample.py) to see what is defined by the abstract class.

## List of Implementations
* **[TimeSample_End](../blob/master/modules/TimeSample_End.py)**
    * All individuals who are infected at the end of the transmission simulation are sampled (i.e., sequenced) once exactly at the end
    * Requirements:
        * None
    * Config Parameters:
        * None
* **[TimeSample_Uniform](../blob/master/modules/TimeSample_Uniform.py)**
    * A given individual is sampled (i.e., sequenced) a user-specified number of times, and each time is chosen from a uniform distribution of the individual's infection time(s)
    * Requirements:
        * None
    * Config Parameters:
        * `num_sample_times`: The desired number of times to sample (i.e., sequence) each individual