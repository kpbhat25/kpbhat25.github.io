---
layout: page
title: Projects
permalink: /projects/
description: Selected research and engineering work.
nav: true
nav_order: 2
---

<div class="project-list">
  {% for repository in site.data.repositories.github_repos %}
    {% assign repository_name = repository | split: "/" | last %}
    <article class="project-row">
      <span class="project-index">{{ forloop.index | prepend: "0" }}</span>
      <h2>{{ repository_name }}</h2>
      <a href="https://github.com/{{ repository }}" aria-label="View {{ repository_name }} on GitHub">View repository <span aria-hidden="true">↗</span></a>
    </article>
  {% endfor %}
</div>

{% if site.projects and site.projects.size > 0 %}
<!-- pages/projects.md -->
<div class="projects">
{%- if site.enable_project_categories and page.display_categories %}
  <!-- Display categorized projects -->
  {%- for category in page.display_categories %}
  <h2 class="category">{{ category }}</h2>
  {%- assign categorized_projects = site.projects | where: "category", category -%}
  {%- assign sorted_projects = categorized_projects | sort: "importance" %}
  <!-- Generate cards for each project -->
  {% if page.horizontal -%}
  <div class="container">
    <div class="row row-cols-2">
    {%- for project in sorted_projects -%}
      {% include projects_horizontal.html %}
    {%- endfor %}
    </div>
  </div>
  {%- else -%}
  <div class="grid">
    {%- for project in sorted_projects -%}
      {% include projects.html %}
    {%- endfor %}
  </div>
  {%- endif -%}
  {% endfor %}

{%- else -%}
<!-- Display projects without categories -->
  {%- assign sorted_projects = site.projects | sort: "importance" -%}
  <!-- Generate cards for each project -->
  {% if page.horizontal -%}
  <div class="container">
    <div class="row row-cols-2">
    {%- for project in sorted_projects -%}
      {% include projects_horizontal.html %}
    {%- endfor %}
    </div>
  </div>
  {%- else -%}
  <div class="grid">
    {%- for project in sorted_projects -%}
      {% include projects.html %}
    {%- endfor %}
  </div>
  {%- endif -%}
{%- endif -%}
</div>
{% endif %}
