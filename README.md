# Home Lab: Virtualization, Self-Hosting & Security

A hands-on home lab built on a small-form-factor PC running **Proxmox VE**. It hosts self-hosted services in containers. It also includes an **isolated attack lab** behind an **OPNsense** firewall for practicing offensive and defensive security.

Every build is documented step by step, including the problems I hit and how I fixed them.

---

## Lab at a glance

| Component | Role | Platform |
|---|---|---|
| Proxmox VE 9.2 | Hypervisor | Lenovo ThinkCentre (i5-13420H, 16 GB RAM, 512 GB NVMe) |
| CT 100 `docker` | Docker host for self-hosted apps | Debian 13 LXC (unprivileged) |
| Kavita | Self-hosted library with per-user access control | Docker Compose |
| qBittorrent | Staged but **kept off** until it can run behind a VPN tunnel | Docker Compose |
| CT 102 `pihole` | Network-wide DNS ad blocking | Debian 13 LXC |
| VM 101 OPNsense | Firewall between the home LAN and the isolated lab | OPNsense 26.7 |
| VM 103 `osticket` | Help desk ticketing system *(in progress)* | Windows 11 Pro, RDP |
| VM 104 `ubuntu-srv` | Linux server administration practice | Ubuntu Server 26.04, SSH key-only |
| Kali Linux | Attack machine | VirtualBox VM on a MacBook |
| Metasploitable / DVWA | Vulnerable targets *(coming next)* | VMs on the isolated lab network |

---

## Network design

```mermaid
flowchart LR
    Internet((Internet)) --- Router[Home router<br/>192.168.1.1]

    subgraph LAN["Home LAN 192.168.1.0/24 (vmbr0)"]
        Router --- PVE[Proxmox host<br/>192.168.1.20]
        Router --- Kali[Kali VM<br/>192.168.1.40<br/>VirtualBox bridged]
        PVE --- CT100[CT 100 Docker<br/>192.168.1.21]
        PVE --- CT102[CT 102 Pi-hole<br/>192.168.1.22]
        PVE --- VM103[VM 103 osTicket<br/>192.168.1.24]
        PVE --- VM104[VM 104 Ubuntu Server<br/>192.168.1.25]
        PVE --- OPNWAN[OPNsense WAN<br/>192.168.1.30]
    end

    subgraph LAB["Isolated lab 10.10.10.0/24 (vmbr1, no physical port)"]
        OPNLAN[OPNsense LAN<br/>10.10.10.1] --- MSF[Metasploitable<br/>10.10.10.10]
        OPNLAN --- DVWA[DVWA<br/>10.10.10.11]
    end

    OPNWAN === OPNLAN
    Kali -.->|"static route via .30"| OPNWAN
```

**Isolation rules**
- `vmbr1` is a Proxmox bridge with **no physical NIC**. The only way in or out is through OPNsense.
- On the OPNsense **WAN**, only the Kali VM's address (firewall alias `Kali`) may reach the lab subnet. One more rule lets the management laptop reach the firewall's web GUI over HTTPS. Everything else is blocked.
- On the OPNsense **LAN**, the default "allow LAN to any" rules are **disabled**. Vulnerable lab machines can't reach the home network or the internet.
- *"Disable reply-to"* is enabled. Without it, OPNsense sends replies for WAN-side hosts to the gateway instead of straight back to the Kali VM.

---

## Build write-ups

| # | Write-up | Skills shown |
|---|---|---|
| 01 | [Proxmox host install](docs/01-proxmox-host.md) | Bare-metal hypervisor install, repos, networking, VLAN-aware bridge |
| 02 | [Docker in an LXC container](docs/02-docker-ct.md) | Unprivileged LXC, nesting/keyctl, mount points, Docker official repo |
| 03 | [Kavita: self-hosted app with access control](docs/03-kavita.md) | Docker Compose, least privilege, role-based access |
| 04 | [OPNsense + isolated lab network](docs/04-opnsense-lab.md) | Firewall rules, aliases, network segmentation |
| 05 | [Kali attack VM](docs/05-kali.md) | ISO checksum verification, static IP + routing, snapshots |
| 06 | [Backups, restore testing & hardening](docs/06-backups-and-hardening.md) | Patching, TOTP 2FA, backup retention, disaster recovery testing |
| 07 | [Ubuntu Server: hardening, firewall & recovery](docs/07-ubuntu-server.md) | SSH keys, UFW, unattended-upgrades, fail2ban, least privilege, lockout recovery |
| 08 | [osTicket help desk: install on Windows 11](docs/08-osticket-install.md) | IIS + CGI, PHP, MySQL, file permissions, troubleshooting a 404 |
| 09 | [osTicket help desk: post-install configuration](docs/09-osticket-config.md) | Time sync, roles, departments, teams, agents, users, SLAs, help topics |
| 10 | [osTicket help desk: ticket lifecycle](docs/10-osticket-ticket-lifecycle.md) | Triage, SLAs, escalation, least privilege, 3 tickets resolved within SLA |

---

## Security practices used throughout

- **Least privilege:** containers are unprivileged. App users get only the libraries and roles they need.
- **Segmentation:** vulnerable machines live on a network with no route out.
- **Nothing exposed to the internet:** no port forwarding. Remote access is planned through a private overlay VPN only.
- **Verify downloads:** ISOs are checked against official SHA256 checksums before use.
- **Snapshots before testing:** the Kali VM has a clean baseline snapshot to roll back to.
- **Tested backups:** nightly backups of every guest, and a restore test to prove they work.
- **MFA on the hypervisor:** the Proxmox admin login needs a TOTP code.
- **No secrets in this repo:** configs are cleaned, and passwords and keys are never committed.

---

## Roadmap

- [x] Proxmox host, Docker CT, Kavita, Pi-hole
- [x] OPNsense firewall and isolated lab network
- [x] Kali attack VM with verified lab access
- [x] Nightly backups with a tested restore, and TOTP 2FA on Proxmox
- [ ] Off-host backup copy (external drive) and a UPS with automatic shutdown
- [x] Ubuntu Server (VM 104): SSH key-only login and hardening
- [x] Ubuntu Server part 2: users/sudo, UFW, unattended-upgrades, fail2ban (each verified)
- [x] osTicket help desk (VM 103) install write-up
- [x] osTicket post-install configuration (doc 09)
- [x] osTicket ticket lifecycle practice (doc 10)
- [ ] Metasploitable 2 + DVWA targets, and an isolation test (prove the lab can't get out)
- [ ] First attack write-ups (recon → exploitation → report)
- [ ] Active Directory lab (domain controller + Windows client)
- [ ] SIEM / log monitoring (e.g. Wazuh)
- [ ] VPN tunnel (Gluetun) for download containers
