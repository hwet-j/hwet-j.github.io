---
title: "면접 (Interview)"
layout: archive
permalink: /categories/interview/

# 목록에 없는 카테고리: URL을 직접 입력해야 접근 (메뉴, 검색, 사이트맵 제외)
sitemap: false
search: false
noindex: true

author_profile: true
sidebar_main: true
---

***

{% assign items = site.pages | where: "hidden_category", "interview" | sort: "last_modified_at" | reverse %}
{% for item in items %}
<div class="list__item">
  <article class="archive__item">
    <h2 class="archive__item-title"><a href="{{ item.url | relative_url }}">{{ item.title }}</a></h2>
    <p class="archive__item-excerpt">{{ item.excerpt_text }}</p>
  </article>
</div>
{% endfor %}
