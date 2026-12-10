# Networking Basics

## 1. Technical Subject
Computer Networking – OSI Model, TCP/IP Protocol Suite, DNS, HTTP/HTTPS, IP Addressing, Subnetting, and NAT.

## 2. Fundamental Description
Computer networking is the process of connecting computers and devices to share information and resources. It allows systems to communicate through wired or wireless connections.

## 3. Core Principles

### 3.1 OSI Model

The OSI Model explains how data travels between devices through seven layers.

1. **Physical Layer:** Transfers data as electrical, optical, or radio signals.
2. **Data Link Layer:** Transfers data between devices on the same network.
3. **Network Layer:** Handles IP addressing and routing.
4. **Transport Layer:** Provides end-to-end data delivery using TCP and UDP.
5. **Session Layer:** Establishes and manages communication sessions.
6. **Presentation Layer:** Handles data formatting, encryption, and compression.
7. **Application Layer:** Provides network services to applications.

### 3.2 TCP/IP Protocol Suite

TCP/IP is a group of protocols used for communication over the internet.

- **TCP (Transmission Control Protocol):** Provides reliable data delivery.
- **UDP (User Datagram Protocol):** Provides faster communication without guaranteed delivery.
- **IP (Internet Protocol):** Handles addressing and routing.
- **ICMP:** Used for network error reporting and diagnostics.
- **ARP:** Maps IPv4 addresses to MAC addresses on a local network.

### 3.3 DNS (Domain Name System)

DNS converts domain names into IP addresses so computers can locate websites.

- DNS Query – Request for a domain's IP address.
- DNS Resolver – Finds the requested IP address.
- DNS Records – Store domain information.
- A Record – Maps a domain to an IPv4 address.
- AAAA Record – Maps a domain to an IPv6 address.
- MX Record – Identifies mail servers.
- CNAME Record – Creates a domain alias.

### 3.4 HTTP and HTTPS

**HTTP (Hypertext Transfer Protocol)**
- Used for communication between web browsers and servers.
- Transfers web pages and other data.
- Default port: 80.
- Does not encrypt communication by itself.

**HTTPS (Hypertext Transfer Protocol Secure)**
- Secure version of HTTP.
- Uses TLS encryption.
- Protects data during transmission.
- Default port: 443.

### 3.5 IP Addressing

An IP address identifies a device on a network.

**IPv4**
- Uses 32-bit addresses.
- Written in four decimal sections.
- Example: 192.168.1.10.

**IPv6**
- Uses 128-bit addresses.
- Written in hexadecimal format.
- Example: 2001:db8::1.

**Types of IP Addresses**
- Public IP – Used to communicate over the internet.
- Private IP – Used within private networks.
- Static IP – Manually assigned or permanently reserved.
- Dynamic IP – Automatically assigned, commonly through DHCP.

### 3.6 Subnetting

Subnetting divides a large network into smaller networks.

- Subnet Mask – Identifies the network and host portions of an IP address.
- CIDR – Represents network size using prefix notation.
- Network Address – Identifies a subnet.
- Broadcast Address – Sends data to all IPv4 hosts in a subnet.
- Host Address – Identifies an individual device.

Example: `192.168.1.0/24` represents a network with 256 total IPv4 addresses.

### 3.7 NAT (Network Address Translation)

NAT translates private IP addresses into public IP addresses and vice versa.

- Static NAT – Maps one private IP to one public IP.
- Dynamic NAT – Maps private IPs using a pool of public IPs.
- PAT – Allows multiple devices to share one public IP using different port numbers.

## 4. Practical Application

### 4.1 OSI and Network Inspection
```bash
ip addr
ip link
ip route
```

### 4.2 TCP/IP Connectivity
```bash
ping -c 4 8.8.8.8
ss -tuln
ip route
```

### 4.3 DNS Testing
```bash
nslookup google.com
dig google.com
host google.com
```

### 4.4 HTTP/HTTPS Testing
```bash
curl -I http://example.com
curl -I https://example.com
```

### 4.5 IP Address and Subnet Inspection
```bash
ip addr
ip route
ipcalc 192.168.1.0/24
```

### 4.6 NAT Inspection
```bash
ip route
ip addr
```

NAT configuration can also be inspected through the VMware virtual network settings.
