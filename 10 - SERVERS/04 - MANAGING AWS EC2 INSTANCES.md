# I. States of an EC2 Instance
---
#### Lifecycle states of an EC2 Instance
| States            | Description                                                                                                        |
| ----------------- | ------------------------------------------------------------------------------------------------------------------ |
| **Pending**       | The instance is booted and deployed to a host computer.                                                            |
| **Running**       | The instance is fully booted and ready. At this state, you can connect over the internet to your running instance. |
| **Rebooting**     | Result of reboot action                                                                                            |
| **Shutting-down** | A state between running and terminated                                                                             |
| **Terminated**    | A state that the instance goes into before being completely deleted.                                               |
| **Stopping**      | A state before the stopped state                                                                                   |
| **Stopped**       | Not billed for usage. It is used when modifying attributes of an insntance                                         |

#### Instance Termination
- It stops an instance so that its memory and processes can be restored when you start it again.
- Saves the contents of the instance RAM to the EBS root volume
- Reloads the RAM contents and resumes previously running processes when instance is started.
- Available for On-Demand Instances. 
- Hibernation also requires that you encrypt the root EBS volume and has a restriction on the maximum RAM size of the instance. The maximum RAM size is 150 GB for Linux and 16 GB for Windows. In addition, you must turn on hibernation when the instance is first launched. You cannot turn on hibernation on an existing instance after it is launched.


|                   | **Explanation**                                                                                                                                                                                                                         |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Benefits**      | - The boot time of the instance is faster that if the instance was stopped. <br>- The instance becomes fully productive faster.                                                                                                         |
| **Prerequisites** | - Only certain Linux and Windows AMIs and instance families support hibernation.<br>- The instance must have an encrypted EBS root volume and must not exceed a maximum RAM size.<br>- Hibernation must be turned on at instance launch |

#### Instance state characteristics
|                      | Explanation                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Billing**          | - You are billed when the instance is in the running state and the instance is in a stopping state as a result of a Stop-Hibernate action.                                                                                                                                                                                                                                                                                                                               |
| **Data Persistence** | - The data is an instance store volume is preserved while the instance is running or rebooting and erased in any other state. <br>- The data is an attached EBS volume is preserved in all instance states with the following exceptions:<br>    - By default, a root device volume is deleted when the instance is terminated. <br>	- If the volume's DeleteOnTermination attribute is set to yes, the volume is deleted           when the instance is terminated.<br> |
| **IP Address**       | - The public IPv4 address of an instance changes every time the instance is launched or started. <br>- The EIP of an instance remains associated with instance until the instance is terminated.                                                                                                                                                                                                                                                                         |

#### Instance design best practices
- Design your instance for quick buildup and teardown because they may need to be relaunched often.
- Scale automatically
- Save costs
- Downgrade
- Repair an impaired instance
- Upgrade the OS architecture or an image type


# II. Modifying an EC2 Instance
---
#### Resizing an instance
- To change the size of an instance:
1. Stop the instance
2. Modify the instance's instance type 
3. Restart the instance

#### Updating an instance
- You are responsible for periodically updating the OS and security of your instances
- Tools the facilitate update tasks include the following:
	- Linux YUM
	- Windows Tools: Windows Update
	- AWS Services: Systems Manager, AWS OpsWorks

#### AMI deprecation
- Consider the deprecation date of an AMI to keep your instances up to date
- The deprecation date of public AMIs is 2 years from the AMI creation data
- Deprecating an AMI results in the following:
	- Instances that were launched using the AMI before the deprecation date are not affected
	- No new instanced can be launched using the AMI in the EC2 console
	- You can continue to launch instances using the AMI by using the AWS CLI, Amazon EC2 API, or the AWS SDKs