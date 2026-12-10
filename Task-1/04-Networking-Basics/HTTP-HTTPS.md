# HTTP and HTTPS

## 1. Technical Subject
HTTP (Hypertext Transfer Protocol) and HTTPS (Hypertext Transfer Protocol Secure).

## 2. Fundamental Description
HTTP and HTTPS are protocols used for communication between web browsers and web servers.

HTTP transfers data without encryption, while HTTPS protects communication using TLS encryption.

## 3. Core Principles

**1. HTTP**
- Transfers website data between clients and servers.
- Uses port 80 by default.
- Does not encrypt communication by itself.

**2. HTTPS**
- Secure version of HTTP.
- Uses TLS to encrypt communication.
- Uses port 443 by default.
- Helps protect sensitive information.

**3. HTTP Methods**
- GET – Retrieves data from a server.
- POST – Sends data to a server.
- PUT – Updates or replaces data.
- DELETE – Removes data.
- PATCH – Partially updates data.

**4. HTTP Status Codes**
- 200 – OK (Request successful).
- 301 – Moved Permanently.
- 400 – Bad Request.
- 401 – Unauthorized.
- 403 – Forbidden.
- 404 – Not Found.
- 500 – Internal Server Error.
- 503 – Service Unavailable.

**5. HTTPS Security**
- Encryption – Protects transmitted data.
- Authentication – Verifies server identity using certificates.
- Integrity – Helps detect unauthorized data modification.

## 4. Practical Application

**1. Check HTTP Response**
```bash
curl -I http://example.com
```

**2. Check HTTPS Response**
```bash
curl -I https://example.com
```

**3. View Website Headers**
```bash
curl -v https://example.com
```

**4. Check Server Connectivity**
```bash
nc -zv example.com 80
nc -zv example.com 443
```

**5. Inspect TLS Certificate**
```bash
openssl s_client -connect example.com:443 -servername example.com
```

**6. Analyze HTTP/HTTPS Traffic**
- Open Wireshark.
- Select the active network interface.
- Use the filter:
```text
http
```
or
```text
tls
```
- Visit a test website and observe the captured packets.
