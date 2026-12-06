# AMI Building Strategy
---
#### Custom AMIs as a Base Configuration
1. Launch an EC2 instance from a standard AMI
2. Preconfigure all the software that your organization requires on an Amazon EC2 instance
3. Create a custom AMI from that instance

- The new custom AMI then becomes the AMI that is used to create all new instances in the organization
- To enforce the policy that all new instances are launched only from the new base AMI, do the following:
	- Create processes that scan the running Amazon EC2 instances in your account
	- Terminate any instances that are not using the standard AMIs

#### Configure Instances at boot Time
- Another option is to configure instances at boot time. 
- An example of configuring an instance at boot time is the user of the user data option to run a script when you launch an instance
- The ideal approach typically determined by considering the tradeoffs between simplicity and flexibility
- Consider these factors:
	- Build times
	- Boot times
	- Shelf life

- In summary, each approach creates tradeoffs:
	- **Full AMI** - The application and all dependencies are pre-installed, which shortens boot times but increases build times. Full AMIs typically have a shorter lifespan. Consider your rollback strategy
	- **Partially configured AMIs** - Only prerequisite software and utilities are pre-installed, which leads to a longer shelf-life for the AMI. This approach provides a balance between boot speed and build time. Rollbacks become easier.
	- **OS-only AMI** - This approach is fully configurable and upgradable over time and shortens build times. However, it makes your EC2 instances slow to boot because all required installations and configurations must be run at boot time.

#### Creating AMIs
- Creation of AMIs result in the following
	- Resulting AMI is anchored to the current AWS Region
	- Instance is rebooted by default to ensure consistency
	- Amazon EBS backed AMIs are created with all attached volumes
- You can use AWS Management Console, AWS CLI, and AWS API

```
aws ec2 create-image --instance-id i-1234567890abcdef0 \
--name "Our_Base_Image-2018-09-17"
```

#### Copying AMIs to different AWS Regions
- Considerations for copying AMIs:
	- Copy the AMI explicitly
	- Use one of the following copy methods:'
		- On the AWS Management Console, choose Copy AMI
		- From the command line, run ec2 copy-image

```
aws ec2 copy-image --source-image-id ami-1234567890abcdef0 \
--source-region us-east-1 --region ap-northeast-1 --name "My Server"
```

### Creation details
- Costs are incurred for Amazon EBS snapshots of volumes stored in Amazon S3
- Create Linux AMIs directly from an Amazon EC2 instance root volume snapshot using one of two tools
	- AWS Management Console
	- AWS CLI

```
aws ec2 register-image -root-device-name '/dev/sdal' --name "MyImage"
```

- When you create an AMI, Amazon EC2 creates snapshots of your instance's root volume and any other EBS volumes attached to your instance. 
- You are charged for the snapshots until you deregister the AMI and delete the snapshots

#### Creating Microsoft Windows AMIs
- Run the `Sysrep` tool on an EC2 instance before you create an AMI from it.
- For Window's Server 2016 or later, run `Sysrep` with EC2Launch
- For versions of Windows Server earlier than 2016, run `Sysrep` with `EC2Config`

##### Sysrep Phases
- Runs through the following phases:
	- **Generalize** - Removes image-specific information and configurations. 
	- **Specialize** - Plug and play scans the computer and installs drivers for any detected devices. The tool generates OS requirements, such as the computer name and SID. You can run commands in this phase.
	- **Out-of-the-Box Experience (OOBE)** - The system runs an abbreviated version of Windows Setup. It asks the user to enter information such as system language, the time zone, and registered organization. When you run `Sysrep` with `EC2Config`, the answer file automates this phase. 