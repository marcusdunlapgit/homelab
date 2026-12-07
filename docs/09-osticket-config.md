# 09: osTicket Help Desk: Post-Install Configuration

## Goal
Turn a fresh osTicket install (doc 08) into a working help desk: correct time, permission roles, departments, a cross-department team, agents, customers, SLAs, and help topics. This is the same structure a real IT help desk uses to route and prioritize tickets.

## 1. Fix the clock first
SLA timers and due dates depend on accurate time, so this came before anything else.

The VM was on the wrong time zone. I set Windows to Central, pointed Windows Time at an internet time source, and set osTicket's default time zone to `America/Chicago` (Admin Panel → Settings → System).

```powershell
Set-TimeZone -Id "Central Standard Time"
Set-Service w32time -StartupType Automatic
w32tm /config /manualpeerlist:"time.windows.com" /syncfromflags:manual /update
w32tm /resync /force
```

**Verification:** `w32tm /query /status` shows `Source: time.windows.com` and a recent successful sync.

![Time zone](img/09-timezone.png)
![Time sync](img/09-time-sync.png)

## 2. Roles
**Admin Panel → Agents → Roles.** A role is a bundle of permissions assigned to agents. I created **Supreme Admin** with every permission checked.

![Roles](img/09-roles.png)

## 3. Departments
**Admin Panel → Agents → Departments.** Departments control which agents see which tickets. I added **SysAdmins** as a top-level department next to the defaults (Support, Maintenance).

![Departments](img/09-departments.png)

## 4. Teams
**Admin Panel → Agents → Teams.** A team pulls agents from different departments to own one area. I created **Online Banking**.

![Teams](img/09-teams.png)

## 5. User settings
**Admin Panel → Settings → Users.** I left **Registration Required** unchecked, so anyone can submit a ticket without creating an account. That keeps testing simple; many real help desks require login instead.

![User settings](img/09-user-settings.png)

## 6. Agents (staff)
**Admin Panel → Agents → Add New.**

| Agent | Username | Department | Role |
|---|---|---|---|
| Jane Doe | jane | SysAdmins | Supreme Admin |
| John Doe | john | Support | View only |

- Lab emails use `example.com`, a domain reserved for testing (osTicket rejects `.local`).
- I skipped "require password change at next login" because I sign in as these agents myself. In production I'd leave it on so only the employee knows their password.

![Agents](img/09-agents.png)

## 7. Users (customers)
**Agent Panel → Users → Add User.** Created **Karen** and **Ken** as the customers who will submit tickets.

![Users](img/09-users.png)

## 8. SLAs
**Admin Panel → Manage → SLA.** An SLA sets how long a ticket can wait for a response before it's marked overdue.

| SLA | Grace period | Schedule |
|---|---|---|
| Sev-A | 1 hour | 24/7 |
| Sev-B | 4 hours | 24/7 |
| Sev-C | 8 hours | Business hours |

![SLAs](img/09-sla.png)

## 9. Help topics
**Admin Panel → Manage → Help Topics.** The choices a customer picks when opening a ticket, all top-level:

- Business Critical Outage
- Personal Computer Issues
- Equipment Request
- Password Reset
- Other

![Help topics](img/09-help-topics.png)

## Troubleshooting
### Times showed 2 hours off after changing the time zone
1. **Departments showed a Created time 2 hours behind.** MySQL started before the time zone change, so it was still on the old zone. Fix: `Restart-Service MySQL`.
2. **Then a new team showed 2 hours ahead.** osTicket detects the database's time zone at login and keeps it for the session. My session started before the MySQL restart, so it still assumed the old zone and converted wrong. Fix: log out and back in.

**Verification:** the Online Banking team's Last Updated time matched the clock. Records created during install (before the fix) stay 2 hours off, which is expected.

**Lesson:** after changing a server's time zone, restart every service that caches it (database, then app sessions), and set the time zone *before* installing apps.

## What I learned
- Accurate time is a dependency for SLAs, logs, and audits; fix it first.
- Departments limit who sees a ticket; teams group people across departments; roles decide what they can do.
- SLAs turn "respond quickly" into a measurable target.
- Use reserved test domains (`example.com`) for fake accounts.

## Next steps
- Work tickets through their full lifecycle as Karen (customer), Jane and John (agents): create, assign, set SLA, respond, resolve, close (doc 10).
