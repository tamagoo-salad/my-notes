# I. Variables
---
#### Example 1: Writing a greeting
```
#!/bin/bash

FIRST_NAME='Kevin Carl'
LAST_NAME=Ricafort

echo Hello $FIRST_NAME $LAST_NAME
```

#### Example 2: Using user input
```
#!/bin/bash

echo What is your first name?
read FIRST_NAME
echo What is your last name
read LAST_NAME

echo Hello $FIRST_NAME $LAST_NAME

```


# II. Positional arguments
---
#### Positional Arguments
- Arguments are specific positions 
- Commands can take in arguments at a specific position, counting from one (0 is reserved for the shell)

```
#!/bin/bash
echo Hello $1 $2


# In the CLI
./file.sh Kevin Carl Ricafort


```

# III. I/O Redirection
---
#### Output Redirection
| Commands | Function               |
| -------- | ---------------------- |
| >        | Symbol to write a file |
| >>       | To append to a file    |

# IV. Logical Operators
---
#### If-Else Statements
```
# The ${1,,} ignores case sensitivity
if [ ${1,,} = kevin]; then
	echo "Good day, engineer! Have a good day!"

elif [ ${1,,} = help ]; then
	echo "Just enter your username!"

else
	echo "I don't know who you are"

fi
```

# V. Case Statements
---
#### Case Statements
- Checking for multiple values
- It is easier to read

# VI. Arrays, Loops, Function
---
#### Arrays
- Collection of items
```
MY_LIST=(one two three four five)

# Print the elements in the array
echo ${MY_LIST[@]}

# Print the first element in the list
echo ${MY_LIST[0]}
```

#### For Loops
```
for item in ${MY_LIST[@]}; do echo -n $item | wc -c; done
```