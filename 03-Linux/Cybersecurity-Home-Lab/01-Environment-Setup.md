# Environment Setup

## Getting Started

I wanted to have my own Linux environment where I could practice, experiment with different tools and work on cybersecurity projects without interfering with my main operating system.

I decided to use UTM on my Mac and install Ubuntu Server as my guest operating system.

## My Environment

| Component | Configuration |
|---|---|
| Host Machine | Apple M4 |
| Host OS | macOS |
| Virtualization | UTM |
| Guest OS | Ubuntu Server 24.04 LTS |
| Architecture | ARM64 |
| VM Name | Cybersecurity-Lab |
| Hostname | cyberlab |
| Network Mode | Shared Network (NAT) |

## Installing Ubuntu Server

I chose Ubuntu Server instead of Ubuntu Desktop because I wanted to work entirely through the terminal.

During the installation, I configured my user account, hostname, storage and network settings. I also enabled OpenSSH so that I could access the server directly from my Mac.

I skipped unnecessary optional packages to keep the environment lightweight and install additional tools whenever I actually need them.

Once the installation was complete, I removed the installation media and booted into Ubuntu.

## Updating the System

The first thing I did after installing Ubuntu was make sure the system was up to date.

```bash
sudo apt update
sudo apt upgrade -y
```

I also installed essential packages for working with Linux, networking, scripting and future cybersecurity exercises.

Keeping the system updated helps reduce exposure to known security vulnerabilities.

## Customizing My Terminal

Since I spend a lot of time working in the terminal, I wanted my Ubuntu environment to feel similar to my existing macOS setup.

| Tool | Purpose |
|---|---|
| Ghostty | Terminal emulator |
| Zsh | Interactive shell |
| Starship | Custom shell prompt |
| Gruvbox | Color scheme |

### Zsh

I installed Zsh and configured it as my default shell.

```bash
sudo apt install zsh -y
chsh -s $(which zsh)
```

### Starship

I set up Starship to customize my shell prompt and make the terminal easier to work with.

The Starship initialization is added to the Zsh configuration file:

```bash
eval "$(starship init zsh)"
```

### Gruvbox

I used the Gruvbox Rainbow preset for my Starship configuration.

```bash
mkdir -p ~/.config
starship preset gruvbox-rainbow -o ~/.config/starship.toml
```

I also customized the prompt to display my username and the server hostname.

```text
surya@cyberlab
```

This makes it easier to recognize whether I am working on my Mac or inside my Ubuntu server, especially when I have multiple terminal sessions open.

## Organizing My Workspace

Rather than keeping all my future projects and files in random directories, I created a dedicated workspace for my cybersecurity journey.

```bash
mkdir -p ~/Cybersecurity/{Labs,Projects,Scripts,Tools,CTF,Reports,Wordlists,PacketCaptures}
```

My current directory structure looks like this:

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

| Directory | Purpose |
|---|---|
| CTF | Capture the Flag challenges |
| Labs | Hands-on cybersecurity exercises |
| PacketCaptures | Network traffic captures |
| Projects | Personal cybersecurity projects |
| Reports | Findings and technical documentation |
| Scripts | Bash and Python scripts |
| Tools | Additional cybersecurity utilities |
| Wordlists | Authorized security testing resources |

I will expand this structure whenever I need something new.

## What I Learned

- Installing and configuring a Linux server.
- Working with virtual machines on Apple Silicon.
- Managing system packages and updates.
- Understanding the difference between a shell and a terminal emulator.
- Working with Linux configuration files.
- Organizing a dedicated technical workspace.
- Understanding the basics of virtual networking.

## Current State

The Ubuntu Server environment is running successfully and can be accessed directly from my Mac.

---

[Back to Project Overview](README.md) | [Next: SSH Configuration](02-SSH-Configuration.md)
