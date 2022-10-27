The **TimeSample** module chooses times at which a given individual in the ContactNetwork was sampled (i.e., sequenced). See the [source code](../blob/master/modules/TimeSample.py) to see what is defined by the abstract class.

## List of Implementations
### **[TimeSample_End](../blob/master/modules/TimeSample_End.py)**
* All individuals who are infected at the end of the transmission simulation are sampled (i.e., sequenced) once exactly at the end
* Requirements:
    * Must use [NumTimeSample_Once](../blob/master/modules/NumTimeSample_Once.py) module
* Config Parameters:
    * None

### **[TimeSample_File](../blob/master/modules/TimeSample_File.py)**
* Implements the TimeSample_File module such that the sample times are read from file
* Requirements:
    * Must use [NumTimeSample_File](../blob/master/modules/NumTimeSample_File.py) module
* Config Parameters:
    * `sample_time_file`: Full path to the file storing the contact network, represented in the [FAVITES Sample Time File Format](./File-Formats#sample-time-file-format).

### **[TimeSample_Gamma](../blob/master/modules/TimeSample_Gamma.py)**
* Each sampling time of a given individual is chosen from a [Gamma distribution](https://en.wikipedia.org/wiki/Gamma_distribution) of the individual's infection time window
    * If the individual has multiple infection time windows (i.e., from recovery and reinfection), a single time window is chosen randomly with equal probability
* Requirements:
    * [NumPy](http://www.numpy.org/)
* Config Parameters:
    * `ts_gamma_shape`: The desired shape parameter of the Gamma distribution
    * `ts_gamma_scale `: The desired scale parameter of the Gamma distribution

### **[TimeSample_GranichFirstART](../blob/master/modules/TimeSample_GranichFirstART.py)**
* All individuals who ever receive ART in the Granich HIV model are sampled the first time they receive ART
* Requirements:
    * Must use [NumTimeSample_Once](../blob/master/modules/NumTimeSample_Once.py) module
    * Must use [TransmissionTimeSample_HIVARTGranichGEMF](../blob/master/modules/TransmissionTimeSample_HIVARTGranichGEMF.py) module
* Config Parameters:
    * None

### **[TimeSample_Infection](../blob/master/modules/TimeSample_Infection.py)**
* All individuals are sampled (i.e., sequenced) once exactly at the moment they are first infected
* Requirements:
    * Must use [NumTimeSample_Once](../blob/master/modules/NumTimeSample_Once.py) module
* Config Parameters:
    * None

### **[TimeSample_None](../blob/master/modules/TimeSample_None.py)**
* No individuals are ever sampled
* Requirements:
    * Must use [NodeAvailability_None](../blob/master/modules/NodeAvailability_None.py) module
    * Must use [NumTimeSample_None](../blob/master/modules/NumTimeSample_None.py) module
* Config Parameters:
    * None

### **[TimeSample_PANGEA](../blob/master/modules/TimeSample_PANGEA.py)**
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

### **[TimeSample_TruncatedExponential](../blob/master/modules/TimeSample_TruncatedExponential.py)**
* Each sampling time of a given individual is chosen from a [Truncated](https://en.wikipedia.org/wiki/Truncated_distribution) [Exponential distribution](https://en.wikipedia.org/wiki/Exponential_distribution) of the individual's infection time window
    * If the individual has multiple infection time windows (i.e., from recovery and reinfection), a single time window is chosen randomly with equal probability
* Requirements:
    * [SciPy](https://www.scipy.org/)
* Config Parameters:
    * None

### **[TimeSample_TruncatedNormal](../blob/master/modules/TimeSample_TruncatedNormal.py)**
* Each sampling time of a given individual is chosen from a [Truncated Normal distribution](https://en.wikipedia.org/wiki/Truncated_normal_distribution) of the individual's infection time window
    * If the individual has multiple infection time windows (i.e., from recovery and reinfection), a single time window is chosen randomly with equal probability
    * The Truncated Normal distribution is in the window [0,1], and the user can move the mode of the underlying Normal distribution via the `ts_truncnorm_loc` parameter, and the user can scale the underlying Normal distribution via the `ts_truncnorm_scale` parameter (larger scale = longer tails)
* Requirements:
    * [SciPy](https://www.scipy.org/)
* Config Parameters:
    * `ts_truncnorm_loc`: The desired mode of the underlying Normal distribution
        * Note that the window is enforced at [0,1], so centering the underlying Normal distribution in the center of the window will require setting `ts_truncnorm_loc` to 0.5; centering the underlying Normal distribution at the far right of the window will require setting `ts_truncnorm_loc` to 1; etc.
    * `ts_truncnorm_scale`: The desired scaling factor of the underlying Normal distribution
        * Larger values of `ts_truncnorm_scale` result in longer tails (equivalent of zooming out the distribution)

### **[TimeSample_Uniform](../blob/master/modules/TimeSample_Uniform.py)**
* Each sampling time of a given individual is chosen from a [Uniform distribution](https://en.wikipedia.org/wiki/Uniform_distribution_(continuous)) of the individual's infection time window(s)
* Requirements:
    * None
* Config Parameters:
    * None