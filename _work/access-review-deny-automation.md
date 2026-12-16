---
title: Making access review "Deny" actually remove people
category: Automation and cloud
order: 3
summary: Entra access reviews can block and delete guests on deny, but not member accounts. A runbook that closes the gap for third-party staff without ever touching an employee.
tools: [Entra ID Governance, Azure Automation, Microsoft Graph, PowerShell, Managed identity]
mitre: [T1078]
featured: true
featured_order: 4
---

## The problem

We reviewed third-party access regularly, but a "Deny" decision didn't always mean the access went away. For guests, Entra can do it natively. For third-party staff with member accounts, it can't: the review records the decision and nothing happens.

## What I did

### Guests: use what's built in

One review covering all the per-supplier guest groups, scoped to guests only, with group owners as reviewers so each owner only sees their own people. Auto-apply on, and the deny action set to *block sign-in for 30 days, then remove the user from the tenant*. Two things worth knowing: the scope can't be edited after creation, and neither can the group list, so adding a new supplier group means recreating the review. I added that step to the new-supplier process.

### Member accounts: a runbook

An Azure Automation runbook in PowerShell, running as a system-assigned managed identity with only the Graph permissions it needs. It:

1. Reads **Deny** decisions only from an allow list of named reviews, held in an Automation variable.
2. Checks the account against the third-party naming convention, so it can never act on an employee.
3. Disables the account and writes a marker to an unused extension attribute: `ARDisabled;<date>;<review>`.
4. Runs daily. Anything still carrying the marker and still disabled after 60 days is deleted. Anything that's been re-enabled has its marker removed.
5. Has a `DryRun` switch and logs every action.

The marker is the important part. The runbook never goes looking for "disabled users" in general, so someone disabled for a completely different reason, like long-term leave, is never in scope.

Finding a free extension attribute before using one:

```
GET https://graph.microsoft.com/v1.0/users/$count?$filter=onPremisesExtensionAttributes/extensionAttribute15 ne null
ConsistencyLevel: eventual
```

I chose Azure Automation over a Logic App because it's the same PowerShell as the manual scripts, it uses a managed identity cleanly, and it's easy to dry-run.

### Telling reviewers what's happening

A short internal page explaining the review did more than Microsoft's notification email alone. It covered what they're reviewing, the deadline, and what happens if they don't respond.

## Outcome

A deny decision now ends in removal for both guests and third-party member accounts, with a 60-day window to reverse mistakes and a log for every action as audit evidence.

## What I'd tell someone else

- Automation that deletes accounts needs two independent guards: a narrow input (named reviews only) and a narrow target (naming convention plus a marker it set itself).
- Build in the undo window. Deleted users can be restored for 30 days, but disabled-then-delete gives you more room and a clearer trail.
