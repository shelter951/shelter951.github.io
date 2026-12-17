---
layout: archive
title: About
permalink: /
author_profile: true
redirect_from:
  - /about/
---

I am Henghui Sun (<span lang="zh-Hans">孙恒辉</span>), a PhD student at Beijing Zhongguancun Academy, advised by [Wentao Zhang](https://zwt233.github.io/) (<span lang="zh-Hans">张文涛</span>).

My recent work includes AI agents for professional engineering and zero-shot visual navigation.

## Selected Publications

<ul>
{% for publication in site.data.publications %}
  {% assign first_author = publication.authors | split: ', ' | first %}
  {% if first_author == site.name %}
    <li><a href="{{ publication.url | escape }}">{{ publication.title | escape }}</a><br>
      <em>{{ publication.venue | escape }}</em>, {{ publication.year }}
    </li>
  {% endif %}
{% endfor %}
</ul>

[All publications]({{ '/publications/' | relative_url }})
