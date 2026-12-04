---
layout: page
permalink: /cv/
title: CV
nav: true
nav_order: 3
description: Academic background, research experience and professional activities.
# Uncomment after uploading your actual CV PDF to assets/pdf/CV.pdf:
# cv_pdf: /assets/pdf/CV.pdf
---

<style>
.hkuai-cv { --cv-accent: var(--global-theme-color, #b509ac); }
.hkuai-cv .cv-grid { display: grid; grid-template-columns: 170px minmax(0, 1fr); gap: 2rem; align-items: start; }
.hkuai-cv .cv-nav { position: sticky; top: 100px; display: flex; flex-direction: column; gap: .55rem; font-size: .88rem; }
.hkuai-cv .cv-nav-label { font-size: .72rem; letter-spacing: .12em; text-transform: uppercase; color: var(--global-text-color-light, #777); margin-bottom: .35rem; }
.hkuai-cv .cv-nav a { color: var(--global-text-color); padding: .2rem .55rem; border-left: 2px solid transparent; text-decoration: none; }
.hkuai-cv .cv-nav a:hover, .hkuai-cv .cv-nav a:focus-visible, .hkuai-cv .cv-nav a.active { color: var(--cv-accent); border-left-color: var(--cv-accent); }
.hkuai-cv .cv-section { margin: 0 0 2.1rem; scroll-margin-top: 105px; }
.hkuai-cv .cv-section h2 { font-size: 1.35rem; font-weight: 600; margin: 0 0 1rem; border: 0; padding: 0; }
.hkuai-cv .cv-entry { border-left: 2px solid var(--cv-accent); padding-left: 1rem; margin-bottom: 1.15rem; }
.hkuai-cv .cv-entry h3 { font-size: 1rem; font-weight: 600; margin: 0 0 .3rem; line-height: 1.5; }
.hkuai-cv .cv-entry p { margin: 0 0 .35rem; font-size: .95rem; line-height: 1.6; }
.hkuai-cv .cv-meta { color: var(--global-text-color-light, #777); }
.hkuai-cv .cv-honour { color: #a97916; font-weight: 600; }
.hkuai-cv .cv-skills { display: flex; flex-wrap: wrap; gap: .45rem; }
.hkuai-cv .cv-skills span { padding: .35rem .65rem; border: 1px solid var(--global-divider-color, #ddd); border-radius: 4px; font-size: .84rem; color: var(--cv-accent); background: color-mix(in srgb, var(--cv-accent) 9%, var(--global-bg-color, #fff)); }
.hkuai-cv .cv-download { display: flex; justify-content: flex-end; margin-bottom: 1.4rem; }
.hkuai-cv .cv-download a { padding: .45rem .8rem; border: 1px solid var(--cv-accent); border-radius: 4px; text-decoration: none; color: var(--cv-accent); }
@media (max-width: 767px) {
  .hkuai-cv .cv-grid { grid-template-columns: minmax(0, 1fr); gap: 1.3rem; }
  .hkuai-cv .cv-nav { position: static; flex-direction: row; flex-wrap: wrap; gap: .5rem; }
  .hkuai-cv .cv-nav-label { width: 100%; }
  .hkuai-cv .cv-section { scroll-margin-top: 85px; }
}
@media print { .hkuai-cv .cv-nav, .hkuai-cv .cv-download { display: none; } .hkuai-cv .cv-grid { display: block; } }
</style>

<div class="hkuai-cv">
  {% if page.cv_pdf %}
  <div class="cv-download"><a href="{{ page.cv_pdf | relative_url }}" target="_blank" rel="noopener"><i class="fa-solid fa-download" aria-hidden="true"></i> Download CV (PDF)</a></div>
  {% endif %}
  <div class="cv-grid">
    <nav class="cv-nav" aria-label="CV sections">
      <div class="cv-nav-label">Contents</div>
      <a href="#education">Education</a>
      <a href="#research-experience">Research Experience</a>
      <a href="#honours">Honours &amp; Recognition</a>
      <a href="#memberships">Professional Memberships</a>
      <a href="#skills">Technical Skills</a>
    </nav>
    <div class="cv-main">
      <section id="education" class="cv-section">
        <h2>Education</h2>
        
        <div class="cv-entry">
          <div class="cv-entry-header">
            <h3>Delft University of Technology (TU Delft)</h3>
            <span class="cv-date">2023 – Present</span>
          </div>
          <p>PhD Candidate</p>
          <p class="cv-meta">Structural health monitoring, satellite remote sensing and structural modelling</p>
        </div>
        
        <div class="cv-entry">
          <div class="cv-entry-header">
            <h3>Politecnico di Milano</h3>
            <span class="cv-date">2019 – 2022</span>
          </div>
          <p>Master's degree</p>
          <p>Final grade: <strong>110/110 cum laude</strong></p>
        </div>
        
        <div class="cv-entry">
          <div class="cv-entry-header">
            <h3>Politecnico di Torino</h3>
            <span class="cv-date">2019 – 2022</span>
          </div>
          <p>Master's degree</p>
          <p>Final grade: <strong>110/110 cum laude</strong></p>
        </div>

        <div class="cv-entry">
          <div class="cv-entry-header">
            <h3>Alta Scuola Politecnica</h3>
            <span class="cv-date">2020 – 2022</span>
          </div>
          <p>Honor program</p>
        </div>
    
        <!-- Add verified degree titles, dates, and undergraduate education here. -->
      </section>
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
        </div>
      </section>
      <section id="skills" class="cv-section">
        <h2>Technical Skills</h2>
        <div class="cv-skills"><span>Python</span><span>MT-InSAR</span><span>SARPROZ</span><span>DIANA FEA</span><span>Numerical modelling</span><span>Machine learning</span><span>Spatial data analysis</span></div>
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
