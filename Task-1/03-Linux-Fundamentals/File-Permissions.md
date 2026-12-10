# Linux File Permissions

## 1. Technical Subject
Linux File Permissions – Access Control and File Ownership.

## 2. Fundamental Description
Linux file permissions control who can read, write, and execute files or directories.

## 3. Core Principles

**1. Read (r)**
- Allows users to view file contents.
- Numeric value: 4.

**2. Write (w)**
- Allows users to modify files.
- Numeric value: 2.

**3. Execute (x)**
- Allows users to execute files or access directories.
- Numeric value: 1.

**4. Permission Groups**
- Owner – User who owns the file.
- Group – Users belonging to the assigned group.
- Others – All remaining users.

**5. Important Commands**
- `chmod` – Changes file permissions.
- `chown` – Changes file ownership.
- `chgrp` – Changes group ownership.
- `ls -l` – Displays permissions and ownership.

## 4. Practical Application

```bash
# Create a file
touch test.txt

# View permissions
ls -l test.txt

# Give owner read, write and execute permissions
chmod 700 test.txt

# Give everyone read permission and owner write permission
chmod 644 test.txt

# Change file ownership
sudo chown username test.txt

# Change group ownership
sudo chgrp groupname test.txt

# View updated permissions
ls -l test.txt
```

**Permission Example:**

`chmod 755 file.sh`

- Owner: Read, Write, Execute.
- Group: Read, Execute.
- Others: Read, Execute.
