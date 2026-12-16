---
title: "Falco on AKS: rollout and tuning"
category: Automation and cloud
order: 4
summary: Bringing runtime detection to Kubernetes clusters I didn't own, from one test node to every dev cluster, tuned down to alerts worth reading.
tools: [Falco, Falcosidekick, AKS, kubectl, Defender for Containers, Teams]
mitre: [T1059, T1610]
featured: true
featured_order: 3
---

## The problem

We relied on Defender for Containers for our AKS clusters. I wanted runtime detection we could see inside and tune ourselves, and Falco fits that. The catch: DevOps owned the clusters, so I couldn't deploy anything myself. It had to happen through tickets, evidence and conversations.

## What I did

**Made the case.** A comparison of Falco and Defender for Containers, and why running both made sense rather than replacing one.

**Started small.** A ticket for one test cluster. I recommended the Falco Operator but left the Operator or Helm decision with DevOps, since they'd be the ones maintaining it. Security's job was the rules.

**Got alerts somewhere people would see them.** Falcosidekick has native Teams output, so I pushed back on a proposal to add a Power Automate step in the middle. Fewer moving parts.

**Reviewed every default rule against evidence.** Each rule went into a spreadsheet with a keep, tune, remove or pending decision, backed by an export of real events counted by rule, process, namespace and image. I also confirmed which rules were actually loaded first: only the Stable set ships by default, so there was no point asking DevOps to disable incubating rules that weren't there.

```bash
kubectl exec -n falco <FALCO_POD> -- sh -c "grep -c '^- rule:' /etc/falco/rules.d/*.yaml"
```

**Tuned with exceptions, not by switching rules off.** One rule fired daily on kube-proxy, which was just kube-proxy doing its job. I scoped an exception by process, image and namespace, not node or pod name, so it survives new nodes:

```yaml
- rule: Redirect STDOUT/STDIN to Network Connection in Container
  exceptions:
    - name: aks_kube_proxy
      fields: [proc.name, container.image.repository, k8s.ns.name]
      comps: [=, =, =]
      values:
        - [kube-proxy, mcr.microsoft.com/oss/v2/kubernetes/kube-proxy, kube-system]
  override:
    exceptions: append
```

The same rule catches a real reverse shell, so switching it off would have been the wrong call.

**Diagnosed the post-rollout spike.** After rolling out to all dev clusters, the channel saw over 300 events in a day. 309 of 316 were syscall drop notices, not detections: Falco's eBPF ring buffer filling on busy nodes. Bigger buffers (a RAM cost, not CPU) and routing drop notices to logs instead of Teams fixed it.

## Outcome

The test node went down to about one alert a day, then Falco went out to every dev cluster with a single dashboard, a documented baseline and a reason written down for each tuning decision. Ready for production.

## What I'd tell someone else

- When you don't own the platform, your evidence is your influence. Bring the export, not an opinion.
- "300 events a day" may not be 300 alerts. Count by rule before you panic.
- A cluster that produces zero events, not even drop notices, probably isn't forwarding. Check.
- Explain it in plain terms. "Most of these aren't alerts, they're Falco saying it was too busy to check everything" got the change approved faster than any slide.
