# 07: Ubuntu Server: Install, Hardening, Firewall & Recovery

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

## 6. Users, groups and least privilege
```bash
sudo adduser --disabled-password --gecos "" analyst
sudo groupadd helpdesk
sudo usermod -aG helpdesk analyst
```
`analyst` is a limited account: a member of `helpdesk`, with no sudo rights.

**Verification**
```bash
id analyst
sudo -l -U analyst
```
Result: `groups=...,1002(helpdesk)` and `User analyst is not allowed to run sudo`.

![Users and groups](img/07-users-groups.png)

## 7. Firewall (UFW)
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
sudo ufw enable
```
Only SSH from my home network is allowed in. Everything else is dropped.

**Verification** (from my Mac, not the server)
```bash
ssh ubuntu-srv 'echo firewall-ok'                          # prints firewall-ok
nc -z -G 3 192.168.1.25 80 || echo "port 80 blocked"      # prints port 80 blocked
```

![UFW status](img/07-ufw-status.png)
![UFW test from the Mac](img/07-ufw-test.png)

## 8. Automatic security updates
```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

**Verification**
```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
sudo unattended-upgrade --dry-run --debug 2>&1 | tail -5
```
Result: both settings are `"1"`, and the dry run ends with `InstCount=0 DelCount=0 BrokenCount=0` and `upgrade result: True`. Only security updates install automatically, and regular updates stay manual.

![Automatic updates](img/07-auto-updates.png)

## 9. fail2ban
```bash
sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban
```
The default `sshd` jail watches the SSH log and bans IPs that keep failing to log in. With password login already off, this is a second layer of protection.

**Verification**
```bash
sudo fail2ban-client status sshd
```
Result: the `sshd` jail is active, with 0 failed and 0 banned.

![fail2ban status](img/07-fail2ban.png)

## 10. Full system upgrade
```bash
sudo apt update && sudo apt full-upgrade -y
sudo reboot
```
This installed the 56 regular (non-security) updates that automatic updates skip, including a new kernel.

**Verification**
```bash
apt list --upgradable 2>/dev/null | tail -n +2 | wc -l    # 0 left
uname -r                                                  # 7.0.0-48-generic
cat /var/run/reboot-required 2>/dev/null || echo "no reboot needed"
sudo ufw status | head -1                                 # still active after reboot
```

![Full upgrade check](img/07-full-upgrade.png)

## Troubleshooting: locked out of my own server
Coming back after two weeks, my SSH key's passphrase and the `labadmin` password both failed. I recovered without reinstalling:

1. **Booted the VM from the Ubuntu install ISO** (SeaBIOS boot menu, then the DVD), opened **Help → Enter shell**, and found the disk with `lvs`.
2. **Mounted the root volume and reset the password:** `mount /dev/ubuntu-vg/ubuntu-lv /mnt` then `chroot /mnt passwd labadmin`.
3. **Temporarily allowed password SSH** in the hardening file, rebooted, then **made a new ED25519 key** on my Mac, added it to the macOS Keychain, and installed it with `ssh-copy-id`.
4. **Turned password login back off** and confirmed it: a password-only login now returns `Permission denied (publickey)`.

**Lesson:** store every credential in a password manager the moment you create it, and test the stored copy right away.

## What I learned
- **Keys beat passwords:** with password login off, password guessing attacks don't work at all.
- **Test before you lock the door:** always keep one session open while changing SSH settings.
- **Drop-in config files** keep custom settings safe and easy to find.
- **Prove every change:** each step above ends with a test and its real output.
- **Physical (console) access beats everything:** that's why recovery worked, and why console access must be protected too.

## Next steps
- [ ] Give the server a real job: a web server or Wazuh
