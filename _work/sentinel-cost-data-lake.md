---
title: "Sentinel cost: proving a table is safe to move before moving it"
category: Automation and cloud
order: 2
summary: Moving unused tables to the data lake tier is easy. Proving they're unused is the actual work, and it changed the answer.
tools: [Sentinel, Log Analytics, Data Collection Rules, Cost Management]
featured: true
featured_order: 6
---

## The problem

Sentinel ingestion was the biggest line in the security budget. The plan was to move tables that no analytics rule uses to the much cheaper data lake tier, and filter the noisy tables that had to stay.

## What I did

**Built the baseline.** Ingestion by table, then `AzureDiagnostics` broken down by category, because that one table hides a lot of different sources. That produced a first estimate of what we could save if everything on the shortlist moved.

**Re-checked before the decision meeting, and the number dropped.** I exported every analytics rule in the workspace, a couple of hundred including the ones our managed detection provider runs, and matched them against every table on the shortlist. The `Device*` tables and non-interactive sign-in logs turned out to be heavily used by the provider's rules, and one storage table was used by a single rule. Those had to stay. I presented the corrected, smaller figure, not the attractive one.

**Used the real rate.** I swapped the list price for the billed rate from Cost Management, so the saving was what we'd actually see on the invoice.

**Agreed the list, then moved it.** The provider signed off the movable tables. Microsoft's documented menu for the change didn't exist in our tenant, so I found the equivalent route, checked it with the provider first, and guided a colleague with the right workspace permissions through it.

**Filtered what had to stay.** Data collection rule transformations on two noisy tables that rules depend on cut their ingestion by around 80% without dropping the fields the rules use.

## Outcome

Storage and gateway access logs moved to the lake tier, two tables filtered, and every rule dependency written down with a change ticket, so anyone can see why each table is where it is.

## What I'd tell someone else

- Your rule dependencies include rules you didn't write. Check the provider's and any content hub solutions too.
- Re-validate before you present. A big number that turns out wrong costs more trust than a smaller one that holds.
- Permissions for this work are Azure RBAC on the workspace, not Entra roles. Sort that out before the change window.
