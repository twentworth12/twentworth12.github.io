---
layout: page
title: Topics
permalink: /topics/
---

Essays grouped by topic.

<ul class="topic-index">
{%- for topic in site.data.topics -%}
  {%- assign count = 0 -%}
  {%- for post in site.posts -%}
    {%- if post.kind == "essay" and post.topics contains topic.name -%}
      {%- assign count = count | plus: 1 -%}
    {%- endif -%}
  {%- endfor -%}
  <li>
    <a href="{{ '/topics/' | append: topic.slug | append: '/' | relative_url }}">{{ topic.name }}</a>
    <span class="topic-count">{{ count }}</span>
  </li>
{%- endfor -%}
</ul>
