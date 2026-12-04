## Chapter 1: Introduction to Amazon EC2
### I. Introduction to Amazon EC2
#### Amazon EC2
- Provides a virtual machine (EC2 instances) where you can host same kinds of applications that you might run on a traditional on-premises server. 
- Provides secure, resizable compute capacity in the cloud

#### Example uses of EC2 Instances
- Application servers
- Web servers
- Database servers
- Game servers
- Mail servers
- Media servers
- Catalog servers
- File servers
- Computing servers
- Proxy servers

## Chapter 2: Launching an EC2 Instance
### Part 1: Select an AMI
#### Amazon Machine Image (AMI)
- Provides information that is needed to launch an EC2 instance. 
- You must specify a source AMI when you launch an instance. 
- You can use different AMIs to launch different types of instances

#### Components of AMI
- **Root volume** - Contains an OS and everything that was installed in that OS. 
- **Permissions** - Control the AWS accounts that can use the AMI
- **Block Device** Mapping - Specifies the volumes to attach to the instance when it is launched. 

#### Sources of AMIs
- **Quick Start** - An AMI that is pre-build in AWS for launching your instances
- **My AMIs** - These are the AMIs that you created
- **AWS Marketplace** - Offers a digital catalog that lists thousands of software solutions
- **Community AMIs** - Created by people around the world. AWS does not check this, so you use it at your own risk. 

#### AMI Benefits
- **Repeatability**
	- Use an AMI to launch instances repeatedly with efficiency and precision. 

- **Reusability**
	- Instances that are launched from the same AMI are identically configured. 

- **Recoverability**
	- You can create an AMI from a configured instance as a restorable backup
	- You can replace a failed instance by launching a new instance from the same AMI

### Part 2: Select an Instance Type
#### Instance Type
- It helps you choose the following
	- Memory (RAM)
	- Processing power (CPU)
	- Disk space and disk type (storage)
	- Network Performance

#### Instance Type Categories
|Category|Typical Series|Key Differentiator|Typical AWS Application Use Cases|
|---|---|---|---|
|**General Purpose**|**T, M**|Strike a balance between compute, memory, and networking resources.|**Web servers**, code repositories, and development environments.|
|**Compute Optimized**|**C**|High ratio of CPU performance to cost; ideal for compute-bound applications.|**Scientific modeling**, high-performance web servers, dedicated gaming servers, ad server engines, and **batch processing jobs**.|
|**Memory Optimized**|**R, X, Z**|Designed to deliver fast performance for workloads that process large datasets in memory.|**In-memory databases**, distributed web-scale caching layers, and real-time big data analytics.|
|**Storage Optimized**|**I, D, H**|Optimized for workloads requiring high sequential read and write access to very large datasets on local storage.|**NoSQL databases**, transactional databases (OLTP), **data warehousing**, and distributed storage platforms.|
|**Accelerated Computing**|**P, G, F**|Utilize hardware accelerators (GPUs or co-processors) to perform intensive parallel processing tasks.|**Machine learning (ML)** training, computational finance, seismic analysis, speech recognition, and graphics rendering.|

#### Instance Type Use Caes

| Instanace | Description                                                                                                                                              | Use-cases                                                                                                                                                                                                                                                                                           |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| T3        | Provide burstable  performance general-purpose instances that provide a baseline level of CPU performance, with the ability to burst above the baseline. | 1. Websites and web applications<br>2. Development Environments<br>3. Code repositories<br>4. Microservices<br>5. Test and staging environments<br>6. Line-of-business applications                                                                                                                 |
| C5        | Optimized for compute-intensive workloads. They deliver cost-effective high performance at a low price per compute ratio.                                | 1. Scientific modeling<br>2. Batch processing<br>3. Ad serving<br>4. Highly scalable multiplayer gaming<br>5. Video Encoding                                                                                                                                                                        |
| R5        | Optimized for memory-intensive applications                                                                                                              | 1. High-performance databases.<br>2. Data mining and analysis<br>3. In-memory databases<br>4. Distributed web-scale in-memory caches<br>5. Applications that perform real-time processing of unstructured big data<br>6. Apache Hadoop or Apache Spark Clusters<br>7. Other enterprise applications |

#### Instance Type Networking Features
- The network bandwidth (Gbps) varies by instance types
- To maximize networking and bandwidth performance of your instance type, take the following actions:
	- If you have interdependent instances, launch them into a **cluster placement group**
	- Enable enhanced networking
- Enhanced networking types are supported on most instance types
- The following enhanced networking types:
	- **Elastic Network Adapter (ENA)** supports network speeds up to 100 Gbps
	- **Intel 82599 Virtual Function Interface** supports network speeds up to 10 Gbps  

### Part 3: Specify Network Settings
#### Network Settings in EC2
- When you launch an instance in a default VPC, AWS will assign it a public IP address by default.
- When you launch an instance into a nondefault VPC, *the subnet has an attribute that determines whether the instances that are launched into that subnet receive a public IP address from the public IPv4 address pool*
- You can control whether your instance receives a public IP address in two ways. First, *you can modify the public IP addressing attribute of your subnet*. Second, *you can also enable or disable the public IP addressing feature during launch* (which overrides the subnet's public IP addressing attribute).

### Part 4: Attach an IAM role (Optional)
#### Using an IAM in an EC2 instance
- When you use the Amazon EC2 console to launch an instance with an IAM role, you can select a role to associate with the instance. In the console, the list that displays is actually a list of instance profile names.

### Part 5: User Data
#### User data
- When you crate an EC2 instance, you have the option of passing user data to the instance. 
- User data can automate the completion of installations and configurations at instance launch

### Part 6: Storage Options
#### Specify Storage
- Configure the root volume where the guest OS is installed
- Attach additional storage volumes
	- An AMI might already include more than one volume
- For each volume, specify the following:
	- The size of the disk in GB
	- The volume type
		- Different types of SSDs and HDDs are available
	- If the volume will be deleted when the instance is terminated
	- If encryption should be used.

#### Amazon EC2 storage options
**Amazon EBS**
- High-performance durable block storage service that is designed to be used with Amazon EC2.
- It is used for both throughput intensive and transaction intensive workloads.
- You can choose from four different volume types to balance the optimal price and performance.

**Ephemeral Block Storage**
- This storage is located on disks that are physically attached to the host computer.
- Instance Store works well when you must temporarily store information that changes frequently, such ass buffers, caches, scratch data, and other temporary content. 
- If the instance stops, the data that is stored is deleted.

**Amazon EFS**
- Provides a scalable, fully managed elastic Network File System (NFS) for use with AWS Cloud services and on-premises resources. 
- It is built to scale on-demand to petabytes without disrupting applications
- It grows and shrinks automatically as you add and remove files, which reduces the need to provision and and manage capacity to accommodate growth.

**Amazon S3**
- Is an object storage service that offers scalability, data availability, security, and performance.
- You can store and protect any amount of data for a variety of use cases such as the following:
	- Websites
	- Mobile apps
	- Backup and restoration
	- Archiving
	- Enterprise applications
	- IoT devices
	- Big data analytics

### Part 7: Tags
#### Tag
- A label that you can assign to AWS resource
	- It consists of a key and an optional value
- Tagging is how you can attach a metadata to an EC2 instance
- Potential benefits of tagging includes filtering, automation, cost allocation, and access control

### Part 8: Security Group
#### Security Group
- Acts as a virtual firewall that controls network traffic for one or more instances.
- Creates rules that specify the source and which ports that network communications can use.
	- Specify the port number and the protocol
	- Specify the source
- Tied to a specific region and VPC. If you move to a different region or create a new VPC, you will need to set them up again from scratch.
- Security groups act on a network level. If a certain traffic does not match a rule, it will never touch your EC2 instance. 

#### Port Assignments

| Port Number | Port Name                                   | Function                                                                                                                                                                                         |
| ----------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **22**      | **SSH/SFTP (SSH File Transfer Protocol)**   | Allows secure login to Linux EC2 instanced and secure file transfers                                                                                                                             |
| **21**      | **FTP (File Transfer Protocol)**            | Used for basic file transfers and is not encrypted                                                                                                                                               |
| **23**      | **Telnet (Terminal Network)**               | It is a protocol and command-line tool used to communicate with remote computers or devices over a TCP/IP network                                                                                |
| **25**      | **SMTP (Simple Mail Transfer Protocol)**    | Provides the data transportation mechanism for electronic messages to be routed over a TCP/IP network                                                                                            |
| **53**      | **DNS**                                     | Provides a very important service by enabling near-English names to be translated into unique IP address that represents the physical address of the interface of the FTP server over a network. |
| **67 / 68** | **DHCP**                                    | Is a network management tool that automatically assigns IP address and other connections settings like subnet masks and DNS info to devices when they join a network                             |
| **80**      | **HTTP**                                    | Handles standard, unencrypted web traffic.                                                                                                                                                       |
| **110**     | **POP3**                                    | Used by email clients to pull messages from a remote mail server down to a single local device                                                                                                   |
| **143**     | **IMAP (Internet Message Access Protocol)** | It is a standard rule used by email apps to get messages from a mail server                                                                                                                      |
| **443**     | **HTTPS**                                   | Supports encrypted, secure web traffic commonly used by most<br>modern websites.                                                                                                                 |
| **3306**    | **MySQL**                                   | Used to store, organize, and retrieve data                                                                                                                                                       |
| **3389**    | **RDP**                                     | Enables remote desktop access to Windows-based EC2 instances.                                                                                                                                    |


### Part 9: Key Pair
#### Key Pair
- It consists of the following:
	- A public key that AWS stores
	- A private key file that you store
- It provides secure connections to the instance
- **Windows AMI** use the private key to obtain the administrator password that you need to log in to your instance
- **Linux AMI** use the private key to use SSH to securely connect to your instance 

## Chapter 3: EC2 Instance Lifecycle
### EC2 Instance Lifecycle

| Instance States   | Description                                                                                                                                                                                                                                                                                                                                                          |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Pending**       | When an instance is first launched from an AMI, or when you start a stopped instance, it enters the pending state when the instance is booted and deployed to a host computer. The instance type that you specified at launch determines the hardware of the host computer for your instance.                                                                        |
| **Running**       | When the instance is fully booted and ready, it exits the pending state and enters the running state. You can connect over the internet to your running instance.                                                                                                                                                                                                    |
| **Rebooting**     | Instead of invoking a reboot from the instance’s guest OS, AWS recommends you reboot the instance by using the Amazon EC2 console, the AWS CLI, or AWS SDKs. A rebooted instance stays on the same physical host, and it maintains the same public DNS name and public IP address. If the instance has instance store volumes, it retains the data on those volumes. |
| **Shutting down** | This state is an intermediate state between running and terminated.                                                                                                                                                                                                                                                                                                  |
| **Terminated**    | A terminated instance remains in the Amazon EC2 console for some time before the virtual machine is deleted. However, you can’t connect to or recover a terminated instance.                                                                                                                                                                                         |
| **Stopping**      | Instances that are backed by Amazon EBS can be stopped. They enter the stopping state before they attain the fully stopped state.                                                                                                                                                                                                                                    |
| **Stopped**       | A stopped instance doesn’t incur the same cost as a running instance. Starting a stopped instance puts it back into the pending state, which moves the instance to a new host machine.                                                                                                                                                                               |

## Chapter 4: EC2 Pricing Modes
#### EC2 Pricing Models
| Pricing Model                      | Key Characteristics                                                                                                                                 | Contrast Factors                                                                                                                 | Typical Use Cases                                                                                                                        |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **On-Demand**                      | **Pay-as-you-go** with no long-term commitment or upfront payment. Billing is precise, calculated per second or hour.                               | Most flexible but highest hourly rate compared to other models.                                                                  | Short-term, **spiky, or unpredictable workloads**; testing, experimenting, and developing new applications.                              |
| **Reserved Instances (RI)**        | Up to **72-75% discount** in exchange for a **1- or 3-year commitment**. Offers three payment options: All Upfront, Partial Upfront, or No Upfront. | Less flexible than On-Demand; tied to specific instance attributes unless choosing "convertible" RIs.                            | **Steady-state, predictable workloads**; mature applications with consistent usage where budgeting must be predictable.                  |
| **Savings Plans**                  | Similar savings to RIs (up to 72%) based on a **1- or 3-year commitment** to a consistent amount of compute usage per hour.                         | **Greater flexibility** than RIs; applies automatically across EC2, Lambda, and Fargate regardless of region or instance family. | Consistent compute usage across multiple services where architecture might evolve over time.                                             |
| **Spot Instances**                 | Deepest discounts (up to **90% off**) by using unused EC2 capacity.                                                                                 | **Can be interrupted/terminated** by AWS with little notice if the capacity is needed for other customers.                       | **Fault-tolerant, interruptible workloads**; batch processing, CI/CD pipelines, data analysis, and ML model training.                    |
| **Dedicated Hosts**                | Provides a **physical server dedicated entirely to you**. Offers full visibility and control over physical cores and sockets.                       | Most expensive model but allows you to **Bring Your Own License (BYOL)**.                                                        | Regulatory requirements requiring physical isolation or software with **per-core/per-socket licenses** (e.g., Windows/SQL Server).       |
| **Dedicated Instances**            | Instances run on hardware dedicated to a single customer but managed by AWS.                                                                        | Simpler than Dedicated Hosts; charged by the instance but **cannot use server-bound licenses**.                                  | Workloads requiring physical hardware isolation for security or compliance without needing host-level visibility.                        |
| **On-Demand Capacity Reservation** | Reserves compute capacity in a **specific Availability Zone** for any duration.                                                                     | **Guarantees availability** even during peak demand without a long-term commitment.                                              | **Business-critical workloads** during major events (e.g., ecommerce promotions), disaster recovery, or meeting strict uptime compliance |
## Chapter 4: Container Services
### I. Amazon Elastic Container Service (EC2)
#### Amazon ECS
- It makes it easier to run containers on AWS
- It is fully managed and built to scale
- It ties into IAM, VPC, CloudWatch, and load balancers
- EC2 instances are used to directly control underlying infrastructure and OS configuration
- ECS schedules, launches, stops, and monitors your containers automatically to keep things running smoothly

#### Task Definition
- A JSON script that tells ECS what container images to run, how much CPU allocation, and memory to give them, which ports to expose, and what roles or volumes they need
- You can launch these as tasks or long-running services inside ECS clusters

#### Fargate
- You specify you apps requirements
- Figures out the infrastructure part

### II. Amazon Elastic Kubernetes Service (EKS)
#### AWS EKS
- Handles the control plane for you and spreads it across three AZs for better resilience
- If anything fails, EKS quietly replaces it behind the scenes. 
- You get a fully managed, single-tenant Kubernetes endpoint that is 100 % compatible with upstream Kubernetes
- This means you can plug in all your favorite community tools and use the same patterns you’re already familiar with.
- Also ties into key AWS services
- You can route traffic through ELB, manage access with IAM, and set up fine-grained networking for your pods using the AWS Container Network Interface (CNI) plugins and your VPC
- Also offers Auto Mode where it handles networking, storage, patching, and auto-scaling

## Chapter 5: AWS Lambda
### I. AWS Lambda
#### AWS Lambda
- An AWS serverless compute service
- Serverless means you do not have to manage servers. 
- You are billed for exact time that your code runs
- Good choice for projects that need to move fast, stay flexible, and use resources efficiently

#### Real-world Examples where Lambda is used
1. Serverless image processing
2. Automated cron jobs
3. API backends

