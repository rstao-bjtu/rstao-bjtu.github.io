---
layout: page
permalink: /Statement/
title: 日常思考
description: 关于科研、学习与生活的一些思考，点击标题阅读。
nav: true
nav_order: 4
---

<ul class="post-list" style="list-style: none; padding-left: 0;">
  {% assign thoughts = site.thoughts | sort: 'date' | reverse %}
  {% for post in thoughts %}
    <li style="margin-bottom: 1rem;">
      <span style="color: #888;">[{{ post.date | date: '%Y.%m.%d' }}]</span>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ul>
