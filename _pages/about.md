---
layout: default
title: about
permalink: /
description: Structural health monitoring and satellite-based remote sensing for civil infrastructure.
---

<style>
/* Shared HK palette: light blue / dark purple.
   Keep this block identical on About, Publications and CV. */
html:root {
  --hk-bg: #ffffff;
  --hk-accent: #176b91;
  --hk-hover: #104e70;
  --hk-soft: #eaf3f8;
  --hk-text: #222222;
  --hk-muted: #64748b;
  --hk-line: #e2e8f0;
  --hk-on-accent: #ffffff;
  --hk-gold: #9c6915;
}
html[data-theme="dark"] {
  --hk-bg: #1c1c1d;
  --hk-accent: #d28af0;
  --hk-hover: #e5b6ff;
  --hk-soft: #382641;
  --hk-text: #e8e8e8;
  --hk-muted: #a8a8b3;
  --hk-line: #38383d;
  --hk-on-accent: #201426;
  --hk-gold: #e6b95e;
}
/* Override al-folio's colour tokens, including navbar and link states.
   Values remain live when the theme toggle changes data-theme. */
html:root, html[data-theme="dark"] {
  --global-bg-color: var(--hk-bg) !important;
  --global-text-color: var(--hk-text) !important;
  --global-text-color-light: var(--hk-muted) !important;
  --global-theme-color: var(--hk-accent) !important;
  --global-hover-color: var(--hk-hover) !important;
  --global-hover-text-color: var(--hk-on-accent) !important;
  --global-divider-color: var(--hk-line) !important;
}

#academic-home {
  --home-accent: var(--hk-accent);
  --home-muted: var(--hk-muted);
  --home-line: var(--hk-line);
  --home-soft: var(--hk-soft);
  --home-gold: var(--hk-gold);
  color: var(--global-text-color, inherit);
  max-width: 1080px;
  margin: 0 auto;
}
#academic-home .home-hero {display:grid;grid-template-columns:minmax(0,1fr) minmax(160px,220px);gap:clamp(1.5rem,5vw,3.8rem);align-items:start;padding:1.6rem 0 2.2rem;}
#academic-home h1 {font-size:clamp(2.4rem,5vw,3.6rem);font-weight:400;line-height:1.1;letter-spacing:-.045em;margin:0 0 .65rem;}
#academic-home h1 strong {font-weight:700;}
#academic-home .home-role {color:var(--home-accent);font-size:1.12rem;font-weight:600;margin:0 0 .35rem;}
#academic-home .home-focus {color:var(--home-muted);font-size:.98rem;margin:0 0 1.4rem;}
#academic-home .home-intro p {line-height:1.7;margin-bottom:.8rem;}
#academic-home .home-actions {display:flex;flex-wrap:wrap;gap:.7rem;margin-top:1.15rem;}
#academic-home .home-actions a {font-size:.88rem;font-weight:600;border:1px solid var(--home-accent);border-radius:5px;padding:.45rem .8rem;color:var(--home-accent);text-decoration:none;}
#academic-home .home-actions a:first-child {background:var(--home-accent);color:var(--hk-on-accent);}
#academic-home .home-actions a:hover {opacity:.78;}
#academic-home .home-profile {text-align:center;min-width:0;}
#academic-home .home-profile img {display:block;width:100%;height:auto;border-radius:8px;box-shadow:0 4px 15px rgba(0,0,0,.10);}
#academic-home .home-location {font-size:.84rem;color:var(--home-muted);margin:.8rem 0 .6rem;}
#academic-home .home-socials {display:flex;flex-wrap:wrap;justify-content:center;gap:.3rem .6rem;}
#academic-home .home-socials a {display:inline-flex;align-items:center;gap:.3rem;color:var(--home-accent);font-size:.8rem;text-decoration:none;white-space:nowrap;}
#academic-home .home-socials a:hover {text-decoration:underline;}
#academic-home .home-socials i {font-size:1rem;}
#academic-home .home-section {border:0;border-top:1px solid var(--home-line);padding:1.65rem 0 0;margin:0 0 2rem;}
#academic-home .home-section h2 {font-size:1.55rem;font-weight:600;letter-spacing:-.025em;line-height:1.3;margin:0 0 1rem;padding:0;border:0;}
#academic-home .home-tags {display:flex;flex-wrap:wrap;gap:.55rem;}
#academic-home .home-tags span {background:var(--home-soft);border-radius:5px;padding:.42rem .68rem;color:var(--home-accent);font-size:.85rem;line-height:1.4;}
#academic-home .home-section-head {display:flex;align-items:baseline;justify-content:space-between;gap:1rem;flex-wrap:wrap;margin-bottom:1rem;}
#academic-home .home-section-head h2 {margin:0;}
#academic-home .home-view-all {color:var(--home-accent);font-size:.86rem;font-weight:600;text-decoration:none;}
#academic-home .home-view-all:hover {text-decoration:underline;}
#academic-home .publications {margin-top:0!important;}
#academic-home .publications h2.bibliography,#academic-home .publications h2.year,#academic-home .publications h3.bibliography {display:none!important;}
#academic-home .publications ol.bibliography {border:0!important;margin:0!important;padding-top:0!important;}
#academic-home .publications ol.bibliography > li {margin:0 0 1.25rem!important;padding:0 0 1.25rem;border-bottom:1px solid var(--home-line);}
#academic-home .publications ol.bibliography:last-child > li:last-child {border-bottom:0;}
#academic-home .publications .title {font-weight:500;line-height:1.45;}
#academic-home .publications .author em {font-weight:700!important;font-style:normal!important;text-decoration:none!important;border-bottom:none!important;}
#academic-home .publications .title a {color:var(--global-text-color,inherit);text-decoration:none;}
#academic-home .publications .title a:hover,#academic-home .publications .title a:focus-visible {color:var(--home-accent);text-decoration:underline;}
#academic-home .featured-article-label {display:flex;align-items:center;gap:.4rem;color:var(--home-gold)!important;font-size:.9rem;font-weight:600;margin:.35rem 0 .5rem;}
#academic-home .featured-article-label svg {flex-shrink:0;}
@media(max-width:575.98px) {
  #academic-home .home-hero {grid-template-columns:1fr;gap:1.5rem;padding-top:.7rem;}
  #academic-home .home-profile {grid-row:1;max-width:170px;margin:0 auto;}
  #academic-home .home-intro {grid-row:2;}
  #academic-home .home-section {padding-top:1.25rem;}
}

/* Larger previews for Selected Publications only. */
#academic-home .publications ol.bibliography > li > .row {
  display: flex;
  flex-wrap: nowrap;
  align-items: flex-start;
  gap: 24px;
  margin-left: 0;
  margin-right: 0;
}
#academic-home .publications ol.bibliography > li > .row > .abbr {
  flex: 0 0 clamp(140px, 24%, 240px);
  width: clamp(200px, 33%, 300px);
  max-width: 240px;
  min-width: 0;
  padding: 0;
  margin: 0;
}
#academic-home .publications ol.bibliography > li > .row > .abbr + div {
  flex: 1 1 0;
  width: auto;
  max-width: none;
  min-width: 0;
  padding: 0;
}
#academic-home .publications .abbr abbr {
  display: block;
  width: 100%;
  box-sizing: border-box;
  white-space: normal;
  line-height: 1.3;
  text-align: center;
}
#academic-home .publications .abbr picture {
  display: block;
  width: 100%;
}
#academic-home .publications img.preview,
#academic-home .publications .preview img,
#academic-home .publications .abbr img {
  display: block;
  width: 100% !important;
  max-width: 100% !important;
  height: auto !important;
  max-height: none !important;
  object-fit: contain;
  border-radius: 6px;
  margin: 8px 0 0;
}
@media (max-width: 575.98px) {
  #academic-home .publications ol.bibliography > li > .row {
    flex-wrap: wrap;
    gap: 12px;
  }
  #academic-home .publications ol.bibliography > li > .row > .abbr {
    flex: 0 0 100%;
    width: 100%;
    max-width: 240px;
  }
  #academic-home .publications ol.bibliography > li > .row > .abbr + div {
    flex: 0 0 100%;
    width: 100%;
    max-width: 100%;
  }
}

/* Venue badges and publication controls follow the current mode. */
#academic-home .publications .abbr abbr {
  background-color: var(--hk-accent) !important;
  color: var(--hk-on-accent) !important;
}
#academic-home .publications .abbr abbr a {
  color: var(--hk-on-accent) !important;
  background-color: transparent !important;
}
#academic-home .publications .links a.btn:not(.award) {
  color: var(--hk-accent) !important;
  border-color: var(--hk-accent) !important;
  background-color: transparent;
}
#academic-home .publications .links a.btn:not(.award):is(:hover, :focus-visible, .active) {
  color: var(--hk-on-accent) !important;
  background-color: var(--hk-accent) !important;
  border-color: var(--hk-accent) !important;
}
#academic-home .publications .title a:is(:hover, :focus-visible) {
  color: var(--hk-hover);
}
#academic-home .featured-article-label,
#academic-home .featured-article-label span {
  color: var(--hk-gold) !important;
}
#academic-home .home-actions a:hover,
#academic-home .home-actions a:focus-visible {
  opacity: 1;
  border-color: var(--hk-hover);
  color: var(--hk-hover);
}
#academic-home .home-actions a:first-child:is(:hover, :focus-visible) {
  background: var(--hk-hover);
  color: var(--hk-on-accent);
}
#academic-home .home-socials a:is(:hover, :focus-visible),
#academic-home .home-view-all:is(:hover, :focus-visible) {
  color: var(--hk-hover);
}
</style>

<div id="academic-home" markdown="0">
  <section class="home-hero" aria-label="About me">
    <div class="home-intro">
      <h1><strong>Hao</strong> Kuai</h1>
      <p class="home-role">PhD Candidate · TU Delft</p>
      <p class="home-focus">Structural Health Monitoring &amp; Remote Sensing</p>
      <p>I am a PhD candidate at Delft University of Technology (TU Delft), working on satellite-based structural health monitoring of civil infrastructure.</p>
      <p>My research integrates Multi-Temporal Interferometric Synthetic Aperture Radar (MT-InSAR), structural modelling, and probabilistic methods for large-scale infrastructure monitoring, damage identification, and early warning.</p>
      <div class="home-actions">
        <a href="{{ '/publications/' | relative_url }}">Publications</a>
        <a href="mailto:{{ site.data.socials.email | default: 'h.kuai@tudelft.nl' | escape }}">Contact</a>
      </div>
    </div>
    <div class="home-profile">
      <img src="{{ '/assets/img/prof_pic.jpg' | relative_url }}" alt="Portrait of Hao Kuai" loading="eager" width="240" height="320">
      <p class="home-location">Delft, The Netherlands</p>
      {% assign socials = site.data.socials %}
      <div class="home-socials" aria-label="Academic and social profiles">
        {% if socials.email and socials.email != '' %}
          <a href="mailto:{{ socials.email | escape }}"><i class="fa-solid fa-envelope" aria-hidden="true"></i>Email</a>
        {% endif %}
        {% if socials.scholar_userid and socials.scholar_userid != '' and socials.scholar_userid != 'qc6CJjYAAAAJ' %}
          <a href="https://scholar.google.com/citations?user={{ socials.scholar_userid | url_encode }}" target="_blank" rel="noopener noreferrer"><i class="ai ai-google-scholar" aria-hidden="true"></i>Scholar</a>
        {% endif %}
        {% if socials.orcid_id and socials.orcid_id != '' %}
          <a href="https://orcid.org/{{ socials.orcid_id | escape }}" target="_blank" rel="noopener noreferrer"><i class="ai ai-orcid" aria-hidden="true"></i>ORCID</a>
        {% endif %}
        {% if socials.research_gate_profile and socials.research_gate_profile != '' %}
          <a href="https://www.researchgate.net/profile/{{ socials.research_gate_profile | escape }}" target="_blank" rel="noopener noreferrer"><i class="ai ai-researchgate" aria-hidden="true"></i>ResearchGate</a>
        {% endif %}
        {% if socials.linkedin_username and socials.linkedin_username != '' %}
          <a href="https://www.linkedin.com/in/{{ socials.linkedin_username | escape }}/" target="_blank" rel="noopener noreferrer"><i class="fa-brands fa-linkedin" aria-hidden="true"></i>LinkedIn</a>
        {% endif %}
        {% if socials.github_username and socials.github_username != '' %}
          <a href="https://github.com/{{ socials.github_username | escape }}" target="_blank" rel="noopener noreferrer"><i class="fa-brands fa-github" aria-hidden="true"></i>GitHub</a>
        {% endif %}
      </div>
    </div>
  </section>
  <section class="home-section" aria-labelledby="home-interests">
    <h2 id="home-interests">Research Interests</h2>
    <div class="home-tags">
      <span>Structural Health Monitoring</span>
      <span>Multi-Temporal InSAR (MT-InSAR)</span>
      <span>Reliability-Based Early Warning</span>
      <span>Digital Monitoring of Civil Infrastructure</span>
    </div>
  </section>
  <section class="home-section" aria-labelledby="home-papers">
    <div class="home-section-head">
      <h2 id="home-papers">Selected Publications</h2>
      <a class="home-view-all" href="{{ '/publications/' | relative_url }}">View all publications &rarr;</a>
    </div>
    <div class="publications">
      {% bibliography -q @*[selected=true] --group_by year --group_order descending %}
    </div>
  </section>
</div>

<script>
(function () {
  function initHomePublications() {
    var home = document.getElementById('academic-home');
    if (!home) return;
    home.querySelectorAll('.publications .title').forEach(function (title) {
      var entry = title.parentElement;
      var doi = entry.querySelector('.links a[href^="https://doi.org/"], .links a[href^="https://dx.doi.org/"]');
      if (!doi || title.querySelector('a')) return;
      var link = document.createElement('a');
      link.href = doi.href;
      link.target = '_blank';
      link.rel = 'noopener noreferrer';
      while (title.firstChild) link.appendChild(title.firstChild);
      title.appendChild(link);
    });
    home.querySelectorAll('.publications .links a.award').forEach(function (button) {
      if (button.textContent.trim().toLowerCase() !== 'featured article') return;
      var links = button.closest('.links');
      var label = document.createElement('div');
      label.className = 'featured-article-label';
      label.innerHTML = '<svg aria-hidden="true" width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="6"/><path d="M8.2 12.7 6 22l6-3 6 3-2.2-9.3"/></svg><span>Featured Article</span>';
      links.parentNode.insertBefore(label, links);
      button.remove();
    });
  }
  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', initHomePublications);
  else initHomePublications();
})();
</script>
