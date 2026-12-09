---
layout: page
title: Projects
permalink: /projects/
description: What I'm building and the latest progress on each project.
---
<p class="lead">What I'm building, and where each project stands. Edit <code>_data/projects.yml</code> to update this page.</p>

<div class="project-grid">
{% for p in site.data.projects %}
  <section class="card project">
    <div class="meta">
      <span class="status status-{{ p.status }}">{{ p.status }}</span>
    </div>
    <h3>{% if p.link %}<a href="{{ p.link }}">{{ p.name }}</a>{% else %}{{ p.name }}{% endif %}</h3>
    <p>{{ p.summary }}</p>
    {% if p.stack %}<p class="meta">{% for s in p.stack %}<span class="tag">{{ s }}</span>{% endfor %}</p>{% endif %}
    {% if p.updates %}
    <details>
      <summary>Updates ({{ p.updates | size }})</summary>
      <ul class="updates">
        {% for u in p.updates %}
        <li><time>{{ u.date | date: "%b %-d, %Y" }}</time> {{ u.note }}</li>
        {% endfor %}
      </ul>
    </details>
    {% endif %}
  </section>
{% endfor %}
</div>
