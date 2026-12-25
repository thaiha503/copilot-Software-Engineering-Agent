---
layout: home
title: AI Software Engineering Knowledge Base
---

# AI Software Engineering Agent V2.0

Knowledge Base for Software Engineering.

## Knowledge Modules

{% assign docs = site.pages | where_exp: "page", "page.path contains 'KNOWLEDGE'" %}

{% for doc in docs %}
- [{{ doc.title | default: doc.name }}]({{ doc.url | relative_url }})
{% endfor %}
