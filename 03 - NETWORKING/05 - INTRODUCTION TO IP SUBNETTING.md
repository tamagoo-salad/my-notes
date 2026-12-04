# Chapter 1: What is an IP Address, and how can you find yours?
---

| Concept        | Explanation                                                                                |
| -------------- | ------------------------------------------------------------------------------------------ |
| **Networking** | This refers to how devices are connected so that they can communicate with each other      |
| **IP Address** | The internet uses this to deliver a packet of information to each address it is routed to. |

# Chapter 2: Subnetting
---

| Concept                               | Explanation                                                                                                                                                                                                                                                                                                                                                                                         |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Subnet**                            | Technique for logically partitioning a single physical network into multiple smaller subnetworks or subnets.<br><br>It is used to conceal network complexity and reduce network traffic by adding subnets without a new network number.                                                                                                                                                             |
| **Why do organizations use subnets?** | 1. Minimize traffic<br>2. Maximize the efficiency of IP addressing<br>3. Reduce network traffic by eliminating collision and broadcast traffic<br>4. Provide the efficient application of network security policies at the interconnection between subnets.<br>5. Facilitate spanning of large geographical distances<br>6. Prevent the allocation of large numbers of unused IP network addresses. |
| **Subnetting with Classes**           | IP subnetting is a method for dividing a single, physical network into smaller<br>subnetworks (subnets). Subnetting in an IPv4 address gives you 32 bits to divide into two parts: a network ID and a host ID.                                                                                                                                                                                      |
| **Network ID**                        | It identifies the network and makes it unique                                                                                                                                                                                                                                                                                                                                                       |
| **Subnet Mask**                       | Defines the range of IP addresses that can be used with a network or a subnet. It also separates an IP address into two parts: *network bits and host bits*                                                                                                                                                                                                                                         |
| **Host ID Range**                     | This range consists of all the IP addresses between the subnet address and the broadcast address. To calculate, take the number of usable host IP address within the subnet minus the first and last.                                                                                                                                                                                               |
| **Number of Usable Host IDs**         | This number depends on the class and prefix of subnet. Depending on the CIDR, it can run between 30 and 254. It is always minus the broadcast ID and the first character of the IP address (minus 2).                                                                                                                                                                                               |
| **Broadcast ID**                      | This IP address is used to target all systems on a specific subnet instead of a single host. It permits traffic to be sent to all devices on a specific subnet rather than a specific host.                                                                                                                                                                                                         |

### Classes that you can or cannot use in a subnet
| Class       | First Octet Value | IPv4 for Network ID Sizes                                          |
| ----------- | ----------------- | ------------------------------------------------------------------ |
| **Class A** | 0-127             | 8                                                                  |
| **Class B** | 128-191           | 16                                                                 |
| **Class C** | 192-223           | 24                                                                 |
| **Class D** | 224-239           | Used for multicast and cannot be used for regular internet traffic |
| **Class E** | 240-255           | Reserved and cannot be used to the public internet                 |

# Chapter 3: Understanding Subnet Masks
---

| Concept                 | Explanation                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Subnet Mask**         | A subnet mask is a 32-bit number created by setting host bits to all 0s and setting network bits to all 1s. In this way, the subnet mask separates the IP address into the network and host addresses.<br><br>The 255 address is always assigned to a broadcast address, and the 0 address is always assigned to a network address. Neither one can be assigned to hosts because they are reserved for these special purposes. |
| **Uses of Subnet Mask** | 1. Determine which hosts are on the local network and which hosts are outside the network. Hosts can talk directly to hosts on the same network, but they must communicate with a router to talk to hosts on external networks.<br>2. Hide network size information for IPv4 addresses<br>3. Are used for special purposes like for multicast addressing and experimentations.                                                 |

# Chapter 4: CIDR Notation
---

| Concept           | Explanation                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **CIDR**          | An IP addressing scheme that improves the allocation of IP addresses. The general rule is that subnets are used at organizational level, but CIDRs are used at the ISP level and higher. <br><br>This scheme adds suffixes and then integrates them directly into the IP address. Using CIDRs, you can create not only subnets but also supernets. In addition, you can use CIDR to subdivide a network into several networks. |
| **CIDR Notation** | CIDR notation is a compressed method of specifying a range of IP addresses. This method determines how many IP addresses are available to you.                                                                                                                                                                                                                                                                                 |

# Activity
---
### Scenario 1: Small consulting company
A consulting company is moving its first application to AWS. The client has been assigned the VPC CIDR block `10.10.0.0/23` and needs:

- One **public subnet** for web servers and load balancers: **100 hosts**
- One **private HR subnet**: **100 hosts**
- One **private Sales subnet**: **100 hosts**

Design three non-overlapping subnets inside the assigned VPC block

| Subnet | Network/CIDR   | Subnet Mask     | Full Range              | Usable AWS Hosts    |
| ------ | -------------- | --------------- | ----------------------- | ------------------- |
| Public | 10.10.0.0/25   | 255.255.255.128 | 10.10.0.0 - 10.10.0.127 | $2^{32-25}-5$ = 123 |
| HR     | 10.10.0.128/25 | 255.255.255.128 | 10.10.0.128-10.10.0.255 | $2^{32-25}-5$ = 123 |
| Sales  | 10.10.1.0/25   | 255.255.255.128 | 10.10.1.0 - 10.10.1.127 | $2^{32-25}-5$ = 123 |
The unused range is `10.10.1.128` – `10.10.1.255`

---
### Scenario 2: Online retail company
An online retailer has been assigned the VPC CIDR block `10.20.0.0/22`. The client needs:

- One **public web subnet**: **200 hosts**
- One **private application subnet**: **120 hosts**
- One **private database subnet**: **50 hosts**
- One **private management subnet**: **20 hosts**

Design four non-overlapping subnets and state how much address space remains unallocated.

| Subnet                             | Network/CIDR   | Subnet Mask     | Full Range                | Usable AWS Hosts    |
| ---------------------------------- | -------------- | --------------- | ------------------------- | ------------------- |
| Public                             | 10.20.0.0/24   | 255.255.255.0   | 10.20.0.0-10.20.0.255     | $2^{32-24}-5$ = 251 |
| Private Application Subnet         | 10.20.1.0/25   | 255.255.255.128 | 10.20.1.0-10.20.1.127     | $2^{32-25}-5$ = 123 |
| Private Database Management Subnet | 10.20.1.128/26 | 255.255.255.192 | 10.20.1.128 - 10.20.1.191 | $2^{32-26}-5$ = 59  |
| Private Management Subnet          | 10.20.1.192/27 | 255.255.255.224 | 10.20.1.192-10.20.1.223   | $2^{32-27}-5$ =27   |
The unallocated ranges are `10.20.1.224` – `10.20.1.255` and `10.20.2.0` – `10.20.3.255`, for a total of 544 addresses.

---

### Scenario 3: Regional office network
A company is building an AWS network for a regional office. The assigned VPC CIDR block is `172.16.0.0/22`. The client needs:

- One **private Operations subnet**: **300 hosts**
- One **private Finance subnet**: **120 hosts**
- One **private HR subnet**: **60 hosts**
- One **public services subnet**: **25 hosts**
- One **private monitoring subnet**: **10 hosts**

Design five non-overlapping subnets. Allocate them from the beginning of the VPC address range, largest to smallest.

| Subnet             | Network/CIDR    | Subnet Mask     | Full Range                | Usable AWS Hosts |
| ------------------ | --------------- | --------------- | ------------------------- | ---------------- |
| Private Operations | 172.16.0.0/23   | 255.255.254.0   | 172.16.0.0 -172.16.1.255  | 507              |
| Private Finance    | 172.16.2.0/25   | 255.255.255.128 | 172.16.2.0 - 172.16.2.127 | 123              |
| Private HR         | 172.16.2.128/25 | 255.255.255.128 | 172.16.2.128-172.16.2.255 | 123              |
| Public Services    | 172.16.3.0/27   | 255.255.255.192 | 172.16.3.0 - 172.16.3.31  | 27               |
| Private Monitoring | 172.16.3.32/28  | 255.255.255.240 | 172.16.3.32-172.16.3.47   | 11               |
The unused range is `172.16.3.48` – `172.16.3.255`.


To compute for the unused range: $[2^{32-k}-5n]-m$
where:
k = CIDR 
n = Number of subnets



