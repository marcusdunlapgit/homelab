# 06: Backups, Restore Testing & Host Hardening

## Goal
Protect everything in the lab so a bad update, a mistake or a broken VM can be undone, and make the Proxmox admin login harder to break into.

## 1. Patch the host
Before making other changes, I fully updated the host:
```bash
apt update && apt full-upgrade
```
No new kernel was installed, so no reboot was needed. *(If `proxmox-kernel` is in the upgrade list, shut down the guests and reboot the host afterward.)*

## 2. Two-factor login (TOTP)
The Proxmox web UI is the keys to the whole lab, so a password alone isn't enough.

| Setting | Value |
|---|---|
| Location | Datacenter → Permissions → Two Factor |
| Method | TOTP (6-digit code from an authenticator app) |
| Account | `root@pam` |
| Recovery | One-time recovery keys, stored in my password manager |

**Verification:** I logged in from a private browser window. It asked for the code, and access worked only after I entered it. I kept the original session open until the test passed, so a mistake couldn't lock me out.

## 3. Nightly backup job
| Setting | Value | Why |
|---|---|---|
| Schedule | Daily at 02:00 | Runs when nothing is in use |
| Selection | All VMs and containers | New guests are included automatically |
| Mode | Snapshot | Guests keep running during the backup |
| Compression | ZSTD | Fast, with a good compression ratio |
| Retention | Keep last 2 | Fits the free space, with room for ISOs |
| Excluded | The Docker CT's downloads mount point | Replaceable data; it would only waste space |

The first run finished with `TASK OK`.

## 4. Restore test
**A backup you haven't restored is only a guess.** I tested a real restore without touching production:

1. Restored the Pi-hole container's backup to a **new ID (900)**, with *Unique* on (new MAC address) and *Start after restore* **off**. Starting it would have created an IP conflict with the real Pi-hole.
2. Checked the copy's resources against the original: the RAM, cores and disk matched.
3. Removed the test container with *Purge*, then confirmed the real Pi-hole was still running and answering DNS.

## Known limitation and next steps
- The backups sit on the **same disk** as the VMs. That covers mistakes and bad updates, but not disk failure. **Next:** add an external ext4 USB drive as a second backup target, so a copy lives off the server's disk.
- **Next:** add a UPS with a USB connection so the host shuts down cleanly during a power outage.

## Troubleshooting: locked out after moving the server
After I moved the server, my management laptop got a **new DHCP address** from the router. The OPNsense GUI rule only allows that laptop's old address, so the GUI timed out.

- **Diagnosis:** ARP showed the firewall was up, so the problem wasn't the network; the laptop's IP had changed.
- **Fix:** from the OPNsense console, I ran `pfctl -d` to turn the filter off for a moment, updated the management alias to the new address, then applied the rules, which turned the filter back on.
- **Prevention:** I created a **DHCP reservation** on the router so the laptop always gets the same address.
- **Verified:** HTTPS to the GUI works, and ping and SSH stay blocked.

## Skills shown
Patch management · Multi-factor authentication · Backup policy and retention · Disaster recovery testing · Firewall troubleshooting · DHCP reservations
