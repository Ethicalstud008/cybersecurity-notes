# Network Topologies

## Core Concept:
Topology is a structure of network which tells us how the devices are connected with each other and how they communicate with each other through these network connections
It is broadly divided into two types:
1. Physical Topology
2. Logical topology
Also topology is divided such as :
1. Bus Topology
2. Star Topology
3. Ring Topology
4. Mesh Topology
5. Tree Topology
6. Hybrid Topology

##PHYSICAL TOPOLOGY:
It describes how devices are connected to each other with wires and cables physically.

##LOGICAL TOPOLOGY:
It describes how actual data travels inside the network.

## BUS TOPOLOGY:
In this type of topology, all devices are mainly connected to the network via a single/common communication line.

## STAR TOPOLOGY:
In this type of topology, all devices are connected to a single central point with each having its own communication line which reduces risk of failure.
If any one line is broken  only that device loses its communication with the network while rest of the devices will still communicate.
Example: Ethernet

## RING TOPOLOGY:
In this type of topology, all devices are connected in a loop.
A single data needs to travel through multiple devices to reach its destination which increases communication time gap.

## MESH TOPOLOGY:
In this type of topology, all devices are connected in loop as well as interconnected with each other which improves redundancy and reliability.
It reduces the risk of losing communication with a device
It is still very expensive and complex in terms of network management as it really looks like a mesh.

## TREE TOPOLOGY:
In this type of topology, all devices are connected in form of branches with multiple layering as levels.
It is useful for larger organizations or networks as it helps in arrangement as sections or levels.

## HYBRID TOPOLOGY:
In this type of topology, all devices are connected in different types of topologies altogether which is mostly used in real life networking.
It is most preferred as different topology are made with different requirement.

## Security Relevance:
BUS: Whole communication can collapse if the main communication line is damaged or if it has any serious problem
STAR: Still vulnerable if the central switch/connection device fails to communicate 
      The devices can be affected if the main connection point is vulnerable or the devices are not connected to a secure central connection point
RING: If one of the connected device is broken then the whole network collapses.
      Due to data circulation in loop it increases the risky of data leak via go through devices if their security is weak.
TREE: If any vulnerabilities are found in higher hierarchy it can affect the lower connected devices in its hierarchy.

## Cybersecurity Relevance:
Topology helps in understanding the flow of data in a system, it also helps in analyzing the traffic of the network which helps in identifying access points to the network.
It helps in securing or strengthening those weakly secured access points from attacks.
