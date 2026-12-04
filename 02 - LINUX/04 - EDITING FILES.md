## Chapter 1: Vim Text Editor
### I. Introduction to Vim
#### Vim
- Default text editor for nearly all Linux distributions
- The user can customize Vim extensively:
	- Define personalized key mappings (macros)
	- Automate sequences
- GUI is optional in Linux
- Most Linux configurations are held in text files

#### Vim Modes
- Vim has no menu buttons
- Vim uses two different modes that react differently to keystrokes
	- **Command Mode:** Keystrokes issue commands to Vim
	- **Insert Mode:** Keystrokes enter content into the text file

### II. The Command Mode
#### Commands in Vim

| Keystroke    | Effect                                               |
| ------------ | ---------------------------------------------------- |
| **x**            | Delete the character at the cursor                   |
| **G**            | Move the cursor to the bottom of the file            |
| **gg**           | Move the cursor to the top of the files              |
| **42G**          | Move the cursor to the line 42 of the file           |
| **/keyword**     | Search the file for keyword                          |
| **y**            | Yank text (cut)                                      |
| **p**            | Put text (paste)                                     |
| **i**            | Move to insert mode                                  |
| **ZZ**           | Save changes and exit Vim                            |
| **X**            | Delete the character at the cursor                   |
| **Dd**           | Delete the line at the cursor                        |
| **U**            | Undo the last command                                |
| **/g**           | Global                                               |
| **:s/old/new/g** | Globally find old and replace with new               |
| **O**            | Enter insert mode and create a line below the cursor |
| **A**            | Enter insert mode and enter text after the cursor    |
| **h, j, k, l**   | Move cursor left, down, up, right                    |

### III. The Insert Mode
#### The Insert Mode
- Enters text into body of file
- Press ESC to exit insert mode and return to command mode
- Enter i, Enter your text, Press ESC to exit the insert mode

### IV. Quitting and Saving 
#### Commands for Quitting and Saving

| Common Command | Effect                           |
| -------------- | -------------------------------- |
| **:w**         | Save changes without quitting    |
| **:q**         | Quits vim                        |
| **:wq**        | Writes file and then quits Vim   |
| **:wq!**       | Writes file and forces quit      |
| **:q!**        | Quits Vim without saving changes |
| **i**          | Enter insert mode                |
| **ESC**        | Enter command mode               |
| **:**          | Enter Ex mode                    |
| **dd**         | Deletes the entire line          |
| **u**          | Undo the last command            |

#### Vimtutor
- A command to enter in the shell that opens a Vim documentation

## Chapter 2: GNU nano Text Editor
### I. The GNU nano Text Editor
#### GNU nano Text Editor
- Common text editor in Linux
- Not necessarily installed on every distribution
- nano contains many shortcuts
	- Use **CTRL + G** to see the list
- The common commands are located below the screen of the nano editor
 
#### Other nano commands

| Command     | Effect                                              |
| ----------- | --------------------------------------------------- |
| ^_          | Go to the line and column number                    |
| ^\          | Replace a string or a regular expression            |
| M-W         | Repeat the last search                              |
| M-^ or  M-6 | Copy the current line and store it in the cutbuffer |
| ^ E         | Move to the end of the current line                 |
| M-]         | Move to the matching bracket                        |
| M-< or M-,  | Switch to the previous file buffer                  |
| M-> or M-.  | Switch to the next file buffer                      |

## Chapter 3: gedit GUI-based Text Editor
### I. The gedit text Editor
#### gedit
- It is a GUI text editor
- Menu buttons available
- Available only if GUI is installed