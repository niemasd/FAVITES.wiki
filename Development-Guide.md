As we mentioned, FAVITES was designed to be modular such that future development of module implementations would be simple and clean for developers.

## Module Definitions
Each module is defined by an abstract class located inside the [modules](../blob/master/modules/) folder following the naming convention ``MODULENAME.py``, which contains a class ``MODULENAME`` that defines the functions that must be implemented. For example, the [EndCriteria](./Module:-EndCriteria) module is defined by the EndCriteria class in the file [EndCriteria.py](../blob/master/modules/EndCriteria.py) file. You **should not** modify these abstract classes! Simply use them to guide you in your implementation.

## Module Implementations
To actually, implement a given module, you will create a new Python3 script in the [modules](../blob/master/modules/) folder. Let's say we wish to implement a module named ``MODULENAME``, and our implementation's name is called ``IMPLEMENTATIONNAME``. To follow the naming convention FAVITES uses, we would create a new file called ``MODULENAME_IMPLEMENTATIONNAME.py``. For example, one of the implementations of the [EndCriteria](./Module:-EndCriteria) module is called Time, so the Python3 script we created to implement the module is [EndCriteria_Time.py](../blob/master/modules/EndCriteria_Time.py).

When you create your new ``MODULENAME_IMPLEMENTATIONNAME.py`` file, it should contain a class called ``MODULENAME_IMPLEMENTATIONNAME``, and this class must be derived from the ``MODULENAME`` class. The syntax to do so is the following:

```python
from MODULENAME import MODULENAME
class MODULENAME_IMPLEMENTATIONNAME(MODULENAME):
    # fill in the class
```

For example, below is how the [EndCriteria_Time](../blob/master/modules/EndCriteria_Time.py) implementation of the [EndCriteria](./Module:-EndCriteria) module would look:

```python
from EndCriteria import EndCriteria
class EndCriteria_Time(EndCriteria):
    # fill in the class
```

## ModuleList.json
To simplify the process of loading the available module implementations, we have created a JSON database, [ModuleList.json](../blob/master/modules/ModuleList.json), which contains the usage information for each module implementation. Specifically, for each module, it contains all implementations, and for each implementation, it contains a list of required user arguments to be contained in the user's configuration file. Below is the general structure of the database:

```json
{
    "MODULE1": {
        "IMPLEMENTATION1": {
            "req": ["req1", "req2", ...]
        },
        "IMPLEMENTATION2": {
            ...
        },
        ...
    },
    "MODULE2": {
        ...
    },
    ...
}
```

## FAVITES Global Context
If you look through the existing implementations of FAVITES modules, you will notice that many include the following import:

```python
import FAVITES_GlobalContext as GC
```

Basically, instead of having variables be passed around as function arguments, we created this "Global Context" that is accessible by all module implementations. If your module implementation requires global variables, we recommend storing them here instead of as static variables of the class.

## Summary
In summation, to create a new implementation of a given 