	# Chapter 1: Process and Planning for Event Response
---

| Concept                                               | Explanation                                                                                                                                                                    |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Event Investigation Process**                       | - Stages of a typical response to any malicious event                                                                                                                          |
| **Stages of typical response to any malicious event** | - Event occurs<br>- Investigate event<br>- Respond and remediate <br>- Notify dependent stakeholders<br>- Act to prevent this type of event from happening again in the future |


# Chapter 2: Understanding the BCP and DRP
---

| Concept                   | Explanation                                                                                                                                                                                                                  |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **BCP**                   | - How to run the business in a reduced capacity<br>- Preventive and proactive management tool<br>- Lists different disaster scenarios<br>- Lists actions to keep the business running<br>- Is not activated during an outage |
| **DRP**                   | - How to recover from an outage or loss and return to a normal situation as quickly as possible<br>- Helps business to recover from the disasters and unplanned incidents                                                    |
| **Primary Goal of DRP**   | - Restore business functionality quickly and with minimum impact                                                                                                                                                             |
| **Security Goal of DRP**  | - Do not lower the level of controls or safeguards that are in place                                                                                                                                                         |
| **Follow-on goal of DRP** | - Prevent this threat, exploit, or disaster from happening again                                                                                                                                                             |

# Chapter 3: Disaster Recovery: Understanding recovery time objective (RTO) and recovery point objective (RPO)
---

| Concept                       | Explanation                                                                                                                                                                                                                                                                                                                       |
| ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **RTO**                       | - Maximum acceptable delay between interruption of services and restoration of services<br>- Determines an acceptable length of time for service downtime<br>- How quickly do you need to recover IT infrastructure to maintain business continuity                                                                               |
| **RPO**                       | - Maximum acceptable amount of time since the last data recovery point.<br>- Directly linked to how much data will be list and how much will be retrieved<br>- How much data can you lose before the business suffers                                                                                                             |
| **WRT**                       | - Work recovery time<br>- Involves recovering, restoring data, testing processes, and then making the system live for production<br>- Corresponds to the time between systems and resource recovery, and the start of normal processing                                                                                           |
| **MTD**                       | - Maximum Tolerable Downtime <br>- Total time that a business can be disrupted after a disaster without causing any unacceptable consequences from a break in business continuity plan <br>- MTD = RTO + WRT                                                                                                                      |
| **Disaster Recovery Options** | - Backup<br>- Replication<br>- Pilot light                                                                                                                                                                                                                                                                                        |
| **Backup**                    | - Used for the entire business infrastructure<br>- Focuses on long-term data of the business<br>- Is cost-effective but not time-effective                                                                                                                                                                                        |
| **Replication**               | - Snapshot-based<br>- Continuous<br>    - Uses synchronous, asynchronous, or near-synchronous<br>	- Focuses on resuming to normal operations quickly<br>    - Offers more granular recovery points<br>                                                                                                                            |
| **Pilot Light**               | - Minimal version of an environment is always running in the cloud<br>- Configure and run the most critical elements of your system<br>- When recovery is needed, rapidly provision a complete production environment around the critical core<br>- Infrastructure elements include a database servers and other significant data |



