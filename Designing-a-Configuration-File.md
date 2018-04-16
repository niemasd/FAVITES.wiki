The configuration file is what dictates the parameters of a given simulation experiment. As mentioned in the [File Formats](./File-Formats#user-configuration-file-format) section of the Wiki, the configuration file is a JSON file in which keys are module or module parameter names, and values are the desired value for the given module or module parameter. Because there are so many options, it might be difficult to design the entire configuration file at once. Instead, I recommend the following process:

1. Start with an empty JSON file (i.e., a file only containing `{}`)
2. Try running FAVITES, and it will complain about a specific missing key (either a module or a module parameter)
3. Look at the [Modules](./Modules) page, determine the appropriate choice for the missing key based on your experiment design, and update the configuration file to include your choice for the specified missing key
4. Repeat steps 2 and 3 until FAVITES no longer complains (all keys are specified)