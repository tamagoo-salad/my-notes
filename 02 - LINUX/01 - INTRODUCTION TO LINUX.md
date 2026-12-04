## Chapter 1: What is Linux?
### I. Linux Operating System
#### Linux
- Is an OS that is freely distributable under the terms of General Public License (GPL)
- Open source since it provides the source code for the core functionality of the OS called **kernel**, and users can modify and expand it. 
- It is built to handle networking
- Provides system tools and utilities
- A modular and stable OS that is used as server OS and desktop OS

### II. Linux Distributions
#### Distributions (Distro)
- A packed version of Linux
- It includes the core OS functionality and additional complementary tools and software applications

## Chapter 2: Linux Components
### The Major Components of Linux
#### Major Components

| Components              | Purpose                                                                                |
| ----------------------- | -------------------------------------------------------------------------------------- |
| **Kernel**              | Provides the core functionality of the OS                                              |
| **Daemons**             | Provides extra support for the system or the user                                      |
| **Applications**        | Includes the programs such as text editors, web browsers, and databases                |
| **Data Files**          | Includes the user contents such as text files, music files, and image files            |
| **Configuration Files** | Contains settings for Linux, services, and applications that are stored in text files  |

#### The Linux Kernel
- A computer program that serves as a controller of everything in the OS
- It manages the *scheduling of processor time, memory allocations for the OS and for applications, and access to peripheral devices*
- Manages the running of multiple applications and the sharing of resources among multiple users.
- It is the middleman between the user and the OS

#### Daemons
- Computer programs that run in the background
- Not under the control of an interactive user
- Provides a service to other running programs

**Example of Daemons include the following:**
- `syslogd` when system or user applications generate messages, the `syslogd` daemon captures the messages and stores them to a file called a log.
- `sshd` handles SSH connections to the computer. This type of connection users encryption to secure the communication between the client and the server

#### Applications
- Is a software that provides a set of functions that help a user perform a type of task or activity.

#### Data Files
- Contains the information that programs use and can have different types of data
- Grouped in directories

#### Configuration Files
- Are a special type of file that contains initial settings or stores values for a system program


## Chapter 3: Linux User Interface
### I. Comparing CLI to GUI
#### Command Line Interface (CLI)
- Consume fewer hardware resources
- It can be automated with scripts
- Provides more options
- Most Linux servers use only the CLI

#### Graphical User Interface (GUI)
- Visual and intuitive to navigate
- Most user workstations use the GUI

### II. The Shell
#### Shell
- Interprets the command that you type and invokes the appropriate kernel component that runs the command. 
- Provides the command prompt

#### Shell Types

| Shell    | Description                                        |
| -------- | -------------------------------------------------- |
| **sh**   | The original Bounce shell for Unix                 |
| **bash** | The Bourne-again shell and the default Linux shell |
| **ksk**  | The KornShell, a common unix shell                 |

#### Bash Shell
- It is the default Linux Shell

## Chapter 4: Linux Docs
### I. Manual Pages
#### Manual Pages
- Also known as **man pages** that contains the documentation for Linux commands
- The man pages provide a brief summary of the purpose, syntax, and options that are associated with a particular command
- You access the man pages by using the **man** command

#### man command
- You view the manual pages for a command
- The following is common information that is displayed for a command:
	- **Name:** Describes the name and purpose of the command
	- **Synopsis:** The syntax of the command
	- **Description:** A detailed description of the command's usage and functions
	- **Options:** An explanation of the command's options


## Chapter 5: Linux Distributions
### I. Sources of major Distributions
#### Linux Distribution
- Includes the Linux kernel and the tools, libraries, and other software applications that the vendor has packaged. 
- Most widely used distributions are derived from the following sources:
	- **Fedora:** 
		- Red Hat, an IBM company, mainly sponsors this distribution
		- Used to develop, test, and mature the Linux OS
		- The source of the commercially distributed RHEL from the Amazon Linux 2 and CentOS distributions are derived
	- **Debian:**
		- The Ubuntu distro is derived from Debian, and Canonical Ltd. maintains it
	- **OpenSUSE:**
		- The German company SUSE sponsors this
		- Basis of the company's commercially supported SUSE Enterprise Linux offering

#### CentOS
- Standards for Community Enterprise OS
- Enterprise-class Linux Distribution
- Is derived from RHEL
- Was replaced by CentOS Stream as of December 2020
