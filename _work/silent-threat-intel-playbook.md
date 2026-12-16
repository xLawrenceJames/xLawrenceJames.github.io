---
title: A threat intel playbook that had failed silently for years
category: Automation and cloud
order: 1
summary: Every run of an indicator import playbook had failed since the day it was deployed. Detections depending on it had been matching nothing.
tools: [Sentinel, Logic Apps, Azure Resource Graph, Cost Management]
---

## The problem

During a routine review of Sentinel automation, I noticed a Logic App that imported IP reputation indicators into Sentinel. Every run had failed, thousands of times an hour, going back years.

## What I did

**Found the cause.** The API connection had been deployed from a template but never authorised: `401 Unauthenticated`, with an empty `authenticatedUser`. It had never worked once.

**Checked for others like it.** A Resource Graph query across every `Microsoft.Web/connections` resource in the tenant, looking for the same unauthenticated state.

**Proved the impact.** `ThreatIntelIndicators` had no indicators from that feed, ever. So any analytics rule relying on it had been matching against nothing. I also pulled the real cost from Cost Management, so the conversation was about evidence rather than "this looks wrong".

**Tried to find who deployed it.** The Activity Log didn't go back far enough, so that went down as unknown.

**Fixed it with the least access I could.** I took the evidence to the owning team and disabled the workflow using the Logic App Operator role, rather than asking for anything broader.

## Outcome

The wasted spend stopped, a detection gap nobody knew about was surfaced, and I recommended failure alerting on playbooks and owner tags on automation resources so the next one gets noticed in days, not years.

## What I'd tell someone else

"It's running" is not "it's working". Monitor automation failures and data freshness, not just whether the automation exists. A threat intel feed that has never delivered a single indicator looks exactly the same on a dashboard as one that's working, unless you check what it's actually written.
