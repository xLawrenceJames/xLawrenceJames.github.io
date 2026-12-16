---
layout: default
---

<section class="hero">
  <p class="eyebrow">Cyber Security Analyst · UK</p>
  <h1>Lawrence</h1>
  <p class="lede">Security analyst with over three years in a Microsoft E5 environment. I investigate incidents in Defender XDR and Sentinel, write KQL hunts and detections, run identity and access in Entra ID, manage devices and patching through Intune, and secure Azure and AKS workloads. Where a job is repetitive, I automate it.</p>
  <p class="buttons">
    <a class="btn primary" href="#featured">Featured work</a>
    <a class="btn" href="{{ '/experience/' | relative_url }}">Full experience</a>
    <a class="btn" href="{{ '/about/' | relative_url }}">About me</a>
  </p>
</section>

<h2 class="section-title">What I do</h2>
<div class="grid areas">
  <div class="area"><h3>Incident response</h3><p>Triage and investigation across endpoint, identity, email and cloud alerts, from first query to containment and write-up.</p></div>
  <div class="area"><h3>Detections and hunting</h3><p>KQL in Advanced Hunting and Sentinel: hunts for emerging threats, custom detections and reusable triage packs.</p></div>
  <div class="area"><h3>Identity and access</h3><p>Entra ID, Conditional Access, PIM, access packages and access reviews, including automation that enforces review decisions.</p></div>
  <div class="area"><h3>Endpoint and patching</h3><p>Intune, Autopilot and Defender for Endpoint: hardening, ASR, app deployment, and Windows and third-party patching.</p></div>
  <div class="area"><h3>Cloud and containers</h3><p>Defender for Cloud, Azure exposure checks, Sentinel cost and data lake tiering, and Falco runtime security on AKS.</p></div>
  <div class="area"><h3>Automation</h3><p>Power Automate, Logic Apps, Azure Automation runbooks and Microsoft Graph for jobs that shouldn't depend on someone remembering.</p></div>
</div>

<h2 id="featured" class="section-title">Featured work</h2>
<p class="muted">Real work, generalised: no names, hosts or identifiers. Each write-up covers the problem, what I did, the outcome and what I'd tell someone else.</p>
{% assign featured = site.work | where: "featured", true | sort: "featured_order" %}
<div class="grid cards-grid">
{% for p in featured %}
  <a class="card-box" href="{{ p.url | relative_url }}">
    <span class="eyebrow">{{ p.category }}</span>
    <strong>{{ p.title }}</strong>
    <span class="summary">{{ p.summary }}</span>
    <span class="tools">{% for t in p.tools limit: 4 %}<span>{{ t }}</span>{% endfor %}</span>
  </a>
{% endfor %}
</div>

<h2 id="work" class="section-title">All write-ups</h2>
{% assign groups = "Investigation|Detections and hunting|Identity and endpoint|Automation and cloud" | split: "|" %}
{% for g in groups %}
<h3 class="group">{% if g == "Investigation" %}Investigations{% else %}{{ g }}{% endif %}</h3>
{% assign pieces = site.work | where: "category", g | sort: "order" %}
<ul class="compact">
{% for p in pieces %}<li><a href="{{ p.url | relative_url }}">{{ p.title }}</a></li>
{% endfor %}</ul>
{% endfor %}

<h2 class="section-title">Side project</h2>
{% assign sp = site.work | where: "category", "Side project" | first %}
<div class="feature">
  <h3><a href="{{ sp.url | relative_url }}">{{ sp.title }}</a></h3>
  <p>{{ sp.summary }}</p>
  {% if sp.live_url %}<p><a class="btn primary" href="{{ sp.live_url }}">Visit the live site</a></p>{% endif %}
</div>

<h2 class="section-title">Skills and tools</h2>
<div class="skills">
  <p><strong>Microsoft security</strong> Defender XDR · Defender for Endpoint · Defender for Office 365 · Defender for Cloud Apps · Defender for Cloud · Sentinel · Entra ID Protection · Purview</p>
  <p><strong>Identity</strong> Entra ID · Conditional Access · PIM · Access packages · Access reviews · Authentication strengths · Token Protection</p>
  <p><strong>Endpoint</strong> Intune · Autopilot · Remediations · Win32 and MSIX packaging · ASR rules · Windows Update for Business · Live Response</p>
  <p><strong>Cloud</strong> Azure · Azure Resource Graph · Azure Policy · AKS · Falco · Key Vault · Log Analytics and data lake tiers</p>
  <p><strong>Query and scripting</strong> KQL · PowerShell · Microsoft Graph · kubectl</p>
  <p><strong>Automation</strong> Power Automate · Logic Apps · Azure Automation runbooks · Managed identities · Office Scripts</p>
  <p><strong>Frameworks</strong> MITRE ATT&amp;CK</p>
</div>

<h2 class="section-title">Certifications</h2>
<ul class="certs">
  <li><span class="status done">Certified</span> CompTIA Security+</li>
  <li><span class="status next">In progress</span> Microsoft SC-200: Security Operations Analyst</li>
  <li><span class="status planned">Next</span> Microsoft AZ-500: Azure Security Engineer</li>
</ul>

<h2 class="section-title">Contact</h2>
<p class="buttons"><a class="btn primary" href="https://www.linkedin.com/in/lawrence-wilkins/">LinkedIn</a> <a class="btn" href="https://github.com/xLawrenceJames">GitHub</a></p>
