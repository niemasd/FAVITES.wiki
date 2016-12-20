The **SequencingError** module simulates sequencing imperfections (sequence subsampling per individual, sequencing error, post-processing, consensus, ambiguity, etc.). See the [source code](../blob/master/modules/SequencingError.py) to see what is defined by the abstract class.

## List of Implementations
* **[SequencingError_Perfect](../blob/master/modules/SequencingError_Perfect.py)**
    * Returns full error-free sequences for all viruses
    * Requirements:
        * None