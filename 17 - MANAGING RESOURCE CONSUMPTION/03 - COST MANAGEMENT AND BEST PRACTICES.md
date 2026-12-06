# Cost Management and Best Practices
---
#### Cost Benefits of the AWS Cloud
- Pay only for what you need, when you need it.
- Create scripts or templates to shut down environments
- Can turn off unused resources
	- Specific services after business hours and during holidays
	- Development or test environments
	- Disaster Recovery environments
	- Instances that are tagged as temporary

#### AWS Cost Management Tools and Services
| Tools                     | Description                                                                                                 |
| ------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **AWS Billing Dashboard** | - View the overall status of your costs and usage<br>- Access your monthly bill                             |
| **AWS Cost Explorer**     | - Visualize, understand, and manage your AWS costs and usage over time.<br>- Forecast future cost and usage |
| **AWS Budgets**           | - Set custom cost and usage budgets<br>- Receive alerts when your co                                        |
| **Amazon CloudWatch**     | - Monitor your usage charges<br>- Receive an alert when they reach a specified threshold                    |

#### AWS Cost Explorer
- Enables you to view your cost and usage, and analyze them to identify trends. 
- You can filter group data along various dimensions, such as service, instance type, and tag
- Cost Explorer provides you with two types of default reports:
	- Cost and usage reports
	- Reserved Instance reports

#### AWS Budgets
- Enables you to set custom budgets that alert you when cost or usage exceed your budget amount. 
- Uses cost visualization that is provided by Cost Explorer to show you the status of your budgets and to provide forecasts of your estimated costs.
- Create notifications if you go beyond the budget threshold. 
- Can be tracked monthly, quarterly, and yearly level.
- You can customize the start and end dates.
- Budgets can be sent through email or SNS topic

#### AWS Cost and Usage Report
- Single location for accessing comprehensive information about your AWS costs and usage
- Generates reports that contain line items for each unique combination of AWS products, usage type, and operation that you use in your AWS account.
- You can publish billing reports to an S3 bucket, and AWS will update reports in your bucket once a day.

#### AWS CloudWatch Billing Alarms
- Generate an alert when estimated charges exceed a specified threshold
- Enabled in the AWS Management Console
- Must be created in the us-east-1 Region
	- Central storage for all billing metrics
- Based on metrics that includes total and service-specific charges
- Send email notifications through an Amazon SNS topic

#### Designing for Cost Reduction
- Set custom cost and usage budgets
- Right-size instances
- Consider using serverless compute model
- Use managed services to reduce cost of ownership
- Use AWS Trusted Advisor to get real-time cost optimization guidance

#### Finding and eliminating waste
- Using CloudWatch metrics to find long-running idle instances
	- Sometimes, unneeded resources are still running
- Using AWS Cost Explorer to find the costs that are associated with entire projects or initiatives

#### Stopinator
- A script that turns on and off selected AWS resource
- A best practice to reduce cost

#### Serverless Stopinator
- AWS Lambda
	- Run code without provisioning servers
	- Pay only for the compute time that is required
	- Use Lambda to write the Stopinator script
- Amazon CloudWatch Events
	- Define a source - either recurring schedule for API events
	- Define a target - something to be involved (such as Lambda function)
	- Use an event to trigger the script to run 

#### AWS Trusted Advisor
- An online resource to help you reduce cost, increase performance, and improve security by optimizing your AWS environment
- AWS Trusted Advisor analyzes your AWS environment and provides recommendations for best practices in five categories:
	- Cost optimization
	- Performance
	- Security
	- Fault Tolerance
	- Service Limits