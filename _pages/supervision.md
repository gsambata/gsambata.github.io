---
layout: single
title: "Project Supervision"
permalink: /supervision/
collection: supervision
author_profile: true
---

{% include base_path %}

{% for item in site.supervision reversed %}
- [{{ item.title }}]({{ item.url | relative_url }})
{% endfor %}
