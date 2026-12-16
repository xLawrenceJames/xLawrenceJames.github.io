---
layout: default
title: What I've done
permalink: /experience/
summary: Everything I've worked on in security, grouped by area, one line each.
---

# What I've done

The [write-ups](/#work) go into detail on a few pieces. This page lists the wider range of work I've done across the Microsoft security stack, one line each. Where there's a write-up, it's linked.

## Incident response and investigations

- Investigated session token theft and cookie replay, proving MFA was inherited from a stolen token rather than performed. [Write-up](/work/token-replay/)
- Contained and rebuilt a device after a ClickFix-style PowerShell loader with process injection that the AV scan missed. [Write-up](/work/powershell-loader/)
- Traced a spoofing campaign against our own domain from one user report, and proposed the DMARC fix. [Write-up](/work/own-domain-spoofing/)
- Investigated weekend API probing against production services from ingress logs, including session replay with curl, and confirmed no data was exposed.
- Traced a blocked network indicator back to the PDF opened from Outlook that caused it.
- Investigated a compromised third-party email sending account delivering a fake encrypted-message lure.
- Proved an "I didn't send that email" report was an accidental send, not account compromise.
- Showed a database "brute force" alert was a monitoring integration under test.
- Worked an MFA method removal flagged as credential access that turned out to be an admin helping a colleague.
- Triaged suspicious admin activity that had already been automatically contained, Key Vault unusual access alerts, App Governance alerts on OAuth apps, and redirect URIs added to app registrations.
- Handled lost and stolen devices, browser notification scams and "is this email safe?" requests from departments.
- Wrote closure comment standards and an investigation notes template the team can reuse.

## Detections and KQL hunting

- Built a detection for a self-hosted AI agent that kept renaming itself, separating "read about it" from "ran it". [Write-up](/work/renaming-ai-agent-detection/)
- Hunted for the March 2026 axios npm compromise, and documented what endpoint data can and can't see. [Write-up](/work/npm-supply-chain-hunt/)
- Put together an endpoint compromise triage pack: unified timeline, decoding, AV truth, root cause and estate hunt. [Write-up](/work/endpoint-triage-pack/)
- Wrote hunting queries for: anomalous token versus VPN toggling, infrequent-country travel verification, high sign-in volume users, risky users and one-user timelines, IP pivots across the estate, perimeter probing and internal scanning, registry and scheduled task persistence, over-privileged OAuth apps, mail clients in use on personal devices, Key Vault deletions, and SQL log exfiltration.
- Reviewed PIM Global Admin sessions to show what was actually done with the role.
- Measured Conditional Access report-only impact per app before enforcing Token Protection.

## Identity and access management (Entra ID)

- Designed and piloted access packages for privileged Kubernetes cluster access, with owner approval, expiry and self-applying reviews. [Write-up](/work/cluster-access-packages/)
- Set up step-up MFA at PIM role activation using Conditional Access authentication context. [Write-up](/work/pim-step-up-mfa/)
- Automated access review "Deny" so it actually removes guests and third-party member accounts. [Write-up](/work/access-review-deny-automation/)
- Designed access packages after an audit finding on access lifecycle, and a guest lifecycle that reviews, blocks and deletes automatically.
- Worked through options for a joiner, mover, leaver process without Lifecycle Workflows licences, and a target design using a Logic App and an Automation runbook on a managed identity.
- Found dynamic groups using `memberOf` ahead of Microsoft's retirement, before they silently stopped updating.
- Worked through Secure Score gaps on MFA for administrators and all users.
- Wrote queries and scripts for access review history, inactive accounts and licences left on disabled accounts.
- Worked through passwordless rollout and the retirement of SMS and voice MFA.
- Reviewed PIM assignments on Azure resources, and found which Conditional Access policy blocked a sign-in.

## Endpoint management and hardening (Intune and Defender for Endpoint)

- Fixed ASR rules that Intune said were applied but Defender wasn't enforcing, by consolidating conflicting profiles. [Write-up](/work/asr-rules-not-enforced/)
- Made Autopilot devices arrive clean and stay clean with an Intune Remediation. [Write-up](/work/autopilot-clean-devices/)
- Deployed an AI desktop assistant company-wide through Intune with policy in place before first launch. [Write-up](/work/ai-assistant-intune-rollout/)
- Reviewed Defender Antivirus health and scan cadence, and retired the legacy Microsoft Monitoring Agent.
- Offboarded third-party devices that had ended up in Defender for Endpoint, and worked out how to give a third-party development team equivalent controls on their own devices.
- Used Live Response to remove or update software on single devices, and Intune Remote Help for support with elevation.
- Exported every Intune policy and its assignments for review, and reported on devices with no primary user.
- Troubleshot compliance, enrolment, app installs, Autopilot resets and "unmanaged device" sign-in failures.

## Vulnerability and patch management

- Worked out what actually governed Windows updates in Intune, and measured third-party app patching across the fleet. [Write-up](/work/patch-management/)
- Found the one VM a critical PHP CVE check had missed, using a second data source. [Write-up](/work/php-cve-missed-vm/)
- Wrote an exposure check for new critical CVEs across Azure, and triaged VM vulnerabilities in Defender for Cloud and Defender XDR.
- Handled an exploitable CVE inside a third-party enterprise app, and checked exposure to a compromised remote management platform.
- Reported on end-of-support software across the estate.

## Email security

- Hardened SPF, DKIM and DMARC without breaking legitimate mail.
- Built a phishing triage pack for a single reported message, and a "user clicked a malicious link" investigation.
- Untangled how Defender for Office 365 alert policies, ZAP, automated investigation and the Action Center fit together.
- Fixed third-party sending platforms whose mail wasn't arriving, and handled a shared mailbox near capacity under regulatory retention.

## Cloud security (Azure and containers)

- Rolled out Falco runtime security across the dev AKS clusters with DevOps, tuned the rules down to alerts worth reading, with production next. [Write-up](/work/falco-on-aks/)
- Cut Sentinel cost by proving which tables were safe to move to the data lake tier. [Write-up](/work/sentinel-cost-data-lake/)
- Found an ungoverned cloud account through a risk alert on a senior user.
- Ran a post-migration security review of an Azure workload.
- Worked with Azure Policy effects and the Microsoft cloud security benchmark, and managed Defender for Cloud recommendation exemptions.
- Handled a Defender for Storage malware scanning cap, EICAR test uploads from pipelines, and a WAF blocking a new HTTP method.
- Advised on storage account access controls, WAF allowlists versus mutual TLS for a partner, container registry access from outside Azure, and Azure DevOps service connections.
- Pushed back on generating production TLS certificates on security test VMs, and explained the certificate process end to end.

## Automation

- Found and stopped a threat intel playbook that had failed silently for years. [Write-up](/work/silent-threat-intel-playbook/)
- Built small Power Automate flows (welcome emails from a service identity, new group tracking, approvals) and designed others for time-boxed access and licence clean-up. [Write-up](/work/power-automate-security-flows/)
- Mapped out security automation use cases, including CVE alerts targeted at the software we actually run.

## Security operations and communication

- Built a BAU framework for a security analyst in a Microsoft E5 environment: around 166 tasks across 23 domains, each with a how-to and a query.
- Ran the monthly company security newsletter and an awareness recognition scheme.
- Coordinated a penetration test and followed the findings through to fixes.
- Decommissioned a SaaS remote access tool, and wrote governance notes on installable AI apps and the EU Cyber Resilience Act.

## Learning and personal projects

- Building [Blueprint Analyst](https://blueprintanalyst.com), a browser-based SOC training range with a working KQL engine. [Write-up](/work/soc-training-range/)
- A homelab for hands-on practice: hypervisors, an isolated attack network, Linux and Docker services, and home network hardening.
- Working towards SC-200, then AZ-500. CompTIA Security+ done.
- Learning to build AI agents, with the aim of automating my daily threat and news sweep.
