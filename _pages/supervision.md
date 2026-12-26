---
layout: archive
title: "Project Supervision"
permalink: /supervision/
collection: supervision
author_profile: true
---

{% include base_path %}

{% for post in site.supervision reversed %}
  {% include supervision-list-item.html %}
{% endfor %}
