# Linux Package Management

## 1. Technical Subject
Linux Package Management – APT and DPKG.

## 2. Fundamental Description
Package management is the process of installing, updating, removing, and managing software in Linux.

## 3. Core Principles

**1. APT (Advanced Package Tool)**
- Used to install and manage software packages.
- Automatically handles dependencies.

Important commands:
- `apt update` – Updates package lists.
- `apt upgrade` – Upgrades installed packages.
- `apt install` – Installs software.
- `apt remove` – Removes software.
- `apt purge` – Removes software and its configuration files.
- `apt search` – Searches for packages.
- `apt autoremove` – Removes unnecessary packages.

**2. DPKG (Debian Package Manager)**
- Used to manage individual `.deb` packages.
- Does not automatically resolve dependencies.

Important commands:
- `dpkg -i` – Installs a DEB package.
- `dpkg -r` – Removes a package.
- `dpkg -l` – Lists installed packages.
- `dpkg -s` – Displays package information.

## 4. Practical Application

**Update Package Lists**
```bash
sudo apt update
```

**Upgrade Installed Packages**
```bash
sudo apt upgrade
```

**Install Wireshark**
```bash
sudo apt install wireshark
```

**Search for Nmap**
```bash
apt search nmap
```

**Remove a Package**
```bash
sudo apt remove wireshark
```

**List Installed Packages**
```bash
dpkg -l
```

**Install a DEB Package**
```bash
sudo dpkg -i package.deb
```

**Fix Dependency Problems**
```bash
sudo apt --fix-broken install
```
