---
layout: page
permalink: /publications/
title: publications
description: Journal articles, conference papers and conference abstracts.
nav: true
nav_order: 2
---

<style>
.publications .publication-section {
  font-size: 1.65rem;
  font-weight: 500;
  margin-top: 2rem;
  margin-bottom: 1.25rem;
  padding-bottom: 0.4rem;
  border-bottom: 1px solid var(--global-divider-color, #ccc);
}
.publications .author em {
  font-weight: 700 !important;
  font-style: normal !important;
  text-decoration: none !important;
  border-bottom: none !important;
}
.publications .title a {
  color: var(--global-text-color, inherit);
  text-decoration: none;
}
.publications .title a:hover,
.publications .title a:focus-visible {
  color: var(--global-theme-color, #235b89);
  text-decoration: underline;
}
.publications .featured-article-label {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  color: #a87516;
  font-weight: 600;
  font-size: 0.9rem;
  margin: 0.35rem 0 0.5rem;
}
html[data-theme="dark"] .publications .featured-article-label {
  color: #e6b95e;
}
.publications .featured-article-label svg {
  flex-shrink: 0;
}
</style>

{% include bib_search.liquid %}

<div class="publications">

<h2 class="publication-section">Journal Articles</h2>

{% bibliography -q @article %}

<h2 class="publication-section">Conference Papers</h2>

{% bibliography -q @inproceedings %}

<h2 class="publication-section">Conference Abstracts</h2>

{% bibliography -q @techreport %}

</div>

<script>
(function () {
  function showFeaturedArticles() {
    document.querySelectorAll('.publications .links a.award').forEach(function (button) {
      if (button.textContent.trim().toLowerCase() !== 'featured article') return;
      var links = button.closest('.links');
      var label = document.createElement('div');
      label.className = 'featured-article-label';
      label.innerHTML = '<svg aria-hidden="true" width="19" height="19" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="6"/><path d="M8.2 12.7 6 22l6-3 6 3-2.2-9.3"/></svg><span>Featured Article</span>';
      links.parentNode.insertBefore(label, links);
      button.remove();
    });
  }
  function linkPublicationTitles() {
    showFeaturedArticles();
    document.querySelectorAll('.publications .title').forEach(function (title) {
      var entry = title.parentElement;
      var doi = entry.querySelector('.links a[href^="https://doi.org/"]');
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

