
# Cybersecurity Home Lab

![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-d65d0e?style=flat-square&logo=ubuntu&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-ARM64-d79921?style=flat-square&logo=linux&logoColor=white)
![SSH](https://img.shields.io/badge/SSH-ED25519-689d6a?style=flat-square)
![Firewall](https://img.shields.io/badge/Firewall-UFW-458588?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-98971a?style=flat-square)

## Overview

I built a personal cybersecurity home lab to develop practical experience in Linux system administration, networking and system security.

The environment consists of an Ubuntu Server virtual machine running through UTM on macOS, with secure remote access, firewall protection and a dedicated workspace for future cybersecurity projects.

## Objectives

- Build a dedicated Linux learning environment.
- Understand virtual machines and virtual networking.
- Configure secure remote access using SSH.
- Implement key-based authentication.
- Harden SSH server configuration.
- Configure and verify firewall policies.
- Develop practical troubleshooting skills.

## Environment

| Component | Configuration |
|---|---|
| Host OS | macOS |
| Architecture | Apple Silicon ARM64 |
| Virtualization | UTM / QEMU |
| Guest OS | Ubuntu Server 24.04 LTS |
| Hostname | cyberlab |
| Network | Shared Network (NAT) |
| Remote Access | OpenSSH |
| Authentication | ED25519 |
| Firewall | UFW |
| Shell | Zsh |
| Prompt | Starship |
| Terminal | Ghostty |
| Theme | Gruvbox |

## Architecture

```text
macOS Host
    |
    | SSH / ED25519
    |
UTM Virtual Network
    |
    | TCP Port 22
    |
UFW Firewall
    |
Ubuntu Server
    |
Cybersecurity Workspace
```

## Security Implementation

| Security Control | Status |
|---|---|
| SSH key-based authentication | Implemented |
| SSH password authentication disabled | Implemented |
| Root SSH login disabled | Implemented |
| Empty passwords disabled | Implemented |
| Authentication attempts limited | Implemented |
| UFW firewall enabled | Implemented |
| Default incoming traffic denied | Implemented |
| Network services inspected | Implemented |
| Clean VM backup | Pending |
| Fully isolated testing network | Future improvement |

## Documentation

| Section | Documentation |
|---|---|
| Environment Setup | [View](01-Environment-Setup.md) |
| SSH Configuration | [View](02-SSH-Configuration.md) |
| SSH Hardening | [View](03-SSH-Hardening.md) |
| Firewall Configuration | [View](04-Firewall-Configuration.md) |
| Network Configuration | [View](05-Network-Configuration.md) |
| Troubleshooting | [View](06-Troubleshooting.md) |
| Backup and Recovery | [View](07-Backup-and-Recovery.md) |

## Lab Workspace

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

## Knowledge Gained

Through this project, I expanded my practical understanding of:

- Linux system administration
- Virtualization and virtual networking
- Public-key authentication
- SSH server hardening
- Firewall management
- Network interfaces and routing
- Network service enumeration
- Terminal compatibility and troubleshooting

## Future Improvements

- Create a clean virtual machine backup.
- Configure an isolated network for security experiments.
- Implement system logging and monitoring.
- Perform authorized vulnerability assessments.
- Automate administrative tasks using Bash and Python.

## Conclusion

This project establishes the foundation for my practical cybersecurity learning. I will continue expanding the environment as I develop my knowledge of networking, defensive security, penetration testing and security automation.
