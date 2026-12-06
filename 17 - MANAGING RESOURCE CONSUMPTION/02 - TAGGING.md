# Tagging
---
### Tag
- Is a key-value pair that can be attached to an AWS resource
- Enables you to identify and categorize resources

#### Tag Characteristic
| Characteristic                               | Notes                                                                                                                            |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| You can tag many resources during creation   | You must complete a separate tagging action after the resource is created.                                                       |
| Tag keys and values are case sensitive       | It is a best practice to use a consistent standard format.                                                                       |
| Some tags are built-in and cannot be removed | Tag names with aws:prefix are built-in                                                                                           |
| Some tags can be propagated                  | For example, a resource that is created as part of an AWS CloudFormation stack automatically inherits the aws:cloudformation tag |
| You can create multiple tags for a resource  | You can create up to 50 tags for each resource                                                                                   |
#### Example of Common Tags
- Environment (production, test)
- Application 
- Owner
- Department
- Cost center
- Purpose
- Stack

#### AWS Config and Tagging
- AWS Config provides a mechanism to enforce tagging on a resource:
	- Use the required-tags managed rule
	- Specify the required tag key (and optionally the required value)
	- Evaluates rules and identifies non-compliant resources

#### Parameters
- tag1Key - Key of the required tag
- tag1Value - Optional value of the required tag. Separate multiple values with commas

#### Tags in AWS CLI
```
# Create a tag
export TIMESTAMP='date'

aws ec2 create-tags --resources i-1234567890abcdef0
--tags "Key-SecurityCheck, Value=&TIMESTAMP"

# Query and filter based on a tag
aws ec2 describe-instances
--filter "Name=tag-key, Values=SecurityCheck"
--query 
"Reservation[].Instances[].[InstanceId, Tags[?Key=='SecurityCheck'].Value]"
```

#### Common Use Cases
- Simultaneously start or shut down instances that have a specific tag. 
- Enforce tagging requirements for corporate standards
	- Tag or terminate
	- Pseudocode
	
```
instances = describe-instances
for each instance in instances
	if !instance.tags.member_of("Required_Tag") then
		aws ec2 terminate-instance (instance)
	end if
end for
```

#### Enforcing tagging with IAM
- You can enforce the use of specific tags. Other tag-related scenarios that you can enforce by using IAM policy include:
	- Blocking and deletion of tags that are required by corporate standards
	- Disallowing the creation of new tags for specific existing resources
	- Requiring the use of encryption for any EBS volume that is created with a specific tag value

#### Tagging best practices
- Create business-relevant tag groupings to organize resources along technical, business, and security dimensions
- Always use more tags instead of using too few tags
- Always use a standardized, case-sensitive format for tags, and implement it consistently across all resource types
- Implement automated tools to help manage resource tags