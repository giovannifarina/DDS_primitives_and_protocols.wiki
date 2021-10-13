The simulation framework integrates a logging primitive enabling to track the distributed protocol progress and to facilitate debugging.

A Python module that wants to access the logger has to execute the following line

```
from DDSlogger import logger
```

The logger is then accessible through the methods

```
logger.debug()
logger.info()
logger.warning()
logger.error()
logger.critical()
``` 

with different logging levels ([reference](https://docs.python.org/3/library/logging.html)).

The logger configuration is set in [DS_simulation.py](https://github.com/giovannifarina/DDS_primitives_and_protocols/blob/main/DS_simulation.py) that generates a configuration files *DDS.ini*.
You can declare arbistrary flags to tune the logging behavior (see 'fairlosslink', 'stubbornlink', etc. flags).

The logger outputs all the logs inside *DDS.log* file.
The file is wiped at every execution of *DS_simulation.py*.

**Note that *print* command is not effective.**