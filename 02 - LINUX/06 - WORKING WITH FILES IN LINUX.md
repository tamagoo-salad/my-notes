## Chapter 1: Important Commands
### I. The hash command
#### hash
- Displays a list of recently run programs, their location, and the number times they have run
- Information is maintained by command in a hash table
- Can be used to reset or modify hash table
- Location information includes the program's full path name
- Syntax: `hash [options] [-p pathName] [-dt] [commandName]`

| Options | Purpose                                                                   |
| ------- | ------------------------------------------------------------------------- |
| **-d**  | Deletes the location for `commandName` from the hash table                |
| **-l**  | Displays output in a format that can be  used as input to another command |
| **-p**  | Sets `pathName` as the full path location for `commandName`               |
| **-r**  | Empties the hash table                                                    |
| **-t**  | Displays the location of `commandName`                                    |

### II. The cksum command
#### cksum 
- Generates a checksum value for a file or stream of data
- Checks if a file is corrupted during transfer
- Displays a CRC and the byte count for a file
- Syntax: `cksum [FileName]`

### III. Find Command
#### find
- Searches a designated directory for files that match specific criteria
- Can be searched by:
	- Owner
	- File name
	- File size
	- File  modification data
- Can specify which directories to search to narrow the scope
- Can specify an action to take when the file is found
- Syntax: `find [directory to start from] [options] [what to find]`
- Example: `find /home/student01 -name fileA.txt`

| Option      | Description                            |
| ----------- | -------------------------------------- |
| **-name**   | Searches by file name                  |
| **-iname**  | Searches by file name but ignores case |
| **-user**   | Searches by file owner                 |
| **-type**   | Searches by file type                  |
| **-fprint** | Write output to a file                 |
| **-exec**   | Run a command                          |
| **-delete** | Delete the file                        |
#### Examples of the find command
`find . -iname fileA.txt`
- Searches for the file and starts in the current directory. 
- The search also ignores the case of the letters in the file name pattern

`find /home/student01 -user student01`
- Searches  for the files that student01 owns

`find /home/student01 -name *.jpg`
- Search for files with a file name extension of .jpg that starts in the given directory

`find /etc -iname ".conf" -mtime 7`
- Search for files with a file name extension of .conf that starts with the `/etc` directory
- The search should be case insensitive and return only those matching files that were  modified exactly 168 hours ago (7x24)

### IV. The grep command
#### grep command
- Searches the contents of a file for a particular text pattern of string and displays each occurrence
- Can also search files in the directory
- Provides options to control the search behavior and output
- Syntax: `grep <text pattern or string> <where to search>`

| Option                   | Description                                                               |
| ------------------------ | ------------------------------------------------------------------------- |
| **-i**                   | Ignore case                                                               |
| **-r**                   | Recursive searches                                                        |
| **-l**                   | List only file names                                                      |
| **-n**                   | Display line number                                                       |
| **-c**                   | Count of matching lines                                                   |
| **--files-with-matches** | Names of files that contain selected lines are written to standard output |

#### find and grep comparison

|                 | find                                   | grep                                                     |
| --------------- | -------------------------------------- | -------------------------------------------------------- |
| **Description** | Searches files based on given criteria | Searches file content for a given string or text pattern |
| **Use**         | Is used to locate files                | Is used to find a string in a file                       |
| **Output**      | Returns file names                     | Returns occurrences of a searched string                 |

### V. The diff command
#### diff
- Compares files line by line by line and displays the differences
- Valuable for comparing two files
- Output is called a diff

## Chapter 2: Links
### I. Links and inode
#### Links and inode
- Links are used to refer to the same file by using different names
- You can use it to access the same file from more than one location in the file system
- Every file has an *inode* object that uniquely identifies its data location and attributes
- Two types of links:
	- **Hard Link** Points to a file's inode
	- **Symbolic Link** Points to the original file name or a hard link

### II. Hard Link and Symbolic Link
#### Hard Link
- Points to the original file's inode
- Cannot reference a directory
- If the original file is deleted, its data still exists until the hard link is deleted
- Syntax for creating a hard link: `ln [options] [original file name] [link name]`
- Example: `ln /home/userA/dev-project.txt /devprojects/dev-data.txt`

#### Symbolic Link
- Points to an **original file name or a hard link**
- Can point to a directory
- If the original file is deleted, the soft link is broken until you create a new file with the original name
- Syntax for creating a hard link: `ln -s [options] [original file name] [link name]`


## Chapter 3: Linux Compression Utilities
### I. The tar command
#### tar
- Bundles a collection of files into a single archive file for easier copying or downloading
- Created bundle is called a `tarball`
- Contents of an archive file can optionally be compressed
- The command is also used to unbundle an archive file
- For example:
	- To bundle and compress file1, file2, and file3 into a file called tarball.tar:
		- `tar -cvf tarball.tar file1 file2 file3`
	- To unbundle or extract files from the `tarball`:
		- `tar -x tarball.tar`

#### Common tar options

| Options | Decription                                                                     |
| ------- | ------------------------------------------------------------------------------ |
| **-x**  | Extracts the contents of a tarball                                             |
| **-z**  | Compresses the contents of a `tarball` by using the `gzip` utility             |
| **-f**  | Specifies the name of the tarball                                              |
| **-v**  | Produces verbose output by showing file names while the `tarball` is processed |

### II. The gzip command
#### gzip
- Compresses or decompresses files, including `tarballs`

### III. The zip and unzip commands
#### zip and unzip
- The zip and unzip commands are used to compress and decompress folders, respectively

