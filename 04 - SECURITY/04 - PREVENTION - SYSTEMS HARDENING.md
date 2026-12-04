# Chapter 1: Introduction to Systems Hardening
---

| Concept                | Explanation                                                                                                                                                                                                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Systems Hardening**  | The action of securing computing systems to protect them from attacks. <br><br>This can be done by:<br>1. Reducing the number of running services on a system.<br>2. Using tools to accomplish systems hardening<br>3. Secure computing with the goal of making them hack-proof |
| **Authentication**     | This refers to determining which users are valid and invalid of utilizing our computing resources.                                                                                                                                                                              |
| **Authorization**      | Giving permissions to authorized users in order to access computing resources.                                                                                                                                                                                                  |
| **Accounting**         | Gathers usage and other information that is used for auditing, and optionally billing.                                                                                                                                                                                          |
| **Physical Security**  | A set of measures created to restrict physical access to facilities. In addition physical security includes the design of buildings against natural or manmade disasters.                                                                                                       |
| **Security Baselines** | Refers to an acceptable state or normal operation of the system.                                                                                                                                                                                                                |

# Chapter 2: How to Harden Systems
---

| Concept                            | Explanation                                                                                                                                                                  |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Common ways to harden systems**  | 1. Turn off unnecessary services<br>2. Control computer operations through group policies.<br>3. Regularly apply patches and updates                                         |
| **Patch**                          | It is applied to a system where a weakness is discovered. It is responsible for fixing a feature or an issue within a system.                                                |
| **Software Application Hardening** | It involves regularly updating the applications or implementing additional security measures to protect both standard and third-party applications installed on your server. |
| **Mobile Device Management (MDM)** | It is used for securing mobile devices.                                                                                                                                      |
| **AWS Config**                     | It is used to assess, audit, and evaluate the configurations of your AWS resources.                                                                                          |

### Common systems hardening recommendations
| Client                               | Server                              |
| ------------------------------------ | ----------------------------------- |
| Turn on antivirus and firewalls      | Restrict physical access            |
| Run fewer applications               | Use dedicated roles                 |
| Apply updates when they are released | Secure file systems                 |
| Limit removable media                | Use encryption and PKI              |
| Control downloads                    | Use alerts                          |
| Restrict terminal devices            | Apply update when they are released |
| Monitor the environment              | Limit administrative access         |
### Server Hardening

| FTP Server                | Directory Services Server                                                               | DHCP Server            | DNS Server                                                        |
| ------------------------- | --------------------------------------------------------------------------------------- | ---------------------- | ----------------------------------------------------------------- |
| Deactivate anonymous mode | Situate deep in the environment behind administrative, physical, and technical controls | Activate port security | Use MS Active Directory Domain Services zones                     |
| Includes no clear text    | Implement strong authentication                                                         | Monitor                | Use DNS Security Extensions (DNSSEC) with trusted servers         |
| User IP filtering         | Monitor events                                                                          | Isolate roles          | Fix the writable cache problem to protect against pharming events |
| Isolate folder            | Activate permission restrictions                                                        |                        |                                                                   |
| Maintain quotas           | Encrypt traffic                                                                         |                        |                                                                   |
| Apply folder permissions  |                                                                                         |                        |                                                                   |

# Chapter 3: Systems Hardening Tools
---

| Concept                 | Explanation                                                                                                                                                                                                                                                                                                                                                                                        |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **AWS Trusted Advisor** | Acts as a virtual consultant where it provides recommendations that help you follow AWS best practices.                                                                                                                                                                                                                                                                                            |
| **Amazon GuardDuty**    | It is a thread detection service that continuously monitors your AWS accounts and workloads for malicious activity and delivers detailed security findings for visibility remediation.<br><br>It uses threat intelligence feeds, such as lists of malicious IP addresses and domains, and ML to identify expected and potentially unauthorized and malicious activity within your AWS environment. |
| **AWS Shield**          | Is a managed DDoS protection service that safeguards applications that run on AWS.                                                                                                                                                                                                                                                                                                                 |
| **AWS CloudTrail**      | Offers auditing, security, monitoring, and operational troubleshooting by tracking user activity and API usage.                                                                                                                                                                                                                                                                                    |

