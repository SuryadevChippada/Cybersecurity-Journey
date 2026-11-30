# Cybersecurity Home Lab

![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-d65d0e?style=flat-square&logo=ubuntu&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-ARM64-d79921?style=flat-square&logo=linux&logoColor=white)
![SSH](https://img.shields.io/badge/SSH-ED25519-689d6a?style=flat-square)
![Firewall](https://img.shields.io/badge/Firewall-UFW-458588?style=flat-square)
![Status](https://img.shields.io/badge/Status-Ongoing-98971a?style=flat-square)

## About

As part of my cybersecurity journey, I decided to build my own Linux home lab where I could put what I learn into practice.

I already had some experience with Linux and the command line, but I wanted to go beyond basic commands and understand how to set up, manage and secure a Linux server myself.

I started by setting up an Ubuntu Server virtual machine on my Mac using UTM. From there, I configured remote access, SSH authentication, firewall rules and a dedicated workspace for my future cybersecurity projects.

This lab will grow alongside my cybersecurity knowledge as I explore different tools, technologies and security concepts.

## My Setup

| Component | Configuration |
|---|---|
| Host Machine | Apple M4 |
| Host OS | macOS |
| Virtualization | UTM / QEMU |
| Guest OS | Ubuntu Server 24.04 LTS |
| Architecture | ARM64 |
| Hostname | cyberlab |
| Networking | Shared Network (NAT) |
| Remote Access | OpenSSH |
| Authentication | ED25519 |
| Firewall | UFW |
| Terminal | Ghostty |
| Shell | Zsh |
| Prompt | Starship |
| Theme | Gruvbox |

## Lab Architecture

```text
macOS
  │
  ├── Ghostty Terminal
  │       │
  │       └── SSH (ED25519)
  │               │
  └── UTM         │
       │          │
       └── Ubuntu Server
             ├── OpenSSH
             ├── UFW Firewall
             ├── Security Tools
             └── Cybersecurity Workspace
```

## What I've Done So Far

- [x] Installed Ubuntu Server on UTM.
- [x] Updated the system and installed essential packages.
- [x] Configured Zsh, Starship and the Gruvbox theme.
- [x] Set up remote access through SSH.
- [x] Configured an SSH connection alias.
- [x] Generated an ED25519 SSH key pair.
- [x] Configured key-based authentication.
- [x] Disabled SSH password authentication.
- [x] Disabled remote root login.
- [x] Limited SSH authentication attempts.
- [x] Configured and enabled the UFW firewall.
- [x] Inspected network interfaces, routing and listening ports.
- [x] Verified the virtual network configuration.
- [x] Created a dedicated cybersecurity workspace.
- [ ] Create a clean VM backup.
- [ ] Set up a fully isolated testing environment.

## Security Configuration

I wanted to understand how to secure a Linux server rather than simply get it running.

| Security Control | Configuration |
|---|---|
| SSH authentication | Key-based |
| Password authentication | Disabled |
| Root SSH login | Disabled |
| Empty passwords | Disabled |
| Keyboard-interactive authentication | Disabled |
| Maximum authentication attempts | 3 |
| Firewall | Active |
| Default incoming traffic | Deny |
| Default outgoing traffic | Allow |
| SSH port | 22/TCP |
| Firewall logging | Enabled |

I verified the SSH configuration, checked the active firewall rules and inspected the services listening on the server.

## Workspace

I organized my lab into separate directories so I can keep my future exercises, scripts, projects and reports in one place.

```text
Cybersecurity/
├── CTF/
├── Labs/
├── PacketCaptures/
├── Projects/
├── Reports/
├── Scripts/
├── Tools/
└── Wordlists/
```

## Project Documentation

I'm documenting the setup process, including the commands I used, the problems I encountered and how I resolved them.

| Documentation | Topic |
|---|---|
| [01 - Environment Setup](01-Environment-Setup.md) | Ubuntu, UTM and terminal configuration |
| [02 - SSH Configuration](02-SSH-Configuration.md) | Remote access and SSH keys |
| [03 - SSH Hardening](03-SSH-Hardening.md) | Securing remote access |
| [04 - Firewall Configuration](04-Firewall-Configuration.md) | UFW rules and verification |
| [05 - Network Configuration](05-Network-Configuration.md) | Virtual networking and network services |
| [06 - Troubleshooting](06-Troubleshooting.md) | Problems encountered during setup |
| [07 - Backup and Recovery](07-Backup-and-Recovery.md) | VM backup and restoration |

## What I Learned

Building this lab helped me understand several concepts that I had previously only encountered in theory or through basic Linux usage.

Some of the main things I explored were:

- Linux server administration
- Virtualization and virtual networking
- SSH and public-key authentication
- Server hardening
- Firewall rules and network access control
- IP addresses, network interfaces and routing
- Listening ports and network services
- Linux configuration files
- Technical troubleshooting

One of the problems I encountered was a terminal compatibility issue between Ghostty and Ubuntu. Instead of switching terminals, I worked through the issue and installed the required terminal definition system-wide.

## What's Next?

I plan to use this environment to explore:

- Networking and traffic analysis
- Linux security and permissions
- Bash and Python scripting
- System logging and monitoring
- Vulnerability assessment
- Capture the Flag challenges
- Security automation
- Defensive and offensive security fundamentals

The current lab uses shared networking for internet access and general learning. I plan to create a separate, isolated environment before working with potentially dangerous software or intentionally vulnerable systems.

---

This is the starting point of my hands-on cybersecurity journey. I'll continue updating this project as I learn more, experiment with new tools and build practical experience.
