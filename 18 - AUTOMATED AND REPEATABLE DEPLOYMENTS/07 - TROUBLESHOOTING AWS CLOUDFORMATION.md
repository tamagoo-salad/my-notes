# I. Troubleshooting AWS CloudFormation
---
#### Troubleshooting AWS CloudFormation
- If AWS CloudFormation fails to create, update, or delete your stack, you can view error messages or logs to help you learn more about the issue.
- One of the first actions that the Troubleshooting Guide recommends is to look for error messages in the AWS CloudFormation console. If the errors occurred on an Amazon EC2 instance, you can log in to that instance and examine the cloud init and cfn log files. 

#### Troubleshooting Templates
- Common practice to store AWS CloudFormation templates on S3.
- You can specify the Amazon S3 location when you choose a template so that you can run a stack.
- If you receive an error message that the TemplateURL must reference a valid S3 bucket, confirm that the bucket exists and that you have the permissions to access the bucket.

#### Troubleshooting Resources
- Resources fail to create
	- Does the user have the permissions to create the corresponding AWS resource?
	- Does the resource type have all the required parameters?
		- Compare your code against working templates
		- Check the documented syntax for the resource in the AWS CloudFormation User Guide.

#### Troubleshooting a WaitCondition
If WaitCondition times out or returns an error, your CloudFormation:Init code has an error
- Analyze the cfn-init.log and cfn-wire.log files for details
- Collect logs through Amazon CloudWatch Logs
- Set `--on-failure DO_NOTNING` to keep the instance from rolling back so that you can log in and examine the logs
- Most common error:
	- URLs for referenced resources - such as scripts, MSI files, and others - return HTTP 403 or 404 errors.

#### Troubleshooting resources
- Template and resource-create errors are returned in the AWS CloudFormation console and on stdout.
- User data and CloudFormation:Init errors are written to the error logs cloud-init.log, cfn-init.log, and cfn-wire.log located at:
	- Linux: /var/log
	- MS: C:\cfn\
- Options for retrieving:
	- Log in to instance
	- Use CloudWatch Logs to automatically upload logs


