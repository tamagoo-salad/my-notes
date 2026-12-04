# I. Amazon EBS Overview
---

| Concept                  | Explanation                                                                                                             |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| **Amazon EBS**           | - Persistent block storage volumes<br>- Automatically replicated within its AZ<br>- You can easily scale within minutes |
| **Amazon EBS Features**  | - Multiple volume types<br>- Snapshots<br>- Encryption                                                                  |
| **EBS Volume use cases** | - Boot volumes and primary storage for Amazon EC2 instances<br>- Data storage with a file system<br>- Database hosts    |
| **Snapshots use cases**  | - Create a backup for critical workloads<br>- Recreate EBS volumes<br>- Share and copy data                             |

# II. EBS Volume Types
---

| Concept              | Explanation                                             |
| -------------------- | ------------------------------------------------------- |
| **EBS Volume Types** | - SSD<br>- HDD                                          |
| **SSD**              | - Provisioned IOPS SSD<br>- General Purpose SSD volumes |
| **HDD**              | - Throughput Optimized HDD<br>- Cold HDD                |

##### Volume Type Comparison
|                           | Provisioned IOPS SSD (io2 Block Express)    | Provisioned IOPS SSD (io2)                  | Provisioned IOPS SSD (io1)                  | EBS General Purpose SSD (gp3)               | EBS General Purpose SSD (gp2) | Throughput Optimized HDD (st1) | Cold HDD (sc1) |
| ------------------------- | ------------------------------------------- | ------------------------------------------- | ------------------------------------------- | ------------------------------------------- | ----------------------------- | ------------------------------ | -------------- |
| **Volume Size**           | 4 GB - 64 TB                                | 4 GB - 16 TB                                | 4 GB - 16 TB                                | 1 GB - 16 TB                                | 1 GB - 16 TB                  | 125 GB - 16 TB                 | 125 GB - 16 TB |
| **Max IOPS/Volume**       | 256,000                                     | 64,000                                      | 64,000                                      | 16,000                                      | 16,000                        | 500                            | 250            |
| **Max Throughput/Volume** | 4,000 MBps                                  | 1,000 MBps                                  | 1,000 MBps                                  | 1,000 MBps                                  | 250 MBps                      | 500 MBps                       | 250 MBps       |
| **Price calculated by**   | GB per month and provisioned IOPS per month | GB per month and provisioned IOPS per month | GB per month and provisioned IOPS per month | GB per month and provisioned IOPS per month | GB per month                  | GB per month                   | GB per month   |

#### Use cases for EBS volume types: SSD
| Volume Types         | Purpose                                                                                                                                                                 |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Provisioned IOPS** | - I/O intensive workloads<br>- Relational databases                                                                                                                     |
| **General Purpose**  | - Throughput-oriented storage for large volumes of data that are infrequently accessed<br>- Scenarios where the lowest storage cost is important<br>- Not a boot volume |

#### Use cases for EBS volume types: HDD
| Volume Types             | Purpose                                                                                                                                                                 |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Throughput Optimized** | - Streaming workloads that require consistent, fast throughput at a low price<br>- Big data<br>- Data warehouses<br>- Log processing<br>- Not a boot volume             |
| **Cold**                 | - Throughput-oriented storage for large volumes of data that are infrequently accessed<br>- Scenarios where the lowest storage cost is important<br>- Not a boot volume |

# III. AWS CLI: Creating an EBS volume and attaching it to an EC2 instance
---
#### Creating an EBS volume and attaching it to an EC2 instance
- Creating an EBS Volume
```
$ aws ec2 create-volume \
	--size 90 \
	--availability-zone us-east-1a \
	--volume-type gp2
```

- Describing a new volume
```
$ aws ec2 describe-volume \
	--volume-ids vol-1234567abcdef0
```

- Attaching an EBS volume
```
$ aws ec2 attach-volume \
	--volume-id vol-1234567abcdef0 \
	--instance-id i-01474ef66b89480 \
	--device /dev/sdf
```


# IV. AWS CLI: Creating a snapshot of a volume
---
#### Creating a snapshot of a volume
- Creating a snapshot
```
$ aws ec2 create-snapshot \
	--volume-id vol-1234567abcdef0 \
	--description "This is my root volume snapshot"
```

- Copying a snapshot
```
$ aws ec2 copy-snapshot \
	--regiion us-east-1 \
	--source-region us-west-2 \
	--source-snapshot-id snap-1234567abcdef0
	--description "This is my copied snapshot"
```

- Proof of a copy
```
$ aws ec2 describe-snapshots \
	--snapshots-ids snap-0b33c2a7c2a7e4eec6 \
	--region us-west-2
```

# V. AWS CLI: Restoring a snapshot
---
#### Restoring a snapshot
- Restoring a snapshot
```
$ aws ec2 create-volume \
	--size 80 \
	--availability-zone us-east-1a \
	--volume-type gp2 \
	--snapshot-id snap-1234567890abcdef0
```

- Checking volume status
```
$ aws-ec2 desccribe-volume-status \
	--volume-ids vol-0c108c43c627cb26d
```

# VI. Managing EBS volume
#### Amazon Data Lifecycle Manager
- Automates the creation, retention, and deletion of snapshots
- Uses tags to identify EBS volumes to backup
- Uses a lifecycle policy to define the desired backup and retention actions
- Requires an AWS IAM role to allow the management actions

#### Creating the IAM role
- Creating a role
```
$ aws dlm create-default-role
```

- Creating a policy
```
$ aws dlm create-lifecylce-policy \
	--description "My backup policy" \
	--state ENABLED \
	--execution-role-arn \ 
	arn:aws:iam::197757065544:role/AWSDataLifecycleManagerDefaultRole \
	--policy-details file://policyDetails.json
```

- Viewing a policy
```
$ aws dlm get-lifecycle-policy \
	--policy-id policy-0b0ac162276313459
```