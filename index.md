---
layout: default
---

# Lawrence, Cyber Security Analyst

I'm a cyber security analyst in the UK, working across the Microsoft security stack: Defender XDR, Sentinel, Entra ID, Intune, Purview and Defender for Cloud. Day to day I investigate alerts and incidents, manage identity and devices, and look after patching and cloud security. I use KQL, detection rules and automation (Power Automate, Logic Apps and runbooks) to support that work, and I'm building those skills further. Before moving into security I spent 14 years as a lead electrician.

The write-ups below are examples of work I've done. Each follows the same structure: the problem, what I did, how it turned out, and what I'd tell someone facing the same thing. The investigations are real but generalised, so there are no names, hosts or identifiers in them. There's also a [full list of what I've worked on](/experience/) and [more about me](/about/).

<h2 id="work" class="section-title">Investigations</h2>
{% assign pieces = site.work | where: "category", "Investigation" | sort: "order" %}
<ul class="cards">
{% for p in pieces %}<li class="card"><a class="card-title" href="{{ p.url | relative_url }}">{{ p.title }}</a><p>{{ p.summary }}</p></li>
{% endfor %}</ul>

<h2 class="section-title">Detections and KQL hunting</h2>
{% assign pieces = site.work | where: "category", "Detections and hunting" | sort: "order" %}
<ul class="cards">
{% for p in pieces %}<li class="card"><a class="card-title" href="{{ p.url | relative_url }}">{{ p.title }}</a><p>{{ p.summary }}</p></li>
{% endfor %}</ul>

<h2 class="section-title">Identity and endpoint</h2>
{% assign pieces = site.work | where: "category", "Identity and endpoint" | sort: "order" %}
<ul class="cards">
{% for p in pieces %}<li class="card"><a class="card-title" href="{{ p.url | relative_url }}">{{ p.title }}</a><p>{{ p.summary }}</p></li>
{% endfor %}</ul>

<h2 class="section-title">Automation and cloud</h2>
{% assign pieces = site.work | where: "category", "Automation and cloud" | sort: "order" %}
<ul class="cards">
{% for p in pieces %}<li class="card"><a class="card-title" href="{{ p.url | relative_url }}">{{ p.title }}</a><p>{{ p.summary }}</p></li>
{% endfor %}</ul>

<h2 class="section-title">Side project</h2>
{% assign pieces = site.work | where: "category", "Side project" | sort: "order" %}
<ul class="cards">
{% for p in pieces %}<li class="card"><a class="card-title" href="{{ p.url | relative_url }}">{{ p.title }}</a><p>{{ p.summary }}</p></li>
{% endfor %}</ul>
