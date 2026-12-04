## Chapter 1: Navigating Files and Directories
### I. Files in Linux
#### Linux Files Discussions
- Commands, hardware, and directions are represented as files
- Most system configurations are in files

#### Linux File Names and Extensions
- File names are case sensitive
- They must be unique within the directory
- They should not contain / or spaces
- Extensions are optional and not necessarily mapped to applications
- **File systems** organize how files are stored on the hard drive. A file is located inside a directory

### II. File System Hierarchy Standard (FHS)
#### FHS and Functions
- Most Linux distros are this standard, but some might differ slightly or intentionally use a different file system.

| Directory | Function                                 |
| --------- | ---------------------------------------- |
| **/**         | Roots of the file system                 |
| **/boot**     | Boot files and kernel                    |
| **/dev**      | Devices                                  |
| **/etc**      | Configuration Files                      |
| **/home**     | Standard users' home directories         |
| **/media**    | Removable media                          |
| **/mnt**      | Network drives                           |
| **/root**     | Root user home directory                 |
| **/var**      | Log files, print spool, network services |

## Chapter 2: Commands for Managing Files and Directories
### I. The ls command
#### ls command
- Displays a list of files in a directory
- Different colors represent different types of files
- `ls dir` command lists the content of the `dir` directory
- You can list several multiple directories like `ls directory1 directory2`

#### Useful Options

| Option                    | Description                                    |
| ------------------------- | ---------------------------------------------- |
| **-l**                    | Long format (shows permissions)                |
| **-h**                    | File sizes reported in a human-friendly format |
| **-a**                    | Show all files including hidden files          |
| **-R**                    | Lists subdirectories                           |
| **-sort=extension or -X** | Sorts alphabetically by file extension         |
| **--sort=size or -s**     | Sorts by file size                             |
| **--sort=time or -t**     | Sorts by modification time                     |
| **--sort=version or -v**  | Sorts by version number                        |
| **-al**                   | Displays hidden files and the file's details   |

#### more command
- Used to view file contents that do not fit on one screen
- Loads entire contents of files before displaying results
- Can only scroll down
- Can be used in conjunction with other commands
- Usage: `more [-options] [-num] [+/pattern] [+linenum] [filename]`
- Options:
	- -d: displays information about how to navigate at the bottom of the screen
	- -f: Prevents line wrap
	- -p Clears the screen before displaying the content
	- Squeezes multiple blank lines into one line
- `num` number of lines to display
- `/pattern` String to find on the file
- `linenum` The line number where the content starts to display
- `file_name` Name of the file to display the content of

#### less command
- Displays file contents that do not fit on one screen
- Can scroll up and down through content
- Loads faster than because less does not load every page before it displays results
- Used mostly for large files
- Usage: `less [-options] filename`
- Options
	- -N: show line numbers
	- -X: displays the content after the last command and does not clear the screen when exiting
	- +F: Watches for file content changes

#### cp command
- Copies files and directories
- By default, the cp command overwrites existing files that have the same name
- `cp filename destination`
- `cp folderA/srcfile folderB/destfile`: copies the `srcfile` that is located in `folderA` to `folderB` and names it `destfile`
- `cp folderA/srcfile folderB/`: Copies the `srcfile` that is located in `folderA` to `folderB`
- `cp folderA/srcfile folderB/ folderC/destfile`: Copies the `srcfile` that is located in `folderA` to `folderB` and  `folderC` with the name `destfile`


| Option    | Description                                               |
| --------- | --------------------------------------------------------- |
| **cp -a** | Archive files                                             |
| **cp -f** | Force copy by overwhelming the destination file if needed |
| **cp -i** | Interactive: Ask before overwrite                         |
| **cp -l** | Link files instead of cocpy                               |
| **cp -L** | Follow symbolic links                                     |
| **cp -n** | No file overwrite                                         |
| **cp -R** | Recursive copy (including hidden files)                   |
| **cp -U** | Update: Copy when source is newer than destination        |
| **cp -v** | Verbose: Print informative messages                       |

#### rm command
- Deletes files
- If a file is write protected, a prompt will ask the user for confirmation
- Several files can be removed at once
- If you want to remove a complete directory, use the -r and -f option: `rm -rf dir`
- Usage: `rm [Options] filename(s)`
- If you want to remove a directory, use `rmdir`

#### mkdir command
- Creates new directories

#### mv command
- Moves a file from one directory to another
- Renames a file if the source and destination are the same
- Usage: `mv [OPTIONS] source destination`
- `mv file1 dir1`: Moves `file1` to `dir1`
- `mv dir1 dir2`: Moves `dir1` to `dir2`
- `mv file1 file2 dir1 dir2`: Moves ` file1, file2, and dir1 to dir2`; there can only be one target directory here, `dir2`
- `mv file1 dir1/file2`: Move`s file1 to dir1` and renames it to `file2`
- `mv file1 file2`: Renames` file1` as` file2`

## Chapter 3: Absolute versus Relative Paths
### I. Paths
#### Paths
- Define directories to be traversed to get to a particular resource
- In a GUI, you navigate by opening directories
- In a CLI, you also navigate through directories, but you specify them by name

### II. Types of Paths
#### Absolute Path
- Is the complete path to the resource from the root of the file system:
	- The absolute path to access the projects directory from the root of the file system
	- `Example: /home/userA/Documents/projects`

#### Relative Path
- Is the path to the resource from the current directory
	- The relative path to access the projects directory from the Documents directory
	- `Example: Documents/projects`