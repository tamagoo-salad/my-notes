
# Python Programming
---

| Concept                                | Explanation                                                                                                                                                                                                                                        |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Why Python?**                        | - The interpreter enables fast exploratory programming<br>- Dynamic typing makes it easy to write quick scripts<br>- Simple<br>- Supports OOP, Structural, and functional programming styles<br>- Works with different OS                          |
| **Integrated Development Environment** | - Syntax highlighting<br>- Code completion<br>- Debugging<br>- Version control                                                                                                                                                                     |
| **AWS Lambda**                         | - Upload your code to AWS Lambda<br>- Set up your code to trigger from an event<br>- Runs code when triggered, and uses only the compute resources that are needed<br>- Pay for the compute time the you use<br>- Multiple languages are supported |
| **Identifiers**                        | - Entities like class, functions, and variables<br>- Differentiates one entity from another<br>- Can be any length                                                                                                                                 |
| **Functions**                          | - Tells a computer to do a specific task<br>- Takes arguments, which are information that the function uses to do its specific task                                                                                                                |
| **Data Types**                         | - Determine what kind of data is stored in an object                                                                                                                                                                                               |
| **Mutable Data Types**                 | - List<br>- Set<br>- Dictionary<br>- Byte array                                                                                                                                                                                                    |
| **Immutable Data Types**               | - Integers, floats, complex<br>- Strings<br>- Tuples<br>- Frozen sets                                                                                                                                                                              |

# Flow Control
---
#### Flow Control
- Is the order that individual statements, instructions, or function calls of an imperative program are run or evaluated.
- Control is the order that the interpreter runs the code

#### Loops
- Run a block of code repeatedly
- While loop is a technique used to make a loop as long as a certain condition is met
- For loop is a loop that runs for a number of times

#### While Loop
- Runs indefinitely, so you must put a condition for the loop to stop

```
counter = 0

while counter <= 3:
	print("I love learning Python!")
	counter = counter + 1
```

#### For loop
- Reads each element and do a certain task
```
for num in [1, 2, 3]:
	print(num)
```

#### List
- Is a mutable data type and can contain multiple data types

#### Dictionaries
- Contain immutable keys, which are associated to their values. Keys must be immutable data types
- Dictionaries can be nested inside each other

```
# Retrieve the value in a dictionary
myDict.get("key")
myDict["key"]
```

# Functions
---
#### Functions
- A named sequence of statements that belong together
- Helps you organize programs into chunks that how you think about the solution to the problem. 
- First, define the function. Name it and put placeholders for arguments. Indent lines of code inside the function, like code in loops.

#### Types of Functions
- No argument taken, no return given
- Take argument or arguments, no return given
- No argument taken, returns something (fruitful)
- Takes arguments or arguments, returns something (fruitful)

```
def demo(x):
	y = x + 3
	return y

print(demo(3))
```


# Modules and Libraries
---
#### Modules
- Separate Python files that can be imported into other Python applications
- Importing modules makes it possible to reuse codes

#### Libraries
- Collection of modules
- By putting modules into libraries, it is possible to import a large amount of programming capability quickly

#### Standard Library
- Collection of script modules that a Python program can access
- Simplifies the programming process and reduces the need to rewrite commonly used commands
- Python libraries can also consist of modules that are written in C
- Contains built-in modules to access such functionality as time, getting system information, querying system, and many more

#### Creating modules
- Create a file name with a  `.py` extension
- Add your code to define some functions
- You can now import your created module in other Python files and use the code defined in the module

#### File Handlers
- Use the built-in open() function
- Two arguments both strings and the file mode return a file handler or object that represents that file
- Can read data from the file or write data to the file. 
- They can also pass data to other functions that can do so on your behalf
- Must be closed after use by calling the attached .close() function

#### Exception Handling
- Another form of flow control
- When an error occurs, instead of failing and quitting the program, you can use a try/except block.
- You must specify the exception that you expect might occur

#### OS Module
- Part of Python standard library
- Provides OS functionality. The output of the module depends on the underlying OS, with generally the same inputs.
- Common capabilities in the OS module are environment variable information, file manipulation, directory traversal, and process management
- Programs that import and use the OS module are generally more portable between different platforms

#### JSON
- Standard file format that transmits data objects
- Language independent
- Serializes objects, which means that it turns code into a string that can be transmitted over a channel
- Make large amount of data into strings and then put them back into their correct data type
- Takes float and turns it into a string so that the information can be sent easily. Then, it turns the string back into a float when the information is received
- This technique is especially useful when you have more than one data type in a dataset. You can translate your Boolean, Integer, Float, and String to a single string
- You can store the information in  a file or a webpage
- When the data is retrieved and turned back, they are still the same data types

| JSON Functions      | Purpose                                                                              |
| ------------------- | ------------------------------------------------------------------------------------ |
| **dump and dumps**  | Turns various kinds if structured data into a string, which can be written to a file |
| **load and loads**  | Turns a string back into structured data                                             |
| **dump and load**   | Work directly with files                                                             |
| **dumps and loads** | Work with string                                                                     |
```
import json
json.dumps(5)

json.dumps([1, 'string', 3])
json.loads('[1, "string", 3]')
```

#### pip
- Package manager for Python, and it is similar to apt in Linux
- It is used to install third-party packages. A package holds one or more Python modules that you can use in your code
- It is installed along with Python