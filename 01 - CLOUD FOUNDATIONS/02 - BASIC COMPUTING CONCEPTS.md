## Chapter 1: Servers and Data Centers
### SERVERS AND DATA CENTER
#### Server
- A computer that provides data or services to other computers
- Responds to a client computer over a network
- Comparing to a desktop computer: 
	- It can have more memory and CPUs
	- It can have redundant power supplies and network interfaces
	- It has a smaller form factor

#### Data Center
- This is where the server resides
- It hosts all the organization's computer and networking equipment including:
	- Servers
	- Storage devices
	- Networking devices
	- Cooling Equipment
	- Uninterruptible Power Supply (UPS)

#### On-premises vs. Cloud

| On-premises Model                                                                              | Cloud Model                                                           |
| ---------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| You own your data center and host it in a dedicated location                                   | A cloud service provider has a dedicated location for its data center |
| You purchase, install, configure, and manage all of the hardware and software in your facility | Cloud service providers manages the resources of its own facility     |
| You hire people that will manage your data center                                              | Cloud service providers have personnel that will manage its facility  |
| You use your data center resources                                                             | You pay for what you use                                              |

## Chapter 2: Virtual Machines
### VIRTUAL MACHINES IN GENERAL
#### Virtualization 
-  It gives you the ability to create multiple VMs, each with its own OS and apps, on a single physical machine

#### Virtual Machine
- A software-based computer
- Runs on a physical computer called host
- Has its own OS and interacts with the host through hypervisor
- A single host can have multiple VMs

#### Hypervisor
- A software layer that provides access to the physical computer resources to the VMs

#### Benefits of Virtual Machines
1. Cost Saving
2. Efficiency
3. Reusability and Portability

#### Virtual Machines in the Cloud
- Fundamental unit of computing in the cloud
- Benefits: Pay for what you use, scalability
- You can obtain and start new server instances via EC2

## Chapter 3: Software Development Lifecycle 
### SOFTWARE DEVELOPMENT LIFECYCLE
#### SDLC
- Used to produce a software in a disciplined and an organized way

#### Plan
- The goals of the project are identified, along the requirements for implementation
- QA planning happens at this stage

#### Analyze
- Product requirements are documented through software requirement specification

#### Design
- Using SRS, different types of architecture are evaluated for the best use in the project
- Creates design specs that contain functional and UI descriptions
- Design options are reviewed for risk, budget, and time constraints

#### Develop
- The actual writing of the code based on the design specifications

#### Test
- Validation of the software functionality and bug hunting
- Types: Unit test, integration test, security test, performance test

#### Implementation
- AKA Deployment
- The finished product is deployed to a final environment, or the production environment, where users can start to use it. 

#### Maintain
- It must be monitored constantly to ensure correct operation

| Type of Mintenance     | Use Case                           |
| ---------------------- | ---------------------------------- |
| Corrective Maintenance | Defect/Error identified            |
| Adaptive Maintenance   | Changes in application environment |
| Perfective Maintenance | Changes in app requirements        |
| Preventive Maintenance | Prevention of errors               |
