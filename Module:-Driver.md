The **Driver** module orchestrates the simulation process. See the [source code](../blob/master/modules/Driver.py) to see what is defined by the abstract class.

## List of Implementations
* **[Driver_Default](../blob/master/modules/Driver_Default.py)**
    * The default FAVITES implementation of the Driver module, which follows the workflow described in [General Workflow](./General-Workflow)
    * Requirements:
        * None
    * Config Parameters:
        * `out_dir`: The simulation's output directory