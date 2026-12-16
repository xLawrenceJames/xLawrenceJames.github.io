---
title: Small automations that save a security team hours
category: Automation and cloud
order: 5
summary: A set of Power Automate flows for the jobs that kept falling through the gaps, built on service identities so they don't break when someone leaves.
tools: [Power Automate, Microsoft Graph, SharePoint, Teams, Key Vault, Office Scripts]
---

## The problem

A lot of security and IT admin work is small, repetitive and easy to forget: removing temporary access when it expires, noticing new groups, chasing licences left on leavers' accounts. None of it is hard. It just doesn't happen reliably when it depends on someone remembering.

## What I built

**Time-boxed access.** Requests with a start and end date go into a SharePoint list. A daily flow adds the user to the group on the start date and removes them after the expiry date, writing *granted on* and *removed on* back to the list. The expiry date is the plan, the removed date is the proof. Each branch sits in a scope with a failure path that marks the row as an error and tells the team. Access packages are the proper long-term answer, but this was built in a day and closed the gap straight away.

**Licences on disabled accounts.** A daily flow queries Graph for disabled users still holding licences and posts one adaptive card to the security channel. It deliberately keeps no "already reported" state, so the same names appear every day until someone fixes them.

```
GET https://graph.microsoft.com/v1.0/users?$filter=accountEnabled eq false and assignedLicenses/$count ne 0
    &$select=displayName,userPrincipalName,assignedLicenses&$count=true
ConsistencyLevel: eventual
```

**New group tracking.** A scheduled flow pulls groups created since the last run and posts them as a single batched Teams card, so new groups get an owner and the right access package before they sprawl.

**Emails from a service identity, not a person.** Welcome emails and notifications are sent through Graph by an app registration with only `Mail.Send`, restricted by an Exchange application access policy to one no-reply mailbox. The secret sits in Key Vault and the actions are marked secure so it never shows in run history.

**Teams message to a To Do task**, and an Office Script that edits an emailed Excel report before passing it on, for a recurring manual job someone was doing every week.

## Things that cost me time

| Problem | Cause | Fix |
|---|---|---|
| A condition after an approval never matches | Expressions use the action's internal name, so renaming an action breaks them silently | Use the dynamic content picker or check *Peek code* |
| Owners get "flow failed" emails when it stops on purpose | Terminate set to Failed | Terminate as Succeeded or Cancelled. Keep Failed for real errors |
| `IDX14102` on a Graph call | Token passed with quotes or without `Bearer ` | Build the header with `concat('Bearer ', ...)` |
| Flows break after a laptop rebuild | Connections owned by a personal account | Service account or app connections, plus a co-owner on every flow |

## Outcome

Temporary access is now removed on time with an audit trail, licences on leavers get cleaned up because the reminder doesn't stop, and new groups are visible the day they appear.

## What I'd tell someone else

- Every flow gets a co-owner and a failure path.
- Use app identities so the audit log shows automation, not a person.
- Power Automate for business process (approvals, emails, lists). Sentinel automation rules and Logic Apps for incident-driven work.
