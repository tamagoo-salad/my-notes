#  I. Well-architected Design Principles Details
---
#### Stop guessing capacity needs
|                             | Explanation                                                                                                                                                                                  |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Traditional Environment** | - When you make a capacity decision before you deploy a system, you might waste expensive idle resources<br>- You might also need to handle the performance implications of limited capacity |
| **Cloud Environment**       | - You don't need to guess your infrastructure capacity needs<br>- You can use as much or as little capacity as you need can scale up or down automatically                                   |

#### Test Systems ad productions scale
|                             | Explanation                                                                                                                                                                                                                                                        |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Traditional Environment** | - It is usually cost-prohibitive to create a duplicate environment solely for testing.<br>- Most test environments are not tested at live levels of production demand.                                                                                             |
| **Cloud Environment**       | - Create a duplicate environment on demand, complete your testing, and then decommission the resources<br>- Pay for the test environment only when it is running so that you can simulate your live environment for a fraction of the cost of testing on premises. |

#### Automate
|                             | Explanation                                                                                                                                                 |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Traditional Environment** | - On-premises environments have separate structures and components that require more work to automate (no common API for all parts of your infrastructure)  |
| **Cloud Environment**       | - Create and replicate your systems at low cost<br>- Track changes to your automation, audit the impact, and revert to previous parameters when necessary.  |

#### Provide for evolutionary architectures
|                             | Explanation                                                                                                                                                                                                                                                               |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Traditional Environment** | - Architectural decisions are often implemented as static, one-time events<br>- There might be only a few major versions of a system during its lifetime. <br>- As a business changes, initial decisions might hinder the ability to meet changing business requirements. |
| **Cloud Environment**       | - The capability to automate and test on demand lowers the risk of impact from design changes<br>- Systems can evolve over time so that businesses can take advantage of new innovations as a standard practice                                                           |

#### Drive architectures by using data
|                             | Explanation                                                                                                                                                                                                                               |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Traditional Environment** | - Architectural decisions are often chosen according to organizational defaults<br>- Datasets generally cannot be generalized<br>- Modes and assumptions to size your architecture are probably used                                      |
| **Cloud Environment**       | - Collects data on how your architectural choices affect the behavior of your workload<br>- Make fact-based decisions about how to improve your workload<br>- Use the data to inform your architecture choices and improvements over time |

#### Improve through game days
|                             | Explanation                                                                                                 |
| --------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Traditional Environment** | - You would exercise your runbook only when something bad happened in production                            |
| **Cloud Environment**       | - Test how your architecture and processes perform by scheduling game days to simulate events in production |