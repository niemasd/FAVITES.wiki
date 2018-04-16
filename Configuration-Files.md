## Description
The configuration file is what dictates the parameters of a given simulation experiment.

## Configuration File Format
The configuration file is a JSON file containing all module implementation and parameter choices. Specifically, for each FAVITES module, the configuration file must have a key (the module's name) whose value is the corresponding module implementation choice, and for each parameter required by any chosen module implementation, the configuration file must have a key (the parameter's name) whose value is the corresponding parameter choice. Below is an example:

```bash
{
    # Module Implementations
    "Driver": "Default",
    "Logging": "STDOUT",
    "TreeNode": "Simple",
    "ContactNetwork": "NetworkX",
    "ContactNetworkGenerator": "Complete",
    "SeedSelection": "Random",
    "SeedSequence": "Random",
    "EndCriteria": "Transmissions",
    "TransmissionTimeSample": "Fixed",
    "TransmissionNodeSample": "RandomSingleInfection",
    "NodeEvolution": "VirusTreeSimulator",
    "SequenceEvolution": "NoMutation",
    "SourceSample": "Random",
    "NumTimeSample": "Once",
    "TimeSample": "End",
    "NumBranchSample": "Single",
    "TreeUnit": "LogNormal",
    "NodeAvailability": "Perfect",
    "Sequencing": "Perfect",

    # Parameter Choices
    "end_transmissions": 5,
    "fixed_transmission_time_delta": 0.5,
    "java_path": "java",
    "num_cn_nodes": 100,
    "num_seeds": 1,
    "out_dir": "FAVITES_output",
    "seed_sequence_length": 20,
    "tree_rate_mean": "-6.119-0.3**2/2",
    "tree_rate_stdev": 0.3,
    "vts_growthRate": 2.851904,
    "vts_max_attempts": 10,
    "vts_model": "logistic",
    "vts_n0": 1,
    "vts_t50": -2
}
```

You must specify an implementation for every module, and for any modules that have additional parameters, you must specify their respective parameters. The list of module implementations and their respective parameters can be found in [modules/FAVITES_ModuleList.json](../blob/master/modules/FAVITES_ModuleList.json). If you are missing anything in your configuration file, FAVITES will notify you what exactly is missing.

## Designing a Configuration File
As mentioned in the [File Formats](./File-Formats#user-configuration-file-format) section of the Wiki, the configuration file is a JSON file in which keys are module or module parameter names, and values are the desired value for the given module or module parameter. Because there are so many options, it might be difficult to design the entire configuration file at once. Instead, I recommend the following process:

1. Start with an empty JSON file (i.e., a file only containing `{}`)
2. Try running FAVITES, and it will complain about a specific missing key (either a module or a module parameter)
3. Look at the [Modules](./Modules) page, determine the appropriate choice for the missing key based on your experiment design, and update the configuration file to include your choice for the specified missing key
4. Repeat steps 2 and 3 until FAVITES no longer complains (all keys are specified)