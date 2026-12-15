---
layout: page
permalink: /publications/
title: publications
description: Journal articles, conference papers and conference abstracts.
nav: true
nav_order: 2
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

/* Show the hand cursor throughout cards that have a DOI link. */
#publication-page .publications ol.bibliography > li.clickable-paper,
#publication-page .publications ol.bibliography > li.clickable-paper * {
  cursor: pointer !important;
}

/* Keep selectable expanded abstracts and BibTeX text usable. */
#publication-page .publications ol.bibliography > li.clickable-paper :is(.abstract, .bibtex, .award, pre, code, input, textarea),
#publication-page .publications ol.bibliography > li.clickable-paper :is(.abstract, .bibtex, .award, pre, code) * {
  cursor: text !important;
}
#publication-page .publications ol.bibliography > li.clickable-paper :is(a, button, [role="button"]),
#publication-page .publications ol.bibliography > li.clickable-paper :is(a, button, [role="button"]) * {
  cursor: pointer !important;
}

.publications ol.bibliography > li:hover .title {
  color: var(--hk-accent);
  transition: color 0.25s ease;
}

/* Publication cards */
.publications ol.bibliography > li {
  background: var(--global-bg-color);
  border: 1px solid var(--global-divider-color, #e5e5e5);
  border-radius: 12px;
  padding: 22px;
  margin-bottom: 24px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.04);
  transition: transform 0.25s ease,
              box-shadow 0.25s ease,
              border-color 0.25s ease,
              background-color 0.25s ease;
}

/* Hover effect */
@media (hover: hover) {
  .publications ol.bibliography > li:hover {
    transform: translateY(-4px);
    border-color: var(--hk-accent);
    box-shadow: 0 8px 24px color-mix(
      in srgb,
      var(--hk-accent) 12%,
      transparent
    );
    background: color-mix(
      in srgb,
      var(--hk-accent) 2%,
      var(--global-bg-color)
    );
  }
}

/* Publication title */
.publications .title {
  font-weight: 500;
  line-height: 1.5;
}

/* Larger publication previews and balanced card columns */
#publication-page .publications ol.bibliography > li > .row {
  display: flex;
  flex-wrap: nowrap;
  align-items: flex-start;
  gap: 22px;
  margin-left: 0;
  margin-right: 0;
}

/* The template places the venue badge and thumbnail in .abbr. */
#publication-page .publications ol.bibliography > li > .row > .abbr {
  flex: 0 0 clamp(135px, 26%, 210px);
  width: clamp(135px, 26%, 210px);
  max-width: 210px;
  min-width: 0;
  padding: 0;
  margin: 0;
}

/* Give the text column all the remaining width. */
#publication-page .publications ol.bibliography > li > .row > .abbr + div {
  flex: 1 1 0;
  width: auto;
  max-width: none;
  min-width: 0;
  padding: 0;
}

#publication-page .publications .abbr abbr {
  display: block;
  width: 100%;
  box-sizing: border-box;
  white-space: normal;
  line-height: 1.3;
  text-align: center;
}

#publication-page .publications .abbr picture {
  display: block;
  width: 100%;
}

#publication-page .publications img.preview,
#publication-page .publications .preview img,
#publication-page .publications .abbr img {
  display: block;
  width: 100% !important;
  max-width: 100% !important;
  height: auto !important;
  max-height: none !important;
  object-fit: contain;
  border-radius: 6px;
  margin: 8px 0 0;
}

/* On narrow screens, place the image above the publication text. */
@media (max-width: 575.98px) {
  #publication-page .publications ol.bibliography > li > .row {
    flex-wrap: wrap;
    gap: 12px;
  }
  #publication-page .publications ol.bibliography > li > .row > .abbr {
    flex: 0 0 100%;
    width: 100%;
    max-width: 210px;
  }
  #publication-page .publications ol.bibliography > li > .row > .abbr + div {
    flex: 0 0 100%;
    width: 100%;
    max-width: 100%;
  }
}

/* Mobile adaptation */
@media (max-width: 576px) {
  .publications ol.bibliography > li {
    padding: 15px;
    margin-bottom: 18px;
  }
}

/* Reduced motion */
@media (prefers-reduced-motion: reduce) {
  .publications ol.bibliography > li {
    transition: none;
    transform: none !important;
  }
}

/* All changes are scoped to this page. */
#publication-page {
  --pub-accent: var(--hk-accent);
  --pub-muted: var(--hk-muted);
  display: grid;
  grid-template-columns: 11rem minmax(0, 1fr);
  gap: 2rem;
  align-items: start;
  margin-top: 1.5rem;
}
#publication-page .pub-sidebar {
  position: sticky;
  top: 90px;
  align-self: start;
  min-width: 0;
}
#publication-page .pub-nav-label {
  color: var(--pub-muted);
  font-size: .73rem;
  font-weight: 600;
  letter-spacing: .12em;
  margin: 0 0 .75rem .75rem;
}
#publication-page .pub-sidebar a {
  display: block;
  padding: .5rem .75rem;
  margin: .15rem 0;
  border-left: 3px solid transparent;
  color: var(--pub-muted);
  font-size: .9rem;
  line-height: 1.35;
  text-decoration: none;
}
#publication-page .pub-sidebar a:hover,
#publication-page .pub-sidebar a:focus-visible,
#publication-page .pub-sidebar a.is-active {
  color: var(--pub-accent);
  border-left-color: var(--pub-accent);
}
#publication-page .pub-sidebar a.is-active { font-weight: 600; }
#publication-page .pub-content { min-width: 0; }
#publication-page .publications { margin-top: 0 !important; }
#publication-page .publication-section {
  scroll-margin-top: 95px;
  font-size: 1.65rem;
  line-height: 1.25;
  font-weight: 600;
  letter-spacing: -.025em;
  margin: 3rem 0 1rem;
  padding: 0;
  border: 0 !important;
}
#publication-page .publication-section:first-child { margin-top: 0; }
/* al-folio/Jekyll Scholar's generated year headings */
#publication-page .publications h2.bibliography,
#publication-page .publications h2.year,
#publication-page .publications h3.bibliography {
  color: var(--pub-muted) !important;
  font-size: 1rem !important;
  font-weight: 500 !important;
  line-height: 1.4 !important;
  text-align: left !important;
  margin: 1.25rem 0 .75rem !important;
  padding: 0 !important;
  border: 0 !important;
}
#publication-page .publications ol.bibliography {
  border: 0 !important;
  margin-top: 0 !important;
  margin-bottom: 0 !important;
  padding-top: 0 !important;
}
#publication-page .publications ol.bibliography > li { margin-bottom: 1.65rem; }
#publication-page .publications .title { font-weight: 500; line-height: 1.45; }
#publication-page .publications .author em {
  font-weight: 700 !important;
  font-style: normal !important;
  text-decoration: none !important;
  border-bottom: none !important;
}
#publication-page .publications .title a {
  color: var(--global-text-color, inherit);
  text-decoration: none;
}
#publication-page .publications li.clickable-paper:hover .title a,
#publication-page .publications .title a:hover,
#publication-page .publications .title a:focus-visible {
  color: var(--pub-accent);
  text-decoration: underline;
}
#publication-page .featured-article-label {
  display: flex;
  align-items: center;
  gap: .4rem;
  color: var(--hk-gold) !important;
  font-weight: 600;
  font-size: .9rem;
  margin: .35rem 0 .5rem;
}
#publication-page .featured-article-label svg { flex-shrink: 0; }
@media (max-width: 767.98px) {
  #publication-page { display: block; margin-top: 1rem; }
  #publication-page .pub-sidebar { position: static; margin-bottom: 1.5rem; }
  #publication-page .pub-nav-label { margin-left: 0; }
  #publication-page .pub-nav-links { display: flex; flex-wrap: wrap; gap: .25rem .5rem; }
  #publication-page .pub-sidebar a { padding: .4rem .5rem; border-left: 0; border-bottom: 2px solid transparent; }
  #publication-page .pub-sidebar a:hover,
  #publication-page .pub-sidebar a:focus-visible,
  #publication-page .pub-sidebar a.is-active { border-bottom-color: var(--pub-accent); }
  #publication-page .publication-section { font-size: 1.45rem; }
}

/* Venue badges and publication controls follow the current mode. */
#publication-page .publications .abbr abbr {
  background-color: var(--hk-accent) !important;
  color: var(--hk-on-accent) !important;
}
#publication-page .publications .abbr abbr a {
  color: var(--hk-on-accent) !important;
  background-color: transparent !important;
}
#publication-page .publications .links a.btn:not(.award) {
  color: var(--hk-accent) !important;
  border-color: var(--hk-accent) !important;
  background-color: transparent;
}
#publication-page .publications .links a.btn:not(.award):is(:hover, :focus-visible, .active) {
  color: var(--hk-on-accent) !important;
  background-color: var(--hk-accent) !important;
  border-color: var(--hk-accent) !important;
}
#publication-page .publications .title a:is(:hover, :focus-visible) {
  color: var(--hk-hover);
}
#publication-page .featured-article-label,
#publication-page .featured-article-label span {
  color: var(--hk-gold) !important;
}
#publication-page .publications li.clickable-paper:hover .title a {
  color: var(--hk-hover);
}
</style>

{% include bib_search.liquid %}

<div id="publication-page" markdown="0">
  <nav class="pub-sidebar" aria-label="Publication categories">
    <div class="pub-nav-label">CONTENTS</div>
    <div class="pub-nav-links">
      <a href="#journal-articles" class="is-active" aria-current="location">Journal Articles</a>
      <a href="#conference-papers">Conference Papers</a>
      <a href="#conference-abstracts">Conference Abstracts</a>
    </div>
  </nav>
  <div class="pub-content">
    <div class="publications">

<h2 id="journal-articles" class="publication-section">Journal Articles</h2>

{% bibliography -q @article %}

<h2 id="conference-papers" class="publication-section">Conference Papers</h2>

{% bibliography -q @inproceedings %}

<h2 id="conference-abstracts" class="publication-section">Conference Abstracts</h2>

{% bibliography -q @techreport %}

    </div>
  </div>
</div>

<script>
(function () {
  function showFeaturedArticles() {
    document.querySelectorAll('.publications .links a.award').forEach(function (button) {
      if (button.textContent.trim().toLowerCase() !== 'featured article award') return;
      var links = button.closest('.links');
      var label = document.createElement('div');
      label.className = 'featured-article-label';
      label.innerHTML = '<svg aria-hidden="true" width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="6"/><path d="M8.2 12.7 6 22l6-3 6 3-2.2-9.3"/></svg><span>Featured Article Award</span>';
      links.parentNode.insertBefore(label, links);
      button.remove();
    });
  }
  function setupPublicationNavigation() {
    var links = Array.from(document.querySelectorAll('#publication-page .pub-sidebar a'));
    var headings = links.map(function (link) { return document.getElementById(link.hash.slice(1)); });
    if (!links.length || headings.some(function (heading) { return !heading; })) return;
    function updateActive() {
      var active = 0;
      headings.forEach(function (heading, i) {
        if (heading.getBoundingClientRect().top <= 115) active = i;
      });
      if (window.scrollY > 0 && window.scrollY + window.innerHeight >= document.documentElement.scrollHeight - 4) active = headings.length - 1;
      links.forEach(function (link, i) {
        link.classList.toggle('is-active', i === active);
        if (i === active) link.setAttribute('aria-current', 'location');
        else link.removeAttribute('aria-current');
      });
    }
    window.addEventListener('scroll', updateActive, { passive: true });
    window.addEventListener('resize', updateActive);
    window.addEventListener('hashchange', updateActive);
    updateActive();
  }
  function linkPublicationTitles() {
    setupPublicationNavigation();
    showFeaturedArticles();
    document.querySelectorAll('.publications .title').forEach(function (title) {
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
  }
  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', linkPublicationTitles);
  } else {
    linkPublicationTitles();
  }
})();
</script>


<script>
function enablePublicationCards() {
  document.querySelectorAll(
    '.publications ol.bibliography > li'
  ).forEach(function(card) {

    const doiLink = card.querySelector(
      '.links a[href*="doi.org/"], .title a[href*="doi.org/"], a[href*="doi.org/"]'
    );

    if (!doiLink || card.classList.contains('clickable-paper')) return;

    card.classList.add('clickable-paper');

    card.addEventListener('click', function(event) {

      // Preserve existing buttons and links
      if (event.target.closest(
        'a, button, [role="button"], input, select, textarea, .abstract, .bibtex, .award, pre, code'
      )) return;

      // Allow visitors to select and copy text
      if (window.getSelection()?.toString().trim()) return;

      // Open the publication website
      window.open(
        doiLink.href,
        '_blank',
        'noopener,noreferrer'
      );
    });
  });
}

if (document.readyState === 'loading') {
  document.addEventListener(
    'DOMContentLoaded',
    enablePublicationCards
  );
} else {
  enablePublicationCards();
}
</script>

