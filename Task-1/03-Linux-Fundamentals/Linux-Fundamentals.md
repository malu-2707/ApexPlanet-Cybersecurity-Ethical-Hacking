# Linux Fundamentals

## 1. Technical Subject
Linux Fundamentals – File System Navigation, File Permissions, Package Management, and Networking Commands.

## 2. Fundamental Description
Linux is an open-source operating system widely used in servers, cybersecurity, and network administration. Kali Linux is based on Debian Linux.

## 3. Core Principles

### 1. File System Navigation
Used to move between directories and view files.

- `pwd` – Displays the current directory.
- `ls` – Lists files and directories.
- `cd` – Changes the current directory.

### 2. File and Directory Permissions
Controls who can read, write, or execute files.

- `chmod` – Changes file permissions.
- `chown` – Changes file ownership.

### 3. Package Management
Used to install, update, and remove software.

- `apt` – Manages software packages.
- `dpkg` – Installs and manages Debian packages.

### 4. Networking Commands
Used to check network connections and troubleshoot problems.

- `ifconfig` – Displays network interface information.
- `ping` – Checks connectivity between devices.
- `netstat` – Displays network connections and statistics.
- `traceroute` – Shows the network path to a destination.

## 4. Practical Application

Execute these commands in the Kali Linux terminal:

**File Navigation**
```bash
pwd
ls
cd Desktop
```

**File Permissions**
```bash
chmod 755 filename
chown username filename
```

**Package Management**
```bash
sudo apt update
sudo apt upgrade
dpkg -l
```

**Networking**
```bash
ip addr
ping -c 4 google.com
netstat -tuln
traceroute google.com
```

*Note: If `ifconfig`, `netstat`, or `traceroute` is unavailable, install the required packages (`net-tools` and `traceroute`).*
