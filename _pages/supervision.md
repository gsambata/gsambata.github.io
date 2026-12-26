---
layout: single
title: "Project Supervision"
permalink: /supervision/
collection: supervision
author_profile: true
---

{% include base_path %}

{% for item in site.supervision reversed %}
<div class="sup-list__item">
  <div class="sup-list__name">{{ item.person }}</div>
  <div class="sup-list__details">{{ item.content | strip_html }}</div>
</div>
{% endfor %}
