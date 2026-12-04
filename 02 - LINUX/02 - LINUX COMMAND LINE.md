## Chapter 1: Linux Command Prompt
### I. Command Syntax Example
#### Linux Command Structure
- **Command:** What you want Linux to do
- **Option:** Modifies the command
- **Argument:** What the command acts on

## Chapter 2: Useful Commands
`whoami`
- Used to show the current user's user name when the command is invoked

`id`
- Helps identify the user and group name and numeric IDs of the current user or any user on the server.

`hostname`
- This command displays the TCP/IP hostname
- The hostname is used to either set or display the system's current host, domain, or node name

`uptime`
- Indicates how long the system has been up since the last boot

`date`
- Displays the current time in a given format. 
- It can also set the system date.

`cal`
- It is used to display a calendar. 

`echo`
- Places specified text on the screen

`history`
- It displays the current user's history file
- ! + command number: !143 -> Displays the 143rd command in the history

`touch`
- Used to create, change, or modify timestamps on existing files

`cat`
- Used to show contents of files


## Chapter 3: Additional Commands
### I. Standard Input and Output
#### Standard Input
- Is the device through which input is normally received: *for example, a keyboard or scanner*

```
# Standard Input: 0
# 0 is the value that is used for standard input
< redirects the content of myfirstscript to the standard

cat 0 < myfirstscript
```

#### Standard Output
- Is the device through which output is normally delivered: *for example, the display monitor or a mobile device screen*

```
# ls -l lists the content of the current folder
Instead of displaying it on the console, the output of ls command is directed to the file folder.txt

ls -l 1>folder.txt
```

### II. Standard Error
#### Standard Error
- Is where a process can write error messages
- 2 is the value that is used for standard error

```
find / -name "*" -print 2>/dev/null
```