---
title: A spoofing campaign against our own domain
category: Investigation
order: 3
summary: One user reported an email from themselves. It turned out to be a month-long campaign getting through because of a partial DMARC policy.
tools: [Defender for Office 365, Advanced Hunting, DMARC, SPF, DKIM]
mitre: [T1566, T1656]
---

## The problem

A user reported a phishing email where the sender was their own address. That raises two different questions: has their account been compromised, or is someone spoofing our domain?

## What I did

**Read the headers before anything else.** `spf=fail`, `dkim=none`, `dmarc=fail action=none`, and `compauth=pass reason=703`, sent from a VPS. So it was external spoofing, not a compromised account, and Microsoft's composite authentication had overridden the failures and let it in.

**Checked our DMARC record.** It was `p=quarantine; pct=20` with no reporting address. Only one in five failing messages was being acted on, and nobody was getting the reports that would have shown it.

**Measured the whole campaign, not the one email.** A user report is a single data point. Summarising across the domain showed about 150 spoofed messages in 30 days, ramping up over the last week, with lures for voicemail, NDAs, "mailbox login expiry", invoices and HR documents. Finance mailboxes were the favourite target.

One thing that cost me time: Defender's `EmailEvents` has no `SpfResult` or `DmarcResult` columns. The results sit in `AuthenticationDetails` as JSON with capitalised keys, so you have to parse it.

```kql
EmailEvents
| where Timestamp > ago(30d)
| where EmailDirection =~ "inbound"
| where SenderFromDomain =~ "<DOMAIN>"
| extend Auth = parse_json(AuthenticationDetails)
| extend SPF = tostring(Auth.SPF), DKIM = tostring(Auth.DKIM),
         DMARC = tostring(Auth.DMARC), CompAuth = tostring(Auth.CompAuth)
| where SPF =~ "fail" or DMARC =~ "fail"
| summarize Messages = count(),
            Delivered = countif(DeliveryLocation =~ "Inbox/folder"),
            Recipients = dcount(RecipientEmailAddress),
            SampleSubjects = make_set(Subject, 5)
  by SenderIPv4
| sort by Messages desc
```

**Checked for clicks** by joining the campaign's message IDs to `UrlClickEvents`, and pulled out anything still sitting in inboxes that hadn't been removed by ZAP.

**Looked at what would actually stop it.** Blocking URLs didn't work: most of the link domains were legitimate sites and the payloads rotated. Temporary IP blocks helped in the short term. The real fix was the DMARC policy.

## Outcome

The campaign was contained, and I wrote it up for the team as findings, evidence and a proposed action: a staged DMARC ramp towards `p=reject`, with aggregate reporting switched on first so we could see every legitimate sender before tightening.

## What I'd tell someone else

- "Sender is the recipient" phish: check the headers before you assume account takeover.
- Three things stack in Microsoft 365: your published DMARC policy, the anti-phishing policy's honour DMARC setting, and spoof intelligence. If the second is set and spoofs still land, the gap is almost always the first.
- `pct=20` means 80% of failures are ignored. It's a rollout setting, not a destination.
- Say what the data supports. "We are being actively targeted" lands better than "it seems like we might be".
