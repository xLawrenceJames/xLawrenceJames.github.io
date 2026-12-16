---
title: ASR rules "succeeded" in Intune but weren't enforced
category: Identity and endpoint
order: 3
summary: Intune said the attack surface reduction rules were applied everywhere. Secure Score said most devices were exposed. Secure Score was right.
tools: [Intune, Defender for Endpoint, Defender Vulnerability Management, PowerShell, OMA-URI]
mitre: [T1003.001, T1047, T1569.002]
featured: true
featured_order: 5
---

## The problem

Secure Score was showing most devices exposed on ASR recommendations like *Block credential stealing from LSASS* and *Block process creations from PSExec and WMI*, months after those rules had been set to Block in Intune. Intune showed the policies as succeeded on almost every device.

## What I did

**Checked what Defender actually had, not what Intune said it sent.** On a device, in an elevated PowerShell session (without elevation it returns blank, which sent me down the wrong path at first):

```powershell
Get-MpPreference | Select-Object -ExpandProperty AttackSurfaceReductionRules_Ids
Get-MpPreference | Select-Object -ExpandProperty AttackSurfaceReductionRules_Actions   # 1=Block 2=Audit 6=Warn 0=Off
```

**Found the cause in Intune.** On the device's configuration status, the non-compliant setting's *source profiles* showed several profiles all trying to set ASR rules: an endpoint security ASR policy, a security baseline, a settings catalog baseline and some single-rule policies. The ASR setting is a single string on the device, so multiple sources conflict and Defender ends up with a partial set or nothing. Vulnerability management reads what Defender actually has, so it was the honest view.

**Consolidated to one source.**

1. Inventoried every ASR rule across every profile and baseline: rule, mode and exclusions.
2. Built one custom profile with the full rule string:
   `./Vendor/MSFT/Policy/Config/Defender/AttackSurfaceReductionRules` = `<RULE_GUID>=1|<RULE_GUID>=1|<RULE_GUID>=2`
3. Tested on my own device and confirmed with `Get-MpPreference`.
4. Removed ASR settings from the baselines and deleted the standalone policies, so the conflict couldn't come back.
5. Rolled out to all Windows devices and allowed 24 to 48 hours for re-assessment.

**Measured the fleet** rather than trusting a few devices:

```kql
// Devices still non-compliant for the LSASS rule
DeviceTvmSecureConfigurationAssessment
| where ConfigurationId == "scid-2012"
| where IsApplicable == true and IsCompliant == false
| join kind=inner (DeviceInfo | summarize arg_max(Timestamp, *) by DeviceId) on DeviceId
| project DeviceName, OSPlatform, LastSeen = Timestamp1, AssessmentTime = Timestamp
| order by LastSeen desc
```

## Outcome

The rules are now enforced from a single profile and Secure Score credits them. The last non-compliant devices were out-of-scope servers, which I exempted through a device group instead of dismissing the recommendation for everyone.

## What I'd tell someone else

- "Succeeded" in Intune means the policy was delivered, not that it won.
- Audit mode doesn't count for Secure Score. Only Block does.
- No ASR block events for a rule just means nothing triggered it. Event 1121 against `lsass.exe` is proof the LSASS rule is enforcing.
- Fix one rule, verify it, then migrate everything. Half-migrating brings the conflicts back.
