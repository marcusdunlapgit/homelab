# 07: Ubuntu Server: Install, SSH Keys & Hardening

## Goal
Build a Linux server I manage only over SSH, like a real admin would: static IP, key-only logins, no root login, and fully patched. This VM is my practice box for Linux administration.

## 1. The VM
| Setting | Value |
|---|---|
| VM | 104 `ubuntu-srv` |
| OS | Ubuntu Server 26.04 LTS |
| CPU / RAM | 2 cores (host type), 2048 MB |
| Disk | 32 GB on local-lvm, discard on |
| Network | vmbr0, VirtIO |
| Guest agent | On |

The ISO was uploaded to Proxmox from a USB drive. During install I chose LVM, created a regular admin user (`labadmin`), and installed OpenSSH.

## 2. Static IP
| Setting | Value |
|---|---|
| Address | 192.168.1.25/24 |
| Gateway / DNS | 192.168.1.1 |

**Why:** a server's address shouldn't change, or SSH configs and firewall rules break. I checked the IP wasn't already in use before assigning it.

## 3. SSH key login
I made a dedicated lab key on my Mac instead of reusing a personal one:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_lab
ssh-copy-id -i ~/.ssh/id_ed25519_lab.pub labadmin@192.168.1.25
```

- The key has a passphrase, stored in my password manager and unlocked through the macOS Keychain.
- On the first connection, I checked the server's host key fingerprint against the one shown on the VM console before trusting it.
- An `~/.ssh/config` entry lets me connect with just `ssh ubuntu-srv`:

```
Host ubuntu-srv
    HostName 192.168.1.25
    User labadmin
    IdentityFile ~/.ssh/id_ed25519_lab
    UseKeychain yes
```

## 4. Hardening SSH
I put my changes in a drop-in file instead of editing the main config, so updates won't overwrite them:

`/etc/ssh/sshd_config.d/00-hardening.conf`
```
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

```bash
sudo sshd -t && sudo systemctl restart ssh
```

**Verification:** I kept my working session open, then tried a password-only login from a second terminal. It was **denied**, and key login still worked. Keeping the first session open meant a mistake couldn't lock me out.

## 5. Patching and cleanup
```bash
sudo apt update && sudo apt full-upgrade
sudo reboot
sudo apt autoremove
```

- The upgrade brought in a new kernel, so I rebooted and confirmed the new one was running (`uname -r`).
- `autoremove` cleared the old kernel.
- I checked disk space with `df -h` and `lvs`. The root volume already had about 30 GB, so it didn't need to be grown.

## What I learned
- **Keys beat passwords:** with password login off, password guessing attacks don't work at all.
- **Test before you lock the door:** always keep one session open while changing SSH settings.
- **Drop-in config files** keep custom settings safe and easy to find.

## Next steps
- [ ] Users, groups and sudo (a limited `analyst` user and a `helpdesk` group)
- [ ] UFW firewall: allow SSH from the LAN only
- [ ] Automatic security updates (`unattended-upgrades`)
- [ ] fail2ban to block repeated failed logins
- [ ] Give the server a real job: a web server or Wazuh
