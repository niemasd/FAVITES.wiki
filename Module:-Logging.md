The **Logging** module handles all logging functionality. See the [source code](../blob/master/modules/Logging.py) to see what is defined by the abstract class.

## List of Implementations
* **[Logging_File](../blob/master/modules/Logging_File.py)**
    * Write log messages to file
    * Requirements:
        * None
    * Config Parameters:
        * `log_file`: The desired log file
* **[Logging_FileSTDERR](../blob/master/modules/Logging_FileSTDERR.py)**
    * Write log messages to file and standard error
    * Requirements:
        * None
    * Config Parameters:
        * `log_file`: The desired log file
* **[Logging_FileSTDOUT](../blob/master/modules/Logging_FileSTDOUT.py)**
    * Write log messages to file and standard output
    * Requirements:
        * None
    * Config Parameters:
        * `log_file`: The desired log file
* **[Logging_Null](../blob/master/modules/Logging_Null.py)**
    * Do not write log messages
    * Requirements:
        * None
    * Config Parameters:
        * None
* **[Logging_STDERR](../blob/master/modules/Logging_STDERR.py)**
    * Write log messages to standard error
    * Requirements:
        * None
    * Config Parameters:
        * None
* **[Logging_STDOUT](../blob/master/modules/Logging_STDOUT.py)**
    * Write log messages to standard output
    * Requirements:
        * None
    * Config Parameters:
        * None