# Symmetric vs Asymmetric Encryption

## 1. Technical Subject
Cryptography – Symmetric and Asymmetric Encryption.

## 2. Fundamental Description
Cryptography is the process of protecting information by converting readable data (plaintext) into unreadable data (ciphertext). It helps prevent unauthorized access to sensitive information.

## 3. Core Principles

**1. Symmetric Encryption**
- Uses the same key for encryption and decryption.
- Faster and suitable for large amounts of data.
- The secret key must be shared securely.
- Examples: AES and DES.

**2. Asymmetric Encryption**
- Uses two keys: a public key and a private key.
- Public key is shared with others.
- Private key is kept secret.
- Used for secure communication and digital signatures.
- Examples: RSA and ECC.

**3. Encryption**
- Converts readable information into unreadable ciphertext.

**4. Decryption**
- Converts ciphertext back into readable information using the correct key.

## 4. Practical Application

**Symmetric Encryption using OpenSSL (AES)**

Encrypt a file:
```bash
openssl enc -aes-256-cbc -salt -pbkdf2 -in message.txt -out encrypted.txt
```

Decrypt a file:
```bash
openssl enc -aes-256-cbc -d -pbkdf2 -in encrypted.txt -out decrypted.txt
```

**Asymmetric Encryption using RSA**

Generate a private key:
```bash
openssl genrsa -out private.pem 2048
```

Generate a public key:
```bash
openssl rsa -in private.pem -pubout -out public.pem
```

Keep the private key secure and share only the public key.
