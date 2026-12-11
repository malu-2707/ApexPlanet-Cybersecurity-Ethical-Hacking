# SYN Flood Analysis

## 1. Technical Subject

SYN Flood – TCP-Based Denial-of-Service (DoS) Attack.

## 2. Fundamental Description

A SYN flood is an attack that sends many TCP connection requests to overwhelm a target system.

## 3. Core Principles

**1. TCP SYN**
- First step in the TCP three-way handshake.
- Example: A client sends a SYN packet to a server.

**2. SYN Flood**
- Sends excessive SYN requests without completing connections.
- Example: Overloading a server with connection requests.

**3. Detection**
- Identifies unusual amounts of SYN packets.
- Example: Repeated SYN packets from a source.

## 4. Practical Application

**1. Open Wireshark**

Start packet capture on your isolated lab network.

**2. Apply SYN Filter**
```text
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

**3. Analyze Traffic**
- Observe repeated SYN packets.
- Check source and destination IP addresses.
- Identify unusual connection patterns.

**Note:** Perform any hping3 simulation only against your isolated lab target with permission, using a low-rate test.
