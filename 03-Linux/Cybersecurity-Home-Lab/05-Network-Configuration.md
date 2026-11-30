# Network Configuration

## Understanding My Lab Network

After configuring the firewall, I wanted to understand how my Ubuntu virtual machine communicates with my Mac and accesses the internet.

I inspected the network interfaces, IP addresses, routing information and listening services before checking the virtual network configuration in UTM.

## Checking Network Interfaces

I used the following command to inspect the available network interfaces:

```bash
ip -br addr
```

My Ubuntu server has a loopback interface and a virtual Ethernet interface.

| Interface | Purpose |
|---|---|
| lo | Local loopback communication |
| enp0s1 | Virtual Ethernet interface |

The loopback interface allows applications running on the server to communicate locally, while the Ethernet interface connects the virtual machine to the virtual network.

## IP Configuration

| Component | Address |
|---|---|
| Ubuntu Server | 192.168.64.2 |
| Virtual Gateway | 192.168.64.1 |
| Subnet | 192.168.64.0/24 |
| Address Assignment | DHCP |

The IP address assigned to my Ubuntu server belongs to a private IPv4 address range.

Since the address is assigned through DHCP, it may change in the future. If that happens, I will need to update my SSH configuration.

## Checking the Routing Table

I inspected the routing table using:

```bash
ip route
```

The routing information showed that the virtual machine uses its virtual Ethernet interface and the virtual gateway to communicate outside its local subnet.

The default gateway is responsible for forwarding traffic when the destination is outside the local network.

## Inspecting Network Services

To understand which services were listening on the server, I ran:

```bash
sudo ss -tulnp
```

### Command Breakdown

| Option | Meaning |
|---|---|
| -t | Display TCP sockets |
| -u | Display UDP sockets |
| -l | Display listening sockets |
| -n | Display numerical addresses and ports |
| -p | Display associated processes |

The output showed expected services associated with SSH, DNS resolution and network address configuration.

| Port | Protocol | Purpose |
|---|---|---|
| 22 | TCP | SSH remote access |
| 53 | TCP/UDP | Local DNS resolution |
| 68 | UDP | DHCP client |
| 546 | UDP | DHCPv6 client |

A listening service does not necessarily mean that it is accessible from outside the server. Its binding address and firewall rules also determine accessibility.

## UTM Network Configuration

I checked the network settings of my virtual machine in UTM.

| Setting | Configuration |
|---|---|
| Network Mode | Shared Network |
| Virtual Network Adapter | virtio-net-pci |
| MAC Address | Automatically assigned |
| Advanced Settings | Default |

I kept the existing configuration because it provides internet access and allows me to connect to Ubuntu directly from my Mac.

## Network Architecture

```text
                  Internet
                     |
               Physical Network
                     |
                 macOS Host
                     |
              UTM Shared Network
                     |
           Gateway: 192.168.64.1
                     |
           Virtual Ethernet Interface
                     |
            Ubuntu: 192.168.64.2
                     |
                 UFW Firewall
                     |
               OpenSSH Server
```

## Understanding Shared Networking

UTM's shared networking allows my virtual machine to communicate through the host machine using Network Address Translation (NAT).

This provides several benefits:

- Internet access for the virtual machine.
- Access to online cybersecurity learning platforms.
- Package installation and system updates.
- SSH connectivity between my Mac and Ubuntu.
- Separation from direct attachment to the physical network.

## Network Isolation

One important distinction I learned is that NAT is not the same as complete network isolation.

My virtual machine can still initiate outgoing connections and may be able to communicate with devices on the physical network.

For general Linux administration, programming and cybersecurity learning, shared networking is suitable.

Before working with intentionally vulnerable machines or potentially malicious software, I plan to create a separate environment with stricter network isolation.

## Network Commands

| Command | Purpose |
|---|---|
| `ip -br addr` | Display network interfaces and addresses |
| `ip route` | Display the routing table |
| `ip link` | Inspect network interfaces |
| `ss -tuln` | Inspect listening TCP and UDP sockets |
| `sudo ss -tulnp` | Identify associated processes |
| `hostname -I` | Display assigned IP addresses |
| `ping -c 4 192.168.64.1` | Test connectivity to the virtual gateway |

## What I Learned

- How virtual network interfaces work.
- The difference between private and public IP addresses.
- How DHCP assigns network addresses.
- How routing tables and default gateways work.
- How to identify listening network services.
- How NAT provides virtual machine connectivity.
- Why shared networking is not complete isolation.
- How network configuration and firewall policies complement each other.

## Result

My virtual machine has working network connectivity, internet access and secure SSH access from my Mac.

I will continue using shared networking for general learning while keeping isolated security experiments as a separate future improvement.

---

[Previous: Firewall Configuration](04-Firewall-Configuration.md) | [Project Overview](README.md) | [Next: Troubleshooting](06-Troubleshooting.md)
