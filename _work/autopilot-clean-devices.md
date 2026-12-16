---
title: "Autopilot onboarding: devices that arrive clean and stay clean"
category: Identity and endpoint
order: 5
summary: New laptops arrived with games, trial antivirus and OEM extras that were being removed by hand. A remediation that removes them during onboarding and keeps them gone after feature updates.
tools: [Intune, Windows Autopilot, Intune Remediations, PowerShell, Live Response]
---

## The problem

Every new device came with OEM software, consumer apps (Xbox, games, news and weather) and trial antivirus with its browser add-on. Someone was removing them by hand on each device, and some came back after feature updates.

## What I did

**Ruled out a custom image.** Autopilot is designed around the OEM image shipping straight to the user. A custom image breaks that. The realistic options were ordering clean images from the reseller, or removing the bloat during and after enrolment with scripts. I went with scripts.

**Started from a well-known open-source debloat script and read it end to end** before running any of it. I cut it down to what we needed: OEM software, consumer apps, the trial antivirus (using the vendor's own cleanup tool), and a few policy keys to switch off feeds and game capture. I got sign-off before anything pulled tools from the internet at runtime.

**Moved it from a platform script to a Remediation.** A platform script runs once and reports only success or failure. A Remediation has a detection script that only exits 1 if something is out of place, plus the fix. That gives per-device detection output before and after, and it keeps devices clean when Windows or the Store re-provision apps later.

**Ran it in 64-bit PowerShell.** The 32-bit host caused "access denied" on some app removals.

**Verified it properly.** Defender's software inventory lagged and still showed the trial antivirus after its folder was gone, so the script checks the uninstall registry keys and folders itself and logs an explicit result. I pulled logs from devices with Live Response, and for "recurred" rows in the report I read the post-remediation output on a handful of devices, which usually shows the shared cause.

## Outcome

New devices come out of Autopilot without the extras, and the Remediation keeps them that way. A few system app stubs can't be removed on current Windows builds, and I listed those in the change record so they're not mistaken for failures later.

## What I'd tell someone else

- Never run a community script you haven't read.
- Keep a rollback for the registry and policy changes, but know that removed software won't come back from a registry rollback. Pilot on a test ring first.
