# 02: Docker in an Unprivileged LXC Container

## Goal
One lightweight container that runs all my self-hosted Docker apps, without giving it root on the host.

## Container settings (CT 100 `docker`)
| Setting | Value | Why |
|---|---|---|
| Template | Debian 13 (trixie) | Stable, small |
| Unprivileged | Yes | Root inside the container is **not** root on the host |
| Features | `nesting=1`, `keyctl=1` | Required for Docker to run inside LXC |
| CPU / RAM | 2 cores / 2 GB (+512 MB swap) | Enough for a few apps; easy to raise later |
| Root disk | 16 GB | OS and Docker images |
| Mount point `mp0` | 150 GB → `/downloads` | Kept separate, **backups off** (replaceable data) |
| Mount point `mp1` | 50 GB → `/books` | Kept separate, **backups on** (library data) |
| Network | `192.168.1.21/24` static | Predictable address for bookmarks and firewall rules |
| Start at boot | Yes | Apps come back after a power loss |

## Installing Docker the right way
I used **Docker's official apt repository** instead of the older Debian package. The repo is defined in the modern deb822 format (see [`configs/ct100-docker/docker.sources`](../configs/ct100-docker/docker.sources)), and its signing key is pinned to `/etc/apt/keyrings/docker.asc`.

```bash
apt update
apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
docker run hello-world   # verify
```

## App layout
Each app gets its own folder and its own `compose.yaml`:
```
/opt/kavita/compose.yaml
/opt/qbittorrent/compose.yaml
```
A dedicated `media` user (UID/GID 1000) owns `/books` and `/downloads`. Containers run as that user through `PUID`/`PGID`, not as root.

## Troubleshooting
**Multi-line paste failed in the console.**
Pasting a multi-line heredoc into the Proxmox noVNC console garbled the file. Fixes:
- Use the **xterm.js** console, which handles paste properly.
- Or write the file with a single-line `printf` command.

**Login confusion.**
The container login is `root`, not the Proxmox web UI user. In an unprivileged container, that `root` is mapped to an unprivileged user on the host.

## Skills shown
LXC containers · Docker and Compose · Package repo management · Linux users and permissions
