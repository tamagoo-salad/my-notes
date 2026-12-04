## Chapter 1: Bash Shell
### I. The Linux Shell
#### Shell
- A shell accepts and interprets commands
- A shell is an environment in which commands, programs, and shell scripts run
- Allows the user to interact with the computer OS
- Two functions of shell: *Command Interpreter, Program Interpreter*

#### Bash
- Default shell in Linux
- It offers and efficient environment for interacting with the OS and scripting
- Programming language for running commands

## Chapter 2: Shell Variables
### I. Shell Variables
#### Variables
- It is used to store values
- Character strings to which you can assign a value and manipulate contents.
- Rule: *You cannot add space e.g. restart_student = Kevin*

## Chapter 3: Displaying Shell Variables
### I. Displaying Shell Variables
#### echo
- It is a command that is used to display and view output from environment variables or system-wide variables
```
]$ echo $VARIABLE_NAME
]$ echo $(VARIABLE_NAME)

Note: Both formats are valid usage of echo
```

## Chapter 4: Environment Variables
### I. Environment Variables
#### Environment Variables
- These are structurally the same
- System wide, and all child processes and shells inherit them
- You can pass information about the current environment to a program running
```
]$ KEY=VALUE
```

#### Common Environment Variables

| Environment Variables | Description                            |
| --------------------- | -------------------------------------- |
| **$HOME**             | Defines the user's home directory      |
| **$PATH**             | Indicates the location of the commands |
| **$SHELL**            | Defines the login shell type           |
| **$USER**             | Contains the user's system name        |

## Chapter 5: Understanding the Bash Environment and env command
### I. The env command
#### env command
- Prints a list of environment variables or run another utility in an altered environment
- If you run the env command without any options, it will display the variables in your current environment

#### Outputs from the env command

| Outputs from the env command | Description                           |
| ---------------------------- | ------------------------------------- |
| **XDG_VTNR**                 | Specifies the virtual terminal number |
| **XDG_SESSIONS_ID**          | Specifies the session ID              |
| **HOSTNAME**                 | Specifies the name of the computer    |
| **SHELL**                    | Specifies the shell path              |
| **TERM**                     | Defines the terminal handling         |
#### The Initialization Process for Bash Environment Files
P1: User Logs in
P2: Default system shell starts
P3: /etc/profile file is run
P4: User provides a login shell
P4: /home/user/.bashrc file is run
P5: User starts another interactive shell
P6: /home/user/.bashrc file is run

**The /etc/profile file** 
- Contains system-wide environment configurations and startup scripts for login setup
- The command line prompt is set within this file
- All configurations that you want to apply to all system users' environments should be added to this file

**The /etc/bashrc file**
- Contains system-wide functions and aliases, including other configurations that apply to all system users
## Chapter 6: The alias command
### I. Aliases
#### Aliases
- You can define new commands by substituting a long command with a short one
- Can be set temporarily in the current shell, but it is more common to set them in the user's **.bashrc** file so that they are permanent

```
Syntax: alias alias_name='command'
Example: alias ll='ls -l'
```

#### The unalias command
- Removes the configuration alias if it is not configured in the .bashrc file
```
Syntax: unalias [alias_name]
Examle: unalias ll
```

#### Add an alias to the .bashrc file
- Aliases can be added to the .bashrc file
```
Syntax: nano ~./bashrc
```