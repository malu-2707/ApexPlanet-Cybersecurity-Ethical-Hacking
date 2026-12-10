# DNS – Domain Name System

## 1. Technical Subject
DNS (Domain Name System) – Domain Name Resolution.

## 2. Fundamental Description
DNS converts website names into IP addresses so computers can find and connect to websites.

Example: `google.com` is translated into an IP address.

## 3. Core Principles

**1. DNS Resolver**
- Receives DNS requests from users.
- Finds the IP address of a requested domain.

**2. DNS Query**
- A request to find information about a domain name.
- Can be recursive or iterative.

**3. DNS Records**
- A Record – Maps a domain to an IPv4 address.
- AAAA Record – Maps a domain to an IPv6 address.
- MX Record – Identifies mail servers.
- CNAME Record – Creates an alias for another domain.
- NS Record – Identifies authoritative name servers.
- TXT Record – Stores text information used for domain verification and email security.

**4. DNS Caching**
- Temporarily stores DNS results.
- Reduces lookup time and repeated requests.

**5. DNS Security Threats**
- DNS Spoofing – Providing false DNS information.
- DNS Cache Poisoning – Inserting incorrect records into a DNS cache.
- DNS Tunneling – Using DNS traffic to carry hidden data.

## 4. Practical Application

**1. Find a Domain's IP Address**
```bash
nslookup google.com
```

**2. Get Detailed DNS Information**
```bash
dig google.com
```

**3. Check Specific DNS Records**
```bash
dig google.com A
dig google.com AAAA
dig google.com MX
dig google.com NS
```

**4. Check DNS Using Host**
```bash
host google.com
```

**5. Capture DNS Traffic**
- Open Wireshark.
- Select the active network interface.
- Apply the filter:
```text
dns
```
- Generate DNS requests by running `nslookup google.com`.
- Observe DNS queries and responses.
