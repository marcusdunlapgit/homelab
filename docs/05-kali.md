# 05: Kali Linux Attack VM

## Goal
An attack machine that can reach the isolated lab through OPNsense, and still has normal internet access for updates.

## Verify the download first
I downloaded the Kali 2026.3 installer and checked it against the official `SHA256SUMS` before using it:
```bash
shasum -a 256 kali-linux-2026.3-installer-amd64.iso
# db9cbed33edb45727d16911813c2434fcd1419585007884153be22a03b30ec2f  ✅ matches
```

## VM settings (VirtualBox on macOS, Intel)
| Setting | Value |
|---|---|
| Type | Debian (64-bit) |
| CPU / RAM | 4 cores / 8 GB |
| Disk | 60 GB, dynamically allocated |
| Network | **Bridged** to the Mac's Wi-Fi, so the VM gets its own LAN address |
| Desktop | Xfce + default/top-10 tool set |
| Clipboard | Host → Guest only |

## Networking
Static IP plus a **static route** that sends only lab traffic through OPNsense:
```bash
sudo nmcli connection modify "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses 192.168.1.40/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns 192.168.1.1 \
  ipv4.routes "10.10.10.0/24 192.168.1.30"
sudo nmcli connection up "Wired connection 1"
```
Internet traffic goes out the normal gateway. Traffic for `10.10.10.0/24` goes to the OPNsense WAN at `192.168.1.30`.

## Verification
```bash
ping -c 3 10.10.10.1       # 3/3 received: firewall rule + route work
ping -c 3 deb.debian.org   # 3/3 received: internet still works
```

## Baseline snapshot
I fully updated the VM (`apt update && apt full-upgrade`), shut it down, and took a VirtualBox snapshot named **`clean_install`**. If a tool or experiment breaks the VM, I can roll back in seconds.

## Troubleshooting
**The VirtualBox wizard forced an unattended install.**
The wizard detected the ISO as Ubuntu and switched to unattended setup. Fix: create the VM **without** an ISO, then attach the ISO in *Settings → Storage*.

**The installer opened in text mode.**
I reset the VM and picked **Graphical install** from the boot menu.

## Skills shown
Supply-chain hygiene (checksum verification) · Linux networking with NetworkManager · Policy routing · VM snapshots
