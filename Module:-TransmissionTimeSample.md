The **TransmissionTimeSample** module chooses the time at which a given transmission event will occur. See the [source code](../blob/master/modules/TransmissionTimeSample.py) to see what is defined by the abstract class.

## List of Implementations
* **[TransmissionTimeSample_Exponential](../blob/master/modules/TransmissionTimeSample_Exponential.py)**
    * Each transmission event occurs after some time delta after the previous transmission event, where delta is sampled from an exponential distribution with a user-specified rate
    * Requirements:
        * [NumPy](http://www.numpy.org/)
* **[TransmissionTimeSample_Fixed](../blob/master/modules/TransmissionTimeSample_Fixed.py)**
    * Each transmission event occurs a fixed time delta after the previous transmission event
    * Requirements:
        * None