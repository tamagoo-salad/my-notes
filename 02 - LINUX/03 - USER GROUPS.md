## Chapter 1: Managing Users
### I. User Accounts
#### User Accounts
- Represents users on the system
- User information can be stored locally or on another server accessible through a network
- When information is stored locally or another server accessible through a network
- When information is stored locally, Linux stored it in the  `/etc/passwd` file
- Best practice is to assign one user per account
- Do not share account

`tail`
- It is a command that displays the last lines of a file. 
- By default, it displays the last 10 lines, but you can adjust the number of lines using the -n option
- Example: `tail -n 5 /etc/passwd`

`head`
- It is a command that displays the first lines of a file

`etc/passwd`
- The Linux stores the accounts in the `etc/passwd` file
- `mmajor:x:542536:584731::/home/mmajor:/bin/bash`
- **Username:** `mmajor`
- **Password Placeholder:** 542536
- **Home Directory:** `home/mmajor/bin/bash`
- **UID:** 542536:584731

### II. User Commands
`useradd`
- Options allow customization of the user account at the time of creation
- The comment field is often used to hold the user's full name

| Option | Description         | Example                          |
| ------ | ------------------- | -------------------------------- |
| -c     | Comment             | `useradd -c "new employee" jdoe` |
| -e     | Account expiration  | `useradd -e 2015-01-01 jdoe`     |
| -d     | Home directory path | `useradd -d /users/jdoe jdoe`    |

`usermod`
- Used to modify or change parts of or a whole existing user account

| Option | Description        | Example                      |
| ------ | ------------------ | ---------------------------- |
| -c     | Comment            | `usermod -c "John Doe" jdoe` |
| -e     | Account expiration | `usermod -e 2015-01-01 jdoe` |

`grep`
- It is a Linux command to search text.
- It can be used as follows to search for the word *hello* in the files that are located in `etc/passwd`
- `grep hello /etc/passwd`

`Pipe command: |`
- Redirects the output of the command to another command
- `ls /etc/passwd | grep hello: ls /etc/passwd` lists all the files in the `/etc/passwd` folder
- This redirects the result to the second command, grep, which searches for the word hello in the list of files

`userdel`
- Deletes a user account
- Uses the -r option to also delete the user's home directory
- Example: `userdel -r jdoe`

`passwd command`
- User passwords are set with the `passwd` command
- You must enter the password twice
- Users can reset their own passwords, and the root user can reset any user password
- No characters are echoed to the screen when the password is set

## Chapter 2: Managing Groups
### I. Groups
#### What are groups?
- Set of accounts
- Groups are a convenient way to associate user accounts with similar security needs
- For example, it is easier to grant permissions to a group of four users that to grant permissions individually to each of four users individually
- The storage location for groups is the `/etc/group` file
- `systemd-journal:x:190:ec2-user`
- **Group:** `systemd`
- **Group Password:** `x`
- **Group ID:** 190
- **Group Members:** `ec2-user`

### II. The group commands
#### The group commands

| Option     | Description                | Example                           |
| ---------- | -------------------------- | --------------------------------- |
| `groupadd` | Creates a new group        | `groupadd group`                  |
| `groupmod` | Modifies an existing group | `groupmod -n new_group old_group` |
| `groupdel` | Deletes an existing group  | `groupdel group`                  |

#### Add user to a group
- Adding a user to a group is a modification of a user, not a group
- To add a user to a group, you can use:
	- The `usermod` command
	- The `gpasswd` command
	- `-aG` append a user to a group without removing them from other groups. It is used in parallel with the `usermod` command

#### The `gpassword` command
- Used to administer the `/etc/group` file
- Usage: `gpasswd [option] GROUP`

| Option                                      | Description                              |
| ------------------------------------------- | ---------------------------------------- |
| **-a, --add**                               | Add USER to GROUP                        |
| **-d, --delete**                            | Remove the USER from GROUP               |
| **-M, --members USER1, USER2**              | Set the list of members of GROUP         |
| **-A,  --administrators AMIN1, ADMIN2,...** | Set the list of administrators for GROUP |

## Chapter 3: User Permissions
### I. Root User and Standard User
#### Root user vs. Standard User

| Root User               | Standard User                                 |
| ----------------------- | --------------------------------------------- |
| Access any file         | Access any files if given permission to do so |
| Change any file         | Control any files that the user owns          |
| Control services        | Limited access to manage the system           |
| Manage any account      |                                               |
| Manage hardware         |                                               |
| Manage the Linux Kernel |                                               |
| Manage the software     |                                               |

#### The caution with root
- Security best practice: Do not log in to the system with administrative permissions
- Log in as a standard user, and then elevate permissions only when necessary
- The root user is a powerful Linux account; mistakes can make the system inoperable
- The root user command prompt ends with #
- The standard user command prompt ends with $

#### The `su` command
- Log in as a standard user, and then elevate permissions to accomplish administrative tasks
- Be careful to exit the root context
- This stands for substitute user

| Command    | Description                                          |
| ---------- | ---------------------------------------------------- |
| `su root`  | Switches to root with the current user's environment |
| `su -root` | Switches to root with the root's environment         |
#### The `etc/sudoers` file
- Delegate specific commands to specific users by adding them to `etc/sudoers`
- The syntax is `users hosts=(user:group) commands`

| Example                                                                                    | Commands                                     |
| ------------------------------------------------------------------------------------------ | -------------------------------------------- |
| Allow members of the users group to shut down the local host                               | `%users localhost=/usr/sbin/shutdown -r now` |
| Allow members of the `devs` group all actions from any host without requiring any password | `%devs ALL=(ALL) NOPASSWD: ALL`              |
- Delegate specific commands to specific users by adding them to the `etc/sudoers` file
- Note: This must be edited by using the `visudo` command. It must not be edited directly

#### The `sudo`command
- A user can run all commands without any authentication that is needed on the host
- `-lU` option allows you  to see the delegated permissions
- The use of `sudo` permissions is logged at `/var/log/messages`
- A command that is run with `sudo` permissions is logged at `/var/log/secure`

#### Comparing `sudo` with `su`

| sudo                                                                        | su                                                  |
| --------------------------------------------------------------------------- | --------------------------------------------------- |
| Used to delegate a specific administrative task to a specific standard user | Used when all administrative permissions are needed |
| Users are prompted for their own password                                   | Users are prompted for the root password            |

## Chapter 4: IAM
### AWS Identity and Access Management
#### AWS IAM
- Used to manage users and access to resources
- You can create users, groups, and roles, and apply policies to control access to resources
- Access to IAM can be done through:
	- AWS Management Console, a web interface via browser
	- AWS CLI
	- AWS SDK

#### Policy
- Document that you can attach to a user or a group of users and define the permission to access resources.