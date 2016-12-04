**FAVITES** (FrAmework for VIral Transmission and Evolution Simulation) is a robust modular framework for the simultaneous simulation of a transmission network and viral evolution, as well as simulation of sampling imperfections of the transmission network and of the sequencing process. The framework is robust in that the simulation process has been broken down into a series of interactions between abstract module classes, and the user can simply plug in each desired module implementation (or implement one from scratch) to customize any stage of the simulation process.

## Contents
* [Installing](#installing)
* [Requirements](#requirements)
* [Usage](#usage)
* [General Workflow](./General-Workflow)
* [Contact Network Input Format](./Contact-Network-Input-Format)
* [Modules](./Modules)

## Installing
Simply clone the [FAVITES repository](https://github.com/niemasd/FAVITES.git) to the desired location on your machine.

```
git clone https://github.com/niemasd/FAVITES.git
```

## Requirements
To run FAVITES, you must use [Python 3](https://www.python.org/downloads/). Each module implementation may have its own additional dependencies (see corresponding module pages for more info). To guarantee that your setup works with *all* module implementations, here is a comprehensive list of dependencies across all current module implementations:
* [DendroPy](http://www.dendropy.org/) (any version should work, but use the newest version just in case)

    ```
    pip3 install dendropy
    ```
* [NetworkX](https://networkx.github.io/)

    ```
    pip3 install networkx
    ```

## Usage
To run FAVITES, you can use [run_favites.py](../blob/master/run_favites.py). You can print out a help message listing the arguments using ``run_favites.py -h`` or ``run_favites.py --help``.

We have also included a small example contact network that you can use to test FAVITES. Below is an example in which we run FAVITES on [test/example_contact_network.txt](../blob/master/test/example_contact_network.txt) using defaults for everything possible, using the [EndCriteria_Transmissions](../blob/master/EndCriteria_Transmissions.py) module (ending after 2 transmission events), and using a fixed transmission time delta of 10:

```
run_favites.py --ContactNetworkFile=test/example_contact_network.txt --EndCriteriaModule=Transmissions --EndTransmissions=2 --FixedTransmissionTimeDelta=10
```