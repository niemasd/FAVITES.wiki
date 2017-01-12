The **SequenceEvolution** module evolves the sequences of the viruses within a specified node until a specified time. See the [source code](../blob/master/modules/SequenceEvolution.py) to see what is defined by the abstract class.

## List of Implementations
* **[SequenceEvolution_NoMutation](../blob/master/modules/SequenceEvolution_NoMutation.py)**
    * No mutations occur (i.e., each child perfectly inherits its parent's sequence)
    * Requirements:
        * None
    * Config Parameters:
        * None
* **[SequenceEvolution_Pyvolve](../blob/master/modules/SequenceEvolution_Pyvolve.py)**
    * Uses [Pyvolve](http://sjspielman.org/pyvolve/) to simulate sequence evolution on the generated phylogenetic trees
    * See the header comment in the [source code](../blob/master/modules/SequenceEvolution_Pyvolve.py) as well as the [Pyvolve user manual](https://github.com/sjspielman/pyvolve/tree/master/user_manual/pyvolve_manual.pdf) for usage information
    * Requirements:
        * [Pyvolve](http://sjspielman.org/pyvolve/)
    * Config Parameters:
        * `pyvolve_model_type`: Desired Pyvolve model type to use (see [Pyvolve manual](https://github.com/sjspielman/pyvolve/raw/master/user_manual/pyvolve_manual.pdf) for valid options)
        * `pyvolve_custom_model_parameters_dictionary`: Custom-parameters dictionary for the selected model, as described in the [Pyvolve manual](https://github.com/sjspielman/pyvolve/raw/master/user_manual/pyvolve_manual.pdf), or an empty dictionary (i.e., `{}`) to use default model parameters
        * `pyvolve_state_frequencies_class`: Desired Pyvolve `StateFrequencies` class to use (see [Pyvolve manual](https://github.com/sjspielman/pyvolve/raw/master/user_manual/pyvolve_manual.pdf) for valid options)
        * `pyvolve_state_frequencies_parameters_dictionary`: Dictionary storing selected `StateFrequency` class's desired parameters, in which the key of a key-value pair is a string representing the parameter's name, and the value is the parameter value (see [Pyvolve manual](https://github.com/sjspielman/pyvolve/raw/master/user_manual/pyvolve_manual.pdf) for information)