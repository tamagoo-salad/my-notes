## Chapter 1: What is a Process
### I. Programs
#### Program
- A program is a series of instructions given to a computer that *tells which actions the computer should take*
- Programs are usually of two kinds: *System Programs. Application Programs*

#### How a program is found
```
]$ echo $PATH
```

**When the command is run, the system:**
- Looks in the specified path
- Searches the $PATH variable for the executable file for the program corresponding to the command
- When the executable is found, the system loads the file into memory, schedules running time for it on the processor, and assigns it a process ID (PID)

### II. Process
#### Process
- Is a running program
- Is identified by PID
- Is viewed with multiple commands: `ps, pstree`

#### States of a Process
1. **Start**: The process  is created
2. **Ready:** The process is waiting to be assigned processor time
3. **Running:** The process is in progress
4. **Waiting:** The process is waiting for an event
5. **Stopped:** The process is finished running

#### Child process
- Some services and applications are complex and require more than one process to provide more functionality. These services spawn child process
- Also known as sub processes
- Often, child processes inherit most of attributes of the parent process


## Chapter 2: Basic Commands for Process Management
### I. The ps command
#### ps command
- AKA Process status
- Gives an overview of the current processes that will be running in your OS
- Displays: PID, Terminal Type (TTY), Time that the process has been running, Command (CMD)
- Usage: `ps [options]`
- Example `ps -f | grep sshd`

| Options           | Functionality                                           |
| ----------------- | ------------------------------------------------------- |
| **-e**            | Displays every current process                          |
| **-a**            | Displays all processes not associated with the terminal |
| **-r**            | Restricts to running processes only                     |
| **-ef**           | Views in full-format listing                            |
| **-fp  [number]** | Lists processes by PID                                  |
| **L**             | Lists all format specifiers                             |

### II. The pidof command
#### pidof 
- Displays the PID of a running program
- Usage: `pidof [options] programName`
- Example: `pidof sshd`

| Options | Functionality                                             |
| ------- | --------------------------------------------------------- |
| **-s**  | Returns only one PID                                      |
| **-c**  | Returns only the PIDs that are in the same root directory |
| **-w**  | Shows processes that do not show a command line           |
| **-S**  | Serves as a separator that is used between PIDs           |

### III. The pstree command
#### The pstree command
- Displays the current running processes in a tree format
- Helps identify parent (denoted by [ ]) and child processes denoted by { } processes
- Usage: `pstree [options] [pid, user]`

| Options | Functionality                                                                             |
| ------- | ----------------------------------------------------------------------------------------- |
| **-a**  | Shows arguments in the command line within the output                                     |
| **-p**  | Shows the PID, which will show in decimal numbers inside parentheses after a process name |
| **-c**  | Expands identical subtrees                                                                |
| **-n**  | Sorts by the same parent PID instead of process name                                      |

### IV. The top command
#### top
- Displays a real-time summary of system performance and utilization and lists the processes and threads active in the system
- Usage: `top [options]`
- The top command shows tasks (processes or threads) in one  of the following states:
	- **Running** is a process that is running on the CPU or present in the run queue
	- **Sleep** is a process that is waiting for an I/O operation to complete
	- **Stopped** Is a process that has been stopped by a job control signal or that is being traced
	- **Zombie** Is a child process whose parent process has been ended

| Option | Functionality                          |
| ------ | -------------------------------------- |
| -hv    | Displays usage and version information |
| -b     | Starts top in Batch mode               |

#### CPU Values on top
| Value        | Description                                           |
| ------------ | ----------------------------------------------------- |
| **us value** | Time spent running processes in user space            |
| **sy value** | Time spent running kernel space processes             |
| **id value** | Idle time                                             |
| **wa value** | Time waiting for I/O to complete                      |
| **hi value** | Time handling hardware problems                       |
| **si value** | Time handling software problems                       |
| **st value** | Time lost waiting for other CPU processes to complete |

#### Memory use and swap in top
- **Memory** shows the memory usage of the system
- **Swap space** is used like RAM  in a hard disk
- **RAM usage** gets close to full, and regions that are used less frequently are written over to swap space, where they wait  until retrieved 
- **KiB Mem** shows the physical memory and shows how much is free, used, and buff, or cache
- **KiB Swap** shows virtual memory and shows how much is free, used, and available. 

### V. The kill command
#### kill
- It explicitly ends processes usually when then process fails to quit on its own
- **Scenarios of Usage:** If you've ever tried to close a program and it doesn't close but freezes instead, you might have used the Task Manager to end the program. This command is very similar to that experience
- Usage: `kill [options] processID`

| Code | Name    | Function                                        |
| ---- | ------- | ----------------------------------------------- |
| **-9**   | **SIGKILL** | Stops any processes immediately                 |
| **-15**  | **SIGTERM** | Exits without immediately terminating           |
| **-19**  | **SIGSTOP** | Pauses the process and can use the command line |
### VI. The nice and renice commands
#### nice
- Launches a new process at a given priority
- The  range is -20 for highest priority and 19 for lowest priority
- Usage: `nice [options]`

#### renice
- This commands adjusts the  priority of a process that is already running
- Usage: `renice [options] cmd`

### VII. The jobs command
#### jobs
- Processes that the users start and manage that are identified by a job number.
- You use the jobs command to manage these processes
- `bg [job processes number or name]` to run in the background
- `fg [job processes number of name]` to run in the foreground

### VIII. The at and cron commands
#### at command
- Useful when having to run a task only once at a specified time
- Usage: `at [option]`

#### cron command
- Useful when running tasks  on a regular basis at a specified time
- Usage: `cron [option]`

### IX: crontab 
#### crontab
- Stands for cron table
- Made up of a list of commands, and is also used to manage this table
- The following fields make up the table:
	- Minute
	- Hour
	- DOM (Day of Month)
	- MON (Month)
	- DOW (Day of the week)
	- CMD (Command)