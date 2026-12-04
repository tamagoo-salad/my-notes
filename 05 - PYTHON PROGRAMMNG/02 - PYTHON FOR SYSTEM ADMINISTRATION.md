### Benefits of System Administration
---
1. Increasing efficiency
2. Identify and resolve problems before the business is affected
3. Show the systems are stable and working smoothly

### Comparing os.system() and subprocess.run()
---
- os module has been deprecated and replaced by the subprocess module. 
- The module is still available

| os.system()                                                 | subprocess.run()                                                                            |
| ----------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| It runs in a subshell, which is usually Bash on Linux       | It does not use a shell. Instead, it tries to run a program with the given string as a name |
| Takes the given string and interprets the escape characters | You must pass in a list to run a command with arguments                                     |
| `Example: os.system("python -version")`                     | `Example: subprocess.run(["python", "-version"])`                                           |

### Why is subprocess.run() better then os.system()?
---

| Features                     | Description                                                                                                                                                                                          |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Safety**                   | Developers often pass an input string to os.system() without checking the actual commands. This practice can be dangerous. For example, a malicious user can pass in  a string to delete your files. |
| **Separate Process**         | Implemented by a class that is called *Popen*, which is run as a separate process.                                                                                                                   |
| **Additional Functionality** | Because subprocess.run() is really the Popen class, it is useful, new methods such as poll(), wait(), and terminate().                                                                               |


