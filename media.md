---
layout: page
title: Media
permalink: /media/
---

# Media Features

Press coverage, broadcasts, awards and public showcases of my research and of Spinoff Robotics.

<div class="archive">
  <ul>
    {% for item in site.data.media %}
    <li style="margin-bottom: 1em;">
      {% if item.url and item.url != "" %}<a href="{{ item.url }}">{{ item.title }}</a>{% else %}<strong>{{ item.title }}</strong>{% endif %}{% if item.outlet and item.outlet != "" %}, {{ item.outlet }}{% endif %}{% if item.date and item.date != "" %} ({{ item.date }}){% endif %}.
      {% if item.summary and item.summary != "" %}<span class="lead">{{ item.summary }}</span>{% endif %}
    </li>
    {% endfor %}
  </ul>
</div>
