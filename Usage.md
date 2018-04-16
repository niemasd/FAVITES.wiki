If you installed FAVITES [using the Docker image](./Installation#using-the-favites-docker-image-recommended) (recommended), TODO ADD INFO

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