---
title: "Token replay: 5,000 downloads in two minutes"
category: Investigation
order: 1
summary: Two incidents where MFA looked satisfied but the attacker never did MFA. How I proved it was a replayed session, and the Conditional Access control I set up afterwards.
tools: [Entra ID, Defender for Cloud Apps, Defender for Endpoint, Sentinel, Conditional Access]
mitre: [T1557, T1539, T1550.004, T1530]
featured: true
featured_order: 1
---

## The problem

A Defender for Cloud Apps mass download alert fired for a user whose job gave them no reason to bulk download anything: over 5,000 files from their own OneDrive in about two minutes, from an IP, device and operating system we'd never seen for them. Entra ID Protection had already rated the user high risk and the risk policy had disabled the account, so it was contained before I picked it up.

A few weeks later a second alert came in, this time Defender's "stolen session cookie was used" attack disruption alert. Same shape: a sign-in from a consumer VPN exit node abroad, on an OS the user had never used, followed by heavy mailbox and SharePoint access.

The easy read on both was "phished password". The evidence said otherwise.

## What I did

**Baselined the user first.** Thirty days of normal IPs, devices, apps and OS. The alert activity was a clean break from all of it.

**Read the authentication detail properly.** On the legitimate device, MFA was performed normally. On the attacker's sessions it showed *MFA requirement satisfied by claim in the token*, and Token Protection showed the session as unbound. They never did MFA. They inherited it from a session token that was issued to the real user and then used somewhere else.

**Anchored the timeline on evidence, not on a theory.** I found the first appearance of the attacker IP, then followed the session through its token identifier across non-interactive refreshes:

```kql
// First appearance of the attacker IP: the anchor for the timeline
SigninLogs
| where TimeGenerated > ago(7d)
| where IPAddress == "<IP>"
| project TimeGenerated, UserPrincipalName, AppDisplayName, AuthenticationDetails,
          ResultType, DeviceDetail, UserAgent, CorrelationId
| order by TimeGenerated asc
```

```kql
// Follow one stolen session through its refreshes
AADNonInteractiveUserSignInLogs
| where TimeGenerated > ago(30d)
| where UserPrincipalName == "<USER_UPN>" and UniqueTokenIdentifier == "<TOKEN_ID>"
| project TimeGenerated, IPAddress, AppDisplayName, ResourceDisplayName, AuthenticationDetails, ResultType
```

**Checked for persistence.** New MFA methods, OAuth consents and app role assignments by the user:

```kql
AuditLogs
| where TimeGenerated > ago(30d)
| where TargetResources has "<USER_UPN>"
| where OperationName has_any ("Consent to application", "Add app role assignment",
        "Add delegated permission grant", "User registered security info")
| project TimeGenerated, OperationName, InitiatedBy, TargetResources, Result
```

**Separated attacker activity from noise.** In the second case some file access came from a Microsoft-owned IP. That was SharePoint's back end acting on the attacker's browsing, not a second actor. Some deletions came from a residential IP, which turned out to be the real user at home, confirmed out of band.

**Built the device timeline.** Defender for Endpoint showed a browser credential theft alert on the user's laptop about half an hour before the session was first replayed, and Safe Links data showed lookalike domains of our own hitting the user for the week before.

**Pivoted on the attacker IP and its /24** across every user's sign-ins. Nothing else was touched.

## Outcome

- Both were true positives, contained by automated controls before any analyst touched them. That bought time to investigate properly instead of in a panic.
- In the second case I recorded the initial access vector as undetermined. The evidence pointed to the browser or email but the telemetry didn't go back far enough to prove it, and I'd rather write that down than guess.
- I built a Conditional Access policy requiring token protection for sign-in sessions, ran it in report-only mode across the whole company, and used the results to move from an exclude list to an include list of supported Windows desktop apps. This query is how I measured the impact per app before enforcing:

```kql
let PolicyName = "<CA_POLICY_NAME>";
union
  (SigninLogs | extend SignInType = "Interactive"),
  (AADNonInteractiveUserSignInLogs | extend SignInType = "NonInteractive")
| where TimeGenerated > ago(7d)
| mv-expand CAP = parse_json(ConditionalAccessPolicies)
| where tostring(CAP.displayName) == PolicyName
| extend Result = tostring(CAP.result)
| where Result in ("reportOnlySuccess", "reportOnlyFailure")
| summarize Total = count(),
            WouldBlock = countif(Result == "reportOnlyFailure"),
            Users = dcount(UserPrincipalName)
  by AppDisplayName, SignInType
| extend BlockRate = round(100.0 * WouldBlock / Total, 1)
| order by WouldBlock desc
```

## What I'd tell someone else

- *MFA satisfied by claim in the token* plus an unbound session is what token replay looks like. A new device on its own gets fresh tokens and does its own MFA.
- Read the alert type literally. A cookie theft alert is not an unfamiliar sign-in alert, and "they're on a personal Mac on holiday" doesn't explain a replayed cookie.
- Agree on one time zone before you build a timeline. Defender's device page shows local time and the logs are UTC.
- If a policy gets renamed, query both names. Sign-in logs keep the name the policy had at the time.
- Not every incident gets a root cause. Write down the evidence and the gap, then fix the control that would have stopped it.
