---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 3
description:
# Uncomment after uploading your actual CV PDF to assets/pdf/CV.pdf:
# cv_pdf: /assets/pdf/CV.pdf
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

.hkuai-cv {
  --cv-accent: var(--hk-accent);
  --cv-bg: var(--hk-bg);
  --cv-text: var(--hk-text);
  --cv-line: var(--hk-line);
  --cv-muted: var(--hk-muted);
  --cv-soft: var(--hk-soft);
  --cv-gold: var(--hk-gold);
  color: var(--cv-text);
}
.hkuai-cv .cv-grid {
  display: grid;
  grid-template-columns: 170px minmax(0, 1fr);
  gap: 2rem;
  align-items: start;
}
.hkuai-cv .cv-main { min-width: 0; }
.hkuai-cv .cv-nav {
  position: sticky; top: 95px;
  display: flex; flex-direction: column; gap: .3rem;
  font-size: .88rem;
}
.hkuai-cv .cv-nav-label {
  font-size: .72rem; letter-spacing: .12em;
  text-transform: uppercase; color: var(--cv-muted);
  margin: 0 0 .45rem .7rem;
}
.hkuai-cv .cv-nav a {
  color: var(--cv-muted); padding: .5rem .7rem;
  border-left: 3px solid transparent; text-decoration: none;
  line-height: 1.4;
}
.hkuai-cv .cv-nav a:hover,
.hkuai-cv .cv-nav a:focus-visible,
.hkuai-cv .cv-nav a.active {
  color: var(--cv-accent); border-left-color: var(--cv-accent);
}
.hkuai-cv .cv-nav a.active { font-weight: 600; }
.hkuai-cv .cv-section { margin: 0 0 2.4rem; scroll-margin-top: 100px; }
.hkuai-cv .cv-section h2 {
  font-size: 1.55rem; font-weight: 600; letter-spacing: -.025em;
  margin: 0 0 1rem; border: 0; padding: 0;
}
.hkuai-cv .cv-entry {
  background: var(--cv-bg);
  border: 1px solid var(--cv-line);
  border-radius: 12px;
  padding: 1.15rem 1.3rem;
  margin: 0 0 .85rem;
  box-shadow: 0 2px 8px rgba(0,0,0,.04);
  transition: transform .22s ease, box-shadow .22s ease, border-color .22s ease, background-color .22s ease;
}
@media (hover: hover) and (pointer: fine) {
  .hkuai-cv .cv-entry:hover {
    transform: translateY(-3px);
    border-color: var(--cv-accent);
    background: color-mix(in srgb, var(--cv-accent) 2%, var(--cv-bg));
    box-shadow: 0 8px 24px color-mix(in srgb, var(--cv-accent) 11%, transparent);
  }
}
.hkuai-cv .cv-entry-header {
  display: flex; justify-content: space-between; align-items: flex-start;
  gap: .75rem 1rem; margin-bottom: .35rem;
}
.hkuai-cv .cv-entry-header > div { min-width: 0; flex: 1; }
.hkuai-cv .cv-entry h3 {
  color: var(--cv-text); font-size: 1.07rem; font-weight: 650;
  margin: 0 0 .25rem; line-height: 1.4;
}
.hkuai-cv .cv-entry p {
  margin: 0 0 .35rem; font-size: .94rem; line-height: 1.6;
}
.hkuai-cv .cv-entry p:last-child { margin-bottom: 0; }
.hkuai-cv .cv-entry .cv-degree {
  color: var(--cv-accent); font-weight: 500; font-size: .93rem; margin: 0;
}
.hkuai-cv .cv-date {
  flex: none; display: inline-block; white-space: nowrap;
  background: var(--cv-soft); color: var(--cv-accent);
  padding: .28rem .65rem; border-radius: 6px;
  font-size: .8rem; font-weight: 600; font-variant-numeric: tabular-nums;
  line-height: 1.5;
}
.hkuai-cv .cv-entry .cv-meta { color: var(--cv-muted); }
.hkuai-cv .cv-entry .cv-grade { display: flex; gap: .5rem; align-items: baseline; color: var(--cv-muted); }
.hkuai-cv .cv-grade strong { color: var(--cv-text); font-weight: 600; }
.hkuai-cv .cv-entry .cv-honour { color: var(--cv-gold); font-weight: 600; }
.hkuai-cv .cv-skill-group { margin: 0 0 1.15rem; }
.hkuai-cv .cv-skill-group:last-child { margin-bottom: 0; }
.hkuai-cv .cv-skill-group h3 {
  color: var(--cv-text); font-size: .98rem; font-weight: 600;
  line-height: 1.4; margin: 0 0 .55rem;
}
.hkuai-cv .cv-skills { display: flex; flex-wrap: wrap; gap: .5rem; }
.hkuai-cv .cv-skills span {
  padding: .35rem .7rem; border-radius: 6px;
  font-size: .86rem; color: var(--cv-accent); background: var(--cv-soft);
}
.hkuai-cv .cv-download { display: flex; justify-content: flex-end; margin-bottom: 1.4rem; }
.hkuai-cv .cv-download a {
  padding: .45rem .85rem; border: 1px solid var(--cv-accent); border-radius: 6px;
  text-decoration: none; color: var(--cv-accent); font-size: .9rem;
}
.hkuai-cv .cv-download a:hover { background: var(--cv-soft); }
@media (max-width: 767.98px) {
  .hkuai-cv .cv-grid { grid-template-columns: minmax(0, 1fr); gap: 1.3rem; }
  .hkuai-cv .cv-nav { position: static; flex-direction: row; flex-wrap: wrap; gap: .25rem .4rem; }
  .hkuai-cv .cv-nav-label { width: 100%; margin-left: 0; }
  .hkuai-cv .cv-nav a { border-left: 0; border-bottom: 2px solid transparent; padding: .4rem .5rem; }
  .hkuai-cv .cv-nav a:hover, .hkuai-cv .cv-nav a:focus-visible, .hkuai-cv .cv-nav a.active { border-bottom-color: var(--cv-accent); }
  .hkuai-cv .cv-section { scroll-margin-top: 85px; }
}
@media (max-width: 575.98px) {
  .hkuai-cv .cv-entry { padding: .95rem 1rem; }
  .hkuai-cv .cv-entry-header { flex-direction: column; gap: .45rem; }
  .hkuai-cv .cv-entry .cv-grade { flex-wrap: wrap; }
}
@media (prefers-reduced-motion: reduce) {
  .hkuai-cv .cv-entry { transition: none; transform: none !important; }
}
@media print {
  .hkuai-cv .cv-nav, .hkuai-cv .cv-download { display: none; }
  .hkuai-cv .cv-grid { display: block; }
  .hkuai-cv .cv-entry { break-inside: avoid; box-shadow: none; transform: none !important; }
}

.hkuai-cv .cv-entry a:is(:hover, :focus-visible),
.hkuai-cv .cv-download a:is(:hover, :focus-visible) {
  color: var(--hk-hover);
}
</style>

<div class="hkuai-cv" markdown="0">
  {% if page.cv_pdf %}
  <div class="cv-download"><a href="{{ page.cv_pdf | relative_url }}" target="_blank" rel="noopener"><i class="fa-solid fa-download" aria-hidden="true"></i> Download CV (PDF)</a></div>
  {% endif %}
  <div class="cv-grid">
    <nav class="cv-nav" aria-label="CV sections">
      <div class="cv-nav-label">Contents</div>
      <a href="#education">Education</a>
      {% comment %}<a href="#research-experience">Research Experience</a>{% endcomment %}
      <a href="#honours">Honours &amp; Recognition</a>
      <a href="#memberships">Professional Memberships</a>
      <a href="#skills">Technical Skills</a>
    </nav>
    <div class="cv-main">
      <section id="education" class="cv-section">
        <h2>Education</h2>
        <div class="cv-entry">
          <div class="cv-entry-header">
            <div>
              <h3>Delft University of Technology</h3>
              <p class="cv-degree">PhD Candidate</p>
            </div>
            <span class="cv-date">2023 – Present</span>
          </div>
          <p class="cv-meta">Structural health monitoring, satellite remote sensing and structural modelling</p>
        </div>
        <div class="cv-entry">
          <div class="cv-entry-header">
            <div>
              <h3>Politecnico di Milano</h3>
              <p class="cv-degree">Master's degree</p>
            </div>
            <span class="cv-date">2019 – 2022</span>
          </div>
          <p class="cv-grade"><span>Final grade:</span> <strong>110/110 cum laude</strong></p>
        </div>
        <div class="cv-entry">
          <div class="cv-entry-header">
            <div>
              <h3>Politecnico di Torino</h3>
              <p class="cv-degree">Master's degree</p>
            </div>
            <span class="cv-date">2019 – 2022</span>
          </div>
          <p class="cv-grade"><span>Final grade:</span> <strong>110/110 cum laude</strong></p>
        </div>
        <div class="cv-entry">
          <div class="cv-entry-header">
            <div>
              <h3>Alta Scuola Politecnica</h3>
              <p class="cv-degree">Honours Programme</p>
            </div>
            <span class="cv-date">2020 – 2022</span>
          </div>
        </div>
      </section>
      {% comment %}
      <section id="research-experience" class="cv-section">
        <h2>Research Experience</h2>
        <div class="cv-entry">
          <h3>Satellite-Based Structural Health Monitoring</h3>
          <p class="cv-meta">Delft University of Technology</p>
          <p>Integration of multi-temporal interferometric synthetic aperture radar (MT-InSAR), structural modelling and probabilistic methods for civil infrastructure monitoring.</p>
          <p>Research includes deformation anomaly warning, mechanism-specific persistent scatterer selection and satellite-based bridge monitoring.</p>
        </div>
        <div class="cv-entry">
          <h3>SafeBridge</h3>
          <p>Development of open-source tools for translating InSAR displacement time series into actionable damage indicators for infrastructure monitoring.</p>
        </div>
        <p><a href="{{ '/publications/' | relative_url }}">View publications <i class="fa-solid fa-arrow-right" aria-hidden="true"></i></a></p>
      </section>
      {% endcomment %}
      <section id="honours" class="cv-section">
        <h2>Honours &amp; Recognition</h2>
        <div class="cv-entry">
          <h3 class="cv-honour"><i class="fa-solid fa-award" aria-hidden="true"></i> Featured Article</h3>
          <p class="cv-meta">Engineering Structures, 2026</p>
          <p><a href="https://doi.org/10.1016/j.engstruct.2026.122103" target="_blank" rel="noopener">Identification of Mechanism-Specific Persistent Scatterers for Enhancing MT-InSAR in Structural Health Monitoring Applications</a></p>
        </div>
      </section>
      <section id="memberships" class="cv-section">
        <h2>Professional Memberships</h2>
        <div class="cv-entry">
          <h3>International Association for Life-Cycle Civil Engineering (IALCCE)</h3>
          <p class="cv-degree">Member</p>
        </div>
      </section>
      <section id="skills" class="cv-section">
        <h2>Technical Skills</h2>
        <div class="cv-skill-group">
          <h3>Programming &amp; Data Analysis</h3>
          <div class="cv-skills">
            <span>Python</span><span>MATLAB</span><span>Machine Learning</span><span>Spatial Data Analysis</span>
          </div>
        </div>
        <div class="cv-skill-group">
          <h3>Remote Sensing &amp; GIS</h3>
          <div class="cv-skills">
            <span>MT-InSAR</span><span>SARPROZ</span><span>QGIS</span>
          </div>
        </div>
        <div class="cv-skill-group">
          <h3>Structural Analysis &amp; Modelling</h3>
          <div class="cv-skills">
            <span>Finite Element Analysis (FEA)</span><span>DIANA FEA</span><span>ANSYS</span><span>Numerical Modelling</span>
          </div>
        </div>
      </section>
      <!-- Add verified teaching, supervision, presentations and academic services as appropriate. -->
    </div>
  </div>
</div>

<script>
(function () {
  var root = document.querySelector('.hkuai-cv');
  if (!root) return;
  var sections = Array.from(root.querySelectorAll('.cv-section'));
  var links = Array.from(root.querySelectorAll('.cv-nav a'));
  function update() {
    var current = sections[0];
    sections.forEach(function (section) {
      if (section.getBoundingClientRect().top <= 130) current = section;
    });
    if (window.scrollY > 0 && window.scrollY + window.innerHeight >= document.documentElement.scrollHeight - 4) current = sections[sections.length - 1];
    if (!current) return;
    links.forEach(function (link) {
      var active = link.getAttribute('href') === '#' + current.id;
      link.classList.toggle('active', active);
      if (active) link.setAttribute('aria-current', 'location');
      else link.removeAttribute('aria-current');
    });
  }
  window.addEventListener('scroll', update, {passive: true});
  window.addEventListener('resize', update);
  update();
})();
</script>
