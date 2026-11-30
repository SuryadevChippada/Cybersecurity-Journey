# Troubleshooting

## Overview

While setting up my home lab, I encountered a few issues related to SSH and terminal compatibility.

I wanted to document these problems and their solutions so that I could understand what caused them and have something to refer back to if they happen again.

## Issue 01 — SSH Service Appeared Inactive

### Problem

While checking the SSH service on Ubuntu, I noticed that `ssh.service` appeared inactive even though OpenSSH was installed.

```bash
sudo systemctl status ssh.service
```

Initially, this made it look like the SSH server was not running.

### Investigation

I checked the SSH socket instead:

```bash
sudo systemctl status ssh.socket
```

The socket was active and listening on port 22.

### Explanation

Ubuntu uses systemd socket activation for OpenSSH.

Instead of keeping the SSH service running continuously, systemd can listen for incoming connections and start the service when required.

### Result

I successfully connected to Ubuntu from my Mac.

The inactive service was not an installation problem. SSH was available through socket activation.

## Issue 02 — Ghostty Terminal Compatibility

### Problem

After connecting to Ubuntu through Ghostty, some terminal commands did not work correctly.

For example, the server could not recognize the terminal type:

```text
xterm-ghostty
```

This affected commands that rely on terminal capability information.

### Investigation

Ghostty uses its own terminal identifier, but the Ubuntu installation did not initially have the corresponding terminal definition.

Linux applications use the terminfo database to understand which capabilities a terminal supports.

### Solution

From my Mac, I exported the Ghostty terminal definition and installed it on Ubuntu through SSH.

```bash
infocmp -x xterm-ghostty | ssh cyberlab 'tic -x -'
```

### Result

The terminal definition became available to my regular Ubuntu user, allowing terminal applications to recognize Ghostty correctly.

## Issue 03 — Nano Failed When Using Sudo

### Problem

While creating my SSH hardening configuration, I encountered another terminal compatibility error.

```bash
sudo nano /etc/ssh/sshd_config.d/00-hardening.conf
```

The error was:

```text
Error opening terminal: xterm-ghostty.
```

Although Ghostty worked for my regular user, applications executed with elevated privileges could not find the terminal definition.

### Temporary Solution

I temporarily used a widely supported terminal type:

```bash
sudo TERM=xterm-256color nano /etc/ssh/sshd_config.d/00-hardening.conf
```

This allowed Nano to open normally.

However, I did not want to specify a different terminal type every time I used an administrative command.

### Permanent Solution

I exported the installed Ghostty terminal definition:

```bash
infocmp -x xterm-ghostty > /tmp/ghostty.terminfo
```

I then installed it into the system-wide terminfo database:

```bash
sudo tic -x -o /usr/share/terminfo /tmp/ghostty.terminfo
```

After installation, I removed the temporary file:

```bash
rm /tmp/ghostty.terminfo
```

### Compatibility Warning

During installation, `tic` displayed the following warning:

```text
older tic versions may treat the description field as an alias
```

The installation still completed successfully.

### Verification

I checked whether the terminal definition was available system-wide:

```bash
sudo infocmp xterm-ghostty
```

The output confirmed that the definition was loaded from:

```text
/usr/share/terminfo/x/xterm-ghostty
```

I then tested Nano again:

```bash
sudo nano /etc/ssh/sshd_config.d/00-hardening.conf
```

Nano opened without the previous error.

### Result

Ghostty now works for both my regular user and applications executed with elevated privileges.

## Issue 04 — Existing SSH Key Pair

### Problem

While configuring SSH authentication, I attempted to generate an SSH key using a filename that already existed.

```bash
ssh-keygen -t ed25519 -C "cyberlab" -f ~/.ssh/cyberlab_ed25519
```

SSH warned me that the key already existed and asked whether I wanted to overwrite it.

### Investigation

Instead of continuing to regenerate the key, I checked the existing files:

```bash
ls -l ~/.ssh/
```

Both the private and public key files were already present.

```text
cyberlab_ed25519
cyberlab_ed25519.pub
```

### Solution

I used the existing public key and installed it on my Ubuntu server:

```bash
ssh-copy-id -i ~/.ssh/cyberlab_ed25519.pub cyberlab
```

The command confirmed that one key had been added.

### Result

I successfully configured SSH key authentication without needing to generate another key pair.

This also helped me understand the difference between an SSH private key, public key and key passphrase.

## Troubleshooting Summary

| Issue | Cause | Status |
|---|---|---|
| SSH service appeared inactive | Systemd socket activation | Resolved |
| Ghostty terminal not recognized | Missing terminfo definition | Resolved |
| Nano failed with sudo | Terminal definition unavailable system-wide | Resolved |
| SSH key already existed | Existing key pair | Resolved |

## What I Learned

- How to investigate problems before changing configurations.
- How systemd services and sockets work.
- How terminal capability definitions are managed on Linux.
- The difference between user-level and system-wide configuration.
- How to use temporary workarounds while investigating permanent solutions.
- Why existing SSH keys should not be overwritten unnecessarily.
- How to verify that a solution actually works.

## Final Thoughts

Troubleshooting was one of the more useful parts of setting up this lab.

Rather than reinstalling the system or switching tools whenever something failed, I worked through the individual problems and verified the solutions.

I will continue adding to this document whenever I encounter new issues while working in my lab.

---

[Previous: Network Configuration](05-Network-Configuration.md) | [Project Overview](README.md) | [Next: Backup and Recovery](07-Backup-and-Recovery.md)
