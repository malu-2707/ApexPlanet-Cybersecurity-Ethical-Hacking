# IPTables Firewall Rules

## 1. Technical Subject

IPTables – Linux Firewall Configuration.

## 2. Fundamental Description

IPTables is a Linux firewall tool used to allow or block network traffic based on rules.

## 3. Core Principles

**1. INPUT**
- Controls incoming network traffic.
- Example: Allowing SSH connections.

**2. OUTPUT**
- Controls outgoing network traffic.
- Example: Blocking outgoing connections.

**3. ACCEPT**
- Allows network traffic.
- Example: Permitting HTTP traffic.

**4. DROP**
- Blocks network traffic without a response.
- Example: Blocking unwanted connections.

## 4. Practical Application

**1. View Firewall Rules**
```bash
sudo iptables -L -n -v
```

**2. Allow SSH Traffic**
```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

**3. Block HTTP Traffic**
```bash
sudo iptables -A INPUT -p tcp --dport 80 -j DROP
```

**4. Remove All Rules**
```bash
sudo iptables -F
```

**Note:** Test rules only on your lab VM. Keep console access available, as firewall changes can interrupt remote connections.
