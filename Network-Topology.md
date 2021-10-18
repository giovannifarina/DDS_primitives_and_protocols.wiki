The simulation framework currently supports two network deployment:
- *CompleteTopologySingleSwitch*
- *CustomTopology*

A *CompleteTopologySingleSwitch* deployment enables all processes to directly communicate between each other through a single network switch.

A *CustomTopology* allows to specify the links available to the processes (notice that, even if the network topology is connected, no routing protocol is running: only processes connected with a link can exchange messages and distributed protocols need to be defined to enable two not linked processes to interact).

A *CustomTopology* is defined via a [networkx graph](https://networkx.org/documentation/stable/tutorial.html). An instance of a networkx's Graph need to be provided to setup a deployment on a custom topology.

