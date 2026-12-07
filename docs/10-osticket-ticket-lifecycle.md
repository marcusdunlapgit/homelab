# 10: osTicket Help Desk: Working Tickets Through Their Lifecycle

## Goal
Play every role in a help desk: customer, tier-1 agent, sysadmin, and admin. Work three tickets from intake to resolution while setting priority, SLA, department, and ownership, and see how permissions decide who can see and change what.

**Cast**
| Name | Role in osTicket |
|---|---|
| Karen, Ken | Customers (users) |
| John Doe | Tier-1 agent, Support department |
| Jane Doe | SysAdmin, SysAdmins department, Online Banking team lead |
| Marcus (me) | Help desk admin |

## Prep
Deleted the unused **Maintenance** department so tickets route only to **Support** or **SysAdmins**.

![Departments](img/10-departments.png)

## Results at a glance
| # | Ticket | SLA | Priority | Final dept | Resolved by | Time to resolve |
|---|---|---|---|---|---|---|
| 1 | Entire mobile/online banking system is down | Sev-A (1 h) | Emergency | SysAdmins | Jane | 37 min |
| 2 | Accounting department needs Adobe upgrade, broken | Sev-B (4 h) | High | Support | John | 3 min |
| 3 | CFO's laptop will no longer turn on | Sev-A (1 h) | Emergency | SysAdmins | Jane | 9 min |

All three tickets met their SLA.

## Ticket 1: Business-critical outage
**Intake.** Karen submitted it from the customer portal (`/osTicket/`) under *Business Critical Outage*.

![Ticket 1 created](img/10-t1-created.png)

**Triage as John.** The ticket arrived with defaults that didn't fit an outage: Normal priority, Default SLA (18 hours), Support department, unassigned. John's *View only* role only allowed internal notes.

![John's view](img/10-t1-john-view.png)

**Escalation as admin.** Priority → Emergency, SLA → Sev-A, assigned to the **Online Banking** team, transferred to **SysAdmins**. The due date moved to one hour after creation, and the thread logged every change with who and when (an audit trail).

![Escalated](img/10-t1-escalated.png)

**Verification:** logged in as John, the ticket was gone from his queue. Department ownership controls visibility.

![Hidden from John](img/10-t1-john-hidden.png)

**Resolution as Jane.** Replied to Karen and set the status to Resolved at 9:49, 23 minutes before the deadline.

![Resolved](img/10-t1-resolved.png)
![Closed ticket](img/10-t1-closed.png)

## Ticket 2: Software issue handled by tier 1
First I raised John's role from *View only* to *Expanded Access* so he could work tickets. New agents often start with read-only access and gain more as they're trained.

![John's role](img/10-john-role.png)

Ken submitted the ticket. John set Sev-B and High, **claimed** it, replied, and resolved it himself, all in Support with no escalation.

![Ticket 2 created](img/10-t2-created.png)
![Reply posted](img/10-t2-reply.png)
![Ticket 2 closed](img/10-t2-closed.png)

## Ticket 3: Escalation that locks the agent out
Karen reported the CFO's laptop wouldn't power on before a 2 PM board meeting. John set Sev-A and Emergency and transferred it to SysAdmins.

![Ticket 3 created](img/10-t3-created.png)

**What happened:** the transfer succeeded, and the ticket immediately vanished from John's queue. The agent who took the call could no longer follow up.

![Transferred](img/10-t3-transferred.png)

**Fix:** as admin, I gave John *Extended Access* to SysAdmins with the *View only* role.

**Verification:** John can see the ticket and add internal notes, but cannot reply, edit, assign, or transfer it. That's least privilege: enough access to follow up, not enough to change another team's work.

![John view-only](img/10-t3-john-viewonly.png)

Jane claimed it, replied, and resolved it at 10:07.

![All closed](img/10-t3-closed.png)

## Troubleshooting
### Team didn't appear in the Assign list
**Symptom:** *Assign → Team* showed an empty list.
**Cause:** osTicket only lists teams that have members, and Online Banking had none.
**Fix:** added Jane (lead) and Marcus as members, then assigned.

![Team members](img/10-team-members.png)

### Customer portal asked for a login
Registration Required was still on even though the settings page looked unchecked. Re-saving it unchecked fixed it.

### Agent locked out after failed logins
After several wrong passwords osTicket locked the staff logins for a few minutes. I waited, signed in as admin, reset John's password, and confirmed he wasn't marked Locked.

## What I learned
- Defaults are rarely right: triage means fixing priority, SLA, and owner as soon as a ticket comes in.
- Departments control **who can see** a ticket; roles control **what they can do**; teams group people across departments.
- Transferring a ticket can lock out the person who took the call. Plan access for follow-up.
- Least privilege: give view-only access where someone only needs to watch.
- The ticket thread is an audit log; every change is timestamped and tied to a person.
- In real help desks, tickets come in by phone, chat, email, web form, or someone walking up. Log everything, even quick fixes, because metrics matter.

## Next steps
- Connect email so customers get replies automatically.
- Repeat this lab from the checklist without notes until it's routine.
