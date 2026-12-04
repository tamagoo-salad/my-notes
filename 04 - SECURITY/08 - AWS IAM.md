# Chapter: IAM
---

| Concept                 | Explanation                                                                                                                              |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **IAM**                 | - Securely control access to AWS resources<br>- Creates and manages users, groups, and roles<br>- Allows or denies access<br>- Global    |
| **IAM Features **       | - Granular permissions<br>- Secure access for applications<br>- Identity federation<br>- Integration with other AWS services             |
| **IAM User**            | - Represents a person or application that interacts with the AWS resources                                                               |
| **IAM Root User**       | - An account in AWS that has the full control within the AWS Cloud environment                                                           |
| **Identity Federation** | - System of trust between two parties<br>- Authenticates users and conveys the information needed to authorize their access to resources |
| **IdP**                 | - Identity provider                                                                                                                      |
| **SP**                  | - Service provider                                                                                                                       |


# Chapter 2: Security Credentials
---

| Concept               | Explanation                                                                                       |
| --------------------- | ------------------------------------------------------------------------------------------------- |
| **IAM Authorization** | - Granting users access<br>- Assigning permissions through policies                               |
| **MFA**               | - Provides increased security<br>- Requires unique authentication code to access the AWS services |

### Types of Security Credentials
| Types of Credentials              | Association                                                   |
| --------------------------------- | ------------------------------------------------------------- |
| **Email address and password**    | Associated with an AWS account (root)                         |
| **IAM username and password**     | For accessing the AWS management console                      |
| **Access and secret access keys** | Used with CLI and programmatic requests such as APIs and SDKs |
| **MFA**                           | Provides extra layer of security                              |
| **Key pairs**                     | Used for only specific AWS services                           |

# Chapter 3: IAM Implementation
---

| Concept                             | Explanation                                                                                                                                                                                                                                           |
| ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **IAM Groups**                      | - Collections of IAM users<br>- No default groups exist<br>- Cannot be nested<br>- Can belong to multiple groups                                                                                                                                      |
| **IAM Roles**                       | - Used to delegate access to AWS resources<br>- Provide temporary access<br>- Have permissions that are defined by the IAM policies and attached to the role, not to an IAM user or group                                                             |
| **Trust Policy**                    | - Specifies who is allowed to assume the role                                                                                                                                                                                                         |
| **How IAM determines permissions?** | - IAM checks for explicit deny policy<br>- If one does not exist, it then checks for explicit allow policy<br>- If neither, an access will be denied                                                                                                  |
| **IAM Policies**                    | - Formal statement of one or more permissions<br>- These are set of actions that one can or cannot perform<br>- Best practice is to attach the same policy to multiple IAM users, put the users in a group and attach the policy to the group instead |
| **Identity-based policies**         | - Permission policies that you can attach to principal or identity<br>- For IAM user, role, group<br>- Controls actions that you can perform on resources and under what conditions<br>- Can be managed or inline                                     |
| **Managed Policies**                | - Standalone<br>- Can be attached to multiple users, groups, and roles in AWS account                                                                                                                                                                 |
| **Inline Policies**                 | - Policies that you create or manage<br>- Embedded into a single user group or role                                                                                                                                                                   |
| **Resource-based Policies**         | - JSON policy document<br>- Control specific actions a specified principal can perform on that resource and under which conditions<br>- Are inline policies<br>- No managed resource-based policies<br>                                               |
