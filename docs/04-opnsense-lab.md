# 04: OPNsense Firewall + Isolated Attack Lab

## Goal
A network where intentionally vulnerable machines can be attacked safely. It must **never** reach my home network or the internet, and only my attack VM may reach it.

## Design
| Piece | Setting |
|---|---|
| Lab bridge | `vmbr1` on Proxmox: **no physical NIC, no host IP** |
| OPNsense VM 101 | Two NICs: WAN on `vmbr0`, LAN on `vmbr1` |
| WAN (`vtnet0`) | `192.168.1.30/24`, gateway `192.168.1.1` |
| LAN (`vtnet1`) | `10.10.10.1/24`, DHCP `.100–.200` |
| Targets | Metasploitable `10.10.10.10`, DVWA `10.10.10.11` *(next)* |

I verified the OPNsense 26.7 installer ISO against its published checksum before uploading it to Proxmox.

## Firewall rules

**Aliases**
| Alias | Value | Purpose |
|---|---|---|
| `Kali` | `192.168.1.40` | The only attack machine allowed in |
| Management laptop | single host | The only machine allowed to reach the firewall GUI |

**WAN rules** (everything else is denied by default)
| # | Action | Proto | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|
| 1 | Pass | TCP | Management laptop | This firewall | 443 | | Admin GUI |
| 2 | Pass | IPv4 any | `Kali` | LAN net | any | ✅ | Kali to attack lab |

**LAN rules**
- The default **"Allow LAN to any" rules (IPv4 and IPv6) are disabled**, so lab machines get no route to the home network or the internet.
- The automatic anti-lockout rule stays on.

**WAN settings**
- *Block private networks* and *Block bogon networks* are **off**. The WAN side is my private home LAN, so leaving them on would block legitimate traffic.
- *Disable reply-to* is **on** (see troubleshooting).

## Verification
With the packet filter on:
- The management laptop can open the GUI (HTTP 200). Ping and ports 22, 53, and 80 are blocked.
- The Kali VM can ping `10.10.10.1` through the firewall (see [05](05-kali.md)).
- *Next:* boot Metasploitable and prove it **cannot** reach the internet or the home LAN.

## Troubleshooting
**Replies from the firewall went to the wrong place.**
OPNsense adds `reply-to` to WAN rules, which sends return traffic to the WAN gateway (`192.168.1.1`). The Kali VM sits on the *same* subnet as the WAN, so its replies were routed away from it. Enabling **Firewall → Settings → Advanced → Disable reply-to** fixed it.

**Locked out of the GUI after a change.**
OPNsense re-enables the packet filter on every filter reload. During initial setup I used the console shell (option 8) and `pfctl -d` to regain access, then wrote the proper allow rule.

**Rule cleanup.**
I found and deleted a leftover test rule ("Macbook to Macbook https") that did nothing. Keeping the rule set minimal makes it easier to audit.

**Useful commands**
```bash
pfctl -sr                        # show loaded rules
tail -f /var/log/filter/latest.log
```

## Skills shown
Firewall administration · Network segmentation · Aliases and rule design · Packet filter troubleshooting
