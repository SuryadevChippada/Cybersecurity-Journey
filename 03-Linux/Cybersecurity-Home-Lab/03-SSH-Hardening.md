# SSH Hardening

## Securing Remote Access

Once I had SSH key authentication working, I wanted to secure remote access to my Ubuntu server by disabling authentication methods that I no longer needed.

Since I could already connect using my ED25519 key, there was no reason to keep password-based SSH authentication enabled.

## Checking Key Authentication

Before changing the server configuration, I made sure that I could connect without using my Ubuntu password.

From my Mac, I ran:

```bash
ssh -o PasswordAuthentication=no -o KbdInteractiveAuthentication=no cyberlab
```

I kept my existing SSH session open while making changes so that I would still have access to the server if something went wrong.

## Creating a Hardening Configuration

Rather than modifying the main SSH configuration file directly, I created a separate configuration file.

```bash
sudo nano /etc/ssh/sshd_config.d/00-hardening.conf
```

This keeps my custom security settings separate from the default OpenSSH configuration and makes them easier to maintain.

I added the following settings:

```ssh-config
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no
MaxAuthTries 3
```

## Understanding the Security Settings

| Setting | Value | Purpose |
|---|---|---|
| PermitRootLogin | no | Prevents direct remote login as root |
| PubkeyAuthentication | yes | Allows public-key authentication |
| PasswordAuthentication | no | Disables password-based SSH login |
| KbdInteractiveAuthentication | no | Disables keyboard-interactive authentication |
| PermitEmptyPasswords | no | Prevents authentication using empty passwords |
| MaxAuthTries | 3 | Limits authentication attempts per connection |

### Disabling Root Login

```ssh-config
PermitRootLogin no
```

There is no need to log in remotely as root for my lab. I can connect using my regular user account and use `sudo` whenever administrative privileges are required.

### Enabling Public-Key Authentication

```ssh-config
PubkeyAuthentication yes
```

This allows me to authenticate using my SSH key pair instead of relying on my Ubuntu account password.

### Disabling Password Authentication

```ssh-config
PasswordAuthentication no
KbdInteractiveAuthentication no
```

Disabling these authentication methods reduces the risk of password guessing, credential stuffing and password-based brute-force attacks against SSH.

This does not remove my Ubuntu account password. I can still use it locally and when executing commands that require `sudo`.

### Preventing Empty Passwords

```ssh-config
PermitEmptyPasswords no
```

This prevents SSH password authentication for accounts with empty passwords if password authentication is enabled again in the future.

### Limiting Authentication Attempts

```ssh-config
MaxAuthTries 3
```

This limits the number of authentication attempts allowed within a single SSH connection.

It does not permanently block an IP address or prevent someone from opening another connection.

## Validating the Configuration

Before applying the changes, I checked the configuration for syntax errors:

```bash
sudo sshd -t
```

The command returned no errors.

I then reloaded the SSH service:

```bash
sudo systemctl reload ssh
```

Reloading the service applies the updated configuration without requiring a full server restart.

## Verifying the Security Settings

I wanted to confirm that SSH was actually using my new settings rather than simply assuming that the configuration file had been loaded.

I ran:

```bash
sudo sshd -T | grep -E 'permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitemptypasswords|maxauthtries'
```

### Actual Output

```text
maxauthtries 3
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
kbdinteractiveauthentication no
permitemptypasswords no
```

The output confirmed that all six security settings were active.

I also opened another terminal session on my Mac and connected using:

```bash
ssh cyberlab
```

The connection worked successfully with the updated configuration.

## Before and After

| Security Control | Before | After |
|---|---|---|
| Password-based login | Available | Disabled |
| Public-key authentication | Configured | Enabled |
| Remote root login | Default configuration | Disabled |
| Keyboard-interactive authentication | Default configuration | Disabled |
| Authentication attempts | Default configuration | Limited to 3 |
| Custom hardening configuration | Not configured | Active |

## Security Considerations

SSH hardening reduces the attack surface of my server, but it does not make the entire system secure on its own.

I still need to protect my private key, maintain system updates, manage firewall rules and monitor the services running on the server.

I also need to maintain a recovery method in case I lose access to my SSH key. Since this server runs inside UTM, I can access its local console if remote authentication fails.

## What I Learned

- How to harden an OpenSSH server.
- How to work with SSH configuration files.
- Why unnecessary authentication methods should be disabled.
- How to reduce exposure to password-based attacks.
- The importance of restricting remote root access.
- How to validate configuration files before applying changes.
- How to inspect the effective SSH server configuration.
- Why maintaining a recovery method is important.

## Result

My Ubuntu server now uses key-based SSH authentication, with password authentication and direct root login disabled.

With remote access secured, I moved on to configuring the firewall to control incoming and outgoing network traffic.

---

[Previous: SSH Configuration](02-SSH-Configuration.md) | [Project Overview](README.md) | [Next: Firewall Configuration](04-Firewall-Configuration.md)
