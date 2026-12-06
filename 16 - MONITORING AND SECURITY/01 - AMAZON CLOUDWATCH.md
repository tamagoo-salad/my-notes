# I. Amazon CloudWatch
---
#### Use AWS Efficiently and gain insight
- You should understand
	- How to know when you should launch more Amazon EC2 instances
	- Whether your application's performance or availability being affected because of insufficient capacity
	- How much of your infrastructure us actually being used

#### Monitoring Resource Performance
- When you monitor workload performance, you should ask yourself two critical questions:
	-  How can you ensure that your workload has enough Amazon EC2 resources to meet fluctuating performance requirements?
	- How can you automate Amazon EC2 resource provisioning to occur on demand?

- CloudWatch helps with performance monitoring. However, by itself, it will not add or remove EC2 instances. Amazon EC2 Auto Scaling can help with this situation.
- With Amazon EC2 Auto Scaling, you can maintain the health and availability of your fleet. You can also dynamically scale your EC2 instance to meet demands during spikes and lulls. 

#### Amazon CloudWatch
- Monitors the performance and health of your AWS resources and applications. 
- Collects and monitors log files from EC2 instances, AWS CloudTrail, Amazon Route 53, and other sources. 
- Distributed statistics-gathering system.
- Collects and tracks metrics from applications.
- You can also create your own custom metrics and receive notifications when an alarm goes off.


#### CloudWatch Monitoring Options
| Monitoring Options                        | Decription                                                                                                                                                                                                                         |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Basic Monitoring for EC2 instances**    | - Seven pre-selected metrics at a 5-minute frequency <br>- Three status check metrics at a 1-minute frequency, for no additional charge                                                                                            |
| **Detailed Monitoring for EC2 instances** | - All metrics that are available to a Basic Monitoring at a 1-minute frequency, for an additional charge.<br>- Instances with detailed monitoring enabled provide data aggregation by Amazon EC2, Amazon AMI ID, and instance type |

- CloudWatch retains metrics for 15 months, free of charge. CloudWatch metrics support the following three retention schedules:
	- 1-minute data points are available for 15 days
	- 5-minute data points are available for 63 days
	- 1-hour data points are available for 455 days

#### Amazon CloudWatch Alarms
- You can create an alarm that watches a single CloudWatch metric or the result of math expression that is based on multiple CloudWatch metrics.
- The alarm performs one or more actions based on the value of the metric or expression relative to a threshold over several time periods.
- Possible states:
	- OK - Within defined threshold
	- ALARM - The metric is outside the defined threshold
	- INSUFFICIENT DATA - The alarm has just started, the metric is not available, or not enough data is available for the metric to determine the alarm state. 

#### Metric Components
| Metric     | Description                                                                                                                                                                                                                                                           |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Namespace  | - Container for CloudWatch metrics.<br>- Metrics in different namespaces are isolated from each other, so that metrics from different applications are not mistakenly aggregated into the same statistics.                                                            |
| Dimensions | - Name-value pair that uniquely identifies a metric<br>- You can assign up to 10 dimensions to a metric. <br>- Help you design a structure for your statistics plan<br>- You can filter results                                                                       |
| Period     | - Length of time that is associated with a specific CloudWatch statistic.<br>- Periods are defined in numbers of seconds. You can adjust how the data is aggregated by varying the length of the period. <br>- Period can be as short as 1 second or as long as 1 day |

#### Standard and custom metrics
| Standard Metrics                                                                                                                                                                                                           | Custom metrics                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| - Grouped by service name<br>- Display graphically so that selected metrics can be compared<br>- Only appear if you have used the service in the past 15 months<br>- Reachable programmatically through the AWS CLI or API | - Grouped by user-defined namespaces<br>- Publish to CloudWatch by using AWS CLI, an API, or a CloudWatch agent |
- Metrics cannot be deleted, but they automatically expire after 15 months if no new data is published to them. 
- Data points that are older than 15 months expire on a rolling basis. 
- As new data points come in, data that is older than 15 months is dropped.

#### Monitoring and security
- You can use CloudWatch to monitor for suspicious activity such as:
	- Unusual, prolonged spikes in service usage, such as CPU, disk, activity, or Amazon RDS usage.
	- Set alerts on billing metrics 

#### CloudWatch Automatic Dashboards
- Customizable homepages in the CloudWatch console that you monitor your resources in a single view. 
- You can create customized views of the metrics and alarms for your AWS resources
- You can get aggregated views of the health and performance of all AWS resources through CloudWatch automatic dashboards. This feature enables you to monitor and explore account-based and resource-based views of metrics and alarms.
- Prebuilt with recommended best practices for AWS services. 

#### Activate detailed instance monitoring
- By default, EC2 instances only report data every 5 minutes (AWS Free Tier)
- Enable detailed monitoring to an instance to increate reporting frequency to once every minute (Extra charges apply)

# II. Amazon CloudWatch Events
---
#### Amazon CloudWatch Events
- Delivers a near real-time stream of system events that describe changes in AWS resources.
- By using simple rules that you can configure, you can match events and route them to one or more target functions or streams.
- Aware of the operational changes as they occur and responds to these changes by sending messages, activating functions, making changes, and capturing state information. 

#### Events
- Indicates a change in the AWS environment
- AWS resources generate events when their state changes. 
- You can generate custom application-level events and publish them to CloudWatch Events. 
- You can also set up scheduled events that are generated on a periodic basis

#### Targets
- Process events

#### Rules
- Matches incoming events and route them to targets for processing
- A single rule can route them to multiple targets, all of which are processed in parallel.
- This enables different parts of an organization to look for and process the events that are of interest to them.

# III. Amazon CloudWatch Logs
---
#### CloudWatch Logs
- Monitor, store, and access your log files from EC2 instances, AWS CloudTrail, Amazon Route 53, and other sources.
- You can then retrieve the associated log data from CloudWatch Logs. 
- You can monitor logs, in near real-time, for specific phrases, values, or patterns

#### Process of Log Analysis
1. Configure - Decide what information you need to capture in your logs, and where and how it will be stored.
2. Collect - Instances are provisioned and removed in cloud environment. You need a strategy for periodically uploading a server's log files so that this valuable information is not lost when an instance is eventually terminated.
3. Analyze - After all the data is collected, it is time to analyze it. Using log data gives you greater visibility into the daily health of your systems. It can also provide information on upcoming trends in customer behavior, and insight into how customers currently use your system.

#### Amazon CloudWatch Logs functionality
- Automatically collecting logs 
- Aggregating data into log groups
- Being able to configure metric filters on a log groups
	- Look for specific string patterns
	- Have each match increment a custom CloudWatch metric
	- Use the metric to create CloudWatch alarms or send notifications
- Querying logs and creating visualizations with CloudWatch Logs Insights

#### Create CloudWatch alarms on log filter metrics
- Use CloudWatch alarms to report on out-of-bound conditions discovered in log files

#### Typical Log Formats
- Apache httpd logs are configured by using a substitution string on httpd.conf
```
Logformat "%h %l %u %t \"%r\" %>s %b" common
```

- %h is the IP address of the host machine that made an HTTP(S) request
- %l is the identity of the client machine. This information is typically not available, which is indicated by the dash character output.
- %u is the user ID of the person who requests the information. If the website did not require a login, this information will not be known. 
- %t is the time that the request was received
- %r is the request line. It includes the type of HTTP(S) request that was received, such as GET. It also includes what resource was requested, such as HTML page, a graphic file, or a stylesheet file.
- %s is the HTTP status code that the web server replied with. 
- %b records the size of the object that was returned to the requesting client

#### Amazon CloudWatch Filter Patterns
- Case sensitive
	- Multiple terms are allowed in a metric filter pattern (however, all terms must appear in the log event to be a match)