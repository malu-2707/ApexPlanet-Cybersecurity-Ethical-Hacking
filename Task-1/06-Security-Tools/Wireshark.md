# Wireshark – Network Traffic Analysis

## 1. Technical Subject

Wireshark – Network Traffic Analysis

## 2. Fundamental Description

Wireshark is an open-source network protocol analyzer used to capture and examine network traffic.

It helps cybersecurity professionals understand communication between devices and identify suspicious network activities.

## 3. Core Principles

**1. Packet Capture**

- Captures network packets from available network interfaces.
- Supports Ethernet, Wi-Fi and other network interfaces.
- Saves captured traffic in PCAP or PCAPNG files.

**2. Packet Analysis**

- Examines source and destination IP addresses.
- Identifies source and destination ports.
- Displays protocols such as TCP, UDP, DNS, HTTP and TLS.
- Shows packet details and raw data.

**3. Display Filters**

Display filters help find specific packets without changing the original capture.

Examples:

```text
ip.addr == 192.168.1.10
```

```text
dns
```

```text
tcp
```

```text
http
```

```text
tcp.port == 443
```

**4. Important Features**

- Packet List: Displays captured packets.
- Packet Details: Shows selected packet information.
- Packet Bytes: Displays packet data in hexadecimal and ASCII.
- Follow TCP Stream: Displays TCP communication between endpoints.
- Statistics: Provides protocol, endpoint and conversation information.

**5. Security Applications**

- Detect suspicious network communication.
- Identify unusual traffic patterns.
- Investigate DNS requests.
- Analyze unencrypted network traffic.
- Support incident response and network troubleshooting.

## 4. Practical Application

**1. Open Wireshark**

```bash
wireshark
```

**2. Select a Network Interface**

Choose the active network interface and start packet capture.

**3. Generate Network Traffic**

Open another terminal and run:

```bash
ping -c 4 example.com
```

**4. Apply Display Filters**

Try these filters:

```text
icmp
```

```text
dns
```

```text
tcp
```

```text
ip.addr == 192.168.1.1
```

**5. Analyze Packets**

Select a packet and inspect:

- Source and destination addresses.
- Protocol type.
- Packet length.
- Transport-layer information.
- Packet contents.

**6. Save Packet Capture**

Use File → Save As and save the capture as:

```text
network_capture.pcapng
```

Perform packet captures only on networks and devices you are authorized to monitor.

