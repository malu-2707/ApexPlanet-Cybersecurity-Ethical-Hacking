# Nmap UDP Scanning

## 1. Technical Subject

Nmap UDP Scanning – UDP Port Scanning and Service Detection.

## 2. Fundamental Description

UDP scanning identifies open UDP ports and services running on a target system.

## 3. Core Principles

**1. UDP Scan (-sU)**
- Checks open UDP ports.
- Example: `sudo nmap -sU 192.168.56.101`

**2. UDP Service Detection**
- Identifies services running on UDP ports.
- Example: DNS on port 53.

**3. Open|Filtered**
- Indicates that a port may be open or blocked by a firewall.

## 4. Practical Application

**1. Scan UDP Ports**
```bash
sudo nmap -sU 192.168.56.101
```

**2. Scan Specific UDP Ports**
```bash
sudo nmap -sU -p 53,161 192.168.56.101
```

**3. Detect UDP Service Versions**
```bash
sudo nmap -sU -sV 192.168.56.101
```
