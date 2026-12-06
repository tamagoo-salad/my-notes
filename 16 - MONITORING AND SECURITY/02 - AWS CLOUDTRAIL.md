# AWS CloudTrail
---
#### AWS CloudTrail
- Logs, continuously monitors, and retains account activity that is related to actions across your AWS infrastructure.
- Records PI calls for most of AWS services
	- AWS Management Console and AWS CLI are also recorded.
- Supported for a growing number of AWS services
- Automatically pushes logs to Amazon S3 after it is configured
- Will not track event within an EC2 instance
	- Example: Manual shutdown of an instance

#### CloudTrail Example
- CloudTrail can help you answer questions that require detailed analysis
	- Who terminated a specific instance?
	- Who changed a security group configuration?
	- Is any activity coming from an unknown IP address range?
	- What activities were denied because of a lack of permissions?

#### Configure a Trail
1. Configure a new or existing Amazon S3 bucket for uploading log files.
2. Define a trail to log desired events (all management events are logged by default)
3. Create an Amazon SNS topic to receive notifications
4. Configure Amazon CloudWatch Logs to receive logs from CloudTrail (optional)
5. Turn on log file encryption and integrity validation for log files (optional)
6. Add tags to your trail (optional)

#### CloudTrail log entry: requestParameters
| Parameters       | Description                                                                               |
| ---------------- | ----------------------------------------------------------------------------------------- |
| **userIdentity** | Who or what application took an action                                                    |
| **eventTime**    | The data and time that the action occurred                                                |
| **eventSource**  | An indication of whether the action was done through console, the AWS CLI, or an API call |

#### CloudTrail log entry: responseElements
- Gives an output regarding the success of login.
- It can also give a failure output

#### Monitoring and security
- When you monitor the activity on your account and secure your resources and data, the features of CloudWatch and CloudTrail are complementary. 
- Using both services is a best practice.
- Monitor for failed AWS Management Console sign-in attempts, especially sign-in attempts from suspicious IP addresses
- Detecting unauthorized access to services through API calls
- Identifying a suspicious launching of AWS resources