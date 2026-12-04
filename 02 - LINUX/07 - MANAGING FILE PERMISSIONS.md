## Chapter 1: View and Change File Permissions
### I. Linux Permission Types
`-rxw`
- **Read (r):** Opening and read a file
- **Execute (x):** Ability to run the file
- **Write(w):** Ability to change the content

### II. Permission Modes
#### chmod
- The user can change the permission of a file
- You must be a superuser or the owner of a file or directory to change its permissions

#### Absolute Mode
- Use numbers to represent file permissions. This mode is the most commonly used to set permissions

#### Symbolic Mode
- Use a combination of letters and symbols to add permissions or to remove and set permissions

#### Understanding the different Permissions
- **User:** Can create a new file or directory. The file's ownership is set to the `userID` of the user who created the file
- **Group:** A user group can contain multiple users. Users who belong to that group will  have the same Linux group permissions to access the file. Every file is also associated with one group name, which is called the *group owner*
- **Other:** Other ownership means that the user did not create the file and does not belong to a user group that could own the file. 

#### chown command
- Should be used to change the ownership of a file
- Syntax:  `chown [options] user[:group] file(s)`


## Chapter 2: Symbolic and Absolute Representations of File Permissions
### I. chmod command in symbolic mode
#### symbolic mode

| Identity          | Permission  | Operator                                  |
| ----------------- | ----------- | ----------------------------------------- |
| u (user or owner) | r (read)    | + Grants a permission                     |
| g (group)         | w (write)   | - Removes a permission                    |
| o (other)         | e (execute) | = Removes a permission and sets a new one |

### II. chmod command in absolute mode
#### absolute mode

| Permission      | Value |
| --------------- | ----- |
| Read            | 4     |
| Write           | 2     |
| Execute         | 1     |
| All permissions | 7     |
