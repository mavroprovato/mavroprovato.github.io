---
permalink: /notes/
title: "Notes"
---

{% assign notes = site.pages | where_exp: "p", "p.path contains '_pages/notes/'" | sort_natural: "title" %}
{% for note in notes %}
- [{{ note.title }}]({{ note.url | relative_url }})
{% endfor %}
