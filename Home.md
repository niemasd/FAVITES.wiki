**FAVITES** (FrAmework for VIral Transmission and Evolution Simulation) is a robust modular framework for the simultaneous simulation of a transmission network and viral evolution, as well as simulation of sampling imperfections of the transmission network and of the sequencing process. The framework is robust in that the simulation process has been broken down into a series of interactions between abstract module classes, and the user can simply plug in each desired module implementation (or implement one from scratch) to customize any stage of the simulation process.

## Contents
* [Installing](#installing)
* [Requirements](#requirements)
* [Usage](#usage)
* [General Workflow](./General-Workflow)
* [File Formats](./File-Formats)
* [Modules](./Modules)

## Installing
Simply clone the [FAVITES repository](../../FAVITES.git) to the desired location on your machine.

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

Note that, to use FAVITES, you must have a configuration file as well as a contact network, both in the formats we require. We have included an example configuration file and an example contact network file in [example](../example). For more information on both file formats, refer to the [File Formats](./File-Formats) of the Wiki.