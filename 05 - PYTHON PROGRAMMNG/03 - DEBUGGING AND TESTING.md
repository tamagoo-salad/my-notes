# Debugging
---
- Logging can be a useful tool for finding logical problems in a code
- Debugging is done to identify defects in the code itself. It is simple in concept and it has two parts: *Finding errors in your code, Fixing those errors*
- Can be complicated in practice
- Every language has tools for debugging to mitigate this challenge
- Types of debugging: *Static analysis, Dynamic analysis*

#### Python debugger
```
Python -m pdb <filename>
```

# Static Analysis
---
- Can be done continuously in the development process
- The Python interpreter includes a level of static analysis because it reports syntax and semantic errors. IDEs can help identify issues while you write the code
- It might consider factors such as proper nesting, function calls, and code complexity

| Advantages                                         | Disadvantages                                                                 |
| -------------------------------------------------- | ----------------------------------------------------------------------------- |
| You can identify the exact location of code issues | Manual analysis is time consuming                                             |
| It has a faster turnaround time for fixes          | Automation tools can produce false positives and false negatives              |
| Later tests have fewer issues                      | Automation might result in taking security for granted                        |
| Earlier detection of bugs reduces costs            | Automation is only as good as the parameters that are used to set up the tool |

# Dynamic Analysis
---
- Has done by analyzing running applications
- Most IDEs for Python include a *debugging mode*. In this mode, the application runs and a developer can execute code line-by-line, until a particular line of code is called, or until a variable has a value (equal, less than, greater than)
- An invaluable technique during dynamic analysis is to write out values and conditions happening in a running applications of a log file. 

| Advantages                                                                                                | Disadvantages                                          |
| --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| It identifies issues in a runtime environment (it could be a test server or a live version of a software) | Automation might result in taking security for granted |
| You can analyze applications even when you cannot observe  the actual code                                | You cannot guarantee full coverage                     |
| It can prove or confirm the false negatives that you identified from static analysis                      | It can be more difficult to isolate code issues        |
| It can be used with every application                                                                     |                                                        |

# Assertions
---
- Are conditions that check the values in the application
- Dynamic analysis uses assertion statements during runtime to raise errors when conditions certain conditions occur. 
```
def loguserage(age):
	assert age <= 0, "Invalid age was supplied"
```

# Log monitoring
---
- Keep track of errors in a running program.
- Keep records of the last time the program was run for later review, maybe to see what went wrong in a specific area.
- You get a full view of the applications as it is running.
- Can be exercised by a user and the developer can see inspect the log file for "real world" use of the application. 

# Software Testing
---

| Tests                 | Description                                                                                                                                                    |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Acceptance Tests**  | A formalized testing that considers used needs, business needs, and whether the software is acceptable for delivery to the final user.                         |
| **Systems Tests**     | A complete integrated application is tested. This level determines whether the software meets specific requirements.                                           |
| **Integration Tests** | Individual units are combined and tested as a group. You test the interaction between the different parts of the software so that you can identify the issues. |
| **Unit Tests**        | Smallest testable part of any software. It is the most basic level of testing. A unit usually has only one or a few inputs with a single output.               |
