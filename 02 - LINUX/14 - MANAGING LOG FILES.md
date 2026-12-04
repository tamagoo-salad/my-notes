## Managing Log Files
### I. Introduction to Logging
#### Logging
- Keeps records of the events of the system which helps with auditing
- The following are the types of logs:
	- System logs (system startup information and system shutdown time)
	- Events logs (user login and logout events)
	- Application logs (startup time, actions, and errors)
	- Service logs

#### The importance of  logging
1. Security and audits
2. Industry requirements
3. Service Level Agreements (SLAs)
4. Proactive Troubleshooting

#### Example of a log file

| Example                              | Function                                      |
| ------------------------------------ | --------------------------------------------- |
| `sudo cat /var//log/yum.log`         | Lists programs that were installed or updated |
| `sudo cat /var//log/httpd/error_log` | Log file of the httpd, a web server service   |
#### Logging Levels

| Security Level | Identification | Description                                                                                                          |
| -------------- | -------------- | -------------------------------------------------------------------------------------------------------------------- |
| **0**          | **EMERGENCY**  | Logs messages when the system becomes unstable                                                                       |
| **1**          | **ALERT**      | Logs when immediate action is needed                                                                                 |
| **2**          | **CRITICAL**   | Logs only messages for critical errors; the system may become unstable                                               |
| **3**          | **ERROR**      | Logs only messages that indicate non-critical error conditions or more serious messages                              |
| **4**          | **WARN**       | Logs only messages that are warnings or more serious messages (usually the default log level on Linux distributions) |
| **5**          | **NOTICE**     | Logs messages for normal events but of significant importance                                                        |
| **6**          | **INFO**       | Logs all informational messages and more serious messages                                                            |
| **7**          | **DEBUG**      | Logs all debug-level and INFO messages                                                                               |

#### Location of log files
- Linux and applications normally store log files in the `/var/log` directory

#### Important Log Files

| Log FIle                | Description                                                        |
| ----------------------- | ------------------------------------------------------------------ |
| **/var/log/syslog**     | Stores system information                                          |
| **/var/log/secure**     | Stores authentication information for Red Hat derived distros      |
| **/var/log/kern**       | Stores Linux Kernel information                                    |
| **/var/log/boot.log**   | Stores startup messages                                            |
| **/var/log/maillog**    | Stores mail messages                                               |
| **/var/log/daemon.log** | Stores information about running background services               |
| **/var/log/auth.log**   | Stores authentication information for Debian-derived distributions |
| **/var/log/cron.log**   | Stores cron messages for scheduled tasks                           |
| **/var/log/httpd**      | Stores Apache information for Red Hat-derived ditributions         |

#### The latstlog command
- Reports recent login information for the system
- Can report all logins or login for a specific user
- Retrieves information from the `/var/log/lastlog` file and outputs it in the console
- `lastlog -t 1` displays login information more recent than 1 day ago
- `lastlog -u ec2-user` displays information of the ec2-user only

#### Log rotation
- Servers typically run large applications
	- Servers often *log every request*
	- This logging leads to bulky log files
- Log rotation can help with the following in regard to bulky logs
	- It is a way to *limit the total size of the logs that* are retained
	- It still helps analysis of recent events
- Log rotation is an automated process that is used in system administration where dated logs are archived.
- Not activated by default
- You can compress, rename, or clean up the log files
- You can activate log rotation according to the log file size: if the log file is more than a specific size, it will be renamed xxxxx.log-20210612 (if it is renamed on June 21, 2021). The default date format is yyyymmdd
- Can be activated weekly, daily, monthly
- A maximum number of log files to keep can be set: if the maximum number of logs is reached, the logs are erased, moved, or emailed.
- You can also compress log files
- You can individually tailor log rotation for different kind of logs