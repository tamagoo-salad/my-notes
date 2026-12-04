#### Container
- A container is an application and its dependencies, which can be run in resource-isolated processes.
- Isolated, but share an OS and, where appropriate, bins/libraries

#### Benefits of Containers
| Benefits                      | Explanation                                                                                                                                                                                                                                                                                                                                                                                  |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Environmental Consistency** | - Application's code, configurations, and dependencies are packaged into a single object.<br>- Containers serve as a building block that can be deployed on any compute resource regardless of software, OS, or hardware configurations.                                                                                                                                                     |
| **Process isolation**         | - They have no shared dependencies or incompatibilities because each container is isolated from the other.<br>- Whatever you package as a container locally will deploy and run the same way whether in testing or production<br>- Process isolation provides operational efficiency                                                                                                         |
| **Operational efficiency**    | - You can specify the exact amount of memory, disk space, and CPU that a container will use on an instance.<br>- Containers boot quickly, and because of the reduced footprint, ,you can create and end applications or tasks that are encapsulated in a container.                                                                                                                          |
| **Developer productivity**    | - Removes cross dependencies and conflicts<br>- Each application component can be broken into different containers that run a different microservice<br>- Containers are isolated from each other, so you do not have to worry about synchronizing libraries or dependencies for each service<br>- Developers can independently upgrade each service because the libraries have no conflicts |
| **Version control**           | - Docker container images have a manifest file that gives you the ability to:<br>    - Maintain and track versions of a container<br>	- Inspect differences between versions<br>	- Roll back to previous versions                                                                                                                                                                            |

#### Docker
- An application platform used to create, manage, and run containers
- Packages software into containers
- Containers hold everything that the software needs to run.

#### Benefits of Docker
- Microservices architecture
- Stateless
- Portable
- Single, immutable artifact
- Reliable deployments

#### Components of Docker
| Components      | Explanation                                  |
| --------------- | -------------------------------------------- |
| **Docker File** | The blueprint used to build a Docker image   |
| **Image**       | A file for Docker containers at runtime      |
| **Registry**    | The version control system for Docker images |
| **Container**   | A runnable instance of an image              |
| **Host**        | A machine that runs, or hosts containers     |

#### Container Services on AWS
| Container Services | Description                                                                                                                                                                                                                               | AWS Services |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| **Image Registry** | Stores container images                                                                                                                                                                                                                   | ECR          |
| **Management**     | Deployment, scheduling, and scaling of containerized applications. ECS provisions new application container instances and compute resources. EKS  is used to deploy, manage, and scale containerized applications using Kubernetes on AWS | ECS, EKS     |
| **Hosting**        | Hosting is where the containers run.                                                                                                                                                                                                      | Fargate, EC2 |

#### Amazon ECR
- A fully managed Docker container registry that developers can use to store, manage, and deploy Docker container images.
- Supports Docker Registry HTTP API Version 2
- Stores container images in Amazon S3
- You can define define and organize repositories in your Amazon ECR registry by using namespaces
- Amazon ECR uses AWS IAM for access control
- You can transfer your container images to and from Amazon ECS via HTTPS
- Supports third-party integrations

#### Amazon ECS
- A highly scalable, high-performance container management service that supports Docker containers
- Provisions new application container instances and compute resources based on scaling policies and Amazon ECS configurations

#### Amazon EKS
- A managed service that you can use to run Kubernetes on AWS without needing to install and operate your own Kubernetes clusters.
- Can be integrated with other AWS services and features to provide scalability and security for your applications:
	- ELB
	- IAM
	- VPC
	- PrivateLink for private network access
	- CloudTrail

#### AWS Fargate
- A compute engine for Amazon ECS that you can use to run containers without needing to manage servers or clusters