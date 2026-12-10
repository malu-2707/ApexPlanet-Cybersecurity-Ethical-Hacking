# OpenSSL Practical

## 1. Technical Subject

OpenSSL Practical

## 2. Fundamental Description

OpenSSL is an open-source toolkit used to perform cryptographic operations.

It supports encryption, decryption, hashing, key generation and digital certificate management.

It is commonly used in cybersecurity to understand and test cryptographic security.

## 3. Core Principles

**1. Encryption and Decryption**

- Encryption converts readable data into unreadable ciphertext.
- Decryption converts ciphertext back into readable data.
- AES is a commonly used symmetric encryption algorithm.

**2. Hash Generation**

- Generates a fixed-length hash from data.
- Used to verify file integrity.
- SHA-256 is a commonly used hashing algorithm.

**3. Key Generation**

- Generates public and private key pairs.
- The private key must be kept secret.
- The public key can be shared.

**4. Digital Certificates**

- Used to verify the identity of a website or server.
- OpenSSL can generate and inspect certificates.

## 4. Practical Application

**1. Check OpenSSL Version**

```bash
openssl version
```

**2. Generate SHA-256 Hash**

```bash
openssl dgst -sha256 filename.txt
```

**3. Encrypt a File Using AES-256**

```bash
openssl enc -aes-256-cbc -salt -pbkdf2 -in file.txt -out encrypted.txt
```

**4. Decrypt the File**

```bash
openssl enc -d -aes-256-cbc -pbkdf2 -in encrypted.txt -out decrypted.txt
```

Use the same password during encryption and decryption.

**5. Generate an RSA Private Key**

```bash
openssl genpkey -algorithm RSA -out private.key -pkeyopt rsa_keygen_bits:2048
```

**6. Generate a Public Key**

```bash
openssl pkey -in private.key -pubout -out public.key
```

**7. Generate a Self-Signed Certificate**

```bash
openssl req -x509 -newkey rsa:2048 -keyout server.key -out server.crt -days 365 -nodes
```

**8. View Certificate Information**

```bash
openssl x509 -in server.crt -text -noout
```

These practical exercises demonstrate encryption, hashing, key generation and certificate management using OpenSSL.

