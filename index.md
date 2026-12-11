---
layout: page
title: 首页
permalink: /
nav_order: 1
---

## 最新文章

{% assign posts = site.posts | sort: "date" | reverse %}
{% for post in posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) <small>{{ post.date | date: "%Y-%m-%d" }}</small>
{% endfor %}

## 关于本站

记录生活与技术，文章不定期更新。
