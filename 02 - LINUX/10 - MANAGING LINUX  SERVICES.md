## Chapter 1: Managing Services on Linux
### Different Commands to Manage Services in Linux
#### systemctl command
- Usage: `systemctl <subcommand> <service name>`
- Subcommands: *status, start, stop, restart, enable, disable*
- Services provide functionality such as networking, remote administration, and security.
- You can also use the **service** command to manage services, but  **systemctl** has more options and features

## Chapter 2: Monitoring on Linux
### System Performance Information
| Command    | Description                                                                                  |
| ---------- | -------------------------------------------------------------------------------------------- |
| **lscpu**  | Lists the CPU information                                                                    |
| **lshw**   | List hardware                                                                                |
| **du**     | Check file and directory sizes                                                               |
| **df**     | Display disk size and free space                                                             |
| **fdisk**  | List and modify partitions on the hard drive                                                 |
| **vmstat** | Indicate use of virtual memory                                                               |
| **free**   | Indicate use of physical memory                                                              |
| **top**    | Display system's processes and resource usage                                                |
| **uptime** | Indicate the amount  of time that the system has been up, number of users, and CPU wait time |
#### Amazon CloudWatch
- Amazon EC2 is an AWS compute service that you can use to create and secure and scale virtual computing resources
- **Amazon Simple Notification Service (SNS)** is a notification service that you can use to send messages to other AWS services or to individuals through email and SMS
- **Amazon CloudWatch** can also monitor other AWS services and can display dashboard. 