# Chapter 1: Types of Computer Networks
### I. Local-area Network (LAN) and Wide Area Network (WAN)

#### LAN
- Connects devices in a limited geographical area, such as floor, building, or campus
- Standard for connecting devices
- Usually have a high data  transfer rate
- Wireless technology is also commonly used for a LAN

#### WAN
- Connects devices in a large geographical area, such as multiple cities or countries
- WANS are used to connect LANs
- The internet is considered to be the largest WAN

# Chapter 2: Network Technologies
### I. Network Topologies
#### Topology
- A pattern (or diagram) that shows how nodes connect to each other
- Computer networks use different topologies to share information

#### Physical Topology
- Refers to the physical layout of wires in the network

#### Logical Topology
- Refers to how data moves through the network

### II. Physical Topology
#### Bus Topology
- Positions all the devices on a network along a single cable
- They run a single direction from one end of the other network to other
- AKA line topology or backbone topology
- Simple to configure
- Works in a half-duplex manner to avoid collisions

#### Star Topology
- Every node in the network is connected directly to one *central switch* using TP or fiber-optic cables

#### Mesh Topology
- Nodes are interconnected: It can be full mesh or partial mesh
	- **Full Mesh** provides full redundancy for the network. It is commonly found in WAN

#### Hybrid Topology
- Combines different topology structures
- Found in large organizations where separate departments have personalized network topologies to accommodate their network usage and other requirements
- *Star-Bus* is the most common

### III. Logical Topology
#### Amazon VPC
- An example of logical topology
- Allows you to launch AWS resources that you define
- Looks and works just like a normal network within a data center with the benefits of using AWS services for scalability. 

| Traditional Topology | AWS Service             | Description                                                                                                                                                                                                |
| -------------------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Isolated Network     | Amazon VPC              | Closely resembles the function of a VPC. Within an Amazon VPC, you can launch multiple AWS services and capabilities that are needed to create a working, scalable network.                                |
| Network Segment      | Subnet                  | Separates a network between offices or buildings. AWS uses subnets in every architecture. Every node (EC2 instance) belongs to a subnet                                                                    |
| Firewall             | Security Group and NACL | Firewall block traffic based on a set of rules. AWS has security groups that block traffic at the node and NACLs that block traffic at the subnet level. These also block traffic based on a set of rules. |
| Server               | EC2 Instance            | You can use EC2 to launch an array of servers                                                                                                                                                              |

#### VPC Topology
- A virtual network that allows you to launch AWS resources that you define

# Chapter 3: Comparing LAN/WAN and Amazon VPC
### I. LAN vs VPC
#### Comparison between a LAN and a VPC

| LAN              | VPC                                               |
| ---------------- | ------------------------------------------------- |
| Nodes            | Instances                                         |
| Switch or Subnet | Public and Private Subnetts                       |
| Router           | The table that states the destination and traffic |

### II. WAN vs VPC
#### Comparison between a WAN and a VPC
- **VPC Peering** enables traffic to be routed privately between the two VPCs

# Chapter 4: Network Management Models
### I. Introduction
#### Network Management
- Representation of how data is managed, and how applications are hosted in a network.
- *Common Models:* Client-to-Server, Peer-to-Peer

### II. Client-server Model
#### Client-Server Model
- The data management and application hosting are centralized at the server, and distributed to clients
- If the server goes down, no client can access the network until the server is restored
- *Example:* File server and desktop clients, Print server and desktop clients

#### Peer-to-Peer
- Each node has its own data and applications and is responsible for its own management and security
- Is distributed architecture that shares task or workloads among peers
- Peers are equally privileged participants in this architecture

# Chapter 5: Network Protocols
### I. Introduction
#### Network Protocol
- Defines the rules for formatting and transmitting data between devices on a network
- Operates at Layer 3 and Layer 4 of the OSI model
- It can be: Connection-oriented or Connectionless

#### Connection-Oriented
- Establishes a connection
- Waits for a response
- It creates a session between the sender and the receiver
- It uses synchronous communication
- It checks if the message is received or not. If the message is received, a session is established. If not, it sends the message again.

#### Connectionless Protocol
- Sends a message from one point to other, without ensuring that the destination is available and ready to receive the data
- Does not require a session between the sender and the receiver
- Asynchronous communication
- Little overhead because it doesn't care if there is a session established

### II. Network Protocols
#### Examples of Network Protocols

| Network Protocols | Characteristic                                     | Purpose                                                         |
| ----------------- | -------------------------------------------------- | --------------------------------------------------------------- |
| IP                |                                                    | Establishes rules for relaying and routing data in the internet |
| TCP               | Connection oriented, Reliable, ordered             | Delivery of bitstreams over an IP network                       |
| TCP/IP            |                                                    | Implements the set of protocols that the internet runs on       |
| UDP               | Connectionless, simple, unreliable, lower overhead | Delivery of data over an IP network                             |

#### TCP
- Great for transferring important files since there is a guarantee of connection
- Uses TCP handshake: SYN, SYN/ACK, ACK
- There is also a process where it gracefully closes the communication between sender and receiver
	- Finish (FIN)
	- Finish/Acknowledge (FIN/ACK)
	- Acknowledge (ACK)
- There are also something called reset (RST) flags when a connection closes abruptly and causes an error


