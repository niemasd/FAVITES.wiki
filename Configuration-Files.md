## Description
The configuration file is what dictates the parameters of a given simulation experiment.

## Configuration File Format
The user configuration file format is a JSON file with certain restrictions. Specifically, it must be in the following format:

```
{
    "ContactNetwork":                "NetworkX",
    "Driver":                        "Default",
    "EndCriteria":                   "Transmissions",
    "NodeEvolution":                 "Yule",
    "NodeSample":                    "Perfect",
    "PostValidation":                "Dummy",
    "SeedSelection":                 "Random",
    "SeedSequence":                  "Random",
    "SequenceEvolution":             "NoMutation",
    "Sequencing":                    "Perfect",
    "SourceSample":                  "Random",
    "TransmissionNodeSample":        "RandomMultiInfection",
    "TransmissionTimeSample":        "Fixed",
    "TreeNode":                      "Simple",
    "contact_network_file":          "~/FAVITES/example/example_contact_network.txt",
    "end_transmissions":             5,
    "fixed_transmission_time_delta": 1,
    "num_seeds":                     1,
    "out_dir":                       "~/Desktop/FAVITES_output",
    "rate":                          1,
    "seed_sequence_length":          100
}
```

You must specify an implementation for every module, and for any modules that have additional parameters, you must specify their respective parameters. The list of module implementations and their respective parameters can be found in [modules/FAVITES_ModuleList.json](../blob/master/modules/FAVITES_ModuleList.json). If you are missing anything in your configuration file, FAVITES will notify you what exactly is missing.

## Designing a Configuration File
As mentioned in the [File Formats](./File-Formats#user-configuration-file-format) section of the Wiki, the configuration file is a JSON file in which keys are module or module parameter names, and values are the desired value for the given module or module parameter. Because there are so many options, it might be difficult to design the entire configuration file at once. Instead, I recommend the following process:

1. Start with an empty JSON file (i.e., a file only containing `{}`)
2. Try running FAVITES, and it will complain about a specific missing key (either a module or a module parameter)
3. Look at the [Modules](./Modules) page, determine the appropriate choice for the missing key based on your experiment design, and update the configuration file to include your choice for the specified missing key
4. Repeat steps 2 and 3 until FAVITES no longer complains (all keys are specified)