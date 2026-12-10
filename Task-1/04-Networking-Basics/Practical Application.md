# OSI Model – Practical Application

## 1. Technical Subject
Practical Network Analysis Using Linux Commands.

## 2. Fundamental Description
OSI concepts can be understood by inspecting network interfaces, IP addresses, routing, and communication between devices.

## 3. Core Principles

- Physical: Network interface and connection status.
- Data Link: MAC address inspection.
- Network: IP address and routing.
- Transport: TCP and UDP connections.
- Session: Communication session management.
- Presentation: Data formatting and encryption.
- Application: Network services such as DNS and HTTP.

## 4. Practical Application

**1. Check Network Interfaces**
```bash
ip link
```

**2. View MAC and IP Addresses**
```bash
ip addr
```

**3. Check Routing Information**
```bash
ip route
```

**4. Test Network Connectivity**
```bash
ping -c 4 google.com
```

**5. View TCP and UDP Connections**
```bash
ss -tuln
```

**6. Test DNS Resolution**
```bash
nslookup google.com
```

**7. Inspect HTTP Response**
```bash
curl -I https://example.com
```

**8. Capture Network Packets**
```bash
sudo wireshark
```

Use Wireshark to inspect DNS queries, TCP communication, and HTTP/HTTPS traffic.
