# Chapter 1: Introduction to Identity Management
---

| Concept                            | Explanation                                                                                            |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------ |
| **Identity Management**            | - Active administration of subjects, objects, and their relationships regarding access and permissions |
| **Identity Management Principles** | - Authentication<br>- Authorization<br>- Accounting                                                    |
| **Authentication**                 | - Refers to verifying the identity of a user                                                           |
| **Authorization**                  | - Giving authorized users specific access within an environment                                        |
| **Accounting**                     | - Establishing auditing measures by logs                                                               |

# Chapter 2: Authentication
---

| Concept                                       | Explanation                                                                                                               |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Authentication Factors**                    | - Something you know<br>- Something you have<br>- Something you are                                                       |
| **MFA**                                       | - An authentication method<br>- Requires multiple methods of authentication                                               |
| **Personally Identifiable Information (PII)** | - Any data that can be used to uniquely identify an individual                                                            |
| **Password Policies**                         | - Defines the rules that control how passwords are created and maintained                                                 |
| **Dictionary Attacks**                        | - A list of predefined words is used to attempt to log in to a system                                                     |
| **Rainbow table attack**                      | - Uses precomputed hashes of text passwords                                                                               |
| **Password Hash**                             | - A unique encrypted value <br>- Produced by taking the value of the text password and transforming it using an algorithm |


# Chapter 3: Tools and Services
---

| Concept                     | Explanation                                                                                                                                                                                                                    |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Password Manager**        | - Operate over a centralized authentication system<br>- Improves security by requiring extra login steps<br>- Allows password resets <br>- Used with specific credentials<br>- Store personal passwords on a local system      |
| **Single sign-on (SSO)**    | - Users log-in once and gain access to different applications<br>- Passwords are synchronized between two independent systems<br>- Systems are not in a trust relationship and do not belong to the same directory structure   |
| **AWS SSO**                 | - A cloud-based service that you can use to centrally manage SSO access to AWS accounts<br>- Including user permissions and AWS Organizations                                                                                  |
| **AWS SSO Common Features** | - One-click access to AWS accounts and cloud applications<br>- Ability to create and manage users and groups<br>- Compatibility with common cloud applications<br>- Compatibility with existing IAM roles, users, and policies |
| **Federated Users**         | - A type of SSO implementation that is used between web identities                                                                                                                                                             |
| **Amazon Cognito**          | - Provides user management, authentication, and authorization for your web and mobile apps<br>- You can use it by signing in with a user name and password through a third-party website                                       |
| **IAM**                     | - Helps you securely control access to AWS resources by using authentication and authorization                                                                                                                                 |


