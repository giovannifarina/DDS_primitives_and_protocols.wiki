### Event Handling
The pseudo-codes analyzed in the course are defined following the event-driven programming paradigm. 

An [event](https://en.wikipedia.org/wiki/Event_(computing)) is an action or occurrence recognized by software that may be handled by the software.

An event in the framework is a tuple containing information.
Events are exchanged (between their producers and consumers) through Python [queue](https://docs.python.org/3/library/queue.html). Every queue collects a single kind of event. When an event is triggered, the related information is collected inside a tuple and stored in the related queue.

An event handler is a function taking care of processing a specific event.
The module [eventHandler.py](https://github.com/giovannifarina/DDS_primitives_and_protocols/blob/main/eventHandler.py) defines the function *handleEvents(eventQueue, handlerFunction)* that contineously pops an event from the *eventQueue* and delivers it (i.e. executes) the event handler *handlerFunction*.
The *handlerFunction* must have a parameter for every information stored inside an event (the information inside the event are passed as parameters to the *handlerFunction* in the same order they are stored in tuple).

**To setup the event handling, a thread for each type of event needs to be started.** Each of such thread runs the *handleEvents* function with arguments the specific event handler and queue.