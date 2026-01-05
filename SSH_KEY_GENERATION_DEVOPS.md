# SSH Key Generation Guide (DevOps Standard)

## Purpose
This document provides step-by-step instructions for generating SSH key pairs on **macOS, Linux, and Windows** using a **developer-specific filename**.

The generated **public key** is used to grant access to EC2 instances.  
The **private key must never be shared**.

---

## Key Standards

- **Key Type**: Ed25519 (recommended)
- **Key Ownership**: One key per developer
- **Naming Convention**:
  ```
  <developer_name>_ec2
  ```

---

## Files Generated

After key generation, the following files will exist:

```
~/.ssh/<developer_name>_ec2        → Private Key (DO NOT SHARE)
~/.ssh/<developer_name>_ec2.pub    → Public Key (SHARE THIS)
```

---

## SSH Key Generation Command (Standard)

```bash
ssh-keygen -t ed25519 -f ~/.ssh/<developer_name>_ec2 -C "<developer_name>@<company>"
```

---

## Command Options Explained

| Option | Meaning | Description |
|------|--------|-------------|
| `ssh-keygen` | SSH key generator | OpenSSH utility to create SSH key pairs |
| `-t` | Key type | Specifies the algorithm (`ed25519` is secure and fast) |
| `-f` | File name | Path and filename for the private key |
| `-C` | Comment | Human-readable identifier (email, name, system) |

---

## Why These Options Matter

### `-t ed25519`
- Stronger and shorter keys than RSA
- Faster authentication
- Recommended by OpenSSH and AWS

### `-f ~/.ssh/<name>`
- Prevents overwriting default keys (`id_rsa`, `id_ed25519`)
- Enables per-user and per-environment key management

### `-C "name@company"`
- Helps identify keys in `authorized_keys`
- Useful for audits and access reviews
- Does not affect security

---

## Platform-Specific Instructions

---

## macOS

### 1. Open Terminal
- Press `Cmd + Space`
- Search for **Terminal**

### 2. Generate Key

```bash
ssh-keygen -t ed25519 -f ~/.ssh/<developer_name>_ec2 -C "<developer_name>@<company>"
```

### 3. Set Passphrase
When prompted:
```
Enter passphrase (empty for no passphrase):
```

Setting a passphrase is strongly recommended.

### 4. Verify

```bash
ls -l ~/.ssh/<developer_name>_ec2*
```

### 5. Share Public Key

```bash
cat ~/.ssh/<developer_name>_ec2.pub
```

---

## Linux (Ubuntu, Amazon Linux, RHEL, CentOS)

### 1. Open Terminal

### 2. Generate Key

```bash
ssh-keygen -t ed25519 -f ~/.ssh/<developer_name>_ec2 -C "<developer_name>@<company>"
```

### 3. Verify

```bash
ls -l ~/.ssh/<developer_name>_ec2*
```

### 4. Share Public Key

```bash
cat ~/.ssh/<developer_name>_ec2.pub
```

---

## Windows

### Option A: PowerShell (Windows 10 / 11)

#### 1. Open PowerShell
- Press `Win + X`
- Select **Windows Terminal** or **PowerShell**

#### 2. Generate Key

```powershell
ssh-keygen -t ed25519 -f $env:USERPROFILE\.ssh\<developer_name>_ec2 -C "<developer_name>@<company>"
```

#### 3. Verify

```powershell
dir $env:USERPROFILE\.ssh\<developer_name>_ec2*
```

#### 4. Share Public Key

```powershell
type $env:USERPROFILE\.ssh\<developer_name>_ec2.pub
```

---

### Option B: Git Bash

```bash
ssh-keygen -t ed25519 -f ~/.ssh/<developer_name>_ec2 -C "<developer_name>@<company>"
```

---

## How to Use the Key (Reference)

```bash
ssh -i ~/.ssh/<developer_name>_ec2 ec2-user@<EC2_PUBLIC_IP>
```

### Default SSH Users by AMI

- **Amazon Linux**: `ec2-user`
- **Ubuntu**: `ubuntu`
- **RHEL / CentOS**: `ec2-user`

---

## Security Rules (Mandatory)

- Never share the **private key**
- Never commit keys to GitHub
- Never upload keys to chat tools or tickets
- One key per developer
- Keys are removed immediately on off-boarding
- Compromised keys must be reported immediately

---

## What to Share with DevOps Team

Send **only** the public key file:

```
<developer_name>_ec2.pub
```

---

## Support

If you face issues generating keys or connecting, contact the DevOps team.
