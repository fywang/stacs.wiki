# Simulation Tool for Asynchronous Cortical Streams

## Programmatic Flow
As a framework for embodiment and external feedback in simulated neural networks, STACS is composed of two main components. First is the neural network simulator developed using the Charm++ parallel programming framework (http://charmplusplus.org/). Second is the interface of this simulator to external devices using the YARP protocol (http://www.yarp.it/). Although these two components interact, neural network simulation may proceed standalone when no external feedback is needed.