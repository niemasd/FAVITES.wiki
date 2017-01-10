The **SequenceEvolution** module evolves the sequences of the viruses within a specified node until a specified time. See the [source code](../blob/master/modules/SequenceEvolution.py) to see what is defined by the abstract class.

## List of Implementations
* **[SequenceEvolution_NoMutation](../blob/master/modules/SequenceEvolution_NoMutation.py)**
    * No mutations occur (i.e., each child perfectly inherits its parent's sequence)
    * Requirements:
        * None
* **[SequenceEvolution_Pyvolve](../blob/master/modules/SequenceEvolution_Pyvolve.py)**
    * Uses [Pyvolve](http://sjspielman.org/pyvolve/) to simulate sequence evolution on the generated phylogenetic trees
    * See the header comment in the [source code](../blob/master/modules/SequenceEvolution_Pyvolve.py) as well as the [Pyvolve user manual](https://github.com/sjspielman/pyvolve/tree/master/user_manual/pyvolve_manual.pdf) for usage tips
    * Requirements:
        * [Pyvolve](http://sjspielman.org/pyvolve/)