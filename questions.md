---
layout: default
title: All Questions
description: Every question on Atmoxy, grouped by topic.
---

# All Questions

{% assign sorted = site.questions | sort: "date" | reverse %}
{% assign groups = sorted | group_by: "category" %}

{% for group in groups %}
## {{ group.name }}

<ul class="q-list">
  {% for q in group.items %}
  <li>
    <a href="{{ q.url | relative_url }}">{{ q.title }}</a>
    <span class="level">{{ q.level }}</span>
    <p>{{ q.short_answer | truncate: 160 }}</p>
  </li>
  {% endfor %}
</ul>
{% endfor %}
