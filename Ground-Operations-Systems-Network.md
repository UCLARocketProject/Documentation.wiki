# Overview

The Ground Operations Systems Network (GSN) is the system that connects all ground-based peripherals to the Command and Control (C&C). GSN includes the data acquisition and storage, sensor feedback and display, launch control mechanisms, and fueling for the rocket. The GSN was designed to be scalable and robust; our Ground Operations will expand and improve in the future and with that in mind the GSN was designed to easily incorporate new systems with minimal to no reconfiguration.

# GSN Distributed Architecture Overview

The GSN is a distributed system that is connected over a single local network (1). The system is set up as a hierarchy with a central controller, referred to as the "master", located in the C&C. Each component added to the GSN is referred to as a "node" and the nodes collectively as "the swarm". Each node in the swarm communicates directly with the master which then routes information where it needs to go.

## Nodes: Sources, and Sinks

Nodes come in two types: sources and sinks. A Source Node, or just source, is a component that sends data to the Master. The Load Cell, pressure transducers, and RF downlink are all examples of sources because they collect data and send it to the Master. Sink Nodes are components that pull data from the Master. Examples of sinks would be various computer displays, data storage units, and the launch control system. All of these components are sinks because they receive data from the Master. 

Note that not all components are hardware and not all software nodes are physically distinct from the master. The Master has a data storage system on board and, besides redundancy, it does not need to offload data in order to store it. We still refer to this as a sink from an architecture point of view.

## Asynchronous Protocols and Node Failure

In synchronous computing, commands are executed one at a time. A function cannot execute until the one before it finishes. This has some downsides when it comes to servicing requests in a distributed system. In a synchronous model, our Master would have to ask each node for information and wait for a response before moving to the next node. If a node was slow, had a bad connection, or simply failed, this would mean our Master is wasting time trying to communicate with these nodes.

With an [asynchronous](http://stackoverflow.com/questions/16336367/what-is-the-difference-between-synchronous-and-asynchronous-programming-in-node) model the Master does not wait for specific information to be requested or received. The Master will respond to any request as it comes in, one after the other. Incoming requests are queued up and the Master will handle them one after the other. The advantages of this asynchronous model is that if a node fails the Master will not spend time waiting for it to respond. From the Master's point of view it is one less request to handle.

Another benefit of the asynch model is scalability. With the asynch. model additional nodes can be added easily. If they send requests to the Master (assuming they are formatted correctly!) the Master will know how to respond. As our Ground Operations expands the GSN should be able to handle additional nodes without a problem.


***

1 - Most of our launch sites are too remote for reliable access to the internet. All GSN networking is done with hardware that we bring to the launch site.