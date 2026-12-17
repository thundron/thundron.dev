---
layout: default
title: Notes
description: Technical notes on C++, systems programming, and tooling.
---

<header class="page-header">
  <h1>Notes</h1>
  <p class="page-subtitle">Technical notes on C++, systems programming, and tooling.</p>
</header>

<ul class="entry-list">
{%- for post in site.posts %}
  <li class="entry-item">
    <span class="entry-date">{{ post.date | date: "%Y %b %d" }}</span>
    <div class="entry-body">
      <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
{%- if post.tags and post.tags.size > 0 %}
      <div class="entry-tags">
{%- for tag in post.tags %}
        <span class="tag-pill">{{ tag }}</span>
{%- endfor %}
      </div>
{%- endif %}
    </div>
  </li>
{%- endfor %}
</ul>
