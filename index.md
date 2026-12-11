---
layout: default
title: 首页
permalink: /
---

# 欢迎来到我的博客

记录生活与技术，文章不定期更新。

## 最新文章

{% assign posts = site.posts | sort: "date" | reverse %}
{% for post in posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) <small>{{ post.date | date: "%Y-%m-%d" }}</small>
{% endfor %}
