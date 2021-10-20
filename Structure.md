
#### [process.py](https://github.com/giovannifarina/DDS_primitives_and_protocols/blob/main/process.py)
The module *process.py* contains the code executed by every single process (virtual machine).

#### [link.py](https://github.com/giovannifarina/DDS_primitives_and_protocols/blob/main/link.py)
The module *link.py* contains the implementation of some of the link abstractions seen during the course.

The *FairLossLink* classes are software module that actually manage the network connections over Internet, implementing a fair-loss link abstraction.
There are two implementations available:
- *FairLossLink_vTCP_simple*
- *FairLossLink_vTCP_MTC*

Both the implementations establish a TCP connection for each message to exchange.

*FairLossLink_vTCP_simple* relies on three threads managing the message exchanges: 1) one accepting all incoming connection, 2) one receiving the messages coming from open connections, 3) one sending all messages enqueue to transmit

*FairLossLink_vTCP_MTC* is an improved version of *FairLossLink_vTCP_simple* that relies on multiple threads sending and receiving messages.

Notice that both the implementations are not efficient in latency and overhead.

The *StubbornLink* class implements a stubborn link abstraction.

There are two implementation of a perfect link abstraction:
- *PerfectLinkOnStubborn* that relies on a stubborn link
- *PerfectLinkPingPong* that leverages a fairloss link avoiding infinite retransmissions through an mechanism based on acknowledgements.

**Notice** that the implementation compares messages through the '==' operator. Two messages carrying the same contents are thus assumed equivalent and additional content (e.g. an identifier) could be necessary to distinguish two messages equivalent in contents but semantically different.

The perfect link implementations supports message tags: a component can get delivery events only for a specific message tag, to support the exchange of several message types in a distributed protocol.

#### [DS_simulation.py](https://github.com/giovannifarina/DDS_primitives_and_protocols/blob/main/DS_simulation.py)
The module *DS_simulation.py* orchestrates the simulation.

Specifically:
- it deploys the virtual network via mininet
- it generates the network information that will be retrieved by the processes setting up their network connections
- it starts the protocol execution on every virtual machine
- it waits for mininet commands


#### [eventHandler.py](https://github.com/giovannifarina/DDS_primitives_and_protocols/blob/main/eventHandler.py)

The module *eventHadler.py* supports event-driven programming (details below).

#### [DDSLogger.py](https://github.com/giovannifarina/DDS_primitives_and_protocols/blob/main/DDSlogger.py)

The module *DDSlogger.py* supports logging functionalities (details below).

#### [failure_detector.py](https://github.com/giovannifarina/DDS_primitives_and_protocols/blob/main/failure_detector.py)

The module *failure_detector.py* contains the implementation of some of the failure detectors seen during the course.

There is one implementations available:
- *PerfectFailureDetector*

Notice that the *PerfectFailureDetector* relies on the assumption of a synchronous system. Currently the framework do not provided additional tools helping in the identification of the processing and messange exchange delays. Considering that all the distributed system is deployed on a single machine through mininet, order of several seconds should be considered as a timeout.