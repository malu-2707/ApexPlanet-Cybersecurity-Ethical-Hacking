# SSL, TLS and Digital Certificates

## 1. Technical Subject

SSL, TLS and Digital Certificates

## 2. Fundamental Description

SSL (Secure Sockets Layer) and TLS (Transport Layer Security) are security protocols used to protect communication over a network.

TLS is the modern and secure replacement for SSL. It provides encryption, authentication and data integrity.

Digital certificates are used to verify the identity of websites and servers.

## 3. Core Principles

**1. SSL (Secure Sockets Layer)**

- An older protocol for securing network communication.
- It is outdated and should not be used.
- Replaced by TLS.

**2. TLS (Transport Layer Security)**

- Protects data transferred between systems.
- Provides encryption and authentication.
- Helps prevent data interception and modification.
- HTTPS uses TLS to secure web communication.

**3. Digital Certificates**

- Electronic documents that verify a website or server's identity.
- Usually contain the website's domain name, public key, issuer and validity period.
- Issued by a trusted Certificate Authority (CA).

**4. Certificate Authority (CA)**

- A trusted organization that issues digital certificates.
- Verifies the identity of the certificate requester.
- Examples include Let's Encrypt and DigiCert.

**5. HTTPS**

- HTTPS means HTTP Secure.
- Uses TLS to protect communication between browsers and web servers.
- Uses port 443 by default.

## 4. Practical Application

**1. Check a Website's TLS Certificate**

```bash
openssl s_client -connect example.com:443 -servername example.com
```

**2. View Certificate Information**

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

**3. Check HTTPS Response Headers**

```bash
curl -I https://example.com
```

**4. Verify Certificate Details**

Check the certificate's:

- Subject and domain name.
- Issuer (Certificate Authority).
- Validity period.
- Expiration date.

These checks help identify certificate problems and understand how secure website communication works.

