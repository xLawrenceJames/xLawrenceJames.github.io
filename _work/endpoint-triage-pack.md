---
title: Endpoint compromise triage pack
category: Detections and hunting
order: 3
summary: The queries I reach for first when a device might be compromised, in the order I run them. Built after an incident where I wrote most of them under pressure.
tools: [Defender for Endpoint, Advanced Hunting, Sentinel]
mitre: [T1059.001, T1055, T1037.001, T1547.001]
---

## The problem

After [the PowerShell loader incident](/work/powershell-loader/) I'd written half a dozen queries from scratch while the clock was running. I wanted them ready, in order, with notes on how to read each one, so the next time is quicker and the questions don't depend on memory.

## The pack

### 1. One timeline for the window

Process, registry, network and file events in one sorted list. This is the query that makes the story obvious.

```kql
let dev = "<DEVICE_NAME>";
let start = datetime(<START_UTC>);
let end = datetime(<END_UTC>);
union
  (DeviceProcessEvents | project Timestamp, Type = "Process", Detail = strcat(InitiatingProcessFileName, " -> ", FileName), CommandLine = ProcessCommandLine, DeviceName),
  (DeviceRegistryEvents | project Timestamp, Type = "Registry", Detail = strcat(RegistryKey, "\\", RegistryValueName), CommandLine = RegistryValueData, DeviceName),
  (DeviceNetworkEvents | project Timestamp, Type = "Network", Detail = strcat(InitiatingProcessFileName, " -> ", RemoteUrl, " ", RemoteIP, ":", RemotePort), CommandLine = InitiatingProcessCommandLine, DeviceName),
  (DeviceFileEvents | project Timestamp, Type = "File", Detail = strcat(ActionType, " ", FolderPath), CommandLine = InitiatingProcessCommandLine, DeviceName)
| where DeviceName startswith dev
| where Timestamp between (start .. end)
| sort by Timestamp asc
```

### 2. Decode anything encoded

```powershell
# -enc / -EncodedCommand is UTF-16LE
[Text.Encoding]::Unicode.GetString([Convert]::FromBase64String("<BASE64>"))
```

Red flags: `-w h`, `-nop`, `-ep bypass`, scripts in `%TEMP%` or `AppData`, `IEX`, `DownloadString`.

### 3. Did the antivirus actually catch anything?

```kql
DeviceEvents
| where DeviceName startswith "<DEVICE_NAME>"
| where Timestamp > datetime(<START_UTC>)
| where ActionType startswith "Antivirus"
| project Timestamp, ActionType, FileName, FolderPath, SHA256, AdditionalFields
```

`AntivirusReport` is status telemetry. You're looking for `AntivirusDetection` and remediation events. If they're not there, the AV didn't catch it, whatever the scan status says.

### 4. What happened just before?

Browsing, downloads, email clicks and the Run dialog in the ten minutes before the first bad event. A `RunMRU` entry with a PowerShell command in it means ClickFix. The full query is in the [loader write-up](/work/powershell-loader/).

### 5. Is it anywhere else?

```kql
let ip = "<C2_IP>";
let hashes = dynamic(["<SHA256_1>", "<SHA256_2>"]);
union
  (DeviceNetworkEvents | where RemoteIP == ip or RemoteUrl has ip | project Timestamp, DeviceName, Hit = "Network", Detail = InitiatingProcessCommandLine),
  (DeviceFileEvents | where SHA256 in (hashes) | project Timestamp, DeviceName, Hit = "File", Detail = FolderPath),
  (DeviceRegistryEvents | where RegistryValueName == "UserInitMprLogonScript" | project Timestamp, DeviceName, Hit = "LogonScript", Detail = RegistryValueData)
| where Timestamp > ago(30d)
| sort by Timestamp desc
```

### 6. Was a flagged IP a spray, or one user's VPN?

```kql
let ip = "<IP>";
union SigninLogs, AADNonInteractiveUserSignInLogs
| where TimeGenerated > ago(14d)
| where IPAddress == ip
| summarize Total = count(), Success = countif(ResultType == "0"), Failed = countif(ResultType != "0"),
            FailureCodes = make_set_if(ResultType, ResultType != "0"),
            FirstSeen = min(TimeGenerated), LastSeen = max(TimeGenerated)
  by UserPrincipalName, Type
| sort by Total desc
```

One user, all successes and normal app use is probably their own VPN on a shared exit node. Lots of users with mostly `50126` failures is the spray, and then the question is whether any of them succeeded.

## What I'd tell someone else

Write your triage queries before you need them, and write down how to read the output next to each one. Under pressure, the reading is the part you get wrong.
