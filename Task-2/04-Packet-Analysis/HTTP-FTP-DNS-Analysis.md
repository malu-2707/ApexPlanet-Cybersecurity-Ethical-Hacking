# HTTP, FTP and DNS Traffic Analysis

## 1. Technical Subject

Wireshark – HTTP, FTP and DNS Packet Analysis.

## 2. Fundamental Description

Wireshark is a network analysis tool used to capture and examine network traffic.

## 3. Core Principles

**1. HTTP**
- Transfers web data without encryption.
- Example: Viewing HTTP requests.

**2. FTP**
- Transfers files between systems.
- Example: FTP login credentials may be visible without encryption.

**3. DNS**
- Converts domain names into IP addresses.
- Example: Resolving a website domain.

## 4. Practical Application

**1. Start Wireshark**
```bash
sudo wireshark
```

**2. Capture Traffic**
- Select the active network interface.
- Start packet capture.
- Generate HTTP, FTP and DNS traffic in your authorized lab.

**3. Apply Display Filters**
```text
http
ftp
dns
```

**4. Inspect FTP Credentials**
- Use the `ftp` filter.
- Follow the relevant TCP stream.
- Examine unencrypted login traffic in your lab capture.
