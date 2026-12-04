# Chapter 1: What is IP?
### I. Internet Protocol
#### IP
- Establishes the rules for **relaying and routing data on the internet**
- Uses IP addresses to identify devices
- Uses port numbers to identify endpoints 
- Supports subnetting to subdivide a network

# Chapter 2: IP Address
### I. IP Addresses
#### IP Addresses
- Uniquely identifies a device on a network
- Each device on a network has an IP address that identifies a host and a network and used for location addressing
- Works at Layer 3 of the OSI layer
- RFC 1918 provides a guide to private address space

#### Static IP
- When an assigned IP address does not change

#### Dynamic IP
- When an assigned IP address can change

#### Public IP
- Can be accessed over the internet

#### Private IP
- Cannot be accessed over the internet

#### Issues that can happen with IP addresses
- Latency
- Unresponsive server
- Dynamic assigned IP addresses that should be statically assigned. 

### II. Network Layer
#### Layer 3 of the OSI
- Translates logical network address into MAC address
- Determines how to deliver the message
- Determines how to break down the message if it is too large
- Other protocols that belong in this layer: *Layer address and its information, routing protocols*

### III. Private and Public IP Addresses
#### RFC 1918 ranges
- 10.0.0.0 - 10.255.255.255 
- 172.16.0.0 - 172.31.255.255
- 192.168.0.0 - 192.168.255.255

**Notes**
- 10.0.0.0 can be accessed within a logically isolated network
- 54.239.28.85 is for amazon.com

### IV. IPv4 and IPv6
#### IPv4 address
- Consists of four numbers from 0-255 separated by a period, which is also known as dotted quad
- Identifies the network and device on the network
- 32-bit number
- The network portion of the IP address is the number assigned to your network
- The host portion of the IP address is the number you assign to each host

#### IPv6 Address
- Extends the range of IPv4 addresses by a factor of 1028
- Uses hexadecimal number and separated by colons
- Handles packets more efficiently
- Improves performance
- The numbers identify both the network and the device on the network
- Provides an estimation of 340 trillion addresses

### V. Dynamic and Static Address
#### Dynamic
- Has an assigned IP address that can change
- Useful for devices that leave and come back to a network

#### Static
- Cannot change
- Useful for devices that are connected too often like printers

#### In EC2 Instances
- Use EIP (Elastic IP) for servers that you want to have a static IP address

### VI. Special Purpose IP Addresses
#### Special Purpose IP Addresses
- The default router address is typically the second address, for example in the range of 10.0.0.0 - 10.255.255.255, 10.0.0.1 is the default router address
	- It is also known as the gateway address
	- It is the IP address of the network

- The broadcast address is the 10.255.255.255
	- Used to transmit messages to all devices that are connected to a network
	- If a message is sent to broadcast address, then all nodes on the network can receive it. 


# Chapter 3: Port Numbers
### I. Introduction
#### Port Numbers
- Allows a device in a network to further identify the other devices or applications that communicate with it
- AKA endpoint

| Port  | Protocol | Name                  | Category      | Use case                                                                                               |
| ----- | -------- | --------------------- | ------------- | ------------------------------------------------------------------------------------------------------ |
| 20    | TCP      | FTP Data              | File transfer | Transfers actual file data during an active FTP session.                                               |
| 21    | TCP      | FTP Control           | File transfer | Controls FTP sessions, handles login and file commands.                                                |
| 22    | TCP      | SSH                   | Remote access | Secure remote login and encrypted command-line access to servers.                                      |
| 23    | TCP      | Telnet                | Remote access | Unencrypted remote terminal access. Obsolete and insecure, replaced by SSH.                            |
| 25    | TCP      | SMTP                  | Mail          | Sends outgoing email between mail servers.                                                             |
| 53    | Both     | DNS                   | Networking    | Resolves domain names to IP addresses. Every internet request uses this.                               |
| 67    | UDP      | DHCP Server           | Networking    | Assigns IP addresses automatically to devices on a network.                                            |
| 68    | UDP      | DHCP Client           | Networking    | Client side of DHCP, receives IP configuration from the DHCP server.                                   |
| 69    | UDP      | TFTP                  | File transfer | Trivial File Transfer Protocol. Simple file transfer with no authentication, used for network booting. |
| 80    | TCP      | HTTP                  | Web           | Standard unencrypted web traffic. All regular website requests use this port.                          |
| 88    | Both     | Kerberos              | Security      | Network authentication protocol used in Windows Active Directory environments.                         |
| 110   | TCP      | POP3                  | Mail          | Downloads email from a server to a local client. Does not sync back.                                   |
| 119   | TCP      | NNTP                  | Messaging     | Network News Transfer Protocol for Usenet newsgroup discussions.                                       |
| 123   | UDP      | NTP                   | Networking    | Synchronizes clocks across all devices on a network to a reliable time source.                         |
| 135   | TCP      | RPC                   | Networking    | Microsoft Remote Procedure Call for distributed service communication.                                 |
| 137   | UDP      | NetBIOS Name          | Networking    | Resolves NetBIOS names to IP addresses on Windows networks.                                            |
| 138   | UDP      | NetBIOS Datagram      | Networking    | Connectionless communication between Windows machines for file sharing.                                |
| 139   | TCP      | NetBIOS Session       | Networking    | Session-based Windows file and printer sharing over a network.                                         |
| 143   | TCP      | IMAP                  | Mail          | Reads email directly from the server with full sync. The modern email standard.                        |
| 161   | UDP      | SNMP                  | Networking    | Monitors and manages network devices like routers, switches, and servers.                              |
| 162   | UDP      | SNMP Trap             | Networking    | Sends unsolicited alerts from network devices to a management system.                                  |
| 179   | TCP      | BGP                   | Networking    | Border Gateway Protocol routes traffic between internet service providers.                             |
| 194   | TCP      | IRC                   | Messaging     | Internet Relay Chat for real-time text messaging in channels.                                          |
| 389   | TCP      | LDAP                  | Security      | Queries directory services for user authentication and authorization.                                  |
| 443   | TCP      | HTTPS                 | Web           | Encrypted web traffic using SSL or TLS. All secure websites use this.                                  |
| 445   | TCP      | SMB                   | File transfer | Windows file and printer sharing over a network. Also used by Active Directory.                        |
| 465   | TCP      | SMTPS                 | Mail          | Encrypted SMTP for sending email securely using SSL.                                                   |
| 500   | UDP      | IKE / IPSec           | Security      | Internet Key Exchange for establishing VPN tunnels securely.                                           |
| 514   | UDP      | Syslog                | Networking    | Sends system log messages from devices to a central log server.                                        |
| 515   | TCP      | LPD                   | Networking    | Line Printer Daemon, handles print jobs sent over a network.                                           |
| 520   | UDP      | RIP                   | Networking    | Routing Information Protocol for sharing routing tables between routers.                               |
| 587   | TCP      | SMTP Submission       | Mail          | Submits outgoing email from a client to a mail server with authentication.                             |
| 636   | TCP      | LDAPS                 | Security      | Encrypted LDAP using SSL for secure directory service queries.                                         |
| 993   | TCP      | IMAPS                 | Mail          | Encrypted IMAP using SSL for secure email retrieval and sync.                                          |
| 995   | TCP      | POP3S                 | Mail          | Encrypted POP3 using SSL for secure email downloading.                                                 |
| 1080  | TCP      | SOCKS Proxy           | Networking    | Routes network traffic through a proxy server for anonymity or access control.                         |
| 1194  | UDP      | OpenVPN               | Security      | Open source VPN protocol for secure encrypted network tunnels.                                         |
| 1433  | TCP      | MS SQL Server         | Databases     | Microsoft SQL Server database connections and queries.                                                 |
| 1434  | UDP      | MS SQL Monitor        | Databases     | SQL Server Browser service that locates named SQL Server instances.                                    |
| 1521  | TCP      | Oracle DB             | Databases     | Oracle Database listener for incoming client database connections.                                     |
| 1723  | TCP      | PPTP                  | Security      | Point-to-Point Tunneling Protocol for VPN connections. Now considered insecure.                        |
| 2049  | Both     | NFS                   | File transfer | Network File System for mounting remote directories as local file systems.                             |
| 2181  | TCP      | Zookeeper             | Databases     | Apache Zookeeper coordination service used by Kafka and Hadoop clusters.                               |
| 3000  | TCP      | Dev Server            | Web           | Common default port for local development servers like Node.js and React.                              |
| 3306  | TCP      | MySQL                 | Databases     | MySQL and MariaDB database connections used by most web applications.                                  |
| 3389  | TCP      | RDP                   | Remote access | Microsoft Remote Desktop Protocol for graphical remote access to Windows machines.                     |
| 4444  | TCP      | Metasploit            | Security      | Default listener port for Metasploit reverse shell connections in pentesting.                          |
| 5000  | TCP      | Flask Dev             | Web           | Default port for Flask Python web applications in development mode.                                    |
| 5432  | TCP      | PostgreSQL            | Databases     | PostgreSQL relational database connections widely used in data engineering.                            |
| 5601  | TCP      | Kibana                | Web           | Kibana web UI for visualizing data stored in Elasticsearch.                                            |
| 5672  | TCP      | RabbitMQ              | Messaging     | AMQP message broker protocol for RabbitMQ queues and exchanges.                                        |
| 5900  | TCP      | VNC                   | Remote access | Virtual Network Computing for graphical remote desktop access.                                         |
| 6379  | TCP      | Redis                 | Databases     | Redis in-memory data store used for caching, sessions, and queues.                                     |
| 6443  | TCP      | Kubernetes API        | Networking    | Kubernetes API server endpoint for kubectl and control plane communication.                            |
| 8080  | TCP      | HTTP Alt              | Web           | Alternate HTTP port commonly used by web proxies, Tomcat, and Jenkins.                                 |
| 8443  | TCP      | HTTPS Alt             | Web           | Alternate HTTPS port used by many web application servers and admin panels.                            |
| 8888  | TCP      | Jupyter Notebook      | Web           | Default port for Jupyter Notebook and JupyterLab for data science work.                                |
| 9000  | TCP      | PHP-FPM / Sonar       | Web           | PHP FastCGI Process Manager and SonarQube code quality analysis server.                                |
| 9092  | TCP      | Apache Kafka          | Messaging     | Kafka broker port for publishing and consuming real-time data streams.                                 |
| 9200  | TCP      | Elasticsearch         | Databases     | Elasticsearch REST API for indexing and searching large datasets.                                      |
| 9300  | TCP      | Elasticsearch Cluster | Databases     | Internal Elasticsearch node-to-node communication in a cluster.                                        |
| 27017 | TCP      | MongoDB               | Databases     | MongoDB NoSQL database connections for document-based data storage.                                    |
| 50070 | TCP      | Hadoop NameNode       | Databases     | Hadoop HDFS NameNode web UI for managing distributed file system metadata.                             |