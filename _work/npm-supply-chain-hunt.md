---
title: "npm supply-chain hunt: what Defender can and can't tell you"
category: Detections and hunting
order: 2
summary: When malicious versions of axios were published in March 2026, the obvious query returned nothing. Why that told us nothing, and what I ran instead.
tools: [Defender for Endpoint, Defender Vulnerability Management, Advanced Hunting]
mitre: [T1195.002, T1059.007]
---

## The problem

On 31 March 2026, malicious versions of the `axios` npm package were published, pulling in a dependency whose install script contacted attacker infrastructure and harvested credentials. Developer machines with cached cloud tokens were the main worry. The question from above was simple: are we affected?

## What I did

**Tested the obvious answer and found its limit.** The first instinct is to search the software inventory for `axios`. It returns nothing, and that tells you nothing: `DeviceTvmSoftwareInventory` lists installed applications, so it shows Node.js but not the npm libraries inside a project.

**Split the question in two.** Endpoint telemetry can answer "did anyone install or run the bad version recently, and did anything contact the C2?". It can't answer "what's sitting in `node_modules` right now?". That second question belongs to the source side: repository dependency scanning, lockfiles and build agents.

**Ran the endpoint half:**

```kql
// Who has Node.js at all: the population to worry about
DeviceTvmSoftwareInventory
| where SoftwareName has_any ("node.js", "nodejs")
| summarize Devices = dcount(DeviceId) by SoftwareName, SoftwareVersion
```

```kql
// Versions seen in install commands
DeviceProcessEvents
| where Timestamp > ago(30d)
| where ProcessCommandLine has "axios"
| extend AxiosVersion = extract(@"axios@([\d\.]+)", 1, ProcessCommandLine)
| where isnotempty(AxiosVersion)
| summarize FirstSeen = min(Timestamp), LastSeen = max(Timestamp), Count = count()
  by DeviceName, AxiosVersion
```

```kql
// The malicious dependency written to disk
DeviceFileEvents
| where Timestamp > ago(30d)
| where FolderPath has "plain-crypto-js" or FileName has "plain-crypto-js"
| project Timestamp, DeviceName, ActionType, FileName, FolderPath, InitiatingProcessCommandLine
```

```kql
// Any contact with the advisory's infrastructure
DeviceNetworkEvents
| where Timestamp > ago(30d)
| where RemoteUrl has "<C2_DOMAIN>"
| project Timestamp, DeviceName, InitiatingProcessFileName, InitiatingProcessCommandLine, RemoteUrl, RemoteIP
```

## Outcome

A clear answer for the endpoint side, and a clear statement of what it couldn't cover, with the source-side checks handed to the people who own the repositories and pipelines. That was more useful than a confident "we're clean" based on a query that couldn't have found anything.

## What I'd tell someone else

- Know what each table can see before you trust an empty result.
- If you do get a hit: isolate, then rotate everything that machine could reach (cloud CLI tokens, npm tokens, SSH keys, `.env` secrets), check any CI runners that built during the window, and pin dependency versions.
