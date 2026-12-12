---
layout: single
permalink: /
title: "About Me"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

I am a Ph.D. student in Computer Engineering and a Graduate Research Assistant at Iowa State University, specializing in **Cyber-Physical Systems Security and Resilience of Critical Infrastructure**, under the supervision of Prof. Manimaran Govindarasu.

My research focuses on developing intelligent attack detection, mitigation, and resilience strategies for critical energy and transportation infrastructure. I leverage machine learning, signal processing, and cybersecurity techniques to address emerging security challenges in interconnected cyber-physical systems.

## Research Interests

- Cyber-Physical Systems Security and Resilience
- Critical Infrastructure Security
- Intelligent Transportation Systems (ITS)
- GPS/GNSS Spoofing Detection and Mitigation
- Electric Vehicle Charging Infrastructure Security
- Smart Grid and Microgrid Security
- Machine Learning, Signal Processing and Anomaly Detection

## Current Research

My current research focuses on the security and resilience of Intelligent Transportation Systems, particularly GPS/GNSS spoofing-induced timing attacks targeting Roadside Units (RSUs) and their impact on connected vehicle safety.

My previous research includes OCPP-based charge-profile manipulation attack detection in EV charging infrastructure and dynamic watermarking-based attack detection in microgrids.

I am passionate about translating research into practical and deployable security solutions for critical energy and transportation infrastructure.

## What I'm Doing

<div class="wid-grid">
<a class="wid-card" href="{{ base_path }}/portfolio/dynamic-watermarking/"><i class="fas fa-wave-square" aria-hidden="true"></i><div><h3>Grid-Specific Dynamic Watermarking for Microgrid Security</h3><p>Physics-informed dynamic watermarking for real-time cyberattack detection in DC microgrids.</p></div></a>
<a class="wid-card" href="{{ base_path }}/portfolio/ev-charging-security/"><i class="fas fa-charging-station" aria-hidden="true"></i><div><h3>Cybersecurity of Electric Vehicle Charging Infrastructure</h3><p>Machine learning-based detection of OCPP charge-profile manipulation attacks in EV charging ecosystems.</p></div></a>
<a class="wid-card" href="{{ base_path }}/portfolio/ev-grid-cyberattack-impact/"><i class="fas fa-bolt" aria-hidden="true"></i><div><h3>Cyberattack Impact Characterization of EV-Connected Power Grids</h3><p>Cyber-physical impact assessment of malicious EV charging behavior on power system stability and operational reliability.</p></div></a>
<a class="wid-card" href="{{ base_path }}/portfolio/gnss-spoofing-its/"><i class="fas fa-satellite-dish" aria-hidden="true"></i><div><h3>GPS/GNSS Spoofing Detection and Resilience in Intelligent Transportation Systems</h3><p>Machine learning-based attack detection, RSU timing resilience, and connected vehicle safety.</p></div></a>
</div>
{%- if site.data.certifications and site.data.certifications.size > 0 %}

## Certifications

<div class="certs" id="certs" tabindex="0" role="region" aria-label="Certifications, scrollable">
{%- for c in site.data.certifications %}
<article class="cert">{% if c.image %}<img src="{{ base_path }}{{ c.image }}" alt="{{ c.title }}" loading="lazy">{% else %}<div class="cert__ph"><i class="fas fa-award" aria-hidden="true"></i></div>{% endif %}<h3>{{ c.title }}</h3><time>{{ c.date }}</time><small>Issued by: {{ c.issuer }}</small>{% if c.url %}<a href="{{ c.url }}">View certificate</a>{% endif %}</article>
{%- endfor %}
</div>
<div class="cert-track" aria-hidden="true"><div class="cert-thumb" id="cert-thumb"></div></div>
<script>
(function(){var s=document.getElementById("certs"),t=document.getElementById("cert-thumb");if(!s||!t)return;
function u(){var w=s.scrollWidth,v=s.clientWidth;if(!w||!v)return;var r=Math.min(1,v/w),m=w-v,f=m>0?s.scrollLeft/m:0;t.style.width=(r*100)+"%";t.style.left=(f*(1-r)*100)+"%";}
s.addEventListener("scroll",u);window.addEventListener("resize",u);u();})();
</script>
{%- endif %}
