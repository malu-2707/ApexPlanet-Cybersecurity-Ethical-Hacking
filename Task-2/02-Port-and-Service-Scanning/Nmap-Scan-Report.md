# Nmap Scan Report

## 1. Technical Subject

Nmap Scan Report – Port Discovery, Service Detection, and OS Identification.

## 2. Fundamental Description

An Nmap scan report documents open ports, running services, and operating system details of a target system.

## 3. Core Principles

**1. Open Ports**
- Identify ports accepting connections.
- Example: Port 80 (HTTP).

**2. Running Services**
- Identify services available on open ports.
- Example: Apache Web Server.

**3. OS Detection**
- Identify the target operating system.
- Example: Linux.

## 4. Practical Application

**1. Scan Target**
```bash
sudo nmap -sS -sV 192.168.56.101
```

**2. Save Scan Report**
```bash
sudo nmap -sS -sV -oN Nmap-Report.txt 192.168.56.101
```

**3. View Report**
```bash
cat Nmap-Report.txt
```

**Report Analysis:**
- Target IP: Metasploitable2 IP address.
- Open Ports: Record discovered ports.
- Services: Record detected services and versions.
- Findings: Identify potentially vulnerable or outdated services.
