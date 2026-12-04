# Hosting a Static Website on Amazon S3
---
#### Amazon S3 Static Website Hosting Feature
- Amazon S3 stores HTML, CSS, and JS pages of the static website
- Amazon S3 automatically assigns an  endpoint URL that you can use to access the website
- Benefits of using the Amazon S3:
	- You do not need to manage any infrastructure
	- The feature automatically scales to handle increasing traffic
	- The feature provides a lost-cost option for hosting a static website

#### Amazon S3 Static Website Hosting is best used for the following:
- Websites that do not contain server-side scripting
- Websites that change infrequently
- Websites that need to scale for occasional increases in traffic
- Customers who do not want to manage infrastructure

#### Steps in Hosting
1. Create an S3 bucket
2. Enable website hosting and grant public read permissions to the content of the bucket, configure the S3 bucket
3. Upload the website content to the bucket, use AWS Management Console or the AWS CLI
4. You can now access the website at the endpoint URL that Amazon S3 assigns to it. 

#### Additional static website hosting characteristics
- The S3 bucket should store the website in a folder hierarchy that reflects the content structure of the website
- The S3 bucket must include an index document that you define during bucket configuration. The default name is index.html

#### Using an Amazon Route 53 custom domain name
- You can use a custom domain name that you registered with Amazon Route 53 to access a static website hosted on Amazon S3