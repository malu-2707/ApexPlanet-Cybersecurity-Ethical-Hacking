# Netcat – Network Communication and Testing

## 1. Technical Subject

Netcat (nc)

## 2. Fundamental Description

Netcat is a command-line networking utility used to establish TCP and UDP connections between computers.

It is commonly used for network troubleshooting, port testing, transferring data and understanding client-server communication.

## 3. Core Principles

**1. TCP Communication**

- Establishes connections using the TCP protocol.
- Provides reliable, connection-oriented communication.
- Commonly used to test whether a TCP port is accessible.

**2. UDP Communication**

- Sends and receives data using UDP.
- Does not establish a connection like TCP.
- Useful for testing UDP-based communication.

**3. Port Listening**

- Makes a system listen on a specified port.
- Waits for incoming connections.
- Helps understand server-side communication.

**4. Port Connectivity Testing**

- Checks whether a remote port accepts connections.
- Helps troubleshoot network connectivity.
- Identifies accessible services.

**5. File Transfer**

- Can transfer data between connected systems.
- Useful for controlled lab exercises.
- Requires suitable network access and permissions.

**6. Common Uses**

- Network troubleshooting.
- Client-server communication testing.
- Port scanning and banner grabbing.
- Basic file transfer.
- Testing firewall rules.

## 4. Practical Application

Perform these exercises only between your own lab machines.

**1. Check Netcat Version**

```bash
nc -h
```

**2. Start a TCP Listener**

On the first terminal:

```bash
nc -lvnp 4444
```

**3. Connect to the Listener**

On the second terminal:

```bash
nc 127.0.0.1 4444
```

Type a message and observe it appearing in the other terminal.

**4. Test a TCP Port**

```bash
nc -zv 127.0.0.1 22
```

**5. Test a UDP Port**

```bash
nc -zvu 127.0.0.1 53
```

**6. Transfer a File in a Lab**

On the receiving machine:

```bash
nc -lvnp 5555 > received.txt
```

On the sending machine:

```bash
nc <receiver-ip> 5555 < file.txt
```

**7. Check a Service Banner**

```bash
nc -nv 127.0.0.1 22
```

This can display the SSH service banner if the local SSH service is running.

**Expected Learning Outcome:**

Understand TCP and UDP communication, port connectivity, listening services and basic data transfer using Netcat.

