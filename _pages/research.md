---
layout: page
title: research
permalink: /research/
nav: true
nav_order: 3
hide_header: true # no "research" title at the top
---

<!--
How this page works:
- Research areas, their order and their intro sentences are in _data/research_areas.yml.
- Each project is one file in the _projects/ folder. Its card shows the
  "label", "title", "description" and optional "img" from the file's front
  matter; clicking the card opens the full project page.
- "featured: true" gives a project a highlighted card at the top of its area.
- "previous_work: true" moves a project under an "Earlier research" heading.
- "card_meta" adds a row of short items (optionally linked) under the
  card's summary.
- Cards are full width; a group switches to two columns once it has two or
  more projects.
- A project's "category" must match an area's "name"; "importance" orders
  projects within an area (1 comes first).
- "Technical notes & reports" at the bottom come from _data/reports.yml.
-->

<div class="projects">
{% for area in site.data.research_areas %}
  <a id="{{ area.name | slugify }}" href=".#{{ area.name | slugify }}">
    <h2 class="category">{{ area.name }}</h2>
  </a>
  {% if area.intro %}<div class="area-intro">{{ area.intro | markdownify }}</div>{% endif %}
  {% assign area_projects = site.projects | where: "category", area.name | sort: "importance" %}
  {% assign featured = area_projects | where: "featured", true %}
  {% assign current = area_projects | where_exp: "p", "p.featured != true" | where_exp: "p", "p.previous_work != true" %}
  {% assign previous = area_projects | where: "previous_work", true %}
  {% for group in (1..2) %}
    {% if group == 1 %}
      {% assign group_projects = current %}
      {% assign spotlight = featured %}
    {% else %}
      {% assign group_projects = previous %}
      {% assign spotlight = "" | split: "" %}
      {% if previous.size > 0 %}<h3 class="project-group">Earlier research</h3>{% endif %}
    {% endif %}
    {% for project in spotlight %}
      <div class="row row-cols-1">{% include research_card.liquid %}</div>
    {% endfor %}
    {% if group_projects.size > 0 %}
    <div class="row row-cols-1{% if group_projects.size > 1 %} row-cols-md-2{% endif %}">
      {% for project in group_projects %}
        {% include research_card.liquid %}
      {% endfor %}
    </div>
    {% endif %}
  {% endfor %}
{% endfor %}

{% if site.data.reports %}
  <a id="technical-notes-and-reports" href=".#technical-notes-and-reports">
    <h2 class="category">Technical Notes &amp; Reports</h2>
  </a>
  {% for report in site.data.reports %}
    <div class="report">
      <p class="report-title">{{ report.title }}</p>
      <p class="report-meta">{{ report.meta }}{% if report.pdf %}<span class="sep">·</span><a href="{{ report.pdf | relative_url }}" target="_blank" rel="noopener">PDF ↗</a>{% endif %}</p>
      {% if report.description %}<p class="report-text">{{ report.description }}</p>{% endif %}
    </div>
  {% endfor %}
{% endif %}
</div>
