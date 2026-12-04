# AWS Systems Manager
---
#### Systems Manager
- A collection of capabilities that help you manage your applications and infrastructure running in the AWS Cloud.
- Helps user perform and automate tasks like: 
	- Software inventory
	- OS management and configuration
	- OS patches
	- System Images

#### Documents
- A Systems Manager document defines the actions that Systems Manager performs on your managed instances. 
- Systems Manager document (SSM document) types include Command documents, which are used by State Manager and Run command, and Automation runbook, which are used by Systems Manager Automation.
- Can be authored in JSON or YAML
- You can use a predefined Systems Manager document, create your own custom document, or used a shared document

| Owned by Amazon                                                    | Owned by You                                        | Shared with You                             |
| ------------------------------------------------------------------ | --------------------------------------------------- | ------------------------------------------- |
| AWS provides a collection of predefined Systems Manager documents. | Customize an existing document, or create your own. | Use a shared document from another account. |

#### Automation
- Safely automate common and repetitive IT operations and management tasks
- Gives you the ability to define common IT tasks as a collection of steps in an SSM document
- Can run all document steps on an entire collection of AWS resources.
- Custom automation can be authored in JSON
- Amazon EventBridge can also be configured to initiate Systems Manager automations
- The following is a suggested approach to develop and test a Systems Manager automation
	- Create an automation document or use an existing automation template that includes sequential steps and parameters that Manager runs
	- Run automation document. Depending on the actions requested in the document, Systems Manager will automatically perform certain steps, including the following:
		- Launch an instance
		- Take a snapshot
		- Tag an instance
		- Delete old images 
		- Terminate an EC2 instance
	- Monitor the automation workflow. After the automation finishes, confirm that the expected results were achieved. 

#### Run Command
- Provides an automated way to run predefined commands against EC2 instances.
- Gives you the ability to automate common administrative tasks and perform configuration changes at scale. 
- You can use predefined documents or create your own. 
- You can also choose the instances to administer manually or by using tags and can specify safety controls to indicate the number of instances that should be affected. 
- Reduces management overhead because a user can manage instances without setting up bastion hosts or managing SSH keys and certificates
- You can run command via CLI, SDK, Management console, and Powershell
- You can 
	- Use predefined commands
	- Create your own
	- Choose instances or tags
	- Choose controls or schedules
	- Run a command immediately or on a specific schedule. 


| Command Name                 | Platform Types    |
| ---------------------------- | ----------------- |
| **AWS-InstallWindowUpdates** | Windows           |
| **AWS-RunPowerShellScript**  | Windows and Linux |
| **AWS-RunShellScript**       | Linux and MacOS   |

#### Session Manager
- Securely connect to instances without opening inbound port, using bastion hosts or maintaining SSH keys
- Bastion host is a specially secured computer designed to handle outside connections and protect a private network. 

#### Patch Manager
- Deploy operating system and software patches automatically across a large groups of EC2 instances or on-premises machines.
- Challenges when patching servers and instances:
	- The time that it takes to patch multiple EC2 instances or on-premises machines
	- The repetitive nature of the task
	- Errors that can result in downtime
	- Compliance issues
- Steps
	- Create a patch baseline
	- Create a maintenance window for patching
	- Apply patches and reboot instances
	- Audit results with patch compliance

#### Maintenance Windows
- Schedule windows of time to run administrative and maintenance tasks across your instances
- Steps:
	- Create a maintenance window
	- Assign targets
	- Assign tasks to be run on those targets
		- Command run by Systems Manager Run Command
		- Systems Manager Automation workflows
		- AWS Step Function workflows
		- AWS Lambda Functions
	- Review the status of the tasks after the tasks are completed

#### State Manager
- Maintain consistent configuration of Amazon EC2 or on-premises instances
- Steps:
	- Choose or create an automation document
	- Associate your instances with the document
	- Specify a schedule for the state
	- Optional: Output data to an Amazon S3 bucket

#### Parameter Store
- Provides a centralized store to manage configuration data or secrets
- Provides secure, hierarchical storage for configuration data management and secrets management.
- Stores data as name-value pairs and can store values as plain text or encrypted data
- You can store passwords, database strings, and AMI IDs as parameter values
- You can then reference Systems Manager parameters in your scripts, commands, SSM documents, and configuration and automation workflows by using the parameter’s unique name. If you choose to secure the parameter value when you create the parameter, Parameter Store uses the AWS Key Management Service (AWS KMS)

#### Inventory
- Collects information about instances and software that is installed on them:
	- Application data
	- Files
	- Network Configurations
	- Windows services
	- Server roles
	- Updates
	- System properties