# Administration Tools
---
#### Amazon SDKs
- Can be used to access AWS services programmatically and write administrative scripts in different programming languages such as:
	- .NET
	- C++
	- Go
	- Java
	- JS
	- Node.js
	- PHP
	- Python
	- Ruby

#### AWS CloudFormation
- Create, updates, and delete a set of AWS resources as a single unit.
- You define the resources in a template, which can be written in JSON or YAML
- Provisions the resources defined in a template as a single unit called a stack
- Key features of CloudFormation include the ability to do:
	- Preview how proposed changes to a stack will impact the existing environment
	- Detect drift
	- Invoke an AWS Lambda Function

#### How CloudFormation Works?
1. Define your resources in  a template or use a prebuilt template
2. Upload a template to CloudFormation or point to a template stored in an Amazon S3 bucket
3. Run a create stack action. Resources are created across multiple services in your AWS account as a running environment
4. The stack retains control of the resources that are created. You can later update stack, detect drift, or delete stack

#### Benefits of CloudFormation
- Reusability, repeatability, maintainability
- Deploy complex environments rapidly
- Duplicate the same environment
- Ensure configuration consistency
- Delete resources in a single action (delete the stack)
- Propagate the same change to all stacks (update the stacks)

#### AWS OpsWorks
- Automates how servers are configured, deployed, and managed
- Based on Chef and Puppet, popular open-source automation platforms