## Chapter 1: What is a script?
### I. What are scripts
#### Script
- Text files of commands and related data
- When text files are processed, the commands are run
- Scripts can be set as schedules tasks by using cron
- Automation allows scripts to run more quickly that if they are run manually
- Scripts are consistent due to automation removing the potential for manual errors

#### Shell scripts
**The process of creating a script**
1. Create a script by using a text editor
2. Set the script permissions to run
3. Use ./ to run the script

Note: You can use Amazon EC2 user data script

## Chapter 2: Basic Scripting Syntax
### I. Introduction to scripting syntax
#### The # character
- Bash ignores lines that are preceded with #
- It is used to define comments or notes to the user that might provide instructions or option

#### The #!/bin/bash and comments
- The #! is referred to as a *shebang*
- The first line defines the interpreter to use 
- Scripts mush begin with the directive for which shell will run them
- The location and shell can be different
- Each shell has its own syntax, which tells the system what syntax to expect

#### Declare a Bash Variable
```
[ec2-user]$ cat > displayName.sh
#!/bin/bash
NAME='Kevin Carl'
echo $NAME
[ec2-user]$ ./displayName.sh
Kevin Carl
```

### II. Useful Commands
#### Other Useful Commands

| Command | Description                         |
| ------- | ----------------------------------- |
| subStr  | Gets the substring of a string      |
| +       | Adds two numbers or combine strings |
| file    | Opens a file                        |
| read    | Reads a user input                  |
#### Operators
```
#!/bin/bash
sum=$(($1+$2))
echo $1 + $2 equals $sum
```

#### Arguments
- Values that you want your scripts to run on
- Passed to the script by including them in a script invocation command separated by spaces
```
#!/bin/bash

sum=$(($1+$2))
echo $sum

[ec2-user]$ ./math.sh 3 8
11
```

#### Conditional Statements
- Runs a command or block of commands only if a specified condition is satisfied

```
#!/bin/bash
# Copy file1 from the current directory to /tmp.
cp file1 /tmp

# Delete file1 from the current directory
# if the copy was successful.

if [ $? -eq 0 ]
then
	rm file1
else
	echo "No such file."
fi
```



## Chapter 3: Logical Control Statements
### I. Logical Control Statements
#### if statements
- must end with fi keyword
-   If the first command succeeds with an exit code of 0 (success), then the subsequent command runs

#### if-elif-else statement
- elif means else if
- -gt means greater than
- -lt means less than
- -eq means equal 
- -ne not equal
- -ge greater than or equal to
- -le less than or equal to
```
#!/bin/bash
# Compares $1 and $2

if [ $1 -gt $2 ]
then
	echo "the first number is greater then the second number"
elif [ $1 -lt $2 ]
then
	echo "the second number is greater then the first number"
else
	echo "the two numbers are equal"
fi
```

#### The test command
- Checks file types and compare values
- Conditions are tested, and then the test exits with a 0 for true and a 1 for false
```
#!/bin/bash
# Compares two values

test 100 -lt 99 && echo Yes || echo No
```

#### Loop Statements

| Loop Statements | Function                                                                           | Specifications           |
| --------------- | ---------------------------------------------------------------------------------- | ------------------------ |
| **for**         | Loops the command a specified number of times                                      | Bracketed by do and done |
| **while**       | Continues running as long as the condition is true                                 | Bracketed by do and done |
| **until**       | Similar to the while statement. It runs the code until the conditions becomes true | Bracketed by do and done |

#### break
- Used with loops to better manage their conditions
	- break: Stop running the entire loop
	- continue: if a condition is met, break out of the current iteration but continue the loop
```
#!/bin/bash
# The while loop

counter=1
while [ $counter -le 10 ]
do
	echo $counter
	((counter++))
	if [ $counter = $1 ]
	then
		break
	fi

done
echo "loop exited"
echo "counter equals $counter"
```

#### continue
- Terminates the current loop iteration and returns control back to the top of the loop
```
#!/bin/bash
# The continue statement

 counter=1
while [ $counter -le 10 ]
do
	echo $counter
	if [ $counter = $1 ]
	then
		((counter++))
		echo "Skipping the rest of the loop"
		continue
	fi
	((counter++))
	echo "Completed all loop commands"
done
echo "loop exited"
echo "counter equals $count
```

### II. Boolean Commands
#### true and false commands
- Used with loops to manage their conditions
 - These commands return predetermined exit status (either a status of true or a status of false)

### III. The exit command
#### exit
- Causes script to stop running and exit to the shell
- Useful in testing
- Can return code status. Each code can be associated to a specific error
	- exit 0: The program has completed without any error
	- exit 1: The program has an error
	- exit n: The program has a specific error
- $? is a command to get the processing status of the last command that ran
```
#!/bin/bash
touch myfile.txt
if [ $? -eq 0 ]
then
	echo "File created"
	exit 0
else
	echo "Error encountered when creating the file"
	exit 1
fi
```

### IV. Command Substitution
#### Command Substitution
- Commands can be placed in the syntax of other commands
- Commands are surrounded by backticks
- Commands can be useful in scripts
```
#!/bin/bash

echo “Hello $USER!”
echo “Today’s date is : `date`”
```

## Chapter 4: Run a shells script
### I. Running a Script in Bash
#### Running a script in Bash
- Searches for executable by using the $PATH variable. 
- Bash assumes that any runnable command or script will be along the path
- If the script is not along the path, then precede the executable name with ./