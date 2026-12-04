#### Step Functions
- Provides serverless orchestration for modern applications
- Orchestration centrally manages a workflow by breaking it into multiple steps, adding flow logic, and tracking the inputs and outputs between the steps

#### Using Step Functions
- Gives you the ability to reuse components and use different services in your application.
- Step functions does the following:
	- Coordinates existing AWS Lambda functions and microservices into applications
	- Keeps application logic separated from implementation

#### Core Concepts
- Step Functions are called state machines, and each step of your workflow is called a state
- Tasks perform work, either by coordinating another AWS service or an application that you can host basically anywhere.

#### Benefits
| Benefits         | Explanation                                                                                                                                                                                                                                                                                                                                            |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Productivity** | - Step Functions accelerates application development because you can define and manage the workflow of your application independently from its business logic<br>- Step functions provide ready-made steps (states) and built-in error handling for your workflow                                                                                      |
| **Agility**      | - Step Functions records a history each time it runs so that you can review all events in the sequence in one location.<br>- You can scale from one runtime to thousands of concurrent runtimes, especially when you use Step Functions with other serverless AWS resources. <br>- With Step Functions, you pay for only what you use when you use it. |
| **Resilience**   | - Step Functions supports automatic error handling for graceful exits<br>- It operates at scale, and you do not need to configure or manage its underlying resources.                                                                                                                                                                                  |

#### Features
| Benefits                    | Explanation                                                                                                                                                                                                                                                                       |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Automatic Scaling**       | Step Functions scales automatically to help ensure that the performance of your application workflow remains consistent as the frequency of requests increases.                                                                                                                   |
| **High availability**       | Has built-in fault tolerance and maintains service capacity across multiple AZs in each Region to protect applications against individual machine or data center failures.                                                                                                        |
| **Pay per use**             | You only pay for each transition from one state to the next. Billing is metered by state transitions.                                                                                                                                                                             |
| **Security and compliance** | It is integrated with IAM and recommends a least-privileged IAM policy for all of the resources used in your workflow. You can access Step Functions from VPC-initiated Lambda functions and other AWS services without traversing the public internet by using AWS PrivateLink.  |

#### Use-cases
- Data processing
- IT automation
- E-commerce
- Web-applications
