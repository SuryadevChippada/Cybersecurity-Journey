# Backup and Recovery

## Why I Need a Backup

Since I plan to use this virtual machine for cybersecurity exercises, system configuration and experimenting with different tools, there is always a possibility that something could go wrong.

I want to maintain a clean backup of my working environment so that I can restore it without having to repeat the entire installation and configuration process.

## Clean Baseline

My current virtual machine contains the following configuration:

- Ubuntu Server 24.04 LTS.
- Updated system packages.
- Essential Linux and networking tools.
- Zsh and Starship.
- Gruvbox terminal configuration.
- Ghostty terminal compatibility.
- SSH key-based authentication.
- SSH server hardening.
- UFW firewall configuration.
- Shared virtual networking.
- Organized cybersecurity workspace.

This will serve as the baseline for my backup.

## Planned Backup Method

I plan to create a separate copy of my virtual machine using UTM.

| Virtual Machine | Purpose |
|---|---|
| Cybersecurity-Lab | Main working environment |
| Cybersecurity-Lab-Clean-Backup | Clean recovery environment |

The backup will remain powered off and will not be used for everyday exercises.

## Creating the Backup

The planned procedure is to shut down Ubuntu cleanly:

```bash
sudo poweroff
```

Once the virtual machine has stopped, I will use UTM's cloning functionality, if available, or create a copy of the powered-off virtual machine bundle.

The backup will be named:

```text
Cybersecurity-Lab-Clean-Backup
```

I will continue using the original virtual machine for my daily cybersecurity learning.

## Recovery Procedure

If my working environment becomes unusable, I plan to:

1. Shut down the affected virtual machine.
2. Preserve any important project files if possible.
3. Create a working copy of the clean backup.
4. Start the recovered virtual machine.
5. Verify its network configuration.
6. Verify SSH connectivity.
7. Check the firewall and SSH hardening settings.
8. Restore any additional project files.

I will avoid running the original and cloned machines simultaneously until I have checked their network and machine identities.

## Recovery Verification

After restoring a virtual machine, I will use the following commands to verify its configuration.

### Network Configuration

```bash
ip -br addr
ip route
```

### SSH Configuration

```bash
sudo sshd -t
```

```bash
sudo sshd -T | grep -E 'permitrootlogin|pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|maxauthtries'
```

### Firewall

```bash
sudo ufw status verbose
```

### Workspace

```bash
ls -la ~/Cybersecurity
```

### Remote Access

From my Mac:

```bash
ssh cyberlab
```

If the restored virtual machine receives a different IP address, I will update the SSH configuration on my Mac.

## Important Configuration Files

| File | Purpose |
|---|---|
| `~/.ssh/config` | SSH client configuration on macOS |
| `~/.ssh/authorized_keys` | Authorized SSH public keys on Ubuntu |
| `/etc/ssh/sshd_config.d/00-hardening.conf` | SSH hardening configuration |
| `/etc/ufw/` | Firewall configuration |
| `~/.zshrc` | Zsh configuration |
| `~/.config/starship.toml` | Starship prompt configuration |
| `~/Cybersecurity/` | Cybersecurity workspace |

## Protecting Backup Data

Virtual machine backups can contain sensitive information, including account data, SSH host keys, configuration files and command history.

I will keep my backups private and avoid uploading complete virtual machine images to public repositories.

My GitHub repository will only contain documentation and configuration examples that do not expose credentials or other sensitive information.

The private SSH key stored on my Mac must also be protected separately, since it is not included in the Ubuntu virtual machine backup.

## Backup Status

| Task | Status |
|---|---|
| Establish clean Ubuntu environment | Completed |
| Configure SSH authentication | Completed |
| Apply SSH hardening | Completed |
| Configure firewall | Completed |
| Verify network configuration | Completed |
| Create clean VM backup | Pending |
| Test recovery procedure | Pending |
| Create off-device backup | Planned |

## Future Improvements

As my lab grows, I plan to explore:

- Automated backups using Bash.
- Incremental backups.
- Secure backup storage.
- Configuration management.
- Virtual machine snapshots where supported.
- Recovery testing.
- Separate isolated virtual machines for security experiments.

## Conclusion

Maintaining a recovery strategy is important because I want to be able to experiment without permanently losing my working environment.

Once I have created and tested my clean backup, I will update this document with the actual results.

---

[Previous: Troubleshooting](06-Troubleshooting.md) | [Project Overview](README.md)
