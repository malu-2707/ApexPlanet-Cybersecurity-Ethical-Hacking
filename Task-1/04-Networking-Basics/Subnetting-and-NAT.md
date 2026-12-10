# NAT – Network Address Translation

## 1. Technical Subject
NAT – Network Address Translation.

## 2. Fundamental Description
NAT is a networking technique that translates private IP addresses into public IP addresses and vice versa. It allows multiple devices to share an internet connection.

## 3. Core Principles

**1. Static NAT**
- Maps one private IP address to one public IP address.
- Mapping remains fixed.

**2. Dynamic NAT**
- Maps private IP addresses using a pool of public IP addresses.
- Addresses are assigned when required.

**3. PAT (Port Address Translation)**
- Allows multiple devices to share one public IP address.
- Uses different port numbers to identify connections.
- Commonly used in home routers.

**4. Benefits of NAT**
- Conserves public IPv4 addresses.
- Allows private networks to access the internet.
- Hides internal private IP addressing from external networks.

## 4. Practical Application

**1. View IP Addresses**
```bash
ip addr
```

**2. Check Default Gateway**
```bash
ip route
```

**3. Check Network Connectivity**
```bash
ping -c 4 8.8.8.8
```

**4. View NAT Rules (if available)**
```bash
sudo iptables -t nat -L -n -v
```

**5. Inspect Network Connections**
```bash
ss -tuln
```

NAT can also be observed by comparing a device's private IP address with the public IP address used for internet communication.
