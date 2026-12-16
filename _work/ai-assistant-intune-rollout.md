---
title: Rolling out an AI desktop assistant securely with Intune
category: Identity and endpoint
order: 6
summary: The business chose an AI assistant and people were already using it. I owned the security review and the deployment, with controls in place before the first launch.
tools: [Intune, MSIX, Win32 apps, Intune Remediations, Defender for Endpoint]
mitre: [T1567]
---

## The problem

The business picked an AI assistant with chat, an agent mode that can work on local files, and a coding tool. Some staff had already started using it on personal accounts. I owned the security review and the Intune deployment.

## What I did

**Reviewed the vendor's security posture** for the internal AI group and briefed my manager.

**Packaged it properly.** The app ships as MSIX. A few things that cost me time:

- Wrapping the MSIX on its own with the Win32 content prep tool fails silently. The tool expects an installer, so it needs a script alongside the MSIX.
- `Add-AppxPackage` is per user, so under SYSTEM it installs for SYSTEM. A machine-wide install needs `Add-AppxProvisionedPackage`, which registers the app for each user at their next sign-in.
- The app updates itself, so an exact-version detection rule would make Intune think it was missing after every update. Detection checks the provisioned package instead.

**Kept policy separate from the install.** The vendor's controls are registry values, so I delivered them with an Intune Remediation and rolled the policy out a week before the app. That way the controls were already there on first launch:

- sign-in restricted to the organisation's SSO, so personal accounts don't work
- the agent mode limited to approved folders
- extension controls, including requiring signed extensions
- update enforcement

**Mapped the whole control stack for my manager** in one list: what the device registry can enforce, what the vendor's admin console controls, and what sits on the Microsoft side (Conditional Access, Defender, Purview). Not everything people assume is a device setting actually is one.

**Added visibility.** Defender network events for the vendor's domains, and registry events on the policy key to catch anyone tampering with it.

**Wrote the user side.** A safe-use guide (what data can go in, which mode is for what, approved folders), and when the agent mode needed pausing while controls were revised, a calm temporary suspension notice.

## Outcome

The assistant is deployed company-wide through the Company Portal with central, versioned policy, a documented control set and clear guidance for staff. Open items, like audit log export and SIEM integration, are tracked rather than forgotten.

## What I'd tell someone else

- Unassigning a script doesn't undo what it wrote. Plan how you'll reverse a registry policy before you deploy it.
- A user-context script is needed for anything in the user's OneDrive. SYSTEM doesn't have one.
- Shadow use is the starting point, not the risk to eliminate. Getting a governed version out quickly reduces it more than a ban does.
