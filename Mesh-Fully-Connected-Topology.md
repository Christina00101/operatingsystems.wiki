Redundant communication routes provide fail-safety through the possibility of dynamic path selection.

![Web capture_7-1-2024_20236_learn iu org](https://github.com/Christina00101/operatingsystems/assets/155734132/d7ffe705-507d-454a-809f-0b9ad77b67c7)

 Rather than defining a central node for the topology, all sites are directly interconnected

However, meshed topologies do not always have to be fully connected. Rather than having each user stay connected to all locations, historically, grown topologies may be employed, that take into account the user’s needs in order to improve efficiency.

Size and Extent of Networks

* network on a chip (NoC). This network connects components on the same microchip.
* chip area network (CAN). This network connects microchips directly with each other. One example is the connection between the CPU and main memory. Note that the abbreviation CAN also stands for “controller area network” or “car area network,” both of which refer to an unrelated concept.
* local area network (LAN). This network allows computers installed at the same location to communicate with each other.
* metropolitan area network (MAN). This network connects several LANs over a larger area (e.g., a city).
* wide area network (WAN). This network spans across a wider area (e.g., an entire country) as a developed mesh topology.
* global area network (GAN). This is a worldwide network as formed by submarine communication cables or satellite-based communication.

Advantages:

High Reliability:

Redundant paths ensure high reliability. If one link or node fails, alternative paths are available, minimizing the risk of network disruption.
High Performance:

The dedicated links between nodes can lead to excellent performance, as there is no contention for shared resources.
Scalability:

It is highly scalable. As new nodes need to be added, they can be easily connected to the existing network without affecting the overall topology.
Security:

Security can be enhanced as data can be transmitted directly between source and destination without passing through intermediate nodes.
Data Security and Privacy:

Since each communication link is exclusive to a pair of nodes, the data transmitted between them is private and secure.
----
Disadvantages:
Complexity:

The complexity of cabling and managing a fully connected mesh increases significantly with the number of nodes. This can make the installation and maintenance challenging.
Cost:

The cost of implementation, including cabling and hardware, can be substantial. The number of required connections grows quadratically with the number of nodes, leading to higher costs.
Difficulty in Implementation:

Implementing a fully connected mesh can be challenging, especially as the number of nodes increases. Planning and organizing the connections require careful consideration.
Wasteful Redundancy:

While redundancy can be an advantage, in a fully connected mesh, it might be considered wasteful. Not all nodes may require such extensive redundancy.
Scalability in Terms of Complexity:

While it is scalable in terms of adding more nodes, the overall complexity of the network can become overwhelming, affecting its manageability.
Potential for Bottlenecks:

Despite the direct connections, if there are a large number of nodes trying to communicate simultaneously, it could still lead to potential bottlenecks in certain areas of the network.

------
REMEMBER
The topology of a network describes the basic structure of the cabling.

A hub is essentially a shrunken bus.

A bus in its simple form allows only simplex and half-duplex (possibly combined with multiplexing) as an operating mode.