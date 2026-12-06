# 01: Proxmox VE Host Install

## Goal
Turn a small-form-factor PC into a hypervisor that can run containers and VMs for self-hosting and a security lab.

## Hardware
| Part | Spec |
|---|---|
| Machine | Lenovo ThinkCentre neo 50q Gen 4 |
| CPU | Intel i5-13420H (8 cores / 12 threads) |
| RAM | 16 GB |
| Storage | 512 GB NVMe |
| Network | 1 GbE Realtek (RTL8168h, `r8169` driver) |

## What I did
1. Installed **Proxmox VE 9.2** from USB.
2. Set a static management address:
   - Host: `pve`
   - IP: `192.168.1.20/24`, gateway and DNS `192.168.1.1`
   - Web UI: `https://192.168.1.20:8006`
3. Switched from the enterprise repo to the **no-subscription** repo, then fully updated the host.
4. Made the main bridge `vmbr0` **VLAN-aware**, so I can segment it later without rebuilding.
5. Created a second bridge, `vmbr1`, with **no physical port and no IP**. It becomes the isolated attack lab network (see [04](04-opnsense-lab.md)).

## IP plan
| Address | Device |
|---|---|
| 192.168.1.20 | Proxmox host |
| 192.168.1.21 | CT 100: Docker |
| 192.168.1.22 | CT 102: Pi-hole |
| 192.168.1.24 | VM 103: osTicket (Windows 11) |
| 192.168.1.25 | VM 104: Ubuntu Server |
| 192.168.1.30 | OPNsense WAN |
| 192.168.1.40 | Kali VM |
| 10.10.10.0/24 | Isolated lab (behind OPNsense) |

## Troubleshooting
**The update looked frozen (white screen in the console).**
`apt full-upgrade` opened the `apt-listchanges` pager, which shows as a blank screen in the noVNC console. Pressing `q` closes it and the upgrade continues.

**Finding the network card.**
Proxmox 9 names the NIC `nic0` instead of the older `enp…` style, so a script that looked for `en*` found nothing. I listed interfaces with `ip -br link`, then confirmed the link with:
```bash
ethtool nic0   # Speed: 1000Mb/s, Duplex: Full, Link detected: yes
```

**Slow downloads.**
Package downloads were very slow during one install. Instead of guessing, I measured:
- The NIC was at full gigabit.
- A test download from `deb.debian.org` ran at about **28.7 MB/s**.

So the host was fine, and the slowness came from the specific mirror being used. *Lesson: measure each layer before changing anything.*

## Skills shown
Bare-metal hypervisor install · Linux networking · Bridges and VLAN awareness · Methodical troubleshooting
