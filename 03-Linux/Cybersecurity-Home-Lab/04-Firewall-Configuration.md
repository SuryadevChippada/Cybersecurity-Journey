# Firewall Configuration

## Setting Up UFW

After securing SSH access, I wanted to control which network connections were allowed to reach my Ubuntu server.

I decided to use UFW (Uncomplicated Firewall), which provides a straightforward way to manage firewall rules on Linux.

## Installing UFW

```bash
sudo apt install ufw -y
```

## Configuring Default Policies

I configured the firewall to deny incoming connections by default while allowing outgoing connections.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

This allows my server to access the internet, download packages and communicate with external services while blocking unsolicited incoming connections unless explicitly permitted.

## Allowing SSH

Since I manage my server remotely through SSH, I needed to allow SSH connections before enabling the firewall.

```bash
sudo ufw allow OpenSSH
```

This allows incoming TCP connections on port 22.

Without this rule, enabling the firewall could prevent me from accessing my server remotely.

## Enabling the Firewall

```bash
sudo ufw enable
```

UFW displayed a warning that enabling the firewall could disrupt existing SSH connections.

Since I had already allowed OpenSSH, I confirmed the operation and enabled the firewall.

## Verifying the Configuration

I checked the firewall status using:

```bash
sudo ufw status verbose
```

The relevant output was:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing)

To                  Action      From
--                  ------      ----
22/tcp (OpenSSH)    ALLOW IN    Anywhere
22/tcp (OpenSSH v6) ALLOW IN    Anywhere (v6)
```

The firewall was active and configured to start automatically when the server boots.

I also verified that I could still connect from my Mac using:

```bash
ssh cyberlab
```

## Current Firewall Configuration

| Setting | Configuration |
|---|---|
| Firewall | UFW |
| Status | Active |
| Incoming traffic | Deny by default |
| Outgoing traffic | Allow by default |
| SSH | Allowed |
| SSH port | 22/TCP |
| IPv6 rules | Enabled |
| Logging | Low |
| Automatic startup | Enabled |

## Understanding the Traffic Flow

```text
Incoming Network Traffic
          |
          v
      UFW Firewall
          |
    +-----+------+
    |            |
  Allowed      Denied
    |            |
  SSH/22      Unsolicited
    |          Traffic
    v
Ubuntu Server
```

Only explicitly permitted incoming connections and traffic associated with established connections are allowed through the firewall.

## Useful UFW Commands

I kept a few useful commands for managing the firewall in the future.

| Command | Purpose |
|---|---|
| `sudo ufw status` | Check firewall status |
| `sudo ufw status verbose` | Display detailed configuration |
| `sudo ufw status numbered` | Display numbered rules |
| `sudo ufw allow 80/tcp` | Allow incoming HTTP traffic |
| `sudo ufw delete allow 80/tcp` | Remove the HTTP rule |
| `sudo ufw reload` | Reload firewall rules |
| `sudo ufw logging on` | Enable firewall logging |

The additional commands are for future reference and are not part of my current firewall configuration.

## Security Considerations

My current configuration allows SSH from any host that can reach the virtual machine.

Although SSH password authentication is disabled, I could restrict SSH access further by allowing connections only from my host machine.

The firewall also allows outgoing traffic, so it does not provide complete network isolation for potentially dangerous experiments.

## What I Learned

- How host-based firewalls work.
- The difference between incoming and outgoing traffic.
- How default firewall policies affect network access.
- Why SSH must be allowed before enabling a firewall remotely.
- How to inspect and verify active firewall rules.
- How firewall configuration and SSH hardening work together.

## Result

My Ubuntu server now has an active firewall that blocks unsolicited incoming traffic while maintaining SSH access and internet connectivity.

---

[Previous: SSH Hardening](03-SSH-Hardening.md) | [Project Overview](README.md) | [Next: Network Configuration](05-Network-Configuration.md)
