# TCP/IP Protocol Suite

## 1. Technical Subject
Transmission Control Protocol/Internet Protocol (TCP/IP) – Network Communication Protocol Suite.

## 2. Fundamental Description
TCP/IP is a set of communication protocols that allows computers and devices to exchange data over networks and the internet.

## 3. Core Principles

**1. Application Layer**
- Provides network services to applications.
- Handles communication between software applications.
- Protocols: HTTP, HTTPS, FTP, DNS, SMTP.

**2. Transport Layer**
- Provides communication between devices.
- TCP ensures reliable data delivery.
- UDP provides faster communication without guaranteed delivery.

**3. Internet Layer**
- Handles IP addressing and routing.
- Determines how data travels between networks.
- Protocols: IP, ICMP, and IGMP.

**4. Network Access Layer**
- Handles communication over the physical network.
- Uses MAC addresses to identify devices on local networks.
- Technologies: Ethernet and Wi-Fi.

## 4. Practical Application

**1. Check IP Configuration**
```bash
ip addr
```

**2. Check Network Routes**
```bash
ip route
```

**3. Test Connectivity**
```bash
ping -c 4 google.com
```

**4. View TCP and UDP Connections**
```bash
ss -tuln
```

**5. Check DNS Resolution**
```bash
nslookup google.com
```

**6. Capture Network Traffic**
Use Wireshark to observe TCP handshakes, UDP packets, and IP communication.
