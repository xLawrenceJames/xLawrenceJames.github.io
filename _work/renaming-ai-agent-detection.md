---
title: Detecting a self-hosted AI agent that keeps changing its name
category: Detections and hunting
order: 1
summary: A viral open-source AI agent rebranded twice in a few weeks. A detection that survives the next rename and tells "read about it" apart from "installed it".
tools: [Defender for Endpoint, Advanced Hunting, Custom detection rules]
mitre: [T1204, T1071.001]
---

## The problem

An open-source "personal AI agent" went viral and was renamed twice in quick succession (ClawdBot, then MoltBot, then OpenClaw). Tools like this run locally with broad access to files, browsers and credentials. We needed to know who had actually installed or run it, not who had read a news article about it.

## What I did

**Collected every name first.** I went through the project's GitHub, release notes and coverage for each name, domain and plugin marketplace domain, and put them in one list so the rule only needs that list updating next time.

**Split browsing from running.** Visiting the project's website is noise. The signals that mean it's on the machine are a process or command line containing the name, an installer or archive being written to disk, or a non-browser process talking to the project's domains:

```kql
let names = dynamic(["clawdbot", "moltbot", "openclaw"]);
union
( DeviceProcessEvents
  | where Timestamp > ago(30d)
  | where FileName has_any (names) or ProcessCommandLine has_any (names)
  | extend Evidence = "process" ),
( DeviceFileEvents
  | where Timestamp > ago(30d) and ActionType == "FileCreated"
  | where FileName has_any (names)
  | where FileName endswith ".zip" or FileName endswith ".tar.gz"
        or FileName endswith ".exe" or FileName endswith ".dmg"
  | extend Evidence = "download" ),
( DeviceNetworkEvents
  | where Timestamp > ago(30d)
  | where RemoteUrl has_any (names)
  | where not(InitiatingProcessFileName has_any ("chrome", "msedge", "firefox", "safari", "brave"))
  | extend Evidence = "non-browser network" )
| summarize FirstSeen = min(Timestamp), LastSeen = max(Timestamp),
            Evidence = make_set(Evidence), Count = count()
  by DeviceName, AccountName
| order by LastSeen desc
```

**Wrote down how to read the results**, so whoever picks up the alert doesn't have to work it out again:

| What you see | What it means |
|---|---|
| Browser to the project site on 443 | Someone read about it. Benign. |
| Installer or archive with the name written to disk | Intent to install. Follow up. |
| `node` or `python` with the name in the command line, or local ports like 3000, 5173 or 8080 | It's running. Investigate. |

## Outcome

The hunt answered who had installed or run it, as opposed to who had just read about it. Once tuned, the plan is to save it as a daily custom detection rule and pair it with Defender indicators blocking the domains. The same approach works for other shadow IT tools by swapping the name list.

## What I'd tell someone else

- An early draft matched every browser visit. In KQL, `a and (b) or c` means `(a and b) or c`, and I hadn't bracketed the network clause. Always bracket mixed `and` and `or`.
- Don't match on `node` or `python` alone. Only use generic process names alongside a name hit, or you'll drown.
- Build detections for things that rename around the list of names, not around one name.
