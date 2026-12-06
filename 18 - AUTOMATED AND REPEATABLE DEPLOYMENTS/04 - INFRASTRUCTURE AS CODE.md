# Infrastructure as Code
---
#### Resource Provisioning
- IaC is a framework for implementing such disciplines. 
- AWS CloudFormation is a service for creating infrastructure using code

#### Examples when repeatable, consistent deployments are needed:
- Creation of replica environments for experimentation of new services, testing in a mirror of the production infrastructure, or the quick deployment of recovery environments after a disaster.
- The creation of temporary environments for demonstration
- To lower costs, deployment environments for programmers can be stood up when needed. Then, when it is not needed, the environment can be deleted. 

#### Configuration Management
- After infrastructure resources are provisioned and the infrastructure is up and running, address the ongoing configuration management needs for the environment.
- One way to address these situations is to return to the provisioning stage, provisioning fresh resources with the required changes, and remove the earlier resources. This is known as infrastructure immutability. 