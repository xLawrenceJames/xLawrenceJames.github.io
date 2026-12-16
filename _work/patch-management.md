---
title: "Patch management: finding out what actually governs updates"
category: Identity and endpoint
order: 4
summary: Five Windows update rings assigned to nobody, browsers left to their own devices, and third-party apps updating "somehow". How I worked out what was really happening and measured it.
tools: [Intune, Windows Update for Business, Windows Autopatch, WinGet-AutoUpdate, Defender Vulnerability Management]
mitre: [T1189, T1203]
---

## The problem

Defender was showing a lot of missing Windows patches. In Intune I found five update rings, none assigned to any group, one of them deferring quality updates for 21 days. Devices were still mostly patching, which raised the obvious question: if the rings do nothing, what's actually doing the work?

## What I did

### Windows updates

**Worked through every place update policy can live**, in order:

1. Update rings: assigned or not? Empty rings do nothing, and deleting them changes nothing.
2. Feature update policies: which target version, and assigned to whom?
3. Quality update policies: hotpatch or expedite?
4. Driver update policies: manual or automatic approval?
5. Windows Autopatch: is it on? It manages its own rings, and conflicting deferral or deadline policies make devices ineligible.
6. On a device, *Settings > Windows Update > Configured update policies* shows what really applies.

The answer was that the feature and hotpatch quality policies were doing the real work, with Windows' own defaults filling the gaps.

**Checked the gap before rebuilding anything.** An Intune export of OS builds showed most devices on the current build, so delivery was working. Hotpatched devices can look unpatched in some reports because the build number moves differently, so I compared a known-good device against Defender's missing update list. The real exposure was a group of stragglers, which I chased one by one: onboarding state, primary user, last check-in. Some were devices Intune had lost track of.

**Proposed one clear owner.** Either Autopatch, or our own pilot, fast and broad rings with short deferrals and deadlines so restarts actually happen. Feature updates pinned to a supported version, and legacy policies deleted.

### Third-party apps

- **Browsers:** Chrome's policy controls relaunch, not installs, so I set relaunch notifications to required with a deadline. Firefox's policy can't install updates, but it can stop users switching auto-update off.
- **Everything else:** WinGet-AutoUpdate runs winget on a schedule. Its logs only prove one device, so I measured the outcome instead.

```kql
// Version spread per app: a long tail of old versions means updating isn't working
DeviceTvmSoftwareInventory
| where SoftwareName has "<APP>"
| summarize Devices = dcount(DeviceId), DeviceList = make_set(DeviceName, 50) by SoftwareName, SoftwareVersion
| order by SoftwareVersion desc
```

A handful of outliers means chase those devices. A wide spread means the mechanism is broken.

- **Uninstalls failing with `0x80070645`:** that's Windows error 1605, "only valid for products that are currently installed". The app had auto-updated, so the MSI product code Intune was trying to remove no longer existed. I switched those to Win32 apps using the vendor's uninstaller, and changed detection from the product code to a file rule on the main executable so it survives version changes.

## Outcome

A clear picture of what governs patching, the real exposure narrowed to a known list of devices, and a measurable way to check third-party updating across the fleet without relying on per-device logs.

## What I'd tell someone else

- Measure patching with Defender's missing update view, not Intune compliance alone.
- Patch side-by-side branches (like Python 3.11 and 3.12) within each branch. Don't force everyone to one version.
- Before you rebuild a policy set, find out which policy is actually winning. It's often not the one you'd assume.
