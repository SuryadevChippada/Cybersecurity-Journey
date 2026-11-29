# Linux Fundamentals — NDG Linux Unhatched

> My Linux learning notes as part of my cybersecurity journey.

## Overview

Before taking NDG Linux Unhatched, I was already familiar with Linux and everyday terminal commands such as `cd` and `ls`. I used this course to reinforce that foundation, fill gaps in my understanding and expand my knowledge of Linux system administration. In particular, I explored file permissions and ownership, administrative privileges, process inspection, network troubleshooting, package management, regular expressions, output redirection and terminal-based text editing. These notes document both the concepts I revisited and the knowledge I developed further as part of my cybersecurity journey.

## Contents

- [Command Line Fundamentals](#command-line-fundamentals)
- [Filesystem Navigation](#filesystem-navigation)
- [Listing Files](#listing-files)
- [Administrative Access](#administrative-access)
- [Permissions and Ownership](#permissions-and-ownership)
- [File Management](#file-management)
- [Filtering and Regular Expressions](#filtering-and-regular-expressions)
- [System Shutdown](#system-shutdown)
- [Networking](#networking)
- [Processes](#processes)
- [Package Management](#package-management)
- [User Passwords](#user-passwords)
- [Input and Output Redirection](#input-and-output-redirection)
- [Text Editing with vi](#text-editing-with-vi)
- [Key Takeaways](#key-takeaways)

---

## Command Line Fundamentals

I revisited the difference between a graphical user interface (GUI) and a command line interface (CLI). The CLI is particularly useful for administering servers, small devices and Linux systems that do not have a graphical desktop.

A command starts a process that can receive input, process data and produce output. Linux commands are case-sensitive, so `ls` and `LS` are not interchangeable.

```bash
command [options] [arguments]
```

| Component | Purpose |
| --- | --- |
| Command | Specifies the operation to perform |
| Option | Changes how the command behaves |
| Argument | Specifies the object or value the command operates on |

```bash
ls Documents    # List the contents of Documents
ls -l           # Display detailed information
ls -r           # Reverse the sorting order
ls -l -r        # Combine separate options
ls -lr          # Combine options in one argument
```

## Filesystem Navigation

I reviewed how Linux organizes files and directories in a hierarchy beginning at the root directory `/`. An absolute path starts at the root, while a relative path starts from my current working directory.

| Symbol | Meaning |
| --- | --- |
| `/` | Root directory |
| `~` | Home directory |
| `.` | Current directory |
| `..` | Parent directory |

```bash
pwd                       # Print current working directory
cd Documents              # Navigate using a relative path
cd /                      # Navigate to the root directory
cd /home/sysadmin         # Navigate using an absolute path
cd ~/Documents/School/Art # Navigate from the home directory
cd ..                     # Move up one directory
cd ~                      # Return home
```

The shell prompt also helps me identify my current user, hostname and working directory. For example, `sysadmin@localhost:~$` indicates that the user is in their home directory.

## Listing Files

Beyond basic directory listing, I explored how `ls` can reveal detailed file metadata and sort results in different ways.

```bash
ls
ls -l /var/log/
ls -lt /var/log/    # Newest modification time first
ls -lS /var/log/    # Largest file first
ls -lSr /var/log/   # Smallest file first
ls -r /var/log/     # Reverse alphabetical order
```

An example of long-format output:

```text
-rw-r----- 1 syslog adm 1346 Oct 2 22:17 auth.log
```

| Field | Meaning |
| --- | --- |
| `-` | File type |
| `rw-r-----` | File permissions |
| `1` | Hard link count |
| `syslog` | User owner |
| `adm` | Group owner |
| `1346` | File size in bytes |
| `Oct 2 22:17` | Last modification time |
| `auth.log` | Filename |

The first character identifies the file type:

| Character | File type |
| --- | --- |
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `s` | Socket |
| `p` | Pipe |
| `b` | Block device |
| `c` | Character device |

A symbolic link can display its destination using `->`.

## Administrative Access

I learned that some operations require administrative privileges. The root account has elevated access, while regular users have restricted permissions.

```bash
su -                 # Start a root login shell
su root              # Switch to root
exit                 # Return to the previous shell
sudo sl              # Run a single command with elevated privileges (lab example)
sudo -u USER COMMAND # Run a command as another user
```

`su -`, `su -l` and `su --login` start a login shell. A regular shell prompt commonly ends in `$`, while a root prompt ends in `#`. Password input is hidden. In the course environment, `sudo` temporarily caches authentication.

I learned why using `sudo` for individual administrative commands can reduce the risk of accidentally running unrelated commands as root.

## Permissions and Ownership

### Understanding permissions

Linux permissions are divided into three groups: user owner, group owner and others.

```text
-rw-r--r--
 │  │  └── Others: read
 │  └───── Group: read
 └──────── Owner: read and write
```

| Permission | Regular file | Directory |
| --- | --- | --- |
| `r` | Read contents | List entry names |
| `w` | Modify contents | Add or remove entries when traversal is permitted |
| `x` | Execute | Traverse or access entries |
| `-` | Permission absent | Permission absent |

I learned that the owner permission set takes precedence when the user owns the file. Otherwise, the group permissions apply to a matching group member, and the others permissions apply when neither matches. Executing a shell script also requires the ability to read it.

### Changing permissions

The `chmod` command changes file permissions. I studied symbolic permissions; octal notation was introduced but not covered in detail.

| Symbol | Meaning |
| --- | --- |
| `u`, `g`, `o`, `a` | User, group, others, all |
| `+`, `-`, `=` | Add, remove, set exactly |
| `r`, `w`, `x` | Read, write, execute |

```bash
ls -l hello.sh
chmod u+x hello.sh
ls -l hello.sh
./hello.sh
```

Adding owner execute permission changes `-rw-r--r--` to `-rwxr--r--`. The `./` prefix refers to the current directory.

### Changing ownership

I learned that files normally belong to their creator and that changing the user owner requires administrative privileges.

```bash
sudo chown root hello.sh
ls -l hello.sh
sudo ./hello.sh
```

In this example, root becomes the owner while the group remains unchanged. If only the owner has execute permission, the original regular user can no longer execute the script directly.

## File Management

### Viewing files

```bash
cat animals.txt       # Display the entire file
head alpha.txt        # Display the first 10 lines
head -n 5 alpha.txt   # Display the first 5 lines
tail alpha.txt        # Display the last 10 lines
tail -n 5 alpha.txt   # Display the last 5 lines
```

I reviewed how `cat` is useful for small files, while `head` and `tail` help inspect specific portions of files such as logs. The course also introduced `more` and `less` as pagers.

### Copying files

```bash
cd ~/Documents
cp /etc/passwd .
ls
```

`cp SOURCE DESTINATION` copies a file. I need read access to the source file, traversal access to its directory and appropriate write and traversal permissions on the destination directory.

### Block-level copying

I learned that `dd` can copy raw data at block level and is used for tasks such as disk cloning and creating zero-filled files.

```bash
dd if=/dev/zero of=/tmp/swapex bs=1M count=50
```

| Operand | Meaning |
| --- | --- |
| `if` | Input file or device |
| `of` | Output file or device |
| `bs` | Block size |
| `count` | Number of blocks |

This example creates a 50 MiB zero-filled file (52,428,800 bytes). I need to be especially careful with the output destination because `dd` can overwrite data.

### Moving and renaming files

```bash
mv people.csv Work
mv numbers.txt letters.txt alpha.txt School
mv animals.txt zoo.txt
```

`mv` moves files between directories or renames them. Moving files requires appropriate write and traversal permissions on the source and destination directories.

### Removing files

```bash
rm linux.txt
rm -r Work
```

`rm` removes files, while `-r` or `-R` recursively removes directories and their contents. I reinforced my understanding that these operations do not normally move files to a trash folder, so I must check the target carefully before deleting anything.

## Filtering and Regular Expressions

I expanded my understanding of how to use `grep` to find lines matching a pattern. This is useful for inspecting account information and filtering logs.

```bash
cp /etc/passwd .
grep sysadmin passwd
grep '^root' /etc/passwd
```

The `/etc/passwd` file contains account information, not plaintext passwords.

### Basic regular expressions (BRE)

| Pattern | Meaning |
| --- | --- |
| `.` | Any single character |
| `[abc]` | Any one of the specified characters |
| `[^abc]` | Any character not in the set |
| `*` | Zero or more occurrences of the preceding element |
| `^` | Beginning of a line |
| `$` | End of a line |

```bash
grep 'root' passwd
grep 'r$' alpha-first.txt
grep 'r..f' red.txt
grep '....' red.txt
grep '[0-9]' profile.txt
grep '[^0-9]' profile.txt
grep '[.]' profile.txt
grep 're*d' red.txt
grep 'r[oe]*d' red.txt
```

I learned to use single quotes to prevent the shell from interpreting special characters. A negated character set matches a nonmatching character, not necessarily an entire line without the excluded characters. A pattern such as `e*` can match every line because zero occurrences are allowed, whereas `ee*` requires at least one `e`.

Without a filename, `grep` can read from standard input; Ctrl+D signals the end of input.

### Extended regular expressions (ERE)

The course introduced extended patterns using `grep -E` or `egrep`.

| Pattern | Meaning |
| --- | --- |
| `+` | One or more occurrences |
| `?` | Zero or one occurrence |
| `{n}` | Repetition count |
| `\|` | Alternation |
| `()` | Grouping |

## System Shutdown

I learned how Linux can shut down safely, notify logged-in users and prevent new logins shortly before a scheduled shutdown.

```bash
sudo shutdown now
sudo shutdown 01:51
sudo shutdown +1 "Goodbye World!"
date
```

The shutdown time can be immediate, a clock time or a number of minutes from now. The course virtual machine simulated shutdown rather than powering off a real system.

## Networking

I learned how to inspect network interfaces and perform basic connectivity tests.

```bash
ifconfig
ping -c 4 192.168.1.2
ping -c 4 192.168.1.3
```

| Term | Meaning |
| --- | --- |
| `eth0` | Ethernet interface in the course environment |
| `lo` | Loopback interface |
| `127.0.0.1` | IPv4 loopback address |
| Netmask | Identifies the network portion of an address |
| Broadcast | Address used to reach hosts on a broadcast network |
| RX / TX | Received / transmitted traffic |

`ifconfig` displays interface configuration and can temporarily change settings. The course also introduced `iwconfig` for wireless interfaces.

`ping` sends packets to test reachability. The `-c` option limits the number of packets, and Ctrl+C stops a running ping. Packet loss and unreachable messages help identify connectivity problems, although blocked ICMP traffic can also cause ping to fail. Using a hostname additionally tests name resolution.

## Processes

I learned that running commands creates processes associated with the privileges of the executing user. Regular users generally cannot control processes belonging to other users, while root has elevated control.

```bash
ps       # Display processes associated with the current terminal
ps -e    # Display all processes
ps -ef   # Display all processes in full format
```

| Field | Meaning |
| --- | --- |
| UID | User associated with the process |
| PID | Process identifier |
| PPID | Parent process identifier |
| C | CPU utilization indicator |
| STIME | Process start time |
| TTY | Associated terminal |
| TIME | CPU time consumed |
| CMD | Command and, in full format, its arguments |

Examples of processes introduced in the course include `init`, `rsyslogd`, `cron`, `sshd`, `named` and `bash`.

## Package Management

I learned that package managers install, update, query and remove software. The course uses Ubuntu, which is derived from Debian. Debian uses `dpkg` at a lower level, while `apt-get` provides a more convenient interface for package management.

```bash
sudo apt-get update
apt-cache search cow
sudo apt-get install cowsay
cowsay 'NDG Linux Unhatched'
sudo apt-get upgrade
sudo apt-get remove cowsay
sudo apt-get purge cowsay
```

| Command | Purpose |
| --- | --- |
| `apt-get update` | Refresh available package information |
| `apt-cache search` | Search package names and descriptions |
| `apt-get install` | Install or update a specified package |
| `apt-get upgrade` | Upgrade installed packages where applicable |
| `apt-get remove` | Remove a package while retaining its configuration files |
| `apt-get purge` | Remove a package and its package-managed configuration files |

I learned the importance of refreshing package information before installing or upgrading software.

## User Passwords

I learned that regular users can change their own passwords, while root can change passwords for other users.

```bash
passwd
passwd -S sysadmin
su root
passwd sysadmin
exit
```

A regular password change requires the current password and confirmation of the new password. Password characters are not displayed while typing.

Example status output:

```text
sysadmin P 12/20/2017 0 99999 7 -1
```

| Field | Meaning |
| --- | --- |
| Username | Account name |
| Status | `P`: usable password; `L`: locked; `NP`: no password |
| Change date | Last password change |
| Minimum | Minimum days between password changes |
| Maximum | Maximum password age in days |
| Warn | Days of warning before expiration |
| Inactive | Inactivity period after password expiration |

## Input and Output Redirection

I learned that Linux commands use three standard input/output streams.

| Stream | Purpose |
| --- | --- |
| STDIN | Standard input |
| STDOUT | Standard output |
| STDERR | Standard error |

The course focused on redirecting STDOUT to files.

```bash
cd ~/Documents
cat food.txt > newfile1.txt
cat newfile1.txt
echo "I like food." > newfile1.txt
echo "This food is good." >> newfile1.txt
cat newfile1.txt
```

`>` creates a file or overwrites existing contents. `>>` appends output without replacing existing contents. I learned that write permission is required when redirecting output to an existing file.

## Text Editing with vi

I learned the basics of `vi` and its improved version, `vim`, which allow me to edit files directly from the terminal.

```bash
vi newfile.txt
```

### Modes

| Mode | Purpose |
| --- | --- |
| Command | Navigate, search and manipulate text |
| Insert | Enter and edit text |
| Ex | Save, quit, open files and change settings |

Pressing Esc returns to command mode. Typing `:` in command mode enters ex mode.

### Command mode: movement

| Key | Action |
| --- | --- |
| `h`, `j`, `k`, `l` | Left, down, up, right |
| `w`, `b` | Forward or backward one word |
| `^`, `$` | Beginning or end of line |
| `5h`, `3w` | Repeat a movement |
| `5G` | Go to line five |
| `1G`, `gg` | Go to the first line |
| `G` | Go to the last line |
| Ctrl+G | Display current line information |

### Command mode: editing and searching

| Key | Action |
| --- | --- |
| `dd`, `3dd` | Delete one or three lines |
| `dw`, `d3w`, `d4h` | Delete using a movement |
| `cc`, `cw`, `c3w`, `c5h` | Change text and enter insert mode |
| `yy`, `3yy`, `yw`, `y$` | Yank (copy) text into the buffer |
| `p`, `P` | Put text after or before the cursor |
| `/pattern` | Search forward |
| `?pattern` | Search backward |
| `n`, `N` | Repeat search in the same or opposite direction |

### Insert mode

| Key | Action |
| --- | --- |
| `i`, `a` | Insert before or after the cursor |
| `I`, `A` | Insert at the beginning or end of a line |
| `o`, `O` | Open a new line below or above |

### Ex mode

| Command | Action |
| --- | --- |
| `:w` | Save the file |
| `:w filename` | Save a copy under another name |
| `:w!` | Attempt to force writing |
| `:e filename` | Open a file |
| `:1` | Go to line one |
| `:q` | Quit if there are no unsaved changes |
| `:q!` | Quit without saving |
| `:wq` | Save and quit |

`ZZ` in command mode is another way to save and quit.

---

## Key Takeaways

This course was an opportunity to build on my existing Linux experience rather than start from scratch. It helped me connect familiar commands with the underlying concepts that matter for system administration and cybersecurity.

- I refreshed my existing knowledge of command syntax and filesystem navigation.
- I reinforced my existing file management skills and expanded my understanding of terminal-based file editing.
- I understand how ownership, permissions and administrative privileges affect access to system resources.
- I developed a deeper understanding of text filtering, regular expressions, process inspection and network connectivity.
- I understand the basics of Debian-based package management, password administration and output redirection.

These fundamentals give me a starting point for understanding Linux systems from a cybersecurity perspective, especially when working with logs, access control, system administration and troubleshooting.
