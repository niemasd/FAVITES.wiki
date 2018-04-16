**FAVITES** (FrAmework for VIral Transmission and Evolution Simulation) is a robust modular framework for the simultaneous simulation of a transmission network and viral evolution, as well as simulation of sampling imperfections of the transmission network and of the sequencing process. The framework is robust in that the simulation process has been broken down into a series of interactions between abstract module classes, and the user can simply plug in each desired module implementation (or implement one from scratch) to customize any stage of the simulation process.

## Contents
* [Installation](#installation)
* [Usage](#usage)
* [Output Folder Structure](#output-folder-structure)
* [Designing a Configuration File](#designing-a-configuration-file)
* [Network Visualization](#network-visualization)
* [General Workflow](./General-Workflow)
* [File Formats](./File-Formats)
* [Modules](./Modules)
* [Development Guide](./Development-Guide)

## Installation
Because of the large number of dependencies, our strong recommendation for installation/usage simplicity is to run FAVITES via the Docker image. For your convenience, we have created a script, [run_favites_docker.py](../blob/master/run_favites_docker.py), which handles all Docker-related issues for you (e.g. mounting files, pulling the proper image, etc.) and is cross-platform compatible (although Windows usage has not been thoroughly tested). Thus, our recommended installation procedure is as follows:

1. Install [Docker](https://www.docker.com/community-edition) and [Python 3](https://www.python.org/downloads/) on your machine
2. Download [run_favites_docker.py](../blob/master/run_favites_docker.py) (ideally somewhere in your `PATH`) and make it executable (via `chmod`):
    ```bash
    DIR='/usr/local/bin' # installation directory
    curl https://raw.githubusercontent.com/niemasd/FAVITES/master/run_favites_docker.py > $DIR/run_favites_docker.py
    chmod a+x $DIR/run_favites_docker.py
    ```
    * Alternatively, you can simply download the script anywhere and run it via Python 3: `python3 run_favites_docker.py`

If you do not wish to or are unable to use the Docker version of FAVITES (e.g. Docker is disallowed on your compute cluster), you can install FAVITES by cloning it anywhere. However, note that you will need to set up the (many) FAVITES dependencies on your own, which can be tedious. Note that you only need to set up the dependencies required by the module implementations you intend to use. Assuming you have already set up all of the required dependencies, simply clone the [FAVITES repository](../../FAVITES.git) to the desired location on your machine. Below is a comprehensive list of dependencies across all module implementations:

* **Software:**
    * [ART](https://www.niehs.nih.gov/research/resources/software/biostatistics/art/)
    * [Dual-Birth Simulator](https://github.com/niemasd/Dual-Birth-Simulator)
    * [DWGSIM](https://github.com/nh13/DWGSIM)
    * [GEMF](https://github.com/niemasd/GEMF)
    * [Grinder](https://sourceforge.net/projects/biogrinder/)
    * [HMMER](http://hmmer.org/)
    * [Java](https://www.java.com/en/)
    * [Newick Utilities](http://cegg.unige.ch/newick_utils)
    * [R](https://www.r-project.org/)
    * [Seq-Gen](https://github.com/rambaut/Seq-Gen)
* **Python 3 Modules:**
    * [DendroPy](http://www.dendropy.org/): ```pip3 install dendropy```
    * [NetworkX](https://networkx.github.io/): ```pip3 install networkx```
    * [NumPy](http://www.numpy.org/): ```pip3 install numpy```
    * [Pyvolve](http://sjspielman.org/pyvolve/): ```pip3 install pyvolve```
    * [SciPy](https://www.scipy.org/): ```pip3 install scipy```
* **R Modules:**
    * [PANGEA.HIV.sim](https://github.com/olli0601/PANGEA.HIV.sim)

## Usage
If you cloned the repository and set up the dependencies yourself, you can use [run_favites.py](../blob/master/run_favites.py):

```
run_favites.py [-h] -c CONFIG [-v]
  -h, --help                   show help message and exit
  -c CONFIG, --config CONFIG   Configuration file
  -v, --verbose                Print verbose messages to stderr (default: False)
```

For the Docker image, if you have already downloaded the [script](https://raw.githubusercontent.com/niemasd/FAVITES/master/run_favites_docker.py) to somewhere in your `PATH`, simply run as follows:

```
run_favites_docker.py [-h] -c CONFIG [-v] [-u [VERSION]]
  -h, --help                        show help message and exit
  -c CONFIG, --config CONFIG        Configuration file
  -v, --verbose                     Print verbose messages to stderr (default: False)
  -u [VERSION], --update [VERSION]  Update Docker image (-u to pull latest, -u VERSION to pull VERSION)
```

Running `run_favites_docker.py` with the `-u` flag will pull the latest Docker image before running, and running it with `-u VERSION` (e.g. `-u 1.0.0`) will pull the Docker image for FAVITES version `VERSION` specifically. The Docker version should be run without `sudo`.

Note that, to use FAVITES, you must have a configuration file (`CONFIG` in the usage message) in the format we require. We have included an example configuration file as well as examples of other FAVITES files in the [example](../blob/master/example) folder. Refer to the [File Formats](./File-Formats#user-configuration-file-format) section of the Wiki for more information.

## Output Folder Structure
Some module implementations output extra files in the root of the output folder, but the following items can be found in most use-cases:
* `CONFIG.json`: A copy of the configuration file used in this execution of FAVITES (for reproducibility)
* `contact_network.txt`: The contact network that was simulated by FAVITES
* `error_free_files`: A directory containing all output of the error-free portion of the workflow
    * `error_free_files/phylogenetic_trees`: A directory containing all error-free phylogenetic trees (see [File Formats](./File-Formats#sequence-and-phylogenetic-tree-identifiers) for identifier information)
        * `error_free_files/phylogenetic_trees/tree_#.time.tre`: The error-free phylogenetic tree of the `#`-th transmission chain, in unit of time
        * `error_free_files/phylogenetic_trees/tree_#.tre`: The error-free phylogenetic tree of the `#`-th transmission chain, in unit of expected number of per-site mutations
        * `error_free_files/phylogenetic_trees/merged_tree_#.time.tre`: The `#`-th error-free merged phylogenetic tree, in unit of time
        * `error_free_files/phylogenetic_trees/merged_tree_#.tre`: The `#`-th error-free merged phylogenetic tree, in unit of expected number of per-site mutations
    * `error_free_files/sequence_data.fasta`: The complete set of all sampled viral sequences (see [File Formats](./File-Formats#sequence-and-phylogenetic-tree-identifiers) for identifier information)
    * `error_free_files/transmission_network.gexf`: The complete transmission network in the [GEXF format](https://gephi.org/gexf/format/)
    * `error_free_files/transmission_network.txt`: The complete transmission network in the [FAVITES edge list format](https://github.com/niemasd/FAVITES/wiki/File-Formats#transmission-network-file-format)
* `error_prone_files`: A directory containing all output of the error-prone portion of the workflow
    * `error_prone_files/sequence_data_subsampled_errorfree.fasta`: The sequencing dataset with subsampling errors imposed, but without sequencing errors in the [FASTA format](https://en.wikipedia.org/wiki/FASTA_format)
    * `error_prone_files/sequence_data_subsampled_errorprone*.fastq`: The sequencing dataset with both subsampling *and* sequencing errors imposed in the [FASTQ format](https://en.wikipedia.org/wiki/FASTQ_format)
        * Some [Sequencing](./Module:-Sequencing) module implementations will have multiple output FASTQ files, e.g. paired-end sequencing will have one FASTQ file for forward reads and another for reverse reads

## Designing a Configuration File
The configuration file is what dictates the parameters of a given simulation experiment. As mentioned in the [File Formats](./File-Formats#user-configuration-file-format) section of the Wiki, the configuration file is a JSON file in which keys are module or module parameter names, and values are the desired value for the given module or module parameter. Because there are so many options, it might be difficult to design the entire configuration file at once. Instead, I recommend the following process:

1. Start with an empty JSON file (i.e., a file only containing `{}`)
2. Try running FAVITES, and it will complain about a specific missing key (either a module or a module parameter)
3. Look at the [Modules](./Modules) page, determine the appropriate choice for the missing key based on your experiment design, and update the configuration file to include your choice for the specified missing key
4. Repeat steps 2 and 3 until FAVITES no longer complains (all keys are specified)

## Helper Scripts and Post-Validation
In addition to the main FAVITES workflow, we have included numerous tools that may be helpful for running FAVITES and interpreting the results. We have a series of [Helper Scripts](../blob/master/helper_scripts) that perform various basic miscellaneous tasks (e.g. converting between filetypes, computing interpretable statistics on files, etc.) as well as a series of [Post-Validation](../blob/master/post_validation) tools that allow you to gauge how realistic your simulated output looks (e.g. comparing simulated phylogenetic trees against a realistic tree, comparing simulated sequence data against real sequences, etc.).

## Network Visualization
FAVITES outputs the transmission network in two formats: the [FAVITES format](./File-Formats#transmission-network-file-format) and the [GEXF format](https://gephi.org/gexf/format/). To visualize the transmission network, we recommend opening the GEXF transmission network in [Gephi](https://gephi.org/), a popular cross-platform open-source tool. The GEXF transmission network FAVITES outputs is a [dynamic network](https://github.com/gephi/gephi/wiki/Import-Dynamic-Data), meaning you can use Gephi to visualize the growth of the transmission network over time.

In the GEXF file, each node is given a single attribute, "infected," which is set to false at time 0 and is set to true upon infection, and each edge is given a single attribute, "transmission," which is set to false at time 0 and is set to true upon a transmission event along that edge. Simply load the GEXF file outputted by FAVITES in Gephi, go to the "Appearance" box, go to the "Nodes" tab to set the desired colors for infected and uninfected (which would be "true" and "false" for the "infected" attribute, respectively), go to the "Edges" tab to set the desired colors for transmission edges and normal contact network edges (which would be "true" and "false" for the "transmission" attribute, respectively), and set "Enable auto transformation - applied continuously" to have the colors change automatically in the timeline view.