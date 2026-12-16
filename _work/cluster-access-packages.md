---
title: Governing privileged cluster access with access packages
category: Identity and endpoint
order: 1
summary: About 30 Entra groups controlled who could reach which Kubernetes cluster. I moved them onto access packages with owner approval, expiry and quarterly reviews that apply themselves.
tools: [Entra ID Governance, Access packages, Access reviews, Microsoft Graph PowerShell, AKS]
mitre: [T1078.004]
---

## The problem

Access to each AKS cluster was controlled by a pair of Entra security groups, one for users and one for admins, about 30 groups in total. People were added by hand and stayed forever. The ask was quarterly access reviews per cluster, owned by the cluster owner, where the owner's decision is applied without the security team doing anything.

## What I did

**Designed it around how people actually ask for access.**

- One catalogue, "Kubernetes access", with every cluster group added as a resource.
- One access package per cluster and role, so a requester picks Users or Admin and the owner approves exactly that. Users and Admin packages for the same cluster are marked incompatible where nobody should hold both.
- Two-stage approval: the named cluster owner (with a backup), then security. I deliberately didn't use the "group owners" approver option, because it only works if the group has owners, and that reopens a side door around the package.
- Up to 365 days of access, with the requester able to ask for less.
- Reviews set on the package policy itself: quarterly, 14 days, owner as reviewer. No response on production clusters means access is removed. On non-production it takes the recommendation.

**Moved existing members onto the package.** Anyone added directly to a group is invisible to entitlement management: no expiry, no package review. I exported the members and added them as direct assignments on the package so they're governed like everyone else.

**Thought about the owners' workload.** One person owning six clusters could get 12 reviews a quarter. I gave each cluster's packages the same start date so they arrive together, and said so in the launch message.

**Piloted with a throwaway group first** and tested the full loop: request, approve, assigned, review, deny, stop, removed. Then built the rest with a Graph PowerShell loop over a CSV, tested on one group and compared against the pilot before running the rest.

## Things I got wrong or learned the hard way

- I was told group reviews only see direct members. That's wrong: they show nested members too. The real issue is that nested members aren't *assigned* anything you can expire, so removing them means editing a group you might not own.
- A review only includes assignments that existed when it started. Assign yourself after it kicks off and you won't be in it.
- Decisions apply when the review ends, not when the reviewer clicks. Stopping the review applies them straight away, and group removal then takes 15 to 30 minutes.
- Review emails come from a Microsoft governance sender and get caught by inbox rules. Warn owners to expect them.

## Outcome

Every cluster's access now has a named owner, an approval trail, an expiry date and a review that enforces itself. Access requests go through My Access instead of a ticket to whoever has admin rights.

## What I'd tell someone else

Pilot with a test group and a colleague as approver. You can't approve your own request, and reviewing yourself isn't a real test.
