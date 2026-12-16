---
title: Step-up MFA when someone activates an admin role
category: Identity and endpoint
order: 2
summary: A fresh MFA challenge only at the moment of PIM role activation, without touching anyone's normal sign-in, using Conditional Access authentication context.
tools: [Entra ID, PIM, Conditional Access, Authentication strengths]
mitre: [T1078.004, T1098.003]
---

## The problem

Admins sign in once in the morning and their MFA claim carries on for hours. If that session is stolen, so is the ability to activate privileged roles. I wanted a fresh MFA prompt at the point of elevation, with no change to everyday sign-ins.

## What I did

You can't attach a Conditional Access policy to PIM directly. The link is an **authentication context**:

1. Created an authentication context, `c1 PIM elevation`, published to apps.
2. Created a Conditional Access policy targeting that context instead of an app. All users, break-glass accounts excluded. Grant: require an authentication strength (MFA, or phishing-resistant MFA for the highest roles, but only once those admins have FIDO2 or Windows Hello for Business registered, or they can't elevate at all). Session: sign-in frequency **every time**, so it forces a new prompt instead of reusing the existing claim.
3. Ran it in report-only, then switched it on.
4. In PIM, set each role's activation requirement to that authentication context. Tested with one eligible account. Rollback is just setting the role back.

## Outcome

Normal sign-ins are unchanged. Activating a role now always means a fresh, strong MFA prompt. I wrote a short runbook for the team and a non-technical all-staff note with a screenshot of the prompt and the go-live date, so nobody thought it was phishing.

## What I'd tell someone else

- Don't also tick the old "require Azure MFA" option on the role. Use one mechanism.
- Activating two roles back to back may only prompt once. That's by design (a few minutes of clock tolerance), not a fault.
- Check your strongest admins can actually meet a phishing-resistant requirement before you enforce it on them.
