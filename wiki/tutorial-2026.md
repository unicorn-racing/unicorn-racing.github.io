---
layout: page
title: "2026 IFAC Busan Tutorial"
permalink: /wiki/2026-tutorial/
---

{% include wiki-style.html %}

{% assign sec = site.data.wiki.tutorial2026 %}
<div class="wiki-ordered">
{% for group in sec.groups %}
  <h3 class="wiki-group-title">{{ group.title }}</h3>
  {% if group.subgroups %}
    {% for sg in group.subgroups %}
    <h4 class="wiki-subgroup-title">{{ sg.title }}</h4>
    {% include wiki-list.html section=sg use_link_title=true %}
    {% endfor %}
  {% else %}
    {% include wiki-list.html section=group use_link_title=true %}
  {% endif %}
{% endfor %}
</div>

<a class="wiki-back" href="{{ '/wiki/' | relative_url }}"><i class="fas fa-arrow-left"></i> Docs</a>
