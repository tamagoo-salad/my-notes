## Chapter 1: What is Internet
### I. What is internet and The Internet
#### internet
- Also known as internetwork
- Connection of more than one network
- These networks are linked together by an internetworking device to provide communication between the networks

#### The Internet
- Largest internet in the world

## Chapter 2:  What is Computer Networking
### I. Computer Networking
#### Computer network
- A collection of computing devices that are logically connected together to communicate and share resources. 
- It has a node
- *Node* is like a computer, router, switches, modems, and printers, which are connected through links that follow rules to send and receive data
- It has a *host*, that is a node with a unique function. Other devices connect to nodes so they can access data or other services. 

#### Elements of a Computer Network

| Components         | Functionality                                                                        |
| ------------------ | ------------------------------------------------------------------------------------ |
| **Computer**       | Is a typical node on a network. On the network, it can be either a client or server. |
| **NIC**            | Connects a computer to a network                                                     |
| **Network Cables** | It connects nodes on the network                                                     |
| **Switch**         | Connects multiple devices on a network                                               |
| **Router**         | Connects multiple switches on a network                                              |

## Chapter 3: Data and the OSI Model
### I. Data
#### Data
- It can be bits or bytes, which equal to the value of zero or one
- There are many types of data
	- Character
	- Text
	- Number
	- Media

### II. The OSI Model
#### The OSI Model
- Is a standard for how computers can share information over a network 

#### Data Transfer Process
1. **It starts from the source computer** - The source computer sends the data to the target computer. As the data leaves the source computer, it processed and transformed by different functions of the OSI layer. It moves from *Layer 7  to Layer 1*. During the transmission of data, it can also be encrypted, and additional transmission-related information, which are called headers are added to it.
2. **The data travels to the Application Layer**- Provides interface that enables applications to access the network services
3. **Next is the presentation layer** - This layer ensures that the data is in a usable format and handles encryption and decryption
4. **The data moves to the session layer** - This layer maintains the distinction between the data of separate applications
5. **Next is the transport layer** - This establishes a *logical connection* between the source and destination. It also specifies the transmission protocol to use, such as TCP
6. **The network layer**- Decides which physical path the data will take.
7. **The data link layer**- Defines the format of the data on the network
8. **Physical layer** - Transmits the bitstream over the physical network
9. After the data has been transformed through the OSI layer, it is in a package format that is ready to be transmitted over the physical network.
10. Once the target computer receives the data package, it unpacks the data through the OSI layer, bit in reverse format (**Data reception**)

#### OSI Layer for Dummies

| Layer | Layer Name         | Data Unit | Data Transfer | Functionality                                                                                                                                                       | Networking Devices                         |
| ----- | ------------------ | --------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| 1     | Physical Layer     | Bits      |               | Responsible for mechanical, electrical, functional, and procedural mechanism required for the transmission of data.                                                 | Repeater, Hub, Gateway/Protocol Converter  |
| 2     | Datalink Layer     | Frames    | node-to-node  | Frames are associated with MAC address. This layer is responsible for the manner in which a device gains access to the medium specified in the physical layer.      | Switch, Bridge, Gateway/Protocol Converter |
| 3     | Network Layer      | Packets   |               | Responsible for the physical routing of data.                                                                                                                       | Router, Gateway/Protocol Converter         |
| 4     | Transport Layer    | Segments  | end-to-end    | Ensures that the transfer of information occurs correctly once a route is establish through a network.                                                              | Gateway/Protocol Converter                 |
| 5     | Session Layer      |           | host-to-host  | Responsible for establishing and terminating data streams between network nodes                                                                                     | Gateway/Protocol Converter                 |
| 6     | Presentation Layer |           |               | Responsible for the isolating the application layer's data format from the layers in the OSI model. Provides data transformation, formatting, and syntax conversion | Gateway/Protocol Converter                 |
| 7     | Application Layer  |           |               | Provides support services for the end user and application tasks.                                                                                                   | Gateway/Protocol Converter                 |

## Chapter 4: Networking Components
### I. Networking Components
#### Client
- Connects to the server over a network
- Accesses the data or service that is managed by another computer hardware device
- Can also be a software on the accessing device.

#### Server
- Provides response to a request from a client computer over a network
- Examples: *Web server, Database server, File server, Mail server, Print server*

#### NIC
- Connects a computer to a computer network
- Can be wired or wireless
- Sometimes referred to as network adapter
- Has its own MAC address, unique physical identifier to each device. 
- MAC address is assigned by the manufacturer. It is used to identify the sender and receiver of data

#### Switch
- Connects all nodes of a network together
- Every hardwired device in the network uses a network adapter or NIC to connect directly to a port on the hub or switch through a single cable.
- It’s a device that transmits data to only the receiving device using the MAC address. 
- This device operates at layer 2 of the OSI.
- AKA multiport hub

#### Router
- Connects multiple network segments in one network
- It connects multiple switches and their respective networks to form a larger network (that is, it acts as a switch between networks)
- It can also filter the data that goes through it, which enables data to be routed differently
- Operates at Layer 2 and Layer 3

#### Modulator-Demodulator (Modem)
- Connects your home devices to the internet from the ISP
