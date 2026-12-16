---
title: A PowerShell loader the AV scan missed
category: Investigation
order: 2
summary: A medium-severity endpoint incident that turned out to be a live implant. Why I didn't wait for the antivirus scan, and the triage order I've used since.
tools: [Defender for Endpoint, Advanced Hunting, Live Response, Intune]
mitre: [T1059.001, T1027, T1055, T1037.001, T1204.004]
featured: true
featured_order: 2
---

## The problem

A medium-severity incident came in for a laptop: suspicious PowerShell, process injection, a suspicious file and a logon script registry change. The suggested next step was to run an antivirus scan.

## What I did

**Built one timeline for the hour around the alert**, unioning process, registry, network and file events so everything sits in order on one screen:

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

The chain was clear once it was laid out: `cmd.exe` started a hidden PowerShell with execution policy bypassed, running a script from a user folder. That dropped an executable which was created and deleted in the same second, set `UserInitMprLogonScript` for persistence, and then `smartscreen.exe` started making outbound connections. SmartScreen doesn't do that. It had been injected into.

**Decoded the payload.** The script was Base64-encoded UTF-16. Decoding it showed a loader pulling a second stage with its own persistence. Only 2 of 76 engines on VirusTotal flagged it.

**Checked what the AV had actually done.** There were only `AntivirusReport` events, which are status telemetry, and no `AntivirusDetection`. The scan never confirmed it had finished. A clean scan proves nothing against something living in memory, so I didn't wait for it.

**Contained in the right order.** Full isolation (not the option that leaves Teams and Outlook working, because the implant ran as the user and could use them), then revoked the user's sessions, reviewed their sign-ins and audit logs, and recommended a password reset.

**Collected evidence before cleaning up.** I pulled the investigation package and used the process list (process ID, parent ID, command line) to confirm which `smartscreen.exe` was the injected one, then cross-checked it against the active network connections and autoruns.

**Hunted the estate** for the C2 IP, both hashes and any other logon script writes. Only this device was affected. I added the IOCs as Defender indicators, with network protection in block mode so the IP and URL blocks are actually enforced.

**Rebuilt rather than cleaned.** Intune wipe and an Autopilot rebuild. Isolation still allows the Defender and Intune channel, so the wipe goes through once the device checks in.

**Looked for the root cause** in the ten minutes before execution:

```kql
let dev = "<DEVICE_NAME>";
let start = datetime(<T_MINUS_10_MIN>);
let end = datetime(<FIRST_MALICIOUS_EVENT>);
union
  (DeviceNetworkEvents | where DeviceName startswith dev and InitiatingProcessFileName in~ ("msedge.exe", "chrome.exe", "firefox.exe") and isnotempty(RemoteUrl) | project Timestamp, Source = "Browsing", Detail = RemoteUrl),
  (DeviceRegistryEvents | where DeviceName startswith dev and RegistryKey has "RunMRU" | project Timestamp, Source = "Run dialog", Detail = RegistryValueData),
  (DeviceFileEvents | where DeviceName startswith dev and FolderPath has "Downloads" | project Timestamp, Source = "Download", Detail = FolderPath)
| where Timestamp between (start .. end)
| sort by Timestamp asc
```

A `RunMRU` entry containing a PowerShell command just before execution is the ClickFix tell: the user was talked into pasting a command into the Run dialog by a fake "verify you're human" or "fix this error" page.

## Outcome

Closed as a true positive. One device, contained and rebuilt, no spread, no suspicious sign-in activity. I sent the decoded IOCs back to our managed detection provider for their own hunting.

## What I'd tell someone else

- Decode first. The command line is the evidence.
- An AV scan is not remediation. In-memory and low detection means isolate, collect, rebuild.
- Once the laptop is isolated, talk to the user on their phone and ask them to leave the machine switched on so Live Response and evidence collection keep working.
- Keep comment templates for isolation and evidence collection. You'll be writing them under pressure.
