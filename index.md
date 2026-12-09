---
layout: default
title: Home
---
<section class="hero">
  <p class="eyebrow">Hello, I'm</p>
  <h1>{{ site.author }}</h1>
  <p class="lead">{{ site.description }}</p>
  <p class="cta">
    <a class="btn" href="{{ '/projects/' | relative_url }}">See projects</a>
    <a class="btn ghost" href="{{ '/about/' | relative_url }}">About me</a>
  </p>
</section>

<section>
  <h2>Latest posts</h2>
  {% include post-list.html limit=3 %}
  <p><a href="{{ '/posts/' | relative_url }}">All posts →</a></p>
</section>
