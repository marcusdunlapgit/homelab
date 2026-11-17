# 03: Kavita: Self-Hosted Library with Access Control

## Goal
A self-hosted reading server for books, comics, and manga, shared with several users. Each user sees **only** the content meant for them.

## Deployment
Kavita runs from Docker Compose in CT 100 (config: [`configs/ct100-docker/kavita/compose.yaml`](../configs/ct100-docker/kavita/compose.yaml)).
- Image: `lscr.io/linuxserver/kavita`
- Runs as the non-root `media` user (PUID/PGID 1000)
- `/books` on the container host is mounted read/write as `/data`
- Web UI on port `5000`, LAN only. Nothing is port-forwarded.
- `restart: unless-stopped` so it comes back after reboots

## Library design
```
/data
├── Books/  Comics/  Manga/        → shared libraries
└── Private/
    ├── Books/  Comics/  Manga/    → restricted libraries (adult content)
```
That makes six libraries: three shared and three restricted.

## Access control (least privilege)
| Account type | Libraries | Roles |
|---|---|---|
| Admin | All (management only) | Admin |
| Owner (daily use) | All 6 | Standard user, **not** admin |
| Adult users | 3 shared | Standard user |
| Child accounts | Shared only (some limited to Books) | Login + Bookmark only |

Design decisions:
- **The admin account is separate from the daily-use account.** Everyday reading doesn't happen with admin rights.
- **Library access is granted one library at a time.** The account wizard can tick "all libraries," and that is never used.
- **Restricted libraries are visible to one account only.**
- New users join by **invite link**. Email isn't required, so no real addresses are stored.

## Lesson learned
During setup I briefly gave an account access to a restricted library by mistake. I caught it while reviewing the user list and fixed it right away. Since then I follow a rule: **confirm access before granting it, and check the user's library list after every change.**

## Skills shown
Docker Compose · Role-based access control · Least privilege · Data organization
