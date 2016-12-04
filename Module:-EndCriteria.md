The **EndCriteria** module determines whether or not the simulation process should terminate at any given moment. See the [source code](../blob/master/modules/EndCriteria.py) to see what is defined by the abstract class.

## List of Implementations
* **[EndCriteria_FirstTimeTransmissions](../blob/master/modules/EndCriteria_FirstTimeTransmissions.py)**
    * The user can specify both an end time *and* a number of transmissions as ending criteria, and the first to be reached will end the simulation
    * Requirements:
        * None
* **[EndCriteria_Time](../blob/master/modules/EndCriteria_Time.py)**
    * The user can specify an end time, and the simulation will end when the time is reached
    * Requirements:
        * None
* **[EndCriteria_Transmissions](../blob/master/modules/EndCriteria_Transmissions.py)**
    * The user can specify an ending number of transmissions, and the simulation will end when the number of transmissions is reached
    * Requirements:
        * None