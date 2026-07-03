---
title: "Docs"
icon: fas fa-book-open
date: 2026-01-29 00:00:00 +0900
categories: [resources]
tags: [links, navigation]
order: 0
---

{% include wiki-style.html %}

<p class="wiki-intro">Select a part to open its tutorial page.</p>

<div class="wiki-cards">
  <a class="wiki-card" href="{{ '/wiki/2026-tutorial/' | relative_url }}">
    <i class="{{ site.data.wiki.tutorial2026.icon }} wiki-card-icon"></i>
    <div>
      <p class="wiki-card-title">{{ site.data.wiki.tutorial2026.title }}</p>
      <p class="wiki-card-desc">2026 season tutorial</p>
    </div>
    <i class="fas fa-chevron-right wiki-card-arrow"></i>
  </a>

  <a class="wiki-card" href="{{ '/wiki/beginner/' | relative_url }}">
    <i class="{{ site.data.wiki.beginner.icon }} wiki-card-icon"></i>
    <div>
      <p class="wiki-card-title">{{ site.data.wiki.beginner.title }}</p>
      <p class="wiki-card-desc">Hardware assembly · VESC setup basics</p>
    </div>
    <i class="fas fa-chevron-right wiki-card-arrow"></i>
  </a>

  <a class="wiki-card" href="{{ '/wiki/advanced/' | relative_url }}">
    <i class="{{ site.data.wiki.advanced.icon }} wiki-card-icon"></i>
    <div>
      <p class="wiki-card-title">{{ site.data.wiki.advanced.title }}</p>
      <p class="wiki-card-desc">Advanced setup · modifications</p>
    </div>
    <i class="fas fa-chevron-right wiki-card-arrow"></i>
  </a>
</div>
