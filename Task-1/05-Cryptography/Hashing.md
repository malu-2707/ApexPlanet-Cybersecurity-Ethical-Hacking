

# Hashing

## 1. Technical Subject

Hashing

## 2. Fundamental Description

Hashing is the process of converting data, such as text or files, into a fixed-length value called a hash or message digest.

It is a one-way process, meaning the original data cannot normally be recovered from the hash.

Hashing is mainly used for data integrity verification and password storage.

## 3. Core Principles

**1. Hash Function**

- Converts input data into a fixed-length hash.
- The same input produces the same hash.
- A small change in input produces a different hash.

**2. Common Hashing Algorithms**

- **MD5:** Produces a 128-bit hash. It is considered insecure for security purposes because collisions can be created.
- **SHA-1:** Produces a 160-bit hash. It is also considered insecure against collision attacks.
- **SHA-256:** Part of the SHA-2 family and produces a 256-bit hash. It is widely used for integrity verification.

**3. Important Properties**

- One-way operation.
- Fixed-length output.
- Same input produces the same output.
- Small input changes produce significantly different hashes.
- Collision resistance helps prevent two different inputs from producing the same hash.

**4. Hashing vs Encryption**

- Hashing is one-way and used for integrity verification.
- Encryption is reversible with the correct key and used for confidentiality.

## 4. Practical Application

**1. Generate an MD5 Hash**

```bash
md5sum filename.txt
```

**2. Generate a SHA-256 Hash**

```bash
sha256sum filename.txt
```

**3. Verify File Integrity**

```bash
sha256sum filename.txt > checksum.txt
sha256sum -c checksum.txt
```

**4. Generate a Hash Using OpenSSL**

```bash
openssl dgst -sha256 filename.txt
```

These commands help verify whether a file has been changed or modified.

