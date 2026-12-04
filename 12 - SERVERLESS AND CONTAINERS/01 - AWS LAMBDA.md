####  Traditional Deployment and Operations
- Provision an instance
- Update the OS
- Install the application platform
- Build and deploy applications
- Configure automatic scaling and load balancing
- Regularly patch, secure, and monitor servers
- Monitor and maintain applications

#### Serverless Deployment and Operations
- Build and deploy applications
- Monitor and maintain applications

#### AWS Lambda
- A fully managed service for serverless compute
- Provides event-driven invocation
- Offers subsecond metering
- Limits runtime of a function to a maximum of 15 minutes
- Supports multiple programming languages

#### AWS Lambda usage Steps
1. Upload your code to Lambda
2. Set-up other AWS services or in-application activity to invoke your code
3. Lambda runs your code when it is invoked

#### AWS Lambda use case
- Automated backups
- Processing objects that are uploaded to Amazon S3
- Event-driven analysis of logs
- Event-driven transformations of data
- IoT
- Operating serverless websites

#### Steps to develop and deploy a Lambda Function
1. Define a handles class in the code for the function
2. Create the Lambda function by using the AWS Management Console of AWS CLI
3. Create and assign IAM role to the function. Include permissions to access the AWS services that are required. 
4. Upload the code for the function
5. Invoke the function to test it
6. After you deploy the function to production, monitor it by using Amazon CloudWatch

#### Starting and Stopping Amazon EC2 Instances
1. Schedule an event to invoke a Lambda function to stop instances at night
2. The Lambda function is invoked to stop EC2 instances
3. The EC2 instances enter the stopped state
4. Schedule an event to invoke a Lambda function to start instances in the morning
5. The Lambda function is invoke to start the EC2 instances
6. The EC2 instances enter the running state

#### AWS Lambda Layers
- By using layers, developers can do the following:
	- Configure a Lambda function to user libraries that are not included in the deployment package
	- Keep the deployment package small
	- Avoid errors in code for package dependencies
	- Share libraries with other developers

#### AWS Lambda quotes
- Quotas include the following:
	- Compute and storage resources
	- Function configuration, deployment, and execution
	- Lambda API requests
- A function that exceeds any of the limits will fail with an exceeded limits exception

#### Two ways to invoke a Lambda function
1. Based in schedule
2. Based on an event