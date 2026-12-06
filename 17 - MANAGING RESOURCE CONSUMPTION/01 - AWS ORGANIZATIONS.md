# AWS Organizations
---
#### Key Features and Benefits
| Features and Benefits               | Descriptions                                                                                             |
| ----------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Policy-based management**         | Create service control policies (SCPs) that centrally control AWS services across multiple AWS accounts. |
| **Group account management**        | Create groups of accounts, and then attach policies to them                                              |
| **Account management through APIs** | Automate the creation and management of new AWS accounts                                                 |
| **Consolidated Billing**            | Review a combined view of charges incurred by all your actions                                           |
- Centrally managed access policies across multiple AWS accounts
- Controlled access to AWS services
- Automated AWS account creation and management
- Consolidated billing across multiple AWS accounts

#### Security with AWS Organizations
- Control access with AWS IAM
- IAM policies enable you to allow or deny access to AWS services for users, groups, and roles
- SCPs enable you to allow or deny access to AWS services

#### Organizations Setup
- Step 1: Create organization with your current AWS account as the management account. Add accounts to your organization by creating new accounts or inviting existing accounts to join.
- Step 2: Create organizational units (OUs) in your new organization and move the member accounts in those OUs
- Step 3: Create SCPs, which enable you to apply restrictions to what actions can be delegated to users and roles in the member accounts. 
- Step 4: Test your organization's policies. Sign in as user for each role in your OUs and see how the SCPs impact account access

![[Pasted image 20261013105222.png]]

#### Accessing AWS Organizations
- AWS Management Console
- AWS CLI
- AWS SDK
- HTTPS query