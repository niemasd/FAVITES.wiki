The **NumTimeSample** module chooses the number of times a given individual in the ContactNetwork will be sampled. See the [source code](../blob/master/modules/NumTimeSample.py) to see what is defined by the abstract class.

## List of Implementations
### **[NumTimeSample_File](../blob/master/modules/NumTimeSample_File.py)**
* Implements the NumTimeSample_File module such that the sample times are read from file
* Requirements:
    * Must use [TimeSample_File](../blob/master/modules/TimeSample_File.py) module
* Config Parameters:
    * `sample_time_file`: Full path to the file storing the contact network, represented in the [FAVITES Sample Time File Format](./File-Formats#sample-time-file-format).

### **[NumTimeSample_Fixed](../blob/master/modules/NumTimeSample_Fixed.py)**
* Each infected individual in the contact network is sampled a fixed user-specified number of times.
* Requirements:
    * None
* Config Parameters:
    * `num_sample_times_per_individual`: The desired number of times to sample each infected individual

### **[NumTimeSample_None](../blob/master/modules/NumTimeSample_None.py)**
* No infected individuals are ever sampled
* Requirements:
    * Must use [NodeAvailability_None](../blob/master/modules/NodeAvailability_None.py) module
    * Must use [TimeSample_None](../blob/master/modules/TimeSample_None.py) module
* Config Parameters:
    * None

### **[NumTimeSample_Once](../blob/master/modules/NumTimeSample_Once.py)**
* Each infected node is sampled exactly once
* Requirements:
    * None
* Config Parameters:
    * None

### **[NumTimeSample_PANGEA](../blob/master/modules/NumTimeSample_PANGEA.py)**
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

### **[NumTimeSample_Poisson](../blob/master/modules/NumTimeSample_Poisson.py)**
* Each infected individual in the contact network is sampled a number of times that is sampled from a Poisson distribution
* Requirements:
    * [NumPy](http://www.numpy.org/)
* Config Parameters:
    * `num_time_sample_lambda `: The rate of the Poisson distribution from which to sample times to sample each infected individual