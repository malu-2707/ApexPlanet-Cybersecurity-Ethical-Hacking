# Nmap TCP Scanning

## 1. Technical Subject

Nmap TCP Scanning – TCP Connect Scan and SYN Scan.

## 2. Fundamental Description

Nmap is a network scanning tool used to identify open ports, running services, and active devices.

## 3. Core Principles

**1. TCP Connect Scan (-sT)**
- Completes a TCP connection to check whether a port is open.
- Example: `nmap -sT 192.168.56.101`

**2. TCP SYN Scan (-sS)**
- Sends SYN packets to identify open ports without completing the full connection.
- Example: `sudo nmap -sS 192.168.56.101`

**3. Service Version Detection (-sV)**
- Identifies running services and their versions.
- Example: `nmap -sV 192.168.56.101`

**4. OS Detection (-O)**
- Attempts to identify the target operating system.
- Example: `sudo nmap -O 192.168.56.101`

## 4. Practical Application

**1. Check Target Connectivity**
```bash
ping -c 4 192.168.56.101
```

**2. Perform TCP Connect Scan**
```bash
nmap -sT 192.168.56.101
```

**3. Perform SYN Scan**
```bash
sudo nmap -sS 192.168.56.101
```

**4. Detect Service Versions**
```bash
sudo nmap -sV 192.168.56.101
```

**5. Detect Operating System**
```bash
sudo nmap -O 192.168.56.101
```

**6. Save Scan Results**
```bash
nmap -sS -sV -oN nmap-tcp-report.txt 192.168.56.101
```
# Nmap TCP Scanning

## 1. Technical Subject

Nmap TCP Scanning – TCP Connect Scan and SYN Scan.

## 2. Fundamental Description

Nmap is a network scanning tool used to identify open ports, running services, and active devices.

## 3. Core Principles

**1. TCP Connect Scan (-sT)**
- Completes a TCP connection to check whether a port is open.
- Example: `nmap -sT 192.168.56.101`

**2. TCP SYN Scan (-sS)**
- Sends SYN packets to identify open ports without completing the full connection.
- Example: `sudo nmap -sS 192.168.56.101`

**3. Service Version Detection (-sV)**
- Identifies running services and their versions.
- Example: `nmap -sV 192.168.56.101`

**4. OS Detection (-O)**
- Attempts to identify the target operating system.
- Example: `sudo nmap -O 192.168.56.101`

## 4. Practical Application

**1. Check Target Connectivity**
```bash
ping -c 4 192.168.56.101
```

**2. Perform TCP Connect Scan**
```bash
nmap -sT 192.168.56.101
```

**3. Perform SYN Scan**
```bash
sudo nmap -sS 192.168.56.101
```

**4. Detect Service Versions**
```bash
sudo nmap -sV 192.168.56.101
```

**5. Detect Operating System**
```bash
sudo nmap -O 192.168.56.101
```

**6. Save Scan Results**
```bash
nmap -sS -sV -oN nmap-tcp-report.txt 192.168.56.101
```

*Note: Replace the IP with your Metasploitable2 IP address.*
