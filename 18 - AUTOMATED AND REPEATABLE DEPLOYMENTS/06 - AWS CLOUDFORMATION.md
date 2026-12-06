# I. The Challenge of Cloud Deployment
---
#### Cloud Deployment Challenges
- Deploying rollouts across multiples geographical locations
- Debugging deployments
- Documenting all changes
- Updating live servers
- Having the ability to manage a rollback
- Managing dependencies on systems and subsystems
- Deploying repeatable and identical environments

# II. AWS CloudFormation
---
#### AWS CloudFormation
- Models and provisions cloud infrastructure resources
- Supports most AWS services
- Creates, updates, and deletes a set of resources as a single unit called a stack
- Detects changes, called drift, on a stack and individual resources
- Drift detection identifies which stack resources have configuration changes that were made outside of AWS CloudFormation management

#### Template
- A specification of the AWS resources to be provisioned

#### Stack
- A collection of AWS resources that were created from a template. You might provision a stack many times
- When deleted, the resources associated with a stack are deleted.

#### Template Structure
| Components        | Description                                                                                                                                                           |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Parameters**    | - Optional section of the template<br>- Includes name-value pairs<br>- These parameters can then be referenced later in the template                                  |
| **Mappings**      | - An optional section of the template<br>- Refer to the values of the AMIs in a Region because they differ by Region.<br>- Changes over time as new AMIs are released |
| **Resources**     | - Required section of the template<br>- Contains the AWS objects that you will create                                                                                 |
| **Init**          | - Enables you to deploy applications, files, and other resources onto your EC2 instances as part of the deployment process                                            |
| **WaitCondition** | - Coordinates resource creation                                                                                                                                       |
| **Outputs**       | - Optional section of the template<br>- Returns string values that are created by the template and that might be important to users.                                  |

#### AWS CloudFormation Designer
- A visual tool that enables you to create and modify AWS CloudFormation templates by using drag-and-drop interface

#### Launch and delete stacks
- AWS CloudFormation templates can be launched as stacks through:
	- AWS Management Console
	- AWS CLI
	- AWS APIs
- If an error is encountered when you launch a template, all resources are rolled back by default
- When stacks are deleted, resources are rolled back
	- You can optionally enable termination protection on a stack

#### Reference a parameter
- Use Ref intrinsic function to reference a named parameter
- Converts string, regardless of the type of the Parameter declaration

```
# Paramter
"KeyPairName": {
  "Type": "AWS:EC2::KeyPair::KeyName"
}

# Reference a parameter
"KeyName": {"Ref":"KeyPairName"}
```

#### Pseudo Parameters
- You can use the Ref intrinsic functions to access information about your runtime environment. 
- Pseudo parameters are predefined, so you do not need to specify them in the Parameters section  of your template

```
"Outputs" {
  "MyStacksRegion": {"Value": {"Ref": "AWS::Region"}}
}
```

#### Define mappings in a template
- Define lookup table of name-value pairs in a two-level map
- Combine multiple mapping tables together to create nested lookups
- Used commonly to look up current AMI values

#### CloudFormation::Init
- Provides access to metadata from EC2 instances
- You can use it with the `cfn-init` helper script
- `cfn-init` helps script:
	- Reads template metadata from the AWS::CloudFormation::Init key.
	- With this information, `cfn-init` can do the following actions on EC2 instances
		- Install packages
		- Manage groups and user accounts
		- Write files to disk
		- Run command
		- Enable or disable services
		- Start or stop services

#### User data versus CloudFormation::Init
| User data                                                                                                                              | CloudFormation::Init                                                                                                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| - Script file, as with individual instances<br>- Offers greater control<br>- Offers greater potential for error. Must be more cautious | - Can roll back automatically on failure<br>- Easier to manage than user data fields in CloudFormation templates<br>- Can attach metadata within the template<br>- Configsets allow multiple configs in a single CloudFormation::Init |

#### WaitCondition and WaitConditionHandle
- WaitCondition blocks the completion state of a stack until WaitConditionHandle is called or the timeout limit is reached
	- You can specify the number of successful signals that must be received before WaitCondition is fulfilled.
	- Default: 1
- You can signal success or failure by using the cfn-signal command

#### Define Outputs in a template
- Return values for resources that were created as part of the stack
- Use intrinsic functions to obtain values of resources in a stack

#### Additional AWS CloudFormation Stack Options
- Can specify additional options when you create an AWS CloudFormation stack, such as:
	- Preventing rollback on failure
	- Setting a stack policy to control stack updates
	- Enabling termination protection

```
aws cloudformation create-stack --stack-name NewStack --template-body file://path/to/template.yml --on-failure DO_NOTHING
```

#### Override for failed update rollbacks
- Continue rolling back an update to your stack, even after rollback has failed and is in the `UPDATE_ROLLBACK_FAILED` state
- Perform an override
	- Remedy the cause of the failed rollback
	- Instruct the AWS CloudFormation to continue rolling back the update

```
aws cloudformation continue-update-rollback --stack-name ExistingStack
```

#### Change Sets
- Change sets show the proposed changes to a stack before any implementation
- AWS CloudFormation compares submitted changes to the stack
- Engineers can view the changes to see what resources will be added, modified, or deleted
- The change set can then be applied to the stack to implement the changes

#### AWS CloudFormation best practices
**Planning and Organizing**
- Organize your stacks by lifecycle and ownership
- Reuse templates to replicate stacks in multiple environments
- Verify limits for all resource types

**Creating Templates**
- Do not embed credentials in your templates
- Use parameter types that are specific to AWS
- Use parameter constraints
- Use AWS::CloudFormation::Int to deploy software applications on EC2 instances
- Validate templates before you use them

**Managing Stacks**
- Manage all stack resources through AWS CloudFormation
- Create change sets before updating your stacks
- Use stack policies
- Use AWS CloudTrail to log AWS CloudFormation calls
- Use code reviews and revision controls to manage your templates