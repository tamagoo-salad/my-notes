## SOFTWARE MANAGEMENT IN LINUX
### I. Managing Software
#### Linux Distributions have different approaches for managing software

| Red Hat Method                                                | Debian                                                    | Install from the Source Code                                         |
| ------------------------------------------------------------- | --------------------------------------------------------- | -------------------------------------------------------------------- |
| Red Hat Package Manager (RPM) is used to manage software      | The dpkg package manager is used to manage software       | A GNU Compiler Collection (GCC) compiler is used to compile the code |
| Software packages have an .rpm file extension                 | Software packages have a .deb file extension              | Compiler turns human-readable code into machine-readable code        |
| The YUM utility is a commonly used front-end interface to RPM | Advanced Package Tool (APT) is often used as a front end. | Compiled package can then be installed                               |
| Amazon Linux 2, Red Hat Linux, and CentOS use this method     | Debian and Ubuntu use this method                         |                                                                      |
**YUM** - Yellow Dog Updater, Modified

#### Package Manager Packages
- Software in Linux System is maintained using a package manager such as YUM or RPM
- A package manager installs, updates, and deletes software that is bundled in a package
- A package contains everything that is needed to install the software, including the precompiled code, documentation, and install instructions

#### Package managers maintain the software through its lifecycle
- Install
- Update
- Inventory
- Uninstall

#### Packages contain everything that is needed to install the software
- Precompiled code
- Documentation
- Installation Instructions

### II. Repositories
#### Repositories
- Servers that contain software packages
- It can be:
	- Online at  a vendor site, which the vendor manages
	- On an internal server, which your administrators manage
	- On the local HDD of the system

- Repositories available to a package manager are typically defined in a configuration file
- The following are examples of Amazon Linux 2 repositories managed by AWS:
	- **amzn2-core** - The main repository containing the latest software packages for the core OS components
	- **amzn2extra-docker** - The repository containing extra software packages specifically for Docker-related components

### III. YUM package Manager
#### Using the YUM Package Manager
- Can be used to install, update, and remove software packages on Linux Distributions based on Red Hat Linux
- It also includes commands to list the installed software packages and manage repositories

| Commands                                    | Purpose                      |
| ------------------------------------------- | ---------------------------- |
| `yum update <package name>`                 | Updates software             |
| `yum list installed`                        | Inventory installed software |
| `yum remove <package>`                      | Uninstalls a software        |
| `yum -y install <package name>`             | Install a software           |
| `yum list installed \| grep <package name>` | Display specific packages    |

### IV. Install software from source code
#### Installing software from source code
1. **Download the source code package**  - Software source code packages are typically compressed archive files called a tarball
2. **Unarchive the package file** - Decompress the installed package via tar command
3. **Compile the source code**- A GCC compiles can be used to compile the source code into binary code
4. **Install the software** - Once the source code has been compiled, install the software by following the instructions that are typically included in the package.

#### File retrieval utilities

| wget                                           | curl                                                                                      |
| ---------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Can do recursive download                      | Download a single resource only                                                           |
| Supports HTTP, HTTPS, and FTP protocols        | Supports HTTP, HTTPS, FTP, and many other additional protocols (FTP AND FILE for example) |
| Performs retries over an unreliable connection | Runs on more platforms than `wget`                                                        |

**Notes**
- With `wget`, you can download a single resource or multiple resources recursively that reside under a given uniform resource locator (URL). It also automatically tries to resume a download if the network connection is broken
- curl can download only a single resource at a time. But it supports more protocols and runs on more platforms than `wget`. For example, curl supports the FILE protocol, which you can use to retrieve a file from the local file system.

#### Installing the AWS CLI
```
# Download the AWS CLI installation using the curl command
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip"-o "awscliv2.zip"

# Unzip the Installation File
unzip awscliv2.zip

# Run the installation program
sudo ./aws/install
```

