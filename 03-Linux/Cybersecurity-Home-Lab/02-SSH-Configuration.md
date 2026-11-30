# SSH Configuration

## Setting Up Remote Access

Instead of opening UTM every time I wanted to work inside Ubuntu, I wanted to access my server directly through Ghostty on my Mac.

I used SSH (Secure Shell), which allows me to connect to another machine and execute commands over an encrypted connection.

## OpenSSH Server

I enabled OpenSSH during the Ubuntu Server installation.

To check whether SSH was available, I checked the status of the SSH socket:

```bash
sudo systemctl status ssh.socket
```

The socket was active and listening on port 22.

Initially, I noticed that `ssh.service` was inactive even though SSH was available. This was because Ubuntu uses socket activation, which starts the SSH service when a connection is requested.

## Connecting to Ubuntu

I checked the IP address assigned to my virtual machine:

```bash
ip -br addr
```

From my Mac, I connected to Ubuntu using:

```bash
ssh USERNAME@VM_IP_ADDRESS
```

Initially, I authenticated using my Ubuntu user password.

Once connected, I could execute commands, install packages and manage the server directly from my Mac.

## Creating an SSH Shortcut

Typing the IP address every time was unnecessary, so I created an SSH configuration entry on my Mac.

```bash
nano ~/.ssh/config
```

My initial configuration looked like this:

```ssh-config
Host cyberlab
    HostName <VM_IP_ADDRESS>
    User <USERNAME>
    Port 22
```

This allowed me to connect using a much shorter command:

```bash
ssh cyberlab
```

## Setting Up SSH Key Authentication

After getting remote access working, I wanted to replace password-based authentication with SSH keys.

I chose ED25519, a modern public-key signature algorithm supported by OpenSSH.

### Generating the Key Pair

On my Mac, I generated a dedicated SSH key pair for my Ubuntu server:

```bash
ssh-keygen -t ed25519 -C "cyberlab" -f ~/.ssh/cyberlab_ed25519
```

This generated two files:

| File | Purpose |
|---|---|
| `cyberlab_ed25519` | Private key |
| `cyberlab_ed25519.pub` | Public key |

The private key remains on my Mac, while the public key is installed on the Ubuntu server.

The private key should never be shared or uploaded to a public repository.

### Copying the Public Key

I used `ssh-copy-id` to install my public key on the server:

```bash
ssh-copy-id -i ~/.ssh/cyberlab_ed25519.pub cyberlab
```

After authenticating with my Ubuntu password, I received the following confirmation:

```text
Number of key(s) added: 1
```

The public key was added to the server's authorized keys file:

```text
~/.ssh/authorized_keys
```

## Updating My SSH Configuration

I updated the SSH configuration on my Mac to use the newly generated key automatically.

```ssh-config
Host cyberlab
    HostName <VM_IP_ADDRESS>
    User <USERNAME>
    Port 22
    IdentityFile ~/.ssh/cyberlab_ed25519
    IdentitiesOnly yes
    AddKeysToAgent yes
    UseKeychain yes
```

### Understanding the Configuration

| Option | Purpose |
|---|---|
| Host | Shortcut used to connect |
| HostName | Server IP address |
| User | Remote Linux user |
| Port | SSH connection port |
| IdentityFile | Private key used for authentication |
| IdentitiesOnly | Restricts authentication to configured identities |
| AddKeysToAgent | Adds the key to the SSH agent |
| UseKeychain | Enables macOS Keychain integration |

## macOS Keychain Integration

To make authentication more convenient, I added my SSH key to the macOS SSH agent with Keychain integration:

```bash
ssh-add --apple-use-keychain ~/.ssh/cyberlab_ed25519
```

This allows macOS to manage the key and remember its passphrase if one is configured.

## Verifying Authentication

To verify that SSH key authentication worked without falling back to password authentication, I used:

```bash
ssh -o PasswordAuthentication=no -o KbdInteractiveAuthentication=no cyberlab
```

I could then access my Ubuntu server using:

```bash
ssh cyberlab
```

## How SSH Authentication Works

```text
macOS                          Ubuntu Server
  |                                  |
  |------ SSH Connection ----------->|
  |                                  |
  |<----- Authentication Request ----|
  |                                  |
  |------ Cryptographic Signature -->|
  |                                  |
  |<----- Authentication Success ----|
  |                                  |
  |======= Encrypted Session ========|
```

The client proves that it possesses the private key by creating a cryptographic signature. The server verifies that signature using the authorized public key.

The private key itself is never transmitted to the server.

## What I Learned

- How SSH provides encrypted remote access.
- How SSH socket activation works.
- How public and private keys work together.
- The difference between a user password and an SSH key passphrase.
- How to configure SSH connection aliases.
- How SSH agents and macOS Keychain simplify authentication.
- Why private keys must be protected.

## Result

I can now access my Ubuntu server directly from Ghostty using a single command:

```bash
ssh cyberlab
```

With key-based authentication working, I moved on to hardening the SSH server and restricting unnecessary authentication methods.

---

[Previous: Environment Setup](01-Environment-Setup.md) | [Project Overview](README.md) | [Next: SSH Hardening](03-SSH-Hardening.md)
