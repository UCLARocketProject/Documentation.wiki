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

## Data Transmission Protocols

Data is transmitted using POST and GET requests with the information formatted as JSON. Sources send POST requests to the Master and receive nothing in return. Sinks send GET requests to the Master and receive JSON in return.

### POST Request Format

    {
      "id": node_id,
      "data": data,
      "timestamp": ts,
      "verification": verification
    }

node_id is a unique identifier for a particular node. data can be any type. Verification is a key that is added to insure the authenticity of the node.

### GET Request format

    {
      "id": node_id,
      "field": field,
      "verification": verification
    }

### GET Response format

    {
      "id": node_id, //Usually the Master
      "field": field,
      "data": data,
      "verification": verification
    }

To calculate verification the data is appended to the node_id and then XOR'ed with a secret key. The resulting bytes are hashed and sent as the verification. The receiver will take the node_id and data and compute the XOR and hash again. If it matches the verification then this JSON object is valid and came from a trusted node. Otherwise this packet is either corrupt or malicious.

Verification is not always critical. Is verification is set to 0 then the check is skipped. Some devices might be too small or low-level to easily compute a hash. Launch-critical systems should always come with verification checks.

## Network Security and Encryption

The data we transmit over the network isn't secret and does not need to be encrypted. We do need to be able to verify if a packet was sent from a node that belongs to our swarm to prevent someone from spoofing a node and attempting to cause havoc. Additionally, some nodes are "Secure Nodes" and have additional protection to prevent accidents. Secure Nodes are generally nodes that have control over launch systems, fueling, venting. The ignition node is a Secure Sink Node and requires additional authentication with the Master during communication to prevent accidents.

More on security later.

### Disclaimer

Even though we will probably never have anyone try to hack our system, network security is important because we are dealing with rockets. The GSN is built to be as secure as possible for the sake of safety, learning, and professionalism. We need to be able to verify if the node truly belongs to our swarm or if it is someone pretending to be a node in an attempt to do harm. 

# Distributed Network Topology and Data Redundancy

The network topology of a distributed system refers to how all the devices in the system connect to each other. The GSN uses a "Top Down" approach. The Master is our "root" and all nodes in the swarm are branches that connect directly to it. Nodes cannot communicate with other nodes. The benefit of this is that if a node fails it will not propagate failures into other nodes. The downside is that the root is a single point of failure.

## Root Failure, Health Monitoring, and Handovers

With a top down topology we have our Master as our single point of failure. The Master is physically located in the C&C but for the sake of redundancy there is a secondary computer in the C&C that can take over in case of a Master failure. The secondary computer acts as a sink node and the Master will frequently and periodically send a "heartbeat" to the secondary to signify that it is still operating. If the backup does not receive a heartbeat for more than a few periods it will assume that there has been a Root Failure and it will take over as Master. This handover should be transparent to the nodes in the system; they should not see a difference between the Master and the Backup Master.

### Redundant Data Storage

The Master has on board storage that it uses to save all data that is routed through it but there is also a sink in the swarm that data is stored in. In case of a catastrophic root failure the data will still be stored in the storage sink.

# GSN Technologies and Networking Layers

The GSN multiple different technologies. The Master is a web server build using Node.js (2) with Express, Angular.js, and MongoDB. The display modules are written in HTML, WebGL/OpenCL, and Javascript. The nodes are build with embedded C, Python, and can be any language that supports HTTP requests (all of them!). You don't need to learn every technology, but you can if you want to! Others on the team will probably specialize in certain aspects of software and work together to expand the GSN.

## Technologies in Use

Note that this list may be incomplete.

* Node.js, MongoDB, Express - Used as the server backbone for the Master

* Angular.js, JavaScript, WebGL - Used in the display code and front end.

* HTML, CSS, etc. - Front end code and web displays.

* C - Used to program the embedded systems and microcontrollers. Predominantly in Layer 2.

* Python - Used to program Layer 2 nodes. A microcontroller usually only runs C, but a Raspberry Pi can run anything, including Python.

## Network Layers

### Layer 4

Layer 4 is the highest layer in the GSN stack and is comprised solely of the Master node. Layer 4 communicates with swarm nodes through Layer 3 via HTTP requests with JSON formatting. Data is received by the Master as POST requests and asked for by sink nodes as GET requests.

### Layer 3

Layer 3 is the networking layer. Networking hardware goes here. This should be expanded as we design the networking layer in more depth.

### Layer 2

Layer 2 is where the swarm nodes live. Any embedded hardware falls into the Layer. Layer 2 sources communicates closely with Layer 1 to access data being received from any sensors. A Raspberry Pi with an ADC would be considered a Layer 2 device. The pressure transducer that the node is reading is considered Layer 1. The embedded hardware governing ignition control is a Layer 2 device, while the explosive charges would be the Layer 1.

With software nodes the distinction between Layers 1 and 2 is slightly nuanced. In a display sink node the code that requests data from the Master would be considered Layer 2, while the actual display code would be Layer 1. Note that while, from a GSN perspective, Layer 2 is higher than Layer 1 in the hierarchy, the Layer 2 software might be networking drivers and GSN protocols in Java, while the Layer 1 software is in JavaScript. If you are not a software developer this isn't important, but from a development perspective this seems backwards.

### Layer 1

Layer 1 is lowest level of the system. It lies beneath each node in the swarm and refers to the beginning, or end, of the data flow in our system. A load cell "generates" data, thus it is Layer 1. A display module "consumes" data, thus it is Layer 1.

Layers 1 and 2 are very closely related. A single node usually, if not always, refers to both the Layer 2 and Layer 1 components.

***

1 - Most of our launch sites are too remote for reliable access to the internet. All GSN networking is done with hardware that we bring to the launch site.

2 - Node.js has no significance to the term "node" in our system. It's a coincidence.