# Chapter 1: Transport Protocols
-----

| Concept    | Explanation                                                                                                                                                                                  |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **TCP/IP** | It defines how to establish and maintain network communications so that applications can exchange data. In this protocol, data is divided into smaller chunks called packets.                |
| **UDP**    | It is a connectionless protocol wherein it transmits data to the destination without making sure that the destination machine receives the data or not.<br><br>*Example:* Streaming Services |


### Comparison between TCP and UDP
| Comparison Basis    | TCP                                                                                     | UDP                                                                                                                    |
| ------------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Definition**      | Establishes a virtual circuit before transmitting data                                  | Transmits data directly to the destination computer without verifying whether the receiver is ready to receive or not. |
| **Connection Type** | It is a connection-oriented protocol                                                    | Connectionless                                                                                                         |
| **Speed**           | Slow                                                                                    | Fast                                                                                                                   |
| **Reliability**     | Reliable                                                                                | Not                                                                                                                    |
| **Header Size**     | 20 bytes                                                                                | 8 bytes                                                                                                                |
| **Acknowledgement** | It waits for the acknowledgement of data and has the ability to resend the lost packets | It neither takes the acknowledgement nor retransmits the damaged frame.                                                |

# Chapter 2: Application Protocols
---

| Concept                           | Explanation                                                                                                                                                                    |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **HTTP**                          | It is the protocol used to reach webpages. A full HTTP address is expressed as a URL                                                                                           |
| **HTTPS**                         | Is a combination of HTTP with SSL/TLS protocols                                                                                                                                |
| **SSL**                           | Is a standard for securing and safeguarding communications between two systems using encryption.                                                                               |
| **TLS**                           | An upgraded version of SSL that is way more secure.                                                                                                                            |
| **TLS Handshake**                 | Two communicating sides exchange messages to acknowledge each other and verify each other. They establish encryption algorithms that they will use, and agree on session keys. |
| **AWS Certificate Manager (ACM)** | Provisions, manages, and deploys public and private SSL/TLS certificates for use with AWS services and internal connected resource.                                            |
| **SMTP**                          | Transfers email messages between two email servers                                                                                                                             |
| **POP3 and IMAP**                 | Are used by email clients to retrieve email messages from the mail server.                                                                                                     |
| **RDP**                           | Used to access the desktop of a remote MS windows computer. Use port 3389 with clients that are available on different OS.                                                     |
| **SSH**                           | Opens a secure CLII on a remote Linux or Unix Computer.                                                                                                                        |

### Application Protocol Port Numbers
| Application Protocol | Transport Protocol | Port Number |
| -------------------- | ------------------ | ----------- |
| HTTP                 | TCP                | 80          |
| HTTPS                | TCP                | 443         |
| FTP                  | TCP                | 21          |
| SSH                  | TCP                | 22          |
| DNS                  | TCP                | 53          |

# Chapter 3: Management and Support Protocols
---

| Concept                  | Explanation                                                                                                                     |     |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------- | --- |
| **Management Protocols** | Configures and maintains network equipment                                                                                      |     |
| **Support Protocols**    | Facilitate and improve network communications                                                                                   |     |
| **DNS**                  | It is a database for domain names. It translated human-readable domain names to machine-readable IP addresses                   |     |
| **ICMP**                 | Diagnoses network communication issues and generate responses to errors in IP networks.                                         |     |
| **DHCP**                 | Automatically assigns IP addresses, subnet masks, gateways, and other IP parameters to devices that are connected to a network. |     |
| **FTP**                  | It permits the transfer of files from one computer to another                                                                   |     |

### Common Network Utilities
| Network Utilities | Purpose                                                                                                                               |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **ping**          | Tests connectivity. This tool tests whether the remote device is on the network.                                                      |
| **nslookup**      | Queries DNS and its servers. It shows the IP address that are associated with a given domain name.                                    |
| **traceroute**    | Permits users to see the networking path that is used. It is helpful for troubleshooting connectivity problems.                       |
| **telnet**        | Is used for service response. This tool tests whether the service that runs on the remote device is responding to requests.           |
| **hping3**        | Is a command line oriented TCP/IP packet assembler and analyzer that measures end-to-end packet loss and latency over TCP connection. |



