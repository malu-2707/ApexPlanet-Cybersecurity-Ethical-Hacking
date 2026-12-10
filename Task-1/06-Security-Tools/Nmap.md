

# Nmap – Network Scanning and Enumeration

## 1. Technical Subject

Nmap (Network Mapper)

## 2. Fundamental Description

Nmap is an open-source network scanning tool used to discover devices, identify open ports and detect services running on a network.

Cybersecurity professionals use Nmap for network discovery, security auditing and vulnerability assessment.

## 3. Core Principles

**1. Host Discovery**

- Identifies active devices on a network.
- Checks whether a target system is reachable.
- Uses methods such as ICMP and TCP probes.

**2. Port Scanning**

Identifies the state of network ports.

- **Open:** A service is accepting connections.
- **Closed:** The port is reachable, but no service is listening.
- **Filtered:** A firewall or network filter prevents Nmap from determining the port state.

**3. Service and Version Detection**

- Identifies services running on open ports.
- Detects service versions.
- Helps identify outdated or potentially vulnerable services.

**4. Operating System Detection**

- Attempts to identify the target operating system.
- Uses network response characteristics.
- Requires suitable scan conditions and permissions.

**5. Common Nmap Scan Types**

- TCP Connect Scan (`-sT`): Completes a TCP connection.
- SYN Scan (`-sS`): Uses TCP SYN probes.
- UDP Scan (`-sU`): Checks UDP ports.
- Version Detection (`-sV`): Identifies service versions.
- OS Detection (`-O`): Attempts operating system identification.

## 4. Practical Application

Perform these scans only against your own lab machines or systems you are authorized to test.

**1. Check Nmap Version**

```bash
nmap --version
```

**2. Scan a Lab Target**

```bash
nmap 192.168.56.102
```

**3. Scan Specific Ports**

```bash
nmap -p 22,80,443 192.168.56.102
```

**4. Scan All TCP Ports**

```bash
nmap -p- 192.168.56.102
```

**5. Detect Service Versions**

```bash
nmap -sV 192.168.56.102
```

**6. Detect Operating System**

```bash
sudo nmap -O 192.168.56.102
```

**7. Perform a Basic Service and OS Detection Scan**

```bash
sudo nmap -sV -O 192.168.56.102
```

**8. Save Scan Results**

```bash
nmap -sV -oN nmap-results.txt 192.168.56.102
```

**Expected Learning Outcome:**

Understand host discovery, port states, service detection and basic network enumeration using Nmap.

