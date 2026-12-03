---
layout: single
title: "Writing"
permalink: /writing/
author_profile: true
sitemap: false
---
{% comment %}TODO(Al): Writing is hidden (out of the nav and the sitemap) until it's fixed. To bring it back, add Writing to _data/navigation.yml and remove sitemap: false here and in each post under _posts/.{% endcomment %}

Half field notes, half opinions on maps, data, and geospatial workflows.

---

{% for post in site.posts %}
## [{{ post.title }}]({{ post.url | relative_url }})

*{{ post.date | date: "%B %d, %Y" }}*

{% if post.excerpt %}{{ post.excerpt | strip_html }}{% endif %}

{% unless forloop.last %}---{% endunless %}
{% endfor %}